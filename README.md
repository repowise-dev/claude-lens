# Lens for Claude Code

> **Experimental and not maintained.** Lens is a Claude Code mod that came out
> of the [Repowise](https://github.com/repowise-dev/repowise) project. It used
> to ship inside the Repowise Claude Code plugin and now lives here on its own.
> It is not supported, gets no updates, and may stop working with a future
> Claude Code release. Issues and pull requests are not monitored.

Lens draws what the Repowise index knows into Claude Code while Claude works:
the file Claude is on and how many files depend on it, margin notes under edits,
a row under output `repowise distill` shortened, a change review after a turn
that edits files, and a `/lens` pane with Flow (a dashboard of each turn), a
map of the repo lit by Claude's reads and edits, Ask, and a session recap. It
makes no model calls of its own and sends Claude nothing unless you press a
button. The [guide](docs/GUIDE.md) covers every surface.

<img src="docs/lens.gif" alt="Lens in Claude Code on Django: the map lights query.py in amber and its 12 importers in plum, then the 248 importers of django/conf/__init__.py, and Flow lists what to check before accepting" width="100%" />

## Load it

You need Claude Code 2.1.287 or later, the `repowise` CLI on PATH
(`pip install repowise`) and a repo indexed with `repowise init`. The map and
the savings row also need `repowise serve --no-ui` running in that repo.

The built mod is committed, so no build step is needed:

```shell
git clone https://github.com/repowise-dev/claude-lens
claude --plugin-dir ./claude-lens/plugin
```

`plugin/` is a Claude Code plugin named `lens`: the mod in `hooks/lens/lens.js`,
an `.mcp.json` that starts `repowise mcp`, and six `userConfig` toggles
(`lens_margin`, `lens_squeeze`, `lens_review`, `lens_flow`,
`lens_pane_autoopen`, `lens_map_health`). Margin notes repeat what Repowise's
own hooks flag, so they appear only when those hooks are installed (the
[Repowise plugin](https://github.com/repowise-dev/repowise/tree/main/plugins/claude-code)
or `repowise init` adds them).

## Build and test

Node 20 or later.

```shell
npm ci
npm run type-check
npm test                      # vitest, with a 90% line coverage floor
npm run build:mod             # writes plugin/hooks/lens/lens.js
npm run build:mod -- --check  # fails when the committed bundle is out of date
```

`npm run test:mod` runs the `mod-test/` suites under `claude plugin test`
(needs the `claude` CLI on PATH). `vendor/` holds the few Repowise TypeScript
packages Lens imports (`@repowise-dev/types`, `@repowise-dev/api-client`, and
two files of `@repowise-dev/ui`), copied from the Repowise repository so this
repo builds on its own. CI runs the type check, the tests and the bundle check.

## What Lens runs and reads

Lens is the mod in `plugin/hooks/lens/lens.js`, built from `src/`.
Everything it does goes through Claude Code's mods API:

- **Programs it runs** (`$.process.run`, read-only, 5 second timeout):
  `git rev-parse --is-inside-work-tree` to tell whether the session is in a git
  repo, and `git rev-parse HEAD` plus `git diff --name-only <indexed> <HEAD> --`
  to count the files changed since the last index (`<indexed>` is the commit in
  `.repowise/state.json`, used only when it is a bare hex sha). To check that a
  `repowise serve` or `repowise update` named in a lock file is still running
  it runs `tasklist /FI "PID eq <pid>" /NH /FO CSV` on Windows and
  `ps -p <pid> -o pid=` elsewhere.
- **Files it reads** (`$.fs`): `.repowise/state.json`, `.repowise/serve.lock.json`
  and `.repowise/.update.lock` in the repo and the folders above the session's
  directory. It writes no files.
- **MCP tools it calls itself** (`$.mcp.call`, on this plugin's own `repowise`
  server only, which the `lens` plugin starts as `repowise mcp`): `get_context` for a file Claude starts reading or editing (the
  caller count and owner in the spinner), `get_change_risk` after a turn that
  edits files (the review card), and `get_why` or `get_answer` when you ask a
  question in the Ask tab or with `/lens ask`. `get_answer` may use the model
  your repo configures; the others are local. These calls go through Claude
  Code's permission rules like Claude's own; see [Permissions](#permissions)
  below.
- **The one host it fetches** (`$.http.fetch`): the `repowise serve` address in
  `.repowise/serve.lock.json`, and only when that address is plain `http` on a
  loopback host (`127.0.0.1`, `localhost` or `::1`). It asks that server for
  its health, its repo list, the health map, the blast radius of a file Claude
  edited (the file's path) and the savings ledger. Nothing it reads from the
  conversation goes anywhere else.
- **What it reads from the conversation:** each tool call's name, a few of its
  arguments (file paths, the start of a Bash command) and the size of its
  result; the first 160 characters of your prompt at `turn.start`; and at
  `turn.complete` the answer's
  text (to place the review card under it), the turn's duration and how it
  ended. It keeps these in memory for the session's Flow tab and map, and
  writes none of it to disk.
- **Prompts it submits** (`$.prompt.submit`), only when you press the button:
  `Run tests` sends `Run the tests Repowise names for this change, ...: <test
  ids>`. `Brief Claude` (offered after a compaction) sends `The context was
  compacted. This brief is built from the Repowise index and this session's
  edits:` followed by up to three lines, `Files edited:`, `Decisions in play:`
  and `Open review items:`, at most 1,200 characters. `Why` submits nothing:
  it fills the Ask field with `why <decision title>` and waits for Enter.
- **Hooks that decide or change something:** Lens registers no `tool.check`
  hook, so it never approves or denies a tool call. Its `tool.call` hook passes
  every call and result on unchanged. `turn.complete` adds the review card as
  a line under Claude's answer, which Claude does not read. `command.run`
  answers only `/lens`
  (opening the pane on the tab you name, and asking with `/lens ask`).
  `classic.PostCompact` only offers the brief, and `classic.PostToolUse` reads
  the note the Repowise hook added for an edit to show it in the margin; both
  pass their event and result on unchanged.
- **No reflective tricks:** the bundle is plain, unminified esbuild output with
  no `Proxy`, getters or `then` methods of its own.

### Permissions

Lens's own lookups ask Claude Code's permission like any MCP tool call. To let
them run without a prompt, allow the four read-only tools once, for example
with `/permissions` or in `.claude/settings.json`:

```json
{
  "permissions": {
    "allow": [
      "mcp__plugin_lens_repowise__get_context",
      "mcp__plugin_lens_repowise__get_change_risk",
      "mcp__plugin_lens_repowise__get_why",
      "mcp__plugin_lens_repowise__get_answer"
    ]
  }
}
```

Without the rules, a lookup that is refused (in auto mode, `dontAsk`, or
`claude -p`) leaves that part of Lens empty: no file card in the spinner, no
review card, or an error line in the Ask tab. The rest of Lens works.

## License

AGPL-3.0, same as [Repowise](https://github.com/repowise-dev/repowise). See
[LICENSE](LICENSE).
