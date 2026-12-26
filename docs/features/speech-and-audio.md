# Speech Input, Live Captions & Read Replies Aloud (macOS)

Nova Chat's entire voice pipeline runs **100% locally on your Mac**—powered by **Whisper** + **Silero VAD** (accelerated with Apple Metal) and macOS's built-in offline voices (`/usr/bin/say`). Nothing spoken ever leaves your Mac for transcription.

---

## 1. The Three Input Modes

In any speech-enabled mode (**Conversation**, **Meetings & Voice**, **Boss Arena**, **The Sparring Ring**, **Flow Radar**, **Companion Lounge**, or **All Features**), open **Settings → Input**:

| Input Mode | How It Works | Best For |
|---|---|---|
| **Typing** | Message box only. Microphone button is hidden and listening is off. *(Hidden in Conversation and Meetings & Voice.)* | Quiet typing and writing |
| **Speech** | Gives you both typing and hands-free voice! Click **🎤** or tap **`⌘ Command`** alone to toggle listening. While listening is ON, the message box hides and each phrase sends automatically on pause. Turn it OFF and the text box returns. | Live calls, videos, podcasts, and flexible chat |
| **Speech only** | No message box—only the **🎤 Microphone** button. Everything spoken while ON is gathered and sent as **one combined message** when you turn listening OFF. | Long thoughts or dictation without premature cutoffs |

*(Nova remembers whether listening was ON or OFF next time you launch.)*

---

## 2. Listening to **Mac Audio** vs. **A Microphone**

In **Settings → Input**, pick **Listen to**:

1. **Sound playing on this Mac (what apps play through the speakers or headphones)**
   - Uses Apple's native **Core Audio Process Taps** (**requires macOS 14.2 or later**) to transcribe Zoom, Teams, Google Meet, YouTube, or podcasts—**without opening your microphone**.
   - First time you enable it, macOS asks for **System Audio Recording Only** permission once.
2. **A microphone (an input)**
   - Listens to your own voice on any macOS 14.0+ Mac.
   - First time you enable it, macOS asks for **Microphone** permission once.

---

## 3. Fine-Tuning Speech Accuracy & Speed

Inside **Settings → Input** (and **Settings → Other**):

- **Language spoken:** **Detect automatically** or pick one of **11 languages** (*English, Filipino (Tagalog), Spanish, Portuguese, French, German, Japanese, Korean, Chinese, Hindi, Indonesian*). Selecting your spoken language directly is noticeably more accurate on short phrases!
- **Speech model (Whisper):** Downloaded automatically to `~/Library/Application Support/NovaChat/models` (alongside Silero VAD):
  - **Small — fast (~190 MB):** Fastest and lightest.
  - **Medium — more accurate (~540 MB):** Strong balance of speed and accuracy.
  - **Large — most accurate (~575 MB, `large-v3-turbo`)** *(macOS default!)*: Highest accuracy, running smoothly on Apple Silicon via Metal.
- **Responsiveness (Smart Turn-Taking):**
  - **Immediate:** Sends right away on every pause (`0 ms` hold).
  - **Balanced *(Recommended & default)*:** Merges mid-sentence pauses (~1.25 s) automatically, skips filler noise, and cancels/merges cleanly if you continue speaking right as Nova starts replying.
  - **Patient:** Waits longer (~2.2 s) during thoughtful, slower speech.
- **Custom words (up to 300 chars):** Comma-separated names, acronyms, or technical terms (`VLT, NovaChat, SwiftUI, Shyla`) so Whisper spells them accurately.
- **GPU vs. CPU Acceleration (**Settings → Other → Speech processing**):** Defaults to **GPU** (Apple Metal on Apple Silicon, automatic CPU fallback).

---

## 4. Floating Live Captions & Translation

Available in **Meetings & Voice**, **The Sparring Ring**, and **All Features**.

1. Open **Settings → Input** → scroll to **Live Captions**.
2. Check **Live captions**.
3. *(Optional)* Choose a target language under **Translate captions to** (`Off` or any of the 11 languages) for live translated subtitles.
4. Click **Save** and start listening (`⌘ Command` or **🎤**).
5. A sleek, **click-through**, shadowless, screen-share-excluded 3-line subtitle bar floats over every Space and full-screen app, fades gently during silence, and **never saves caption text to disk**. *(In The Sparring Ring, Speech Coach can subtly underline filler words in amber right inside Live Captions!)*

---

## 5. Read Replies Aloud (Offline macOS Voices)

Available in **Meetings & Voice**, **The Sparring Ring**, **Brain Arcade**, **Companion Lounge**, and **All Features**.

- **Quick toggle:** Menu bar → **Read replies aloud**.
- **Customize:** Open **Settings → Voice** → toggle **On/Off**, pick **System default** or any voice installed on your Mac (`/usr/bin/say`), and adjust **Speed** (`-2` Very slow to `+2` Very fast, default `0` Normal).
- **Natural speech cleanup & echo protection:** Automatically strips Markdown symbols and LaTeX math before speaking, and includes a built-in Mac-audio echo guard so Nova doesn't transcribe its own voice.
- **Stop speaking anytime:** Press **`⌃⌥S`** from any app, click **Stop speaking** in the menu bar, or send a new message.

---

*Previous: **[AI Models & Chaining](ai-models-and-chaining.md)** &nbsp;|&nbsp; Next: **[Live Screen Vision & Reference Files →](screen-vision-and-files.md)***
