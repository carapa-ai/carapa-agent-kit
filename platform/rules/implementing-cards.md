---
trigger: always_on
description: When implementing a board card, deliver every requirement as written and keep check-then-write changes atomic; a requirement you cannot meet goes to the task's Question path, not a substitute.
---

# Implementing Cards

- Implement each requirement and acceptance bullet of the card as written. Do not replace it with your own design, narrow it, grant yourself an exception, or meet it only on paper (a hook no caller sets, a default that leaves the feature off, a named branch left out). If a bullet is wrong or cannot be met, stop and ask through the task's Question path (comment, then move to Question) and say why, instead of shipping a substitute.
- When code checks state and then changes it (uniqueness, status, balance, quota, a lock flag), read, check and write inside one transaction or lock. Run side effects such as mail, files or external calls only after the write is committed (or make them safe to repeat), and check the write's result (affected rows, return value) before reporting success.
