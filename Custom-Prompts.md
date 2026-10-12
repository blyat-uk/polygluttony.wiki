Everything Polygluttony tells the AI is in a prompt you can read and change on the **Prompts** page. Most people never need to. It's there for when you want a house style, a different register, or stricter rules.

![The Prompts page with the Chinese → English prompt open](images/prompts.png)

## What you can change

| Group | Prompts | Used for |
|---|---|---|
| **Translation** | Chinese → English, Generic (any pair) | Translating every line. Chinese → English is used for that pair; every other pair uses Generic. |
| **Tones** | Standard, Xianxia, Wuxia, Comedic, Funny | The style text added to the translation prompt. See [Tones](Tones). |
| **Glossary** | Extraction, Normalize (one per category), Personalize, Reference extract | Building the [glossary](Glossary). Personalize is the online name lookup. |
| **Verify** | Drift check | The AI spot-check after translating |

## Placeholders

Some prompts have placeholders that Polygluttony fills in before sending. They're shown as chips above the editor: green with ✓ when present, amber when a required one is missing. Click a chip to insert it at the cursor.

| Prompt | Placeholder | Filled with |
|---|---|---|
| Chinese → English | `{GLOSSARY}` | The glossary terms that appear in the lines being sent. Remove it and the glossary never reaches the model. |
| Chinese → English | `{TONE}` | The selected tone's text |
| Generic | `{source_language}`, `{target_language}` | Language names, like "Chinese" and "English" |
| Generic | `{localization_style}` | The selected tone's text |
| Extraction | `{world_type}` | xianxia, wuxia, historical or modern |
| Extraction | `{reference_terminology}` (optional) | Your imported reference terms, if any |
| Normalize | `{world_type}` | As above |
| Personalize | `{donghua_title}`, `{world_type}` | The first line you typed in the lookup box (the show's name), and the world type |

Placeholders work in all-caps or all-lowercase. **Save** stays disabled while a required one is missing.

## Editing

- Edit the text and press **Save**. A changed prompt gets a **Modified** badge and a dot in the list.
- **Load from file…** replaces the text with a `.txt`, `.md` or `.prompt` file (UTF-8, up to 1 MB).
- **Restore default** deletes your version and goes back to the built-in one. You can't undo it, so copy your text somewhere first if you might want it back.
- Changes apply from the **next run**, to **every folder**.

> [!TIP]
> Leave the parts about line markers alone. The translation prompts explain the numbered markers Polygluttony puts on every line. If the model stops copying them back, every batch fails its check and gets sent again.

## Where your versions live

Changed prompts are plain text files in the `prompts` folder inside Polygluttony's data folder (see [Privacy & your data](Privacy-and-Your-Data#where-your-data-lives)), for example `prompts/translate.zh-en.txt` or `prompts/tones/xianxia.txt`. Prompts you haven't changed aren't stored there, so they update with new versions of the app.
