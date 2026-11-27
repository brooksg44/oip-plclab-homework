# Drill Machine

Drill a workpiece automatically (spin up, drill, retract, purge the chips with the fan) or operate drill, feed and fan by hand in manual mode, under control on/off and an emergency stop.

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
| `S1ControlOn` | `%IX0.0` | discrete 0 | PLC reads | I0.0 CONTROL ON pushbutton |
| `S2ControlOff` | `%IX0.1` | discrete 1 | PLC reads | I0.1 CONTROL OFF, NC: TRUE is healthy |
| `S3EmergencyStop` | `%IX0.2` | discrete 2 | PLC reads | I0.2 E-STOP, NC: TRUE is healthy |
| `S4ManualAuto` | `%IX0.3` | discrete 3 | PLC reads | I0.3 selector, TRUE selects manual |
| `S5DrillUpDownManual` | `%IX0.4` | discrete 4 | PLC reads | I0.4 selector, TRUE = drill down (manual) |
| `S6DrillOnManual` | `%IX0.5` | discrete 5 | PLC reads | I0.5 manual drill on |
| `S7DrillOffManual` | `%IX0.6` | discrete 6 | PLC reads | I0.6 manual drill off |
| `S8FanOnManual` | `%IX0.7` | discrete 7 | PLC reads | I0.7 manual fan on |
| `S9FanOffManual` | `%IX1.0` | discrete 8 | PLC reads | I1.0 manual fan off |
| `S10DrillRetracted` | `%IX1.1` | discrete 9 | PLC reads | I1.1 drill retracted limit |
| `S11DrillExtended` | `%IX1.2` | discrete 10 | PLC reads | I1.2 drill extended limit |
| `S12StartAutomatic` | `%IX1.3` | discrete 11 | PLC reads | I1.3 automatic-cycle start |
| `P1ControlOn` | `%QX0.0` | coil 0 | PLC writes | Q0.0 control-on lamp |
| `P2ManualOn` | `%QX0.1` | coil 1 | PLC writes | Q0.1 manual-mode lamp |
| `M1Drill` | `%QX0.2` | coil 2 | PLC writes | Q0.2 drill motor |
| `A1DrillExtendRetract` | `%QX0.3` | coil 3 | PLC writes | Q0.3 TRUE lowers the drill |
| `M2Fan` | `%QX0.4` | coil 4 | PLC writes | Q0.4 fan motor |
| `ChipsRemoved` | `%IW0` | input 0 | PLC reads | chips the fan has removed (%IW0) |

## Panel lamps and displays

An OIP pilot light or display can only show a PLC **output**. To light the panel's sensor lamps and displays, copy each signal to its output every scan:

| Write this output | Address | With |
|---|---|---|
| `S10Lamp` | `%QX1.0` | `S10DrillRetracted` |
| `S11Lamp` | `%QX1.1` | `S11DrillExtended` |
| `ChipsDisplay` | `%QW2` | `ChipsRemoved` |

Optional: the step displays show your sequence's active step (any numbering you like):

- `MainStepDisplay` (`%QW0`)
- `AutoStepDisplay` (`%QW1`)

## Leave the loose piece on the floor

One cut piece or chip lies on the floor on purpose. OIP only loads a part type that has a part placed in the scene, and without that piece no pieces or chips can appear.

## Notes

- `%IXb.n` is discrete input `b*8+n`, `%QXb.n` is coil `b*8+n`, `%IWn` is input register `n`, and `%QWn` is holding register `n`.
- Normally closed contacts (the stop and E-stop buttons, and some limit switches) read TRUE when healthy or not actuated, as in PLC-Lab.
