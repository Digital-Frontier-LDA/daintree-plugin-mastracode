# Mastra Code — Daintree plugin

A standalone, declarative Daintree plugin that registers the Mastra Code CLI (`mastracode`) as a named, launchable agent. It contributes exactly one `agents` entry — no panels, no commands, no worker, no build step.

## Identity

- Plugin id: `digitalfrontier.mastracode`, display **Mastra Code**
- Version: `0.1.0` — the plugin's own version, distinct from the upstream CLI pin `0.52.1` (see `EVIDENCE.md`)
- Agent id: `mastracode`, launched from the bare `mastracode` executable found on `PATH` (PATH-only; the manifest declares no `packages` or `nativePaths` — the npm identity is recorded in `EVIDENCE.md`)
- Capability: `agent:register` only
- Engine floor: Daintree `>=0.54.0`
- Author: Digital Frontier (Maintainer)

## Launch forms

A launch that carries a prompt hands it to the CLI as one quoted argument:

| Mode | argv | Behavior |
| --- | --- | --- |
| Interactive (TUI) | `mastracode --tui-initial-prompt "<prompt>"` | Stays a TUI. The initial prompt is documented for fresh threads only; when the CLI opens its native latest thread in the launch directory, the initial prompt may be suppressed. |
| Headless | `mastracode --prompt "<prompt>"` | A single noninteractive turn; the CLI answers and exits (`exits-after-reply`). |

A launch with no prompt — including a prompt that trims to whitespace — is the bare `mastracode` in either mode. The vendor documents the bare command as the TUI, so a prompt-less headless launch is not claimed to behave headless; actual headless readability and no-auth behavior are held (see `EVIDENCE.md`).

The plugin never injects `--new` or `--tui-prompt`.

## Prompt handling

- `{prompt}` is substituted as a single argument; internal whitespace and quoting stay inside it.
- The plugin makes no claim about prompts that look like options (leading `-`), a literal `--`, the TUI command prefixes (leading `/` and `!`), a prompt that is exactly `-` (the headless docs read that as stdin), or caller-appended suffixes (the host appends them after the form args; how the CLI interprets them is unverified). Those cases are held offline; see the case table in `EVIDENCE.md` and the inert fixture `fixtures/launch-v1.json`.

## Resume

Resume is the vendor's own: `mastracode resume THREAD-ID` for an exact thread, `mastracode --new` for an independent thread. The plugin declares no Daintree `resume` block, so Daintree-side resume, capture, quit, status and cancellation are not claimed.

## Files

| File | Purpose |
| --- | --- |
| `plugin.json` | The manifest: identity, capability, engine floor, the one agent entry. |
| `icons/mastracode.svg` | The agent's monochrome mark (painted as a mask by the host). |
| `fixtures/launch-v1.json` | Inert data: the launch forms (schemaVersion 1) and the documented/held prompt cases. |
| `EVIDENCE.md` | The checked contract: npm identity, vendor docs, and the offline holds. Excluded from packages by `.dntrignore`. |
| `.dntrignore` | Excludes `EVIDENCE.md` and `fixtures/` from packaging. |

## Verification status

This draft was authored statically: the CLI was not downloaded or run, no threads were read, and no auth was touched. The held cases in `EVIDENCE.md` are offline policy, not test results.
