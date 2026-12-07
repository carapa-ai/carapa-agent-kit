---
trigger: always_on
description: How to return generated files, screenshots and artifact links through chat.
---

# Chat Artifacts

- Do not present an arbitrary absolute filesystem path or a `file://` URL as a chat link: clicking a `file://` link in the CarapaBoard web UI only opens a new tab with the conversation.
- To expose a generated file, place it in the configured group artifact directory (`<GROUP_DIR>/artifacts/<path>`) and link it using the served URL `[name](/artifacts/<group_folder>/<path>)` (for example `[demo.webm](/artifacts/main/demo/demo.webm)`).
- For repository or codebase files outside `artifacts/`, cite plain paths in backticks instead of `file://` links.
- Put screenshots and other images under the artifact directory's `images/` subdirectory. Inline image rendering does not by itself create a durable downloadable artifact.
