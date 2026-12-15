# Saved files

Everything the Skill writes, apart from rescue copies and albums, goes into one folder named **Before Its Gone** inside the first archive folder (the Skill folder). The name has no apostrophe, so a path the user types matches it exactly. The Skill folder is excluded from scoring. The file-agent creates the folder on the first save, after approval. Saved files are never overwritten: each name is its kind plus the date and time, such as record 2026-11-22 1530, and the NAS may add its own timestamp or change the name. So every saved file starts with a heading line that names its kind, and the Skill finds earlier files by that first line, reading the newest of each kind by modified time. On each run the Skill looks for this folder in every archive folder the user names. Anyone who can open the archive folder can read these files, so keep the archive folder private if the record holds sensitive family history.

| First line | Written in | Contents |
| --- | --- | --- |
| # Before Its Gone report, then the date | Step 4, if the user chooses to save | The report shown to the user, including tier counts |
| # Before Its Gone interview card, then the date | Step 6 | The interview card, ready to print or read from a tablet, ending with its question table |
| # Before Its Gone record, then the date | Step 3b, 3c, 5 or 7 | Everything confirmed so far, in the format below |
| # Before Its Gone transcript, then the recording's file name | Step 5, if the user chooses | The transcript of an at-risk recording, so its words survive |

Albums the Skill creates are named Before Its Gone, the card's date, then Question and its number, or carry the confirmed person's name; if a name is already taken, the date and time are added. Album names are visible to anyone who can open Photos on the NAS. Rescue copies go to the destination the user chooses, under a folder named after each archive folder.

The examples below use the 58-file archive from [references/worked-example.md](worked-example.md).

## Report format

```markdown
# Before Its Gone report, 2026-11-20
Archive folders: Family Archive
Headline: 62% of the archive exists only once (36 of 58 files). All 58 exist only on this NAS.
Tier counts: Critical 17, High 11, Watch 12, OK 18 (8 of them still single copies)
Coverage: 58 scanned, 0 skipped, 0 unreadable; photos joined by full path; 0 unmatched

| Tier | Item | Why | Action |
| --- | --- | --- | --- |
| Critical | Scans/Album 1968: 8 photos | unnamed person seen in 20 photos; old scans; only copies | Rescue, Ask |
```

## Interview card question table

The card starts with the line # Before Its Gone interview card, then its date, and ends with this table, so that answers recorded days later can be matched without rerunning the audit:

```markdown
## Question table
| Question | Asks about | Album |
| --- | --- | --- |
| 1 | warm-up: Scans/Album 1968 | none |
| 2 | face group (identifier) | Before Its Gone 2026-11-20 Question 2 |
| 3 | face group (identifier) | Before Its Gone 2026-11-20 Question 3 |
| 4 | dating: Scans/Album 1975 | none |
| 5 | reflective | none |
```

## Record format

The record is cumulative: each new record carries over everything in the previous one.

```markdown
# Before Its Gone record, 2026-11-22

## Rescue destinations
- Backup Drive/Before Its Gone rescue (2026-11-20, 17 files, all verified)

## People
| Name given | Face groups | Name source | Album | Question | Recording |
| --- | --- | --- | --- | --- | --- |
| Uncle Ray | face group identifier | interview | Uncle Ray | 2 | Interview/memo 2.m4a |
| Aunt Lin | two face group identifiers, linked as one person | caption on the back of 1975-03.tif, confirmed by the user | Aunt Lin | none | none |

## Known people (recognized by the user, not asked about)
| Face group | Name, if given |
| --- | --- |
| face group identifier | the user's son |

## Dated folders
| Folder | Date given | Question |
| --- | --- | --- |
| Family Archive/Scans/Album 1975 | summer 1975, Lake George | 4 |

## Albums
- Created: Uncle Ray; Aunt Lin; Before Its Gone 2026-11-20 Question 2; Before Its Gone 2026-11-20 Question 3
- Failed: none

## Consent
- 2026-11-22: the user confirmed that everyone recorded agreed, knowing answers are saved as text

## Transcripts
### Question 2
Full transcript text of the confirmed answer.
```

A person can have more than one face group identifier when step 3c or the interview linked two groups as the same person; any of them matches on a later run, so a merge made later in Photos keeps the name. Unconfirmed clues are never saved.

When reading an earlier record, use only the Rescue destinations, People, Known people and Dated folders sections. If the record cannot be parsed, continue without it and tell the user. Dates the family gives are stored as they said them, such as summer 1975; only file names use the YYYY-MM-DD format.

## Removing a person

If the user asks, the Skill saves a new record without that person's row and transcript, and tells the user which album to delete themselves, since the Skill never deletes anything. Earlier record files still contain the person until the user deletes them.
