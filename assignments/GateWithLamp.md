# Gate with Lamp

One button operates a barrier gate: it opens a closed gate and closes an open one, with a warning lamp flashing while it closes.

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
| `S1OpenTheGate` | `%IX0.0` | discrete 0 | PLC reads | I0.0 OPERATE GATE pushbutton |
| `S2GateIsOpen` | `%IX0.1` | discrete 1 | PLC reads | I0.1 gate fully open |
| `S3GateIsClosed` | `%IX0.2` | discrete 2 | PLC reads | I0.2 gate fully closed |
| `M1OpenGate` | `%QX0.0` | coil 0 | PLC writes | Q0.0 drive: open the gate |
| `M1CloseGate` | `%QX0.1` | coil 1 | PLC writes | Q0.1 drive: close the gate |
| `P1` | `%QX0.2` | coil 2 | PLC writes | Q0.2 warning lamp, flashes while the gate closes |

## Panel lamps and displays

An OIP pilot light or display can only show a PLC **output**. To light the panel's sensor lamps and displays, copy each signal to its output every scan:

| Write this output | Address | With |
|---|---|---|
| `S2Lamp` | `%QX1.0` | `S2GateIsOpen` |
| `S3Lamp` | `%QX1.1` | `S3GateIsClosed` |

Optional: the step displays show your sequence's active step (any numbering you like):

- `MainStepDisplay` (`%QW0`)
- `SubStepDisplay` (`%QW1`)

## Notes

- `%IXb.n` is discrete input `b*8+n`, `%QXb.n` is coil `b*8+n`, `%IWn` is input register `n`, and `%QWn` is holding register `n`.
- Normally closed contacts (the stop and E-stop buttons, and some limit switches) read TRUE when healthy or not actuated, as in PLC-Lab.
