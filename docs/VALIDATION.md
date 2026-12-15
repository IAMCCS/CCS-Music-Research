# Validation record

## Collection 1.4.0 · Windows x64

The six software VST3s report version 0.2.1. The iD2 binaries are the unchanged 1.3.5 release.

- The Steinberg validator passed 47 tests per software module, 282 in total. The six native editors opened and passed parameter and saved-state checks in a test host.
- The BRUMA model switched among all 24 patches while holding 32 notes at 44.1, 48 and 96 kHz. A 48 kHz stereo test-host render of each preset and the CUT phrase matched the corresponding 0.2.1 development renders byte for byte.
- CUT emitted eight note-on and eight note-off events on the demo phrase. The file tests included malformed MIDI and the 4096-note limit.
- Test-host results do not guarantee compatibility with every host, MIDI setup or audio driver. The software processors require single-precision stereo processing. The release has not been tested end to end on every DAW or with every buffer size.


**Release 1.3.5 · 9 December 2026 · Windows x64**

| Check | Result |
| --- | --- |
| Release build | Three Windows x64 VST3 bundles, same class identities |
| Steinberg validator | 47 passed per module; 141 passed, zero failed |
| Parameter mapping | CTest `id2-mapping-and-parameters` passed |
| Real iD2 worker lifecycle | 15 cases passed; teardown OFF, handoff preservation, unowned-effect isolation and parameter retention |
| Real VST3 integration | EQ, Compressor and Reverb passed editor, handoff and unload checks |
| Device restoration after QA | Original parameters and raw USB state restored |

The 1.3.5 lifecycle changes and remaining limits are described in [DSP lifecycle](DSP-LIFECYCLE.md). The editor artwork is unchanged from the verified 1.3.4 rack layout below. Fresh full-session Ableton/REAPER close, forced host termination and physical listening were not part of this test run.

---

# Historical 1.3.4 validation

**Release 1.3.4 · 9 December 2026 · Windows x64**

| Check | Evidence | Result |
| --- | --- | --- |
| Release build | Three VST3 x64 bundles from the unchanged, validated build | Built |
| Steinberg validator | EQ, Compressor and Reverb, 47 tests per module | 141 passed, zero failed |
| Parameter mapping | CTest `id2-mapping-and-parameters` | 1 passed |
| Rack geometry | Three native editors rendered at 100%, 150% and 200% | All nine cases passed. Maximum mirrored RGB-channel difference of 3 at 100% and 2 at 150% and 200%. |
| Binary integrity | Release executables compared against the validated build and the local installation | SHA-256 agreement for each module |
| Hardware parameter reference | Earlier read-only comparison against firmware 1.0.0 / ADM 2.1.0 | 27 domains and 110 curve points, with 49 effective readback values in the companion audit |
| Hardware editor exercise | Earlier hardware write/readback and restore testing | Historical evidence, recorded separately from 1.3.4 |

This release's checks cover build output, SDK host behavior, parameter mapping and native visual geometry. A fresh end-to-end Ableton session with a physical signal, long-duration testing and an acoustic transfer-function measurement are outside this run's evidence. The paper describes an independent live confirmation procedure.
