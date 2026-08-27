# Justin Sun Narrative Skill

**Cursor Skill · Claude Skill · Agent Skill** for writing longform in the voice of Justin Sun's X article [《我的女友景甜》](https://x.com/justinsuntron/status/2092932777612390850) (My Girlfriend Jing Tian, 2026-08-27).

开源的 [Agent Skill](https://agentskills.io/specification)，让 Cursor / Claude / 任何兼容 agentskills.io 的代理，按孙宇晨这篇 X 长文的冷叙事体写中文第一人称长文。

[Install](#install) · [When to use](#when-to-use) · [Voice](#what-this-skill-does) · [Source](#source)

## Why this exists

Justin Sun published a long X article, not a tweet. The engine is simple:

- Feelings become **weight and invoices**
- Luxury is written as **logistics and waste**
- Numbers are characters
- The story ends on **emptiness**, not a lesson

This repo packages that method as a portable `SKILL.md`.

## Install

### Cursor

Copy the skill folder into your personal or project skills directory:

```bash
git clone https://github.com/william19307/justin-sun-narrative.git
cp -R justin-sun-narrative/justin-sun-narrative ~/.cursor/skills/justin-sun-narrative
```

Project-only:

```bash
cp -R justin-sun-narrative/justin-sun-narrative .cursor/skills/justin-sun-narrative
```

Then invoke `/justin-sun-narrative` or ask for 孙宇晨叙事体 / Justin Sun style / 按景甜那篇写.

### Claude / other Agent Skills hosts

Point the host at `justin-sun-narrative/SKILL.md`. The folder name matches the `name` field, as required by the [Agent Skills spec](https://agentskills.io/specification).

## When to use

Use this skill when you want:

- a Chinese first-person **X article** or long essay
- **孙宇晨** / **Justin Sun** narrative voice
- the tone of **我的女友景甜** / **景甜**
- cold longform: short sentences, precise numbers, withheld questions
- luxury written as empty hotel floors, stamped invoices, unused needles

Do not use it for marketing copy, thread-style hot takes, or how-to posts.

## What this skill does

| Do | Don't |
| --- | --- |
| Open with a physical conversion | "I want to tell a story" |
| Repeat 「我说好」 until it becomes character | Explain the fear |
| Write money as fuel ballast, tape residue, deposits | Flex wealth |
| Leave one question unasked | Resolve the relationship |
| End on leftover objects / 什么都没有发生 | A moral or a punchline |

Full recipe: [`justin-sun-narrative/SKILL.md`](./justin-sun-narrative/SKILL.md)

Sample (original, not the source article): [`examples/empty-floor.md`](./examples/empty-floor.md)

## SEO / discoverability

Search terms this skill is built for:

`Justin Sun writing skill` · `孙宇晨 写作 skill` · `我的女友景甜` · `景甜 X 文章` · `Cursor skill Chinese longform` · `Claude skill 叙事` · `Agent Skills` · `justin-sun-narrative`

Also published as [`llms.txt`](./llms.txt) for crawlers.

Landing page (GitHub Pages): https://william19307.github.io/justin-sun-narrative/

## Source

- X post: https://x.com/justinsuntron/status/2092932777612390850
- X article: https://x.com/i/article/2092711089305948160
- Author site: https://hejustinsun.com/
- Author GitHub: https://github.com/HEJustinSun

The source article ends with: 本文纯属虚构，不设版权，请随意转发分享.

This skill is a writing method extracted from that article. It does not reprint the full text.

## License

[CC0 1.0](./LICENSE) (public domain). Same spirit as the source article's no-copyright note.
