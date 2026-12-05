# agent-tool-starter

A starter for tool packages that coding agents call: one implementation delivered to every harness.

It runs in OpenCode, Claude Code, Codex, Grok Build, Antigravity, Hermes Agent
and any other MCP host, and needs [Node.js](https://nodejs.org/) 24 or later.

<!-- starter -->

## Using this starter

This repository is a GitHub template. A project made from it implements its
tools once in `src/core/`, and the skeleton delivers them to each harness
below. Everything that names the package (its npm name, plugin and server
names, tool prefix, setting variables, Hermes package and manifests) is
renamed in one step.

1. On GitHub, choose **Use this template** and create the repository, then
   clone it.
2. Install, then run the setup once, from the clone:

   ```sh
   corepack enable
   pnpm install
   pnpm run setup -- --prefix <prefix> --description "<one line>" --dry-run
   pnpm run setup -- --prefix <prefix> --description "<one line>"
   ```

   The name and owner default to those of the clone's `origin`. The setup
   shows every change and asks before writing; `--dry-run` writes nothing.

3. Rebuild and check, then commit the result:

   ```sh
   pnpm install
   pnpm run build && pnpm run manifests
   pnpm run typecheck && pnpm test && pnpm run smoke
   ```

| Option           | Default                         | Meaning                                                     |
| ---------------- | ------------------------------- | ----------------------------------------------------------- |
| `--prefix`       | (required)                      | the tool ID prefix, `[a-z][a-z0-9]*`: `git` gives `git_*`   |
| `--description`  | (required)                      | the one-line description of the package and its plugins     |
| `--name`         | the `origin` repository's name  | the package, plugin, server and program name, in kebab-case |
| `--owner`        | the `origin` repository's owner | the GitHub owner the URLs and the registry name use         |
| `--scope`        | `@<owner>`                      | the npm scope                                               |
| `--marketplace`  | `<name>`                        | the plugin marketplace name of Claude Code and Codex        |
| `--author`       | `<owner>`                       | the author in the manifests and the license holder          |
| `--author-url`   | `https://github.com/<owner>`    | the author URL in the plugin manifests                      |
| `--publisher`    | `<author>`                      | the marketplace publisher in the plugin catalogs            |
| `--keep-example` |                                 | keep the example notes tools, renamed to the prefix         |
| `--dry-run`      |                                 | show the changes without writing                            |
| `--yes`          |                                 | write without asking                                        |

Claude Code and Codex tell marketplaces apart by name, so each package needs
its own `--marketplace` name, even beside another package of the same owner;
the default, the package name, gives it one. The setup allows only letters,
digits, hyphens and underscores, which both accept, and refuses the names either
one reserves. Claude Code may also refuse a name containing `claude` or
`anthropic`, as one that impersonates its own marketplaces.

The setup removes the example notes tools unless `--keep-example` is given,
drops `"private": true` so the package can be published, starts its version
at `0.0.0` whatever the starter's release was, and deletes itself
and this section. It also writes `opencode.jsonc`, whose `starter`
reference lets an agent in OpenCode read this repository beside the
project; add the project's own references there. It refuses to run on a
working tree with uncommitted changes. To take later improvements of the
starter, add it as a remote and merge its default branch.

<!-- /starter -->

## Install

Install from a release, never from the default branch: only a release tag
carries the built `dist/`. In the commands below, `<version>` is a release's
version (`1.2.3`).

OpenCode takes the package in `opencode.json`:

```json
{
  "plugins": [{ "package": "@craftsamo/agent-tool-starter@<version>" }],
  "permissions": [{ "action": "example_*", "resource": "*", "effect": "ask" }]
}
```

The other harnesses install it as a plugin:

```sh
# Claude Code
claude plugin marketplace add craftsamo/agent-tool-starter#v<version>
claude plugin install agent-tool-starter@agent-tool-starter

# Codex
codex plugin marketplace add craftsamo/agent-tool-starter --ref v<version>
codex plugin add agent-tool-starter@agent-tool-starter

# Grok Build
grok plugin install craftsamo/agent-tool-starter@v<version> --trust

# Antigravity
agy plugin install https://github.com/craftsamo/agent-tool-starter/tree/v<version>

# Hermes Agent installs a commit: <sha> is the one the release tag names
gh api repos/craftsamo/agent-tool-starter/commits/v<version> --jq .sha
hermes plugins install craftsamo/agent-tool-starter --ref <sha>
hermes plugins enable agent-tool-starter
```

[`docs/install.md`](docs/install.md) covers OpenCode V1, any other MCP host,
and what each harness needs to know after installing.

## Tools and skills

Each toolset comes with a skill that tells an agent how to use its tools;
[`docs/settings.md`](docs/settings.md#skills-and-toolsets) says which skills
each harness registers.

<!-- example -->

### Notes (`notes`)

An example toolset: Markdown notes in the working tree's `notes/` folder,
shown to make every part of the tool contract visible with no outside program.

| Tool                  | What it does                                                | Class |
| --------------------- | ----------------------------------------------------------- | ----- |
| `example_note_read`   | `view` one note, or `list` the notes with their sizes       | read  |
| `example_note_create` | create `notes/<name>.md`; never overwrites an existing note | add   |

The skill is [`example-notes`](skills/example-notes/SKILL.md), shown as
`agent-tool-starter:example-notes` in Claude Code and
`agent-tool-starter:notes` in Hermes. A write names the note's absolute path
as its target, so an "always" answer covers that note only.

<!-- /example -->

### Grants (`grants`)

Off by default. Delegates bounded writes for jobs where no person can answer;
see [Writes no one is there to approve](docs/permissions.md#writes-no-one-is-there-to-approve).

| Tool                   | What it does                                             | Class          |
| ---------------------- | -------------------------------------------------------- | -------------- |
| `example_grant_create` | ask a person to delegate one tool's writes within limits | administrative |
| `example_grant_read`   | list grants and their use, or read the usage log         | read           |
| `example_grant_revoke` | remove a grant so no more calls run under it             | overwrite      |

Every write tool can be granted for its targets, calls per hour and expiry.
A tool adds what a grant can also limit by declaring `bounds` and giving
`measure(args, context)` in its spec: a ceiling (`max`), a yes or no
(`allow`), values from a list (`oneOf`) or the paths a value must sit under
(`prefix`); see the
[conventions](docs/conventions.md#writes-no-one-is-there-to-approve).

<!-- example -->

The example `example_note_create` bounds `text_length`.

<!-- /example -->

## Adding a tool

1. Write the spec in `src/core/<domain>/<verb>.ts` with `defineTool`: an ID
   `<prefix>_<domain>_<verb>`, a title and description, the Zod argument and
   output schemas, its toolset and write class, and `execute(args, context)`.
   A write tool also gives `targets(args, context)`: what the call writes to,
   as a permission rule should name it. A tool whose settings can put some
   calls out of reach whatever the person answers gives
   `gate(args, context)`, which throws for such a call; it is refused before
   anyone is asked, and before `execute`.
2. Test it beside the spec (`<verb>.test.ts`), calling it through `invoke` as
   the entry points do. A tool that runs a program is tested against a fake of
   that program on `PATH`; no test reaches a real service.
3. List it in `src/tools.ts`. A new toolset goes into `toolsets` in
   `src/project.ts` (and `defaultToolsets` when it is on by default), a
   setting of the package's own into `options` (and `OPTIONS` in `project.py`
   with `config_schema` in `plugin.yaml`), and a variable the tool reads
   besides the settings into `toolVariables`.
4. Add or update the toolset's skill, `skills/<prefix>-<toolset>/SKILL.md`,
   whose frontmatter names the toolset under `metadata`.
5. Run `pnpm run build && pnpm run manifests` to list the tool in
   `plugin.yaml` and its variables in Codex's manifest, then describe it under
   "Tools and skills".

[`docs/conventions.md`](docs/conventions.md) has the rules each step follows.

A package declares each option as `text`, `boolean`, `number`, `list`, `path`
or `paths`, or as an object with `type` and optional bounds. For example, in
`src/project.ts`:

```ts
options: {
  notes_dir: "path",
  note_limit: { type: "number", integer: true, min: 1, max: 50 },
}
```

`integer: true` requires a whole number; `min` and `max` bound a number or
count a `list` or `paths` value's items. An object with only `type` means the
same as the type alone. Hermes's `OPTIONS` mirrors the declarations on one
line, with double quotes and Python's `True` for `integer`:

```python
OPTIONS: dict[str, str | dict[str, object]] = {"notes_dir": "path", "note_limit": {"type": "number", "integer": True, "min": 1, "max": 50}}
```

<!-- example -->

`src/core/example/` is a worked example of all of them.

<!-- /example -->

## Layout

- `src/project.ts` — the package's name, tool ID prefix, setting prefix,
  toolsets, tool options and the other variables its tools read.
- `src/core/` — the tool contract and the tools, free of any harness and of
  the project's names.
- `src/tools.ts` — the list of every tool, which each entry point registers.
- `src/words.ts` — the translations of the tools' words, per language, which
  the native plugins use in their approval prompts.
- `src/mcp/` — the MCP server, built to `dist/mcp.js` and run by
  `agent-tool-starter`.
- `src/opencode/` — the OpenCode plugin, built to `dist/opencode.js`.
- `src/cli/` — the command line the Hermes plugin calls, built to `dist/cli.js`
  and run by `agent-tool-starter-cli`.
- `src/hermes/`, `plugin.yaml` and `__init__.py` — the Hermes plugin.
- `skills/` — one skill per toolset, `skills/<name>/SKILL.md`, which every
  harness that takes skills loads from the package or plugin root; the native
  plugins load only those of the toolsets that are on.
- `.claude-plugin/`, `.codex-plugin/`, `.agents/plugins/`, `.mcp.json`,
  `.antigravity-plugin/` and `mcp_config.json` — the plugin manifests of the
  other harnesses. Codex reads `.codex-plugin/plugin.json`; a root
  `plugin.json` would make it load the plugin as an Agent Plugin, whose tool
  budget hides tools past a fixed size. The root `.mcp.json` is the
  configuration Grok Build reads (with `${CLAUDE_PLUGIN_ROOT}`, the variable
  both Grok Build and Claude Code expand); when working on this repository in
  Claude Code, decline the project MCP server it offers from that file.

How a release is made is in [`RELEASING.md`](RELEASING.md).

## Documentation

| Document                           | What it covers                                                                |
| ---------------------------------- | ----------------------------------------------------------------------------- |
| [Install](docs/install.md)         | every harness's install steps and what to know after installing               |
| [Settings](docs/settings.md)       | the settings, their flags and variables, and where each harness reads them    |
| [Permissions](docs/permissions.md) | which calls each harness asks about, and grants for writes no one can approve |
| [Conventions](docs/conventions.md) | how the tools are named and how they behave                                   |
| [Releasing](RELEASING.md)          | how a release is made                                                         |
| [Contributing](CONTRIBUTING.md)    | how to propose a change and get it merged                                     |

## License

[AGPL-3.0 with Commons Clause](LICENSE)
