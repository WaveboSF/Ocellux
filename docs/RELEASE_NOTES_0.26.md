# Ocellux 0.26

Ocellux now plays videos alongside photos on Linux, macOS and Windows 11. You can keep a single
clip, correct its orientation and save it under a new name. The original stays untouched.

## Working with videos

- **Browse and play.** Find videos in the folder grid and thumbnail strip. Press **Space** to play or pause.
  Use **Options > Show videos in folders** to turn video browsing on or off.
- **Trim and rotate.** Set a start and end, or keep the entire video. Press **L** or **R** to rotate
  in 90° steps. FFmpeg re-encodes the selected interval for an accurate cut and includes audio when present.
  A quarter turn swaps width and height without scaling.
- **Choose the output.** Export to MP4, MKV or MOV. Choose a folder and name, or keep the numbered
  suggestion. For example, `Holiday.mov` becomes `Holiday_001.mov`.
- **Continue in Batch Cutter.** With a video selected, **F3** opens the original in
  [Batch Cutter](https://github.com/WaveboSF/Batch-Cutter) with any marks and rotation.
  **Shift+F3** lets you choose what to send. Use Batch Cutter 0.99 or later to receive edits.
  For photos, **F3** still opens UpScape.

## Installation

**FFmpeg is a separate download.** Ocellux works offline for photos without it. Playback and export
require FFmpeg, and playback sound also needs `ffplay`. Without FFmpeg, videos show a grey film frame.

On Windows 11, if FFmpeg is missing and WinGet is available, video setup preselects the download and
the user PATH update. Clear the checkbox to skip both. See the
[installation guide and saved PATH check](https://github.com/WaveboSF/Ocellux/blob/v0.26/INSTALL.md#ffmpeg-for-video-in-ocellux-026).

Choose the Linux per-user installer or Debian package, the Windows x64 setup or portable viewer,
or the universal macOS setup. Each download has a matching `.sha256` file. `SHA256SUMS` covers all five.
