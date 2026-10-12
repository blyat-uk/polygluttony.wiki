## Before you start

- A model is connected, with a key if it needs one. See [Connecting a model](Connecting-a-Model).
- The files you want are ticked on the **Project** page. Translate works on that selection.
- The **Tone** is right. You can also change it at the top right of the Translate page.
- Optional: a [glossary](Glossary), if the source is Chinese.

## The Translate page

![The Translate page before a run: 19 files, 11,103 lines, an estimate and Start translation](images/translate.png)

The bar at the top sums up the job: files, lines, whether a glossary is used, and a rough time estimate. The estimate is a rule of thumb, not a measurement, so expect your model and thinking level to change it a lot.

Press **Start translation**. Each file moves through these states:

| State | Meaning |
|---|---|
| **Waiting** | Queued; starts when a slot frees up |
| **Translating…** | Batches of lines are going to the model |
| **Retranslating…** | Redoing part of the file: a batch that came back broken, or lines the checks flagged |
| **Cleaning up…** | Re-sending lines that still contain source-language text |
| **Verifying…** | The verify checks are running |
| **Done** | Translated and checked, nothing left to flag |
| **Needs a look** | Saved, but with issues to review. Click the row to see them. |
| **Failed** | Stopped by an error, or cancelled. Nothing was saved for this file. |

The **Progress** column shows lines done and the current batch, such as `200/414 · batch 1/3`. An amber `↺` counts the retries. The bar underneath tracks the whole run, and only moves when a batch actually comes back. Nothing is smoothed or estimated.

![A run in progress: the first batch of both episodes is back, 400 of 787 lines done](images/translate-running.png)

## Watching an episode live

Double-click any episode, or hover it and click the eye icon, to open it in its own window:

![The episode window: translated lines above, the batch being sent shimmering below](images/episode-window.png)

You see every line with its time, the original and the translation. Lines in the batch being sent shimmer until it comes back. Lines being redone show their old text dimmed. A line that couldn't be translated says *not translated*, and a flagged line has an amber marker; hover it to read the issue.

The window follows the batch being sent. Scroll away and a **Jump to live** button brings you back. It keeps working after the run ends, until you start another run or close the app.

## When it's done

![After the run: Translated 2 files — 2 clean, both marked Done](images/translate-done.png)

A summary line tells you how it went: *Translated 2 files — 2 clean.* Each translation is saved next to its source, as `name.eng.ass`, or `name.warning.eng.ass` if issues remain. For what to do with **Needs a look**, see [Reading the results](Reading-the-Results).

## Cancelling

**Cancel** stops the run straight away. Files already **Done** keep their output. Files in progress become **Failed** and nothing is written for them, because a file is only saved once it's finished. Files that hadn't started stay **Waiting**.

## Translating again

- Every ticked file is translated from scratch. There's no resume, and a file that already has a translation is translated again.
- The new translation **overwrites** the old one with the same name.
- Polygluttony doesn't delete the other variant. If an earlier run left `ep01.warning.eng.ass` and a new one comes out clean as `ep01.eng.ass`, both stay. Delete the one you don't want.
- Once every file in a folder is translated, **Translate** in the side rail is greyed out. To translate them again anyway, tick the files on the **Project** page and press **Translate now**.

## Logs

**Logs** at the bottom right opens a panel with what's happening under the hood: lines parsed, each request with its time and token counts, clean-up results, and why a part was retranslated. It keeps the last 500 lines, clears when a new run starts, and isn't saved anywhere.

![The log panel: lines parsed, then each request with its model, time and tokens](images/translate-logs.png)

## One job at a time

A translation and a glossary build can't run at once. Starting one while the other runs gives "another operation is already running".
