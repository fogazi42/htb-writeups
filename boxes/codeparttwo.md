# CodePartTwo

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

js2py sandbox escape (CVE-2024-28397) for initial RCE → MD5 hashes from SQLite to pivot to user `marco` → malicious `npbackup-cli` config under sudo for root.

## Foothold

- Identified `js2py 0.74` in `requirements.txt`.
- `js2py`'s sandbox uses `disable_pyimport()` to block Python imports, but the protection was bypassable.
- Located **CVE-2024-28397** via `searchsploit js2py`.
- Read the public GitHub PoC, ported its ES6 syntax to ES5 (because js2py 0.74 doesn't fully implement ES6), and executed it for RCE.

## Lateral Movement (→ marco)

- Extracted MD5 password hashes from the application's SQLite database.
- Cracked them and reused the credentials to access the user `marco`.

## Privilege Escalation

- `sudo -l` showed sudo permissions over `npbackup-cli`.
- Built a malicious `npbackup-cli` config file that runs an attacker-controlled command, then executed `npbackup-cli` with that config under sudo for a root shell.

## Lessons learned

- `eval()` in **any** language is a sink worth searching for first — js2py's whole purpose is to evaluate JavaScript inside a Python interpreter, which makes it inherently risky.
- **One hour of CVE research saves three hours of trial and error.** The PoC chain here was: see version → searchsploit → read GitHub PoC → convert ES6 → ES5 → test → shell.
- When porting a published exploit, mind syntax compatibility (ES6 features that js2py 0.74 doesn't support, Python 2 vs 3 idioms, etc.).
