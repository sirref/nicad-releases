# Nicad

Nicad is a parametric 3D CAD app for Windows, macOS and Linux. You sketch with constraints and dimensions, build a part from features in a history you can go back and change, and put parts together into assemblies and drawings.

**[Download the latest version](../../releases/latest)**

## What it does

- **Sketches:**
  - lines, arcs, circles, rectangles, slots, polygons, ellipses, splines and text;
  - geometric constraints and driving dimensions, with trim, extend, offset, mirror and patterns;
  - 3D sketches for pipes and wires;
  - sketch templates: draw a shape once (a nut trap, a keyhole slot, a logo), give it parameters, and place it on any sketch's points.
- **Parts:**
  - extrude, revolve, sweep, loft, rib, holes (tapped, with modelled threads if you want them), shell, draft (with a parting line), fillets (including variable radius) and chamfers;
  - emboss: text and logos raised from or cut into any face, or wrapped round a cylinder or cone;
  - sweeps round sharp corners, lofts that start and end square or tangent to the faces round them, and closed lofts that make rings;
  - freeform shapes all the way through: draft on spline and ellipse profiles, Up To Face onto freeform faces, and shell on them;
  - patterns, body tools and construction geometry;
  - direct face edits, which work on imported solids too;
  - a Surface tab, for shapes that start as surfaces;
  - quick rebuilds: an edit rebuilds only what depends on it, and previews keep up while you drag a value;
  - a history that says what each step is (*on top face of Extrude1*, *Sketch1 · Join · 10 mm*).
- **Parameters:** names and formulas in any field, shared between parts through parameter files, in millimetres or inches.
- **Macros:** small TypeScript or JavaScript programs that make parts for you (a gear, a bolt circle, every sharp edge filleted), with a form and a live preview; they run sandboxed, away from your files and the internet, and what they make is ordinary history.
- **Imported meshes you can model on:** an STL, OBJ or 3MF becomes a solid, with exact flat faces and holes, so it can be cut, joined, filleted and shelled like any part.
- **Assemblies:**
  - linked parts placed with joints, and sub-assemblies, flexible where you want them, made from placed parts in one step;
  - part numbers and descriptions, typed once in each part;
  - interference checks, exploded views, a bill of materials, and motion you can animate or save as studies with several joints moving together.
- **Drawings:** 2D sheets with views and dimensions, for parts and assemblies (with exploded views, the bill of materials and balloons), exported as PDF or DXF.
- **Checking:** measure, mass properties, section views, and draft, curvature and zebra analysis.
- **Files:**
  - imports STEP, IGES, DXF, STL, OBJ and 3MF;
  - exports STEP, IGES, DXF, STL, 3MF, OBJ, glTF and pictures;
  - a modelling tolerance set for each part, so imported parts made to a coarser precision cut and join cleanly;
  - files you save open in every later version.

When a change breaks something, Nicad shows a card that says what happened, why, and how to fix it.

## Installing

| System | Download |
|---|---|
| Windows (64-bit) | `Nicad-<version>-win-x64.exe` |
| macOS, Apple silicon (M1 and later) | `Nicad-<version>-mac-arm64.dmg` |
| macOS, Intel | `Nicad-<version>-mac-x64.dmg` |
| Linux | `.AppImage` (updates itself), `.deb` (Debian, Ubuntu) or `.rpm` (Fedora, openSUSE) |

Nicad needs a graphics card or driver that supports WebGL 2, which almost every computer from the last ten years has.

Nicad isn't signed with a paid certificate yet, so your system warns you the first time:
- **Windows:** in the SmartScreen warning, choose **More info**, then **Run anyway**.
- **macOS:** open System Settings › Privacy & Security, and choose **Open Anyway** next to Nicad.

## Getting started

When Nicad opens, the start page has a step-by-step first part and three sample parts to look around. The full user guide is built in: press **F1**. Settings has mouse presets that behave like SolidWorks, Fusion 360, Onshape or Blender.

## Updates

Nicad checks this page for new versions when it starts and every few hours after that. It only tells you when there's one: nothing is downloaded or installed until you say so, and a download you don't install is deleted when you quit.
- **macOS:** Nicad can't install updates itself yet. Its card brings you here to download the new `.dmg`.
- **`.deb` and `.rpm` installs:** these are updated by installing the newer package.

## What's coming

1.7 brought Emboss, a command search that forgives typos and finds your history and parameters, and draft with a parting line and on ribs. What comes next isn't planned yet: bug fixes come out as they're needed, and what you ask for through **Send Feedback…** shapes the next release.

## Feedback

Found a bug, or missing something? In Nicad, choose **Send Feedback…** from the app menu. It opens a new [issue](../../issues) with your version and system filled in. You can also open one here directly. Issues are public, so only attach files you're happy to share.

The source code isn't public.
