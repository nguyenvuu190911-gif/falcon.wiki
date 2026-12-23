# FALCON v6.5.6 — Official Documentation & User Guide

**FALCON** (`com.phongvu.videodownloader`, GNU GPL-3.0) is a fast, privacy-respecting on-device Android downloader powered natively by `yt-dlp`, `FFmpeg`, and 16-thread `Aria2c`.

## Official Links
- **Official Landing Page & Install Guide:** https://nguyenvuu190911-gif.github.io/falcon/
- **Support Developer (Link4M → APKPure, ~30s):** https://link4m.org/xLUjcm
- **Direct Official APKPure Download:** https://apkpure.com/p/com.phongvu.videodownloader
- **Backup Mirror (Link4M → Google Drive):** https://link4m.net/X4eO9
- **Source Code & Releases:** https://github.com/nguyenvuu190911-gif/falcon

---

## How to Install FALCON v6.5.6 (4-Step Link4M → APKPure Guide)
1. **Open Link4M:** Tap https://link4m.org/xLUjcm on your Android phone (or use the direct APKPure link above).
2. **Complete Quick Verification (~30s):** Follow the brief Link4M step and paste the confirmation code.
3. **Land on Official APKPure:** You are redirected directly to the verified FALCON v6.5.6 page on APKPure.
4. **Download & Install APK (136.5 MB):** Tap **Download APK**, allow installs from your browser if prompted, and launch FALCON.

---

## Dual-Audio (VI + EN) & KMPlayer / VLC Offline Setup
1. Paste a multi-language YouTube URL into FALCON.
2. Select your video resolution (**Max 4K**, **1080p**, or **720p**).
3. Under **Lồng tiếng (Dubbing)**, choose **Song ngữ VI + EN**, and under **Phụ đề (Subtitles)**, choose **Nhúng VI + EN**.
4. Tap **Tải xuống (Download)**. FALCON stream-copy muxes both audio tracks and soft subtitles into one file.
5. Open the saved video in **KMPlayer** or **VLC** on Android:
   - **KMPlayer:** Tap the **Audio** icon (or menu → *Audio Track*) to switch instantly between **English** and **Vietnamese (Tiếng Việt)**, and tap **Subtitle** to toggle VI/EN captions offline.
   - **VLC:** Tap the **Audio & Subtitles** speech-bubble icon at the bottom-left to select Audio Track 1/2 and Subtitle Track.

---

## FAQ
- **Why is the APK ~136.5 MB?** FALCON bundles native `yt-dlp`, `Python`, `FFmpeg`, and `Aria2c` binaries for both `arm64-v8a` and `armeabi-v7a` so 4K muxing runs 100% locally on your device.
- **Is Link4M mandatory?** No — Link4M (`https://link4m.org/xLUjcm`) helps keep FALCON 100% free and redirects to the exact same APKPure release; the direct APKPure link is always available.
- **Are Facebook/Instagram login cookies safe?** Yes. Optional 1-tap login stores session cookies strictly on-device (`CookiesManager.kt`) and never sends them to external servers.