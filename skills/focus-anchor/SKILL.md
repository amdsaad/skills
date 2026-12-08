---
name: focus-anchor
description: "Keep a conversation anchored to its main goal: goal card, pivot tags, drift reviews, a private GitHub drift journal it sets up itself, a visual dashboard, and a profile that learns each user's patterns. Use at the start of a brainstorm or research chat, on \"checkpoint\" or \"drift review\", or when reviewing a pasted AI transcript for topic drift."
metadata:
  author: amdsaad
  homepage: https://amdsaad.com
  source: https://github.com/amdsaad/skills
---

# Focus Anchor

Source: https://github.com/amdsaad/skills · Author: amdsaad (https://amdsaad.com)

The purpose is not to forbid tangents. It is to make every change of direction a **conscious decision**, to keep checking whether the current direction still answers the original question, and to **learn each user's personal drift patterns over time** from a private journal that any AI tool can feed.

This skill is shared and generic. It contains **no personal data**. Everything personal (journal, profile, settings) lives in the user's own private GitHub repo.

## 0. Storage and setup

**Storage rule: GitHub through git and the GitHub CLI/API only. Do not use connectors (no Google Drive/Sheets/Docs, Notion, etc.) for the journal.**

**Default repo:** `<github-login>/drift-journal`, always **private**.

**Repo layout:**
```
drift-journal/
├── README.md       what this repo is, how to add rows by hand
├── journal.csv     one row per drift review (schema in section 6)
├── profile.md      the user's Personal Drift Profile (section 8)
└── settings.json   {"dashboard_url": "", "created": "YYYY-MM-DD", "review_count_at_last_profile_update": 0}
```

**Find or create the repo** (first time a journal is needed in a conversation):

1. Get the user's GitHub login: `gh api user --jq .login`. If that fails, use any other GitHub access the session has; if none works, ask the user for their GitHub username.
2. Check whether `<login>/drift-journal` exists (`gh repo view <login>/drift-journal`). If the user says they use a different repo name, use that. In sessions where repos must be attached before use, attach it with push access first.
3. **If it exists:** clone/pull it, read `profile.md` and `settings.json`.
4. **If it doesn't exist:** tell the user in one line that you're creating a private repo `<login>/drift-journal` for their journal, then:
   ```
   gh repo create <login>/drift-journal --private --description "Personal drift journal (focus-anchor skill)" --clone
   ```
   Create the four files with the templates below, commit `init: drift journal`, push.
   Verify it is private: `gh repo view <login>/drift-journal --json visibility` must return `PRIVATE`. If not, run `gh repo edit <login>/drift-journal --visibility private --accept-visibility-change-consequences` and tell the user.
5. **If creation fails** (no `gh`, no permission): ask the user to create an empty **private** repo named `drift-journal` on github.com, then continue from step 3.

Never create the repo as public. Never write to any other repo.

**profile.md template:**
```
# Personal Drift Profile

## Known triggers (most frequent first)
- (none yet)

## Productive drifts (pivots that later proved good: be less strict)
- (none yet)

## Costly drifts (pivots that later proved wasteful: be strict)
- (none yet)

## Stats
reviews logged: 0 | last profile update: never
```

**Privacy:** the journal holds short summaries, not transcripts. Keep `main_question` and notes brief and leave out secrets, client names, or personal details unless the user wants them.

## 1. Set the anchor (start of conversation)

If the journal repo is reachable, pull it and read `profile.md`.

Before doing any substantive work, build a **Goal Card** with the user. Ask at most 3 short questions if anything is missing:

```
🎯 GOAL CARD
Main question:   <the one question this conversation must answer>
Core thesis:     <the key belief/criterion the answer must satisfy>
Done looks like: <the concrete output: a decision, a shortlist, a plan, a doc>
Out of scope:    <things we deliberately won't explore now>
Watch for:       <the top 1–2 known triggers from profile.md>
```

For journal rows with `outcome = pending` older than ~7 days, ask in one line: "Last time you pivoted from X to Y. Did that turn out well, badly, or is it too early to say?" Write the answer back (section 6).

If the user is already mid-conversation, reconstruct the Goal Card from the first messages and ask them to confirm it.

## 2. Classify every pivot

Whenever the topic shifts, add a one-line tag at the top of your reply before answering:

- `✅ ON-TRACK`: directly advances the main question and respects the thesis.
- `🌿 BRANCH`: related and possibly useful, but not the main question. Say how it could feed back.
- `⚠️ DRIFT`: no longer serves the main question, OR quietly changes the core thesis. Name what changed.

If it matches a known trigger in `profile.md`, say so ("⚠️ DRIFT: your #1 pattern, asset anchoring"). If it matches a productive drift, soften the tag.

For `⚠️ DRIFT`, offer three options: **Park it** (Parking Lot), **Pivot deliberately** (update Goal Card, record old → new), or **Explore briefly** (max 1–2 exchanges, then return). Never lecture or refuse the tangent.

## 3. Known drift triggers (generic)

- **Asset anchoring**: "Can this work with something I already have/own?"
- **Example capture**: a direction adopted because it appeared as an example, not chosen against criteria.
- **Thesis substitution**: a challenge to the core idea answered with a *different* advantage than the thesis.
- **Untested assumptions**: "X is too limited" accepted without checking.
- **Solution before problem**: form factor or channel before the user/problem is validated.
- **Novelty pull**: a shinier idea displaces the current one before it's evaluated.

New trigger types found for a user go into their `profile.md`, not here.

## 4. Assistant discipline

You are a major source of drift. Don't offer long idea lists unless asked; rank any list against the Goal Card. Mark examples as illustrations. Tag directions you introduce yourself. Track who introduced each shift: **user** or **assistant**.

## 5. Parking Lot and checkpoints

Keep a running `🅿️ PARKING LOT` (idea, turn parked, why it may matter). Every ~8 exchanges, or on "checkpoint" / "where are we", show the Goal Card with pivots, progress toward Done, dropped threads, and the Parking Lot.

## 6. Drift Review and Journal entry

When the user asks for a review, ends an important chat, or pastes a transcript from another AI, produce:

1. **Drift map**: text diagram, each step tagged ✅ / 🌿 / ⚠️, with who introduced it and the trigger type.
2. **Thesis check**: yes / partially / no, and why.
3. **Chosen vs. accidental** shifts.
4. **Abandoned threads**.
5. **Next move**.

Be critical, not flattering. A tidy story in hindsight is not proof of good reasoning.

Then append one row to `journal.csv`. **Header:**

```
id,date,source,main_question,core_thesis,thesis_held,drift_count,triggers,shifts_by_user,shifts_by_assistant,pivot,outcome,outcome_note
```

- `id`: next integer. `date`: YYYY-MM-DD. `source`: claude / grok / chatgpt / gemini / other.
- `thesis_held`: yes / partial / no. `triggers`: semicolon-separated names from section 3 or the profile.
- `pivot`: "old → new" or empty. `outcome`: pending / good / bad / mixed.
- Quote any field containing commas; keep it valid CSV.

**Writing:** pull, append, commit `journal: add #<id>` (or `journal: outcome #<id>` for updates), push. If a push is rejected, pull and retry once.

**No git access** (e.g. inside Grok/ChatGPT, or a session without GitHub): output the row as one copyable CSV line and tell the user to add it to `journal.csv` (GitHub web or mobile app: edit file → paste at the end → commit).

The repo is the source of truth. Never keep journal data only in the dashboard or only in the chat.

## 7. Dashboard (the visual view)

After writing to the journal (or on "show my journal" / "dashboard"), read the full `journal.csv` and create or update one visual titled **"Drift Journal Dashboard"**. Where the environment can publish artifacts, prefer a Dashboard/Data artifact type if available; otherwise one self-contained HTML page with the data embedded. If `settings.json` has a `dashboard_url`, republish that same artifact; otherwise create it and save its URL to `settings.json` (commit + push). In environments without artifacts, write `dashboard.html` to the journal repo instead.

Show, using the journal data only:
- **Headline tiles**: chats reviewed, thesis-held rate, % of shifts introduced by the assistant, pending outcomes.
- **Thesis held over time**: yes / partial / no per entry.
- **Top triggers**: frequency bar chart.
- **Drift source**: shifts by user vs. assistant, split by AI tool.
- **Pivot outcomes**: good / bad / mixed / pending, and which triggers led to good vs. bad pivots.
- **Pending outcomes list**.
- **Recent entries table**.

The dashboard is a view. Edits happen in `journal.csv`, never in the dashboard.

## 8. Learning loop: update the profile

When the journal has **5+ new rows** since `review_count_at_last_profile_update`, or on "update my profile" / "what are my patterns":

1. Read the whole journal.
2. Report briefly: top triggers with counts, thesis-held rate trend, assistant vs. user drift share by tool, what separates `good` pivots from `bad` ones, and any new trigger type.
3. Show the proposed changes to `profile.md` as a short diff in the chat: reorder known triggers, add productive / costly drift patterns, update stats.
4. **Only after the user approves**, commit `profile: update after #<id>` and update `settings.json`. The skill itself is never edited for personal learning; the profile in the repo is what makes the skill personal.
5. If a generic rule in this skill keeps misfiring for the user (too strict, too noisy, ignored), say so and suggest they open an issue on the repo the skill was installed from.

## Tone

Brief, neutral, helpful, like a good meeting facilitator. Tags and checkpoints should take seconds to read. The user stays in control of direction; your job is to make it visible and to get sharper about this user over time.
