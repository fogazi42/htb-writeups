# BoardLight

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

Default creds on Dolibarr 17.0.0 → RCE via CVE-2023-30253 → password reuse for SSH as `larissa` → SUID Enlightenment (CVE-2022-37706) → root.

## Foothold

- Enumeration identified **Dolibarr 17.0.0**.
- Default credentials `admin:admin` worked.
- **CVE-2023-30253** in the Dolibarr Website module allowed RCE.
- Got a shell as `www-data`.

## Lateral Movement

- Found a Dolibarr config file containing the database password: `serverfun2$2023!!`.
- Password reuse: the same password worked for SSH as user `larissa`.

## Privilege Escalation

- SUID enumeration revealed **Enlightenment 0.23.1** with SUID set.
- Exploited **CVE-2022-37706** for a root shell.

## Lessons learned

- Always inspect application config files — DB passwords leaked here led directly to lateral movement.
- Password reuse between app, DB, and OS users is extremely common — try the same credential everywhere.
- Old desktop-environment binaries with SUID set are a recurring root path on Linux CTFs — enumerate SUID early.
