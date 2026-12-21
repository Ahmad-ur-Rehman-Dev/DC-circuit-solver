# AC and DC Circuit Simulator

Plain HTML, CSS and JavaScript. Draw a circuit on a grid and solve it with modified nodal analysis, in DC or AC steady state. No dependencies, no build step.

## Links

- Live demo (always the latest version): https://ahmad-ur-rehman-dev.github.io/DC-circuit-solver/
- Repository: https://github.com/Ahmad-ur-Rehman-Dev/DC-circuit-solver
- Source code: https://github.com/Ahmad-ur-Rehman-Dev/DC-circuit-solver/blob/main/index.html
- Prompts used: [prompts.md](prompts.md)

## Run

```bash
python3 -m http.server 8000
```

Or open `index.html` directly. For GitHub Pages: **Settings → Pages → main / root**.

## Parts (+ sidebar)

Tap a part to drop it in the middle of the circuit, or drag it from the sidebar to where you want it. Wire is the exception: pick it, then click its two end points.

| Heading | Working now | Listed, not available yet |
|---|---|---|
| Sources | voltage, current, **AC**, **VCVS, VCCS, CCVS, CCCS** | |
| Components | resistor, variable resistor, capacitor, inductor, **op amp**, wire, ground | |
| Meters | voltmeter, ammeter, galvanometer | ohmmeter, potentiometer |
| Logic | | AND, OR, NOT, XOR |

### AC

Add an AC source and set its peak voltage and frequency (Hz) in the edit panel. The circuit is solved in the phasor domain at that frequency. Results show peak value and phase, for example `7.071 V ∠ -45°`. Power is average power. In AC mode DC sources are off, all AC sources must share one frequency, and dots move back and forth in slow motion.

Without an AC source the circuit is solved as DC: capacitors are open, inductors and ammeters are 0 V links.

### Dependent sources

Tap the source and type the name of its control part (for example `R1`) in the extra field.

| Source | Output |
|---|---|
| VCVS | gain × voltage across the control part |
| VCCS | gain (S) × voltage across the control part |
| CCVS | gain (Ω) × current through the control part |
| CCCS | gain × current through the control part |

Current-controlled sources need a resistor, capacitor, voltage source, inductor or ammeter as control part.

### Op amp

Ideal op amp with three terminals: inverting input (top, −), non-inverting input (bottom, +) and output (right). It forces the two inputs to the same voltage and draws no input current. Supply rails are not modelled.

## Toolbar

| Icon | Action |
|---|---|
| ➤ | Select, drag, edit |
| + | Parts sidebar |
| 🗑 | Delete tool |
| ↶ | Undo |
| ⊕ ⊖ ⛶ | Zoom in, zoom out, fit |
| ⊗ | Clear |
| 💾 | Saved circuits and snapshots |
| ▶ Run | Solve and show results |
| Solve | Pick a solving method |

## Controls

| | Mouse | Touch | Key |
|---|---|---|---|
| Move part | drag | drag | |
| Pan | drag empty space | drag empty space | |
| Zoom | wheel | pinch | |
| Rotate | ⟳ | ⟳ | `R` |
| Undo | ↶ | ↶ | `Ctrl/Cmd+Z` |
| Delete | 🗑 | 🗑 | `Del` |

## Results

After Run, results stay live as you edit. Every component gets current, voltage and power, shown in sentences, as a label on the drawing, and as `I · V · P` when you tap a part. A power balance line compares what the sources deliver with what the resistors dissipate.

## Solve methods (DC)

Node voltage, KCL, KVL, Superposition, Thevenin, Norton, Equivalent R. Thevenin and Norton use the selected resistor as the load. **Save snapshot** stores a calculation; reopen it from 💾. Not available yet: mesh current, circuit reduction, equivalent sources, and all methods in AC mode.

## Faults

After Run, faulty parts turn red. Tap one to read the reason: open end, shorted part, loop of ideal voltage sources, or no path to ground.

## Saving

💾 saves circuits and snapshots in the browser (`localStorage`). Open or delete them from the same panel.

## Code

One file, `index.html`.

| Part | Role |
|---|---|
| Model | `parts` array of `{type, a, b, c}` on integer grid points |
| Solver | `solveCircuit()` (phasor MNA), `currentMap()` (wire currents), `findFaults()` |
| Methods | `METHODS`: one function per solving method |
| View | pan/zoom canvas, current dots |
| Editing | undo, drag, rotate, palette, save, pointer and key input |

Solver: wires merge grid points into nodes (union-find). Parts are stamped into a complex system `A·x = z`, solved as a real system of twice the size with Gaussian elimination. Default circuit: 10 V, 1 kΩ + 2 kΩ in series gives 3.333 mA and N2 = 6.667 V.

## License

MIT
