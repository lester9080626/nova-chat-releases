# Everyday Basics (macOS)

This guide covers the core controls shared across all 11 Nova Chat modes on Mac—the floating chat window, the Menu Bar icon, Click-Through, Slide Hide/Show, Screen-Share Hiding, managing/searching/exporting chats, and Interactive Product Tours.

---

## 1. Anatomy of the Floating Chat Window

Nova Chat is a frameless, translucent overlay that floats above every app—including **full-screen Mac apps and across every Space**—with no Dock icon cluttering your screen.

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│  [Show prompt ▾]                                    [ Markdown | Plain text ]│
│  ┌────────────────────────────────────────────────────────┐              [▲] │
│  │ Responder  •  2:15 PM                                  │                  │
│  │ Here is your latest reply. Hover over any code block   │                  │
│  │ for a quick Copy chip, or click Copy / Retry below.    │                  │
│  │                                             [📋] [↻]   │                  │
│  └────────────────────────────────────────────────────────┘              [▼] │
│ ──────────────────────────────────────────────────────────────────────────── │
│  ┌─────────────────────────────────────────────────────────┐                 │
│  │ Type your message...                                    │ [👁] [🎤] [➤]   │
│  └─────────────────────────────────────────────────────────┘                 │
│  Press Return to send  •  Shift + Return for a new line    ● Hidden from...  │
└──────────────────────────────────────────────────────────────────────────────┘
       ▲                                                              ▲
  Drag left or right edge to widen or narrow the window (stays centered)
```

### Key Controls Explained
- **Markdown | Plain text Switch (top-right):** Instantly switches replies between richly formatted **Markdown** *(macOS default!)*—with headings, bold/italic, clickable `http://`/`https://` links, lists, tables, and shaded code blocks—and raw **Plain text**. Mirrors **Format Replies as Markdown** in the menu bar.
- **Show / Hide Prompt (`Show prompt ▾` / `Hide prompt ▴`):** Keeps your screen clean by showing only the latest reply by default; click to peek at your sent prompt anytime.
- **Reply Navigation Arrows (`▲` / `▼`):** Click—or press **`⇧↑`** / **`⇧↓`**—to step backward and forward through earlier replies in the current chat without opening another window.
- **In-Bubble Actions (`📋` Copy, `↻` Retry & Code Block Copy):**
  - Click **Copy** (bottom-right of any bubble) to copy the message; it briefly flips to a checkmark (`Copied`).
  - Click **Retry** (`↻`, Responder bubbles only) to regenerate Nova's last reply.
  - **Hover over any Markdown code block** to see a handy **`Copy`** chip right on the code block's top-right corner!
  - **Control-click / right-click any bubble** for `Copy reply`, `Copy code block`, and `Regenerate reply`.
- **Eye Button (`👁` — See Screen):** Shown in Vision-enabled modes. Click (or press **`⌃⌥V`**) to toggle Live Screen Vision on or off.
- **Microphone Button (`🎤`):** Shown in speech-enabled modes when Input is **Speech** or **Speech only**. Click (or tap **`⌘ Command`** alone) to toggle live listening on or off.
- **Send / Stop Button (`➤` / `■`):** Press **`Return`** or click **`➤`** to send. While Nova is generating a reply, this morphs into a square **Stop** button—click it or press **`Esc`** to stop mid-reply cleanly.
- **Screen-Share Status Pill (bottom-right):**
  - 🟢 **`Hidden from screen sharing`** — Confirmed excluded by macOS (`NSWindowSharingNone`) from Zoom, Teams, Meet, Discord, OBS, QuickTime, and screenshots.
  - 🔴 **`Visible in screen sharing`** — **Hide from Screen Sharing** is unchecked in the menu bar.
  - 🔴 **`Can’t hide from screen sharing`** — Requested, but macOS did not hide the window.
- **Resizing the Window:** Drag the far-left or far-right edge inward or outward—the window resizes symmetrically and stays centered across your display!

---

## 2. The Menu Bar Icon

Click the **Nova Chat icon** in your Mac's top-right menu bar to open its full menu. The menu automatically adapts to your **Active Mode** so unrelated tools stay out of your way:

| Section | Menu Items | What They Do |
|---|---|---|
| **Status & Mode** | `<Connection Status>`<br>`Mode: <Active Mode>`<br>`Switch Mode…`<br>`Take Mode Tour…` / `Replay Mode Tour…`<br>`Show Chat Window (⌃)` | Shows connection state (`Responder online`, `Online API • <model>`, or recording timer), lets you switch modes, replay the guided tour, or slide the chat window on/off screen. |
| **Chats** | `New Chat`<br>`Chats ▸` | Starts a fresh conversation with clean memory, or switches among your **25 most recent chats** (plus **Manage Chats…**). |
| **Mode Tools** *(mode-dependent)* | Boss Arena, Daily Quests, Contracts, Quiz Blitz, Roulette, Brain Dump, Ask My Day, Energy Map, Where Was I?, Sparring Ring, Devil's Advocate, Speech Coach, Time Capsules, Audio Journal, Wardrobe, Summarize My Day, Analyze Last 7 Days, Focus Session, Today's Goal, Nova Wrapped, `Quiz: N due` | Launches the tools active in your current mode. |
| **Window & Voice Controls** | `Always on Top`<br>`Track My Activity`<br>`Click-Through (⌥)`<br>`Hide from Screen Sharing`<br>`Format Replies as Markdown`<br>`Read replies aloud` / `Stop speaking (⌃⌥S)`<br>`Listen to Mac Audio` / `Listen to Microphone (⌘)`<br>`Record meeting`<br>`See Screen ▸ (⌃⌥V)` | Controls floating over all Spaces/full-screen apps, click-through, screen-share privacy, Markdown, voice playback, speech listening, meeting recording, and Live Screen Vision. |
| **App Controls** | `Settings…`<br>`Quit Nova Chat` | Opens Settings or quits Nova Chat cleanly (stopping `llama-server` automatically). |

> **Animated Mood Icon:** Hover over the menu bar icon to see Nova's live status and mood (*Calm, Listening, Thinking, Focus, Milestone, Offline*). In Focus & Play modes, it subtly animates and displays any equipped **Tray Pet Skin**!

### Hiding the Menu Bar Icon (Ultra-Minimal Mode)
1. Ensure a **Show/Hide shortcut** is set in **Settings → Shortcut** (default: **`⌃ Control`**).
2. Open **Settings → Appearance** → check **Hide tray icon** → click **Save**.
3. The menu bar icon hides! Tap **`⌃ Control`** to slide Nova in/out, and **right-click (Control-click) anywhere on the chat window** to open **Switch Mode…**, **Take/Replay Mode Tour…**, **Settings…**, or **Quit Nova Chat**.

---

## 3. Staying Out of Your Way

### A. Click-Through (Default: Tap `⌥ Option`)
- Tap **`⌥ Option`** on its own in any app (or check **Click-Through** in the menu bar).
- Clicks and scrolling pass straight through Nova to Safari, Xcode, Pages, or Zoom underneath.
- Tap **`⌥ Option`** again to click inside Nova again. *(Needs **Input Monitoring** permission to work from other apps.)*

### B. Slide Hide & Show (Default: Tap `⌃ Control`)
- Tap **`⌃ Control`** on its own in any app (or uncheck **Show Chat Window** in the menu bar).
- Nova smoothly glides off your screen edge (**Top**, **Bottom**, **Left**, or **Right**), leaving a compact dark pull-back tab with an inward arrow on that edge.
- **Replies, Focus Buddy, and Speech listening keep running while hidden!**
- Tap **`⌃ Control`** again—or click the edge tab—to slide Nova back in.
- *(Control-clicking / right-clicking never triggers a Control tap by mistake. Remember: **`⌘Q`** quits Nova Chat; use **`⌃ Control`** to hide it.)*

### C. Dynamic Positioning (Dodge Your Clicks)
1. Open **Settings → Layout**.
2. Set **Window position mode** and/or **Reply bubble position mode** to **Dynamic**, then click **Save**.
3. Whenever **Click-Through is ON**:
   - Clicking the **top half** of your screen moves Nova to the **Bottom**; clicking the **bottom half** moves it to the **Top**.
   - Clicking the **left half** moves the reply bubble to the **Right**; clicking the **right half** moves it to the **Left**.
4. Ignores clicks on the menu bar, Dock, other monitors, or Nova itself! *(Locked to **Fixed** in **Conversation** mode.)*

---

## 4. Managing, Searching & Exporting Chats

Every chat is saved automatically on your Mac (`~/Library/Application Support/NovaChat/chats`), named after your first message, with its own separate conversation memory.

Open **Menu Bar → Chats ▸ → Manage Chats…** to:
- **Search titles and messages:** Type in the search box to filter across every saved conversation instantly.
- **Open:** Double-click any chat (or click **Open** / press **`Return`**) to continue where you left off.
- **Rename:** Select a chat and click **Rename** (or press **`F2`**).
- **Export to Markdown / Text:** Select one or more chats (`⌘A` for all) and click **Export…** to save clean `.md` or `.txt` files anywhere on your Mac.
- **Delete:** Select chats and click **Delete** (confirmation defaults to **Keep** for safety).

---

## 5. Interactive Product Tours

Every one of Nova Chat's **11 App Modes** includes a built-in spotlight tour that dims the screen and highlights real buttons with safe *"Try it"* actions.

- **First visit:** Runs automatically the first time you launch a mode.
- **Replay anytime:** Click **Take Mode Tour…** / **Replay Mode Tour…** in the menu bar, or click **Tutorial** in the top banner of **Settings**.
- **Track progress & reset:** Open **Settings → Other → Product Tour** to see `X of 11 mode tours completed`, toggle first-visit tours, or click **Reset all mode tours**.
- **Smart shortcut pills:** Click any shortcut pill inside a tour card to jump straight to **Settings → Shortcut**—closing Settings resumes your tour right where you left off!

---

*Previous: **[Getting Started](getting-started.md)** &nbsp;|&nbsp; Next: **[Keyboard Shortcuts & Slash Commands →](shortcuts-and-commands.md)***
