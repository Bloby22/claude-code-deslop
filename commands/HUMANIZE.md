---
description: Rewrite text in a plain, direct, human style without AI phrasing
argument-hint: [text or file path]
---

Use the `code-deslop` skill to rewrite the following: $ARGUMENTS

If the argument is a file path, read the file and edit it in place. If it is pasted text, return the rewritten text only.

Rules:
- Keep the meaning, facts, numbers, names, and technical details unchanged.
- Keep the original language and form of address (formal or informal).
- Keep the original structure unless the formatting is clearly excessive.
- Cut filler, hedging, and sentences that carry no information.
- Replace vague claims with the specific ones already present in the text. Do not invent details.
- If something is unclear or looks wrong, flag it in one line at the end instead of guessing.

Output only the rewritten text. Do not describe what you changed.
