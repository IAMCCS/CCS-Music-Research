# DSP activation and shutdown

**Version 1.3.5 · 9 December 2026**

An activated IAMCCS controller now switches off the EQ/compressor or reverb sends it owns when its VST3 instance is unloaded. Normal project/Set and DAW shutdown unload their instances. This fixes earlier releases leaving those hardware effects enabled in iD Control after the host closed.

| Action | Hardware result |
| --- | --- |
| Close only the floating editor or select another host track | Processing continues while the instance remains loaded |
| Unload/remove the current owning plug-in; close its project or DAW normally | That instance's adopted/enabled DSP targets switch OFF |
| Change physical input or release write control | The previous owned target switches OFF |
| Activate another instance for the same target | Ownership transfers with processing preserved |
| Unload the former owner after handoff | The new owner's DSP stays ON |
| Unload an instance that only read hardware values | Independently enabled iD Control effects are preserved |

The worker performs cleanup before releasing its target's mutex. It tracks explicitly adopted/enabled targets, so closing an unrelated read-only instance cannot deactivate another processor. EQ/compressor retain independent ownership for Input 1 and Input 2. Comfort Reverb has shared ownership, with cleanup tracking each enabled input send. Filter/dynamics/reverb parameter values and Record FX are preserved; cleanup does not reset a preset or change audio routing.

## Verification

The Windows x64 1.3.5 build passed 141 Steinberg validator tests and the parameter/mapping self-test. A real iD2 passed 15 worker lifecycle cases covering owner destruction, read-only destruction, handoff, control release, input switching and individual reverb send cleanup. The VST3 integration host also verifies that closing an editor preserves DSP and unloading its owning instance disables it. Tests preserve and restore the user's initial device state.

These are native-host/device tests, not a claim that every Ableton/REAPER version or forced-exit path was exercised. A killed or crashed host can bypass plug-in teardown. If that happens, use iD Control to deactivate the effects. An unavailable interface or failed hardware acknowledgement can also prevent cleanup; retain the recovery journal for diagnosis.

## Updating

Close the DAW normally, preserve the old three bundles outside the VST3 scan folder, and install the complete 1.3.5 bundles from the official release. Reopen/rescan the DAW. Version 1.3.5 retains the existing class IDs and state format. To roll back, close the host and reinstall the saved 1.3.4 bundles. Recorded audio and project presets are not rewritten by this update.
