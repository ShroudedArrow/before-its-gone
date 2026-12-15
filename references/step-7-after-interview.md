# Step 7: After the interview (optional, creates albums and saves text)

Part of the Before It’s Gone Skill; SKILL.md has the delegation rules and the save instructions. Load other Skill files yourself by their references/ path, as written below; never ask an expert to read them. Send each instruction below word for word, ending it with its Values block, and never write your own. Before any write, tell the user exactly what will be written where and wait for their yes.

Ask for the folder holding the voice memos, and the main language spoken. If the user names a folder inside a confirmed archive folder, such as Family Archive/Interview, build its full path from that archive folder's confirmed system path, write that path out in your reply (such as /home/<user>/Family Archive/Interview), and ask the user to confirm it; otherwise resolve a Files-app path with the path lookup in [references/step-1-scope.md](step-1-scope.md). Transcription takes one language: English, Chinese, German, Japanese, or other for any other language; passages in a second language are kept as spoken and flagged. Ask the user, in one question, to confirm that everyone recorded agreed, including anyone on a phone or video call and a parent for anyone under 18, knowing that their answers will also be saved as text in the record. Without that confirmation, stop this step, keep everything already saved, and suggest typing the answers from notes instead.

First list the memos:

```
delegate --target file-agent --instruction 'Read-only. List the audio files in the folder listed under Values, with their full paths and modified times, oldest first. If the folder does not exist, say so plainly. Do not change anything.'
```

Values: the interview folder.

If the folder does not exist, say so; browser uploads skip empty folders, so a planned Interview folder may never have reached the NAS. Offer to create it with the Skill folder check instruction in SKILL.md, after the user's yes, then ask the user to put the memos in it and say when they are there. Transcription uses Speech recognition; if it reports model_disabled, Not configured or a model that is off, say which model to turn on and offer to type the answers instead.

Then transcribe them in that order, one memo per instruction, so each long transcript arrives in full:

```
delegate --target knowledge-agent --instruction 'Read-only. Transcribe the audio files listed under Values, in the order listed, in the language listed under Values, expecting one or two speakers. Keep any passage in another language as spoken and flag it. For each file return its path, the full transcript text and any quality warnings. If a file cannot be transcribed, report it by name and continue with the rest. Do not change anything.'
```

Values: the audio file; the main language.

If transcription is unavailable or a memo cannot be transcribed, offer the user the option to type that answer instead; typed answers go through the same confirmation.

The parent proposes a mapping from each recording to the question it answers, using the question table from the saved card, and from each answer to the name or date given. Memos are matched by the question number spoken at the start of each one; when no number is spoken, by the listed order, which file copying can scramble. If the number of memos differs from the number of questions, say so and ask which questions were skipped or answered twice. A single long recording is split where each answer appears to start. If the narrator says one face group shows more than one person, record each name; if one person appears as two face groups, including a same-person question answered yes, link both groups to that person in the record and tell the user they can merge them in Photos themselves. Show the proposed mapping with any low-quality answers flagged, and stay in waiting_user until the user confirms or corrects it. The user may leave out any name or answer. Nothing is filed from an unconfirmed mapping.

For each person the user confirms, mention that album names are visible to anyone who can open Photos on this NAS, then:

```
delegate --target photo-agent --instruction 'Create an album named with the name listed under Values, containing every photo that shows the face group listed under Values, limited to the archive folders listed under Values. Use that face group and those folders as the album condition; if the folders cannot be part of the condition, say so. No existing album may be changed: if an album with exactly that name already exists, name the new one with the date and time listed under Values added. Do not rename or label the face group. Request approval before creating the album. Return the album name used.'
```

Values: the confirmed name; the face group identifier; the archive folders; the local date and time.

If the photo-agent reports that a face group from the card no longer exists, for example because Photos re-indexed, list it, save the confirmed name in the record without an album, and offer to run step 3 again so the user can pick the person's current face group.

Then save the record, starting with its heading line, in the format given in [references/saved-files.md](saved-files.md), as described in Saving the Skill's files in SKILL.md. Carry over everything from the earlier record, list which albums were created and which failed, and note the recording consent and its date. Save the record even if some albums failed. Then point out that the voice memos and the record are now among the most irreplaceable files in the archive, and offer to rescue them as in step 5 ([references/step-5-rescue.md](step-5-rescue.md)).

Empty and partial results:

- If the interview folder holds no audio files, report no results in that folder and wait for the correct folder.
- If the user cancels the mapping confirmation, nothing is filed; the transcripts are shown but not saved.
- If recording consent is not confirmed, this step stops; the card, albums and earlier results stay as they are.
- If an album fails, the rest of the results stand; the record lists which albums failed.
