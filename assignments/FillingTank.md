# Filling Tank

Fill the tank to 95 litres, agitate it in three rounds, drain it, and signal that the process is complete.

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
| `S2Y1Open` | `%IX0.1` | discrete 1 | PLC reads | I0.1 Y1 inlet valve fully open |
| `S3Y2Open` | `%IX0.2` | discrete 2 | PLC reads | I0.2 Y2 drain valve fully open |
| `FillingLevel` | `%IW0` | input 0 | PLC reads | I256 tank content, 0..100 litres |
| `P1AgitatorActive` | `%QX0.0` | coil 0 | PLC writes | Q0.0 agitator cycle active lamp |
| `P2ProcessCompleted` | `%QX0.1` | coil 1 | PLC writes | Q0.1 process completed lamp |
| `M1PumpInlet` | `%QX0.2` | coil 2 | PLC writes | Q0.2 inlet pump |
| `M2PumpDrain` | `%QX0.3` | coil 3 | PLC writes | Q0.3 drain pump |
| `M3Agitator` | `%QX0.4` | coil 4 | PLC writes | Q0.4 agitator |
| `Y1Inlet` | `%QX0.5` | coil 5 | PLC writes | Q0.5 inlet valve |
| `Y2Drain` | `%QX0.6` | coil 6 | PLC writes | Q0.6 drain valve |
| `CountAgitatorProcesses` | `%QW0` | holding 0 | PLC writes | Q256 agitation rounds completed |

## Panel lamps and displays

An OIP pilot light or display can only show a PLC **output**. To light the panel's sensor lamps and displays, copy each signal to its output every scan:

| Write this output | Address | With |
|---|---|---|
| `S2Lamp` | `%QX1.0` | `S2Y1Open` |
| `S3Lamp` | `%QX1.1` | `S3Y2Open` |
| `LevelDisplay` | `%QW1` | `FillingLevel` |

Optional: the step displays show your sequence's active step (any numbering you like):

- `MainStepDisplay` (`%QW2`)
- `SubStepDisplay` (`%QW3`)
- `M8StepDisplay` (`%QW4`)

## Notes

- `%IXb.n` is discrete input `b*8+n`, `%QXb.n` is coil `b*8+n`, `%IWn` is input register `n`, and `%QWn` is holding register `n`.
- Normally closed contacts (the stop and E-stop buttons, and some limit switches) read TRUE when healthy or not actuated, as in PLC-Lab.
