**Graviton Librarian: a free browser tool for managing M1 and M2 backups**

I built a small tool for organising Luminite Graviton backups (.bak), for both the M1 and the M2: rename, reorder and copy presets, edit messages (CC, PC, Tempo / Tap Tempo, Expression CC on the M2), bulk-edit messages across presets, edit songs (including BPM and startup preset) and setlists, rename channels and change their colours, and pull items from another backup of the same model.

- Runs entirely in your browser. Nothing is uploaded anywhere.
- Auto-detects M1 or M2 (or pick the model yourself).
- Only the slots you edit are rewritten; every other byte stays as it was, and the tool refuses to save otherwise.
- Optional Get from device / Send to device over the unit's Wi-Fi mode (works from a downloaded copy of the page, not from the https website).
- Free and open source (MIT). Unofficial, not affiliated with Luminite.

Tested on a real M1 (firmware 5.2.6) and a real M2 (firmware 5.4.0). SysEx slots are untested. Keep your original backup and try changes on a spare slot first.

Link: https://szecs.github.io/graviton-librarian/

Feedback and bug reports welcome, especially from other firmware versions.
