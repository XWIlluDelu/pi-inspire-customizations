# Inspire extension adapters

Modular JSON adapters that tell [Inspire](https://github.com/XWIlluDelu/pi-inspire) how to display
activity from Pi extensions, composed via [profiles/personal.json](profiles/personal.json). Pi
still runs the extensions; these files only control presentation.

## Setup

Clone this repository separately from Inspire and point the Inspire Host to `profiles/personal.json`:

```sh
customizations="${XDG_CONFIG_HOME:-$HOME/.config}/inspire/customizations"
git clone https://github.com/XWIlluDelu/pi-inspire-customizations.git "$customizations"
export INSPIRE_TOOL_PRESENTATIONS_PATH="$customizations/profiles/personal.json"
```

Alternatively, symlink Inspire's
[default profile path](https://github.com/XWIlluDelu/pi-inspire/blob/main/docs/tool-presentations.md#configuration)
(`.inspire/tool-presentations.json` in a source checkout) to `profiles/personal.json`; relative
adapter paths resolve through symlinks. Restart the Host after changing the profile path.

If you only use Pi's built-in tools, leave the Host without a profile.

## Adapters

- **[FFF](modules/fff/presentation.json):** search and file-finding cards. Disable if you use Pi's
  built-in `grep` and `find`.
- **[Intercom](modules/intercom/presentation.json):** tool calls and local messages titled by sender.
- **[Web tools](modules/web/presentation.json):** web search, source checks, and retrieved content.
- **[Magic Context](modules/magic-context/presentation.json):** context tool calls and compaction
  checkpoints.
- **[Better OpenAI](modules/service-tier/presentation.json):** service-tier choices in the Thinking
  selector. Expects a [pi-better-openai](https://github.com/monotykamary/pi-better-openai) build
  that reports `better-openai:service-tier` status; disable otherwise to keep the default status.

Toggle individual adapters in **Settings → Adapters**. Changes take effect immediately and are saved
in Inspire preferences, not in this repository. Turning an adapter off restores Inspire's default
presentation without disabling the Pi extension.

## Customizing

- **Edit an adapter:** update any file under `modules/` and refresh the browser (no rebuild or Host
  restart required).
- **Add or remove an adapter:** place a declaration at `modules/<name>/presentation.json` and
  register it in [profiles/personal.json](profiles/personal.json).
- **Schema reference:** see Inspire's
  [declaration reference](https://github.com/XWIlluDelu/pi-inspire/blob/main/docs/tool-presentations.md).

Keep credentials and runtime data out of presentation files.
