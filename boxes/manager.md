# Manager

> **OS:** Windows
> **Difficulty:** [unverified]
> **Status:** Rooted

<!-- TODO: source notes captured techniques but not the full root chain -->

## Lessons learned

- The **Global Catalog** ports (3268 / 3269) only listen on domain controllers — finding them open is an immediate signal you are talking to a DC.
- HTML is static — don't waste time looking for server-side behaviour where there isn't any.
- When null/guest auth is permitted, run an RID brute force:

  ```shell
  netexec smb 10.10.11.236 --shares -u 'guest' -p '' --rid-brute
  ```

- Check whether the discovered user is a **Certificate Authority** in AD — ESC-style cert abuse becomes possible.
- Try `xp_dirtree` on SQL Server — it triggers an outbound SMB call that Responder can capture.
