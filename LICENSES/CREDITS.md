# Credits

© 2026 S.F.
WaveboSF at GitHub
Ocellux's own code is licensed under the MIT License (see LICENSE).
The program also contains work by others under their own licences, listed here; THIRD_PARTY_NOTICES.md holds their full texts.
This product includes DNG technology under license by Adobe.
The Graphics Interchange Format(c) is the Copyright property of CompuServe Incorporated. GIF(sm) is a Service Mark property of CompuServe Incorporated.
GIF pictures are written with Anthony Dekker's NeuQuant colour quantization (color_quant; Copyright (c) 1994 Anthony Dekker).

Format limits. These formats are limited in this build for patent and licence reasons. Canon CR3, Sony ARW in the Compressed RAW 2 format and DNG files compressed with JPEG XL are shown through the picture the camera embeds in the file; Ocellux does not develop their sensor data (some Sony cameras embed only a small picture, about 1616 x 1080). WebP and QOI pictures open, but Ocellux does not save as WebP or QOI.

## D-Mode · Intel Open Image Denoise 3

Thank you to Intel for Open Image Denoise 3 (alpha) and the trained models.
Thank you to ZDisket for the unofficial Vulkan port.
D-Mode is an unofficial adaptation of KI Denoiser 0.1 for Ocellux.
Intel Open Image Denoise and network weights © Intel Corporation. Vulkan additions © 2026 ZDisket. Apache License 2.0.
[Intel Open Image Denoise](https://github.com/RenderKit/oidn/tree/oidn3)
[ZDisket Vulkan port](https://github.com/ZDisket/oidn3-vulkan)

## ArtCraft sources

The ArtCraft Team publishes PhotoCraft, LightCraft, FilmCraft and the shared craft-libs. Their sources are licensed MIT OR Apache-2.0; Ocellux uses them under MIT.
[ArtCraft](https://github.com/storytold)

### PhotoCraft: ported code
Copyright (c) 2026 ArtCraft Team and the PhotoCraft contributors. MIT OR Apache-2.0, used under MIT.
From revision 59153889bd59de0f6316851fa0b3b24505ca60be:
- crates/algo/src/quantize.rs and quantize/nearest.rs, ported into crates/core/src/quantize.rs: Decrease Color Depth (colour histogram, median cut with radix sort, k-means refinement, exact nearest-colour search, Floyd–Steinberg error diffusion).
- crates/algo/src/blur.rs and sharpen/exact.rs, ported into crates/core/src/gaussian.rs: Gaussian Blur and the Unsharp Mask of Sharpen (Gaussian kernels, three box passes above four pixels, premultiplied alpha), also behind the filter bar's Blur/Sharp.
- crates/algo/src/redeye.rs, ported into crates/core/src/redeye.rs: Red eye reduction (red-eye pixel test, nearest connected group, shrunk and softened mask, neutralizing and darkening).
From revision 42cbf8ed521659deadf5d090be1147ba671ba9a4:
- crates/algo/src/denoise.rs, ported into crates/core/src/effects.rs: Reduce Noise (guided filtering of the luminance and colour planes), the filter bar's Denoise.
- crates/algo/src/noise.rs and channel_noise.rs, ported into crates/core/src/effects.rs: Add Noise (coordinate hash, Gaussian noise), the filter bar's Noise.
- crates/engine-core/src/filters.rs, taken into crates/core/src/filters.rs: the settings of the one-click Blur, Sharpen and Sharpen More, which set the scale of the filter bar's Blur/Sharp.
[PhotoCraft](https://github.com/storytold/photocraft)

### Printing: PhotoCraft, craft-libs, LightCraft
Copyright (c) 2026 ArtCraft Team and the PhotoCraft contributors; Copyright (c) 2026 ArtCraft Team and the craft-libs contributors; Copyright (c) 2026 ArtCraft Team and the PdfCraft contributors; Copyright (c) 2026 ArtCraft Team and the LightCraft contributors. MIT OR Apache-2.0, used under MIT.
File > Print... and its Save as PDF (0.24.7) are adapted from them:
- PhotoCraft crates/engine-core/src/cmd/print_cmds.rs, revision 8aabe217, ported into crates/core/src/print/mod.rs and pdf.rs: the paper list, the page layout (fit, scale, centre, position) and the one-page PDF; its turned_settings, extended to paper, sides and colour, into crates/app/src/print_windows.rs; the print window's layout (crates/ui-egui/src/dialogs/file_ui/print.rs), rebuilt in crates/app/src/print_dialog.rs.
- craft-libs crates/print/src/lib.rs (craft-print, extracted from PdfCraft crates/print/src/spool.rs, revision 33c14e07), revision 8a50c7b, ported into crates/core/src/print/cups.rs: the CUPS printer list and print job on Linux and macOS.
- craft-winprint-gdi (storytold/winprint.rs crates/gdi, revision 64e7afd4, derived from a PhotoCraft printing proposal, #3013), compiled in unchanged on Windows from crates/winprint-gdi: the printers, the driver settings and the drawing of the picture with the printer driver.
- LightCraft crates/engine/src/print/layout.rs, revision 433c2bc: the 8 × 10 in paper.
[PhotoCraft](https://github.com/storytold/photocraft)
[craft-libs](https://github.com/storytold/craft-libs)
[PdfCraft](https://github.com/storytold/pdfcraft)
[winprint.rs](https://github.com/storytold/winprint.rs)
[LightCraft](https://github.com/storytold/lightcraft)

### craft-libs: libraries in the camera plugin
Copyright (c) 2026 ArtCraft Team and the craft-libs contributors. MIT OR Apache-2.0, used under MIT.
The camera plugin built into Ocellux (camera-preview.wasm) reads camera RAW pictures with craft-raw (CR2, CR3, NEF, ARW, DNG), craft-tiff and craft-metadata, all from craft-libs revision d777a8de4191215c61303102c626069be3439afc. craft-raw is vendored in camera-plugin/vendor/craft-raw with one change: its CRX (Canon CR3) and ARW6 (Sony Compressed RAW 2) decoders sit behind features of their own. The plugin in Ocellux leaves them out, and JPEG XL too: it shows the camera's own picture for those files (camera-plugin/README.md, vendor/craft-raw/VENDORED.md). Where their code comes from, as craft-libs records it:
- craft-raw: moved from LightCraft crates/raw, revision 5ff567a4a2e067bef1b6bce152c11e7f727ccbaf; its lossless ORF decoder from LightCraft #3964, revision 225282d856868c4cb9063c72dd331c5bbcdadd1e (Copyright (c) 2026 ArtCraft Team and the LightCraft contributors).
- craft-raw: the DNG and Hasselblad rules from PhotoCraft crates/raw (dng.rs, hasselblad.rs), revision c1b22bdaae2a1359ba3d164eca4d4b0c7378b547.
- craft-raw: the CinemaDNG frame tags and time code from FilmCraft crates/dng, revision 4bec22bd03bd1d995c9cf72e02a284f96d3d72cd (Copyright (c) 2026 ArtCraft Team and the FilmCraft contributors).
- craft-tiff from LightCraft's lightcraft-tiff, craft-metadata from LightCraft's lightcraft-meta.
The plugin module carries these notices itself (camera-plugin/dist/NOTICES.txt), and THIRD_PARTY_NOTICES.md repeats them; they include Google's brotli (MIT, ported into brotli-decompressor).
[craft-libs](https://github.com/storytold/craft-libs)
[LightCraft](https://github.com/storytold/lightcraft)
[FilmCraft](https://github.com/storytold/filmcraft)

### Named only
Ocellux can hand a picture to PhotoCraft or LightCraft when they are installed (Open with). No code is taken for that.

## The owner's own projects

### UpScape
The watermark - its text, look, size, turn, see-through box and place, and its editor over the picture - is ported from UpScape by S.F. (rust/crates/core/src/stamp.rs and the watermark editor of its D-110). MIT License, like Ocellux.

## Libraries

### Rust
The language and standard library. MIT OR Apache-2.0.
[Rust](https://www.rust-lang.org/)

### egui and eframe
Emil Ernerfeldt and the egui contributors built the toolkit behind the window, menus and controls (MIT OR Apache-2.0). Window handling uses winit and glutin (Apache-2.0), OpenGL glow (MIT OR Apache-2.0 OR Zlib).
Its default fonts are used from a copy whose egui-icons font holds no glyph: the five brand logos of unclear origin are left out (vendor/epaint_default_fonts/VENDORED.md). Its accessibility layer AccessKit (MIT OR Apache-2.0) is derived from Chromium's accessibility abstraction: Copyright The Chromium Authors, BSD-3-Clause (the text is in THIRD_PARTY_NOTICES.md).
[egui](https://github.com/emilk/egui)
[winit](https://github.com/rust-windowing/winit)
[glutin](https://github.com/rust-windowing/glutin)
[glow](https://github.com/grovesNL/glow)

### image
The image-rs contributors provide the decoders and encoders used to open and save pictures (MIT OR Apache-2.0, tiff MIT). WebP is read with image-webp, used from a copy whose encoder is left out (vendor/image-webp/VENDORED.md). Its colour management uses moxcms and pxfm (BSD-3-Clause OR Apache-2.0).
[image-rs](https://github.com/image-rs/image)

### rfd
Poly (Bartłomiej Maryńczak) and contributors provide file dialogs (MIT).
[rfd](https://github.com/PolyMeilex/rfd)

### trash
Artur Kovacs and contributors provide support for moving files to the trash (MIT).
[trash](https://github.com/ArturKovacs/trash)

### wasmi
The wasmi contributors provide the interpreter that runs camera plugins (MIT OR Apache-2.0).
[wasmi](https://github.com/wasmi-labs/wasmi)

### Licences other than MIT
About 210 crates go into the program; most of them may be used under MIT. These may not, and Ocellux uses them under the licence named:
- Apache-2.0: winit, glutin, glutin_egl_sys, glutin_glx_sys, glutin_wgl_sys, gethostname, unicode-general-category.
- Apache-2.0 and MIT together: dpi.
- Apache-2.0 (offered with GPL-2.0): self_cell.
- BSD-3-Clause (offered with Apache-2.0): moxcms, pxfm.
- ISC: libloading.
- Unicode-3.0 together with MIT OR Apache-2.0: unicode-properties.
- Zlib: foldhash.
- Boost Software License 1.0, Windows only: clipboard-win, error-code.
- Mozilla Public License 2.0: option-ext 0.2.0, used by dirs, unmodified. Its source: https://crates.io/crates/option-ext/0.2.0
- In the camera plugin, BSD-3-Clause (Dropbox): alloc-no-stdlib, alloc-stdlib; brotli-decompressor BSD-3-Clause OR MIT.
- Windows: the MinGW-w64 runtime (Zope Public License 2.1 and public domain) and libgcc (GPL-3.0 with the GCC Runtime Library Exception), linked by the compiler.
THIRD_PARTY_NOTICES.md lists every crate with its licence and copyright.

## Icons and typefaces

### Icons
The toolbar uses the Tango Desktop Project icon library 0.8.90, released into the public domain. The program icon was drawn for Ocellux.
[Tango Desktop Project](https://tango.freedesktop.org/)

### Fonts bundled with egui
- Ubuntu Light by Canonical Ltd. and Dalton Maag · Ubuntu Font Licence 1.0.
- Hack by Source Foundry Authors · MIT License, with the Bitstream Vera Fonts licence for the Bitstream Vera glyphs it is based on; the DejaVu changes are in the public domain.
- Symbols from emoji-icon-font by John Slegers · MIT License.
The font licence texts are in THIRD_PARTY_NOTICES.md.

### Watermark fonts
- Aileron by Sora Sagano (dotcolon.net) · CC0 1.0, dedicated to the public domain. Bundled as the watermark's default font, as UpScape bundles it.
- The watermark also offers Ubuntu Light and Hack from egui, and the fonts installed on the computer. Those are read where they are installed and are not part of Ocellux.

## Development

Development and documentation were assisted by Claude (Anthropic).
[Claude](https://www.anthropic.com/claude)

Acknowledgement is not a claim of endorsement.
