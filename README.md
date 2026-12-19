# Chronicle

Chronicle archives scheduled tasks, sessions, artifacts and ledgers across Claude surfaces. It saves a record of each item before removing it, writes Markdown and Claude Sheets for people and JSON, JSONL and CSV for agents, and keeps one index of everything it has archived.

## Install

In Claude Code, add the marketplace and install the plugin:

```
/plugin marketplace add snow-developments/chronicle
/plugin install chronicle@snow-developments
```

In claude.ai or Cowork, open the plugin settings, choose Add marketplace, and enter `snow-developments/chronicle`.

## Commands

Chronicle has no commands yet. Each command arrives with its own design.

## Development

Chronicle is built with [Deno](https://deno.com). Run `deno task test` for the tests, `deno task lint` for the linter, and `deno task fmt` for formatting. A `build` task that compiles the executables and packs the plugin zip into `dist/` arrives with the first command.

## Roadmap

| Item | Note |
| --- | --- |
| Commands | Archive an item, propose candidates, restore an item, rebuild the index, and link distilled sessions |
| Publish workflow | A GitHub Actions workflow that publishes each release |
| Marketing website | A page for Chronicle at [snowdevelopments.co/chronicle](https://snowdevelopments.co/chronicle) that also hosts the executables |
| QuickJS engine | Smaller executables once QuickJS ships in a stable Deno release |

## Documentation

[Where Records Go](docs/where-records-go.md) holds the full rules for where Chronicle writes each record.
