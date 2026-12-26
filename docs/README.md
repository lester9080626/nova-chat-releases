# Nova Chat for macOS — Complete User Guide

> **Version:** v1.9.4 &nbsp;|&nbsp; **Platform:** macOS 14 Sonoma & macOS 15 Sequoia (Apple Silicon) &nbsp;|&nbsp; **Owned by VLT**

Welcome to the official **Nova Chat** user documentation for Mac! Whether you just dragged Nova Chat into Applications or want to master all **11 App Modes**, this guide explains every feature in warm, plain, everyday language—no technical background required.

---

## What Is Nova Chat?

**Nova Chat** is a private, translucent AI companion that lives quietly in your Mac's **menu bar** (no Dock icon!) and floats above every app—including full-screen apps and across every Space—whenever you need it.

- **Private & offline by default:** Nova Chat runs an AI brain (`Gemma 4` via `llama.cpp`) and speech recognition (`Whisper`, Apple Metal-accelerated) right on your Mac. Your chats, voice, files, and screen stay on your Mac—no account or subscription needed.
- **Cloud AI optional:** Prefer **OpenAI, Anthropic (Claude), Google Gemini, OpenRouter, Groq**, or any OpenAI-compatible service? Plug in your API key in seconds.
- **Hidden from screen sharing:** On by default—you see Nova Chat on your screen, while Zoom, Microsoft Teams, Google Meet, Discord, OBS, QuickTime recordings, and macOS screenshots do not.
- **11 tailored App Modes:** Instead of crowding your screen with dozens of controls you don't need, Nova Chat adapts its menu bar, Settings, and persona to match what you're doing right now.

---

## Which Mode Should I Choose?

Not sure which mode to pick first? Follow this quick map:

```mermaid
flowchart TD
    Start["What do you want to do right now?"] --> Q1{"Writing, chatting, or<br/>working with documents?"}
    Q1 -- "Everyday questions & quick writing" --> M1["✦ Everyday Chat"]
    Q1 -- "Studying notes, slides, or on-screen work" --> M4["◈ Study & Screen"]

    Start --> Q2{"In a live call, meeting,<br/>or practicing a talk?"}
    Q2 -- "Live call / interview copilot" --> M2["◉ Conversation"]
    Q2 -- "Meeting notes, captions & read aloud" --> M3["♫ Meetings & Voice"]
    Q2 -- "Rehearsing a tough conversation or debate" --> M7["◎ The Sparring Ring"]

    Start --> Q3{"Trying to focus, beat procrastination,<br/>or track your day?"}
    Q3 -- "Calm focus timer, Morning Brief & habits" --> M5["◷ Focus & Habits"]
    Q3 -- "Turn dreaded tasks into RPG boss fights" --> M6["⚔ Boss Arena"]
    Q3 -- "60s flashcard blitzes & 5-min task wheel" --> M8["⚡ Brain Arcade"]
    Q3 -- "Recover lost focus, brain dump & energy map" --> M9["◐ Flow Radar"]

    Start --> Q4{"Unwinding, customizing,<br/>or want everything at once?"}
    Q4 -- "Future-self letters, themes & cozy journal" --> M10["✧ Companion Lounge"]
    Q4 -- "Unlock all 34 tools at once" --> M11["❖ All Features"]
```

> **Good to know:** Switching modes **never deletes** your chats, settings, files, XP, or streaks. Switch modes anytime from the menu bar icon (**Switch Mode…**).

---

## Documentation Index

### Start Here
| Guide | What You'll Learn |
|---|---|
| **[Getting Started](getting-started.md)** | Mac requirements, downloading & installing `.dmg` (including macOS Gatekeeper *"Open Anyway"*), macOS permissions, First-Time Setup, and your first 5 minutes |
| **[Everyday Basics](everyday-basics.md)** | Chat window anatomy, Menu Bar icon, Click-Through (`⌥`), Slide Hide/Show (`⌃`), Screen-Share Hiding, managing/searching/exporting chats, and Interactive Product Tours |
| **[Keyboard Shortcuts & Slash Commands](shortcuts-and-commands.md)** | Printable quick-reference cheat sheet of every Mac global shortcut (`⌃ ⌥ ⇧ ⌘`), in-window key, and `/command` |

### All 11 App Modes (Detailed Step-by-Step Guides)
Start with the **[App Modes Overview & Comparison Matrix](modes/README.md)**, or jump directly to any mode:

| Shelf | Mode | Best For |
|---|---|---|
| **Core Workspaces** | **[✦ Everyday Chat](modes/everyday-chat.md)** | Clean typing chat, Quick Ask (`⌃⌥Q`) in any app, and chatting with your files |
| **Core Workspaces** | **[◉ Conversation](modes/conversation.md)** | Distraction-free live call & interview copilot with Mac Audio listening, Screen Vision, and locked screen-share safety |
| **Core Workspaces** | **[♫ Meetings & Voice](modes/meetings-and-voice.md)** | Hands-free voice chat, automatic 6-section Meeting Notes, Live Captions (+ translation), and Read Replies Aloud |
| **Core Workspaces** | **[◈ Study & Screen](modes/study-and-screen.md)** | Live Screen Vision tutor, uploaded study materials, Quick Ask, and Quiz Me spaced-repetition flashcards |
| **Core Workspaces** | **[◷ Focus & Habits](modes/focus-and-habits.md)** | Focus Buddy sprints, customizable nudges, Morning Brief daily goals, Activity insights, Nova Wrapped, and 15 Achievements |
| **Play & Mastery** | **[⚔ Boss Arena](modes/boss-arena.md)** | Turning dreaded chores into multi-step Boss Fights with HP, combos, Focus Crits, XP & Levels, Daily Quests, Streak Freezes, and Contracts |
| **Play & Mastery** | **[◎ The Sparring Ring](modes/sparring-ring.md)** | Practicing tough real-world talks out loud, 0–100 scorecards, live Speech Coach HUD, and 3-round Devil's Advocate debates |
| **Play & Mastery** | **[⚡ Brain Arcade](modes/brain-arcade.md)** | 60-second Quiz Blitz (with Pop-Quiz My Screen & Audio Trivia) and Procrastination Roulette 5-minute wheel sprints |
| **Play & Mastery** | **[◐ Flow Radar](modes/flow-radar.md)** | Instant "Where Was I?" recaps, 60-second Brain Dump Sorter, `/askday` private history search, and Weekly Energy Map |
| **Play & Mastery** | **[✧ Companion Lounge](modes/companion-lounge.md)** | Future-self Time Capsule Letters (Then vs. Now), 16-item Cosmetic Wardrobe, Audio Journal, Milestone Seals, and optional Nova Cameos |
| **Full Workspace** | **[❖ All Features](modes/all-features.md)** | Every tool unlocked in one workspace, custom feature toggles, and power-user combinations |

### Cross-Mode Feature Deep Dives
| Guide | What You'll Learn |
|---|---|
| **[AI Models & Model Chaining](features/ai-models-and-chaining.md)** | Using the local AI on your Mac, connecting OpenAI / Claude / Gemini / OpenRouter / Groq, using Ollama or LM Studio, and chaining up to 7 models in **Settings → Chain** |
| **[Speech, Captions & Read Aloud](features/speech-and-audio.md)** | Typing vs. Speech vs. Speech Only, listening to Mac audio (macOS 14.2+) vs. microphone, Whisper models + Metal GPU, Custom Words, Smart Turn-Taking, Live Captions, and Read Replies Aloud |
| **[Live Screen Vision & Reference Files](features/screen-vision-and-files.md)** | On-Ask vs. Live Watch, Screen Recording permission, cursor zoom, before/after frames, adding PDFs/Office docs/notes, Source Budget, and per-model file access |

### Reference & Support
| Guide | What You'll Learn |
|---|---|
| **[Settings Reference](settings-reference.md)** | Plain-English explanation of all 16 macOS Settings pages, Login Items / Run at Startup, In-App Updates, and Settings → About |
| **[Privacy, Data & Uninstalling](privacy-and-data.md)** | What stays on your Mac, macOS permissions explained, what goes to cloud APIs, exact Library paths, backing up data, and clean uninstall steps |
| **[Troubleshooting & FAQ](troubleshooting-and-faq.md)** | Step-by-step fixes for Gatekeeper warnings, resetting permissions after updates (`tccutil`), audio/speech issues, screen vision, local model logs, and copying system info |

---

*Next: **[Getting Started →](getting-started.md)***
