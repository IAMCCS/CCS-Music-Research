# Release notes

## 1.4.0 · 2026-12-15

- Added BRUMA, a 32-voice instrument with 24 presets, and CUT for reshaping MIDI phrases to picture.
- Added SEAM, HUSH, ORBIT and RECALL for stereo audio tracks.
- Added single-device downloads, a software pack and a complete collection with the unchanged 1.3.5 iD2 controllers.
- Applied the same Official-Channel Freeware License to all nine devices. Third-party notices remain in effect.
- The six new software plug-ins report version 0.2.1. Existing project identifiers are unchanged.

## 1.3.5 · 2026-12-09

- Fixed hardware DSP remaining enabled after an activated VST3 is unloaded during normal project/DAW shutdown. Cleanup runs before releasing the owning hardware mutex.
- Changing the physical input or releasing control disables the old target enabled by that instance. Read-only instances do not disable effects they did not activate.
- Closing only an editor keeps the hardware active. Ownership transfers do not bypass processing, and a former owner's unload cannot disable its successor.
- Parameters, Record FX, plug-in class identities and the pass-through audio path are preserved.
- Verified with 15 live-device lifecycle cases, the three VST3 editor/ownership integration tests, the mapping self-test and 141 Steinberg validator tests. Forced host termination and device-unavailable cleanup are outside the normal teardown guarantee.


## 1.3.4 · 2026-12-09

### Editors

- EQ, Compressor and Reverb now use mirrored exterior rack rails and mounting slots. The three front panels have consistent clearance at each edge.

### Windows package

- Three 64-bit VST3 bundles with existing plug-in names and class identities.
- Includes installation instructions, file hashes, credits and dependency notices.
- Technical documentation includes signal paths, read/write ownership and parameter ranges with units.

### Verification

- All three binaries passed the Steinberg SDK validator.
- The mapping and parameter self-test passed.
- Native editor geometry passed at 100%, 150% and 200% Windows scaling for each editor.

[Validation and limitations](docs/VALIDATION.md)
