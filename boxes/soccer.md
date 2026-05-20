# Soccer

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

Default-creds OSINT on the Tiny File Manager login, then a known reverse-shell exploit for TFM 2.4.3. Pivoted via a WebSocket-based SQL injection (with sqlmap) to recover the `player` user's password, then abused `doas` on `dstat` for root.

## Foothold

- Recovered the default Tiny File Manager password through OSINT on the login page.
- Tiny File Manager 2.4.3 has a public reverse-shell exploit — used it for initial code execution.

## Lateral Movement

- Enumerated VHosts and found an additional subdomain.
- The subdomain ran an app with a WebSocket interface vulnerable to **boolean-based SQL injection**.
- sqlmap supports WebSocket transports (`pip install websocket-client` first):

  ```javascript
  sqlmap -u "ws://target:9091" --data '{"id": "1234"}' --dbms mysql --level 5 --risk 3
  ```

- One subtlety: the integer parameter took `or 1=1-- -` (no quotes). Quoted payloads (`' or 1=1-- -`) failed.
- Pulled `player`'s password from the database.

## Privilege Escalation

- `doas` (the BSD sudo replacement) allowed running `dstat` as root.
- Exploited `dstat`'s plugin-loading behaviour — dropping a Python plugin under a path it scans causes it to import and execute the file with the caller's effective privileges → root.

## Lessons learned

- Always check for virtual hosts — a second subdomain held the actual exploitable app on this box.
- Check non-standard ports — the WebSocket app was on a high port not visible from `index.html` alone.
- Begin with default credentials and the software's own documentation; both saved a lot of time here.
- **Integer-typed parameters often inject without quotes** — `or 1=1-- -` succeeded where `' or 1=1-- -` failed.
- sqlmap can speak WebSockets — `pip install websocket-client` then point sqlmap at a `ws://` URL.
- Passwords get reused. Always retry recovered credentials across SSH/su/sudo.
