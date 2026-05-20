# Usage

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

Blind SQLi on a Laravel password-reset form → admin bcrypt hash → cracked → Laravel-Admin avatar upload bypass (CVE-2023-24249) → shell as `dash` → plaintext password in `.monitrc` → `su xander` → 7z wildcard exploit on a sudo-allowed binary → SSH as root.

## Recon

- Port 80: `usage.htb`, Laravel application.
- VHost enumeration found a subdomain: `admin.usage.htb`.
- The password-reset form on `admin.usage.htb` was vulnerable to SQL injection.

## Foothold

### Blind SQLi → admin webshell

- Blind SQLi in the `email` parameter of `/forgot-password` — a single quote caused HTTP 500.
- Pointed sqlmap at the **POST** request with `--level 5 --risk 3` and let it run to completion. The admin_users table dropped out.
- Cracked a bcrypt hash with hashcat → `whatever1`.
- Logged into `admin.usage.htb`.
- Exploited **CVE-2023-24249** (Laravel-Admin avatar upload bypass): uploaded `shell.php.jpg`, intercepted the upload in Burp, and rewrote the extension to `.php`.
- Got a reverse shell as the `dash` user.

## Lateral Movement (dash → xander)

- In `dash`'s home directory, found `~/.monitrc` containing a plaintext password: `3nc0d3d_pa$$w0rd`.
- Used `su xander` with the (reused) password.

## Privilege Escalation (xander → root)

- `sudo -l` revealed `/usr/bin/usage_management` runnable without a password.
- The binary runs:

  ```
  7za a backup.zip -- *
  ```

- Classic **7z wildcard expansion** vulnerability:

  ```bash
  touch @x
  ln -s /root/.ssh/id_rsa x
  ```

- When `7za` processes `@x`, it reads the file `x` as a **list of files to archive** — and `x` is a symlink to root's SSH private key.
- The key leaks into the archive process's error output.
- SSH'd in as root using the leaked key.

## Lessons learned

- HTTP 500 from a single quote is a strong signal: SQL injection is very likely.
- When running sqlmap, **let it finish** — boolean-based blind SQLi can be slow but reliable; bailing early loses you the table.
- Pay attention to **which request** to hand to sqlmap. On this box it had to be the POST request from the form, not the GET landing page.
- 7z's `@filename` syntax interprets the file's contents as a filelist — combined with wildcard expansion, it's a recurring privesc primitive.
