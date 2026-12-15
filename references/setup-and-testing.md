# Setup, testing and removal

## Setup

1. Put the family archive in one or more folders on the NAS. You can name them as the Files app shows them; the Skill looks up the matching system paths, such as /home/<user>/Family Archive, and asks you to confirm them. Uploading through the browser skips empty folders, so create an empty folder such as Interview in Files instead.
2. For the knowledge half of the audit, set up the AI models in two places. In Model Manager, models start as Not configured: configure the ones below. Then open Photos, Settings, AI settings, switch them on, and add the archive folders to the folders Photos scans. Indexing a large archive can take hours; the file half of the audit works without it.

   | Model | Needed for |
   | --- | --- |
   | People recognition | Face groups (step 3) and the albums (steps 6 and 7) |
   | Text recognition | Reading captions and the backs of prints (step 3c) |
   | Speech recognition | Transcribing voice memos (steps 5 and 7) |
   | Image recognition | Content search; whether step 3c's search for two people together needs it is to be settled by test P4 |

   If a step reports model_disabled or Not configured, the Skill tells you which model to turn on instead of reporting an empty result.
3. Optional: connect an external drive or create a backup folder to use as a rescue destination, and know its path.
4. Optional: for fully local processing, keep Uliya set to its on-device model rather than a cloud model. On the first test NAS (local model, GPU acceleration off), a run over 58 files took about 35 minutes, so allow 30 minutes or more.

On its first save, the Skill creates a folder named Before Its Gone inside the first archive folder, after asking. Nothing else is installed or configured. The Skill uses only the NAS's built-in capabilities and makes no network requests of its own.

## Better face groups from old prints

Photos can only group faces it can see. For old prints, a few habits make a large difference:

- Scan each print on its own, not a whole album page at once.
- Scan small prints at 600 dpi or more, so faces are large enough to detect.
- Keep the glass clean and avoid glare from glossy prints.
- Straighten and crop each scan to the print's edge.
- Scan the back of any print that has writing on it, saved next to the front with the same name plus the word back, such as 1968-05 back.jpg. Step 3c reads that writing as a possible name or date.
- If Photos puts one person into two groups, for example as a child and as an adult, the family can confirm it in step 3c or the interview, and then merge the groups in Photos itself.

## Quick test (about 15 minutes, plus indexing time)

1. Create a folder named Test Archive with about 20 files: a few photos of the same unnamed person (at least 3), two photos with no capture date, one file copied into two subfolders, one .wma audio clip and one .bmp image.
2. Add Test Archive to Photos and wait for face groups to appear.
3. Ask: "What in Test Archive could be lost?" When asked which unnamed people you recognize, mark none, so the test person stays unknown. Expect: the .wma clip listed as High, the photos of the unnamed person flagged for unknown people, and no Critical or High listing for the copied file or the .bmp image (ask to see the OK items to confirm both are there).
4. Rescue two items to a second folder and approve. Expect: the Skill reports, for each file, that the copy's checksum matches the original's.
5. Ask for the interview card, then record two short voice memos answering the first two questions, each starting with its question number, and say where they are. You can close the chat first and come back later. Expect: a proposed mapping to confirm, then an album named for the person.
6. Repeat the audit request from step 3. Expect: rescued items now show as having a copy and the named person no longer counts as unknown.

## Removal

Removing the Skill changes nothing in the archive: the Skill never moves, renames or deletes original files. To remove everything it created, delete the Before Its Gone folder inside the archive, the albums it created (those named Before Its Gone with a date and question number, and the per-person albums), and any rescue copies you no longer want.
