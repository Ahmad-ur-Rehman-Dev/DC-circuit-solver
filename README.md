# DC Circuit Solver

Plain HTML, CSS and JavaScript. Draw a DC circuit on a grid and solve it with modified nodal analysis. No dependencies, no build step.

## Links

- Live demo: https://ahmad-ur-rehman-dev.github.io/DC-circuit-solver/
- Repository: https://github.com/Ahmad-ur-Rehman-Dev/DC-circuit-solver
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
| ⎓ | Voltage source (first click = +) |
| ⌇ | Resistor |
| ╱ | Wire |
| ⏚ | Ground |
| 🗑 | Delete |
| ↶ | Undo |
| ⊕ ⊖ ⛶ | Zoom in, zoom out, fit |
| ⊗ | Clear |
| ▶ | Run (below the circuit) |

Tap a part to edit name and value (`4.7k`, `2M`, `500m`, `10u`), rotate ⟳, or delete.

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
| Solver | `solveCircuit()` (MNA), `currentMap()` (wire currents) |
| View | pan/zoom canvas, current dots |
| Editing | undo, drag, rotate, pointer and key input |

Solver: wires merge grid points into nodes (union-find), parts are stamped into `A·x = z`, solved by Gaussian elimination.

Default circuit: 10 V, 1 kΩ + 2 kΩ in series → 3.333 mA, N2 = 6.667 V.

## License

MIT

