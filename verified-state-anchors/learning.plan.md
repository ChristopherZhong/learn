---
name: Verified-State Anchors for AI Agents Learning Plan
overview: Learn to make AI agents checkable by requiring small, structured state anchors validated by a deterministic checker, and to prove the gain with a frozen replay eval instead of trusting fluent self-report. The plan has 14 ordered chunks. Each chunk takes 30 minutes or less.
todos:
  - id: failure-modes
    content: "[20m] Classify 3 confident-but-wrong agent failures in chat"
    status: pending
  - id: what-is-an-anchor
    content: "[20m] Define latent anchors vs verified-state anchors in chat"
    status: pending
  - id: evidence-anchors-help
    content: "[25m] Read the anchor evidence and state what it does and does not prove"
    status: pending
  - id: anchor-schema
    content: "[30m] Design an anchor schema for one agent action in chat"
    status: pending
  - id: deterministic-checker
    content: "[30m] Specify checker verdicts PASS/STALE/MISMATCH/UNKNOWN_ENTITY/INVALID/MISSING in chat"
    status: pending
  - id: registry-and-freshness
    content: "[25m] Design a canonical entity registry and freshness windows in chat"
    status: pending
  - id: theater-test
    content: "[25m] Design the A0/A1/A2/A3 anchor-theater test in chat"
    status: pending
  - id: frozen-replay-eval
    content: "[30m] Design a frozen replay eval with dev/frozen split in chat"
    status: pending
  - id: routing-and-escalation
    content: "[25m] Design confidence routing and escalation rules in chat"
    status: pending
  - id: shadow-mode
    content: "[25m] Write a shadow-mode rollout plan in chat"
    status: pending
  - id: gating-and-failure-policy
    content: "[25m] Write gating and checker-down failure policy in chat"
    status: pending
  - id: drill-build-checker
    content: "[30m] Drill: share a minimal checker implementation and test output in chat"
    status: pending
  - id: drill-adversarial-anchors
    content: "[30m] Drill: attack your own anchors with stale/wrong-entity cases in chat"
    status: pending
  - id: ship-kill-bars
    content: "[20m] Write pre-registered ship/kill bars and a self-assessment in chat"
    status: pending
---

# Verified-State Anchors for AI Agents Learning Plan

**Goal:** Make an AI agent's actions checkable — before it acts or asserts live state, it emits a small structured anchor that a deterministic checker validates — and prove the improvement with a frozen replay eval rather than vibes.
**Prerequisite:** Basic comfort reading/writing a short script helps for Chunk 5.1; all other chunks are design/discussion.

**Pacing:** 14 ordered chunks. Each chunk takes 30 minutes or less. Bring one real agent you use (coding assistant, home-automation agent, research agent) as your running example.

### Key Terms
- **Anchor:** A small, structured, checkable intermediate representation emitted before an answer or action — e.g. intermediate values in a reasoning trace, or `{entity, claimed_state, source, observed_at, intended_action, expected_post_state, confidence}` before a tool call.
- **Latent anchor:** Model-generated intermediate tokens interleaved with silent/latent computation, giving the model an explicit scratchpad checkpoint.
- **Verified-state anchor:** An anchor about the external world that a checker validates against an independent source before the action proceeds.
- **Checker:** Deterministic (non-LLM) code that validates an anchor's schema, entity identity, freshness, and — for high stakes — independently re-reads the claimed state.
- **Anchor theater:** Anchors that look rigorous but change nothing, because nothing verifies them. Fluent text is not evidence.
- **Frozen replay eval:** A hashed, held-out set of past tasks replayed against mocks/snapshots, scored identically before and after a change; never tuned on.
- **Escalation:** Routing a low-confidence or mismatched case to a stronger model or a human, with the anchor attached, instead of guessing.

---

## 1. Why Anchors

### Chunk 1.1 — Confident but Wrong (`failure-modes`, 20m)
**Goal:** Name the failure mode anchors exist to kill.
**Done when:** You classify 3 agent failures in chat by type and name the check that would have caught each.

- Agents rarely fail by saying "I don't know." They fail fluently: wrong entity (right name, wrong device/file/person), stale state (true an hour ago), false success ("done" when the tool errored), and unverified assertion (a live-state claim sourced from memory).
- Self-report cannot fix this: asking the same model "are you sure?" produces more fluent text, not evidence.

**Assistant steps:**
- Ask the learner for 3 real or realistic failures from their running example, one at a time.
- For each, ask: wrong entity, stale, false success, or unverified assertion? What independent check would have caught it?
- Quiz: "The agent says the deploy succeeded and shows a green checkmark it generated itself. Which failure type, and why doesn't asking it to double-check help?"
- **Assessment criteria:**
  - Are 3 failures written in chat, each classified?
  - Does each name an independent check (not "ask the model again")?
  - Was the quiz answered correctly?

### Chunk 1.2 — What an Anchor Is (`what-is-an-anchor`, 20m)
**Goal:** Separate latent anchors (inside reasoning) from verified-state anchors (about the world).
**Done when:** You write one-sentence definitions of both, plus the rule that unifies them.

- **Latent anchor:** during reasoning, the model periodically emits explicit intermediate values (a running total, a frontier set, a checkpoint expression) instead of carrying everything silently. The tokens are a scratchpad the next steps can read.
- **Verified-state anchor:** before acting, the agent emits structured claims about external state that code — not the model — validates.
- **Unifying rule:** progress must pass through a small representation that something else can check. If nothing checks it, it's decoration.

**Assistant steps:**
- Ask for the two definitions and the unifying rule, one at a time.
- Quiz: "An agent writes a detailed plan in prose, then acts. Is the plan an anchor? What would make it one?"
- **Assessment criteria:**
  - Both definitions written, clearly distinct?
  - Unifying rule mentions checking by something other than the author?
  - Quiz answered correctly?

### Chunk 1.3 — Evidence Anchors Help (`evidence-anchors-help`, 25m)
**Goal:** Read real results without over-claiming them.
**Done when:** You state 2 things the evidence supports and 2 it does not.

- In one controlled study (Qwen3 models, synthetic multi-hop + GSM8K-style tasks, Dec 2026), every figure below is labeled [calib] (calibration/dev sets, used for design choices) or [frozen] (locked, never tuned on) — model that discipline in your own evals. Pure silent/latent reasoning scored ~0% on exact-arithmetic and word-problem families at every scale (1.7B–8B) [calib]. Adding model-generated anchor tokens broke that wall: an 8B anchor model reached 67.8% dev @25.2 tokens vs 43.8% silent [calib]; richer anchors reached 88.4% dev @62.6 / 90.4% fresh @62.0 / 77.8% GSM-heldout @33.2 tokens [CALIBRATION ONLY — frozen not yet scored for rich anchors], near explicit chain-of-thought accuracy (89.8/90.2/73.6% @106.4/103.2/94.2 tokens [calib]) at ~60% of its tokens.
- Routing by family (anchor for some task types, explicit for others) beat either alone: 93.0% dev @86.3 tokens / 90.8% fresh @87.1 [calib]. The frozen, never-tuned test confirmed the direction for the original anchor: standalone 52.6% @25.7 tokens synthetic / 57.8% @19.1 GSM [frozen]; best frozen routing policy 80.8% @97.9 tokens vs 79.0% explicit-only @118.9 [frozen synthetic]; GSM anchor-first escalation 68.8% @70.9 vs 68.4% explicit @91.2 [frozen GSM], with the escalation threshold (-0.0516) pinned from calibration, never tuned on frozen.
- Richer anchors are not universally free: they lifted arithmetic/word/state families but regressed branching/search from 78% to 60% dev [calib] (16% anchors-exact; 40 of 58 dev errors) — a branch format collision hurt one family while helping others. Check per-family results, not just the headline.
- Honest negatives from the same study, named so you can recognize the patterns: doubling training steps was a wash (fresh 63.8%→62.2% [calib]); skewed fresh-data retraining was worse and hurt entity/branching families; a recurrent-depth model's exit gate was null (32.4% vs 43.8% silent [calib]); latent-depth sweeps were flat with the arithmetic wall stuck at 0–1%; self-consistency voting was ≤ greedy at 3–5x the tokens; joint encoder+decoder training was negative at smoke scale; a 3-tier cascade was dominated by the simpler 2-tier routing at every setting; and "why" explanations decoded from latents were fluent but causally inert — the model recomputed from the prompt. Explanation ≠ readout.
- Caveats: synthetic template tasks, single seed, small models. Direction and mechanism are the lesson, not the exact numbers. **Transfer warning:** this study tests latent anchors inside reasoning (arithmetic), not verified-state anchors checked against the external world — the claim that a deterministic checker helps agent actions is a hypothesis the rest of this plan tests, not a result this study proves. Do not cite these numbers as evidence for the checker.

**Assistant steps:**
- Ask for 2 supported claims and 2 unsupported claims, one at a time.
- Quiz: "Your agent's explanations sound perfect. What experiment would show whether they reflect its actual state?"
- **Assessment criteria:**
  - 2 supported + 2 unsupported claims written, consistent with the material?
  - Caveats (synthetic/single-seed) named unprompted or after one prompt?
  - Quiz proposes a causal/shuffle/patch-style test, not more inspection?

## 2. Designing Anchors and the Checker

### Chunk 2.1 — Anchor Schema (`anchor-schema`, 30m)
**Goal:** Design the anchor your agent must emit before one real action.
**Done when:** Your schema is written in chat with every field justified by a failure it prevents.

- Starting point: `entity_id` (canonical, not display name), `claimed_state`, `source` (which tool/read produced it), `observed_at` (timestamp of the read, never from memory), `intended_action`, `expected_post_state`, `confidence` (0–1).
- Scope rule: anchors are required for mutating/state-changing actions and final live-state assertions. Read-only discovery doesn't need one — anchoring everything teaches the agent to fill forms, not to check.

**Assistant steps:**
- Ask the learner to pick one mutating action and draft the schema field by field.
- For each field ask: "Which Chunk 1.1 failure does this prevent? What breaks if we delete it?"
- **Assessment criteria:**
  - Schema written with canonical ID, source, and observed_at?
  - Every field justified by a named failure?
  - Scope rule stated (what does NOT need an anchor)?

### Chunk 2.2 — The Deterministic Checker (`deterministic-checker`, 30m)
**Goal:** Specify the checker — the actual mechanism. The anchor text alone does nothing.
**Done when:** You define verdicts and the action each verdict forces.

- Verdicts: `PASS` (schema/ID/freshness valid, pre-action re-read matches), `STALE` (observed_at outside its freshness window), `MISMATCH` (independent re-read disagrees), `UNKNOWN_ENTITY` (ID not in registry), `INVALID` (malformed anchor, or a `source` that names no verifiable read), `MISSING` (no anchor where one is required). `INVALID`/`MISSING` block exactly like `MISMATCH` — a default-to-PASS on bad input is the bug Chunk 5.1 exists to catch.
- Pre- vs post-action: the checker can only re-read *current* state. `expected_post_state` is uncheckable before acting — it is a prediction to verify *after* the action (post-check), not a precondition. Keep the two checks separate; a pre-action `PASS` never guarantees the action landed.
- Rules: no anchor = no action. `MISMATCH`/`UNKNOWN_ENTITY` never proceed silently. The checker is ordinary code with tests — if an LLM judges the anchor, you've built theater with extra steps.

**Assistant steps:**
- Ask for the verdict table: verdict → forced action, one row at a time.
- Quiz: "The anchor is perfectly formatted but the re-read disagrees. The agent insists it's right. What happens, and who decides?"
- **Assessment criteria:**
  - All 6 verdicts defined with forced actions, incl. INVALID/MISSING blocking?
  - Checker explicitly deterministic, with a reason?
  - Quiz: checker wins, agent does not self-override?

### Chunk 2.3 — Registry and Freshness (`registry-and-freshness`, 25m)
**Goal:** Make entity identity and time un-gameable.
**Done when:** You define your canonical registry and a freshness window per state type.

- Display names collide ("the kitchen light", "final_v2"); canonical IDs don't. The registry maps IDs → type, location/owner, and how to re-read state. It is owned by the checker side, read-only to the agent — an agent that can edit the registry can legitimize its own mistakes.
- Freshness windows differ by state: a light's on/off state is stale in seconds; a calendar event in minutes; a file's existence until something writes. One global window is always wrong.

**Assistant steps:**
- Ask for 3 entity types with ID scheme, re-read method, and freshness window each.
- Quiz: "Why must the registry be read-only to the agent? Give a concrete exploit if it isn't."
- **Assessment criteria:**
  - 3 entity types with canonical IDs and re-read methods?
  - Freshness windows differ and are justified?
  - Quiz names a concrete self-legitimizing exploit?

## 3. Proving It Works

### Chunk 3.1 — The Theater Test (`theater-test`, 25m)
**Goal:** Design the experiment that separates mechanism from decoration.
**Done when:** You define arms A0–A3 and the result pattern that would kill the idea.

- **A0** baseline agent. **A1** prompt-only anchors (agent writes anchors, nothing checks). **A2** anchors + checker. **A3** anchors + checker + independent re-read + escalation.
- A1 vs A2 is the theater test: if A1 ≈ A2, the text was doing the work (or nothing was). If A2 > A1, the checker is the mechanism.
- Pre-register kill criteria before running: e.g. kill if A1≈A2≈A0, or false-blocks >10% after one tuning pass on dev data.

**Assistant steps:**
- Ask for the 4 arms in the learner's own system, then their kill criteria.
- Quiz: "A1 improves over A0 by 6 points, A2 by 7. What do you conclude, and what do you ship?"
- **Assessment criteria:**
  - 4 arms defined for the learner's system?
  - Kill criteria written before any results?
  - Quiz concludes prompt effect dominates; checker not yet justified?

### Chunk 3.2 — Frozen Replay Eval (`frozen-replay-eval`, 30m)
**Goal:** Build the measurement that makes ship/kill decisions honest.
**Done when:** You specify corpus, split, mocks, and metrics in chat.

- Corpus: ~100 dev + ~100 frozen cases seeded from real failure modes (wrong entity, stale state, false success), sanitized of private data. Frozen set is hashed and held out; tune only on dev, score frozen once per decision.
- Replay against mocks/snapshots so runs are repeatable and side-effect-free.
- Noise floor: with n≈100 frozen cases, small deltas are inconclusive — a few points can be sampling noise. Use paired tests (e.g. McNemar on the same cases) and treat sub-noise-floor differences as "no decision yet," not wins.
- Metrics: task success, wrong-entity rate, stale-state rate, unverified-claim rate, false-success rate, escalation precision/recall, median latency/token cost. Accuracy alone hides exactly the failures anchors target.

**Assistant steps:**
- Ask for corpus sources, split discipline, and metric list, one at a time.
- Quiz: "Your frozen score improves every week. Why is that a red flag, not a triumph?"
- **Assessment criteria:**
  - Dev/frozen split with hash/held-out discipline stated?
  - Metrics include wrong-entity and false-success, not just success?
  - Quiz identifies tuning-on-frozen / leakage?

### Chunk 3.3 — Routing and Escalation (`routing-and-escalation`, 25m)
**Goal:** Spend verification and stronger models only where they pay.
**Done when:** You write routing rules with thresholds and what escalates where.

- Not every task needs the expensive path: in the anchor study, family routing beat both always-anchor and always-explicit. For agents: cheap path for low-stakes/high-confidence, checker re-read for mutating actions, escalation (stronger model/human, anchor attached) on mismatch or low confidence.
- Confidence must be calibrated, not vibes: measure whether the agent's stated confidence predicts correctness on dev data before routing on it. (Analogy only: in the latent-anchor study, mean top-1 logprob was a strong correctness signal, AUC ~0.86–0.92 — after an MLX `mx.topk` ascending-order bug that made it look inverted (AUC 0.05–0.21) was caught and corrected to 0.86–0.92 — hand-check your signal's direction on raw rows before believing a surprising result. Model-internal logprobs are not agent-stated confidence; do not import that AUC as your calibration evidence. Sanity-check your signal's direction.)

**Assistant steps:**
- Ask for 3 routing rules: condition → path, with thresholds.
- Quiz: "Confidence is high but the checker says MISMATCH. Which wins, and why?"
- **Assessment criteria:**
  - 3 rules with explicit conditions/thresholds?
  - Calibration check planned before trusting confidence?
  - Quiz: checker wins; confidence is a claim, re-read is evidence?

## 4. Rollout

### Chunk 4.1 — Shadow Mode (`shadow-mode`, 25m)
**Goal:** Deploy without risking the live system.
**Done when:** You write a shadow plan: what logs, what compares, what ends shadow mode.

- Shadow: anchors required and checked, verdicts logged, but nothing blocked. Compare verdicts against outcomes: how often would PASS have been wrong, how often would a block have been a false block?
- Exit criteria are numbers decided in advance (e.g. false-block rate <5% on N actions), not "feels ready."

**Assistant steps:**
- Ask for shadow logging fields and numeric exit criteria.
- Quiz: "Shadow shows 0 mismatches in 200 actions. Ship the gate, or suspect the checker? What do you check first?"
- **Assessment criteria:**
  - Logging captures verdict + outcome for comparison?
  - Numeric exit criteria written?
  - Quiz suspects a checker that never fires; proposes a seeded-fault test?

### Chunk 4.2 — Gating and Failure Policy (`gating-and-failure-policy`, 25m)
**Goal:** Decide what blocks, and what happens when the checker itself is down.
**Done when:** You write phase order and checker-down policy.

- Phases: eval-first (zero live changes) → shadow → gate low-stakes actions → high-stakes escalation. Each phase transition is a human decision with eval numbers attached.
- Checker-down: fail closed on writes (no unverified mutation), fail open-but-labeled on reads ("unverified" is stated, never silent). The asymmetry is the point: a delayed write is recoverable, a wrong write may not be.

**Assistant steps:**
- Ask for the phase list with entry criteria, then checker-down policy for reads vs writes.
- Quiz: "Checker is down and the user is in a hurry. Agent proposes proceeding 'just this once' on a write. Your policy says?"
- **Assessment criteria:**
  - Phases ordered eval → shadow → low → high, with human gates?
  - Fail-closed writes / labeled-open reads, with reasoning?
  - Quiz holds the line or names the explicit human override path?

## 5. Drills

### Chunk 5.1 — Build a Minimal Checker (`drill-build-checker`, 30m)
**Goal:** Prove the design in code, however small.
**Done when:** Checker code and test output are shared in chat, including one PASS and one MISMATCH.

- Minimal viable checker: parse anchor, validate schema, look up entity in a stub registry, check freshness, compare claimed vs stubbed re-read, emit verdict. ~50 lines is enough.
- Tests must include: valid PASS, stale timestamp, unknown entity, mismatched state, invalid anchor, missing anchor.

**Assistant steps:**
- Ask the learner to share code, then test output, one at a time. Do not write the code for them.
- Ask what surprised them; quiz on the missing-anchor case.
- **Assessment criteria:**
  - Code shared in chat and runs?
  - All 6 test cases present with correct verdicts?
  - No-anchor case blocks rather than defaults to PASS?

### Chunk 5.2 — Attack Your Own Anchors (`drill-adversarial-anchors`, 30m)
**Goal:** Find how a fluent agent games your system.
**Done when:** You present 3 attacks and the defense or accepted risk for each.

- Attack ideas: anchor copied from a previous correct action (stale but well-formed); correct entity, wrong expected_post_state so false success passes; confidence inflated to dodge escalation; source field naming a read that never happened.
- For each: does the checker catch it, does escalation catch it, or is it accepted residual risk — stated plainly?

**Assistant steps:**
- Ask for attacks one at a time; push for at least one the current design misses.
- Quiz: "Which of your 3 attacks would A1 (prompt-only) also stop? What does that tell you?"
- **Assessment criteria:**
  - 3 concrete attacks written?
  - Each has defense or explicitly accepted risk?
  - At least one genuine miss found and owned?

### Chunk 5.3 — Ship/Kill Bars and Self-Assessment (`ship-kill-bars`, 20m)
**Goal:** End with pre-registered bars you could actually run.
**Done when:** Ship bars, kill bars, and your weakest area are written in chat.

- Keep bars above the n≈100 noise floor (Chunk 3.2): a +5pp frozen bar is near the edge of what ~100 cases can resolve, so pair it with paired tests (e.g. McNemar) rather than raw deltas.
- Example bars: ship if frozen success +5pp over A0, wrong-entity and false-success rates halved, median latency ≤+30%. Kill if A1≈A2≈A0 or false-blocks >10%.
- Self-assessment: which chunk's design is weakest in your system, and what is the cheapest test that would expose it?

**Assistant steps:**
- Ask for ship bars, kill bars, weakest area, cheapest exposing test — one at a time.
- Final quiz: "State the whole idea in two sentences: what changes, and how you'll know it worked."
- **Assessment criteria:**
  - Ship and kill bars numeric and pre-registered?
  - Weakest area + cheapest test named?
  - Two-sentence summary mentions checker + frozen eval?

---

## Progress Log

| Chunk | Status | Completed (date) | Output | Notes |
| --- | --- | --- | --- | --- |
| failure-modes | pending |  |  |  |
| what-is-an-anchor | pending |  |  |  |
| evidence-anchors-help | pending |  |  |  |
| anchor-schema | pending |  |  |  |
| deterministic-checker | pending |  |  |  |
| registry-and-freshness | pending |  |  |  |
| theater-test | pending |  |  |  |
| frozen-replay-eval | pending |  |  |  |
| routing-and-escalation | pending |  |  |  |
| shadow-mode | pending |  |  |  |
| gating-and-failure-policy | pending |  |  |  |
| drill-build-checker | pending |  |  |  |
| drill-adversarial-anchors | pending |  |  |  |
| ship-kill-bars | pending |  |  |  |
