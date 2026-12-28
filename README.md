# Ocellux 0.31AI

**Ocellux is a free image viewer and photo editor for Linux, macOS and Windows 11.**
Browse a folder, compare photos side by side, straighten a horizon and save an edited copy.
You can also play videos and export a clip without changing the original.

**New in 0.31AI** · Reduce noise and sharpen photos locally on your GPU. Turn on
[**D-Mode**](#d-mode) next to **Horizon** to try it. The classic filters remain the default. [See D-Mode in Ocellux 0.31AI](docs/images/ocellux-0.31AI-linux.png).

**[Download Ocellux 0.31AI](https://github.com/WaveboSF/Ocellux/releases/tag/v0.31AI)** · [Release notes](docs/RELEASE_NOTES_0.31AI.md) · [Changelog](CHANGELOG.md) · [Installation](INSTALL.md) · [File manager and NAS previews](INSTALL.md#file-manager-thumbnails)

| Platform | Download | Checksum |
|---|---|---|
| Linux x86-64, per user | [Setup (.run)](https://github.com/WaveboSF/Ocellux/releases/download/v0.31AI/Ocellux-0.31AI-Setup-amd64.run) | [SHA-256](https://github.com/WaveboSF/Ocellux/releases/download/v0.31AI/Ocellux-0.31AI-Setup-amd64.run.sha256) |
| Linux x86-64, Debian/Ubuntu | [Package (.deb)](https://github.com/WaveboSF/Ocellux/releases/download/v0.31AI/Ocellux-0.31AI-amd64.deb) | [SHA-256](https://github.com/WaveboSF/Ocellux/releases/download/v0.31AI/Ocellux-0.31AI-amd64.deb.sha256) |
| Windows 11, x64 | [Setup version](https://github.com/WaveboSF/Ocellux/releases/download/v0.31AI/Ocellux-0.31AI-Setup-x64.exe) | [SHA-256](https://github.com/WaveboSF/Ocellux/releases/download/v0.31AI/Ocellux-0.31AI-Setup-x64.exe.sha256) |
| Windows 11, x64 | [Portable ZIP](https://github.com/WaveboSF/Ocellux/releases/download/v0.31AI/Ocellux-0.31AI-windows-x64.zip) | [SHA-256](https://github.com/WaveboSF/Ocellux/releases/download/v0.31AI/Ocellux-0.31AI-windows-x64.zip.sha256) |
| macOS 27, Apple silicon | [Apple silicon setup (.zip)](https://github.com/WaveboSF/Ocellux/releases/download/v0.31AI/Ocellux-0.31AI-macOS-arm64-Setup.zip) | [SHA-256](https://github.com/WaveboSF/Ocellux/releases/download/v0.31AI/Ocellux-0.31AI-macOS-arm64-Setup.zip.sha256) |

[SHA-256 checksums for all downloads](https://github.com/WaveboSF/Ocellux/releases/download/v0.31AI/SHA256SUMS)

All five packages work offline for viewing and editing photos. Read [installation and requirements](INSTALL.md)
before downloading. The interface is in English and German and follows the system language.

> **Videos require a separate FFmpeg installation.** Ocellux does not include FFmpeg. Photos work without it.
> For playback sound you also need `ffplay`. [Install FFmpeg and check your Windows 11 user PATH](INSTALL.md#ffmpeg-for-video).

## D-Mode

Tick **D-Mode** next to **Horizon**. **Denoise** starts at 100%. Move it toward the centre
to retain some grain. Adjust **Sharp** separately. Untick D-Mode during the same edit to
restore both previous slider values. Use **Undo** after applying an edit.

The downloads include Open Image Denoise and its models. Processing runs offline.
We tested D-Mode on NVIDIA RTX graphics with Vulkan on Linux and Windows, and on Apple silicon
with MoltenVK on macOS. Classic filters work independently of D-Mode.
[See the controls and 16-bit export details](INSTALL.md#d-mode).

## Repair brush

![Ocellux 0.30 showing Coco, a green parrot, while the repair brush paints over an orange date stamp in the dark background](docs/images/ocellux-0.30-linux.png)

*Ocellux 0.30 on Linux. The repair brush covers a date stamp with the colour picked up beside it.*

The brush button is to the right of the Magic finger. Use it to cover small marks such as dust spots, symbols or
date stamps with the surrounding colour.

1. Click the brush and set its size in the number field beside it, from 1 to 99 picture pixels.
2. Hold **Alt** (**Option** on a Mac) and click the background next to the mark. This picks up the colour of that pixel.
3. Click or drag over the mark. If the background changes from light to dark, pick up the colour again in between.

**Ctrl+Z** takes back one stroke at a time. Ocellux keeps five steps at first; raise **Undo levels** in the settings
for longer retouching. A selection limits the brush to its area. If you have marked several pictures in the thumbnails,
each stroke applies to all of them at the same relative position.

Ocellux remembers the brush size but always starts with your last selection tool, so you never paint by accident.

## Browsing photos

- Choose **Options > File manager thumbnails…** to show previews of the current folder.
  For network photos, check the [preview settings on each computer](INSTALL.md#file-manager-thumbnails).
- Press **Enter** without a selection or double-click the photo to enter full screen.
  Press **T** or right-click the picture and choose **Thumbnail strip**. Click a thumbnail
  to open that photo. The window and full screen remember the strip separately.
- **Shift+T** opens the grid. **Esc** returns from full screen. In a window, **Shift+W**
  fits each photo into the available space so the window stays the same size.

## Screenshots

Click the screen-and-pointer button beside the wrench or choose **File > Screenshot**.

- **Entire screen** opens a new, unsaved picture. On macOS, this captures the main display.
- **Select region…** freezes the screen. Choose Rectangle, Circle, Polygon or Magic finger at the
  top centre. Drag inside the selection to move it, use the arrow keys for fine adjustments or
  drag an edge to resize it.
- **Magic finger** selects connected pixels of a similar colour. Click the number beside the tool
  and enter a tolerance from 1 to 99%. Press **Enter** to confirm the number, then click the colour.
  On Mac displays with a camera housing, these controls sit below it.

Press **Enter** to accept a selection or **Esc** to return to your previous picture. For an open
polygon, the first **Enter** closes the outline. Choose **Save as** to keep the result. PNG preserves
the transparent areas outside a circle or polygon.

See the [selection tools and controls](docs/RELEASE_NOTES_0.27.md#selecting-a-region)
and [screenshot requirements](INSTALL.md#screenshots).

## Features

- **View.** One picture fills the window; page through the folder with Shift+wheel, the keys or the
  **thumbnail strip** under the picture (**T**), or open the folder grid (**Shift+T**) with thumbnails up to 512 points. Zoom around the
  pointer, full screen, slideshow and automatic viewing. Pictures up to 4 GiB decoded open from tiled
  levels, so a large panorama shows within a second.
- **Videos.** Browse videos alongside your photos. Press **Space** to play or pause.
  Use **Options > Show videos in folders** to control which media you see.
- **Export a clip.** Set the start and end, turn the picture in 90° steps with **L** or **R**, and choose MP4,
  MKV or MOV. Keep the suggested name or enter your own. The original stays untouched.
- **F3 shortcuts.** Open a picture in UpScape or a video in [Batch Cutter](https://github.com/WaveboSF/Batch-Cutter).
  **Shift+F3** lets you choose which marks and rotation to send to Batch Cutter 0.99 or later.
- **Formats.** JPEG, PNG, GIF, BMP, TIFF, WebP, ICO, PNM, TGA, QOI, HDR and DDS. Camera RAW from Canon
  (CR2, CR3 and C-RAW), Nikon (NEF), Sony (ARW) and DNG, Apple ProRAW and Samsung Expert RAW included:
  the camera's preview at once, the full picture developed in the background when you zoom in (except the
  formats under Format limits, which stay at the camera's picture).
- **Format limits.** These formats are limited in this build for patent and licence reasons. Canon CR3, Sony ARW in
  the Compressed RAW 2 format and DNG files compressed with JPEG XL are shown through the picture the camera embeds
  in the file; Ocellux does not develop their sensor data (some Sony cameras embed only a small picture, about
  1616 x 1080). WebP and QOI pictures open, but Ocellux does not save as WebP or QOI.
- **Compare.** **Image > Compare images...**, or two pictures chosen in the thumbnails, shows a second picture
  beside the first, with the same zoom and centre; both sides can be worked on.
- **Straighten.** **Horizon** levels a picture by its straight lines and the sky line; **Image > Rotate...**
  turns it by any angle, with the right mouse button over a grid or by typing the angle.
- **Enlarge with AI.** **Image > Enlarge with UpScape (AI)...** hands the picture to
  [UpScape](https://github.com/WaveboSF/UpScape), the maintainer's separate program that enlarges pictures with AI;
  UpScape saves its result beside the original.
- **Adjust.** Brightness, contrast, saturation and skin tone in the adjust bar, denoise, noise, blur and
  sharpen in the filter bar, colour corrections, auto adjust, and effects from emboss and oil paint to
  tilt-shift and stained glass; every change can be undone.
- **Select.** Rectangle, circle, polygon, and the **magic finger** that selects the connected area of
  similar colour with one click (tolerance 1–99). Cut, copy or crop to exactly the selected area.
- **Repair.** Paint over small marks with a colour picked from the picture (**Alt**+click).
- **Print.** **File > Print...** shows the page with the picture on it: printer, copies, grayscale, paper (A4 to A6,
  photo sizes, US sizes or your own), orientation, fit to the page or a scale at a resolution, centred or placed;
  **Only the selection** prints just the selection. **Save as PDF…** writes the same page as a PDF.
- **Save and sort.** A copy in the format and quality you choose, never over a file unless you confirm it,
  optionally with a **watermark**. Select several pictures in the strip or the grid and save them all at once, or move
  or copy them into a new folder.
- **Desktop.** Set a picture as wallpaper (KDE Plasma, GNOME, Windows, macOS), make Ocellux the default
  viewer (every setup asks), open a picture in another program, move files to the trash, search a folder.

## Works with UpScape

[**UpScape**](https://github.com/WaveboSF/UpScape), the maintainer's AI image upscaler for Windows, Linux and macOS,
enlarges a picture straight from Ocellux: **Image > Enlarge with UpScape (AI)...**, the picture's and the thumbnails'
right-button menus and the Resize dialog open it in UpScape's window, and UpScape saves the result beside the original.
Ocellux finds an installed UpScape by itself (UpScape 1.09 or later; on Linux and Windows 1.08 works too).

## Platform support

| Platform | Package | Notes |
|---|---|---|
| Linux x86-64 | Per-user setup, Debian package | glibc 2.43 or newer; OpenGL through EGL; X11 and Wayland |
| Windows 11 x64 | Setup version (for all users or only you, and the installation folder), portable version | A standard account installs only for itself, without administrator rights; the downloads are not signed |
| macOS 27 or newer, Apple silicon | Apple silicon setup | Signed ad hoc. The setup warns below macOS 27. |

## Contributors

Ocellux is written in Rust. Its name comes from *ocellus*, Latin for “little eye”.

Ocellux is built and maintained by [S.F. / WaveboSF](https://github.com/WaveboSF),
with plenty of help from [**Anthropic Claude**](https://github.com/claude) and [**OpenAI Codex**](https://github.com/codex).
These advanced coding tools are part of the daily toolbox—from turning ideas
into code to tracking down stubborn bugs, testing and writing the docs. The
maintainer sets the direction, decides what ships—and occasionally says,
“No, that’s not what I meant,” because a little eye sees a lot, just not
always what was meant. 😉

## Licences and acknowledgements

Ocellux's own code is under the [MIT License](LICENSE). Parts by others keep their own licences. The
[credits](LICENSES/CREDITS.md) name them, the ArtCraft sources first: code ported from
[PhotoCraft](https://github.com/storytold/photocraft) and the
[craft-libs](https://github.com/storytold/craft-libs) behind the camera reader, with their revisions.
The watermark comes from the maintainer's own UpScape. The
[third-party notices](LICENSES/) hold the full licence texts for each platform; every program carries
them too, under **Help > Credits > Licence texts**. Warm thanks to the ArtCraft team and to everyone
behind egui, image-rs and the other libraries Ocellux is built on.

D-Mode adapts KI Denoiser 0.1. Thanks to Intel for [Open Image Denoise 3](https://github.com/RenderKit/oidn/tree/oidn3)
and its trained models, and to ZDisket for the [Vulkan port](https://github.com/ZDisket/oidn3-vulkan).

The Graphics Interchange Format(c) is the Copyright property of CompuServe Incorporated. GIF(sm) is a Service Mark property of CompuServe Incorporated.

This repository distributes binary packages, user documentation and notices. Application source code
is maintained privately. GitHub's automatically generated source archives contain this public
documentation repository, not the Ocellux application source.
