From download to your first translated episode in a few minutes.

## 1. Install

Grab the file for your system from the [latest release](https://github.com/blyat-uk/polygluttony/releases/latest):

| OS | File |
|---|---|
| Windows 10/11 (x64) | `Polygluttony-vX.Y.Z-windows.exe`: an installer, no admin rights needed |
| macOS (Apple Silicon) | `Polygluttony-vX.Y.Z-macos.zip`: unzip it and drag **Polygluttony** to Applications |
| Linux x86_64, any distribution | `Polygluttony-vX.Y.Z-linux.AppImage`: `chmod +x` it, then run it |

> [!IMPORTANT]
> Polygluttony isn't signed with a paid developer certificate, so the first launch needs an extra step:
> - **Windows:** on the SmartScreen prompt, choose **More info → Run anyway**.
> - **macOS:** the first launch is blocked. Open **System Settings → Privacy & Security**, scroll down, click **Open Anyway**, then launch again and confirm.
>
> Details for each system: [Platform notes](Platform-Notes).

## 2. Connect an AI model

Polygluttony doesn't come with an AI model. You connect your own.

1. Click **Connect** on the welcome screen, or **Connections** in the side rail.
2. Pick a provider: **Anthropic**, **OpenAI**, **Google**, **Ollama**, **LM Studio**, or **Other** for any compatible endpoint.
3. Paste your API key (local models don't need one) and leave the model on the one marked **Recommended**.
4. Press **Connect**. Polygluttony sends one tiny test message, then saves.

![Connecting an OpenAI model: API key, model picker and the Connect button](images/add-model-form.png)

That one model now does every step. You can give steps their own models later. More: [Connecting a model](Connecting-a-Model).

> [!TIP]
> Already set up on another computer? Export your setup there, then click **Import your setup** under the provider tiles. See [Moving to another computer](Connecting-a-Model#moving-to-another-computer).

## 3. Open a folder

Click **Open folder** and pick a folder of `.ass` files, or drag the folder onto the window. Polygluttony reads the `.ass` files directly in that folder (not in subfolders). It then works out the source language and, for Chinese, the kind of story it is.

The **Project** page shows what it found. Check four things:

- **Source language** and **Target language**. The source is guessed from the text; change it if the guess is wrong.
- **World type** (Chinese sources only): xianxia, wuxia, historical or modern. It decides which terms matter most.
- **Tone**: how the dialogue should read. See [Tones](Tones).
- **The file list.** Untick anything you don't want translated. Files that already have a translation show **translated**.

![The Project page for a 19-episode folder, 7 episodes already translated](images/project.png)

## 4. Build a glossary (optional)

For Chinese sources, press **Build a glossary**, then **Generate glossary →**. The AI reads your subtitles and lists the names, places, techniques and items it finds, with one agreed translation each. Every episode then uses those translations.

You can skip this and translate straight away, but names may drift between episodes without it. More: [The glossary](Glossary).

## 5. Translate

Press **Translate now**, then **Start translation**. You'll see each file move through **Translating…**, **Verifying…** and **Done**.

![A translation running: the first batch of both episodes is back](images/translate-running.png)

Each translated file is saved next to its source: `Episode 01.ass` becomes `Episode 01.eng.ass`. A file that still has problems after its checks is saved as `Episode 01.warning.eng.ass` and marked **Needs a look**. Click it to see what was flagged. See [Reading the results](Reading-the-Results).

## Next

- 🧭 [How it works](How-It-Works): what happens during a run, step by step.
- ▶️ [Translating](Translating): the live episode window, cancelling and re-running.
- ⚖️ [Choosing a model](Choosing-a-Model): when a second (or third) model is worth it.
