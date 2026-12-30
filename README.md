# rustyfiles-patch

Unofficial build of [RustyFiles](https://github.com/gelenmedya/rustyfiles) with a separate floating transfer window and a lock button.

> **Disclaimer:** Not affiliated with or supported by the RustyFiles maintainers.

## What Changed

- Separate floating transfer card/window (similar to Windows Explorer) for copy, move, and delete progress.
- **Stays open (on by default):** finished or cancelled transfers stay in the window until you close them. You can turn this off in **Settings** → **Keep finished transfers in the window**.
- **Lock button:** pins the window in place, keeps it above other windows, and blocks accidental Pause or Cancel.
- Built on the original RustyFiles codebase (upstream commit `90cf61a`) with only the floating transfer window patch applied on top.
- Update endpoint changed so official updates do not overwrite this patch.
- Patch and build workflow: https://github.com/88amitkumar99-sys/rustyfiles-patch

## Screenshots

### Transfer window

<img width="565" height="443" alt="Floating transfer window preview" src="https://github.com/user-attachments/assets/e46ee5d8-01c6-4db2-ad47-2063f5440cca" />

### Lock button & layout

<img width="480" height="389" alt="Transfer window lock and layout preview" src="https://github.com/user-attachments/assets/b5973006-cdb3-44cf-bbc2-9f2b018e3769" />

### Progress preview

<img width="999" height="256" alt="RustyFiles floating transfer preview" src="https://github.com/user-attachments/assets/a1c5ed0d-1d48-45fd-b71e-f1d38d377760" />

## Installation & Caveats

1. Download `rustyfiles-win-Setup.exe` from [Releases](https://github.com/88amitkumar99-sys/rustyfiles-patch/releases/latest).
2. Run the installer.
3. In RustyFiles, open **Settings** and set **Transfer progress** to **Separate window**.

Things to know:

- Installs as **rustyfiles**, so it will replace an official installation.
- Official updates will not be installed over this build.
- This build is **unsigned**.
- Tested manually on Windows; unit tests have not been run yet.

## Build it yourself

The workflow `.github/workflows/build-exe.yml` takes upstream commit `90cf61a`, applies `rf-patch/floating-transfer-window.patch`, changes the update address to this repository, and builds the installer. You can run it from the **Actions** tab.

## Antivirus Warning

VirusTotal report for this installer (**1/69** engines flagged when checked — `Microsoft: Trojan:Win32/Wacatac.B!ml`):  
https://www.virustotal.com/gui/file/5e3850a91a06ba49aaa9798e38293f7348bbabedb1a56a223d88ab303547a4f3

The official RustyFiles README describes this kind of detection on its releases as a false positive (a machine-learning heuristic on the small launcher placed alongside the app). This build uses the same launcher source, though the maintainers' statement applies to official releases and **does not verify this build**.

- Official statement: https://github.com/gelenmedya/rustyfiles#readme
- Related issues: [`gelenmedya/rustyfiles#1200`](https://github.com/gelenmedya/rustyfiles/issues/1200) and [`gelenmedya/rustyfiles#3698`](https://github.com/gelenmedya/rustyfiles/issues/3698)

## License

Original project: [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) ([MIT License](https://github.com/gelenmedya/rustyfiles/blob/main/LICENSE))
