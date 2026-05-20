# Sau

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

Pivoted through an open admin port (55555) to forward traffic to a filtered port 80, exploited **Maltrail RCE** on `/login`, then escaped a `systemctl status` pager to root via `!sh`.

## Recon

After running nmap, port **80** was filtered, but port **55555** had a service listening.

## Foothold

The web interface on 55555 exposed a "Settings" panel with the option to forward traffic to the filtered port 80. Enabling it surfaced the application running behind the firewall.

That application was **Maltrail**, which has a public RCE. The injection point is the `/login` endpoint — specifically, `subprocess.check_output` in `mailtrail/core/http.py` shells out using the `username` parameter without sanitisation, so a crafted `username` value runs arbitrary commands.

Exploiting it produced initial user access.

## Privilege Escalation

`sudo -l` showed that the user could run `systemctl status trail.service` as root. `systemctl status` paginates its output through `less`, and the version installed here allowed escape-to-shell — entering `!sh` from inside the pager dropped a root shell.

## Lessons learned

- Always check non-standard high ports — port 55555 looked unusual but turned out to be the entire foothold.
- When a tool paginates output through `less`, old `less` versions let you spawn shells with `!sh`. Always check `less --version` on a sudo-runnable command.
- Reading the **exploit explanation**, not just the payload, matters — Maltrail's RCE only triggers on `/login`, which you'd miss copying a one-liner blindly.
