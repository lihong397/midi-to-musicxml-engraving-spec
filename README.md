# MIDI Format 0/1 to MusicXML 3.1 & Guitar TAB Engraving Guide

Open technical documentation covering deterministic conversion between Standard MIDI (`.mid` / `.midi`), MusicXML 3.1 (`score-partwise`, `.musicxml` / `.xml`), compressed `.mxl` archives, and standard 6-string Guitar TAB (`E–A–D–G–B–E`).

## 1. Track Separation & Channel 10 Percussion Handling
- Standard MIDI Format 1 stores independent instrument tracks; Channel 10 is reserved for General MIDI percussion.
- For piano Grand Staff engraving, percussion tracks should be excluded from melodic staves while retained during offline audio rendering.

## 2. Ghost-Note Cleanup & Metric Beaming
- Remove sub-32nd accidental trigger events ("ghost notes") and merge overlapping same-pitch note spans.
- Decompose any note crossing a barline or half-bar boundary into tied rhythmic values before writing `<tie type="start"/>` / `<tie type="stop"/>` in MusicXML 3.1 so desktop editors (MuseScore, Dorico, Finale, Sibelius) import cleanly.

## 3. Compressed .MXL Archive Extraction
- `.mxl` files are standard ZIP containers holding `META-INF/container.xml` pointing to the root `.musicxml` score file.

## Interactive Browser Reference Implementation
Test all specifications locally with zero server uploads (works offline in Airplane Mode) using the [ClefKit MIDI to Sheet Music & MusicXML 3.1 Converter](https://midieditoronline.com/midi-to-sheet-music?utm_source=readthedocs.io).
