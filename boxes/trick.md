# Trick

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

<!-- TODO: source notes captured techniques but not the full root chain -->

## Lessons learned

- When DNS (port 53) is open, try a reverse lookup against the target IP — VHosts often fall out of it:

  ```shell
  dig @10.10.11.166 -x 10.10.11.166
  ```

- The canonical first SQL injection probe stays simple: `admin' or 1=1-- -`.
- A URL parameter named `page=` is a strong LFI smell — test for path traversal early.
- `/proc/self/cmdline` reveals which user the vulnerable process is running as, which is gold during LFI triage.
