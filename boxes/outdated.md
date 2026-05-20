# Outdated

> **OS:** Windows
> **Difficulty:** [unverified]
> **Status:** Rooted

<!-- TODO: source notes captured techniques but not the full root chain -->

## Lessons learned

- Anonymous SMB enumeration with `crackmapexec` (`cme`) is still one of the fastest ways to map shares on a fresh target:

  ```shell
  cme smb 10.10.11.175 -u 'sdfsd' -p '' --shares
  ```

- `swaks` is the go-to CLI for crafting test emails when an attack chain requires phishing or SMTP-based exploitation.
