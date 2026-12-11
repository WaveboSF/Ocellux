# Ocellux 0.25

Ocellux is a fast image viewer and image optimizer for Linux, macOS and Windows 11. The downloads and their checksums
are below. See [installation and requirements](https://github.com/WaveboSF/Ocellux/blob/main/INSTALL.md).

## New in 0.25

- **Keep moving while edits finish.** Switching pictures never waits for an image calculation. Ocellux prioritizes
  the picture on screen. When it has spare processing time, it finishes work on the picture you left and applies
  the result to that picture.
- **Faster Reduce Noise.** Denoising and conversion to sRGB now use multiple CPU cores. In one 24-megapixel test,
  **Reduce Noise** at level 20 took about half a second, down from 3.3 seconds, with identical output.
- **Adjust several pictures together.** Press **Ctrl+A** over the thumbnail strip to select the whole folder.
  With the current picture selected, the sliders, selections and edits such as cropping, rotating and filters apply
  to all selected pictures, and their thumbnails show the changes at once; one **Undo** reverts the whole group. A
  selection is placed at the same relative position on pictures of other sizes. **Save pictures** can save copies or replace writable originals in their
  own formats after two confirmations.
- **Manage pictures from the thumbnails.** Move pictures to the trash from the thumbnail menu or with **Delete**.
  Trashing several pictures lists them and asks twice. The **Compare** and **Transfer** menu entries show picture
  names on separate lines.
- **Enlarge more formats with UpScape.** Press **F3** to send the picture to the AI upscaler. If UpScape cannot read
  the original, Ocellux can use a matching full-size camera JPEG or make a compatible copy beside the original.
  **F2** opens Settings, and **Shift+F2** renames the picture.
- **Camera RAW and colour.** Ocellux uses embedded colour profiles when displaying pictures, including Adobe RGB
  and Display P3. Camera RAW thumbnails can show their colour space. Supported Sony RAW pictures with small previews
  retain more of the camera's look when you zoom in. Supported phone DNGs that need RAW decoding use the camera's own
  colour data. Camera RAW formats are also included when you choose all formats in the default-viewer settings.
- **Format limits.** For patent and licence reasons, Canon CR3, Sony ARW in Compressed RAW 2, and DNG compressed with
  JPEG XL are shown only through the camera's embedded picture, when available. WebP and QOI are read-only.
- **File dialogs and Help.** A file dialog opens in a fallback folder if the last folder is unavailable. Ocellux
  remembers the last folder and opens only one dialog at a time. The **F1** Help index has shorter labels and a
  clearer layout.
- **Choose the default viewer on Windows.** In the setup, **Yes, and let me choose the picture types** now lists every
  format with a checkbox, and **Options > Set file associations** offers the same choice inside Ocellux: tick the
  formats, click **Apply**, then confirm on Windows' **Default apps** page. No administrator rights are needed.

- **Open and refresh folders.** **File > Open folder** (**Ctrl+Shift+O**) shows the pictures directly in a folder.
  New, removed and renamed pictures appear by themselves, and **Refresh** is in the picture and thumbnail menus.
- **Save faster.** The picture's right-click menu starts with **Save**, **Save as** and **Refresh**. **Save as**
  proposes the original name with the next free number and the original's format; the file type sets the extension.
- **Selections.** A selection has a fine dashed outline and eight handles to resize it. **Enter** crops to the
  selection; without one, Enter still switches to full screen.
- **Wider adjustments.** Brightness and Contrast go from -100% to +100%, Noise/Denoise and Blur/Sharpen from -50 to
  +50, with identical results for the values used before. A button beside the tools icon switches Brightness and
  Contrast between a linear and a logarithmic response, for example for greyscale SEM pictures at full 16-bit depth.
  A right click on a slider resets it.
- **Left-handed shortcuts.** **Options > Left-handed shortcuts** adds keys for the most frequent actions on the right
  side of the keyboard; the standard shortcuts stay valid.

## Downloads

| Platform | Setup | Alternatives |
|---|---|---|
| Linux x86-64 | `Ocellux-0.25-Setup-amd64.run` (per-user setup) | `Ocellux-0.25-amd64.deb` |
| Windows 11 x64 | `Ocellux-0.25-Setup-x64.exe` (setup version, asks for the installation folder) | `Ocellux-0.25-portable-windows-x64.exe` (portable version) |
| macOS 27, Apple silicon | `Ocellux-0.25-macOS-universal-Setup.zip` (also carries an untested Intel build) | |

Each file has a `.sha256` beside it, and `SHA256SUMS` lists all five. Update an installed 0.24.9 in place with the
same kind of setup.
