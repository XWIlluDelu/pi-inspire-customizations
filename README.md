# Inspire extension adapters

The [personal profile](profiles/personal.json) tells [Inspire](https://github.com/XWIlluDelu/pi-inspire)
how to display activity from your Pi extensions. The adapters are JSON declarations; Pi still
runs the extensions.

## Adapters

- [FFF](modules/fff/presentation.json): search and file-finding cards. Turn this adapter off
  if you use Pi's built-in `grep` and `find` instead of FFF.
- [Intercom](modules/intercom/presentation.json): tool calls and messages titled by sender.
  Cross-machine messages keep Pi's unverified-origin warning.
- [Web tools](modules/web/presentation.json): search results, source checks and retrieved content.
- [Magic Context](modules/magic-context/presentation.json): tool calls and compaction checkpoints
  labeled with the estimated size of the history chunk processed.
- [Better OpenAI](modules/service-tier/README.md): service-tier choices in the Thinking selector.
  Live controls require the extension's structured status; the slash command alone is not enough.

Use **Settings → Adapters** to turn individual adapters on or off. Changes take effect immediately
and are saved in Inspire preferences, not in this repository. Turning an adapter off restores the
built-in or generic presentation without disabling the Pi extension.

## Set up

Clone this repository separately from Inspire and select its profile in the environment that
starts the Inspire Host. For example, on Linux:

```sh
customizations="${XDG_CONFIG_HOME:-$HOME/.config}/inspire/customizations"
git clone https://github.com/XWIlluDelu/pi-inspire-customizations.git "$customizations"
export INSPIRE_TOOL_PRESENTATIONS_PATH="$customizations/profiles/personal.json"
```

Alternatively, link Inspire's [default profile path](https://github.com/XWIlluDelu/pi-inspire/blob/main/docs/tool-presentations.md#configuration)
to the cloned profile. In a source checkout, the default path is `.inspire/tool-presentations.json`.
Relative adapter paths resolve from the profile's actual directory, including through a symlink.
For an entirely native setup, leave the Host without a profile; the former `profiles/native.json`
is no longer needed.

Restart the Host after changing the selected path. After editing a profile or adapter, refresh
the browser; no rebuild is needed. See the [declaration reference](https://github.com/XWIlluDelu/pi-inspire/blob/main/docs/tool-presentations.md)
to write your own adapters. Keep credentials out of presentation files.
