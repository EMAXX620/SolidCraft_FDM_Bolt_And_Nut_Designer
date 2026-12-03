# FDM Bolt & Nut Designer for SolidCraft

<img width="1315" height="882" alt="image" src="https://github.com/user-attachments/assets/5cdb1091-ee0c-417b-9f48-78cd83c76a56" />

A [SolidCraft](https://solidcraft.tools/) plugin that makes complete, **3D-print-ready bolts, nuts, thumb screws and thumb nuts** in one click, with threads designed for FDM printing.

![Every head and nut type the plugin makes](docs/showcase.png)

- **Bolts:** hex, socket (hex key), Phillips, TORX, E-TORX, slotted and thumb screws.
- **Nuts:** hex nuts and thumb nuts (knurled, star knob, wing nut and leg knobs).
- **FDM90 threads**, 3 to 60 mm: a 90° thread profile (45° flanks) that prints cleanly without supports, with clearance classes so printed parts screw together.
- **Made to print:** flat hex tops, flat-sided grips and chamfered thread starts; bolts print head-down and nuts lie flat.
- **One button, a smart window:** pick Bolt or Nut and a type, and the window shows only the settings that apply, each with a picture and live hints.

## Requirements

- **SolidCraft 0.50 or newer** (desktop). Older versions refuse the plugin and say which version it needs.
  - On SolidCraft 0.46–0.49, use version 3.2.0, and on 0.45 use 2.4.3, from the [releases page](../../releases).

## Install

1. Download `fdm-bolt-nut-designer.zip` from the [latest release](../../releases/latest).
2. In SolidCraft, open **Preferences > Plugins** and choose **Install plugin…**, then pick the zip.
3. Click **Install**. The plugin asks for no file, folder or network access.

**FDM Bolt & Nut** appears in the ribbon's **Plugins** group and in the **Plugins** menu.

**Upgrading:** remove the old version in **Preferences > Plugins** first, then install the new zip. Settings remembered in your designs carry over.

## Using it

Click **FDM Bolt & Nut**, choose **Part** (Bolt or Nut) and **Type**, set the size, and click **Run**. Nothing needs to be selected first. Each part is made as a new body at the origin, with its steps in one timeline folder.

**Live hints.** Under every setting left on *auto* or empty, a grey line says what it will use, and it updates as you change the others: for example *"auto uses 2 mm"* under Pitch or *"auto uses the 8 mm key"* under Hex socket size. If a setting won't work, the line under it says why, before you click Run.

**Remember Settings / Use Last Settings** reuses the last bolt's or nut's settings in the same design.

### Head and nut types

| | Type | What you get |
|---|---|---|
| <img src="images/hex.png" width="90"> | **Hex** | Hex head for a wrench, with a flat top for a full first layer (or the usual 30° chamfer) |
| <img src="images/socket.png" width="90"> | **Socket (hex key)** | Round head with a hex key socket: metric 1.5–27 mm or inch 1/16–5/8 in |
| <img src="images/phillips.png" width="90"> | **Phillips** | Round head with a Phillips recess, #0 to #4 |
| <img src="images/torx.png" width="90"> | **Torx / E-Torx** | TORX: round head with a star recess, T6–T100. E-TORX: the head itself is a star, for an E4–E24 socket |
| <img src="images/slotted.png" width="90"> | **Slotted** | Round head with a slot sized to the screwdriver blade, or a full-width slot |
| <img src="images/fluted.png" width="90"> | **Thumb** | A grip you turn by hand (see below) |
| <img src="images/nut.png" width="90"> | **Hex nut** | ISO-sized hex nut, countersunk where the bolt threads in, with optional chamfered corners |
| <img src="images/thumbnut.png" width="90"> | **Thumb nut** | The same grips as thumb screws, as a nut |

Socket, Phillips, Torx and slotted heads can be a flat-topped **cylinder** head or a **90° countersunk** head. Every drive recess has a **drive clearance** setting, so the tool fits the printed hole.

### Thumb screws and thumb nuts

| | Grip | Points |
|---|---|---|
| <img src="images/fluted.png" width="90"> <img src="images/thumbnut.png" width="90"> | **Knurled** | 6–36 rounded flutes down the side |
| <img src="images/lobed.png" width="90"> <img src="images/starnut.png" width="90"> | **Star knob** | 3–12 round lobes |
| <img src="images/legs.png" width="90"> <img src="images/wingnut.png" width="90"> | **Wing / legs** | 2–8 legs: 2 make a wing nut, 3 or 4 a spider knob |

Type the number of **points / legs**, or leave it empty for auto. **Grip diameter**, **grip height** and (for legs) **hub diameter** can be set or left to size themselves from the thread. Every grip has flat top and bottom faces and straight sides, so it prints without supports. If a size would leave too thin a wall around the thread, the plugin says which setting to change.

### Threads

- **Diameter** 3 to 60 mm. **Pitch** lists only the pitches that size comes in, or *auto* for the usual one.
- **Tolerance (clearance)** from 0.000 to 0.500. Use the same value on the bolt and the nut; 0.100 to 0.200 is a good start for most printers.
- **Hand:** right or left.
- Bolts: **thread length**, an optional plain **shank**, and a **tip chamfer** so the thread starts easily.

Threads match the **FDM Threads** plugin (formerly *FDM 90° Threads*), so bolts and nuts from either plugin fit each other when the size and tolerance match.

## Printing tips

- Print bolts **head-down** (the default Z axis), and nuts and thumb nuts **flat**.
- If a bolt and nut are tight, step the tolerance up by 0.025–0.050 on both. If they're loose, step it down.

## Building from source

The plugin is a WebAssembly component written in C. `build.sh` compiles it with clang (`wasm32`, freestanding) and wraps it in the component shell in `template/`; `genmanifest.py` writes `plugin.json`. The tests in `test/` run the plugin in a mock SolidCraft host: every type, size and grip, the error cases, the window hints, and a nut-on-bolt fit check.

```sh
./build.sh                         # builds build/fdm-bolt-nut-designer.zip
python3 test/matrix.py build/core.wasm
python3 test/thumb.py build/core.wasm
python3 test/hints.py build/core.wasm
```

See [`docs/DEVELOPING.md`](docs/DEVELOPING.md) for how the plugin builds each part and how the dialog is put together, and [`CHANGELOG.md`](CHANGELOG.md) for the version history.

## License

[MIT](LICENSE)

