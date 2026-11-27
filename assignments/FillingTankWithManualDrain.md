# Filling Tank with Manual Drain

Keep the tank topped up to the level switch S1 with the inlet valve and pump, while the operator drains it by hand.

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
| `S1LevelIndicator` | `%IX0.0` | discrete 0 | PLC reads | I0.0 level switch, returns 0 on water contact (TRUE while dry) |
| `Y1Valve` | `%QX0.0` | coil 0 | PLC writes | Q0.0 inlet valve, 1 = open |
| `M1Pump` | `%QX0.1` | coil 1 | PLC writes | Q0.1 inlet pump |
| `ManualDrain` | `%IX0.1` | discrete 1 | PLC reads | DRAIN button on the panel (maintained) |
| `DrainValve` | `%QX0.2` | coil 2 | PLC writes | drain valve, follows the DRAIN button (plant wiring) |
| `FillingLevel` | `%IW0` | input 0 | PLC reads | tank content, litres |

## Signals PLC-Lab handled for you

In PLC-Lab the scene did these itself. In OIP every device follows a PLC output, so your PLC must drive them:

- `DrainValve` (`%QX0.2`) opens the drain. In PLC-Lab the DRAIN button opened it directly. Here, set `DrainValve` to follow the DRAIN button (`ManualDrain`, `%IX0.1`).

## Panel lamps and displays

An OIP pilot light or display can only show a PLC **output**. To light the panel's sensor lamps and displays, copy each signal to its output every scan:

| Write this output | Address | With |
|---|---|---|
| `S1Lamp` | `%QX1.0` | `S1LevelIndicator` |
| `LevelDisplay` | `%QW0` | `FillingLevel` |

## Notes

- `%IXb.n` is discrete input `b*8+n`, `%QXb.n` is coil `b*8+n`, `%IWn` is input register `n`, and `%QWn` is holding register `n`.
- Normally closed contacts (the stop and E-stop buttons, and some limit switches) read TRUE when healthy or not actuated, as in PLC-Lab.
