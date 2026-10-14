Polygluttony has **no telemetry, no analytics, no crash reporting and no update checks**. It talks to the AI providers you connect, and nothing else.

## Who Polygluttony talks to

| Server | When |
|---|---|
| `api.anthropic.com` | Only if you connected an Anthropic model |
| `api.openai.com` | Only if you connected an OpenAI model |
| `generativelanguage.googleapis.com` | Only if you connected a Google model |
| `localhost:11434` / `localhost:1234` | Ollama / LM Studio, on your own computer |
| The address you entered | Only for an **Other** model |

That's every request it makes: connecting (one tiny test message), loading the model list, building a glossary and translating. The **Get a key at…** links open in your browser, and only when you click them.

**Web search** happens on the provider's side, using its own search tool. Polygluttony doesn't visit any website itself.

## What gets sent

| Step | Sent to the model |
|---|---|
| **Translate** | The prompt, your tone, the dialogue text of each batch, the glossary terms in that batch, and up to 7 earlier lines with their translations for context |
| **Verify** | A sample of source lines with their translations |
| **Extract names** | The dialogue text, plus any reference terms you imported |
| **Normalize** | The glossary terms, one category at a time |
| **Web search** | The whole glossary, plus what you typed in the lookup box |
| **Reference import** | The dialogue of the translated files you picked |

**Never sent:** file names, folder paths, styles, timings, fonts or anything else from the file's header. Formatting tags are removed from the text before it goes out.

What happens to your text on the provider's side is up to their data policy. Check it, especially for unreleased material. A local model through Ollama or LM Studio keeps everything on your computer.

## Your API keys

Keys are stored in `config.json` in Polygluttony's data folder (below), **as plain text**, not in your system's keychain. They're never sent anywhere except to their own provider. Anyone who can read your user files can read them too, so treat that folder like you'd treat a password file.

There's one saved key per cloud provider. Removing the last model from a provider deletes its key.

**Connections → Export…** writes your keys into the export file, also as plain text. That file never leaves your computer unless you move it. See [Moving to another computer](Connecting-a-Model#moving-to-another-computer).

## Where your data lives

| OS | Polygluttony's data folder |
|---|---|
| Windows | `%APPDATA%\uk.blyat.polygluttony` |
| macOS | `~/Library/Application Support/uk.blyat.polygluttony` |
| Linux | `~/.local/share/uk.blyat.polygluttony` (or `$XDG_DATA_HOME/uk.blyat.polygluttony`) |

Inside it:

| File | Holds |
|---|---|
| `config.json` | Your models, API keys, and per-step settings |
| `projects.json` | Recent folders, and each folder's languages, tone, world type and file selection |
| `prompts/` | Prompts you changed on the [Prompts](Custom-Prompts) page |
| `config.v1.backup.json` | Only if you upgraded from 1.x: your old settings, kept once before converting them |

There are no log files. The **Logs** panel lives in memory and is gone when you close the app.

## In your subtitle folders

Translations, `glossary.json`, `glossary.prev.json` and `glossary-reference.json`. Uninstalling leaves them where they are. See [Folders & files](Folders-and-Files#what-gets-written).
