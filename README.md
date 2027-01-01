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

## Getting Started

Open a new chat with any AI assistant. You can either name the repository and
choose a topic from what it offers you, or name a topic directly.

### Option 1: Specify the Repository, Then Choose a Topic

Send this prompt, replacing the GitHub URL with a local path if you are
pointing the assistant at a local clone instead:

```text
Use this repository to teach me: https://github.com/ChristopherZhong/learn

Read the README.md at the repository root. For each topic in its Contents
table, check the chunk statuses in that topic's learning.plan.md. Offer me
only the topics I have not started yet — do not list topics that are in
progress or completed. Ask me which topic I want to learn, and wait for my
choice. Once I pick one, load that topic's full plan and start its first
not-done chunk, following the plan's own instructions.
```

#### Topic Selection Rules (for the Assistant)

When a learner specifies this repository without naming a topic:

1. Read the [Contents](#contents) table above to get the list of topics. Each
   topic links to a folder containing its `learning.plan.md`.
2. For each topic, fetch or open its `learning.plan.md` and inspect the
   recorded chunk statuses (the frontmatter `todos[].status` values and the
   Progress Log — they should match).
3. Classify each topic:
   - **Not started (eligible):** every chunk is `pending`.
   - **Active (exclude):** any chunk is `in_progress`, or at least one chunk
     is `completed` but not all of them — the learner has already begun it.
   - **Completed (exclude):** every chunk is `completed`.
4. Present **only the eligible topics** as numbered choices, with each topic's
   description and length from the Contents table. Do not include active or
   completed topics in the choices. Then ask which topic the learner wants to
   learn, and wait for their answer — do not start teaching yet.
5. If no topic is eligible, say so plainly instead of listing any choices: all
   topics are either in progress or completed. An in-progress topic can still
   be resumed with its topic-specific prompt (Option 2 below).
6. Once the learner picks a topic, load its complete `learning.plan.md` and
   follow its Assistant Instructions exactly, starting at the first chunk that
   is not done. Do not start any other topic.

To resume a topic you have already started, use Option 2 instead — the
repository-level prompt above deliberately does not offer in-progress topics.

### Option 2: Specify a Topic Directly

Use a topic's starter prompt to start a known topic, or to resume one that is
already in progress. The assistant picks up at the first unfinished chunk, so
you can pause and resume in a new chat at any time.

#### Spec-Driven Development

```text
Use the plan at https://github.com/ChristopherZhong/learn/blob/main/spec-driven-development/learning.plan.md to teach me. Start at the first chunk that is not done.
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
├── LICENSE                        # Apache License 2.0
└── spec-driven-development/
    ├── README.md                  # Starter prompt for the SDD course
    └── learning.plan.md           # The 22-chunk SDD learning plan
```

## Adding a New Topic

1. Create a folder named after the topic (e.g. `my-topic/`).
2. Add `learning.plan.md` — the plan the assistant will teach from, with
   ordered chunks, goals, "done when" lines, and assessment criteria.
3. Add a `README.md` with a one-line description and a starter prompt that
   links to the plan.
4. Add a row for the topic to the [Contents](#contents) table above, linking
   to the topic folder. The repository-level starter prompt (Option 1) finds
   plans this way — `<topic-folder>/learning.plan.md` — and uses the plan's
   chunk statuses to decide whether the topic is offered as a choice, so keep
   those statuses current as learners progress.

## License

Licensed under the [Apache License 2.0](LICENSE).
