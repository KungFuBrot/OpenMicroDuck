# OpenMicroDuck

Rebuild of [XGO-Duck](https://github.com/LuwuDynamics/xgoduck_hardware), a 3D-printable walking duck robot by Luwu Dynamics, adapted from Pollen Robotics' [Microduck](https://github.com/pollen-robotics/microduck).

**Status:** idea. Nothing ordered, printed or built yet. This repo mainly documents the build.

## Hardware (according to upstream)

- Arduino UNO Q
- 15 Feetech 1910 serial servos (10 legs, 4 neck and head, 1 beak)
- Luwu expansion board with IMU
- 8.4 V Li-ion battery and charger
- Printed parts in PLA and TPU; upstream print projects are set up for a Bambu Lab P1P

The full parts list is in the upstream [BOM](https://github.com/LuwuDynamics/xgoduck_hardware/blob/master/BOM.md).

## Upstream repositories

| Repository | Content |
| --- | --- |
| [xgoduck_hardware](https://github.com/LuwuDynamics/xgoduck_hardware) | STL/3MF, PCB, BOM, assembly |
| [xgoduck_runtime_arduino](https://github.com/LuwuDynamics/xgoduck_runtime_arduino) | Firmware, control, calibration |
| [xgoduck_rl](https://github.com/LuwuDynamics/xgoduck_rl) | Simulation and training |

## Licence note

Upstream releases its hardware design files under **CC BY-NC-SA 4.0**: attribution, non-commercial use, same licence for adaptations. No upstream files are copied into this repo, only links.

## Open questions

- Total cost of parts and shipping.
- Which version: V2 (standard) or V5 (audio/video)?
- Buy the finished expansion board or have it manufactured?
