FDM BOLT & NUT DESIGNER PLUGIN FOR SOLIDCRAFT
Version 3.4.0
======================================================================

<img width="1315" height="882" alt="image" src="https://github.com/user-attachments/assets/5cdb1091-ee0c-417b-9f48-78cd83c76a56" />


WHAT IT IS
----------
A companion to the FDM 90° Threads plugin. Instead of threading a shaft
you've already drawn, it makes whole bolts and nuts from scratch, as new
parts, ready to print:

  - The same FDM-friendly threads as FDM 90° Threads: 45° sides, wide
    flat tops and bottoms, and a clearance you choose. Its bolts and
    nuts fit each other, and nuts and holes made with FDM 90° Threads
    (or the Fusion 360 "FDM90" threads), when you use the same size and
    clearance.
  - One FDM Bolt & Nut button. Part picks Bolt (the default) or Nut,
    and Type picks the head (or, for a nut, Hex or Thumb):
      Hex              - a hex head, for a wrench
      Socket (hex key) - a round head with a hex key hole, like a socket
                         head cap screw
      Phillips         - a round head with a Phillips cross (#0 to #4)
      Torx / E-Torx    - a round head with a Torx (star) recess, or an
                         E-Torx head for an E socket
      Slotted          - a round head with a slot for a flat screwdriver
      Thumb            - a thumb screw you turn by hand: a knurled knob,
                         a star knob, or a wing / 3- or 4-leg grip
    Each choice has a picture of what it makes, and the window shows
    only the settings for the type you pick, and
    changes as soon as you pick another.
    (For a plain threaded rod, use FDM Rod in FDM 90° Threads.)
  - Part Nut makes a hex nut, or a thumb nut (knurled, star knob,
    wing nut or leg knob) with the same grips as thumb screws.
  - Round heads can be flat-topped or countersunk (a 90° cone that sits
    flush in a countersunk hole).
  - You set the head's size and thickness, or leave them empty and the
    plugin uses the standard (ISO) size for that thread.


WHAT YOU NEED
-------------
  - SolidCraft 0.50 or newer (the desktop version). Version 3.3 uses
    SolidCraft 0.50's pictures beside the choices; older SolidCraft
    refuses it and says which version it needs. On SolidCraft 0.46 to
    0.49, use version 3.2.0; on 0.45, use 2.4.3.
  - The file fdm-bolt-nut-designer.zip. This is the plugin. Don't unzip it;
    SolidCraft installs the zip directly.

You don't need FDM 90° Threads installed to use this plugin; they work
side by side.


HOW TO INSTALL
--------------
  1. Open SolidCraft.
  2. Go to Preferences > Plugins.
  3. Click "Install plugin..." and choose fdm-bolt-nut-designer.zip.
  4. Click Install.

One button appears on the ribbon in the "Plugins" group: FDM Bolt &
Nut, with a tilted bolt-and-nut-and-nozzle icon. It's also in the
Plugins menu.

Hover over a setting in the window to see what it does.

Upgrading from version 3.0 (FDM Bolt and FDM Nut buttons): remove the
old version first, as below. Remembered settings carry over.

Upgrading from version 2 (the five separate bolt buttons): remove the
old version first, as below. Settings remembered by the old bolt
buttons don't carry over; the nut's do.

Upgrading from FDM Bolt Designer (version 1.x): the plugin has a new
name, so first click Remove on "FDM Bolt Designer" in Preferences >
Plugins, then install fdm-bolt-nut-designer.zip. Otherwise SolidCraft
keeps both. Settings remembered in your designs carry over.

To update to a newer version of FDM Bolt & Nut Designer later: click
Remove on "FDM Bolt & Nut Designer", then install the new zip.


HOW TO USE IT
-------------
Click FDM Bolt & Nut. Leave Part on Bolt, pick a Type, and the window
shows that head's settings and the thread settings; click Run.
(For a nut, set Part to Nut: see FDM NUT below.) You don't need to
select anything first.

Under each setting left on "auto" or empty, a grey line says what it
will use, and changes as you change the others: for example "auto
uses 2 mm" under Pitch, or "auto uses the 8 mm key" under Hex socket
size. If a setting won't work, the line under it says why ("won't
work: ...") before you click Run. With Remember Settings ticked, the
lines show the remembered settings instead, marked "Remembered
setting:".

The settings are listed in a set order: what to make first, then the
head, the thread, the nut's settings, and Hand, Axis and Body name last.
(SolidCraft before 0.49.1 lists the ones that need a value first.)

  Remember Settings/Use Last Settings
                Same as in FDM 90° Threads: tick it to reuse the
                settings from the last bolt made in this design,
                including its head type, or from the last nut when
                Part is Nut. Bolts and nuts each remember their own.

  Part          Bolt (the default) or Nut. The settings change to
                suit it.

  Type          Hex, Socket (hex key), Phillips, Torx / E-Torx, Slotted
                or Thumb; a nut offers Hex or Thumb. The settings below
                that the choice doesn't use are hidden.

THUMB SCREWS AND THUMB NUTS (Type: Thumb)

A grip you turn by hand, instead of a head for a tool. Every grip is an
upright shape with a flat top and bottom and straight sides, so it
prints without supports: a thumb screw head-down, a thumb nut flat.

  Grip          "Knurled (flutes)" - a round knob with rounded flutes
                                     down its side (the default)
                "Star knob (lobes)" - a hub with round lobes
                "Wing / legs"       - straight legs with rounded tips
                                      from a round hub: 2 legs make a
                                      wing nut, 3 or 4 a spider knob

  Points / legs How many flutes (6 to 36), lobes (3 to 12) or legs
                (2 to 8). Leave empty for auto: a flute about every
                4 mm around the knob, 5 lobes, or 3 legs.

  Grip diameter Across the outside of the grip (to the leg tips for
                Wing / legs). Leave empty for auto: about 2.5 x the
                thread plus 6 mm for knurled, 3 x plus 6 for a star
                knob, 4 x plus 10 for legs (31, 36 and 50 mm on M10).

  Grip height   How tall the grip is: a thumb screw's head, or the
                whole thumb nut. Leave empty for auto (11 mm knob,
                8 mm legs on M10).

  Hub diameter  Wing / legs only: the round middle around the thread.
                Leave empty for auto (22 mm on M10). The legs are a
                little under half the hub wide.

  The grip always keeps a wall of at least 1.2 mm (more on big
  threads) around the thread; the plugin says what to change if it
  wouldn't. Thumb heads have no drive recess.

THE HEAD

  Head shape    Socket, Phillips, Torx and Slotted heads (not used by
                E-TORX):
                  "cylinder"    - a flat-topped round head
                  "countersunk" - a 90° cone, for countersunk holes

  Head size     Hex: the wrench size (width across flats), for
                example 13 for a 13 mm wrench. Round heads: the head's
                diameter. (For E-TORX, see Torx size.)
                Leave empty for the standard size.

  Head thickness
                How tall the head is, for example 4 mm or 8 mm.
                Leave empty for the standard thickness.
                A countersunk head has to be at least as thick as its
                cone; the plugin tells you the minimum if it's too thin.

  Flat head top (easier to print)   (Hex, ticked by default)
                Keeps the top of the hex head a flat hexagon, so the
                whole head sits on the print bed for a good first layer.
                Untick it for the 30° bevel real hex bolts have on top.

  Chamfer head top   (round heads)
                Bevels the top edge of a flat-topped round head
                slightly.

THE DRIVE (shown for the head type that uses it)

  Hex socket size   (Socket)
                The hex key the socket fits: "auto" picks the standard
                one for the thread, or choose a size (metric 1.5 to 27
                mm, or inch 1/16 to 5/8 in).

  Phillips size (Phillips) "auto", or #0, #1, #2, #3, #4.

  Slot (screwdriver blade)   (Slotted)
                "auto", or a screwdriver blade as thickness x width,
                for example 1 x 5.5 mm. The slot is as wide as the
                blade is thick and as long as the blade is wide, plus
                the Drive clearance all round (so 1 x 5.5 mm gives a
                slot 1.3 mm wide and 5.8 mm long). "auto" uses the
                standard slot for the thread, or a smaller blade if
                that won't fit the head.

  Full-width slot   (Slotted, unticked by default)
                Tick it to run the slot right across the head, like
                a classic slotted screw.

  Torx style   (Torx / E-Torx)
                  "TORX"   - a round head with a Torx (star) recess for
                             a T bit (the default)
                  "E-TORX" - the head itself is an external Torx
                             shape, for an E socket

  Torx size   (Torx / E-Torx)
                "auto", or a size from the list. The list follows the
                Torx style: T6 to T100 for TORX, E4 to E24 for E-TORX.
                (E sizes are smaller numbers: the E socket for a
                T25-size shape is E5.)
                "auto" for TORX picks the biggest T size that suits
                the Head diameter (for example T50 on an M10 socket
                head). "auto" for E-TORX uses the Head diameter if you
                give one (the biggest E size that fits within it),
                otherwise the usual E size for the thread (for
                example E10 for M8, E12 for M10). E24 is the biggest
                E size, which suits threads up to about M24.
                An E-TORX head is never countersunk, and is as tall as
                a hex head unless you set Head thickness.
                The Torx shape is made of real curved faces (each lobe
                and valley is a true cylinder), so it looks smooth in
                SolidCraft and prints smooth. It uses one sketch and
                about 13 steps, all in the bolt's timeline folder.

  Drive depth   How deep the socket, cross or slot goes. Leave empty
                for a sensible depth.

  Drive clearance
                Extra room on every side of the socket, cross or slot,
                so the printed hole takes the tool. 0.15 mm is a good
                start; make it bigger if the key or screwdriver is
                tight, smaller if it's loose.

  If the head is too small for the standard drive, "auto" picks a
  smaller one and says so. If you choose a size yourself and it doesn't
  fit, the plugin tells you what does.

THE THREAD

  Diameter, Pitch, Clearance class, Hand
                The same as in FDM 90° Threads, for sizes 3 mm to 60 mm.
                Pick the Diameter (for example "12 mm"), and the Pitch
                list then offers only that size's pitches ("auto", 2
                or 3 for 12 mm). "auto" is the usual pitch for the size.
                Use the same clearance as the nut or threaded hole the
                bolt goes into.

  Thread length The length of the threaded part.

  Plain shank length
                An unthreaded part between the head and the thread.
                0 threads the bolt right up to the head.

  Tip chamfer   A 45° bevel on the end, so it starts into the nut
                easily. "auto" (as deep as the thread), "custom" (the
                size in Chamfer size) or "none".

WHERE IT GOES

  Axis          The bolt starts at the origin of the design with its
                head and points along the axis. With Z (the default)
                it stands head-down on the floor of the design, the
                way you'd usually print it. Move it afterwards if you
                need to.

  Body name     Optional. Leave it empty and the bolt is named after
                itself, for example "FDM90-10x2 x 25 socket bolt"
                (with "(2)", "(3)" and so on from the second one in a
                design). A name you type is used exactly as typed.

Things to know:
  - The bolt is made from ordinary SolidCraft steps (a cylinder,
    sketches, revolves, extrudes, a coil and a combine). They all go
    into one folder in the timeline, named after the bolt (for example
    "FDM90-10x2 x 20 socket bolt"), closed at first; click it to see
    the steps. Suppressing or deleting the folder does the same to the
    whole bolt. Undo removes all of it in one go.
  - Its sketches go into one group in the browser's Sketches folder,
    with the same name as the timeline folder. If SolidCraft won't
    make the group, the sketches stay where they are and a note says
    so; the bolt is made either way.
  - Its sketches are hidden when it's done, so you see just the part:
    the sketch group's eye in the browser is turned off. Only that
    bolt's or nut's sketches are hidden; click the group's eye to show
    them again.
  - Every name the plugin gives (the part, its timeline folder, its
    sketches and steps) is unique in the design, as SolidCraft 0.45
    requires. Each part's step and sketch names end in its number in
    the design, for example "FDM90-10x2 0.100e head (2)", and from the
    second part on the part itself is numbered too, for example
    "FDM90-10x2 x 20 hex bolt (2)". The count is kept in the design.
  - The plugin doesn't update the bolt if you change something later.
    Delete its steps from the timeline and run it again.
  - Small threads (3 to 5 mm) are at the limit of FDM printing; see
    the FDM 90° Threads guide for printer settings.


FDM NUT
-------
Click FDM Bolt & Nut and set Part to Nut. It needs nothing selected. The
nut lies flat on the floor of the design (with Axis Z), ready to print.

  Type          Hex (the default) or Thumb. Thumb makes a thumb nut:
                see THUMB SCREWS AND THUMB NUTS above. Thickness, Width
                across flats and Chamfer outer are for hex nuts only.

  Diameter, Pitch
                The thread, as for bolts.

  Tolerance (clearance)
                The printing clearance. Use the same one as the bolt
                that goes in it.

  Thickness     How tall the nut is. Leave empty for the standard
                (ISO 4032) height, for example 8.4 mm for M10.

  Width across flats
                The wrench size. Leave empty for the standard size,
                for example 16 mm for M10.

  Chamfer inner A 45° countersink where the bolt threads in, on both
                faces, so the bolt starts easily from either side:
                  "auto"   - as deep as the thread (the default)
                  "custom" - the size in Chamfer inner size
                  "none"   - no countersink

  Chamfer outer A 45° bevel on the hex corners, on both faces:
                  "none"   - flat faces right out to the corners, the
                             best first layer for printing (the default)
                  "auto"   - like a standard nut's bevel
                  "custom" - the size in Chamfer outer size: how far
                             the bevel cuts in from the corners

  Hand, Axis, Body name, Remember Settings
                As for bolts. The nut's steps go into one timeline
                folder named after it, for example
                "FDM90-10x2 0.100e nut".


IF SOMETHING GOES WRONG
-----------------------
  "... must be at least N mm across flats" / "... at least N mm across"
      The head is smaller than the thread. Make Head size bigger, or
      leave it empty.

  "... needs at least N mm thickness for its 90° cone"
      A countersunk head that wide needs to be at least that thick.
      Make it thicker or narrower, or leave both empty.

  "... doesn't fit a N mm head"
      The hex key, Phillips size or slot you chose is too big for the
      head. Choose a smaller one, use "auto", or make the head bigger.
      For a slot, ticking Full-width slot also works.

  "an E.. head is too small for a N mm thread"
  "E-TORX sizes go up to E24 ..."
      The E-Torx head would be narrower than the thread allows.
      Choose a bigger E size or "auto", or for big threads use
      Type Hex or Torx style TORX.

  "... goes too far for this head"
      The Drive depth would leave too thin a floor, or break out
      through the side of a countersunk head. Make it shallower, or
      leave it empty.

  "a nut ... needs at least N mm across flats"
      The nut is too narrow to keep a wall around the thread. Make
      Width across flats bigger, or leave it empty.

  "the countersinks on the two faces would meet" / "the outer
  chamfers on the two faces would meet" / "... would cut into the
  thread" / "... reaches past the flats"
      A custom nut chamfer is too big for the nut. Make it smaller,
      use "auto", or make the nut thicker.

  "... has no N mm pitch; choose ..."
  "... goes up to a N mm clearance"
      Pick "auto" or one of the pitches the list offers, or a smaller
      clearance.


THE SOURCE CODE (fdm-bolt-nut-designer-source.zip)
--------------------------------------------------
You only need this to read or change how the plugin works. Like
FDM 90° Threads, it's a small C program compiled to WebAssembly that
sends SolidCraft the same commands you could run yourself. Its thread
code is copied unchanged from FDM 90° Threads (and its timeline
folders from version 1.6.0).

To rebuild: ./build.sh. It needs clang (with WebAssembly support),
wasm-ld and python3; README.md has the details and a list of the files,
including the tests, which run the plugin against a pretend SolidCraft
and draw the bolt or nut it would build.
