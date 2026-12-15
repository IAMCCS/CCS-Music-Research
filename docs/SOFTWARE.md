# IAMCCS Instruments and Effects · Windows x64 · software build 0.2.1

## Upgrading

The 0.2.1 release unifies the manufacturer with the three IAMCCS iD2 processors. The six instruments and effects retain their VST3 class IDs, saved state and controls. On Windows, names differing only in capitalization typically resolve to the same folder. Install one version at a time. Restart the host after saving your work to refresh any instances still loaded from the previous release.

### Earlier versions

Close the DAW and move the six earlier 0.1.0 or 0.2.0 bundles outside the scan path before installing IAMCCS. All versions use the same VST3 class IDs. Keep a backup of your Set and previous plug-ins. Avoid saving projects with new patches in the previous version. The first 24 BRUMA parameters retain their IDs. New BRUMA instances start on Neon 84. Old states with zero-filled extension slots use the Classic oscillator.

## Before you start

These are native 32-bit floating-point stereo VST3 processors. No iD2 or external service is required. The host must deliver audio blocks for previews, recording and meters. Start with a low monitor level. Try in a blank Set and save a copy before importing tempo changes. The plug-ins never edit the DAW arrangement themselves.

In Live, search for IAMCCS under Plug-Ins. If installing on another computer, copy the desired complete .vst3 folders from VST3 into a dedicated IAMCCS subfolder under one enabled VST3 location (system or custom), then rescan. Avoid installing duplicate copies. Load CUT and BRUMA on separate MIDI tracks. The other four devices are stereo effects on audio or return tracks. Drag vertically on a knob or fader. Hold Shift for fine adjustment. Drag points inside the displays. The panel scales with the host editor size where supported.

## IAMCCS CUT

1. Try PREVIEW on A / REF and B / EDIT. The built-in eight-note phrase is 4.800 seconds. B moves the ending by −8 frames at 24 fps and preserves local segment durations 3 and 4. Click the readout below Re-cut, type an integer from −120 to +120 and press Enter. FPS cycles through 23.976, 24, 25, 29.97, 30, 50 and 60. The preview uses a small internal instrument.
2. MIDI IN opens your own SMF 0/1 file, merging note events on a single timeline. GUIDE opens a second MIDI performance, retaining the target pitches. Use guides with similar phrasing. Test files are in Examples in the CUT, Software and Collection ZIPs. CUT uses eight equal elapsed-time regions. For long material, split into phrases before import. Each region can contain chords and many notes. Import reads PPQ, tempo and note events, up to 4096 notes, 64 MiB and one hour. It does not import pedal, controller, pitch-bend, track names, SMPTE divisions or instrument patches. Keep the source files.
3. CUT sets relative flexibility. Larger bars absorb more time. Limit bounds the change per region. Front and Tail bias distribution. Click adds an internal reference tick. PIN TIME preserves a region's original duration and local note timing. Earlier edits can still move it as a block. If the displayed miss cannot be distributed, release pins or raise the limit. A conflict prevents a new B preview or export.
4. HUMAN adjusts velocity vertically and offset horizontally. Click the right-hand node value or offset and use Enter to commit. Offsets range from −120 to +120 ms. Timing and Accent scale the changes. Delay shifts unpinned attacks and Legato controls note length. Listen changes internal audition level. GUIDE estimates coarse timing and accents from the nearest onset to each boundary, not a full score alignment.
5. TIME controls relative duration, smoothing, lean and alternating pulse. Duration is normalized over unpinned segments before applying the cut. Output affects internal audio only. GESTURE controls the CC11 curve with eight knots. WAV CC reads relative RMS from mono or stereo 16-bit PCM WAV. The contour also influences note velocities, so an instrument that maps CC11 itself can respond to both. The graph reflects the current edit. Restart Preview to hear a new timing snapshot. A/B stops the old pass.
6. To hear BRUMA play the edited notes, set a second MIDI track's MIDI From to the CUT track and its lower chooser to IAMCCS CUT. Set Monitor to In. Turn CUT's internal Output to zero on TIME to avoid doubling. Record on the destination track to keep a performance. SYNC starts one pass on the next host transport start, not a continuously chasing clip. Incoming live notes audition the internal tone. The outgoing event bus carries the edited sequence's note events.
7. NOTES writes a flattened MIDI performance at one equivalent tempo, with note timing baked in and CC11 in B. MAP writes a separate eight-step tempo map with a quiet guide note spanning the cue. Import into Arrangement and accept tempo import, then mute the guide. Do not apply MAP on top of NOTES unless you want to warp it again. The map is a new eight-region approximation. Original tempo events are used to interpret note times, not preserved verbatim. Check very fast or slow tempi against Live's limits.

The Set stores the source note data and B settings. Undo covers panel changes within the current editor. Importing notes clears that history. Reset restores factory controls, keeping the loaded notes. The A/B selection and transport are temporary.

## IAMCCS BRUMA

Play a MIDI keyboard or press CHORD for a 12-second test chord. The synth has 32 voices. Click the sound name to see all 24 patches, or step through them with the two arrows. Click a row to load it. Click the header again to close the list. An asterisk indicates edits. INIT restores Neon 84. A new sound loads its stored mix, effects and output level. STOP releases all voices rapidly and cancels freeze. Existing ambience decays naturally.

- Velvet controls the body. Glass blends the secondary voices. Drift alters pitch spread. Grain adds noise or bow friction. Sub reinforces the lower octave. All five faders stay visible.
- Drag A, D and R horizontally and S vertically. Slow, Pluck and Rise are envelope shortcuts. Attack and decay act on the relevant phase of each note. Sustain also changes held notes. Release alters the tail slope. Bloom controls the upper layer's envelope response.
- Modulation controls motion depth, rate, brightness, drive and stereo width. Space controls reverb blend, feedback, damping, cross-echo and master level. The small horizontal Out fader mirrors the last knob.
- Motion, Echo and Reverb can be switched independently. Freeze recirculates the current reverb tail with high feedback and restricts fresh input. Enable it while sound is present. It is not a permanent sample recorder.
- The display plots the actual summed output. The 32 lights count voices, including releases. The two meters display stereo peaks. Knobs and switches expose 29 parameters to the host. Control values are smoothed in the audio engine. Automation uses the last host point of each audio block. Notes use sample offsets.

## Voice and sound banks

Use VOICE to change the oscillator model without replacing the envelope, mix or space. Colour shapes the chosen model, Chorus blends the stereo ensemble, Spin sets its speed, and Flutter adds pitch instability. Classic retains the earlier oscillator and has no dedicated Colour response. To hear Spin, turn up Chorus. Motion controls the independent modulation LFO.

- 80s Pads combines detuned saw stacks, moving pulse widths, brass swells, bowed strings and phase modulation. Start with Neon 84, Night Drive and Silk FM.
- Textures includes moving vowel peaks, inharmonic layers, filtered breath noise and bow friction. Try Cathedral Air, Salt Crystals and Breathing Ash.
- Originals preserves all eight earlier sounds, beginning with Velluto. The original sound bank uses Classic with chorus and flutter at zero.
- The BRUMA preview in the BRUMA, Software and Collection ZIPs uses the same chord on six patches in order. Listen for Neon 84, Silk FM, Cathedral Air, Salt Crystals, Breathing Ash and Abyss. Each excerpt lasts six seconds and is gain matched by RMS and faded.

## Stereo effects

- **SEAM** stores left and right RMS references. Play each side of a pickup and capture it. Sing the replacement and use Match Level for a bounded gain suggestion. Tilt, breath attenuation, threshold and mix work on the live signal. The breath control is a simple high-frequency/low-level heuristic. No semantic classification or automatic edit to your clips.
- **HUSH** schedules a smooth fade down, hold and return on a stereo signal during host playback. Cue at Playhead centers the 30-second display around the reported project time, up to 24 hours. Drag the highlighted cue horizontally and the floor vertically. Put it on a summed return or use multiple instances. It does not jointly optimize separate buses.
- **ORBIT** animates one stereo source with eight editable panning keys, distance filtering and internal reflections. It is a stereo motion processor, not binaural rendering, 3D tracking or measured room reconstruction.
- **RECALL** starts with capture off. Press Capture to keep the last 30 seconds of the stereo input in RAM while the DAW processes the track. Freeze before editing or saving. Drag a selection edge or use In/Out, audition and save a 16-bit stereo WAV. The playback replaces the monitored signal during audition. A sample rate change or host reinitialization can clear the buffer. Save before closing. No microphone access beyond the signal routed to the plug-in, no background capture, no MIDI or plug-in snapshots.

## Removal

Close the host, move only the six IAMCCS bundles from the dedicated IAMCCS folder to a folder outside the plug-in scan path and rescan. Do not delete the separate iD2 controllers.

[Ableton MIDI routing](https://help.ableton.com/hc/en-us/articles/209070189-Accessing-the-MIDI-output-of-a-VST-plug-in) · [Tempo import](https://help.ableton.com/hc/en-us/articles/360003387979-Importing-a-tempo-map)
