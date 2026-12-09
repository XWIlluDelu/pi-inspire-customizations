# Better OpenAI service tier

[This adapter](presentation.json) adds **Std**, **Fast** and **Ultra** to Inspire's Thinking
selector. A selection sends `/openai-tier <value>` to Pi; Ultra asks for confirmation of the
6× Standard token price. The control replaces the extension's status text in the Inspire top
bar and leaves the terminal UI unchanged.

## Extension requirement

Use a [Better OpenAI](https://github.com/monotykamary/pi-better-openai) build that both registers
`/openai-tier` and publishes structured state under `better-openai:service-tier`. The published
0.3.1 and [0.3.11](https://www.npmjs.com/package/@monotykamary/pi-better-openai/v/0.3.11)
releases register the command but publish only the `better-openai` text status. With a
command-only build, turn off **Better OpenAI** in **Settings → Adapters** to keep its native
status and use the slash command directly.

For a compatible build, the status is a JSON string published via `ctx.ui.setStatus`:

- `tier`: the selected value (`standard`, `fast` or `ultrafast`).
- `supported`: a boolean for each option, keyed by value.
- `active`: whether the current model applies the selected tier.

Publish on session start, after a choice and when model capabilities change, even if the
terminal footer is hidden. Pi owns selection and persistence; the adapter displays the
reported tier, including a selection that is currently inactive.

In a new session, choices are available once Inspire discovers the command in the target
directory. Leaving the control untouched keeps Pi's default. If a tier is selected before
the first message, Inspire waits for Pi to confirm that selection before sending it.
