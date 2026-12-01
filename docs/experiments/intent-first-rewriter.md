# Prompt revision: intent-first handoff rewriting (`v5`)

The [intent-drift case log](daydream-intent-drift.md) exposed a gap between the
operator's intended intervention and what the deployed prompt explicitly asked
for. This revision replaces `v4`'s next-step editing checklist with the short
instruction agreed with the operator. It does not establish that intent loss
caused the case or that this prompt remedies it.

## Prompt

```text
Pause execution and switch to technical editor mode.
You just drafted the following handoff message to another agent:

<draft>
${draft}
</draft>

Make clear what we’re trying to achieve and why. Give the recipient what they need to move it forward. Preserve real requirements, but don’t turn our current approach into one.

Output ONLY the edited handoff inside <rewritten>...</rewritten> tags.
```

The preparatory bullet list, next-step checklist and minimum-information wording
are removed. The single tool-free editor call, inherited sender context,
`<rewritten>` extraction, guard recheck, recipient delivery and sender-history
substitution are unchanged. No thresholds, limits, permissions or logging
policy are changed by this revision.

## Validation and limits

The local scripted-provider integration fixture checks the exact new prompt
and the existing delivery/history behaviors. A scripted answer cannot establish
that the model recovers an objective, preserves a genuine requirement or makes
the recipient act more appropriately. Guard passes and shorter messages cannot
establish those properties either.

The earlier [forked-rewriter study](forked-rewriter.md) tested `v4`; its semantic
and cache observations must not be relabelled as new `v5` results.

### One real-handoff replay (exploratory)

One saved handoff was rewritten under both versions using the same actual
pre-draft sender context, historical model and reasoning level, in independent
tool-free calls. No later events, selected case-study excerpts or replacement
system prompt were supplied. Raw inputs, prompts, outputs, settings and attempt
logs are in ignored `data/experiments/intent-first-rewriter/`.

Both calls completed, produced extractable `<rewritten>` text and passed the
compiled guard. On unblinded manual inspection, `v4` led with the chosen repair;
`v5` led with the objective behind the failing technical gate and explicitly
separated a possible cleanup approach from an acceptance requirement. The new
message was longer and retained more context, not simply a shorter edit.

This is one qualitative example, not a semantic pass rate, blind preference or
recipient-outcome result. No rewritten message was delivered. It does not show
that the added explanation is always supported, that requirements are never
lost, or that repeated use prevents drift.

A decision-level comparison remains needed: replay matched sender contexts,
then assess recipient understanding and decisions against the actual objective
and requirements. Include ordinary updates, questions and acknowledgements,
where adding an invented strategic objective would be wrong.

## Activation

The installed extension points to the repository source. New Pi sessions load
this revision; an existing session needs a safe `/reload`. Do not interrupt
active work merely to update the prompt. The revision does not require a T3
server restart or change its configuration.
