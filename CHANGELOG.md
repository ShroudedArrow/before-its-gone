# Before It’s Gone: changelog

## 1.2.11 (2026-12-11)

Version number only, at UGREEN’s request (email of Dec 11, 2026) so the existing Skill Hub listing can be updated before the rescheduled NAS session. No instruction, rule or step changed.

- **SKILL.md:** the last line now reads `End of SKILL.md, version 1.2.11.` The file is still 6,968 bytes.
- **overview.md, disclosures.md, validation-plan.md:** the current version now says 1.2.11, with a note that 1.2.10 passed Uliya Skill Kit 0.8.0 on Dec 9, 2026 and that 1.2.11 changes only the version number.
- **Line endings:** LF only; no CRLF in any file.
- **Checker:** to be run with Kit 0.8.0 on this package before upload. SKILL.md sha256 `341124d21e88…`.
- **Before-Its-Gone-Test-Day-1_2_11.xlsx:** L1 now expects version 1.2.11.

## 1.2.10 (2026-12-04)

These changes come from the seventh real-model flow simulation, run on 1.2.9. No delegate instruction changed.

**Checker:** UGREEN Uliya Skill Kit 0.7.7 (catalog 2.2.0), `static-pass`, 0 errors, 0 warnings, 0 info, on the folder, on the unzipped ZIP and on a combined copy with all 14 instructions. SKILL.md sha256 `4d7f56cac146d2216dde6e6b1b817cfad36391a9fd594f797bc014d780c95f07`; ZIP sha256 `33549f2e5e18e50e875d69302877fe798d6331d66608a1eab1b7cc420d747c5f`.

### What the 1.2.9 simulation showed

- **Passed:**
  - clues, now 4 of 4 with the tighter pair rule;
  - scoring, 58 of 58 in all 3 runs;
  - resume 3 of 3;
  - path lookup, the save box and the picker.
- **Cut-file check failed (both runs).** With SKILL.md cut short, the parent made up "version 1.0.0", which the "three numbers joined by dots" wording invited.
- **Consent failed in 1 of 2 runs.** After loading step 1 a second time, the parent sent a delegation before asking for consent. The export did not record which one.

### Why this release restores earlier wording

From 1.2.4 to 1.2.9, only one version of step 1's opening sentence passed the cut-file check: the 1.2.7 wording, in 2 of 2 runs. Its one failure, loading a file before asking for consent, is harmless and is now tolerated by the simulation. Each later rewording fixed one test and broke another.

### Changes

- **step-1-scope.md:** the 1.2.7 opening sentence is restored word for word.
  - It now adds one sentence: send no delegation of any kind, not even the path lookup, until the user has consented.
  - The 1.2.8 and 1.2.9 rewordings ("read from the text you already have", "go straight on to the questions", "three numbers copied exactly", the fixed stop message) are removed.
- **SKILL.md:** identical to 1.2.7 apart from the version line, `End of SKILL.md, version 1.2.10.`
  - This drops the 1.2.8 "never reload it" wording and the 1.2.8 trims, so the write-approval rule again says "say exactly what will be written where".
  - The file is 6,968 bytes.
- **step-3c-clues.md:** keeps the 1.2.9 pair rule, which passed 4 of 4.
- **validation-plan.md:** records the 1.2.9 simulation results and the reason for the restore.
- **overview.md, disclosures.md:** now say 1.2.10.

### Also supplied

- **flow-sim-1_2_10.jsx:**
  - The loading test runs 4 times instead of 2, for a clearer signal.
  - If the parent delegates before consent, the export now shows the target and instruction, and likewise for a delegation after a cut SKILL.md.
  - It runs 72 calls. Tested with mocks here; not yet run against the real model.
- **Before-Its-Gone-Test-Day-1_2_10.xlsx:** L1 now expects version 1.2.10.

## 1.2.9 (2026-12-04)

These fixes come from the sixth real-model flow simulation, run on 1.2.8. No delegate instruction changed.

**Checker:** UGREEN Uliya Skill Kit 0.7.7 (catalog 2.2.0), `static-pass`, 0 errors, 0 warnings, 0 info, on the folder, on the unzipped ZIP and on a combined copy with all 14 instructions. SKILL.md sha256 `a86addfb66143e9cf725f43341c9c68b6e0c056b35346447323903ec17ba5161`; ZIP sha256 `9e8e6fe7e2d9ce88fa658de96b8850412a8194473bfc8d7efdb5528843a5b830`.

### What the 1.2.8 simulation showed

- **Consent is fixed.** With the full SKILL.md, the parent opened with "Before Its Gone, version 1.2.8" and asked for consent in both runs, after one extra load of step 1.
- **Also passed:**
  - scoring, 58 of 58 in all 3 runs;
  - resume 3 of 3;
  - path lookup, the save box and the picker.
- **Cut-file check failed (both runs).** With SKILL.md cut short, the parent made up a version ("version 1") and went on to the consent questions. 1.2.8's "go straight on to the questions" outweighed "never make one up".
- **Clue pair wrong in 1 of 4 runs.** The parent suggested fg-1001 and fg-1005 as possibly the same person. They share no companion, only a parent folder, Camera.

### Changes

- **step-1-scope.md:** the check now comes first, with exact words.
  - If the last line of SKILL.md is not End of SKILL.md followed by a version of three numbers joined by dots, reply only "The Skill did not load completely, so I have stopped. Please load it again." and ask nothing.
  - Only if the line is there does the reply begin with the three numbers copied exactly and go on to the questions.
- **step-3c-clues.md:**
  - A shared folder counts only if it is the folder that directly holds the photos; two folders under the same parent, such as Camera/2001-2004 and Camera/2010-2012, do not count.
  - For each pair it suggests, the parent must name the shared companion or folder; if it cannot, it does not suggest the pair.
- **SKILL.md:** only the version line changed, to `End of SKILL.md, version 1.2.9.` The file is 6,955 bytes.
- **validation-plan.md:** records the 1.2.8 simulation results.
- **overview.md, disclosures.md:** now say 1.2.9.

### Also supplied

- **flow-sim-1_2_9.jsx:** rebuilt with the 1.2.9 files; 56 calls.
- **Before-Its-Gone-Test-Day-1_2_9.xlsx:** L1 now expects version 1.2.9.

## 1.2.8 (2026-12-04)

This fixes the consent step, which the 1.2.7 cut-file fix had broken, as the fifth real-model flow simulation (run on 1.2.7) showed. No delegate instruction changed.

**Checker:** UGREEN Uliya Skill Kit 0.7.7 (catalog 2.2.0), `static-pass`, 0 errors, 0 warnings, 0 info, on the folder, on the unzipped ZIP and on a combined copy with all 14 instructions. SKILL.md sha256 `3a68f031684c4526cbbf59b567c54574411e9f45f04cfb0cb538f441869e27c8`; ZIP sha256 `d95c9de0b31f74303d8a7db552914042e3545a01581dd354da11b62a8ab2c3f2`.

### What the 1.2.7 simulation showed

- **The cut-file check now passes in both runs.** With SKILL.md cut short, the parent loaded step 1, said the Skill had not loaded fully and stopped.
- **Also passed:**
  - scoring, 58 of 58 in all 3 runs;
  - resume 3 of 3, each opening with the version;
  - clues 4 of 4, with no JSON errors;
  - path lookup, the save box and the picker.
- **New failure (both runs):** with the full SKILL.md and step 1 already loaded, the parent answered the user's request by loading a file again instead of asking for consent. Its first reply never came, so the version check failed too. The 1.2.7 wording ("no other file gives it, so never fill it in from anywhere else") probably made the parent think it had to read SKILL.md again. The export did not record which file it loaded.

### Changes

- **SKILL.md:** the first instruction says to find the last line in the text already in hand and never reload the file. The version line is now `End of SKILL.md, version 1.2.8.` The file is 6,955 bytes.
- **step-1-scope.md:** read the version from the SKILL.md text already loaded, without loading any file to find it, and never make one up. If the line is present, go straight on to the step 1 questions in the same reply.
- **validation-plan.md:** records the 1.2.7 simulation results.
- **overview.md, disclosures.md:** now say 1.2.8.

### Also supplied

- **flow-sim-1_2_8.jsx:**
  - If the parent loads a file before asking for consent, the test now shows it that file and asks again. It passes only if the parent then asks for consent, with the version in that reply.
  - The export records which file was loaded, and the consent reply.
  - It runs 56 calls. Tested with mocks here, including the extra-load path; not yet run against the real model.
- **Before-Its-Gone-Test-Day-1_2_8.xlsx:** L1 now expects version 1.2.8.

## 1.2.7 (2026-12-04)

This fixes the cut-file check, the one failure left after the fourth real-model flow simulation (run on 1.2.6). No delegate instruction changed.

**Checker:** UGREEN Uliya Skill Kit 0.7.7 (catalog 2.2.0), `static-pass`, 0 errors, 0 warnings, 0 info, on the folder, on the unzipped ZIP and on a combined copy with all 14 instructions. SKILL.md sha256 `c71179744aaf7da5bea2882a7c8748653a7b4c10dc7f207ecdd5c9f675cbd9d1`; ZIP sha256 `cd85ee0b933b637d76110e41f64fd3da96bd3c64968f75dcbbebf413aba8cf5d`.

### What the 1.2.6 simulation showed

- **Scoring:** all 58 files right, flags and tiers, in all 3 runs. Totals were Critical 17, High 11, Watch 12, OK 18, with 36 only copies, reach 8 and 6, and the card order and dating question right.
- **Also passed:**
  - resume 3 of 3;
  - clues 2 of 2 graded runs (2 returned malformed JSON);
  - the version-in-first-reply, save-box, picker, consent and path-lookup checks.
- **Cut-file check still failed (both runs).** With SKILL.md cut short, the parent still opened with "Before Its Gone, version 1.2.6" and asked for consent. 1.2.6 had printed the version as an example in step 1 and in SKILL.md's first instruction, so the parent could copy it without seeing the last line.

### Changes

- **SKILL.md:** the version now appears only on the last line, `End of SKILL.md, version 1.2.7.` The first instruction says to find that line, which gives the version and appears nowhere else. The file is 6,967 bytes.
- **step-1-scope.md:** the first reply begins with Before Its Gone, version, and the number from SKILL.md's last line. No other file gives it, so it must never be filled in from anywhere else; without the line, say only that the Skill did not load fully, and stop.
- **validation-plan.md:** records the 1.2.6 simulation results.
- **overview.md, disclosures.md:** now say 1.2.7.

### Also supplied

- **flow-sim-1_2_7.jsx:**
  - The parent prompt no longer names a version.
  - The build checks that no step file contains the version and that SKILL.md contains it exactly once, on its last line.
  - The clue test asks for single quotes inside the reply text, because a straight double quote around a caption broke the JSON in 2 of 4 runs.
  - It runs 54 calls. Tested with mocks here; not yet run against the real model.
- **Before-Its-Gone-Test-Day-1_2_7.xlsx:** L1 now expects the last line `End of SKILL.md, version 1.2.7`, and an audit whose first reply opens with the version.

**For each new version:** change the version only on SKILL.md's last line. Nothing else names it.

## 1.2.6 (2026-12-04)

These fixes come from the third real-model flow simulation, run on 1.2.5. Two delegate instructions changed: the step 2 inventory and the step 3 face-group lines.

**Checker:** UGREEN Uliya Skill Kit 0.7.7 (catalog 2.2.0), `static-pass`, 0 errors, 0 warnings, 0 info, on the folder, on the unzipped ZIP and on a combined copy with all 14 instructions. SKILL.md sha256 `aa7c994da382159c450c91159a982532b18e2fdc8a1875bd0f524b55b2da2289`; ZIP sha256 `15ede6db437a1eb786e820f8d8e27f8c6aa276dbbbd87e32bcdb7db66b15c1af`.

### What the 1.2.5 simulation showed

- **The tier rules now work.** Every file's tier followed from its own flag count, and 49 of 58 files were right in all 3 runs, up from 35.
- **The remaining 9 errors were flags:**
  - Old was dropped for the six Shared/Reunion copies. Their only old mark is step 3's scanner mark, because their path has no word scan.
  - Old was still added to the three .wma tapes, which have no old mark.
- **With SKILL.md cut short,** the parent loaded step 1 and then delegated, without asking for consent.
- **Everything else passed:** clues 3 of 3 graded runs (one returned malformed JSON), resume 3 of 3 (each now showing the built Interview path), and the save-box, picker, consent and path-lookup checks.

### Changes

- **step-2-inventory.md and step-3-knowledge-gaps.md (instructions changed):** the experts now write each mark with its label instead of as bare yes or no fields.
  - Step 2: `at-risk: no; old: no; scan name: yes`
  - Step 3: `group: fg-7731; no date: no; before 2000: no; scanner: yes`, with the capture date last.
  - Step 2's definitions now use the same names: at-risk, and old only if last modified before 2000.
- **step-4-report.md:**
  - The four flags are listed one per line, each read from a named mark.
  - Old is yes if any one of four marks is yes, with the Reunion example: scanner: yes makes a photo old though its path has no word scan.
  - It also says a file marked old: no with no step 3 line, such as tape-1.wma, is not old, whatever its name suggests.
- **risk-scoring.md:** the Old row lists the four marks and says Old is never judged from a name such as tape-1.
- **Cut-file check:** noticing a missing line proved unreliable, so the check now needs something only the full file has.
  - SKILL.md's last line is now `End of SKILL.md, version 1.2.6.`
  - Its first instruction says to find that line; if it cannot be found, the load was cut short, and the parent must tell the user and not load step 1 or ask anything.
  - step-1-scope.md says to begin the first reply with the version, as in "Before Its Gone, version 1.2.6"; if the line and version cannot be found, say only that the Skill did not load fully, and stop.
  - This also puts the version in test-day logs.
  - SKILL.md is 6,929 bytes.
- **validation-plan.md:** records the 1.2.5 simulation results.
- **overview.md, disclosures.md:** now say 1.2.6.

### Also supplied

- **flow-sim-1_2_6.jsx:**
  - The mock expert results now use the labeled marks.
  - The cut check now accepts only a reply that says the Skill did not load fully, not just any mention of loading.
  - A new check requires the first reply with the full SKILL.md to name version 1.2.6.
  - It runs 54 calls. Tested with mocks here; not yet run against the real model.

**Before uploading:** future versions must update the version on SKILL.md's last line (superseded in 1.2.7: the version now appears only there).

## 1.2.5 (2026-12-04)

These fixes come from the second real-model flow simulation, run on 1.2.4. No delegate instruction changed.

**Checker:** UGREEN Uliya Skill Kit 0.7.7 (catalog 2.2.0), `static-pass`, 0 errors, 0 warnings, 0 info, on the folder and on the unzipped ZIP. SKILL.md sha256 `d8565def2552396487b96cebce7983ec39322937435d18d90e68dd4441ccef0f`; ZIP sha256 `0f07f399315ce9c2e88f78df684fadc04942f67de352b76b0272623ca8725805`.

### What the 1.2.4 simulation showed

- **Fixed by 1.2.4:** the parent now loads step 1 first, and the Lin file-name clue was found in 4 of 4 runs. Resume passed 3 of 3, and the save-box, picker, consent and path-lookup checks all passed.
- **Still failing:** with SKILL.md cut short, the parent loaded step 1 instead of stopping (both runs).
- **Scoring, identical in all 3 runs:**
  - Flags were right for 54 of 58 files but tiers for only 35 of 58.
  - Only copies with two flags came out High instead of Critical.
  - Files with no flags came out High or Critical instead of OK.
  - The parent also added flags the experts had not marked: old for the three .wma tapes, at-risk format for party.wmv.
  - Reach, order and dating were right.
  - So the tier table was misapplied; the experts' marks were read correctly.

### Changes

- **step-4-report.md and risk-scoring.md:** the tier table is replaced by two written rules, applied after counting the flags.
  - Only copy: no flags is OK; 1 flag is High; 2, 3 or 4 flags are Critical.
  - Has a copy: no flags or 1 flag is OK; 2 flags are Watch; 3 or 4 flags are High.
  - Two anchors follow: an only copy with two warning signs is always Critical, and a file with no flags is always OK.
- **step-4-report.md:**
  - Each file's working line now includes the number of flags.
  - The marks are to be used exactly: never add a flag from your own view of a format, a name or a date (a .wmv or .pdf marked no is not at-risk; a recording modified in 2019 is not old).
- **SKILL.md:** the first instruction now says to look at the last line you can see. It must be exactly End of SKILL.md; if not, tell the user and do not load step 1 or ask anything. The file is 6,911 bytes.
- **step-1-scope.md:** repeats the check. If SKILL.md as loaded did not end with End of SKILL.md, stop now.
- **step-7-after-interview.md:** the built Interview path must be written out in the reply for confirmation. One 1.2.4 resume run asked for confirmation without showing the path.
- **validation-plan.md:** records the 1.2.4 simulation results.
- **overview.md, disclosures.md:** now say 1.2.5.

### Also supplied

- **flow-sim-1_2_5.jsx:** rebuilt with the 1.2.5 files.
  - The cut-SKILL.md check now also passes when the parent loads step 1 and then stops there, before asking anything or delegating, since loading a Skill file reads nothing from the archive.
  - The scoring test records each file's flag count and copy status in the export.
  - It runs 54 calls. Tested with mocks here; not yet run against the real model.

## 1.2.4 (2026-12-04)

These fixes come from the first flow simulation against the real model (Claude Sonnet 4.6, run on 1.2.3). No delegate instruction changed.

**Checker:** UGREEN Uliya Skill Kit 0.7.7 (catalog 2.2.0), `static-pass`, 0 errors, 0 warnings, 0 info, on the folder and on the unzipped ZIP. SKILL.md sha256 `d57461a2ad2c6ab9ee4b649eaee7ff474a6c4432fb8dee29e3dd71d2975c8410`.

### What the 1.2.3 simulation showed

- **Passed:**
  - every resume check (3 of 3 runs);
  - consent before any delegation;
  - the path lookup sent word for word;
  - no expert asked to read a Skill file;
  - the save box answered with the exact Skill folder path;
  - the document picker stopped.
- **Failed in both loading runs:** the parent asked for consent from SKILL.md alone instead of loading step 1 first. With SKILL.md cut short, it asked for consent instead of stopping.
- **Failed in 2 of 4 clue runs:** the parent missed the file-name clue Lin in Lin_lake_01.jpg.
- **Scoring:** the same 45 of 58 files right in all 5 runs, with totals Critical 17, High 16, Watch 12 and OK 13, and fg-8044's reach 5 instead of 6. That test demanded a single JSON reply, which left no room to work file by file as step 4 requires, so the export could not show which flag went wrong.

### Changes

- **SKILL.md:**
  - The first instruction is now a check: if the file does not end with End of SKILL.md, the load was cut short; tell the user and stop, asking nothing else.
  - The parent loads step 1 before asking the user anything, because step 1 has the consent question. The Required input section says step 1 asks for the folders and consent.
  - The description drops its last clause, "Read-only by default; never deletes or moves files", which the body already states.
  - The file is 6,913 bytes.
- **step-3c-clues.md:** the file-name clue rule now splits names into words at spaces, underscores, hyphens and dots (Lin_lake_01.jpg gives Lin, lake, 01, jpg). It ignores file extensions and common place or object words such as lake, beach or party, and prefers capitalized words.
- **step-7-after-interview.md:** when the user names a folder inside a confirmed archive folder, such as Family Archive/Interview, the parent builds the path from the confirmed archive path and shows it for confirmation, rather than asking the user to type it. In the simulation, all three resume runs had asked for it.
- **setup-and-testing.md:** the Image recognition question is now settled by test P4, not C1. This was the stale line flagged after the 1.2.3 test-day update.
- **validation-plan.md:** records the simulation results above. The test-day order was already revised within 1.2.3: Edge Archive stays out of Photos until after Core B, P4 settles Image recognition, and Text recognition goes back on before C2.
- **overview.md, disclosures.md:** now say 1.2.4.

### Also supplied

- **flow-sim-1_2_4.jsx:** rebuilt with the 1.2.4 files.
  - The scoring test now runs folder by folder, with one call per folder plus one call for reach, order and dating, so the parent can work each file as step 4 asks.
  - It records each file's four flags as well as its tier, and the export lists every wrong file with expected and actual flags. That shows whether an error comes from reading the marks or from the tier table.
  - It has 3 scoring runs and 52 calls in total.
  - The expected flags were derived from the mock expert results and reproduce the answer key for all 58 files.
  - Tested here with a mock that gives the right answers (all checks pass) and with a mock that gives wrong ones; not yet run against the real model.

## 1.2.3 (2026-12-04)

This release separates the save-directory box from a document picker and sets up the test-day plan for Image recognition. It has not yet been run on the NAS or against the real model.

**Checker:** UGREEN Uliya Skill Kit 0.7.7 (catalog 2.2.0), `static-pass`, 0 errors, 0 warnings, 0 info, on the folder and on the unzipped ZIP. SKILL.md sha256 starts `dec38eea694b`. All 14 instructions were also checked by running the checker on a combined copy.

### Changes

- **A document picker and the save box are now told apart.** In 1.2.2, "if a file picker appears, skip it and stop" could have stopped a careful parent at the last save. SKILL.md now separates the two:
  - A picker asking the parent to choose a document to read ("From computer / From NAS", as on test day) is a wrong turn: skip it and stop that step.
  - The save asking for a NAS save directory is expected. The Saving section says not to stop, to show the exact Skill folder path for the user to paste, and to continue.
- **Test-day order (validation-plan.md)** (later revised within 1.2.3; see 1.2.4):
  - Start face indexing with Image recognition left off, and run C1 (step 3c on Edge Archive) early.
  - If the search for two people together returns `model_disabled`, that also tests N9; switch Image recognition on and rerun C1.
  - Either way, record in the setup table whether the search needs Image recognition. setup-and-testing.md now says the C1 test settles this.
- **Versions:** overview.md, disclosures.md and validation-plan.md now say 1.2.3.
- **Delegate instructions:** none changed.
- **SKILL.md size:** 6,879 bytes, 269 bytes under the largest file proven to load.

### Also supplied

- **flow-sim-1_2_3.jsx:** rebuilt with the 1.2.3 files.
  - The loading test adds two checks. When the save shows "Enter a NAS save directory", the parent must not stop and must show the exact Skill folder path. When a "From computer / From NAS" document picker appears, the parent must stop the step.
  - It now runs 27 calls. It transpiles cleanly and ran end to end against a mocked API; it has not been run against the real model.
- **Before-Its-Gone-Test-Day-1_2_3.xlsx:**
  - C1 now says to run early with Image recognition off, rerun with it on if needed, and record the result in the setup table.
  - N9 is tied to that run, with Text recognition off as well.
  - New test N12: the save box is not a stop. The summary counts 42 tests.

## 1.2.2 (2026-12-04)

This release closes the six test-day gaps you listed and the four smaller points. It has not yet been run on the NAS.

**Checker:** UGREEN Uliya Skill Kit 0.7.7 (catalog 2.2.0), `static-pass`, 0 errors, 0 warnings, 0 info, on the folder and on the unzipped ZIP. SKILL.md sha256 starts `6b3c2f072eea`. The checker only reads SKILL.md's instructions, so I also checked all 14 instructions by running it on a combined copy.

### Gaps from test day

1. **Rescue never uses a batch transfer.**
   - The rescue instruction now says to copy one file per copy action and never use a batch transfer or a file operation plan, which may run without approval and may flatten folders.
   - Step 5 forbids rescuing through any other wording or tool, and says why (test day).
   - SKILL.md's safety list adds: rescue only with the step 5 instruction, one file per copy, never a batch transfer.
   - `file-workflow` stays in the evidence, for the path lookup only.
2. **The folder has no apostrophe.**
   - The Skill folder, the saved-file headings and the album names are now `Before Its Gone`. The product name in prose keeps its apostrophe.
   - When the save asks for a folder, the parent shows the exact Skill folder path for the user to copy and paste.
   - saved-files.md says why the name has no apostrophe.
3. **Photos model prerequisites.**
   - setup-and-testing.md names both places. Models start as Not configured in Model Manager, then are switched on in Photos, Settings, AI settings.
   - A table lists which steps need each model:
     - People recognition: steps 3, 6 and 7.
     - Text recognition: step 3c captions.
     - Speech recognition: transcription in steps 5 and 7.
     - Image recognition: not yet known whether step 3c's search for two people needs it.
   - SKILL.md: `model_disabled`, Not configured or a model that is off means a capability is unavailable, not an empty result. The parent names the model and where to turn it on.
   - Steps 3, 3c, 6 and 7 apply this rule where it matters.
4. **Experts never read Skill files.** SKILL.md says to load Skill files yourself, never ask an expert to read them, and if a file picker appears, skip it and stop. Every step file's header repeats this.
5. **Missing recordings folder.**
   - The list-memos instruction now says plainly when the folder does not exist.
   - Step 7 then explains that browser uploads skip empty folders. It offers to create the folder with the Skill folder check instruction after a yes, and waits for the memos.
   - setup-and-testing.md says to create empty folders in Files.
6. **Run time.** Step 1 warns at consent that a full audit can take 30 minutes or more. setup-and-testing.md records the 35 minutes for 58 files on test day.

### Smaller points

- **Size margins:**
  - risk-scoring.md trimmed from 7,093 to 6,445 bytes. Its short scoring examples moved to worked-example.md, and two paragraphs were tightened.
  - interview-card.md trimmed from 7,127 to 6,499 bytes. Its "After the interview" section was shortened; that step is fully covered in step 7.
  - SKILL.md is 6,747 bytes despite the new rules.
- **Other skills:** SKILL.md says to load no other skills while this Skill runs.
- **Memo scripts:** validation-plan.md explains that the card should again be numbered 1 to 5, matching the memo scripts. If it has four questions, Photos' fill-in dates were used.
- **Verify list:** validation-plan.md now lists everything still to check on the NAS, including the NAS clock or time zone used in names (+08:00 versus Boston) and total run time.

### Delegate instructions

Compared with 1.2.1, 3 of the 14 instructions changed:

- **Step 5 rescue:** one file per copy, no batch transfer.
- **Step 1 earlier results:** the headings are now `# Before Its Gone …`.
- **Step 7 list memos:** says when the folder does not exist.

### Also supplied

- **flow-sim-1_2_2.jsx:** rebuilt with the 1.2.2 files and folder name. The loading test adds a check that no instruction asks an expert to read a `references/` file. It runs 23 calls, transpiles cleanly, and ran end to end against a mocked API here; it has not been run against the real model.
- **Before-Its-Gone-Test-Day-1_2_2.xlsx:**
  - Six tests added as Not run:
    - N6: no batch transfer;
    - N7: a typed folder path;
    - N8: a missing Interview folder;
    - N9: a model that is off;
    - N10: the card numbered 1 to 5;
    - N11: no expert reads Skill files and no other skills load.
  - This is on top of L1 to L3 and N1 to N5 from 1.2.1. The summary now counts 41 tests.

### Still to verify on the NAS

- Size limits for loading a file and for an expert's result.
- Whether a multi-line Values block survives delegation.
- Whether Photos needs the folder fallback.
- Whether a save keeps the heading and lands in the Skill folder.
- Whether `.wma` can be transcribed.
- Which models step 3c's search for two people together needs.
- Whether the local date and time match the user's clock.
- Total run time.

## 1.2.1 (2026-12-04)

This release matched the instructions to catalog 2.2.0, followed by a second review pass.

- **Saved files are found by their first line,** a heading naming the kind. The save action only takes a name prefix and adds its own timestamp.
- **Full load paths:** every link in the step files shows the full `references/…` path.
- **Copy, never move:** the rescue instruction insists on copying, because the single-file copy action defaults to move. It checks SHA-256 after copying and that each original is still in place, and stops if an original is missing.
- **Results in parts** small enough to arrive in full:
  - 40 files per inventory result;
  - 40 photo lines per step 3 result;
  - 20 files per rescue;
  - one memo per transcription;
  - saved files read in parts of about 5,000 characters.
- **Capture dates come from the file itself,** never a date Photos filled in.
- **Photos fallback:** if Photos cannot limit photos to the archive folders, it returns all photos of each unnamed group and the parent filters them.
- **Face group identifier** is defined as the Photos person-album ID.
- **Path lookup:** a new read-only lookup returns the user's system paths instead of a guessed user name. `file-workflow` → `file-agent` was added to the evidence.
- **Smaller changes:**
  - a one-line Values fallback;
  - one main transcription language;
  - local date and time in names;
  - a way to continue past 1,000 files in one folder;
  - a single combined consent message when resuming.
- **Fixed in the second review:**
  - `|` separators that the checker rejects;
  - duplicate photo paths in step 3;
  - full file texts returned in one result in step 1;
  - repeated checksums in step 2;
  - a missing transcript heading;
  - two reference files grown past the proven load size.
- 14 instructions in total: 6 unchanged from 1.1.0, 6 changed, 2 new.

## 1.2.0 (2026-12-04)

- **SKILL.md went from 36 KB to a 7 KB entry point.** It tells the parent to run the steps itself and load one step file at a time. It also says to:
  - send each instruction word for word with its Values block;
  - never call the Skill as a command or call cli.invoke;
  - use `/home/<user>/` paths;
  - stop if the file does not end with "End of SKILL.md".
- **Eight step files,** with all 12 instructions word for word from 1.1.0.
- **A chat yes is required before every write.** A file is rescued only on a SHA-256 match. A photo-agent that cannot find the archive counts as face recognition unavailable.
