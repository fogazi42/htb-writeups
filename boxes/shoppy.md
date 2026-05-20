# Shoppy

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

<!-- TODO: source notes captured techniques but not the full root chain -->

## Lessons learned

- `gobuster` is much more useful with `--append-domain` when probing virtual hosts.
- The classic NoSQL injection payload is `admin' || '' === '` — it turns the auth check into `this.username === 'admin' || '' === '' && this.password === 'value'`.
- `strings` supports different encodings via flags like `-e l` (little-endian 16-bit) — handy when looking for UTF-16 strings.
- During Linux privesc, always run `id` first to see your group memberships; sudo rules and group-based file permissions hinge on them.
- `Cannot GET /Path` in a response is a strong hint that the app is Node.js (Express) — adjust your tooling accordingly.
- When sending payloads to a NoSQL-backed endpoint, switch the request body from URL-encoded to JSON — it changes how the input is parsed.
- Try overloading password-prompt fields with long strings — older password managers and CLIs sometimes mishandle the buffer.
