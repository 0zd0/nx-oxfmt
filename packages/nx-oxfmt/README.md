# nx-oxfmt

> [!WARNING]
> **Deprecated and archived.** This plugin is no longer maintained and is not needed.
>
> `oxfmt` is fast enough to format the whole workspace in a single run, and it resolves nested
> `.oxfmtrc.json` files on its own (each file uses the nearest config, like Prettier).
> Running it through Nx does not require a plugin — see [Using oxfmt in Nx without a plugin](#using-oxfmt-in-nx-without-a-plugin).
> For linting, use the official [`@nx/oxlint`](https://nx.dev/docs/technologies/oxlint/introduction) plugin.

## Using oxfmt in Nx without a plugin

Install `oxfmt` at the workspace root:

```bash
pnpm add -D oxfmt
```

Add scripts to the root `package.json`:

```json
{
    "scripts": {
        "fmt": "oxfmt",
        "fmt:check": "oxfmt --check"
    }
}
```

Nx infers targets from `package.json` scripts, so you can run:

```bash
nx fmt
nx fmt:check
```

The target is called `fmt` because `nx format` is a built-in Nx command that uses Prettier.

Per-package settings work out of the box: put a `.oxfmtrc.json` in any package directory and it
overrides the root config for files inside that package.

---

## Legacy documentation

An Nx plugin for [oxfmt](https://oxc.rs/docs/guide/usage/formatter.html) - the high-performance JavaScript/TypeScript formatter.

## Install

```bash
nx add @0zd0/nx-oxfmt
```

## Run Formatting:

```bash
nx run your-project:fmt
```

or

```bash
nx run-many --target fmt
```

## Executor Options

All options are optional. The executor defaults to writing changes in place.

- `check` _(optional)_ - Check if files are formatted, show statistics (default: `false`)
- `write` _(optional)_ - Format and write files in place (default: `true`)
- `listDifferent` _(optional)_ - List files that would be changed (default: `false`)
- `config` _(optional)_ - Path to the configuration file (default: auto-detected by oxfmt)
- `ignorePath` _(optional)_ - Path to ignore file(s) (default: `.gitignore` and `.prettierignore`)
- `threads` _(optional)_ - Number of threads to use (default: auto-detected)
- `withNodeModules` _(optional)_ - Format code in node_modules directory (default: `false`)
- `noErrorOnUnmatchedPattern` _(optional)_ - Do not exit with error when pattern is unmatched (default: `false`)
- `additionalArguments` _(optional)_ - Additional arguments to pass to oxfmt as a string

## Configuration

If no config file is passed, **oxfmt** will automatically look for configuration files (e.g. `.oxfmtrc.json`).

See [oxfmt documentation](https://oxc.rs/docs/guide/usage/formatter/cli.html) for configuration options.
