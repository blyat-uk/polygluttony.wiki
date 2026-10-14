Click a problem to see the fix. The in-app **Help** page has a short version of the most common ones.

## Setting up

<details>
<summary><b>Connect fails: "… rejected this key"</b></summary>

The key is wrong, revoked, or cut short when you copied it. Copy it again from your provider: Anthropic keys start with `sk-ant-`, OpenAI keys with `sk-`, Google AI Studio keys with `AIza`.
</details>

<details>
<summary><b>Connect fails: "… doesn't recognise this model"</b></summary>

The provider doesn't offer that model name to your account. Pick one from the menu, or check the exact spelling if you typed it yourself.
</details>

<details>
<summary><b>"Can't reach Ollama / LM Studio … is it running?"</b></summary>

Start Ollama or LM Studio (in LM Studio, start its local server), then press **Retry**. If it runs on another machine or port, change the server address. If it says no models are installed, run `ollama pull <model>`, or download one in LM Studio.
</details>

<details>
<summary><b>"Couldn't reach … Check your internet connection or proxy."</b></summary>

Polygluttony couldn't get through to the provider at all. Check your connection, VPN or proxy. For an **Other** endpoint, check the URL. It usually ends in `/v1`.
</details>

<details>
<summary><b>"Look up established names online" is greyed out</b></summary>

It needs a model that can search the web. In **Connections**, turn on **Web search**, or give the Web search step a Claude, Gemini or OpenAI model. Local models can't search. See [Connecting a model → Web search](Connecting-a-Model#web-search).
</details>

## Importing a setup

Nothing changes when an import fails, except in the last case below. See [Moving to another computer](Connecting-a-Model#moving-to-another-computer).

<details>
<summary><b>"This isn't a Polygluttony export."</b></summary>

The file wasn't made by **Export…**, or it was damaged on the way. Pick the `.zip` exactly as Polygluttony saved it, without unzipping and re-zipping it. If that still fails, export again on the other computer.
</details>

<details>
<summary><b>"This export was made by a newer Polygluttony."</b></summary>

The file comes from a newer version than the one on this computer. Install the [latest release](https://github.com/blyat-uk/polygluttony/releases/latest), then import it again.
</details>

<details>
<summary><b>"The edited "…" prompt in this export can't be used"</b></summary>

One of the edited prompts in the file won't work in this version, for example because it's missing a placeholder this version needs. On the other computer, fix that prompt or reset it on the **Prompts** page, then export again.
</details>

<details>
<summary><b>"Your connections were imported, but the prompts couldn't be"</b></summary>

Your models, keys and settings are in, but the edited prompts couldn't be written to Polygluttony's data folder. The message says why, often a full disk or a folder you can't write to. Fix that, then import the same file again.
</details>

## Folders

<details>
<summary><b>"No subtitle files found here"</b></summary>

Polygluttony reads `.ass` files directly in the folder you open, not in subfolders. `.srt` and other formats aren't read: convert them to `.ass` first, in Aegisub or Subtitle Edit for example. Files that already look like translations (`.eng.ass`, `.warning.`) are skipped too.
</details>

<details>
<summary><b>The source language is wrong</b></summary>

Change it on the **Project** page. Languages written in the Latin alphabet can't be detected from the text, so those folders start with the last pair you used. See [Languages](Languages#how-the-source-language-is-detected).
</details>

<details>
<summary><b>The Glossary page says it isn't available for this language</b></summary>

Glossaries need a Chinese source. Check that **Source language** on the Project page is Chinese.
</details>

## Translating

<details>
<summary><b>Translate is greyed out</b></summary>

Hover it to see why:

- **Connect an AI model:** no model is set up, or the Translate or Verify step's model still needs its API key.
- **No untranslated files in this folder:** every file already has a translation. To translate them again, tick them on the **Project** page and press **Translate now**.
- **Open a folder first.**
</details>

<details>
<summary><b>"another operation is already running"</b></summary>

A glossary build and a translation can't run at the same time. Wait for the other to finish, or cancel it.
</details>

<details>
<summary><b>A file says "Needs a look"</b></summary>

It was saved as `….warning.eng.ass` with issues left after its retries. Click the row to see them. See [Reading the results](Reading-the-Results).
</details>

<details>
<summary><b>A file failed</b></summary>

The row shows the reason, and **Logs** has the details. The usual causes:

- **"translation cancelled":** you pressed **Cancel** while it was running. Nothing was saved for that file.
- **An API key error:** the provider rejected the key mid-run, which stops the whole run. Fix the key in **Connections**.
- **"HTTP 429" or timeouts that keep failing:** see the next item.
</details>

<details>
<summary><b>Lots of retries, timeouts or "HTTP 429"</b></summary>

The provider is rate-limiting you, or answers are taking too long. Open the step's **Tuning** in **Connections**:

- lower **Requests at once**;
- for timeouts, raise **Response timeout** or lower **Lines per request**.

Local models in particular need patience: the first request also loads the model.
</details>

<details>
<summary><b>The translated file is missing lines</b></summary>

Those lines couldn't be translated, and are listed as `UNTRANSLATED` issues. The file will be a `.warning.` one. Add the lines back by hand, or translate again with fewer **Lines per request**. See [Reading the results](Reading-the-Results#the-issue-types).
</details>

<details>
<summary><b>The translated file has no embedded fonts</b></summary>

The `[Fonts]` section isn't copied into translations. Keep the fonts installed, or attach them when you mux. See [Folders & files](Folders-and-Files#what-happens-to-your-subtitles).
</details>

<details>
<summary><b>An old .warning file is still there after a clean run</b></summary>

Polygluttony never deletes translations. A clean run writes `ep01.eng.ass` and leaves any older `ep01.warning.eng.ass` alone. Delete it yourself.
</details>

<details>
<summary><b>"custom … prompt exists but can't be read"</b></summary>

A prompt you changed can't be read anymore (damaged file, wrong permissions). Open **Prompts**, select it, and fix it or press **Restore default**. See [Custom prompts](Custom-Prompts#where-your-versions-live).
</details>

## Installing and starting

<details>
<summary><b>macOS says Polygluttony can't be opened</b></summary>

Expected on the first launch. Use **System Settings → Privacy & Security → Open Anyway**. Steps: [Platform notes → macOS](Platform-Notes#macos).
</details>

<details>
<summary><b>Linux: the AppImage doesn't start</b></summary>

Make it executable (`chmod +x`). If it still won't start, install FUSE 2 (`libfuse2` or `fuse2`). Run it from a terminal to see the error. See [Platform notes → Linux](Platform-Notes#linux).
</details>

## Still stuck?

[Open an issue](https://github.com/blyat-uk/polygluttony/issues) and include:

- the version, shown at the bottom right of the window (`core 2.1.0`, for example);
- your OS;
- the provider and model of the step that went wrong;
- the relevant lines from **Logs** (select and copy them). Leave out anything you'd rather keep private.
