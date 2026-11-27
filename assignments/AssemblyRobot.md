# Assembly Robot

A robot turns to a tire magazine, takes a tire, turns to a car and mounts the tire on its empty wheel hub. Positioning is by the robot angle `PosJointInDegree` against your `TargetPosJoint`; the drive creeps for the last 3 degrees, so your PLC can stop it on an exact match.

This scene comes from the PLC-Lab homework of the same name. Your PLC controls it over Modbus TCP, with OIP as the server.

## Setup

1. Open this `.oip` in the Open Industry Project **desktop app**.
2. Under **Simulation › PLC Controllers…**, give `PLC1` port **5020** (unit 1).
3. Point your PLC's Modbus TCP client at that computer, port 5020, unit 1, and press **Play**.
   If no poll arrives for 1 s, OIP turns every output off. A scene reload stops the simulation, so
   press **Play** again.
4. To operate a button, select it and press **C**, or press **E** on it in Pilot mode (**P**).

## Inputs and outputs

The PLC-Lab addresses are kept.

| Tag | OIP address | Modbus | Direction | Meaning |
|---|---|---|---|---|
| `S1Start` | `%IX0.0` | discrete 0 | PLC reads | I0.0 START pushbutton |
| `Reserved` | `%IX0.1` | discrete 1 | PLC reads | I0.1 reserved (unused) |
| `S3A1Retracted` | `%IX0.2` | discrete 2 | PLC reads | I0.2 pickup arm retracted |
| `S4A1Extended` | `%IX0.3` | discrete 3 | PLC reads | I0.3 pickup arm extended |
| `S5CarInPos` | `%IX0.4` | discrete 4 | PLC reads | I0.4 a car is in position |
| `S6TireInPickupPos` | `%IX0.5` | discrete 5 | PLC reads | I0.5 a tire is in the pickup position |
| `S7TireRemovalOpen` | `%IX0.6` | discrete 6 | PLC reads | I0.6 tire removal open |
| `S8TireRemovalClose` | `%IX0.7` | discrete 7 | PLC reads | I0.7 tire removal closed |
| `S9A3Retracted` | `%IX1.0` | discrete 8 | PLC reads | I1.0 A3 retracted (no A3 in this scene) |
| `S10A3Extended` | `%IX1.1` | discrete 9 | PLC reads | I1.1 A3 extended (no A3 in this scene) |
| `PosJointInDegree` | `%IW0` | input 0 | PLC reads | I256 robot angle, whole degrees |
| `M1Right` | `%QX0.0` | coil 0 | PLC writes | Q0.0 robot turns right (angle up) |
| `M1Left` | `%QX0.1` | coil 1 | PLC writes | Q0.1 robot turns left (angle down) |
| `A1PickupRoboter` | `%QX0.2` | coil 2 | PLC writes | Q0.2 pickup arm extend |
| `A2TireRemoval` | `%QX0.3` | coil 3 | PLC writes | Q0.3 tire removal open |
| `A3RoboterForwardBack` | `%QX0.4` | coil 4 | PLC writes | Q0.4 A3 robot forward / back (this scene has no A3) |
| `TargetPosJoint` | `%QW0` | holding 0 | PLC writes | Q256 target angle, degrees (the drive creeps near it) |
| `TiresMounted` | `%IW1` | input 1 | PLC reads | tires the robot has mounted (%IW1) |

## Panel lamps and displays

An OIP pilot light or display can only show a PLC **output**. To light the panel's sensor lamps and displays, copy each signal to its output every scan:

| Write this output | Address | With |
|---|---|---|
| `S3Lamp` | `%QX1.0` | `S3A1Retracted` |
| `S4Lamp` | `%QX1.1` | `S4A1Extended` |
| `S5Lamp` | `%QX1.2` | `S5CarInPos` |
| `S6Lamp` | `%QX1.3` | `S6TireInPickupPos` |
| `S7Lamp` | `%QX1.4` | `S7TireRemovalOpen` |
| `S8Lamp` | `%QX1.5` | `S8TireRemovalClose` |
| `PosDisplay` | `%QW1` | `PosJointInDegree` |
| `CountDisplay` | `%QW4` | `TiresMounted` |

Optional: the step displays show your sequence's active step (any numbering you like):

- `MainStepDisplay` (`%QW2`)
- `SubStepDisplay` (`%QW3`)

## Notes

- `%IXb.n` is discrete input `b*8+n`, `%QXb.n` is coil `b*8+n`, `%IWn` is input register `n`, and `%QWn` is holding register `n`.
- Normally closed contacts (the stop and E-stop buttons, and some limit switches) read TRUE when healthy or not actuated, as in PLC-Lab.
