# Before It's Gone

A Uliya Skill for UGREEN AI NAS. It finds the family photos, scans and recordings most at risk of being lost (only one copy, a fragile format, or people nobody has named), makes verified rescue copies with your approval, and writes an interview card so an older relative can name unknown faces before that knowledge is gone.

Entry in the UGREEN Hackathon 2026 on AI NAS (Bring Memories to Life track), by Kealoha Comcowich.

## Version

- **Current package: 1.2.11** (`before-its-gone-1_2_11.zip`, under Releases). It is version 1.2.10 with only its version number changed, at UGREEN's request. 1.2.10 passed the UGREEN Uliya Skill Kit checker with 0 errors and 0 warnings on Kit 0.7.7 (catalog 2.2.0) and Kit 0.8.0.
- **First NAS test, December 3, 2026 (version 1.1.0):** the NAS loaded only a preview of the 36 KB SKILL.md, so the Skill's steps never reached the model. Every capability the Skill uses worked when called directly. Version 1.2.0 onward fixes this with a short SKILL.md (under 7 KB) that loads each step from its own reference file. Details are in `CHANGELOG.md` and `references/validation-plan.md`.
- **Second NAS test, December 12, 2026 (version 1.2.10, as installed from SkillHub):** SKILL.md loaded in full. The Skill asked for consent before reading anything, found the system path of the archive itself, and asked for approval before writing. A rescue of 3 scans passed: after the user said yes, it copied each file, kept its folders, and matched every copy by SHA-256. The full audit did not yet match the expected results: the NAS model sent instructions to the expert agents without their folder values, and the photo side reported face recognition as unavailable. Planned fix: put one complete example delegation, values included, in SKILL.md for the model to copy.

## Install

In Uliya's chat on a UGREEN AI NAS, send:

> Please install 10147147/before-its-gone according to https://api.ugnas.com/api/system/install/ugreen-skillhub.md

This installs the latest version approved on SkillHub. On December 12, 2026 that was 1.2.10, which differs from 1.2.11 only in its version number.

## Requirements

UGREEN AI NAS with Uliya. In Photos, turn on People recognition (and Text recognition for written captions). See `references/setup-and-testing.md`.

## Privacy

The Skill makes no network requests of its own. It reads only folders you name, and every write needs your approval. Whether Uliya's model runs locally depends on your Uliya setting.

## Credits

Test photos are public-domain images courtesy of NASA, used as stand-ins for family photos.
