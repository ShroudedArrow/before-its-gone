# Format tiers

Format tiers follow the high, medium and low confidence ratings published in the Recollection Wisconsin digitization toolkit (adapted from University of Washington Libraries guidance, citing the Library of Congress Recommended Formats Statement). Rows marked "added" extend that list.

Only **Low** formats and formats UGREEN Photos cannot preview raise the at-risk format flag. Medium and High tiers are reported for information only.

| Tier | Media | Formats and extensions | Basis |
| --- | --- | --- | --- |
| Low | Audio | Windows Media Audio .wma; RealAudio .ra .rm .ram; protected AAC .m4p | Recollection Wisconsin |
| Low | Video | RealVideo .rv; protected MPEG-4 .m4p | Recollection Wisconsin |
| Low | Image | generic camera RAW .raw; Photoshop .psd | Recollection Wisconsin |
| Low | Image | camera RAW types outside UGREEN's Photos list: Canon .crw, Kodak .dcr and .kdc, Epson .erf, Minolta .mrw, Nikon .nrw, Olympus .orf, Pentax .pef, Sony .srf, Samsung .srw, Sigma .x3f | Added: outside the RAW formats UGREEN lists for Photos (CR2, CR3, NEF, ARW, RAF, RW2, DNG) |
| Low | Document | Microsoft Works .wps; WordPerfect .wpd | Added: few current programs open them; flagged until a real NAS test shows otherwise |
| Medium | Image | compressed TIFF; GIF; BMP; lossless JPEG 2000 | Recollection Wisconsin |
| Medium | Audio | MP3; AAC .aac .m4a; MIDI; FLAC | Recollection Wisconsin |
| Medium | Video | Windows Media Video .wmv; MPEG-2 or MPEG-4 wrapped in AVI or MOV | Recollection Wisconsin |
| High | All | uncompressed TIFF; PNG; PDF/A; WAV; AIFF; MPEG-4 AVC .mp4 | Recollection Wisconsin |
| Not rated | Image | JPEG; HEIC and HEIF | Not in the source table; widely supported and previewable in UGREEN Photos |

## Detection rules

- Classify by file extension first. When the container or codec is known, use it to confirm or correct the extension.
- If the extension and the detected container disagree, report both and use the detected container.
- When compression of a TIFF cannot be determined, treat it as High and say so.
- The report states, per listed file, whether the tier came from the extension or from the detected container.

## Previewable in UGREEN Photos

UGREEN lists these as supported in Photos: JPEG, PNG, GIF, BMP, WebP, HEIC and HEIF images; CR2, CR3, NEF, ARW, RAF, RW2 and DNG camera files; MP4, MOV, AVI, MKV, WebM and MPG video. UGREEN's list says "including", so it may not be complete.

- Treat camera RAW formats not on that list as not previewable.
- Never flag TIFF as not previewable. TIFF is a high-confidence preservation format and the usual format for scans; it is missing from UGREEN's list but may still be supported.
- For any other image format, flag it as not previewable only after confirming on the NAS that Photos cannot show it.
