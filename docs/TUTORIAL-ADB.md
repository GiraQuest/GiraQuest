# Step-by-Step Guide: Enable the ADB Quest Optimizer (No PC Needed)

> **You only need to pair ADB ONCE**, directly from your Meta Quest headset (no PC, no cables).  
> If you also enable **Disable adb authorization timeout** in Step 8, the authorization will not expire over time.  
> *(Note: the screenshots below show the Spanish Quest UI — each step lists the English label first and the screenshot label in parentheses where helpful.)*

---

## Step 1 — Open the Optimizer Setup Wizard
Open GiraQuest, go to the **Optimizer** tab (bottom navigation bar), and tap **Configure engine** *(«Configurar motor»)* in the top right.

![Step 1 — Open setup wizard](tutorial/01-abrir-asistente.jpg)

---

## Step 2 — Grant Floating Window & Open Settings
Inside the wizard you will see two initial steps:
1. If **Step 1** shows *Pending*, tap **Grant floating window** *(«Conceder ventana flotante»)* and allow **Display over other apps** for GiraQuest *(needed for the floating profile HUD and the floating pairing input box)*.
2. In **Step 2**, tap **Open pairing & Settings** *(«Abrir emparejamiento y Ajustes»)*.

![Step 2 — Floating window and Settings shortcut](tutorial/02-asistente-pasos-1-y-2.jpg)

---

## Step 3 — Enter Android Settings
If Meta Quest opens the *App info* page instead of going straight into Settings, simply tap **Open** *(«Abrir»)*.

![Step 3 — Tap Open](tutorial/03-pulsar-abrir-ajustes.jpg)

---

## Step 4 — Go to «About headset»
On the main Android Settings screen, scroll all the way down and tap **About headset** *(«Información sobre las gafas»)*.  
*(Notice **System** / «Sistema» right above it — you will return to tap it in Step 6).*

![Step 4 — Settings: About headset & System](tutorial/04-ajustes-info-y-sistema.jpg)

---

## Step 5 & 6 — Enable Developer Options
1. Scroll to the bottom of *About headset* and tap **Build number** *(«Número de compilación»)* **7 times in a row** until you see *"You are now a developer!"*.
2. Tap the **`←`** back arrow (top left) to return to Settings, then open **System** *(«Sistema»)*.

![Step 5 — Tap Build number 7 times](tutorial/05-numero-compilacion-7-veces.jpg)

---

## Step 7 — Open «Developer options»
Inside **System**, scroll down and tap **Developer options** *(«Opciones para desarrolladores»)*.

![Step 7 — System & Developer options](tutorial/06-sistema-opciones-desarrollador.jpg)

---

## Step 8 & 9 — Enable Wireless Debugging & Prevent Expiry
1. Turn on the **Wireless debugging** *(«Depuración inalámbrica»)* switch.
2. *(Recommended)* Turn on **Disable adb authorization timeout** *(«Inhabilitar tiempo de espera de autorización adb»)* so Quest won't revoke ADB authorization after reboots or several days.
3. Now tap directly **on the TEXT «Wireless debugging»** (not just the toggle) to open its sub-menu.

![Step 8 & 9 — Wireless debugging & ADB timeout](tutorial/07-depuracion-inalambrica-y-adb.jpg)

---

## Step 10 — Generate a Pairing Code
Inside the *Wireless debugging* menu, tap **Pair device with pairing code** *(«Emparejar dispositivo con código de sincronización»)*.

![Step 10 — Pair device with pairing code](tutorial/08-emparejar-con-codigo.jpg)

---

## Step 11 & 12 — Enter the 6-Digit Code in GiraQuest
1. **Do NOT close** the popup showing the 6-digit code (e.g. `454347`). Closing it invalidates the code.
   - **Pro tip:** if switching back to GiraQuest closes the code dialog, tap **Floating box** *(«Caja flotante»)* inside the GiraQuest wizard *before* opening Settings — this keeps a small floating input box over Settings so you can enter the code without leaving the screen.
2. Type the **6 digits** into **6-digit code** *(«Código 6 dígitos»)* and tap **Pair** *(«Emparejar»)*.

![Step 11 & 12 — Enter pairing code & pair](tutorial/09-introducir-codigo-y-emparejar.jpg)

---

## All Done! What You Can Do Next

<img src="images/mascot-help.png" alt="GiraQuest Help Mascot" width="180" align="right" />

- **Per-Game Profiles:** create custom profiles for Resolution, Hz, CPU, GPU, FFR, AppSW, DRS, and Edge Sharpening, with **4 quick slots (`#1`–`#4`)** per game.
- **Auto-Detection Outside GiraQuest:** enable the Accessibility Service inside the Optimizer tab so that launching any configured game — even from the standard Meta Quest home menu — automatically applies its profile, shows a **floating HUD overlay + voice cue**, and **resets properties when you exit the game**.
- **Troubleshooting:**
  - *"Local ADB disconnected" after rebooting the headset:* simply toggle **Wireless debugging** back on in *Developer options* (no need to re-pair with a code).
  - *Floating HUD doesn't appear over games:* verify that **Display over other apps** is granted to GiraQuest.
