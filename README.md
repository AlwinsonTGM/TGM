# TGM downloads

Download TGM for Android and Windows from the [latest release](https://github.com/AlwinsonTGM/TGM/releases/latest). This public repository hosts app downloads and optional theme files; the application source repositories are private.

## Android

Download **`TGM-Android-1.2.1.apk`** from the latest release and open it on your Android device (or let the built-in updater in **Settings → Help & About** install it). You may need to allow your browser or file manager to install apps. The APK is debug-signed; an existing installation can be updated in place only if it uses the same signing key.

### What's in Android 1.2.1 (Hotfix)

- **Minecraft Character Launcher Icon Restored:** Restored the character artwork adaptive icon (`tgm_launcher_photo.jpg` with `#A7C8D9` background) on `@mipmap/ic_launcher` / `@mipmap/ic_launcher_round` and unified all launcher aliases so home-screen shortcuts show the character icon again instead of the older red `TGM` icon from `1.2.0`.

### What's in Android 1.2.0

- **In-Place COR Photo Scanner:** Scan Certificate of Registration (COR) photos directly inside **Academic → Subjects** with automatic image downscaling/EXIF prep, real KLD COR schedule table parsing, duplicate merging, and live Calendar sync (no Chat redirect).
- **Real-Life Balance Check:** Enter your actual cash, bank, or e-wallet balance inside **Budget → Wallet** (or the Speed Dial FAB / Account row) to calculate and log the exact missed expense or income with a clear, non-vague summary.
- **Unified Settings (`Data & Sync`):** Combines Cloud Sync, Live storage info, Local index rebuild, Query cache clear, and Backup & Restore into one **Data & Sync** screen.
- **Leaner Default Workspaces:** Slimmed the default tablet left rail to the Core 7 (`Chat`, `Tasks`, `Calendar`, `Focus`, `Habits`, `Budget`, `Notes`) while keeping all 13 workspaces selectable in **Settings → Tablet tabs** and **More**. Streamlined Academic Suite to `Subjects`, `Scores`, and `Docs`, and removed unused Budget tools (`Food Pantry`, `Shopping List`, `Mascot Profile`, `Philippine Tax Calculator`).
- **Lighter Runtime:** Removed `onnxruntime-android`, Laya ONNX classifier, and dead System One vision stubs while keeping optional **LiteRT-LM** offline chat and **EmbeddingGemma 2** local search.

## Windows

Download **`TGM-1.1.8.exe`** from [`v1.1.8`](https://github.com/AlwinsonTGM/TGM/releases/tag/v1.1.8) and run it. Windows updates currently require downloading and running a newer installer.

## On-device AI (Android)

TGM Android does **not** bundle multi-gigabyte model weights inside the APK. Under **Settings → AI & Connections → On-device model library**, you can optionally import or manage:

- **LiteRT-LM Offline Chat Models** (e.g., Gemma 4 E2B `.litertlm`, with MediaTek MT6991 NPU dispatch support on compatible devices)
- **EmbeddingGemma 2** models for offline text and vision note search

Weights stay strictly in app-private external storage outside backups and Cloud Sync.
