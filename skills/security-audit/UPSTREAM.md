# Upstream

This skill is a fork of [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), MIT licensed. The original copyright and license are in [LICENSE](LICENSE).

- **Baseline:** commit `b76cf16` (2026-12-09).
- **What this fork is for:** the upstream unit review spends one agent on about 12 files, and its six-phase workflow spends 2-3 agents per coverage unit. In an OpenCode session that is too many subagents, and the six-phase workflow cannot keep its promise without an OS sandbox: it can only produce `needs_validation`. This fork keeps the source-first reviewer, the finding contract, the second check, and the cross-unit pass, and bounds the run.

## What changed

### Removed

- The six-phase audit workflow and its files: `RECONNAISSANCE.md`, `HUNTING.md`, `VALIDATION-AND-REPORTING.md`, `report-schema.json`, `validate-findings.cjs(+test)`, `validate-coverage-ledger.cjs(+test)`.
- The six-phase sections of `SKILL.md` (setup, planning, workflow, sandbox and write-isolation rules), and the `--request deep` option of `advise.cjs`.
- Execution guidance: this fork executes no target code at any tier. A finding is a source claim, not a reproduced result. For reproduction in a sandbox and a coverage ledger, use the upstream six-phase workflow.

### Added or changed

- **Three tiers** (`--tier quick|standard|deep` of `advise.cjs` and `unit-review/plan-units.cjs`):
  - `quick` (default): 48 files / 400 KB per unit; unit review, second check, cross-unit round 1, and the second check of its findings.
  - `standard`: 24 files / 200 KB per unit; the same steps.
  - `deep`: 12 files / 96 KB per unit; the same steps, plus the second unit pass, lifecycle, entry-point, dependency, parser, history, variant, and chain steps that the signals support.
- **Batch limit:** one batch is at most 24 agents, 4 at a time. A larger audit continues in the next batch when the same command runs again (`delegate/run-agents.cjs --max-agents 24 --parallel 4`). A tier never changes because of a batch limit.
- `advise.cjs` prints the tier, the steps, the number of batches, and the questions, and it never switches tier on its own.
- Documentation (`SKILL.md`, `UNIT-REVIEW.md`, `DELEGATION.md`, `THREAT-MODEL.md`) is adapted to the tiers, the batch limit, and the source-only boundary.

### Kept unchanged

- `diff-review/`, `deps/`, `delegate/`, the attack-class files and companions, `THREAT-MODEL.md`, `FRAMEWORK-DEFAULTS.md`, organisation context, `unit-review/` (including the reviewer instructions, the merge, the passes, and their tests).
- The evidence contract: candidate rules, the finding fields, the second check, and the severity scale.

## Syncing with upstream

The fork is intentionally not a drop-in of the upstream tree: roughly half of it (the six-phase workflow and its validators) is absent. To take an upstream change:

1. Clone upstream and check out the baseline commit.
2. Diff the upstream skill directory against that baseline to see the change.
3. Port the change into the files that this fork keeps; leave the six-phase files and sections out.
4. Run `node --test` in this directory. The tests cover the planner, the merge, the passes, the diff review, the dependency scan, and the advice.
5. Update the baseline commit in this file and in the repository `README.md` when the port is complete.
