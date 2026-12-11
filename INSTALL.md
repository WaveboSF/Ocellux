# Installing Ocellux 0.25

Download one package for your system from the
[0.25 release](https://github.com/WaveboSF/Ocellux/releases/tag/v0.25), together with its `.sha256`
file, or check all of them against `SHA256SUMS`. Every package contains the complete viewer and works
offline. Your pictures and settings stay when you update or remove Ocellux.

## Requirements

| Requirement | Linux | Windows | macOS |
|---|---|---|---|
| System | x86-64 with glibc 2.43 or newer | Windows 11, x64 | macOS 27 or newer, Apple silicon (an Intel build is included, untested) |
| Graphics | OpenGL through EGL (Mesa or the vendor driver) | OpenGL | OpenGL |
| Setup | none (the `.run` is the program itself; Browse… uses the desktop's file chooser or Zenity, else type the folder) | none | none |
| Administrator rights | no (the Debian package: yes) | no (for all users: yes) | no for `~/Applications` |
| Printing | CUPS (`lp`, `lpstat`) | the printer's Windows driver | CUPS (built in) |

## Linux

**Per-user setup (`Ocellux-0.25-Setup-amd64.run`).**

1. Check the download:

   ```sh
   sha256sum -c Ocellux-0.25-Setup-amd64.run.sha256
   ```

2. Double-click the file. If downloading removed its executable permission, enable **Allow executing as
   a program** in the file's properties first, or run `chmod +x Ocellux-0.25-Setup-amd64.run`.
   The file is Ocellux itself: started under this name it opens its setup window.
3. The setup shows the installation folder, initially `~/.local/opt/Ocellux`; type or browse to another
   one if you like, choose whether to put an icon on the desktop, then choose **Install**. It installs for
   your account only: the program, a menu entry, the icons, `~/.local/bin/ocellux` and the desktop icon.
4. Later, choose **Options > Install or remove Ocellux** in Ocellux, or **Install or remove Ocellux** in the
   right-button list of its menu entry, to update, repair, move or uninstall it. Only the files it wrote go;
   pictures, settings and other files in the folder stay. Without a window: `ocellux --remove`,
   `ocellux --status`, `ocellux --install-to FOLDER`.

**Debian package (`Ocellux-0.25-amd64.deb`).** Install it with Discover or with

```sh
sudo apt install ./Ocellux-0.25-amd64.deb
```

It installs the program at `/usr/lib/ocellux` with a menu entry. The first start asks once whether to put
an Ocellux icon on the desktop. Remove it with Discover or `sudo apt remove ocellux`.

Settings: `~/.config/ocellux/settings.toml`. **Options > Set file associations** makes Ocellux the default
viewer for the picture types you tick.

## Windows 11

1. Check the download in PowerShell and compare the result with the `.sha256` file:

   ```powershell
   certutil -hashfile Ocellux-0.25-Setup-x64.exe SHA256
   ```

2. Run the setup version, **`Ocellux-0.25-Setup-x64.exe`**. The downloads are not signed, so Windows may show a SmartScreen
   warning; check the download, then choose **More info > Run anyway**.
3. On an administrator's account Windows asks for confirmation (UAC) when the setup starts, and the setup
   asks whether to install Ocellux for all users of the computer (`Program Files\Ocellux`) or only for you
   (the default, `%LOCALAPPDATA%\Programs\Ocellux`). A standard account is not asked: it installs only for
   itself, without administrator rights; if Ocellux is installed for all users, it can only update a copy of its
   own, and without one the setup says an administrator is needed. **Browse** chooses another folder. The setup offers a desktop icon
   and can start Ocellux at the end. An update keeps the choice it finds. Remove it through **Settings > Apps**.

The portable version, **`Ocellux-0.25-portable-windows-x64.exe`**, is the program itself and runs without
installing. Settings: `%APPDATA%\ocellux\settings.toml` for both. To make Ocellux the default viewer, use
**Options > Set file associations**: choose all formats, the ones you tick, or none, click **Apply**, and confirm on
the **Default apps** page that Ocellux then opens.

## macOS

1. Check the download:

   ```sh
   shasum -a 256 -c Ocellux-0.25-macOS-universal-Setup.zip.sha256
   ```

2. Extract the ZIP and open **Ocellux Setup.app**. The app and its setup are signed ad hoc, not by an
   identified developer: if macOS blocks it, follow Apple's
   [instructions for opening an app from an unidentified developer](https://support.apple.com/guide/mac-help/mh40616/mac).
3. The setup shows the copies installed in **Applications** and **~/Applications**. Choose one to update
   or uninstall it, or choose a destination and click **Install**. Close Ocellux before changing an
   installation.

On a Mac older than macOS 27 the setup says so before installing; Ocellux may not start or work there.
Settings: `~/Library/Application Support/ocellux/settings.toml`. **Options > Set file associations** makes
Ocellux the default app for the types you tick (macOS 12 or later), as does **Get Info > Open with >
Change All** in Finder.

## Default viewer

Every setup asks whether Ocellux should open your pictures: for all the formats it reads, for the ones you choose,
or not at all. **Options > Set file associations** changes the choice later, and removing Ocellux gives the
formats back to the programs that had them before. On Windows the setup or **Options > Set file associations**
registers Ocellux for the chosen formats (for your account, without administrator rights), and Windows has you
confirm it once on its **Default apps** page, which Ocellux opens.

## First start

The window opens with the picture you open, or with an empty area: use **File > Open** or drop a picture
on the window. **Help > Keyboard Shortcuts** lists the keys and the mouse; **F1** shows every menu command.
Press **P** for the settings; **Viewer > Language** switches between English and German.

**Image > Enlarge with UpScape (AI)...** needs [UpScape](https://github.com/WaveboSF/UpScape), a separate program:
on Linux and Windows 1.08 or later, on macOS 1.09 or later. Ocellux finds an installed UpScape by itself, or asks
where it is.
