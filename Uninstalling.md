> [!TIP]
> Reinstalling, or moving to a new computer? Click **Export…** on the **Connections** page first. Importing that file later brings back your models, keys, step settings and edited prompts. See [Moving to another computer](Connecting-a-Model#moving-to-another-computer).

Remove the app the usual way for your system:

- **Windows:** Settings → Apps → **Polygluttony** → Uninstall. The uninstaller offers **Delete the application data**; tick it to remove your settings and keys too.
- **macOS:** drag **Polygluttony** from Applications to the Bin.
- **Linux:** delete the AppImage.

On macOS and Linux, and on Windows if you left the box unticked, your settings stay behind. To remove them, delete this folder:

| OS | Folder |
|---|---|
| Windows | `%APPDATA%\uk.blyat.polygluttony`, and `%LOCALAPPDATA%\uk.blyat.polygluttony` |
| macOS | `~/Library/Application Support/uk.blyat.polygluttony` |
| Linux | `~/.local/share/uk.blyat.polygluttony` |

> [!IMPORTANT]
> That folder holds your API keys (in `config.json`). Delete it if you're giving the computer away, and revoke the keys at your provider if you no longer need them.

**Your subtitle folders aren't touched.** Translations, `glossary.json`, `glossary.prev.json` and `glossary-reference.json` stay where they are.
