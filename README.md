# Lumina Studio

**An agent-native photo desk for Windows.** Give the agent a brief. See how it narrows the shoot. Make the final picks yourself.

[Download for Windows x64](https://github.com/vemodalen-x/vemo-photo-studio/releases/download/v0.2.0-beta.2/Lumina.exe) · [Watch the demo (MP4)](https://github.com/vemodalen-x/vemo-photo-studio/releases/download/v0.2.0-beta.2/Lumina-Studio-Demo.mp4) · [中文介绍](README.zh-CN.md) · [Press kit](PRESS.md)

![Lumina Studio: Brief the agent. Keep the final say. Synthetic coastal architecture.](media/cover.png)

**v0.2.0-beta.2 · Unsigned preview.** Requires Windows x64 and Microsoft Edge WebView2 Runtime. [Release notes and checksums](https://github.com/vemodalen-x/vemo-photo-studio/releases/tag/v0.2.0-beta.2). This is a product showcase and binary distribution, not a source repository.

## See a real decision loop

> Select 6 horizontal photos in chronological order, avoid overexposed frames.
>
> Keep 4 photos.

![Recording of the packaged app selecting six photos, narrowing to four, resuming visual review and saving a three-photo portfolio](media/workflow.gif)

The selection demo (beta 1) uses the packaged app's local interface in Chromium, with bilingual captions and a pointer overlay. All nine images and names are fictional. The agent proposes six, then narrows the draft to four. The demonstration marks three as picks and one for comparison. Only **Apply picks to draft** updates the selection. This demonstrates the workflow, not photographic accuracy.

## What makes it agent-native?

| Your brief | Agent action | Your control |
| --- | --- | --- |
| “Review the whole shoot” | Opens folder setup, then checks batches for focus, exposure and possible blinks. | Confirm scope. Pause, resume and inspect failed reads. |
| “Select 6 horizontal photos” | Filters the current source, reviews candidates and sequences a draft. | Inspect each step and count. Refine the draft or change the source. |
| “Keep 4 photos” | Refines the current picks, without silently searching the rest of the library. | Review full frames, keep alternatives, apply decisions and undo. |
| Prepare a portfolio | Organizes a working sequence. | Reorder, save locally and explicitly export numbered JPEG proofs. |

![Agent trace and candidate strip on a fictional architecture shoot](media/agent.png)

## From picks to a local delivery

![Setting up the Adobe job on three synthetic photos in beta 2](media/finish.png)

1. After review, say **Retouch my picks** in the follow-up, or open **Edit portfolio**. Check the order, save, choose **Adobe finish**, then confirm the local copies. Choose Natural, Soft portrait or Architecture.
2. Copy the job path. In **Lightroom Classic**, create a new catalog named **Lumina** inside this folder (`Lumina/Lumina.lrcat`). Add the generated `Lumina.lrplugin` in Plug-in Manager. Choose **File → Plug-in Extras → Lumina** with the matching job ID. Wait for 16-bit TIFFs.
3. In **Photoshop**, select **File → Scripts → Browse** and run this job's `Finish.jsx`. Return to the saved portfolio, check returns and approve each final. **Create local delivery ZIP** writes numbered JPEGs in the job folder, each at most 20 MB. Share only that ZIP.
4. Reopening the same revision resumes review. Move any incomplete output and its receipt aside before retrying. An updated portfolio starts a separate job. Remove the task plug-in in Lightroom after use.

Use a trusted local folder with sync disabled. Copies contain metadata and work files persist on disk. Keep originals connected. The workflow applies tonal development and curves, not detailed skin cleanup or object removal. It starts from the selected source files, not prior Lumina edits or sidecars. Tested with synthetic JPEGs in Lightroom Classic 16 and Photoshop 28 on Windows. RAW support depends on Adobe and was not tested in this release.

## First session

1. Download **Lumina.exe** and the [SHA-256 file](https://github.com/vemodalen-x/vemo-photo-studio/releases/download/v0.2.0-beta.2/Lumina-0.2.0-beta.2-sha256.txt). Compare the hash before opening. Windows may warn because this beta is unsigned.
2. Start with a small folder of copies. In **Photo desk**, choose **Import folder**, choose your source and run the sample brief above. No account or model download is required for this flow.
3. Choose **Review picks**. A decision is saved only when you pick, compare or pass. Reopening the same ordered list resumes the checkpoint. Save the portfolio to keep its order.

```powershell
Get-FileHash -Algorithm SHA256 .\Lumina.exe
```

## Scope of this preview

- **Local first:** Studio uses on-device rules and technical analysis. It does not bundle Qwen or a general-purpose visual language model. GPU acceleration is optional. Local processing is not a guarantee of zero OS or third-party network traffic.
- **Two kinds of progress:** whole-shoot processing is not a human decision. One interactive turn uses up to 72 candidates, with a target of 1–48. Use the separate full-folder job for larger shoots.
- **Review, not final retouching:** large previews may use camera-embedded JPEGs. Unavailable frames can be deferred. A proof ZIP is not a retouched delivery. Adobe finishing is a separate, manually initiated workflow. No automatic publishing.
- **Private by default:** do not post client photos, filenames, locations, databases, logs or personal screenshots in public issues. [Send feedback](https://github.com/vemodalen-x/vemo-photo-studio/issues) with a synthetic example and the failed step.

[Notices and component licenses](NOTICES.md) · [Product media](PRESS.md)
