# Motion control

Complete [Setup and self-check](setup.md), including the [motion check](setup.md#motion-check), first.

!!! danger "This drives a real motor"
    Clear the fingers' range of motion, keep your hands away, and be ready to cut the 24V. On a robot, test first with the robot stationary.

## Keyboard control {#first-motion}

Use the keyboard console for the first motion.

```bash
python python/examples/gripper_console.py left
```

| Key | Action |
|---|---|
| `j` / `k` | Open / close one step |
| `o` / `c` | Fully open / fully close |
| `h` | Hold at the current position |
| `d` / `e` | Release the motor / resume control |
| `f` | Clear fault |
| `q` or `Esc` | Quit |

The default is impedance control. To grasp with a set force, add `--mode force-position --grasp-torque 0.6` (grip force in N·m, no more than 1.1).

### Full-chain check {#full-chain}

From SDK 0.4.4, add `--rerun` to view all of this follower gripper's data live in [Rerun](https://rerun.io) while you open and close it from the keyboard:

```bash
python python/examples/gripper_console.py left --mode force-position --rerun
```

| Plot / view | Expected |
|---|---|
| Opening and target opening | Follows the target with no load; stops short of it when grasping |
| Measured and commanded torque | Rise to the set grip force when grasping |
| Controller state | Text log: `HOLDING_FORCE` while grasping, `FAULT` on a fault |
| Wrist camera | Steady at 30Hz |
| Visuotactile image, marker flow, resultant force | Respond when grasping, fall back after release |

Before service or collection, grasp an object and check each item. The cameras and viewer open before the motor is enabled; **do not touch the gel at startup**. Other options (`--no-wrist`, `--save` and so on) match `rerun_viewer.py`; see [SDK examples → Full-chain check](../sdk/index.md#full-chain).

## Two control modes {#choose}

| | Impedance control (default) | Force-position control |
|---|---|---|
| Suited to | Following an opening: teleoperation, following the leader gripper, running a policy | Grasping with a set force |
| When blocked by an object | Presses with 1.1N·m | Presses with the set grip force and reports that it is holding |

The opening is expressed from 0 to 1: **0 = closed, 1 = open**.

## Control from a program {#basic}

<span id="impedance"></span>

**Impedance control**

```python
import time
import xense.taccap as t

g = t.FollowerGripper(t.find_follower().mcu_device)
cfg = t.ImpedanceConfig.for_spec(g.motor.get_spec())

g.motor.clear_fault()
with t.ImpedanceController(g, cfg) as c:   # stops and releases the motor automatically on leaving the with block
    g.motor.enable()
    c.set_target(0.0)                       # close
    time.sleep(2)
    print("opening", c.snapshot().observation.position)
    c.set_target(1.0)                       # open
    time.sleep(2)
```

For teleoperation or a policy, call `c.set_target(opening)` once per control cycle; no waiting is needed.

<span id="force-position"></span>

**Force-position control**

Only the config and controller differ:

```python
cfg = t.ForcePositionConfig.for_spec(g.motor.get_spec())
cfg.grasp_torque_nm = 0.6                   # grip force, no more than 1.1 N·m

g.motor.clear_fault()
with t.ForcePositionController(g, cfg) as c:
    g.motor.enable()
    c.set_target(0.0)                       # close to grasp
    time.sleep(2)
    print("holding" if c.snapshot().holding else "nothing gripped")
    c.release()                             # release
    time.sleep(2)
```

From SDK 0.5.0: `c.set_target(opening, grip=True)` marks the target opening as the expected contact position, for grasping thin objects; start and braking acceleration are configurable for smoother motion at the endpoints.

!!! danger "The gripper releases when control stops or the link drops"
    When the controller stops (leaving the `with` block, program exit), when you press `d` / `q` in the console, or when USB disconnects, the gripper releases and **drops whatever it is holding**. Put the object somewhere safe before stopping control.

!!! warning "Holding for a long time reduces the grip force"
    The firmware reduces output as the motor heats up. For continuous holds of tens of minutes, lower the grip force to about 0.6N·m.

For method signatures and state fields, see [API and examples](api.md).

## Faults and recovery {#fault}

On an anomaly the controller stops and releases torque; `c.snapshot().state` becomes `FAULT` and the reason is in `c.snapshot().fault_reason`. After fixing the cause, call `g.motor.clear_fault()` then `c.reset()` to continue; if that fails, power-cycle the gripper. Common causes are in [Troubleshooting](troubleshooting.md#fault).
