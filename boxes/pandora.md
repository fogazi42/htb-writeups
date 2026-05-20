# Pandora

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

SNMP exposed process command lines (and credentials) → SSH → internal-only Pandora FMS app → SQLi-based session hijack → authenticated RCE → user `matt` → PATH hijack on a SUID `pandora_backup` binary → root.

## Foothold

### Initial enumeration

- Web on port 80 served a static site; directory listing revealed the hostname `panda.htb`.
- External VHost enumeration found nothing additional.
- **UDP scan revealed SNMP (161)** open.

### SNMP → credentials

- `snmpwalk` with the community string `public` returned the list of running processes and their arguments.
- Process arguments leaked credentials: `daniel:HotelBabylon23`.

### SSH and internal-only app

- SSH'd in as `daniel`.
- Found an internal-only VHost `pandora.panda.htb` running **Pandora FMS v7.0NG.742**.
- The app ran as user `matt` via Apache's `AssignUserID`.

### SQLi → admin

- Unauthenticated SQL injection in `chart_generator.php?session_id=`.
- Used the SQLi to inject a serialized PHP session for the admin user — no password cracking required.
- Hijack payload pattern:

  ```
  session_id=' union select 'pwned','1','id_usuario|s:5:"admin";'-- -
  ```

### Authenticated RCE → matt

- With admin in the app, used **CVE-2020-5844** to upload a webshell.
- Got a reverse shell running as `matt`.

## Privilege Escalation

- Found a SUID binary `/usr/bin/pandora_backup` — owned by root, executable by `matt`.
- The binary invoked `tar` without an absolute path.
- PATH hijack: dropped `/tmp/tar` that copies `bash` with the SUID bit set, set `PATH=/tmp:$PATH`, and ran the SUID binary.
- An **SSH session was required** — the reverse shell didn't preserve the SUID context properly.
- Final step: `/bin/bash -p` → root.

## Lessons learned

| Tip | Why it matters |
| --- | --- |
| Don't skip UDP scans | SNMP/161 was the entry point — TCP-only scans miss it entirely. |
| SNMP exposes process args | OID `1.3.6.1.2.1.25.4.2.1.5` returns command-line arguments — credentials leak here all the time. |
| Check Apache VHosts | Internal-only sites bound to localhost often host the actual vulnerable app. |
| SQLi for session hijack | Don't crack hashes when you can inject a fake serialized session directly. |
| SUID + relative paths = root | Always `strings` custom SUID binaries for any command invoked without an absolute path. |
| Reverse shells drop privs | SUID exploits often fail inside reverse shells — use a proper SSH/TTY. |
| Community strings matter | Default `public` SNMP community is still extremely common. |
