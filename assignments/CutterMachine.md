# Cutter Machine

Feed a bar with the feeder carriage and its clamp, clamp it at the cut line and cut it to length with the cutter. Control on/off and an emergency stop supervise the machine.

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
| `S2ControlOff` | `%IX0.1` | discrete 1 | PLC reads | I0.1 CONTROL OFF, NC: FALSE when pressed |
| `S3Start` | `%IX0.2` | discrete 2 | PLC reads | I0.2 START pushbutton |
| `S4EmergencyStop` | `%IX0.3` | discrete 3 | PLC reads | I0.3 E-STOP, NC: FALSE when struck |
| `S5A1Retracted` | `%IX0.4` | discrete 4 | PLC reads | I0.4 A1 feeder retracted, NC: FALSE at the limit |
| `S6A1Extended` | `%IX0.5` | discrete 5 | PLC reads | I0.5 A1 feeder extended, NC |
| `S7A2Retracted` | `%IX0.6` | discrete 6 | PLC reads | I0.6 A2 feeder clamp open, NC |
| `S8A2Extended` | `%IX0.7` | discrete 7 | PLC reads | I0.7 A2 feeder clamp closed, NC |
| `S9A3Retracted` | `%IX1.0` | discrete 8 | PLC reads | I1.0 A3 clamp open, NC |
| `S10A3Extended` | `%IX1.1` | discrete 9 | PLC reads | I1.1 A3 clamp closed, NC |
| `S11A4Retracted` | `%IX1.2` | discrete 10 | PLC reads | I1.2 A4 cutter up, NC |
| `S12A4Extended` | `%IX1.3` | discrete 11 | PLC reads | I1.3 A4 cutter down, NC |
| `S13ItemInPosition` | `%IX1.4` | discrete 12 | PLC reads | I1.4 bar at the stop (NO) |
| `P1ControlOn` | `%QX0.0` | coil 0 | PLC writes | Q0.0 CONTROL ON lamp |
| `A1Extend` | `%QX0.1` | coil 1 | PLC writes | Q0.1 A1 feeder forward |
| `A1Retract` | `%QX0.2` | coil 2 | PLC writes | Q0.2 A1 feeder back |
| `A2Extend` | `%QX0.3` | coil 3 | PLC writes | Q0.3 A2 feeder clamp |
| `A3Extend` | `%QX0.4` | coil 4 | PLC writes | Q0.4 A3 clamp |
| `A4Extend` | `%QX0.5` | coil 5 | PLC writes | Q0.5 A4 cutter |
| `PiecesInBin` | `%IW0` | input 0 | PLC reads | pieces removed by the bin (%IW0) |
| `PiecesCut` | `%IW1` | input 1 | PLC reads | pieces the cutter has cut (%IW1) |

## Panel lamps and displays

An OIP pilot light or display can only show a PLC **output**. To light the panel's sensor lamps and displays, copy each signal to its output every scan:

| Write this output | Address | With |
|---|---|---|
| `S5Lamp` | `%QX1.0` | `S5A1Retracted` |
| `S6Lamp` | `%QX1.1` | `S6A1Extended` |
| `S7Lamp` | `%QX1.2` | `S7A2Retracted` |
| `S8Lamp` | `%QX1.3` | `S8A2Extended` |
| `S9Lamp` | `%QX1.4` | `S9A3Retracted` |
| `S10Lamp` | `%QX1.5` | `S10A3Extended` |
| `S11Lamp` | `%QX1.6` | `S11A4Retracted` |
| `S12Lamp` | `%QX1.7` | `S12A4Extended` |
| `S13Lamp` | `%QX2.0` | `S13ItemInPosition` |
| `PiecesDisplay` | `%QW2` | `PiecesInBin` |

Optional: the step displays show your sequence's active step (any numbering you like):

- `G0Step` (`%QW0`)
- `G1Step` (`%QW1`)

## Leave the loose piece on the floor

One cut piece or chip lies on the floor on purpose. OIP only loads a part type that has a part placed in the scene, and without that piece no pieces or chips can appear.

## Notes

- `%IXb.n` is discrete input `b*8+n`, `%QXb.n` is coil `b*8+n`, `%IWn` is input register `n`, and `%QWn` is holding register `n`.
- Normally closed contacts (the stop and E-stop buttons, and some limit switches) read TRUE when healthy or not actuated, as in PLC-Lab.
