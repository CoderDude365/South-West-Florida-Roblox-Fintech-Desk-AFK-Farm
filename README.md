# FinTech Desk

**Version 2.1 · Publish** — an external Windows desktop utility for the FinTech workstation in Southwest Florida on Roblox.

**External automation — no Roblox process injection.** FinTech Desk runs as a separate application outside Roblox. It reads visible screen content using OCR and sends keyboard and mouse input through Windows, similar to a desktop macro tool such as TinyTask. Unlike a fixed recorded macro, FinTech Desk can recognize on-screen prompts and track session earnings. It does not inject code into Roblox, read or modify Roblox process memory, or alter game files. External operation does not guarantee compliance with Roblox or game rules; use only where automation is authorized.

![FinTech Desk dashboard and expanded earnings chart with sample earnings and glowing rank-change markers](docs/assets/dashboard-preview.png)

FinTech Desk combines local screen recognition, desk-task assistance and in-game session tracking in a compact dashboard. It is an independent, third-party utility, not an official Roblox or Southwest Florida product.

**Use only where automated input is authorized.** Keep the program in Preview mode if you are unsure whether automation is allowed. The example earnings above are simulated; actual results and uninterrupted operation are not guaranteed.

[Requirements](#requirements) · [Installation](#installation) · [Calibration](#calibration) · [Controls](#controls) · [Updates](#updates) · [Troubleshooting](#troubleshooting)

## Download

Open the **Releases** tab on this GitHub repository. Download the newest FinTech Desk release ZIP under **Assets** (not GitHub's automatically generated source-code archive). Extract the entire ZIP before running anything.

## Requirements

Install these once on the Windows PC where Roblox runs.

| Requirement | What it does |
| --- | --- |
| Windows 10/11 PC | Runs the desktop utility and Roblox. Use the primary monitor in a fixed-size game window. |
| [Python 3.12 or 3.11 for Windows](https://www.python.org/downloads/windows/) | Runs FinTech Desk. Include the Python launcher (`py`) when installing. |
| [Tesseract OCR for Windows](https://tesseract-ocr.github.io/tessdoc/Installation.html) | Reads on-screen questions, task prompts, wages and rank. Install English language data. |
| [Ollama for Windows](https://ollama.com/download) | Runs the optional local AI fallback for questions. |
| Local model: `qwen2.5:0.5b` | The default small AI model. Setup can download it for you. |
| Internet connection | Required to download dependencies and verify the current supported app version. AI answers use local Ollama, not an online AI account. |

A dedicated graphics card is not explicitly required by FinTech Desk; local AI response speed depends on your hardware. No benchmarked minimum RAM or GPU specification is claimed.

## Installation

1. Download the release ZIP and extract it to a normal folder (such as `Documents\FinTechDesk`).
2. Install **Python 3.12 or 3.11** with the Windows launcher, **Tesseract OCR** with English data, and **Ollama**.
3. Open Ollama and leave it running.
4. Open your extracted FinTech Desk folder. Double-click **`Setup.bat`**. This installs the Python dependencies into the program's local virtual environment and runs a self-test.
5. When asked to download or verify the default AI model, press **Y**. If the prompt fails, open Command Prompt and run:

   ```bat
   ollama pull qwen2.5:0.5b
   ```

6. Run **`Launch.bat`**. The dashboard starts in Preview mode.
7. Set up the five screen regions below before starting a session.

## Calibration

Open Roblox, sit at the FinTech workstation, and keep the camera and window size fixed. Position FinTech Desk where it will not cover the game's prompts or top HUD. Open **Settings**, select each region, and drag a rectangle around the corresponding target. Capture your own screen, not these example images.

### 1–2. Dialog and workstation

![Pink rectangle around a complete email dialog and green rectangle around the E interaction plus Current Task Step](docs/assets/calibration-dialog-workstation.png)

### 3–5. Income, rank and wages

![Gold rectangle around stacked payout notices, purple rectangle around the INTERN rank text, and cyan rectangle around the $160/30s wage rate badge](docs/assets/calibration-income-rank-wages.png)

| Region in Settings | What to select |
| --- | --- |
| **Dialog** (pink) | The whole question panel, including the sender, question, all 2–3 answers and timer. Allow space for different prompt sizes. |
| **Workstation** (green) | The E-hold action and Current Task Step, together in one rectangle where feasible. Ensure the action text is readable. |
| **Task payout banner** (gold) | The entire area where top cash notices appear. Include stacked lines when possible. The "for completing a task" notice is tracked as task cash; wages are handled separately. |
| **Rank badge** (purple) | Current position label, e.g. INTERN; leave room for longer titles. Avoid the adjacent wage rate and other text. |
| **Wage rate** (cyan) | The blue rate badge, e.g. $160/30s, including the currency amount and time interval. Do not select the bank balance. |

The first two regions are required for task recognition. The other three are optional but recommended for reliable income and rank statistics. Wait for transient prompts to appear before calibrating them. Save Settings when finished, and recalibrate after changing the window size, resolution, UI scale, or camera position.

## Controls

| Control | Action |
| --- | --- |
| **F9 / Start** | Begin a session. Start in Preview mode to verify recognition. |
| **F8 / Stop** | Stop the session. |
| **F10** | Save a local screenshot for diagnosis while the game is focused. |
| **Wages / All** | Switch the earnings chart between estimated wages and combined income. |
| **View** | Open the expanded chart. Hover over a gold marker to inspect a detected rank change. |
| **Opacity / Compact** | Adjust the dashboard's transparency or use the compact layout. |

Keep the game in focus. FinTech Desk pauses gameplay input when focus is lost. Moving the mouse to the upper-left corner of the screen is also an emergency input failsafe.

### Understanding the dashboard

- **Current rank** — the most recent stable rank recognized from the HUD.
- **Wage rate** — the rate recognized from the pay badge, including changes to the displayed rate.
- **Wages** — estimated regular earnings during the tracked session.
- **Task cash** — detected rewards for completed tasks.
- **Session income** — estimated wages plus detected task cash.
- **Tracked total** — accumulated income recorded by the utility, not necessarily your game's bank balance.
- **Gold chart markers** — detected rank changes, including promotions; the first recognized rank has no change marker.

Screen recognition can miss or misread notifications. A displayed total is an estimate, not an authoritative game transaction ledger.

## Updates

When the publisher announces a patch:

1. Download the new release ZIP from the repository's **Releases** tab. Leave it zipped.
2. Stop any session and close FinTech Desk.
3. Run **`Apply Update.bat`** from your existing installation.
4. Drag the new ZIP into the console window (or paste its path), then confirm the version.
5. Run Setup again if the release notes mention new dependencies. Open Launch to use the updated version.

Updates are **manual**. The configured public app checks the publisher's online version policy. If your version is no longer supported, it will block new sessions and stop an active one; download the required release to continue. Updates preserve saved settings and local earnings history and back up previous program files. Only install releases you trust.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| `No runtime installed that matches 3.12` | Install Python 3.12 or 3.11 for Windows with the launcher. Open a new Command Prompt and run `py -3.12 --version` or `py -3.11 --version`. The setup script attempts both; if neither is installed, Setup cannot finish. |
| Tesseract not found | Install Windows Tesseract with English data, then set the full executable path in Settings if needed. The usual location is `C:\Program Files\Tesseract-OCR\tesseract.exe`. |
| Ollama not recognized / AI unavailable | Install and open Ollama, reopen Command Prompt, then run `ollama list` to verify the model. Run `ollama pull qwen2.5:0.5b` if missing. |
| Dialog or E prompt not recognized | Recalibrate both regions in Preview mode. Ensure the game is focused and the dashboard does not cover the target. |
| Missing task cash or incorrect rank/wages | Recalibrate the payout banner, rank text and rate badge. Some missed notifications cannot be recovered. |
| Version verification unavailable | Check your internet connection and the current release announcement. |
| Unexpected input | Press F8 and review the calibration and activity log. |

For bugs, use the repository's **Issues** tab if enabled, or contact the publisher. Include the app version, Windows version, what happened, and reproduction steps. Review diagnostic excerpts and screenshots before sharing; do not upload credentials, private screenshots, full logs or your personal settings.

## Privacy

FinTech Desk uses local screen recognition and, when needed, sends recognized text to a local Ollama endpoint. Configured public releases retrieve a small public version policy from GitHub. Setup downloads dependencies and the optional model. The utility is not affiliated with Roblox or the game developer and does not guarantee earnings, accurate OCR, uninterrupted operation, or compliance with platform rules.
