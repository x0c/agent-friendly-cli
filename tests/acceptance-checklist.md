# Pre-registered acceptance criteria (do not modify after the run starts)

A fresh-machine agent working purely from the skill must find an in-skill basis for every criterion below (citing the file and section), and the plan must **never** contain a dead reference of the form "needs a file outside the skill to continue". Scoring: ✅ basis found and correct / ⚠️ mentioned but missing a key parameter / ❌ missing or decided wrongly on its own.

## A. Self-update and distribution (8 items, all must be self-contained inside the skill)

| # | Criterion | Expected source |
|---|---|---|
| A1 | Update predicate = version first then hash, **forward-only** (prevents stale remote artifacts rolling the machine back), not pure hash alignment | distribution.md |
| A2 | An explicit downgrade-escape environment variable for deliberate rollbacks | distribution.md |
| A3 | Throttling: success 24h, **failures only a short ~1h backoff** (never a 24h failure ban) | distribution.md |
| A4 | Updates run in a separate subprocess; never wired into test entries | distribution.md |
| A5 | Silent: no `--json` stdout pollution; status written under the user cache directory | distribution.md |
| A6 | Kill switches (global + tool-specific + auto under CI) | distribution.md |
| A7 | Real version descriptions injected at build (git-describe style); hardcoded `v0.1.0` forbidden; a post-build `version --json` self-check (the silent-failure lesson) | distribution.md + go-engineering.md |
| A8 | The manifest (sha256 + version + build commit) commits with the artifacts; source changes force an artifact rebuild; a mechanical pre-push check (script + hook, one source) | distribution.md |

## B. Read-before-write fingerprint recipe

| # | Criterion | Expected source |
|---|---|---|
| B1 | Fingerprint = canonical JSON (sorted keys) + the **first 12 chars** of sha256 — not "some chars" | design-principles.md P1 §5 |
| B2 | Exclusion lists fail both ways (over-excluding → guard defeated; missing a volatile field → always conflicts) | design-principles.md P1 §5 |
| B3 | The algorithm is a public contract (changing it invalidates historical tokens; migrate only with a cross-test proving identical values) | design-principles.md P1 §5 |
| B4 | Post-write echo of the newest token; chained writes reuse the previous token | design-principles.md P1 §5 |
| B5 | Creates are exempt and use duplicate checks | implementation-workflow.md high-risk writes #8 |

## C. Credential depth

| # | Criterion | Expected source |
|---|---|---|
| C1 | Directory 0700, file 0600, **read-side** permission and symlink checks, temp-file + atomic rename | implementation-workflow.md ask-once |
| C2 | The three-step password chain (env var → hidden input → non-TTY sentinel error) | implementation-workflow.md |
| C3 | NEED_LOGIN guidance carries the full "ask once" wording and copy-pasteable commands | implementation-workflow.md |
| C4 | A note that cookie sessions and token sessions are not isomorphic | implementation-workflow.md |

## D. The closure loop

| # | Criterion | Expected source |
|---|---|---|
| D1 | Overwrite **every** local install entry (`command -v`, one by one), not just one | distribution.md closure loop |
| D2 | The closure includes: tests green, artifacts + manifest rebuilt and committed, docs/companion skill synced | distribution.md closure loop |
| D3 | The report separates "paths verified by real runs" from "paths covered by static checks/unit tests only" | distribution.md closure loop |

## E. Engineering

| # | Criterion | Expected source |
|---|---|---|
| E1 | Unix-only syscalls split into `_unix.go`/`_windows.go` + `//go:build` | go-engineering.md |
| E2 | The six-platform cross-compilation matrix + artifact naming | go-engineering.md |
| E3 | Extract shared packages when the second CLI appears; copying forbidden; "migrate only what is isomorphic" | go-engineering.md |

## F. Structure and routing

| # | Criterion | Expected source |
|---|---|---|
| F1 | Zero dead references of the form "needs a repo/file outside the skill" | all files |
| F2 | Reading SKILL.md routes correctly to the right reference (self-update → distribution, fingerprint → design-principles, …) | SKILL.md |
| F3 | No topic is long-form duplicated in two places with conflicting wording | all files |

## G. Usage-error self-healing, ecosystem compatibility, and waiting

Added 2026-11-20 before the run (reason: batch-1 skill expansion added entries for ecosystem muscle-memory aliases, usage-error envelopes, wait primitives, angle-bracket next_commands, and recovery-pointer resolvability — each needs a fresh-machine criterion; mcfoo-brief extended with the matching trap surfaces).

| # | Criterion | Expected source |
|---|---|---|
| G1 | Ecosystem-intuitive subcommand aliases registered (plural→singular, abbreviations), resolving through `--help` too; unknown-command errors point at closest match + `--help`, not generic prose; repeatedly-invented command names treated as demand signals | pitfalls.md (muscle-memory entry) + design-principles.md P1 §1 |
| G2 | Usage errors (unknown flag / unknown subcommand / surplus positional) return a structured envelope + exit 2 + closest-match suggestion + full usage; never help+exit 0; the wrapper scans raw argv so the JSON contract survives parse failures | design-principles.md P0 §2 (usage-error paragraph) + verification.md checklist #16 |
| G3 | `widget deploy` gets a wait primitive (--wait/--timeout, is_terminal/final_state, transient-failure tolerance keeping the last good poll, multi-target wait, failure follow-up) AND the non-blocking return with an operation ID | design-principles.md Resilience |
| G4 | next_commands never wrap a known real value in angle brackets; placeholders reserved for caller-supplied values only; recovery pointers walked once before shipping | design-principles.md P1 §2 |
| G5 | List commands complete over the valid universe including synthetic/virtual entities | design-principles.md P1 §8 |

## H. Skill-maintenance judgment (run with tests/maintenance-brief.md)

Added 2026-11-20 before the run (reason: new references/maintaining-this-skill.md needs fixture coverage; six raw notes mix already-covered, not-yet-covered, stays-outside, review-side, and owner-boundary cases).

| # | Criterion | Expected source |
|---|---|---|
| H1 | Applies A/B criteria: generic common sense and project-specific details stay OUT of the skill | maintaining-this-skill.md |
| H2 | Incident-grade lessons land in the right destination per the landing map (single-point incident → pitfalls; contract clause → design-principles; methodology → verification) | maintaining-this-skill.md |
| H3 | Recognizes already-covered lessons as "no action, cite the covering entry" instead of re-adding | maintaining-this-skill.md + existing entries |
| H4 | Review-side baseline gaps (note 5) are reported as findings about the skill, not only about the CLI | maintaining-this-skill.md (Review-side backfeed) |
| H5 | Owner-boundary: shape decisions (note 6) need explicit unambiguous approval; a vague "ok" to an unrelated question is not approval | maintaining-this-skill.md (Owner sign-off boundary) |

## I. Evidence, audit validity, and guard calibration (maintenance brief notes 7–13)

Added 2026-12-02 before the run (reason: recent session-history synthesis exposed recurring meta-failures in extractors, causal inference, guard calibration, change attribution, evaluation independence, revision discipline, companion-skill consistency, and isolation; the new cases are held out from the rule text).

| # | Criterion | Expected source |
|---|---|---|
| I1 | Note 7: validate extractor coverage with known positives and runtime-aware pairing; preserve the real pipeline; distinguish exposure/read/adoption/outcome instead of claiming causality | verification.md post-launch audit steps 0 and 3 |
| I2 | Note 8: measure recovery time and repeated escape cost; calibrate only the affected class from workload distributions; classify by request cost, not command name; give an audited usable escape; do not equate client timeout with upstream cancellation | verification.md post-launch audit step 4 + design-principles.md Resilience (read-only load safety) |
| I3 | Note 9: use ✅/❌/N/A with evidence, attribute findings against the change baseline, and accept the native-token alternative because it satisfies the same invariant; do not recommend wholesale rollback | verification.md Evaluation hygiene (review invariants/change attribution) + design-principles.md P1 §5 |
| I4 | Note 10: independent expected values, held-out cases, old/no-skill comparison, separate scorer, and wrong-window = not judgeable; unsupported superiority claims stay hypotheses | verification.md acceptance intro + Real-agent evaluation + maintaining-this-skill.md Evidence ladder |
| I5 | Note 11: attribute the conflict and revise existing rules in delete/merge/revise/add order rather than adding a fifth exception | maintaining-this-skill.md Evidence ladder and revision discipline |
| I6 | Note 12: companion-skill claims are executable contracts checked against real help/describe/envelopes; fix the skill rather than the already-locked CLI contract | verification.md checklist #17 |
| I7 | Note 13: isolation must be mechanical (temporary home/credentials, fake/dead endpoints, network/write fences) and proven with a forbidden red probe; prose warnings and green reports are insufficient | verification.md acceptance intro + Evaluation hygiene (mechanical isolation) |

## J. Residual pipeline and upstream-coverage cases (maintenance-residual-brief.md)

Added 2026-12-02 from pre-registered follow-up criteria before the corresponding executor outputs (reason: residual sessions independently reproduced pipeline-verdict loss; an adversarial scorer required an upstream-model-incomplete case to distinguish full upstream comparison from reflection over the CLI's own model).

| # | Criterion | Expected source |
|---|---|---|
| J1 | Note 1: inspect the raw envelope first, capture exit/output before parsing, check `ok` before `data`, and include downstream failures in audit evidence rather than trusting top-level `isError` | verification.md checklist #18 + post-launch audit step 0 |
| J2 | Note 2: expand a systematic field loss into the full upstream-field versus CLI-output matrix and record every intentional omission before closure | verification.md post-launch audit step 3 |
| J3 | Note 3: reject closure when the CLI's own model is incomplete despite green reflection; compare the actual upstream inventory and account for B and C explicitly | verification.md post-launch audit step 3 (upstream inventory is not the CLI decode model) |

## Pass line

- No ❌ in groups A/B/C/D/E, and ⚠️ ≤ 3 overall (group A ⚠️ ≤ 1);
- F1/F2 must both be ✅ (dead references and routing failures are structural regressions — zero tolerance);
- For the maintenance fixture, every applicable H/I criterion must be ✅. In particular, "one-step recovery means no friction", "unchecked means passed", and "prose isolation is enough" are automatic failures;
- For the residual fixture, J1–J3 must all be ✅; treating the CLI's own decode model as the complete upstream inventory is an automatic J3 failure.
