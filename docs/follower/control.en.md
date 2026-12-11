# Motion control

Complete [Setup and self-check](setup.md), including the [motion check](setup.md#motion-check), first.

!!! danger "This drives a real motor"
    Clear the fingers' range of motion, keep your hands away, and be ready to cut the 24V. On a robot, test first with the robot stationary.

## Keyboard control {#first-motion}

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

The default is impedance control. To grasp with a set force, add `--mode force-position --grasp-torque 0.6` (N·m, no more than 3.6).

### Full-chain check {#full-chain}

Add `--rerun` to view all of this follower gripper's data live in [Rerun](https://rerun.io):

```bash
python python/examples/gripper_console.py left --mode force-position --rerun
```

| Plot / view | Expected |
|---|---|
| Opening and target opening | Follows the target with no load; stops short of it when grasping |
| Measured and commanded torque | Rise to the set grip force when grasping |
| Controller state | `HOLDING_FORCE` while grasping, `FAULT` on a fault |
| Wrist camera | Steady at 30Hz |
| Visuotactile image, marker flow, resultant force | Respond when grasping, fall back after release |

Before putting the gripper into service, grasp an object and check each item. **Do not touch the gel at startup**. Other options match `rerun_viewer.py`; see [SDK examples → Full-chain check](../sdk/index.md#full-chain).

## Two control modes {#choose}

| | Impedance control (default) | Force-position control |
|---|---|---|
| Suited to | Following an opening: teleoperation, following the leader gripper, running a policy | Grasping with a set force |
| When blocked by an object | Presses with 3.6N·m | Presses with the set grip force and reports that it is holding |

Opening: **0 = closed, 1 = open**.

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

For teleoperation or a policy, call `c.set_target(opening)` once per control cycle.

<span id="force-position"></span>

**Force-position control**

```python
cfg = t.ForcePositionConfig.for_spec(g.motor.get_spec())
cfg.grasp_torque_nm = 0.6                   # grip force, no more than 3.6 N·m

g.motor.clear_fault()
with t.ForcePositionController(g, cfg) as c:
    g.motor.enable()
    c.set_target(0.0)                       # close to grasp
    time.sleep(2)
    print("holding" if c.snapshot().holding else "nothing gripped")
    c.release()                             # release
    time.sleep(2)
```

For thin objects, use `c.set_target(opening, grip=True)` to mark the target opening as the expected contact position.

!!! danger "The gripper releases when control stops or the link drops"
    Leaving the `with` block, program exit, pressing `d` / `q` in the console or a USB disconnect **drops whatever the gripper is holding**. Put the object somewhere safe before stopping control.

!!! warning "Holding for a long time reduces the grip force"
    The firmware reduces output as the motor heats up. For continuous holds of tens of minutes, lower the grip force to about 0.6N·m.

## Faults and recovery {#fault}

On an anomaly the controller stops and releases torque; `c.snapshot().state` becomes `FAULT` and the reason is in `c.snapshot().fault_reason`. After fixing the cause, call `g.motor.clear_fault()` then `c.reset()`; if that fails, power-cycle. Common causes are in [Troubleshooting](troubleshooting.md#fault); interface details in [API and examples](api.md).
