<div align="center">

<img src="assets/fern.png" width="112" height="112" alt="Fern icon">

# Fern

### The file manager built in Rust that fits on a floppy disk.

Opens a folder **6.7× faster than File Explorer** in our Windows 0.3.4 test.<br>
Tabs, split view, instant filtering and video previews in a **973 KB** Windows installer.

**[Download for Windows](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.5/Fern-v0.3.5-windows-x64-setup.exe)** · **[macOS](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.4/Fern-v0.3.4-macos-arm64-keyboard-fix.dmg)** · **[Ubuntu](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.4/Fern-v0.3.4-linux-amd64.deb)**

Free during beta. No account, subscription or activation.<br>
<sub>The Windows installer is unsigned. The macOS and Ubuntu builds are experimental. <a href="#get-started">Setup guide</a></sub>

<img src="assets/fern-light.png#gh-light-mode-only" width="900" alt="Fern on Windows with three folder tabs, a file list and a docked preview of the selected photo">
<img src="assets/fern-dark.png#gh-dark-mode-only" width="900" alt="Fern on Windows with three folder tabs, a file list and a docked preview of the selected photo">

<br>

<table>
  <tr>
    <td align="center" width="220"><h2>184 ms</h2>from launch to<br>files on screen</td>
    <td align="center" width="220"><h2>201 ms</h2>the same launch, into a<br>folder of 100,000 files</td>
    <td align="center" width="220"><h2>4.3 MB</h2>private memory<br>with a folder open</td>
    <td align="center" width="220"><h2>970 KB</h2>complete Windows<br>installer</td>
  </tr>
</table>

<sub>Screenshot and measurements from Fern 0.3.4 on Windows 11 with an Intel Core i5-13400F. <a href="#how-we-measured">How we measured</a></sub>

</div>

## Fern vs. the rest

<img src="assets/speed-light.svg#gh-light-mode-only" width="900" alt="Bar chart of time to open a folder. Fern takes 184 ms and File Explorer 1,242 ms with 23 items. With 100,000 files, Fern takes 201 ms and File Explorer 1,528 ms.">
<img src="assets/speed-dark.svg#gh-dark-mode-only" width="900" alt="Bar chart of time to open a folder. Fern takes 184 ms and File Explorer 1,242 ms with 23 items. With 100,000 files, Fern takes 201 ms and File Explorer 1,528 ms.">

| Time to open | Fern | File Explorer | Difference |
| --- | ---: | ---: | ---: |
| Folder with 23 items | **184 ms** | 1,242 ms | **6.7× faster** |
| Folder with 100,000 files | **201 ms** | 1,528 ms | **7.6× faster** |

Fern’s slowest timed launch was 216 ms. File Explorer’s fastest was 1,200 ms.

<img src="assets/size-light.svg#gh-light-mode-only" width="900" alt="Bar chart of Windows download sizes. Fern 0.97 MB, Explorer++ 2.4 MB, File Pilot 2.6 MB, XYplorer 6.7 MB, Total Commander 7.5 MB, Double Commander 10.6 MB and OneCommander 69.1 MB.">
<img src="assets/size-dark.svg#gh-dark-mode-only" width="900" alt="Bar chart of Windows download sizes. Fern 0.97 MB, Explorer++ 2.4 MB, File Pilot 2.6 MB, XYplorer 6.7 MB, Total Commander 7.5 MB, Double Commander 10.6 MB and OneCommander 69.1 MB.">

| Windows download | Size | Compared with Fern |
| --- | ---: | ---: |
| **Fern 0.3.4** installer | **0.97 MB** | |
| Explorer++ 1.4.0 ZIP | 2.4 MB | 2.5× the size |
| File Pilot 0.8.5 app | 2.6 MB | 2.7× the size |
| XYplorer ZIP | 6.7 MB | 6.9× the size |
| Total Commander 64-bit installer | 7.5 MB | 7.7× the size |
| Double Commander 1.2.12 installer | 10.6 MB | 11× the size |
| OneCommander 3.108 installer | 69.1 MB | 71× the size |

These apps differ in features and packaging, so size is only one part of the picture. We timed Fern against File Explorer only.

## Why it feels fast

- **Built in Rust.** The Windows app is Rust from the window down, and the same Rust filter engine finds your files on all three platforms. The codebase holds about 70,000 lines of Rust, tests included.
- **Native on every desktop.** Win32 on Windows, SwiftUI on macOS and GTK on Linux. No Electron.
- **Big folders are fine.** Going from 23 items to 100,000 files adds 17 ms before the first rows appear.
- **Tested on Windows.** All 622 standard Rust tests passed for 0.3.5.
- **Private.** Fern sends nothing automatically. Crash reports stay on your computer until you choose to share one.

### Open 100,000 files, then find one day

<img src="assets/fern-big-light.webp#gh-light-mode-only" width="900" alt="Animation of Fern opening a folder of 100,000 weather readings, scrolling, jumping to the last file and filtering the list by typing a date">
<img src="assets/fern-big-dark.webp#gh-dark-mode-only" width="900" alt="Animation of Fern opening a folder of 100,000 weather readings, scrolling, jumping to the last file and filtering the list by typing a date">

<sub>All four demos show Fern 0.3.4 on Windows. The captions below the window show each key or action.</sub>

## What you can do

| Feature | In practice |
| --- | --- |
| **Filter as you type** | Try `ext:jpg,png`, `modified:today` or `type:video size:>100mb`. Press Ctrl+F twice to include subfolders. |
| **Press Space to preview** | Watch a video, zoom into a photo, or read code and documents beside your files. |
| **Work in two folders** | Open split view, compare both sides and copy across. |
| **Collect files on a shelf** | Pick items up from several folders, then copy them together. |
| **Rename in bulk** | See every new name before anything changes. |
| **Look inside archives** | Browse the contents and extract only what you need. |
| **Make it yours** | Six light and dark themes, plus keyboard shortcuts you can edit. |

### Find files as you type

<img src="assets/fern-search-light.webp#gh-light-mode-only" width="900" alt="Animation of Fern searching a photo folder for ext:jpg, including subfolders, then narrowing 17 photos to two by typing high">
<img src="assets/fern-search-dark.webp#gh-dark-mode-only" width="900" alt="Animation of Fern searching a photo folder for ext:jpg, including subfolders, then narrowing 17 photos to two by typing high">

<sub>Filter by file type, press Ctrl+F again to include subfolders, then keep typing to narrow the results.</sub>

### Preview photos and videos with Space

<img src="assets/fern-preview-light.webp#gh-light-mode-only" width="900" alt="Animation of Fern previewing landscape photos one after another, playing a video in the preview pane and closing the pane">
<img src="assets/fern-preview-dark.webp#gh-dark-mode-only" width="900" alt="Animation of Fern previewing landscape photos one after another, playing a video in the preview pane and closing the pane">

<sub>Press Space to open the pane, use the arrow keys to move between files and play video without leaving the folder.</sub>

### Copy between two folders

<img src="assets/fern-split-light.webp#gh-light-mode-only" width="900" alt="Animation of Fern in split view with a photo folder on the left, copying all 13 files into an empty Backup folder on the right">
<img src="assets/fern-split-dark.webp#gh-dark-mode-only" width="900" alt="Animation of Fern in split view with a photo folder on the left, copying all 13 files into an empty Backup folder on the right">

<sub>Split view keeps both folders on screen. Fern shows where the files are going before it copies them.</sub>

## Download Fern

**Windows 0.3.5** makes scrolling and opening Preview smoother in large searches. It also fixes drawing glitches when Split view opens. **macOS and Ubuntu remain on 0.3.4**.

**Mac keyboard fix** · After you double-click a folder, you can use the arrow keys immediately, even while files are loading. If you installed the original Mac 0.3.4, download the updated DMG below and replace your copy. The app still shows 0.3.4.

[Windows 0.3.5 notes](https://github.com/Tapoozz/Fern-Releases/releases/tag/v0.3.5) · [Mac and Ubuntu 0.3.4 notes](https://github.com/Tapoozz/Fern-Releases/releases/tag/v0.3.4) · [All versions](https://github.com/Tapoozz/Fern-Releases/releases) · [Report a bug](https://github.com/Tapoozz/Fern-Releases/issues/new?template=bug.yml) · [Suggest a feature](https://github.com/Tapoozz/Fern-Releases/issues/new?template=feature.yml)

| System | Version | Download | Checksum |
| --- | --- | --- | --- |
| [Windows x64](#windows) | 0.3.5 | [Windows installer (.exe)](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.5/Fern-v0.3.5-windows-x64-setup.exe) | [SHA-256](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.5/Fern-v0.3.5-windows-x64-setup.exe.sha256) |
| [macOS 13 or later · Apple Silicon](#macos) | 0.3.4 | [Mac keyboard fix (.dmg)](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.4/Fern-v0.3.4-macos-arm64-keyboard-fix.dmg) | [SHA-256](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.4/Fern-v0.3.4-macos-arm64-keyboard-fix.dmg.sha256) |
| [Ubuntu 24.04 LTS · x86-64](#ubuntu) | 0.3.4 | [Ubuntu package (.deb)](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.4/Fern-v0.3.4-linux-amd64.deb) | [SHA-256](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.4/Fern-v0.3.4-linux-amd64.deb.sha256) |

The Mac and Ubuntu builds are **experimental**. The Windows installer is **unsigned**.

> [!WARNING]
> **macOS may block Fern from opening.** The app is ad hoc signed and lacks Apple Developer ID signing and notarization. Gatekeeper may say it can’t verify the developer. [Apple’s guide to opening downloaded apps](https://support.apple.com/en-us/102445)

## Get started

Save the installer and its matching `.sha256` file in the same folder. Open a terminal in that folder to check the download. If the checksum differs, stop and download both files again.

### Windows

1. In PowerShell, run the command below. Compare the result with the first value in the checksum file. Uppercase and lowercase letters are equivalent.

   ```powershell
   (Get-FileHash .\Fern-v0.3.5-windows-x64-setup.exe -Algorithm SHA256).Hash
   ```

2. If an older ZIP copy opens your folders by default, restore the previous defaults in that copy under **View → Preferences → Folder defaults** before switching. Keep the old executable until you finish.
3. Close Fern and run the installer. It installs for your account in `%LOCALAPPDATA%\Programs\Fern`. Choose Start menu and desktop shortcuts separately.

Opening folders and drives with Fern is optional and requires confirmation. Windows may still use File Explorer for Win+E and certain system locations.

<details>
<summary>Update, repair or remove Fern on Windows</summary>

Close Fern and run the newer installer to update. If the installed executable is missing, run setup again to repair it. Older portable copies stay where you extracted them.

To remove Fern, open **Windows Settings → Apps → Installed apps** or **Apps & features** on Windows 10. Uninstall keeps your files and preferences. It restores defaults that Fern still controls and preserves later changes.

If the uninstaller reports a changed folder command or backup, keep Fern in place and [report the problem](https://github.com/Tapoozz/Fern-Releases/issues/new?template=bug.yml). Reinstalling cannot reconstruct a missing backup. Omit personal paths and registry values from your report.

</details>

### macOS

Use a Mac with an **Apple Silicon** chip (M-series) and **macOS 13 or later**. Choose the DMG and checksum with `keyboard-fix` in their names. Check the DMG in Terminal.

```sh
shasum -a 256 -c Fern-v0.3.4-macos-arm64-keyboard-fix.dmg.sha256
```

1. After the check reports `OK`, quit any running copy of Fern. Open the DMG. On the **Fern Preview** disk, drag **Fern** into **Applications** and choose **Replace** if you’re updating.
2. Eject the disk image. Open Fern from **Applications**.
3. Choose **Skip for now** to try Fern with your current defaults. Revisit the options in **Settings → Mac Integration**.

Finder may add a background to the app icon. On macOS 26, Finder may remain the default folder viewer. You can enable **Open in Fern** and use **Services → Open in Fern** in Finder. Before removing Fern, use **Undo Setup** if you enabled integrations. Then quit Fern and move the app to the Trash.

### Ubuntu

The package targets **Ubuntu 24.04 LTS on x86-64 (amd64)**. Check the download first.

```sh
sha256sum -c Fern-v0.3.4-linux-amd64.deb.sha256
```

Once the check reports `OK`, close Fern. Use the same APT command to install or upgrade. Your files and preferences stay in place.

```sh
sudo apt install ./Fern-v0.3.4-linux-amd64.deb
```

For H.264 video playback, install `gstreamer1.0-libav` if your system skipped recommended packages.

Open **Fern** from the applications menu or run `fern` in a terminal. To open a specific folder, use `fern "$HOME/Downloads"`. Your default file manager stays the same. Run `sudo apt remove fern` to uninstall while keeping your files and preferences.

## Try these shortcuts

| Action | Windows and Ubuntu | macOS |
| --- | --- | --- |
| Filter the current folder | Ctrl+F | ⌘F |
| Jump to a folder | Ctrl+G | ⌘G |
| Edit the path | Ctrl+L | ⌘L |
| Find a command | Ctrl+Shift+P | ⇧⌘P |
| New tab / close tab | Ctrl+T / Ctrl+W | ⌘T / ⌘W |
| Duplicate / reopen a tab | Ctrl+Shift+D / Ctrl+Shift+T | ⇧⌘D / ⇧⌘T |
| Preview the selection | Space | Space |
| Toggle the docked preview | Alt+P | ⌥⌘P |

**Find a file.** Try `ext:jpg,png`, `modified:today` or `type:video size:>100mb`. Repeat the Search shortcut to include subfolders and keep your query. You can also press Enter or Return in the search field. Ctrl+Backspace on Windows and Ubuntu or Option+Delete on Mac removes the previous word. Escape clears the search.

**Preview a file.** Select a file and press Space. Drag the divider to resize the pane. Press Escape to dismiss a temporary preview. For video, use Play and the timeline. Playback depends on your installed codecs.

**Measure folders.** Select the folders to measure, or clear the selection to measure all listed folders. Choose **Calculate folder sizes** under **View → File tools** on Windows and Ubuntu or **Actions** on macOS.

## Make Fern yours

**Index** follows your desktop’s appearance by default. You can also choose Index, Studio or Dune in light or dark mode. Drag tabs to reorder them and right-click a tab to pin or duplicate it.

- **Windows** — Press `Ctrl+,` to open **Settings**. In **Shortcuts**, search for an action, click its row and press the new keys.
- **macOS** — Press `⌘,` to open **Settings**, then choose **Keyboard Shortcuts**.
- **Ubuntu** — Press `Ctrl+,` to open **Settings**. Choose a theme and text size, restore tabs at startup or search for an action in **Shortcuts**.

### Working across folders

| Action | Windows and Ubuntu | macOS |
| --- | --- | --- |
| Open a second folder pane | Ctrl+Shift+Y | ⇧⌘Y |
| Add selected items to the file shelf | Ctrl+Shift+S | ⇧⌘S |
| Show or hide the shelf | Alt+S | ⌥⌘S |
| Preview a bulk rename | Ctrl+Shift+R | ⌥⌘R |
| Show or hide Transfers | Ctrl+J | ⌘J |
| Browse an archive | Ctrl+Shift+O | ⇧⌘O |
| Extract selected archive entries | Ctrl+Shift+E | ⇧⌘E |

Hiding Transfers keeps active jobs running. Use **Compare folders** to check names, sizes and modification times. Matching metadata alone cannot establish that two files have identical contents. The shelf holds items for the current window. To return to a tab layout or reuse a filter, choose **View → Workspaces and searches**.

<details>
<summary>Windows changes in 0.3.2</summary>

- Use **+** to open a tab and **×** to close an unpinned tab without switching to it.
- Choose a text size in **Settings**. Press F2 in the command palette to edit the selected command’s shortcut.
- Drag Details headings to reorder them. Double-click a column boundary to fit its contents.
- Search ranks closer matches first and highlights matching letters.
- Space and the toolbar preview share the same width. Use the header button to expand the pane. Double-click the divider to reset its width.
- Preview supported local PDF, PNG and MP4 downloads without removing their internet marks. Use the arrows to turn PDF pages or Ctrl+scroll to zoom.
- Preview images with zoom, pan and rotation while leaving the original file untouched. Video and audio use Windows Media Foundation in a separate process. If a player stops unexpectedly, select another clip to start a fresh player.
- Browse supported archives with the file’s context menu. Available formats depend on the Windows archive handlers.

</details>

## How we measured

These results come from one PC, so expect yours to differ. We built the 0.3.4 source as an isolated release copy and tested it on Windows 11 with an Intel Core i5-13400F on December 22, 2026.

**Opening a folder.** One script timed both apps from the launch command until at least 90% of the file list’s text and icons matched the finished screen. We took turns between the apps and discarded the first round. The results are medians.

| Folder | App | Median | Range | Launches |
| --- | --- | ---: | ---: | ---: |
| 20 files and 3 folders | Fern | 184 ms | 169–200 ms | 10 |
| 20 files and 3 folders | File Explorer | 1,242 ms | 1,200–1,288 ms | 10 |
| 100,000 empty files | Fern | 201 ms | 184–216 ms | 6 |
| 100,000 empty files | File Explorer | 1,528 ms | 1,496–1,840 ms | 6 |

Fern started a new process every time. File Explorer opened a new window from the process Windows keeps running. Each app used its own default window size. The first launch of a new Fern build is slower. In very large folders, more rows can keep loading after the first ones appear.

**Memory.** Fern used 4.3 MB of private memory in the small folder and 29 MB with 100,000 files, read 6 seconds after launch. Private memory leaves out pages Windows can share between apps. The total working set was about 37 MB and 62 MB. Previews use more. These figures use Task Manager’s units (1 MB = 1,048,576 bytes). We left File Explorer out because it shares its process with the desktop and taskbar.

**Download size.** We read the file sizes reported by each publisher’s server. Fern’s 0.3.4 setup file was 970,110 bytes. The new 0.3.5 installer is 972,578 bytes. Download sizes use 1 MB = 1,000,000 bytes.

## Feedback

Search [existing issues](https://github.com/Tapoozz/Fern-Releases/issues) before [reporting a bug](https://github.com/Tapoozz/Fern-Releases/issues/new?template=bug.yml) or [suggesting a feature](https://github.com/Tapoozz/Fern-Releases/issues/new?template=feature.yml). Include your Fern version, operating system and steps to reproduce the issue. Reports are public. Remove names, personal paths and sensitive screenshots.

Open **View → Crash reports** to review recent errors. Choose **Copy report** on Windows, **Copy Summary** on Mac or **Copy reports** on Ubuntu. Fern sends nothing automatically. Check the summary for personal information before posting.

Fern’s application source is private. GitHub’s automatic **Source code** archives contain this public guide and repository files. Use the [installer for your system](#download-fern) to run Fern.
