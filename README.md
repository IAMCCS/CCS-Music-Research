# IAMCCS Music Research

**Free VST3 instruments and effects for Windows x64 and macOS · iD2 hardware controllers for Windows x64**

By [Carmine Cristallo Scalzi](https://carminecristalloscalzi.com/music.html) · Collection 1.4.0

[**Download BRUMA**](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-BRUMA-1.4.0-win-x64.zip) · [Six software plug-ins](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-Software-1.4.0-win-x64.zip) · [All nine VST3s](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-Collection-1.4.0-win-x64.zip) · [Release notes and checksums](https://github.com/IAMCCS/CCS-Music-Research/releases/tag/v1.4.0)

[PELLE](#pelle--acoustic-and-hybrid-drums) · [BRUMA](#bruma--polyphonic-texture-synthesizer) · [CUT](#cut--midi-timing-for-film) · [SEAM](#seam--vocal-take-matching) · [HUSH](#hush--timed-fades) · [ORBIT](#orbit--stereo-motion) · [RECALL](#recall--rolling-audio-capture) · [iD2 EQ](#id2-eq) · [iD2 Compressor](#id2-compressor) · [iD2 Reverb](#id2-reverb)

## macOS Universal 2 preview

[Download BRUMA, CUT, SEAM, HUSH, ORBIT and RECALL for macOS](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-Software-1.4.0-macos-universal.zip) · [SHA-256](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-Software-1.4.0-macos-universal.zip.sha256)

[Download PELLE for macOS](https://github.com/IAMCCS/CCS-Music-Research/releases/download/pelle-v0.3.0/IAMCCS-PELLE-0.3.0-macos-universal.zip) · [SHA-256](https://github.com/IAMCCS/CCS-Music-Research/releases/download/pelle-v0.3.0/IAMCCS-PELLE-0.3.0-macos-universal.zip.sha256)

Each VST3 bundle includes Intel x86_64 and Apple Silicon arm64. The minimum target is macOS 12. The bundles are ad hoc signed. Developer ID signing, notarization and testing in commercial DAWs are pending. Extract the package and see its installation notes. The iD2 hardware controllers are available for Windows x64.

## PELLE · Acoustic and hybrid drums

[![IAMCCS PELLE in the Synth Pop bank with a green drum kit, ten visible mixer strips, stereo meters and a MIDI keyboard](assets/screenshots/PELLE.png)](assets/screenshots/PELLE.png)

**Standalone release · Windows x64 and macOS Universal 2 VST3.** PELLE includes 72 presets drawn from 463 acoustic strikes across 35 articulations. Start with **Honey Tape** for soft pop, **Deep Brass** for a darker full kit, **Gate 84** for gated room sound or **Neon Pulse** for synth pop.

Load it on a MIDI track. Click the preset name to switch banks. In **Edit**, the **Human** mode varies the struck samples and timbre at the played velocity, with alternate stick positions on supported cymbals. **Mixer** offers EQ, compression, saturation, gating and limiting, with 13 auxiliary stereo taps for DAW routing.

[**Download PELLE 0.3.0**](https://github.com/IAMCCS/CCS-Music-Research/releases/download/pelle-v0.3.0/IAMCCS-PELLE-0.3.0-win-x64.zip) · [Listen to six kits](https://github.com/IAMCCS/CCS-Music-Research/releases/download/pelle-v0.3.0/PELLE-Preview.wav) · [Fixed vs Human](https://github.com/IAMCCS/CCS-Music-Research/releases/download/pelle-v0.3.0/PELLE-Fixed-vs-Human.wav) · [Mixer screenshot](assets/screenshots/PELLE-mixer.png) · [Release notes](https://github.com/IAMCCS/CCS-Music-Research/releases/tag/pelle-v0.3.0)

The complete VST3 folder includes the DRSKit sample bank and its [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) credits. PELLE's original instrument and artwork are distributed under the IAMCCS Official-Channel Freeware License included in the download.

## BRUMA · Polyphonic texture synthesizer

[![IAMCCS BRUMA with Neon 84, five texture faders, a waveform and an editable envelope](assets/screenshots/BRUMA.png)](assets/screenshots/BRUMA.png)

Load **IAMCCS BRUMA** on a MIDI track. Play a chord or press **CHORD** for a twelve-second audition. Click the preset name to open the bank. Start with **Neon 84** for a wide, detuned pad, **Cathedral Air** for a choir-like texture or **Velluto** for a softer foundation.

- 32 voices, 24 presets and nine oscillator models across **80s Pads**, **Textures** and **Originals**
- Five texture faders, draggable envelope points and 29 host parameters
- Stereo chorus, drift, echo, reverb and a freeze switch for sustaining the tail

[Preset browser](assets/screenshots/BRUMA-bank.png) · [Voice panel](assets/screenshots/BRUMA-voice.png) · [Playing and editing BRUMA](docs/SOFTWARE.md#iamccs-bruma)

## Software plug-ins

These six run in a compatible DAW without an Audient interface. The collection version is 1.4.0. The software binaries report 0.2.1 and the iD2 controllers report 1.3.5.

### CUT · MIDI timing for film

Pin the parts of a phrase that should keep their timing. Enter the change in frames, preview the new ending and export either the edited notes or a tempo map.

[![IAMCCS CUT · MIDI phrase editor with pinned regions and timing controls](assets/screenshots/CUT.png)](assets/screenshots/CUT.png)

[Download CUT for Windows x64](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-CUT-1.4.0-win-x64.zip)

### SEAM · Vocal take matching

Capture the levels on either side of a vocal pickup. Sing the replacement and use **Match Level** as a starting point for matching the new take by ear.

[![IAMCCS SEAM · Reference levels and gain controls for matching vocal pickups](assets/screenshots/SEAM.png)](assets/screenshots/SEAM.png)

[Download SEAM for Windows x64](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-SEAM-1.4.0-win-x64.zip)

### HUSH · Timed fades

Draw a fade, a hold and a return around a cue to make room for a breath, a line of dialogue or a cut.

[![IAMCCS HUSH · Editable fade, hold and return curve](assets/screenshots/HUSH.png)](assets/screenshots/HUSH.png)

[Download HUSH for Windows x64](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-HUSH-1.4.0-win-x64.zip)

### ORBIT · Stereo motion

Draw a path across eight pan points. Shape the sense of distance with filtering and reflections.

[![IAMCCS ORBIT · Stereo path editor with pan and distance controls](assets/screenshots/ORBIT.png)](assets/screenshots/ORBIT.png)

[Download ORBIT for Windows x64](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-ORBIT-1.4.0-win-x64.zip)

### RECALL · Rolling audio capture

Enable capture before you play. Freeze the last 30 seconds, select the passage you want and save it as a stereo WAV.

[![IAMCCS RECALL · Waveform and selection controls for saving a take](assets/screenshots/RECALL.png)](assets/screenshots/RECALL.png)

[Download RECALL for Windows x64](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-RECALL-1.4.0-win-x64.zip)

### Install on Windows

1. Close the DAW, extract the ZIP and open its `VST3` folder. Choose one download to avoid duplicates.
2. Copy the complete `.vst3` folders you need to `C:\Program Files\Common Files\VST3` or to one enabled custom VST3 folder. Preserve the contents of each bundle.
3. Rescan and search for **IAMCCS**. Use MIDI tracks for BRUMA and CUT, and audio tracks or returns for the four stereo effects.

[Software guide and MIDI routing](docs/SOFTWARE.md) · [Freeware license](LICENSE.txt) · [Music page](https://carminecristalloscalzi.com/music.html#music-research)

## Audient iD2 DSP Controllers

**Before the signal, the gesture.**

Version **1.3.5** contains three independently loadable Windows x64 VST3 controllers for the Audient iD2. They bring hardware EQ, compression and monitor reverb controls into the DAW while the iD2 handles the processing.

[**Download free · Windows x64**](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.3.5/IAMCCS-iD2-DSP-Controllers-1.3.5-win-x64.zip) · [Release notes and SHA-256](https://github.com/IAMCCS/CCS-Music-Research/releases/tag/v1.3.5)

### iD2 EQ

`IAMCCS_iD2_DSP-eq` · Shape the tone of physical input 1 or 2 with four bands of EQ. Hear the result in the hardware monitor mix. Enable **Record FX** in iD Control to print the EQ into a new take.

[![IAMCCS iD2 EQ · Four-band hardware equalizer](assets/screenshots/eq.png)](assets/screenshots/eq.png)

### iD2 Compressor

`IAMCCS_iD2_DSP-comp` · Control the dynamics of physical input 1 or 2. Use **Record FX** in iD Control if you want to record the compression as part of the take.

[![IAMCCS iD2 Compressor · Input compressor and gain reduction meter](assets/screenshots/comp.png)](assets/screenshots/comp.png)

### iD2 Reverb

`IAMCCS_iD2_DSP-Rev` · Set the send for each physical input and shape the shared Comfort Reverb. The reverb stays in the hardware monitor mix.

[![IAMCCS iD2 Reverb · Shared monitor reverb and physical input sends](assets/screenshots/Rev.png)](assets/screenshots/Rev.png)

**The audio in a VST3 insert passes through unchanged.** Use a physical iD2 input to hear the hardware effects. A clip, a virtual instrument, an existing recording and an offline render do not pass through these hardware blocks.

<details>
<summary>Watch the three interfaces in motion</summary>

![IAMCCS iD2 EQ, Compressor and Reverb](assets/iamccs-id2-dsp-controllers-1.3.4.gif)

</details>

### Set up the iD2 controllers

1. Get the [Windows x64 ZIP](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.3.5/IAMCCS-iD2-DSP-Controllers-1.3.5-win-x64.zip) from the official release. Review the [freeware terms](LICENSE.txt) before installing.
2. Install the official Audient Windows driver and iD Control. Connect the iD2, close your DAW and extract the ZIP.
3. Copy the three complete `.vst3` folders into `C:\Program Files\Common Files\VST3`.
4. In Ableton Live, enable **Use VST3 Plug-In System Folders** under **Settings → Plug-Ins**, rescan and search for `IAMCCS_iD2_DSP`.
5. Add a controller and select your physical input where applicable. Press **Activate DSP**. Use iD Control's hardware monitor path to listen and confirm the effect there. Leave DAW monitoring off for the same input if you hear a doubled signal.

[Quick start and troubleshooting](docs/QUICKSTART.md) · [Technical paper in PDF (1.3.4 background)](docs/IAMCCS-iD2-DSP-Controllers-Technical-Paper-1.3.4.pdf) · [Technical paper with Mermaid](docs/TECHNICAL-PAPER.md) · [Release notes](CHANGELOG.md)

## Audio research

IAMCCS studies how filter shape, dynamics and level-dependent saturation affect the perceived warmth of a recording. The evaluation plan combines measurements and level-matched listening on human performances. [Research notes and proposed evaluation](docs/AUDIO-RESEARCH.md)

[Release page preview](site/index.html)

### iD2 shutdown behavior in 1.3.5

Unloading an activated controller during normal project or DAW shutdown now switches off the hardware DSP it owns. Closing only the floating editor keeps monitoring active. Ownership handoff stays continuous, and unloading the former owner cannot disable its successor. Parameters and Record FX are preserved. [Lifecycle behavior](docs/DSP-LIFECYCLE.md) · [Verification](docs/VALIDATION.md)

## Credits and distribution

**IAMCCS Music Plug-ins by Carmine Cristallo Scalzi (IAMCCS).** All nine share the Official-Channel Freeware License for personal and commercial music use. Link to the official release when sharing the tools. Musicians retain authorship and control of the work they make with these tools.

[Official-channel freeware terms](LICENSE.txt) · [Third-party notices](THIRD-PARTY-NOTICES.md)

## Carmine Cristallo Scalzi · IAMCCS

Carmine's generative cinema research explores direction, audiovisual continuity and editorial workflows through tools built for film production.

- [Official website](https://carminecristalloscalzi.com/)
- [AI Cinema and generative research](https://carminecristalloscalzi.com/ai.html)
- [Film work](https://carminecristalloscalzi.com/cinema.html)
- [Music](https://carminecristalloscalzi.com/music.html)
- [IAMCCS on Patreon](https://www.patreon.com/IAMCCS)
