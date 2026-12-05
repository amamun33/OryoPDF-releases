# OryoPDF

**Read · Annotate · Research.** A professional PDF workspace for teachers, students and
researchers, for Windows and macOS (Linux packages are built too).

This repository is where OryoPDF is **downloaded**. It holds the installers, release notes
and checksums of every version. The source code is not published.

## Download

**[Latest version →](https://github.com/amamun33/OryoPDF-releases/releases/latest)** ·
[All versions, including betas](https://github.com/amamun33/OryoPDF-releases/releases)

Under **Assets** on a release, choose the file for your computer:

| Your computer | File |
|---|---|
| Windows 10 or 11 (64-bit) | `OryoPDF_<version>_x64-setup.exe` |
| macOS 12 or later (Apple silicon and Intel) | `OryoPDF_<version>_universal.dmg` |
| Linux, Debian or Ubuntu (64-bit) | `OryoPDF_<version>_amd64.deb` |
| Linux, other distributions (64-bit) | `OryoPDF_<version>_amd64.AppImage` |

The other files (`.sig`, `.tar.gz`, `latest.json`) are used by the app's automatic updates;
you do not need them. The "Source code" archives that GitHub adds to every release contain
only this page.

## Installing

- **Windows:** run the `-setup.exe`. It installs for your user account only, without
  administrator rights. If Windows says "Windows protected your PC", the build is not yet
  code-signed: choose **More info → Run anyway**.
- **macOS:** open the `.dmg` and drag OryoPDF to Applications.
- **Linux:** `sudo apt install ./OryoPDF_<version>_amd64.deb`, or make the `.AppImage`
  executable (`chmod +x`) and run it.

OryoPDF opens PDFs from **Open with** in your file manager; you can make it the default app
for PDFs there.

## Checking a download

Each release has `SHA256SUMS-windows.txt`, `SHA256SUMS-macos.txt` and
`SHA256SUMS-linux.txt`. The checksum of your file should match the line for it:

- Windows (PowerShell): `Get-FileHash .\OryoPDF_<version>_x64-setup.exe`
- macOS: `shasum -a 256 OryoPDF_<version>_universal.dmg`
- Linux: `sha256sum -c SHA256SUMS-linux.txt --ignore-missing`

## Updates

Installed copies look for a new version when they start, every few hours and when the
internet connection comes back, and show it in **About**, with what's new. Nothing is
downloaded until you choose **Apply update**, and an update is installed only if its
signature is OryoPDF's. Only the version number is fetched: nothing about you or your
documents is sent. Automatic checks can be turned off in **Settings → General**.

Beta versions are not offered as updates: install a new beta from
[All versions](https://github.com/amamun33/OryoPDF-releases/releases) over the old one.
Your library, annotations and settings are kept.

## Privacy

OryoPDF works on your computer. Your documents, annotations and library stay there; there
is no account, no telemetry and no advertising. The only connections it makes on its own
are the update check above, and downloading a language for text recognition when you ask
for one.

## Reporting a problem

1. In OryoPDF: **Help → Report a problem…** saves a small file with your description, the
   versions and the app's log. It contains no documents.
2. [Open an issue](https://github.com/amamun33/OryoPDF-releases/issues/new/choose) here and
   attach that file.

Issues here are public: do not attach documents with personal or confidential content.

## Licence

OryoPDF is **free for personal and educational use**: at home, for study, teaching and
academic research, including at schools, colleges and universities. Other use, such as in
or for a business, needs the author's permission. The full terms are in
[LICENSE.md](LICENSE.md).

OryoPDF is not open source. It is built with open-source components; their licences are
listed in the app (**About → Open-source licences**) and in `THIRD-PARTY-NOTICES.txt`,
installed with it.
