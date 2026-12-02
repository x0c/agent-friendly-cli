# Maintaining This Skill

Read this when updating this skill itself — distilling new experience, deciding what enters and where, auditing coverage, or feeding back findings from reviews and session audits. Its purpose is to stop each maintenance session from re-inventing the method.

## When to maintain (triggers)

- After any real session audit or incident post-mortem of a CLI built under this skill.
- Proactively, once a CLI has shipped and accumulated real agent usage — re-read session samples; do not wait for the owner to ask.
- On a periodic distillation audit (coverage matrix against the living repos).
- When a review could not check something because this skill lacks the clause — that is a skill finding, see "Review-side backfeed" below.

## Source-of-material checklist (mine all of these, every time)

1. This skill's own repo docs (README, repo AGENTS.md).
2. Consuming repos' project instructions and docs — including subproject docs, not only the root.
3. **Git commit history of consuming repos** — fix commits carry lessons that never reached any doc.
4. **Session histories** — the highest-yield source: real call/result pairs, friction signals, recovery trails (methodology: verification.md's session-audit section).
5. **Remote clones/forks of this skill** — other machines may hold undistilled updates; merge before any push.

## What enters (A/B criteria)

- **A — do not migrate**: generic engineering common sense any qualified practitioner already holds (envelopes exist, dry-run exists, use test doubles). Restating it bloats the skill without changing anyone's behavior.
- **B — migrate**: incident-grade, transferable, hard-won lessons. Each entry needs its root cause plus a concrete preplay of the next project hitting the same trap. Use the format assigned by the landing map — pitfall → consequence → rule for incident entries — and keep narratives generic (no company, platform, or host names; generic references and dates only).
- Project-specific contract details (endpoint tables, platform names, local conventions) stay in the consuming repo's docs, never here. One fact, one home: knowledge that already lives in a consuming repo's standards gets a pointer at most, not a copy — and a consuming repo documenting its adoption of a skill-mandated convention is the expected end state, not a signal to duplicate it here.
- **Re-encountered source material**: a raw note that retells the incident behind an existing entry is confirmation, not work. Refresh the entry only when the new material adds an actionable lesson the entry lacks; otherwise cite the covering entry and close with no action.

## Evidence ladder and revision discipline

- **Separate observation, mechanism, repair, and decision.** A fluent final summary or reviewer consensus is a lead, not proof. Promote a rule only when raw events or a reproduction support its mechanism and a concrete preplay shows the next agent failing without it. One severe, reproduced incident can be enough; recurrence raises priority but never substitutes for validation. Keep unsupported mechanisms as dated, unverified hypotheses or backlog items.
- **Attribute before adding.** Distinguish ambiguous rules, conflicting rules, one-off reasoning errors, missing instruction, CLI/tool gaps, and extractor/test-harness artifacts. Repair the owner of the failure; only missing instruction earns a new rule. Revise in **delete → merge → revise → add** order. If two consecutive rounds add restrictions to the same rule, rewrite it instead of adding another boundary sentence.
- **Make the edit falsifiable.** Before adding text, freeze the same material and predict which action the old skill gets wrong and the new one gets right. If the old skill already passes, the addition is redundant; if the predicted benefit does not appear, revert rather than rationalize it. A usable result with the skill is not evidence that it beats the old skill or no skill.
- **Keep evidence out of the execution path.** Every new rule traces to an owner decision, a domain fact the model cannot infer, or a reproduced failure. Numeric evidence, incident history, and scoring detail belong in tests/run logs; the body keeps only behavior that changes the next execution. "Nothing should be added" and "nothing can be compressed" are both valid outcomes.

## Landing map

Choose the destination by **knowledge shape**, not by whether the source arrived as an incident.

| Knowledge shape | Destination |
|---|---|
| Philosophy / judging stance | design-principles.md, core philosophy |
| Contract clauses (P0/P1/P2 tiers) | design-principles.md, matching tier |
| Single-point incidents | pitfalls.md (pitfall → consequence → rule, dated) |
| Distribution / build lifecycle | distribution.md, go-engineering.md |
| Acceptance / audit methodology | verification.md |
| Workflow steps / sink-down signals | implementation-workflow.md |
| Non-CLI knowledge | promote to its proper home — repo discipline to the repo's AGENTS.md, platform facts to project docs — never into this skill |

## Owner sign-off boundary

Decisions that change this skill's **product shape** — language, structure, file organization, what the skill is for — are product decisions: present options and wait for the owner's explicit, unambiguous approval. A vague acknowledgment ("ok", "fine") to one part is not approval of the whole package. Attribute a ruling only to the sentence its owner actually approved; agent inference remains an agent conclusion, never retroactively labelled an owner decision.

## The audit → backfeed loop (standard close of every audit)

1. Generalizable lessons → this skill, via the landing map.
2. Project-specific details → the consuming repo's docs.
3. Unimplemented prescriptions → registered as backlog with the owner, not silently dropped.
4. Fix effectiveness → verified at the next audit with a before/after boundary comparison around the fix commit (see verification.md).

An audit that only fixes code and feeds nothing back to this skill has delivered half its value.

## Review-side backfeed

Reviews judge CLIs against this skill as baseline — which makes reviews the earliest place baseline gaps surface ("nothing in the baseline covers this class of problem"). A reviewer who could not check an item because the baseline lacks the clause must report that as a **finding about this skill**, alongside the findings about the CLI under review; feed it through the landing map.

## After every change

Apply [verification.md's evaluation hygiene](verification.md) for pre-registration, independent scoring, and test discrimination. Run literal old/new comparison to catch lost commands, URLs, parameters, and exceptions; independent old-version and new-version executors answer the same cases. Re-run the fixtures in tests/ (fresh-machine simulation per their README) — an edit that was not fixture-validated is not done. Then sync distribution per the repo's release conventions (merge remote before push; never blind-push).
