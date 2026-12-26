# Privacy, Your Data & Uninstalling (macOS)

Nova Chat is built **local-first**: by default, your conversations, voice, documents, screen captures, and daily habits never leave your Mac. There is no Nova Chat account, no cloud sync, and **zero telemetry**.

---

## 1. What Stays on Your Mac vs. What Goes Online

| Data Type | When Using **Local AI** *(Default)* | When Using an **Online API** *(Optional)* |
|---|---|---|
| **Chat messages & replies** | Stays 100% on your Mac (`127.0.0.1`). | Sent to the API service you chose (OpenAI, Anthropic, Gemini, OpenRouter, Groq, or custom URL). |
| **Uploaded Reference Files** | Read locally on your Mac. | Relevant excerpts are sent to the API service for models where **Read uploaded files** is checked. |
| **Voice & Speech (Whisper + Silero VAD)** | Transcribed 100% locally in memory—**audio is never saved to disk**. | Still transcribed 100% locally on your Mac; only the resulting text is sent as your message. |
| **Live Captions** | Runs locally in memory; **never written to disk**. | If **Translate captions to** is enabled, caption lines are sent to your API for translation (after a one-time warning). |
| **Meeting Notes** | Audio is transcribed in memory only (max 3 hours) and summarized locally. | Only the summarized transcript chunks go to your API. Full transcripts are **not** saved unless you check **Save full transcript**. |
| **Live Screen Vision** | Screenshots exist **only in RAM** and are discarded right after the reply. Nova Chat's own windows are excluded. | Screenshots are sent to your vision-capable API only when Vision is ON and relevant. |
| **Activity Tracking & Ask My Day** | **Off by default.** Requires your explicit consent. Stored only on your Mac (auto-expires after 30 days by default). | Still stored locally; only sent when you explicitly ask about your activity (`/analyze`, `/askday`, or Smart Intent)—after a **one-time cloud warning**. |
| **Read Replies Aloud** | Uses macOS's built-in offline `/usr/bin/say` voices. Nothing leaves your Mac. | Still 100% offline on macOS. |
| **API Keys** | Not used. | Saved inside `usersettings.json` with strict user-only macOS file permissions (`0600`). Nova does **not** touch macOS Keychain, so you never get nagging Keychain popups after updates! |

### When Does Nova Chat Use the Internet?
With **On this Mac** selected, Nova Chat only connects to the internet to:
1. Download `llama.cpp`, the Gemma 4 model, the optional Vision projector (`mmproj`), Whisper, and Silero VAD on first setup.
2. Check GitHub Releases for a newer Nova Chat version when you open **Settings**.

---

## 2. Where Your Data Lives on macOS

Jump straight to your data folder anytime in Finder via **Settings → About → Open data folder**.

All personal files live inside **`~/Library/Application Support/NovaChat/`**:

| File or Folder | What's Inside |
|---|---|
| `usersettings.json` | All your preferences, shortcuts, mode settings, and user-only (`0600`) API keys |
| `chats/` | One `.json` file per saved conversation (atomic writes prevent corruption) |
| `models/` | Local AI `.gguf` models, vision `mmproj`, Whisper `.bin` speech models, and Silero VAD (`ggml-silero-v5.1.2.bin`) |
| `llama.cpp/` | Local `llama-server` engine (when downloaded from GitHub fallback) |
| `activity/` | Daily local activity logs (only created if you opt into Activity Tracking) |
| `focus-sessions.jsonl` | Focus Buddy timing summaries (durations & counts only—no app names or titles) |
| `quizzes.json` | Saved Quiz Me & Quiz Blitz flashcards and spaced-repetition schedule |
| `achievements.json` | Unlocked Companion Achievements |
| `boss-battles.json`, `progression.json`, `daily-quests.json`, `loot.json`, `streak-freezes.json`, `contracts.json`, `brain-dumps.json`, `energy-map.jsonl`, `sparring-scorecards.json`, `devils-advocate.json`, `speech-coach.jsonl`, `quiz-blitz.json`, `time-capsules.json` | Play & Mastery progress, XP, cosmetics, and Time Capsules |
| **`~/Library/Logs/NovaChat/llama-server.log`** | Local model startup & diagnostic log (openable in Console.app) |
| **`~/Library/LaunchAgents/com.novachat.NovaChat.plist`** | Fallback Run-at-Startup plist (only created if macOS `SMAppService` isn't available for an ad-hoc build) |

> **Tip — Backing Up Your Data:** Quit Nova Chat (`⌘Q`), then copy `~/Library/Application Support/NovaChat` (you can skip the large `models/` folder to keep backups tiny).

---

## 3. Deleting Specific Data

- **Delete individual or all chats:** Menu bar → **Chats ▸** → **Manage Chats…** → select chats (`⌘A` for all) → **Delete**.
- **Delete all Activity Tracking logs:** Open **Settings → Activity** → click **Delete all activity data…**.
- **Delete the local ~5 GB AI model to free disk space:** Open **Settings → AI model** → click **Delete model**.

---

## 4. Uninstalling Nova Chat Completely

### Step 1: Remove the App
1. Click the Nova Chat menu bar icon → **Quit Nova Chat** (or press **`⌘Q`**).
2. Drag **Nova Chat** from `/Applications` to the **Bin (Trash)**.

### Step 2: Optional — Delete All Chats, Settings, Models & Reset Permissions
To wipe all personal data, logs, startup plist, and macOS privacy permissions cleanly, run these commands in **Terminal**:

```sh
rm -rf ~/Library/Application\ Support/NovaChat ~/Library/Logs/NovaChat ~/Library/LaunchAgents/com.novachat.NovaChat.plist
tccutil reset All com.novachat.NovaChat
```

*(If `llama.cpp` was installed via Homebrew and you no longer need it, you can also run `brew uninstall llama.cpp`.)*

---

## 5. Responsible Use

- **Uncensored default local model:** The default local Gemma 4 E4B build is uncensored and will not refuse prompts. You are responsible for how you use it.
- **Audio recording consent:** Listening to Mac audio or recording meetings transcribes other people's voices. Ensure you have any consent required by local laws or workplace policies.
- **Screen-share hiding:** Hiding Nova from screen sharing is designed as a privacy convenience for presentations and recordings—always follow the rules of any meeting, exam, or interview you take part in.

---

*Previous: **[Settings Reference](settings-reference.md)** &nbsp;|&nbsp; Next: **[Troubleshooting & FAQ →](troubleshooting-and-faq.md)***
