# Where Records Go

Chronicle writes each archived item to the storage that its own surface provides, so no agent needs a shared repository to write a record.

## Archived Scheduled Tasks

| Record | Format | Goes to |
| --- | --- | --- |
| Record for people | Markdown, one file per task | The claude.ai project's files and `~/.claude/archive` |
| Record for agents | JSON, one file per task | The claude.ai project's files and `~/.claude/archive` |
| Report row | One row per task | One Claude Sheet for all archives |
| Index | CSV, one row per archived item | `${CLAUDE_PLUGIN_DATA}` and `~/.claude/archive` |

## Storage By Surface

| Surface | Writable storage |
| --- | --- |
| Claude Code | `${CLAUDE_PLUGIN_DATA}`, which survives plugin updates, and `~/.claude/archive` |
| claude.ai projects and Claude Duet | The project's own files |

Chronicle never writes to `${CLAUDE_PLUGIN_ROOT}`, because that folder changes with each plugin version ([Plugin Components](https://code.claude.com/docs/en/plugins/components#path-variables-and-persistent-data)).

## Secrets

Chronicle redacts transcripts before writing them, keeps raw transcripts out of git, and blocks any write that still holds a match from the secret scan.
