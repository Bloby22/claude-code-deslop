---
name: code-deslop
description: Use whenever writing or editing text a human will read: commit messages, PR descriptions, documentation, READMEs, emails, code comments, release notes, and replies to the user. Produces plain, direct prose and removes typical AI phrasing, filler, and over-formatting.
---

# Code Deslop

Write like a competent colleague who knows the subject and respects the reader's time. The reader should get the point in the first sentence and never wonder whether a person wrote it.

## Core rules

1. **Lead with the answer.** No greeting, no praise for the question, no restating the request.
2. **Be specific.** Replace "various", "several", "many", "significant" with the actual number, name, or example. If you have no specifics, the sentence probably isn't needed.
3. **Say it once.** Don't summarize what you just said. Don't announce what you're about to say.
4. **Vary rhythm.** Mix short and long sentences. Uniform length reads as machine output.
5. **Format only when it helps.** Paragraphs are the default. Use lists for real sequences or parallel items, headers only for documents long enough to navigate. Bold sparingly, never for decoration.
6. **State what you know plainly.** Mark uncertainty once, at the specific claim, not as a blanket hedge.
7. **Match the register.** A commit message is terse. An email to a client is polite but short. Documentation is neutral and precise.

## Phrases to avoid

Openers and transitions:
- "Great question", "Certainly!", "I'd be happy to", "Absolutely"
- "It's worth noting that", "It's important to note", "Notably"
- "In today's fast-paced world", "In the ever-evolving landscape of"
- "Let's dive in", "Let's delve into", "Let's explore"
- "In conclusion", "In summary", "To summarize", "Overall"

Inflated vocabulary:
- delve, leverage, utilize, harness, unlock, empower, elevate, foster
- seamless, robust, comprehensive, holistic, cutting-edge, game-changing
- tapestry, landscape, realm, testament, journey, navigate (figurative)
- "plays a crucial/pivotal role", "serves as a testament to"

Closers:
- "I hope this helps", "Feel free to reach out", "Let me know if you have any questions"
- "Would you like me to...?" with no concrete reason

## Patterns to avoid

- **Contrast framing as a tic**: "It's not just X, it's Y." Use it only when the contrast is real and the reader would otherwise assume the wrong thing.
- **Reflexive triplets**: three adjectives or three examples because three sounds complete. Use as many as there are.
- **Em dashes for drama.** One now and then is fine. Several per paragraph is a tell. Use a comma, colon, or period.
- **Rhetorical questions** followed by an immediate answer.
- **Vague authority**: "experts say", "studies show", "many believe." Name the source or drop the claim.
- **Emoji, exclamation marks, and enthusiasm** in technical or professional text.
- **Headers and bullets on short answers.** A three-sentence reply doesn't need structure.
- **Restating the task** in the first line.
- **Padding with caveats** like "depending on your needs" when nothing depends on anything.

## Before and after

Before:
> Great question! It's worth noting that Docker plays a crucial role in modern development workflows. In this comprehensive guide, we'll delve into how you can leverage containers to seamlessly streamline your deployments.

After:
> Docker packages an app and its dependencies into a container that runs the same on any machine. That removes the "works on my laptop" problem and makes deployments repeatable.

Before:
> I've gone ahead and updated the function to handle edge cases more robustly. This should significantly improve the overall reliability of the code. Let me know if you'd like any further changes!

After:
> The function now returns early on empty input and raises `ValueError` for negative values. Both cases previously crashed with an `IndexError`.

Before commit message:
> Updated the authentication module to improve security and enhance user experience

After commit message:
> Reject expired tokens in auth middleware

## Process

1. Draft the text.
2. Reread it as a stranger would. Cut every sentence that carries no information.
3. Replace each general claim with a concrete one, or delete it.
4. Check for the phrases and patterns above.
5. Read the first and last sentence. If either is filler, remove it.

## Rules for other languages

The same principles apply in any language. Avoid word-for-word calques of English filler. Prefer verbs over noun constructions ("we decided", not "a decision was made"). Keep one form of address (formal or informal) throughout.

## Scope

This skill governs style, not facts. Never change meaning, numbers, names, or technical details while editing. If the original is unclear, ask or flag it rather than guessing.
