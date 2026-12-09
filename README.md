# IAMCCS iD2 DSP Controllers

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

## Get started

1. Get the [Windows x64 ZIP](https://github.com/IAMCCS/CCS-Music-Research/releases/download/v1.3.5/IAMCCS-iD2-DSP-Controllers-1.3.5-win-x64.zip) from the official release. Review the [freeware terms](LICENSE.txt) before installing.
2. Install the official Audient Windows driver and iD Control. Connect the iD2, close your DAW and extract the ZIP.
3. Copy the three complete `.vst3` folders into `C:\Program Files\Common Files\VST3`.
4. In Ableton Live, enable **Use VST3 Plug-In System Folders** under **Settings → Plug-Ins**, rescan and search for `IAMCCS_iD2_DSP`.
5. Add a controller and select your physical input where applicable. Press **Activate DSP**. Use iD Control's hardware monitor path to listen and confirm the effect there. Leave DAW monitoring off for the same input if you hear a doubled signal.

[Quick start and troubleshooting](docs/QUICKSTART.md) · [Technical paper in PDF (1.3.4 background)](docs/IAMCCS-iD2-DSP-Controllers-Technical-Paper-1.3.4.pdf) · [Technical paper with Mermaid](docs/TECHNICAL-PAPER.md) · [Release notes](CHANGELOG.md)

## Audio research

IAMCCS studies how filter shape, dynamics and level-dependent saturation affect the perceived warmth of a recording. The evaluation plan combines measurements and level-matched listening on human performances. [Research notes and proposed evaluation](docs/AUDIO-RESEARCH.md)

[Release page preview](site/index.html)

## 1.3.5

Unloading an activated controller during normal project or DAW shutdown now switches off the hardware DSP it owns. Closing only the floating editor keeps monitoring active. Ownership handoff stays continuous, and unloading the former owner cannot disable its successor. Parameters and Record FX are preserved. [Lifecycle behavior](docs/DSP-LIFECYCLE.md) · [Verification](docs/VALIDATION.md)

## Credits and distribution

**IAMCCS iD2 DSP Controllers by Carmine Cristallo Scalzi (IAMCCS).** Attribution is for the controllers and their artwork. Musicians retain authorship and control of the work they make with these tools.

[Official-channel freeware terms](LICENSE.txt) · [Third-party notices](THIRD-PARTY-NOTICES.md)

## Carmine Cristallo Scalzi · IAMCCS

Carmine's generative cinema research explores direction, audiovisual continuity and editorial workflows through tools built for film production.

- [Official website](https://carminecristalloscalzi.com/)
- [AI Cinema and generative research](https://carminecristalloscalzi.com/ai.html)
- [Film work](https://carminecristalloscalzi.com/cinema.html)
- [Music](https://carminecristalloscalzi.com/music.html)
- [IAMCCS on Patreon](https://www.patreon.com/IAMCCS)
