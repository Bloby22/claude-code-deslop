# code-deslop

A Claude Code plugin that makes Claude write plain, direct text instead of typical AI prose.

It removes filler openers and closers, inflated vocabulary ("delve", "leverage", "seamless"), reflexive triplets, dramatic em dashes, and unnecessary headers and bullets. It leaves meaning, facts, and technical details alone.

## Before and after

Before:
> Great question! It's worth noting that Docker plays a crucial role in modern development workflows. In this comprehensive guide, we'll delve into how you can leverage containers to seamlessly streamline your deployments.

After:
> Docker packages an app and its dependencies into a container that runs the same on any machine. That removes the "works on my laptop" problem and makes deployments repeatable.

## Install

In Claude Code:

```
/plugin marketplace add Bloby22/code-deslop
/plugin install code-deslop@code-deslop-marketplace
```

To try it locally before publishing:

```
/plugin marketplace add ./path/to/code-deslop
```

## Usage

**Automatically.** The `code-deslop` skill loads when Claude writes or edits text for people: commit messages, PR descriptions, documentation, emails, code comments, replies.

**On demand.** Rewrite pasted text or a file:

```
/code-deslop:humanize <text or path/to/file.md>
```

For a file path, Claude edits the file in place. For pasted text, it returns only the rewritten version.

## Customize

The skill works best when it reflects what annoys you in real output. Open `skills/code-deslop/SKILL.md` and:

- add phrases you keep seeing to the avoid lists
- add your own before/after pairs, since concrete examples steer the model better than abstract rules
- adjust the register rules for your context (terse commit messages, formal client emails, and so on)

The rules are written in English but apply to other languages too. For a language-specific version, add a section with that language's common filler and calques.

## Limitations

This is a style guide for a language model, not a filter. It reduces AI-sounding patterns but does not guarantee their absence, and it does not make text undetectable by AI detectors. Review important text yourself.

## Contributing

Issues and pull requests are welcome. The most useful contribution is a real example: a sentence that slipped through, and what it should have been.

## License

MIT
