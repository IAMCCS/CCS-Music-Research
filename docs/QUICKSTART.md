# Audient iD2 quick start

For BRUMA, CUT, SEAM, HUSH, ORBIT and RECALL see the [software guide](SOFTWARE.md).

## Requirements and installation

- Windows x64 with a compatible 64-bit VST3 host. The plug-ins use the official Audient Windows driver and iD Control with an attached Audient iD2.
- The controller accepts a device running at 44.1, 48, 88.2 or 96 kHz. The verified hardware reference is iD2 firmware 1.0.0 with Audient Device Manager 2.1.0.
- Extract the release ZIP before copying. Close any DAW using an earlier release. If updating, back up your three current IAMCCS bundles outside the VST3 search path. Copy the three iD2 controller `.vst3` folders in `VST3` to `C:\Program Files\Common Files\VST3`. Preserve each folder's `Contents` layout.
- The ZIP includes `SHA256SUMS.txt` for every payload file. Compare the ZIP checksum from the official release page with PowerShell `Get-FileHash -Algorithm SHA256 -LiteralPath 'IAMCCS-iD2-DSP-Controllers-1.3.5-win-x64.zip'` before extracting.
- Open Ableton Live. Enable **Use VST3 Plug-In System Folders** in **Settings → Plug-Ins**, then select **Rescan**. Search `IAMCCS_iD2_DSP` in the browser. [Ableton's Windows VST installation guide](https://help.ableton.com/hc/en-us/articles/209071729-Using-VST-plug-ins-on-Windows)

## Try EQ and compression

1. Connect a microphone or instrument to iD2 input 1 or 2. Start at a safe listening level and check that the corresponding input appears in iD Control.
2. Monitor that input in iD Control. If DAW monitoring adds a delayed second copy of the input, turn off DAW monitoring on the test track.
3. Insert `IAMCCS_iD2_DSP-eq`. Choose the physical input. Press **Activate DSP**. Set a band to **Bell**, choose a midrange frequency and move the gain while listening. Confirm that the corresponding settings move in iD Control.
4. Insert `IAMCCS_iD2_DSP-comp`. Select the same input. Activate it, set **Mix** above zero and lower **Threshold** while sending a signal that crosses it.
5. For a new recording with EQ and compression printed, enable **Record FX** in iD Control before recording. Use it off to capture dry. The controller displays the flag and leaves its setting to the user.

## Try Comfort Reverb

1. Ensure the physical input is present in the hardware monitor mix and the reverb return is audible there.
2. Insert `IAMCCS_iD2_DSP-Rev`, select **Activate DSP**, then raise the send for the physical input you are monitoring.
3. Change **Decay**, **Damping** and **Blend**. Check the effect in the monitor mix. Comfort Reverb is shared by the device and is intended for monitoring. DAW export receives the input captured in the DAW, without the monitor reverb.

## If something seems wrong

| Symptom | Check |
| --- | --- |
| The controller loads but clips or instruments sound unchanged | Use an external source connected to an iD2 physical input. The VST3 track audio is transparent. Use a DAW software effect for files and virtual instruments. |
| The plug-in window closes when you select another track | Show that track's Device View and reopen the plug-in editor. Closing the window does not remove the device from the Set. |
| The controller went read-only after activation on another track | One instance writes each physical input/effect target. Select the track/device you want and explicitly activate its instance. |
| Reverb is inaudible | Check the physical input send, shared comfort reverb return and active iD Control monitor mix. A send at **Off** makes no contribution. |
| Input is dry in a new recording | Check **Record FX** in iD Control and confirm that the file is a fresh recording from the correct physical input. |
| Hardware is unavailable | Check that the official Audient connection works, then confirm the current hardware rate. See [Audient iD Control](https://docs.audient.com/id2/id-control-mixer/). |

Closing only an editor or selecting another track leaves monitoring active. Starting with 1.3.5, unloading the owning plug-in during normal Set/project or DAW shutdown switches off its EQ/COMP or enabled reverb sends. Reopening a saved Set restores the controller instance with write access inactive. See [DSP lifecycle](DSP-LIFECYCLE.md) for ownership handoff and crash limits. To remove the plug-ins, close the host and move the three iD2 controller bundles out of its scan path. Restore a backed-up bundle set to return to the previous version, then rescan.
