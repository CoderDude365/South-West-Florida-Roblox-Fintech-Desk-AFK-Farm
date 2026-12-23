# FinTech Desk — Southwest Florida Roblox AFK FinTech Farm

**Version 2.1.3 · Publish** — external FinTech desk automation and an in-game earnings tracker for Southwest Florida (SWFL) on Roblox.

Looking for a Southwest Florida AFK money farm or a FinTech macro similar to TinyTask? FinTech Desk provides screen-based task assistance, local AI question recognition, and a session dashboard that tracks detected working payouts, task rewards and rank changes. Designed for FinTech workstations with automatic screen-region calibration; use automation only where authorized.

**External automation — no Roblox process injection.** FinTech Desk runs as a separate application outside Roblox. It reads visible screen content using OCR and sends keyboard and mouse input through Windows, similar to a desktop macro tool such as TinyTask. Unlike a fixed recorded macro, FinTech Desk can recognize on-screen prompts and track session earnings. It does not inject code into Roblox, read or modify Roblox process memory, or alter game files. External operation does not guarantee compliance with Roblox or game rules; use only where automation is authorized.

![FinTech Desk dashboard with illustrative working and task payouts and a smoothed earnings chart](docs/assets/dashboard-preview.png)

FinTech Desk combines local screen recognition, desk-task assistance and in-game session tracking in a compact dashboard. It is an independent, third-party utility, not an official Roblox or Southwest Florida product.

**Use only where automated input is authorized.** Keep the program in Preview mode if you are unsure whether automation is allowed. The example earnings above are simulated; actual results and uninterrupted operation are not guaranteed.

[Download](#download) · [Features](#features) · [Installation](#installation) · [Calibration](#calibration) · [FAQ](#frequently-asked-questions) · [Updates](#updates) · [Troubleshooting](#troubleshooting)

## Download

Open the **Releases** tab on this repository and select the latest supported version.

### New users — one-click installation

Download **`FinTechDesk-v2.1.3-Setup.exe`** under Assets (or the `Setup.cmd` installer if the publisher's Windows executable compiler was unavailable). Open the file, confirm setup and wait for FinTech Desk to launch. No manual ZIP extraction, separate Python installation, OCR setup, or Ollama model commands are needed on a supported Windows PC.

The installer contains FinTech Desk itself. If needed, it retrieves Python, Tesseract OCR and Ollama through Windows Package Manager and downloads the local Qwen model. First setup needs internet access and may take several minutes; review Windows administrator, installer or license prompts if shown. The installer is unsigned unless the publisher signs it; only run a file from this trusted repository.

**Already using FinTech Desk?** Download the corresponding `FinTechDesk-v2.1.3-Publish.zip` for the existing manual updater. Do not download GitHub's automatically generated source-code archive.

### Why does Windows say “Windows protected your PC”?

FinTech Desk is an independent application distributed through GitHub rather than the Microsoft Store. The setup file is not digitally code-signed by a verified publisher, so Microsoft Defender SmartScreen may identify it as an unrecognized application. New or infrequently downloaded files can trigger this reputation-based warning. This is **not, by itself, a virus detection or a guarantee that a file is safe**.

FinTech Desk uses screen capture, OCR, and normal Windows mouse and keyboard input. It also installs the required dependencies via Windows Package Manager and downloads the local AI model. The application does not inject into Roblox or modify its game files.

Before running any downloaded installer:

- Download it directly from this repository's official Releases page, not an unofficial mirror or a message attachment.
- Keep Microsoft Defender and SmartScreen enabled. Scan downloaded files with Windows Security.
- If a SHA-256 checksum is published in the release assets, compare it with your downloaded installer. A matching checksum verifies that the file matches the published asset; it does not independently prove that the software is safe.
- If Windows reports a specific threat, malware detection, or potentially unwanted application, **do not run it**. Report the exact warning to the publisher for investigation. Do not disable antivirus or add an exclusion to install it.

Read Microsoft's explanation of [SmartScreen application reputation](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation) and [protection from unwanted software](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/protect-your-pc-from-unwanted-software).

## Features

- **Fast answer engine (new in v2.1.3):** 17 built-in question families, improved translucent-popup OCR, quicker verified popup confirmation, and local AI only for unfamiliar questions.
- **One-click setup (v2.1.1):** automatically provisions missing dependencies and creates a desktop shortcut.
- **FinTech desk task assistance:** recognize supported calls, emails and workstation prompts using on-screen OCR and optional local AI.
- **Desk-only workflow:** designed to handle computer-based tasks and decline recognized requests that require leaving the workstation.
- **Earnings dashboard:** actual observed work and task payouts, current rank, and a smoothed interactive session chart. No wage-rate or bank-balance scanning for income.
- **Promotion markers:** gold chart dots highlight detected rank changes for review.
- **Automatic calibration (new in v2.1.1):** detects the focused Roblox window, scales preset search regions to the game client, and finds the moving purple dialogue panel. Manual calibration remains available for unusual layouts.
- **External Windows app:** ordinary keyboard and mouse automation, with no Roblox process injection or game-file modification.
- **Manual software updates:** download supported releases from GitHub and preserve your saved settings.

### Response speed

The v2.1.3 decision engine matches familiar questions locally rather than waiting for Ollama, including copy/paste, cut, undo/redo, save, select all, window-switching and other recognized shortcuts. A freshly verified popup may reuse its previous OCR results when geometry and the visible text match; changed text is read again. Rank recognition yields to the question worker; payout recognition continues separately. The physical-errand refusal and visible-button checks remain active.

Keep the default local AI model available for unfamiliar questions. Actual end-to-end response time depends on the PC, screen recognition, game UI, and model inference. No guaranteed time or accuracy is claimed.

## Requirements

- Windows 10 or 11, **64-bit x64**, with Microsoft App Installer / Windows Package Manager (`winget`) available.
- Internet access for first-time dependency downloads, the AI model, and the public version check.
- Several GB of free storage for Ollama, the model, Python, OCR and local packages. The small Qwen model alone is approximately 398 MB; actual total download and installed size vary.
- Roblox running on the primary display. No AI subscription or API key is required.

The installer checks for existing supported Python 3.11/3.12, Tesseract with English data and Ollama before installing anything. A dedicated GPU is not explicitly required; local model speed depends on the PC. No benchmarked minimum RAM or GPU specification is claimed.

## Installation

1. Download the **Setup** installer from the Releases tab.
2. Open it, review the install location and confirm setup. Accept ordinary Windows or third-party prompts as appropriate.
3. Wait for automatic installation and model preparation. The dashboard opens after setup completes.
4. For subsequent sessions, open the **FinTech Desk** desktop shortcut. Installed software and the downloaded model are reused.
5. Sit at a FinTech desk, focus Roblox, and press **F9** in Preview mode. Automatic calibration is enabled by default. Verify recognition before enabling real inputs.

If you already downloaded the release ZIP instead, extract the whole ZIP and double-click **Launch.bat**. It runs the same preparation routine, so separate setup commands are normally unnecessary.

### If automatic installation is unavailable

If Windows Package Manager is missing, install or update **App Installer** from Microsoft Store. If you prefer to manage dependencies yourself, use the official [Python](https://www.python.org/downloads/windows/), [Tesseract OCR](https://tesseract-ocr.github.io/tessdoc/Installation.html), and [Ollama](https://ollama.com/download) installers. Open the desktop shortcut or Launch.bat again after completing installation. The default local AI model is `qwen2.5:0.5b`.

## Calibration

### Automatic calibration — new in v2.1.1

**No manual region selection is required for normal setup.** FinTech Desk automatically locates the focused Roblox client window, scales the five color-coded reference regions to that window, and searches for the moving purple question panel inside the game.

1. Open Roblox on your **primary monitor**, maximize the window, and sit at any FinTech workstation.
2. Keep the dashboard away from the game HUD and question popup.
3. Focus Roblox and press **F9** in Preview mode. Check that the app recognizes calls, emails, rank and actual payout banners. Enable real input only where authorized and after verifying recognition.

The search rectangles follow changes in the game client size and position on the primary display. The wide dialogue area allows questions and answer choices to shift within the panel; the app also searches the client for the purple popup itself. Different camera angles and UI scales can still require adjustments. Nonstandard layouts, partial/off-screen windows, or game updates may prevent recognition. Auto mode waits when it cannot validate the game window.

### Color-coded calibration reference

![In-game screen with gold dialog search area, red E-hold workstation prompt region, light blue payout notification, purple rank badge, and green wage rate badge](docs/assets/calibration-regions.png)

The four active regions below use the layout reference for auto calibration. The green rectangle is shown for context only and is no longer used for income. The exact pixels are scaled to each player's game window, and the automatic search regions include margins around the targets.

| Color | Region in Settings | What it detects |
| --- | --- | --- |
| 🟨 **Gold** | **Dialog** | Broad search area for call/email question, header, all 2–3 answers and timer. The actual purple panel is detected dynamically. |
| 🟥 **Red** | **Workstation** | E-hold interaction prompt, such as Answer Call, Open Email, and the current task step. |
| 🟦 **Light blue** | **Payout banners** | The top earned-cash notifications, including task cash and regular wage payments. |
| 🟪 **Purple** | **Rank badge** | The current job title, such as INTERN. |
| 🟩 **Green** | Not used in v2.1.3 | The previous wage-rate badge is no longer scanned. Neither is the bank balance. |

The screenshot has been anonymized: the avatar was removed, and the rank, wage, payout example and displayed balance were replaced with illustrative values. They do not represent actual earnings.

### Manual fallback (only if needed)

FinTech Desk is designed for different workstation layouts, not a single specific desk. If your desk, camera, HUD scale or resolution differs too much from the reference, press **F8**, open **Settings**, and uncheck **Auto-calibrate screen regions (recommended)**. Select the four active rectangles using the diagram above, keeping the complete popup inside the gold region and the other regions around their corresponding HUD labels. Save Settings and test in Preview again.

Dialog and Workstation are required in manual mode; the other two are optional but recommended for reliable income and rank tracking. Previously saved regions are preserved even while using automatic mode. To return to auto, check the auto-calibration option and save.

## Controls

| Control | Action |
| --- | --- |
| **F9 / Start** | Begin a session. Start in Preview mode to verify recognition. |
| **F8 / Stop** | Stop the session. |
| **F10** | Save a local screenshot for diagnosis while the game is focused. |
| **Wages / All** | Switch the earnings chart between recorded working payouts and combined income. |
| **View** | Open the expanded chart. Hover over a gold marker to inspect a detected rank change. |
| **Opacity / Compact** | Adjust the dashboard's transparency or use the compact layout. |

Keep the game in focus. FinTech Desk pauses gameplay input when focus is lost. Moving the mouse to the upper-left corner of the screen is also an emergency input failsafe.

### Understanding the dashboard

- **Current rank** — the most recent stable rank recognized from the HUD.
- **Last work pay** — the most recent observed working payout.
- **Wages** — observed payments for working during the session.
- **Task cash** — detected rewards for completed tasks.
- **Session income** — observed working payouts plus observed task cash.
- **Tracked total** — accumulated income recorded by the utility, not necessarily your game's bank balance.
- **Gold chart markers** — detected rank changes, including promotions; the first recognized rank has no change marker.

Only the visible top `Earned $...` notifications count toward income. Identical visible banners are deduplicated, while newly appearing banners can count again after a confirmed absence. The first visible notifications at session start are treated as a baseline, and missed notifications are not estimated. Chart smoothing changes presentation only; totals remain recorded amounts. Session pace is a derived hourly rate, not earned cash. Screen recognition can miss or misread notifications, so the total is not an authoritative game transaction ledger. Old estimated or ambiguous wage rows are excluded from tracked totals; the original CSV is preserved.

## Updates

When the publisher announces a patch:

1. Download the new release ZIP from the repository's **Releases** tab. Leave it zipped.
2. Stop any session and close FinTech Desk.
3. Run **`Apply Update.bat`** from your existing installation.
4. Drag the new ZIP into the console window (or paste its path), then confirm the version.
5. Open Launch to use the updated version; first-run preparation checks for missing or changed dependencies.

Updates are **manual**. The configured public app checks the publisher's online version policy. If your version is no longer supported, it will block new sessions and stop an active one; download the required release to continue. Updates preserve saved settings and local earnings history and back up previous program files. On upgrading from v2.1, automatic calibration is enabled by default, and your existing manual rectangles remain saved. Only install releases you trust.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Python not found / setup cannot start | Check that Windows Package Manager is available. Allow Python installation, then reopen the desktop shortcut or Launch.bat. Alternatively install Python 3.12/3.11 x64 from python.org. |
| Tesseract not found | Allow automatic installation to finish, then retry Launch. If needed, install Tesseract with English data manually and configure the executable in Settings. The usual location is `C:\Program Files\Tesseract-OCR\tesseract.exe`. |
| Ollama unavailable | Reopen Launch after allowing Ollama installation. Setup checks the loopback service and pulls the model only when missing. If needed, open Ollama from Start and retry. |
| Dialog or E prompt not recognized | Make sure the full game window is visible on the primary monitor and the dashboard does not cover the target. Try maximizing Roblox; if needed, disable auto-calibration and use the manual fallback. |
| Missing task cash or incorrect rank/wages | Check that the HUD and notifications are unobscured. If recognition still fails, use the manual fallback for the payout banners and rank badge. Some missed notifications cannot be recovered. |
| Version verification unavailable | Check your internet connection and the current release announcement. |
| Unexpected input | Press F8 and review the calibration and activity log. |

For bugs, use the repository's **Issues** tab if enabled, or contact the publisher. Include the app version, Windows version, what happened, and reproduction steps. Review diagnostic excerpts and screenshots before sharing; do not upload credentials, private screenshots, full logs or your personal settings.

## Frequently asked questions

**Does FinTech Desk work at different Southwest Florida FinTech desks?**

Yes, it is designed for different workstation layouts. v2.1.1 automatically scales its reference regions to the game window. Verify recognition in Preview; if a particular desk or camera angle is not recognized, use the optional manual calibration controls. Not every desk, resolution or game update has been independently tested.

**Is FinTech Desk a TinyTask alternative?**

Both use external desktop input automation. FinTech Desk additionally reads on-screen prompts with OCR, can use a local AI model for supported questions, and tracks in-game earnings and rank. It does not require editing Roblox game files or injecting code into the Roblox process.

**Does this generate free money or modify my Roblox account?**

No. It does not alter balances, grant currency, access your Roblox credentials or provide a guaranteed earnings rate. It records visible notifications for working and completing tasks; it does not extrapolate wages from the displayed rate. The sample earnings and anonymized bank balance in the screenshots are illustrative only.

**Can I leave it unattended?**

Preview mode lets you test recognition without gameplay input. If you are permitted to enable input automation, monitor its behavior and stop it immediately if recognition or actions are incorrect. Do not assume that it can run without interruption or that AFK automation is permitted by the game.

**Where can I get the latest version of FinTech Desk?**

Use the Releases tab on this repository and download the current supported release archive. The version shown in this guide is v2.1.3 (Publish). Read release notes before applying an update.

## Privacy

FinTech Desk uses local screen recognition and, when needed, sends recognized text to a local Ollama endpoint. Configured public releases retrieve a small public version policy from GitHub. First-run setup downloads missing dependencies and the local model; the Ollama service may remain running in the background for subsequent launches. The utility is not affiliated with Roblox or the game developer and does not guarantee earnings, accurate OCR, uninterrupted operation, or compliance with platform rules.
