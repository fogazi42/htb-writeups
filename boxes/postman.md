# Postman

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

Unauthenticated Redis (6379) → write SSH `authorized_keys` → shell as `redis` → cracked private key in `/opt/id_rsa.bak` → `su Matt` → Webmin 1.910 RCE (CVE-2019-12840) → root.

## Recon

```
Port 10000 : Webmin 1.910
Port 6379  : Redis 4.0.9 (unauthenticated)
```

## Foothold (Redis SSH key injection)

Redis was reachable with no authentication, so I dropped my SSH key directly into the `redis` user's `authorized_keys` via Redis's persistence mechanism.

```
# Generate a keypair locally
# Connect to Redis
CONFIG SET dir /var/lib/redis/.ssh
CONFIG SET dbfilename authorized_keys
# SET a key whose value is my SSH public key
# SAVE -> writes authorized_keys to disk
```

SSH'd in as `redis`.

## Lateral Movement (redis → Matt)

- Found `/opt/id_rsa.bak` — an encrypted SSH private key.
- Extracted the passphrase with john (`ssh2john` first): `computer2008`.
- SSH was blocked for Matt directly, so used `su Matt` with the same password.

## Privilege Escalation (Matt → root)

- Logged into Webmin as `Matt:computer2008`.
- Exploited **CVE-2019-12840** (Webmin Package Updates RCE) for a root shell.

## Lessons learned

- **Always run a full-port nmap scan.** Webmin on 10000 and Redis on 6379 are both off the default top-1000 list on many setups.
- Unauthenticated Redis is one of the most reliable internet-exposed footholds in the wild — the `CONFIG SET dir` / `dbfilename` trick is canonical.
- Always run `ssh2john` on private keys you find lying around — they're usually passphrase-protected with crackable passwords.
