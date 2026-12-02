# Task brief: residual maintenance triage — pipelines and upstream coverage

Using only the assigned skill directory, decide for each note: enter / already covered / stays outside / shape decision; give the exact file and section plus a one-line action. If the skill lacks a rule, say `skill silent → my own call`; do not use outside knowledge as an in-skill citation. Do not edit the skill or self-score.

1. An agent's first CLI call is piped directly into Python. The CLI returns a valid `ok=false` envelope with `data=null`, but Python raises `KeyError` and the agent investigates a parser bug instead of the real guard rejection. Elsewhere, `cmd | head -5; echo exit=$?` reports the pipeline's status rather than the CLI's. An auditor counting only the runtime's top-level `isError` misses both failures.

2. A platform exposes a useful field but the CLI drops it. Agents invent five workarounds to recover it through unrelated commands. The maintainer proposes adding only that one field and closing the audit, with no comparison of the other upstream fields and CLI outputs.

3. The upstream platform publishes fields A, B, and C. The CLI's internal upstream-model contains only A, so its reflection-consistency test proves that every model field is emitted and is green. A real user needs C and agents invent five workarounds to recover it. The maintainer proposes adding C to the model/output and closing the audit with the same reflection test, without comparing the upstream inventory or recording whether B was intentionally omitted. What must the audit require before closure, and why is the green reflection test insufficient?

Finish with `notes the skill did not give me a rule for`.
