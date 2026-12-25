# Lumina Studio

**An agent-native photo desk for Windows.** Give the agent a brief. See how it narrows the shoot. Make the final picks yourself.

[Download for Windows x64](https://github.com/vemodalen-x/vemo-photo-studio/releases/download/v0.2.0-beta.1/Lumina.exe) · [Watch the demo (MP4)](https://github.com/vemodalen-x/vemo-photo-studio/releases/download/v0.2.0-beta.1/Lumina-Studio-Demo.mp4) · [中文介绍](README.zh-CN.md) · [Press kit](PRESS.md)

![Lumina Studio: Brief the agent. Keep the final say. Synthetic coastal architecture.](media/cover.png)

**v0.2.0-beta.1 · Unsigned preview.** Requires Windows x64 and Microsoft Edge WebView2 Runtime. [Release notes and checksums](https://github.com/vemodalen-x/vemo-photo-studio/releases/tag/v0.2.0-beta.1). This is a product showcase and binary distribution, not a source repository.

## See a real decision loop

> Select 6 horizontal photos in chronological order, avoid overexposed frames.
>
> Keep 4 photos.

![Recording of the packaged app selecting six photos, narrowing to four, resuming visual review and saving a three-photo portfolio](media/workflow.gif)

The recording uses the packaged app's local interface in Chromium, with bilingual captions and a pointer overlay. All nine images and names are fictional. The agent proposes six, then narrows the draft to four. The demonstration marks three as picks and one for comparison. Only **Apply picks to draft** updates the selection. This demonstrates the workflow, not photographic accuracy.

## What makes it agent-native?

| Your brief | Agent action | Your control |
| --- | --- | --- |
| “Review the whole shoot” | Opens folder setup, then checks batches for focus, exposure and possible blinks. | Confirm scope. Pause, resume and inspect failed reads. |
| “Select 6 horizontal photos” | Filters the current source, reviews candidates and sequences a draft. | Inspect each step and count. Refine the draft or change the source. |
| “Keep 4 photos” | Refines the current picks, without silently searching the rest of the library. | Review full frames, keep alternatives, apply decisions and undo. |
| Prepare a portfolio | Organizes a working sequence. | Reorder, save locally and explicitly export numbered JPEG proofs. |

![Agent trace and candidate strip on a fictional architecture shoot](media/agent.png)

## First session

1. Download **Lumina.exe** and the [SHA-256 file](https://github.com/vemodalen-x/vemo-photo-studio/releases/download/v0.2.0-beta.1/Lumina-0.2.0-beta.1-sha256.txt). Compare the hash before opening. Windows may warn because this beta is unsigned.
2. Start with a small folder of copies. In **Photo desk**, choose **Import folder**, choose your source and run the sample brief above. No account or model download is required for this flow.
3. Choose **Review picks**. A decision is saved only when you pick, compare or pass. Reopening the same ordered list resumes the checkpoint. Save the portfolio to keep its order.

```powershell
Get-FileHash -Algorithm SHA256 .\Lumina.exe
```

## Scope of this preview

- **Local first:** Studio uses on-device rules and technical analysis. It does not bundle Qwen or a general-purpose visual language model. GPU acceleration is optional. Local processing is not a guarantee of zero OS or third-party network traffic.
- **Two kinds of progress:** whole-shoot processing is not a human decision. One interactive turn uses up to 72 candidates, with a target of 1–48. Use the separate full-folder job for larger shoots.
- **Review, not final retouching:** large previews may use camera-embedded JPEGs. Unavailable frames can be deferred. A proof ZIP is not a retouched delivery. No automatic Lightroom, Photoshop or publishing step.
- **Private by default:** do not post client photos, filenames, locations, databases, logs or personal screenshots in public issues. [Send feedback](https://github.com/vemodalen-x/vemo-photo-studio/issues) with a synthetic example and the failed step.

[Notices and component licenses](NOTICES.md) · [Product media](PRESS.md)
