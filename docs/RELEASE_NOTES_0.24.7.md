# Ocellux 0.24.7

Ocellux is a fast image viewer and image optimizer for Linux, macOS and Windows 11. The downloads and their checksums
are below; see [installation and requirements](https://github.com/WaveboSF/Ocellux/blob/main/INSTALL.md).

## New in 0.24.7

**Print and Save as PDF.** **File > Print...** (Ctrl+P) opens the Print window: on the left the page with the picture
on it, where you drag the picture to place it; on the right the printer, copies, grayscale, the paper (A4, A3, A5, A6,
10 × 15 cm, 13 × 18 cm, 20 × 25 cm, Letter, Legal, Tabloid, or your own size in millimetres), the orientation, the size
(fit to the page, or a scale at a resolution — by default the picture's own) and the position (centred, or from the
paper's top-left corner). With a selection, **Only the selection** prints just the selection. Under the settings the
print size in centimetres and the resolution it prints at; a warning if part of the picture lies off the paper.
**Save as PDF…** writes the same page as a PDF file. The settings are kept for the next print.

Linux and macOS print through CUPS, with the chosen paper; Windows draws the picture with the printer's own driver.
Every page prints on one side. The print window and its code are adapted from the ArtCraft projects PhotoCraft,
craft-libs and LightCraft (see [the credits](https://github.com/WaveboSF/Ocellux/blob/main/LICENSES/CREDITS.md)).

**No author in the setups.** The setup windows no longer name an author; the About box says "© 2026 S.F.".

Everything else is as in [0.24.6](https://github.com/WaveboSF/Ocellux/releases/tag/v0.24.6): on Linux the program
installs itself, the thumbnail strip, saving several pictures at once, the magic finger, the horizon by hand, the
system's own font, and on Windows the choice of installing for all users or only for you.

## Downloads

| Platform | Setup | Alternatives |
|---|---|---|
| Linux x86-64 | `Ocellux-0.24.7-Setup-amd64.run` (per user; the program itself, installs itself) | `Ocellux-0.24.7-amd64.deb` |
| Windows 11 x64 | `Ocellux-0.24.7-Setup-x64.exe` (setup version, asks for the installation folder) | `Ocellux-0.24.7-portable-windows-x64.exe` (portable version) |
| macOS 27, Apple silicon | `Ocellux-0.24.7-macOS-universal-Setup.zip` (also carries an untested Intel build) | |

Each file has a `.sha256` beside it, and `SHA256SUMS` lists all five. An installed 0.24.6 is updated in place by the
same kind of setup.
