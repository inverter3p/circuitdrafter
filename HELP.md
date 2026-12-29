# Circuit Drafter user guide

For V2.13. Hover over any toolbar button to see its name.

1. [Quick start](#1-quick-start)
2. [Drawing](#2-drawing)
3. [Text command bar](#3-text-command-bar)
4. [Labels and LaTeX equations](#4-labels-and-latex-equations)
5. [Circuit analysis tutor (KVL / KCL)](#5-circuit-analysis-tutor-kvl--kcl)
6. [KiCad netlist export](#6-kicad-netlist-export)
7. [Examples and collections](#7-examples-and-collections)
8. [Save, open and export](#8-save-open-and-export)
9. [Shortcuts](#9-shortcuts)
10. [Troubleshooting](#10-troubleshooting)

![The app](gallery/app-overview.png)

## 1. Quick start

1. Click **Insert an example circuit** in the toolbar.
2. Choose **Circuit analysis tutor (KVL / KCL)**, then **1. Two meshes, DC (start here)**.
3. Click the **Circuit analysis tutor** button and follow the steps.

## 2. Drawing

**Place a part.** Open a toolbar menu, pick a part, then click the canvas. The menus hold passive parts, diodes, transistors, sources, connectors and ICs, control blocks, power-system symbols and switches.

**Wire.** Press `W` and drag from one terminal to another. The wire turns corners by itself; hold `Shift` for a straight line. Wires stay attached when you move a part.

**Select and move.** Press `S`, then click a part or drag a box around several. Drag to move.

**Edit.** With a part selected, use the **Inspector** on the right to set its label, value, rotation, flip, scale and colour. Turn on **Show value** to see the value on the drawing. On small screens the Inspector is hidden: press and hold the part instead.

**Switches.** Double-click a switch to open or close it.

**Move around.** Turn the mouse wheel to zoom. Hold `Space` and drag, or drag with the middle button, to pan. **Fit** shows the whole drawing. On a tablet, use one finger to draw and two to pan or zoom.

**Single-line diagrams.** Use the **Power system** menu for breakers, transformers, busbars, relays, converters and control-circuit contacts. Set details such as winding marks (Y, D) or the ANSI relay number in the Inspector.

**Block diagrams.** Use the **Control block diagram** menu for blocks, integrators, gains and summing junctions. Type the transfer function in LaTeX, for example `\frac{K}{1+sT}`, and the block resizes to fit. Wires get arrowheads automatically where they enter a block.

## 3. Text command bar

Type a sequence in the bar below the canvas and press `Enter`. Each item starts where the last one ended.

```
vdc1 v -30 h 20 r1 h 20 v 20 c1 v 20 h -120 v -30
```

This draws a voltage source, resistor and capacitor in a loop.

> **Put a space between the letter and the length:** `h 80`, not `h80`. The grey sample text in the bar (`vdc1 h80 r1 …`) is written without spaces and ends in `gnd`, so V2.13 rejects it. Add ground from the Sources menu.

| Command | Draws |
|---|---|
| `h 80` / `h -80` | Wire to the right / left |
| `v 80` / `v -80` | Wire down / up |
| `cr 20` | Rounds the last corner, radius 20 |
| `arrow` | Arrowhead on the last segment |
| `box 60 40` | Box, width and height |
| `circle 15` | Circle, radius |
| `triangle 60 60` | Triangle, base and height |

| Part | Command | Part | Command |
|---|---|---|---|
| Resistor | `r` | DC voltage source | `vdc` |
| Capacitor | `c` | AC voltage source | `vac` |
| Electrolytic capacitor | `ce` | Current source | `idc` |
| Inductor | `l` | Battery | `batt` |
| Diode | `d` | Dependent voltage source | `dvs` |
| Zener diode | `zd` | Dependent current source | `dcs` |
| Schottky diode | `sd` | Switch | `sw` |
| Freewheeling diode | `fwd` | Motor | `m` |
| LED | `led` | Ammeter / voltmeter | `am` / `vm` |

Add a number to get a label: `r1` gives R₁, and `r` gives no label. A part follows the direction of the wire before it.

A block diagram works the same way:

```
h 40 arrow box 60 50 h 40 arrow circle 15 h 40 arrow
```

The **Path Wire** tool (`P`) uses the same wire and shape commands, starting from the point you click.

## 4. Labels and LaTeX equations

**Text labels.** Press `T` and click the canvas. Labels accept simple LaTeX: `V_{in}`, `R^2`, `\frac{a}{b}`, `\mu`, `\Omega`. An expression between `&` signs is calculated, so `&(1/15)+8**2&` becomes a number.

**Equations.** Click the **LaTeX Equation Editor** button (Σ).

1. Type LaTeX, or click a symbol or template such as Ohm, KCL, KVL, Impedance or Transfer function.
2. Check the preview.
3. Click **Add to Canvas**, or **Export to MathML**.

Double-click an equation on the canvas to edit it again. For several lines, put `&` before each `=` to line them up and end each line with `\\`:

```latex
\begin{aligned}
V &= IR \\
P &= VI
\end{aligned}
```

## 5. Circuit analysis tutor (KVL / KCL)

Draw a circuit, give each part a value, then click the **Circuit analysis tutor** button. To solve only part of a drawing, select those parts first.

![Writing KVL in the tutor](gallery/tutor-write-kvl.png)

| Step | What you do |
|---|---|
| Circuit | Choose mesh or nodal analysis, DC or AC, and check the values |
| Phasors (AC only) | Turn sources and L, C into phasors and impedances |
| Meshes or Nodes | See the unknowns, including supermeshes and supernodes |
| Write KVL or Write KCL | Fill in each equation. Use **Check**, **Hint** or **Show answer** |
| Matrix | See the equations in matrix form |
| Cramer's rule | Solve with determinants, one step at a time |
| Currents & voltages | Get the result for every part |
| Power check | Confirm that supplied power equals absorbed power |

**Show on drawing** marks the currents or nodes on your circuit. **Copy equations as LaTeX** copies everything in an `align` environment.

**Typing values**

- Prefixes work: `4.7k`, `4k7`, `100u`, `10m`, `2M`. Note that `m` is milli and `M` is mega.
- AC sources: `10∠30`, `10<30` or `8.66+j5`.

**Conventions**

- Mesh currents run clockwise.
- AC phasors are RMS. The default frequency is 50 Hz.
- In DC, an inductor is a short circuit and a capacitor is an open circuit.
- Nodal analysis uses the ground symbol as the reference. Without one, it picks the node with the most connections.

**Limits.** The tutor handles R, L, C, independent sources, batteries, ammeters and voltmeters. It does not handle dependent sources, diodes, transistors, op-amps or transients.

## 6. KiCad netlist export

![Footprint dialog](gallery/kicad-pcb-dialog.png)

1. Click the **PCB** button.
2. For each part, check the reference, value and footprint. Pick from the list or enter any KiCad `library:footprint` name.
3. Check **Pin → pad**, mainly for transistors, because pinouts differ between manufacturers. The preview shows which pin each pad carries.
4. Open the **Nets** tab and click a net to highlight it on the drawing.
5. When the dialog says **ready to export**, click **Export KiCad netlist (.net)**.
6. In the KiCad 9 PCB Editor, choose **File → Import → Netlist** and select the file.

Sources become 2-pin headers, so you can connect a supply to the board. Ground, supply terminals and tags name their nets. Footprint choices are saved with the drawing.

The netlist holds parts and connections only. Place the parts, route the board and run the design rule check in KiCad.

## 7. Examples and collections

Click **Insert an example circuit**, choose a category, then click a drawing. It arrives as one group. Press `Ctrl+Shift+G` to ungroup it and edit the parts.

**Open more drawings**

1. Download a file from the [`collections`](collections/) folder. On GitHub, open the file and click **Download raw file**.
2. In the same dialog, click **Open collection file…** and select one or more files.
3. The new categories appear in the list, after the built-in ones.

The app remembers them in that browser. Opening the same file twice lists its drawings twice; **Remove opened collections** clears every file you opened and keeps the built-in examples. The circuit analysis tutor collection is already built in, so you don't need to open it.

A project you saved yourself can be opened this way too. It appears under **Opened drawings**.

## 8. Save, open and export

Press `Ctrl+S`, pick a format and click **Save**.

| Format | Use it for |
|---|---|
| Project (`.json`) | Opening and editing again. **Save this one to keep your work.** |
| SVG | Slides, Word, Inkscape |
| PNG | Images, at 1 to 8 times scale |
| circuitikz (`.tex`) | LaTeX documents |
| Typst (`.typ`) | Typst documents |
| KiCad netlist (`.net`) | PCB layout |

Press `Ctrl+O` to open a project. It replaces the current drawing. The app does not save automatically, so save before you close the page.

## 9. Shortcuts

| Key | Action |
|---|---|
| `S` / `W` / `P` / `T` | Select / Wire / Path wire / Text |
| `R` | Rotate 15° |
| `Delete` | Delete |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `Ctrl+D` | Duplicate |
| `Ctrl+G` / `Ctrl+Shift+G` | Group / Ungroup |
| `Ctrl+S` / `Ctrl+O` | Save or export / Open |
| `Alt+C` | Red on or off |
| `Ctrl`+click | Junction dot |
| `Alt`+click | Arrowhead |
| Double-click empty canvas | Open terminal |
| `Esc` | Cancel |

## 10. Troubleshooting

| Problem | Try this |
|---|---|
| Toolbar icons show as words, or equations don't appear | Check your internet connection and reload |
| "Unknown command" in the command bar | Add a space: `h 80`, not `h80` |
| The tutor says a part has no value | Type a value in the table on the Circuit step |
| The tutor finds no closed loop | Check that each wire ends on a terminal |
| An example moves as one piece | Ungroup it with `Ctrl+Shift+G` |
| "Invalid or corrupted circuit file" when opening a collection | Use **Open collection file…** in the examples dialog, not `Ctrl+O` |
