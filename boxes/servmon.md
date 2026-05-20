# ServMon

> **OS:** Windows
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

Anonymous FTP leaked operator notes → NVMS-1000 directory traversal read `Passwords.txt` → hydra-sprayed SSH found `nadine`'s password → NSClient++ admin password from `nsclient.ini` → SSH port-forward to bypass localhost binding → script-execution via the NSClient++ API runs as SYSTEM → root.

## Foothold

- Anonymous FTP login allowed.
- `Confidential.txt` (in Nadine's directory) hinted at a `Passwords.txt` on Nathan's Desktop.
- `Notes to do.txt` (in Nathan's directory) confirmed the web app on port 80 is **NVMS-1000** and that **NSClient++** is also installed.
- NVMS-1000 has a public **directory-traversal** vulnerability — used it to read `C:\Users\Nathan\Desktop\Passwords.txt` (7 passwords inside).
- Sprayed the password list against SSH for every known user with hydra → `nadine:L1k3B1gBut7s@W0rk` worked → **user flag**.

## Privilege Escalation

- Read `nsclient.ini` (NSClient++ config) → admin password `ew2x6SsGTxjRwXOT`.
- The NSClient++ web UI was bound to **localhost** only.
- Created an SSH port forward to reach it: `ssh -L 8443:127.0.0.1:8443 nadine@target`.
- Logged into the NSClient++ web API.
- Uploaded `nc.exe`, registered a malicious external script via the API, and triggered it.
- NSClient++ runs as **SYSTEM**, so the spawned reverse shell was SYSTEM → **root flag**.

## Lessons learned

- Always recurse into FTP directories — text files alone gave away the entire attack path on this box.
- Check for known CVEs on any identified web app — the NVMS-1000 traversal was public.
- Spray every password you find across every user **and** every service — password reuse is constant.
- Config files (`nsclient.ini` here) regularly hold plaintext credentials. Read them.
- SSH port forwarding bypasses localhost-only restrictions trivially.
- Services running as SYSTEM are instant privesc if you can drive them to execute code.
- When a web UI is unreliable over a tunnel, talk to the REST API directly.
