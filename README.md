# IAMCCS Music Research

**Free VST3 instruments, effects and hardware controllers for Windows x64**

By [Carmine Cristallo Scalzi](https://carminecristalloscalzi.com/music.html) · Collection 1.4.0

[**Download BRUMA**](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-BRUMA-1.4.0-win-x64.zip) · [Six software plug-ins](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-Software-1.4.0-win-x64.zip) · [All nine VST3s](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-Collection-1.4.0-win-x64.zip) · [Release notes and checksums](https://github.com/IAMCCS/CCS-Music-Research/releases/tag/v1.4.0)

## BRUMA · Polyphonic texture synthesizer

![BRUMA with Neon 84, five texture faders, a waveform and an editable envelope](assets/screenshots/BRUMA.png)

Load **IAMCCS BRUMA** on a MIDI track. Play a chord or press **CHORD** for a twelve-second audition. Click the preset name to open the bank. Start with **Neon 84** for a wide, detuned pad, **Cathedral Air** for a choir-like texture or **Velluto** for a softer foundation.

- 32 voices, 24 presets and nine oscillator models across **80s Pads**, **Textures** and **Originals**
- Five texture faders, draggable envelope points and 29 host parameters
- Stereo chorus, drift, echo, reverb and a freeze switch for sustaining the tail

[Preset browser](assets/screenshots/BRUMA-bank.png) · [Voice panel](assets/screenshots/BRUMA-voice.png) · [Playing and editing BRUMA](docs/SOFTWARE.md#iamccs-bruma)

## Software plug-ins

These six run in a compatible DAW without an Audient interface. The collection version is 1.4.0. The software binaries report 0.2.1 and the iD2 controllers report 1.3.5.

| Download | Use | Interface |
| --- | --- | --- |
| [**BRUMA**](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-BRUMA-1.4.0-win-x64.zip) | Hold a chord and move between detuned strings, soft brass and shifting vocal textures. Edit the envelope directly on the display. | [View BRUMA](assets/screenshots/BRUMA.png) |
| [**CUT**](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-CUT-1.4.0-win-x64.zip) | Fit a phrase to a picture edit. Pin the passages you want to keep, redistribute time and export the edited notes or a tempo map. | [View CUT](assets/screenshots/CUT.png) |
| [**SEAM**](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-SEAM-1.4.0-win-x64.zip) | Capture levels on both sides of a vocal pickup and match the new take by ear with a suggested gain adjustment. | [View SEAM](assets/screenshots/SEAM.png) |
| [**HUSH**](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-HUSH-1.4.0-win-x64.zip) | Draw a fade, a hold and a return around a cue to make room for a breath, a line of dialogue or a cut. | [View HUSH](assets/screenshots/HUSH.png) |
| [**ORBIT**](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-ORBIT-1.4.0-win-x64.zip) | Draw a path across eight pan points. Shape the sense of distance with filtering and reflections. | [View ORBIT](assets/screenshots/ORBIT.png) |
| [**RECALL**](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.4.0/IAMCCS-RECALL-1.4.0-win-x64.zip) | Enable capture before you play. Freeze the last 30 seconds, select the passage you want and save it as a stereo WAV. | [View RECALL](assets/screenshots/RECALL.png) |

### Install on Windows

1. Close the DAW, extract the ZIP and open its `VST3` folder. Choose one download to avoid duplicates.
2. Copy the complete `.vst3` folders you need to `C:\Program Files\Common Files\VST3` or to one enabled custom VST3 folder. Preserve the contents of each bundle.
3. Rescan and search for **IAMCCS**. Use MIDI tracks for BRUMA and CUT, and audio tracks or returns for the four stereo effects.

[Software guide and MIDI routing](docs/SOFTWARE.md) · [Freeware license](LICENSE.txt) · [Music page](https://carminecristalloscalzi.com/music.html#music-research)

## Audient iD2 DSP Controllers

![IAMCCS iD2 DSP Controllers 1.3.5 — EQ, Compressor and Reverb](assets/iamccs-id2-dsp-controllers-1.3.4.gif)

**Before the signal, the gesture.**

Version **1.3.5** contains three independently loadable Windows x64 VST3 controllers for the Audient iD2. They bring hardware EQ, compression and monitor reverb controls into the DAW while the iD2 handles the processing.

[**Download free · Windows x64**](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.3.5/IAMCCS-iD2-DSP-Controllers-1.3.5-win-x64.zip) · [Release notes and SHA-256](https://github.com/IAMCCS/CCS-Music-Research/releases/tag/v1.3.5)

| Controller | Hardware target | What you hear |
| --- | --- | --- |
| `IAMCCS_iD2_DSP-eq` | Four-band EQ on physical input 1 or 2 | EQ in input monitoring, and on a new recording if Record FX is enabled in iD Control |
| `IAMCCS_iD2_DSP-comp` | Compressor on physical input 1 or 2 | Dynamics processing on the same input paths |
| `IAMCCS_iD2_DSP-Rev` | Shared Comfort Reverb and physical-input sends | Reverb in the hardware monitor mix |

**The audio in a VST3 insert passes through unchanged.** Use a physical iD2 input to hear the hardware effects. A clip, a virtual instrument, an existing recording and an offline render do not pass through these hardware blocks.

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
