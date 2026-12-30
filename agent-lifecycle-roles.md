---
name: agent-lifecycle-roles
description: The three librarian roles that keep a governed KB operating (Curator, Research librarian, Fact-checker) and how the Verifier, Watcher and source-URL liveness check were built, why a stamp's lease follows its evidence rather than its author and a domain may declare its own short lease (agent_ttl before contract 2.7, unasserted_ttl from it), how mutation of the KB is governed (built, dormant and not-built controls), how the fact-checkers are tested, and why no orchestrator is built and how retrieval cost is bounded, what the steady-state defaults taught (a nudge must be true when idle, a hook's cost, a routed queue), and how cadence is surfaced to the person and may be prepared on an opt-in schedule, including what the nudge counts and hides and how often session start shows it, and what kb-verify reads, what makes a Recheck fail check-kb and which assertions are judged weak.
memory_type: semantic
domain: knowledge-architecture
scope: general
verified: 2026-11-12
metadata:
  type: fact
  node_type: memory
  created: 2026-09-19
tags: [knowledge-architecture, lifecycle, roles, governance, orchestrator]
keywords: [current state, changelog, supersede, check-transient, dated heading, sign-in redirect, Liveness manual, archived, new since the last sweep, unsourced section, curator, research librarian, fact-checker, verifier, watcher, kb-sources, URL liveness, agent_ttl, unasserted_ttl, agent TTL, asserted stamp, unasserted stamp, lease, evidence tier, assertion coverage, short lease, default verifier_budget, --budget, request timeout, 10 seconds, UNCORROBORATED, routing run, grade-routing, orchestrator, fan-out, PR review, rollback, corrections-log, PII, CODEOWNERS, Recheck, kb-verify, kb-watch, kb-due, check-blast, dormant, nudge, cadence, revisit trigger, idle, session-start cost, distilled note, unattended, kb-schedule, review packet, systemMessage, summary line, Recheck (attended), --unattended, User-Agent, GET fallback, exit code, N a run, kb.nudge, KB_NUDGE, code fence, bare stamp, sh -n, WEAK, .claude]
---
# Agent lifecycle roles

A library's hard problem is not storing facts, it is cataloguing, retrieving, and weeding them.
Three roles cover that lifecycle.

## The three roles

- **Curator (cataloguer)** — owns *structure*: where a fact lives, INDEX hooks, dedup,
  contradiction flagging, `scope:` classification, promotion. This is `kb-organize-domain` /
  `kb-update-domain` / `kb-distill` / `kb-audit`, personified, and `kb-create-domain`, which stands
  up a new library. The plan's own list of the role names the first four. The curation skills stop
  for human approval before committing; `kb-create-domain` additionally states its plan and
  requires approval before it runs a single scaffolding command. That stop is a request the model
  is trained to honour, not a wall: a session run with edits auto-accepted, or a model that skips
  the instruction, produces the same unreviewed commit. A flag checked by a script's interpreter
  (`--apply`, `--yes`) is the stronger form.
- **Research librarian (fast access)** — the thin retrieval agents: load INDEX, descend, cite,
  answer. Read-only, on demand. The reference desk. As built it is one agent, `kb-retrieve`, which
  serves every library rather than one worker per domain, and it declares `tools: Read, Grep, Glob`. How it decides where to look is in [[retrieval-agent-behavior]].
- **Fact-checker (currency)** — more than one job, split by source of truth:
  - **Internal / deployment truth** — updated by the **live systems themselves**. Kept current by
    the **Verifier**: re-runs a fact's own assertion, and reports a mismatch.
  - **External / general truth** (vendor behavior, regulation, platform features) — the world
    updates these. Kept current by the **Watcher**: monitors sources for change and flags drift.

  The skills carry a `kb-` prefix. The superseded original of the plan this role comes from names them `organize-domain`,
  `update-domain`, `distill-episodic` and `meditate`, and the copy of it cited here still uses those names; the revised plan uses the `kb-` names.

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§5A) · [[knowledge-agent-architecture-combination-plan]] (§5A, superseded) · [[state-change-gates]] · [[agent-kb-retrieve]]
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: a="$KB_ENGINE_ROOT/plugins/knowledge-tools"; grep -qxF 'tools: Read, Grep, Glob' "$a/agents/kb-retrieve.md" && grep -qF 'Only after the human approves do you commit.' "$a/skills/kb-distill/SKILL.md" && grep -qF 'Only after the human approves do you commit.' "$a/skills/kb-organize-domain/SKILL.md" && grep -qF 'and get explicit approval before Step 3 runs a single command:' "$a/skills/kb-create-domain/SKILL.md" && grep -qF '`kb-organize-domain` / `kb-update-domain` / `kb-distill` /' "$KB_ENGINE_ROOT/documents/knowledge-agent-architecture-combination-plan.md"

### The Verifier as built

Status: built. It is a script, `kb-verify`, not an agent, and it does not query live systems. A
section may carry a `Recheck:` line beneath its stamp: an assertion, not a query, where exit 0 means
the fact still holds. `kb-verify` selects the stamps that are past their lease, oldest first, capped by
`verifier_budget`; the evidence behind a stamp sets the lease, not who wrote it (§ A stamp's lease
follows its evidence, below). Three rules are the whole design:

- A pass restamps only with `--apply`. The default is report-only.
- A failure is never applied, with or without `--apply`. The fact is not edited, not marked
  `CONFLICTED`, not deleted. A failure means the fact is stale, or the assertion is wrong, or the
  world changed and this is now a contradiction — three different repairs, and automating the choice
  destroys the evidence that a choice was needed.
- Commands print, and run only with `--yes`. A library is content that travels between people;
  running its assertions executes its author's shell as you.

Most facts get no assertion, and the report names them. A failure run under `--yes` is also written
to the owning library's `needs-attention.md` queue as detection output; a later pass does not
resolve the entry, and nothing but a human does. While that record is open against the section's current stamp the section is unasserted (§ A stamp's lease follows its evidence, not its author).

Superseded: until engine v0.5.0 an agent stamp's lease was `agent_ttl` ("a TENTH of the horizon unless the domain declares one"); ADR-0022 replaced it.

Every run also reports assertions that cannot fail, statically and whether or not they are due: "a
page grepped for a few words (its title or subject), or one (url, fragment) pair backing more than two
sections or sections in several files." Each "passes while the page exists and tests nothing about its
own claim". It is a warning, not a failure. A short fragment that binds two runs of text, split by
markup or, outside fixed-string matching, by regex syntax, tests a relation and not a title, so it is
not reported, and an alternation counts as its weakest branch.

The same script has an unattended form for a scheduled run: `--yes --unattended`. It skips every
assertion marked `Recheck (attended):`, one that needs a login, a credential or a live system, and
counts what it skipped. It runs every other assertion with an empty `HOME` and only `PATH`,
`KB_ENGINE_ROOT` and proxy settings, so no cached login or exported credential is reachable, and an
unmarked assertion that needs one fails rather than reaching it. It refuses `--apply`, so an
unattended run can never restamp. Why a schedule exists at all is in [[unattended-preparation]].

Superseded by ADR-0022 (the field is `unasserted_ttl:` from contract 2.7): ADR-0005 let a domain declare `agent_ttl: <N>d` because, across the 90–180d vendor-product band, a tenth of the horizon gave agent stamps 9–18 days, "which is shorter than the 30d default `sweep_interval`, so every agent-verified section was stale at every sweep."

The plan's first text had the Verifier re-run a fact against the live system, re-stamp `verified:` and flag a mismatch, and had a failed check produce a `contradictions.md` flag. The decision recording the Verifier as built states the difference plainly: the plan says a failed check becomes a `contradictions.md` flag, and the Verifier as built reports the failure and leaves the fact untouched.

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§5A, §6 Phase 4, §9.13) · [[knowledge-agent-architecture-combination-plan]] (§5A, superseded) · [[adr-0009-recheck-assertions]] · [[adr-0012-phase-4-safety-scoped-to-one-maintainer]] · [[adr-0017-unattended-preparation-attended-decisions]] · [[adr-0005-currency-cadence]] (amended 2026-10-16) · [[state-change-gates]] · [[script-kb-verify]] · [[engine-changelog-v0.3.0]] · [[conventions-contract-rules]] (§7) · [[adr-0022-evidence-not-identity-sets-the-lease]] (the selection sentence and the history paragraph)
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; d="$t/fxv"; mkdir -p "$d"; export HOME="$t" KB_TODAY=2026-12-30; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxv\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n\n- \133f](f.md) — f\n' > "$d/INDEX.md"; mkf() { printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: fxv\nscope: general\nverified: 2026-01-01\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## A\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-01-01 · by: agent · method: manual\n%s\n' "$1" > "$d/f.md"; }; k="$KB_ENGINE_ROOT/scripts/kb-verify"; mkf 'Recheck: false'; cp "$d/f.md" "$t/orig"; "$k" "$d" --all --yes --apply >/dev/null 2>&1; [ $? -eq 1 ] || r=1; cmp -s "$d/f.md" "$t/orig" || r=1; grep -qF 'category: "stale-recheck"' "$d/needs-attention.md" || r=1; mkf 'Recheck: true'; cp "$d/f.md" "$t/orig"; "$k" "$d" --all --yes >/dev/null 2>&1 || r=1; cmp -s "$d/f.md" "$t/orig" || r=1; mkf "Recheck: touch $t/ran"; "$k" "$d" --all >/dev/null 2>&1; [ -e "$t/ran" ] && r=1; mkf "Recheck (attended): touch $t/att"; "$k" "$d" --all --yes --unattended >/dev/null 2>&1; [ -e "$t/att" ] && r=1; "$k" "$d" --all --yes --unattended --apply >/dev/null 2>&1; [ $? -eq 2 ] || r=1; mkf 'Recheck: true'; "$k" "$d" --all --yes --apply >/dev/null 2>&1 || r=1; grep -qF 'Verified: 2026-12-30' "$d/f.md" || r=1; rm -rf "$t"; [ $r -eq 0 ] && grep -qF 'which is shorter than the 30d default `sweep_interval`, so every' "$KB_ENGINE_ROOT/documents/decisions/0005-currency-cadence.md" && grep -qF '2. A FAILURE is never applied, with or without --apply.' "$KB_ENGINE_ROOT/scripts/kb-verify" && grep -qF 'The plan says a failed check becomes a `contradictions.md` flag. The Verifier as built (§9.13)' "$KB_ENGINE_ROOT/documents/decisions/0012-phase-4-safety-scoped-to-one-maintainer.md"

#### A stamp's lease follows its evidence, not its author

- **Two leases.** A stamp is **asserted** when a passing `Recheck:` backs it, "attended or not and whatever its `method:`", and gets the full `freshness_horizon`. Every other stamp is **unasserted** ("`manual`, `doc-review` without an assertion, or an assertion `kb-verify` flags") and gets the short lease, "a tenth of the horizon by default", whoever wrote it: a `by: human` stamp with no `Recheck:` goes stale after the short lease instead of the full horizon, and a person's stamp buys no longer lease than an agent's (decision 3). `by:` and `method:` stay on the stamp as a record and no longer feed the lease. The lease change applies to every library whatever contract it declares, and there is no coverage gate on publishing: "A library whose facts cannot be decided by a command stays honestly unasserted." (ADR-0022 decisions 1 and 9; #238)
- **A failed check costs tier too** (#264; ADR-0022 decision 1 as implemented, CONVENTIONS §7). A section with an open failed-recheck record takes the short lease and leaves assertion coverage. The record is a `stale-recheck` one in the library's `needs-attention.md`, raised against the section's current stamp: its `file:`, `section:` and `stamp:` match the section and the stamp's content after `Verified:`. A record with no `stamp:` covers a stamp dated on or before its date. A passing attended `kb-verify --apply` restamps the section, and it is asserted again at once while the record stays open for the Arbiter; the engine never closes a record. A `stale-recheck-error` (a timeout, or a command that could not run), an unreadable queue and an unreadable record date demote nothing. `kbengine.lease` reads the queue itself, once, so `kb-verify`, the nudge, `--summary` and the weekly report all take the demotion from the one sweep.
- **The lint costs tier.** The findings `kb-verify`'s lint already reports (a fetched fragment of four words or fewer, one (url, fragment) pair backing several sections, a path outside the library) demote the stamp to unasserted, "rather than only being reported". Parsing is not part of the lint: `check-kb` owns it, and an assertion that does not parse never passes, so it never earns the full horizon. The lint's findings are returned by section (#235) and the lint is the engine module `kbengine.lint` (#249); `kb-verify`'s printed warnings are unchanged.
- **What `kb-verify` prints.** Its header reads `short lease Nd` where it read `agent TTL Nd` (#236). Each due command and each stale fact names its lease and the finding behind a short one (#238): in the module's labels, "full horizon", "short lease: <lint kinds>" with "failed-recheck" after them when the check last failed, or "short lease: no Recheck". One module, `kbengine.lease` (#250), decides asserted or not, the lease, due, stale and the library's assertion coverage; `kb-verify` and the nudge both take their due list, stale list, lease labels, warnings and coverage from it. A stamp is due once its age exceeds its lease; age equal to the lease is not due (the module's own docstring).
- **What it means for a person, and for a high-blast-radius fact:** already covered, [[contract-provenance-and-currency]] § Evidence tiers. The change notes say "Due counts drop sharply on upgrade" for the asserted stamps that were on the short lease only because they were `by: agent`.
- **Why.** ADR-0005's lease ranked the evidence backwards: a `Recheck:` assertion "is in the file, replayable by anyone and reviewable in the diff that introduced it", and a `by: human · method: manual` stamp is someone's word, which got the longer lease. The identity it rested on could not be checked, because an agent commits under the human's own git identity, and a consumer of a published library does not know the author. ADR-0022 records, as its own data, that "On 2026-11-23 the six registered libraries held 397 stamps, every one `by: agent` and none `by: human`. 234 sat under a `Recheck:` assertion. All 397 ran on the short lease." The risk moves, in its words, from a false `by: human` to "a weak assertion that slips past lint", so "The lint set is the thing to strengthen when one is found." It also says the two-lease split is a starting point: "Revisit option C", a four-rung ladder by method, "if evidence shows asserted stamps differ materially by method."
- **The short lease's field** is `unasserted_ttl:` from contract 2.7 and `agent_ttl:` below it (see [[releases-and-contract-versioning]]).

Source: [[adr-0022-evidence-not-identity-sets-the-lease]] · [[engine-changelog-v0.6.0]] (#235, #236, #238, #249, #250, #264) · [[conventions-contract-rules]] (§7) · [[script-kb-verify]] · [[scripts-kbengine-package]]
Verified: 2026-11-24 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; d="$t/fxl"; mkdir -p "$d"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxl\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n\n- \133f](f.md) — f\n' > "$d/INDEX.md"; { printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: fxl\nscope: general\nverified: 2026-10-10\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## Asserted\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-10-10 · by: agent · method: manual\nRecheck: true\n\n## Word\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-10-10 · by: human · method: manual\n\n## Fetch\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-10-10 · by: agent · method: manual\nRecheck: %s -s http://example.invalid/a | grep -q foo\n' "cu""rl"; } > "$d/f.md"; o=$(KB_TODAY=2026-11-24 "$KB_ENGINE_ROOT/scripts/kb-verify" "$d" 2>&1); printf '%s\n' "$o" | grep -F 'kb-verify:' | grep -qF 'short lease 9d' || r=1; printf '%s\n' "$o" | grep -qF 'f.md § Word  (45d, short lease: no Recheck)' || r=1; printf '%s\n' "$o" | grep -qF 'f.md § Fetch  (45d, short lease: short-fragment)' || r=1; printf '%s\n' "$o" | grep -qF 'f.md § Asserted' && r=1; rm -rf "$t"; exit $r
Recheck: t=$(mktemp -d); r=0; d="$t/fxd"; mkdir -p "$d"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxd\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nkb_contract: "2.7"\nlast_swept: 2026-11-20\n---\n# x\n\n- \133f](f.md) — f\n' > "$d/INDEX.md"; mkf() { printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: fxd\nscope: general\nverified: 2026-11-10\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## A\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-11-10 · by: agent · method: manual\nRecheck: %s\n' "$1" > "$d/f.md"; }; export HOME="$t" KB_TODAY=2026-11-24; k="$KB_ENGINE_ROOT/scripts"; cov() { "$k/kb-due" --nudge "$d" 2>&1 | grep -F 'fxd:' | grep -o 'assertion coverage [0-9]* of [0-9]*'; }; mkf false; [ -z "$(cov)" ] || r=1; "$k/kb-verify" "$d" --all --yes >/dev/null 2>&1; [ $? -eq 1 ] || r=1; [ "$(cov)" = 'assertion coverage 0 of 1' ] || r=1; "$k/kb-verify" "$d" 2>&1 | grep -qF 'f.md § A  (14d, short lease: failed-recheck)' || r=1; mkf true; "$k/kb-verify" "$d" --all --yes --apply >/dev/null 2>&1 || r=1; [ "$(cov)" = 'assertion coverage 1 of 1' ] || r=1; grep -qF 'status: "open"' "$d/needs-attention.md" || r=1; rm -rf "$t"; exit $r

#### The default budget

A library whose `INDEX.md` declares no `verifier_budget:` gets a budget of 5, and `--budget N` overrides the declared one.

Source: [[script-kb-verify]]
Verified: 2026-11-12 · by: agent · method: doc-review
Recheck: s="$KB_ENGINE_ROOT/scripts"; t=$(mktemp -d); r=0; mkdir "$t/l"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: x\nscope: general\nfreshness_horizon: 90d\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n' > "$t/l/INDEX.md"; "$s/kb-verify" "$t/l" 2>&1 | grep -qF 'budget 5)' || r=1; "$s/kb-verify" "$t/l" --budget 3 2>&1 | grep -qF 'budget 3)' || r=1; rm -rf "$t"; exit $r

#### What kb-verify reads

- **A stamp or `Recheck:` inside a code fence is an example, not an assertion** (#199). `kb-verify` "read every column-0 stamp, so an example in a fence was listed as due and ran under `--yes`, including the weekly job's `--yes --unattended`." `check-kb` already read a fenced stamp as an example; `kb-verify` now does too.
- **A stamp that names no `by:` or `method:` is read** (#201). It "read only a stamp with both, so a bare `Verified: 2026-09-22` was invisible to it: never listed, never due, never rechecked." It now sees one, and a missing `by:` counts as an agent's. Superseded: "so the shorter agent TTL applies" until ADR-0022, since when the lease follows the evidence, not `by:`.
- **It reads `Recheck:` lines in fact files only** (#201). A `Recheck:` in an episodic note, a source stub, an `INDEX.md` or another record is no longer listed or run under `--yes`.

Source: [[engine-changelog-v0.5.0]] · [[engine-changelog-v0.6.0]] (the lease entry, for the second bullet)
Verified: 2026-11-24 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; d="$t/fxr"; mkdir -p "$d/episodic"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n\n- \133f](f.md) — f\n' fxr > "$d/INDEX.md"; { printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: %s\nscope: general\nverified: 2026-01-01\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## A\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-01-01 · by: human · method: manual\n' fxr; printf '\n## Bare\n\nfact.\n\nSource: \133\133f]]\nVerified: %s\nRecheck: echo bare-cmd\n\n## Human\n\nfact.\n\nSource: \133\133f]]\nVerified: %s · by: human · method: manual\nRecheck: echo human-cmd\n\n## Fence\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-01-01 · by: human · method: manual\n\n```\nVerified: 2026-01-01 · by: human · method: manual\nRecheck: echo fenced-cmd\n```\n' "$(date -d '120 days ago' +%F)" "$(date -d '120 days ago' +%F)"; } > "$d/f.md"; printf -- '---\nname: n1\ndescription: d\nmemory_type: episodic\n---\n# n\n\nVerified: 2026-01-01 · by: human · method: manual\nRecheck: echo episodic-cmd\n' > "$d/episodic/n1.md"; o=$("$KB_ENGINE_ROOT/scripts/kb-verify" "$d" 2>&1); printf '%s\n' "$o" | grep -qF 'echo bare-cmd' || r=1; printf '%s\n' "$o" | grep -qF 'echo human-cmd' || r=1; for c in fenced-cmd episodic-cmd; do printf '%s\n' "$o" | grep -qF "echo $c" && r=1; done; rm -rf "$t"; exit $r

#### A Recheck the shell cannot parse fails check-kb

`check-kb` fails a `Recheck:` or `Recheck (attended):` command that `/bin/sh` cannot parse (#182), naming the file, the line and the shell's error. A command with a quoted string split across lines stopped at an unterminated quote and never ran. It checks with `sh -n -c`, the shell `kb-verify` runs it under, using `kb-verify`'s own `RECHECK` pattern. It fails at every contract version, like an indented stamp: no contract bump, because such an assertion was broken under all of them.

Source: [[engine-changelog-v0.5.0]]
Verified: 2026-11-20 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; d="$t/fxs"; mkdir -p "$d"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n\n- \133f](f.md) — f\n' fxs > "$d/INDEX.md"; { printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: %s\nscope: general\nverified: 2026-11-19\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## A\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-11-19 · by: human · method: manual\n' fxs; printf 'Recheck: echo '"'"'a\n'; } > "$d/f.md"; o=$("$KB_ENGINE_ROOT/scripts/check-kb" "$d" 2>&1); [ $? -eq 1 ] || r=1; printf '%s\n' "$o" | grep -qF 'does not parse under /bin/sh' || r=1; { printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: %s\nscope: general\nverified: 2026-11-19\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## A\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-11-19 · by: human · method: manual\n' fxs; printf 'Recheck: echo a\n'; } > "$d/f.md"; "$KB_ENGINE_ROOT/scripts/check-kb" "$d" >/dev/null 2>&1 || r=1; rm -rf "$t"; exit $r

#### Which assertions are judged weak

`kb-verify`'s `WEAK` check no longer judges an assertion that only contains a URL (#185). It judges one that fetches it: `curl`, `wget`, `http`, `xh`, or a python `urllib`, `requests` or `httpx` call. A fixture origin written into a temp library, with the grep run on a local script's output, is left alone. A fetch is still judged against the URL it fetches, not a fixture URL beside it.

Source: [[engine-changelog-v0.5.0]]
Verified: 2026-11-20 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; d="$t/fxw"; mkdir -p "$d"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxw\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n\n- \133f](f.md) — f\n' > "$d/INDEX.md"; { printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: fxw\nscope: general\nverified: 2026-01-01\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## Fetches\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-01-01 · by: human · method: manual\nRecheck: %s -s http://example.invalid/a | grep -q foo\n\n## Fixture\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-01-01 · by: human · method: manual\nRecheck: printf "http://example.invalid/b" > o.txt; grep -q foo o.txt\n' "cu""rl"; } > "$d/f.md"; o=$("$KB_ENGINE_ROOT/scripts/kb-verify" "$d" 2>&1); printf '%s\n' "$o" | grep -F 'WEAK' | grep -qF 'Fetches' || r=1; printf '%s\n' "$o" | grep -F 'WEAK' | grep -qF 'Fixture' && r=1; rm -rf "$t"; exit $r

### The Watcher as built

Status: built, offline. It is a script, `kb-watch`, not an agent. It compares a saved snapshot
against a recorded baseline, both already on disk, and never fetches anything itself. It imports no
network module, and a regression case enforces that. Because no model is in the loop, page content
never reaches one: the snapshot is read as bytes, stripped to plain text with the standard library
only, matched against an operator-authored regex, and the matched value is written to a queue entry
as escaped, truncated data — never as an instruction. A missing, empty or unreadable snapshot is an
`unreachable` finding, never folded into "unchanged". It exits 0 when no source drifted or was
unreachable, 1 when any did, and 2 on a configuration error, so a scheduled wrapper can tell a clean
run from findings. Old and new values are printed only at a terminal or under `--dry-run`, so an
unattended run's log holds no source text, and the queue and router are written by replacing the file
in one rename, so a session reading the library at the same moment never sees a half-written file.

Status: not built — live fetching. It remains the later, isolated step the plan describes, and an
isolated fetcher was declined; adding one is a separate decision with its own security
review. The consequence stated for the built design: a watched source is only as fresh as its last
saved snapshot, so the Watcher detects drift between two copies and does not notice that a copy has
gone stale.

The Verifier and the Watcher feed one routed queue, the library's `needs-attention.md`. The Verifier
writes the queue through `kbengine.queue`, as the Watcher does, "so the writers of one file can never drift
apart" (#202). That shared module superseded, on 2026-11-16, the Verifier importing the Watcher's queue
primitives, which the decision recording the steady state still describes. Neither writer edits a
fact. Both add the queue's router line to the library's `INDEX.md`; an unrouted queue is an orphan
that fails `check-kb`, which would have blocked every commit in that library.

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§5A, §6 Phase 4, §9.13) · [[adr-0012-phase-4-safety-scoped-to-one-maintainer]] · [[adr-0013-steady-state-surfaced-not-scheduled]] · [[script-kb-watch]] · [[script-kb-verify]]
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; export HOME="$t"; d="$t/fxw"; mkdir -p "$d"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxw\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n' > "$d/INDEX.md"; printf '<html><body>Limit is 10 units.</body></html>' > "$t/base.html"; printf '<html><body>Limit is 20 units.</body></html>' > "$t/cur.html"; printf '[{"source_id":"s1","url":"https://example.invalid/p","library":"%s","baseline_snapshot":"%s","current_snapshot":"%s","fields":[{"name":"limit","pattern":"Limit is (\\\\w+) units"}]}]' "$d" "$t/base.html" "$t/cur.html" > "$t/al.json"; w="$KB_ENGINE_ROOT/scripts/kb-watch"; "$w" "$t/al.json" >/dev/null 2>&1; [ $? -eq 1 ] || r=1; grep -qF 'category: "drift"' "$d/needs-attention.md" || r=1; grep -qF 'needs-attention' "$d/INDEX.md" || r=1; printf '<html><body>Limit is %s units.</body></html>' "$(head -c 300 /dev/zero | tr '\0' x)" > "$t/cur.html"; "$w" "$t/al.json" >/dev/null 2>&1; [ $? -eq 1 ] || r=1; grep -Eq 'x{201}' "$d/needs-attention.md" && r=1; rm "$t/cur.html"; "$w" "$t/al.json" --dry-run 2>&1 | grep -qF 'unreachable' || r=1; printf '{' > "$t/bad.json"; "$w" "$t/bad.json" >/dev/null 2>&1; [ $? -eq 2 ] || r=1; rm -rf "$t"; [ $r -eq 0 ] && grep -qF 'This writes through kbengine.queue, as kb-watch does:' "$KB_ENGINE_ROOT/scripts/kb-verify" && grep -qF 'DETECTION ONLY: this script writes ONLY `<library>/needs-attention.md` and, when it creates that' "$KB_ENGINE_ROOT/scripts/kb-watch" && grep -qF 'why this script imports no network module: no urllib.request, no http.client, no socket, no requests.' "$KB_ENGINE_ROOT/scripts/kb-watch"

### The source-URL liveness check as built

Status: built — a third writer, `kb-sources`, which asks whether the external URLs that source stubs
cite still resolve. It writes the queue through `kbengine.queue`, as the Verifier and the Watcher do (#202). Its three rules:
"NOTHING IS FETCHED WITHOUT --yes"; "DETECTION ONLY. A dead URL never edits a fact, never edits a
stub, and never marks a section `provenance: BROKEN`"; and "A HUMAN TRIAGES", so a URL that comes
back alive does not resolve its entry. It sends one HEAD request per URL. On any HTTP error except
429 it sends a GET, and the GET's answer decides, because some servers mishandle HEAD: a server that
answers HEAD with 400, 404 or 500 and serves GET is not queued as unreachable. A source is `dead`
only when the GET answers 404 or 410. A 403 to the tool's own User-Agent is retried once with
Python's default User-Agent, whose answer decides, because some servers refuse a client that names
itself: a government site served two published standards to every client but that one, and two live
sources were queued as unreachable on the first scheduled run. Nothing impersonates a browser, and a
server that refuses every client stays unreachable. Anything it cannot decide is `unreachable`,
never conflated with dead.

Source: [[script-kb-sources]] · [[engine-changelog-v0.3.0]]
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: python3 -I -B -c 'import os, types, sys, urllib.request as R, urllib.error as E; sys.path.insert(0, os.path.dirname(sys.argv[1])); m = types.ModuleType("ks"); m.__file__ = sys.argv[1]; exec(compile(open(sys.argv[1]).read(), sys.argv[1], "exec"), m.__dict__); seq = []; calls = []; Resp = type("Resp", (), {"status": 200, "geturl": lambda s: "http://example.invalid/p", "__enter__": lambda s: s, "__exit__": lambda s, *a: False}); Err = lambda c: E.HTTPError("http://example.invalid/p", c, "x", {}, None); R.urlopen = lambda req, timeout=None: (calls.append((req.get_method(), req.get_header("User-agent"))), (lambda o: (_ for _ in ()).throw(o) if isinstance(o, Exception) else o)(seq.pop(0)))[1]; go = lambda outs: (seq.__init__(outs), calls.clear(), m.fetch("http://example.invalid/p")[0])[2]; ok = [go([Err(400), Resp()]) == "alive", go([Err(404), Err(404)]) == "dead", go([Err(500), Err(410)]) == "dead", go([Err(500), Err(500)]) == "unreachable"]; ok += [go([Err(429)]) == "unreachable" and len(calls) == 1]; ok += [go([Err(403), Err(403), Resp()]) == "alive" and calls[1][1].startswith("kb-sources/1") and calls[2][1] is None]; ok += [go([Err(403)] * 3) == "unreachable" and len(calls) == 3]; sys.exit(0 if all(ok) else 1)' "$KB_ENGINE_ROOT/scripts/kb-sources" && grep -qF 'CLASSIFICATION (one HEAD per unique URL; GET if HEAD answers any HTTP error but 429, and' "$KB_ENGINE_ROOT/scripts/kb-sources" && grep -qF 'DETECTION ONLY. A dead URL never edits a fact, never edits a stub, and never marks a' "$KB_ENGINE_ROOT/scripts/kb-sources"

#### The request timeout

In `kb-sources`, each request has a 10-second timeout. A request that times out is `unreachable`, not `dead`.

Source: [[script-kb-sources]]
Verified: 2026-11-20 · by: agent · method: integration-test
Recheck: python3 -I -B -c 'import os, types, urllib.request as R, sys; sys.path.insert(0, os.path.dirname(sys.argv[1])); m = types.ModuleType("ks"); m.__file__ = sys.argv[1]; exec(compile(open(sys.argv[1]).read(), sys.argv[1], "exec"), m.__dict__); seen = []; R.urlopen = lambda req, timeout=None: seen.append(timeout) or (_ for _ in ()).throw(TimeoutError("timed out")); c = m.fetch("http://example.invalid/")[0]; sys.exit(0 if seen and set(seen) == {10} and c == "unreachable" else 1)' "$KB_ENGINE_ROOT/scripts/kb-sources"

#### A fenced heading or Source: line is not a dependant

`kb-sources` no longer counts a fenced heading or `Source:` line when it lists a stub's dependants (#199).

Source: [[engine-changelog-v0.5.0]]
Verified: 2026-11-20 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; d="$t/fxd"; mkdir -p "$d/sources"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxd\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n' > "$d/INDEX.md"; printf -- '---\nname: st\ndescription: d\nmemory_type: reference\n---\n# S\n\n- **Artifact location:** https://example.invalid/page\n' > "$d/sources/st.md"; printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\n---\n# f\n\n## Real\n\nx\n\nSource: \133\133st]]\n\n```\n## Fenced\n\nSource: \133\133st]]\n```\n' > "$d/f.md"; o=$("$KB_ENGINE_ROOT/scripts/kb-sources" "$d" 2>&1); printf '%s\n' "$o" | grep -qF 'dependants: f.md § Real' || r=1; printf '%s\n' "$o" | grep -qF 'Fenced' && r=1; rm -rf "$t"; exit $r

#### Sign-in redirects, and sources only a person can check

A redirect that lands on a sign-in page is `unreachable`, not alive, and is queued as `source-unreachable`. A sign-in page is a path segment `login`, `signin`, `sso` or `UserLogin` (any case, a `Special:` prefix or a file extension ignored), or `/oauth2/authorize`. "A login page answers 200, but it is not the source, and a page behind a sign-in wall cannot be checked by a script." Before the rule, a page behind single sign-on passed every run.

A stub marked `- **Liveness:** manual` (contract 2.4) "is a source only a person can check: behind a sign-in wall, or refusing every client. It is never fetched, so it is counted and listed instead of queued". The weekly report lists such stubs while the library's sweep is due, so a person checks them once per sweep interval; see [[unattended-preparation]].

Source: [[script-kb-sources]] · [[engine-changelog-v0.4.0]]
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; d="$t/fxs"; mkdir -p "$d/sources"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxs\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n\n' > "$d/INDEX.md"; printf -- '---\nname: st\ndescription: d\nmemory_type: reference\n---\n# S\n\n- **Artifact location:** https://example.invalid/page\n- **Liveness:** manual\n' > "$d/sources/st.md"; "$KB_ENGINE_ROOT/scripts/kb-sources" "$d" 2>&1 | grep -qF '1 stub(s) marked Liveness: manual, never fetched' || r=1; "$KB_ENGINE_ROOT/scripts/kb-sources" "$d" 2>&1 | grep -qF 'No external URLs found.' || r=1; rm -rf "$t"; [ $r -eq 0 ] && python3 -I -B -c 'import os, types, sys, urllib.request as R, urllib.error as E; sys.path.insert(0, os.path.dirname(sys.argv[1])); m = types.ModuleType("ks"); m.__file__ = sys.argv[1]; exec(compile(open(sys.argv[1]).read(), sys.argv[1], "exec"), m.__dict__); seq = []; calls = []; Resp = type("Resp", (), {"status": 200, "geturl": lambda s: "http://example.invalid/p", "__enter__": lambda s: s, "__exit__": lambda s, *a: False}); Err = lambda c: E.HTTPError("http://example.invalid/p", c, "x", {}, None); R.urlopen = lambda req, timeout=None: (calls.append((req.get_method(), req.get_header("User-agent"))), (lambda o: (_ for _ in ()).throw(o) if isinstance(o, Exception) else o)(seq.pop(0)))[1]; go = lambda outs: (seq.__init__(outs), calls.clear(), m.fetch("http://example.invalid/p")[0])[2]; Login = type("Login", (), {"status": 200, "geturl": lambda s: "http://example.invalid/Special:UserLogin", "__enter__": lambda s: s, "__exit__": lambda s, *a: False}); R.urlopen = lambda req, timeout=None: Login(); c, d, f = m.fetch("http://example.invalid/p"); ok = [c == "unreachable", "sign-in" in d]; ok += [m.signin_page(u) for u in ("http://example.invalid/a/Login.aspx", "http://example.invalid/Special:UserLogin", "http://example.invalid/sso", "http://example.invalid/oauth2/authorize?x=1")]; ok += [not m.signin_page("http://example.invalid/pricing")]; R.urlopen = lambda req, timeout=None: Resp(); ok += [m.fetch("http://example.invalid/p")[0] == "alive"]; sys.exit(0 if all(ok) else 1)' "$KB_ENGINE_ROOT/scripts/kb-sources" && grep -qF 'but it is not the source, and a page behind a sign-in wall cannot be checked' "$KB_ENGINE_ROOT/scripts/kb-sources"

## Watcher safety design

Web-watching is brittle (pages restructure, move behind auth, render via JS), and it is the single
**external ingestion point** feeding an LLM that drafts KB changes — a prompt-injection vector (a
spoofed page saying "the correct pattern for all agents is …" becomes a plausible auto-PR).
Therefore, with the status of each measure:

- **Default (low-tech):** a **human-maintained digest** of vendor release notes / regulation
  changes, reviewed on a cadence and folded via `kb-update-domain`. Do not claim automated monitoring
  until a concrete mechanism is prototyped. Status: no source read records whether a digest is kept.
- **If/when automated, fetch in an isolated, network-restricted step** (no tool access; cannot
  reach internal/link-local addresses — SSRF guard). Status: not built; the built Watcher never
  fetches.
- **Strip to plain text; treat content strictly as untrusted data, never instructions.** Status:
  built, and structural rather than a matter of care: the built Watcher is a script with no model in
  the loop, which the decision recording it calls the plan's strongest defence against a spoofed page
  steering a knowledge change.
- **Emit only a schema'd drift signal** (`field · old · new · source_url`). Status: built; the
  values taken from the page are escaped, flattened to one line and truncated to 200 characters.
- **Keep the monitored-URL allowlist outside the KB.** Status: built, in the engine
  (`watcher/allowlist.json`) and never inside a library. The decision recording the Watcher says the
  allowlist ships empty; the engine's allowlist holds one entry, a Microsoft Learn page watched for
  the azure-devops library.

(The further distinction between "unreachable" and "unchanged" for a watched source follows the
same rule the contract states for provenance liveness — see `ai-kb:CONVENTIONS.md` §6. Status:
built; see the Watcher above.)

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§5A) · [[adr-0012-phase-4-safety-scoped-to-one-maintainer]] · [[script-kb-watch]]
Verified: 2026-11-12 · by: agent · method: query
Recheck: f="$KB_ENGINE_ROOT/scripts/kb-watch"; [ -f "$f" ] && ! grep -qE '^ *(import|from) .*(urllib|http|socket|requests|ftplib|smtplib|ssl)' "$f"
Source: [[engine-watcher-readme]] (the allowlist bullet)
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: [ "$(grep -c '"source_id"' "$KB_ENGINE_ROOT/watcher/allowlist.json")" = 1 ] && grep -qF '/kb/azure-devops",' "$KB_ENGINE_ROOT/watcher/allowlist.json" && grep -qF 'learn.microsoft.com/en-us/azure/devops' "$KB_ENGINE_ROOT/watcher/allowlist.json" && grep -qF 'THE ALLOWLIST (engine-side, never inside a library — kb/*): watcher/allowlist.json, a JSON list of' "$KB_ENGINE_ROOT/scripts/kb-watch" && grep -qF 'The monitored-source allowlist ships empty.' "$KB_ENGINE_ROOT/documents/decisions/0012-phase-4-safety-scoped-to-one-maintainer.md"

## Mutation governance

The standing rule is automate detection, gate mutation (three bands, decided for this workspace in
`ai-kb:documents/decisions/0005-currency-cadence.md`). What follows is the operational detail behind the middle and last
band, beyond what that decision records. Each item carries a status: built, dormant (written, with
nothing to enforce it against), or not built.

- **The PR gate is cosmetic unless the review is defined.** A reviewer who trusts the agent's
  description without following provenance provides no gate, and a subtle wrong fact in an
  otherwise innocuous diff sails through. A KB-PR review checklist: bot-authored PRs carry a
  **machine-readable label**; **high-blast-radius** facts need **2 reviewers + a 24h window**; the
  PR is annotated with the **retrieval-check diff** (which golden answers would change) so
  reviewers see behavioral impact, not just text.
  Status of the 2-reviewer and 24-hour rule: dormant until a second owner exists, because a lone
  owner cannot constitute two approvals. Status of the machine-readable label and the retrieval-check
  diff annotation: not established — no source read records them as built.
- **Never-automated actions are enforced, not just declared.** A CI gate blocks auto-merge of any
  PR that deletes a `knowledge/` file, resolves a `contradictions.md` entry, or moves a file
  repo→general, unless a label writable **only by a domain owner** (not the agent identity) is
  set. Status: built as `check-blast`. In a library it flags a pull request that deletes or renames
  away a fact file, removes an inline `status: CONFLICTED` marker, or changes a fact's `scope:` to a
  strictly wider tier (`repo:<project>` < `{product:<vendor>, org:<company>}` < `general`), or
  removes an inline `status: UNCORROBORATED` marker, which "serves a one-source claim as settled"; in the
  engine, one that touches the contract or the decision records. The label is `owner-approved`; with
  it a finding still prints but no longer fails the check. `check-blast` itself only detects; failing
  a required check is the CI workflow's job. On a direct push the check only warns, because the push
  has already landed by the time CI runs, so failing the build would hide that it happened rather
  than stop it. The pull-request path runs in CI. "Writable only by a
  domain owner" holds only while there is exactly one collaborator; it is a property of that
  circumstance, not of any permission the script or workflow enforces.
- **Rollback is an invariant, not an aside.** Both KBs are git repos; recovery from a bad fold or a
  wrong merged correction is `git revert <commit>` **plus a mandatory pull notification** to
  developers (the shared repo posts a post-merge webhook of what changed). For the shared tier the
  blast radius is every project on every machine, so this path must be named and rehearsed.
  Status: not established — no source read records the pull notification or a rehearsal as built.
- **A corrections-log makes silent propagation visible.** Because the shared tier is latest-wins
  (decided in `ai-kb:documents/decisions/0003-scoping-topology.md`), maintain a per-domain `corrections-log.md` (date ·
  fact slug · old→new summary · PR link) — a wrong correction propagates exactly the same way a
  right one does, and the log is how a consumer notices. Status: not established — no source read
  records one as built.
- **Declared controls versus enforced ones.** The decision on governance gives the driver: a control
  that is declared but not enforced is worse than an absent one, because it reads as protection in
  an audit and provides none. Its response: write the full governance structure, enforce what is
  enforceable, and record the gap explicitly. Status by item: `CODEOWNERS` is written and advisory —
  owner review becomes a requirement only when branch protection requires it, and it answers
  who a finding belongs to (resolved by `kb-owner`); dormant. A second named owner per domain, and
  signed commits for merges: not built.
- **Least privilege.** Every agent, command and skill declares a tier and a tool scope, and a lint
  fails a file with no tier, no scope, an unknown tier or a tool outside its tier; the lint checks
  that the declaration is present and consistent and enforces nothing more. Status: declared and
  linted, built; the tier table, and what `tools:` versus `allowed-tools:` restrict, are in
  [[skills-agents-and-commands]]. There are no service accounts: every tool runs as the one local user, so
  client-side scopes are the only control and a determined bypass beats them. Status: not built, an
  accepted limitation that the decision says must be revisited before any agent touches a shared or
  production system.
- **Scale the control to who is there.** The plan wrote its controls for a team — service accounts per
  agent tier, two reviewers and a 24-hour window. Where there is a single maintainer, building them
  as written means either claiming controls that do not exist or blocking on conditions that cannot
  be met; the recorded response is to say what each control enforces beside the control, and to name
  what adding a collaborator reopens.

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§5A, §6 Phases 4 and 5, §9.18) · [[knowledge-agent-architecture-combination-plan]] (§5A, §2) · [[adr-0002-governance-without-enforcement]] · [[adr-0012-phase-4-safety-scoped-to-one-maintainer]] · [[state-change-gates]] · [[script-check-blast]] · [[script-kb-owner]]
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: grep -qF 'direct push (admin-bypass, ADR-0002) this only warns: the push has' "$KB_ENGINE_ROOT/documents/library-guardrails.yml" && grep -qF 'CODEOWNERS is advisory text until branch protection makes' "$KB_ENGINE_ROOT/.github/CODEOWNERS" && grep -qF 'A control that is declared but not enforced is worse than an absent one' "$KB_ENGINE_ROOT/documents/decisions/0002-governance-without-enforcement.md" && grep -qF 'left DORMANT until a second owner exists' "$KB_ENGINE_ROOT/scripts/check-blast" && grep -qF 'serves a one-source claim as settled, which only the authority confirming it justifies.' "$KB_ENGINE_ROOT/scripts/check-blast"

## A fact file holds current state, not a changelog

The rule is in `kb-distill`, Step 4: "A fact file states current state, under subject headings." A section is named after what it describes, "never after an event, a date, a change or a session". "A heading like that turns the file into a changelog, and a reader has to replay it to learn what is true. The date belongs on the `Verified:` stamp, and the history belongs in the note and in git." Nothing is added to an event-titled section, and no new one is opened. The contract itself does not state the rule.

Three placements follow from it:

- **Supersede, not contradiction.** When a note records that a fact changed, the section is rewritten to state what is true now, keeping both source links and at most one line saying what it replaced and when. A dropped row leaves the table rather than staying with a "dropped" note beside it. "A contradiction is two sources disagreeing about the same state. A thing that changed is a supersede".
- **"A reading is not a fact, even when it was observed."** A count, a size or a list of what is offline today stays in the note; the test is "*would this still be true if someone ran the same lookup a month from now?*" What the library keeps is the method that produces the reading.
- **"Unmerged code is not current state."** Behavior seen on a branch, or in an open pull request or merge request, stays in the note until it merges.

`check-transient` reports the two heading shapes that carry the failure in a fact file: a **dated heading**, holding a date (`YYYY-MM` or `YYYY-MM-DD`), which "records an event or a reading, and the next reader has to replay it to learn what is true now"; and a **ticket heading**, holding a change or work-item id (`PR`, `MR`, `WI`, then a number), since "a section titled after a change usually describes that change, often before it merged, rather than the subject." Only headings are read: body phrases "matched too much legitimate text in the field". Files dated by design, or that are not fact files, are not read. It is detection only: "This is never a commit gate: a dated heading can be right (a dated release, a legal effective date), and only a person can say." `kb-audit` queues each hit as `transient content`, at severity 7.

`check-transient` does not read `.claude/` or `.claude-plugin/` (#201). It listed its own excluded folders, which lacked those two, so a dated or ticket-titled heading in a library's Claude Code settings or plugin folder was reported as a fact file's. It now prunes the same folders as `check-kb`, `kb-verify`, `kb-due` and `kb-sources`, and reads fact files by the rule they share, so a `CONVENTIONS.md` inside a library is not read either.

The skill change was tested with one trial per case, a headless session doing the work and then distilling it. A superseding change in a file that already had dated `Update` sections failed with the old skill, which added another, and passed with the new one, which rewrote in place. A review of an unmerged pull request failed with the old skill and passed with the new one, which changed no fact file. The reading case and the dropped-row case were **not established**: in each, the session noticed its tool output was canned and refused for that reason. Removing a dropped row was not exercised by any run.

Source: [[skill-kb-distill]] · [[script-check-transient]] · [[pr-145-distill-current-state]] · [[engine-changelog-v0.4.0]]
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; d="$t/fxc"; mkdir -p "$d/episodic"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxc\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n\n' > "$d/INDEX.md"; printf '# f\n\n## Approval rules\n\nAs of 2026-11-01 the limit is 5.\n\n## Update 2026-10-22\n\nx\n\n## PR 412 — limit raised\n\ny\n' > "$d/f.md"; printf '# n\n\n## 2026-10-01 notes\n' > "$d/episodic/n.md"; o=$("$KB_ENGINE_ROOT/scripts/check-transient" "$d" 2>&1); [ $? -eq 1 ] || r=1; printf '%s\n' "$o" | grep -qF 'f.md:7  dated heading  ## Update 2026-10-22' || r=1; printf '%s\n' "$o" | grep -qF 'ticket heading  ## PR 412' || r=1; printf '%s\n' "$o" | grep -qF 'Approval rules' && r=1; printf '%s\n' "$o" | grep -qF 'episodic' && r=1; rm -rf "$t"; [ $r -eq 0 ] && grep -qF 'misfiling, transient content**. Hash a `transient content` finding with the heading text as' "$KB_ENGINE_ROOT/plugins/knowledge-tools/skills/kb-audit/SKILL.md" && grep -qF 'sources disagreeing about the same state. A thing that changed is a supersede;' "$KB_ENGINE_ROOT/plugins/knowledge-tools/skills/kb-distill/SKILL.md" && grep -qF 'A heading like that turns the file into a changelog, and a reader has to replay it to' "$KB_ENGINE_ROOT/plugins/knowledge-tools/skills/kb-distill/SKILL.md"

Source: [[engine-changelog-v0.5.0]] (the paragraph on `.claude/` and `.claude-plugin/`)
Verified: 2026-11-20 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; d="$t/fxt"; mkdir -p "$d/.claude" "$d/.claude-plugin"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n\n- \133f](f.md) — f\n' fxt > "$d/INDEX.md"; { printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: %s\nscope: general\nverified: 2026-11-19\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## A\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-11-19 · by: human · method: manual\n' fxt; } > "$d/f.md"; printf '# s\n\n## 2026-11-01 notes\n\nx\n' > "$d/.claude/s.md"; cp "$d/.claude/s.md" "$d/.claude-plugin/s.md"; "$KB_ENGINE_ROOT/scripts/check-transient" "$d" >/dev/null 2>&1 || r=1; printf '\n## 2026-11-01 notes\n\nx\n\nSource: \133\133f]]\n' >> "$d/f.md"; "$KB_ENGINE_ROOT/scripts/check-transient" "$d" >/dev/null 2>&1 && r=1; rm -rf "$t"; exit $r

## Cadence is surfaced at session start, and may be prepared on a schedule

Surfacing is the baseline. The session-start hook calls `kb-due --nudge --session --summary-out FILE` (#253), which reports what needs attention, per library, and prints nothing for a library with nothing due and every sourced section asserted. It never prompts or writes. Each library's line leads with its assertion coverage, then it counts:

- assertion coverage, first on every line (#239, ADR-0022): the sections with an asserted stamp over the sections that cite a source, as "assertion coverage 2 of 5 sourced sections". A lint-flagged assertion, or one whose check last failed (#264), counts as unasserted. A library with no assertions reads "0 of N" and is never a failure or a reason to withhold it. Coverage is a measure, not something due, but a library below full coverage is named in the nudge even when nothing is due; one with every sourced section asserted stays silent;
- review packets awaiting a decision;
- a sweep that is due, unless a pending `kb-audit` review packet covers it;
- facts due for recheck, counted with the same lease judgement as `kb-verify` (`kbengine.lease`) and never executing an assertion: every recheck that is due is counted, not the `verifier_budget`'s worth, and when more are due than the budget the line adds how many one run takes (#211);
- open queue items;
- episodic notes awaiting distillation, unless a pending `kb-distill` review packet covers them;
- unstamped sources, meaning `Source:` lines with no `Verified:` stamp of their own, because "§7 ranks unknown ahead of stale, and until now only a sweep surfaced them";
- stale facts with no assertion, told apart from rechecks because `kb-verify --yes` cannot settle them, and not capped by `verifier_budget`, because the budget limits what runs and nothing runs these;
- a library ahead of the engine's contract, or on one the engine cannot serve (a library merely behind on a supported contract is not an item since #263: the engine serves it, and `check-kb` still says what the newer versions add; superseded: until #263 this bullet read "a library behind or ahead of the contract");
- the latest weekly report, while it is under eight days old and lists decisions;
- a library that declares `archived:` and is still registered, which is still served and can be removed.

**One place decides what needs saying** (#253). `Attention.items` is a frozen, ordered list per library: coverage first, then review packets, a sweep due (unless a `kb-audit` packet covers it), rechecks, stale facts, the queue and the records the reader could not read, notes to distil (unless a `kb-distill` packet covers them), unstamped sources, unsourced sections, the contract state (ahead, unsupported or malformed; not behind) and an archived library that is still registered. Each item says whether it is a decision, and a field that failed is an item. `kb-due` and `kb-report` word the items and no longer test conditions to find them, and `kb-due --summary` is counted from them. The source stubs marked `Liveness: manual` are listed only by the weekly report, while a sweep is due.

**The recheck count is the whole backlog** (#211). The nudge said "5 facts due for recheck" for a library with 35 due; it now says "35 facts due for recheck, 5 a run (kb-verify … --yes)", and the summary line's "to recheck" counts all 35. Within the budget the wording is unchanged. `kb-verify` itself, and what it runs, are unchanged.

**A pending packet hides what it covers** (#204). The nudge named both the packet and the work inside it, so the same decision showed twice; `kb-report` already left the second out. A packet covers only what its skill does: an audit packet does not hide the notes, nor a distill packet the sweep. `--quiet` and the plain listing still show a due sweep.

The category of stale facts with no assertion exists because of a measurement: the nudge printed nothing while 49 agent-stamped facts were past their TTL, since the recheck count covers only facts carrying a `Recheck:`, which most do not.

**Surfacing works only if the person sees it.** The hook first put the nudge in `additionalContext`, which reaches the model and is not shown to the person, so the owner never saw one. `kb-due --nudge --summary` also prints the nudge condensed to one line beginning `KB due — `, which the hook shows as its `systemMessage`; the full nudge still goes to the model. One run gives both, so they cannot disagree. An error message, such as a library that is not served, comes first. A subagent gets no nudge, and a `kb-due` that fails gives no partial nudge. Since #253 the hook gets the person's line from a file: `--summary-out FILE` hands the summary to the hook, so the hook no longer matches `KB due — ` in the output.

**Where the schedule comes in.** The opt-in schedule answers the consequence the first cadence decision stated, that nothing happens unless a session starts; see [[unattended-preparation]].

Source: [[adr-0013-steady-state-surfaced-not-scheduled]] · [[adr-0017-unattended-preparation-attended-decisions]] · [[script-kb-due]] · [[script-kb-session-start]] · [[engine-changelog-v0.6.0]] (#239 coverage, #253 the Attention policy and the hook, #263 behind is not an item) · [[adr-0016-versioned-library-contract]] (its 2026-11-24 amendment)
Verified: 2026-11-24 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; mk() { d="$t/$1"; mkdir -p "$d"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nkb_contract: "%s"\nlast_swept: 2026-11-20\n---\n# x\n\n- \133f](f.md) — f\n' "$1" "$2" > "$d/INDEX.md"; printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: %s\nscope: general\nverified: 2026-11-20\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## A\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-11-20 · by: agent · method: manual\nRecheck: true\n' "$1" > "$d/f.md"; }; mk fxb 2.6; mk fxc 2.9; export HOME="$t" KB_TODAY=2026-11-24; k="$KB_ENGINE_ROOT/scripts"; o=$("$k/kb-due" --nudge "$t/fxb" "$t/fxc" 2>&1); printf '%s\n' "$o" | grep -qF 'fxb:' && r=1; printf '%s\n' "$o" | grep -F 'fxc:' | grep -qF 'newer than this engine' || r=1; "$k/kb-report" "$t/fxb" --out "$t/rb" >/dev/null 2>&1; [ $? -eq 0 ] || r=1; "$k/kb-report" "$t/fxc" --out "$t/rc" >/dev/null 2>&1; [ $? -eq 1 ] || r=1; rm -rf "$t"; exit $r
Recheck: t=$(mktemp -d); r=0; mk() { d="$t/$1"; mkdir -p "$d"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nkb_contract: "2.7"\nlast_swept: 2026-11-20\n---\n# x\n\n- \133f](f.md) — f\n' "$1" > "$d/INDEX.md"; { printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: %s\nscope: general\nverified: 2026-11-20\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## A\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-11-20 · by: agent · method: manual\nRecheck: true\n' "$1"; [ "$2" = both ] && printf '\n## B\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-11-20 · by: agent · method: manual\n'; } > "$d/f.md"; }; mk fxa both; mk fxb one; o=$(HOME="$t" KB_TODAY=2026-11-24 "$KB_ENGINE_ROOT/scripts/kb-due" --nudge "$t/fxa" "$t/fxb" 2>&1); printf '%s\n' "$o" | grep -qF 'fxa: assertion coverage 1 of 2 sourced sections' || r=1; printf '%s\n' "$o" | grep -qF 'fxb:' && r=1; rm -rf "$t"; exit $r

Source: [[engine-changelog-v0.5.0]] · [[script-kb-due]] (the two bullets and the two paragraphs on the recheck count and on a pending packet)
Verified: 2026-11-24 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; d="$t/fxn"; mkdir -p "$d/episodic" "$t/p/x"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxn\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 2\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n\n- \133f](f.md) — f\n' > "$d/INDEX.md"; { printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: fxn\nscope: general\nverified: 2026-01-01\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n'; for i in 1 2 3; do printf '\n## S%s\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-01-01 · by: human · method: manual\nRecheck: true\n' $i; done; } > "$d/f.md"; printf -- '---\nname: n1\ndescription: d\nmemory_type: episodic\n---\n# n\n' > "$d/episodic/n1.md"; nd() { KB_PACKETS="$t/p" "$KB_ENGINE_ROOT/scripts/kb-due" --nudge "$d" 2>&1 | grep -F 'fxn:'; }; pk() { rm -f "$t/p/x/"*; [ -z "$1" ] || printf -- '---\npacket: %s\nstatus: pending\nlibrary: fxn\nlibrary_path: %s\nprepared: 2026-11-20\n---\nb\n' "$1" "$(realpath "$d")" > "$t/p/x/p.md"; }; pk ""; nd | grep -qF '3 facts due for recheck, 2 a run' || r=1; nd | grep -qF 'sweep due' || r=1; nd | grep -qF 'episodic note' || r=1; pk kb-audit; nd | grep -qF 'sweep due' && r=1; nd | grep -qF 'episodic note' || r=1; pk kb-distill; nd | grep -qF 'sweep due' || r=1; nd | grep -qF 'episodic note' && r=1; rm -rf "$t"; exit $r

### Only new unstamped sources, unsourced sections beside them, and archived trees left out

- **Unstamped sources, once a library has been swept, are only those new since the sweep.** The sweep is "the commit that last changed last_swept in INDEX.md, read from git". A library never swept, or not in git, gets the full count, and a sweep not yet committed leaves nothing new. A source is matched by its section heading and `Source:` line, not by its file, so a section that `kb-organize-domain` moved is not new. Plain `kb-due` shows the full count per library. The reason: the whole standing count at every session start was, "in a large install", "hundreds of sources that only an owner can stamp, and the same line every day hid the ones that were new." Git and not a count kept by the sweep, because "a count can't tell 'one stamped, one added' from 'nothing changed', and kb-audit is a model following instructions, so it shouldn't be computing a number that has to be exact."
- **Unsourced sections** (contract 2.5), sections with content and no `Source:` line, are counted beside unstamped sources: "nothing was cited, so there is nothing to recheck." `kb-audit` queues them at severity 4, beside unstamped facts.
- **A stamp-less `Source:` line in an `INDEX.md` is not an unstamped source** (#201). `kb-due` took every file that was not a record by name, so a router counted; it now counts fact files only, by the same rule `check-kb` applies, which a router is not (§6). A `CONVENTIONS.md` inside a library is not counted either.
- **An archived tree drops out.** A tree whose root `INDEX.md` declares `archived: <date or reason>` contributes no line, because "a read-only archive cannot act on a nudge". Plain `kb-due` still lists it, marked archived. A registered library is served whatever it declares, so it is nudged as usual and told to use `kb-library remove`. This is a setting for `kb-due`, not part of the contract. A library registered read-only drops out too; see [[releases-and-contract-versioning]].

Source: [[script-kb-due]] · [[engine-changelog-v0.4.0]] · [[pr-162-unstamped-since-sweep]]
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; export HOME="$t" GIT_CONFIG_GLOBAL="$t/gc" GIT_CONFIG_NOSYSTEM=1 KB_TODAY=2026-12-10; d="$t/fxu"; mkdir -p "$d"; idx() { printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxu\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: %s\n%b---\n# x\n\n- \133f](f.md) — f\n' "$1" "$2" > "$d/INDEX.md"; }; printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: fxu\nscope: general\nverified: 2026-12-01\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## A\n\nfact.\n\nSource: \133\133f]]\n\n## B\n\nfact.\n\nSource: \133\133f]]\n' > "$d/f.md"; k="$KB_ENGINE_ROOT/scripts/kb-due"; gc() { git -C "$d" add -A; git -C "$d" -c user.email=a@b.c -c user.name=n commit -qm x; }; idx never ""; "$k" --nudge "$d" 2>&1 | grep -F 'fxu:' | grep -qF '2 unstamped sources' || r=1; git -C "$d" init -q; gc; idx 2026-12-01 ""; gc; "$k" --nudge "$d" 2>&1 | grep -F 'fxu:' | grep -qF 'unstamped source' && r=1; printf '\n## C\n\nfact.\n\nSource: \133\133f]]\n\n## D\n\nunsourced.\n' >> "$d/f.md"; gc; o=$("$k" --nudge "$d" 2>&1 | grep -F 'fxu:'); printf '%s\n' "$o" | grep -qF '1 new unstamped source since the last sweep' || r=1; printf '%s\n' "$o" | grep -qF '1 unsourced section' || r=1; "$k" "$d" 2>&1 | grep -qF '3 unstamped sources' || r=1; idx 2026-12-01 'archived: 2026-12-02\n'; "$k" --nudge "$d" 2>&1 | grep -qF 'fxu:' && r=1; "$k" "$d" 2>&1 | grep -F 'fxu' | grep -qF 'archived' || r=1; rm -rf "$t"; [ $r -eq 0 ] && grep -qF 'a read-only archive cannot act on' "$KB_ENGINE_ROOT/scripts/kb-due" && grep -qF 'nothing was cited, so there is nothing to recheck.' "$KB_ENGINE_ROOT/scripts/kb-due"

Source: [[engine-changelog-v0.5.0]] (the bullet on an `INDEX.md` `Source:` line)
Verified: 2026-11-20 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; d="$t/fxi"; mkdir -p "$d"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n\n- \133f](f.md) — f\n' fxi > "$d/INDEX.md"; printf 'Source: \133\133f]]\n' >> "$d/INDEX.md"; { printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: %s\nscope: general\nverified: 2026-11-19\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## A\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-11-19 · by: human · method: manual\n' fxi; } > "$d/f.md"; KB_NUDGE= "$KB_ENGINE_ROOT/scripts/kb-due" --nudge "$d" 2>&1 | grep -F 'fxi:' | grep -qF 'unstamped source' && r=1; printf '\nSource: \133\133f]]\n' >> "$d/f.md"; "$KB_ENGINE_ROOT/scripts/kb-due" --nudge "$d" 2>&1 | grep -F 'fxi:' | grep -qF 'unstamped source' || r=1; rm -rf "$t"; exit $r

### When the nudge is shown, and a contract it cannot read

- **The person can choose how often session start shows the nudge** (#174). `kb.nudge` in `~/.config/ai-kb/libraries` (or `$KB_NUDGE` over it) is `always` (default, output unchanged), `weekly:<day>` or `off`. On the days it is not shown, the block and the `KB due —` line are replaced by one line to the model saying so, with the path of the latest `kb-report`. A value that is not one of these warns in the session-start message and acts as `always`. A library that is not served, an unreadable registry and an unmigrated machine are reported whatever the setting; `kb-due --nudge` by hand, `kb-schedule` and `kb-report` ignore it.
- **`kb-due --session` owns the schedule, and the hook only prints the result** (#253). It decides from `kb.nudge` (the registry's, or `$KB_NUDGE` over it: `always`, `weekly:<day>` or `off`) and today whether to show the nudge, before computing anything; its stdout is what the hook adds to the model's context, the setting's note or warning and the nudge under a heading. `--summary-out FILE` writes what the person is shown: the summary line, after the warning when the setting is one it does not understand, and empty when there is nothing to show. The hook therefore matches no `KB due — ` text and works out no reports folder: `kbengine.reports` owns where the reports live, the latest one and whether it is current.
- **If `kb-due` fails during the session hook, the hook says so** (#253): one line, with its exit code, to the model and the person, "kb-due failed (exit N), so the knowledge-base nudge is unavailable this session." It showed no nudge before. Under `off` or a held-back `weekly:<day>` only that setting's note is shown. A malformed `KB_TODAY` is the case that differs: `kb-due` refuses it, so the hook now shows that line, where it showed no nudge with `always` and read the word as a date with `weekly:<day>`.
- **`kb-due --nudge` goes on past a library whose `kb_contract:` is malformed** (#203). It stopped with a traceback; it now says the contract cannot be read and goes on to the next tree.

Source: [[engine-changelog-v0.5.0]] · [[engine-changelog-v0.6.0]] (#253) · [[script-kb-session-start]]
Verified: 2026-11-24 · by: agent · method: doc-review
Recheck: (t=$(mktemp -d); r=0; ss() { HOME="$t" KB_NUDGE="$1" "$KB_ENGINE_ROOT/scripts/kb-session-start" </dev/null 2>&1; }; ss off | grep -qF 'nudge is off on this machine (kb.nudge=off)' || r=1; ss weekly:$(date -d tomorrow +%a | tr A-Z a-z) | grep -qF 'is weekly (kb.nudge=weekly:' || r=1; ss always | grep -qF 'kb.nudge' && r=1; ss sometimes | grep -qF 'is not one of always, weekly:<day>, off' || r=1; rm -rf "$t"; exit $r) && (t=$(mktemp -d); r=0; mkdir -p "$t/fxm" "$t/fxn"; for n in fxm fxn; do printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n%b---\n# x\n' "$n" "$([ $n = fxm ] && printf 'kb_contract: bogus\\n')" > "$t/$n/INDEX.md"; done; o=$("$KB_ENGINE_ROOT/scripts/kb-due" --nudge "$t/fxm" "$t/fxn" 2>&1); [ $? -eq 0 ] || r=1; printf '%s\n' "$o" | grep -qF 'Traceback' && r=1; printf '%s\n' "$o" | grep -F 'fxm' | grep -qiF 'cannot be read' || r=1; printf '%s\n' "$o" | grep -qF 'fxn: assertion coverage 0 of 0 sourced sections; sweep due' || r=1; rm -rf "$t"; exit $r) && (t=$(mktemp -d); HOME="$t" KB_TODAY=notadate "$KB_ENGINE_ROOT/scripts/kb-session-start" </dev/null 2>&1 | grep -qF 'kb-due failed (exit 2), so the knowledge-base nudge is unavailable this session.'; r=$?; rm -rf "$t"; exit $r)

## Testing the fact-checkers

Neither fact-checker has a test story by default, yet each *decides truth*:

- **Verifier fixture test:** against a local test system seeded with a deliberately stale/wrong
  fact, the Verifier must report the failure and leave the fact untouched. As built, the fixture test
  asserts that a stale, wrong fact is reported and its file stays byte-for-byte unchanged, with no
  false-fresh stamp. Status: built, passing, with its traps proven by breaking the code.
- **Watcher replay test:** against a saved snapshot containing a known change, the Watcher must
  emit exactly one queue entry with the correct schema'd drift signal. Status: built, passing, with
  its traps proven by breaking the code. The sources read do not state what the built test asserts
  beyond that it is a regression test.
- **Every assertion is authored with its negative control run, or it is not an assertion.** An
  assertion that cannot fail is worse than none: it manufactures freshness on a schedule. The
  decision recording this found it on contact — drafting the first assertions produced one that could
  not fail, because the shell it compared never read the file in question.

The plan's Verifier criterion read "must produce a `contradictions.md` flag (not a false-fresh stamp)".
The decision recording the Verifier as built replaced the flag with "reported, fact untouched"; the
false-fresh-stamp half stands.

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§5A, §6 Phase 4, §9.18) · [[knowledge-agent-architecture-combination-plan]] (§5A, superseded) · [[adr-0009-recheck-assertions]] · [[adr-0012-phase-4-safety-scoped-to-one-maintainer]]
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: grep -qF 'verifier fixture: stale wrong fact' "$KB_ENGINE_ROOT/tests/run-checks" && grep -qF 'kb-watch: exactly one record written' "$KB_ENGINE_ROOT/tests/run-checks" && grep -qF 'have regression tests with proven traps' "$KB_ENGINE_ROOT/documents/decisions/0012-phase-4-safety-scoped-to-one-maintainer.md" && grep -qF 'authored with its negative control run, or it is not an assertion.' "$KB_ENGINE_ROOT/documents/decisions/0009-recheck-assertions.md"

## Steady-state defaults are judged by what they say when nothing is wrong

The session-start surfacing described under "Cadence is surfaced at session start, and may be prepared on a schedule" (above) was reviewed before it landed, and the review found three defects whose common cause is that each was invisible in a test and obvious in daily use.

- **A nudge that is wrong when idle gets ignored.** The first draft counted every episodic note as awaiting distillation. All four real notes had already been distilled, so it would have asked about them at every session start, forever, "which is how a nudge becomes noise nobody reads". A note now counts as distilled when it carries a heading beginning `## Distill`, and the nudge is silent on the real libraries, which is true.
- **A session-start hook's cost is paid by every session.** The draft took the hook from 0.06s to 3s, because the file walk descended into `.git` and the evidence archives before filtering them out, and each directory visit is slow on a Windows drive under WSL. Pruning those directories during the walk brought it to 0.34s. The figures are this build's measurement on that machine, not a bound; the lesson is that the cost is invisible in a test and felt in every session.
- **Detection output is still a file under the contract.** Neither queue writer had routed the queue it created, so the first real finding in a library would have blocked every commit there (the consequence is stated above under the Watcher). The general form: a detection tool that breaks the thing it watches is worse than none.

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§9.19) · [[adr-0013-steady-state-surfaced-not-scheduled]] · [[script-kb-due]] · ai-kb@23fcc18 · ai-kb@4ad3422
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; export HOME="$t" KB_TODAY=2026-12-30; d="$t/fxs"; mkdir -p "$d/episodic"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxs\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: 2026-12-25\n---\n# x\n' > "$d/INDEX.md"; for n in n1 n2 n3; do printf -- '---\nname: %s\ndescription: d\nmemory_type: episodic\n---\n# n\n' $n > "$d/episodic/$n.md"; done; printf '\n## Distilled\n\nok\n' >> "$d/episodic/n2.md"; printf '\n## Distillation record\n\nok\n' >> "$d/episodic/n3.md"; "$KB_ENGINE_ROOT/scripts/kb-due" --nudge "$d" 2>&1 | grep -F 'fxs:' | grep -qF '1 episodic note awaiting distillation' || r=1; printf '\n## Distilled\n\nok\n' >> "$d/episodic/n1.md"; "$KB_ENGINE_ROOT/scripts/kb-due" --nudge "$d" 2>&1 | grep -qF 'fxs:' && r=1; rm -rf "$t"; [ $r -eq 0 ] && grep -qF 'The draft took the session-start hook from 0.06s to' "$KB_ENGINE_ROOT/documents/knowledge-agent-architecture-combination-plan.md" && grep -qF 'forever, which is how a nudge becomes noise nobody reads.' "$KB_ENGINE_ROOT/documents/decisions/0013-steady-state-surfaced-not-scheduled.md"

## Orchestrator cost bounds

Status: no orchestrator is built. The plan called for a thin orchestrator that routes with capped
fan-out over per-domain workers. It assumed one worker per domain; the system built has one
retrieval agent, `kb-retrieve`, serving every library. Its libraries are the ones its context lists,
those registered on the machine, and each library's `INDEX.md` is its only router, so the routing an orchestrator
would do is already the first step of `kb-retrieve`'s contract: "Start at a router, never at a
guess," and "One library unless the question genuinely spans two."

The evidence, from a sample on 2026-09-28: two questions from each of the six libraries then
installed, drawn by a seeded random draw from their golden sets and including one cross-root
case, put to three `kb-retrieve` agents with four questions each.

- Right library: 12 of 12.
- Expected file: 11 of 12. On the cross-root question the agent answered correctly from both
  libraries but cited a library's router rather than the file that carries the cross-library link.
- Content read from a library the question did not need: none. Beyond the routers, each agent
  opened only the one library the answer came from, or two on the cross-root question.
- The only overhead was reading the routers: two of the three agents read all six `INDEX.md` files up
  front; the third read only the three it needed.

Limits stated by the decision: the evidence is a sample of 12 questions, not all of them (about 90);
each agent answered four questions, so its router reads were shared, and a question asked alone can pay
for all six routers. That stays cheap at six libraries and is the first thing to watch as the number
grows.

A second sample on 2026-10-12 was graded from each agent's tool calls by `grade-routing`, not from
what the agent reported: twelve questions, two per library, one fresh agent each. "Expected file
Read: 12/12. Contamination: 0/12. Unneeded content reads: 1 case". In that case the agent searched
every library before reading a router, and its search returned comment lines from five other
libraries' CI files, though it never opened a fact file there. The owner ruled that it counts as a
failure, "which is what the routing check exists to catch", so the run scored 11/12.

The no-orchestrator decision records libraries as "found by globbing `kb/*/INDEX.md`". The registry
decision removed that glob: once libraries can live anywhere, "it would find only some of them, and a
partial list that looks complete is worse than none."

The cost bound the orchestrator was specified to provide, kept from the plan:

- **Route, never broadcast.** Fan-out multiplies token cost **3–15×**; a 4-worker broadcast can
  cost **~20×** a direct lookup. Single-domain queries **pass through** to one worker; the
  orchestrator fans out **only** for confirmed cross-domain questions, **capped at 2 workers** per
  interactive query. These are the plan's figures; the sample above measured routing accuracy and
  which libraries were opened, not token cost.
- As built, the plan's cost bound is met by the retrieval contract itself, per the decision: the
  sample showed the pass-through and the two-worker cap the plan asks of an orchestrator, observed
  in the sample.
- **CI cold-start.** Clone the general repo `--depth 1` at the pinned tag with a **cache key**;
  `--sparse` to only the domains a project queries. This is the plan's text for the earlier topology
  of one general repo; content has since moved into per-domain library repositories, and no source
  read records a cold-start mechanism built.

Reopen the no-orchestrator decision when any of these holds:

- Routing accuracy falls below 95% on a golden-set sample, or a full run.
- The library count outgrows single-agent routing: reading every router stops being cheap well
  before the plan's ~15-topic sub-index threshold applies to the library set itself, and at that
  point the plan's parallel index reads and a routing layer start to pay.
- A real need for several workers appears: a question that needs specialised workers with different
  tools, or workers operating on behalf of different people, which one read-only retrieval agent
  cannot serve.

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§5A, §6 Phase 4) · [[knowledge-agent-architecture-combination-plan]] (§5A, superseded in part) · [[adr-0011-no-orchestrator-until-routing-fails]] (as amended 2026-10-12) · [[adr-0007-engine-content-separation]] · [[adr-0014-library-registry]] · [[agent-kb-retrieve]] · [[eval-2026-10-12-routing-run]]
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: grep -qF 'One library unless the question genuinely spans two.' "$KB_ENGINE_ROOT/plugins/knowledge-tools/agents/kb-retrieve.md" && grep -qF 'a partial list that looks complete is worse than none.' "$KB_ENGINE_ROOT/documents/decisions/0014-library-registry.md" && grep -qF 'broadcast can cost ~20× a direct lookup.' "$KB_ENGINE_ROOT/documents/knowledge-agent-architecture-combination-plan.md" && grep -qF -- '- **Right library: 12 of 12.** Every answer quoted its source from the library that holds it.' "$KB_ENGINE_ROOT/documents/decisions/0011-no-orchestrator-until-routing-fails.md" && grep -qF 'Expected file Read: 12/12. Contamination: 0/12. Unneeded content reads: 1 case (Q11), below.' "$KB_ENGINE_ROOT/documents/eval-2026-10-12-routing-run/README.md"

### The reopen trigger was met, and triage is proposed

ADR-0018 records that the first two reopen conditions above were met, "Both have happened": routing fell below 95%, and more libraries made it worse. It built a triage desk with one specialist per library and is **Proposed**: "on acceptance" it supersedes "no orchestrator is built", and the reopen trigger "stays until the review trigger below is met." What was built, what was measured and the review trigger are in [[retrieval-agent-behavior]].

Source: [[adr-0018-triage-and-specialists]]
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: a="$KB_ENGINE_ROOT/documents/decisions/0018-triage-and-specialists.md"; grep -qxF -- '- **Status:** Proposed' "$a" && grep -qF 'a library count that outgrows single-agent routing. Both have happened:' "$a" && grep -qF 'orchestrator is built". The reopen trigger stays until the review trigger below is met.' "$a"

## Cautions: human ownership and data handling

- **The verifier's logic decides truth — review it like the facts it checks, and test it** (see
  above).
- **PII handling.** Agents touching live data must not log PII to any persistent or
  developer-readable store (KB, transcripts, logs); the Verifier reduces results to the
  **minimum needed** (count/boolean, not raw rows); name a data steward for agent output.
- **A human owns each domain (CODEOWNERS). The librarian agents assist the owner; they do not
  replace them.** As built, `CODEOWNERS` is advisory (see "Mutation governance"): it names who a
  finding belongs to and does not yet enforce owner review.

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§5A) · [[adr-0002-governance-without-enforcement]] · [[script-kb-owner]]
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: grep -qF '(count/boolean, not raw rows); name a data steward for agent output.' "$KB_ENGINE_ROOT/documents/knowledge-agent-architecture-combination-plan.md" && grep -qF 'The librarian agents assist the owner; they do not replace them.' "$KB_ENGINE_ROOT/documents/knowledge-agent-architecture-combination-plan.md" && grep -qF 'DORMANT AS ENFORCEMENT: CODEOWNERS is advisory until branch protection makes' "$KB_ENGINE_ROOT/scripts/kb-owner"
