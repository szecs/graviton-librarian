# Graviton Librarian (M1 + M2)

A browser tool to manage backups (`.bak`) of the **Luminite Graviton M2** and **M1** MIDI controllers. The model is detected automatically (or pick it in the *Model* menu).

> **M1 support** (firmware 5.2.6) is tested on a real M1: names, messages (PC / CC / Tempo), songs with BPM, setlists, channels, startup preset, header tempo, bulk edit, swapping, copying between backups and Get/Send to device. SysEx slots are untested. Tap Tempo and Expression CC are M2-only.

> **Firmware 5.6.x** (1,200 presets): backups store presets above 120 in extra 120-preset blocks after the standard tables. They appear on the *Presets 121+* tab (rename, messages, move/swap/copy within the tab). Only blocks that exist in the backup are shown, and songs/setlists still reference presets 1-120 only. Tested with firmware 5.6.9 backups from an M1; a restore of an edited extended preset is still to be confirmed on the device.

> **Firmware 5.7.x:** 5.7.0 backups can carry an extra block of songs 121-240; the tool keeps it byte-for-byte and edits songs 1-120 only. **5.7.2 backups end with an 8-byte checksum block** (`GCK1` + a 32-bit FNV-1a checksum, little-endian, of the bytes from 0x0e up to the size in the header). The tool checks it on load and recalculates it whenever it saves or sends a `.bak`, so edited files keep a valid checksum. The checksum was derived from one 5.7.2 backup; a restore of an edited 5.7.2 file is still to be confirmed on the device.

> **CC sliders:** on the M1, bit 7 of a CC message's number marks a slider on the unit (the value is the slider position). The editor shows this as a *Slider* checkbox.
Unofficial community project, not affiliated with Luminite.

## What it does
- Presets: rename, reorder, copy, clear; edit messages (CC, PC, Tap Tempo incl. enable/disable, Expression CC); bulk add and bulk edit across presets
- Songs and setlists: edit the preset/song lists, song BPM and startup preset; import a song with its presets from another backup
- Channels: names and colours; SysEx slots
- Shows where each preset is used ("1st Preset in <song>")
- Undo/redo, a change list, and a safety check: **only the slots you edit are rewritten**, every other byte is kept, and the tool refuses to save otherwise
- Optional: *Get from device* / *Send to device* over the unit's Wi-Fi mode (`graviton.local`)

## Use it
1. Open the website, or download `index.html` and open it in Chrome/Edge/Firefox.
2. **Open backup…** and pick your `.bak`. (Export one from the unit's web page, or use *Get from device*.)
3. Edit, then **Save backup** (the original is never overwritten) and import it to the unit, or use *Send to device*.

> *Get/Send to device* only work when the page is opened **as a local file** (browsers block https pages from reaching the unit's plain-http web server). The hosted version hides them.

## Privacy
Everything runs in your browser. Backups are never uploaded anywhere.

## Safety and status
- Keep your original backup and try changes on a spare backup slot first.
- Verified on firmware 5.4.0 (M2) and 5.2.6 / 5.6.2 (M1; a 5.6.2 restore with edited presets worked). The tool warns about other versions.
- Hardware-tested on the M2: restored backups with edited songs, messages (including Mute/Tuner), channels and the Tap Tempo flag. Setlists, imported songs and song options follow the decoded layout but have had less testing on the M2. Please report what works or breaks.

## Layout notes (for contributors)
`.bak` is 59204 bytes on the M2 (M1: 58240 on 5.2.6, 58708 on 5.6.2, plus the trailers described above for later firmware). 120-record tables: presets at 0x6e (81 bytes), SysEx at 0x2666 (79), songs at 0x4b6e (44), setlists at 0x600e (44). Preset: name at +2 (14 bytes), 16 messages of 4 bytes at +16, message count at +80. Message `[type, d1, d2, channel]`: `b0` CC, `c0` PC, `08` Tap Tempo (d1 = tempo, bit 7 = disabled), `0d` Expression CC. See the source for songs, setlists, channel table (0x84aa), song BPM (0xd654) and startup preset (0xd834) tables.

## Licence
MIT, see `LICENSE`. "Luminite", "Graviton", "M1" and "M2" belong to their owners.
