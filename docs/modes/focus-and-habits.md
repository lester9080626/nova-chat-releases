# ◷ Focus & Habits Mode (macOS)

> **Shelf:** Core Workspaces &nbsp;|&nbsp; **Best For:** Calm deep-work sprints, customizable distraction nudges, Morning Brief daily goal check-ins, private Activity insights, weekly **Nova Wrapped**, and Companion Achievements.

**Focus & Habits** turns Nova Chat into a warm, guilt-free focus coach that keeps all your work habits 100% private on your Mac.

---

## 1. What's Enabled in This Mode

| Tool | Behavior in Focus & Habits |
|---|---|
| **Focus Buddy (`⌃⌥F`)** | **Automatic (Managed)** — Timed focus blocks (5–90 min, default 25 min), customizable distraction nudges, streaks, and AI session recaps. |
| **Animated Mood Menu Bar Icon** | **Automatic (Managed)** — Subtle live animations reflecting your state (*Calm, Focus, Drifting, Thinking, Milestone, Offline*). |
| **Activity Tracking (`/analyze`)** | **Optional (Available — Off until you consent)** — Local app-duration tracking so you can reflect on your day or week privately. |
| **Morning Brief** | **Optional (Available)** — Once-a-day check-in recapping yesterday and setting your **one key goal today**. |
| **Nova Wrapped (`/wrapped`)** | **Available** — Weekly highlight card with focus time, top apps, streaks, and work personality label. |
| **Companion Achievements** | **Available** — 15 milestone badges with celebratory toasts. |

*(Default Persona: Supportive, grounded focus and habits coach—helps you build steady momentum without guilt.)*

---

## 2. Step-by-Step: Running a Focus Buddy Session

### 1. Tune Your Settings (**Settings → Focus**)
- **Session length:** **5–90 minutes** (default **25 minutes**).
- **Nudge delay:** Continuous distraction time before Nova nudges you (**1–30 minutes**, default **3 minutes**).
- **Nudge style:** **Gentle** *(default)*, **Snarky**, or **Drill Sergeant**.
- **Distraction apps:** Pre-loaded with 14 common apps (*Discord, Steam, Epic Games Launcher, RiotClientServices, Battle.net, Spotify, Netflix, Twitch, Telegram, WhatsApp, Messages, TikTok, VLC*). Add or remove any Mac app name!
  - *Smart rules:* Code editors (VS Code, Xcode, Cursor, Rider), terminals (Terminal, iTerm2, Warp, Ghostty), and writing/doc apps (Pages, Numbers, Keynote, Word, Notion, Obsidian, Notes) count as **Focus** apps. **Web browsers intentionally stay Neutral** so researching in Safari/Chrome never triggers false nudges!
  - Stepping away (idle time) pauses the distraction clock automatically.
- **Post an AI recap:** Keep **On** for a concise `<120`-word recap in a new chat when your session finishes.
- Click **Save**.

### 2. Start & Complete a Block
1. Press **`⌃⌥F`** (`Control + Option + F`) from any app—or click Menu bar → **Start focus session (streak: N)**.
2. If you linger in a listed distraction app past your delay, a non-focus-stealing, click-through, screen-share-hidden nudge glides in (at most once every 5 minutes).
3. Switch straight back to a Focus app to trigger a celebratory **Great Escape** line!
4. Finishing the block increments your **Focus Streak** by `+1` and posts your AI recap! *(Stopping early resets the streak—unless shielded by **Streak Freezes** earned in Boss Arena!)*

---

## 3. Step-by-Step: Setting Up Morning Brief

1. Open **Settings → Focus** → scroll to **Morning Brief**.
2. Set **Morning Brief** to **On** and choose your 24-hour **Brief time** (default **`08:00`**).
3. Click **Save**.
4. Each morning on or after your Brief time, Nova opens **`Morning Brief - YYYY-MM-DD`**, recaps yesterday's activity and focus, and asks:
   > *"What's the one thing you want to get done today?"*
5. Type your answer and press **`Return`**. Nova pins **`Today: <your goal>`** right in the menu bar with a one-click **`Start focus block on this goal`** launcher directly below it!

---

## 4. Step-by-Step: Private Activity Insights (`/analyze`)

**Activity Tracking stays strictly OFF until you explicitly consent.**

1. Enable via Menu bar → **Track My Activity** (or **Settings → Activity → Track my activity → On**) and accept the one-time consent prompt.
2. In **Settings → Activity**:
   - **Capture window titles** *(On by default on macOS)*: Requires **Screen Recording** permission (`Open Screen Recording settings` button right on that page) to capture specific document/tab titles. Without Screen Recording, Nova still logs frontmost **app names** cleanly and leaves window titles blank.
   - **Let the AI use my activity when I ask about it** *(On by default)*: Lets you ask naturally *"Summarize my day"* or *"What did I do yesterday?"*.
   - **Keep records for:** Auto-prunes older logs (`1–365 d`, default **30 days**).
   - **Delete all activity data…:** Wipes all local activity logs instantly.
3. **Ask about your time anytime:**
   - Menu bar shortcuts: **Summarize My Day** or **Analyze Last 7 Days**.
   - Chat commands: `/analyze today`, `/analyze yesterday`, `/analyze week`, `/analyze 14d`, or `/analyze 6h`.
   *(Nova's own windows are never logged, and 5+ minutes of idle time isn't counted.)*

---

## 5. Weekly Nova Wrapped (`/wrapped`) & 15 Achievements

- **Nova Wrapped:** Type **`/wrapped`** (or click **Nova Wrapped** in the menu bar) to view your 7-day focus time, completed sessions, longest streak, **Top 3 apps**, your **Work Personality Label** (*Warming Up, Marathon Mind, Sprint Specialist, Night-owl Deep Worker, Early Bird Builder, Morning Momentum, Afternoon Grinder,* or *Evening Focuser*), plus a copyable summary and optional privacy-safe 1-line AI flourish.
- **15 Companion Achievements:** 12 core badges (*First Words, Focus Starter, Five-Day Streak, Deep Worker, Night Owl, Early Bird, Quick Thinker, Meeting Minutes, Good Listener, Study Buddy, Source Scholar, Wrapped Regular*) + 3 Boss Arena badges (*First Blood, Combo King, Slayer*). Toggle popups anytime in **Settings → Other → Show achievements**.

---

## 6. Quick Shortcuts & Commands in Focus & Habits

| Action | Mac Shortcut / Command |
|---|---|
| Start / Stop Focus Buddy | **`⌃⌥F`** |
| Open Weekly Nova Wrapped | Type **`/wrapped`** |
| Summarize Today / Week / Custom Range | **`/analyze today`**, **`/analyze week`**, **`/analyze 14d`** |
| Click-Through / Slide Hide | **`⌥ Option`** / **`⌃ Control`** *(tap alone)* |

---

*Previous: **[◈ Study & Screen](study-and-screen.md)** &nbsp;|&nbsp; Next: **[⚔ Boss Arena Mode →](boss-arena.md)***
