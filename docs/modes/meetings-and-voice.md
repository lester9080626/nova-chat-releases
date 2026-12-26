# ♫ Meetings & Voice Mode (macOS)

> **Shelf:** Core Workspaces &nbsp;|&nbsp; **Best For:** Hands-free voice chat, automatic 6-section Meeting Notes, floating Live Captions (with optional real-time translation), and hearing Nova's replies read aloud with macOS voices.

**Meetings & Voice** turns Nova Chat into a private, on-device audio suite powered by Metal-accelerated Whisper and macOS's offline `/usr/bin/say` voices.

---

## 1. What's Enabled in This Mode

| Tool | Behavior in Meetings & Voice |
|---|---|
| **Hands-Free Speech (`⌘`)** | **Automatic (Managed)** — Uses **Speech** or **Speech only** (Typing-only is hidden). Switch freely between **Sound playing on this Mac** (macOS 14.2+) and **A microphone**. |
| **Record Meeting (Auto Meeting Notes)** | **Available** — Transcribes up to **3 hours** of Mac audio in memory (requires **macOS 14.2+** + System Audio Recording permission) and posts structured 6-section minutes in a fresh chat. |
| **Floating Live Captions (+ Translation)** | **Available** — 3-line click-through subtitle bar floating over all Spaces/full-screen apps, with optional live translation into 11 languages. |
| **Read Replies Aloud (`⌃⌥S`)** | **Available** — Reads replies out loud offline using macOS voices, adjustable speed, and Mac-audio echo protection. |
| **Model Chaining, Dynamic Layout & Screen-Share Hiding** | **Available** — Works seamlessly across Spaces. |

*(Default Persona: Sharp, structured meeting and voice assistant—great at summarizing discussions and extracting decisions and action items.)*

---

## 2. Step-by-Step: Recording Automatic Meeting Notes

1. **Join your call** (Zoom, Teams, Google Meet, Slack Huddle, or play a recorded presentation).
2. **Start recording:** Click the Nova menu bar icon → **Record meeting**.
   - *(First time only)* Confirm the brief audio-consent dialog and allow **System Audio Recording Only** when macOS asks.
   - Regular voice-chat listening pauses automatically during a meeting recording so the two never conflict.
   - The menu bar status and chat window status line display **`Recording meeting - MM:SS`** (automatically wraps up if a meeting reaches the **3-hour** cap).
3. **Stop & generate minutes:** Click the menu bar icon → **Stop recording meeting**.
   - Status shows **`Writing meeting notes...`** while Nova processes the in-memory transcript cleanly in chunks.
4. **Review your structured Meeting Notes:** Nova creates a brand-new chat containing **6 structured sections**:
   1. **Speaker disclaimer:** *"Speakers are not identified. Names appear only where they were said in the transcript."*
   2. **Summary:** Exactly 5 crisp one-sentence overview lines.
   3. **Decisions:** Bullet list of decisions reached (or `None recorded.`).
   4. **Action items:** `task | owner | due` (clearly noting `unassigned` / `no date said` when unstated).
   5. **Open questions:** Follow-ups that still need answers.
   6. **Follow-up email draft:** Ready-to-send email starting with `Subject:` and `"Hi all,"`!

### Optional: Saving the Full Timestamped Transcript
By default, raw audio transcripts live strictly in RAM and disappear right after generating notes.
- To also include the full `[m:ss]` timestamped transcript inside that meeting's local chat: open **Settings → Input** → check **Save full transcript** under **Meeting Notes** → click **Save**.

---

## 3. Step-by-Step: Floating Live Captions & Live Translation

1. Open **Settings → Input** → scroll to **Live Captions**.
2. Check **Live captions**.
3. *(Optional)* Choose a target language under **Translate captions to** (`Off` or any of the 11 languages) for live translated subtitles.
4. Click **Save**, then start listening (`⌘ Command` or **🎤**).
5. A sleek, **click-through**, screen-share-excluded 3-line subtitle bar appears over every Space and full-screen app, fades gently when audio stops, and **never saves caption text to disk**.

---

## 4. Step-by-Step: Voice Chat & Read Replies Aloud

1. Open **Settings → Voice**:
   - Turn **Read replies aloud** to **On**.
   - Pick **System default** or any installed macOS voice (`/usr/bin/say`).
   - Adjust **Speed** from **`-2` (Very slow)** to **`+2` (Very fast)** (`0` = Normal).
   - Click **Save**.
2. Open **Settings → Input** → pick **A microphone** (to talk to Nova) or **Sound playing on this Mac** (to hear a call/video) → click **Save**.
3. Tap **`⌘ Command`** (or click **🎤**) and speak! Nova streams its reply and speaks it aloud naturally (skipping Markdown syntax and math symbols, with a Mac-audio echo guard).
4. **Stop speaking anytime:** Press **`⌃⌥S`** from any app, click **Stop speaking** in the menu bar, or send a new message.

---

## 5. Quick Shortcuts in Meetings & Voice

| Action | Mac Shortcut |
|---|---|
| Toggle Listening On / Off | **`⌘ Command`** *(tap alone)* |
| Stop Reading Reply Aloud | **`⌃⌥S`** |
| Click-Through On / Off | **`⌥ Option`** *(tap alone)* |
| Slide Hide / Show Nova | **`⌃ Control`** *(tap alone)* |
| Previous / Next Reply | **`⇧↑`** / **`⇧↓`** |

---

*Previous: **[◉ Conversation Mode](conversation.md)** &nbsp;|&nbsp; Next: **[◈ Study & Screen Mode →](study-and-screen.md)***
