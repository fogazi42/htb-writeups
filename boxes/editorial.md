# Editorial

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

SSRF on a cover-image preview endpoint leaked internal API credentials → SSH as `dev` → prod credentials in git history → `su prod` → sudo on a script vulnerable to **CVE-2022-24439** (GitPython argument injection) → root.

## Foothold

- Found an `/upload` page.
- Viewing source revealed **two endpoints**, not just the one used by the visible form.
- `/upload-cover` was vulnerable to SSRF: the *Cover Preview* form accepts a `bookurl` parameter, fetches the URL server-side, and returns a UUID path containing the fetched content.
- The server fetches the URL and saves the response to `/static/uploads/<UUID>`.
- Two requests must be chained: submit the SSRF, then immediately fetch the resulting UUID before the file expires.
- Pointed `bookurl` at `http://127.0.0.1:5000/` and recovered the internal API documentation.
- Then `http://127.0.0.1:5000/api/latest/metadata/messages/authors` returned plaintext credentials.
- SSH'd in as `dev`.

## Lateral Movement (dev → prod)

- Walked the git history and commits in the user's home directory.
- Found credentials for the `prod` user inside an old commit.
- `su` to `prod`.

## Privilege Escalation

- `sudo -l` revealed a script runnable as root that called GitPython unsafely.
- That code path is vulnerable to **CVE-2022-24439** (argument injection through crafted clone URLs).
- Exploited the CVE to gain root.

## Lessons learned

- Check **all** forms on a page, not just the obvious one — view source and read the JS for hidden endpoints.
- Automate UUID fetching when the file expires fast; a manual workflow loses the race.
- Walk git logs and commit diffs thoroughly — credentials get committed and only partially scrubbed.
- Sometimes `curl` isn't the right tool — certain Content-Types make browsers download the file rather than render it, which matters when the SSRF return body has to be parsed.
