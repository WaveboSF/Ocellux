# Ocellux 0.24.9

Ocellux is a fast image viewer and image optimizer for Linux, macOS and Windows 11. The downloads and their checksums
are below; see [installation and requirements](https://github.com/WaveboSF/Ocellux/blob/main/INSTALL.md).

## New in 0.24.9

- **Enlarge with UpScape (AI).** **Image > Enlarge with UpScape (AI)...**, the right-button menus of the picture and of
  the thumbnails, and a button in **Image > Resize/Resample...** hand the picture's file to
  [UpScape](https://github.com/WaveboSF/UpScape), a separate program that enlarges pictures with AI. UpScape opens it
  in its window and saves its result beside the original. Ocellux finds an installed UpScape by itself (on Linux and
  Windows 1.08 or later, on macOS 1.09 or later), or asks where it is.
- **Ocellux as the default picture viewer.** Every setup asks whether Ocellux should open your pictures: all the
  formats it reads, the ones you choose, or none. **Options > Set file associations...** changes it later, and
  removing Ocellux gives the formats back.
- **Rotate by any angle.** **Image > Rotate...** (Ctrl+U) turns the picture with the right mouse button over a grid,
  or to an angle you type (for example 10.5).
- **The sliders belong to their picture.** Every picture keeps its own adjustments while you page through the folder,
  and nothing is lost without a question when you close.
- **Compare** is in the Image menu and opens from two pictures chosen in the thumbnails; both sides can be worked on.
- **Transfer the settings** of one picture (crop, brightness, sharpness and more) to others from the thumbnails'
  right-button menu, and save them in one go.
- **Function keys.** F5 to F8 switch Auto adjust, Black, Color tone and Horizon, F9 and F10 save, F11 switches the
  theme and F12 resets; F1 opens **Ocellux Help**, which now has an index and a search.
- **Larger text and controls** for large screens, up to 300 %, beside the icon size (right-click the toolbar icons);
  a soft glow on the slider beads; more room around the menu bar row. The fold button is gone, and Save is two
  buttons wide.
- The picture's right-button menu now shows whole; it was cut off at a fixed height before.

## Downloads

| Platform | Setup | Alternatives |
|---|---|---|
| Linux x86-64 | `Ocellux-0.24.9-Setup-amd64.run` (per user; the program itself, installs itself) | `Ocellux-0.24.9-amd64.deb` |
| Windows 11 x64 | `Ocellux-0.24.9-Setup-x64.exe` (setup version, asks for the installation folder) | `Ocellux-0.24.9-portable-windows-x64.exe` (portable version) |
| macOS 27, Apple silicon | `Ocellux-0.24.9-macOS-universal-Setup.zip` (also carries an untested Intel build) | |

Each file has a `.sha256` beside it, and `SHA256SUMS` lists all five. An installed 0.24.8 is updated in place by the
same kind of setup.
