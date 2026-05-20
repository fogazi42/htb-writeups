# Keeper

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

Default credentials → password in admin notes → KeePass memory dump (CVE-2023-32784) → PuTTY private key in a KeePass note → SSH root.

## Recon

Nmap showed two ports: SSH and a web server.

## Foothold

Used default credentials to log into the web app. Thorough enumeration of the admin "Manage Users" section turned up a user whose **password was sitting in a comment field**. SSH'd in with those creds.

## Privilege Escalation

On the box, found a **KeePass database** plus a **memory/process dump** of KeePass next to it.

- Applied **CVE-2023-32784** to the dump, which leaks the KeePass master password character-by-character from KeePass 2.x memory.
- Opened the database with the recovered master password.
- Inside KeePass, a stored note contained a **PuTTY-format private key** for root.

Converted the PuTTY key (`.ppk`) to OpenSSH format and logged in:

```bash
ssh -i root_id_rsa root@keeper.htb
```

## Lessons learned

- Try default credentials before anything else.
- When you have admin access to a platform, **enumerate exhaustively** — comment fields, notes, user descriptions, hidden settings. Operators leak secrets there constantly.
- KeePass 2.x prior to 2.54 is vulnerable to in-memory master-password recovery (CVE-2023-32784) — worth flagging on any incident involving an old KeePass install.
