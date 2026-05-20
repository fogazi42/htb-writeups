# Dog

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

Exposed `.git` plus a `/files` directory leaked credentials → authenticated RCE CVE on the app → SSH via password reuse → sudo `bee eval` from inside the Backdrop CMS webroot for root.

## Foothold

- Found a `.git` directory and a `/files` listing on the web server.
- Recovered a user/password pair from those resources; the same password was reused elsewhere.
- Used a public authenticated-RCE CVE for the application to obtain a shell.
- The same password let me move laterally to the system users `tiffany` and `john`.

## Privilege Escalation

`sudo -l` showed that `johncusack` could run `/usr/local/bin/bee` as root.

- `bee` is the **Backdrop CMS** CLI.
- `bee eval` runs arbitrary PHP — but it only works once a Backdrop site is bootstrapped, so it has to be invoked from inside a Backdrop webroot.

```bash
cd /var/www/html
sudo /usr/local/bin/bee eval 'system("cat /root/root.txt");'
```

Root flag.

## Lessons learned

- Password reuse is critical — the same string opened a SQL login, `tiffany`, and `john` on this box.
- When a sudo binary "doesn't work" out-of-the-box, check whether it has working-directory or environment prerequisites (Backdrop `bee` needs to be inside the site).
