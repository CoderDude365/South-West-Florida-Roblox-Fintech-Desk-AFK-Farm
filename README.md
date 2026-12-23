# FinTech Desk · Southwest Florida Roblox

**v2.1.4 · Windows 10/11 x64**  
[Get started](#get-started) · [What's new](#whats-new-in-v214) · [Examples](#prompt-examples) · [Calibration](#calibration) · [Updates](#updates) · [Troubleshooting](#troubleshooting)

FinTech Desk is an external Windows macro for the FinTech job in Southwest Florida (SWFL) on Roblox. It recognizes desk prompts, answers supported calls and emails, and tracks in-game payouts and rank changes.

![Example Intern dashboard. Three work payments of $160 and two task rewards of $330 total $1,140.](./fintech-dash.png)

*Illustrated session with sample amounts. The tracker counts new payout banners. It never adds the bank balance or multiplies the displayed pay rate by time.*

Like TinyTask, FinTech Desk sends keyboard and mouse input through Windows. It uses optical character recognition (OCR) to read what’s visible on your screen and choose an action. It runs separately from Roblox, without injecting code, accessing game memory or modifying game files.

> **Start in Preview.** Preview reads the screen without sending gameplay input. Only enable automation where permitted. This independent project has no affiliation with Roblox or the Southwest Florida developers.

## Get started

Open **Releases** on this repository and find **v2.1.4**. Expand **Assets** and choose the file for your situation. Skip GitHub’s automatic source code archives.

| Situation | File to use |
| --- | --- |
| First installation | The Windows installer ending in `Setup.exe`, or `Setup.cmd` if offered instead |
| Updating from an older version | The published ZIP ending in `Publish.zip`. Keep it zipped for [Updates](#updates). |
| Already running v2.1.4 or newer | The updater rejects equal or older versions. See [Updates](#updates) for a separate installation. |

**Requirements** · Windows 10 or 11 x64, Windows Package Manager (WinGet), several GB of free space, internet access for downloads and version checks, and Roblox on your primary display. No AI subscription or API key is needed.

1. Open the installer and review the setup prompts. On first launch, setup checks for Python 3.11 or 3.12, Tesseract OCR and Ollama. It downloads missing components and the local Qwen model as needed.
2. Sit at a FinTech workstation. Keep the dashboard clear of the game’s prompts and top notification area.
3. Leave **Preview** enabled, focus Roblox and press **F9**. Check that the activity line recognizes a call or email. Compare the next payout banner with the dashboard.
4. Press **F8** to stop. If automation is allowed and the preview was accurate, open **Settings**, select **Enable real keyboard and mouse inputs**, save and refocus Roblox. Press **F9** to start again.

<details>
<summary>Windows protected your PC — what should I check?</summary>

An unfamiliar installer can trigger a Microsoft Defender SmartScreen reputation warning. That message alone cannot establish whether a download is safe. Check the source and publisher, scan the file with Windows Security and keep protections enabled. If Windows reports a specific threat, stop and report the warning. [Microsoft’s SmartScreen guide](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation)

</details>

## What's new in v2.1.4

- **Faster E prompts.** The app looks beside the E icon first while a wider scan runs in the background. When a call or email opens, the app can release E as soon as the answer buttons appear.
- **Faster familiar answers.** Local rules handle 17 question families and common shortcuts such as Ctrl+C. Ollama checks unfamiliar questions in the background.
- **Better button recognition.** A second pass helps locate faint rows. The app checks the visible choices again before clicking and discards stale answers when the options change.
- **Desk-only tasks.** The app looks for an appropriate refusal when it recognizes printing, shredding or upstairs errands. It skips a click if it cannot verify the answer.

All 26 offline tests passed, including shuffled choices and eight simulated hours of payout events. Live response times vary. The simulation tested counting logic. Uninterrupted gameplay remains unverified.

## Prompt examples

When **E · Answer Call** appears, the app checks the icon and label together. Once the purple panel opens, it matches the answer text to the visible buttons. The correct row can change.

![Two illustrated examples. Choose Ctrl+C to copy highlighted text and decline the print request in desk-only mode.](./fintech-examples.png)

For a copy question, **Press Ctrl+C** is the button to select. For a print request, **Nah** keeps the session at the desk. The mint highlights are annotations for this guide.

## Calibration

Start with **Auto-calibrate screen regions** enabled. It scales the search areas to the focused game window and looks for the moving purple dialogue. You can use different FinTech desks. Camera angle, display scaling and game updates can change where prompts appear.

**Workstation example** · The red box covers the E prompt. The larger gold box leaves room for the question to move. Select the image to zoom in.

![Anonymized workstation screenshot showing the dialogue, E prompt, payout banner, rank and unused wage badge regions](./fintech-regions.png)

| Guide | What to include |
| --- | --- |
| 🟨 Gold | The full question, every answer and room for the popup to move |
| 🟥 Red | The E icon and its action label, including positions on either side of the desk |
| 🟦 Light blue | The top notification area where work and task payouts appear |
| 🟪 Purple | The current rank badge |
| 🟩 Green | Reference only. The hourly or 30-second rate is excluded from income tracking. |

If a prompt is missed, press **F8**, open **Settings** and turn off automatic calibration. Adjust the four active regions using the guide, save and retest in Preview. Leave room for the whole prompt, including the bottom answer.

## Controls and earnings

| Control | Action |
| --- | --- |
| **F9** / **F8** | Start / stop the session |
| **F10** | Save a local diagnostic screenshot while Roblox is focused |
| **Wages** / **All** | Show work payouts alone or include task cash |
| **View** | Expand the chart and hover over gold dots to inspect detected rank changes |
| **Compact** / **Opacity** | Change the dashboard size or transparency |

**Session income = detected work payouts + detected task cash.** Only new payout notifications count. A visible banner at startup serves as a baseline. The app ignores the bank balance and wage-rate badge. Missed banners can leave the total low.

**Tracked total** combines recorded earnings across sessions. **Session pace** projects an hourly rate from the current session. Chart smoothing only changes how the line looks.

## Updates

Updates are manual. A configured release checks the publisher’s online version policy. If the publisher retires a version, the app can stop an active session or block a new one until you update.

1. Download the newer published release ZIP and leave it zipped.
2. Stop the session and close FinTech Desk.
3. Open `Apply Update.bat` in your existing installation. Drag the downloaded ZIP into the window and confirm the version.
4. Open `Launch.bat` and check recognition in Preview. The updater keeps your settings and local earnings history.

**Already on the same or a higher version?** To try this build separately, extract the published ZIP into a new folder and run `Launch.bat` there. Keep your original folder and run only one copy at a time. A separate installation has its own settings and history. The publisher’s version policy still applies.

## Troubleshooting

| Symptom | First step |
| --- | --- |
| Setup cannot find Python or OCR | Check that App Installer and WinGet are available, then reopen Launch.bat. |
| The app keeps watching for E | Focus Roblox, uncover the icon and label, then check the red area in Preview. |
| A question gets skipped | Move the pointer off the choices and check that the entire popup is visible. |
| Rank or payouts are missing | Uncover the top HUD and check the purple and light-blue areas. |
| Ollama is unavailable | Open Ollama and relaunch FinTech Desk to check the local model. |
| Unexpected input | Press **F8**. Moving the pointer to the upper-left corner also triggers the emergency stop. |

**Reporting a bug** · Include the version, Windows version, expected action and what happened. If available, attach a cropped F10 screenshot or a short excerpt from `diagnostics.log`. Remove private information first.

**Privacy** · OCR runs locally. Unfamiliar prompt text can go to Ollama on your PC. Setup downloads dependencies and the model. Configured builds contact GitHub for version checks.
