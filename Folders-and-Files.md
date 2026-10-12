Polygluttony works on one folder at a time. This page covers what it reads, what it writes, and what happens to your subtitle files on the way.

## Opening a folder

- Click **Open folder**, or drag a folder onto the window.
- Folders you've opened are listed under **Recent folders** (up to 10). Click one to reopen it; hover it for **Remove**.
- Folders called `translate`, or with "season" in the name, are listed under the show's name. `…/Ranger Wars/Season 1/translate` shows as **Ranger Wars**.

## What gets read

- **Only `.ass` files**, and only those **directly in the folder**. Subfolders are ignored, and so are `.srt`, `.ssa` and `.vtt` files.
- Files that are already translations are skipped: anything with `.warning.` in its name, and anything ending in the target language's tag, such as `.eng.ass` or `.en.ass` for English.

If you see **No subtitle files found here**, check that the files really are `.ass` and aren't in a subfolder.

## The Project page

![The Project page: languages, world type, tone and file list](images/project.png)

| Setting | What it's for |
|---|---|
| **Source language** | Detected from the text the first time you open the folder. Change it if the guess is wrong. |
| **Target language** | What to translate into. Changing it also makes this pair the default for new folders. |
| **World type** | Chinese sources only: xianxia, wuxia, historical or modern. Steers the [glossary](Glossary) and sets the tone. |
| **Tone** | How the dialogue reads. See [Tones](Tones). |
| **File list** | What gets translated and scanned for the glossary. Files with a translation show **translated**. |

These settings are remembered per folder, in Polygluttony's own data folder. Nothing is written into your subtitle folder until you build a glossary or translate.

## What gets written

Everything Polygluttony writes goes next to your subtitles:

| File | What it is |
|---|---|
| `Episode 01.eng.ass` | The translation |
| `Episode 01.warning.eng.ass` | A translation that still has problems; see [Reading the results](Reading-the-Results) |
| `glossary.json` | This folder's [glossary](Glossary) |
| `glossary.prev.json` | A backup of the previous glossary, taken before a re-generate or an import |
| `glossary-reference.json` | Terms taken from translations you already had; see [The glossary](Glossary#start-from-translations-you-already-have) |

**Output names:** the source name, minus any language tag it already had, plus the target's tag. With Chinese → English:

| Source | Output |
|---|---|
| `ep01.ass` | `ep01.eng.ass` |
| `ep01.chi.ass` | `ep01.eng.ass` |
| `ep01.ass`, with problems left | `ep01.warning.eng.ass` |

> [!WARNING]
> Translating a file again **overwrites** its earlier translation without asking. Rename or move a translation you've edited by hand before re-running it.

## What happens to your subtitles

Your source file is only ever read, never changed. In the translated copy:

**Translated:** the text of every `Dialogue:` line, whatever its style.

**Kept exactly:** `[Script Info]`, `[V4+ Styles]`, and each line's layer, start and end time, style, actor, margins and effect.

**Tags:** override tags like `{\an8}` and `{\pos(…)}` are taken out before translating and put back afterwards. A tag at the start or end of a line goes back exactly there. A tag in the middle of a line goes back at the same relative position, which can put it next to a slightly different word, since a translation rarely has the same word order.

**Changed:**

- `Comment:` lines are left out.
- The `[Fonts]`, `[Graphics]` and `[Aegisub Project Garbage]` sections are left out. **If your file embeds fonts, the translation won't.** Keep the fonts installed, or attach them when you mux.
- Dialogue is sorted by start time.
- The file is saved as UTF-8 (with a byte-order mark), and gains the comment `; Translated at home with Polygluttony` under `[Script Info]`.

**Encodings:** source files can be in any common encoding: UTF-8, UTF-16, GBK/GB18030, Big5, Shift-JIS, EUC-KR. Polygluttony detects which.
