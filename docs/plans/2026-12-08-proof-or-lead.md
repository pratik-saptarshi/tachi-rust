# Proof-or-Lead Evidence Standard and Proof-Status Schema Support

Implementation plan (2026-12-08). This document ships in the PR it governs, at
`docs/plans/2026-12-08-proof-or-lead.md`.

## Goal

Give tachi findings an evidence standard — a finding is either **proven** by an
executed test or it is a labelled **lead** — and carry that status in the finding
schema and the SARIF export, additively, without breaking any existing artifact.

## Global constraints

- Base: `develop`. Branch: `feat/proof-or-lead`.
- Original text only: the standard is written in this repo's own words and
  stands on its own as a tachi standard. No external project's code, prompts,
  or text is used.
- Additive only: the new schema field is optional with a default; the SARIF
  property is emitted only when the field is set. Existing artifacts and the
  `backward_compatibility` contract suite must stay green.
- No existing module is restructured. The only existing code touched is the
  SARIF result construction in `threats_sarif.rs`, and only to attach one
  optional property.
- Conventional Commits.

## Tasks

### Task 1 — the standard

- Create `docs/standards/PROOF_OR_LEAD.md` defining:
  - **proven**: an executed failing-then-passing test, run through the real
    handler/path the finding concerns, with the run recorded. A test over an
    extracted copy of the logic does not count.
  - **lead**: everything not proven; the finding must name the check that would
    settle it.
  - **challenger step**: for deep/audit-depth runs, a second agent re-tests
    proofs before they are relied on.
  - How the labels appear in reports (threats.md / narrative): status shown per
    finding; leads are never presented as confirmed.
- Check (RED before / GREEN after): a script asserting that
  `docs/standards/PROOF_OR_LEAD.md` exists on the branch and contains the four
  definitions above. RED on base (file absent), GREEN after the commit.

### Task 2 — schema field

- `schemas/finding.yaml`: add optional field `proof_status` (enum:
  `proven | lead | not_applicable`, default `lead`) with description and
  examples, following the file's existing field pattern; bump the header
  version note per the file's own convention (schema_version 1.9 → 1.10).
- Check: assertion that the field block exists with the three enum values and
  a default. RED on base, GREEN after.

### Task 3 — SARIF carry-through + tests

- `crates/tachi-core/src/threats_sarif.rs`: `ThreatSarifFinding` gains an
  optional proof-status input; when set, the built SARIF result carries
  `properties.proof_status`. When unset, output is identical in shape to
  today (no new keys).
- New/updated Rust tests in the existing sarif test suites
  (`crates/tachi-core/tests/threats_sarif.rs` / `sarif_common.rs` as the tree
  dictates): (a) field set → property present with the same value;
  (b) field unset → no `proof_status` key anywhere in the result;
  (c) a pre-existing fixture finding still builds (backward compatibility).
- TDD: the test commit lands first and CI on that head is expected RED for
  (a); the implementation commit follows and CI must go GREEN. Both heads and
  their CI conclusions are recorded in the PR.
- Idempotence: the change is a pure function of the input finding; running the
  builder twice yields identical output; no persistent state is touched, so a
  crashed previous run has no effect.

## Gate

CI green on the final head, independent whole-branch review clean, hygiene
pass clean, zero unresolved review threads.
