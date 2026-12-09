# REAPER Notator 4.1.2 (Exclusive Release)

[![License: Proprietary](https://img.shields.io/badge/License-Proprietary%20(All%20Rights%20Reserved)-red.svg)](LICENSE)
[![Version: 4.1.2](https://img.shields.io/badge/Version-4.1.2-gold.svg)](#)
[![REAPER](https://img.shields.io/badge/REAPER-v7.0+-orange.svg)](https://www.reaper.fm/)
[![ReaImGui](https://img.shields.io/badge/ReaImGui-v0.10%2B%20Required-brightgreen.svg)](https://github.com/cfillion/reaimgui)
[![Reaticulate](https://img.shields.io/badge/Reaticulate-Required-blueviolet.svg)](https://reaticulate.com/)

> **REAPER Notator 4.1.2** is a native, professional music notation, score editing, and engraving suite built directly for Cockos REAPER using ReaImGui and standard SMuFL vector glyphs.

> [!NOTE]
> **Platform Compatibility — Master Acoustic Studio (`Notator Acoustic Master` VST3):**
> - **REAPER Notator 4.1.2 (Score Editing, Engraving, Playback & Recording)** runs natively across **Windows, macOS, and Linux** (`REAPER v7.0+`, `ReaImGui v0.10+`, `Reaticulate`).
> - The built-in **Master Acoustic Studio (`Notator Acoustic Master` 64-bit VST3)** works **exclusively on Windows (x64) and macOS Universal2 (Intel & Apple Silicon)**. **Linux is not supported** (on Linux, the Mastering button in the Tools drawer is greyed out with the tooltip `"Linux not supported"`).

---

## What's New in v4.1.2

- **Major Performance Improvement (Synthesizer V Pro Bridge v21, Negative Delay JSFX v2.0 & Zero-Scan Playback), Instrument Name-Match Playable Ranges & Live Performance Profiler HUD (v4.1.2):**
  - **Major Performance Improvement:** Zero-Scan pure playback across Score Canvas, Piano Roll, Lyrics & Synthesizer V Pro Bridge (v21 playback pause guard), compact-queue `Notator_Articulation_Delay.jsfx` v2.0 & O(log K) playback timeline eliminating articulation-switch micro-stutters.
  - **Track-Name Match Instrument Playable Ranges:** Automatic instrument detection by REAPER track name (62 built-in orchestral, choir & guitar instruments + Custom Instruments in `data/instrument_ranges.json`) with optional Difficult (Yellow) & Unplayable (Red) warnings across Score Canvas & Piano Roll.
  - **Live Performance Profiler HUD:** Opt-in always-on-top HUD (**Settings → Performance**) showing live FPS, Notator Lua vs. REAPER/VSTi frame times (`ms`) and 3-second spike peaks (0% overhead when off).
  - **Important after updating:** Restart REAPER once to load the updated Negative Delay JSFX v2.0, and click **Update SynthV v2 Bridge Scripts** + **Scripts → Rescan** inside Synthesizer V Studio Pro 2.
- **Synthesizer V Studio 2 Pro Synchronization & SATB Voice-Assignment Hotfix (v4.1.1):** Fixed Synthesizer V Studio 2 Pro synchronization mechanics (Bridge v20) to prevent incorrect SATB voice assignments and keep MIDI items mirrored 1:1 per track.
- **Synthesizer V Studio 2 Pro Single-Instance SATB Choir Hub, Multi-Out Audio, Color-Coded Lyrics Panel, Audio Bounce & Lyric Lane Marquee Copy/Paste (v4.1 — Major Release):**
  - **Single-Instance SATB Choir Hub (`Bridge v18`) & 1-Click SATB Creator (`🎼 + Create SATB Choir`)**: Run entire multi-voice choirs inside **ONE** shared Synthesizer V Studio 2 Pro VST3i instance (shared AI Voicebank RAM, unified thread pool, Zero-ReRender 1:1 per-item clips, REAPER Mute/Solo → SynthV `TrackMixer` sync, crash-proof 1-click project migration, strict Elaine Gould **SATB** track sorting, Link/Unlink, and automatic missing-plugin guard).
  - **Optional Multi-Out Audio Routing (`🔊 Multi-Out Audio -> Choir Tracks`, up to 16 Stereo Pairs / 32ch)**: Automatically expands Hub channels, configures 1:1 VST3i output pins, disables Hub Master Send, and routes audio-only (`MIDI = None`, zero feedback loop) back onto each REAPER choir track for per-voice EQ, Reverb, Compressor, Pan & Volume! *(One-time setting in Synthesizer V Studio 2 Pro: **`Settings → Audio & MIDI → Plugin Channel Layout → Track Combined`**.)*
  - **Redesigned Color-Coded Collapsible Lyrics Panel (+15% Wider)**: 5 distinct color-coded collapsible sub-panels (*Amber* `Text & Notes`, *Royal Blue* `Lyric Lane`, *Deep Violet* `Synthesizer V Pro v2 Sync` [open by default], *Emerald Teal* `Single-Instance Choir Hub`, *Burnt Orange* `Bounce SynthV -> Audio`) with `▼`/`▶` Expand/Collapse All & persistent state.
  - **Bounce SynthV -> Audio & RAM/CPU Sleep/Wake Saver**: Single-item & batch exact-length stereo audio bouncing (Stereo Hub auto-solo & Multi-Out direct post-FX), Auto-Mute MIDI & SynthV clip, 1-click Unmute for non-destructive re-editing, Auto-Offline & manual Sleep/Wake controls.
  - **Lyric Lane Marquee Selection & Syllable Copy/Cut/Paste**: Drag-marquee directly on the Lyric Lane to select syllables without touching melody notes (`Ctrl+C`/`Ctrl+X`/`Delete`), then click any slot in the Lyric Lane and press **`Ctrl+V`** to reuse entire verses sequentially on the same track, across choir voices (e.g. Soprano → Alto/Tenor/Bass), or across multiple staves at once.
  - **Updated Illustrated User Manual (PDF)**: Comprehensive documentation and 4 new high-resolution screenshots (including Dreamtonics Synthesizer V Studio 2 Pro v2.3.1 Bridge Update `Scripts → Rescan` & Multi-Out `Track Combined` setup guides). *(Important: click **✓ Update SynthV v2 Bridge Scripts** in the Lyrics panel and run **Scripts → Rescan** inside Synthesizer V Studio 2 Pro after updating!)*
- **View Controls Stability Fix for Mouse Navigation (v4.0.5)**
- **Hotfix (v4.0.4)**
- **Automated Drum Map Key Scanner (`Sound 1..X`), Global Input Hotkey Isolation, Mute Notes & Dynamics/Validator Fixes (v4.0.3):**
  - **Automated Drum Map Key Scanner (`🔍 Auto-Scan Active Drum Keys`)**: Built directly into the **🥁 Drum Map Manager** with sample-accurate `Notator_Drum_Scanner.jsfx`. Automatically probes MIDI keys (`0–127` or `Drums 24–96`), detects every sounding VSTi key while waiting for long crashes/clashes/gongs to fully decay (up to 12 s with live dB readout & -56 dB hysteresis), supports optional **🔇 Silent Scan**, customizable prefix/channel & **Keep existing**, automatically hides General MIDI defaults on unmapped keys, jumps Piano Roll straight to `Sound 1`, and restores 100% of all project tracks' Arm/Monitor/Input states on completion or cancel.
  - **Global Text-Input, Popup & Modal Hotkey Isolation**: Strictly blocks `Delete`/`Backspace` and all notation shortcuts whenever typing inside Piano Roll Stencils search, Drum Map Manager, or any text/number field, popup, or modal—preventing accidental note deletion.
  - **Native Mute / Unmute Selected Notes & Custom `Muted Notes` Color**: Mute/unmute selected notes (including tied chains) natively via right-click across Score Canvas & Piano Roll while keeping them visible & editable, with a dedicated `Muted Notes` color picker in **Settings → Appearance & Colors**.
  - **Dynamics-to-End, Hairpin Anchoring & Validator Courtesy Hints**: Single dynamics hold CC1/CC11 through item end & across subsequent items, hairpins anchor cleanly to the active running dynamic, consecutive same-direction hairpins (`< <`, `> >`) are supported, and repeated courtesy dynamics appear as amber hints instead of red errors.
- **Optional Reaticulate Userbanks Included Under `data/userbanks/` (v4.0.2):** Includes 60 standalone, opt-in `.reabank` userbank templates under `data/userbanks/` for free personal use (not auto-linked—simply copy any desired bank into your own `Reaticulate.reabank`): **Spitfire Audio Abbey Road Orchestra Core** (Strings: 1st & 2nd Violins, Violas, Cellos, Basses; Woodwinds: Flutes, Oboes, Clarinets, Bassoons; Percussion: Low, High & Metal Percussions) and **Abbey Road One** (Brass: Thematic Horns, Thematic Trumpets), all mapped for **Middle C = C4** (standard MIDI note keyswitches starting at `C-1` / MIDI `0`).
- **Stability Updates, Synthesizer V Studio Pro 2 Overwrite Protection & MIDI Playback Mute, TAB String/Fret Menu & Smooth Line AA Fix (v4.0.1):** Fixed Synthesizer V Studio Pro 2 lyric/note overwrite & accidental delete errors (strict protection + 3-choice confirmation modal + 1-click Import Notes & Lyrics from SynthV), added automatic track MIDI playback mute (`Notator_SynthV_MIDI_Mute.jsfx`) so SynthV tracks never double-trigger while score notes stay visible & lyric-bindable, added right-click `🎸 String / Fret Assignment` for TAB tracks, and fixed permanent global persistence for `Smooth Line Anti-Aliasing (AA)`. **Important:** After updating, click **Scripts → Rescan** inside Synthesizer V Studio Pro 2 to activate the updated v11 bridge scripts.
- **Critical Fix — Negative Delay Scanning Save Error, Automatic Self-Healing & Bottom Bar Access (v4.0):** Calibrated articulation delays and manual overrides now save exclusively in REAPER-Notator's own `data/articulation_delays.json` (right next to `data/articulation_overlaps.json`, protected from ReaPack overwrites), backed by automatic Self-Healing (`🔧 Heal DB`) that repairs mismatched metadata, removes phantom articulations from other banks, blocks cross-instrument `.rpp` snapshot pollution, and recovers corrupt JSON files. Added **`⏱ Negative Delay Settings`** directly in the Bottom Bar between `🎼 MusicXML...` and `⚙ Settings & Shortcuts`, **`📂 Open Folder`**, and 1-click **`💾 Save to Active Articulation (JSON)`**.
- **Interactive Percussion Drum Map, Inline Yellow Rename & `.txt` Manager (v3.3.9):** Percussion Clef staves now show MIDI note numbers beside Piano Keys (`C2`, `C3`, `D3`, ...) and custom drum names in a wider, drag-resizable sidebar (`136–380 px`, default `210 px`) with GM fallback suppression. Double-click any key row to highlight it yellow and rename inline (`Enter`/`Tab`/`Shift+Tab`), or open the parent-centered, multilingual (EN / DE / FR) **🥁 Drum Map Manager** to load, search, save, 1-click update, rename, and delete standard REAPER `MIDINoteNames/*.txt` maps.
- **Score Validator & Strict Live Note Collision Prevention (v3.3.8):** Opt-in Score Validator (0% CPU overhead when OFF) with TopBar toggle, right-side jump-to-issue drawer, full red bar-overflow shading in both Score Canvas and Piano Roll, redundant/conflicting dynamics & implausible hairpin detection with 1-click auto-fixes, and real-time collision checking & prevention that strictly blocks colliding pitch/move/resize/drop edits across all voices/items while lighting up blocking noteheads, stems, and Piano Roll bars bright pulsing red.
- **Dynamics Multi-Selection, Group Move & Lossless Copy/Paste + Core Stability Fixes:** `Ctrl`/`Shift+Click` or marquee-select dynamic marks (`f`, `ff`, `p`), hairpins (`<`, `>`), and dynamic texts (`cresc.`, `dim.`) together, move or nudge the whole group in sync, and copy/paste (`Ctrl+C`/`Ctrl+V`, including Filter Selection) with 100% hairpin preservation. Also resolves Tempo Map resets across restarts, Slur/Unslur stuck legato labels, crushed hairpin resizing, and ReaPack-proof Negative Delay persistence.
- **Integration of UI Scaling Options for Laptops (`50%–200%`), Scalable Splash Screen & Parent-Centered Modals:** Razor-sharp global interface scaling in **Settings → General Settings** (dynamic ReaImGui v0.10+ DirectWrite/FreeType vector fonts, 5% slider with jitter-free release-commit, 1-click presets `50%/65%/75%/85%/100%/125%/150%/200%`, and live 15.6" laptop-fit readout so all Top & Bottom Bar buttons fit without horizontal scrolling while Score Canvas & Piano Roll zoom stay independent). Includes frame-1 Splash Screen scaling and guaranteed parent-window modal centering across multi-monitor setups.
- **EdgeCase StaffPad MusicXML Import Fix & Unified Tie Consolidation:** Consolidates standard MusicXML `<tie>`/`<tied>` chains (cross-bar, syncopated & multi-bar) into single continuous MIDI notes—so Piano Roll, Velocity Lane & selection display unified sustained notes while Score Canvas auto-generates bar ties (with `<tied type="continue"/>`, cross-staff/`<backup>` resolution & tuplet-tie grid protection).
- **Flicker-Free Startup Splash Screen & Incremental Pattern Scan:** Launches immediately (`< 20 ms`) with the crisp 1:1 Multi-DPI **REAPER NOTATOR** logo banner, real-time progress bar (`0%–100%`), and EN / DE / FR live status text while performing staged core decryption, Bravura font setup, and non-blocking incremental indexing of all 1,500 orchestral patterns—with zero artificial delay.
- **High-DPI 1:1 Logo Branding & Native REAPER Toolbar Icons:** Crisp DPI-matched `ImGui_ImageSet` (`1x / 1.25x / 1.5x / 2x`) logo badge in the Top Bar, centered hero logo banner with version badge above all Settings sections, and native 3-state (`100% / 150% / 200%`) REAPER toolbar icon spritesheets (`toolbar_reaper_notator.png`).
- **Tempo Drawer Fractional-BPM Fix & `🔄 Sync to REAPER Tempo Map`:** Fixes Lua 5.4 float-to-integer crashes on fractional-BPM projects (with a global `I18nService` integer input guard) and adds 1-click syncing of Notator tempo markings back to REAPER's master tempo envelope.
- **Articulation Played Duration Overlap (%) (`🔗 Articulation Overlap (%)` & Piano Roll `🔗%`):** Select any articulation used on the active track from a live dropdown, dial in a percentage (`0%–100%`) so each note's played tail reaches that exact percentage into the following note (**0% score or MusicXML change**, **0 same-pitch collisions**), and auto-save all percentages to `data/articulation_overlaps.json`.
- **Piano Roll `⌒ Leg` & Persistent Score Tools Sections:** Added `⌒ Leg` (`Make Notes Legato`) right between `🎲 Hum` and `🔗%` in the Piano Roll toolbar, organized the 3 note filters into a dedicated `🔍 Filters` tab in Score Tools, and persisted open/collapsed states across all 7 Score Tools sections (with full EN / DE / FR localization).
- **1-Click Update & Auto-Restart (`🔄 Update & Restart REAPER-Notator`):** Automatically runs ReaPack `Synchronize packages` (`_REAPACK_SYNC`), saves & closes REAPER-Notator cleanly, and relaunches into the newly installed version once finished—paired with a dedicated `📦 ReaPack Browser` button and a compact latest-version-only changelog box.
- **Dual-Reality Played Durations & Humanizer (`🎲 Hum`):** `Shift+Drag` left/right note edges for early-attack Pre-Roll and Legato Tail Ghost-Halos with **0% impact** on engraved notation or MusicXML exports.
- **Fast Grid Editing (`✏`, `✂` & Heal/Glue Brush):** **Draw-Hold-Drag** auto-lengthens notes on the grid, **Grid Razor (`✂`)** slices notes/chords along grid or tuplet lines, and **Heal / Glue Brush** unites adjacent same-pitch notes while keeping 100% of the first note's properties.
- **Scale Check (`Out-of-Scale Red`) & Live Harmony Pill:** Real-time validation across Percussion Clef immunity, the active Chord Track, and Key Signatures—synchronized between Score Canvas and Piano Roll.
- **Percussion Drum Map Sidebar:** Automatically displays custom REAPER track note names and General MIDI / orchestral percussion names on Percussion Clef staves.
- **Multi-Track Stencils, Layer Lock & Smart-Lock:** Overlay reference tracks as semi-transparent background ghosts (`👁`) and protect score tracks from accidental raw edits in REAPER's external MIDI editor.
- **Top Bar `👁 View` & `🎨` Note Coloring Menus:** Consolidated visibility toggles (including switchable **Sub-Beat Rests `1/8 & 1/16`**) plus a dedicated note coloring dropdown.

---

## Installation via ReaPack

1. Ensure you have **ReaPack** installed in REAPER ([reapack.com](https://reapack.com/)).
2. Install the required dependencies in ReaPack (`Extensions` → `ReaPack` → `Browse packages...`):
   - **ReaImGui v0.10+** (**required** — `v0.10.0` or newer from ReaTeam Extensions via ReaPack)
   - **Reaticulate** (**required** — install via ReaPack or import repository `https://reaticulate.com/index.xml`)
3. In REAPER, go to `Extensions` → `ReaPack` → `Import a repository...` and enter:
   ```text
   https://raw.githubusercontent.com/A-intheCode/ReaperNotator/main/index.xml
   ```
4. Open `Extensions` → `ReaPack` → `Browse packages...`, search for `REAPER Notator 4.1.2`, right-click → **Install**, and click **Apply**.
5. Run `Script: reaper_native_notator.lua` from the REAPER Actions list (`?`).

---

## Documentation

- 📖 **[Official User Manual & Function Reference (v4.1.2 PDF)](docs/reaper_notator_user_manual.pdf)**

---

## License & Legal Notice (Closed Source — All Rights Reserved)

**Copyright © 2026 A-intheCode. All Rights Reserved.**

This repository distributes the compiled/encrypted binary release of **REAPER Notator 4.1.2**. This software is **proprietary and closed-source** (not open-source). See the [LICENSE](LICENSE) file for the full binding End-User License Agreement.

> [!CAUTION]
> **Strict Legal Notice (EN):**  
> Any copying, reproduction, modification, reverse-engineering, decompilation, decryption, unpacking, distribution, redistribution, sublicensing, or commercial sale of **REAPER Notator 4.1.2** (in whole or in part) is **strictly prohibited** without an express prior written license agreement signed by the author (**A-intheCode**). Nothing in this notice restricts the standard platform rights granted under GitHub Terms of Service Section D.5 (viewing and cloning/forking within GitHub for personal inspection), which convey zero right to modify, decrypt, redistribute, or reuse the software outside this Agreement.
>
> **Strikter Rechtlicher Hinweis (DE):**  
> Sämtliches Kopieren, Vervielfältigen, Modifizieren, Reverse-Engineering, Dekompilieren, Entschlüsseln, Entpacken, Weiterverbreiten, Unterlizenzieren oder Verkaufen von **REAPER Notator 4.1.2** (ganz oder teilweise) ist ohne ausdrückliche vorherige schriftliche Lizenzvereinbarung mit dem Autor (**A-intheCode**) **strikt untersagt**. Alle Rechte vorbehalten.
