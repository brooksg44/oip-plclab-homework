# Crimp Device

Start crimps the workpiece for 2 s; after 5 s the UNLOAD lamp asks the operator to unload; CONFIRM finishes the cycle.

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
| `S2Confirm` | `%IX0.1` | discrete 1 | PLC reads | I0.1 CONFIRM pushbutton |
| `A1Crimp` | `%QX0.0` | coil 0 | PLC writes | Q0.0 crimp ram |
| `P1Unload` | `%QX0.1` | coil 1 | PLC writes | Q0.1 UNLOAD lamp |
| `NewWorkpiece` | `%IX0.2` | discrete 2 | PLC reads | NEW PART pushbutton (PLC-Lab M0.0) |
| `CrimpRetracted` | `%IX0.3` | discrete 3 | PLC reads | crimp ram home limit |
| `CrimpExtended` | `%IX0.4` | discrete 4 | PLC reads | crimp ram closed limit |
| `EjectRetracted` | `%IX0.5` | discrete 5 | PLC reads | ejector home limit |
| `EjectExtended` | `%IX0.6` | discrete 6 | PLC reads | ejector out limit |
| `Unloaded` | `%IW0` | input 0 | PLC reads | parts removed by the unload bin |
| `Eject` | `%QX0.2` | coil 2 | PLC writes | unload ejector (plant: follows S2Confirm) |
| `Feed` | `%QX0.3` | coil 3 | PLC writes | workpiece creator, one part per rising edge |

## Signals PLC-Lab handled for you

In PLC-Lab the scene did these itself. In OIP every device follows a PLC output, so your PLC must drive them:

- `Eject` (`%QX0.2`) drives the unload ejector. In PLC-Lab it followed S2Confirm directly. An OIP button press lasts only 0.3 s, so hold `Eject` on for about 1 s after CONFIRM.
- `Feed` (`%QX0.3`) drops one workpiece per rising edge. Pulse it when the run starts, after each unload once the ejector is back (about 0.5 s later), and when NEW PART (`NewWorkpiece`, `%IX0.2`) is pressed.

## Panel lamps and displays

An OIP pilot light or display can only show a PLC **output**. To light the panel's sensor lamps and displays, copy each signal to its output every scan:

| Write this output | Address | With |
|---|---|---|

Optional: the step displays show your sequence's active step (any numbering you like):

- `ActiveStep` (`%QW0`)

## Notes

- `%IXb.n` is discrete input `b*8+n`, `%QXb.n` is coil `b*8+n`, `%IWn` is input register `n`, and `%QWn` is holding register `n`.
- Normally closed contacts (the stop and E-stop buttons, and some limit switches) read TRUE when healthy or not actuated, as in PLC-Lab.
