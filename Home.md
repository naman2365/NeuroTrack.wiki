# Welcome to the NeuroFlow Wiki 🧠 ⚡

Welcome to the official user manual and technical documentation for **NeuroFlow — Cognitive Interleaver & AI Subject Mentor**.

---

## 📥 1. Installation & First Launch

### 💻 Windows Desktop (`.exe` — v1.2.0 Latest)

1. Download `NeuroFlow-Setup-v1.2.0.exe` from the [Latest Release](https://github.com/naman2365/NeuroFlow/releases/latest).
2. Double-click the Inno Setup installer.
   > **Note:** Because NeuroFlow is an independent open-source app, Windows Defender SmartScreen may show a blue prompt. Click **More info → Run anyway** to proceed.
3. Launch **NeuroFlow** from your Start Menu or Desktop shortcut.

### 📱 Android (`.apk` — v1.1.0)

> **Note:** `v1.2.0` is a Windows-focused desktop release. Android users should install **`v1.1.0`** while the major Android UI overhaul and native Focus Shield are being built for **`v2.0.0`**.

1. Download `NeuroFlow-v1.1.0-Android.apk` from the [Releases Page](https://github.com/naman2365/NeuroFlow/releases).
2. Tap the APK file on your phone and allow *Install from unknown sources* if prompted.

---

## 🎯 2. How to Use the Core Workflow

### Step 1: Personalize Your AI Mentor
Click the **Person/Profile icon** inside the **Groq Mentor & Planner** card and enter your current class, target exams (e.g., *JEE, SAT, Boards*), and preferred explanation style. Optionally, you can add your own Groq API key (`gsk_...`).

### Step 2: Run an Interleaved Study Block
1. Select your active subject chip at the top (or click **`+ Add`** to create a custom subject).
2. *(Windows v1.2.0)* Toggle **Strict Focus Shield: ON (30s Grace)** if you want automatic distraction tracking.
3. Click **Start Block**.
4. If you want NeuroFlow pinned in the corner while reading a PDF or watching a lecture on Windows, click the **Pin Mini HUD** icon in the top bar.
5. Whenever you catch yourself getting distracted, tap **`Memory Spill / Distraction`** to log the context switch—or let the Strict Focus Shield log it automatically.

### Step 3: Log Fatigue & Leave a 5-Word Breadcrumb
1. When your block ends (or when you click **Finish & Log Now**), rate your **Cognitive Fatigue Score (1–5)**.
2. Write a short **5-word breadcrumb** noting exactly where to start next (e.g., *"Finished Q14, start integration by parts"*).
3. Save the log. NeuroFlow automatically schedules your recovery break (`15m` or `25m`) and recommends your next block duration (`45m`, `75m`, or `90m`).

---

## 🛡️ 3. Strict Focus Shield & Windows 11 Fluent Mini-HUD *(v1.2.0)*

- **Continuous 30s Grace Buffer:** When Strict Focus Shield is active, leaving NeuroFlow for a non-study window starts a 30-second countdown—even while pinned in the Mini-HUD. Staying past 30s triggers a Windows alert chime, increments your **Memory Spills**, and enters a live red **`SPILL • 30s`** state until you return to studying.
- **Smart Study & YouTube Whitelist:** Using native Win32 FFI (`user32.dll`), NeuroFlow reads active window titles with zero browser extensions. It automatically pauses the shield (**`STUDY OK`**) when you are on study platforms (*Physics Wallah, Khan Academy, NCERT, GitHub, VS Code, Notion, PDFs*) or watching subject-relevant YouTube lectures, while still flagging **YouTube Shorts**, gaming, and social media.
- **Custom Allowed Sites:** Click the **tune (`⚙`)** icon next to the Strict Focus Shield chip to add your own comma-separated study keywords.
- **Windows 11 Fluent Mini-HUD:** Uses native DWM styling (`dwmapi.dll`) for rounded corners, subtle translucency, an edge-to-edge progress track, quick music controls, and smooth motion-blur timer transitions.

---

## 🎵 4. Audio Hub 2.0 *(v1.1.0 + v1.2.0)*

- **Local Audio Playlists:** Click **`Add Local Songs`** to queue `.mp3`, `.wav`, `.m4a`, `.flac`, `.ogg`, or `.aac` files. Windows playback runs on native **`media_kit` (`libmpv` FFI)** for smooth scrubbing, 10s skip, loop-one/auto-next, and volume control.
- **External Shortcuts:** Use the built-in **Spotify** and **YT Music** buttons—or click the **tune** icon on the audio card to save your own study playlist URLs.

---

## 🔐 5. Setting Up Cross-Device PIN Sync & Feedback

1. Click the **Cloud Sync** badge or sync icon in the top bar.
2. Enter a unique **Sync ID / Username** and a **Secret PIN / Password**, then click **Lock & Sync Now**.
3. Use the exact same Username and PIN on both Windows and Android to mirror your study logs via Cloudflare Edge KV.
4. Click the **`?` (Help & Feedback)** button in the top bar anytime to review the quick guide or submit bug reports and feature ideas straight to the Cloud Inbox.