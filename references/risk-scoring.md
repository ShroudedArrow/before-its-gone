# Risk scoring

Every file in the confirmed archive folders gets up to four yes/no flags, combined from simple marks the experts report as they read each file. Its copy status then decides how urgent those flags are. Flags are counted, not weighted, so scoring never needs more than counting to four.

## Flags

| Flag | Yes when | Comes from |
| --- | --- | --- |
| At-risk format | The file is in a low-confidence format, or in a camera RAW type UGREEN Photos cannot preview (see [references/format-tiers.md](format-tiers.md)) | The file-agent's at-risk format mark, from the explicit list in step-2-inventory.md |
| Unknown people (photos only) | The photo shows an unnamed face group that appears in at least 3 photos in the archive folders and that the user did not recognize in step 3b, whether or not the photo has a date | The photo-agent's kept face group mark, and the user's step 3b answers |
| No date (photos only) | The photo has no capture date in its own metadata (a date Photos filled in from the file's modified time does not count), and the family has not dated its folder in a saved record | The photo-agent's no capture date mark, and the saved record |
| Old | Any one of four marks is yes: the file was last modified before 2000; a folder or file name contains the whole word scan or scans; the photo was captured before 2000; or its metadata names a scanner. Never judged from a name such as tape-1 | The file-agent's old file and scan name marks, and the photo-agent's captured before 2000 and scanner marks |

The 3-photo threshold for unknown people filters out passing strangers, who usually appear in a single photo.

## What is scored

Every photo, video, audio recording and document in the archive folders, except the Skill folder (Before Its Gone), any rescue destination inside the archive folders, hidden and system folders (names starting with a dot, @ or #, recycle bins, snapshot folders, thumbnail caches) and symbolic links. Zero-byte files and cloud placeholder files are listed as empty and not scored.

## Linked files

Files in the same folder that share a name before the extension form one set: a photo and its Live Photo video, a RAW file and its JPEG, or any file and its .xmp or .aae sidecar. A set takes the tier of its most at-risk member, sidecars are never listed alone, and the whole set is rescued together so that edits and pairings survive.

## Copy status

A file is **only copy** unless a file with identical content exists elsewhere in the archive folders, in the backup location the user named, or in an earlier rescue destination. When only some folders are audited, the others are still searched for copies. Identical means the same size and the same SHA-256 checksum. Copy status is not a flag: most home archives hold one copy of nearly everything, so counting it would push almost every file into Critical.

Copy status protects against losing a single file (an accidental deletion or a corrupted file), not against losing the NAS itself. A copy elsewhere on the same NAS still counts, so the report also says how many items exist only on this NAS and recommends an off-site copy.

**Dates of scans:** a scan's capture date is usually the date it was scanned, not when the photo was taken. For scoring, a scan that has a capture date counts as dated, so it does not raise the No date flag; only photos with no capture date at all do. Scans always count as Old. A scan's capture date is never quoted as the date the photo was taken.

## Tiers

Count the flags, then apply exactly one rule:

- Only copy: no flags is OK; 1 flag is High; 2, 3 or 4 flags are Critical.
- Has a copy: no flags or 1 flag is OK; 2 flags are Watch; 3 or 4 flags are High.

An only copy with two warning signs is always Critical; a file with no flags is always OK.

## Report rules

- Open with the share of files in the archive folders that are only copies. If the user audited only some folders, name them and say the share covers those folders only.
- List the 25 most urgent items, Critical first, then High. Within a tier, list items with unknown people first, then by most flags, then oldest first. If more remain, say how many and offer to show them.
- When 5 or more listed items share a folder and a tier, show them as one line for that folder, with the count and the flags they share, and offer to expand it.
- Show the total size of all Critical and High only copies: the space a rescue needs.
- Show Watch and OK only as counts, and say how many OK items are still single copies: no warning sign, but no copy either, so they are an optional extra in a rescue.
- Use plain words: a flag is a warning sign; an only copy is a file with no exact copy anywhere the Skill looked; Rescue means make a safe copy; Ask means put it on the interview card.
- Each listed item shows its path, tier, flags in plain words, and suggested action: **Rescue** for only copies, **Ask** for unknown people or no date, or both.

## Reach, for ordering interview questions

Face groups the user recognized in step 3b or named from a clue in step 3c raise no unknown-people flag. Face groups linked as one person in step 3c or the interview are treated as one person: their photos are combined. Each remaining unnamed face group the user did not recognize gets a reach: the number of Critical and High photos it appears in, which is how many at-risk photos one answer about that person would cover. Ties are broken by its total number of photos. Face questions on the interview card are ordered by reach, highest first.

For dating questions, group undated photos by folder. The two folders with the most undated Critical and High photos become dating questions.

## Re-runs

On the next run:

- a rescued file has a copy, so it moves to the has-a-copy row;
- a face group the family identified no longer counts as unknown people;
- a folder the family dated no longer counts as no date.

When an earlier report exists, show before-and-after counts for each tier.

## Joining photo results to files

Join unnamed face groups and undated photos to inventory rows by full file path. If the paths differ only in their leading part, join by the path relative to the archive folder, then by file name plus size. Report which method was used, list every match made by file name plus size so the user can check it (if such a match fits more than one file, treat the photo as unmatched), and list any photo that still has no match instead of guessing.

Short scoring examples are in [references/worked-example.md](worked-example.md).
