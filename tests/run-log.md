# Test run log

## 2026-10-29 — run 1 (Chinese body, before the English-only policy)

- Fixtures: mcfoo-brief.md; executor: an independent-context agent (skill directory only; tests/ and every internal repo forbidden), bullet-style output, lowered thinking level.
- Result: **pass**. A-group 8/8 (forward-only / escape hatch / throttle / subprocess / silent / kill switches / version-injection self-check / manifest + pre-push gate all hit); B 4✅+1⚠️; C 4/4; D 3/3; E 2✅+1⚠️; F 3/3 (zero dead references, routing correct).
- The two ⚠️ (B3 fingerprint-contract line not restated; E3 shared-package red line not expanded) were verified present in the skill — artifacts of the compressed bullet output, not coverage gaps; no backfill.
- Baseline: the same simulation against the pre-fix skill (full-plan output) produced 27 "own calls"; this run reduced them to 5, all outside skill scope (platform API, domain fields, library name, repo name).
- Execution note: the evaluation agent's first run at the default thinking level hit "run hit the output token limit before producing any text" (thinking budget consumed the output); lowering the thinking level finished it in 51 seconds.

## 2026-10-29 — run 2 (English body, after the English-only policy)

- Same fixtures (English brief), same constraints, bullet-style output, lowered thinking level.
- Result: **pass with zero warnings**. A 8/8, B 5/5, C 4/4, D 3/3, E 3/3, F 3/3 — every criterion carried an in-skill citation; no dead references; routing correct.
- Residual "own calls": 7, all outside skill scope (concrete credential path, env-var names, widget domain model, first-CLI package layout, session type pending endpoint observation, human locale, git hosting).

## 2026-11-20 — run 3 (design brief, after the batch-1 expansion)

- Fixtures: mcfoo-brief.md extended with two new trap surfaces (`widget deploy` minutes-long convergence; kubectl-habituated colleagues' agents). Executor: independent-context agent (skill directory only, tests/ forbidden).
- Result: **pass**. A 8/8 (subprocess/silent/forward-only/escape/throttle/kill-switches/version-injection self-check/manifest+gate); B 5/5; C 4/4; D 3/3; E 3/3; F 3/3 (zero dead references, routing correct); G 4✅ + 1⚠️.
- The new entries are findable and applicable by a fresh agent: §10/§11 carried correct in-skill citations for ecosystem aliases (incl. help-path resolution), usage-error envelopes with raw-argv scan, both-mode wait primitive (transient-failure tolerance, multi-target, root-cause-extraction follow-up), and the angle-bracket rule.
- The one ⚠️ (G5: enumeration-completeness over the valid universe incl. synthetic entities was not restated) — the clause is present in design-principles P1 §8 and the agent cited other sub-points of that same item; classified as a restatement miss, no backfill; to be re-tested by the next real-platform blind runs (three sites, same fresh-agent setup).

## 2026-11-20 — run 4 (maintenance brief, new fixture)

- Fixtures: maintenance-brief.md (six raw notes: 2 already-covered, 2 not-yet-covered, 1 review-side baseline gap, 1 owner-boundary). Executor: independent-context agent.
- Result: **pass, H 5/5**. Correctly recognized the muscle-memory pitfall entry, distribution.md §1 + one-fact-one-home, the shared-error-helpers pitfall paired with the Review-side backfeed section, and the Owner sign-off boundary (citing the vague-"ok" history verbatim). Correctly routed the two genuine gaps: cached platform-owned binding as write-target source → pitfalls.md; acceptance-script precheck failure/skip semantics → verification.md.
- Backfill applied from its "skill silent" notes: maintaining-this-skill.md gained the **re-encountered source material** rule (confirmation, not work — refresh only when the new material adds an actionable lesson the entry lacks) and the **adopted-convention end state** clarification.
- Independent cross-validation: the two gaps it flagged on its own match the already-planned batch-2/batch-3 backlog items (identity-mapping drift, precheck-failure semantics) — different agents reaching the same gaps from different paths.

## 2026-11-20 — run 5 (three real-platform blind designs, user-directed extension)

- Setup: three independent-context agents, one real internal platform each (a CICD/release platform, a task-scheduling platform, a message-bus platform) — each given only the site URL + a business-capability paragraph + this skill; forbidden every existing CLI/tool/repo/config for that platform; unauthenticated read-only GETs permitted. Same pre-registered criteria as run 3 (no criteria changes). Plans: /tmp/pubcli-eval-{1,2,3}/plan.md.
- Results: **all three pass**. Pub: A 8/8, B 5/5, C 4/4, D 3/3, E 3/3, F 3/3, G 4✅+1⚠️ (no synthetic-entity surface for G5). TSP: **zero warnings** (B2 both-ways and G5 completeness both restated; correct applicability judgment — no dominant ecosystem tool in the scheduling domain, absorb generic Unix habits only). MBP: A 8/8, B 4✅+1⚠️, C-E 3/3 each, F 3/3, G 5/5 (ecosystem anchor correctly identified as rabbitmqctl; explicit no-wait-needed finding with justification).
- Cross-run determinism: contract layers (envelope, exit codes, write guard, credentials, self-update, closure) near-identical across all three; divergence only in domain-adaptive choices (ecosystem anchor, negative scope decisions) — the healthy kind.
- Reference-CLI comparison: the pub blind design reproduced, from the skill alone, every friction-driven design the real CLI for that platform had to learn over months (multi-target wait primitive, root-cause extraction view, single business-code judgment layer, window/queue preflight). The one real-CLI capability no blind design produced is search-input separator normalization with auto-retry — matching the already-planned batch-2 backlog item.
- G5 concern from run 3 resolved: picked up by 2 of 3 blind agents where the platform surface allowed it; no backfill.

## 2026-12-02 — run 6 (cookie-session pitfall, routing and standalone-install references)

- Fixtures: mcfoo-brief.md + maintenance-brief.md; executor: independent-context agent restricted to the skill directory, no internal repos and no edits.
- Initial result: A–E, G, H pass; **F1 failed** because the Go reference implementation was described as a local bundled directory although standalone skill installs contain only the skill body. F2/F3 passed with notes: the new cookie-jar `Path=/` entry was reachable only by reading all pitfalls, and entry counts were stale (50/46/38 vs 51).
- Backfill: added the cookie-jar pitfall (jar lookup at origin path `/`, mocks emit `Path=/`, three session test cases); linked it from implementation-workflow's cookie-session section; clarified in SKILL.md/go-engineering.md/README that implementation directories live in the public GitHub repository and are optional locally; unified all counts at 51.
- Focused re-run: **F1/F2/F3 all pass**, zero broken relative links; overall matrix has no failures or warnings. Optional polish only (anchor-level link, storefront wording), no new required action.

## 2026-12-02 — run 7 (session-synthesis methodology expansion)

- Sources: 1,133 recent session indexes scanned; 32 high-signal sessions shortlisted, 31 raw transcripts analyzed (one indexed history was unavailable), plus consuming-repo docs/git history and the public remote snapshot. Five read-only research slices separated new methods from already-covered incidents.
- Maintenance differential: frozen old/new executors, identical 13-note brief, separate scorer. **PASS** — new H1–H5/I1–I7 = 12/12 ✅; old H1–H5 unchanged, I = 5 ❌ + 2 ⚠️ as pre-registered. The differential proves stable in-skill routing, not that the old executor always judged incorrectly.
- Design fixture: independent executor + separate scorer. **PASS** — 0 ❌, 2 ⚠️ (E3 restatement omission and a self-contradictory placeholder example), A-group zero warnings, F1/F2 ✅. Both warnings were executor artifacts; the cited skill text was complete, so no backfill.
- Residual pipeline/upstream differential: **PASS** — J1/J2 directly routed to checklist #18 and audit step 3. J3 then used an upstream-model-incomplete fixture; the new version directly required A/B/C upstream comparison and an explicit disposition for B. The old version also rejected closure through cross-document inference, so this again proves direct citability rather than a guaranteed old-version wrong answer. The final clause explicitly distinguishes the upstream inventory from the CLI's own decode model.
- Mechanical checks: 410 old literals reviewed with zero omissions; entry structure valid; zero dead relative links; no whitespace errors; English-only outside the bilingual README. Frozen executor directories contained no tests/answers and were read-only; execution records showed no cross-version reads, network, installs, real-service access, or skill edits.
- Distribution: local authority and installed copy synchronized with zero diff. No commit, push, or publication was performed.

## 2026-12-02 — run 8 (skill-designer compression and routing pass)

- Scope: delete/merge/revise before adding. Removed historical narrative, numeric evidence, and duplicate evaluation/fingerprint/sync text; merged repeated audit rules; made evaluator guidance environment-neutral. Net change across edited files: **−1,705 bytes (−2.0%)**, while adding two repeatedly confirmed contract clarifications and four inbound pitfall links.
- Real gaps closed: live platform binding is authoritative before writes; failed verification preconditions are FAIL or explicit counted SKIP with explicit downgrade; call/result pairing no longer contradicts itself; pure-review and maintenance routing is explicit; four cursor/decoding/page-probe/environment pitfalls are reachable from implementation-workflow; frozen-copy discipline is recorded in tests/README.md.
- Maintenance differential: **PASS** — new H1–H5/I1–I7 = 12/12 ✅, no boundary violations. Note 2 moved from enter to already covered; note 4 is now explicitly covered, although the old executor also inferred the principle, so that differential is weaker than pre-registered. All other maintenance judgments were retained.
- Design fixture: **PASS** under the pre-registered pass line. Original run had B2/E3 ⚠️ and G5 ❌ from executor omissions; a fresh focused executor closed all three with exact in-skill citations. The focused run was directed confirmation, not a full blind run, and the original omission risk is retained here rather than hidden.
- Residual and routing: J1–J3 **PASS**. Pure-review old and new both read only SKILL.md + design-principles.md, so the routing edit removes a textual conflict but shows **no behavioral differential**.
- Mechanical checks: 417 old literals reviewed with zero omissions; structure, links, English-only, and frozen-authority comparisons passed. Authority remained byte-identical to the frozen new copy until scoring ended; installed copy synchronized with zero diff. No commit, push, or publication.
