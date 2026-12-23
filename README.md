<p align="center">
  <img src="./Mono.jpg" alt="Monolyst Banner" width="100%" />
</p>

<h1 align="center">Monolyst</h1>

<p align="center">
  <strong>Android Game Performance Tuner, Handheld Landscape Mode, Real-Time In-Game Overlay, FPS Telemetry Studio & Privileged Utility</strong>
</p>

<p align="center">
  <strong>English</strong> | <a href="./README.id.md">Bahasa Indonesia</a>
</p>

<p align="center">
  <a href="https://github.com/v1slvffy/Monolyst/releases">
    <img src="https://img.shields.io/github/v/release/v1slvffy/Monolyst?include_prereleases&style=for-the-badge&label=Download" alt="Latest Release" />
  </a>
  <a href="https://t.me/f2payer">
    <img src="https://img.shields.io/badge/Telegram-t.me%2Ff2payer-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
  <a href="https://chat.whatsapp.com/G8u8GLk8FLRFLIHCijO7rq?s=cl&p=a&iam=2">
    <img src="https://img.shields.io/badge/WhatsApp-Community%20Group-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp Group" />
  </a>
  <img src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026%E2%80%9337)-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0+" />
</p>

---

## About Monolyst

**Monolyst** is an Android utility app for game performance tuning and advanced system management with a **Material 3 Expressive** interface. Designed to work across a wide range of device brands and Android ROMs (AOSP, Xiaomi HyperOS/MIUI, OPPO/Realme/OnePlus ColorOS, Vivo/iQOO OriginOS/FuntouchOS, Samsung One UI, Infinix/Tecno XOS/HiOS, and more) via **built-in Wireless ADB**, **Shizuku**, or **Root**.

> [!NOTE]
> This repository is dedicated to **official app releases (APK)**, user documentation, and bug reports (*Issues*).

---

## Key Features

### 1. Per-Game Tuning
- **Game Downscale & Target FPS** per game based on Android Game Mode / Game Intervention.
- **Cross-OEM Refresh Rate Lock** (60 / 90 / 120 / 144 Hz depending on display support).
- **ANGLE Graphics Mode** (*Default*, *Smooth*, *Pixel*) to adjust texture filtering & GPU load.
- **Minecraft Tuning Helper** & **App Info Inspector** (permission details, playtime, cache, force-stop).

### 2. Handheld Landscape Mode
- Full immersive landscape console view with **custom per-game banners** (supports images, GIFs, and MP4 videos).
- **Independent Dock & Library**, real-time battery & temperature telemetry panel, and a Quick Tuning Drawer right from the main stage.
- **System Performance Profiles** (*Powersave*, *Balance*, *Performance*) and **Multitasking / Memory Factor** controls.

### 3. Real-Time In-Game Overlay
- **Auto Overlay on Game**: automatically appears when you launch a game and hides when you return to the home screen.
- **Live Telemetry & FPS Pill**: monitor FPS, temperature, CPU/GPU load, RAM, battery, and network ping in real time with a customizable FPS Pill.
- **Floating Apps (VirtualDisplay)**: open other apps floating on top of your game without interrupting gameplay.
- **Gyro-to-Touch Injection**: convert gyroscope sensor input into touch input for games that do not natively support gyro.
- **Crosshair Overlay**, **Live Audio Slider** (synced with hardware volume buttons), **Local Music Player**, and **Quick Toggles** (Wi-Fi, Airplane Mode, DND, Screen Record, & Quick Resolution).

### 4. FPS Record Studio
- Real-time FPS and temperature recording directly from SurfaceFlinger.
- Interactive chart visualization (average FPS, **1% Low**, *frame time*, and CPU/GPU/Battery temperature charts).
- Export recording sessions to **JSON** and **CSV** formats for further analysis.

### 5. Universal Downscale
- Global screen resolution & DPI override with quick presets (`100%`, `75%`, `66%`, `50%`) or custom values.
- Includes **automatic shutdown & reboot protection** to prevent DPI from staying shrunk if the ROM resets the physical resolution on reboot.

### 6. System Utilities & QuickShell
- RAM & app cache cleaner, DEX compilation (`speed-profile`, etc.), HWUI Renderer settings (`skiagl`/`skiavk`), OpenGL ES / ANGLE driver, and Force 4x MSAA.
- **QuickShell**: privileged shell command console directly inside the app with real-time output and command presets.

---

## Requirements & Download

- **Android**: minimum **Android 8.0 (API 26)**; **built-in Wireless ADB** requires **Android 11+ (API 30)**.
- Download the official APK from the **[Releases](https://github.com/v1slvffy/Monolyst/releases)** page:
  - **Latest Release** (`org.monolyst`) — stable version for daily use.
  - **Pre-release / Beta** (`org.monolyst.beta`, named *Monolyst Beta*) — test build that can be installed side by side without affecting the stable version.

---

## How to Activate & Use

Monolyst can still be opened without privileged access (to view device info, game list, music player, and basic overlay), however **system tuning, downscale, FPS Record, Floating Apps VirtualDisplay, and QuickShell** require one of the following 3 access methods:

### Option A — Built-in Wireless ADB (Android 11+, No PC & No Root)
1. Enable **Developer Options** in your phone Settings (*About Phone → tap Build Number 7×*).
2. Connect your phone to **Wi-Fi**, then go to **Developer Options → Wireless Debugging** and turn it on.
3. Open **Monolyst → Privilege Hub → Wireless ADB**, then select **Pairing**.
4. In the *Wireless Debugging* menu, tap **Pair device with pairing code**.
5. Enter the **6-digit code** into the Monolyst notification/form. Once connected, Monolyst is ready to use.
6. *(Optional)* Enable **Start on Boot** and **Watchdog** in settings so the connection automatically recovers after reboot or when Wi-Fi reconnects.

### Option B — Shizuku (Android 8+, No Root)
1. Install and run the **Shizuku** app until its status is *Running*.
2. Open **Monolyst → Privilege Hub → Shizuku → Grant Permission**.
3. The status will automatically change to **Shizuku Active**.

### Option C — Root (`su`)
1. Make sure your device is rooted (Magisk / KernelSU / APatch).
2. Open **Monolyst → Privilege Hub → Root**, then approve the Superuser permission request.
3. Root mode will activate automatically with additional safe kernel tuning support.

### Recommended Additional Permissions
- **Display over other apps** — required for In-Game Overlay, FPS Pill, Crosshair, and Floating Apps.
- **Usage Access** — needed so **Auto Overlay on Game** can detect the game currently open.
- **Notifications & Ignore Battery Optimization** — so the Overlay, Watchdog, and FPS recording services are not forcibly killed by the system.

---

## Is Monolyst Safe?

### System Security & Privacy
- **100% Offline, No Ads, No Trackers**: Monolyst does not collect personal data, does not display ads, and does not send telemetry to any server.
- **Full Privilege Access Control**: You can disable all Monolyst privilege access anytime with a single toggle in **Settings**.

### Note on Online Games & Anti-Cheat
> [!WARNING]
> Monolyst is **not a cheat** — it does not modify game APK/OBB files and does not read/inject game memory.  
> However, some competitive games have anti-cheat systems that are sensitive to:
> - **Active Wireless / USB Debugging**,
> - **Third-party overlays**, or
> - **Gyro-to-Touch Injection** (system touch input injection).
>
> Use features wisely according to each game's *Terms of Service*. Any risk from use in online games is entirely the user's responsibility.

---

## Community & Support

- **WhatsApp Group**: [Join WhatsApp Group](https://chat.whatsapp.com/G8u8GLk8FLRFLIHCijO7rq?s=cl&p=a&iam=2)
- **Telegram**: [t.me/f2payer](https://t.me/f2payer)
- **Bug Reports & Feature Suggestions**: open a new ticket in the **[Issues](https://github.com/v1slvffy/Monolyst/issues)** tab (include your phone model, Android version, Monolyst version, and steps to reproduce the bug).
