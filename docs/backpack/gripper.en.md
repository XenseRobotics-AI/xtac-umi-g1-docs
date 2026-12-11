# Gripper buttons, LEDs and voice {#buttons-leds}

The gripper's two side buttons start, stop and delete recordings; the LED and voice prompts report the state. The backpack handles all of it, so no browser needs to be online. Wiring and telling left from right are in [Gripper connection and serial numbers](../common/gripper.md).

![Leader gripper controls (port / buttons / LED)](../assets/hardware/master-controls.webp){ width="480" }

## Buttons {#buttons}

| Gesture | Action |
|---|---|
| **Long-press the right gripper** | Start recording |
| **Long-press the left gripper** | Stop recording |
| **Double-click the left gripper** | Enter delete confirmation (purple blink; exits after 5s without input) |
| **Double-click** again while confirming | Delete the previous episode (solid purple for 3s, also the cool-down; double-clicks are ignored) |
| **Long-press the left gripper** while confirming | Cancel the delete |
| **Long-press the right gripper** while confirming | Abandon the delete and start a new recording right away (the previous episode is kept) |
| **Right gripper single press** while recording | Place a subtask marker (a sub-step boundary), with a tone |

- While recording, double-clicks and right long-presses are silently ignored to prevent accidental input.
- With nothing to delete, a double-click is refused (rapid yellow flashing).
- Which gripper does what (right starts / left stops), the timings and the LED patterns are fixed; the values in effect are on System → [Capture settings](system.md#capture-settings).

## LEDs {#leds}

| LED | Color and pattern | Meaning |
|---|---|---|
| <span class="tc-lamp green solid"></span> | Green · Steady | Standby, ready to record |
| <span class="tc-lamp green breathe"></span> | Green · Breathing | Recording (one bright-dark cycle per second) |
| <span class="tc-lamp white flash"></span> | White · Flash | Saved (on for 0.4s) |
| <span class="tc-lamp amber solid"></span> | Yellow · Steady | Recording failed to start (on for 2s), or a fatal problem while recording (stays on) |
| <span class="tc-lamp amber pulse"></span> | Yellow · Pulse | Suspect data; the episode is questionable (on 0.2s, off 0.8s, 3 times) |
| <span class="tc-lamp amber strobe"></span> | Yellow · Rapid flashing | Action refused, e.g. a double-click with nothing to delete (0.1s on/off, 3 times) |
| <span class="tc-lamp purple blink"></span> | Purple · Blinking | Delete confirmation, waiting for the second double-click (0.3s on/off, cancels on timeout) |
| <span class="tc-lamp purple solid"></span> | Purple · Steady | 3-second cool-down after deleting; double-clicks are ignored |
| <span class="tc-lamp red solid"></span> | Red · Steady | System problem (e.g. a gripper dropped out, lit by the backpack) |
| <span class="tc-lamp red burst"></span> | Red · Burst flashing | Gripper-side problem (lit by the gripper itself, not via the backpack) |
| <span class="tc-lamp cyan ota"></span> | Cyan · Blinking | Gripper firmware is being flashed; overrides every other pattern |

Red only means a fault. Rapid flashing is dense, the pulse sparse; System → [Capture settings](system.md#capture-settings) has a legend that plays each pattern at its real rhythm.

## Voice prompts {#voice-cues}

By default prompts **play through the Pico headset**; when the headset is not connected, unsupported or playback fails (for example "Pico connection failed"), the backpack's speaker plays them instead. You can also send everything to the backpack.

| When | What it says |
|---|---|
| Recording starts | "Recording started." |
| An episode finishes | "Recording complete. Please reset the scene." Reset for the next one |
| A fatal problem while recording | "Recording failed." The episode is unusable |
| A gripper drops off while recording | "Left gripper disconnected" or "Right gripper disconnected"; "Gripper connection failed." when the side is unknown |
| Recording refused: left and right trackers are opposite to their gripper bindings | "Grippers swapped left and right" |
| Recording refused: hands outside the starting range | "Gripper start position outside the valid range" |
| The headset drops off while recording | "Pico connection failed." |
| A tracker drops off while recording | "Tracker connection failed." The headset may still be connected; check the tracker first |
| Right gripper single press to mark a subtask | Subtask marker tone (no speech) |

- On/off, language (Chinese / English, following the interface language by default), volume, audio output and per-phrase preview are in System → [Capture settings](system.md#voice).
- The phrases and when they play are fixed.
