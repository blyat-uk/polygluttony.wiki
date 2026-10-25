Everything Polygluttony tells the AI is in a prompt you can read and change on the **Prompts** page (Ctrl+4). Most people never need to. It's there for when you want a house style, a different register, or stricter rules.

![The Prompts page](images/prompts.png)

## What you can change

| Group | Prompts | Used for |
|---|---|---|
| **Translation** | Chinese → English, Generic (any pair) | Translating every line. Chinese → English is used for that pair; every other pair uses Generic. |
| **Tones** | Standard, Xianxia, Wuxia, Comedic, Funny | The style text added to the translation prompt. See [Tones](Tones). |
| **Glossary** | Find names, Tidy up (one per category), Look up names online, Import from translated episodes | Building and improving the [glossary](Glossary). Each is named after the step or action that uses it. |
| **Verify** | Verify | The AI spot-check after translating |

## Placeholders

Some prompts have placeholders that Polygluttony fills in before sending. They're shown as chips above the editor: green with ✓ when present, amber when a required one is missing. Hover a chip to see what it's replaced with; click it to insert it at the cursor.

| Prompt | Placeholder | Filled with |
|---|---|---|
| Chinese → English | `{GLOSSARY}` | The glossary terms that appear in the lines being sent. Remove it and the glossary never reaches the model. |
| Chinese → English | `{TONE}` | The folder's tone text |
| Generic | `{source_language}`, `{target_language}` | Language names, like "Chinese" and "English" |
| Generic | `{localization_style}` | The folder's tone text |
| Find names | `{world_type}` | The folder's world type: xianxia, wuxia, historical or modern |
| Find names | `{reference_terminology}` (optional) | Terms from **Import from translated episodes**, if you've imported any |
| Find names | `{source_language}`, `{target_language}` (optional) | Language names, as above |
| Tidy up | `{world_type}` | As above |
| Look up names online | `{donghua_title}`, `{world_type}` | The show name you enter for the lookup (it starts as the folder's name), and the world type |

Placeholders work in all-caps or all-lowercase. **Save** stays disabled while a required one is missing.

## Editing

- Edit the text and press **Save** (or Ctrl+S). A changed prompt is marked **edited**, in the list and above the editor.
- **Discard edits** throws away what you haven't saved. If you pick another prompt or leave the page with unsaved edits, Polygluttony asks first.
- **Load from file…** puts the text of a `.txt`, `.md` or `.prompt` file (UTF-8, up to 1 MB) in the editor. Press **Save** to keep it.
- **Restore default** goes back to the built-in prompt straight away. The message that follows has an **Undo** button for about 10 seconds, which brings your version back. Save or discard unsaved edits first.
- Changes apply from the **next run**, to **every folder**.

> [!TIP]
> Leave the parts about line markers alone. The translation prompts explain the numbered markers Polygluttony puts on every line. If the model stops copying them back, every batch fails its check and gets sent again.

## Where your versions live

Changed prompts are plain text files in the `prompts` folder inside Polygluttony's data folder (see [Privacy & your data](Privacy-and-Your-Data#where-your-data-lives)), for example `prompts/translate.zh-en.txt` or `prompts/tones/xianxia.txt`. Prompts you haven't changed aren't stored there, so they update with new versions of the app.

Your changed prompts travel with **Export setup…** on the Models page. See [Moving to another computer](Connecting-a-Model#moving-to-another-computer).
