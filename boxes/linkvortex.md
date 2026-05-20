# LinkVortex

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

`dev` VHost leaked a `.git` repo → credentials → Ghost arbitrary file read (CVE-2023-40028) → sudo-able cleanup script with a `CHECK_CONTENT` env var injection → root.

## Foothold

- Found a development VHost.
- Used **git-dumper** to dump the exposed `.git` repo and pull credentials.
- The Ghost CMS instance was vulnerable to **CVE-2023-40028** (arbitrary file read).
- Used the file-read primitive to retrieve the production config file referenced inside the Ghost Docker setup.

## Privilege Escalation

`sudo -l` showed:

```
/usr/bin/bash /opt/ghost/clean_symlink.sh *.png
```

The script contains `if $CHECK_CONTENT; then` — i.e. it evaluates the value of the `CHECK_CONTENT` environment variable **as a command**. That's a textbook command-injection sink for any env var the user controls.

```bash
export CHECK_CONTENT='chmod u+s /bin/bash'
sudo /usr/bin/bash /opt/ghost/clean_symlink.sh exploit.png
/bin/bash -p
```

`bash` is now SUID-root → root shell.

## Lessons learned

- When a "working" public exploit appears to misbehave, verify the version matches **exactly** or try a different fork/branch of the same exploit — small version drift breaks PoCs.
- Inspect every sudo-able script: a bare `if $VAR; then` (no quotes, no comparison operator) is shell-script command injection in disguise.
