# Package Manifest

This file lists all artifacts included in the portable methodology package.

## Core docs

1. `README.md`
2. `TECHNICAL.md`
3. `COPILOT_ADAPTATION.md`
4. `START_HERE.md`
5. `TRANSFER_AND_BOOTSTRAP.md`
6. `NEW_REPO_CONFIGURATION_PLAN.md`
7. `METHODOLOGY_REVISION.md` (which revision this copy is, and what changed)

## Visual flow

1. `flow.mmd`
2. `flow.png`
3. `flow.svg`

## Templates

1. `templates/ORIENTATION_TEMPLATE.md`
2. `templates/STATUS_TEMPLATE.md`
3. `templates/FOLLOWUPS_TEMPLATE.md`
4. `templates/SHARP_EDGES_TEMPLATE.md`
5. `templates/TEST_MAP_TEMPLATE.md`
6. `templates/ISSUE_NOTE_TEMPLATE.md`
7. `templates/HANDOVER_TEMPLATE.md`
8. `templates/QA_ACCEPTANCE_TEMPLATE.md`
9. `templates/COPILOT_WORKING_AGREEMENT_TEMPLATE.md`

## Scripts

1. `scripts/bootstrap-new-repo.ps1.txt`
2. `scripts/test_integrity_gate.py` (stdlib; fails when a RED test is weakened)
3. `scripts/test_test_integrity_gate.py` (its tests, incl. a known-answer canary)
4. `scripts/test_integrity_gate_USAGE.md`

## Intended use

1. Copy package to target repo under `data/changes/ai-agent-methodology`.
2. Rename `scripts/bootstrap-new-repo.ps1.txt` to `scripts/bootstrap-new-repo.ps1`.
3. Run `scripts/bootstrap-new-repo.ps1` from target repo root.
4. Fill generated templates and start first issue using the planning template.
