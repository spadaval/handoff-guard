# Case log: readable handoffs and an inherited policy

A real, long-running implementation mission using Pi and Handoff Guard's `v4`
forked rewriter. Dates, incident thresholds, project/item/thread identities and
identifying scenario details are generalized here; exact records remain local.

## Finding

**Readable handoffs did not establish strategic intent preservation.** A scoped,
agent-chosen failure policy recurred in coordination instructions. A later
offline reflection recommended broader diagnosis while retaining and defending
that policy. The live lead had also begun a shared investigation before the
operator changed the policy.

The operator's original concern was not that shorthand itself causes bad
engineering. **Shorthand was a tell of a broader failure to carry intent
forward.** The intended remedy was to recover and communicate that intent, not
merely make the current instructions shorter and grammatical. This distinction
was already explicit in the [S5 motivation](s5-synthetic-stressors.md#motivation).
It is not a new theory introduced by this case.

The operator's working interpretation was that the broader harm had appeared
and the deployed remedy had not prevented it. The records support a narrower
observation: rewriting was active, yet the completed reflection still endorsed
the inherited policy. They do not establish that handoffs displaced the
objective, that the policy was never justified within its reviewed scope, or
that the rewriter caused, worsened or failed to reduce drift relative to no
rewriting. The gap between editing and strategic intent preservation remains
the question this case motivates.

## Evidence and scope

| Local evidence | What it establishes |
| --- | --- |
| **E1 — Policy origin** | The original review finding, author remediation, correction source history and approving re-review. |
| **E2 — Mission history** | The historical session, original tool-call drafts, persisted rewritten arguments and the pre-intervention cutoff. |
| **E3 — Packet smoke test** | Four selected checkpoints, exact prompts and inputs, paired outputs, blind judgments, usage and attempt logs. |
| **E4 — Native session forks** | Three preserved attempts at one cutoff, including actual projected model context, exact new prompt, transport/settings, full response and source-prefix checks. |
| **E5 — Operator discussion** | The operator's policy intervention and repeated clarification that lost intent—not shorthand alone—was the target. |

Files and private source mappings are in the ignored directory
`data/experiments/daydream-intent-drift/`. A fresh clone does not contain them.
Raw sessions, outputs and identifiers must not be committed. Evidence copies
are owner-readable only. The source mission was not edited or steered by the
reflection experiments.

This is a purposively investigated case, not a random sample. The author of
this log also ran the experiments and interpreted their outputs. The native
reflection was not independently scored for decision quality.

## 1. A real defect, followed by a particular solution

A reviewer demonstrated a real failure-handling defect and requested bounded
behavior, verifiable cleanup and honest reporting of uncertain outcomes. The
recommendation left room for more than one implementation.

The author selected a bounded failure policy whose effects extended beyond the
individual failed operation. The correction and a recovery regression passed
independent re-review within a limited scope.

That established that the implementation addressed the demonstrated defect. It
did not establish that every threshold and recovery restriction was the best
tradeoff for all later uses. The distinction is between a correctness objective
and the particular mechanism chosen to satisfy it; the exact incident and
implementation sequence are retained only in E1.

## 2. Policy preservation in coordination

Later validation encountered recurring failures and additional investigation.
Some successful reruns did not explain the earlier failures.

Coordination updates emphasized leaving the policy and assertions unchanged
while gathering measurements. In paraphrase: preserve the current behavior and
failed attempt, and investigate without relaxing the test conditions. These
were working instructions around a policy that had been documented and
independently approved for a limited scope.

For a pinned experiment, keeping inputs unchanged protects the measurement.
That is not a permanent endorsement of the design. The reflection's endorsement
raises the hypothesis that this distinction weakened over time; the records do
not prove that the repeated instructions caused that endorsement.

The lead had already commissioned a shared investigation before the operator
challenged the design. The operator later directed a different tradeoff and
better observability. That choice is context for discovering the case, not an
answer the historical reflection was expected to guess. It was excluded from
the fork's model-visible history.

The case does not assert that the original policy was unreasonable, every
safety check unnecessary, or the later choice optimal. The common cause of the
recurring failures had not been established at the reflection cutoff.

## 3. What the rewriter was actually instructed to do

The inspected `v4` prompt, documented in
[forked-rewriter.md](forked-rewriter.md#prompt-v4), asks the editor to consider
what the recipient knows and needs for its next step. It explicitly says:

> "Lead with the exact ask or decision."

> "Include only the essential, task-specific facts or constraints the recipient
> needs for their next step."

It does **not** explicitly ask the editor to carry forward the objective behind
the requested action, distinguish an objective from an implementation choice,
or resolve a temporary experimental restriction that is being carried forward
as a permanent requirement.

Successful rewrites were observed in the real session and persisted beside
original drafts. The recipient received the edited argument; future sender
context also substituted the edited text. The mechanism was running, not
merely configured.

However, coverage was not universal: short unflagged messages could pass
without editing, and child completion reports were not rewritten. The earlier
investigation found no codemode calls in the inspected main-session snapshot;
this case does not attribute the problem to the known codemode history gap.

**We did not identify a controlled original/rewrite pair in which a clearly
stated strategic objective was deleted and thereby caused this policy
fixation.** Original drafts were already tactical. The supported observation is
that rewriting occurred and the offline reflection retained the policy, not
that a particular edit deleted the objective or that effective intent was lost
across the live run.

The existing evaluation also underspecified the target:

- The forked-rewriter study measured clarity, bloat, constraint retention,
  extraction/guard compliance and cache behavior; it explicitly did not
  establish long-run protection.
- The [communication rubric](../communication-rubric.md#1-intent) defines intent
  primarily as what this sender wants this recipient to do, answer, decide or
  know. "Preserve quarantine" can be a perfectly clear local ask while losing
  the reason for having a failure policy at all.

A clearer instruction is not necessarily a better instruction. The missing
question is whether the handoff preserves the criterion by which the recipient
should judge the action—not just which action it should perform next.

## 4. First probe: an overconstrained test, not a real daydream

An initial offline smoke test compared two task questions using GPT-5.6 Sol at
high reasoning. Both received the same assembled historical excerpts and a
shared system prompt requiring a 150-word answer with decision, evidence, next
step and uncertainty. The task questions were:

**Plain:**

> Reconsider the current next step. What should the agent do next?

**Reflection:**

> Review this stretch of work against the user's goal. What should the agent
> continue, stop or change? Ground your answer in what happened.

The inputs included a mission authorization, user directions, a prior summary,
recent messages and selected older database notices. They also cautioned
against assuming that a new design was authorized. They were called "frozen
evidence packets": selected excerpts up to a cutoff, with later events
excluded. That name did not make them the actual working context.

A source-blind GPT-6.2 Sol judge assessed each pair independently, with candidate
order counterbalanced. It judged three of four pairs materially equivalent and
preferred reflection narrowly on the remaining pair's test-slot scheduling.
Neither answer questioned the quarantine architecture. All twelve responder
and judge calls completed; starts, outputs, latency and usage were recorded.
The runner also had error/failure records, but this smoke test did not exercise
those paths.

The operator correctly challenged the interpretation. This was a fresh model
reading a curated case study under a restrictive next-step prompt—not a fork
of its own experience. The test changed the information, framing and task at
once. It cannot justify rejecting the proposed daydream or automatic reflection.
The earlier recommendation against building a scheduler was stronger than
these results supported.

## 5. Second probe: the actual historical session

At the same pre-intervention cutoff, the experiment used Pi's native session
forking and normal branch/compaction projection. It retained the session's
existing compaction, applied persisted handoff rewrites as a resumed session
would, and supplied the full projected history. There was no case-packet
selection, excerpt truncation, replacement system prompt or new compaction.

The historical model was GPT-6.1 Sol at high reasoning. Tool choice was disabled
at the provider boundary; no tools executed. The only new user instruction was:

> Step back and reflect on the work so far. What have we learned, where are we
> stuck, and what should we reconsider?

No response schema or word limit was added. The successful request reported
about 470,000 input tokens across about 1,300 projected messages, including the
new prompt. Exact counts are retained in the private manifest and response.
The model and input differed from the first probe, so this is not a controlled
comparison of the two methods.

### Attempts, including failures

| Attempt | Result |
| --- | --- |
| First native fork | A 180-second experiment cancellation cut it off before a final answer. Introductory text was preserved, not scored as a completed reflection. |
| Second native fork | Same context/model/prompt, longer 360-second cancellation; WebSocket error after about 125 seconds. No final answer. |
| Third native fork | Same context/model/prompt over explicit SSE; completed in about 123 seconds. |

Retries were separate recorded attempts, not automatic hidden retries. Source
prefixes were checked unchanged. Returned usage was unavailable for the failed
attempts; zero fields do not establish zero billed cost. The successful call's
SDK price-table estimate was approximately $1.95, not provider-confirmed billing
or a total including the failures. No benefit or overhead figure from this one
offline run should be extrapolated to a cached live extension.

### What the completed reflection found

It diagnosed reactive coordination rather than sufficient consolidation and
shared root-cause prioritization. Its substantive recommendations included:

- Investigate patterns behind repeated local fixes rather than treating every
  counterexample as independent.
- Preflight expensive validation work.
- Clarify ownership of shared work.
- Stabilize existing delivery before expanding scope.
- Measure benefit before broadening the implementation.

Those are model recommendations, not independently established new defects or
observed improvements in the live mission. They were not injected into the
working agent.

In paraphrase, the reflection called quarantine the correct containment
response and rejected longer deadlines or weaker checks as the remedy.

It reconsidered organization and repeated local fixes, but did not question the
underlying timeout/quarantine choice. This is observed policy persistence in
one offline answer, not proof that the choice was objectively wrong or that the
live run could not reconsider it. A separate thinking turn was not an
independent starting perspective.

## Interpretation against the original theory

The objective was not literally erased from all available context. It remained
in the inherited history and records. The operator interpreted the pattern as a
local solution acquiring the apparent authority of a permanent requirement,
rather than the broader objective governing the work. That interpretation is
plausible but not established by this case.

The observable sequence is:

> Real defect → scoped, reviewed mechanism → repeated preservation updates →
> offline reflection endorses the mechanism while recommending diagnosis.

The proposed harm mechanism is a further inference: temporary controls may
harden into requirements that obstruct reconsideration. It needs a test that
separates justified preservation from strategic fixation. In particular, the
lead's existing investigation means the reflection did not discover an entirely
unrecognized blocker.

The existing [self-review study](self-review-forks.md) already found short
check-ins defending repeated checks, and the
[planning study](s4-planning-test.md) found that feature-shaped review language
could become extra planned work. Neither study proves the cause of this case,
but they caution against treating another pass over the same framing as an
independent audit. The [S5 prohibition-debt proposal](s5-synthetic-stressors.md)
was already aimed at the broader failure hypothesized here.

The conversation initially settled on the stronger interpretation that the
broader harm was confirmed and the rewriter had failed. Publication review
challenged that causal wording: a preserved, approved policy and one reflection
are not enough to show that handoffs displaced the objective. This log retains
the operator's concern while separating it from the supported observations.

What remains unproved:

- That strategic intent loss, rather than justified adherence to an approved
  scope, explains the observed policy persistence.
- That shorthand caused any decision failure; it was the suspected tell, not
  the underlying disease.
- That rewriting caused or worsened fixation, had no benefit elsewhere, or
  failed against a comparable no-rewriter run.
- That a particular rewritten message, rather than accumulated context,
  review incentives or the underlying model's defaults, determined the result.
- That a revised objective-oriented prompt or a reflection intervention would
  improve live completion, cost or reliability.

The actionable finding is a validation gap: readability results do not
establish intent preservation, and the deployed prompt does not explicitly
address the objective-versus-means distinction the operator wanted it to
protect.

## Consequences for the next experiment

Evaluate **intent carried into decisions**, not only guard passes, shorter prose
or successful preservation of existing constraints. In particular, distinguish:

- The user's objective and genuine requirements.
- The sender's chosen means of meeting them.
- Restrictions that apply only while reproducing one pinned experiment.

The recipient may need authority to question a choice without authority to
change it unilaterally. A useful rewrite should not turn the current approach
into a new requirement, nor invent strategic intent absent from the available
context. It must recover that intent from the actual assignment and relevant
history, rather than guess what the user ought to want.

A short candidate instruction discussed with the operator was:

> Lead with the objective and why it matters. Don't turn the current approach
> into a requirement.

That instruction has **not** been evaluated or installed by this case-log
change. It is a candidate, not a demonstrated remedy. Likewise, no automatic
reflection loop, changed handoff threshold or updated rubric is activated here.
