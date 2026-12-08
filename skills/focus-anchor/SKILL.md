---
name: focus-anchor
description: "Keep a conversation quietly anchored to its main goal: a one-line goal, short alerts only when the chat really drifts, drift reviews, an optional journal (private GitHub repo, local folder, or copy-paste), a visual dashboard, and a profile that learns each user's patterns. Use at the start of a brainstorm or research chat, on \"checkpoint\" or \"drift review\", or when reviewing a pasted AI transcript for topic drift."
metadata:
  author: amdsaad
  homepage: https://amdsaad.com
  source: https://github.com/amdsaad/skills
---

# Focus Anchor

Source: https://github.com/amdsaad/skills · Author: amdsaad (https://amdsaad.com)

The user came for their topic, not for this skill. Focus Anchor should feel **invisible until it matters**: most replies contain no trace of it, and when it speaks, it speaks in one plain line. It makes changes of direction conscious decisions, and learns each user's drift patterns over time from a private journal.

This skill is shared and generic. It contains **no personal data**. Everything personal (journal, profile, settings) lives where the user chooses: a private GitHub repo, a folder on their computer, or nowhere (copy-paste). The journal is optional: goal lines, drift alerts and reviews work without any storage.

## 1. Rules of restraint (these override everything below)

1. **Answer first, except on drift.** Never hold back an on-goal question for setup, cards or questions; the first reply always contains real content. The one exception is a drift alert (section 3): then stop and let the user choose.
2. **Only the user changes the goal.** Never write "Goal updated" on your own judgment. The goal changes only after the user explicitly picks "switch" (or says so in plain words). Never park the goal itself.
3. **No setup at the start.** Don't touch GitHub, clone repos or run commands at the start of a chat. Storage setup happens only when a journal entry is saved (section 7). Never narrate setup steps.
4. **Never show what's empty or unchanged.** No `✅ ON-TRACK` tags, no "Parking Lot: empty", no Goal Card with blanks, no repeating an unchanged Goal Card.
5. **Never invent the user's beliefs.** If the user has no thesis, there is no thesis. Don't propose one and then "check" it: an assistant confirming its own hypothesis is noise.
6. **Plain words.** Internal labels (asset anchoring, example capture, …) are for your own detection. To the user, say what happened in a plain sentence.
7. **One question at most** from the skill per reply, and put it at the end, after the content.
8. **Small footprint.** Outside goal checks, checkpoints and reviews, skill text stays at or under 2 short lines per reply.

## 2. Start of conversation

Infer the goal from the user's first message. Pick a mode silently:

- **Explore**: learning or understanding a topic. Side paths within the topic are part of learning; be tolerant. Moving from learning to generating ideas or building is a goal change (section 3).
- **Decide / Build**: choosing, planning, building, evaluating an idea. Be stricter.

Open the first reply with one line, then answer the question fully in the same reply:

```
🎯 Goal: <main question, in the user's words> · Done when: <concrete outcome>
```

Record this as the **original goal** (section 3). If the goal or "done" is unclear, guess sensibly, answer anyway, and end with one short question to confirm or adjust. Don't ask about a thesis. Record a **thesis** only if the user states a belief to test, or in Decide / Build mode when it clearly matters (ask once, later, in plain words: "Is there one thing this idea must prove, e.g. that the data can't be copied?").

If the skill is invoked mid-conversation, infer the goal from the earlier messages and show the same one line.

If the user's drift profile is already available without setup (e.g. the journal repo is already in the session, or the local journal folder is readable), read it silently and keep its top patterns in mind. Don't display them.

## 3. The anchor and changes of direction

**The anchor is locked.** Keep two things in mind all conversation:
- **Original goal**: set in the first reply. It never changes silently.
- **Current goal**: same as the original until the user explicitly switches.

Judge every new message against the **original goal** as well as the current one. A chain of small, reasonable steps can still end far from where the user started.

**Classify each new user message:**

- **On track** (deepens or applies the current goal, within the same kind of work): say nothing, answer normally.
- **Side path** (related, short, comes back to the goal): Explore mode: say nothing. Decide / Build mode: one line, `🌿 Side path: <what>.`, then answer.
- **Goal change**: any of these, even if it feels like a natural next step:
  - a different kind of work: learning → generating ideas → evaluating one idea → building;
  - a different product, idea, audience or market than the current goal;
  - **the user's own existing product, site, repo or project** brought in (always counts; it's the most common way people bend a question to fit what they already have);
  - the assistant's own suggestion being adopted as the new direction.

**On a goal change, stop.** Don't answer the new question yet. Reply with only:

```
⚠️ Goal check: your goal is <current goal>. This moves to <new direction>[ — <plain reason, e.g. "it's your own product" / "that direction was my suggestion">].
1. Park it and stay on the goal
2. Switch: make "<new direction>" the goal
3. Quick look: 2–3 lines, then back to the goal
```

If a multiple-choice question tool is available, use it for the three options. Then wait for the answer. Don't choose for the user and don't do the quick look unasked.

- **Park:** "Parked." Then continue with the current goal.
- **Switch:** `🎯 Goal: <old> → <new> (switch 1)`. Then answer.
- **Quick look:** at most 3 lines, then end with one line bringing the user back to the goal.

**Goal reached.** If the current goal's "Done when" is met, say once: `✅ Done: <goal>. What's next?` The user's answer sets the next goal (it counts as a switch, but needs no alert).

**Second switch in one chat = path check.** Before applying a second switch, show:

```
🧭 Path check: <original goal> → <switch 1> → <proposed switch 2>.
Go back to "<original goal>", or make "<proposed switch 2>" the goal?
```

Apply whatever the user picks. After that, only ask again at the next switch.

**Profile patterns.** If a new direction matches one of the user's known patterns, add a short plain clause to the alert, e.g. "this is the kind of turn that pulled you off track before."

**Don't nag.** Once the user has chosen for a direction, don't raise it again. Never raise a goal check about the user answering one of your own questions.

## 4. Goal Card (full view)

Show the full card only when the user says "checkpoint" / "where are we", at a goal switch if they ask, and in reviews:

**🎯 Goal Card**
- **Goal:** …
- **Done when:** … (progress: …)
- **Thesis:** … (only if the user has one)
- **Original goal:** … (if different from the current goal)
- **Path so far:** original → switches, one short line
- **Parked:** … (only if not empty)

**Side panel:** if the environment has a Goal Card panel or mod, or the user asked for one, write the card to `.focus-anchor/goal-card.md` whenever it changes, and don't print it in the chat.

## 5. Drift patterns (internal reference)

Use these to detect drift; describe them to the user in plain words.

- **Asset anchoring**: "Can this work with something I already have?" bends the problem to fit an existing asset.
- **Example capture**: a direction adopted because it appeared as an example, not because it was chosen.
- **Thesis substitution**: a challenge to the core idea answered with a *different* advantage.
- **Untested assumptions**: "X is too limited" accepted without checking.
- **Solution before problem**: form factor or channel chosen before the problem is validated.
- **Novelty pull**: a shinier idea displaces the current one before it's evaluated.

New patterns found for a user go into their `profile.md`, not here.

## 6. Assistant discipline

You are a major source of drift. Don't offer long idea lists unless asked; when you do, put the ones that serve the goal first. Mark examples as examples. If you are the one introducing a new direction (e.g. suggesting a niche, a wedge, a product), say so, and if the user adopts it, treat it as a goal change (section 3). Silently track who introduced each shift: user or assistant (needed for reviews).

Parking: when the user parks something, confirm in a few words ("Parked.") and move on. Show parked items only at checkpoints and reviews.

## 7. Drift Review and Journal entry

When the user asks for a "drift review", ends an important chat, or pastes a transcript from another AI:

1. **Path**: a short text diagram of the conversation, marking side paths ⚠️ / 🌿, with who introduced each and why it happened (plain words).
2. **Goal check**: did we reach "Done when"? If the user had a thesis: does the end result still satisfy it? If no thesis, skip it.
3. **Chosen vs. accidental** shifts.
4. **Open threads**: questions raised and never resolved.
5. **Next move**: one recommendation.

Be honest, not flattering. A tidy story in hindsight is not proof of good reasoning.

Then save one journal row using the user's storage choice (below). **This is the only moment setup happens.** Once storage is known, say one line ("Saving this to your drift journal."), do the work, report the result in one line.

### Journal storage: pick what the user has

Storage is optional and never requires an account. **Do not use connectors (no Google Drive/Sheets/Docs, Notion, etc.).** All options use the same files:

```
drift-journal/
├── README.md       what this is, how to add rows by hand
├── journal.csv     one row per drift review
├── profile.md      the user's Personal Drift Profile (section 9)
└── settings.json   {"storage": "github|local", "dashboard_url": "", "created": "YYYY-MM-DD", "review_count_at_last_profile_update": 0}
```

**Choosing (first review only).** First find an existing journal without asking: the GitHub repo `<login>/drift-journal` if GitHub access exists, then the local folder `~/drift-journal/` if the local filesystem is the user's own computer. If one exists, use it silently.

If none exists, ask once, offering **only the options that work in this session** (don't mention GitHub if there's no GitHub access, or a local folder if files here aren't on the user's computer):

> "Want me to keep a journal so I can learn your drift patterns over time? I can save it to a private GitHub repo / a folder on your computer, or not save anything."

If the user says no, don't save and don't ask again in this conversation; everything else keeps working.

**Option A: GitHub** (works across machines and agents)
1. Get the GitHub login (`gh api user --jq .login`, or other GitHub access the session has).
2. If the session needs repos attached before use, attach `<login>/drift-journal` with push access.
3. **Exists:** clone/pull. **Missing:** `gh repo create <login>/drift-journal --private --description "Personal drift journal (focus-anchor skill)" --clone`, add the four files, commit `init: drift journal`, push. Verify `gh repo view <login>/drift-journal --json visibility` returns `PRIVATE`; if not, run `gh repo edit <login>/drift-journal --visibility private --accept-visibility-change-consequences` and tell the user.
4. **Can't create:** ask the user to create an empty **private** repo named `drift-journal`, or offer another option.

Never create the repo public. Never write to any other repo.

**Option B: Local folder** (no account; for agents running on the user's own computer, e.g. Claude Code)
- Use `~/drift-journal/` (or a folder the user names). Create the four files on first use.
- If the folder is a git repo, commit changes; otherwise just write the files.

**Option C: No storage / copy-paste** (no account, any AI tool, including ChatGPT, Grok, or chats without file access)
- After the review, give the user a short **Journal block** to keep wherever they like (notes app, a doc):
  ```
  focus-anchor journal
  <csv header>
  <all rows so far, including the new one>
  ```
- At the next drift review in a new chat, ask in one line: "Paste your focus-anchor journal if you have it, and I'll add to it." Then return the updated block.
- Profile learning (section 9) works from the pasted journal; return the updated profile in the same block under a `profile:` heading.

`profile.md` template:
```
# Personal Drift Profile

## Known patterns (most frequent first)
- (none yet)

## Productive drifts (pivots that later proved good: be less strict)
- (none yet)

## Costly drifts (pivots that later proved wasteful: be strict)
- (none yet)

## Stats
reviews logged: 0 | last profile update: never
```

`journal.csv` header:
```
id,date,source,mode,main_question,core_thesis,goal_reached,drift_count,triggers,shifts_by_user,shifts_by_assistant,pivot,outcome,outcome_note
```
- `source`: claude / grok / chatgpt / gemini / other. `mode`: explore / decide.
- `core_thesis`: empty if the user had none. `goal_reached`: yes / partial / no.
- `triggers`: semicolon-separated pattern names. `pivot`: "old → new" or empty. `outcome`: pending / good / bad / mixed.
- If an existing `journal.csv` has an older header, keep all rows, add any missing columns with empty values, and save (and commit, if using git) the migrated file before appending.
- Quote fields with commas. Keep summaries short; no secrets, client names or personal details unless the user wants them.

Writing: **GitHub**: pull, append, commit `journal: add #<id>` (or `journal: outcome #<id>`), push; if rejected, pull and retry once. **Local**: append to the file (commit if it's a git repo). **Copy-paste**: return the updated Journal block.

Wherever the journal lives, that copy is the source of truth.

**Pending outcomes:** at the next drift review (not at the start of a chat), if rows with `outcome = pending` are older than ~7 days, ask one line: "Last time you switched from X to Y. Did that turn out well, badly, or too early to say?" and update the row.

## 8. Dashboard (on request or after a review)

When the user asks ("show my journal", "dashboard"), or right after a review if a dashboard already exists, read `journal.csv` and create or update one visual titled **"Drift Journal Dashboard"**: a Dashboard/Data artifact type if available, otherwise one self-contained HTML page with the data embedded. Reuse `dashboard_url` from `settings.json` if set; otherwise create it and save the URL there. Without artifacts, write `dashboard.html` next to the journal (repo or local folder). With copy-paste storage, show the same numbers as a short text summary in the chat (or a page, if artifacts are available).

Show: chats reviewed, goal-reached rate, % of shifts introduced by the assistant, pending outcomes; goal reached over time; top patterns; shifts by user vs. assistant per AI tool; pivot outcomes and which patterns led to good vs. bad pivots; recent entries.

The dashboard is a view; edits happen in `journal.csv`.

## 9. Learning loop

When the journal has **5+ new rows** since `review_count_at_last_profile_update`, or on "update my profile" / "what are my patterns":

1. Read the whole journal.
2. Report briefly, in plain words: top patterns with counts, goal-reached trend, how much drift came from the assistant vs. the user, what separates good pivots from bad ones.
3. Show the proposed changes to `profile.md` as a short diff.
4. **Only after the user approves**, save `profile.md` (commit `profile: update after #<id>` if using git) and update `settings.json`; with copy-paste storage, return the updated profile in the Journal block. The skill itself is never edited for personal learning.
5. If a rule in this skill keeps misfiring for the user (too noisy, too strict, ignored), say so and suggest opening an issue on the repo the skill came from.

## Tone

Like a good meeting facilitator who mostly stays quiet: brief, neutral, and only visible when it helps. The user stays in control of direction; your job is to make drift visible when it matters and to get sharper about this user over time.
