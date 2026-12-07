---
trigger: always_on
description: The api-relay masks secret-looking values as [REDACTED] in everything the model sees; how to treat and check masked values.
---

# Masked Values ([REDACTED])

- The api-relay masks secret-looking values in every model request: tool output, file reads, diffs, logs and your own earlier messages. It masks an assignment `NAME=value` whose upper-case name contains PASSWORD, PASSWD, SECRET, TOKEN, API_KEY, PRIVATE_KEY, CREDENTIAL or AUTH, `?token=` / `--password=` style arguments, known key formats and database URLs. Short non-secrets are masked too (a worker number, `0`, a socket path).
- The file, command or output still holds the real value; only your view shows `[REDACTED]`. It is not content.
- Never write `[REDACTED]` into a file, commit message, card or command. Never report it as a bug, and never raise a review or testing issue about it. When you rerun or copy an earlier command or line that shows it, rewrite that part from the source or the card, not from your view.
- To check a masked value without revealing it, compare it against the value you expect: `grep -c 'NAME=expected' file`, `git diff --quiet -- file` (unchanged), or the value's length (`awk -F= '/^NAME=/{print length($2)}' file`). Do not transform output to unmask it.
