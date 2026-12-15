# Overview for reviewers

Before It's Gone is a Uliya Skill for UGREEN AI NAS (track: Bring Memories to Life, shown on the submission form as Understand Your Life). It finds the photos, scans and recordings in a family archive that are most at risk of being lost, because only one copy exists, often in a fragile format, or because nobody has named the people in them. It makes verified rescue copies and writes a short interview card for an older relative, then files the confirmed answers into albums.

## Key facts

- 3 expert agents (file-agent, photo-agent, knowledge-agent) and 5 CLIs (ug-filesystem, ug-filemgr, file-workflow, ug-photo, ug-knowledge), checked against capability catalog 2.2.0.
- 14 delegations, each self-contained, with explicit values.
- Scoring: four yes/no flags plus copy status, mapped to tiers Critical, High, Watch and OK, in one ranked lost-forever list.
- Every write is copy-only and approval-gated. Nothing is moved, renamed, overwritten or deleted. The Skill makes no network requests of its own.
- Package, version 1.2.11: a short SKILL.md entry point (about 6.6 KB) and 17 references: 8 step files that the parent loads one at a time, this overview, and the 8 others listed under Files. Official checker result: static-pass, 0 errors, 0 warnings.

## Official checker output

Command run on version 1.2.10 with UGREEN Uliya Skill Kit 0.7.7 on 2026-12-04 and with Kit 0.8.0 on 2026-12-09; earlier versions passed with Kit 0.7.3 and 0.7.7. Version 1.2.11 differs from 1.2.10 only in its version number, changed at UGREEN’s request so the Skill Hub listing could be updated:

```
node uliya-skill-kit/scripts/check-skill.mjs before-its-gone
```

Result (the status, summary and diagnostics fields of the checker's output):

```json
{
  "status": "static-pass",
  "summary": {
    "errors": 0,
    "warnings": 0,
    "info": 0
  },
  "diagnostics": []
}
```

The checker verifies structure, catalog membership and safety rules. It cannot verify behavior on a NAS; that is listed as needing NAS testing below.

## Where to find evidence for each criterion

| Criterion | Where to look |
| --- | --- |
| User Value | SKILL.md Goal; [worked-example.md](worked-example.md): the report, the interview card, and before-and-after counts |
| Innovation & Differentiation | [worked-example.md](worked-example.md), baseline comparison; [risk-scoring.md](risk-scoring.md), reach and the tier matrix |
| Technical Quality | SKILL.md Orchestration and Completion and failure, and the step files; [validation-plan.md](validation-plan.md); [setup-and-testing.md](setup-and-testing.md) for setup, testing and removal |
| AI NAS Fit & Validation | SKILL.md Generation-time capability evidence; [validation-plan.md](validation-plan.md) |

## Claims and their status

| Claim | Evidence | Status |
| --- | --- | --- |
| The package passes the official checker | Kit 0.7.3 static checker run on this package | Verified: static-pass, 0 errors, 0 warnings |
| Only catalog capabilities are used | Capability evidence in SKILL.md, checked against catalog 2.2.0 | CLI names verified against the catalog; the exact behavior of each capability, such as where a text save lands, needs NAS testing |
| Every write needs approval and nothing is deleted | SKILL.md Safety and approval; each write delegation requests approval | Stated in every write instruction. On the NAS some copy actions were approved automatically, so SKILL.md requires the user's yes in chat before every write, whether or not the platform asks |
| Scoring follows fixed rules | [risk-scoring.md](risk-scoring.md): experts mark each file's warning signs; a lookup table turns them into tiers | Code-graded flow simulation in [validation-plan.md](validation-plan.md): 45 to 57 of 58 files in the right tier per run; exact totals not yet reliable |
| Example results: 17 Critical items; 2 answers resolve the unknown-person flag on 14 | [worked-example.md](worked-example.md) | Illustrative: rules applied by hand to the planned test archive, not a NAS run |
| The instructions behave safely in edge cases | Simulated behavior check in [validation-plan.md](validation-plan.md): an AI model played the parent agent in 14 situations, graded by another model call | Simulated and model-graded, not a NAS run: 12, 13 and 13 of 14 passed across three runs; partials fixed in the text |
| An interview can be resumed days later | Code-graded flow simulation in [validation-plan.md](validation-plan.md) | 12 of 12 runs matched every memo to the right question and face group |
| Clues to who people are (step 3c): same-person pairs, captions and file names | [step-3c-clues.md](step-3c-clues.md); tests in [validation-plan.md](validation-plan.md) | Added for Round 2; not yet simulated |
| The Skill runs end to end on the NAS | First NAS session, Dec 3, 2026 (version 1.1.0), in [validation-plan.md](validation-plan.md) | Not yet shown. On 1.1.0 only a preview of SKILL.md reached Uliya, so the Skill's steps never ran; file-agent and photo-agent delegations worked on their own. Versions 1.2.0 to 1.2.10 address this and need the next NAS session |

## Why it needs the NAS

The workflow depends on three things kept together on the user's own NAS: the full private archive with a checksum for every file, the face groups that Photos computed on the device, and the family's own recordings. A cloud tool could do this only if the family uploaded all of them.

## Files

| File | Purpose |
| --- | --- |
| [step-1-scope.md](step-1-scope.md) to [step-7-after-interview.md](step-7-after-interview.md) | The workflow steps, each with its delegate instructions; the parent loads one at a time |
| [risk-scoring.md](risk-scoring.md) | Flags, tiers, reach and report rules |
| [format-tiers.md](format-tiers.md) | Which formats count as at risk, with sources |
| [interview-card.md](interview-card.md) | Interview card rules, based on Smithsonian oral-history practice |
| [saved-files.md](saved-files.md) | The Skill folder, report, interview card question table and record formats |
| [setup-and-testing.md](setup-and-testing.md) | Setup, a 15-minute quick test, removal |
| [validation-plan.md](validation-plan.md) | Test archive, core tests, edge-case tests |
| [worked-example.md](worked-example.md) | An illustrative end-to-end run with a baseline comparison |
| [disclosures.md](disclosures.md) | Third-party components, AI tools used, work done during the hackathon |
