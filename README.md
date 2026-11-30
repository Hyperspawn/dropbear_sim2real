# dropbear_sim2real

Dropbear's digital twin: motor models, calibration and every sim-to-real finding.

[Dropbear](https://github.com/Hyperspawn/Dropbear) › [Learning and control](https://github.com/Hyperspawn/dropbear-wbc) › **dropbear_sim2real**

[![code: PolyForm Noncommercial](https://img.shields.io/badge/code-PolyForm%20Noncommercial%201.0-1f6feb)](LICENSE) [![assets: CC BY-NC-SA 4.0](https://img.shields.io/badge/assets-CC%20BY--NC--SA%204.0-8250df)](LICENSE-ASSETS)
 ![Dropbear v2](https://img.shields.io/badge/Dropbear-v2-0d1117)

Dropbear's digital twin: how the simulated robot is built to behave like the real one, every known place where it
does not yet, and what a result in simulation does and does not prove. The twin itself (the plant USD, the motor
model, the training) lives in [dropbear-wbc](https://github.com/Hyperspawn/dropbear-wbc); this repository tracks its
fidelity.

## What the twin models

| Part | How | Where |
|---|---|---|
| Kinematics | the robot's own USD with all **27 loop-closure joints** (knee and elbow four-bars, the parallel ankle, the head's Stewart platform), solved by PhysX every step; never a URDF | dropbear-wbc `docs/CONTRACTS.md` §0 |
| CAD export fixes | a locked knee axis, joint friction, orphaned bodies, one wrong inertia: fixed in memory at spawn, the USD is never edited | CONTRACTS §0.1 |
| Motors | per motor: the datasheet torque-speed envelope (peak, then a line through the rated point to zero at no-load), rotor inertia × ratio², Coulomb + viscous friction randomized 0.5-1.5×, a PD loop at 200 Hz inside the motor's own gain range, 0-10 ms command delay, each 50 Hz target ramped over 20 ms | `robots/hw_motor_specs.py`, `ACTUATORS.md` §7 |
| Motor mass | each swapped motor's mass replaces the CAD motor's on the body that holds it | ACTUATORS §7 |
| Calibration | the semantic joint calibration `e51033d4`: joint zero poses and directions between the CAD, the motors and the motion data | `data/calibration/` |
| Hands | a lump of mass at each wrist (`--hand_mass_kg`) | ACTUATORS §7 |

## Known gaps between the twin and the robot

| # | Gap | Evidence | Status / fix |
|---|---|---|---|
| 1 | Ankle tie rods were revolute in the export; the robot has ball joints | worst closure gap 21.3 mm | **fixed**: retyped spherical, gap 1.19 mm (CONTRACTS §0.2) |
| 2 | A passive damping of 50 was assumed but never applied by Isaac | measured | **fixed**: 0 in every simulator (CONTRACTS §0.3) |
| 3 | **Right elbow binds** in the plant: the two loop joints that pin the forked hanger sit 2.3-4.7 mm off their shared pin, 3.06 mm apart on the right (1.46 mm left) | the right elbow asks 1.8× the left's torque | **open**: the CAD's fork is coaxial, so the real elbow should not bind; move the anchors at spawn (dropbear_cad `tools/elbow_fork_check.py`) |
| 4 | **Ankle motor B moved 10 mm out** in v2's CAD; the plant has it where it was | moved vs simulated: at most 0.34° (left) / 0.58° (right) of motor angle over 17 motions | **open**: move `Revolute111`'s anchor 10 mm along its pin, outboard, with the 210 mm rod (dropbear_cad `docs/CAD_FINAL_HARDWARE.md`) |
| 5 | **Shoulder pitch 15.7 mm further out** in v2's CAD | geometry only | **open**: the arm offset is in the CAD and the replays, not the plant |
| 6 | **Ankle rod tops are pins** on the robot; the twin has balls | pins bind ankle roll at about ±8° | **open**: fit rod-end ball joints, or train with an 8° roll clamp (branch `dropbear-brief/sim2real-hardening`, untested in Isaac) |
| 7 | **Hip pitch range**: the simulator stops at +30°, the CAD's real stop is +46° (and -50°) | dropbear_cad `mount_boost.py` stops | **open**: widen the sim limit |
| 8 | **Mass**: CAD 56.2 kg (59.6 kg on v2 with the motor swaps); estimated 60-65 kg real | at 65 kg the walker survives the hardest shoves 38 % of the time vs 60 % | **open**: weigh the robot |
| 9 | **Motor data** are datasheet values: no measured torque curve, friction, backlash or delay | none measured | **open**: [actuator-testbench](https://github.com/Hyperspawn/actuator-testbench) `procedures/TWIN.md` + `tools/fit_twin.py` |
| 10 | **Motor firmware**: the ESP32 sketch wrote the comms-timeout value to the wrong bytes (timeout protection off); the 20 ms target ramp must run on the robot | code review | **open** before powering the legs (dropbear-wbc HANDOFF) |
| 11 | **CAN timing**: 8 MHz MCP2515 at 1 Mbit/s is out of spec | robit-man's audit, live run did not pass the gate | **open**: 16 MHz clock ([actuator-testbench](https://github.com/Hyperspawn/actuator-testbench/blob/main/procedures/CAN_BUS.md)) |
| 12 | **Hands** are lumps of mass: no grip forces, finger motors or contact | | open |
| 13 | **Knee range**: 47° of bend caps squats, jumps and stairs above about 10 cm | the plant | a design limit, not a twin error: only a new knee linkage changes it |

## What a simulation result proves

A result from the twin **shows**:
- the policy works with every closed loop solved, datasheet motor limits, friction, latency and the target ramp;
- the motors stay within their envelopes and heat limits in the recorded motions (dropbear_actuators);
- the parts survive the recorded loads (dropbear_cad finite elements) and nothing collides in the recorded motions.

It **does not show**:
- anything on the real robot: no policy has run on the hardware yet;
- motor behaviour beyond the datasheets (gaps 9-11);
- that the plant matches v2 geometry (gaps 3-7);
- real hands, real contact, or the real mass (gaps 8, 12).

Every result in the Dropbear repositories says which of these it is.

## Next measurements, in order

1. Weigh the robot (gap 8).
2. One leg on the bench: torque curve, friction, delay for the X8-120, X10-200 and X6-60 (gap 9).
3. Fix the firmware timeout bytes and the CAN clock, then pass the five-minute bus gate (gaps 10, 11).
4. Bring the plant to v2 geometry: elbow anchors, ankle-B, shoulder offset, hip-pitch limit (gaps 3-5, 7).
5. Decide rod ends vs pins at the ankle and train with the matching model (gap 6).

## How it fits

Part of **Learning and control** (Training, policies, teleop and the control stack). Hub: [dropbear-wbc](https://github.com/Hyperspawn/dropbear-wbc). Neighbours: [dropbear-wbc](https://github.com/Hyperspawn/dropbear-wbc), [dropbear_motions](https://github.com/Hyperspawn/dropbear_motions), [dropbear-locomotion](https://github.com/Hyperspawn/dropbear-locomotion), [dropbear-research](https://github.com/Hyperspawn/dropbear-research), [dropbear_control](https://github.com/Hyperspawn/dropbear_control), [dropbear_teleop](https://github.com/Hyperspawn/dropbear_teleop), [dropbear_testing](https://github.com/Hyperspawn/dropbear_testing), [llm-control](https://github.com/Hyperspawn/llm-control).
The whole ecosystem: [Dropbear](https://github.com/Hyperspawn/Dropbear) (start there) · docs: [dropbear_docs](https://github.com/Hyperspawn/dropbear_docs).

## Credits

The plant findings and the motor twin: dropbear-wbc. The CAN audit: robit-man.

## Licence

Code: [PolyForm Noncommercial 1.0.0](LICENSE). Everything else (CAD, models, docs, images, video, data, weights): [CC BY-NC-SA 4.0](LICENSE-ASSETS). Noncommercial use, sharing and remixing are welcome; commercial use needs a license from [Hyperspawn](https://hyperspawn.co) (priyanshu@hyperspawn.co). Files published here before 2026-11-30 keep the MIT licence they were published under (LICENSE-2025). "Dropbear" and "Hyperspawn" are trademarks: see [TRADEMARKS.md](TRADEMARKS.md).
