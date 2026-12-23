# Dank Assistant — Dank Memer Automation (Windows Extension & Android APK)

> **Official Site, Video & Setup Guides:** [**dankassistant.tech**](https://dankassistant.tech) · [**YouTube Walkthrough (7m)**](https://youtu.be/FnTHrYmAGgY) · [**Windows Extension Download**](https://dankassistant.tech/download/windows) · [**Android APK Download**](https://dankassistant.tech/download/android) · [**Safety & FAQ**](https://dankassistant.tech/#reference)

On-device Dank Memer automation and local 3×3 fishing ML solver for **Windows (Chrome & Brave MV3)** and **Android 8.0+ (Standalone APK)**. Runs in the background or minimized on Windows with your mouse free, and runs in Split-Screen or Minimized Pop-up Window mode on Android.

<p align="center">
  <a href="https://dankassistant.tech/download/windows">
    <img src="https://img.shields.io/badge/Website-dankassistant.tech-ff444f?style=for-the-badge" alt="Official Dank Assistant Website" />
  </a>
  <a href="https://youtu.be/FnTHrYmAGgY">
    <img src="https://img.shields.io/badge/YouTube-Full%20Walkthrough%20(7m26s)-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch Dank Assistant Full Walkthrough on YouTube" />
  </a>
  <a href="https://github.com/R2K-2209/dank-memer-automation/raw/main/DankAssistant-Extension-Windows.zip">
    <img src="https://img.shields.io/badge/Download-Windows%20Extension%20(.zip)-2ee58a?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Download Dank Memer Automation Extension for Windows" />
  </a>
  <a href="https://github.com/R2K-2209/dank-memer-automation/raw/main/DankAssistant-Android.apk">
    <img src="https://img.shields.io/badge/Download-Android%20App%20(.apk)-38bdf8?style=for-the-badge&logo=android&logoColor=black" alt="Download Dank Memer Automation Android APK" />
  </a>
  <br />
  <img src="https://img.shields.io/badge/Release-v1.2.1-f59e0b?style=for-the-badge" alt="Latest Release v1.2.1" />
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20(Chrome%20%26%20Brave)-0078D6?style=for-the-badge&logo=windows" alt="Windows Chrome and Brave Compatible" />
  <img src="https://img.shields.io/badge/Android-8.0%2B%20(Standalone%20APK)-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Android 8.0 and above Compatible" />
</p>

<p align="center">
  ⭐ <strong>Find this useful?</strong> Drop a <strong>Star</strong> on this repo to follow new ML &amp; command releases — or browse guides, SHA-256 verification, and interactive walkthroughs at <a href="https://dankassistant.tech"><strong>dankassistant.tech</strong></a> and <a href="https://github.com/R2K-2209/dank-memer-automation/releases"><strong>GitHub Releases</strong></a>.
</p>

<p align="center">
  <a href="https://youtu.be/FnTHrYmAGgY">
    <img src="https://dankassistant.tech/assets/youtube-thumbnail.jpg" alt="Watch Dank Assistant Full Walkthrough, 3x3 ML Solver & Live Brave Install on YouTube" width="92%" />
  </a>
  <br />
  <sub><b>▶ <a href="https://youtu.be/FnTHrYmAGgY">Watch Full 7-Minute Walkthrough on YouTube</a></b> — 3×3 /fish ML solver, /search &amp; /crime priorities, 0/47 VirusTotal check &amp; live Brave install.</sub>
</p>

<p align="center">
  <img src="assets/discord-live-dashboard.jpg" alt="Dank Assistant running beside Discord Web with privacy-masked captures showing 3x3 ML fishing tile detection" width="100%" />
</p>

---

## What's New in v1.2.1

* **Fixed 25s Stuck Cooldown & Auto-Cast Focus Handoff:** Resolved an issue where 15s cooldown re-centering / 26s watchdog resets blocked the 25s `@Dank Memer fish catch` fallback, and added a `minMsgId` pending-cast barrier plus newest-card target switching so focus moves immediately onto the newly spawned `/fish` card in both DMs and busy servers.
* **Redesigned Left-Sidebar Layout (Windows & Android):** Dedicated left sidebar (`Dashboard` → `Fish` → `Logs` → `Scripts`) using the obsidian/amber UI theme and cleaner card spacing.
* **This Run + Total Earnings Telemetry:** Dashboard tracks both **This Run** and **Total** Coins & Tokens separately, with quick **Run Reset** and **All** reset controls while preserving run progress across Pause/Resume.
* **Coins vs. Tokens Exchange Toggle:** Switch live inside the **Fish** tab between **Tokens** and **Coins** for both bucket Bulk-Sell (`Open Buckets` → `Sell All Fish`) and single-catch confirmations.
* **Live Miss Rate Slider (`0%–15%`) & Human Auto-Cast:** Fine-tune natural adjacent-tile miss probability live with circular icon reset (`2.5%` default) plus `@Dank Memer fish catch` auto-cast on fresh starts.

---

## Core Features

1. **On-Device 3×3 ML Fishing Solver ([Explore Live Demo](https://dankassistant.tech/#features)):**
   * Evaluates every tile (`FISH`, `BOMB`, `EMPTY`) locally inside your browser or mobile app—even underneath Discord's `ALT` overlay badge—with zero external ML servers or API keys.
2. **Full Auto-Farm Presets (`/fish`, `/flow`, `/search`, `/crime`, Vacuum & NPCs):**
   * Automates `/fish` catches and bucket **Sell All Fish → Sell for Tokens**, `/flow` loops, `/search`, `/crime`, `Vacuum`, smart NPC offers, and a **Combined** preset.
   * Locks cleanly onto your own card so fast public server chat never hijacks another player's buttons.
3. **True Background on Windows · Split-Screen on Android:**
   * **Windows (`DankAssistant-Extension-Windows.zip`):** Keeps farming completely in the background or even when the Discord window is **minimized** (plus **Auto-Isolate Tab** window mode), leaving your physical mouse and screen free for other work or games.
   * **Android (`DankAssistant-Android.apk`):** Standalone 674 KB native browser app requiring no root and no Accessibility permissions, with a draggable **`[Dank | Play | Panel]`** pill built for **Split-Screen** and **Minimized Pop-up Window** multitasking, Dynamic Island break countdowns, and a floating menu sheet.
4. **Verification Guard (Never Bypasses CAPTCHAs):**
   * Detects CAPTCHA / Verify prompts immediately, stops execution on the spot, and sounds a high-visibility alert chime so you solve verification yourself.

---

## Side Panel & Dashboard Walkthrough

*(Demo screenshots below are privacy-masked/blurred so no personal IDs or account info are exposed.)*

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📊 Dashboard &amp; Presets</h3>
      <p>Select any built-in preset or custom script, track live Coins, Tokens, running timer, rarity pills, and inspect the live 3×3 prediction grid.</p>
      <img src="assets/dashboard-overview.jpg" alt="Dank Assistant Dashboard showing active script selector and live 3x3 ML grid prediction" />
    </td>
    <td width="50%" valign="top">
      <h3>📜 Logs &amp; Bulk-Sell Trace</h3>
      <p>Filter between <strong>All</strong>, <strong>Catches &amp; ML</strong>, and <strong>Alerts &amp; Errors</strong>, inspect execution traces, and verify every automated catch and token bulk-sell cycle.</p>
      <img src="assets/logs-bulk-sell.png" alt="Dank Assistant Logs tab showing automated ML catch and token bulk-sell trace" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧪 Fish Tab &amp; ML Inspector</h3>
      <p>Switch Coins/Tokens payout mode, tune Miss Rate %, toggle <code>@Dank Memer fish catch</code> auto-cast, and test active boards or screenshots via <strong>Test Image</strong> on-device.</p>
      <img src="assets/ml-lab-inspector.jpg" alt="Dank Assistant ML Lab showing 9-tile water grid confidence classification" />
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ Options &amp; Lock Controls</h3>
      <p>Toggle on-page <strong>Pointer</strong>, <strong>Auto-Isolate Tab</strong> / <strong>Desktop View</strong>, and <strong>Verify Sound</strong>, test your alarm beep, re-center chat, or unlock your target.</p>
      <img src="assets/options-controls.png" alt="Dank Assistant options card showing pointer, isolate, verify sound, center chat, and unlock controls" />
    </td>
  </tr>
</table>

---

## Quick Installation

* **Windows Chrome / Brave Guide:** [dankassistant.tech/download/windows](https://dankassistant.tech/download/windows)
* **Android APK Guide:** [dankassistant.tech/download/android](https://dankassistant.tech/download/android)
* **Checksums & Safety Audit:** [dankassistant.tech/guides/is-dank-assistant-safe](https://dankassistant.tech/guides/is-dank-assistant-safe)

### Option A: Windows Extension (`DankAssistant-Extension-Windows.zip`)

> Built for **Windows 10 / 11** on **Google Chrome** and **Brave**.

1. Download [**`DankAssistant-Extension-Windows.zip`**](https://dankassistant.tech/download/windows) and extract it permanently (e.g. `Documents\DankAssistant` or `C:\Tools\DankAssistant`).
2. Open `chrome://extensions` or `brave://extensions`, enable **Developer mode** (top-right), click **Load unpacked**, and select the extracted folder containing `manifest.json`.
3. Pin **Dank Assistant**, open Discord Web (`https://discord.com/app`), cast `/fish` once, open the Side Panel, choose a preset, and press **Play**. You can minimize Discord or switch tabs freely—it keeps running in the background.

### Option B: Android APK (`DankAssistant-Android.apk`)

> Requires **Android 8.0+ (API 26+)**. Standalone 674 KB APK — no root and no Accessibility permissions required.

1. Download [**`DankAssistant-Android.apk`**](https://dankassistant.tech/download/android) and enable **Install unknown apps** when prompted.
2. Open **Dank Assistant**, sign in to Discord Web, leave **Desktop View OFF** in Options, and tap **Test Beep** to verify alarm volume.
3. Run `/fish` once and launch via **`[Dank | Play | Panel]`**. Because Android pauses hidden background WebViews, open Dank Assistant in **Split-Screen** or **Minimized Pop-up Window** while using other apps.

---

## Adding Your Own Custom Scripts

Both Windows and Android include a **Scripts** tab where you can write or import custom `.js` workflows using `bot.*` helpers (built-in presets remain protected):

```javascript
// Example custom snippet using async bot.* API
await bot.warmUp();
while (bot.running) {
  const board = await bot.predictFishing({ autoScroll: true });
  if (board.found && board.fishButton) {
    await bot.click(board.fishButton);
    bot.recordCatch({ action: 'caught', name: 'Sample Catch', rarity: 'Common' });
  }
  await bot.sleep(1500);
}
```

---

## Account Safety & SHA-256 Verification

* **100% On-Device:** Runs strictly on your own PC or Android device with zero external telemetry servers or credential collection.
* **Account Guidance:** Safe pacing for casual sessions on a main Discord ID, though using an **alt account** is always recommended for heavy or long runs.
* **Verify v1.2.1 Checksums ([Full Safety Checklist](https://dankassistant.tech/#reference) · [GitHub Releases](https://github.com/R2K-2209/dank-memer-automation/releases)):**
  * `DankAssistant-Extension-Windows.zip` (`789,182 bytes`) — SHA-256: `673b26f9ab7d9fdc24f3aad4adb7497587ad529994162f37586d69a16c144c1f`
  * `DankAssistant-Android.apk` (`690,189 bytes`) — SHA-256: `e530aef2252f4d046e972afeb428604ec29dd070edcb6b0f063bb1e35cb4141d`

---

## Support, Community & License

* Website & Guides: [**dankassistant.tech**](https://dankassistant.tech)
* Join Discord for custom script requests & support: [**discord.gg/FMdn9E3Bk**](https://discord.gg/FMdn9E3Bk)
* Bug reports / ideas: [**GitHub Issues**](https://github.com/R2K-2209/dank-memer-automation/issues/new/choose)
* Licensed under the [Dank Assistant End-User Distribution License](LICENSE).

## Disclaimer

This project is provided strictly for personal and educational browser automation research. Automated interaction with Discord or Discord bots may violate their Terms of Service. You assume full responsibility for how you configure and use this software.
