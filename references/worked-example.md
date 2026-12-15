# Worked example

This is an illustrative run on the planned 58-file validation archive (see [validation-plan.md](validation-plan.md)). It was produced by applying this Skill's rules by hand. It is not output from a NAS run; sizes and times are examples.

## The archive

| Folder | Contents | Notes |
| --- | --- | --- |
| Scans/Album 1968 | 14 scans | An unnamed person (A) appears in all 14; 6 of them also have an exact copy in Shared/Reunion, so A's face group holds 20 photos |
| Scans/Album 1975 | 10 scans | An unnamed person (B) appears in 6; 8 scans have no capture date |
| Scans/Loose | 6 scans | An unnamed person (C) appears in 2, below the 3-photo threshold |
| Shared/Reunion | 6 scans | Exact copies of 6 Album 1968 scans |
| Recordings | 3 voice recordings in .wma | Only copies |
| Projects | 1 Photoshop .psd file | Only copy |
| Misc | 4 files in .bmp, .gif and .wmv | Medium-confidence formats, which raise no flag |
| Letters | 4 PDF files | High-confidence format |
| Phone/2023 | 10 phone photos | Each has a copy in the user's backup folder on the same NAS |

## Step 3b: people the user already knows

The user is shown the two unnamed groups, A (20 photos) and B (6), and recognizes neither, so both stay unknown. (Person C, in only 2 photos, is below the threshold and is not shown.)

## Step 3c: clues to who people are

No captions are written on the scans and no names appear in the file names. A and B never appear in the same photo, but they share no companion, and their dates are scan dates, so a shared folder would not count either; they are not suggested as the same person. Both go to the interview unchanged.

## Step 4: the report

```markdown
# Before Its Gone report, 2026-11-20
Archive folders: Family Archive
Headline: 62% of the archive exists only once (36 of 58 files). All 58 exist only on this NAS.
Tier counts: Critical 17, High 11, Watch 12, OK 18
Only copies at Critical or High: 28 files, about 0.9 GB
Coverage: 58 scanned, 0 skipped, 0 unreadable; photos joined by full path; 0 unmatched

| Tier | Item | Why | Action |
| --- | --- | --- | --- |
| Critical | Scans/Album 1968: 8 photos | unnamed person seen in 20 photos; old scans; only copies | Rescue, Ask |
| Critical | Scans/Album 1975: 9 photos | 6 show an unnamed person; 8 have no date; old scans; only copies | Rescue, Ask |
| High | Scans/Loose: 6 photos | old scans; only copies | Rescue |
| High | Scans/Album 1975/1975-10.tif | old scan; only copy | Rescue |
| High | Recordings/tape-1.wma | fragile format (Windows Media Audio); only copy | Rescue |
| High | Recordings/tape-2.wma | fragile format (Windows Media Audio); only copy | Rescue |
| High | Recordings/tape-3.wma | fragile format (Windows Media Audio); only copy | Rescue |
| High | Projects/family-tree.psd | fragile format (Photoshop); only copy | Rescue |

Watch: 12 photos that already have an exact copy. OK: 18, of which 8 (the Misc files and the Letters) are still single copies.
The three .wma tapes can also be transcribed, so their words survive even if the format does not.
This report does not mean the archive is safe; copies on the same NAS are not an off-site backup.
```

Person C is not flagged as unknown people, because C appears in only 2 photos. TIFF scans are never flagged as an at-risk format.

How the numbers follow from the rules:

| Group | Files | Flags | Copy status | Tier |
| --- | --- | --- | --- | --- |
| Album 1968 scans showing A, no copy | 8 | unknown people, old | only copy | Critical |
| Album 1968 scans showing A, copied to Shared/Reunion | 6 | unknown people, old | has a copy | Watch |
| Shared/Reunion copies of those 6 | 6 | unknown people, old | has a copy | Watch |
| Album 1975 scans showing B | 6 | unknown people, old, and no date for 5 | only copy | Critical |
| Album 1975 undated scans without B | 3 | no date, old | only copy | Critical |
| Album 1975 dated scan without B | 1 | old | only copy | High |
| Loose scans (C in 2) | 6 | old | only copy | High |
| .wma recordings | 3 | at-risk format | only copy | High |
| .psd file | 1 | at-risk format | only copy | High |
| .bmp, .gif, .wmv files | 4 | none (medium formats raise no flag) | only copy | OK |
| Letters (PDF) | 4 | none | only copy | OK |
| Phone/2023 photos | 10 | none | has a copy | OK |

Totals: Critical 8 + 6 + 3 = 17; High 1 + 6 + 3 + 1 = 11; Watch 6 + 6 = 12; OK 4 + 4 + 10 = 18; together 58. Only copies: 8 + 6 + 3 + 1 + 6 + 3 + 1 + 4 + 4 = 36 of 58, which is 62%.

## Step 6: the interview card

Reach (Critical and High photos combined): person A appears in 8 and person B in 6, all of them Critical, so the two answers about A and B resolve the unknown-person flag on 8 + 6 = 14 Critical photos. Those photos remain only copies until they are rescued too. Album 1975 holds the most undated at-risk photos (8). The albums are created first, so the card can name them.

```markdown
# Before Its Gone interview card, 2026-11-20

Before you start, read aloud: "I'd like to record our conversation so the family
can keep your stories with the photos. Is that all right with you?"
Then say your name, the narrator's name, the place and today's date.
Record each answer as its own voice memo, and start each memo by saying the
question number. Show 3 to 5 photos per question, one at a time. Any question
can be skipped.

Question 1. Let's start with the photos in the folder Album 1968.
Tell me about where the family lived around the time they were taken.

Question 2. This person appears in 20 photos, 14 of them in the folder
Album 1968; look at 1968-02.tif, 1968-05.tif and 1968-09.tif in the album
Before Its Gone 2026-11-20 Question 2. Who is this, and what do you remember about them?
How is the name written?

Question 3. These 6 photos are in the folder Album 1975. The same person appears
in all of them; look at 1975-01.tif, 1975-04.tif and 1975-07.tif in the album
Before Its Gone 2026-11-20 Question 3. Who is this, and what do you remember about them?
How is the name written?

Question 4. These 8 scans in the folder Album 1975 have no dates.
Roughly when were they taken, and where?

Question 5 (optional). Of everyone in these photos, who would you most like the
family to remember, and why?

To close: "Thank you. These stories mean a lot, and they'll stay with the
photos for the family."

## Question table
| Question | Asks about | Album |
| --- | --- | --- |
| 1 | warm-up: Scans/Album 1968 | none |
| 2 | face group A | Before Its Gone 2026-11-20 Question 2 |
| 3 | face group B | Before Its Gone 2026-11-20 Question 3 |
| 4 | dating: Scans/Album 1975 | none |
| 5 | reflective | none |
```

## Step 7: the proposed mapping

Two days later the user says the recordings are ready. Step 1 finds the card, so the Skill goes straight to step 7 using its question table. Five voice memos are found in Interview; copying them to the NAS gave memos 2 and 3 the same modified time, so the spoken question numbers decide the order. The user sees this and confirms or corrects it before anything is filed.

| Memo | Question | What the answer gives | Proposed entry | Note |
| --- | --- | --- | --- | --- |
| memo 1, says "Question 1" | 1 | Background about the family home | Transcript only | None |
| memo 2, says "Question 2" | 2 | "That's my brother Ray, R-A-Y" | Person A: Ray | User changes the label to Uncle Ray |
| memo 3, says "Question 3" | 3 | "Lin, Ray's wife" | Person B: Lin | User changes the label to Aunt Lin |
| memo 4, says "Question 4" | 4 | "Summer 1975, at Lake George" | Album 1975: summer 1975, Lake George | Flagged: background noise; user confirms |
| memo 5, says "Question 5" | 5 | Reflective answer | Transcript only | None |

After confirmation, and with approval, the Skill creates albums named Uncle Ray and Aunt Lin, each filtered by that person's face group, and saves a record with the names, face groups, albums, the date for Album 1975, the consent note and the transcripts. It then points out that the five memos are now among the most irreplaceable files in the archive.

## Running again

In this example the user rescued only the 17 Critical items (not the 11 High ones) to an external drive, filed the interview, and rescued the five memos too. The memos are in Family Archive/Interview, so the re-run scores 63 files:

| Tier | Before | After |
| --- | --- | --- |
| Critical | 17 | 0 |
| High | 11 | 11 |
| Watch | 12 | 0 |
| OK | 18 | 52 |
| Total | 58 | 63 |

Why each tier moved: the 17 rescued items now have a copy, leaving only their Old flag, so they become OK. The 12 Watch photos also become OK, because naming person A cleared their unknown-people flag. The five memos have a copy and no flags, so they are OK. The 11 High items were not rescued and stay High: the Loose scans, the .wma recordings, the .psd file and one dated Album 1975 scan, all still only copies. The report suggests rescuing them next.

## Short scoring examples

| Item | Flags | Copy status | Tier |
| --- | --- | --- | --- |
| Only scan of a 1960s wedding photo; two unnamed people seen in 9 photos; no date | unknown people, no date, old (3) | Only copy | Critical |
| 1998 Kodak .dcr camera file | at-risk format, old (2) | Only copy | Critical |
| 2004 voice memo in .wma | at-risk format (1) | Only copy | High |
| 1985 print scan; one unnamed person seen in 5 photos | unknown people, old (2) | Has a copy | Watch |
| 2021 photo with a stranger seen in 1 photo | none (0) | Only copy | OK |

## Baseline comparison on the same archive

| Tool | What it reports | What it misses |
| --- | --- | --- |
| Duplicate detection (any tool that looks for identical files) | 6 duplicate pairs | Which of the 36 files that exist only once matter most |
| Face grouping (any tool that groups faces) | 3 unnamed groups, not ranked by risk | Which person matters most, and that 2 answers resolve the unknown-person flag on 14 at-risk photos |
| A general chatbot | Only what the family uploads or describes by hand | Copy status, face groups and the archive as a whole, unless the family's photos and voices leave the NAS |
| Before It's Gone | 17 Critical and 11 High items; a 5-question card in which 2 answers resolve the unknown-person flag on 14 at-risk photos and 1 answer dates 8 | Formats the NAS cannot read |
