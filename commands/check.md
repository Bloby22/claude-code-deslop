---
description: Audit text for AI phrasing and list the problems without rewriting
argument-hint: [text or file path]
allowed-tools: Read
---

Use the `code-deslop` skill to review: $ARGUMENTS

If the argument is a file path, read the file. Do not modify anything.

List each problem with the exact quote and a one-line fix:
- filler openers and closers
- inflated vocabulary
- reflexive triplets, contrast framing, dramatic em dashes
- vague claims without specifics
- unnecessary headers, bullets, bold

End with one line: a verdict of clean, minor issues, or needs rewrite.
If the text has no problems, say so in one sentence.
