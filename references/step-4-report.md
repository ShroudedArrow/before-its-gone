# Step 4: Score and report

Part of the Before It’s Gone Skill; SKILL.md has the delegation rules and the save instructions. Load other Skill files yourself by their references/ path, as written below; never ask an expert to read them. Send each instruction below word for word, ending it with its Values block, and never write your own. Before any write, tell the user exactly what will be written where and wait for their yes.

The parent scores every file from step 2 using [references/risk-scoring.md](risk-scoring.md) and [references/format-tiers.md](format-tiers.md), joining step 3 results by full file path (an inventory file's full path is its archive folder's path, a slash, and its relative path).

Scoring at a glance, so the step works even without the references:

- Four yes/no flags, each read from the labeled marks for that file:
  - **At-risk format:** step 2's at-risk mark is yes.
  - **Unknown people** (photos only): step 3's group mark names a kept face group the user did not recognize in step 3b, whether or not the photo has a date.
  - **No date** (photos only): step 3's no date mark is yes and the record has not dated its folder; a scan with a capture date counts as dated.
  - **Old:** any one of four marks is yes: step 2's old or scan name, or step 3's before 2000 or scanner. So a photo in Shared/Reunion whose step 3 line says scanner: yes is old, though its path has no word scan.

  Files with no step 3 line have no unknown-people or no-date flag. Use the marks exactly and nothing else: never add or drop a flag from your own view of a format, a name or a date. A .wmv or .pdf marked at-risk: no is not at-risk, and a file marked old: no with no step 3 line, such as tape-1.wma, is not old, whatever its name suggests.
- Copy status: only copy, or has an exact copy in the archive, the backup location or an earlier rescue destination.
- Tier, from the number of flags. Copy status is never a flag, and flags are only the four above. Count the flags first, then apply exactly one of these:

  - Only copy: no flags is OK; 1 flag is High; 2, 3 or 4 flags are Critical.
  - Has a copy: no flags or 1 flag is OK; 2 flags are Watch; 3 or 4 flags are High.

  So an only copy with two warning signs is always Critical, and a file with no flags is always OK, whatever its format or folder.

- Linked files: files in the same folder that share a name before the extension form one set, such as a photo and its Live Photo video, a RAW file and its JPEG, or a file and its .xmp or .aae sidecar. A set takes the tier of its most at-risk member, sidecars are never listed alone, and the whole set is rescued together.
- Reach of an unnamed person: the number of Critical and High photos they appear in (both tiers count). Interview questions go in order of reach.
- Count folder by folder: for each folder, write one line per file (its flags, the number of flags, its copy status and its tier), then count that folder's files in each tier and its only copies. The archive totals are the sums of the folder counts. Check that the totals add up to the number of files scored and that the folder counts match the files listed in each folder.

If the paths from step 3 differ from the inventory's only in their leading part, join by the path relative to the archive folder, then by file name plus size. List every match made by file name plus size so the user can check it; if such a match fits more than one file, treat the photo as unmatched. Apply the earlier record's confirmed names, known people, linked face groups, dated folders and rescue destinations, and the user's step 3b and 3c answers. Match recorded names to face groups by any identifier saved for that person in the record. Treat linked face groups as one person: their photos are combined for reach. If a recorded face group no longer appears in step 3's results, list it and ask the user to identify the person again; never apply a saved name to a different face group.

Before reporting, check that the tier counts add up to the number of files scored; if they do not, recount. Copy status protects against losing a single file, such as an accidental deletion or a corrupted file. It does not protect against losing the NAS itself, so the report also says how many items exist only on this NAS.

Show the user, in plain words:

1. The headline: the share of the archive that exists only once. If only some folders were audited, say which, and that the share covers those folders only.
2. The 25 most urgent Critical and High items, each with its tier, its flags in plain words, and the suggested action, with a one-line key: Rescue means make a safe copy; Ask means put it on the interview card. When 5 or more of them share a folder and a tier, show them as one line for that folder with a count, and offer to expand it. If there are more items, say how many and offer to show them.
3. Counts of Watch and OK items, with how many OK items are still single copies (no warning signs, but no copy either); the total size of all Critical and High items that are only copies; how many items exist only on this NAS; and the number of empty or placeholder files, which are not scored.
4. Coverage: files scanned, skipped and unreadable; how step 3 results were joined; any photos left unmatched, listed rather than guessed; any backup location that could not be reached, with a note that copy status may be understated.
5. If face recognition was unavailable, a clear note that knowledge risk could not be assessed. If face recognition ran but found fewer than one unknown or named group for every 50 scans, suggest the scanning tips in [references/setup-and-testing.md](setup-and-testing.md), since faded or small faces often go undetected.
6. If an earlier report exists, before-and-after counts for each tier.

Offer to save this report as described in Saving the Skill's files in SKILL.md, then offer the two actions.

Empty and partial results:

- Repeat the experts' coverage counts in the report.
- If there are no Critical or High items, say so and show the Watch and OK counts. Never say the archive is safe: add that a copy on the same NAS is not an off-site backup, and recommend keeping an off-site copy.
- If step 3 failed or face recognition was unavailable, still deliver the file-risk report and say that knowledge risk could not be assessed.

Next: for Rescue, load [references/step-5-rescue.md](step-5-rescue.md); for Ask, load [references/step-6-ask.md](step-6-ask.md).
