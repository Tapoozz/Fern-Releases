<img align="right" src="assets/fern.png" width="80" height="80" alt="">

# Fern

Fern is a desktop file manager for Windows, macOS and Linux. Keep folders open in tabs, filter files as you type and watch a video or read a document without leaving the file list.

**Free during beta.** No account, subscription or activation required.

[Windows 0.3.4 release notes](https://github.com/Tapoozz/Fern-Releases/releases/tag/v0.3.4) · [All versions](https://github.com/Tapoozz/Fern-Releases/releases) · [Report a bug](https://github.com/Tapoozz/Fern-Releases/issues/new?template=bug.yml) · [Suggest a feature](https://github.com/Tapoozz/Fern-Releases/issues/new?template=feature.yml)

## Download Fern

**Windows 0.3.4** improves downloaded file previews, video playback and tab handling. macOS and Ubuntu remain on [0.3.3](https://github.com/Tapoozz/Fern-Releases/releases/tag/v0.3.3).

| System | Version | Download | Checksum |
| --- | --- | --- | --- |
| [Windows x64](#windows) | 0.3.4 | [Windows installer (.exe)](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.4/Fern-v0.3.4-windows-x64-setup.exe) | [SHA-256](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.4/Fern-v0.3.4-windows-x64-setup.exe.sha256) |
| [macOS 13 or later · Apple Silicon](#macos) | 0.3.3 | [Mac disk image (.dmg)](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.3/Fern-v0.3.3-macos-arm64.dmg) | [SHA-256](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.3/Fern-v0.3.3-macos-arm64.dmg.sha256) |
| [Ubuntu 24.04 LTS · x86-64](#ubuntu) | 0.3.3 | [Ubuntu package (.deb)](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.3/Fern-v0.3.3-linux-amd64.deb) | [SHA-256](https://github.com/Tapoozz/Fern-Releases/releases/download/v0.3.3/Fern-v0.3.3-linux-amd64.deb.sha256) |

The Mac and Ubuntu builds are **experimental**. The Windows installer is **unsigned**.

> [!WARNING]
> **macOS may block Fern from opening.** The app is ad hoc signed and lacks Apple Developer ID signing and notarization. Gatekeeper may say it can’t verify the developer. [Apple’s guide to opening downloaded apps](https://support.apple.com/en-us/102445)

## Get started

Save the installer and its matching `.sha256` file in the same folder. Open a terminal in that folder to check the download. If the checksum differs, stop and download both files again.

### Windows

1. In PowerShell, run the command below. Compare the result with the first value in the checksum file. Uppercase and lowercase letters are equivalent.

   ```powershell
   (Get-FileHash .\Fern-v0.3.4-windows-x64-setup.exe -Algorithm SHA256).Hash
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

Use a Mac with an **Apple Silicon** chip (M-series) and **macOS 13 or later**. Check the DMG in Terminal.

```sh
shasum -a 256 -c Fern-v0.3.3-macos-arm64.dmg.sha256
```

1. After the check reports `OK`, quit any running copy of Fern. Open the DMG, drag **Fern** into **Applications** and choose **Replace** if you’re updating.
2. Eject the disk image. Open Fern from **Applications**.
3. Choose **Skip for now** to try Fern with your current defaults. Revisit the options in **Settings → Mac Integration**.

Finder may add a background to the app icon. On macOS 26, Finder may remain the default folder viewer. You can enable **Open in Fern** and use **Services → Open in Fern** in Finder. Before removing Fern, use **Undo Setup** if you enabled integrations. Then quit Fern and move the app to the Trash.

### Ubuntu

The package targets **Ubuntu 24.04 LTS on x86-64 (amd64)**. Check the download first.

```sh
sha256sum -c Fern-v0.3.3-linux-amd64.deb.sha256
```

Once the check reports `OK`, close Fern. Use the same APT command to install it or upgrade from 0.3.2. Your files and preferences stay in place.

```sh
sudo apt install ./Fern-v0.3.3-linux-amd64.deb
```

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

**Find a file.** Try `ext:jpg,png`, `modified:today` or `type:video size:>100mb`. Press Enter or Return in the filter field to search subfolders. Escape clears the search.

**Preview a file.** Select a file and press Space. On Windows and macOS this temporarily toggles the preview pane. On Ubuntu it expands the preview. Press Escape to return to the previous layout. Drag the divider to resize the pane. For video, use Play and the timeline. Playback depends on your installed codecs.

On Windows, press **Ctrl+F** again in Search to include subfolders, even before you type. **Ctrl+Backspace** removes the previous word. Press **Ctrl+J** to show or hide Transfers while work continues.

**Measure folders.** Select the folders to measure, or clear the selection to measure all listed folders. Choose **Calculate folder sizes** under **View → File tools** on Windows, **Actions** on macOS or the top-right menu on Ubuntu. Refresh clears the measurements.

## Make Fern yours

**Index** follows your desktop’s appearance by default. You can also choose Index, Studio or Dune in light or dark mode. Drag tabs to reorder them and right-click a tab to pin or duplicate it.

- **Windows** — Press `Ctrl+,` to open **Settings**. In **Shortcuts**, search for an action, click its row and press the new keys.
- **macOS** — Press `⌘,` to open **Settings**, then choose **Keyboard Shortcuts**.
- **Ubuntu** — Press `Ctrl+,` to edit shortcuts. Change colors with the **Theme** picker and enable **Restore tabs at startup** in the top-right menu.

### Working across folders on Windows and macOS

| Action | Windows | macOS |
| --- | --- | --- |
| Open a second folder pane | Ctrl+Shift+Y | ⇧⌘Y |
| Add selected items to the file shelf | Ctrl+Shift+S | ⇧⌘S |
| Show or hide the shelf | Alt+S | ⌥⌘S |
| Preview a bulk rename | Ctrl+Shift+R | ⌥⌘R |
| View transfers | Ctrl+J | ⌘J |
| Browse an archive | Ctrl+Shift+O | ⇧⌘O |
| Extract selected archive entries | Ctrl+Shift+E | ⇧⌘E |

Use **Compare folders** to check names, sizes and modification times. Matching metadata alone cannot establish that two files have identical contents. The shelf holds items for the current window. To return to a tab layout or reuse a filter, choose **View → Workspaces and searches**.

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

## Feedback

Search [existing issues](https://github.com/Tapoozz/Fern-Releases/issues) before [reporting a bug](https://github.com/Tapoozz/Fern-Releases/issues/new?template=bug.yml) or [suggesting a feature](https://github.com/Tapoozz/Fern-Releases/issues/new?template=feature.yml). Include your Fern version, operating system and steps to reproduce the issue. Reports are public. Remove names, personal paths and sensitive screenshots.

On Windows 0.3.4, open **View → Crash reports** to review recent errors. Fern sends nothing automatically. **Copy report** puts the displayed summary on your clipboard. Check it for personal information before posting.

Fern’s application source is private. GitHub’s automatic **Source code** archives contain this public guide and repository files. Use the [installer for your system](#download-fern) to run Fern.
