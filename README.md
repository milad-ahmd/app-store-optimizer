> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/app-store-optimizer)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/app-store-optimizer/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 📱 app-store-optimizer

**App Store and Google Play ASO: keywords, titles, screenshot captions, review replies, A/B tests. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/app-store-optimizer)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/app-store-optimizer?style=social)](https://github.com/milad-ahmd/app-store-optimizer)
![Category](https://img.shields.io/badge/category-Growth-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/app-store-optimizer/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- app-store-optimizer
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/app-store-optimizer /tmp/app-store-optimizer
mkdir -p ~/.claude/skills && cp -r /tmp/app-store-optimizer/skills/app-store-optimizer ~/.claude/skills/
```

**Per project:** copy `skills/app-store-optimizer` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/app-store-optimizer/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Optimize my App Store listing
Write Google Play short descriptions for my app
```

The full workflow, rules and output format are in [`SKILL.md`](skills/app-store-optimizer/SKILL.md).

## 🔎 Sample output

`copy_limits.py` is plain Python 3 with no dependencies. Real output on two Google Play title options and a short description:

```text
$ python3 copy_limits.py listing.txt

OK      29/30   google-play.title              Budget Planner: Money Tracker
OVER    36/30   google-play.title              Budget Planner & Expense Tracker App
OK      68/80   google-play.short-description  Track spending, plan a monthly budget and see where your ...
OK     146/4000 google-play.full-description   Plan a monthly budget in two minutes and see where every ...
4 item(s), 1 over a limit, 0 rule error(s)
```

fastlane's `metadata/android/<locale>/` files map straight to these headers, so every locale can be checked at once. Apple's fields are not checked (their help pages could not be verified), and the skill says so.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
