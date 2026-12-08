# Ocellux 0.24.6

The first public release of Ocellux, a fast image viewer and image optimizer for Linux, macOS and
Windows 11. Downloads and checksums are on the
[release page](https://github.com/WaveboSF/Ocellux/releases/tag/v0.24.6); see [INSTALL](../INSTALL.md)
for the requirements.

## New in 0.24.6

**Ocellux installs itself on Linux.** The Linux download, `Ocellux-0.24.6-Setup-amd64.run`, is the program itself:
double-clicked, it opens its own setup window, where you type or browse to the installation folder and choose a
desktop icon. An installed Ocellux updates, repairs, moves or removes itself with **Options > Install or remove
Ocellux**, or with **Install or remove Ocellux** in the right-button list of its menu entry; `ocellux --remove`,
`ocellux --status` and `ocellux --install-to FOLDER` do it without a window. The setup needs no Python, Tk or KDialog
any more; Browse… uses the desktop's file chooser, else Zenity, and the folder can always be typed.

## Also new since the last builds

**Thumbnail strip.** Under the picture a strip shows the previous and the next pictures, each with its
file name, the shown one in the middle and marked; a click jumps to a picture. It is there from the first
start, its thumbnails never smaller than 128 × 128 points. With the pointer at its left or right end it
scrolls on, the faster the nearer the edge, and a light triangle shows it; the mouse wheel over it scrolls it too, one
picture a notch, as fast as you turn the wheel; how close to the end that
starts and how fast it scrolls is set in **Settings > Files**. A thin bar at its bottom shows where you
are in the folder and can be dragged. Drag the strip's upper edge to make it larger; the height comes back
at the next start. **T** shows and hides it (**View > Thumbnail strip**); the folder grid is **Shift+T**.
Thumbnails come from pictures already loaded, from a cache on disk or from a JPEG's own small preview, so
they appear fast.

**Save several pictures at once.** Ctrl+click and Shift+click select pictures in the strip; a right click
offers **Save N pictures as...** (also **File > Save selected pictures as...**): one folder, one format,
the JPEG quality, optionally the adjust bar's setting (each picture measured on its own) and the
watermark. Nothing is replaced: an existing name gets a number (`_001`).

**Thumbnail grid: larger, select, move.** In the folder grid (**Shift+T**) **+** and **-** or Ctrl+wheel make the
thumbnails larger or smaller, up to 512 points; the size is kept. Ctrl+click and Shift+click (Cmd+click on the Mac) select
pictures — the same selection as in the strip — and **Ctrl+A** selects them all. The right button moves or copies the selected pictures into a
folder, by default into a new folder in the folder you look at; **F7** and **F8** do the same with the selection. Nothing
is replaced: a picture whose name is taken in the target stays where it is.

**Magic finger.** A fourth selection tool beside rectangle, circle and polygon: a click selects the
connected area of similar colour around it, as far as the tolerance beside the button allows (1 to 99 per
cent; also **Edit > Selection tool > Magic finger**). The area becomes a polygon selection, so cutting,
copying and every edit work on it. **Crop** with a circle, polygon or magic-finger selection keeps only
that area; the rest becomes transparent.

**Horizon by hand, over a grid.** With **Horizon** ticked and the pointer on it, a small window opens with an upright
slider from −15 to +15 degrees and **Auto**. The picture turns in real time while you move it, drawn by
the graphics card, over a level grid sized after the picture on screen; the exact turn is computed when
you let go. The automatic horizon measures the straight edges and, where there is blue sky, the line under
it together, so furrows, roofs and roads below no longer pull the picture askew.

**No more flashing.** After an edit, Undo, paging, an adjust-bar change or a live effect the finished
picture stays on screen until the new one is complete on the graphics card, and the two change in one
step. Dialogs that change the picture no longer darken the window.

**Your system's font, your icon size.** Ocellux uses the system's own interface font: SF on macOS, Segoe UI
on Windows, the font KDE or GTK names on Linux (on GNOME its default font, on Cinnamon, MATE and Xfce a common one). The right button on a toolbar icon opens a slider for the icons' size,
from 50 to 150 per cent; it is kept for the next start.

**Windows: for all users or only for you.** On an administrator's account the setup version asks for whom
to install Ocellux (Windows asks for confirmation when it starts): only for you, into your own Programs
folder, or for all users of the computer, into Program Files. A standard account installs only for itself,
without administrator rights. An update keeps the choice it finds, and an older copy elsewhere is removed, so
there is only one (a standard account cannot remove an installation for all users).

**No console windows.** Programs Ocellux starts on Windows (Open with, Open in new window, e-mail, the
default-apps settings) open without a console window.

## Also in this release

- Rectangle, circle and polygon selections; move a selection with the middle button.
- Brightness and contrast from −50 to +50, saturation and skin tone; denoise, noise, blur and sharpen in
  the filter bar, built on PhotoCraft's filters.
- A watermark (text, font, size, place, rotation, colours, box and opacity), shown over the picture and
  written into saved copies.
- **Horizon** straightens each picture on request, as an undo step.
- Camera RAW pictures (Canon CR2, CR3 and C-RAW, Nikon NEF, Sony ARW, DNG including Apple ProRAW and
  Samsung Expert RAW) through the bundled camera reader.
- **Help > Credits** names what is by others and under which licence; every program carries the licence
  texts.

## Downloads

| Platform | Setup | Alternatives |
|---|---|---|
| Linux x86-64 | `Ocellux-0.24.6-Setup-amd64.run` (per user; the program itself, installs itself) | `Ocellux-0.24.6-amd64.deb` |
| Windows 11 x64 | `Ocellux-0.24.6-Setup-x64.exe` (setup version, asks for the installation folder) | `Ocellux-0.24.6-portable-windows-x64.exe` (portable version) |
| macOS 27, Apple silicon | `Ocellux-0.24.6-macOS-universal-Setup.zip` (also carries an untested Intel build) | |

Each file has a `.sha256` beside it, and `SHA256SUMS` lists all five.

Before this release the program was called Ocellus and was not published. Each setup replaces an Ocellus installed
the same way (the Windows setup version also removes an Ocellus MSI, the Debian package replaces the `ocellus` package, the Mac
setup puts Ocellux.app beside Ocellus.app and removes that), and Ocellux copies Ocellus's settings at its first start.
On macOS and Windows make Ocellux the default viewer again under **Options > Set file associations**.
