# Busqueda

> **OS:** Linux
> **Difficulty:** [unverified]
> **Status:** Rooted

## TL;DR

Python `eval()` on user-controlled input — abused via the `format()` side-effect to execute arbitrary code.

## Foothold

The web app builds and evaluates a Python expression from user input:

```python
url = eval(
    f"Engine.{engine}.search('{query}', copy_url={copy}, open_web={open})"
)
```

The combination of `eval()` and f-string interpolation is the worst case:

- User input is spliced directly into executable code.
- Method chaining (`.format(...)`) lets the attacker run additional code as a side effect.
- No input validation.

### Why `format()` is the key

`format()` is technically a string method, but Python **always evaluates the arguments first** before doing any formatting:

```python
some_string.format(some_expression)
```

`some_expression` runs whether or not the eventual string-formatting succeeds. The attacker doesn't care about the string result — they care that calling `format()` forced the engine to evaluate their payload first.

<!-- TODO: source notes do not document the privilege escalation step -->

## Lessons learned

- Any `eval()` (in any language) on user-controlled input is critical — search the source first.
- `format()` is a useful pivot when an `eval()` sink looks read-only — its argument is always evaluated.
