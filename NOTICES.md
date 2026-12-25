# Distribution notes

Lumina Studio v0.2.0-beta.2 is a Windows x64 preview. The public repository distributes product information and a binary, not the development history. The application carries the MIT notice included in [Licenses](LICENSES.txt). The product name, press materials and third-party components are not relicensed by this document.

- [MediaPipe](https://github.com/google-ai-edge/mediapipe) Windows runtime 0.10.35 and the [Face Landmarker](https://huggingface.co/litert-community/MediaPipe-FaceLandmarker) model are included for local technical review. The [model file](https://huggingface.co/litert-community/MediaPipe-FaceLandmarker/blob/main/face_landmarker.task) has SHA-256 `64184e229b263107bc2b804c6625db1341ff2bb731874b0bcc2fe6544e0bc9ff`. Apache-2.0 notice and license are included.
- Runtime components include CPython, Pillow, pywebview, Python.NET and the PyInstaller bootloader. See [license texts and credits](LICENSES.txt). [Microsoft WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) is the desktop web engine. Microsoft runtime and SDK components remain subject to their applicable Microsoft terms.
- Geographic data includes [Natural Earth](https://www.naturalearthdata.com/) and the [world-atlas](https://github.com/topojson/world-atlas) land dataset. SQLite is public domain.
- The screen recording uses synthetic architecture scenes generated for this demonstration. No user photographs or real shoot catalogs are distributed. Lightroom and Photoshop are third-party products, not bundled. They are required only for the optional Adobe finishing workflow.

This preview is unsigned. Always check the digest on the release page. Keep backups of important work and test with copies.
