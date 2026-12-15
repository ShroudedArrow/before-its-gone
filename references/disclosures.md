# Disclosures

## Third-party components

None. The package contains only original Markdown text: SKILL.md and the files in references/. It includes no code, libraries, models, datasets, images or other third-party material.

## Development tools

- UGREEN Uliya Skill Kit 0.7.3 and 0.7.7 (provided by UGREEN for the hackathon): used to confirm supported capabilities against its capability catalog and to check the package with its static checker.

## AI tools used

- Claude (Anthropic): used to research supporting sources; to draft the workflow, the scoring rules and all Skill text and references within the requirements the entrant set; and to review and test the package against the kit's rules, including simulated reviews and the code-graded simulations reported in [validation-plan.md](validation-plan.md), in which a model played the parent agent.

The entrant chose the concept from a set of candidates, merged two of them into this design, chose the track and the name, decided to enter solo, set the requirements the drafts had to meet, and reviewed, edited and approved the final text. The entrant is responsible for all content.

## Built during the hackathon

Everything in this package was created during the UGREEN Hackathon 2026 Round 1 submission period: the workflow, the risk-scoring rules, the format tiers, the interview card design and the validation plan. Later versions were revised during Round 2, including versions 1.2.0 to 1.2.11, which moved the step details into reference files and matched the instructions to the published capabilities after the first NAS session. No previously developed Skill or submission material was reused.

## External services and data flows

None. The Skill makes no network requests of its own, and it reads face groups that Photos has already computed (biometric data) without running any face analysis itself. All reading, transcription and writing go through the NAS's own capabilities, inside folders the user authorizes. Whether Uliya's own AI model runs on the NAS or in the cloud is set by the user in Uliya, not by this Skill; for fully local processing, the user keeps Uliya on its local model.

## Methodology sources (informational, not bundled)

- Smithsonian Institution Archives, "How to Do Oral History": interview practices used in the interview card.
- Recollection Wisconsin, "The Toolkit: File Formats" (adapted from University of Washington Libraries, citing the Library of Congress Recommended Formats Statement): basis for the format tiers.
- UGREEN, "UGREEN NAS Photos: Back Up, Organize, and Import": the list of formats UGREEN Photos supports, and UGREEN's own guidance that the NAS should not be the only copy of irreplaceable photos.
