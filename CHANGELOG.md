# Changelog

All notable changes to Nova Chat are documented here, newest version first.

## [Unreleased]

## [1.9.4] — About Settings Page & VLT Ownership

### Added

- **Settings → About page.** Added a new **About** tab in Settings (available in every App Mode) with a cosmic hero header, feature highlights, application/platform/runtime details, open-source acknowledgements, and **Copy system info** / **Open data folder** actions.
- **VLT ownership & app metadata.** Displays **Owned by VLT** and copyright details in Settings → About and in the macOS application bundle metadata.

## [1.9.3] — Public Release Repository Update

### Changed

- **Updated in-app updater repository.** Pointed the macOS update checker (`UpdateChecker`) and release workflows to the renamed public repository `lester9080626/nova-chat-mac-releases`.

## [1.9.2] — Constellation Card Launch Screen

### Added

- **Constellation Card Launch Screen.** Added a frameless, centered floating cosmic launch screen (`360 × 400` logical px) matching Nova Chat's dark cosmic palette.
- **3-Phase Star Assembly & Loading Sequence.** Features a multi-depth twinkling starfield, swirling luminous star particles with curved motion trails that assemble the Nova AI icon and peak with a 4-point star flare, a smooth cyan-to-violet-to-pink circular progress ring (`0% → 100%`) tied to real startup milestones, and a gentle fade handoff into the Mode Picker or Chat window.
- **Skip & Accessibility.** Supports clicking or pressing `Esc` to skip immediately, and respects macOS Reduce Motion and Increase Contrast preferences with a clean, static fade and progress ring.

## [1.7.4] — Better Chat Grounding, Context-Aware Sources & Per-Model File Access

### Added

- **Per-model uploaded-file access.** Added toggles in Settings so you can choose whether the base model and each individual chain model read uploaded reference files.

### Changed

- **Shared, context-budgeted chat requests.** Unified Windows and macOS chat request assembly to enforce clean user/assistant turn alternation, trim oldest turn pairs to fit the active context window, and give chain models a compact recent-history slice with a clearer handoff format.
- **Smarter source retrieval & conversation grounding.** Combined the latest message with lower-weighted recent conversation context when ranking uploaded file passages, skipped attaching unrelated passages when nothing matches in chat, and added conversation-grounding guidance so replies stay focused on your latest message.
- **Cleaner live-speech context.** Kept only non-dispatched background speech in the live-speech context block so already-sent spoken turns are no longer duplicated in the system prompt.

## [1.7.3] — Speech Reliability & Noise-Gate Fixes

### Fixed

- **Apple Silicon Metal warmup.** Enabled the best-effort GPU shader warmup on Apple Silicon Macs when GPU speech processing is active so the first spoken phrase runs at warm GPU speed.
- **Quieter silence & trailing words.** Raised the noise-gate floor so room noise is not amplified before voice detection, and preserved short trailing words spoken right after a 12-second continuous-speech split.
- **Preserve dictation on recovery & mic-off.** Kept accumulated Speech Only dictation across audio device-switch or capture-error recovery, flushed pending Speech-mode turns when turning off the microphone, removed accidental sending of typed drafts, and handled finalization errors cleanly when stopping the listener.

## [1.7.2] — UI/UX & Accessibility Redesign

### Changed

- **Unified dark palette & contrast.** Updated non-chat windows, cards, borders, and controls to a consistent purple-dark palette (`NovaTheme` / `Palette`) with WCAG-checked text and control boundary contrast.
- **Left-hand Settings navigation.** Replaced the wrapped Settings tab row with an accessible left-hand navigation list supporting Up/Down/Home/End keys, a 2px focus ring, clear selection cues, and post-interaction field validation.
- **Accessible chat composer & toolbar.** Grouped the Vision, Microphone, and Send buttons into a single-tab-stop toolbar with Left/Right arrow navigation, added shape cues alongside colours for active states, improved input border contrast, and added VoiceOver live-region announcements when listening starts or stops.
- **Safer confirmations & persistent toasts.** Updated Delete confirmations to focus **Keep** by default (with **Delete** styled destructively), made Achievement and Focus toasts persistent with an explicit **Close** button, suppressed toasts while modal dialogs are open, and converted fixed row heights to flexible minimum heights for text scaling.

## [1.7.1] — Hide Tray Icon

### Added

- **Hide tray icon (opt-in, off by default).** Added a **Hide tray icon** checkbox on **Settings → Appearance**. When enabled and a **Show/Hide** shortcut is set, closing Settings hides the menu bar icon (at startup the icon is always shown until Settings is closed again). A warning appears if no **Show/Hide** shortcut is set, keeping the menu bar icon visible.
- **Chat window right-click menu.** While the menu bar icon is hidden, right-clicking the chat window opens a menu with **Settings…** and **Quit Nova Chat** (when off, right-click behavior is unchanged).

## [1.7.0] — Companion Achievements, Quiz Me, Source Librarian, Read Replies Aloud & Live Captions

### Added

- **Companion Achievements.** Twelve on-device milestone badges with a one-time first-launch
  history backfill summary card, sequential non-focus-stealing unlock toasts (hidden from screen
  sharing), a twelve-badge section on **Nova Wrapped**, and a **Show achievements** toggle in
  **Settings → Other** (on by default; badges still record silently when off).
- **Quiz Me.** Generate flashcards from reference sources or any chat reply (`/quiz`), save selected
  cards locally, and review due cards daily with SM-2 spaced repetition (**Again**, **Hard**,
  **Good**, **Easy**), a **Quiz: N due** menu bar item, and an optional launch reminder.
- **Source Librarian.** Automatically splits large reference sources into passages and ranks the
  most relevant ones per message instead of truncating at 12,000 characters, with a configurable
  **Source budget** slider (`12,000`–`48,000` characters) in **Settings → Instructions**.
- **Read Replies Aloud.** Speaks finished replies using your Mac's built-in voice (on-device), with
  voice and speed controls in **Settings → Voice**, a menu bar toggle, a customizable stop
  shortcut (**⌃⌥S**), and self-speech suppression while listening to Mac audio.
- **Live Captions.** Optional floating click-through caption bar (hidden from screen sharing)
  showing up to three lines of live recognized speech while listening, with optional single-line
  translation in **Settings → Input**.
- **Speech processing (GPU / CPU).** Choose in **Settings → Other** whether on-device speech
  recognition runs on Apple Metal (**GPU**, recommended) or strictly on **CPU**.

### Changed

- **Speech speed and accuracy.** Faster speech decoding and improved multilingual detection accuracy.
- **Conversation Mode preset.** Updated for live job interviews to also turn off **Read replies
  aloud**, **Live captions**, **Show achievements**, and **Animated tray icon** alongside
  **Vision**, **Activity tracking**, **Smart Intent**, **Focus Buddy**, and **Morning Brief**
  (every turned-off feature can be switched back on individually in Settings).

## [1.6.1] — Conversation Mode

### Changed

- **Conversation Mode preset.** Renamed the one-click preset on **Settings → Other** from
  **Interview Mode** to **Conversation Mode** (same behavior, updated button label and description).

## [1.6.0] — Morning Brief, Meeting Notes, Quick Ask & Interview Mode

### Added

- **Morning Brief.** Optional daily check-in (off by default under **Settings → Focus**, default
  `08:00`) that opens a `Morning Brief - YYYY-MM-DD` chat on the first launch after your brief
  time with yesterday's activity and focus summary, asks *"What's the one thing you want to get done
  today?"*, displays `Today: <goal>` in the menu bar menu, and lets you start a 25-minute focus
  block on it when Focus Buddy is enabled.
- **Meeting Notes.** **Record meeting** in the menu bar menu records Mac audio in memory only,
  transcribes on device (with a 3-hour auto-stop and consent reminder), and writes structured notes
  (**Summary**, **Decisions**, **Action items**, **Open questions**, and **Follow-up email draft**)
  in a new `Meeting - YYYY-MM-DD HH:MM` chat, with an optional **Save full transcript** setting in
  **Settings → Input**.
- **Quick Ask.** Press **⌃⌥Q** in any app to send highlighted text to Nova Chat with a preset
  (**Explain**, **Make polite**, **Summarize**, **Translate to English**, or **Reply to this**)
  while restoring your clipboard afterwards. Configure shortcut and default preset in **Settings →
  Shortcut**.
- **Nova Wrapped.** Weekly summary card (**Nova Wrapped** in the menu bar menu or `/wrapped`)
  showing focus time, top 3 apps, longest focus streak, personality label, copy-as-text export,
  and an optional one-line AI flourish.
- **Mood menu bar icon.** Updates the menu bar icon and hover tooltip to show Nova Chat's current
  mood (**Drifting**, **Milestone**, **Focus**, **Listening**, **Thinking**, **Offline**, **Calm**),
  with an **Animated tray icon** toggle in **Settings → Appearance**.
- **Interview Mode preset.** New **Settings → Other** page with a one-click **Interview Mode**
  button that configures Speech on Mac audio (**Small** model, **Balanced** turn-taking, microphone
  on), turns off Vision, Activity tracking, Smart Intent, Focus Buddy, and Morning Brief, sets
  **Fixed** layout, and enables **Hide from Screen Sharing** while leaving **Instructions** and
  **Sources** untouched.

## [1.5.1] — Focus Buddy

### Added

- **Focus Buddy.** Optional timed focus blocks (5–90 minutes, default 25) started from the menu bar icon or **⌃⌥F**, with customizable **Distraction apps**, **Gentle**, **Snarky**, or **Drill Sergeant** nudges, great-escape lines, streak tracking, and an end-of-session AI recap posted in a new chat (`Focus session - YYYY-MM-DD`). Off by default under **Settings → Focus** (requires activity tracking consent).
- **Non-intrusive nudge toast.** Displays nudges near the top of the screen without activating, taking keyboard focus, or capturing mouse clicks, and remains hidden from screen sharing.

## [1.5.0] — Position-Aware Slide Hide/Show & Unified App Icon

### Added

- **Position-aware slide hide and show.** Pressing your Hide/Show shortcut (**⌃ Control** by
  default) or toggling **Show Chat Window** in the menu bar smoothly slides the chat window off
  the screen edge matching its current position: **Top** (or **Center / Center** default) slides
  up off the top edge, **Bottom** slides down off the bottom edge, **Middle Left** slides off the
  left edge, and **Middle Right** slides off the right edge. Pressing the shortcut again mid-slide
  reverses smoothly.
- **Compact pull-back arrow tab.** While hidden, a small inward-pointing arrow tab stays docked
  flush along that edge so you can click it (even when Click-Through is on) or press your shortcut
  to slide Nova Chat back into view. It never steals focus and respects **Always on Top** and
  **Hide from Screen Sharing**.

### Changed

- **Unified Nova Chat app icon.** The macOS app bundle (`.icns`), menu bar icon, and window icon
  now match the Windows Nova AI icon.

## [1.4.6] — Live Screen Vision & Smart Speech Turn-Taking

### Added

- **Live Screen Vision.** Click the new **Eye** button (next to the input box, or beside the
  microphone in Speech and Speech only modes), press **⌃⌥V**, or choose **See Screen** in the
  menu bar menu so Nova Chat can see your screen live while you type or listen to speech. Nova
  Chat's own overlay is excluded from captures, and images stay in memory only.
- **Live (On-Ask) and Live Watch modes.** **Live (On-Ask)** attaches live screen frames whenever
  you type or speech is heard (including before & after frames when the screen changes
  mid-sentence, and optional 1:1 cursor zoom). **Live Watch** also comments proactively when a
  meaningful change settles on screen.
- **Vision settings.** **Settings → Vision** picks the mode, capture area (full screen or active
  window only), image detail, before/after frames, cursor zoom, and Live Watch cooldown. With the
  local Gemma 4 model, enabling Vision downloads the companion `mmproj` projector automatically.
- **Smart speech turn-taking.** Mid-sentence pauses merge automatically, standalone filler is
  skipped, and continuations while a reply is streaming cancel and merge cleanly. Choose
  **Immediate**, **Balanced**, or **Patient** in **Settings → Input**.

## [1.4.5] — Clearer, Steadier Speech

### Changed

- **Better pickup for quiet and soft speech.** Soft first syllables get extra pre-roll, quiet
  speech is gently levelled before detection, and mumbled or unfamiliar words are no longer
  dropped prematurely.
- **More natural phrase breaks.** Brief pauses (~0.9 s instead of ~0.45 s) no longer split a
  sentence mid-thought, and longer speeches can run up to 30 seconds per phrase.
- **Cleaner multi-channel and surround audio.** Single-channel streams pass straight through
  without extra copying, silent mic channels no longer attenuate active ones, and 5.1/7.1 system
  audio focuses on Front L/R/Center so surround effects don't dilute dialogue.
- **Steadier automatic language detection.** Short phrases (< 1.5 s) keep the current language
  instead of flipping on low-confidence guesses.
- **Faster speech recognition on Apple silicon.** Whisper uses Metal GPU acceleration when
  available, and Mac audio capture handles sample-rate or device changes more reliably.

## [1.4.4] — More Accurate Speech

### Added

- **Speech model choice.** **Settings → Input → Speech model** picks Small, Medium or Large.
  Bigger models mishear less but take longer to type each phrase.
- **Custom words.** **Settings → Input → Custom words** lists names and terms that get misheard,
  so Whisper spells them the way you wrote them.

### Changed

- **Speech is recognized more accurately.** The default speech model is now Small instead of Base
  (about 190 MB, downloaded the first time), and Whisper weighs several wordings of each phrase
  instead of taking the first guess.
- **A microphone's sound is cleaned up.** Rumble and handling noise are filtered out, and quiet
  phrases are brought up to a usual loudness before they are recognized.
- **Detect automatically no longer flips language on short phrases.** It only picks from the
  languages Nova Chat offers, and keeps the last language it was sure of until it is sure of another.
- **Guesses that are probably noise are no longer typed.** Phrases Whisper was unsure of, or that
  are only your custom words repeated, are dropped.

## [1.4.3] — Speech Only Sends on Stop

### Changed

- **Speech only sends when the microphone is turned off.** Instead of sending each phrase at a
  pause, everything said while the microphone is on is sent as one message once it's turned off.

## [1.4.2] — Microphone Toggle

### Added

- **Speech only input mode.** **Settings → Input → Speech only** never shows the message box, only
  the microphone button, which turns listening on and off.
- **Microphone shortcut.** Tap **⌘ Command** on its own in any app to turn the microphone on and
  off. It can be changed or turned off in **Settings → Shortcut**.

### Changed

- **The microphone button turns listening on and off without changing the input mode.** In
  **Speech**, the message box shows while the microphone is off. Whether it was on is remembered
  for the next launch.
- **Typing hides the microphone button.** Choose **Speech** or **Speech only** in **Settings →
  Input** to listen.

## [1.4.1] — Refreshed Dark Theme

### Changed

- **Refreshed dark theme.** Nova Chat's dark palette has refined contrast, more surface and text
  shades, and new warning, success and accent colours, applied consistently across the chat
  window, Manage Chats, Settings, the setup window and message dialogs.

## [1.3.0] — Reply Scrolling and Chat Bubble Fixes

### Added

- **Reply-by-reply scrolling.** Left (**←**) and right (**→**) arrows appear beside each reply so
  you can step back to an earlier reply and forward again without leaving the window. Only the
  current reply is fully visible; the others collapse out of the way.
- **Keyboard shortcuts for scrolling.** **Shift+Up** and **Shift+Down** step to the previous and
  next reply from any app once Input Monitoring is allowed. The shortcuts are configurable in
  **Settings → Shortcut** alongside the show/hide and click-through shortcuts.

### Fixed

- **Prompter's bubble collapse.** Sent messages now collapse correctly when the view scrolls to a
  different reply; previously they could remain expanded.
- **Prompter's chat alignment.** The user's sent messages now align consistently with the AI's
  reply bubble side setting.
- **Prompter's bubble appearance.** Visual polish — padding, border radius and colour of the
  user's message bubble corrected.
- **Responder's bubble appearance.** Visual polish — the AI's reply bubble padding and layout
  corrected.

## [1.2.1] — Error Message Improvements

### Fixed

- **Model name in error messages.** When llama-server or an online API fails to reply, the error
  message now includes the name of the model that was being reached, making it easier to identify
  which provider or model file caused the problem.

## [1.2.0] — In-App Update Checker

### Added

- **In-app update checker.** The bottom of every Settings page shows the current version and
  checks whether a newer release is available on GitHub. When one is found, the label says so and
  an **Update** button downloads its disk image and opens it in Finder, ready to drag onto
  Applications. When Nova Chat is already up to date, the button is disabled and the label
  confirms it.

## [1.1.3] — Remove Keychain Dependency

### Changed

- **API keys moved from Keychain to `usersettings.json`.** Nova Chat no longer uses the macOS
  Keychain to store API keys. Keys are now written to `usersettings.json` in
  `~/Library/Application Support/NovaChat`, which is readable only by the current user. macOS
  will never prompt to allow keychain access for Nova Chat, including after updates. Users
  upgrading from 1.1.2 or earlier need to re-enter their API keys in **Settings → AI model**;
  the old **Nova Chat** keychain items can be deleted in Keychain Access.

## [1.1.2] — Shortcut Permission Fix

### Fixed

- **Shortcut key bugs.** The click-through shortcut (⌥ Option) and the show/hide shortcut
  (⌃ Control, added in 1.1.1) could misfire or fail to register correctly in certain conditions.
  Both shortcuts now behave reliably.

## [1.1.1] — Show/Hide Window Shortcut

### Added

- **Show/hide window shortcut.** Tap **⌃ Control** on its own from any app to hide the chat
  window, and tap it again to bring it back. Replies and speech recognition continue while the
  window is hidden. The shortcut is configurable in **Settings → Shortcut** (a lone modifier, a
  key with Control/Option/Command, or a function key; Delete turns it off).
- **Show Chat Window menu item.** The menu bar icon's menu now has a **Show Chat Window** item,
  checked while the window is on screen. Clicking it toggles the same as the shortcut.

## [1.1.0] — Model Chain

### Added

- **Model chain.** **Settings → Chain** (a new settings page) lets you add up to 6 models
  through which each message passes before the base model replies. Messages travel from the last
  model added to the first, with each reply handed on to the next, and the first model's output
  goes to the base model that answers in the chat. Only the base model's reply is shown or saved.
- **Chain model configuration.** Each chain model is either **On this Mac** (any
  OpenAI-compatible local server such as llama-server, LM Studio or Ollama) or an **Online API**,
  with its own base URL, optional API key, model ID, and system instructions (for example
  *"Translate this message into English."*). API keys for chain models are stored in
  `usersettings.json`.
- **Chain flow option.** **Message + Previous Prompt** sends the user's original message together
  with the previous chain model's reply to the next model. **Previous Prompt only** (the default)
  sends only the previous reply, so each model works on a progressively transformed version.
- **Chain status display.** While chain models are processing, the status line reads *"Chain model
  N is working…"*, and an error from any chain model is shown in the chat bubble instead of
  proceeding to the base model.
- **Sources shared with the chain.** Source files attached on **Settings → Instructions** are
  sent to every model in the chain as well as the base model; the system instructions on that page
  go only to the base model.

## [1.0.1] — Input Monitoring Prompt, Font Settings and Layout Controls

### Added

- **Input Monitoring permission prompt.** When the click-through or show/hide shortcut watcher is
  denied by macOS, the status hint under the message box now names the affected shortcuts and
  directs you to **System Settings → Privacy & Security → Input Monitoring** to allow Nova Chat.
  The shortcuts start working as soon as permission is granted, without restarting the app.
- **Font settings.** **Settings → Appearance** now includes a font family picker and bold, italic,
  and underline toggles. Text was always bold before this release; bold stays on by default. Font
  size was already adjustable.
- **Markdown / plain text toggle.** A **Markdown / Plain text** switch appears above the AI's
  reply so you can switch between formatted Markdown (headings, lists, code blocks) and plain text
  without opening Settings. The same choice is mirrored in the menu bar icon's menu as **Format
  Replies as Markdown**.
- **Adjustable reply bubble width.** **Settings → Appearance** adds a **Bubble width** slider
  that controls how wide the AI's reply bubble can grow as a percentage of the window's inner
  width (50–100%).
- **Dynamic window position mode.** **Settings → Layout → Window position mode** can be set to
  **Dynamic**: while click-through is on, the window moves to whichever half of the screen (top
  or bottom) is away from the click, so it stays out of your way as you work in the app behind it.
- **Dynamic reply bubble position mode.** **Settings → Layout → Reply bubble position mode** can
  be set to **Dynamic**: while click-through is on, the bubble moves to whichever side of the
  window (left or right) is away from the click.
- **Reply bubble alignment.** **Settings → Layout** adds a **Reply bubble alignment** option
  (Left, Center, Right) so you can pin the bubble to a fixed side independent of Dynamic mode.

### Fixed

- **Screen sharing bug.** The window's hide-from-screen-sharing state is now applied correctly on
  launch and after settings changes.
- **Chat bubble width.** The AI's reply bubble now expands to the full available width when no
  explicit width limit is set.
- **Microphone mode disabling input box.** The text input box now correctly becomes read-only
  while speech input is active, and becomes editable again when speech is stopped.
- **Listening label while mic is on.** The "Listening…" label under the message box now shows and
  hides correctly when the microphone starts and stops.

## [1.0.0] — Initial Release

### Added

- **Menu bar icon.** Nova Chat lives in the macOS menu bar as a purple chat bubble with three
  dots. There is no Dock icon. Clicking the icon opens its menu; the chat window appears
  automatically on launch.
- **Floating chat window.** A semi-transparent window that sits above every app, including
  full-screen ones. Opacity is adjustable in **Settings → Appearance**.
- **Always on Top.** The window stays above all other apps and on every Space by default. Toggle
  it from the menu bar icon's menu.
- **Click-through mode.** Tap **⌥ Option** (configurable) to let your clicks pass through the
  chat window to whatever is behind it. Tap again to turn it off. A hint under the message box
  says when it is on. The shortcut is configurable in **Settings → Shortcut**.
- **Hide from Screen Sharing.** The chat window is left out of screen shares, screenshots and
  recordings by default. A green or red dot under the message box shows the current state. Toggle
  it from the menu bar icon's menu.
- **Local AI via llama.cpp.** The first-run **Welcome to Nova Chat** setup window offers to
  download and install llama.cpp (via Homebrew if available, otherwise from GitHub, ~30 MB) and a
  Gemma 4 E4B model from Hugging Face (~5 GB). Downloads can be paused and resumed. Replying from
  a local model needs no internet after setup.
- **Online API support.** Switch to any OpenAI-compatible service — OpenAI, Anthropic (Claude),
  Google Gemini, OpenRouter, Groq, or any other — by entering a base URL, API key, and model ID
  in **Settings → AI model**. Local servers such as LM Studio or Ollama work the same way.
- **Speech input.** Whisper speech recognition runs on-device, so nothing said is sent anywhere
  to be turned into text. Choose **Sound playing on this Mac** (Mac audio — apps, videos, calls;
  requires macOS 14.2 or later) or **A microphone** in **Settings → Input**. Eleven languages are
  supported (English, Filipino, Spanish, Portuguese, French, German, Japanese, Korean, Chinese,
  Hindi, Indonesian) plus automatic language detection. What is said is transcribed and sent each
  time the speaker pauses. The speech model (~140 MB) is downloaded the first time speech is
  started.
- **Instructions and sources.** **Settings → Instructions** holds a custom system prompt that
  tells the AI who it is and how to reply (replacing the default warm diary companion). Add PDF,
  Word (.docx), PowerPoint (.pptx), Excel (.xlsx), OpenDocument, and text files (`.txt`, `.md`,
  `.csv`, `.json`, `.yaml`, `.xml`, `.html`, `.log`) as sources; up to 12,000 characters of
  source content are sent with every message.
- **Saved chats.** Every conversation is saved locally in `chats/` the moment you send a message,
  named after the first message. **Chats** in the menu bar icon's menu lists the 25 most recent.
  **Manage Chats…** shows all of them with Open, Rename (or F2), and Delete.
- **New Chat** in the menu bar icon's menu starts a fresh conversation while keeping previous ones
  accessible.
- **Settings window** with six pages: **AI model** (local model or online API), **Appearance**
  (text size, font size, opacity), **Layout** (window and bubble position), **Input** (Typing or
  Speech, audio device, language), **Shortcut** (click-through key), and **Instructions** (system
  prompt and sources).
- **API keys in Keychain.** API keys entered in Settings are stored in the macOS Keychain.
  (Moved to `usersettings.json` in 1.1.3.)
