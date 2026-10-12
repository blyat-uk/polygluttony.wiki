A glossary is your show's dictionary of names and terms, with one agreed translation each. With it, 叶长生 is "Ye Changsheng" in every episode, instead of "Ye Changsheng" in one and "Ye Chang Sheng" in the next.

Glossaries work with **Chinese sources**. Each folder has its own, saved as `glossary.json` next to your subtitles.

## The six categories

| Category | What goes in it |
|---|---|
| **Characters** | People: names, titles, forms of address |
| **Cultivation** | Realms, stages and energy systems (xianxia/wuxia) |
| **Skills** | Named techniques, moves and abilities |
| **Locations** | Places: sects, cities, realms, landmarks |
| **Items** | Objects: weapons, pills, artifacts, treasures |
| **Organizations** | Groups: clans, sects, factions, dynasties |

## Building your first glossary

Open your folder, then **Glossary** (or **Build a glossary** on the Project page). With no glossary yet, you get two ways to start:

![Build your glossary: generate from these subtitles, or import from existing translations](images/glossary-create.png)

**Generate from these subtitles** is the usual choice. It scans the files selected on the Project page. Two options:

- **Clean up & standardize** (on by default): fixes inconsistent spellings and drops terms too generic to be useful, using your **Normalize** model.
- **Look up established names online** (off by default): your **Web search** model looks up the names fans already use for this show on wikis and databases. A box appears where you type the show's name on the first line, plus any wiki links or notes. This option is greyed out until a model that can search is set up in [Connections](Connecting-a-Model#web-search).

Press **Generate glossary →** and watch the terms arrive, sorted into their categories:

![A glossary build in progress: 42 terms found so far, chips filling six category lanes](images/glossary-building.png)

The glossary is saved after every batch, so cancelling never throws away what was already found. When it's done, a **Glossary changes** dialog lists everything that was added.

![The Glossary changes dialog after a build: 43 terms added](images/glossary-changes.png)

## Start from translations you already have

If you have earlier episodes or a previous season translated the way you like, use them to steer the new glossary:

- Click **Choose files…** under **Import from existing translations** and pick those translated `.ass` files, **or**
- put them in a folder named `ref` inside your folder, or one or two levels above it. Polygluttony picks it up by itself and shows **ref/ folder detected**.

Polygluttony takes the English names and terms out of those files and shows them for review. Delete anything wrong, then press **Generate glossary →**. While extracting, the AI is told to use your reference wording wherever a term matches.

The reference terms are kept in `glossary-reference.json`. Open them again later with **Reference terms** in the glossary.

## Start from an existing glossary file

**Start from an existing glossary…** (or **Import glossary…** later) loads a `glossary.json` from another folder. This is handy for a new season of a show you've already done. The file can have the full format shown [below](#the-file), or just the six categories.

## Editing

![The glossary editor: 232 terms, the categories explained, search, and the add-term row](images/glossary-editor.png)

- **Change a translation:** double-click it, type, press <kbd>Enter</kbd>. <kbd>Esc</kbd> cancels.
- **Add a term:** pick the category, type the source term and its translation, press **Add term**.
- **Delete a term:** hover the row and click ✕.
- **Find a term:** **Search terms…** matches the source or the translation.

Every change saves straight away. To fix a source term or move a term to another category, delete it and add it again.

**Prefer your own editor?** **Open in editor** opens `glossary.json` in your system's default app. Save there and Polygluttony reloads it by itself.

**Export** saves a copy of the glossary wherever you like.

## Adding new episodes

When new episodes arrive, select them on the Project page, then **Update glossary**:

![Update glossary: append to glossary, or re-generate from scratch](images/glossary-update.png)

- **Append to glossary:** adds only terms you don't have yet. Every existing term keeps its translation, including the ones you edited.
- **Re-generate from scratch:** throws the current glossary away and builds a new one. Your current glossary is saved first as `glossary.prev.json`.

> [!CAUTION]
> With **Look up established names online** ticked, the lookup goes over the *whole* glossary, and its answers win. Even in **Append** mode it can change existing terms, including your own edits; the Append card says so while it's ticked. Leave it unticked when you append to a glossary you've corrected by hand.

**Getting the old glossary back:** `glossary.prev.json` holds one backup, so each re-generate or import replaces the last one. Bring it back with **Import glossary…** and pick `glossary.prev.json`. The glossary it replaces becomes the new backup, so nothing is lost either way.

## Normalize

**Normalize** in the glossary toolbar tidies the whole glossary with your **Normalize** model. It removes entries that are too generic to be useful (掌门, 山), and makes related terms match, so every 宗 becomes "Sect". It doesn't rewrite translations that are already fine.

Nothing is saved until you've reviewed it. A dialog shows what would be added, removed or modified; choose **Accept changes** or **Discard**.

## How translation uses it

- When you start a translation, Polygluttony loads `glossary.json` once. Edits made during a run apply from the next run.
- Each batch of lines gets only the terms that actually appear in it. The terms are marked inline, like `星汉[→Xinghan]`, and for Chinese → English also listed as **mandatory** translations.
- After translating, the [verify step](Reading-the-Results) checks that each term's agreed translation made it into the line. A miss counts toward drift.

## World type

The world type (xianxia, wuxia, historical or modern) is guessed from the subtitles when you open the folder. It tells the extraction which terms to focus on: cultivation realms for xianxia, sects and internal arts for wuxia, court titles for historical. Change it on the **Project** page if the guess is off.

## The file

`glossary.json` is plain JSON, so you can keep it in version control or share it:

```json
{
  "world_type": "xianxia",
  "terms": {
    "characters": { "叶长生": "Ye Changsheng", "司封师姐": "Senior Sister Sifeng" },
    "cultivation": {},
    "skills": { "东极紫电": "Eastern Pole Purple Lightning" },
    "locations": { "南山": "South Mountain" },
    "items": { "束妖索": "Demon-Binding Rope" },
    "organizations": { "侍鳞宗": "Scale Guard Sect" }
  }
}
```

A source term can only be in one category. Translations can't be empty or longer than 200 characters.
