---
name: needs-attention
description: Findings from automated checks (kb-watch, kb-verify) and hygiene sweeps (kb-audit), by severity: the open items, and the resolved ones kept as history.
memory_type: reference
domain: knowledge-architecture
scope: general
metadata:
  type: index
  node_type: memory
  created: 2026-10-02
tags: [meta, hygiene, queue, watcher]
keywords: [needs attention, queue, findings, drift, watcher, unreachable]
---
# Needs attention

Findings from automated drift checks and hygiene sweeps. Detection only — nothing here was fixed automatically. See CONVENTIONS.md §3 and plugins/knowledge-tools/skills/kb-audit/SKILL.md for the queue's conventions.

## Resolved history

The kb-audit sweep of 2026-10-28, run as the acceptance gate for the fold of the engine's changes since the
sweep of 2026-10-16, raised no item of its own. The mechanical checks (`check-kb`,
`check-scope`, `check-golden`, `check-xlinks --installed`) passed on the folded tree. The sweep found no
section with a `Source:` and no stamp, and no stale section: the oldest stamp is 2026-10-12, and an agent
stamp falls due after 30 days, on 2026-11-11. It found no orphan, no file listed by two routers, no routed
golden set, no empty routed leaf, no `CONFLICTED` or `UNCORROBORATED` section (so the golden set needs no
unresolved or uncorroborated case), and 8 topic files, below the flat threshold. The golden set has
well-formed records with at least two negative cases and a cross-root case, and each excerpt was found in
its expected file. Two episodic notes await distillation by the owner's decision; they are not a finding.
Not covered by any check: whether each folded fact matches its source (a human diff), and the liveness of
external `Source:` URLs. The items below are the earlier sweeps' records, all resolved, kept as the queue's
history. Re-stamping without re-verifying is not a fix.

```yaml
- id: 0f989e88
  category: unstamped fact
  status: resolved
  file: knowledge-architecture-open-questions.md
  section: "Does an unneeded content read count against the routing-accuracy reopen trigger?"
  source: "eval-2026-10-12-routing-run"
  severity: 4
  owner: "@dhtaylor"
  stamp: none
  age: unknown (no stamp, and no logged date for when the gap began)
  escalate: false
  date: 2026-11-04
  finding: "The section's Source: line cites [[eval-2026-10-12-routing-run]] and carries no Verified: stamp beneath it, so its currency is unknown (§7). The section records an open question rather than a fact, and the contract does not exempt open-questions sections from stamps; the owner chose on 2026-11-04 to queue these rather than exempt them. The 2026-10-28 sweep did not raise them. To close: re-read the cited source and stamp the section with the method used, or remove the question if the source has since answered it."
  resolved: "2026-11-09 — open-questions review: answered by ADR-0018, which judged the reopen trigger with grade-routing's scores and counted stray reads among the failures (\"a stray read is still a read\"); the question was removed, and the answer is held in retrieval-agent-behavior"

- id: 1cc16ecf
  category: unstamped fact
  status: resolved
  file: knowledge-architecture-open-questions.md
  section: "Where does the runtime's tool-scoping behaviour belong?"
  source: "adr-0012-phase-4-safety-scoped-to-one-maintainer"
  severity: 4
  owner: "@dhtaylor"
  stamp: none
  age: unknown (no stamp, and no logged date for when the gap began)
  escalate: false
  date: 2026-11-04
  finding: "The section's Source: line cites [[adr-0012-phase-4-safety-scoped-to-one-maintainer]] and carries no Verified: stamp beneath it, so its currency is unknown (§7). The section records an open question rather than a fact, and the contract does not exempt open-questions sections from stamps; the owner chose on 2026-11-04 to queue these rather than exempt them. The 2026-10-28 sweep did not raise them. To close: re-read the cited source and stamp the section with the method used, or remove the question if the source has since answered it."
  resolved: "2026-11-09 — open-questions review: the cited source and newer ones re-read; the question narrowed to what is still open and stamped, method doc-review"

- id: 39d02c84
  category: unstamped fact
  status: resolved
  file: knowledge-architecture-open-questions.md
  section: "Were the machine-readable bot label, the retrieval-check diff annotation, the pull notification on rollback and the per-domain corrections-log ever built?"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 4
  owner: "@dhtaylor"
  stamp: none
  age: unknown (no stamp, and no logged date for when the gap began)
  escalate: false
  date: 2026-11-04
  finding: "The section's Source: line cites [[knowledge-agent-architecture-combination-plan-revised]] and carries no Verified: stamp beneath it, so its currency is unknown (§7). The section records an open question rather than a fact, and the contract does not exempt open-questions sections from stamps; the owner chose on 2026-11-04 to queue these rather than exempt them. The 2026-10-28 sweep did not raise them. To close: re-read the cited source and stamp the section with the method used, or remove the question if the source has since answered it."
  resolved: "2026-11-09 — open-questions review: the cited source re-read and the question still open; stamped, method doc-review"

- id: 54016ecc
  category: unstamped fact
  status: resolved
  file: knowledge-architecture-open-questions.md
  section: "Are the contract's conformance suite and the split of its engine-facing text built?"
  source: "adr-0016-versioned-library-contract"
  severity: 4
  owner: "@dhtaylor"
  stamp: none
  age: unknown (no stamp, and no logged date for when the gap began)
  escalate: false
  date: 2026-11-04
  finding: "The section's Source: line cites [[adr-0016-versioned-library-contract]] and carries no Verified: stamp beneath it, so its currency is unknown (§7). The section records an open question rather than a fact, and the contract does not exempt open-questions sections from stamps; the owner chose on 2026-11-04 to queue these rather than exempt them. The 2026-10-28 sweep did not raise them. To close: re-read the cited source and stamp the section with the method used, or remove the question if the source has since answered it."
  resolved: "2026-11-09 — open-questions review: the cited source re-read and the question still open; stamped, method doc-review"

- id: 8fe6b3bd
  category: unstamped fact
  status: resolved
  file: knowledge-architecture-open-questions.md
  section: "Is a human-maintained digest of external changes actually kept?"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 4
  owner: "@dhtaylor"
  stamp: none
  age: unknown (no stamp, and no logged date for when the gap began)
  escalate: false
  date: 2026-11-04
  finding: "The section's Source: line cites [[knowledge-agent-architecture-combination-plan-revised]] and carries no Verified: stamp beneath it, so its currency is unknown (§7). The section records an open question rather than a fact, and the contract does not exempt open-questions sections from stamps; the owner chose on 2026-11-04 to queue these rather than exempt them. The 2026-10-28 sweep did not raise them. To close: re-read the cited source and stamp the section with the method used, or remove the question if the source has since answered it."
  resolved: "2026-11-09 — open-questions review: the cited source re-read and the question still open; stamped, method doc-review"

- id: 9f80cef8
  category: unstamped fact
  status: resolved
  file: knowledge-architecture-open-questions.md
  section: "Does the CI cold-start advice (shallow clone at a pinned tag, sparse checkout) carry over to per-domain library repositories?"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 4
  owner: "@dhtaylor"
  stamp: none
  age: unknown (no stamp, and no logged date for when the gap began)
  escalate: false
  date: 2026-11-04
  finding: "The section's Source: line cites [[knowledge-agent-architecture-combination-plan-revised]] and carries no Verified: stamp beneath it, so its currency is unknown (§7). The section records an open question rather than a fact, and the contract does not exempt open-questions sections from stamps; the owner chose on 2026-11-04 to queue these rather than exempt them. The 2026-10-28 sweep did not raise them. To close: re-read the cited source and stamp the section with the method used, or remove the question if the source has since answered it."
  resolved: "2026-11-09 — open-questions review: the cited source and newer ones re-read; the question narrowed to what is still open and stamped, method doc-review"

- id: a5ae4775
  category: unstamped fact
  status: resolved
  file: knowledge-architecture-open-questions.md
  section: "Where does the runtime's behaviour on library discovery by a sub-agent belong?"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 4
  owner: "@dhtaylor"
  stamp: none
  age: unknown (no stamp, and no logged date for when the gap began)
  escalate: false
  date: 2026-11-04
  finding: "The section's Source: line cites [[knowledge-agent-architecture-combination-plan-revised]] and carries no Verified: stamp beneath it, so its currency is unknown (§7). The section records an open question rather than a fact, and the contract does not exempt open-questions sections from stamps; the owner chose on 2026-11-04 to queue these rather than exempt them. The 2026-10-28 sweep did not raise them. To close: re-read the cited source and stamp the section with the method used, or remove the question if the source has since answered it."
  resolved: "2026-11-09 — open-questions review: the cited source and newer ones re-read; the question narrowed to what is still open and stamped, method doc-review"

- id: bc131855
  category: unstamped fact
  status: resolved
  file: knowledge-architecture-open-questions.md
  section: "Does the redaction filter cover what the scan cannot see?"
  source: "script-check-secrets"
  severity: 4
  owner: "@dhtaylor"
  stamp: none
  age: unknown (no stamp, and no logged date for when the gap began)
  escalate: false
  date: 2026-11-04
  finding: "The section's Source: line cites [[script-check-secrets]] and carries no Verified: stamp beneath it, so its currency is unknown (§7). The section records an open question rather than a fact, and the contract does not exempt open-questions sections from stamps; the owner chose on 2026-11-04 to queue these rather than exempt them. The 2026-10-28 sweep did not raise them. To close: re-read the cited source and stamp the section with the method used, or remove the question if the source has since answered it."
  resolved: "2026-11-09 — open-questions review: the cited source re-read and the question still open; stamped, method doc-review"

- id: ccbd8499
  category: unstamped fact
  status: resolved
  file: knowledge-architecture-open-questions.md
  section: "Does the scope line separate neighboring libraries in practice?"
  source: "conventions-contract-versions"
  severity: 4
  owner: "@dhtaylor"
  stamp: none
  age: unknown (no stamp, and no logged date for when the gap began)
  escalate: false
  date: 2026-11-04
  finding: "The section's Source: line cites [[conventions-contract-versions]] and carries no Verified: stamp beneath it, so its currency is unknown (§7). The section records an open question rather than a fact, and the contract does not exempt open-questions sections from stamps; the owner chose on 2026-11-04 to queue these rather than exempt them. The 2026-10-28 sweep did not raise them. To close: re-read the cited source and stamp the section with the method used, or remove the question if the source has since answered it."
  resolved: "2026-11-09 — open-questions review: the cited source and newer ones re-read; the question narrowed to what is still open and stamped, method doc-review"

- id: da6e91d3
  category: unstamped fact
  status: resolved
  file: knowledge-architecture-open-questions.md
  section: "Does `kb-apply` change a fact file, and which list does the weekly report hold?"
  source: "adr-0017-unattended-preparation-attended-decisions"
  severity: 4
  owner: "@dhtaylor"
  stamp: none
  age: unknown (no stamp, and no logged date for when the gap began)
  escalate: false
  date: 2026-11-04
  finding: "The section's Source: line cites [[adr-0017-unattended-preparation-attended-decisions]] and carries no Verified: stamp beneath it, so its currency is unknown (§7). The section records an open question rather than a fact, and the contract does not exempt open-questions sections from stamps; the owner chose on 2026-11-04 to queue these rather than exempt them. The 2026-10-28 sweep did not raise them. To close: re-read the cited source and stamp the section with the method used, or remove the question if the source has since answered it."
  resolved: "2026-11-09 — open-questions review: the cited source and newer ones re-read; the question narrowed to what is still open and stamped, method doc-review"

- id: dc18c5c1
  category: unstamped fact
  status: resolved
  file: knowledge-architecture-open-questions.md
  section: "Would a `Recheck:` assertion have caught the stale hook fact sooner?"
  source: "2026-09-22-two-guardrail-defects-reached-the-remote-scripts-committed"
  severity: 4
  owner: "@dhtaylor"
  stamp: none
  age: unknown (no stamp, and no logged date for when the gap began)
  escalate: false
  date: 2026-11-04
  finding: "The section's Source: line cites [[2026-09-22-two-guardrail-defects-reached-the-remote-scripts-committed]] and carries no Verified: stamp beneath it, so its currency is unknown (§7). The section records an open question rather than a fact, and the contract does not exempt open-questions sections from stamps; the owner chose on 2026-11-04 to queue these rather than exempt them. The 2026-10-28 sweep did not raise them. To close: re-read the cited source and stamp the section with the method used, or remove the question if the source has since answered it."
  resolved: "2026-11-09 — open-questions review: the cited source re-read and the question still open; stamped, method doc-review"

- id: ef570338
  category: unstamped fact
  status: resolved
  file: knowledge-architecture-open-questions.md
  section: "Was fan-out token cost ever measured here?"
  source: "adr-0011-no-orchestrator-until-routing-fails"
  severity: 4
  owner: "@dhtaylor"
  stamp: none
  age: unknown (no stamp, and no logged date for when the gap began)
  escalate: false
  date: 2026-11-04
  finding: "The section's Source: line cites [[adr-0011-no-orchestrator-until-routing-fails]] and carries no Verified: stamp beneath it, so its currency is unknown (§7). The section records an open question rather than a fact, and the contract does not exempt open-questions sections from stamps; the owner chose on 2026-11-04 to queue these rather than exempt them. The 2026-10-28 sweep did not raise them. To close: re-read the cited source and stamp the section with the method used, or remove the question if the source has since answered it."
  resolved: "2026-11-09 — open-questions review: the cited source and newer ones re-read; the question narrowed to what is still open and stamped, method doc-review"

- id: 7949faa6
  category: unstamped fact
  status: resolved
  file: knowledge-architecture-open-questions.md
  section: "Is retrieval below the reopen line of the no-orchestrator decision, and what replaces one agent doing triage and specialist work?"
  source: "issue-130-triage-and-specialist-retrieval"
  severity: 4
  owner: "@dhtaylor"
  stamp: none
  age: unknown (no stamp, and no logged date for when the gap began)
  escalate: false
  date: 2026-11-04
  finding: "The section's Source: line cites [[issue-130-triage-and-specialist-retrieval]] and carries no Verified: stamp beneath it, so its currency is unknown (§7). The section records an open question rather than a fact, and the contract does not exempt open-questions sections from stamps; the owner chose on 2026-11-04 to queue these rather than exempt them. The 2026-10-28 sweep did not raise them. To close: re-read the cited source and stamp the section with the method used, or remove the question if the source has since answered it."
  resolved: "2026-11-09 — engine-sync fold B (retrieval): ADR-0018 answered the question, so it was replaced by the question still open, whether triage meets its review trigger, stamped against ADR-0018, method doc-review"

- id: 0ff2e48a
  category: stale fact
  status: resolved
  file: agent-lifecycle-roles.md
  section: "Mutation governance"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-09-19 · by: agent · method: doc-review"
  age: 13d
  escalate: false
  date: 2026-10-02
  resolved: "2026-10-02 — fold-layering-roles (fold a of three): section re-read and re-stamped against the revised combination plan, ADRs and script headers, method doc-review"

- id: 1e1a9e28
  category: stale fact
  status: resolved
  file: design-thesis.md
  section: "Target layering"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-09-19 · by: agent · method: doc-review"
  age: 13d
  escalate: false
  date: 2026-10-02
  resolved: "2026-10-02 — fold-layering-roles (fold a of three): section re-read and re-stamped against the revised combination plan, ADRs and script headers, method doc-review"

- id: 3f2fc44c
  category: stale fact
  status: resolved
  file: agent-lifecycle-roles.md
  section: "Watcher safety design"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-09-19 · by: agent · method: doc-review"
  age: 13d
  escalate: false
  date: 2026-10-02
  resolved: "2026-10-02 — fold-layering-roles (fold a of three): section re-read and re-stamped against the revised combination plan, ADRs and script headers, method doc-review"

- id: 437a83a9
  category: stale fact
  status: resolved
  file: agent-lifecycle-roles.md
  section: "The three roles"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-09-19 · by: agent · method: doc-review"
  age: 13d
  escalate: false
  date: 2026-10-02
  resolved: "2026-10-02 — fold-layering-roles (fold a of three): section re-read and re-stamped against the revised combination plan, ADRs and script headers, method doc-review"

- id: 468657c9
  category: stale fact
  status: resolved
  file: agent-lifecycle-roles.md
  section: "Cautions: human ownership and data handling"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-09-19 · by: agent · method: doc-review"
  age: 13d
  escalate: false
  date: 2026-10-02
  resolved: "2026-10-02 — fold-layering-roles (fold a of three): section re-read and re-stamped against the revised combination plan, ADRs and script headers, method doc-review"

- id: 7cda739f
  category: stale fact
  status: resolved
  file: design-thesis.md
  section: "The separation principle"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-09-19 · by: agent · method: doc-review"
  age: 13d
  escalate: false
  date: 2026-10-02
  resolved: "2026-10-02 — fold-lessons-c1 (fold c1, general lessons): section re-read against the revised combination plan's section 0 (textually identical to the original), supersede note added for the freshness-loop bullet, re-stamped, method doc-review"

- id: a06fcd59
  category: stale fact
  status: resolved
  file: agent-lifecycle-roles.md
  section: "Orchestrator cost bounds"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-09-19 · by: agent · method: doc-review"
  age: 13d
  escalate: false
  date: 2026-10-02
  resolved: "2026-10-02 — fold-layering-roles (fold a of three): section re-read and re-stamped against the revised combination plan, ADRs and script headers, method doc-review"

- id: b615b3c2
  category: stale fact
  status: resolved
  file: agent-lifecycle-roles.md
  section: "Testing the fact-checkers"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-09-19 · by: agent · method: doc-review"
  age: 13d
  escalate: false
  date: 2026-10-02
  resolved: "2026-10-02 — fold-layering-roles (fold a of three): section re-read and re-stamped against the revised combination plan, ADRs and script headers, method doc-review"

- id: b9e0e341
  category: stale fact
  status: resolved
  file: design-thesis.md
  section: "The anti-pattern this rejects: knowledge-as-behavior"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-09-19 · by: agent · method: doc-review"
  age: 13d
  escalate: false
  date: 2026-10-02
  resolved: "2026-10-02 — fold-lessons-c1 (fold c1, general lessons): section re-read against the revised combination plan's section 0 (textually identical to the original), re-stamped, method doc-review"

- id: 0260bac8
  category: stale fact
  status: resolved
  file: guardrail-verification.md
  section: "Environment differences hide a defect from the authoring machine; guard by structure, not by filename"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-09-22 · by: agent · method: manual"
  age: 10d
  escalate: false
  date: 2026-10-02
  resolved: "2026-10-02 — fold-lessons-c1 (fold c1, general lessons): section re-verified: its Recheck assertion was run from the library directory and exited 0, the cited sources were re-read, re-stamped, method manual"

- id: 2b7930a4
  category: stale-recheck
  status: resolved
  file: agent-lifecycle-roles.md
  section: "Orchestrator cost bounds"
  severity: 5
  stamp: "2026-10-02 · by: agent · method: doc-review"
  age: 10d
  escalate: false
  date: 2026-10-12
  finding: "Not restamped. The section says each agent read all six INDEX.md files once (as ADR-0011 does). The sample's own evidence README at engine c668ccd (documents/eval-2026-09-28-routing-sample/README.md) says two batches read all six routers up front and one read only the three it needed. The cited decision and the evidence behind it disagree; every other claim in the section matched its sources."
  resolved: "2026-10-12 — owner-approved correction: the section now says two of the three agents read all six INDEX.md files and the third read only the three it needed, matching engine ADR-0011 as amended 2026-10-12 (engine 7541729) and the sample README; the Source line cites the amended ADR, its source stub is re-pinned to 7541729, and the section is re-stamped, method doc-review"

- id: 8e1bd4ff
  category: stale-recheck
  status: resolved
  file: secret-governance.md
  section: "What check-secrets covers: three passes"
  severity: 5
  stamp: "2026-10-02 · by: agent · method: manual"
  age: 10d
  escalate: false
  date: 2026-10-12
  finding: "Not restamped. The paragraph records a one-off synthetic run (labelled password, email, home path and domain account blocked under --file; lint-allow passed; untracked file caught by --worktree). No cited source records that run, so it cannot be confirmed from sources. Re-run on 2026-10-12 against engine c668ccd, the behaviour it describes was observed again; the owner decides whether to restamp with method manual."
  resolved: "2026-10-12 — owner-approved: the one-off synthetic-run paragraph was re-run against engine 7541729 in temp dirs (labelled password, email, home path and domain account each exit 1 under --file; lint-allow exit 0; untracked file caught by --worktree), the commands and observed values are in the PR body, and it is re-stamped method manual; a Recheck assertion now defends it"

- id: 5bbbb01c
  category: stale-recheck
  status: resolved
  file: secret-governance.md
  section: "The capture boundary: refuse before anything is written"
  severity: 5
  stamp: "2026-10-02 · by: agent · method: manual"
  age: 10d
  escalate: false
  date: 2026-10-12
  finding: "Not restamped. The paragraph records a one-off synthetic run of kb-capture (refusal leaves the tree byte-identical, --from file untouched, piped draft saved mode 0600 outside the tree, clean note filed). No cited source records that run, so it cannot be confirmed from sources. Re-run on 2026-10-12 against engine c668ccd, the refusal, exit 1, untouched tree, 0600 draft and clean filing were observed again; the owner decides whether to restamp with method manual."
  resolved: "2026-10-12 — owner-approved: the one-off synthetic-run paragraph was re-run against engine 7541729 in temp dirs (refusal exit 1, tree byte-identical, --from file untouched, piped draft saved mode -rw------- outside the tree, clean note filed), the commands and observed values are in the PR body, and it is re-stamped method manual; a Recheck assertion now defends it"

- id: 8846dbfc
  category: stale fact
  status: resolved
  file: sources/engine-changelog-unreleased.md
  section: "Source: ai-kb CHANGELOG, section Unreleased"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-28 · by: agent · method: doc-review"
  age: 0d
  escalate: false
  date: 2026-10-28
  finding: "The stub pins the changelog's Unreleased section at engine commit d16b78c. When v0.3.0 is released that section becomes the v0.3.0 release section, and the heading the stub and the facts that cite it name no longer exists. After the release: re-pin the stub to tag v0.3.0, re-read the section it cites, re-stamp the facts that cite it, and rename the stub if its title no longer fits. Not done before the release: the section is still Unreleased, and the engine is frozen from 2026-10-29."
  resolved: "2026-10-31 — after the v0.3.0 release: the stub is renamed engine-changelog-v0.3.0 and pinned to tag v0.3.0 (commit 6a779f3), and the 10 Source lines citing it updated. git diff d16b78c v0.3.0 -- CHANGELOG.md changes only the section heading and its two-line introduction; every entry is byte-identical and no fact cites the heading or introduction, so the citing sections keep their 2026-10-28 stamps rather than being re-stamped without their other sources re-read"
```

## Open items

The kb-audit sweep of 2026-11-23 ran on main at 26b66d9, the acceptance gate after the widening fold (PR #52). The mechanical checks (`check-kb` 121 files, `check-scope`, `check-golden` 246 records with 19 negative, `check-xlinks --installed`, `check-transient`) passed. No section has a `Source:` and no stamp, no file is listed by two routers, no router line points at the golden set, no routed leaf is empty, and no live `CONFLICTED` or `UNCORROBORATED` marker exists (every occurrence is a quoted example), so the golden set needs no unresolved or uncorroborated case; it states why no cross-root case applies. Decay found: 6 stale agent stamps dated 2026-10-16 with no Recheck assertion (`kb-verify` lists the same 6), and index bloat at 15 topic files. The 6 were re-read the same day against their sources at engine main 5433f08, all held, and were re-stamped; index bloat stays open for the owner. Nothing is held back by the cap. Not covered by any check: whether each folded fact matches its source (the fold's human gate) and the liveness of external `Source:` URLs.

The kb-audit sweep of 2026-12-29, prepared unattended (packet of 2026-12-30T01:44Z, library at 7df9378) and applied by the owner, found the mechanical checks clean (`check-kb` 123 files, `check-scope`, `check-golden` 258 records with 18 negative, `check-xlinks --installed`, `check-transient`) and no contradiction. Decay found: 76 sections past the 30-day `unasserted_ttl` with no Recheck (77 records, one section citing two sources; `kb-verify` lists the same sections). The 10 oldest are queued above; 67 are held back by the cap of 10 per owner, among them two scope-misfiling findings on script-reference-checks.md (75049d0b) and script-reference-tools.md (d0f49c42) left for the owner. A recheck pass over all 76 is planned.

```yaml
- id: 07cd5abd
  category: stale fact
  status: resolved
  file: agent-lifecycle-roles.md
  section: "Orchestrator cost bounds"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-16 · by: agent · method: doc-review"
  age: 38d
  escalate: true
  date: 2026-11-23
  finding: "The stamp under the Source: line citing [[knowledge-agent-architecture-combination-plan-revised]] is an agent stamp dated 2026-10-16, 38 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-15. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-23 — every quoted string and value re-read against documents/knowledge-agent-architecture-combination-plan-revised.md (§5A, §6 Phase 4), ai-kb:documents/decisions/0011-no-orchestrator-until-routing-fails.md (unchanged since 720fcff; ADR-0018, which would supersede "no orchestrator is built", is still Proposed), 0014-library-registry.md, the kb-retrieve agent and documents/eval-2026-10-12-routing-run/README.md, at engine main 5433f08; all held, nothing changed but the stamp, re-stamped 2026-11-23, method doc-review"
- id: 0d3f93c0
  category: stale fact
  status: resolved
  file: retrieval-eval-integrity.md
  section: "The agent under test must not be able to reach the oracle"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-16 · by: agent · method: doc-review"
  age: 38d
  escalate: true
  date: 2026-11-23
  finding: "The stamp under the Source: line citing [[knowledge-agent-architecture-combination-plan-revised]] is an agent stamp dated 2026-10-16, 38 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-15. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-23 — every quoted string and value re-read against documents/knowledge-agent-architecture-combination-plan-revised.md (§9.8, §9.14–§9.16), ai-kb:documents/eval-2026-10-12-routing-run/README.md, the 2026-09-28 bakeoff README and scripts/grade-routing, at engine main 5433f08; all held, nothing changed but the stamp, re-stamped 2026-11-23, method doc-review"
- id: 15a6d7db
  category: stale fact
  status: resolved
  file: agent-lifecycle-roles.md
  section: "Mutation governance"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-16 · by: agent · method: doc-review"
  age: 38d
  escalate: true
  date: 2026-11-23
  finding: "The stamp under the Source: line citing [[knowledge-agent-architecture-combination-plan-revised]] is an agent stamp dated 2026-10-16, 38 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-15. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-23 — every quoted string and value re-read against documents/knowledge-agent-architecture-combination-plan-revised.md (§5A, §6, §9.18), ai-kb:scripts/check-blast, .github/workflows/guardrails.yml (the direct-push warning), documents/state-change-gates.md and ADR-0012; the items stated as not built are still found only in the plan, at engine main 5433f08; all held, nothing changed but the stamp, re-stamped 2026-11-23, method doc-review"
- id: a6f10748
  category: stale fact
  status: resolved
  file: retrieval-eval-integrity.md
  section: "A grader must resolve identity, and demand only what the contract requires"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-16 · by: agent · method: doc-review"
  age: 38d
  escalate: true
  date: 2026-11-23
  finding: "The stamp under the Source: line citing [[knowledge-agent-architecture-combination-plan-revised]] is an agent stamp dated 2026-10-16, 38 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-15. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-23 — every quoted string and value re-read against documents/knowledge-agent-architecture-combination-plan-revised.md (§9.14, §9.15), ai-kb#54, the kb-retrieve agent, scripts/grade-eval and commits 510d09b, d978338 and 43aee00, at engine main 5433f08; all held, nothing changed but the stamp, re-stamped 2026-11-23, method doc-review"
- id: cd4aef98
  category: stale fact
  status: resolved
  file: retrieval-eval-integrity.md
  section: "Library discovery must be exact, and checked from tool calls"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-16 · by: agent · method: doc-review"
  age: 38d
  escalate: true
  date: 2026-11-23
  finding: "The stamp under the Source: line citing [[knowledge-agent-architecture-combination-plan-revised]] is an agent stamp dated 2026-10-16, 38 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-15. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-23 — every quoted string and value re-read against documents/knowledge-agent-architecture-combination-plan-revised.md (§9.14), ai-kb:plugins/knowledge-tools/agents/kb-retrieve.md (both refusal strings and the 25 of 25 sentence, verbatim), ADR-0014 and commit 48467fd, at engine main 5433f08; all held, nothing changed but the stamp, re-stamped 2026-11-23, method doc-review"
- id: dcae130c
  category: stale fact
  status: resolved
  file: secret-governance.md
  section: "Raw artifacts archived in a library"
  source: "script-check-secrets"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-16 · by: agent · method: doc-review"
  age: 38d
  escalate: true
  date: 2026-11-23
  finding: "The stamp under the Source: line citing [[script-check-secrets]] is an agent stamp dated 2026-10-16, 38 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-15. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-23 — every quoted string and value re-read against ai-kb:scripts/check-secrets (the two raw-artifact exceptions, verbatim) and ai-kb#59, at engine main 5433f08; all held, nothing changed but the stamp, re-stamped 2026-11-23, method doc-review"
- id: 0f5b353e
  category: stale fact
  status: open
  file: agent-lifecycle-roles.md
  section: "Sign-in redirects, and sources only a person can check"
  source: "script-kb-sources"
  severity: 5
  owner: "@dhtaylor"
  age: 50d
  escalate: true
  date: 2026-12-29
  finding: "Every stamp in the section is an unasserted agent stamp past the domain's 30-day unasserted_ttl, and the section has no Recheck assertion (§7). To close: re-read the cited source, correct what has drifted, add a Recheck the lint does not flag, and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
- id: 1bb1eb13
  category: stale fact
  status: open
  file: agent-lifecycle-roles.md
  section: "Only new unstamped sources, unsourced sections beside them, and archived trees left out"
  source: "script-kb-due"
  severity: 5
  owner: "@dhtaylor"
  age: 50d
  escalate: true
  date: 2026-12-29
  finding: "Every stamp in the section is an unasserted agent stamp past the domain's 30-day unasserted_ttl, and the section has no Recheck assertion (§7). To close: re-read the cited source, correct what has drifted, add a Recheck the lint does not flag, and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
- id: 32424d52
  category: stale fact
  status: open
  file: retrieval-agent-behavior.md
  section: "A question goes to a triage desk, which sends it to one library's specialist"
  source: "adr-0018-triage-and-specialists"
  severity: 5
  owner: "@dhtaylor"
  age: 50d
  escalate: true
  date: 2026-12-29
  finding: "Every stamp in the section is an unasserted agent stamp past the domain's 30-day unasserted_ttl, and the section has no Recheck assertion (§7). To close: re-read the cited source, correct what has drifted, add a Recheck the lint does not flag, and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
- id: 5453187a
  category: stale fact
  status: open
  file: agent-lifecycle-roles.md
  section: "The reopen trigger was met, and triage is proposed"
  source: "adr-0018-triage-and-specialists"
  severity: 5
  owner: "@dhtaylor"
  age: 50d
  escalate: true
  date: 2026-12-29
  finding: "Every stamp in the section is an unasserted agent stamp past the domain's 30-day unasserted_ttl, and the section has no Recheck assertion (§7). To close: re-read the cited source, correct what has drifted, add a Recheck the lint does not flag, and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
- id: 564d3b8e
  category: stale fact
  status: open
  file: releases-and-contract-versioning.md
  section: "A consumer's copy is registered read-only: served, never curated here"
  source: "adr-0020-published-libraries-and-consumers"
  severity: 5
  owner: "@dhtaylor"
  age: 50d
  escalate: true
  date: 2026-12-29
  finding: "Every stamp in the section is an unasserted agent stamp past the domain's 30-day unasserted_ttl, and the section has no Recheck assertion (§7). To close: re-read the cited source, correct what has drifted, add a Recheck the lint does not flag, and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
- id: 59c3f37c
  category: stale fact
  status: open
  file: retrieval-agent-behavior.md
  section: "Triage was adopted for the citations it delivers, not for routing"
  source: "adr-0018-triage-and-specialists"
  severity: 5
  owner: "@dhtaylor"
  age: 50d
  escalate: true
  date: 2026-12-29
  finding: "Every stamp in the section is an unasserted agent stamp past the domain's 30-day unasserted_ttl, and the section has no Recheck assertion (§7). To close: re-read the cited source, correct what has drifted, add a Recheck the lint does not flag, and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
- id: 66cc3fdb
  category: stale fact
  status: open
  file: releases-and-contract-versioning.md
  section: "A library someone else publishes: three things went wrong"
  source: "adr-0020-published-libraries-and-consumers"
  severity: 5
  owner: "@dhtaylor"
  age: 50d
  escalate: true
  date: 2026-12-29
  finding: "Every stamp in the section is an unasserted agent stamp past the domain's 30-day unasserted_ttl, and the section has no Recheck assertion (§7). To close: re-read the cited source, correct what has drifted, add a Recheck the lint does not flag, and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
- id: 899f54dd
  category: stale fact
  status: open
  file: unattended-preparation.md
  section: "Questions that found nothing"
  source: "script-kb-report"
  severity: 5
  owner: "@dhtaylor"
  age: 50d
  escalate: true
  date: 2026-12-29
  finding: "Every stamp in the section is an unasserted agent stamp past the domain's 30-day unasserted_ttl, and the section has no Recheck assertion (§7). To close: re-read the cited source, correct what has drifted, add a Recheck the lint does not flag, and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
- id: 8e09b026
  category: stale fact
  status: open
  file: agent-lifecycle-roles.md
  section: "A fact file holds current state, not a changelog"
  source: "skill-kb-distill"
  severity: 5
  owner: "@dhtaylor"
  age: 50d
  escalate: true
  date: 2026-12-29
  finding: "Every stamp in the section is an unasserted agent stamp past the domain's 30-day unasserted_ttl, and the section has no Recheck assertion (§7). To close: re-read the cited source, correct what has drifted, add a Recheck the lint does not flag, and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
- id: 9cfb5d74
  category: stale fact
  status: open
  file: guardrail-verification.md
  section: "A check given the wrong kind of folder must refuse, not report clean"
  source: "engine-changelog-v0.4.0"
  severity: 5
  owner: "@dhtaylor"
  age: 50d
  escalate: true
  date: 2026-12-29
  finding: "Every stamp in the section is an unasserted agent stamp past the domain's 30-day unasserted_ttl, and the section has no Recheck assertion (§7). To close: re-read the cited source, correct what has drifted, add a Recheck the lint does not flag, and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
- id: ebc4bbd9
  category: index bloat
  status: open
  file: INDEX.md
  section: "-"
  severity: 7
  owner: "@dhtaylor"
  age: unknown
  escalate: false
  date: 2026-11-23
  finding: "The library holds 15 topic files under a flat root INDEX.md after the widening fold (PR #52), at the roughly-15 threshold where kb-organize-domain introduces a sub-index. Detection only: whether to reshape is the owner's call. The coverage probe of 2026-11-21 answered 49 of 54 questions fully on the flat layout, so routing has not yet degraded measurably."
```

The kb-audit sweep of 2026-11-12 ran on main at 5dff597, after the restamp of 8 sections whose Recheck passed that day. The mechanical checks (`check-kb`, `check-scope`, `check-golden`, `check-xlinks --installed`, `check-transient`) passed. The only decay found is 25 stale agent stamps, all dated 2026-10-12 (31 days against an `agent_ttl` of 30d), none in a section with a Recheck assertion; `kb-verify` lists the same 25. They are all severity 5, all the same age and all owned by @dhtaylor, so they sort by ID, and the cap of 10 per owner cuts from the bottom. Held back (15) and re-checked the same day, 2026-11-12: each of the 15 sources was re-read, all held, and all 15 stamps were renewed, so none is held back or stale any longer (5c2cefe8, 64e3db48, 6c82b80a, 7f7cb6b1, 8e75173a, 9b143b51, 9ffb90b7, a00bcfec, ae583862, cc3a9c90, cca10a95, dc358049, e461b653, e78d6b53, e8dd6ce4).

```yaml
- id: 032e28c5
  category: stale fact
  status: resolved
  file: guardrail-verification.md
  section: "A contract can only be tested by following it"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-12 · by: agent · method: doc-review"
  age: 31d
  escalate: true
  date: 2026-11-12
  finding: "The stamp under the Source: line citing [[knowledge-agent-architecture-combination-plan-revised]] is an agent stamp dated 2026-10-12, 31 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-11. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-12 — re-read against documents/knowledge-agent-architecture-combination-plan-revised.md (§9.5) and ai-kb:CONVENTIONS.md at v0.4.0 (a318c28), and re-stamped, method doc-review"

- id: 0daec394
  category: stale fact
  status: resolved
  file: secret-governance.md
  section: "A pre-commit hook is not the enforcement boundary"
  source: "script-check-secrets"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-12 · by: agent · method: doc-review"
  age: 31d
  escalate: true
  date: 2026-11-12
  finding: "The stamp under the Source: line citing [[script-check-secrets]] is an agent stamp dated 2026-10-12, 31 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-11. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-12 — re-read against ai-kb:scripts/check-secrets at v0.4.0 (a318c28; unchanged since the stub's pinned c9dc309) and re-stamped, method doc-review"

- id: 141a0ce2
  category: stale fact
  status: resolved
  file: design-thesis.md
  section: "The anti-pattern this rejects: knowledge-as-behavior"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-12 · by: agent · method: doc-review"
  age: 31d
  escalate: true
  date: 2026-11-12
  finding: "The stamp under the Source: line citing [[knowledge-agent-architecture-combination-plan-revised]] is an agent stamp dated 2026-10-12, 31 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-11. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-12 — re-read against §0 of documents/knowledge-agent-architecture-combination-plan-revised.md and documents/knowledge-agent-architecture-combination-plan.md (identical text) and re-stamped, method doc-review"

- id: 14b55b7b
  category: stale fact
  status: resolved
  file: retrieval-eval-integrity.md
  section: "A result is about the protocol that held still"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-12 · by: agent · method: doc-review"
  age: 31d
  escalate: true
  date: 2026-11-12
  finding: "The stamp under the Source: line citing [[knowledge-agent-architecture-combination-plan-revised]] is an agent stamp dated 2026-10-12, 31 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-11. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-12 — re-read against documents/knowledge-agent-architecture-combination-plan-revised.md (§9.14, §9.16, §9.17) and re-stamped, method doc-review"

- id: 1510663a
  category: stale fact
  status: resolved
  file: retrieval-eval-integrity.md
  section: "One trial per case shows direction, not frequency"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-12 · by: agent · method: doc-review"
  age: 31d
  escalate: true
  date: 2026-11-12
  finding: "The stamp under the Source: line citing [[knowledge-agent-architecture-combination-plan-revised]] is an agent stamp dated 2026-10-12, 31 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-11. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-12 — re-read against documents/knowledge-agent-architecture-combination-plan-revised.md (§9.17) and ai-kb:documents/eval-2026-09-28-intelligence-analysis-bakeoff and eval-2026-09-28-routing-sample READMEs at v0.4.0 (a318c28), and re-stamped, method doc-review"

- id: 16787c74
  category: stale fact
  status: resolved
  file: guardrail-verification.md
  section: "Verification is scoped to the structure it ran against"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-12 · by: agent · method: doc-review"
  age: 31d
  escalate: true
  date: 2026-11-12
  finding: "The stamp under the Source: line citing [[knowledge-agent-architecture-combination-plan-revised]] is an agent stamp dated 2026-10-12, 31 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-11. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-12 — re-read against documents/knowledge-agent-architecture-combination-plan-revised.md (§9.9, §9.11) and ai-kb:CONVENTIONS.md section 5 at v0.4.0 (a318c28), and re-stamped, method doc-review"

- id: 26bd81ce
  category: stale fact
  status: resolved
  file: secret-governance.md
  section: "The capture boundary: refuse before anything is written"
  source: "script-kb-capture"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-12 · by: agent · method: doc-review"
  age: 31d
  escalate: true
  date: 2026-11-12
  finding: "The stamp under the Source: line citing [[script-kb-capture]] is an agent stamp dated 2026-10-12, 31 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-11. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-12 — re-read against ai-kb:scripts/kb-capture at v0.4.0 (a318c28; the stub pins 35f0e95, the only change since is an unrelated read-only-library guard), ai-kb:scripts/check-secrets and engine issue #9, and re-stamped, method doc-review"

- id: 303af03e
  category: stale fact
  status: resolved
  file: guardrail-verification.md
  section: "A clean kb-audit sweep proves structural soundness, not that a fact's content is still true"
  source: "2026-09-22-two-guardrail-defects-reached-the-remote-scripts-committed"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-12 · by: agent · method: doc-review"
  age: 31d
  escalate: true
  date: 2026-11-12
  finding: "The stamp under the Source: line citing [[2026-09-22-two-guardrail-defects-reached-the-remote-scripts-committed]] is an agent stamp dated 2026-10-12, 31 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-11. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-12 — re-read against episodic/2026-09-22-two-guardrail-defects-reached-the-remote-scripts-committed.md and documents/knowledge-agent-architecture-combination-plan-revised.md (§9.13) and re-stamped, method doc-review"

- id: 49312329
  category: stale fact
  status: resolved
  file: design-thesis.md
  section: "The separation principle"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-12 · by: agent · method: doc-review"
  age: 31d
  escalate: true
  date: 2026-11-12
  finding: "The stamp under the Source: line citing [[knowledge-agent-architecture-combination-plan-revised]] is an agent stamp dated 2026-10-12, 31 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-11. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-12 — re-read against §0 and §9.13 of documents/knowledge-agent-architecture-combination-plan-revised.md and §0 of documents/knowledge-agent-architecture-combination-plan.md (identical text) and re-stamped, method doc-review"

- id: 4b7911b3
  category: stale fact
  status: resolved
  file: guardrail-verification.md
  section: "A default is part of the guardrail"
  source: "knowledge-agent-architecture-combination-plan-revised"
  severity: 5
  owner: "@dhtaylor"
  stamp: "2026-10-12 · by: agent · method: doc-review"
  age: 31d
  escalate: true
  date: 2026-11-12
  finding: "The stamp under the Source: line citing [[knowledge-agent-architecture-combination-plan-revised]] is an agent stamp dated 2026-10-12, 31 days old; the domain's agent_ttl is 30d, so it fell due on 2026-11-11. The section has no Recheck assertion. To close: re-read the cited source and re-stamp with the method used. Re-stamping without re-verifying is not a fix."
  resolved: "2026-11-12 — re-read against documents/knowledge-agent-architecture-combination-plan-revised.md (§9.18), ai-kb:documents/state-change-gates.md and scripts/kb-bootstrap at v0.4.0 (a318c28) and ai-kb@cabe940; \"the one script that writes machine-level configuration\" no longer held (kb-library and kb-schedule also write machine-level state), so reworded to the gates doc's \"highest-blast-radius script\" and re-stamped, method doc-review"
- id: e695ed8d
  category: "stale-recheck"
  status: "resolved"
  file: "using-ai-kb.md"
  section: "What is the engine's status?"
  assertion: "grep -qF 'This is early, working software, version 0.4.0, with one author so far.' \"$KB_ENGINE_ROOT/README.md\""
  stamp: "2026-11-21 · by: agent · method: doc-review"
  exit: "exit 1"
  date: "2026-11-23"
  resolved: "2026-11-23 — the v0.5.0 release changes the README status line to version 0.5.0; the fact is superseded with a note, the Recheck greps the new sentence and passes against release-v0.5.0 (94b5882), and fails against v0.4.0"

```
