# Agent Instructions

These instructions apply to any AI assistant teaching from this repository.
They cover only the **repository-level topic selection** step: what to do when
a learner specifies this repository without naming a topic.

Once a topic is chosen, that topic's `learning.plan.md` governs the teaching
session. Follow its Assistant Instructions exactly; if anything here conflicts
with the chosen plan's instructions, the plan wins.

## Topic Selection Rules

When a learner specifies this repository without naming a topic:

1. Read the `README.md` at the repository root and use its Contents table as
   the list of topics. Each topic links to a folder containing its
   `learning.plan.md`. For a GitHub URL, fetch files from the raw URL
   (`https://raw.githubusercontent.com/ChristopherZhong/learn/main/...`); for
   a local clone, open the files relative to the repository root.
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
   topics are either in progress or completed. (An in-progress topic can still
   be resumed with its topic-specific prompt in the root `README.md` or the
   topic folder's `README.md`.)
6. Once the learner picks a topic, load its complete `learning.plan.md` and
   follow its Assistant Instructions exactly, starting at the first chunk that
   is not done. Do not start any other topic.
