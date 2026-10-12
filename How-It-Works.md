Here's what happens between opening a folder and getting translated files, in order. Everything except the glossary is automatic.

## 1. Reading the folder

When you open a folder, Polygluttony reads the `.ass` files in it, without using any AI:

- **Source language:** it counts which writing system the dialogue uses (Han characters, Hangul, kana, Cyrillic…) and picks the most common one.
- **World type** (Chinese only): it counts genre keywords such as 修仙 and 金丹 (xianxia), 江湖 and 内力 (wuxia), or 皇帝 and 朝廷 (historical). No hits means modern. The world type decides which terms the glossary focuses on and sets a matching [tone](Tones).

You can change both on the **Project** page.

## 2. The glossary (optional)

A glossary is a list of names and terms with one agreed translation each, so 叶长生 is "Ye Changsheng" in every episode. Polygluttony builds it with up to three AI steps:

1. **Extract names** reads every line and pulls out characters, places, techniques, items, organizations and cultivation terms.
2. **Normalize** fixes inconsistent spellings and drops terms too generic to be useful.
3. **Web search** (optional) looks up the names fans already use for this show, so your glossary matches the wikis.

The result is a `glossary.json` in your folder. You can edit it in the app or in any text editor. More: [The glossary](Glossary).

## 3. Translating

Each episode is cut into batches of lines (100 per batch by default). Each batch goes to your **Translate** model together with:

- the glossary terms that appear in those lines, marked as required translations;
- the last few lines before the batch, so the model has context;
- your tone.

Before sending, Polygluttony takes out the formatting tags (`{\an8}`, `{\pos(…)}` and so on) and tags every line with a numbered marker. When the reply comes back it checks the markers. If the model dropped, merged or reordered lines, the good part is kept and the rest is sent again. The tags then go back where they were.

Afterwards, any line still containing untranslated source text gets a quick clean-up pass.

## 4. Verifying

When an episode is translated, Polygluttony checks it in two stages:

1. **A drift check, with no AI.** It compares source and translation line by line: questions that stopped being questions, glossary terms that went missing, lines that are far too short or long.
2. **An AI spot-check.** Your **Verify** model reads a sample of lines from the start, middle and end of the episode and flags any translation that has nothing to do with its original.

Flagged parts are translated again, up to twice. Anything still wrong is listed for you as issues, and the file is saved with `.warning.` in its name. There's no quality score. More: [Reading the results](Reading-the-Results).

## The five AI steps

Each of the five jobs above is a "step" on the **Connections** page. They can all use one model, or each its own.

| Step | Part of | What it does |
|---|---|---|
| **Extract names** | Glossary | Finds names and terms in your subtitles |
| **Normalize** | Glossary | Fixes spellings, drops generic terms |
| **Web search** | Glossary | Looks up names fans already use (optional) |
| **Translate** | Translation | Every line, plus clean-up passes |
| **Verify** | Translation | Checks each file, flags lines to redo |

![The Connections page with a different model on some steps](images/connections.png)

## What reaches the AI

Only dialogue text, glossary terms, your tone and the prompt. File names, folder paths, styles, timings and fonts never leave your computer. Details: [Privacy & your data](Privacy-and-Your-Data).
