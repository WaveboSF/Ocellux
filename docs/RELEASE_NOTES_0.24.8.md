# Ocellux 0.24.8

Ocellux is a fast image viewer and image optimizer for Linux, macOS and Windows 11. The downloads and their checksums
are below; see [installation and requirements](https://github.com/WaveboSF/Ocellux/blob/main/INSTALL.md).

## Fixed in 0.24.8

**The printer button in the toolbar prints.** In 0.24.7 it was still shown as not available, so the Print window
opened only from **File > Print...** and with Ctrl+P. Now the button opens it too.

Everything else is as in [0.24.7](https://github.com/WaveboSF/Ocellux/releases/tag/v0.24.7): Print and Save as PDF,
and before it, on Linux, the program that installs itself.

## Downloads

| Platform | Setup | Alternatives |
|---|---|---|
| Linux x86-64 | `Ocellux-0.24.8-Setup-amd64.run` (per user; the program itself, installs itself) | `Ocellux-0.24.8-amd64.deb` |
| Windows 11 x64 | `Ocellux-0.24.8-Setup-x64.exe` (setup version, asks for the installation folder) | `Ocellux-0.24.8-portable-windows-x64.exe` (portable version) |
| macOS 27, Apple silicon | `Ocellux-0.24.8-macOS-universal-Setup.zip` (also carries an untested Intel build) | |

Each file has a `.sha256` beside it, and `SHA256SUMS` lists all five. An installed 0.24.7 is updated in place by the
same kind of setup.
