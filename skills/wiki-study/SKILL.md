---
name: wiki-study
description: >-
  Generates an evidence-based study sheet on a topic using ONLY the content
  of an LLM-wiki knowledge vault — retrieval-practice quiz first, synthesis
  after, spaced-review schedule included. Use whenever the user asks for a
  "study sheet", to "review", "quiz me", "test me", "prepare for an exam",
  or any self-assessment on a topic covered by their wiki — even without
  invoking /wiki-study explicitly.
---

# Wiki Study — retrieval-first study sheets

Input: `$ARGUMENTS` (the topic to study).

Absolute constraint: use ONLY the content of the wiki pages. No fetching,
no general knowledge not present in the vault. If a bridging statement is
indispensable for coherence, mark it *(inference)*.

Why this design: retrieval practice (self-testing) and spaced review are
the two techniques rated "high utility" by learning research — practice
testing beats re-reading by ~50% retention after a week. So the sheet
leads with questions, not with text to re-read, and schedules reviews.

## Procedure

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
   - **Spaced review schedule** in the frontmatter (`review_after:` dates
     at +2, +7, +21 days) and repeated at the bottom of the sheet.
5. `git add -A && git commit -m "study: <topic-slug>"`.

## Final report (mandatory, in chat)

- Path of the generated sheet.
- Wiki pages used as the base (and their `status` — flag anything built
  on `draft`/`stub` pages).
- Gaps found → candidates for new researches to ingest.
- The first review date, stated explicitly.

## Rules

- Vault-only. Every quiz answer must be answerable from the cited pages.
- Questions test understanding, not trivia: prefer "why does X imply Y"
  over "what year".
- On a re-study of the same topic (an older sheet exists in
  `outputs/study/`), generate NEW questions — re-testing with identical
  items decays into recognition instead of recall.
