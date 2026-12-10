# Methodology revision

| | |
|---|---|
| **Revision** | `2026-12-06.3` |
| **Date** | 2026-12-06 |
| **Previous revision in this volume** | 2026-11-01 ("knowledge items carry a domain") |
| **Edition** | Claude Code (skills under `ejemplos/skills-plugins/.claude/skills/`, each with a matching `version:` line) |

The canonical source of this methodology is the internal shared record of the team that runs it day
to day. This volume is a public, sanitised **edition** of it for Claude Code: same rules, this tool's
mechanisms, no client, account, ticket or person identifiers.

## What changed since 2026-11-01

- **New guardrail: "The author does not move its own goalposts."** Once a test is confirmed RED its
  assertions are frozen; removing an assert, loosening an expected value or adding skip/xfail in the
  GREEN step needs the human's explicit, recorded approval (`README.md` guardrails table,
  `TECHNICAL.md` §4, `COPILOT_ADAPTATION.md` TDD gate).
- **Test-integrity gate shipped:** `scripts/test_integrity_gate.py` (stdlib; exit 0 clean / 1 findings /
  2 fails closed) with its tests (`test_test_integrity_gate.py`, 18 cases incl. a known-answer canary)
  and `test_integrity_gate_USAGE.md` (allow-list with reasons, pre-commit snippet).
- **Property tests at the edges:** "Generic solutions only" now says that for a pure helper over input
  shapes, a property test whose generators include boundary values states the class directly — and is
  trusted only after a planted bug turns it red.
- **More guardrails made explicit:** "Validate the instrument" now says *canary the negative*; new rows
  "Make an overwrite reversible before you make it" and "A name is not an identity across system
  boundaries"; new section **"The failure that looks like success"** (instruments that report success
  while doing nothing).
- **Step 11 Persist:** durable lessons, constraints, decisions and conventions become **knowledge items**
  in the shared record (one file per item, each with its `domain`), never only in agent memory; new
  `knowledge-capture` skill for the one-off move, `day end` step 1b for the daily one.
- **Overwrite guard v2 in the sync scripts** (`ejemplos/metodologia/s3-sync/`, new `_sync_guard.py`):
  every file, both directions — push skips stale files and refuses a both-sides edit (`exit 4`); pull
  keeps local edits, fetches same-size updates and stops on a both-sides edit (`exit 6`); resolution is
  a merge plus `--mark-merged`, not `--allow-clobber`. The guard window starts when the last sync
  *started*.
- **Deliberate deletions** stay a publisher-only tool with tombstones (`delete.sh`, `_deletions.sh`);
  a push that cannot read the tombstone list refuses.
- **Activity ledger counts tool use:** `atlassian` runs append a `tool:atl` event (exit code only, never
  arguments) beside pulls and pushes (`tools/activity_ledger.py`, `activity.sh`); `validate.sh` also
  checks the person's own tracker token with one read.
- **Skills refreshed to kit 2026-12-06.3:** `day` (guard v2, kit check, ticket groups, knowledge step,
  KG-due and KG-request blocks), `kg`, `kg-refresh` (hash seed, node-id convention, carried-name
  audit), `sanitise-diff` (whole-word matcher, shared name list), `atlassian`, `evidence`,
  `methodology-plan`; new `knowledge-capture` and `preview`.
- **Read-only boundaries restated with their limits:** tracker/wiki access is read-only with each
  person's own token and writes stay with a person; `evidence discover --list` downloads nothing;
  `preview` needs local setup and is a viewing aid, not a gate.

## Deck and scope notes

- The decks in `presentacion/` were rebuilt for this revision on 2026-12-10 (same slide counts): the flow
  stages 6 and 11, the S3 rules panel (guard v2), the `/kg-refresh` cost line and the closing card now
  match the methodology, and the speaker guides carry one spoken line for each of those slides.
- The knowledge-graph scripts in `docs/knowledge-graph/` are an earlier snapshot (no `request` /
  `queue` / `check-seed`, no `kg_labels.py`); the `kg-refresh` skill describes the current procedure.
