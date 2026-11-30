================================================================================
REAPER-Notator — Optional Reaticulate Userbanks (Manual Opt-In)
================================================================================

This folder contains optional, standalone Reaticulate articulation banks
(`.reabank`) shared as ready-to-use reference templates.

NOTE: These files are NOT automatically loaded or linked into REAPER-Notator
or Reaticulate. You stay in full control of which banks you add to your setup.

--------------------------------------------------------------------------------
How to Use a Bank in Reaticulate & REAPER-Notator
--------------------------------------------------------------------------------
1. Open the desired `.reabank` file in any plain-text editor (Notepad, VS Code,
   etc.) and copy its full contents.
2. In REAPER, open Reaticulate -> click the gear/pencil icon -> "Edit in
   external editor" (this opens your personal `Reaticulate.reabank` located in
   REAPER's `Data/` resource folder, e.g. `REAPER/Data/Reaticulate.reabank`).
3. Paste the copied bank block at the end of your `Reaticulate.reabank` and
   save the file.
4. Click "Reload" in Reaticulate (and refresh/re-open the Bank Picker in
   REAPER-Notator if it is currently open).
5. Assign the new bank to your instrument track.

--------------------------------------------------------------------------------
Keyswitch Octave Reference (Spitfire Audio Player)
--------------------------------------------------------------------------------
All keyswitch outputs use standard MIDI note numbers (`o=note:0`, `o=note:1`,
etc.), which are 100% independent of your DAW's octave display offset:
  - Middle C = C4 (MIDI 60):  MIDI 0 = C-1, MIDI 1 = C#-1, ..., MIDI 12 = C0
  - Middle C = C3 (MIDI 60):  MIDI 0 = C-2, MIDI 1 = C#-2, ..., MIDI 12 = C-1

Single-technique percussion patches map all hits directly across the keyboard
without keyswitches.

--------------------------------------------------------------------------------
Included Libraries
--------------------------------------------------------------------------------
SpitfireAudio/AbbeyRoad Orchestra/Core/
  - Strings/                      (5 banks: 1st Violins, 2nd Violins, Violas, Cellos, Basses)
  - Woodwinds/                    (4 banks: Flutes, Oboes, Clarinets, Bassoons)
  - Percussion/Low Percussions/   (13 banks)
  - Percussion/High Percussions/  (18 banks)
  - Percussion/Metal Percussions/ (18 banks)

SpitfireAudio/AbbeyRoad One/
  - Brass/                        (2 banks: Thematic Trumpets, Thematic Horns)

  Total: 60 standalone .reabank files
