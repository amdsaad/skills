# Skills

[![Website](https://img.shields.io/badge/website-amdsaad.com-0a66c2)](https://amdsaad.com) [![GitHub](https://img.shields.io/badge/github-amdsaad-181717?logo=github)](https://github.com/amdsaad)

Public agent skills by [amdsaad](https://amdsaad.com). They work with Claude Code, Codex, Cursor, OpenCode and other agents supported by the [`skills` CLI](https://github.com/vercel-labs/skills).

## Install

```bash
# See what's available
npx skills add amdsaad/skills --list

# Install one skill
npx skills add amdsaad/skills --skill focus-anchor

# Install everything
npx skills add amdsaad/skills --skill '*'
```

## Available skills

| Skill | What it does |
|---|---|
| [focus-anchor](skills/focus-anchor/SKILL.md) | Keeps a conversation tied to its main goal without getting in the way. It shows a one-line goal, alerts you in one line only when the chat really drifts, and runs drift reviews on request. Reviews can be saved to an optional journal (a private GitHub repo, a folder on your computer, or a block you copy and keep), which feeds a dashboard and a personal profile that learns your drift patterns over time. |

### focus-anchor: quick start

1. Install it with the command above.
2. Start a chat with `/focus-anchor` followed by your topic. You'll see a one-line goal and then the answer, with no setup.
3. At any point, say **"checkpoint"** to see where you are, or **"drift review"** to get a review and a journal entry.
4. You can paste a transcript from another AI (Grok, ChatGPT, …) and ask for a drift review. It gets logged with that tool as the source.
5. After every 5 reviews, the agent suggests updates to your `profile.md` and commits them only after you approve.

Requirements: none. The journal is optional, and you choose where it lives at your first drift review:

| Storage | Needs | Good for |
|---|---|---|
| Private GitHub repo (`<you>/drift-journal`) | GitHub access from your agent (`gh` CLI or git) | Using several machines or agents |
| Local folder (`~/drift-journal/`) | An agent running on your computer (e.g. Claude Code) | No account, everything stays local |
| Copy-paste | Nothing | ChatGPT, Grok or any chat without file access: keep the block and paste it back next time |

## Repo layout

```
skills/
└── <skill-name>/
    └── SKILL.md
```

To add a skill, create `skills/<skill-name>/SKILL.md` with `name` and `description` in the frontmatter.

## Author

Made by **amdsaad**. For more projects and writing, visit **[amdsaad.com](https://amdsaad.com)**.
