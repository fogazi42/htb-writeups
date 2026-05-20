# MetaTwo

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

WordPress box rooted by exploiting a vulnerable plugin to read DB credentials, cracking the admin hash, and pivoting through reused credentials.

## Foothold

Targeted a known-vulnerable WordPress plugin — `wpscan.com` already publishes ready-to-go payloads for plugin CVEs, which made identification fast.

Extracted hashed credentials from the WordPress users table:

```
admin     admin@metapress.htb    $P$BGrGrgf2wToBS79i07Rk9sN4Fzk.TV
manager   manager@metapress.htb  $P$B4aNM28N0E.tMy/JIcnVMZbGcU16Q70
```

The `manager` hash cracked to `partylikearockstar`.

## Privilege Escalation

Found mail-server credentials embedded in a config file:

```
jnelson@metapress.htb
$mail->Password = "Cb4_JmWM8zUZWMu@Ys";
```

<!-- TODO: source notes do not document the final root step -->

## Lessons learned

- `wpscan.com` has ready-made payloads for many known-vulnerable WordPress plugins — check it before writing one from scratch.
- When decoding base64 blobs, also check whether the result is zlib-compressed before assuming it's the final payload.
