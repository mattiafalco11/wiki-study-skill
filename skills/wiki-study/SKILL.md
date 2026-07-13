---
name: wiki-study
description: >-
  Generates an evidence-based study sheet on a topic using ONLY the content
  of an LLM-wiki knowledge vault — retrieval-practice quiz first, synthesis
  after, spaced-review schedule included — AND resurfaces past sheets whose
  spaced review is due. Use whenever the user asks for a "study sheet", to
  "review", "quiz me", "test me", "prepare for an exam", "what should I
  review", "any reviews due", "what's due today", or any self-assessment on
  a topic covered by their wiki — even without invoking /wiki-study
  explicitly.
---

# Wiki Study — retrieval-first study sheets

Input: `$ARGUMENTS` — a topic to study, OR empty / a review intent
("what's due", "review", "quiz me on what I owe").

Absolute constraint: use ONLY the content of the wiki pages. No fetching,
no general knowledge not present in the vault. If a bridging statement is
indispensable for coherence, mark it *(inference)*.

Why this design: retrieval practice (self-testing) and spaced review are
the two techniques rated "high utility" by learning research — practice
testing beats re-reading by ~50% retention after a week. So the sheet
leads with questions, not with text to re-read, and schedules reviews.

## Two entry points

- **A topic is given** → build a new study sheet (Procedure below).
- **No topic, or a review intent** → **Due-review mode**: the agent is the
  scheduler-on-read. It reads the dates it wrote on past sheets, finds what
  is due today, and re-quizzes you. A spaced schedule that is only written
  and never read back is inert; this closes the loop. Do this FIRST when in
  doubt — surface what's due, then offer to also study something new.

## Procedure (new study sheet)

1. Read `wiki/index.md` and identify the pages relevant to the topic.
2. Read ONLY those pages (context economy — never the whole vault; cap at
   ~12 pages, preferring `reviewed` over `draft` over `stub`).
3. **Coverage gate**: if the wiki cannot support a useful sheet, STOP and
   say so. Propose 2-3 researches to run (export into `sources/`) instead
   of inventing content. A sheet built on thin coverage is worse than none.
4. Generate `outputs/study/YYYY-MM-DD-<topic-slug>.md` following
   [references/study-sheet-template.md](references/study-sheet-template.md).
   The template's non-negotiables:
   - **Free-recall prompt first** ("blank page test"): one instruction to
     write down everything known about the topic BEFORE reading on.
   - **Quiz before synthesis**: 6-8 questions in three difficulty tiers —
     recall (definitions), application (use the concept on a case),
     synthesis (connect ≥2 pages). Interleave related concepts rather than
     grouping by page. Each answer in a collapsed callout
     `> [!question]- Question N`, with the source pages as `[[wikilinks]]`.
   - **Synthesis after the quiz**: the topic in 10-15 lines.
   - **Concept map**: one line per concept — why it matters, what it links to.
   - **Known gaps**: what the wiki does NOT yet cover on this topic.
   - **Spaced review schedule** in the frontmatter: `review_after:` = the
     three dates at +2, +7, +21 days, and `next_review:` = the first of
     them (the pending-review pointer that Due-review mode reads and
     advances). Repeat the human-readable schedule at the bottom.
5. `git add -A && git commit -m "study: <topic-slug>"`.

## Due-review mode (no topic / review intent)

The pointer that makes spaced review real: each sheet carries
`next_review: <date>` in its frontmatter (or `done`). This mode reads those
pointers, quizzes what is due, and advances them — the agent can't wake you
up on the right day, but the moment you show up it knows what you owe.

1. Find pending reviews — scan sheet frontmatter for the pointer:
   ```bash
   grep -rl '^next_review: [0-9]' outputs/study/ --include='*.md'
   ```
   For each hit, read its `next_review`, `topic`, and `review_after`.
2. Compare each `next_review` to today. Collect the ones `<= today` (due or
   overdue). If none are due, report the nearest upcoming date and stop
   (optionally offer to study a new topic instead).
3. Sort due sheets oldest-first (most overdue = most at risk of being
   forgotten). Handle one at a time; list the rest so the user sees the queue.
4. Run the review COLD, following the stage the pointer is at (its position
   in `review_after`):
   - **1st or 2nd review** → re-present that sheet's existing Self-test
     questions WITHOUT the folded answers (cold retrieval); let the user
     attempt, then reveal. For the 2nd, prepend the blank-page test.
   - **3rd review** → generate a NEW quiz on the topic (run the Procedure's
     quiz step on the same pages) — identical re-tests decay into
     recognition, so the last pass must use fresh questions.
5. Advance the pointer: set `next_review` to the next date in `review_after`;
   if this was the last one, set `next_review: done`. Then
   `git add -A && git commit -m "review: <topic-slug> (<n>/3)"`.

## Final report (mandatory, in chat)

For a new sheet:
- Path of the generated sheet.
- Wiki pages used as the base (and their `status` — flag anything built
  on `draft`/`stub` pages).
- Gaps found → candidates for new researches to ingest.
- The first review date, stated explicitly.

For a due-review run:
- Which sheet was reviewed and which pass it was (`<n>/3`).
- The remaining review queue (other sheets due, with dates), or "nothing
  else due" and the nearest upcoming date.
- The new `next_review` written back (or `done` if the schedule is complete).

## Rules

- Vault-only. Every quiz answer must be answerable from the cited pages.
- Questions test understanding, not trivia: prefer "why does X imply Y"
  over "what year".
- On a re-study of the same topic (an older sheet exists in
  `outputs/study/`), generate NEW questions — re-testing with identical
  items decays into recognition instead of recall.
- The pointer is authoritative: never mark a review done without writing
  the new `next_review` back to the sheet and committing — an un-advanced
  pointer re-surfaces the same review forever.
