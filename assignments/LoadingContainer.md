# Loading Container

Convey a container to the mill, fill it until it is loaded, tip it to empty it, tip it back and convey it away.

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
| `S2ContainerInPos` | `%IX0.1` | discrete 1 | PLC reads | I0.1 container at the filling position |
| `S3ContainerLoaded` | `%IX0.2` | discrete 2 | PLC reads | I0.2 returns 0 once the container is completely loaded |
| `S4ContainerLoadingPos` | `%IX0.3` | discrete 3 | PLC reads | I0.3 container upright in the loading position |
| `S5ContainerIsTilted` | `%IX0.4` | discrete 4 | PLC reads | I0.4 container fully tilted |
| `M1Belt` | `%QX0.0` | coil 0 | PLC writes | Q0.0 belt |
| `M2Mill` | `%QX0.1` | coil 1 | PLC writes | Q0.1 mill |
| `M3TiltContainer` | `%QX0.2` | coil 2 | PLC writes | Q0.2 tilt the container |
| `M4TiltBack` | `%QX0.3` | coil 3 | PLC writes | Q0.3 tilt the container back |
| `ContainersDumped` | `%IW0` | input 0 | PLC reads | containers emptied into the bin (%IW0) |

## Panel lamps and displays

An OIP pilot light or display can only show a PLC **output**. To light the panel's sensor lamps and displays, copy each signal to its output every scan:

| Write this output | Address | With |
|---|---|---|
| `S2Lamp` | `%QX1.0` | `S2ContainerInPos` |
| `S3Lamp` | `%QX1.1` | `S3ContainerLoaded` |
| `S4Lamp` | `%QX1.2` | `S4ContainerLoadingPos` |
| `S5Lamp` | `%QX1.3` | `S5ContainerIsTilted` |
| `CountDisplay` | `%QW2` | `ContainersDumped` |

Optional: the step displays show your sequence's active step (any numbering you like):

- `MainStepDisplay` (`%QW0`)
- `MacroStepDisplay` (`%QW1`)

## Notes

- `%IXb.n` is discrete input `b*8+n`, `%QXb.n` is coil `b*8+n`, `%IWn` is input register `n`, and `%QWn` is holding register `n`.
- Normally closed contacts (the stop and E-stop buttons, and some limit switches) read TRUE when healthy or not actuated, as in PLC-Lab.
