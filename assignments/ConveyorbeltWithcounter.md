# Conveyor Belt with Counter

Count each part that rides the running belt past the photo-eye S1, once, in `CounterValue` (shown on the panel's COUNT display).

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
| `S1CounterSignal` | `%IX0.0` | discrete 0 | PLC reads | I0.0 counter signal (photo-eye over the belt) |
| `CounterValue` | `%QW0` | holding 0 | PLC writes | Q256 parts counted |
| `PartsRemoved` | `%IW0` | input 0 | PLC reads | parts removed at the end of the belt (%IW0) |

## Panel lamps and displays

An OIP pilot light or display can only show a PLC **output**. To light the panel's sensor lamps and displays, copy each signal to its output every scan:

| Write this output | Address | With |
|---|---|---|
| `S1Lamp` | `%QX1.0` | `S1CounterSignal` |
| `RemovedDisplay` | `%QW1` | `PartsRemoved` |

## Notes

- `%IXb.n` is discrete input `b*8+n`, `%QXb.n` is coil `b*8+n`, `%IWn` is input register `n`, and `%QWn` is holding register `n`.
- Normally closed contacts (the stop and E-stop buttons, and some limit switches) read TRUE when healthy or not actuated, as in PLC-Lab.
