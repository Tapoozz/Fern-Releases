# Fern for Windows

Fern is a lightweight file manager for Windows x64. **Fern is free during beta.** No subscription or activation is needed.

[Download the Windows beta](https://github.com/Tapoozz/Fern-Releases/releases) · [Report a bug](https://github.com/Tapoozz/Fern-Releases/issues/new?template=bug.yml) · [Suggest a feature](https://github.com/Tapoozz/Fern-Releases/issues/new?template=feature.yml)

## Get started

1. Choose the Windows x64 ZIP under the release's **Assets**. The automatic GitHub source archives only contain the public materials in this repository.
2. Compare the ZIP's SHA-256 with the accompanying `.sha256` file using PowerShell's `Get-FileHash`.
3. Close any running copy of Fern. Extract the ZIP to a permanent folder and run **fern.exe**. The beta is unsigned.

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

Drag tabs to rearrange them. Choose **View** to calculate folder sizes. Fern skips junctions and clears the measurements on refresh. Video playback uses installed Windows Media Foundation codecs. Some untrusted files cannot be previewed.

## In the 0.3.0 Windows preview

Use **Settings** (Ctrl+,) to configure keyboard shortcuts, tab restoration and appearance. Index follows the desktop by default. Choose a fixed light or dark version of Index, Studio or Dune to override it. In 0.2.0, shortcut and startup preferences are in **View**.

Drag the handle on the left edge of the preview to resize it. Double-click the handle to reset. Alt+P docks the preview. Space expands it temporarily and Escape returns to your previous layout. Images support zoom, pan and rotation without changing the original. For a local video or audio file, click Play, then use the timeline to seek.

| Shortcut | Action |
| --- | --- |
| Ctrl+Shift+Y | Open a second folder. Use **View > Compare folders** to compare names, sizes and modification times at the current level. Matching metadata does not guarantee identical contents. |
| Ctrl+Shift+S | Add selected paths to the file shelf. Navigate to a destination and use **Shelf actions** to copy the collection. |
| Alt+S | Hide or show the shelf. Closing the window clears its list. |
| Ctrl+Shift+R | Check a batch of proposed names before applying a rename. |
| Ctrl+J | Check transfers and request cancellation. Already completed items can remain in the destination. |
| Ctrl+Shift+O | Browse the selected ZIP using Windows compressed folders. |
| Ctrl+Shift+E | Extract selected members of an open ZIP to a destination you choose. |

Choose **View > Workspaces and searches** to save a tab layout, a folder filter or a search. A workspace opens in a separate window. Opening a saved search reruns it in a new tab.

## Feedback

Search [existing issues](https://github.com/Tapoozz/Fern-Releases/issues) before filing a new one. Reports are public. Remove personal details, file paths and sensitive screenshots before posting.

This repository hosts downloads and feedback. Fern's application source is private.
