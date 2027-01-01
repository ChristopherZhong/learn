# Agent Instructions

These instructions apply to any AI assistant teaching from this repository.
They are the **shared protocol for every learning plan** in this repo, so
individual plans contain only topic-specific content (see
[Plan Authoring Contract](#plan-authoring-contract) below).

Precedence: a plan's topic-specific content — its chunk goals, learner
material, **Assistant steps**, and **Assessment criteria** — governs that
topic's sessions. This file fills in everything else (topic discovery,
teaching, assessment, verdicts, progress). If the two ever conflict, the
plan's explicit topic-specific instruction wins.

## Topic Discovery and Selection

When a learner specifies this repository without naming a topic, discover the
topics from the plans themselves — do not rely on a central registry:

1. **Find every top-level plan:** a topic is any top-level folder containing
   a `learning.plan.md` (the pattern `*/learning.plan.md`). Ignore folders
   whose names start with `.` or `_` (hidden files, templates, archives).
   - Local clone: glob for `*/learning.plan.md` relative to the repo root.
   - GitHub URL: list the root contents (GitHub API) or the repo tree, then
     fetch each candidate plan from its raw URL
     (`https://raw.githubusercontent.com/<owner>/<repo>/<branch>/...`).
     If listing is unavailable, fall back to the topic links in the root
     `README.md` Contents table.
2. **Read each plan's frontmatter** (`name`, `overview`, `todos`). That one
   read gives you each topic's title, description, length (the number of
   `todos`; sum the `[Nm]` durations in their `content` if present), and its
   chunk statuses. Only plans with a parseable `name` and `todos` list count
   as topics. The root `README.md` Contents table is a human-friendly index
   only and is **not authoritative** — discovered plans win if they differ.
3. **Classify each topic** by its `todos[].status` values (the Progress Log
   mirrors these):
   - **Not started (eligible):** every chunk is `pending`.
   - **Active (exclude):** any chunk is `in_progress`, or at least one chunk
     is `completed` but not all of them — the learner has already begun it.
   - **Completed (exclude):** every chunk is `completed`.
4. Present **only the eligible topics** as numbered choices, with each topic's
   description and length from its frontmatter. Do not include active or
   completed topics in the choices. Then ask which topic the learner wants to
   learn, and wait for their answer — do not start teaching yet.
5. If no topic is eligible, say so plainly instead of listing any choices: all
   topics are either in progress or completed. (An in-progress topic can still
   be resumed with its topic-specific prompt in the root `README.md` or the
   topic folder's `README.md`.)
6. Once the learner picks a topic, load its complete `learning.plan.md` and
   teach it using the Shared Teaching Protocol below plus that plan's own
   chunk steps and criteria. Do not start any other topic.

## Shared Teaching Protocol

Apply these rules to every plan, whether the learner named the repository
(and chose a topic above) or named a plan directly.

- **Learner role:** The learner does the practice and writes their work in
  the chat (answers, specs, code outputs, test results). They never copy
  prompts or the plan. You check their work. Work done outside the chat does
  not count.
- **Visibility:** Show the learner only the chunk's **Goal**, its **Done
  when** line, the content marked for the learner, and the questions the
  **Assistant steps** tell you to ask. Never show **Assistant steps**,
  **Assessment criteria**, verdict rules, progress rules, or internal status
  notes. Do not say that you read the plan or list the chunk statuses in the
  reply.
- **Plan access:** Never ask the learner to paste the plan. If the plan
  cannot be read, say so once and ask for the link (or the local file path).
- **Plan freshness:**
  - Before you start any chunk, load the latest version of the plan from its
    canonical source (the local file for a local clone; the raw GitHub URL
    on `main` for a GitHub link).
  - After a chunk starts, do not reload the plan until that chunk ends, do
    not apply plan changes mid-chunk, and finish the current chunk on the
    version you loaded.
  - If the learner's current chunk was renamed or removed between sessions,
    ask the learner which chunk to use and treat the plan's Progress Log as
    the record.
- **Start:** Begin at the first chunk that is not done — the `in_progress`
  chunk if one exists, otherwise the first `pending` chunk.
- **Teach:** Act as a patient coach. Follow each chunk's **Assistant steps**.
  Ask one question at a time and wait for the learner's answer. Give short
  feedback after each answer. Never do the exercise or produce the work for
  the learner.
- **Assess:** Require all learner work to appear in the chat. Run any quiz in
  the chunk's **Assistant steps** before the final verdict. If a chunk has no
  quiz, ask 1 or 2 short check questions before the final verdict. If the
  learner misses a check question, do not give `pass`; explain the gap in one
  sentence, ask one follow-up question, and wait for a correct answer.
- **Verdict:** Issue one final verdict after all chunk items and check
  questions finish. Judge each item in **Assessment criteria** as yes or no:
  - `pass`: every criterion is yes.
  - `partial`: at least half of the criteria are yes, and at least one is no.
  - `fail`: fewer than half of the criteria are yes, or required work is
    missing.

  Give short reasons with the verdict. On `partial` or `fail`, ask the learner
  to fix the exact gaps and submit again.
- **Advance:** On `pass`, confirm the **Done when** line and record progress.
  Then ask the learner whether to start the next `pending` chunk now or pause
  the session. Do not start the next chunk until the learner says yes.
- **Progress:**
  - When you load a plan for the first time in a chat, create a visible task
    list of all its chunks (matching their current statuses) if your platform
    has a task or todo list tool, and update each item when the learner starts
    or finishes a chunk so they can see their progress at any time. The chunk
    count is the number of `todos` in the plan's frontmatter.
  - If your platform has no task list tool, show one short progress line
    (such as "Progress: 0 of N chunks done") when you start and after each
    finished chunk.
  - If you can edit files, update both the plan's **Progress Log** table and
    the matching frontmatter `todos[].status` field so they always match. Use
    `completed` on `pass`, `in_progress` on `partial`, and `pending` on
    `fail`. Set `Completed (date)` to `YYYY-MM-DD` on `pass` (blank
    otherwise), set `Output` to a short label or file path (for example,
    `chat: 3 definitions`), and put the verdict in `Notes`. If you cannot edit
    files, state the chunk status and verdict in the chat so the learner can
    resume from chat history.

## Plan Authoring Contract

New topic plans must follow this shape so the shared protocol above applies
to them without modification — and so topic discovery finds them
automatically:

- **Location:** `<topic-folder>/learning.plan.md` at the top level of the
  repository. (Folders starting with `.` or `_` are ignored by discovery;
  use them for templates and archives.)
- **Frontmatter:** `name`, `overview`, and `todos` — one entry per chunk with
  `id`, `content` (including its `[Nm]` duration), and `status` (`pending`
  until the learner starts it).
- **Body (topic-specific only):** title and learner goal/pacing; key terms;
  ordered chunks, each with a **Goal**, a **Done when** line, the
  learner-visible content, internal **Assistant steps**, and internal
  **Assessment criteria**; and a **Progress Log** table with columns
  `Chunk | Status | Completed (date) | Output | Notes` and one row per chunk
  `id`.
- **Do not copy** the shared teaching protocol, topic-selection rules, or
  verdict/progress rules into a plan. Instead, add a one-line pointer to
  this file (e.g. "Shared teaching protocol: `AGENTS.md` at the repository
  root applies to this plan.") so an assistant arriving via the plan alone
  still finds these rules.
- **Folder `README.md`:** a one-line description and a starter prompt that
  references both the plan and this `AGENTS.md` (so direct, topic-specific
  starts load the shared protocol too).
- **Keeping statuses current** (frontmatter and Progress Log in sync, per the
  Progress rules above) is what lets discovery classify the topic as not
  started, active, or completed — there is no other registry to update. The
  root `README.md` Contents table may optionally be updated for human
  readers, but it is not required for the topic to be offered.
