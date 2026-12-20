# Evidence — Mastra Code plugin (checked 2026-12-12 UTC)

Static evidence for `digitalfrontier.mastracode`. Nothing was downloaded or executed: no CLI binary, no auth, no thread data, no hooks.

The manifest's `version` is `0.1.0`, the plugin's own version. It is distinct from the upstream CLI pin recorded under npm identity (`0.52.1`, tag peeled to `35e3576b…`).

## npm identity

- Registry record https://registry.npmjs.org/mastracode/0.52.1 names the package `mastracode` and its executable.
- Upstream tag `mastracode@0.52.1` peels to `35e3576b07b2584452d7997ee148cef8a6d3b5b4`.
- At that tag, https://github.com/mastra-ai/mastra/blob/35e3576b07b2584452d7997ee148cef8a6d3b5b4/mastracode/tui/package.json declares version `0.52.1`, bin `mastracode` -> `./dist/cli.js`, Node `>=22.19.0`, license Apache-2.0.
- The npm identity is recorded here only. The manifest keeps the command PATH-only (`mastracode`) and declares no `packages`, `nativePaths` or install offer.

## Vendor-documented behavior

- https://code.mastra.ai/ documents bare `mastracode` (TUI) with default latest-thread behavior in the same directory, `--new` for an independent thread, `--tui-initial-prompt` for fresh-only first turns, and `--tui-prompt` for resubmission even to resumed threads. The CLI docs say slash commands and leading `!` have distinct TUI handling.
- https://code.mastra.ai/headless documents `--prompt TEXT` as a single noninteractive turn that exits, and `--prompt -` as reading the prompt from stdin.
- `mastracode resume THREAD-ID` is the vendor's exact resume form; ordinary latest-in-directory behavior is the default.

## Launch form chosen for the plugin

- Interactive: `["--tui-initial-prompt", "{prompt}"]` — stays a TUI; the docs limit the initial prompt to fresh threads, so a native latest-thread launch may suppress it. No `--new` injection.
- Headless: `["--prompt", "{prompt}"]` — `exits-after-reply`.
- Base args `[]`; `executableNames []` so no unrelated bare command is promoted.
- `--tui-prompt` is not used.
- A prompt that trims to whitespace launches bare in both modes.

## Prompt cases

| Case | Status | Note |
| --- | --- | --- |
| ordinary | documented | Delivered as one quoted argument to `--tui-initial-prompt` or `--prompt`. |
| whitespace | documented | A whitespace-only prompt trims to bare in both modes: the bare `mastracode` launch, no prompt args. |
| quoting | documented | `{prompt}` is quoted as one argument; internal whitespace and quotes stay inside it. |
| option-like | hold | A leading-`-` prompt is passed as the flag value. Acceptance or rejection by the vendor parser is not claimed. |
| `--` literal | hold | No `--` terminator is used or promised; a literal `--` inside a prompt is not claimed safe. |
| x/! | hold | The docs give leading `!` distinct TUI handling; such a prompt is not claimed to deliver as prompt data. |
| slash | hold | The docs give leading `/` (slash commands) distinct TUI handling; not claimed to deliver as prompt data. |
| `-` stdin difference | hold | Headless `--prompt -` is documented as stdin; a prompt that is exactly `-` differs by mode and is not claimed safe in either. |
| caller suffix | hold | The host appends caller-supplied arguments after the form args. How this CLI interprets the appended arguments is unverified; no interpretation is claimed. |
| latest/fresh split | documented | Default is the latest thread in the directory; `--new` is independent. The interactive initial prompt applies to fresh threads only, so a latest-thread launch may suppress it. |
| exact native resume | documented | Resume is the vendor's own `mastracode resume THREAD-ID`; the plugin declares no Daintree resume block and claims no Daintree-side capture, quit, status or cancellation. |
| unrelated commands no promotion | documented | `executableNames: []` claims no bare executable name, so unrelated commands (and the agent's own bare command) are not promoted. |

## Policy for the holds

The `hold` rows are offline policy: the behavior was not tested against a running CLI. They are not claims of native rejection, and they are not claims of safe prompt delivery beyond the vendor source and docs above.

## Omitted by design

- No `resume` block (native forms documented only), no `detection`, no `launchMcp`, no `permissionBypassArgs`, no settings, and no account/model/permission fields.
- No cancellation claims; no hooks, MCP, permission-bypass, detection or tool-flag claims.
- No auth, thread data, or hook reads.
