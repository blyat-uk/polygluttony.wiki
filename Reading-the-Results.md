Every file gets checked after it's translated. You don't get a score. You get a list of specific issues, or nothing at all.

## Done, Needs a look, Failed

| State | File saved as | What it means |
|---|---|---|
| **Done** | `ep01.eng.ass` | Translated and checked. Nothing was flagged, or everything flagged was fixed on a retry. |
| **Needs a look** | `ep01.warning.eng.ass` | Saved, but some issues are left after the retries. |
| **Failed** | Nothing | An error stopped this file, or you cancelled. The reason is shown in the row and in **Logs**. |

## Seeing the issues

Click an amber **Needs a look** row on the Translate page. Each issue shows:

- its type, such as `DRIFT` or `UNTRANSLATED`;
- the line number;
- what's wrong;
- the source line (源) and the translation (→).

The [episode window](Translating#watching-an-episode-live) marks the same lines in amber. Hover a marker to read the issue.

> [!IMPORTANT]
> Issues are only kept in memory. They're gone once you start another run or close Polygluttony; only the `.warning.` file name is left behind. Go through them first.

## The issue types

**`DRIFT`** means the translation wandered away from the original. You'll see one of two things:

- *"the translation starts drifting from the original here"*: the automatic comparison found the translation going off track from this line on. Questions stopped being questions, glossary terms went missing, lines came out far too long or short.
- A sentence from the verify model, explaining why this line has nothing to do with its source.

**`UNTRANSLATED`** means *"line was not translated"*: the model kept getting this line wrong, so Polygluttony gave up on it. **The line is left out of the `.warning.` file.** You'll have to add it yourself. A file lists the first 10 of these, then *"…and N more untranslated lines"*.

## What the checks cover, and what they don't

**What the automatic checks look for**, under the file list on the Translate page, sums it up:

![What the automatic checks look for: drift, and lines that couldn't be translated](images/translate-checks.png)

Polygluttony already tried to fix every issue you see. Flagged parts were translated again, up to twice, before the file was saved.

The AI check is deliberately lenient. It reads a sample of lines from the start, middle and end of each episode and flags only translations that are clearly about something else. It doesn't judge style, and a **Done** file is not a proofread one. Watch it before you release it.

## Fixing a file that needs a look

1. Open `ep01.warning.eng.ass` in your subtitle editor, such as Aegisub.
2. Go to each flagged line and fix it. For untranslated lines, take the timing from the source file and add the line back.
3. Save it as `ep01.eng.ass`, and delete the `.warning.` file.

Or translate it again, after one of these:

- **Lots of drift:** try a stronger **Translate** model, a higher thinking level, or fewer **Lines per request**.
- **Names keep breaking:** check them in the [glossary](Glossary).
- **Many untranslated lines:** lower **Lines per request**. Local and smaller models especially do better with short batches.

Translating again overwrites the earlier output of the same name. See [Translating again](Translating#translating-again).
