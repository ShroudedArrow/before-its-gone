# Step 3c: Clues to who people are (recommended)

Part of the Before It’s Gone Skill; SKILL.md has the delegation rules and the save instructions. Load other Skill files yourself by their references/ path, as written below; never ask an expert to read them. Send each instruction below word for word, ending it with its Values block, and never write your own. Before any write, tell the user exactly what will be written where and wait for their yes.

Some unknown people can be identified without an interview, and Photos sometimes splits one person into two groups, for example as a child and as an adult. This step looks for clues in text, file names, dates and company, never in faces: the Skill does not compare faces itself. Skip this step if face recognition was unavailable or no unknown groups remain after step 3b.

First gather evidence about the largest unknown groups:

```
delegate --target photo-agent --instruction 'Read-only. For each face group listed under Values, return the earliest and latest capture date of its photos in the archive folders listed under Values (dates taken recorded in each file, never dates that Photos filled in), the folders those photos are in, and which other face groups, named or not, appear in any of the same photos. Then, for each pair of listed face groups, search those folders for photos that show both groups together, requiring both in the same photo, and return how many there are. Do not create, rename or change anything.'
```

Values: up to 8 face groups not recognized in step 3b, largest first; the archive folders.

Then read text written on their photos:

```
delegate --target photo-agent --instruction 'Read-only. Read the text visible in each photo listed under Values and return any short handwritten or printed caption, such as a name, a place or a date, with the photo path; say no text when there is none. For each listed photo, also look in the same folder for a file whose name is the same apart from ending in back, verso or reverse, read its text the same way, and return it with that file path. Return only caption text, never other text such as addresses or numbers on documents. Do not create, rename or change anything.'
```

Values: up to 5 photos from each face group in the previous call, scans first, then the oldest, at most 40 photos.

Reading captions needs Text recognition switched on in Photos. If either result says model_disabled, Not configured or that a model is off, that kind of clue is unavailable, not empty: name the model (Text recognition for captions; for the search for two groups together, whatever model the result names) and continue with the other clues.

The parent then assembles three kinds of clue:

- **Possibly the same person:** a pair of groups that never appear in the same photo, whose date ranges do not overlap (or where one group has no usable dates), and that share at least one companion group, named or not. A shared folder can stand in for a shared companion only when both groups have usable dates that do not overlap, and only the folder that directly holds the photos counts: two folders under the same parent, such as Camera/2001-2004 and Camera/2010-2012, are not a shared folder. For each pair you suggest, name the companion group or the folder they share; if you cannot name one, do not suggest the pair. Dates of scans are scan dates, so for this test a group whose photos are all scans has no usable dates. Suggest at most 3 pairs, the largest first. A pair seen together even once is never suggested.
- **Written names:** captions from the step above, quoted exactly.
- **Names in file and folder names:** split every file and folder name in the path into words at spaces, underscores, hyphens and dots, so Lin_lake_01.jpg gives Lin, lake, 01 and jpg. A word that appears in the names of at least half of a group's photos, and in at least 2 of them, is a possible name, ignoring words such as scan, img, photo, album, family, archive, back, front, copy, edit, file extensions, numbers, months and years, and common place or object words such as lake, beach or party. Prefer words written with a capital letter, as names usually are.

Show the clues as suggestions (waiting_user), each with its evidence, and ask the user to confirm, correct, or leave it for the interview. A confirmed name makes that group a named person in the record, with the clue as the name's source, and clears its unknown-people flag. A confirmed pair links both groups to one person in the record, with both identifiers kept; tell the user they can merge the two groups in Photos themselves, since the Skill never merges or renames groups. Clues left for the interview become questions on the card. Offer to save the record now, as described in Saving the Skill's files in SKILL.md. Nothing is applied from an unconfirmed clue.

Next: load [references/step-4-report.md](step-4-report.md).
