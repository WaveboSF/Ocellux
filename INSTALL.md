# Installing Ocellux 0.31AI

Download one package for your system from the
[0.31AI release](https://github.com/WaveboSF/Ocellux/releases/tag/v0.31AI), together with its `.sha256`
file, or check all of them against `SHA256SUMS`. Every package supports offline photo viewing and editing.
[Video features require FFmpeg](#ffmpeg-for-video). Updating keeps your pictures and settings.
When uninstalling, you can choose whether to remove your settings.

See [screenshot requirements](#screenshots) for Linux capture tools and macOS permissions.

## Requirements

| Requirement | Linux | Windows | macOS |
|---|---|---|---|
| System | x86-64 with glibc 2.43 or newer | Windows 11, x64 | macOS 27 or newer, Apple silicon |
| Graphics | OpenGL through EGL (Mesa or the vendor driver) | OpenGL | OpenGL |
| Setup | none (the `.run` is the program itself; Browse… uses the desktop's file chooser or Zenity, else type the folder) | none | none |
| Administrator rights | no (the Debian package: yes) | no (for all users: yes) | no for `~/Applications` |
| Printing | CUPS (`lp`, `lpstat`) | the printer's Windows driver | CUPS (built in) |

## D-Mode

The installers include the GPU libraries and models. You can try D-Mode offline.
On Linux and Windows, use a Vulkan graphics driver. We tested NVIDIA RTX graphics.
The Mac download is for Apple silicon only and includes MoltenVK.
If GPU processing is unavailable, leave D-Mode off to use the classic filters.

![Ocellux on Linux showing D-Mode next to Horizon and Denoise at 100% on a generated test image](docs/images/ocellux-0.31AI-linux.png)

For 16-bit output, open a native 16-bit PNG or TIFF, edit the whole picture with D-Mode
and save as PNG or TIFF. Leave tone controls neutral and the watermark off. JPEG, added noise,
selections, additional marked pictures and batch processing use the 8-bit path.

## Linux

**Per-user setup (`Ocellux-0.31AI-Setup-amd64.run`).**

1. Check the download:

   ```sh
   sha256sum -c Ocellux-0.31AI-Setup-amd64.run.sha256
   ```

2. Double-click the file. If downloading removed its executable permission, enable **Allow executing as
   a program** in the file's properties first, or run `chmod +x Ocellux-0.31AI-Setup-amd64.run`.
   The file is Ocellux itself: started under this name it opens its setup window.
3. The setup shows the installation folder, initially `~/.local/opt/Ocellux`; type or browse to another
   one if you like, choose whether to put an icon on the desktop, then choose **Install**. It installs for
   your account only: the program, a menu entry, the icons, `~/.local/bin/ocellux` and the desktop icon.
4. Later, choose **Options > Install or remove Ocellux** in Ocellux, or **Install or remove Ocellux** in the
   right-button list of its menu entry, to update, repair, move or uninstall it. Only the files it wrote go;
   pictures, settings and other files in the folder stay. Without a window: `ocellux --remove`,
   `ocellux --status`, `ocellux --install-to FOLDER`.

**Debian package (`Ocellux-0.31AI-amd64.deb`).** Install it with Discover or with

```sh
sudo apt install ./Ocellux-0.31AI-amd64.deb
```

It installs the program at `/usr/lib/ocellux` with a menu entry. On first launch, choose picture and video
formats together. You can also add a desktop icon. Remove it with Discover or `sudo apt remove ocellux`.

Settings: `~/.config/ocellux/settings.toml`. **Options > Set file associations** makes Ocellux the default
viewer for the picture types you tick.

## Windows 11

1. Check the download in PowerShell and compare the result with the `.sha256` file:

   ```powershell
   certutil -hashfile Ocellux-0.31AI-Setup-x64.exe SHA256
   ```

2. Run the setup version, **`Ocellux-0.31AI-Setup-x64.exe`**. The downloads are not signed, so Windows may show a SmartScreen
   warning; check the download, then choose **More info > Run anyway**.
3. On an administrator's account Windows asks for confirmation (UAC) when the setup starts, and the setup
   asks whether to install Ocellux for all users of the computer (`Program Files\Ocellux`) or only for you
   (the default, `%LOCALAPPDATA%\Programs\Ocellux`). A standard account is not asked: it installs only for
   itself, without administrator rights; if Ocellux is installed for all users, it can only update a copy of its
   own, and without one the setup says an administrator is needed. **Browse** chooses another folder. The setup offers a desktop icon
   and can start Ocellux at the end. An update keeps the choice it finds. Remove it through **Settings > Apps**.

4. On **File associations**, click a format to select or clear it. **Pictures** and **Video** each have
   their own **All** and **None** buttons. **Show videos in Ocellux folders** works independently.
   To change a default, go to **Settings > Apps > Default apps > Ocellux** in Windows.
   Setup leaves that page closed.

For the portable version, extract **`Ocellux-0.31AI-windows-x64.zip`** into its own folder.
Open `ocellux.exe` from that folder. Keep the three OpenImageDenoise DLLs beside it.
Copy the whole folder when moving the portable version.
Both versions store preferences in `%APPDATA%\ocellux\settings.toml`.

## macOS

1. Check the download:

   ```sh
   shasum -a 256 -c Ocellux-0.31AI-macOS-arm64-Setup.zip.sha256
   ```

2. Extract the ZIP and open **Ocellux Setup.app**. The app and its setup are signed ad hoc, not by an
   identified developer: if macOS blocks it, follow Apple's
   [instructions for opening an app from an unidentified developer](https://support.apple.com/guide/mac-help/mh40616/mac).
3. The setup shows the copies installed in **Applications** and **~/Applications**. Choose one to update
   or uninstall it, or choose a destination and click **Install**. Close Ocellux before changing an
   installation. Choose **Pictures** and **Video** on the same page. macOS may ask you to confirm a change.

On a Mac older than macOS 27 the setup says so before installing; Ocellux may not start or work there.
Settings: `~/Library/Application Support/ocellux/settings.toml`. **Options > Set file associations** makes
Ocellux the default app for the types you tick (macOS 12 or later), as does **Get Info > Open with >
Change All** in Finder.

## File manager thumbnails

Open a picture or folder in Ocellux and choose **Options > File manager thumbnails…**.
Confirm **Show thumbnails**. This leaves your photos and default viewer unchanged.

- **Windows 11** · In Explorer select **View > Large icons**. If Explorer only shows icons,
  Ocellux can enable thumbnails for your Windows account with your confirmation. System policies
  can still limit previews.
- **macOS** · Allow Ocellux to control Finder if prompted. In Finder you can also press
  **Command+1**, then **Command+J**, and enable **Show icon preview**.
- **Linux** · Ocellux prepares previews for the current folder in the local thumbnail cache.
  In Dolphin use **Ctrl+1** for icons and **F12** to enable previews. In GNOME Files check
  **Preferences > Performance > Show Thumbnails**.

### Local pictures have previews but photos on the NAS only show icons

In Dolphin, open **Configure Dolphin > Interface > Previews**. Older versions use
**General > Previews**. Select the image types you want to preview. Under **Remote storage**,
choose a file size limit such as **100 MiB** and reopen the folder. The limit applies to all
remote locations. Larger files may still show icons. Set this on **each computer**.
The NAS needs no changes. In Double Commander SF use **Ctrl+Shift+F1** for thumbnails
on a mounted share and **Ctrl+F2** to return to the columns.

## Screenshots

Choose **File > Screenshot** to capture the screen or [select a region](docs/RELEASE_NOTES_0.27.md#selecting-a-region).
Screenshots work without FFmpeg.

- **Linux.** Ocellux uses Spectacle or GNOME Screenshot. On X11 it can also use Scrot.
  If none is available, install a suitable tool through your distribution's package manager.
- **Windows 11.** Ocellux uses Windows' built-in screen capture functions.
- **macOS.** The first time you request a screenshot, macOS may ask for screen recording permission.
  If access is still missing, Ocellux offers **Open System Settings**. Under **Privacy & Security >
  Screen & System Audio Recording**, enable **Ocellux**. If your copy is missing from the list, use
  **+** and select the installed `Ocellux.app` in `~/Applications` or `/Applications`. Restart Ocellux
  if macOS asks you to, then try **File > Screenshot** again.

## FFmpeg for video

**Ocellux does not include FFmpeg.** You can view and edit photos without it.
Video previews, playback and export require a separate FFmpeg installation. Playback sound also needs
`ffplay`. You can toggle **Options > Show videos in folders** independently of your default apps.

### Windows 11 setup

If FFmpeg is missing and WinGet is available, the **File associations** page preselects the option
to install FFmpeg and update your **user PATH**. Leave it checked to have WinGet download
`Gyan.FFmpeg` for your account and accept its source and package agreements. Ocellux checks
that FFmpeg starts through the saved user PATH. Clear the checkbox to skip both changes.

### Windows 11 ZIP and user PATH

Follow these steps for portable Ocellux or if WinGet is unavailable. If FFmpeg is already installed,
start with step 4. If the check fails, use steps 2 and 3 to locate the correct folder and add it to Path.

1. On the [FFmpeg download page](https://ffmpeg.org/download.html), go to **Windows EXE Files** and
   follow **Windows builds from gyan.dev**. Under [release builds](https://www.gyan.dev/ffmpeg/builds/),
   choose `ffmpeg-release-essentials.zip`. The large **Download Source Code** button is for developers.
2. In File Explorer, right-click the ZIP and choose **Extract All**. Keep the extracted folder in a
   permanent location. Open its `bin` folder and check for `ffmpeg.exe` and `ffplay.exe`. These are
   command-line tools. There is no setup wizard in the ZIP. Copy the full **folder** path from the
   address bar, for example `C:\Tools\ffmpeg\bin` if that is where you put the files.
3. In Start, search for **Edit environment variables for your account**. Under **User variables**,
   select **Path > Edit > New** and paste the folder path. Keep all existing entries. If your account has
   no **Path**, choose **New** under **User variables**, name it `Path` and paste the folder path as its value.
   Confirm with **OK** in each window. See [Microsoft’s guide to environment variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables).
4. Open a **new** PowerShell window and run each check separately.

   ```powershell
   ffmpeg -version
   ffplay -version
   ```

   Each command should show a version. If Windows cannot find a command, check that the folder added
   to Path contains the corresponding `.exe` directly. Close and reopen Ocellux, then open a video.

### Check your saved Windows user PATH

In PowerShell, run this read-only check after either installation method. It looks for `ffmpeg.exe`
in local drive folders listed in the [saved user PATH](https://learn.microsoft.com/en-us/dotnet/api/system.environmentvariabletarget).
It does not run the program or change any settings.

```powershell
[Environment]::GetEnvironmentVariable('Path', 'User') -split ';' | ForEach-Object {
    $dir = [Environment]::ExpandEnvironmentVariables($_.Trim().Trim('"'))
    if ($dir -match '^[A-Za-z]:\\' -and (Test-Path -LiteralPath "$dir\ffmpeg.exe" -PathType Leaf)) {
        $dir
    }
}
```

A folder in the output confirms that the saved user PATH contains an entry where Windows can find
`ffmpeg.exe`. The folder name may contain `WinGet` instead of `FFmpeg`. If there is no output but
`ffmpeg -version` works, Windows may have found it through the system PATH or the current session.

### Linux and macOS

If FFmpeg is missing and a supported package manager is available, interactive setup offers a download.
Leave the box unchecked to skip it. You can also install FFmpeg separately through
your distribution's package manager on Linux or Homebrew on macOS. The
[FFmpeg download page](https://ffmpeg.org/download.html) also lists packages by platform.

A grey film frame can mean that Ocellux could not find FFmpeg or that FFmpeg could not read that particular file.

## Default viewer

Choose **Pictures** and **Video** independently in one setup step. Change these choices later under
**Options > Set file associations**. On Windows, setup registers the selected formats. To change
the default app, confirm your choice in Windows Settings. Clicking **Apply** in Ocellux’s file
association options opens that page when you need it.

## First start

The window opens with the picture you open, or with an empty area: use **File > Open** or drop a picture
on the window. **Help > Keyboard Shortcuts** lists the keys and the mouse; **F1** shows every menu command.
Press **P** for the settings; **Viewer > Language** switches between English and German.

**Image > Enlarge with UpScape (AI)...** needs [UpScape](https://github.com/WaveboSF/UpScape), a separate program:
on Linux and Windows 1.08 or later, on macOS 1.09 or later. Ocellux finds an installed UpScape by itself, or asks
where it is.
