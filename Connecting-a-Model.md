Polygluttony doesn't include an AI model. You connect one, either from a cloud provider (you pay them for what you use) or running on your own computer (free and private, but only as good as the model you can run).

## Providers

| Provider | You enter | Extras |
|---|---|---|
| **Anthropic** (Claude) | API key, model | Web search, thinking |
| **OpenAI** (GPT) | API key, model | Web search, thinking |
| **Google** (Gemini) | API key, model | Web search, thinking |
| **Ollama** | Server address, model | Free, runs on your computer |
| **LM Studio** | Server address, model | Free, runs on your computer |
| **Other** | Endpoint URL, model, API key (optional) | Any OpenAI- or Anthropic-compatible service |

Need a key? Once you pick a cloud provider, the **Get a key at…** link opens its key page: [console.anthropic.com](https://console.anthropic.com/settings/keys), [platform.openai.com](https://platform.openai.com/api-keys) or [aistudio.google.com](https://aistudio.google.com/apikey).

## Connecting

1. Open **Connections**. The first time, you'll see the provider tiles straight away. To add another model later, click **+ Add** next to **Your models**.

   ![The Add a model panel with six provider tiles](images/add-model.png)

2. Pick a provider, paste your API key, and choose a model. The first suggestion is marked **Recommended**; the hint underneath names the faster or stronger alternatives. If the model you want isn't listed, open the menu and type its name.
3. Press **Connect**. Polygluttony sends one tiny test message ("Reply with OK."), then saves.

If the test fails, the message tells you why: a rejected key, a model the provider doesn't recognise, or an address it couldn't reach. When the provider was only slow, busy or rate-limiting you, **Save anyway** appears so you aren't stuck.

> [!NOTE]
> You only paste a key once per provider. Add a second Claude model later and it reuses the key you saved.

## Local models: Ollama and LM Studio

Start Ollama or LM Studio first, with at least one model downloaded. Polygluttony looks at the usual address (`http://localhost:11434/v1` for Ollama, `http://localhost:1234/v1` for LM Studio) and lists the models it finds.

- **No models installed?** For Ollama, run `ollama pull <model>`; for LM Studio, download one in the app. Then press **Retry**.
- **Different machine or port?** Change the server address.
- Local models automatically get smaller batches (40 lines), one request at a time, and a 10-minute timeout, because a local server usually handles one request at a time and the first one also loads the model.
- Local models don't get web search or the thinking control.

## Other endpoints

**Other** takes any service that speaks the OpenAI or Anthropic API, such as a proxy or a self-hosted server. Enter the endpoint URL (for example `https://api.example.com/v1`), an API key if it needs one, and the model name. When you press **Connect**, Polygluttony works out which of the two API formats the service uses.

## One model, or one per step

Polygluttony has five AI steps (see [How it works](How-It-Works#the-five-ai-steps)). At first, your one model does all of them.

To split them, click **Use different models for different steps**. Each step then gets its own model menu: pick any model in **Your models**, or **Add a model…** right there. The colored dot shows which model a step uses.

![Five steps, three Claude models: Sonnet for most, Opus to normalize, Haiku to verify](images/connections.png)

To go back, click **Use one model for everything** and pick the model to keep. Models no step uses are removed.

**Removing a model:** its steps move to your first remaining model. Web search moves to the first remaining model that can search, or turns off. Removing your last model takes you back to setup.

For advice on which model goes where, see [Choosing a model](Choosing-a-Model).

## Thinking

Some models can reason before they answer. Where the model supports it, each step has a **Thinking** control: **Low**, **Medium** or **High** ("Deeper = better on tricky dialogue, slower."). Higher levels also use more tokens, so they cost more.

| Models | Levels | Default |
|---|---|---|
| Claude 4.6 and later | Low, Medium, High | High; Medium for Opus 5.5 and Haiku 5.5 |
| Older Claude | Off, Low, Medium, High | Off |
| GPT-5, o1, o3, o4 | Low, Medium, High | Not set: the model decides |
| Gemini 3 | Low, High | Not set |
| Gemini 2.5 | Low, Medium, High | Not set |

Local and **Other** models don't show the control.

## Web search

Web search powers **Look up established names online** when you build a [glossary](Glossary). It runs once per glossary build and uses the provider's own search tool. Polygluttony never contacts search sites itself.

- **Models that can search:** Claude, Gemini, and OpenAI models except o1 and o3-mini.
- It's on by default when your first model can search.
- In the per-step view, models that can't search are greyed out in the **Web search** menu. Choose **Off** to skip the lookup altogether.

## Tuning

Click a step, then **Tuning**, to change how it talks to the model. Most people never need to. **Use recommended values** puts everything back.

![The Translate step opened: Thinking, and the four Tuning fields](images/connections-tuning.png)

| Field | What it does | Cloud | Local | Other |
|---|---|---|---|---|
| **Lines per request** | Subtitle lines sent in one go. Fewer is safer but slower. | 100 | 40 | 100 |
| **Requests at once** | How much runs in parallel. More is faster but can hit rate limits. | 5 | 1 | 3 |
| **Response timeout (s)** | How long to wait without hearing anything before retrying. | 180 | 600 | 120 |
| **Max response tokens** | The longest answer allowed. Too low cuts long batches short. | 32000 | 8192 | 16000 |

Good to know:

- For **Translate**, **Requests at once** is the number of *episodes* translated in parallel. The batches inside one episode always go one after another, because each uses the lines before it as context.
- Translation uses between 10 and 260 lines per request, whatever you enter.
- The timeout restarts every time part of the answer arrives, so a long answer that keeps streaming doesn't time out.
- When a provider says you're sending too much (HTTP 429), Polygluttony halves the requests in flight and climbs back up after 5 successes in a row.

## Moving to another computer

Your setup fits in one file, so you don't have to connect everything again on a new computer or after a reinstall.

1. On the old computer, open **Connections**, click **Export…** at the top right, and choose where to save `polygluttony-export-YYYY-MM-DD.zip`.
2. Copy that file to the new computer.
3. There, open **Connections**, click **Import…** and pick the file. On a fresh install, you can also click **Import your setup** under the provider tiles.

**The file holds** your models with their API keys, which model each step uses (with its Thinking and Tuning), your default languages, and the prompts you changed on the [Prompts](Custom-Prompts) page.

**It leaves out** recent folders, and each folder's languages, tone, world type and file selection. Glossaries live in your subtitle folders, so they move when you copy the folders.

If the new computer already has models or edited prompts, Polygluttony asks first and shows what the file holds:

![Replace your setup? The file holds Claude Sonnet 5.5, Claude Opus 5.5 and Claude Haiku 5.5, and 2 edited prompts](images/setup-import.png)

**Replace** swaps all of that for the file's version. A prompt you edited on this computer but not in the file goes back to its default. There's no undo, so if you might want this computer's setup back, export it first.

The whole file is checked before anything changes. If it isn't a Polygluttony export, or it came from a newer version, you get a message and nothing is touched. See [Troubleshooting](Troubleshooting#importing-a-setup).

> [!WARNING]
> The file holds your API keys as plain text, like `config.json` does. Keep it somewhere private, and delete it once you've imported it.

## Where your keys are kept

Keys are saved in `config.json` in Polygluttony's data folder, on your computer only, as plain text. Anyone who can read your user files can read them. An exported setup file holds them too. See [Privacy & your data](Privacy-and-Your-Data#your-api-keys).
