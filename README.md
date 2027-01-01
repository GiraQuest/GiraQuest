![GiraQuest](giraquest-banner.png)

# GiraQuest

**Install apps and optimize performance on your Meta Quest 2, Quest 3, Quest 3S, and Quest Pro — completely standalone, no PC needed.**

> **[Download Latest Release (v0.1.54)](https://github.com/GiraQuest/GiraQuest/releases/latest)** · **[Step-by-Step ADB Setup Tutorial](#-quick-tutorial-enable-the-adb-optimizer-no-pc)**

---

## Trailer

[![Watch the GiraQuest trailer](https://img.youtube.com/vi/ca0cfp7k2qA/hqdefault.jpg)](https://youtube.com/shorts/ca0cfp7k2qA)

---

## ✨ What's New in v0.1.54

<img src="docs/images/mascot-fly.png" alt="GiraQuest Mascot" width="190" align="right" />

### 🎨 New Look, Logo & Mascot
- Fresh visual overhaul featuring **GiraQuest's brand-new logo, banner, and official VR mascot** across the app.

### ⚡ New Tab: Standalone Quest Optimizer (No PC Required)
Tune graphics, refresh rate, and performance per game directly inside your headset, with native presets for **Meta Quest 2, Meta Quest 3, Meta Quest 3S, and Meta Quest Pro**:
- **Per-Game Profiles with 4 Quick Slots (`#1`–`#4`):** save multiple presets per game (e.g., *Crisp Visuals*, *120 Hz Smooth*, *Battery Saver*) and switch them with one tap.
- **8 Tuning Settings with Built-in `? Guide`:**
  - **Res (Resolution):** scale eye-buffer rendering above or below native resolution.
  - **Hz (Refresh Rate):** force `72`, `80`, `90`, or `120 Hz`.
  - **CPU / GPU:** fine-tune processor and graphics clock levels.
  - **FFR (Fixed Foveated Rendering):** reduce peripheral rendering detail (`Off / Low / Med / High / Top` + Dynamic FFR) to boost frame rates.
  - **AppSW (Application SpaceWarp):** enable frame interpolation to double perceived smoothness in demanding games.
  - **DRS (Dynamic Resolution Scaling):** dynamically adjust resolution to prevent frame drops.
  - **Edge Sharpening:** sharpen image clarity (`Off / Normal / Quality`).
- **Smart Auto-Detection Inside & Outside GiraQuest:**
  - Launching a configured game *(either from GiraQuest or directly from the Meta Quest home library)* automatically applies its profile, displays a **floating heads-up notification** inside VR with active settings, and plays a **voice confirmation cue**.
  - Exiting/closing the game **automatically cleans up and resets properties** so other games and the Quest home UI are unaffected.
- **Global System Tweaks & Utilities:**
  - **OVR Metrics Tool** quick status check, launcher, and store shortcut.
  - Quick **Guardian pause** and **proximity sensor** toggles.
  - **Advanced Video Capture settings** (eye capture, resolution, FPS, and bitrate in Mbps).
  - **Built-in Wireless ADB Terminal & 1-Minute Pairing Wizard** directly on the headset.

---

## 📦 Core Features (All-in-One Installer & File Manager)

- **Install APKs directly on your Quest** (with confirmation dialog and free-space check)
- **Automatic OBB/data folder placement** (`Android/obb` and `Android/data`) — no PC, no cables
- **Built-in file explorer:** browse, copy, move, rename, and delete files
- **Download manager & native 7z extractor** with progress tracking and resume support
- **Installed apps manager** with origin badges, OBB status, uninstall, and **update detection**
- **Optional repositories (`NoRepo` clean build):** GiraQuest ships completely empty; you can optionally add your own repositories manually in *Library* or *Settings*
- **20 languages:** English, Spanish, Arabic, German, French, Hindi, Indonesian, Italian, Japanese, Korean, Dutch, Polish, Portuguese, Russian, Thai, Turkish, Ukrainian, Vietnamese, Chinese (Simplified), and Chinese (Traditional)

---

## 📲 Quick Install

1. Download **`GiraQuest-NoRepo-Optimizer-0.1.54.apk`** from the [Releases](https://github.com/GiraQuest/GiraQuest/releases/latest) page.
2. Install it on your Meta Quest *(Developer Mode required)*.
3. Open **GiraQuest** and grant the onboarding permissions (*All files access*, *Install unknown apps*, and *Notifications*).
4. *(Optional)* To use the **Quest Optimizer**, complete the 1-time wireless ADB pairing tutorial below.

---

## 🛠️ Quick Tutorial: Enable the ADB Optimizer (No PC)

> You only need to do this **once** on your headset. If you enable *Disable adb authorization timeout* in Step 8, the authorization will not expire.  
> *(Standalone guide also available at [`docs/TUTORIAL-ADB.md`](docs/TUTORIAL-ADB.md) — note that screenshots show the Spanish Quest UI, with English labels provided in each step.)*

### Step 1 — Open the Setup Wizard
Go to the **Optimizer** tab (bottom bar) and tap **Configure engine** *(«Configurar motor»)* in the top right.

![Step 1 — Open setup wizard](docs/tutorial/01-abrir-asistente.jpg)

---

### Step 2 — Floating Window & Settings Shortcut
1. If **Step 1** shows *Pending*, tap **Grant floating window** *(«Conceder ventana flotante»)* and allow **Display over other apps** for GiraQuest.
2. In **Step 2**, tap **Open pairing & Settings** *(«Abrir emparejamiento y Ajustes»)*.

![Step 2 — Steps 1 and 2 in the wizard](docs/tutorial/02-asistente-pasos-1-y-2.jpg)

---

### Step 3 — Enter Android Settings
If Quest opens *App info* first instead of Settings directly, tap **Open** *(«Abrir»)*.

![Step 3 — Tap Open](docs/tutorial/03-pulsar-abrir-ajustes.jpg)

---

### Step 4 — Go to «About headset»
Scroll to the bottom of Android Settings and tap **About headset** *(«Información sobre las gafas» — you'll return here in Step 6 to open **System** / «Sistema»)*.

![Step 4 — Settings: About headset & System](docs/tutorial/04-ajustes-info-y-sistema.jpg)

---

### Step 5 & 6 — Enable Developer Options
1. Scroll down and tap **Build number** *(«Número de compilación»)* **7 times in a row** until *"You are now a developer!"* appears.
2. Tap **`←`** (top left) to return to Settings, then open **System** *(«Sistema»)*.

![Step 5 — Tap Build number 7 times](docs/tutorial/05-numero-compilacion-7-veces.jpg)

---

### Step 7 — Open «Developer options»
Inside **System**, scroll down and tap **Developer options** *(«Opciones para desarrolladores»)*.

![Step 7 — System & Developer options](docs/tutorial/06-sistema-opciones-desarrollador.jpg)

---

### Step 8 & 9 — Enable Wireless Debugging & Prevent Expiry
1. Toggle on **Wireless debugging** *(«Depuración inalámbrica»)*.
2. *(Recommended)* Toggle on **Disable adb authorization timeout** *(«Inhabilitar tiempo de espera de autorización adb»)* so authorization survives reboots and days of inactivity.
3. Tap **on the TEXT «Wireless debugging»** (not just the switch) to open its sub-menu.

![Step 8 & 9 — Wireless debugging & ADB timeout](docs/tutorial/07-depuracion-inalambrica-y-adb.jpg)

---

### Step 10 — Generate a Pairing Code
Tap **Pair device with pairing code** *(«Emparejar dispositivo con código de sincronización»)*.

![Step 10 — Pair with pairing code](docs/tutorial/08-emparejar-con-codigo.jpg)

---

### Step 11 & 12 — Enter the 6-Digit Code in GiraQuest
1. **Keep the popup open** showing the 6-digit code (e.g., `454347`).  
   *(Tip: if switching back to GiraQuest closes the dialog, tap **Floating box** / «Caja flotante» inside the wizard before opening Settings to enter the code in a small overlay right over Settings).*
2. Enter the 6 digits into **6-digit code** *(«Código 6 dígitos»)* and tap **Pair** *(«Emparejar»)*.

![Step 11 & 12 — Enter code & pair](docs/tutorial/09-introducir-codigo-y-emparejar.jpg)

All set! You can now optimize any game, enable auto-detection with floating VR HUD notifications and voice cues, and manage Quest system tweaks without touching a PC.

---

## ❓ Quick Tips & Troubleshooting

<img src="docs/images/mascot-help.png" alt="GiraQuest Help Mascot" width="170" align="right" />

- **Floating HUD doesn't show over games:** make sure **Display over other apps** is granted (Step 2) and enable the **Accessibility Service** from the Optimizer tab.
- **ADB shows disconnected after rebooting the headset:** open *Settings → System → Developer options* and toggle **Wireless debugging** back on (no need to re-pair with a code).
- **Adding an optional repository:** go to *Library* or *Settings → Add repository* and paste your `repo.json` URL or compatible repository details.
- **Feedback & Bug Reports:** open an Issue at [GitHub Issues](https://github.com/GiraQuest/GiraQuest/issues).

---

## Free

GiraQuest is free. No payments, no ads, no account.

---

## Disclaimer

GiraQuest is a generic installation and optimization tool. It ships empty: no games, no content, no repositories included. Any repository you add is configured by you and is your responsibility. Only use content and sources you have the right to use, and respect copyright law in your country.
