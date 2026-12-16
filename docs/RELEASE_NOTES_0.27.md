# Ocellux 0.27

Capture the whole screen or select a region and open it directly in Ocellux.
You can edit the result before saving it. Screenshots work without FFmpeg.

## Taking a screenshot

Click the screen-and-pointer button between the wrench and the tone curve, or choose **File > Screenshot**.
Ocellux hides its window while it captures the screen.

- **Entire screen** opens the screenshot directly as a new picture. On macOS this captures the main display.
- **Select region…** shows a frozen view of the desktop. You can adjust the outline before you keep the region.

## Selecting a region

The tools are centred at the top of the frozen screen. The size of your selection appears below them.

- **Rectangle** and **Circle** let you drag out the shape you want.
- **Polygon** lets you click corners or drag to trace an outline. If the polygon is still open, press
  **Enter** to close it. You can still adjust the selection.
- **Magic finger** selects a connected area of similar colour. Set the tolerance from 1 to 99%.
  A higher value includes a wider range of colours.

Drag inside the selection to move it, use the arrow keys for small adjustments, or drag a handle
to resize it. Press **Enter** to open the selected area as a new picture. Press **Esc** to cancel
and return to the previous picture.

The new picture stays unsaved until you choose to save it. **Save as** suggests a PNG name with
the date and time. PNG keeps the area outside a shaped selection transparent.

## Screen access

If macOS still needs permission after its own screen recording request, Ocellux offers
**Open System Settings**. See [screenshot requirements](https://github.com/WaveboSF/Ocellux/blob/v0.27/INSTALL.md#screenshots-in-027)
for the permission settings and supported Linux capture tools.

## Downloads

Choose the Linux per-user installer or Debian package, the Windows 11 x64 setup or portable viewer,
or the universal macOS setup. Each package has a matching `.sha256` file. `SHA256SUMS` covers all five.

See the [installation guide](https://github.com/WaveboSF/Ocellux/blob/v0.27/INSTALL.md) for system
requirements and checksum commands. Video playback and export still require a
[separate FFmpeg installation](https://github.com/WaveboSF/Ocellux/blob/v0.27/INSTALL.md#ffmpeg-for-video).
