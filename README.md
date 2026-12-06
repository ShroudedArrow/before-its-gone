# Before It's Gone

A Uliya Skill for UGREEN AI NAS. It finds the family photos, scans and recordings most at risk of being lost (only one copy, a fragile format, or people nobody has named), makes verified rescue copies with your approval, and writes an interview card so an older relative can name unknown faces before that knowledge is gone.

Entry in the UGREEN Hackathon 2026 on AI NAS (Bring Memories to Life track), by Kealoha Comcowich.

## Version

- **Submitted package: 1.2.10** (`before-its-gone-1_2_10.zip`, under Releases). Passes the UGREEN Uliya Skill Kit 0.7.7 checker (catalog 2.2.0) with 0 errors and 0 warnings. Not yet run on the NAS.
- **The demo video shows version 1.1.0,** run on the assigned NAS on December 3, 2026. That test found that the NAS loaded only a preview of the 36 KB SKILL.md, so the Skill's steps never reached the model. Version 1.2.10 fixes this with a short SKILL.md that loads each step from its own reference file. Details are in the changelog.

## Install

In Uliya's chat on a UGREEN AI NAS, send:

> Please install 10147147/before-its-gone according to https://api.ugnas.com/api/system/install/ugreen-skillhub.md

Version 1.2.10 is published on UGREEN SkillHub.

## Requirements

UGREEN AI NAS with Uliya. In Photos, turn on People recognition (and Text recognition for written captions). See `references/setup-and-testing.md`.

## Privacy

The Skill makes no network requests of its own. It reads only folders you name, and every write needs your approval. Whether Uliya's model runs locally depends on your Uliya setting.
