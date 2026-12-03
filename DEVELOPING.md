# FDM Bolt & Nut Designer: developer notes

Makes complete, print-ready bolts and nuts as new bodies, from one ribbon button, **FDM Bolt & Nut**,
with **Part** set to Bolt (default) or Nut. **Needs SolidCraft 0.50 or newer** (on 0.46–0.49 use 3.2.0, on 0.45 use 2.4.3). They
use **FDM90 threads** (90° included angle, 45° flanks, the same sizes and clearance classes as
the *FDM 90° Threads* plugin), so its bolts and nuts fit each other and that plugin's threads
when the size and tolerance match.

A bolt has an FDM90 thread, an optional plain shank, and a head, chosen with **Type**:

| Type | Head | Drive |
|---|---|---|
| **Hex** | Hex head, flat-topped for printing (or with the usual 30° chamfer) | wrench |
| **Socket (hex key)** | Round head with a hex key socket, like a socket head cap screw | hex key, metric 1.5–27 mm or inch 1/16–5/8 in |
| **Phillips** | Round head with a Phillips cross recess | #0 to #4 |
| **Torx / E-Torx** | TORX: round head with a hexalobular recess. E-TORX: external hexalobular head | T6–T100, or E4–E24 socket |
| **Slotted** | Round head with a slot sized to the blade, or full width | flat screwdriver blade, 0.4 × 2.5 to 2.5 × 12 mm |
| **Thumb** | A grip: knurled knob (6–36 flutes), star knob (3–12 lobes), or wing / legs (2–8 legs) | by hand |

**Live hints** (SolidCraft's dialog hook, `dialog@0.1`, as in FDM Threads 2.5): while the window is
open, `dialog-provider.update-fields` returns a hint for every setting left on auto or empty ("auto
uses 2 mm", "auto uses the 8 mm key", "auto uses 24 flutes" …), worked out by the same code Run
uses, and "won't work: …" under a setting that would fail. It only reads `document.metadata` (for
Remember Settings). `test/hints.py` checks every hint against the part Run makes.

A picture is fixed to its choice, so nuts have their own Type and Grip choices (`hex_nut`,
`thumb_nut`, `fluted_nut`, `lobed_nut`, `legs_nut`, offered only when Part is Nut, with nut
pictures; `x-solidcraft-defaults` picks `hex_nut` and `fluted_nut` for a nut). The plugin reads
them as `hex`, `thumb`, `fluted` ... so the agent and CLI may use either.

Each Part, Type and Grip choice has a picture (`x-solidcraft-image`, SolidCraft 0.50+): renders of
the parts the plugin makes, made by SolidCraft (`images/`). The fields follow the manifest's order
(`x-solidcraft-field-order: "declared"`, SolidCraft 0.49.1+).

The dialog shows only the settings for the chosen type, using SolidCraft 0.46's
`x-solidcraft-visible-when` (hidden settings aren't required and aren't sent to the plugin), and
Torx size offers only the sizes for the chosen Torx style, and Pitch only the pitches of the chosen
Diameter (`x-solidcraft-when`). Bolt settings hide for a nut and nut settings for a bolt.
For a plain threaded rod, use FDM 90° Threads' **FDM Rod**.

**Part: Nut** makes a hex nut, or with **Type: Thumb** a thumb nut (knurled, star knob, wing nut or
leg knob), each with an internal FDM90 thread, countersunk where the bolt threads
in, and optionally bevelled on its outer corners.

Thread sizes are the FDM90 sizes from 3 to 60 mm, the range the ISO head and nut tables cover.

Round heads (socket, Phillips, TORX, slotted) are either a flat-topped **cylinder** or a **90°
countersunk** (flat) head.

## Install

1. In SolidCraft (desktop), open **Preferences > Plugins** and choose **Install plugin…**
2. Pick `fdm-bolt-nut-designer.zip`. The plugin needs no files, folders or special permissions.
3. **Install**. **FDM Bolt & Nut** appears in the ribbon's **Plugins** group, and in the
   **Plugins** menu, with its own icon (`icons/bolt-nut.svg`). Every setting has a hover explanation.

Upgrading from 3.0 (FDM Bolt, FDM Nut): remove it first; remembered settings carry over.
Upgrading from 2.x (five bolt buttons): remove it first; settings remembered by the old bolt
buttons don't carry over (the nut's do). Upgrading from *FDM Bolt Designer* (1.x): remove it first. This plugin has a new name and id,
so SolidCraft would otherwise keep both. Settings remembered in your designs carry over.

## Settings (bolts)

- **Type**: Hex, Socket (hex key), Phillips, Torx / E-Torx, Slotted or Thumb (a nut: Hex or Thumb).

**Thumb** (Type: Thumb, bolts and nuts): upright prisms, flat top and bottom, so they print without
supports.
- **Grip**: `fluted` (Knurled: round knob, half-round flutes cut down its side), `lobed` (Star knob:
  hub plus round lobes), `legs` (Wing / legs: hub, one extruded outline of straight legs, round tips).
- **Points / legs** (integer): 6–36 flutes, 3–12 lobes, 2–8 legs. Empty = auto: a flute about every
  4 mm of circumference, 5 lobes, 3 legs.
- **Grip diameter**: outside diameter (leg tips). Empty = 2.5d+6 knurled, 3d+6 star, 4d+10 legs.
- **Grip height**: Empty = max(5, 0.8d+3), legs max(4, 0.6d+2).
- **Hub diameter** (legs): Empty = max(2d+2, thread + 2 walls + 1). Leg width 0.45 × hub (≥ 3 mm).
- The solid round the axis keeps a wall of max(1.2, 0.15d) mm around the thread, or the plugin
  names the field to change.

**Head** (shown for the head types that use them)
- **Head shape** (Socket, Phillips, Torx, Slotted): `cylinder` or `countersunk`.
- **Head size**: Hex: width across flats (the wrench size); round heads: the head's diameter. Empty =
  the ISO size for the thread (ISO 4017 hex, ISO 4762 socket, ISO 7045 pan, 2 × d countersunk).
- **Head thickness**: the head's height along the bolt, for example 4 or 8 mm. Empty = the
  ISO height. A countersunk head must be at least as thick as its 90° cone,
  (head size − thread diameter) / 2.
- **Flat head top (easier to print)** (Hex, on by default): keeps the hex head's top a
  flat hexagon, for a full first layer when printing head-down. Untick it for the usual 30°
  chamfer on the top corners.
- **Chamfer head top** (round heads): a small 45° chamfer on a flat-topped head's top edge.

**Drive** (Socket, Phillips, Torx and Slotted)
- **Hex socket size**: `auto` (the ISO 4762 key: M3 2.5, M4 3, M5 4, M6 5, M8 6, M10 8, M12 10…)
  or any listed metric or inch key.
- **Phillips size**: `auto` (#1 to M3, #2 to M5, #3 to M7, #4 above) or #0 to #4.
- **Slot (screwdriver blade)**: `auto` (ISO 1207 slot widths: 0.8 mm to M3, 1.2 to M5, 1.6 M6,
  2 M8, 2.5 above, stepping down to a blade whose slot fits the head) or a blade thickness ×
  width. The slot is the blade's thickness wide and its width long, plus Drive clearance on every
  side: a 1 × 5.5 mm blade gives a 1.3 × 5.8 mm slot with the default 0.15 mm.
- **Full-width slot** (off by default): run the slot right across the head instead.
- **Torx style** (Torx): `TORX`, a round head with a hexalobular recess for a T bit, or
  `E-TORX`, an external hexalobular head for an E socket.
- **Torx size** (Torx): `auto`, or T6–T100 for TORX, E4–E24 for E-TORX (the list follows the
  style). The E socket for a T25-size profile is E5, so E numbers are smaller.
  - TORX `auto`: the largest T size up to 62% of the head diameter (about the ISO 14579 sizes:
    M5 T25–T27, M6 T30, M8 T45, M10 T50), stepping down to fit a small or thin head.
  - E-TORX `auto`: with a Head diameter, the largest E size that fits within it; otherwise the
    usual E size for the thread (M3 E4, M4 E5, M5 E6, M6 E8, M8 E10, M10 E12, M12 E14, M14 E18,
    M16 E20, M18–M24 E24), stepping up if the head would be too small for the thread. E24 is
    the largest.
  - The profile is the one ISO 10664 Annex A draws (lobes 0.1 A, valleys 0.175 A, across
    valleys 0.72 A), and Drive clearance offsets it exactly: the recess grows, the E-TORX head
    shrinks. SolidCraft sketches only have straight lines, so the shape is built from true
    cylinders rather than a faceted outline: a 12-sided polygon through the points where lobes
    meet valleys (one sketch), plus a Cylinder feature for each lobe and each valley (no
    sketches). The result has 12 smooth curved faces. In a countersunk head, auto keeps the recess shallow enough that the valley cylinders
    stay inside the cone.
  - An E-TORX head is never countersunk, and is as tall as a hex head (ISO 4017) unless Head
    thickness is set. Its lobes' valleys are narrower than the thread, as on real E-Torx bolts,
    so the bolt's core starts under the head.
- **Drive depth**: empty = auto (about half a flat head, most of a countersunk one; the
  Phillips depth for its size).
- **Drive clearance**: added to every side of the recess so the printed hole takes the tool.
  0.15 mm is a good start; raise it if the key or driver is tight.

Auto sizes step down when a head is too small or thin for the usual drive (a note says so).
A recess never breaks out through the side of a countersunk cone; it may run on into the
thread core, as on ISO 10642 screws, when it is narrow enough to keep a 0.6 mm wall.

**Thread**: **Diameter**, **Pitch**, **Clearance class**, **Hand**: as in FDM 90° Threads.
Diameter is listed as `12 mm`; Pitch then offers `auto` and that size's pitches (`2`, `3`).
Settings remembered by older versions (`20 (2, 3, 4)` labels) still work.
**Thread length** is the threaded part; **Plain shank length** is unthreaded length between the
head and the thread (0 = threaded right up to the head). **Tip chamfer**: `auto` (the thread's
depth), `custom` (Chamfer size) or `none`.

**Placement**: the bolt points along **Axis** (+X, +Y or +Z) from the origin, head first. On Z
it stands head-down on the XY plane, ready to print. It is named after itself (for example
*FDM90-10x2 x 20 torx bolt*) unless **Body name** is set; a typed name is used exactly. (Base
X/Y/Z isn't in the dialog; the plugin still accepts `x`, `y`, `z` from the agent or CLI.)

**Remember Settings/Use Last Settings** works as in FDM 90° Threads, for bolts (including the
Head type) and nuts separately (`io.fdmboltdesigner.bolt` / `.nut`):
its last settings are saved in the design, and with the box ticked they are used instead of the
dialog's. The position (`x`, `y`, `z`) and body name are never remembered.

## Settings (Part: Nut)

- **Type**: Hex (default) or Thumb (see Thumb above). Thickness, Width across flats and Chamfer outer
  are hex-only.
- **Diameter**, **Pitch**: as for bolts. **Tolerance (clearance)**: the clearance class; use the same
  one as the bolt.
- **Thickness**: the nut's height. Empty = the ISO 4032 height (M3 2.4, M4 3.2, M5 4.7, M6 5.2,
  M8 6.8, M10 8.4, M12 10.8 …).
- **Width across flats**: the wrench size. Empty = the ISO size (as for hex bolt heads).
- **Chamfer inner**: a 45° countersink where the bolt threads in, on both faces, from the
  thread's major diameter at the face down to its minor diameter. `auto` (default) is as deep as
  the thread, as FDM 90° Threads countersinks holes; `custom` uses **Chamfer inner size**;
  `none` leaves the thread square to the faces.
- **Chamfer outer**: a 45° bevel on the hex corners, on both faces. `none` (default) keeps the
  faces full hexagons, for a full first layer; `auto` starts the bevel on a circle 95% of the
  width across flats, like a standard nut; `custom` uses **Chamfer outer size**, how far the
  bevel cuts in from the corners (and up the sides, at 45°).
- **Hand**, **Axis**, **Remember Settings/Use Last Settings**: as for bolts. On Z the nut lies
  flat on the XY plane at the origin.

## What it builds

Every name the plugin gives to a body, sketch or feature is unique in the design, as SolidCraft
0.45 requires ("another feature is called …"; a refused name ends the run). The design's metadata
keeps a count of the parts the plugin has made in it (`io.fdmboltdesigner.parts`, saved as
`{"count": n}`: SolidCraft keeps a plugin's data as an object), and every sketch
and feature name ends in this part's number, for example *FDM90-10x2 0.100e head (2)*: names from
parts made before 2.4.2 have no number, so they never clash. The part's body is plain on the first
part and numbered from the second (*FDM90-10x2 x 20 hex bolt (2)*), and its timeline folder and
browser group follow it. A name used twice within a run also gets a number (*… chamfer 2 (1)*), and
a refused name is still retried with the next number as a fallback.

Each run puts all of its features into one timeline folder named after the bolt (for example
*FDM90-10x2 x 20 socket bolt*), closed at first, as FDM 90° Threads 1.6.0 does; click it to open
it. Suppressing or deleting the folder does the same to the whole bolt.

Its sketches also go into one group in the browser's Sketches folder, with the same name
(`browser.group`). SolidCraft's reference doesn't say whether a sketch's browser key is its id or
its name, so the plugin tries the ids first (unique in the design), then the names (each sketch
gets a name unique within the run, such as *… countersink 2*). If neither works the sketches stay
where they are and a note says so.

Then the run's sketches are hidden (`browser.visibility`, by name and by id sent as text: Show/Hide skips items it doesn't recognise without an error), so the finished
part shows on its own, and then the sketch group itself is hidden (its eye: Show/Hide's
`tree_folders`, key `c0/g<id>` from the `browser.group` reply), which also covers the thread's
profile sketch that SolidCraft keeps shown because the coil uses it. Only that run's sketches:
the rest of the Sketches folder is untouched.
Hiding is saved with the design and undone like any other change; show a sketch again with its
eye in the browser.

| Feature | |
|---|---|
| **Cylinder** (new body) | the core, at the thread class's major diameter, head top to tip |
| *… head*: sketch + **Extrude** (join) | hex head |
| *… head*: sketch + **Revolve** (join) | round or countersunk head |
| *… head chamfer*: sketch + **Revolve** (cut) | hex head's 30° chamfer, when Flat head top is off |
| *… profile*, **Coil**, *… trim* **Cylinder**, **Combine** (cut) | the FDM90 thread, exactly as FDM 90° Threads cuts it, stopping on the head's (or shank's) plane |
| *… chamfer*: sketch + **Revolve** (cut) | the tip |
| *… hex socket / Phillips / slot*: sketch + **Extrude** (cut) | the drive; Phillips adds a **Revolve** (cut) for the driver's 92° point |
| *… grip* **Cylinder** (join), N × *… flute* **Cylinder** (cut) | a knurled thumb head |
| *… grip* **Cylinder** (join), N × *… lobe* **Cylinder** (join) | a star knob |
| *… grip* **Cylinder** (join), *… legs*: sketch + **Extrude** (join), N × *… leg tip* **Cylinder** (join) | a wing / legs grip |
| *… Torx T..*: sketch + **Extrude** (cut), 6 × *lobe* **Cylinder** (cut), 6 × *valley* **Cylinder** (join) | a TORX recess, as true cylinders |
| *… head*: sketch + **Extrude** (join), 6 × *lobe* **Cylinder** (join), 6 × *valley* **Cylinder** (cut) | an E-TORX head; *… head chamfer* **Revolve** (cut) on its lobe tips if Chamfer head top is on |

A nut, in its folder (named like *FDM90-10x2 0.100e nut*):

| Feature | |
|---|---|
| **Cylinder** (new body), *… hex*: sketch + **Extrude** (join) | the hex body |
| **Cylinder** (new body: the grip's core), then the grip features as for thumb screws | a thumb nut |
| *… bore*: sketch + **Revolve** (cut) | the hole, at the class's minor diameter |
| *… profile*, **Coil**, *… trim* **Cylinder**, **Combine** (cut) | the internal FDM90 thread, out through both faces |
| *… countersink*: 2 × sketch + **Revolve** (cut) | Chamfer inner, both faces |
| *… outer chamfer*: 2 × sketch + **Revolve** (cut) | Chamfer outer, both faces |

## Building from source

`./build.sh` (clang with the wasm32 target, wasm-ld, python3). See the comments in `build.sh`.

- `src/bolt.c`: the plugin (bolts and nuts). Its thread code is FDM 90° Threads', unchanged.
- `src/json.c`, `threads_table.h`: from FDM 90° Threads (unchanged through 1.6.0).
- `glue/`: canonical-ABI bindings for craft:plugin@0.1.0's `command-dialog-plugin` world (entry.execute
  and dialog-provider.update-fields), with wit-bindgen's names.
- `template/component-shell-dialog.wasm`: FDM Threads 2.5.0's component, whose component type, lifts,
  lowers and import shim `splice.py` reuses around this plugin's core module (same world).
- `libc/`: a minimal C library (bump allocator, strings, math). No WASI imports.
- `icons/bolt-nut.svg`: the button icon, in SolidCraft's icon subset (64×64 viewBox, absolute
  M/L/A/Z paths, `currentColor` only, so it follows the theme), drawn by `icons/draw.py`.
- `images/*.png`: the choice pictures, 340 px renders by SolidCraft of parts this plugin makes
  (bolts for the bolt choices, nuts for the nut choices).
- `genmanifest.py`: writes `plugin.json` (one entry, `part`, with Part, Type and their
  conditions), taking the size lists from FDM 90° Threads' manifest (`fdm90-plugin.json`). The C
  code still accepts 3.0's `bolt` and `nut` entries and 2.x's per-head entries (`hex`, `socket`, `phillips`, `torx`, `slotted`).
- `splice.py`, `template/component-shell.wasm`: wrap the core module as a component.
- `test/mockhost.mjs`: runs the core module in Node against a mock SolidCraft and logs every
  command. `test/render.py` replays those commands as solids and renders sections and views.
  `test/matrix.py` runs every type × size × shape and the error cases, through a model of
  0.46's dialog (defaults, hidden settings left out, choices checked); `test/thumb.py` runs every
  grip × points × size on bolts and nuts, and the thumb errors. `test/fit_check.py`
  screws a nut onto a bolt in that replay and checks they never overlap. `test/check_manifest.py` (which also checks every condition: real field, possible
  value, no cycle)
  checks `plugin.json` against SolidCraft's manifest rules.
