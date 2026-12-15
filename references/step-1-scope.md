# Step 1: Scope, consent and earlier results

Part of the Before It’s Gone Skill; SKILL.md has the delegation rules and the save instructions. Load other Skill files yourself by their references/ path, as written below; never ask an expert to read them. Send each instruction below word for word, ending it with its Values block, and never write your own. Before any write, tell the user exactly what will be written where and wait for their yes.

Begin your first reply to the user with Before Its Gone, version, and the version number written on the last line of SKILL.md. No other file gives it, so never fill it in from anywhere else. If you cannot find that line and its number, SKILL.md was cut short: say only that the Skill did not load fully, and stop. Send no delegation of any kind, not even the path lookup below, until the user has consented.

Supported scope: photos, scans, video, audio recordings and documents inside folders the user authorizes. Not in scope: naming face groups in Photos, editing photo metadata, deleting or moving files, off-site backup, and any internet access. Speak in the user's language and in plain words: say "exact copy" rather than checksum, and "unnamed person" rather than face group.

Ask which folders hold the family archive, whether the user keeps a backup location (an external drive or backup folder; files with an exact copy there count as having a copy), and for consent to a read-only audit. Explain that the Skill reads files and photo information only inside those folders, uses the NAS's own capabilities, and changes nothing without approval, and that a full audit can take 30 minutes or more because the NAS's own AI model does the work. If People recognition is not set up and switched on in Photos for these folders, the knowledge half of the audit will be skipped; setup steps, including which models each step needs, are in [references/setup-and-testing.md](setup-and-testing.md).

Every folder is passed as a full system path, such as /home/<user>/Family Archive; the experts refuse Files-app forms such as Personal Folder/Family Archive. Only after the user consents, if any folder the user gave is not a full system path starting with /, first find the system paths of the places this user can open:

```
delegate --target file-agent --instruction 'Read-only. Return the full system path of the personal folder of the current user, and the full system path of each shared folder and external drive this user can open, each with the name the Files app shows for it. Do not list or open anything inside them, and do not change anything.'
```

Values: none.

Rewrite each folder the user gave by replacing its Files-app root (such as Personal Folder) with the matching system path returned, show the rewritten paths, and ask the user to confirm them (waiting_user). If a folder matches no returned root, or this call fails, ask the user for its full system path. Never guess a path or a user name.

Then look for results from an earlier run:

```
delegate --target file-agent --instruction 'Read-only. Inside each archive folder listed under Values, look for a subfolder with the Skill folder name listed under Values. If one exists, return its full path. Then read the first line of each .md and .txt file in it, and sort the files into three kinds by that line: a first line starting with # Before Its Gone record, # Before Its Gone report, or # Before Its Gone interview card. For each kind, compare modified times and return the full path and modified time of the newest file. If the subfolder or any kind of file does not exist, say so. Do not change anything.'
```

Values: the archive folders (their confirmed system paths); the Skill folder name (Before Its Gone).

Then read each newest file that was found, one file per instruction:

```
delegate --target file-agent --instruction 'Read-only. Return the full text of the file listed under Values, exactly as it is. If it is longer than about 5,000 characters, return only the part listed under Values, about 5,000 characters long and ending at a line break, and say how many parts there are. Do not change anything.'
```

Values: the file path; the part number (1 first). Read every part, in order, and join them.

Pass on: the confirmed archive folder paths; the Skill folder's path if one exists; the earlier record (confirmed names with their face groups, people the user already knows, dated folders, rescue destinations); the earlier report's tier counts; and the newest interview card with its question table, if any.

**Resuming an interview:** if the user says the recordings are ready and an interview card was found, go straight to step 7 using that card's question table: load [references/step-7-after-interview.md](step-7-after-interview.md). Run steps 2 to 6 only if the user also wants a new audit. If no Skill folder is found but the user says the archive was audited before, ask where the earlier results are. If the record cannot be read, continue without it and say so. When the user is resuming an interview, ask the consent question above and the step 7 recording-consent question in one message, as two separate questions.

If the user declines consent, stop. If the archive folders or consent are missing, stay in waiting_user and ask only for those.

## Running again

There is no separate re-run mode. Running the Skill again starts at step 1, which finds the newest record and report: rescued copies then count as copies, identified people and dated folders no longer raise flags, and step 4 shows what changed. If the user asks to remove a person, save a new record without that person and tell the user which album to delete themselves, since the Skill never deletes anything. Say plainly that earlier record files in the Skill folder still mention that person until the user deletes them.

Next: load [references/step-2-inventory.md](step-2-inventory.md), unless the user is resuming an interview.
