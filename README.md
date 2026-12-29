# Circuit Drafter

<img width="140" alt="Circuit Drafter logo" src="https://github.com/user-attachments/assets/29b49b83-8617-48fc-aabf-a31d292b27f1" />

A free, in-browser drawing tool for electrical engineering students. The whole app is one HTML file, with nothing to install and no account.

**[Open Circuit Drafter](https://inverter3p.github.io/circuitdrafter/)** · [User guide](HELP.md) · [Change log](CHANGELOG.md)

![Circuit Drafter V2.13](gallery/app-overview.png)

## What it does

- **Draws** circuit schematics, IEC single-line diagrams and control block diagrams.
- **Teaches circuit analysis** step by step: mesh (KVL) and nodal (KCL), for DC circuits and AC phasors.
- **Exports a KiCad netlist** with a footprint for each part, ready for PCB layout.
- **Exports figures** as SVG, PNG, circuitikz (LaTeX) and Typst.
- **Includes 54 example drawings**, and opens more from the collection files below.

## Run it

- **Online:** open <https://inverter3p.github.io/circuitdrafter/>.
- **On your computer:** download `index.html` and open it in a modern browser.

An internet connection is needed for the toolbar icon fonts and for MathJax, which draws the equations. Your drawings stay on your computer unless you share them. The optional *Generate Circuit with AI* button does nothing until you put your own Gemini API key in the file. Never publish a copy that contains your key.

## Example collections

Download a `.json` file from [`collections/`](collections/), then in the app click **Insert an example circuit** and **Open collection file…**. You can select several files at once. The app remembers them in that browser.

| Collection | Drawings | Preview |
|---|---|---|
| [Circuit analysis tutor (KVL / KCL)](collections/circuit-analysis-tutor-collection.json) (already built into V2.13) | 8 | [view](gallery/circuit-analysis-tutor.png) |
| [Power electronics 2: switching states, AC-AC and grid-forming](collections/power-electronics-collection-2.json) | 28 | [view](gallery/power-electronics-2.png) |
| [Power electronics 3: modern converters, applications, FACTS and control](collections/power-electronics-collection-3.json) | 26 | [view](gallery/power-electronics-3.png) |
| [Power electronics 4: PFC supplies for data centers](collections/power-electronics-collection-4.json) | 15 | [view](gallery/power-electronics-4.png) |
| [Floyd analog electronics](collections/floyd-analog-collection.json) | 26 | [view](gallery/floyd-analog.png) |
| [Control block diagrams](collections/control-block-diagrams-collection.json) | 11 | [view](gallery/control-block-diagrams.png) |
| [Board schematics](collections/board-schematics-collection.json) | 2 | [view](gallery/board-schematics.png) |
| [Two-motor control](collections/two-motor-control.json) (a single saved drawing) | 1 | [view](gallery/two-motor-control.png) |

The first power electronics set (39 drawings) is built into the app, which is why the files start at 2.

More pictures: [amplifier from schematic to PCB](gallery/ce-amplifier-schematic-to-pcb.png), [IEEE 39-bus single-line diagram](gallery/ieee39-example.png).

## Files in this repository

| Path | Contents |
|---|---|
| `index.html` | The app, V2.13 |
| `collections/` | Example drawings to open in the app |
| `gallery/` | Preview images |
| `HELP.md` | User guide |
| `CHANGELOG.md` | Version history |
| `tutorial.md` | Target of the app's Help button; points to `HELP.md` |
| `circuitdrafter.html` | Sends old links to the new address |
| `LICENSE` | MIT License |

## Update this repository with VS Code

1. Open your cloned `circuitdrafter` folder: **File → Open Folder**. If you don't have it, press `Ctrl+Shift+P`, choose **Git: Clone** and paste `https://github.com/inverter3p/circuitdrafter`.
2. Unzip the package and copy its contents into that folder. `index.html` must sit directly in `circuitdrafter`, not in a folder inside it.
3. Open **Source Control** (`Ctrl+Shift+G`) and check the list of changed files.
4. Type a message such as `Release V2.13`, then click **Commit**. If VS Code asks to stage all changes, choose **Yes**.
5. Click **Sync Changes** (or **Push**).
6. The first time only, check GitHub Pages: on GitHub, open **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.

The site usually updates within a few minutes. Reload with `Ctrl+F5` if you still see the old version.

## License

The code is under the [MIT License](LICENSE).

*Suggestion, not yet decided by the author:* release the drawings in `collections/` and `gallery/` under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), so anyone can reuse them with credit.
