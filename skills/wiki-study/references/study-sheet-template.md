# Study sheet template

Fill every `<...>` slot. Order matters: free recall → quiz → synthesis.
The reader must attempt retrieval BEFORE seeing the compiled knowledge.

````markdown
---
type: study
topic: <topic>
created: <YYYY-MM-DD>
pages: ["[[page-1]]", "[[page-2]]", "..."]
review_after: [<+2 days>, <+7 days>, <+21 days>]
next_review: <+2 days>   # pending-review pointer; Due-review mode reads this, advances it to the next date after each pass, and sets it to `done` after the third
---

# Study Sheet — <Topic>

> [!todo] Step 0 — Blank page test
> Before reading anything below: take a blank page and write down
> everything you remember about <topic>. 3 minutes. Then continue.

## Self-test

Answer each question BEFORE unfolding the answer.

**Tier 1 — Recall**

> [!question]- Q1. <definition/fact question>
> <answer, 2-4 lines, ending with source: [[page]]>

> [!question]- Q2. <...>
> <...>

**Tier 2 — Application**

> [!question]- Q3. <apply concept to a concrete case>
> <...>

> [!question]- Q4. <...>
> <...>

**Tier 3 — Synthesis** (connect at least two pages)

> [!question]- Q5. <why does X imply Y / compare A and B>
> <...>

> [!question]- Q6. <...>
> <...>

## Synthesis

<the topic in 10-15 lines, compiled ONLY from the listed pages;
bridging statements marked (inference)>

## Concept map

- [[concept-1]] — <why it matters here, what it connects to>
- [[concept-2]] — <...>

## Known gaps

- <what the wiki does not yet cover on this topic — candidates for
  the next research>

## Review schedule

Run `/wiki-study` with no topic on or after each date and it will resurface
this sheet automatically (it tracks `next_review` in the frontmatter) — you
don't have to remember which pass you're on.

- First review: <+2 days> — redo the self-test cold.
- Second review: <+7 days> — blank page test, then check against Synthesis.
- Third review: <+21 days> — a NEW quiz on this topic (fresh questions).
````
