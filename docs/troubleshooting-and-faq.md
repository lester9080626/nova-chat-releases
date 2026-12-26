# Troubleshooting & FAQ (macOS)

Running into a macOS permission prompt or a quick snag? Find your symptom below for a plain-English fix.

---

## Installation, Gatekeeper & Updates

### macOS says *"Nova Chat" Not Opened* (Gatekeeper)
Expected the first time you open each new unnotarized version:
1. Click **Done** on the alert.
2. Open **System Settings → Privacy & Security**, scroll down to **Security**, click **Open Anyway** next to **Nova Chat**, and authenticate.
3. Or run in **Terminal**:
   ```sh
   xattr -dr com.apple.quarantine "/Applications/Nova Chat.app"
   ```

### Shortcuts, Quick Ask, or Dynamic Positioning stopped working after an update!
Because each new unnotarized release is signed afresh, macOS treats it as a new app—**Input Monitoring** and **Accessibility** may still appear toggled ON in System Settings while actually pointing to the old version!

**Fast 10-second fix (Terminal):**
```sh
tccutil reset ListenEvent com.novachat.NovaChat
tccutil reset Accessibility com.novachat.NovaChat
```
Then reopen Nova Chat from `/Applications` and allow the prompts afresh.

**Or via System Settings (no Terminal):**
1. Open **System Settings → Privacy & Security → Input Monitoring** (and **Accessibility**).
2. Select **Nova Chat**, remove it with the **`−`** button, then add `/Applications/Nova Chat.app` back with the **`+`** button.

### Run at Startup says *"Move Nova Chat to Applications"* or *"Requires approval"*
- Make sure you dragged `Nova Chat.app` out of the `.dmg` into **`/Applications`** and launched it from there.
- If macOS requests approval, open **Settings → System** and click **Open Login Items settings** to toggle **Nova Chat** on.

---

## Window, Click-Through & Screen Sharing

### My clicks go straight through the Nova window!
**Click-Through is turned on.**
- Tap **`⌥ Option`** by itself (or click the menu bar icon and uncheck **Click-Through**).

### The Nova Chat window completely disappeared!
- **Did you press `⌘Q`?** `⌘Q` quits Nova Chat—reopen it from `/Applications`. Next time, tap **`⌃ Control`** by itself to smoothly slide it off-screen without quitting!
- **Is it slid off-screen?** Look for the tiny edge pull-back tab, click **Show Chat Window** in the menu bar, or tap **`⌃ Control`**.
- **Did you turn on "Hide tray icon"?** Tap **`⌃ Control`** to slide the window back in, then **right-click (Control-click) anywhere on the chat window** → **Settings… → Appearance** and uncheck **Hide tray icon**.

### Quick Ask (`⌃⌥Q`) says *"Allow Nova Chat under Privacy & Security, then Accessibility"*
Quick Ask needs **Accessibility** permission to copy your highlighted text safely and restore your clipboard afterward:
1. Open **System Settings → Privacy & Security → Accessibility**.
2. Enable **Nova Chat** (or remove with `−` and re-add `/Applications/Nova Chat.app` after an update).

---

## Local AI & Online APIs

### The status says *"Local model offline"* or *"Setup isn't finished yet"*
1. Open **Settings → AI model** to verify `llama.cpp` and your `.gguf` model are installed (click **Install** or **Resume** if needed).
2. Check **`~/Library/Logs/NovaChat/llama-server.log`** (or open it in Console.app) to see the exact startup message—common causes include port `8080` already in use by another app or an interrupted `.gguf` download.
3. Want to skip local models altogether? Select **Online API** in **Settings → AI model** and plug in an OpenAI, Anthropic, Gemini, OpenRouter, or Groq API key.

---

## Speech, Audio, Vision & Modes

### Listening to *"Sound playing on this Mac"* doesn't work
- System audio capture uses Apple's **Core Audio Process Taps**, which require **macOS 14.2 or later**. On macOS 14.0–14.1, switch **Listen to** to **A microphone** in **Settings → Input**.
- On macOS 14.2+, ensure **Nova Chat** is allowed under **System Settings → Privacy & Security → Screen & System Audio Recording → System Audio Recording Only**.

### Live Screen Vision or Activity window titles aren't capturing
Both features require macOS **Screen Recording** permission:
1. Open **Settings → Vision** (or **Settings → Activity**) and click **Open Screen Recording settings**.
2. Toggle **Nova Chat** ON (macOS may ask to quit and reopen Nova Chat).
*(Note: Activity Tracking still logs app names even without Screen Recording—only document/tab window titles need it.)*

### The microphone button is missing from the chat window!
- Typing-focused modes (**Everyday Chat**, **Study & Screen**, **Focus & Habits**, **Brain Arcade**) intentionally hide the microphone. Switch to **Conversation**, **Meetings & Voice**, **The Sparring Ring**, or **All Features**.
- In speech-capable modes, check **Settings → Input** and pick **Speech** or **Speech only** (not **Typing**).

### Flow Radar timers or Brain Dump shortcut didn't save in Settings → Shortcut
In v1.9.4, if you edit **Brain Dump shortcut**, **Where Was I? away (min)**, **Energy check-in interval**, or **Golden Window alerts** on the **Shortcut** page, switch briefly to **All Features** or **Companion Lounge** when clicking **Save** so those four fields persist reliably across restarts.

---

## Frequently Asked Questions (FAQ)

**Q: Does Nova Chat cost money or require an account?**  
No! Nova Chat runs locally on your Mac for free with no account required. You only pay a third-party provider if you connect your own Online API key.

**Q: Will switching App Modes erase my chats, files, XP, or settings?**  
Never. Switching modes only adapts menus, Settings visibility, and the active persona—all your data, XP, streaks, and files remain completely safe.

**Q: Can I stop Nova halfway through a long reply?**  
Yes! Click the square **Stop** button (where Send is) or press **`Esc`**.

**Q: How do I share diagnostic info when asking for support?**  
Open **Settings → About** and click **Copy system info**—it copies your version, Mac architecture, runtime, active mode, and data folder path without any private chat data.

---

*Previous: **[Privacy & Data](privacy-and-data.md)** &nbsp;|&nbsp; Back to **[Documentation Hub](README.md)***
