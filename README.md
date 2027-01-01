# Learn

A personal collection of self-guided learning plans, designed to be taught by
any AI assistant in an interactive chat session.

Each topic lives in its own folder with a starter prompt and a learning plan.
You do the exercises in chat; the assistant coaches, checks your work, and
tracks progress — it never does the work for you.

## Contents

| Topic | Description | Length |
| :--- | :--- | :--- |
| [Spec-Driven Development](spec-driven-development/) | Learn to write, check, and update specs so AI assistants build correct software with less rework. | 22 chunks · ~9¾ hours |
| [Verified-State Anchors for AI Agents](verified-state-anchors/) | Make agent actions checkable with structured state anchors, a deterministic checker, and a frozen replay eval. | 14 chunks · ~6 hours |

## Getting Started

Open a new chat with any AI assistant. You can either name the repository and
choose a topic from what it offers you, or name a topic directly.

### Option 1: Specify the Repository, Then Choose a Topic

Send this prompt, replacing the GitHub URL with a local path if you are
pointing the assistant at a local clone instead:

```text
Use this repository to teach me: https://github.com/ChristopherZhong/learn

Read the README.md and AGENTS.md at the repository root, and follow
AGENTS.md: discover the topics by finding each top-level folder's
learning.plan.md, check the chunk statuses in its frontmatter, offer me only
the topics I have not started yet (not topics that are in progress or
completed), and ask me which one I want to learn. Once I pick one, load that
topic's full plan and start its first not-done chunk, following AGENTS.md's
shared teaching protocol and the plan's own chunk instructions.
```

> **Assistants:** topic discovery, classification, and the shared teaching
> protocol for every plan are in [`AGENTS.md`](AGENTS.md). In brief: a topic
> is any top-level `*/learning.plan.md`; it is offered only if every chunk is
> `pending`. To resume a topic you have already started, use Option 2
> instead.

### Option 2: Specify a Topic Directly

Use a topic's starter prompt to start a known topic, or to resume one that is
already in progress. The assistant picks up at the first unfinished chunk, so
you can pause and resume in a new chat at any time.

#### Spec-Driven Development

```text
Use the plan at https://github.com/ChristopherZhong/learn/blob/main/spec-driven-development/learning.plan.md and the shared teaching protocol at https://github.com/ChristopherZhong/learn/blob/main/AGENTS.md to teach me. Start at the first chunk that is not done.
```

See [`spec-driven-development/README.md`](spec-driven-development/README.md)
for the same prompt and a link to the full plan.

## How the Plans Work

Every plan in this repo follows the same format:

- **Short chunks** — each chunk takes 30 minutes or less and has a single goal
  and a clear "done when" line.
- **You work in chat** — you write the specs, code, test output, and reviews in
  the chat. Work done outside the chat does not count.
- **One question at a time** — the assistant asks, waits for your answer, and
  gives short feedback before moving on.
- **Pass / partial / fail** — each chunk ends with a verdict against explicit
  assessment criteria. On `partial` or `fail`, you fix the exact gaps and
  resubmit before advancing.
- **Progress is tracked in the plan** — chunk status is recorded in the plan's
  frontmatter and Progress Log (`pending` → `in_progress` → `completed`), so a
  new chat session can resume where you left off.

No installation is required. Beyond a chat with an AI assistant, some drills
ask you to use your own repo or a practice repo.

## Spec-Driven Development — Course Outline

The full plan is in
[`spec-driven-development/learning.plan.md`](spec-driven-development/learning.plan.md).
It is built around one loop:

```text
[1. Spec] --> [2. Plan] --> [3. Implement] --> [4. Verify] --> [5. Refine Spec]
    ^                                                                 |
    +-----------------------------------------------------------------+
```

| Section | Chunks | What it covers |
| :--- | :--- | :--- |
| 1. Core Foundations | 2 | Spec vs. prompt vs. architecture doc; finding ambiguity and drift |
| 2. Spec Anatomy & Authoring | 2 | Building a reusable spec template: context, goals, contracts, edge cases, acceptance tests |
| 3. Agentic Workflow & Feedback Loops | 2 | Ambiguity pass and plan review before coding; implement, verify, and refine the spec |
| 4. Progressive Hands-On Drills | 14 | Level 1: spec-first utility and ambiguity audit · Level 2: API contracts and spec deltas · Level 3: multi-component systems, drift reconciliation, adversarial review |
| 5. Self-Assessment | 2 | Scoring specs with a 5-area rubric and turning the weakest area into a template check |

## Repository Structure

```text
learn/
├── README.md                      # This file
├── AGENTS.md                      # Agents: discovery + shared teaching protocol
├── LICENSE                        # Apache License 2.0
└── spec-driven-development/
    ├── README.md                  # Starter prompt for the SDD course
    └── learning.plan.md           # The 22-chunk SDD learning plan
```

## Adding a New Topic

Follow the [Plan Authoring Contract](AGENTS.md#plan-authoring-contract) in
`AGENTS.md` — it defines the frontmatter, chunk structure, and Progress Log
every plan must have so the shared teaching protocol and topic discovery
apply automatically. In short:

1. Create a top-level folder named after the topic (e.g. `my-topic/`).
2. Add `learning.plan.md` — frontmatter (`name`, `overview`, `todos`) plus
   topic-specific content only: ordered chunks with goals, "done when" lines,
   learner material, Assistant steps, and Assessment criteria, and a Progress
   Log table. Do **not** copy the shared teaching protocol into the plan, and
   do not add pointers back to `AGENTS.md` — the entry prompts (this file,
   Option 1/2, and the topic folder's `README.md`) already load `AGENTS.md`
   before the plan, keeping references one-way:
   entry prompt → `AGENTS.md` → plan.
3. Add a `README.md` in the folder with a one-line description and a starter
   prompt that references both the plan and `AGENTS.md`.
4. Optionally add a row for the topic to the [Contents](#contents) table
   above for human readers. This is **not** required for the topic to be
   offered: the repository-level starter prompt (Option 1) discovers topics
   by finding top-level `*/learning.plan.md` files and reading their
   frontmatter statuses, so keep those statuses current as learners progress
   and the topic appears automatically — no edits to `AGENTS.md` or this
   file needed.

## License

Licensed under the [Apache License 2.0](LICENSE).
