# wiki-study

**Evidence-based study sheets from your LLM-maintained wiki.** Turns the
knowledge vault you've been building into retrieval-practice study sessions:
quiz first, synthesis after, spaced reviews scheduled — using ONLY what your
wiki actually contains.

Built for [Karpathy-style LLM wikis](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):
you curate immutable sources, the agent compiles them into an interlinked
markdown wiki. Existing skill sets treat the wiki as an archive to query
(e.g. [kfchou/wiki-skills](https://github.com/kfchou/wiki-skills)).
**wiki-study treats it as something to *learn from*.**

## What it does

```
you: quiz me on <any topic your wiki covers>
     ↓
wiki-study:
  1. reads the index, picks the relevant pages (max ~12, reviewed first)
  2. coverage gate: if the wiki is too thin on the topic, it says so
     and proposes researches to run — it never invents content
  3. generates outputs/study/YYYY-MM-DD-<topic>.md:
     — blank page test (free recall before any reading)
     — 6-8 questions in 3 tiers: recall → application → synthesis,
       answers folded in callouts with [[wikilink]] citations
     — synthesis and concept map AFTER the quiz
     — known gaps + spaced review schedule (+2 / +7 / +21 days)
  4. reports which pages it used, their review status, and the gaps
```

And when a review comes due:

```
you: /wiki-study            (no topic — or "what should I review?")
     ↓
wiki-study:
  1. scans outputs/study/ for the next_review pointer on each past sheet
  2. finds the ones due today (or overdue), oldest first
  3. re-quizzes you cold on the most overdue — same questions on passes
     1 & 2, fresh questions on pass 3 (identical re-tests decay into
     recognition)
  4. advances that sheet's next_review to the following date (or `done`
     after the third) and commits — so the same review never re-appears
```

The agent can't wake you on the right day, but the moment you open a
session it knows exactly what you owe: the schedule it writes on each sheet
is now read back and acted on, not just left as a note to yourself.

## Why this design

The sheet structure follows the two study techniques rated **high utility**
in learning research (Dunlosky et al. 2013): **practice testing** and
**distributed practice**. Retrieval beats re-reading by roughly 50%
retention after a week (Roediger & Karpicke 2006, the "testing effect") —
so the sheet leads with questions instead of text, forces a free-recall
attempt before showing anything, and schedules spaced reviews with fresh
questions (identical re-tests decay into recognition).

The vault-only constraint is deliberate: the quiz measures what *your wiki*
teaches, so wrong answers point either at your memory or at your wiki —
both actionable. Gaps feed the next research cycle.

## Install

As a Claude Code plugin:

```
/plugin marketplace add mattiafalco11/wiki-study-skill
/plugin install wiki-study@wiki-study-skill
```

Or manually: copy `skills/wiki-study/` into your vault's `.claude/skills/`.

## Requirements

A vault following the LLM-wiki pattern:

```
vault/
├── sources/            # immutable raw material
├── wiki/
│   ├── index.md        # one-line summary per page (read first)
│   └── */              # pages with frontmatter: status, tags, ...
└── outputs/study/      # study sheets land here
```

Pages use `[[wikilinks]]`; callouts follow
[Obsidian Flavored Markdown](https://help.obsidian.md/callouts) (the folded
`> [!question]-` answers render natively in Obsidian). No external
dependencies.

## Usage

```
/wiki-study <topic>     # new study sheet on <topic>
/wiki-study             # no topic → resurface whatever review is due today
```

or just ask: *"quiz me on X"*, *"help me review Y"*, *"I have an exam on Z"*,
*"what should I review?"*, *"any reviews due?"*.

## Skill anatomy

```
skills/wiki-study/
├── SKILL.md                            # procedure + rules
└── references/
    └── study-sheet-template.md         # the exact sheet skeleton
```

## Design principles

- **Vault-only.** Every answer must be answerable from the cited pages;
  bridging statements are marked *(inference)*.
- **Retrieval first.** Free recall, then quiz, then synthesis — never the
  reverse.
- **Honest coverage gate.** A sheet built on thin coverage is worse than
  none; the skill stops and proposes researches instead.
- **Compounding.** Known gaps become candidates for the next research;
  sheets are committed to git like everything else in the vault.

## Related projects

- [karpathy/llm-wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — the original pattern
- [kfchou/wiki-skills](https://github.com/kfchou/wiki-skills) — ingest/query/lint/audit/merge
- [wiki-next](https://github.com/mattiafalco11/wiki-next-skill) — sibling skill: graph gap analysis → next research recommendation

## References

- Roediger & Karpicke (2006), *Test-enhanced learning* — the testing effect.
- Dunlosky et al. (2013), *Improving students' learning with effective
  learning techniques* — practice testing and distributed practice rated
  high-utility.

## License

MIT
