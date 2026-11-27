# PLC-Lab Homework on Open Industry Project

3D simulation scenes for the PLC-Lab homework assignments, built in
[Open Industry Project](https://github.com/Open-Industry-Project/Open-Industry-Project) (OIP). Each
scene is a small machine that **your** PLC program controls over Modbus TCP. The scenes contain no
controller: writing it is the assignment.

| Assignment | The machine | Scene |
|---|---|---|
| [Assembly Robot](assignments/AssemblyRobot.md) | A robot turns to a tire magazine, takes a tire, turns to a car and mounts the tire on its empty wheel hub. | [`AssemblyRobot.oip`](oip/AssemblyRobot.oip) |
| [Controlling a Filling Tank](assignments/ControllingFillingTank.md) | Fill the tank to the full switch, heat and agitate the liquid to 35 C (`TempValue`), then drain it to the empty switch. | [`ControllingFillingTank.oip`](oip/ControllingFillingTank.oip) |
| [Conveyor Belt with Counter](assignments/ConveyorbeltWithcounter.md) | Count each part that rides the running belt past the photo-eye S1, once, in `CounterValue` (shown on the panel's COUNT display). | [`ConveyorbeltWithcounter.oip`](oip/ConveyorbeltWithcounter.oip) |
| [Crimp Device](assignments/CrimpDevice.md) | Start crimps the workpiece for 2 s; after 5 s the UNLOAD lamp asks the operator to unload; CONFIRM finishes the cycle. | [`CrimpDevice.oip`](oip/CrimpDevice.oip) |
| [Cutter Machine](assignments/CutterMachine.md) | Feed a bar with the feeder carriage and its clamp, clamp it at the cut line and cut it to length with the cutter. | [`CutterMachine.oip`](oip/CutterMachine.oip) |
| [Drill Machine](assignments/DrillMachine.md) | Drill a workpiece automatically (spin up, drill, retract, purge the chips with the fan) or operate drill, feed and fan by hand in manual mode, under control on/off and an emergency stop. | [`DrillMachine.oip`](oip/DrillMachine.oip) |
| [Filling Tank](assignments/FillingTank.md) | Fill the tank to 95 litres, agitate it in three rounds, drain it, and signal that the process is complete. | [`FillingTank.oip`](oip/FillingTank.oip) |
| [Filling Tank with Manual Drain](assignments/FillingTankWithManualDrain.md) | Keep the tank topped up to the level switch S1 with the inlet valve and pump, while the operator drains it by hand. | [`FillingTankWithManualDrain.oip`](oip/FillingTankWithManualDrain.oip) |
| [Gate with Lamp](assignments/GateWithLamp.md) | One button operates a barrier gate: it opens a closed gate and closes an open one, with a warning lamp flashing while it closes. | [`GateWithLamp.oip`](oip/GateWithLamp.oip) |
| [Loading Container](assignments/LoadingContainer.md) | Convey a container to the mill, fill it until it is loaded, tip it to empty it, tip it back and convey it away. | [`LoadingContainer.oip`](oip/LoadingContainer.oip) |

Each assignment page lists the scene's inputs and outputs (the PLC-Lab addresses are kept), any extra
outputs the scene needs, and its setup. The same page is inside the `.oip` file as `README.md`.

## Getting started

1. **Install the OIP desktop app.** A browser tab can't open the Modbus port.
2. **Download an assignment's `.oip` file** from [`oip/`](oip/) and open it in OIP.
3. **Set up the controller:** under **Simulation › PLC Controllers…**, give `PLC1` port **5020**
   (unit 1). OIP is the Modbus TCP server.
4. **Point your PLC's Modbus TCP client at that computer,** on port 5020, unit 1. Use `127.0.0.1` if
   the PLC runs on the same machine. If OIP runs in a virtual machine, use that VM's IP address and
   allow port 5020 through its firewall.
5. **Press Play.**
   - If no poll arrives for 1 s, OIP turns every output off.
   - Changing a scene reloads it and stops the simulation; press **Play** again.

### Modbus addresses

| OIP address | Modbus table | Number |
|---|---|---|
| `%IXb.n` | discrete input | `b*8 + n` |
| `%QXb.n` | coil | `b*8 + n` |
| `%IWn` | input register | `n` |
| `%QWn` | holding register | `n` |

### Operating a scene

- **Pressing a button:** select it in the scene tree or the 3D view and press **C**, or walk up in
  Pilot mode (**P**) and press **E**.
- **Momentary and maintained buttons:** a momentary button gives a 0.3 s press. Maintained buttons,
  selector switches and E-stops change state on each press.
- **Moving around:**
  - Hold the right mouse button and use **W A S D** (and **Q / E** for down and up) to fly.
  - Select a part and press **F** to jump to it.
  - Click the axis gizmo for front, top and side views.
- **On a Mac trackpad:** right-drag is a two-finger click-and-drag, or press **Shift+F** to fly
  without holding a button.

## Things to know

- **Lamps and displays show PLC outputs only.** An OIP pilot light or display can't show an input. To
  light a panel's sensor lamps, copy each sensor to the lamp's output every scan. Each assignment page
  lists these.
- **Some devices need your PLC to drive them.** A few devices that PLC-Lab ran by itself (the Crimp
  Device's ejector and workpiece feed, the Filling Tank's manual drain) are PLC outputs here. Each
  assignment page says which.
- **Normally closed contacts** (stop, E-stop, some limit switches) read TRUE when healthy or not
  actuated, as in PLC-Lab.
- **The loose piece on the floor** in the Cutter Machine and Drill Machine scenes is there on purpose.
  Leave it in place; see those assignment pages.

## License

MIT; see [LICENSE](LICENSE). The scenes include copies of Open Industry Project's built-in parts,
which are © Automation Standard LLC and Contributors, also under the MIT License; see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
