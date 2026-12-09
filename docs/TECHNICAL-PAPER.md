# Hardware control inside a DAW

> This is the 1.3.4 architecture reference. Version 1.3.5 changes owning-instance shutdown; see [DSP lifecycle](DSP-LIFECYCLE.md). The archived 1.3.4 PDF retains its original scope.

**IAMCCS iD2 DSP Controllers · Technical paper · Release 1.3.4**<br>
Carmine Cristallo Scalzi (IAMCCS) · IAMCCS Audio Research · 9 December 2026

## Abstract

The IAMCCS iD2 DSP Controllers expose three Audient iD2 hardware effects inside a VST3 host: four-band equalisation, dynamics compression and shared monitor reverb. The VST3 processor forwards the DAW's sample buffers unchanged and delegates hardware operations to a background worker. This lets a capture session retain a familiar host editor and project state while the interface processes its own physical inputs. The design combines explicit write ownership, native-value readback, range-preserving conversion and a recovery path for failed writes. This paper defines where the hardware can be heard, how the three controllers arbitrate access, which parameter scales they implement, and what the 1.3.4 verification establishes on Windows x64.

## 1. Purpose and signal boundary

Recording and mixing expose different signals. The iD2 can process its physical inputs internally. A track in a DAW, by contrast, may hold a clip, an instrument render or a signal already captured. Inserting a VST3 that controls a hardware effect leaves that track's stream in the DAW. Moving a band or threshold changes the hardware input path. It leaves the host samples untouched.

**Record FX** in iD Control determines whether EQ and compressor are printed into a fresh recording from a physical input. The comfort reverb has two physical-input sends and a shared monitor return. A mix bounce can include EQ and compression already printed into a recording. The controllers leave virtual channels, mix buses and loopback routing unchanged.

```mermaid
flowchart LR
    subgraph hardware["iD2 hardware"]
        input["Physical input 1 or 2"] --> dsp["Input EQ and compressor"]
        dsp --> monitor["Direct monitor mix"]
        dsp --> send["Input send to comfort reverb"]
        send --> rev["Shared reverb return"]
        rev --> monitor
    end
    dsp -->|"Record FX enabled"| wet["New DAW recording with input FX"]
    input -->|"Record FX disabled"| dry["New dry DAW recording"]
    subgraph host["VST3 host audio path"]
        clip["Clip or instrument"] --> vst["IAMCCS insert: sample pass-through"]
        vst --> out["DAW output or offline export"]
    end
```

*Figure 1. Physical input, monitor and DAW insert signal paths. The diagram shows signal decisions rather than the manufacturer's internal block ordering.*

## 2. Processor, controller and device worker

The VST3 processor forwards matching input channels to output buffers in 32- and 64-bit sample modes. It collects the latest point in each host parameter queue and forwards eligible values through fixed-size shared storage. The editor uses the same parameter model. The real-time callback performs no device network operation, USB transaction or recovery-file write. VST3 automation is therefore a source of control values. It cannot deliver sample-accurate changes to the hardware effect.

One worker per controlling instance handles device discovery, snapshots and serialized apply operations. Where needed, the device layer resolves the official Audient Device Manager (ADM) endpoint on loopback. It uses model values and the installed driver transport for the associated operations, and publishes observed state back to the editor and host. No audio is sent over the local control connection. The worker's main loop sleeps 40 ms between work cycles and schedules ordinary snapshots nominally 250 ms apart. A write triggers a new readback. Device access and OS scheduling add delay, so these constants describe scheduling rather than measured end-to-end latency. The controller does not change the interface's sample rate.

```mermaid
flowchart TB
    edit["VST3 editor"] --> shared["Shared state"]
    daw["DAW automation"] --> shared
    shared --> worker["Bridge worker"]
    worker <--> driver["Audient driver and local ADM"]
    driver <--> device["iD2 hardware"]
    worker --> observed["Verified snapshot"]
    observed -.-> edit
    observed -.-> daw
```

*Figure 2. Control plane. The audio path is separate from the control connection.*

## 3. Ownership and session semantics

An effect's hardware target is shared even if the host can instantiate its VST3 more than once. EQ and compression each have one write owner per physical input and device. Comfort Reverb has one owner for its shared parameters and sends. A passive instance can read back the current device state. **Activate DSP** requests ownership and enables the relevant hardware block, or restores the monitor send enable state in the reverb controller. An explicit handoff to another instance clears pending commands and releases ownership on the earlier instance. A generation counter prevents an old gesture from being applied after a channel change or transfer. Acquisition snapshots the device before accepting new edits.

```mermaid
stateDiagram-v2
    [*] --> ReadOnly
    ReadOnly --> Requested: Activate DSP
    Requested --> Active: Claim and read back
    Requested --> ReadOnly: Device error
    Active --> ReadOnly: Handoff or channel change
    Active --> ReadOnly: Explicit deactivate or close instance
    Active --> Suspended: Host bypass or offline render
    Suspended --> Active: Real-time processing resumes
    Active --> ReadOnly: Fault and release
```

*Figure 3. Simplified write-access transitions. Explicit deactivation also changes the addressed effect or sends. Closing the editor leaves hardware state in place.*

Changing the selected host track changes the visible editor. It does not erase the VST3 instance from the Set. Hardware settings survive a closed editor until the user, another controller or iD Control changes them. A previously active instance becomes read-only after a handoff. Reopening a saved Set restores the plug-in state with write access inactive. Host bypass or offline-render mode suppresses pending hardware edits while that mode is active. The shared hardware can still be changed independently through iD Control.

Current session state stores input choice, bypass and parameter values. It accepts both version 1 and version 2 state. Stable plug-in identities let existing sessions resolve the same class. The native-domain parameters receive distinct IDs from the hidden pre-audit compatibility inputs. A legacy automation value is translated into a physical value where representable. An invalid legacy domain or an unsafe legacy send mapping releases control instead of guessing.

## 4. Native parameter domains

The scale reference was obtained using a read-only comparison with Audient Device Manager 2.1.0 and iD2 firmware 1.0.0. Display precision, editor increments and transport quantisation are distinct. Some registers can contain values between visible slider steps, so native readback and snapshots preserve raw precision where relevant.

| Effect / control | Native domain | Editor step / mapping |
| --- | --- | --- |
| EQ frequency, per band | 20–20,000 Hz | 1 Hz, skew 0.25 |
| EQ gain, per band | −12 to +12 dB | 0.1 dB in editor, Q8.8 transport |
| EQ Q, per band | 0.5–12, dimensionless | 0.01, linear |
| EQ type, per band | Bypass, Low Shelf, Bell, High Shelf, High Pass, Low Pass | Six positions |
| Compressor threshold | −60 to 0 dB | 1/256 dB, linear |
| Compressor ratio | 2:1, 4:1, 8:1, 16:1 | Four positions |
| Compressor attack | 20/6 to 10,000 ms | 1/6 ms, skew 0.25 |
| Compressor release | 20/6 to 10,000 ms | 1/6 ms, skew 0.25. GUI displays 1/300–10 s. |
| Compressor mix | 0–100% effective wet | 100/32,767 percentage points, linear |
| Compressor makeup | 0–12 dB | 1/256 dB, linear |
| Reverb decay | 0–100% relative | 100/32,767 percentage points, linear |
| Reverb damping | 20–20,000 Hz | 1 Hz, linear |
| Reverb blend | 0–100% early to late | 100/32,767 percentage points, linear |
| Reverb send, per input | Off; −128 to +6 dB in the model | 1 dB, skew 4. Off is mute or the minimum. |

For a normalized position `n` in [0,1] and native skew `s`, the plain value before snapping is `min + (max − min) × n^(1/s)`. The inverse uses exponent `s` over the normalized physical interval. The conversion supplies consistent tick positions and gestures. Step snapping uses the native interval and is followed by the specific transport encoding. The compressor's effective Mix can read zero when its native block is bypassed even though the hardware retained a stored blend. Reverb Decay is a relative control and cannot be reported as measured RT60. The send adapter uses the manufacturer's Volume/Mute values, since the mixer matrix can include pan-dependent attenuation.

The controller accepts 44.1, 48, 88.2 and 96 kHz device operation. Other sample rates release ownership and report an unsupported rate. A related model or a later driver revision requires its own live confirmation.

## 5. Failure and recovery boundaries

The worker distinguishes successful connection, a populated snapshot, write ownership and observed hardware enable state. A connected plug-in can be read-only. An enabled device effect can persist after the former controlling editor closes. These are separate observations.

Hardware changes use before-state capture and readback. For covered operations, the device layer records recoverable state and attempts a rollback if writing or verifying the change fails. The worker drops ownership and stops accepting pending edits after faults. Restoration is best effort when a USB device has disconnected or the driver becomes unavailable. These safeguards cannot make unrelated iD Control writes atomic with controller changes, and they cannot preserve a state after a physical reset. If there is a mismatch, check the device's authoritative state in iD Control before recording.

## 6. What release 1.3.4 establishes

The three Windows x64 bundles passed the Steinberg validator with 47 tests each. The native mapping self-test passed. The visible change is the shared pair of mirrored external rack rails in all editors. Rendering each editor at 100%, 150% and 200% Windows scaling yielded nine accepted geometry cases. The three packaged VST3 module hashes agree with the validated and locally installed build. The prior parameter audit compared 27 control domains and 110 independent continuous-curve points against the connected device's parameter model. The companion audit compared 49 effective readback values. Earlier hardware gesture and restoration tests are separate from this release's SDK and native-editor verification.

The release verification contains no new acoustic capture, full-duration soak, new end-to-end listening session in Ableton or claims for macOS. SDK validation confirms plug-in integration behaviors rather than acoustic response. The compatibility statement concerns the tested Windows architecture and the previously measured iD2/ADM profile.

## 7. Reproducible live confirmation

Start a blank Set and note the iD Control state. Connect a stable physical source, select the same input on the matching EQ controller and monitor it directly in iD Control. Apply a bell boost and toggle between distinct gain values while listening. Read back the EQ gain in iD Control. For the compressor, use a threshold below the input level, 100% Mix and a clearly audible ratio, then check bypass. For reverb, raise one physical input send and check the monitor mix return.

Capture short recordings twice with matched input gain, first with Record FX disabled and then enabled. Compare the recorded signals and document which controls changed. Repeat playback on a software-only track with the hardware controller inserted and verify that the existing clip's DAW output is unchanged. For ownership, add a second EQ instance targeting the same input. Activate it and confirm the first becomes read-only. Save, close and reopen the Set. Confirm the controllers persist and open without write access. Restore the initial iD Control settings at the end of the test.

## References

1. Audient. [iD2 iD Control and Mixer documentation][mixer].
2. Audient. [How to use iD Control's DSP effects][dsp].
3. Steinberg. [VST3 Developer Portal][steinberg].
4. Ableton. [Using VST plug-ins on Windows][ableton].
5. 1ps3. [iD-Interface, MIT-licensed protocol reference][protocol].

[mixer]: https://docs.audient.com/id2/id-control-mixer/
[dsp]: https://support.audient.com/hc/en-us/articles/55584108842516-How-Do-I-Use-iD-Control-s-DSP-Effects
[steinberg]: https://steinbergmedia.github.io/vst3_dev_portal/
[ableton]: https://help.ableton.com/hc/en-us/articles/209071729-Using-VST-plug-ins-on-Windows
[protocol]: https://github.com/1ps3/iD-Interface
