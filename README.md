# claude-eyes

The `eyes-mascot` plugin: a skin for Claude Code featuring terminal animation
with a blinking pair of eyes. (Plugin names starting with `claude-` are
reserved for Anthropic, hence the plugin's name.)

It replaces the mascot in Claude Code's welcome logo with two grayscale block
eyes, 24x8 cells each: domed tops that curve mostly on the outer side, flat
bottoms, and a gray fade from top to bottom. The eyes blink once when the logo
appears, then double-blink every 4 seconds until you send your first prompt
(`/clear` starts them again). The version, model, plan and folder lines stay
beside the eyes.

Terminal only. Needs a truecolor terminal and about 100 columns for the eyes
and the text beside them.

## Install

At the prompt of a Claude Code terminal session:

```
/plugin install eyes-mascot --marketplace alopexplenus/claude-eyes
```

Answer `y` to add the marketplace, then pick a scope (user scope makes it your
default in every session). From a shell:

```
claude plugin install eyes-mascot --marketplace alopexplenus/claude-eyes
```

To make it the default through settings (for example in dotfiles), add to
`~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "eyes-mascot": {
      "source": { "source": "github", "repo": "alopexplenus/claude-eyes" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "eyes-mascot@eyes-mascot": true
  }
}
```

While this repository is private, installing needs read access to it on GitHub
and a git credential for github.com on the machine (an SSH key, or
`gh auth login` then `gh auth setup-git`).

## Tuning

Everything is in `hooks/register.tsx`:

- `EYE_W`, `EYE_H`: size of each eye in cells; `GAP` between them.
- `OUTER_STEPS`, `INNER_STEPS`: cells cut from the top rows to round the
  outer and inner corners.
- `REST_GRAY`: the gray of each row, top to bottom; `LID_CLOSED_GRAY`: the
  lid's gray.
- `RESTING_LID`: how many top rows the lid covers at rest.
- `LIDS`, `FRAME_MS`, `PAUSE_MS`: the blink's frames, frame time, and pause
  between double blinks.

## Development

Load it from a checkout without installing:

```
claude --plugin-dir /path/to/claude-eyes
```

Check it with `claude plugin validate .`.

## Layout

- `.claude-plugin/plugin.json`: the plugin manifest.
- `.claude-plugin/marketplace.json`: makes this repository its own marketplace.
- `hooks/hooks.json`, `hooks/register.tsx`: the hooks module that draws and
  animates the eyes.
- `types/index.d.ts`: the type contract for the plugin's stored state.
