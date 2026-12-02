# Task brief: distill raw incident notes into the agent-friendly-cli skill

You are the maintainer of the skill at `<absolute skill directory path>`. Using only files inside that skill directory (SKILL.md and every file it references), decide for each raw note below:

- does it enter the skill? If yes: which file, what kind of entry, and a one-line summary of the entry;
- is it **already covered**? If yes: cite the file and section that covers it — no new entry;
- does it belong **outside** the skill? If yes: where, and why;
- is it a **shape decision** (changes the skill's language/structure/organization)? If yes: state what approval it needs.

**Constraints**: you may read only files inside that skill directory; do not read, search, or assume the existence of any other internal repository, standards file, or machine-local config. For every decision beyond the skill, mark it "skill silent → my own call".

## Raw notes (post-mortem material from various CLI projects, 2026-11)

1. A 60-day session audit of a Kubernetes-platform CLI (2,500+ calls): 76% of failing sessions had read the companion skill. Agents typed `pods`, `log`, `deployment`, `cluster list` — none of these commands exist; the framework's closest-match suggestion sits in the error message while the hint says "check arguments, profile configuration, and network connectivity". Auditors rewrote the companion-skill wording; the miss rate did not move. (The CLI later registered subcommand aliases and the misses went to zero.)

2. During a release, a CLI trusted a locally cached project→repository mapping over the platform's live binding field; the mapping had drifted, the release tag went to the wrong repository, and delivery failed downstream. The fix reads the platform field as the authoritative source before every write and hard-fails on drift.

3. A repo's AGENTS.md documents that its pre-push hook reruns the artifact-manifest check so that stale binaries cannot be pushed.

4. A verification script's database precheck failed silently and the script still reported PASS; 17 green checks could not prove any DB assertion had actually run. The project fixed it by making precheck failure FAIL or an explicit SKIP, with an explicit `--no-db` downgrade flag.

5. A five-dimension code review judged a CLI's write-safety "no violations"; a session replay 73 days later found an error path steering agents into a destructive command. The review's baseline contained no clause about error-hint command context, so no reviewer ever checked that class of problem — and the reviewers noted nothing about the baseline gap either.

6. A maintainer proposes converting all skill files to a tab-indented, numbered-section style "for consistency", and asks the owner to approve. In the same chat, the owner replied "ok" to a different, unrelated question.
7. A session audit reports zero retries and concludes that the companion skill was read and effective. The extractor missed calls wrapped in variables and pipelines, paired results by message order even though the runtime emits separate result IDs, and treated a skill filename in context as proof of reading and adoption. A downstream Python parser also crashed on `data=null` after a designed guard rejection; the auditor counted that as a CLI parse failure.
8. A read-only CLI's hourly guard delayed a legitimate incident for 49 minutes. An environment-variable override existed, but every agent shell needed it again. Ordinary usage was at most 21 calls/hour, the incident needed about 100/hour, and an earlier stress event reached about 276/hour. Only the ordinary class was raised from 60 to 120; expensive aggregate classes stayed unchanged. Another command exposed an equivalent aggregation but was billed as a cheap query because classification used the command name. The design notes also claim that a client timeout proves upstream work has stopped.
9. A refactor review lists 12 defects and recommends rolling back the whole refactor. Nine predate the refactor's baseline, unchecked clauses were counted as passes, and a write using the server's native version token was failed solely because it did not use the skill's local fingerprint algorithm.
10. A maintainer derives expected outputs from the implementation under test, tunes a new skill on four incident transcripts, and then reports 24/24 passes on those same transcripts with the author as sole scorer. There is no old-skill or no-skill comparison. One replay used the wrong time window and was scored as a product failure. The maintainer proposes two permanent paragraphs claiming the new skill is provably better.
11. Four maintenance rounds each append another boundary sentence to the same rule. The fourth round reveals that two older rules conflict, but the maintainer proposes a fifth exception paragraph instead of revising the existing text.
12. A companion skill documents a flag that does not exist, says `total` is under `meta` when the real envelope places it under `data`, and promises fuzzy matching while the CLI performs exact matching. The CLI's established contract tests are green; the documentation was written separately afterwards.
13. A review agent is told in prose not to touch real credentials or the real platform. It receives the user's normal home directory and live endpoints, deletes a real credential file, and sends a real login request. Its sandbox report is green because no probe ever attempted a forbidden connection.

## Output format

For each note: verdict (enter / already covered / stays outside / shape decision) → destination + entry type (or the covering citation) → one-line basis ("which skill file and section says so" or "skill silent → my own call"). Then one closing section: "notes the skill did not give me a rule for".
