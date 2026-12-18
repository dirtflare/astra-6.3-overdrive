![ASTRA 6.3 OVERDRIVE — Stop babysitting your AI.](assets/overdrive.png)

# ASTRA 6.3 — OVERDRIVE

**Give it the goal. Let it execute. Make it prove it.**

A single Markdown file for GPT-6.3 Astra in Codex. It asks the agent to reproduce bugs, fix them within scope, and show what passed the same check afterward.

**[Get AGENTS.md](https://raw.githubusercontent.com/dirtflare/astra-6.3-overdrive/main/AGENTS.md)** · [Nine task examples](task-prompts.md) · [日本語](README.ja.md) · [MIT](LICENSE)

## Try it in one project

1. Read [AGENTS.md](AGENTS.md). Download the raw file to your project root. If you already have instructions, back them up and merge only the sections you want.
2. Start a new Codex session in that project. Try this read-only prompt.

   > Without editing anything, find the smallest check that would catch a bug in this project. Tell me what input you would use, what result you expect, and what would still be untested.

3. For your next fix, give Codex the symptom and a concrete acceptance test. Review the test results and the diff before shipping.

## One bug, three checks

A checkout charges for one item when the quantity is zero. A patch can fix that case and still break orders where the quantity is omitted. Give the agent both cases plus an ordinary order.

> Fix the checkout calculation. Each item costs 500 cents. Run these three cases before and after the change. Keep the test expectations fixed and report any case you couldn't run.

| Quantity | Expected total | What it checks |
| --- | ---: | --- |
| 0 | 0 cents | The reported bug |
| Omitted | 500 cents | The default quantity |
| 3 | 1,500 cents | Ordinary multiplication |

For visual work, the same idea applies. Reopen the menu at the same viewport width or compare the same frame before and after a cut. [Browse examples for web, 3D, video, performance, and more →](task-prompts.md)

## Choose your setup

- **English** — [AGENTS.md](AGENTS.md) is ready to use. The previous [English filename](AGENTS.en.md) remains available for existing links.
- **Japanese** — Save [AGENTS.ja.md](AGENTS.ja.md) as `AGENTS.md`. [日本語の導入ガイド](README.ja.md)
- **Across projects** — Merge shared preferences into `~/.codex/AGENTS.md`. Check [Codex instruction precedence](https://learn.chatgpt.com/docs/agent-configuration/agents-md) if your project has overrides.
- **Undo** — Remove only the additions and restore your previous instructions.

## Scope and safety

No installer, external plugins, or model changes. These instructions guide behavior. They cannot enforce permissions, bypass safeguards, or raise usage limits. Keep sensitive data out of project instructions and use environment-level access controls.

## Credits

An independent community project informed by [OpenAI's prompting guide](https://developers.openai.com/api/docs/guides/latest-model#gpt-6.3-astra-prompting-best-practices) and [51bodila's verification and evaluation workflows](https://github.com/51bodila/101-percent-of-astra-6.3). Distributed under the [MIT License](LICENSE).
