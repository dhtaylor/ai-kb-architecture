---
name: guardrail-verification
description: Why a guardrail that is correct on the machine that wrote it can still fail on every other machine or catch nothing at all — defects found only by running or by a fresh reader, a bug that recurs, CI coverage, filename-pattern guards, regression-suite blind spots, a scanner that exits 0 after printing findings, a check skipped by ordering or by an unreadable setting, verification that does not survive a restructure, a contract that contradicts itself, backwards defaults, tests that pass for the wrong reason, a regression suite that inherits the environment of the hook that runs it, the engine's own variables a suite must clear, KB_TODAY, and the difference between a clean sweep and a true fact.
memory_type: semantic
domain: knowledge-architecture
scope: general
verified: 2026-11-12
metadata:
  type: fact
  node_type: memory
  created: 2026-09-22
tags: [knowledge-architecture, guardrails, ci, testing]
keywords: [check-xlinks usage error, library folder, check-exec-bits, check-kb, regression suite, core.fileMode, PyYAML, kb-audit, kb-verify, blind spot, negative control, CI coverage, inspection, fresh reader, recurring defect, subshell counter, exit status, check-secrets, chained check, kb-init, kb-bootstrap, topology, restructure, obsolete, contract, precedence, default, --apply, literal date, test fixture, GIT_DIR, GIT_INDEX_FILE, linked worktree, local-env-vars, core.bare, core.hooksPath, fixture isolation, XDG, KB_TODAY, clock.today, KB_LIBRARY_HOME, SUITE_CLEARED_VARS]
---
# Guardrail verification

A guardrail passing proves only that it found no defect of the kind it looks for. Two defects
reached the remote in one day, both invisible on the machine that wrote them, and both expose a
different way a guardrail can pass while the thing it guards is broken.

## Almost nothing important was found by reading

Building this architecture found its defects by running something and checking the result against what it claimed, almost never by inspection. Code that read correctly exited with the wrong status, a contract that read consistently contradicted itself, and skills that read as complete were underspecified in ways a fresh reader hit at once. The single highest-value technique was handing an artifact to someone who had not written it and asking what was ambiguous.

The same holds for documentation. A one-page contributor guide was tested by giving it, and nothing else, to a fresh agent, which recorded a realistic session correctly and whose feedback closed three real gaps in the page. The guide's own redaction example, a connection URL with the password starred out, was rejected by the engine's secret scan because that shape matches a real credential. A guide is proved by a reader, not by a word count.

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§9.1, §9.19) · [[adr-0013-steady-state-surfaced-not-scheduled]] · ai-kb@32112f2
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: grep -qF 'handing an artifact to someone who had not written it and asking what was ambiguous.' "$KB_FACT_DIR/documents/knowledge-agent-architecture-combination-plan-revised.md" && grep -qF 'A fresh agent given only that page captured a realistic debugging session' "$KB_ENGINE_ROOT/documents/decisions/0013-steady-state-surfaced-not-scheduled.md"

## Environment differences hide a defect from the authoring machine; guard by structure, not by filename

Two new scripts, `kb-bootstrap` and `kb-session-start`, were committed git mode `100644`
(non-executable). They ran without any problem on the authoring machine, because the on-disk
executable bit was set there and `core.fileMode` is false on that WSL mount, so git recorded the
committed mode without complaint. Only cloning into a fresh directory and running the scripts as a
teammate would surfaced the failure, with no prior warning:

    env: '.../engine2/scripts/kb-bootstrap': Permission denied

The guardrail meant to catch this, `check-exec-bits`, did not: its rule matched the paths
`.githooks/*`, `*/hooks/*` and `scripts/check-*`, and the two new scripts matched none of those
patterns, so the check reported clean. It was rewritten to test what a file *is* — whether it
starts with a shebang — rather than what it is named or where it lives, so a future script needs no
naming convention to be covered.

Source: [[2026-09-22-two-guardrail-defects-reached-the-remote-scripts-committed]] · ai-kb@21758c6
Verified: 2026-11-12 · by: agent · method: query
Recheck: t=$(mktemp -d); git init -q "$t/r"; git -C "$t/r" config core.fileMode false; printf "#!/bin/sh\necho hi\n" > "$t/r/s"; chmod +x "$t/r/s"; git -C "$t/r" add -A; git -C "$t/r" -c user.email=t@t -c user.name=t commit -qm add; mode=$(git -C "$t/r" ls-files -s -- s | cut -d" " -f1); rm -rf "$t"; [ "$mode" = "100644" ]

## A defect that recurs needs a check that detects it, not another fix

The non-executable-script defect was found, fixed and written into a decision record, and then occurred twice more: once when new hook files were created during a restructure, once at library creation. The fix that held was not another fix but a check, `check-exec-bits`, run in every hook and in CI. That held for the files it knew how to find. It missed a fourth occurrence, described above, because its rule matched paths rather than what a file is. The commit that fixed the fourth occurrence says cloning into a throwaway directory and running the result as a teammate would is "the only way this class of bug is ever found".

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§9.6) · [[2026-09-22-two-guardrail-defects-reached-the-remote-scripts-committed]] · ai-kb@21758c6
Verified: 2026-11-12 · by: agent · method: query
Recheck: s="$KB_ENGINE_ROOT/scripts" && t=$(mktemp -d) && r=0; export GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_NOSYSTEM=1; git init -q "$t/r"; mkdir "$t/r/tools"; printf '#!/bin/sh\necho hi\n' > "$t/r/tools/anything"; git -C "$t/r" add -A; git -C "$t/r" update-index --chmod=-x tools/anything; "$s/check-exec-bits" "$t/r" >/dev/null 2>&1; [ $? -eq 1 ] || r=1; git -C "$t/r" update-index --chmod=+x tools/anything; "$s/check-exec-bits" "$t/r" >/dev/null 2>&1 || r=1; rm -rf "$t"; exit $r

## A check nobody's CI executes guards nothing, even if it is correct on every developer's machine

`check-kb` imported PyYAML from the day it was written. Nobody noticed, because at the time the
engine's own CI ran only exec-bit, secret and embedded-fact checks — the engine holds no knowledge for
`check-kb` to read, so the engine's CI had never executed it — and every developer machine so far
happened to have the module installed already. The first CI run that actually exercised it, once a
regression suite was added, failed six times with the same error:

    ModuleNotFoundError: No module named 'yaml'

The fix removed the dependency rather than installing it in three workflows: every script in
`scripts/` now parses frontmatter with the standard library only.

The engine's CI has grown since: its workflow now also runs tool-scope and
high-blast-radius steps and the regression suite, as read from the workflow file on 2026-12-30. (It also
ran a stamp-honesty step until `check-stamps` was retired, [[adr-0022-evidence-not-identity-sets-the-lease]].) The
reason `check-kb` was never among them is unchanged, since the engine still holds no knowledge for it to read.

Source: [[2026-09-22-two-guardrail-defects-reached-the-remote-scripts-committed]] · ai-kb@13d81cf · ai-kb@3050ef8
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: ! grep -rqE '^(import|from) yaml' "$KB_ENGINE_ROOT/scripts" && grep -qF 'run: ./scripts/check-tool-scope' "$KB_ENGINE_ROOT/.github/workflows/guardrails.yml" && ! grep -qF 'check-stamps' "$KB_ENGINE_ROOT/.github/workflows/guardrails.yml" && grep -qF 'the engine holds no knowledge, and kb/ is not in' "$KB_ENGINE_ROOT/.github/workflows/guardrails.yml"

## A regression suite inherits the blind spot of the bug it was built to catch, one case at a time

The regression suite was written to catch exactly this class of defect, and was proved by
reintroducing two real past bugs. It caught the `check-exec-bits` pattern regression. It did not
catch a `check-xlinks` regression that excluded episodic notes, because the suite had no case citing
a session note — the same shape of input the original bug lived in. A suite only catches the shapes
of input it has a case for; reintroducing the bug it was named for is not the same as reintroducing
every bug it was meant to cover.

Separately, a case in the same suite expected only an exit status, with no expected substring — and
could never pass, because the harness checks output by grepping for a substring, and grep finds
nothing in empty output. The check failed even when the thing under test was behaving correctly.

Source: [[2026-09-22-two-guardrail-defects-reached-the-remote-scripts-committed]] · ai-kb@3050ef8
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: grep -qF 'episodic/ is a legitimate citation target: a session note is routed and citable.' "$KB_ENGINE_ROOT/tests/run-checks" && grep -qF 'case citing a session note — the same blind spot the original bug lived in' "$KB_FACT_DIR/episodic/2026-09-22-two-guardrail-defects-reached-the-remote-scripts-committed.md"

## A clean kb-audit sweep proves structural soundness, not that a fact's content is still true

`kb-audit` ran over all three trees on the same day and reported the knowledge structurally sound,
which, in structural terms, it was. A fact elsewhere in the same fold still quoted a hook body that
had been rewritten two commits earlier, carrying a `Verified:` stamp only a day old — recent enough
to look current. A sweep checks that stamps exist and are not stale by date; it does not check a
fact's content against the live system that fact describes. The defect was found by reading the hook,
not the knowledge base. The plan's account of why every other check missed it is that both the structural
checks and a careful sweep "were reading the knowledge base rather than the thing it describes". The
`Recheck:` assertion and the Verifier are the mechanism built to check content. Whether one would have
caught that fact sooner is untested: the assertion that catches it today was written after the fact was
already wrong (see [[knowledge-architecture-open-questions]]).

Source: [[2026-09-22-two-guardrail-defects-reached-the-remote-scripts-committed]] · [[knowledge-agent-architecture-combination-plan-revised]] (§9.13)
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: grep -qF 'runs these, so the evidence rule above is satisfied mechanically' "$KB_ENGINE_ROOT/CONVENTIONS.md" && grep -qF 'The defect was found by reading the hook, not the knowledge base.' "$KB_FACT_DIR/episodic/2026-09-22-two-guardrail-defects-reached-the-remote-scripts-committed.md" && grep -qF 'knowledge base rather than the thing it describes.' "$KB_FACT_DIR/documents/knowledge-agent-architecture-combination-plan-revised.md"

## A scanner that prints its findings and exits 0 is worse than none

A secret scanner printed every finding and exited 0. It piped its output into a function, so the counter it incremented lived in a subshell and was discarded. It warned and then waved the commit through, which is worse than no guardrail because it reads as protection. The header of `check-secrets` now carries the reason in a comment: findings are captured through command substitution, "never by piping into a function", because "a pipeline component runs in a subshell, so a counter incremented there is discarded and the script would print findings while exiting 0". Like the other defects the plan lists, it was found by running the scanner and checking its exit status against what it had printed.

Source: [[script-check-secrets]] · [[knowledge-agent-architecture-combination-plan-revised]] (§9.6)
Verified: 2026-12-30 · by: agent · method: query
Recheck: s="$KB_ENGINE_ROOT/scripts"; t=$(mktemp -d); r=0; p=Ab1#; printf 'password = %s%s%s\n' "$p" "$p" "$p" > "$t/f"; "$s/check-secrets" --file "$t/f" >"$t/o" 2>&1; [ $? -eq 1 ] || r=1; grep -q 'SECRET?' "$t/o" || r=1; grep -qF 'never by piping into a' "$s/check-secrets" || r=1; grep -qF 'A pipeline component runs in a subshell, so a counter incremented' "$s/check-secrets" || r=1; rm -rf "$t"; exit $r

## A guardrail can be skipped without anyone being told

The section above is about a scanner that ran and reported falsely. These are two ways a guardrail never ran, each leaving no trace.

- **A check chained after another is skipped when the first fails.** The hook written for project trees chained the secret scan after the structure checks with `&&`, so "any structural failure skipped the secret scan, so a pasted secret surfaced only on the retry". CI exposed it. With no `kb/` beside the engine, the cross-library link check failed first, and the test "project hook blocks a staged secret" had "passed its exit code for the wrong reason locally and failed on the runner". The fix was to run the secret scan first (ai-kb@df30ce8). The test half of this is the pattern in the last section below.
- **A setting must be readable by every consumer that depends on it.** On one machine the engine's location was exported from a shell startup file below the stock guard that returns early for non-interactive shells, so a pre-commit hook fired outside an interactive terminal "found no engine and skipped its checks while exiting 0". The plan's account: the guardrail "was weakest exactly where a human was not watching", and the general lesson is that "the consumer nobody thinks about is the one that fails silently". The shell-startup behaviour itself is recorded in a separate claude-code-runtime library, not published with this one, and is not restated here. The decision's fix gives hooks a second channel, git's global configuration, because git reads it "in every context that can produce a commit", which no shell startup file does. Its test commit from a non-interactive shell in a fresh clone was refused where it had passed silently. Two qualifiers from the decision: a GUI git client or IDE has never been tested against a hook, only reasoned about; and a machine with the setting unset gets hooks that skip rather than fail, a deliberate choice that leaves an unbootstrapped clone unguarded.

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§9.12) · [[adr-0008-machine-bootstrap]] · [[pr-6-secret-entropy-pass]] · ai-kb@df30ce8 · ai-kb@3b287a3
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: k="$KB_ENGINE_ROOT/scripts/kb-init"; grep -qF 'a GUI git client or IDE has still never been tested against a hook, only reasoned' "$KB_ENGINE_ROOT/documents/decisions/0008-machine-bootstrap.md" && s=$(grep -n 'check-secrets.*|| exit 1' "$k" | head -1 | cut -d: -f1) && c=$(grep -n 'check-kb.* knowledge' "$k" | head -1 | cut -d: -f1) && [ -n "$s" ] && [ -n "$c" ] && [ "$s" -lt "$c" ] && grep -qF 'any structural failure would skip it, hiding a pasted secret until the retry.' "$k"

## Verification is scoped to the structure it ran against

Moving the repository topology moved every hook, script, path and interface that the first round of guardrail testing had covered. Re-running those tests found the hook non-executable in two repositories, so every fresh clone was silently unguarded, and two decision records that had quietly become false, one of them claiming no tooling existed when four scripts and a skill did. None of it was visible from the working copy, where everything behaved correctly. Verification is scoped to a topology and "survives a change to that topology no better than a hardcoded path does". The plan's wider form: hardening is contingent on a structure, and survives a change to that structure no better than verification does.

A related discipline: when a restructure makes machinery unnecessary, record it as obsolete rather than deleting it, in the decision that first required it. "six months on, a rule quietly dropped and a rule deliberately retired are indistinguishable, and the first invites someone to reinstate it." The two retirements the plan names, cross-root slug uniqueness and the slug-to-path manifest, are recorded in `ai-kb:CONVENTIONS.md` section 5 and are not restated here.

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§9.9, §9.11)
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: grep -qF 'the rule that once demanded it is obsolete: an explicit prefix is mandatory for every cross-library' "$KB_ENGINE_ROOT/CONVENTIONS.md" && grep -qF 'survives a change to that topology no better than a hardcoded path does' "$KB_FACT_DIR/documents/knowledge-agent-architecture-combination-plan-revised.md"

## A contract can only be tested by following it

The contract's own defects each read as coherent and were self-contradictory in use. Two lessons about them are general; the nine individual defects are not restated, because their resolutions now live in the contract itself (`ai-kb:CONVENTIONS.md` sections 5, 7, 8 and 10).

- **A contract that contradicts itself has no precedence rule.** A contract disagreeing with a skill has an answer: the contract wins. Disagreeing with itself, "the precedence rule has nothing to say", which the plan calls a worse failure than staleness. The cause was an update to some sections for the library model while others were left behind.
- **A known defect is not a fixed one.** One of the defects was flagged at a review gate and then "left unfixed for hours".

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§9.5)
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: grep -qF 'A floor over nothing is `unknown`.** If no section in the file carries a stamp' "$KB_ENGINE_ROOT/CONVENTIONS.md" && grep -qF 'then left unfixed for hours — a known defect is not a fixed one' "$KB_FACT_DIR/documents/knowledge-agent-architecture-combination-plan-revised.md" && grep -qF 'Disagreeing with *itself*, the precedence rule has nothing to say' "$KB_FACT_DIR/documents/knowledge-agent-architecture-combination-plan-revised.md"

## A default is part of the guardrail

`kb-bootstrap`, the highest-blast-radius script (it writes user settings, global git configuration and a shell startup file), reports and changes nothing unless given `--apply`, the same idiom the Verifier uses. It had applied its changes by default, with `--check` as the opt-out. "Nobody had noticed, because it had only ever been run on purpose." The same commit's regression cases for both script gates were each shown to fail when the gate was removed (nine new cases, ai-kb@cabe940).

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§9.18) · [[state-change-gates]] · ai-kb@cabe940
Verified: 2026-12-30 · by: agent · method: query
Recheck: s="$KB_ENGINE_ROOT/scripts/kb-bootstrap"; t=$(mktemp -d); r=0; mkdir "$t/h"; env -u XDG_CONFIG_HOME -u XDG_STATE_HOME -u XDG_DATA_HOME -u KB_LIBRARY_HOME HOME="$t/h" GIT_CONFIG_GLOBAL="$t/h/.gitconfig" GIT_CONFIG_NOSYSTEM=1 "$s" >"$t/o" 2>&1; [ $? -eq 1 ] || r=1; [ -z "$(find "$t/h" -type f)" ] || r=1; grep -qF 'Run kb-bootstrap --apply to apply the changes above.' "$t/o" || r=1; grep -qF 'by default and changes nothing until told.' "$s" || r=1; rm -rf "$t"; exit $r

## A regression suite run from a hook inherits the hook's repository environment

Git sets `GIT_DIR`, `GIT_INDEX_FILE` and their kin for a hook, and does so for every commit made from a linked worktree. The engine's pre-commit hook runs the regression suite when a commit touches the scripts, so a suite started that way inherits those variables. Its fixture commands (`git init`, `git config`, registering a library, bootstrapping a machine) then act on the repository being committed to and not on their throwaway fixtures.

The damage, observed on 2026-10-26 from a commit in a linked worktree that touched `scripts/`:

- `core.bare = true` was written into the engine's shared git configuration, and the main checkout then failed with `fatal: this operation must be run in a work tree`.
- `core.hooksPath` was rewritten to the library hook instead of the engine's, so every later commit in every worktree was rejected for "no INDEX.md".
- Deletions of every file were staged in the committing worktree's index.
- Two cases failed inside the hook that pass when the suite is run standalone.

The configuration was restored by hand. Nothing showed on the machine that wrote the suite, because run standalone or in CI the suite has no such variables to inherit: only a commit from a linked worktree, through the hook, carried them in.

The repair is at the top of the suite: unset every variable `git rev-parse --local-env-vars` lists, so each fixture runs against its own repository, plus a case that fails if any such variable survives into the suite. The same preamble clears the variables that move a per-user location away from `HOME` (`XDG_CONFIG_HOME` and its kin), because on a CI runner that sets one, a scheduler test's install landed in the runner's own configuration.

Source: [[issue-127-run-checks-git-env]] · [[tests-run-checks]] · [[engine-changelog-v0.3.0]]
Verified: 2026-11-23 · by: agent · method: query
Recheck: grep -qF 'unset $(git rev-parse --local-env-vars)' "$KB_ENGINE_ROOT/tests/run-checks"

## A test can pass for the wrong reason

- **A test that typed a literal date.** Two regression cases did. One was a new fixture caught in review. The other had already shipped and "would have failed about a month later": a fixture marked swept on a fixed date, asserting it was not due, would have started failing on its own once the sweep interval elapsed (ai-kb@386d30c). Dates in tests are now computed.
- **A test that matches the header.** The end-to-end check that a drift record reaches the queue "passed with no drift recorded, because the word appears in the queue's own keywords line". The trap case found it, and the case now matches the record's category field (ai-kb@706d0dd).

Both join the two earlier cases in this file: a case that expected only an exit status and could never pass, and a test that passed its exit code for the wrong reason (above). The common remedy is the one in the section on the regression suite: break the thing on purpose and require the test to notice.

Source: [[knowledge-agent-architecture-combination-plan-revised]] (§9.18, §9.19) · ai-kb@386d30c · ai-kb@706d0dd
Verified: 2026-12-30 · by: agent · method: doc-review
Recheck: grep -qF 'build_clean "$TMP/vlease" --stamp "$(date -d "$KB_TODAY -20 days" +%F)"' "$KB_ENGINE_ROOT/tests/run-checks" && grep -qF 'Two regression cases typed a literal date. One was a new' "$KB_FACT_DIR/documents/knowledge-agent-architecture-combination-plan-revised.md" && grep -qF 'with no drift recorded, because the word appears in the queue' "$KB_FACT_DIR/documents/knowledge-agent-architecture-combination-plan-revised.md"

### The engine's own variables are cleared too

`tests/run-checks` no longer depends on the caller's environment for the engine's own variables (#181). It clears `KB_LIBRARY_HOME`, `KB_ENGINE_ROOT`, `KB_SYSTEMCTL`, `KB_CRONTAB` and git's `GIT_CONFIG_GLOBAL`/`SYSTEM`/`NOSYSTEM` and author and committer variables at start, as it clears git's repository environment (#127), and a case fails if one survives. With `KB_LIBRARY_HOME` exported, five `kb-library` cases had failed.

Source: [[engine-changelog-v0.5.0]]
Verified: 2026-11-20 · by: agent · method: doc-review
Recheck: r=0; f="$KB_ENGINE_ROOT/tests/run-checks"; n=$(PYTHONPATH="$KB_ENGINE_ROOT/scripts" python3 -m kbengine.env --names) || r=1; for v in KB_LIBRARY_HOME KB_ENGINE_ROOT KB_SYSTEMCTL KB_CRONTAB; do printf '%s\n' "$n" | grep -qx "$v" || r=1; done; c=$(grep '^SUITE_CLEARED_VARS=' "$f") || r=1; printf '%s' "$c" | grep -qF 'kbengine.env --names' || r=1; for v in GIT_CONFIG_GLOBAL GIT_CONFIG_SYSTEM GIT_CONFIG_NOSYSTEM GIT_AUTHOR_NAME GIT_AUTHOR_EMAIL GIT_COMMITTER_NAME GIT_COMMITTER_EMAIL; do printf '%s' "$c" | grep -qw "$v" || r=1; done; grep -qxF 'unset $SUITE_CLEARED_VARS' "$f" || r=1; grep -qF 'is set"; exit 1' "$f" || r=1; exit $r

## The engine's date can be injected, so a test does not wait on the calendar

`KB_TODAY` (YYYY-MM-DD) sets the date for the engine's Python as well as session start (#205). `check-kb`, `kb-verify`, `kb-due`, `kb-report`, `kb-prepare`, `kb-watch` and `kb-sources` read it through `kbengine.clock.today()` at the moment they need it, where each had frozen the real date at start; `kb-init` and `kb-capture` use it for the date they write.

- Timestamps (a report's `generated` and ISO week, logs, backups) stay on the real clock.
- A malformed value exits 2 and names the variable; it never falls back to the real date.
- It is documented in CONTRIBUTING as an injection point.
- Nothing changes when it is unset.

Source: [[engine-changelog-v0.5.0]]
Verified: 2026-11-20 · by: agent · method: doc-review
Recheck: t=$(mktemp -d); r=0; d="$t/fxk"; mkdir -p "$d"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxk\nscope: general\nfreshness_horizon: 90d\nverifier_budget: 5\nsweep_interval: 30d\nlast_swept: 2026-11-15\n---\n# x\n' > "$d/INDEX.md"; due() { KB_TODAY="$1" "$KB_ENGINE_ROOT/scripts/kb-due" --quiet "$d" 2>&1 | grep -c 'fxk'; }; [ "$(due 2026-11-16)" = 0 ] || r=1; [ "$(due 2027-01-01)" = 1 ] || r=1; KB_TODAY=2027-13-45 "$KB_ENGINE_ROOT/scripts/kb-due" --quiet "$d" >/dev/null 2>"$t/e"; [ $? -eq 2 ] || r=1; grep -qF 'KB_TODAY' "$t/e" || r=1; rm -rf "$t"; exit $r

## A check given the wrong kind of folder must refuse, not report clean

`check-xlinks <kb-root>` treats every subfolder holding an `INDEX.md` as a library. Given one library's own folder instead, it "read the library's sub-indexes as libraries, scanned none of its files, and exited 0 over dead links." A `<kb-root>` with an `INDEX.md` of its own is now a usage error, exit 2, that names `check-xlinks --installed <path>`, which checks an unregistered library against the registered ones. The curation skills now run `check-xlinks --installed`, as the hooks do: the old form "missed libraries registered outside `kb/`, and invited the library-folder mistake" in the first place.

Source: [[engine-changelog-v0.4.0]]
Verified: 2026-12-30 · by: agent · method: query
Recheck: t=$(mktemp -d); r=0; mkdir "$t/lib"; printf -- '---\nname: x-index\ndescription: d\nmemory_type: reference\ndomain: fxc\nscope: general\n---\n# x\n' > "$t/lib/INDEX.md"; "$KB_ENGINE_ROOT/scripts/check-xlinks" "$t/lib" >"$t/o" 2>&1; [ $? -eq 2 ] || r=1; grep -qF 'check-xlinks --installed' "$t/o" || r=1; grep -qF 'no registered library still points at an old slug' "$KB_ENGINE_ROOT/plugins/knowledge-tools/skills/kb-organize-domain/SKILL.md" || r=1; rm -rf "$t"; exit $r
