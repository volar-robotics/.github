---
date: 2026-12-27
trigger: gap
target: CODING.md
resolved: 55ace42edf58c7ed869bf86e4ef762e0a4db372f
---

- **Doing:** auditing a robotics repository whose fixed values were spread over a parameter module, a configuration module and single scripts.
- **Hit:** no rule said where a parameter or a constant lives, and NAMING.md covers "functions, and variables" without naming constants or equation symbols, so the same kind of value appeared as `SCREAMING_SNAKE` in one file and as an equation symbol in another.
- **Did:** converted that repository to one form and proposed exact wording for CODING.md and NAMING.md, which was approved in the conversation.
