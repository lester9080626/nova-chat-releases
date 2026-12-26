# Getting Started on macOS

This guide takes you from downloading the `.dmg` disk image to having your first conversation on your Mac—usually in under 5 minutes.

---

## 1. System Requirements

| Requirement | Details |
|---|---|
| **Mac Hardware** | **Apple Silicon Mac** (M1, M2, M3, M4 or newer — `arm64`). Apple Silicon automatically accelerates both the local AI and Whisper speech recognition with **Apple Metal**. |
| **macOS Version** | **macOS 14.0 Sonoma or newer** (including **macOS 15 Sequoia**). <br>*(Important: Listening to **Sound playing on this Mac**—for calls, videos, or Meeting Notes—requires **macOS 14.2 or later**. Microphone listening works on any macOS 14.0+.)* |
| **Disk Space** | **~5 GB** for the default local AI model (plus **~575 MB** for the default Large Whisper model, or ~190 MB for Small, and **~945 MB** if you turn on local Screen Vision). With an **Online API**, Nova Chat needs less than 200 MB. |
| **Internet** | Needed only for downloading Nova Chat, first-time local model downloads, updates, or if you choose an Online API. Once set up locally, Nova Chat works **100% offline**. |

---

## 2. Download & Install Nova Chat

1. Download **`NovaChat-1.9.4-arm64.dmg`** (or the latest release) from the [Nova Chat for macOS Releases page](https://github.com/lester9080626/nova-chat-mac-releases/releases/latest).
2. Double-click the `.dmg` file to mount it.
3. Drag **Nova Chat** onto the **Applications** folder shortcut inside the window. *(Always run Nova Chat from `/Applications`—not directly from the `.dmg`—so permissions and Run at Startup work cleanly!)*
4. Open **Nova Chat** from your **Applications** folder.
   - **No Dock icon:** Look at the top-right **menu bar** of your Mac (near the clock and Wi-Fi icon) for the Nova Chat icon.

### First-Time macOS Gatekeeper Message (*"Nova Chat" Not Opened*)
Because public builds aren't notarized by Apple yet, macOS shows a standard security prompt the first time you open each new version:
1. Click **Done** (or **OK**) on the alert.
2. Open **System Settings → Privacy & Security**.
3. Scroll down to the **Security** section and click **Open Anyway** next to the message about **Nova Chat**.
4. Confirm with your Mac password or Touch ID.

*(Optional Terminal shortcut that does the exact same thing:)*
```sh
xattr -dr com.apple.quarantine "/Applications/Nova Chat.app"
```

---

## 3. Launch Experience: Splash Screen & Mode Picker

### A. Constellation Card Splash Screen
A floating dark cosmic card appears centered on your display with swirling stars assembling the Nova icon and a progress ring (`0% → 100%`) as Nova loads settings and syncs Login Items.
- **In a hurry?** Click anywhere on the card or press **`Esc`** to skip immediately.
- Respects macOS **Reduce Motion** and **Increase Contrast** Accessibility settings, and honors **Hide from Screen Sharing** from frame one.

### B. Choose a Mode (Mode Picker)
On a fresh install, **Nova Chat — Choose a Mode** lets you pick the workspace that fits what you're doing right now (for example, **✦ Everyday Chat** to start simple, or **◉ Conversation** for a live call).
- Click any mode card and click **Launch** (or double-click the card).
- **Take tour after launching:** Checked on your first visit to a mode for a quick 4–5 step spotlight tour.
- **Remember my choice (don't ask at startup):** Check this to skip the Mode Picker on future launches. (You can always switch modes later from the menu bar!)

---

## 4. First-Time AI Setup ("Welcome to Nova Chat")

The first time the chat window opens, Nova checks for your local AI engine and model. If either is missing, the **Welcome to Nova Chat** window offers three easy choices:

### Option 1: Install the Private On-Device AI *(Default & Recommended for Offline Privacy)*
Nova Chat installs two items automatically:
1. **`llama.cpp` (local AI engine):** Installed via Homebrew (`brew install llama.cpp`) if you have Homebrew, or downloaded automatically from GitHub (~30 MB) to `~/Library/Application Support/NovaChat/llama.cpp`.
2. **The local AI model (`Gemma 4 E4B`, ~5 GB):** Downloaded from Hugging Face to `~/Library/Application Support/NovaChat/models`.

Click **Install**. If your Wi-Fi drops, click **Resume** later—progress is saved! Once both show a checkmark (**✔**), Nova loads the model automatically.

### Option 2: Use an Online AI Service *(Skip the 5 GB Download)*
1. Click **Use an online API...**.
2. Settings opens to **AI model** with **Online API** selected.
3. Choose your **Service** (`OpenAI`, `Anthropic (Claude)`, `Google Gemini`, `OpenRouter`, `Groq`, or `Other`), paste your **API key**, pick a **Model** (Nova even fetches the available model list automatically!), and click **Save**.

### Option 3: Already Have a `.gguf` File?
Click **I have the model...** and pick your `.gguf` file on disk.

---

## 5. Understanding macOS Permissions (Quick Guide)

macOS protects your privacy by asking permission the first time an app uses shortcuts, audio, or screen capture. Nova Chat only asks for permissions when you actually use a feature that needs them:

| Permission (**System Settings → Privacy & Security**) | Needed For |
|---|---|
| **Input Monitoring** | Global shortcuts (`⌃ Control`, `⌥ Option`, `⌘ Command`, etc.) and Dynamic click-dodging while you are in other apps. *Starts working automatically as soon as you toggle it on—no restart needed!* |
| **Accessibility** | **Quick Ask (`⌃⌥Q`)** (reads highlighted text in other apps safely) and letting global shortcut combos avoid passing keys through to the active app. |
| **Screen Recording** | **Live Screen Vision (`⌃⌥V`)** and capturing **window titles** in Activity Tracking. *(App names work without it.)* |
| **Microphone** | Listening to your own voice (Microphone Speech, Brain Dump voice capture, Sparring Ring). |
| **System Audio Recording Only** *(macOS 14.2+)* | Listening to **Sound playing on this Mac** (Conversation mode, Mac Audio speech, and Record Meeting). |

> **Run at Startup (Login Items):** Fresh installs default **Run at startup** to **On** in **Settings → System**. If macOS asks for Login Items approval, click **Open Login Items settings** right inside **Settings → System** to approve Nova Chat.

---

## 6. Your First 5 Minutes on Mac

1. **Send a message:** Type in the box at the bottom and press **`Return`** to send (**`Shift + Return`** for a new line; **`Esc`** stops a reply mid-stream).
2. **Explore the Menu Bar icon:** Click the Nova icon in the top-right menu bar to switch modes, open past chats, toggle audio/vision, or open **Settings…**.
3. **Hide & slide back (`⌃ Control`):** Tap **`⌃ Control`** by itself in any app to glide Nova smoothly off the screen edge—tap **`⌃ Control`** again (or click the edge tab) to slide it back! *(Remember: pressing `⌘Q` quits Nova completely; tap `⌃ Control` to hide it instead.)*
4. **Click right through Nova (`⌥ Option`):** Tap **`⌥ Option`** by itself so your clicks pass straight through Nova to Safari, Notes, or Slack behind it. Tap **`⌥ Option`** again to interact with Nova.
5. **Check the Screen-Share Safety Dot:** Look at the bottom-right pill under the message box—a **🟢 green dot (`Hidden from screen sharing`)** confirms Zoom, Teams, Meet, and screenshots cannot see Nova!

---

*Previous: **[Documentation Hub](README.md)** &nbsp;|&nbsp; Next: **[Everyday Basics →](everyday-basics.md)***
