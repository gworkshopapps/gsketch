# GSketch

**Free SketchUp-style 3D modelling for Mac, Windows and Linux.** Draw a shape, push/pull it into a solid, snap to corners and axes, type exact sizes as you go, and send the panels to [GCarve](https://gcarve.app) to cut on a CNC router.

[![Latest release](https://img.shields.io/github/v/release/gworkshopapps/gsketch?label=download&color=1a73e8)](https://github.com/gworkshopapps/gsketch/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/gworkshopapps/gsketch/total?color=1a73e8)](https://github.com/gworkshopapps/gsketch/releases)
[![Web app](https://img.shields.io/badge/try%20it-gsketch.app-f39c12)](https://gsketch.app/app/)

[**Download**](https://github.com/gworkshopapps/gsketch/releases/latest) · [Use it online](https://gsketch.app/app/) · [Website](https://gsketch.app) · [User manual](https://gsketch.app/docs/) · [Support](https://gworkshop.app/support/) · [Donate](https://gsketch.app/donate/)

![GSketch](docs/screenshot.png)

## What it does

- **Draw:** lines, arcs, rectangles, circles, polygons and freehand. A closed flat loop becomes a face, a line across a face splits it, a shape drawn on a face cuts into it.
- **Build:** push/pull, Follow Me, offset, move, rotate, scale, flip, copy with ⌥, Solid Tools (union, subtract, intersect, trim, split, outer shell), Intersect Faces, terrain (Smoove, Stamp, Drape) and Match Photo.
- **Exact sizes:** type while you draw, with units and math: `4'6"`, `6 1/2"`, `1in + 5mm`, `24,36`. Name a size once (`width`, `t`) and type `width - 2*t` anywhere; groups sized by a name follow it.
- **Inference:** endpoints, midpoints, edges, faces, the red / green / blue axes, parallel and perpendicular to an edge, guide lines from the tape measure and protractor. Arrow keys lock an axis.
- **Organise:** groups and components, tags, scenes, an outliner, section planes, shadows by time of day, X-ray and wireframe, dimensions and text, 3D text, paint, textures, glass and wood grain. Several models open at once in tabs.
- **For the shop:** a cabinet builder (doors, drawers, toe kick), dado, rabbet and mortise-and-tenon joints, a parts library, a cut list with sheets to buy, edge banding and hardware, a printable cut sheet, plywood sheet layouts and nested sheets for a CNC, and **Send to GCarve**: the flat panels go to GCarve one layer per stock thickness, ready for toolpaths.
- **Files:** opens SketchUp `.skp` files (all versions), COLLADA (.dae), glTF / GLB, STL, OBJ, DXF and SVG; exports SketchUp `.skp`, STL, COLLADA, PNG images, scaled drawings as PDF, cut lists as CSV and panels as SVG / DXF. Saves `.gsk`.
- **Any mouse:** SketchUp, Fusion 360, Blender and VCarve mouse styles; no middle button needed (trackpad swipe orbits, pinch zooms, ⌥ / ⌃ / ⌘ + drag orbit / pan / zoom); 3Dconnexion SpaceMouse; ⌘K command palette; Help › User Manual opens the online manual in your language.
- **Your way:** thirteen languages, light and dark look, your own keyboard shortcuts, large text and high contrast.
- **Scripts and AI assistants:** a command line (`gsketch --help`) and a built-in MCP server, off until you turn it on; see [below](#command-line-and-ai-assistants).

## Download

Get the file for your computer from the [latest release](../../releases/latest). On Windows 10 and 11 take the installer; the zips and the Linux archives run without installing: unpack and run.

Homebrew (Mac): `brew tap gworkshopapps/tap && brew trust gworkshopapps/tap && brew install --cask gsketch`

| Your computer | File |
|---|---|
| macOS (Apple Silicon and Intel) | `GSketch-0.1.47-macOS.dmg` |
| Windows 10 / 11 (64-bit), installer | `GSketch-0.1.47-Windows-setup.exe` |
| Windows 10 / 11 (64-bit), portable zip | `GSketch-0.1.47-Windows-x64.zip` |
| Windows 7 / 8 (64-bit) | `GSketch-0.1.47-Windows-win7-x64.zip` |
| Windows 7 / 8 / 10 (32-bit) | `GSketch-0.1.47-Windows-win7-x86.zip` |
| Debian, Ubuntu, Mint (x86_64) | `GSketch-0.1.47-Linux-x86_64.deb` |
| Debian, Ubuntu, Mint (ARM64) | `GSketch-0.1.47-Linux-aarch64.deb` |
| Other Linux, x86_64 | `GSketch-0.1.47-Linux-x86_64.tar.gz` |
| Other Linux, ARM64 (Raspberry Pi 4/5, ARM laptops) | `GSketch-0.1.47-Linux-aarch64.tar.gz` |

`SHA256SUMS.txt` in the release lists a checksum for every file: `shasum -a 256 -c SHA256SUMS.txt`.

### First start

- **macOS:** open the .dmg, drag GSketch to Applications. It is signed and notarized by Apple, so it opens with no warning.
- **Windows:** run the installer, or unzip a zip and run `gsketch.exe` (`install.cmd` in the zip adds shortcuts and opens `.gsk` files). It is not code-signed yet, so SmartScreen may say "unknown publisher": **More info → Run anyway**.
- **Debian, Ubuntu, Mint:** open the .deb, or run `sudo apt install ./GSketch-0.1.47-Linux-x86_64.deb`. `sudo apt remove gsketch` removes it.
- **Other Linux:** `tar xzf` the file, then run `./gsketch` (or `./install.sh` to add it to your applications menu).

GSketch checks for a new version when it starts and every hour and installs it for the next start; an urgent one offers a restart at once. (The .deb: press **Update GSketch** when it shows, and install the file it downloads.) **Edit › Settings › Install updates by themselves** turns that off.

No account is needed on the desktop: models are `.gsk` files on your computer. To get the models you saved online, choose **Sign in** › **Sign in with your browser**: the website opens, you sign in there the way you always do (email link, passkey or password) and allow the computer; then **File › Open from Account** lists your models. The account is free: one G Workshop account for GSketch, GCarve and the other apps.

## System requirements

- **macOS:** Apple silicon, or Intel with macOS 10.12 or newer.
- **Windows:** 10 or 11 (64-bit), or 7 / 8 (64-bit and 32-bit builds). No admin rights needed.
- **Linux:** x86-64 or ARM64, glibc 2.30 or newer (Debian 11, Ubuntu 20.04 and later).
- **All:** OpenGL 2.0 graphics (any driver of the last ~15 years; Mesa is fine).

## Command line and AI assistants

```
gsketch info model.gsk                 what is in a model (--json)
gsketch cutlist model.gsk --csv        the cut list (--json)
gsketch export model.skp model.stl     write another kind of file: .gsk .skp .stl .dae .svg .dxf .csv .pdf
gsketch screenshot model.gsk out.png   a picture (--view Top, --size 1200x800)
```

`gsketch --help` lists everything. On a Mac the program is `GSketch.app/Contents/MacOS/gsketch`.

For an AI assistant that speaks MCP: turn on **Edit › Settings › Let AI agents control GSketch**, then add GSketch's address, given in the [manual](https://gsketch.app/docs/files/#let-an-ai-assistant-work-in-gsketch-mcp). Only programs on your computer can reach it, and every change is one undo step.

## Not what you need?

The browser version at [gsketch.app/app](https://gsketch.app/app/) is the same program, with nothing to install. It needs a free account, which keeps 3 cloud models (shared with GCarve projects); Pro adds 200. The desktop apps here are free.

## FAQ

**Is it really free?** Yes. The desktop apps are free with every tool and export. The online version needs a free account (3 cloud models).

**Is it SketchUp?** No. GSketch is an independent app that works the way SketchUp users expect: the same kind of tools, the same shortcuts (Space, L, R, C, P, M, Q, T…), the same push/pull way of building. Trimble has nothing to do with it.

**Can I open my SketchUp files?** Yes: open or drop a `.skp` file (any version) and its faces, groups, components, colours, textures, tags, scenes, dimensions and text come in ready to push and pull. File › Export SketchUp (.skp) takes a model back with its groups, components, colours, tags and scenes, but not its textures.

**Does it work offline?** Yes.

**I don't have a three-button mouse.** Swipe two fingers to orbit, Shift + swipe to pan, pinch to zoom, or hold ⌥ (orbit), ⌃ (pan) or ⌘ (zoom) while dragging.

## Help and feedback

- Questions, bugs and requests: [gworkshop.app/support](https://gworkshop.app/support/).
- Please attach the `.gsk` file that went wrong and say what you clicked.

## Licence

GSketch is free to use. The program and its files are © Fill in the Blank, all rights reserved; see [LICENSE](LICENSE), the [Terms](https://gworkshop.app/terms/) and [Privacy](https://gworkshop.app/privacy/) pages. This repository holds the downloads and release notes only; it is not the source code.

SketchUp is a trademark of Trimble Inc. GSketch is not affiliated with or endorsed by Trimble.
