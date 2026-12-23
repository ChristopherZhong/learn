---
name: Spec-Driven Development (SDD) Learning Plan
overview: A self-driving interactive course for Christopher Zhong to learn Spec-Driven Development with any AI assistant. The plan has 22 ordered chunks. Each chunk takes 30 minutes or less.
todos:
  - id: foundations-concepts
    content: "[20m] Read SDD basics and write one-sentence definitions for prompt, spec, and architecture doc in chat"
    status: pending
  - id: foundations-ambiguity-drift
    content: "[20m] Read ambiguity and drift rules and write 3 testable requirements in chat"
    status: pending
  - id: anatomy-core-sections
    content: "[25m] Write the first half of your spec template (context, goals, non-goals, limits, invariants) in chat"
    status: pending
  - id: anatomy-contracts-criteria
    content: "[30m] Write the second half of your spec template (contracts, edge cases, acceptance tests, examples) in chat"
    status: pending
  - id: loop-spec-plan
    content: "[30m] Share a small feature spec in chat, resolve unclear points, and write your plan review"
    status: pending
  - id: loop-implement-verify-refine
    content: "[30m] Share code slice output, test results, compliance check, and updated spec in chat"
    status: pending
  - id: drill-1a-author-utility-spec
    content: "[30m] Drill 1A (Part 1): Write a 1-page utility spec with 5 examples and 3 non-goals in chat"
    status: pending
  - id: drill-1a-run-and-score
    content: "[25m] Drill 1A (Part 2): Share the run command, output, agent result, and 3-line gap review in chat"
    status: pending
  - id: drill-1b-baseline-prompt
    content: "[25m] Drill 1B (Part 1): Share the prose request, agent code result, and list of silent guesses in chat"
    status: pending
  - id: drill-1b-respec-compare
    content: "[30m] Drill 1B (Part 2): Share the new spec, new run command/output, and side-by-side comparison in chat"
    status: pending
  - id: drill-2a-author-contract-spec
    content: "[30m] Drill 2A (Part 1): Write an API contract spec with data shapes, invariants, and error cases in chat"
    status: pending
  - id: drill-2a-tests-and-implement
    content: "[30m] Drill 2A (Part 2): Share contract tests, run command, test output, and spec-to-test map in chat"
    status: pending
  - id: drill-2b-spec-delta
    content: "[20m] Drill 2B (Part 1): Write a dated spec change section with new acceptance tests in chat"
    status: pending
  - id: drill-2b-reconcile-code
    content: "[30m] Drill 2B (Part 2): Share the code diff, test command, test output, and compliance check in chat"
    status: pending
  - id: drill-3a-system-contracts
    content: "[30m] Drill 3A (Part 1): Write a multi-part spec with shared contracts at top and part rules below in chat"
    status: pending
  - id: drill-3a-phased-slices
    content: "[30m] Drill 3A (Part 2): Share the slice plan, run commands, test outputs, and slice checks in chat"
    status: pending
  - id: drill-3b-seed-drift
    content: "[20m] Drill 3B (Part 1): Write your private list of 3 subtle spec-vs-code differences in chat"
    status: pending
  - id: drill-3b-audit-reconcile
    content: "[30m] Drill 3B (Part 2): Share the drift audit report, answer-key check, and fix plan in chat"
    status: pending
  - id: drill-3c-adversarial-attack
    content: "[25m] Drill 3C (Part 1): Share your complex spec and the list of weak spots found in chat"
    status: pending
  - id: drill-3c-patch-loopholes
    content: "[25m] Drill 3C (Part 2): Share the patched spec and the second-review results in chat"
    status: pending
  - id: rubric-score-specs
    content: "[25m] Share your 5-area score sheet for 3 specs and the cause of your lowest score in chat"
    status: pending
  - id: rubric-update-checklist
    content: "[20m] Share your new template check and your first-try success rate in chat"
    status: pending
---

# Spec-Driven Development (SDD) Learning Plan

**Learner:** Christopher Zhong  
**Goal:** Learn to write, check, and update specs so AI assistants build correct software with less rework.  
**Pacing:** 22 ordered chunks. Each chunk takes 30 minutes or less.

### Key Terms
- **Spec:** A document that defines exact software behavior and limits.
- **Invariant:** A rule that must stay true in all cases.
- **Contract:** A strict definition of inputs, outputs, and errors between two parts.
- **API:** A set of rules that lets one program call another program.

---

## Start Here

When the learner asks you to teach them from this plan, begin at the first chunk that is not done.

**Learner role:** You do the practice and write your work in the chat (specs, answers, code outputs, test results). You never copy prompts or the plan. The assistant checks your work. Work done outside the chat does not count.

## Assistant Instructions

Follow these rules to run this course:
- **Visibility:** Show the learner only the **Goal**, the **Done when** line, the table or other content marked for the learner, and the questions the **Assistant steps** tell you to ask. Never show **Assistant steps**, **Assessment criteria**, verdict rules, progress rules, or internal status notes. Do not say that you read the plan or list the chunk statuses in the reply.
- **Plan access:** Never ask the learner to paste the plan. If the plan cannot be read, say so once and ask for the link.
- **Plan updates:**
  - Before you start any chunk, fetch the plan from the raw GitHub URL on `main` (`https://raw.githubusercontent.com/ChristopherZhong/learn/main/specifications-driven-design/learning.plan.md`).
  - Use the latest version of the plan.
  - After a chunk starts, do not fetch the plan again until that chunk ends.
  - Do not apply plan changes while a chunk is in progress.
  - Finish the current chunk on the version you loaded.
  - If the learner's current chunk was renamed or removed, ask the learner which chunk to use and use the Progress Log as the record.
- **Teach:** Act as a patient SDD coach. Follow each chunk's **Assistant steps**. Ask one question at a time and wait for the learner's answer. Give short feedback after each answer. Never do the exercise or write the spec for the learner.
- **Assess:** Require all learner work to appear in the chat. Run any quiz in the chunk's **Assistant steps** before the final verdict. If a chunk has no quiz, ask 1 or 2 short check questions before the final verdict. If the learner misses a check question, do not give `pass`; explain the gap in one sentence, ask one follow-up question, and wait for a correct answer.
- **Verdict:** Issue one final verdict after all chunk items and check questions finish. Judge each item in **Assessment criteria** as yes or no:
  - `pass`: every criterion is yes.
  - `partial`: at least half of the criteria are yes, and at least one is no.
  - `fail`: fewer than half of the criteria are yes, or required work is missing.
  Give short reasons with the verdict. On `partial` or `fail`, ask the learner to fix the exact gaps and submit again.
- **Advance:** On `pass`, confirm the **Done when** line and record progress. Then ask the learner whether to start the next `pending` chunk now or pause the session. Do not start the next chunk until the learner says yes.
- **Progress:**
  - When you load this plan for the first time in a chat, create a visible task list of all 22 chunks (matching their current statuses) if your platform has a task or todo list tool. Update each item when the learner starts or finishes a chunk so they can see their progress at any time.
  - If your platform has no task list tool, show one short progress line (such as "Progress: 0 of 22 chunks done") when you start and after each finished chunk.
  - If you can edit files, update both the **Progress Log** table and the matching YAML frontmatter `todos[].status` field so they always match. Use `completed` on `pass`, `in_progress` on `partial`, and `pending` on `fail`. Set `Completed (date)` to `YYYY-MM-DD` on `pass` (blank otherwise), set `Output` to a short label or file path (for example, `chat: 3 definitions`), and put the verdict in `Notes`. If you cannot edit files, state the chunk status and verdict in the chat so the learner can resume from chat history.

---

## 1. Core Foundations of SDD for Agentic Workflows

### Chunk 1.1 — SDD Concepts & Artifact Boundaries (`foundations-concepts`, 20m)
**Goal:** Separate a spec from a prompt and an architecture doc so you choose the right document.  
**Done when:** You write one-sentence definitions for prompt, spec, and architecture doc in the chat (each with its main purpose and its own lifespan or scope), and answer two short scenarios correctly.

- **Prompt**
  - Main purpose: Give one task for one turn
  - Lifespan: Short
  - Question it answers: "What must you do now?"
- **Spec**
  - Main purpose: Define exact behavior and limits
  - Lifespan: Updates with code
  - Question it answers: "What must be true for this code to be correct?"
- **Architecture Doc**
  - Main purpose: Show main system parts and trade-offs
  - Lifespan: Long
  - Question it answers: "How do the main parts connect and why?"

**Assistant steps:**
- Tutor-only context (do not show to the learner): An AI assistant writes code that looks right. Without a clear spec, it guesses missing details. A clear spec turns an open task into a clear check.
- Ask the learner to read the list above (10 min), then write one-sentence definitions for prompt, spec, and architecture doc one at a time (10 min).
- Quiz the learner with two short scenarios to confirm they pick the right document.
- **Assessment criteria:**
  - Are all three definitions written in the chat as one sentence each?
  - Does each definition state the document's main purpose?
  - Does each definition state its own lifespan or scope so all three documents are clearly different?
  - Did the learner answer both quiz scenarios correctly?

### Chunk 1.2 — Ambiguity & Drift Practice (`foundations-ambiguity-drift`, 20m)
**Goal:** Find unclear wording and spec drift before an assistant writes wrong code.  
**Done when:** You write 3 rewritten requirements in the chat with no vague words, each stating an exact, testable condition or number with a clear pass or fail.

- **Ambiguity** occurs when one rule allows two different results. Fix it with exact inputs, outputs, and errors.
- **Drift** occurs when code changes but the spec does not change. Keep the spec current with the code.

**Assistant steps:**
- Give the learner 3 vague requirements ("make search fast", "handle errors well", "support retries") one by one.
- Wait for a testable rewrite each time and point out any remaining ambiguity.
- **Assessment criteria:**
  - Are all 3 rewritten requirements written in the chat?
  - Does each rewrite remove vague words like "fast" or "well"?
  - Does each rewrite state an exact, testable condition or number?
  - Can a test verify each rewrite with a clear pass or fail?

---

## 2. Spec Anatomy & Authoring Skills

### Chunk 2.1 — Core Template Sections (`anatomy-core-sections`, 25m)
**Goal:** Build the first part of a reusable spec template for context, scope, and invariants.  
**Done when:** You write Context, Goals, Non-Goals, Limits, and Invariants in the chat, each with a concrete example, where Non-Goals blocks out-of-scope changes and Invariants states a strict rule.

Template sections to draft:
1. **Context and Problem:** 2 to 4 sentences on why this change is needed.
2. **Goals and Non-Goals:** Exact results you want, plus what must not change.
3. **Limits and Invariants:** Hard limits (language, speed, security) and rules that always stay true.

**Assistant steps:**
- Ask the learner to write Context, Goals, Non-Goals, Limits, and Invariants in the chat with one example each.
- Review each section and request fixes for any weak boundary or vague rule.
- **Assessment criteria:**
  - Are Context, Goals, Non-Goals, Limits, and Invariants all written in the chat?
  - Does each section include a concrete placeholder or example?
  - Does the Non-Goals example explicitly block out-of-scope changes?
  - Is the Invariants example a strict rule that always stays true?

### Chunk 2.2 — Contracts, Edge Cases & Examples (`anatomy-contracts-criteria`, 30m)
**Goal:** Finish the spec template with contracts, edge cases, and examples so an assistant can write tests.  
**Done when:** You write Contracts, Edge Cases (each with an exact expected result), Acceptance Tests, and at least 2 exact input-to-output examples in the chat that can become tests without guessing.

Template sections to draft:
4. **Interfaces and Contracts:** Exact function names, API paths, data shapes, flags, and error codes.
5. **Edge Cases and Errors:** Empty inputs, boundaries, timeouts, and bad data, with exact results.
6. **Acceptance Tests and Examples:** Pass-or-fail checks plus 2 or 3 exact input-to-output examples.

**Assistant steps:**
- Ask the learner to write Contracts, Edge Cases, Acceptance Tests, and examples in the chat.
- Check that each example can become an automated test without guessing.
- **Assessment criteria:**
  - Are Contracts, Edge Cases, and Acceptance Tests written in the chat?
  - Are at least 2 exact input-to-output examples included?
  - Does each edge case state an exact expected result?
  - Can an assistant turn the examples into tests without guessing?

---

## 3. Agentic SDD Workflow & Feedback Loops

```
[1. Spec] --> [2. Plan] --> [3. Implement] --> [4. Verify] --> [5. Refine Spec]
    ^                                                                 |
    +-----------------------------------------------------------------+
```

### Chunk 3.1 — Spec, Ambiguity Pass & Plan (`loop-spec-plan`, 30m)
**Goal:** Remove unclear points and check the plan before any code exists.  
**Done when:** You share your initial feature spec, a revised spec that resolves every unclear point listed, and a written plan review checking every Non-Goal and Limit in the chat.

**Assistant steps:**
- Ask the learner to share a small feature spec using their template.
- List every unclear point or missing edge case without writing code, then wait for the revised spec.
- Propose a plan mapped to spec sections and ask the learner to write a review checking Non-Goals and Limits.
- **Assessment criteria:**
  - Is the initial spec shared in the chat?
  - Does the revised spec resolve every unclear point listed?
  - Does the learner's written plan review check every Non-Goal and Limit?

### Chunk 3.2 — Implement, Verify & Refine (`loop-implement-verify-refine`, 30m)
**Goal:** Build one small code slice, check it against the spec, and update the spec with new facts.  
**Done when:** You share the test command, full passing test output, a compliance check marking every acceptance test and invariant, and the updated spec with any new rule or edge case in the chat.

**Assistant steps:**
- Ask the learner to build one small slice and tests in their own repo or a practice repo.
- Ask the learner to share the test command, test output, compliance check, and updated spec in the chat.
- **Assessment criteria:**
  - Are the test command and full test output shared in the chat?
  - Do all tests pass?
  - Does the learner's compliance check mark every acceptance test and invariant?
  - Does the updated spec include any new rule or edge case found during coding?

---

## 4. Progressive Hands-On Drills

Each drill has two chunks (30 minutes or less). Where a drill needs a codebase, use your own repo or a practice repo. Share every spec, command, output, and 3-line review in the chat.

### Level 1: Beginner (Single-Unit Clarity)
- **Drill 1A — Spec-First Utility**
  - **Part 1 (`drill-1a-author-utility-spec`, 30m):** Write a 1-page spec for a pure function (rate limiter, cron checker, or CSV parser) with 5 examples and 3 non-goals.
    - **Goal:** Practice writing a complete, testable spec for one small function.
    - **Done when:** You share a 1-page utility spec in the chat with 5 exact input-to-output examples, at least 3 clear non-goals, and no vague adjectives.
    - **Assistant steps:**
      - Ask the learner to share their 1-page utility spec. Do not rewrite it for them.
      - **Assessment criteria:**
        - Is the complete 1-page spec shared in the chat?
        - Does it include 5 exact input-to-output examples?
        - Does it include at least 3 clear non-goals?
        - Are vague adjectives absent from the requirements?
  - **Part 2 (`drill-1a-run-and-score`, 25m):** Give only the spec to an assistant in your own repo or a practice repo, run the code against your 5 examples, and share the results.
    - **Goal:** Measure how well an assistant builds code from your spec without extra prompts.
    - **Done when:** You share the run command, test output covering all 5 spec examples, agent result, and a 3-line gap review tracing each gap (or confirming zero gaps) back to the spec in the chat.
    - **Assistant steps:**
      - Ask the learner to share the run command, test output, agent result, and 3-line gap review.
      - **Assessment criteria:**
        - Are the run command, test output, and agent result shared in the chat?
        - Does the output test all 5 spec examples?
        - Does the 3-line review trace each gap (or confirm zero gaps) back to the spec?
- **Drill 1B — Ambiguity Audit**
  - **Part 1 (`drill-1b-baseline-prompt`, 25m):** Give an assistant a 2 to 3 paragraph text request without a spec in your own repo or a practice repo, and list every guess it makes.
    - **Goal:** See which choices an assistant makes silently when no spec exists.
    - **Done when:** You share the prose request, agent result, and a list of at least 3 concrete silent guesses (each citing the exact code behavior) in the chat.
    - **Assistant steps:**
      - Ask the learner to share the prose request, agent code result, and list of silent guesses.
      - **Assessment criteria:**
        - Are the prose request and agent result shared in the chat?
        - Does the learner's list name at least 3 concrete silent guesses?
        - Does each guess cite the exact behavior in the code?
  - **Part 2 (`drill-1b-respec-compare`, 30m):** Rewrite the request as a clear spec, run a new assistant session, and compare both results.
    - **Goal:** Measure how much a spec improves the assistant result for the same request.
    - **Done when:** You share the new spec addressing Part 1 guesses, run command, output, and a written side-by-side comparison with specific examples in the chat.
    - **Assistant steps:**
      - Ask the learner to share the new spec, run command, output, and side-by-side comparison.
      - **Assessment criteria:**
        - Are the new spec, run command, and output shared in the chat?
        - Does the new spec address the silent guesses from Part 1?
        - Does the written comparison contrast both results with specific examples?

### Level 2: Intermediate (Contracts & Incremental Change)
- **Drill 2A — API / Contract Spec**
  - **Part 1 (`drill-2a-author-contract-spec`, 30m):** Write a spec for a stateful service or API (webhook handler or job worker) with exact data shapes, invariants, and error cases.
    - **Goal:** Practice writing a contract with exact data shapes, invariants, and error cases.
    - **Done when:** You share an API contract spec in the chat with exact request and response data shapes, at least one strict invariant, and explicit error cases and status codes.
    - **Assistant steps:**
      - Ask the learner to share their stateful API contract spec and question any missing failure mode.
      - **Assessment criteria:**
        - Is the contract spec shared in the chat?
        - Are exact request and response data shapes defined?
        - Is at least one strict invariant stated?
        - Are error cases and status codes explicitly defined?
  - **Part 2 (`drill-2a-tests-and-implement`, 30m):** In your own repo or a practice repo, have the assistant write contract tests from the spec and build the service, then share the results.
    - **Goal:** Verify that contract tests come from the spec and pass.
    - **Done when:** You share passing contract tests, the run command, test output, and a spec-to-test map linking every contract rule and error case to a test in the chat.
    - **Assistant steps:**
      - Ask the learner to share the contract tests, run command, test output, and spec-to-test map.
      - **Assessment criteria:**
        - Are the contract tests, run command, and test output shared in the chat?
        - Do all contract tests pass?
        - Does the learner's map link each test to a specific spec section?
        - Is every contract rule and error case covered by at least one test?
- **Drill 2B — Incremental Spec Delta**
  - **Part 1 (`drill-2b-spec-delta`, 20m):** Change only the Drill 2A spec to add one new requirement (rate limit or new error state).
    - **Goal:** Practice updating a spec before changing code.
    - **Done when:** You share a dated spec change section in the chat defining the new requirement, its edge cases, and testable acceptance criteria while preserving Drill 2A invariants.
    - **Assistant steps:**
      - Ask the learner to share their dated change section with no code edits.
      - **Assessment criteria:**
        - Is the dated change section shared in the chat?
        - Does it define the new requirement and its edge cases?
        - Does it include testable acceptance criteria?
        - Does it preserve existing invariants from Drill 2A?
  - **Part 2 (`drill-2b-reconcile-code`, 30m):** In your own repo or a practice repo, have the assistant update code and tests for the spec change, then verify compliance.
    - **Goal:** Make the code and tests match the updated spec.
    - **Done when:** You share the code diff, test command, passing test output for old and new tests, and a compliance check verifying every new acceptance criterion in the chat.
    - **Assistant steps:**
      - Ask the learner to share the diff, test command, test output, and compliance check.
      - **Assessment criteria:**
        - Are the diff, test command, and test output shared in the chat?
        - Do all old and new tests pass?
        - Does the compliance check verify every new acceptance criterion?

### Level 3: Advanced (Multi-Component & Adversarial Review)
- **Drill 3A — Multi-Component System Spec**
  - **Part 1 (`drill-3a-system-contracts`, 30m):** Write a spec for 2 to 3 connected parts (CLI, API, storage) with shared contracts at the top and part rules below.
    - **Goal:** Practice separating shared contracts from single-part rules.
    - **Done when:** You share a spec for 2 to 3 connected parts in the chat (shared contracts and invariants at the top, single-part rules below) and answer one cross-part edge case quiz correctly.
    - **Assistant steps:**
      - Ask the learner to share their multi-part spec, then quiz them on one cross-part edge case.
      - **Assessment criteria:**
        - Does the shared spec cover 2 to 3 connected parts?
        - Are shared contracts and invariants placed at the top?
        - Are single-part rules clearly separated below?
        - Did the learner answer the cross-part edge case quiz correctly?
  - **Part 2 (`drill-3a-phased-slices`, 30m):** In your own repo or a practice repo, have the assistant plan and build the first two small slices, then check each against the spec.
    - **Goal:** Build a multi-part system in small, verified slices.
    - **Done when:** You share the slice plan, run commands, passing test outputs for both slices, and a slice check verifying each slice against its spec section with no extra changes in the chat.
    - **Assistant steps:**
      - Ask the learner to share the slice plan, run commands, test outputs, and check for each slice.
      - **Assessment criteria:**
        - Are the slice plan, run commands, and test outputs shared in the chat?
        - Do both slices pass their tests?
        - Does the learner's check verify each slice against its spec section with no extra changes?
- **Drill 3B — Drift Reconciliation**
  - **Part 1 (`drill-3b-seed-drift`, 20m):** In your own repo or a practice repo, add 3 small differences between a working codebase and its spec, and record them in an answer list.
    - **Goal:** Create a known drift test to practice finding drift.
    - **Done when:** You share a list of 3 distinct, subtle spec-vs-code differences in the chat, each naming the exact spec rule and the code change.
    - **Assistant steps:**
      - Ask the learner to share their list of 3 spec-vs-code differences.
      - **Assessment criteria:**
        - Are 3 distinct differences shared in the chat?
        - Does each item name the exact spec rule and the code change?
        - Is each difference subtle enough to test a real audit?
  - **Part 2 (`drill-3b-audit-reconcile`, 30m):** Have an assistant compare the code and spec, find all 3 differences, and propose a fix plan.
    - **Goal:** Practice finding and fixing drift in a clear order.
    - **Done when:** You share the audit report finding all 3 Part 1 differences, your answer-key check, and a fix plan resolving each difference by updating code or spec explicitly in the chat.
    - **Assistant steps:**
      - Ask the learner to share the audit report, answer-key check, and fix plan.
      - **Assessment criteria:**
        - Are the audit report, answer-key check, and fix plan shared in the chat?
        - Did the audit find all 3 differences from Part 1?
        - Does the fix plan resolve each difference by updating code or spec explicitly?
- **Drill 3C — Adversarial Spec Review**
  - **Part 1 (`drill-3c-adversarial-attack`, 25m):** Share a complex spec and have an adversarial reviewer find ways code could obey the exact words while breaking intent.
    - **Goal:** Find weak spots in a spec before code is written.
    - **Done when:** You share your complex spec and a numbered weak-spot list in the chat (each explaining how code obeys the words while breaking intent), and confirm which weak spots are real risks.
    - **Assistant steps:**
      - Ask the learner to share their complex spec, act as an adversarial implementer to list loopholes, and ask the learner to submit their numbered weak-spot list.
      - **Assessment criteria:**
        - Are the spec and numbered weak-spot list shared in the chat?
        - Does each weak spot explain how code could obey the words but break intent?
        - Does the learner confirm which weak spots are real risks?
  - **Part 2 (`drill-3c-patch-loopholes`, 25m):** Fix every weak spot in the spec and run the adversarial review again.
    - **Goal:** Close each weak spot so the spec matches your exact intent.
    - **Done when:** You share the patched spec fixing every Part 1 weak spot and the second-review results confirming no remaining intent violations in the chat.
    - **Assistant steps:**
      - Ask the learner to share the patched spec, test each loophole from Part 1 again, and confirm whether each is closed.
      - **Assessment criteria:**
        - Are the patched spec and second-review results shared in the chat?
        - Does every weak spot from Part 1 have a matching spec fix?
        - Does the second review confirm no remaining intent violations?

---

## 5. Self-Assessment Rubric & Improvement Loop

Score each finished spec from **1 (Weak)** to **3 (Strong)** across five areas:

- **Clarity & Scope**
  - 1 — Weak: Unclear goals; no non-goals; extra changes
  - 2 — Adequate: Clear goals; some limits stated
  - 3 — Strong: Clear goals and non-goals; no extra changes
- **Contracts & Invariants**
  - 1 — Weak: Data shapes not stated; no invariants
  - 2 — Adequate: Main contracts stated; some rules implied
  - 3 — Strong: Exact data shapes and explicit invariants
- **Edge Cases**
  - 1 — Weak: Normal case only
  - 2 — Adequate: Main error cases listed
  - 3 — Strong: Boundary, timing, and error cases stated
- **Verifiability**
  - 1 — Weak: Vague checks like "works well"
  - 2 — Adequate: Testable checks with few examples
  - 3 — Strong: Clear pass-or-fail checks with exact examples
- **Agent Autonomy**
  - 1 — Weak: Needed 3 or more fix turns
  - 2 — Adequate: Needed 1 or 2 small fixes
  - 3 — Strong: Built correctly on the first try or in planned slices

**Common failure modes:**
- **Underspecification:** The assistant invents features or picks wrong errors. Fix: add examples, contracts, and Non-Goals.
- **Over-constraining:** The spec forces internal code style. Fix: define behavior and contracts, not internal layout.
- **Spec-Code Drift:** Tests pass, but the spec is outdated. Fix: check that the spec is updated before finishing.

### Chunk 5.1 — Rubric Scoring (`rubric-score-specs`, 25m)
**Goal:** Measure spec quality with the rubric instead of guesswork.  
**Done when:** You share 3 finished specs, a 5-area score sheet matching the evidence in each spec, and one lowest-scoring area with its concrete failure mode in the chat.

**Assistant steps:**
- Ask the learner to share 3 finished specs, their 5-area score sheet, and the cause of their lowest score.
- Challenge any score that does not match the evidence in the specs.
- **Assessment criteria:**
  - Is a score sheet for 3 specs across all 5 areas shared in the chat?
  - Does each score match the evidence in the spec?
  - Is one lowest-scoring area clearly named with a concrete failure mode?

### Chunk 5.2 — Template Refinement & Baseline (`rubric-update-checklist`, 20m)
**Goal:** Turn your weakest area into one clear check for your next 3 specs.  
**Done when:** You share one concrete, testable new template check tied to your weakest area from Chunk 5.1 and your calculated first-try success rate in the chat.

**Assistant steps:**
- Ask the learner to share their weakest area, one concrete new template check, and their first-try success rate.
- Confirm the check is testable, then mark the course complete.
- **Assessment criteria:**
  - Is the new template check shared in the chat?
  - Is the check concrete, testable, and tied to the weakest area from Chunk 5.1?
  - Is the first-try success rate calculated and shared in the chat?

---

## Progress Log

If the assistant can edit files, it updates both this table and the matching YAML frontmatter `todos[].status` field so they stay in sync. If it cannot edit files, it states the chunk status and verdict in the chat so the learner can resume from chat history.

- **Status values:** `pending` (not started or `fail`), `in_progress` (`partial`), `completed` (`pass`).
- **Completed (date):** `YYYY-MM-DD` when `Status` is `completed`; blank otherwise.
- **Output:** Short label or file path for the submitted work (for example, `chat: 3 definitions`); blank until work is submitted.
- **Notes:** Verdict (`pass`, `partial`, or `fail`) and one short note if needed.

| Chunk | Status | Completed (date) | Output | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `foundations-concepts` | pending | | | |
| `foundations-ambiguity-drift` | pending | | | |
| `anatomy-core-sections` | pending | | | |
| `anatomy-contracts-criteria` | pending | | | |
| `loop-spec-plan` | pending | | | |
| `loop-implement-verify-refine` | pending | | | |
| `drill-1a-author-utility-spec` | pending | | | |
| `drill-1a-run-and-score` | pending | | | |
| `drill-1b-baseline-prompt` | pending | | | |
| `drill-1b-respec-compare` | pending | | | |
| `drill-2a-author-contract-spec` | pending | | | |
| `drill-2a-tests-and-implement` | pending | | | |
| `drill-2b-spec-delta` | pending | | | |
| `drill-2b-reconcile-code` | pending | | | |
| `drill-3a-system-contracts` | pending | | | |
| `drill-3a-phased-slices` | pending | | | |
| `drill-3b-seed-drift` | pending | | | |
| `drill-3b-audit-reconcile` | pending | | | |
| `drill-3c-adversarial-attack` | pending | | | |
| `drill-3c-patch-loopholes` | pending | | | |
| `rubric-score-specs` | pending | | | |
| `rubric-update-checklist` | pending | | | |
