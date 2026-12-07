---
trigger: always_on
description: CHANGELOG.md is written only when preparing a release, never in task branches or task cards.
---

# Changelog

- Do not edit `CHANGELOG.md` (or `CHANGES.md`, release notes) in a task branch, and do not ask for a changelog entry in a task card or a review. Parallel tasks that merge later all edit the same `[Unreleased]` block and conflict.
- Reviewers do not reject a change for a missing changelog entry.
- The changelog is updated only by a release task or when the user explicitly asks: write the new version's entries from the merged commit messages since the last release tag (`git log <last-tag>..HEAD`), then tag.
- Write commit messages that can serve as changelog lines: a `feat:`/`fix:`/`docs:` prefix and a summary of the user-visible change.
