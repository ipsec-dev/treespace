# treespace

Fast disk space analyzer for Windows: see what takes the space, drill in, clean up.

- **NTFS MFT scan** (as administrator): reads the volume's file table in one pass, about 3 s for
  1.4 million files, totals that match Windows' used space, hard links counted once.
- **Directory walk** otherwise: parallel, size on disk (cloud-only OneDrive files count as 0),
  never follows symlinks or junctions.
- **Window**: folder tree sorted by size, treemap, and per folder the **Files**, **Types**
  (space per extension), **Largest** (100 biggest files below it) and **Duplicates** tabs.
- **Duplicates**: files with identical content (same size, then a hash of their first and last
  4 KiB, then SHA-256 of files over 8 KiB), optionally with the same name or date. Hard links count
  once; cloud-only OneDrive files are never read. Started with **Find duplicates**, shows its
  progress, **Stop** ends it.
- **Clean up** (Windows): right-click a folder or file to move it to the Recycle Bin (confirmed first,
  not during a scan). A duplicate can be deleted only if it and another copy are unchanged since the search.
- **Explorer**: "Scan with treespace" on folders and drives (Windows 11: under "Show more options").

## Download

Get `treespace-<version>-windows-x86_64.exe` from the [Releases](https://github.com/ipsec-dev/treespace/releases)
page: one program, no installer needed. Put it in a folder of your choice, for example
`%LOCALAPPDATA%\Programs\treespace`.

`treespace-<version>-linux-x86_64` is the Linux version: run `chmod +x` on it first. It scans and finds
duplicates, but does not delete.

## Use

Start the exe, pick a drive or type a folder, then **Scan**. Started with a folder
(`treespace.exe D:\Photos`), it scans it right away. The window title shows its version.

- **Restart as administrator** (status bar, after scanning a drive without those rights) switches to
  the fast MFT scan. Moving to the Recycle Bin is disabled while elevated, for safety.
- Tick **Explorer menu** to add "Scan with treespace" to Explorer's right-click menu (your account
  only; untick to remove). It launches the exe from where it is when you tick it: after updating
  to a new version's exe, untick and tick it again there.

## Build

```
cargo build --release                     # native: Windows or Linux
cargo xwin build --release --target x86_64-pc-windows-msvc   # the Windows exe from Linux/WSL
cargo test
```

`vendor/winit` is winit 0.30.13 with one fix for windows moved between screens with different
scaling; it can go once eframe ships a winit release with an equivalent fix.
