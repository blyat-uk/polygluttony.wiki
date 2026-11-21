Polygluttony works on one folder at a time. This page covers what it reads, what it writes, and what happens to your subtitle files on the way.

## Opening a folder

- Click **Open folder** on the welcome screen, or press <kbd>Ctrl</kbd>+<kbd>O</kbd> (<kbd>Cmd</kbd> on macOS).
- Or drag a folder onto the window, on any page. Dropping an `.ass` file opens the folder it's in.
- On **Episodes**, **Switch folder ▾** lists your recent folders, plus **Open another…** and **Close folder**.
- The welcome screen lists up to 10 **Recent folders**. Click one to reopen it; hover it for **Remove**, or use **Clear all**. Removing a folder from the list doesn't touch the folder.
- Folders called `translate`, or with "season" in the name, are listed under the show's name. `…/Ranger Wars/Season 1/translate` shows as **Ranger Wars**.

## What gets read

- **Only `.ass` files**, and only those **directly in the folder**. Subfolders are ignored, and so are `.srt`, `.ssa` and `.vtt` files.
- Files that are already translations are skipped: anything with `.warning.` in its name, and anything ending in the target language's tag, such as `.eng.ass` or `.en.ass` for English, when its source sits next to it.

If Polygluttony says there are no subtitle files in the folder, check that the files really are `.ass` and aren't in a subfolder.

Copied new episodes in while the folder was open? Press **Rescan** on **Episodes**.

## The folder's settings

The top of **Episodes** sums up the folder's settings in one line, like "Chinese → English · World type: Xianxia · Tone: Xianxia". **Edit** opens them. They start open the first time you open a folder, so you can check what was detected.

![Episodes in a new folder, with the settings open: source and target language, world type and tone](images/episodes.png)

| Setting | What it's for |
|---|---|
| **Source language** | Detected from the text the first time you open the folder. Change it if the guess is wrong. |
| **Target language** | What to translate into. Changing the pair also makes it the default for new folders. |
| **World type** | Chinese sources only: xianxia, wuxia, historical or modern. Steers the [glossary](Glossary#world-type) and sets the tone. |
| **Tone** | How the dialogue reads. See [Tones](Tones). |
| **Lines to translate** | The folder's styles, each with a tick, a sample line and how many lines it adds across the folder. Untick a style to keep its lines as they are. Only shown when there's something to choose or explain. See [Which lines are translated](#which-lines-are-translated). |

The settings wait while a run is going in the folder. They're remembered per folder, in Polygluttony's own data folder, along with whether the glossary tick next to the button is on and which styles you unticked. Which episodes are ticked isn't kept: every time a folder opens, the episodes without a translation are ticked.

Opening a folder writes nothing into it. Files appear there once you build a glossary or translate.

## Which lines are translated

Typeset releases carry far more lines than the dialogue. A sign that moves across the screen is often one line per frame, sometimes twice over for a border layer, and karaoke effects split every song into syllables. Polygluttony sends the model only what needs translating:

| Lines | What happens |
|---|---|
| Lines in a ticked style | Translated. |
| The same sign, frame after frame | Translated once. Every frame gets that translation, each with its own position and effects. "The same" means the same words, style and actor, placed on screen (`\pos`, `\move`, a clip) with no gap between the frames, or a copy on another layer at the same moment. Spoken lines that say the same thing, like "I see.", are each translated on their own, even back to back. |
| Karaoke effects (Effect `fx`, one line per syllable) | Kept as they are. A syllable on its own can't be translated. A whole lyric line, even one timed with `\k`, is translated like any line; untick its style (often **OP** or **ED**) to keep the song as it is. |
| Drawings (`\p1`) and lines with no words | Kept as they are. |
| Lines in a style you unticked | Kept as they are. |

For example, the first episode of one typeset release has 8,264 lines, and 289 of them are translated.

![Lines to translate: each style with a tick, a sample line and its count, and what is always kept](images/episodes-lines.png)

The **Lines** column on **Episodes** and the time estimate count only the lines to translate, and the glossary step reads the same lines. In the episode window, the line count says how many lines the file has in all.

Signs are translated in their own style, so they keep their font. If that font has no letters for your target language, or a sign is revealed by a mask drawn around the original words, untick its style to keep those signs as they are.

## What gets written

Everything Polygluttony writes into your subtitle folder:

| File | What it is |
|---|---|
| `Episode 01.eng.ass` | The translation |
| `Episode 01.warning.eng.ass` | A translation that still has problems; see [Reading the results](Reading-the-Results) |
| `glossary.json` | This folder's [glossary](Glossary) |
| `.polygluttony/glossary-meta.json` | What Polygluttony knows about the glossary: where each term came from, the NEW tags, which episodes it has read, and the show name for **Look up names online** |
| `.polygluttony/glossary-history/` | The last 10 versions of the glossary, for [Restore an earlier version…](Glossary#undo-and-earlier-versions) |
| `glossary-reference.json` | Terms taken from translations you already had; see [The glossary](Glossary#start-from-translations-you-already-have) |
| `glossary.prev.json` | Only from 2.x: the old single backup. Nothing writes it any more; it shows up in **Restore an earlier version…** until you delete it. |

The `.polygluttony` folder is hidden on macOS and Linux. On Windows you'll see it. It's safe to delete. You lose the NEW tags, which terms are yours, the show name, the glossary's history and its record of which episodes it has read, but `glossary.json` keeps every term.

Each episode's result (its status, open issues and translated lines) is kept in Polygluttony's data folder instead, so **Review** and **Resume** still work after a restart. See [Privacy & your data](Privacy-and-Your-Data#where-your-data-lives).

**Output names:** the source name, minus any language tag it already had, plus the target's tag. With Chinese → English:

| Source | Output |
|---|---|
| `ep01.ass` | `ep01.eng.ass` |
| `ep01.chi.ass` | `ep01.eng.ass` |
| `ep01.ass`, with problems left | `ep01.warning.eng.ass` |

An episode has one output at a time. Writing the clean one removes the `.warning` one, and the other way round. **Mark episode done** in the episode window renames the `.warning` file to the clean name.

> [!WARNING]
> Translating an episode again **overwrites** its earlier translation without asking; the button only says how many it replaces. Rename or move a translation you've edited by hand before re-running it.

Fixes made in the episode window are more careful: if the file was changed in another editor since Polygluttony wrote it, it says so instead of overwriting it.

## What happens to your subtitles

Your source file is only ever read, never changed. In the translated copy:

**Translated:** the text of the `Dialogue:` lines described in [Which lines are translated](#which-lines-are-translated).

**Kept exactly:** `[Script Info]`, `[V4+ Styles]`, each line's layer, start and end time, style, actor, margins and effect, and every line that isn't translated.

**Tags:** override tags like `{\an8}` and `{\pos(…)}`, and comments in braces like `{=8}`, are taken out before translating and put back afterwards. A tag at the start or end of a line goes back exactly there. A tag in the middle of a line goes back at the same relative position, which can put it next to a slightly different word, since a translation rarely has the same word order.

**Changed:**

- `Comment:` lines are left out.
- The `[Fonts]`, `[Graphics]` and `[Aegisub Project Garbage]` sections are left out. **If your file embeds fonts, the translation won't.** Keep the fonts installed, or attach them when you mux.
- Dialogue is sorted by start time.
- The file is saved as UTF-8 (with a byte-order mark), and gains the comment `; Translated at home with Polygluttony` under `[Script Info]`.

**Encodings:** source files can be in any common encoding: UTF-8, UTF-16, GBK/GB18030, Big5, Shift-JIS, EUC-KR. Polygluttony detects which.
