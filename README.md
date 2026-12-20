# Fern for Windows

Fern is a lightweight file manager for Windows x64. **Fern is free during beta.** No subscription or activation is needed.

[Windows beta downloads](https://github.com/Tapoozz/Fern-Releases/releases) · [Report a bug](https://github.com/Tapoozz/Fern-Releases/issues/new?template=bug.yml) · [Suggest a feature](https://github.com/Tapoozz/Fern-Releases/issues/new?template=feature.yml)

## Get started

1. Open [Windows releases](https://github.com/Tapoozz/Fern-Releases/releases). Under **Assets** for 0.3.2, choose **Fern-v0.3.2-windows-x64-setup.exe** and its matching `.sha256` file. GitHub's automatic source archives contain only public repository materials.
2. In PowerShell, use `Get-FileHash .\Fern-v0.3.2-windows-x64-setup.exe -Algorithm SHA256` in the download folder. Check that the hash matches the value in the checksum file. This beta is unsigned.
3. If you made the ZIP version of Fern your default folder opener, use **View > Folder defaults** in that copy to restore your previous defaults before switching. Keep the old executable until you have restored them.
4. Close all Fern windows, then run setup. Fern installs for this Windows account in `%LOCALAPPDATA%\Programs\Fern`. Choose whether you want Start menu and desktop shortcuts.

Opening folders and drives in Fern is optional and requires separate confirmation. Win+E and certain Windows locations may still open File Explorer.

For [0.3.0 and earlier](https://github.com/Tapoozz/Fern-Releases/releases/tag/v0.3.0), download the Windows x64 ZIP, verify its checksum, extract it to a permanent folder and run **fern.exe**.

### Update or remove Fern

Close Fern and run the newer setup file to update. If the installed executable goes missing, rerun setup before uninstalling. Older ZIP copies are separate and stay where you extracted them.

To uninstall, use **Windows Settings > Apps > Installed apps** or **Apps & features** on Windows 10. Fern keeps your files and preferences. It restores folder and drive defaults that it still controls and preserves later changes.

If the uninstaller reports that a folder command or its backup changed, keep Fern in place while you check the change. Reinstalling cannot reconstruct a lost backup. [Report a problem](https://github.com/Tapoozz/Fern-Releases/issues/new?template=bug.yml) without posting your paths or registry values.

## What's new in 0.3.2

- Open a tab with **+**, or click **×** on an unpinned tab to close it without switching tabs.
- Change text size in **Settings**. In **Shortcuts**, search for an action, click its row and press the new key combination.
- Drag Details headings to reorder them. Double-click a column boundary to fit its contents.
- Search highlights matching letters and ranks closer matches first.
- Choose **Browse archive** to inspect files inside supported archives. Windows supplies the handlers, so the available formats depend on your Windows version.

## Try these shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+F | Filter as you type. Try `ext:jpg,png` or `type:video size:>100mb`. Press Enter to include subfolders. |
| Ctrl+G | Jump to recent, pinned or nearby folders |
| Ctrl+L | Edit the path with folder suggestions |
| Space | Preview a folder, image, document or video. Press Escape from the list to dismiss. |
| Ctrl+Shift+P | Find a command |
| Ctrl+Shift+D | Duplicate a tab |
| Ctrl+Shift+T | Reopen a closed tab |

Drag tabs to rearrange them. Choose **View > File tools > Calculate folder sizes**. Fern skips junctions and clears the measurements on refresh. Video playback uses installed Windows Media Foundation codecs. Some untrusted files cannot be previewed.

## Make Fern yours

Use **Settings** (Ctrl+,) to configure keyboard shortcuts, tab restoration and appearance. Index follows the desktop by default. Choose a fixed light or dark version of Index, Studio or Dune to override it.

Drag the handle on the left edge of the preview to resize it. Double-click the handle to reset. Alt+P and the toolbar toggle the docked pane. Space opens a temporary preview at the same width. Escape dismisses it. Use the expand button in the pane header for a larger preview. Images support zoom, pan and rotation without changing the original. For a local video or audio file, click Play, then use the timeline to seek.

| Shortcut | Action |
| --- | --- |
| Ctrl+Shift+Y | Open a second folder. Use **View > File tools > Compare folders** to compare names, sizes and modification times at the current level. Matching metadata does not guarantee identical contents. |
| Ctrl+Shift+S | Add selected paths to the file shelf. Navigate to a destination and use **Shelf actions** to copy the collection. |
| Alt+S | Hide or show the shelf. Closing the window clears its list. |
| Ctrl+Shift+R | Check a batch of proposed names before applying a rename. |
| Ctrl+J | Check transfers and request cancellation. Already completed items can remain in the destination. |
| Ctrl+Shift+O | Browse a supported archive. |
| Ctrl+Shift+E | Extract the selected files or folders from an archive. |

Choose **View > Workspaces and searches** to save a tab layout, a folder filter or a search. A workspace opens in a separate window. Opening a saved search reruns it in a new tab.

## Feedback

Search [existing issues](https://github.com/Tapoozz/Fern-Releases/issues) before filing a new one. Reports are public. Remove personal details, file paths and sensitive screenshots before posting.

This repository hosts downloads and feedback. Fern's application source is private.
