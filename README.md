# AC and DC Circuit Simulator

Plain HTML, CSS and JavaScript. Draw a circuit on a grid and solve it with modified nodal analysis, in DC or AC steady state. No build step. The 3D breadboard loads three.js from a CDN; everything else works offline.

## Links

- **Open the latest simulator:** https://ahmad-ur-rehman-dev.github.io/DC-circuit-solver/
- **Prompts and feature status:** https://github.com/Ahmad-ur-Rehman-Dev/DC-circuit-solver/blob/main/PROMPTS.md
- Repository: https://github.com/Ahmad-ur-Rehman-Dev/DC-circuit-solver
- Source code: https://github.com/Ahmad-ur-Rehman-Dev/DC-circuit-solver/blob/main/index.html

## Run

```bash
python3 -m http.server 8000
```

Or open `index.html` directly. For GitHub Pages: **Settings → Pages → main / root**.

## Layout

On a laptop or desktop (1000 px wide or more) the circuit fills the left and the results and Solve calculations sit in a sticky column on the right. On a phone or small window everything stacks in one column, with larger touch buttons. Hover over a button to see its name.

## Parts (+ sidebar)

The **+** button opens a compact parts panel in the top-left corner, three parts per row. It stays open so you can add several parts one after another. Tap a part to drop it in the middle of the view, or drag it onto the circuit. Close the panel with **×**.

| Heading | Parts |
|---|---|
| Sources | voltage, current, AC, VCVS, VCCS, CCVS, CCCS |
| Components | resistor, variable resistor, capacitor, inductor, op amp, SPST switch, SPDT switch, ground |
| Meters | voltmeter, ammeter, galvanometer, ohmmeter (resistance with all sources off), potentiometer (wiper set in percent) |
| Logic | AND, OR, XOR, NOT (inputs above 2.5 V read as 1, outputs drive 0 V or 5 V) |

**Wire** is in the main menu. Wires stay where they are: only parts move when you drag them, so moving a part separates it from its wires.

Switches: select one and tap ⇄, or press Space, to open or close it (SPST) or throw it (SPDT). Flipping a switch while the circuit is running adds a new result straight away, so you can compare open (0 mA) with closed (for example 6 mA).

### AC, dependent sources, op amp

An AC source takes a peak voltage and frequency; the circuit is then solved in the phasor domain (peak value and phase, average power). DC sources are off in AC mode and all AC sources must share one frequency. A dependent source takes the name of its control part (for example `R1`). The op amp is ideal with inverting input on top, non-inverting at the bottom and output on the right.

## Main menu

| Icon | Action |
|---|---|
| ➤ | Select, drag, edit |
| Wire | Draw a wire (two clicks) |
| + | Parts panel |
| 🗑 | Delete tool |
| ↶ | Undo |
| ⊕ ⊖ ⛶ | Zoom in, zoom out, fit |
| ⊗ | Clear |
| 💾 | Saved circuits and snapshots |
| i | Identify panel |
| 🏷 | Labels on the drawing: current and voltage, power, or off |
| 🖼 | Export the circuit as a PNG image |
| 📖 | Circuit library |
| ± | Polarity and current arrows |
| Passive / Actual | Colours for the arrows and marks |
| ◐ | Dark or bright theme |
| 🔊 | Sound on or off |
| ▶ Run | Solve and add a run to the results |
| Solve | Pick a solving method |

Pinch with two fingers on the circuit to zoom the circuit. Pinch anywhere else to zoom the whole page.

## Results and runs

Each press of Run adds a numbered run to the results, so you can solve, change the circuit, and run again to compare in order. Press × on a run to delete that result. After the first Run the drawing keeps updating live. Every component gets current, voltage and power.

## Live labels

Each part carries a live label on the drawing. The label button cycles current and voltage (`R1 1 kΩ · I 6 mA · V 6 V`), power, or off. Tap a part to see current, voltage and power together.

## Power table, check my answer, export, library

- **Power table** (Solve): every part with voltage, current, power and role (delivers, dissipates), plus the totals.
- **Check my answer** (Solve): pick a quantity such as `Voltage at N2`, type your answer (`6.67` or `3.3m`) and the app says whether it is within 1% of the solved value, or how far off it is.
- **Export image** (🖼): the circuit as a PNG. Download it, or touch and hold the image to save it.
- **Circuit library** (📖): ready-made circuits that open in a new tab and run at once: voltage divider, switch, current source, RC low-pass (AC), inverting amplifier and AND gate.

## Animation, polarity and arrows

- Dots show the current flowing, dividing and meeting.
- Wire colour goes from blue (low voltage) to red (high voltage), so you can see voltage drop and rise.
- Resistors glow orange in proportion to the power they dissipate, and sources glow green for the power they deliver.
- With **±** on, every part shows two sets of marks. The passive sign convention (reference current enters the + terminal, first terminal is +) uses the Passive colour. The actual polarity and actual current direction use the Actual colour.

## Errors

Run lists every problem as a sentence that says what happened and what to do: unconnected ends, missing ground, shorted parts, voltage sources in parallel, current sources in series, and parts with no path to ground. Faulty parts turn red, and tapping one shows its message.

## Identify (i)

Nodes, Loops, Sources, Resistors, Short circuits, Parallel, Series, Super node and Thevenin. Pick one to highlight the matching parts and read the result. Thevenin uses the selected resistor as the load.

## Solve methods (DC)

Node voltage, KCL, KVL, Mesh current, Superposition, Thevenin, Norton, Equivalent R, Source transformation, Open circuit and Short circuit. Mesh current uses independent loop currents (for a flat circuit these are the meshes) and needs only resistors and voltage sources. Source transformation turns the selected voltage source and its series resistor into a current source with a parallel resistor, or the reverse, and can be undone. Open circuit and short circuit use the selected part: open circuit gives the voltage across its terminals with the part removed, short circuit gives the current through a wire in its place. **Save snapshot** stores a calculation; reopen it from 💾.

## Graphs

The chart button opens the graph panel. Tap a part first: the graph shows the voltage across it.

- **Graph paper:** transient and frequency graphs are drawn on graph paper (fine grid, bold grid, log paper for frequency) and shown as an image, with a Download PNG link.
- **Transient:** capacitors and inductors start at rest at t = 0 and the circuit is stepped forward in time (backward Euler, 400 steps). The end time is filled in from the circuit's time constants and can be edited (for example `5m`).
- **Oscilloscope:** an oscilloscope screen with a 10 × 8 division grid, a glowing trace, volts per division and time per division, and Vpp, Vrms and frequency readouts. CH1 (yellow) is the selected part; tap another part and choose **Set CH2** for a second channel (blue). With an AC source you see the waveform; with a DC source you see the step response.
- **Frequency response:** needs an AC source. Gain in dB and phase in degrees are plotted from the start to the end frequency, relative to the source amplitude.

## Tabs, gallery and compare

- Up to 10 circuits open as tabs. **+** opens a new circuit, × closes one. If a circuit has unsaved changes you are asked to save or discard it. **⊠** closes all circuits one by one, and the browser also warns before the page closes with unsaved work.
- **⇆** compares all open circuits side by side: mode, parts, nodes, power, largest current and highest node voltage.
- **Save** (💾) stores the circuit and also adds a gallery page: the coloured diagram, every run and every solving method you used, as one organised page. Open it from the gallery list, and use Download page to keep it as an HTML file.

## Breadboard view

The breadboard button cycles schematic, 2D breadboard and 3D breadboard. The circuit is laid out on a real-style breadboard in real time:

- Two power rails with red and blue lines at the top and bottom, a centre channel, and terminal strips of five holes.
- Each node gets one column. Parts sit on the board with their legs in their node columns, and a green jumper crosses the channel where a node is used on both halves.
- **3D** is a real 3D scene (three.js). Drag to turn the board, pinch or scroll to zoom. Resistors have the correct colour bands for their value, capacitors are blue electrolytic cans, inductors are coils, voltage sources are battery packs with a red + end, op amps and gates are black DIP chips, meters are dials, switches have a lever. Node names and voltages float above each column.
- If WebGL or three.js is not available, the 3D button falls back to a tilted 2D board.

It shows up to about 10 parts that fit without overlapping, and the circuit is edited in the schematic view.

## Not available yet

Joints (connect or disconnect), several circuits solved side by side on one sheet, supermesh, circuit reduction, and a breadboard you can wire by hand.

## Saving

💾 saves circuits and snapshots in the browser (`localStorage`). Open or delete them from the same panel.

## Code

One file, `index.html`.

| Part | Role |
|---|---|
| Model | `parts` array of `{type, a, b, c}` on integer grid points; switches become wires before solving |
| Solver | `solveCircuit()` (phasor MNA), `currentMap()` (wire currents), `findFaults()` |
| Methods | `METHODS`: one function per solving method |
| View | pan/zoom canvas, current dots |
| Editing | undo, drag, rotate, palette, save, pointer and key input |

Solver: wires merge grid points into nodes (union-find). Parts are stamped into a complex system `A·x = z`, solved as a real system of twice the size with Gaussian elimination. Default circuit: 10 V, 1 kΩ + 2 kΩ in series gives 3.333 mA and N2 = 6.667 V.

## License

MIT
