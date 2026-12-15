# DC Circuit Solver

Plain HTML, CSS and JavaScript. Draw a DC circuit on a grid and solve it with modified nodal analysis. No dependencies, no build step.

## Links

- Live demo (always the latest version): https://ahmad-ur-rehman-dev.github.io/DC-circuit-solver/
- Repository: https://github.com/Ahmad-ur-Rehman-Dev/DC-circuit-solver
- Source code: https://github.com/Ahmad-ur-Rehman-Dev/DC-circuit-solver/blob/main/index.html
- Prompts used: [prompt.md](prompt.md)

## Run

```bash
python3 -m http.server 8000
```

Or open `index.html` directly. For GitHub Pages: **Settings → Pages → main / root**.

## Toolbar

| Icon | Action |
|---|---|
| ➤ | Select, drag, edit |
| + | Open the parts sidebar |
| 🗑 | Delete tool |
| ↶ | Undo |
| ⊕ ⊖ ⛶ | Zoom in, zoom out, fit |
| ⊗ | Clear |
| 💾 | Saved circuits and snapshots |
| ▶ Run | Solve and show results |
| Solve | Pick a solving method and see the calculation |

## Parts sidebar (+)

Tap a part to drop it in the middle of the circuit, or drag it from the sidebar to where you want it. Wire is the exception: pick it, then click its two end points.

| Heading | Working now | Listed, not available yet |
|---|---|---|
| Sources | voltage source, current source | AC source, dependent sources |
| Components | resistor, variable resistor, capacitor, inductor, wire, ground | op amp |
| Meters | voltmeter, ammeter, galvanometer | ohmmeter, potentiometer |
| Logic | | AND, OR, NOT, XOR |

Analysis is DC: capacitors act as open circuits, inductors and ammeters as 0 V links.

## Values and power

After Run, results list current, voltage and power for every component, and a power balance for the circuit. Labels on the drawing show each part's power, and tapping a part shows `I · V · P`.

## Solve methods

Node voltage, KCL, KVL, Superposition, Thevenin, Norton, Equivalent R. Thevenin and Norton use the selected resistor as the load: Vth (open-circuit voltage), Rth and In. **Save snapshot** stores the calculation; reopen it from 💾.

Not available yet: mesh current, circuit reduction, equivalent sources.

## Faults

After Run, faulty parts turn red. Tap one to read the reason: open end, shorted part, loop of ideal voltage sources, or no path to ground.

## Saving

💾 saves the circuit under a name in the browser (`localStorage`). Open or delete saved circuits and snapshots from the same panel.

## Controls

| | Mouse | Touch | Key |
|---|---|---|---|
| Move part | drag | drag | |
| Pan | drag empty space | drag empty space | |
| Zoom | wheel | pinch | |
| Rotate | ⟳ | ⟳ | `R` |
| Undo | ↶ | ↶ | `Ctrl/Cmd+Z` |
| Delete | 🗑 | 🗑 | `Del` |

Results are written as sentences. Dots move along current direction. After the first Run, results stay live.

## Code

One file, `index.html`.

| Part | Role |
|---|---|
| Model | `parts` array on integer grid points |
| Solver | `solveCircuit()` (MNA), `currentMap()` (wire currents), `findFaults()` |
| Methods | `METHODS`: one function per solving method |
| View | pan/zoom canvas, current dots |
| Editing | undo, drag, rotate, pointer and key input |

Solver: wires merge grid points into nodes (union-find), parts are stamped into `A·x = z`, solved by Gaussian elimination.

Default circuit: 10 V, 1 kΩ + 2 kΩ in series → 3.333 mA, N2 = 6.667 V.

## License

MIT
