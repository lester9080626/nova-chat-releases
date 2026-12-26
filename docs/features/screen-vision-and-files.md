# Live Screen Vision & Reference Files (macOS)

Give Nova Chat real-world context by letting it **see what's on your Mac screen** or **read your own PDFs, Office documents, and notes**—privately on your Mac by default.

---

## 1. Live Screen Vision

Available in **Conversation**, **Study & Screen**, **The Sparring Ring**, **Brain Arcade**, **Flow Radar**, and **All Features**.

> **One-time macOS Permission:** Live Screen Vision requires **Screen Recording** permission (`System Settings → Privacy & Security → Screen Recording`). If it isn't enabled yet, open **Settings → Vision** and click **Open Screen Recording Settings**.

### How to Turn Screen Vision On or Off
1. Click the **👁 Eye button** next to the message box (or beside the microphone while listening).
2. Press **`⌃⌥V`** (`Control + Option + V`) from any app.
3. Click the Nova menu bar icon → **See Screen ▸** and choose:
   - **Off** — No screen capture.
   - **Live (See on Ask & Speech)** *(On-Ask)* — Looks at your screen whenever you send a message or speak a question.
   - **Live Watch (Proactive Commentary)** — Same as Live, **plus** Nova watches for meaningful screen changes and offers helpful commentary automatically.

*(First-time local download: With Nova's local Gemma 4 model, turning on Vision automatically downloads the matching ~945 MB `mmproj` file once to `~/Library/Application Support/NovaChat/models`.)*

### Customizing Vision in **Settings → Vision**

| Setting | Default | What It Does |
|---|---|---|
| **Capture area** | `Full screen` | Choose **Full screen** or **Active window only — sharper text and more private**. |
| **Only attach screen when prompt asks about it** | **ON** | Smart filter! Skips attaching screenshots on unrelated chats so replies stay fast, and attaches automatically when your prompt refers to what's on screen. |
| **Attach before & after frames** | **ON** | Captures both before and after views if your screen changes mid-sentence while typing or speaking. |
| **Include 1:1 zoomed crop around mouse cursor** | **OFF** | Adds a magnified 1:1 crop right around your pointer—great for tiny numbers, formulas, or code! |
| **Image detail (max edge)** | `1024 px` *(512–1600 px)* | Higher pixels read smaller text; lower pixels reply faster. |
| **Live Watch cooldown** | `6 s` *(3–30 s)* | Minimum seconds between proactive messages in **Live Watch** mode. |

### Privacy Guarantee
- Captured frames stay **strictly in RAM** and are discarded immediately after the reply—never saved to disk.
- Nova Chat's own floating windows are excluded from capture automatically.

---

## 2. Reference Files & Sources

Available in **Everyday Chat**, **Conversation**, **Study & Screen**, **The Sparring Ring**, **Brain Arcade**, **Flow Radar**, **Companion Lounge**, and **All Features**.

### Supported File Formats

| Category | Supported Extensions |
|---|---|
| **Documents & Slides** | `.pdf` *(selectable text)*, `.docx` *(Word)*, `.pptx` *(PowerPoint — slide-ordered)*, `.xlsx` *(Excel — sheet-ordered)*, `.odt`, `.odp`, `.ods` *(OpenDocument)* |
| **Web Pages** | `.html`, `.htm` *(visible text extracted cleanly)* |
| **Plain & Structured Text** | `.txt`, `.md`, `.csv`, `.json`, `.yaml`, `.yml`, `.xml`, `.properties`, `.log`, and other plain-text files |

*(Not supported: scanned image-only PDFs without selectable text, and legacy binary `.doc`/`.ppt`/`.xls` files—re-save those as `.docx`/`.pptx`/`.xlsx`.)*

### Step-by-Step: Adding & Managing Files
1. Open **Settings → Files** → click **Add files...** and pick files from Finder.
2. Nova checks each file immediately and shows its character count/status.
3. **Live updates:** Any edits you save to those files on your Mac are automatically re-read before your very next message!
4. **Source budget (`12,000` – `48,000` chars, default `12,000`):** When your combined files exceed the budget, Nova's **Source Librarian** automatically splits them into passages and pulls only the **most relevant passages** for your current question (also unlocking the **Source Scholar** achievement!).
5. **Model file access:** Toggle **Read uploaded files** individually for your **Base AI model** and each **Chained model** in **Settings → Files** (or **Settings → Chain**).
6. Click **Save**.

---

*Previous: **[Speech, Captions & Read Aloud](speech-and-audio.md)** &nbsp;|&nbsp; Next: **[All 11 App Modes Overview →](../modes/README.md)***
