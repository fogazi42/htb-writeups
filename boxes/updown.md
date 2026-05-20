# UpDown

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

Linux box rooted via leaked `.git` directory → `.phar` upload bypass → `proc_open` reverse shell → developer SSH key → `easyinstall` sudo abuse (GTFOBins).

## Recon

### Port Scan

Nmap revealed only two open ports:

- Port 80 (HTTP)
- Port 22 (SSH)

### Initial Testing

Command-injection attempts on the URL input field of the website were unsuccessful.

## Foothold

### Directory Enumeration

**First scan:**

```bash
gobuster dir -u siteisup.htb -w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt -t 40 -o gobuster
```

Discovered `/dev` directory (appeared empty initially).

**Second scan:** Performed a targeted scan on `/dev` and found `/dev/.git` — a leaked git repository.

### Source Code Analysis

Dumped the repo with `git-dumper`:

```bash
pip install git-dumper
git-dumper <target> <output>
```

Used `git log` to walk the commit history. A key commit referenced a special HTTP header used to grant **developer access** to the upload feature.

### Bypassing Upload Restrictions

1. Direct PHP file uploads were blocked.
2. Uploaded a ZIP file named `test.phar` (could also use `.jpeg` extension) containing the PHP payload.
3. Got HTTP 500 due to disabled PHP functions.

### Function Discovery

Used **dfunc-bypasser** to enumerate allowed PHP functions. Only `proc_open()` was permitted. Tested with a simple `echo` to confirm execution.

### Reverse Shell

Crafted a reverse shell using `proc_open()` and got a shell as `www-data`.

## Privilege Escalation

### Stage 1: www-data → developer

1. Examined files in the developer directory.
2. Found a Python 2 script using the vulnerable `input()` function.
3. SETUID was set for the developer user, but group permissions weren't aligned for direct exploitation.
4. Retrieved the developer SSH private key.
5. SSH'd as `developer`.

### Stage 2: developer → root

```bash
sudo -l
```

`easyinstall` was runnable with sudo. GTFOBins documents an exploitation technique for it — followed it and got root.

## Lessons learned

- When you find a `.git` directory exposed, `git-dumper` reconstructs the whole repo from the loose objects.
- To inject a fixed HTTP header for every request, set a match/replace rule in Burp (replace empty header → required header).
- `.phar` is essentially a PHP-aware zip — rename it to any allowed extension (e.g. `.jpeg`) and dereference it via `phar://uploads/xyz/test.jpeg/test`.
- SETUID means a binary executes as its **owner**, not as the invoking user — useful both as an attacker and during defensive review.
