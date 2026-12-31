# Changelog

Downloads for every version are on the [releases page](https://github.com/gworkshopapps/gsketch/releases).

## 0.1.55 (2026-12-31)

**If you cut from GSketch, please update. Some boards were listed at a wrong size.**

**Check cut lists made with 0.1.54 or older before you cut: count, thickness, length and width of each row.** Open the file in this version and look at its cut list again; you don't have to change anything in the drawing.

- **A board made shorter could keep its old length in the cut list.** It happened when the end was pushed in past something drawn on the board: a line, a rectangle, a divided edge. The drawing itself can still show a thin leftover there; the cut list, the sheets and the cut files don't count it any more.
- **Two different boards could share one row,** for example a side with two dadoes on one face and a divider with one on each face, or a left and a right side. Parts share a row now only when one fits exactly on the other.
- **Two loose boards with a line drawn from one to the other** counted as one long part.
- **A narrow board marked off with lines on both wide sides** could be listed with its width as its thickness.
- **Edit Cabinet keeps what you drew in the cabinet.** Without a group around it, it was deleted, also when a variable changed the cabinet's size.
- **Paste brings back the size you copied.** A stretched group could come back at twice its size.

One case is still open: if two shapes are drawn right against or over each other on a board and you push its end in through both, check that board's length.

A cabinet with one of its boards exploded is a plain group from then on: Edit Cabinet no longer builds over your work on that board.

## 0.1.54 (2026-12-31)

**If you cut from GSketch, please update. Some boards that are cut into on both faces came out wrong.**

**Which boards, and what to do**
- **Hit:** boards with a dado, pocket or other cut in both faces, and boards with a hole inside a pocket or counterbore. On those, a hole could be missing or as wide as its counterbore, and a shallow cut at the edge, such as a hinge gain, could become a notch right through.
- **Not hit:** plain boards, boards cut into on one face with ordinary through holes, and cabinets as Draw › Cabinet builds them.
- **Before you cut such a board, export it again or send it to GCarve again.** The model itself was always right; only the flat shape made from it was wrong.

**Sizes**
- **5'-3" is five feet three.** With the dash, as on US drawings, it was read as 5 feet minus 3 inches. 5-3/4 and 5' 3-1/2" work too. With spaces it still subtracts: 24 - 3/4.
- **Sizes typed in different units stay right.** After a switch between inches and millimeters, a second size driven by a variable could be read in the old unit, and a count such as n = 3 could be taken for 3 mm.
- **23/32 is shown as 23/32,** in dimensions, in Entity Info and on the scaled drawing. It was rounded to 3/4.
- **A length typed for an edge changes that part.** With loose parts beside each other in one group, it could change another one.
- **Explode keeps a driven board's shape** when its group is turned or scaled.
- **Sizes typed inside a resized group are the sizes you see.** In a board sized from 96 to 48 in, a typed 1 came out as 1/2.
- **Dimensions follow** when you type a size, a length or a radius, change a variable or edit a cabinet. They kept the old number.
- **A rectangle at or past an inner corner of a face cuts it,** for example at the toe-kick notch of a cabinet side. It lay on top, and the pocket was missing.
- **A renamed variable still drives its sizes.**
- A radius typed for the rounded corner of a finished board is refused, as it would bend its faces.

**Cut list**
- **Boards with a hole or dado in another place have rows and numbers of their own.** A small hole a little further along counted as the same part.
- **Drawer sides and ends are lower by the thickness of the drawer bottom,** which goes under them. The finished box is as high as in the model now. Cabinets you already have stay as they are until you rebuild them with Edit Cabinet.
- **Hinges, pulls and shelf pins are counted** for doors and shelves you renamed or made unique.
- With panels thicker than 3/4 in, the top drawer box stays clear of the top.

**Your model**
- **Select All leaves hidden parts alone.** Delete removed them too, unseen.
- **A copy still in your hand goes when you choose another command.** It could stay exactly on the original, and the cut list counted both.

**Opening files**
- **Two parts that touch keep the face between them** when you open an OBJ made of four-sided faces.
- **COLLADA files that don't say which way is up, or have X up, stand upright.** Some glTF files no longer bring a part in twice.
- **Parts inside more than 16 groups in each other** are shown, listed and exported.
- 2D drawings of 4,000 to 20,000 pieces come in at once instead of freezing the window.

**Also**
- A tilted cabinet with a driven size can no longer make GSketch hang.
- **A component you keep but have not placed** no longer gets wrong parts when you rebuild a cabinet it holds.
- A board with one hidden face goes whole into a COLLADA file.
- After a sudden end with unsaved work, the safety copy stays.

## 0.1.53 (2026-12-30)

**The Measurements box tells the truth after you type a size.**

- **After typing an exact size and pressing Enter, the box shows that size.** It went on showing the last size under the mouse, so a rectangle typed as 24,12 could read 13'. The shape itself was always right.
- **The cursor in the Measurements box and in notes is a line again.** It showed as a small empty box.
- **American spelling everywhere in English:** color, center, gray, meters. Sheet prices you saved for gray stock carry over.

## 0.1.52 (2026-12-28)

- **Updates install more reliably on Windows.** If another program, such as a virus scanner, holds GSketch's file for a moment, the update now waits and tries again instead of giving up. The list of checksums is asked for again too when GitHub doesn't answer.
- Open… no longer asks to save your changes first: the file opens in a tab of its own and your model stays open.
- Two sizes typed for a rectangle, such as 24,36, show both beside the box.
- On a Mac the icon in the Dock keeps its size while GSketch runs. The Windows icon has a picture for screens set to 150 %.

## 0.1.51 (2026-12-28)

**If you keep models in your account and use Save As on the desktop, please update.**

- **Save As no longer touches the original in your account.** A model opened from your account and saved under a new name stayed linked to the original. GSketch then saved your changes to the copy over the original, also by itself. Now the copy is a model of its own.
- If this happened to you: File › Open from Account › Earlier versions has what the original was before.
- In the browser, one notice instead of two when the browser resets the graphics.

## 0.1.50 (2026-12-25)

**Cut lists, saved parts and unsaved work are safer again. If you cut from GSketch, please update.**

**Sizes and cut lists**
- **Typing a new length for a rectangle's edge keeps it square.** Only one corner moved before, and the part was cut out of square.
- **Boards of the same size with different holes** have rows and numbers of their own.
- **A cut that can't be made is refused.** Solid Tools and Cut Dado said "done" and left a broken board, for example when a dado ran into a hole.
- **A resized part goes into the library at the size you gave it.** It was saved at its old size.
- **A turned group can't be bent any more** by typing one size for it. GSketch says what to do instead.
- **A cabinet driven by a variable keeps what you added to it,** such as a handle.
- **Paint and grain stay** when you cut a pocket into the painted side, **hardware** counts the doors, drawers and shelves that are there, and a hollow inside a block is no longer listed as a part.

**Your work**
- **"Save changes?" stays with the tab it is about.** While a model was being saved to your account, the question could end up on another tab, and Don't Save threw that tab's work away.
- **No hidden copies.** Giving up a paste with Esc, pasting twice, or undoing a copy left it exactly on top of the original, and the cut list counted both.
- **On a tablet, a pinch no longer takes back your last edit.**
- **After you delete a model from your account,** the list shows the others again. It said there were none.
- **New** leaves a saved model open in its own tab.

**Drawing**
- **Press, drag and let go** draws a shape, with the mouse and with a finger.
- **A size typed right after you draw** changes the shape you just drew.
- **Two sizes with decimal commas:** 60,5 x 40,5.
- An STL, OBJ, SVG or DXF you open first is a model of its own, not a part standing in the sample house.

**Easier to find and read**
- Units are in Settings and in the command search.
- Buttons that were still English are translated, and messages say what to do.
- The Cut List shows lengths and widths in small windows. On a phone, the first view fills the screen.

## 0.1.49 (2026-12-25)

**Your work is safer, and exact sizes can be typed on a tablet. Please update.**

**Unsaved work**
- **The safety copy no longer waits for a pause.** It was written 3 seconds after your last change, so if you worked without stopping there was none after a crash. Now it is at most about 10 seconds behind.
- **Delete and other keys no longer reach the model behind an open question.** With "Save changes?" open, Delete could remove the selected parts.

**3D printing**
- **Export STL now asks for the unit:** Millimeters (3D printing) or Inches. Until now the file was always in inches, and 3D printing programs opened the model 25 times too small.
- The file says which unit it is in, so GSketch opens it at the right size again.
- **If you use the command line or an AI agent:** `stl` now writes millimeters. Use `stl-in` for inches as before.

**Typing**
- **Click or tap the Measurements box** to type a size in a real text field. On a tablet this opens the keyboard.
- **Notes are typed in a real text field too,** so you can move the cursor, paste, and write Chinese, Japanese and Korean.
- **Chinese, Japanese and Korean letters show** in notes, names and the scaled drawing, whatever language GSketch is in. Many were empty boxes before.
- **A line can be typed as x,y,z** along the axes, without pointing first.

**Push/Pull**
- Click a face and type a size without moving: the face comes toward you. A rectangle on the ground went down instead of up.

**In the browser, on a tablet**
- **A tap counts once.** Every tap counted twice, so Push/Pull ended as soon as it began.

## 0.1.48 (2026-12-25)

**Cut lists, cut files and unsaved work are safer. If you cut from GSketch, please update.**

**Cut lists and cut files**
- **Boards with grooves on both faces keep their outline.** The cut file could have a groove cut right through, or lose a notch or a hole.
- **A tenon is part of the cut outline.** Before, only the rail without it was drawn.
- **Parts with a sloped edge** are measured along their straight side, with the grain that way. A 48 × 24 side could be listed as 53 1/8 × 22 3/4.
- **A cabinet that gets another width, depth or height** (typed, or through a variable) keeps the thickness of its boards, its paint and its variables. Before, the boards were stretched with it: 3/4" became 0.9".
- **Parts as long or wide as the sheet** (96" on a 4 × 8) are laid out. They were left out as "bigger than a sheet".
- **Parts of the same size but another shape** have rows and numbers of their own, and a board with a groove is no longer counted with a plain one.
- **Hidden parts**, and parts on a hidden tag, are left out of the Cut List, the sheets, the cut files, STL, COLLADA and the scaled drawing. The Cut List says how many.
- **L-shaped faces from OBJ and COLLADA files** keep their shape.

**Your work**
- **Two GSketch windows no longer delete each other's safety copies.** The same goes for two browser tabs. After a crash, the work of every window is offered again.
- **Save asks before it replaces a file that changed** since you opened it, in another window or on another computer.
- **Very big models** come back after a crash too, and a large .gsk you saved opens again.
- **My parts** added in two windows are all kept.

**Editing**
- **No more crash when the group you work in goes out of view** (hidden in the Outliner, by a tag, a scene or an undo). GSketch leaves the group.
- **Ctrl+Z, Ctrl+C or an Alt-drag no longer change what Push/Pull does.** Only a tap on the key does.
- **In a front or side view, shapes stand upright.** Rectangles and circles were drawn flat on the ground, where you couldn't see them. A typed size goes to the side the cursor is on.
- **Groups can be grouped,** and painting a cabinet paints all of its parts.
- **Rotate, 3D Text, Section Plane and drawing** use the face you click on a group too.
- **Locked groups** can't be exploded, resized or cut either. **Unhide All** also finds what is hidden inside other groups.
- **Make Group, Copy, Delete, Explode and Soften** are quick on big imported models. They could freeze GSketch for minutes.
- **On a tablet, two fingers zoom and pan** without drawing.

**Windows and command line**
- Uninstalling while GSketch is open asks you to close it first.
- `gsketch screenshot` reports a file it can't open.

The manual now has a page with what GSketch can't do yet.

## 0.1.47 (2026-12-24)

**More SketchUp files from 2020 and older open, and GSketch says so when a file can't be read or only partly.**

**SketchUp files (2020 and older)**
- **Files with dimensions keep their model.** When a dimension was stored before the corner it measures from, everything that stood in the model itself was left out, or the file did not open at all. If an old .skp file came in empty or incomplete, please try it again.
- **Files whose tags carry a texture open.** They were refused before.
- **You are told when something is missing.** If a file holds an object GSketch can't read yet, for example a radius dimension, the part before it opens and the status bar says that something may be missing. Before, nothing was said.

**Opening files**
- **A double-clicked file that can't be read shows why.** Before, GSketch started with the sample model as if nothing were wrong.

**Drawing**
- **Arc and Rotated Rectangle** always draw. With the second point on certain corners, nothing appeared.

**Linux**
- The update window for the .deb package says what it does: it downloads the new package and shows how to install it.

## 0.1.46 (2026-12-24)

**This version stops one computer from saving an older model over newer work from another one.**

**Models in your account**
- **GSketch asks before it writes over a newer version.** Did you save the model on another computer, or in another browser window, after you opened it here? Then nothing is written until you choose:
  - **Keep both** saves yours as a copy beside it.
  - **Use that one** opens the other version and drops your changes here.
  - **Replace it** saves yours in its place.
- **Saving by itself never decides this for you.** Your work stays open and unsaved until you answer.
- **Earlier versions**: a version that was written over from another computer stays for up to 90 days. File › Open from Account… › Earlier versions opens a copy of it or puts it back.
- A model that was deleted on the other computer can be saved again from here.

Update GSketch on every computer you use: older versions still save without asking.

**The manual**
- "Use the same account model on two computers" describes the new way.

## 0.1.45 (2026-12-24)

**This version keeps your work safer: after a crash, every model you had open comes back, not only the one on screen.**

**Your work**
- **"Restore unsaved work?" brings back every tab** with unsaved changes, each in a tab of its own. Before, only the model on screen was kept, and work in the other tabs was lost.
- **Work you haven't restored yet stays kept** while the question is open, and is offered again at the next start if you close it without an answer.
- The copy is written about 3 seconds after a change, so the very last change before a crash can still be missing.

**In the browser**
- **The copy is on the disk at once.** It used to take the browser up to a minute, and a browser that stopped before that lost it. There is room for bigger models too.

**Updates**
- **A slow connection no longer stops an update.** The download was given up after 30 seconds. Now it takes the time it needs, goes on where it stopped when the connection breaks, and shows how far it is. If "Update GSketch" keeps failing in your version, download this one by hand once; the next ones install by themselves.

**The manual**
- New: what happens when you use the same account model on two computers.

## 0.1.44 (2026-12-24)

**Please update: this version fixes sizes and parts that could come out wrong.** It comes from a full review of the program.

**Check these again before you cut:** cut lists and cut files of parts with a notch or strip cut from an edge, parts cut or recessed on both faces, metric projects (sizes were up to 0.2 mm off), and anything where you typed a fraction of a foot, or feet and inches after a minus or a times sign.

**Sizes you type**
- **Fractions of a foot or a millimeter** are read right: `4 1/2'` came out as 48 in instead of 54, and `1/2mm` as half an inch.
- **Feet and inches count as one length**: `10' - 2'6"` is 7' 6", `2*4'6"` is 9'. In a metric project, `4'6` works too.
- **A typed push, turn, offset or section cut goes the way you say** when the mouse hasn't moved since the click. `-1/4` could go out instead of in.
- **An edge's length**, typed in Entity Info for a board, moves the whole end. It used to pull one corner and twist the board.

**Drawing on boards**
- **A rectangle from a board's edge** (also a pie or freehand shape) and **lines that close on a face** now cut that face. Push it and you get a notch or a pocket. Before, the shape lay on top and made a second part inside the board.
- **A notch or strip pushed right through** is cut out of the far side too, so cut lists and exports show it.
- **A recess drawn round a hole** keeps the hole.
- **Solid Tools**: where a bar goes right through a post, the result could have the wrong shape.
- **Round Corners** with half the board's width makes a proper solid when pushed.

**Cut lists, sheets and exports**
- **Metric sizes are exact**: a 500 mm part was listed as 500.1 mm.
- **Parts cut on both faces** (a panel recessed front and back, a divider with dadoes on both sides) are exported whole. Pockets that don't go through are no longer exported as holes.
- **Imported parts** of one thickness share their sheets again.
- **Sheets for CNC** says how many parts are too big for a sheet.
- **Cabinets**: in a drawer bank, and with drawers below doors, the lowest drawer front sits in line with the others. Its size was right, its place was not. A cabinet kept in the Library keeps its hardware and edge banding. For an older cabinet, use Edit Cabinet › Rebuild.
- **Materials**: a board painted on one side only is listed with that material.
- **The cut list CSV** shows accented letters correctly in Excel.

**Your work**
- **"Don't Save"** counts only for the quit you gave it in. Work done after a quit that didn't go through is asked about again.
- **"Restore unsaved work?"** closed without an answer is really asked again at the next start.
- **Save and close** closes the tab you asked about, even if you have moved to another one.
- **Open the Sample Model** opens in a tab of its own when you have unsaved work.
- **Two tabs** can no longer save over each other's file.
- **Models in your account** are saved again by themselves after a failed save or a new sign-in.
- Two crashes are gone: grouping or deleting a face while an offset or push was under way, and 3D Text after switching tabs.

**Also**
- **Ctrl+C, Ctrl+X and Ctrl+V** work in the 3D view on Windows and Linux.
- **Variables and tag names** can be typed in the side panel again.
- **Move with a copy**, then Esc: the copy goes away instead of staying hidden on top of the original. Notes and dimensions stay with the original.
- **Opening files**: SketchUp components with their own overall scale, COLLADA faces with holes, triangle strips, and STL files that were refused before.
- **Command line**: a mistyped option is reported, and an export never writes over the file it reads. A COLLADA export with textures has to be named `.zip`.

## 0.1.43 (2026-12-22)

**New: .deb packages for Debian, Ubuntu and Mint, for x86_64 and arm64.**

**Linux**
- **The .deb** adds GSketch to the menu with its icon, opens `.gsk` files with it, and brings in the libraries it needs. Install it by opening the file, or with `sudo apt install ./GSketch-0.1.43-Linux-x86_64.deb` (`aarch64` for ARM). `sudo apt remove gsketch` takes it out again.
- With the .deb, "Update GSketch" downloads the next one and shows how to install it. The .tar.gz is still here and updates itself as before.
- **The window opens on newer systems without a graphics driver**, such as Ubuntu 24.04 in a virtual machine.

**Updates**
- An update opens its box by itself only when it is urgent. For any other one the "Update GSketch" button at the top is enough.

**Command line and AI agents**
- In the Windows Command Prompt, sending the output to a file or another program works: `gsketch info model.gsk > info.txt` wrote an empty file.
- `gsketch cutlist model.gsk | head` ends quietly on Mac and Linux.
- `add_cabinet` takes sizes as text, such as `23/32in` or `18mm`. It used the standard size without saying so.

## 0.1.42 (2026-12-22)

**Please update: this version fixes ways work could be lost, and cut lists that could show a wrong size.**

**Your work**
- **A full disk no longer costs you your file**: saving or exporting over a file keeps the old one until the new one is written completely.
- **Quitting**: after a quit that you cancelled, or whose save failed, a model you had answered "Don't Save" for could later close without asking. GSketch asks again now.
- **The recovery copy** stays until you have answered "Restore unsaved work?".
- **Models in your account**: two saves at the same moment could end up in the wrong model. They now go one after the other, and a model that is already open is shown instead of opened twice.

**Sizes**
- **Cut lists show 1/32 and 1/64 inch where a size needs it**: 23/32 plywood was listed as 3/4". Sizes that fit 1/16 look the same as before.
- **Sizes set by variables keep the unit they were typed in**: 24 inches could turn into 24 mm on a device set to millimetres. Fractions such as 3/4" and counts work in variables too.
- Boards standing at a slight angle, parts with a tenon and scaled cabinets are measured and laid out at their true size.
- The box of a single-drawer cabinet clears the top panel, and Nest by shape keeps the wood grain along the sheet.

**Also**
- Text labels from SketchUp files keep their leader lines, and mirrored groups export to COLLADA the right way round.
- On Windows, `install.cmd remove` deletes only GSketch's own files.
- GSketch is free. After an export it may now show one quiet line about supporting it, at most once in 14 days, and never for Pro members.

## 0.1.41 (2026-12-19)

- **Big SketchUp files open**: a large model made of many components (about 50 MB of model data or more) could be refused as having "nothing to draw", or come in with parts missing. Files up to about four times that size now come in whole, and a bigger one is refused with a message that says so.

## 0.1.40 (2026-12-19)

- **Mac: the app no longer closes by itself while an Open or Save window is up**. This could happen when opening, saving or exporting a file, or when choosing Save as you quit.

## 0.1.39 (2026-12-18)

- **More SketchUp files open**: files saved by SketchUp 2020 without any components no longer come in empty, files with dashed tags (2019 and 2020) are no longer refused, and more files from SketchUp 4, 5 and 8 read.
- **SketchUp text labels**: labels from SketchUp 2021 to 2027 come in with their leaders, and labels in older files land where they were.
- **Clearer message**: when a SketchUp file has nothing to draw, the message lists what it does hold (pictures, section planes, unplaced components).

## 0.1.38 (2026-12-18)

- **Big DXF and SVG drawings open**: up to 300,000 line pieces (it was 20,000). In a very big drawing, open lines that meet stay lines: select them and use Edit › Make Faces.
- **Faster with big drawings**: drawings made of separate lines load quickly, and Push/Pull and redrawing a panel with thousands of holes no longer stall.
- **Scrolling always zooms**: a new switch in Settings for mice with smooth scrolling that turned the view instead of zooming.
- **Clearer messages**: an empty SketchUp file says what it lacks, and a crash report keeps the first error.

## 0.1.37 (2026-12-17)

- **SketchUp files that won't open say which SketchUp saved them**: the message now ends with the version (for example "SketchUp 2025"), so a problem report tells us which kind of file to look at. Meanwhile, saving the file as an older SketchUp version or exporting COLLADA (.dae) from SketchUp opens in GSketch.
- **SketchUp files with only dimensions, text or guides** now open instead of being refused.

## 0.1.36 (2026-12-17)

- **Mac: no more closing on Export**: when macOS doesn't open the Save or Open window (seen with Export Scaled Drawing (PDF)), GSketch now says so in the status bar and keeps running. Try the command again.

## 0.1.35 (2026-12-16)

- **Smaller save files**: .gsk files are now saved compressed, about five times smaller. GSketch still opens older .gsk files. GCarve 0.1.70 and later open the new files; GSketch 0.1.34 and older can't.
- **Change your keyboard shortcuts**: Edit › Settings › Keyboard shortcuts lets you search, set new keys, clear one, or reset them all. Menus, tooltips and the command palette show your keys.
- **Windows installer**: GSketch-0.1.35-Windows-setup.exe installs GSketch for you on Windows 10 and 11, with Start menu and desktop shortcuts, .gsk file opening, and an uninstaller. The zips are still there for Windows 7 and portable use.
- **Command line**: `gsketch info`, `cutlist`, `export` and `screenshot` work without opening a window (`gsketch --help`). AI assistants connected over MCP can also open and export files.
- **Updates you can't miss**: when a new version is out, the Install box opens at start and the top bar shows a blue Update GSketch button.
- **Send to GCarve** is now the main button at the right of the top bar.
- Opening a file GSketch can't read now lists the kinds it does open, and an SVG that holds only a picture or only text says so.
- Saves to your account happen at most once a minute while you work.
- Tools with no key no longer show empty brackets in their tooltips.

## 0.1.34 (2026-12-10)

- **Open .gsk files from Finder or Explorer**: double-click a model to open it in GSketch (on Windows after running `install.cmd`).
- **Your own tool order**: drag a tool on the tool rail onto another to move it; View › Reset Tool Order puts them back.
- **Joinery**: Edit › Joinery › Cut Mortise and Tenon (two touching boards), next to Cut Dado or Rabbet. The cut list gives a tenoned board its full length.
- **Cabinets**: drawers can go below the doors (Cabinet box › Drawers below the doors).
- **Textures**: drag a texture along its face (Entity Info › Drag on the face to move it).
- **Scaled drawings (PDF)**: Chinese, Japanese, Korean and Vietnamese text now prints.
- **SketchUp export (.skp)**: tags and scenes are kept.
- **Vietnamese**: GSketch in Tiếng Việt (Edit › Settings › Language).
- Update checks follow the new release page at github.com/gworkshopapps/gsketch.

## 0.1.33 (2026-12-10)

- **The same look as GCarve**: the top bar and tool icons match GCarve. Sign in, the Donate heart and Update GSketch sit at the top right; tool names show in the tooltips, or under the icons with View › Names Under the Tools.
- **Mac: a new install window** when you open the download.
- **Windows 7 / 8 builds start on real PCs**: the win7 64-bit and 32-bit downloads crashed at start on real Windows (they only ran under Wine). Both now open and draw, checked on a Windows 11 laptop.

## 0.1.32 (2026-12-08)

- **No Donate for supporters**: signed in with a Pro or founder account, GSketch no longer shows Donate (top bar, Help menu, Settings or the command palette).

## 0.1.31 (2026-12-07)

- **Push/Pull fix**: pushing or pulling some faces (one whose outline runs along the same edge twice, or a push by next to nothing) could stop GSketch. It now carries on.
- **Lists**: buttons inside a list row get their own clicks.

## 0.1.30 (2026-12-02)

- **No quitting during a save**: while your work is being saved to your account or sent to GCarve, GSketch stays open until it is done. If the save fails, it stays open and says so.
- **Mac: Quit from the Dock and logging out ask about unsaved changes**, as closing the window already did.

## 0.1.29 (2026-12-02)

- **Updates install by themselves**: GSketch checks when it opens and every hour, installs a new version in the background and offers a restart. Settings › Install updates by themselves turns it off. Every download is checked against SHA256SUMS.txt first.

## 0.1.28 (2026-12-02)

- **Light and dark look**: Settings › Appearance has Dark, Light and Match the system. Menus, panels and dialogs change; the 3D view stays the same. Dark stays the default.
- **Buttons read better**: text on blue buttons is white, and dropdowns show the hand pointer.

## 0.1.27 (2026-11-22)

- **Your data, your choice**: GSketch now says what it sends to get better (which features get used and short problem reports, with your account when you're signed in; never your models or file names). Settings › Help improve GSketch turns it off, and Delete my data removes what was sent.

## 0.1.26 (2026-11-20)

- **Help opens the user manual**: Help › User Manual opens gsketch.app/docs/ in your language. The How Do I… box is gone.
- **Big 3D files open**: STL, OBJ, glTF and COLLADA files with up to 600,000 triangles open as they are; bigger ones open simplified to fit and the status line says so. Files over 2 million triangles and too-big SketchUp models say what to do.
- **Send problem reports**: Settings › Send problem reports turns off the automatic reports. When on and signed in, they carry your account, never file names.

## 0.1.25 (2026-11-17)

- **Four more languages**: Korean, Dutch, Polish and Turkish join Spanish, German, Japanese, French, Brazilian Portuguese, Italian and Simplified Chinese (Settings › Language; picked by itself from your computer's language).
- The right-click menu and the account, report and colour boxes are translated in every language now.

## 0.1.24 (2026-11-16)

- **Hide ♥ Donate**: the × beside ♥ Donate in the top bar puts it away. Settings › "Show ♥ Donate in the top bar" brings it back, and Donate stays in the Help menu.

## 0.1.23 (2026-11-16)

**Your work stays yours**
- A save to your account that is still on its way can no longer land on another model (New, Sample or a closed tab in between could put an empty or different model over the saved one).
- "Save changes? › Save" on an account model saves to the account. A failed or signed-out save is shown in red and autosave tries again.
- Paint, textures and tags stay on when you make a group, copy with Move or explode. Edges softened by hand stay soft.
- Backspace while moving something no longer deletes it. A cancelled Import no longer turns the next model you open into a component.
- An edit that fails no longer empties Redo.

**Right results**
- Variables in millimetre and feet projects: `w / 2` and `2*t` were scaled wrong.
- Follow Me beside other geometry faces out. Mirrored parts from COLLADA and glTF come in right side out.
- Arrays can be typed as /5, x5 or *5, and a variable's name can start a typed value.
- Clicks on empty space land on the ground in parallel views.

**Harder to break**
- Damaged or hand-made .skp, .gsk, glTF, COLLADA and STL files are refused instead of crashing or freezing the app.
- Fixed crashes on a crossing selection box over an emptied group and on Delete in the middle of Offset.

**Windows and Linux**
- Hints, the welcome card and How Do I…? name the keys your computer has (Alt, Ctrl).
- Windows: `install.cmd` in the download adds GSketch to the Start menu and desktop (`install.cmd remove` takes it out). On a PC or virtual machine without OpenGL 2, the 64-bit build starts by itself on a bundled software renderer (Mesa), and updates work there too. If no renderer works, a message says why.
- Linux: the menu entry, launcher and taskbar show the GSketch icon, and .gsk files open with GSketch.

The Cabinet box, welcome card and more messages are translated.

## 0.1.22 (2026-11-10)

**AI assistants can drive GSketch.** Settings › Let AI agents control GSketch starts an MCP server on this computer only (http://127.0.0.1:7807/mcp; off by default). AI assistants can read the model, add boxes and cabinets, set variables, select and move groups, run any menu command and take a screenshot. Each action is one undo step.

**Safer saving**
- "Save changes?" asks every time: it could skip the question after one Save, or skip a second unsaved tab when quitting.
- A save to your account no longer marks edits made during the upload as saved.
- Pasting groups copied from another model, or placing a component inside itself, can no longer damage the file or freeze the app.
- Fixed a crash on Delete after undoing a dimension.

**Easier to read**
- Short windows show every tool in two columns.
- The Cut List gives sizes in inches (34 1/2") and square feet, and scrolls sideways in narrow windows.
- The Cabinet box sits top right, off the cabinet it builds.
- The paint box folds its colour editor away.
- The Instructor shows one line, with More for the rest.

**Updates:** the Mac update checks it is signed by GSketch's maker; restart after an update works on Linux; a failed update can be tried again.

## 0.1.21 (2026-10-29)

GSketch 0.1.21

- **Updates install themselves**: when a new version is out, Help › Update available › Install update downloads it and puts it in place of the one you have; Restart now opens the new version. Your models and settings stay. If it can't install there, the download page opens instead. (This takes effect from the next release on: 0.1.20 and older still download the file for you to install.)

Free for personal and commercial use. Mac: open the .dmg and drag GSketch onto Applications. Windows: unzip and run GSketch.exe. Linux: untar and run ./gsketch.

## 0.1.20 (2026-10-29)

GSketch 0.1.20

- **Stamp, Drape and Flip Edge for terrains**: Draw › Stamp cuts a level pad the shape of a face into a terrain with a slope round it; Draw › Drape lays edges (a path) onto a terrain; Draw › Flip Edge turns the edge between two terrain triangles.
- **Dimension styles**: Model Info › Dimensions picks the end marks (ticks, arrows, dots or none) and the text size, on screen and on printed drawings.
- **Leader text**: select a text note to give it a dot, an arrow or no leader line.

Free for personal and commercial use. Mac: open the .dmg and drag GSketch onto Applications. Windows: unzip and run GSketch.exe. Linux: untar and run ./gsketch.

## 0.1.19 (2026-10-29)

GSketch 0.1.19

- **Parts library**: Components › Library has 2×4s, 2×6s, posts, boards, plywood sheets and a table leg at their real sizes; right-click any group › Add to Library to keep your own parts for every model.
- **Dado joints**: put a shelf against a side, select both, Edit › Joinery › Cut Dado: the side gets the slot, the shelf grows into it, and the Cut List has the real length.
- **Texture position**: move, turn or size a face's picture in Entity Info › Texture position.

Free for personal and commercial use. Mac: open the .dmg and drag GSketch onto Applications. Windows: unzip and run GSketch.exe. Linux: untar and run ./gsketch.

## 0.1.18 (2026-10-29)

GSketch 0.1.18

- **Scaled drawings (PDF)**: File › Export Scaled Drawing (PDF) prints the model as the view shows it, straight on with hidden edges left out, at the biggest standard scale that fits Letter, Tabloid, A4 or A3, with your dimensions and notes.
- **SketchUp export keeps groups and components**: File › Export SketchUp (.skp) writes groups and components as SketchUp groups and components, nested and named.
- **Update notices for apps left open**: the app looks for a newer version every 6 hours, not only at start.

Free for personal and commercial use. Mac: open the .dmg and drag GSketch onto Applications. Windows: unzip and run GSketch.exe. Linux: untar and run ./gsketch.

## 0.1.17 (2026-10-28)

**New**
- **Mac menu bar**: on a Mac, File, Edit, View and the other menus are in the Mac's own menu bar at the top of the screen, with the usual GSketch menu (About, Check for Updates, Settings ⌘,, Hide, Quit ⌘Q). Windows and Linux keep them in the window.

**Notes**
- The Mac app is signed and notarized by Apple: it opens with a double-click.
- Macs: Apple silicon, and Intel Macs from macOS 10.12 on. Windows: x64 for 64-bit Windows 10 / 11; win7 files for Windows 7 / 8 and any 32-bit Windows 7, 8 or 10.
- In 0.1.4 and later, Help › Check for Updates › Update now installs it.
- The Windows files are not code-signed yet (see the README for the first start).

## 0.1.16 (2026-10-28)

**New**
- **Easier Mac install**: the Mac download opens on a window that shows where to drag GSketch (onto the Applications folder).

**Notes**
- The Mac app is signed and notarized by Apple: it opens with a double-click.
- Macs: Apple silicon, and Intel Macs from macOS 10.12 on. Windows: x64 for 64-bit Windows 10 / 11; win7 files for Windows 7 / 8 and any 32-bit Windows 7, 8 or 10.
- In 0.1.4 and later, Help › Check for Updates › Update now installs it.
- The Windows files are not code-signed yet (see the README for the first start).

## 0.1.15 (2026-10-27)

**New**
- **Translations finished**: messages with numbers, cabinet part names, hardware, materials, the Cut List headings, snap labels and mouse-style tips now come in all seven languages (Edit › Settings › Language: Español, Deutsch, 日本語, Français, Português (Brasil), Italiano, 简体中文).

**Notes**
- The Mac app is signed and notarized by Apple: it opens with a double-click.
- Macs: Apple silicon, and Intel Macs from macOS 10.12 on. Windows: x64 for 64-bit Windows 10 / 11; win7 files for Windows 7 / 8 and any 32-bit Windows 7, 8 or 10.
- In 0.1.4 and later, Help › Check for Updates › Update now installs it.
- The Windows files are not code-signed yet (see the README for the first start).

## 0.1.14 (2026-10-27)

**New**
- **Seven languages**: Edit › Settings › Language switches GSketch to Español, Deutsch, 日本語, Français, Português (Brasil), Italiano or 简体中文. It starts in your computer's language when it is one of them. Menus, tools, dialogs, messages and the How Do I… guide are translated.

**Notes**
- 0.1.13 (earlier today) added tabs, radius and angle dimensions, Trim and Split, rulers, Edge Extensions, Terrain, Match Photo, Export SketchUp (.skp), Nest by shape and accessibility settings.
- The Mac app is signed and notarized by Apple: it opens with a double-click.
- Macs: Apple silicon, and Intel Macs from macOS 10.12 on. Windows: x64 for 64-bit Windows 10 / 11; win7 files for Windows 7 / 8 and any 32-bit Windows 7, 8 or 10.
- In 0.1.4 and later, Help › Check for Updates › Update now installs it.
- The Windows files are not code-signed yet (see the README for the first start).

## 0.1.13 (2026-10-27)

**New**
- **Tabs**: several models open at once (File › New Tab ⌘T); an empty model shows a Start card.
- **Dimensions**: diameter or radius of circles and arcs, and Tools › Angle Dimension.
- **Solid Tools › Trim and Split.**
- **Rulers** in straight-on views (Perspective off): drag guides out of them.
- **View › Edge Extensions** (with Profiles: SketchUp's sketched look).
- **Terrain**: Draw › Terrain from Face / from Contours, and Tools › Smoove.
- **Match Photo**: model over a photo with its camera.
- **File › Export SketchUp (.skp)**: faces, colours and lines (2017 format).
- **Scenes** from SketchUp 2013–2020 files.
- **Cut List › Nest by shape (CNC)**: parts nested by their true outline.
- **Cabinets**: drawer slide room, box sides and bottom thickness; hardware follows a scaled cabinet.
- **Settings › Accessibility**: large text, high contrast, large snap marks and grips (all off by default).

**Notes**
- The Mac app is signed and notarized by Apple: it opens with a double-click.
- Macs: Apple silicon, and Intel Macs from macOS 10.12 on. Windows: x64 for 64-bit Windows 10 / 11; win7 files for Windows 7 / 8 and any 32-bit Windows 7, 8 or 10.
- In 0.1.4 and later, Help › Check for Updates › Update now installs it.
- The Windows files are not code-signed yet (see the README for the first start).

## 0.1.12 (2026-10-26)

**New**
- **The right app icon** on Mac, Windows and Linux (0.1.10 and 0.1.11 showed a black square with a chevron).
- **View › Profiles**: the model's outline drawn thicker, as SketchUp's default style does.
- **Dimensions and text notes from older SketchUp files** (2013 to 2020) come in too.

**Notes**
- The Mac app is signed and notarized by Apple: it opens with a double-click.
- Macs: Apple silicon, and Intel Macs from macOS 10.12 on. Windows: x64 for 64-bit Windows 10 / 11; win7 files for Windows 7 / 8 and any 32-bit Windows 7, 8 or 10.
- In 0.1.4 and later, Help › Check for Updates › Update now installs it.
- The Windows files are not code-signed yet (see the README for the first start).

## 0.1.11 (2026-10-26)

**New**
- **Dimensions come in from SketchUp files** (SketchUp 2021 and later): every linear dimension lands where it was, on the wall or part it measures, in each copy of a component.

**Notes**
- The Mac app is signed and notarized by Apple: it opens with a double-click.
- Macs: Apple silicon, and Intel Macs from macOS 10.12 on. Windows: x64 for 64-bit Windows 10 / 11; win7 files for Windows 7 / 8 and any 32-bit Windows 7, 8 or 10.
- In 0.1.4 and later, Help › Check for Updates › Update now installs it.
- The Windows files are not code-signed yet (see the README for the first start).

## 0.1.10 (2026-10-26)

**New**
- **The Mac app is signed and notarized by Apple**: it opens with a double-click, no "unidentified developer" warning.
- **Report a problem in one click**: error messages come with a Report… link that opens the report form already filled in; after an unexpected close the app offers to send a report at the next start.
- **Circles and arcs are one piece**: click any edge of one to select it all, and type a new Radius in Entity Info.
- **Safer opening**: dropping a file or opening one from your account asks to save unsaved changes first, and a file opened after an account model no longer saves over that model.

**Notes**
- Macs: Apple silicon, and Intel Macs from macOS 10.12 on. Windows: x64 for 64-bit Windows 10 / 11; win7 files for Windows 7 / 8 and any 32-bit Windows 7, 8 or 10.
- In 0.1.4 and later, Help › Check for Updates › Update now installs it.
- The Windows files are not code-signed yet (see the README for the first start).

## 0.1.9 (2026-10-22)

**New**
- **Save changes?** Closing the window, New or Open with unsaved changes now asks first: Don't Save, Cancel or Save.

**Notes**
- Same features as 0.1.8, rebuilt so the files carry no build-machine paths. Older downloads were removed.
- Macs: Apple silicon, and Intel Macs from macOS 10.12 on. Windows: x64 for 64-bit Windows 10 / 11; win7 files for Windows 7 / 8 and any 32-bit Windows 7, 8 or 10.
- In 0.1.4 and later, Help › Check for Updates › Update now installs it.
- The macOS app is not notarized and the Windows files are not code-signed yet (see the README for the first start).

