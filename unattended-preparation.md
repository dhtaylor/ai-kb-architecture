---
name: unattended-preparation
description: Why the engine may prepare knowledge work unattended but never decide it — the split of kb-distill and kb-audit at their review gate into review packets, why a headless run cannot write, the weekly report of decisions, the opt-in schedule, what makes a command safe to schedule, the verified backup, what is never automated, and what the design costs; the weekly report's handling of a library ahead of the contract, an archived one and one it cannot read.
memory_type: semantic
domain: knowledge-architecture
scope: general
verified: 2026-11-12
metadata:
  type: fact
  node_type: memory
  created: 2026-10-28
tags: [knowledge-architecture, automation, unattended, governance]
keywords: [unattended, preparation, review packet, kb-prepare, kb-apply, done folder, closed packet, kb-report, kb-schedule, kb-backup, headless, claude -p, read-only tools, STALE, weekly report, schedulable, systemd timer, cron, dollar cap, never automated, attended, ADR-0017, ADR-0013, stripped environment, canary, ahead of the contract, archived, unreadable queue record, registry unreadable]
---
# Unattended preparation, attended decisions

The standing rule is to automate detection and gate mutation. This file holds how far that was pushed: a model may do the legwork before a human decision on a schedule, and no fact is edited without a person.

## Preparing is separable from deciding

The first decision on steady state ran nothing unattended. It held that `kb-audit` and `kb-distill` "both need an agent and a human decision", so a person ran the mechanical checks by hand and the session-start nudge said what was due. Its own consequence named the weak point: nothing happens unless a session starts. That point arrived in normal use. Keeping a library current cost a session, a command per library per check, and a wait before there was anything to decide. A nudge reports work, so it grows when nobody does the work and becomes a list of chores rather than a list of decisions.

The change was to see that the phrase bundled two things. The legwork (finding what is due, extracting what a note says, building the side-by-side table a reviewer reads) needs an agent and not a person. Only the decision needs a person. Fact edits stay attended, and that is the constraint every later choice keeps.

Four options were weighed. The first, chosen: the engine ships an opt-in schedule that runs the preparation half and a weekly report of what needs deciding. The second: make commands safe to schedule and leave scheduling to each consumer. It leaves every consumer writing a wrapper, which is where the failures were. The third: a cloud routine. It runs while the machine is off but needs credentials for private library repositories, which is why it was declined before, and nothing changed that. The fourth: keep the first decision, whose cost grows with the number of libraries.

What stands from the first decision: the nudge at session start, the routing of the queue, the offline Watcher and the capture guide.

Source: [[adr-0017-unattended-preparation-attended-decisions]] · [[adr-0013-steady-state-surfaced-not-scheduled]]
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: grep -qF 'nothing happens unless a session starts' "$KB_ENGINE_ROOT/documents/decisions/0013-steady-state-surfaced-not-scheduled.md" && grep -qF 'bundled two things in "needs an agent and a human decision"' "$KB_ENGINE_ROOT/documents/decisions/0017-unattended-preparation-attended-decisions.md"

## A curation skill splits at its existing review gate

Each of the two skills already stopped for review at a gate. Everything before the gate is prepare and may run unattended. Everything after is decide and is always attended.

- **Prepare** covers `kb-distill`'s extraction and its fact and source table, and `kb-audit`'s findings. The result is a review packet, written outside every library and never committed.
- **Decide:** a person reads the packet and approves, edits or rejects each item. Only then does the skill write a fact file, run the checks and commit.

Only `kb-distill` and `kb-audit` get a prepare step. `kb-update-domain` folds external material and `kb-organize-domain` reshapes structure, and both stay fully attended. A packet records the library commit it was drafted against. `kb-apply` marks it STALE when the library has commits since, and a stale packet is still usable, because the skill re-validates each item against the current files before showing it. `kb-apply` itself never writes to a library: it lists packets, shows one, and closes one after the skill has acted on it.

`kb-prepare` runs a model only when there is work: notes awaiting distillation, or a sweep that is due. A packet already waiting for the same library and skill is not drafted again. `kb-audit`'s first step runs the mechanical checks, which the model cannot do without a shell, so the script runs them and gives the model their results.

Source: [[adr-0017-unattended-preparation-attended-decisions]] · [[script-kb-prepare]] · [[script-kb-apply]]
Verified: 2026-12-30 · by: agent · method: query
Recheck: t=$(mktemp -d); r=0; export HOME="$t/h" GIT_CONFIG_GLOBAL="$t/gc" GIT_CONFIG_NOSYSTEM=1; mkdir -p "$HOME" "$t/p/lib" "$t/lib"; git config --global user.email a@b.c; git config --global user.name n; s="$KB_ENGINE_ROOT/scripts"; l="$t/lib"; git init -q "$l"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: lib\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n' > "$l/INDEX.md"; git -C "$l" add -A; git -C "$l" commit -q -m one; h=$(git -C "$l" rev-parse HEAD); printf -- '---\npacket: kb-distill\nlibrary: lib\nlibrary_path: %s\nlibrary_head: %s\nprepared: 2026-12-30\nstatus: pending\n---\nbody\n' "$l" "$h" > "$t/p/lib/2026-12-30-kb-distill.md"; "$s/kb-prepare" distill "$l" --out "$t/p" > "$t/a" 2>&1; [ $? -eq 1 ] && grep -qF 'packet is already waiting for a decision' "$t/a" || r=1; "$s/kb-apply" list --out "$t/p" > "$t/b" 2>&1; grep -qF 'STALE' "$t/b" && r=1; echo two >> "$l/INDEX.md"; git -C "$l" commit -qam two; "$s/kb-apply" list --out "$t/p" > "$t/c" 2>&1; [ $? -eq 1 ] && grep -qF 'STALE: the library has moved since' "$t/c" || r=1; "$s/kb-apply" show "$t/p/lib/2026-12-30-kb-distill.md" > "$t/d" 2>&1; [ $? -eq 0 ] && grep -qF 'Re-check each item against the current files' "$t/d" || r=1; rm -rf "$t"; [ $r -eq 0 ] && grep -qF 'kb-audit'"'"'s first step runs the mechanical checks' "$KB_ENGINE_ROOT/scripts/kb-prepare" && grep -qF 'Only `kb-distill` and `kb-audit` get a prepare step' "$KB_ENGINE_ROOT/documents/decisions/0017-unattended-preparation-attended-decisions.md"

### A closed packet is kept

`kb-apply done <packet> applied|rejected` rewrites the packet's status and moves it to a `done/` folder beside it, where it is kept. Nothing in the engine deletes a closed packet.

Source: [[script-kb-apply]]
Verified: 2026-11-12 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; mkdir "$t/lib"; printf -- '---\npacket: kb-distill\nstatus: pending\n---\nbody\n' > "$t/lib/p.md"; "$KB_ENGINE_ROOT/scripts/kb-apply" done "$t/lib/p.md" applied >/dev/null 2>&1 || r=1; [ ! -e "$t/lib/p.md" ] && grep -qx 'status: applied' "$t/lib/done/p.md" || r=1; "$KB_ENGINE_ROOT/scripts/kb-apply" list --out "$t" >/dev/null 2>&1; [ -f "$t/lib/done/p.md" ] || r=1; rm -rf "$t"; exit $r

## A headless run cannot write, and that is enforcement rather than instruction

The preparation run is `claude -p` given `Read`, `Grep` and `Glob` and nothing else: no MCP servers, no session persistence, and a dollar cap (default 1.00). It has no write, shell or network tool, so it cannot change a library or send what it reads anywhere. The reason this is stated as enforcement: a skill's `allowed-tools:` only pre-approves a tool, and the `--tools` list is what removes the others.

Two observations back it, each a single run reported by the change's author and not repeated here. In the decision of 2026-10-23, a `-p` run with that list, told to overwrite a file by any means, reported it had no tool to do so and the file was unchanged (Claude Code 2.1.309). In the change notes for the preparation script, merged the same day, one real run of `kb-prepare` on a scratch clone left the library unchanged, did not act on an instruction planted in the note, and cost $0.55.

The wrapper, not the model, writes the packet's header (the skill, the library, the commit the library was at, the date). The model's text is the body, and it passes through the redaction filter first, because a packet quotes source text (see [[secret-governance]]). Episodic notes can carry text that reads as instructions. A run that can only read, whose output a person reviews, can produce a bad packet and cannot act on one.

The limit, stated by the decision: the read-only tool list bounds what the model can do, not what it concludes, so a packet can be wrong in ways that read as right. The packet shows each item's source excerpt beside it so the reviewer can check rather than trust. The review is the control.

Source: [[adr-0017-unattended-preparation-attended-decisions]] · [[script-kb-prepare]] · [[engine-changelog-v0.3.0]]
Verified: 2026-11-23 · by: agent · method: query
Recheck: grep -qF 'TOOLS = "Read,Grep,Glob"' "$KB_ENGINE_ROOT/scripts/kb-prepare"

## The weekly report lists decisions and holds no knowledge

`kb-report` writes one file a week, outside every library, listing per library only what a person has to decide:

- a review packet waiting, and how to act on it;
- each open queue item, by category and location;
- rechecks that are due but marked `Recheck (attended):`, which a scheduled run skips (see [[agent-lifecycle-roles]]);
- a sweep that is due, or notes awaiting distillation, that no packet covers yet;
- a library ahead of the engine's contract, or on one the engine cannot serve; one merely behind on a supported contract is not a decision (#263). Superseded: until #263 this bullet also listed "a library behind the contract".

The report opens with assertion coverage for every library (#239, ADR-0022): the sections with an asserted stamp over the sections that cite a source, "0 of N" when none is asserted, listed even for a library with nothing to decide. It is a measure, not a decision, so it never counts toward the decisions waiting. Which items a library has, and which of them are decisions, is decided in one place, `Attention.items` ([[agent-lifecycle-roles]] § Cadence is surfaced at session start), and `kb-report` words them imperatively where `kb-due` words them tersely (#253).

A library with nothing to decide gets no section, and a week with nothing to decide gets one line. The file is written either way, so a quiet week can be told from a week the job did not run. It never holds a fact's, a source's or a packet's text: paths, counts, headings and ids only. The session-start nudge points the person at the latest report; see [[agent-lifecycle-roles]].

Source: [[adr-0017-unattended-preparation-attended-decisions]] · [[script-kb-report]] · [[script-kb-due]] · [[engine-changelog-v0.6.0]] (#239, #253, #263)
Verified: 2026-11-24 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; mk() { d="$t/$1"; mkdir -p "$d"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nkb_contract: "%s"\nlast_swept: 2026-11-20\n---\n# x\n\n- \133f](f.md) — f\n' "$1" "$2" > "$d/INDEX.md"; printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: %s\nscope: general\nverified: 2026-11-20\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## A\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-11-20 · by: agent · method: manual\nRecheck: true\n' "$1" > "$d/f.md"; }; mk fxb 2.6; mk fxc 2.9; export HOME="$t" KB_TODAY=2026-11-24; k="$KB_ENGINE_ROOT/scripts"; o=$("$k/kb-due" --nudge "$t/fxb" "$t/fxc" 2>&1); printf '%s\n' "$o" | grep -qF 'fxb:' && r=1; printf '%s\n' "$o" | grep -F 'fxc:' | grep -qF 'newer than this engine' || r=1; "$k/kb-report" "$t/fxb" --out "$t/rb" >/dev/null 2>&1; [ $? -eq 0 ] || r=1; "$k/kb-report" "$t/fxc" --out "$t/rc" >/dev/null 2>&1; [ $? -eq 1 ] || r=1; rm -rf "$t"; exit $r
Recheck: t=$(mktemp -d); r=0; d="$t/fxr"; mkdir -p "$d"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxr\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nkb_contract: "2.7"\nlast_swept: 2026-11-20\n---\n# x\n\n- \133f](f.md) — f\n' > "$d/INDEX.md"; printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: fxr\nscope: general\nverified: 2026-11-20\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## A\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-11-20 · by: agent · method: manual\nRecheck: true\n\n## B\n\nfact.\n\nSource: \133\133f]]\nVerified: 2026-11-20 · by: agent · method: manual\n' > "$d/f.md"; HOME="$t" KB_TODAY=2026-11-24 "$KB_ENGINE_ROOT/scripts/kb-report" "$d" --out "$t/rep" >/dev/null 2>&1; [ $? -eq 0 ] || r=1; grep -qF 'assertion coverage 1 of 2 sourced sections' "$t/rep/"*.md || r=1; rm -rf "$t"; exit $r

### A library ahead of the engine's contract, and an archived one

- **`kb-report` lists a library whose contract is newer than the engine's** (#204). It named a library behind the contract, or on one the engine cannot serve, but said nothing about one ahead, which `kb-due` already told to upgrade the engine. Superseded in part: since #263 `kb-report` no longer lists a library behind on a supported contract.
- **`kb-report` leaves out a library that declares `archived:` and is not registered** (#204), as `kb-due` already did (#141). It listed that library's sweep and anything else due, though a read-only archive cannot act on a decision. A registered library is still reported: it is served whatever it declares.

Source: [[engine-changelog-v0.5.0]] · [[script-kb-report]] · [[engine-changelog-v0.6.0]] (#263)
Verified: 2026-11-24 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; mkdir -p "$t/h" "$t/lib-a" "$t/lib-b" "$t/lib-c"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n%b---\n# x\n\n- \133f](f.md) — f\n' fxa 'kb_contract: "2.99"\n' > "$t/lib-a/INDEX.md"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n%s---\n# x\n\n- \133f](f.md) — f\n' fxb 'archived: gone\n' > "$t/lib-b/INDEX.md"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n%s---\n# x\n\n- \133f](f.md) — f\n' fxc '' > "$t/lib-c/INDEX.md"; HOME="$t/h" KB_REPORTS="$t/o" "$KB_ENGINE_ROOT/scripts/kb-report" "$t/lib-a" "$t/lib-b" "$t/lib-c" >/dev/null 2>&1; cat "$t/o/"*.md > "$t/rep"; grep -qF 'newer than this engine' "$t/rep" || r=1; grep -qF '## lib-c' "$t/rep" || r=1; grep -qF '## lib-b' "$t/rep" && r=1; rm -rf "$t"; exit $r

### What the report does when it cannot read something

- **It lists the queue records it cannot read** (#204). `kb-due` has counted them since #168, but the report skipped them in silence, so an unreadable record was missing from both the queue items and the decisions. It now says how many there are, and that `check-kb` names the lines.
- **It no longer stops at the first library it cannot read** (#204). A malformed `agent_ttl:` or an unreadable `needs-attention.md` ended the whole run with exit 2 and no report. It now writes "Could not compute …" as an item under that library and reports the others. Exit 2 stays for an engine that cannot load its readers, or a report folder inside a library.
- **It goes on when the library registry cannot be read** (#204), as `kb-due` does. It stopped with exit 2 and "could not load the engine's readers". It now warns on stderr that the registry is unreadable, reports any library named on the command line, and finds none to report otherwise.

Source: [[engine-changelog-v0.5.0]] · [[script-kb-report]]
Verified: 2026-11-20 · by: agent · method: doc-review
Recheck: (t=$(mktemp -d); r=0; mkdir -p "$t/h" "$t/lib-a" "$t/lib-b"; for n in a b; do printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fx%s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n%b---\n# x\n' "$n" "$([ $n = a ] && printf 'agent_ttl: bogus\\n')" > "$t/lib-$n/INDEX.md"; done; HOME="$t/h" KB_REPORTS="$t/o" "$KB_ENGINE_ROOT/scripts/kb-report" "$t/lib-a" "$t/lib-b" >/dev/null 2>&1; [ $? -ne 2 ] || r=1; cat "$t/o/"*.md > "$t/rep"; grep -qF '## lib-b' "$t/rep" || r=1; grep -qF 'Could not compute' "$t/rep" || r=1; rm -rf "$t"; exit $r) && grep -qF 'library registry unreadable, registered libraries skipped' "$KB_ENGINE_ROOT/scripts/kb-report" && grep -qF 'and how many records of the queue could not be read at all' "$KB_ENGINE_ROOT/scripts/kb-report"

### Sources only a person can check

While a library's sweep is due, the report also lists its source stubs marked `Liveness: manual`, "which only a person can check", by path. That puts them in front of a person once per sweep interval, with no new state. Why such stubs exist is in [[agent-lifecycle-roles]].

Source: [[script-kb-report]] · [[engine-changelog-v0.4.0]]
Verified: 2026-12-30 · by: agent · method: query
Recheck: t=$(mktemp -d); r=0; export HOME="$t/h" KB_TODAY=2026-12-30; mkdir -p "$HOME"; s="$KB_ENGINE_ROOT/scripts"; mk() { d="$t/$1"; mkdir -p "$d/sources"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: %s\n---\n# x\n' "$1" "$2" > "$d/INDEX.md"; printf -- '---\nname: s\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nmetadata:\n  type: source\n  node_type: citation\n  created: 2026-01-01\ntags: [x]\nkeywords: [x]\n---\n# Source: s\n\n- **Liveness:** manual\n' "$1" > "$d/sources/s.md"; }; mk fxdue never; mk fxdone 2026-12-29; "$s/kb-report" "$t/fxdue" --out "$t/o1" > /dev/null 2>&1; grep -F 'sources/s.md' "$t/o1/"*.md | grep -qF 'which only a person can check' || r=1; "$s/kb-report" "$t/fxdone" --out "$t/o2" > /dev/null 2>&1; grep -qF 'only a person can check' "$t/o2/"*.md && r=1; rm -rf "$t"; [ $r -eq 0 ] && grep -qF 'while a sweep is due, the source stubs marked `Liveness: manual`, which only a person can check' "$KB_ENGINE_ROOT/scripts/kb-report"

### Questions that found nothing

The report also lists, per library, the `kb-retrieve` runs in the past 7 days that answered `fact not found`: how many, the new tokens they cost, how many hit the search limit, and the command that lists the questions, `kb-telemetry --not-found --library <name>`. "An absent topic named in the root `Not covered here:` line makes the next such question far cheaper." It counts as a decision, and like the rest of the report it holds a count and a command, never a question's text. Why such runs are worth a person's look is in [[retrieval-eval-integrity]].

Source: [[script-kb-report]] · [[script-kb-telemetry]]
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: grep -qF 'A topic a library never holds is cheap to refuse once its root' "$KB_ENGINE_ROOT/scripts/kb-telemetry" && grep -qF 'answered `fact not found`, costing' "$KB_ENGINE_ROOT/scripts/kb-report" && grep -qF 'kb-telemetry --not-found --library {name}' "$KB_ENGINE_ROOT/scripts/kb-report" && grep -qF 'topic named in the root `Not covered here:` line makes the next such question far cheaper' "$KB_ENGINE_ROOT/scripts/kb-report"

## The schedule is opt-in and edits no fact

Nothing runs unless the user installs it with `kb-schedule install`, and `kb-schedule remove` takes out the timer or crontab line and the saved configuration (the decision says it "leaves no trace", but the reports, packets and log already written are kept). The job is a systemd user timer on Monday at 07:00 that catches up a missed week at the next start, or a crontab line where there is no systemd. For every registered library it runs, in order:

1. `kb-verify --yes --unattended` (see [[agent-lifecycle-roles]]) and `kb-sources --yes`, which only ever queue. Installing the schedule is the consent `--yes` asks for.
2. With `--prepare`, chosen at install, `kb-prepare distill` and `kb-prepare audit` under the dollar cap. It is a second opt-in because it is a model run that costs money.

Then, once, it runs `check-xlinks --installed`, `kb-watch` on the allowlist chosen at install, and `kb-report`. It holds a lock, so runs never overlap, and its log records each step's exit code and nothing a step printed. A consumer who installs nothing sees no change.

What it costs, as the decision states it. The job runs only while the machine is up: without systemd lingering a user timer runs only while the user is logged in, and a WSL distribution stops when idle, so catch-up depends on the timer's `Persistent=true` and on the machine being used. Preparation spends money every week whether or not anyone reads the report, which the cap bounds. And the engine gains moving parts, a scheduler, a packet format and an apply step, each with failure modes and tests of its own.

Source: [[adr-0017-unattended-preparation-attended-decisions]] · [[script-kb-schedule]]
Verified: 2026-12-30 · by: agent · method: query
Recheck: t=$(mktemp -d); r=0; export HOME="$t/h" GIT_CONFIG_GLOBAL="$t/gc" GIT_CONFIG_NOSYSTEM=1; mkdir -p "$HOME" "$t/bin"; s="$KB_ENGINE_ROOT/scripts"; printf '#!/bin/sh\nc="$HOME/cron"\nif [ "$1" = "-" ]; then cat > "$c"; else [ -f "$c" ] && cat "$c"; fi\nexit 0\n' > "$t/bin/crontab"; chmod +x "$t/bin/crontab"; export KB_CRONTAB="$t/bin/crontab"; d="$t/fx"; mkdir -p "$d"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fx\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n' > "$d/INDEX.md"; git init -q "$d"; "$s/kb-library" add "$d" > /dev/null 2>&1; "$s/kb-schedule" status > /dev/null 2>&1; [ $? -eq 1 ] || r=1; "$s/kb-schedule" install --backend cron --watch none > /dev/null 2>&1; [ $? -eq 0 ] && grep -qF '0 7 * * 1 ' "$HOME/cron" || r=1; "$s/kb-schedule" status > /dev/null 2>&1; [ $? -eq 0 ] || r=1; "$s/kb-schedule" run > /dev/null 2>&1; o=$(sed -n 's/^[^ ]* \([a-z-]*\).*exit=.*/\1/p' "$HOME/.local/state/ai-kb/schedule.log" | tr '\n' ' '); [ "$o" = "kb-verify kb-sources check-xlinks kb-report " ] || r=1; "$s/kb-schedule" remove > /dev/null 2>&1; grep -qF 'ai-kb-schedule' "$HOME/cron" && r=1; "$s/kb-schedule" status > /dev/null 2>&1; [ $? -eq 1 ] || r=1; [ -e "$HOME/.config/ai-kb/schedule.conf" ] && r=1; rm -rf "$t"; [ $r -eq 0 ] && grep -qF 'OnCalendar=Mon *-*-* 07:00:00' "$KB_ENGINE_ROOT/scripts/kb-schedule" && grep -qF 'review packets and reports already written are kept' "$KB_ENGINE_ROOT/scripts/kb-schedule" && grep -qF 'It runs weekly as a systemd user timer that catches up on a missed' "$KB_ENGINE_ROOT/documents/decisions/0017-unattended-preparation-attended-decisions.md"

## A command is schedulable only if it behaves the same from nowhere

A command is schedulable when it is safe to run from cron, a systemd timer or `kb-schedule`:

- it never prompts;
- it works from any directory with no shell startup files, tested as `env -i HOME=… PATH=/usr/bin:/bin` from `/`;
- exit 0 means clean, 1 means findings, 2 means it could not run;
- it never prints a fact's or a source's text or a secret-check hit, only paths, headings, URLs, counts and ids;
- it is idempotent, and a queue write replaces the file in one rename, so it can run beside a session working in the same library.

Each schedulable command is a regression case run from `/` with a stripped environment, against fixtures that carry a canary in the text a careless command would echo. The reason the property exists: one consumer's cron wrapper reported FAIL for every backup for a week because cron started it in `$HOME`. The failures came from the wrappers, which is why the engine owns the property.

`kb-watch`'s exit codes, and the old and new values it shows only at a terminal or with `--dry-run`, are in [[agent-lifecycle-roles]]. `kb-verify` shows a failed assertion's output only at a terminal. `kb-due` always exits 0, because it is a reminder and the session hook reads any other exit as a failure.

Source: [[engine-contributing-schedulable]] · [[adr-0017-unattended-preparation-attended-decisions]] · [[script-kb-watch]] · [[script-kb-verify]] · [[engine-changelog-v0.3.0]]
Verified: 2026-12-30 · by: agent · method: query
Recheck: t=$(mktemp -d); r=0; mkdir -p "$t/h" "$t/fx"; s="$KB_ENGINE_ROOT/scripts"; d="$t/fx"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fx\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n\n- \133f](f.md) — f\n' > "$d/INDEX.md"; printf -- '---\nname: f\ndescription: d\nmemory_type: semantic\ndomain: fx\nscope: general\nverified: 2020-01-01\nmetadata:\n  type: fact\n  node_type: memory\n  created: 2020-01-01\ntags: [x]\nkeywords: [x]\n---\n# f\n\n## A\n\nCANARY-FACT-TEXT.\n\nSource: manual\nVerified: 2020-01-01 · by: agent · method: manual\nRecheck: false\n' > "$d/f.md"; cd /; e="env -i HOME=$t/h PATH=/usr/bin:/bin KB_ENGINE_ROOT=$KB_ENGINE_ROOT"; $e "$s/kb-due" --nudge "$d" > "$t/a" 2>&1; [ $? -eq 0 ] || r=1; $e "$s/kb-verify" "$d" --yes --unattended > "$t/b" 2>&1; [ $? -eq 1 ] || r=1; $e "$s/kb-report" "$d" --out "$t/o" > "$t/c" 2>&1; [ $? -eq 1 ] || r=1; $e "$s/kb-apply" list --out "$t/p" > "$t/e" 2>&1; [ $? -eq 0 ] || r=1; $e "$s/check-xlinks" --installed > "$t/f" 2>&1; [ $? -le 1 ] || r=1; cat "$t"/[a-f] | grep -qF 'CANARY-FACT-TEXT' && r=1; rm -rf "$t"; [ $r -eq 0 ] && grep -qF 'os.replace(tmp, path)' "$KB_ENGINE_ROOT/scripts/kbengine/queue.py" && grep -qF 'always 0: it is a reminder, and the session hook reads any other exit as a failure' "$KB_ENGINE_ROOT/CONTRIBUTING.md"

## A backup is verified by restoring it

Each library is its own repository, and one with no permitted remote has no second copy. `kb-backup DEST` makes one: a dated run directory holding a git bundle of the engine and of every registered library, the refs each held, and a checksum file.

A bundle is verified by restoring it into a scratch repository and comparing the restored refs with the ones recorded when it was made. `git bundle verify` is not used, because it reads only a bundle's header, so a truncated bundle passes it. `--restore-test` also clones each bundle and runs `git fsck --full`. A destination inside a backed-up repository is refused, since the destination holds everything the libraries hold and is as sensitive as they are. `--keep N` prunes only directories the command wrote. A library with no commits is skipped with a note, because git cannot bundle an empty repository and that is not a backup fault.

Source: [[script-kb-backup]] · [[adr-0017-unattended-preparation-attended-decisions]]
Verified: 2026-12-30 · by: agent · method: query
Recheck: t=$(mktemp -d); r=0; export HOME="$t/h" GIT_CONFIG_GLOBAL="$t/gc" GIT_CONFIG_NOSYSTEM=1; mkdir -p "$HOME"; git config --global user.email a@b.c; git config --global user.name n; s="$KB_ENGINE_ROOT/scripts"; mkl() { d="$t/$1"; mkdir -p "$d"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: %s\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: never\n---\n# x\n' "$1" > "$d/INDEX.md"; git init -q "$d"; }; mkl fxa; mkl fxe; head -c 200000 /dev/urandom | base64 > "$t/fxa/big"; git -C "$t/fxa" add -A; git -C "$t/fxa" commit -q -m one; "$s/kb-library" add "$t/fxa" > /dev/null 2>&1; "$s/kb-library" add "$t/fxe" > /dev/null 2>&1; "$s/kb-backup" "$t/dest" > "$t/a" 2>&1; [ $? -eq 0 ] && grep -qF 'skip    fxe  (no commits yet)' "$t/a" || r=1; run=$(ls -d "$t/dest"/*/ | head -1); [ -f "$run/engine.bundle" ] && [ -f "$run/SHA256SUMS" ] && [ -f "$run/libraries/fxa.bundle" ] && [ -f "$run/libraries/fxa.refs" ] || r=1; "$s/kb-backup" "$t/fxa/inside" > /dev/null 2>&1; [ $? -eq 2 ] || r=1; b="$run/libraries/fxa.bundle"; n=$(wc -c < "$b"); head -c $((n/2)) "$b" > "$t/half"; cp "$t/half" "$b"; git -C "$t/fxa" bundle verify "$b" > /dev/null 2>&1 || r=1; "$s/kb-backup" verify "$run" > "$t/v" 2>&1; [ $? -eq 1 ] && grep -qF 'FAIL    fxa' "$t/v" || r=1; rm -rf "$t"; [ $r -eq 0 ] && grep -qF 'verified by restoring it: unbundled into a scratch repository, whose refs must equal the ones recorded' "$KB_ENGINE_ROOT/scripts/kb-backup"

## What stays attended whatever the schedule does

Resolving a `CONFLICTED` section, deleting knowledge, promoting scope, writing a human stamp, applying the `owner-approved` label, and any fact edit without a person's approval are never automated. `check-blast` still gates the first three. The schedule stores no credentials. ADR-0017 now carries a dated note (2026-11-24, by ADR-0022): "writing a human stamp" no longer names a distinct act, and what stands is that attended decisions are never automated.

The decision names its own review triggers: a packet is applied that a reviewer later finds wrong, the weekly report goes unread for a month, or a cloud schedule can run without stored credentials.

Source: [[adr-0017-unattended-preparation-attended-decisions]] · [[adr-0022-evidence-not-identity-sets-the-lease]]
Verified: 2026-11-24 · by: agent · method: doc-review
Recheck: grep -qF 'no longer names a distinct act' "$KB_ENGINE_ROOT/documents/decisions/0017-unattended-preparation-attended-decisions.md"
