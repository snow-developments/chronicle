# Chronicle Plugin Plan

Chronicle stops, records and removes old items across Claude surfaces, and keeps one index of everything archived. It lives in its own repository, added to Illusion of Thinking at `C:\Users\enigm\Projects\AI\Illusion of Thinking\projects\chronicle`.

## What Archive Means

| Step | Rule |
| --- | --- |
| Stop | The item never fires or runs again |
| Remove | The item leaves its list, through the built-in Archive where one exists |
| Record | A copy is saved before removal: full prompt or content, schedule and time zone, connectors, model, reason |
| Index | One index lists every archived item from every surface |
| Delete | The item is deleted for good once its record is saved |

Archiving happens when another item replaces it, when it has been paused a while, when a session has been idle a while, when its work is finished, and when a person archives it by hand.

## Scope

| Kind | Record format | Record home |
| --- | --- | --- |
| Scheduled tasks | Markdown for people, JSON for agents | See Archived Scheduled Tasks below |
| Cowork, Desktop and Claude Code sessions | JSONL transcript copy plus the built-in archive | Set in its command design |
| Finished tasks and their threads | JSONL plus a Markdown summary | Set in its command design |
| Artifacts and Claude Docs | Index link; Sheets also copied as CSV | Stay in claude.ai |
| Rule, tracking and other tabular ledgers | CSV always; Claude Sheet for human reports | Set in its command design |

Markdown and Claude Sheets are for people. JSON, JSONL and CSV are for agents and scripts. Every ledger stays CSV for scripts, and the Loom tier analysis and the incidents ledger also get Claude Sheet reports.

## Project Layout

| Path | Holds |
| --- | --- |
| `.claude-plugin/plugin.json` | Manifest: name, version 0.1.0, description, author |
| `.claude-plugin/marketplace.json` | Marketplace entry with a `./` relative source |
| `skills/<command>/SKILL.md` | One skill per command |
| `skills/<command>/scripts/` | Deno scripts the skill runs |
| `docs/where-records-go.md` | Record placement rules |
| `deno.json` | Tasks: test, lint, fmt; build arrives with the first command design |
| `.gitignore` | Build artifacts, executables and `dist/` |
| `tests/` | Script tests run with `deno test` |
| `README.md` | What the plugin does and how to install it |
| `.agents/plans/Chronicle Plugin Plan.md` | This plan |

Scripts sit inside skill folders because Chat and Cowork refuse a plugin with a top-level `bin/` folder ([Platform Support](https://claude.com/docs/plugins/platform-support)).

## Components

| Component | Count | Purpose |
| --- | --- | --- |
| Skills | 5 | Archive an item, propose candidates, restore an item, rebuild the index, distill-session hook |
| Agents | 0 | Not needed; Chat ignores agents |
| Hooks | 0 for now | Chat ignores hooks; the distill-session link is a skill step until hook support is settled |
| MCP servers | 0 | Built-in tools and connectors cover the surfaces |

## Where Records Are Written

Each agent writes to the storage its own surface provides, so no agent needs a shared repo to write.

| Surface | Writable storage | Source |
| --- | --- | --- |
| Claude Code | `${CLAUDE_PLUGIN_DATA}` (`~/.claude/plugins/data/<id>/`), which survives updates, and `${CLAUDE_PROJECT_DIR}` | [Plugin Components](https://code.claude.com/docs/en/plugins/components#path-variables-and-persistent-data) |
| Claude Code, never | `${CLAUDE_PLUGIN_ROOT}`, which changes with each plugin version | [Plugin Components](https://code.claude.com/docs/en/plugins/components#path-variables-and-persistent-data) |
| claude.ai projects and Claude Duet | The project's own files and memory | This project's file folder |

### Archived Scheduled Tasks

| Record | Format | Goes to |
| --- | --- | --- |
| Record for people | Markdown, one file per task | This project's files and `~/.claude/archive` |
| Record for agents | JSON, one file per task | This project's files and `~/.claude/archive` |
| Report row | One row per task in one Claude Sheet for all archives | Claude Sheets |
| Index | CSV, one row per archived item | `${CLAUDE_PLUGIN_DATA}` and `~/.claude/archive` |

## Marketplace

Chronicle is its own public git repository in the snow-developments GitHub organization, added to Illusion of Thinking as a git submodule at `projects/chronicle`. The submodule's root is the marketplace root, so `.claude-plugin/marketplace.json` sits at that repository's root with the plugin entry `"source": "./"` ([Marketplace Reference](https://code.claude.com/docs/en/plugins/marketplace-reference)).

| Surface | How it adds the marketplace | Needs |
| --- | --- | --- |
| claude.ai and Cowork | Add marketplace with the Chronicle repository's own URL or `owner/repo` ([Plugins Overview](https://claude.com/docs/plugins/overview)) | The public Chronicle repository on GitHub, which needs no sign-in |
| Claude Code | `/plugin marketplace add owner/repo` ([Install Plugins](https://code.claude.com/docs/en/plugins/install)) | The same repository |
| Illusion of Thinking | Holds the Chronicle repository as a submodule | `.gitmodules` entry for `projects/chronicle` |

Because the Chronicle repository is the marketplace itself, its clone holds no submodules, and the submodule fetch rules for marketplaces do not apply to it.

## Repositories

| Repository | Holds | Visibility |
| --- | --- | --- |
| `snow-developments/illusion-of-thinking` | The root research project | Private |
| `snow-developments/chronicle` | The Chronicle plugin, added to Illusion of Thinking as the submodule `projects/chronicle` | Public |

The Chronicle repository is public so that its GitHub Releases download without a sign-in ([GitHub Community 47453](https://github.com/orgs/community/discussions/47453)). Claude can create a repository only as private, so the repository starts private and becomes public in its GitHub settings after the first push passes the secret scan.

## First Scaffold Commit

The plugin manifest names "Chance Snow <apps@chancesnow.me>" as author and describes Chronicle as "Archives scheduled tasks, sessions, artifacts and ledgers with records for people and agents". The Chronicle repository starts at version 0.1.0. Its first commit holds the plugin manifest, the marketplace file, the tests folder, `deno.json`, the README, `docs/where-records-go.md`, `.gitignore` and this plan at `.agents/plans/Chronicle Plugin Plan.md`. The skills folder arrives with the first command design.

The README opens with one paragraph on what Chronicle does, followed by these sections: Install, Commands, Development, Roadmap and Documentation. The Documentation section links `docs/where-records-go.md`, which holds the full record placement rules.

## Development Tasks

`deno.json` defines the tasks `test`, `lint` and `fmt` in the first commit. The `build` task arrives with the first command design, because the first commit has no skill scripts to compile. It compiles the skill scripts into executables with `deno compile`, so people without Deno can run them, and packs the plugin into a zip in `dist/` for upload to claude.ai. A plugin zip holds at most 5,000 files and 200 MB ([Plugin Support by App](https://claude.com/docs/plugins/platform-support)).

## Marketplace Name

The marketplace file names the marketplace `snow-developments`, so Chronicle installs as `chronicle@snow-developments`.

## First Push

The new `illusion-of-thinking` repository receives every branch of the local repository after a secret scan passes.

## Secret Scanning

[Gitleaks](https://github.com/gitleaks/gitleaks) and [Kingfisher](https://github.com/mongodb/kingfisher) both scan before every commit and every push, and a finding from either one blocks the commit or the push.

## Compiled Executables

The `build` task compiles executables for Windows x64, Windows ARM64, macOS ARM64, macOS x64, Linux x64 and Linux ARM64 ([deno compile](https://docs.deno.com/runtime/reference/cli/compile/)). During development the `build` task writes each executable into its skill's scripts folder, which Chat, Cowork and Claude Code all accept. `.gitignore` excludes every build artifact, including the executables and `dist/`. The executables run on the V8 engine. Each release publishes them to the Chronicle repository's GitHub Releases, and on first run each skill downloads its platform's executable into the plugin data folder, which keeps the plugin under the 200 MB limit. Once the marketing website exists, the executables are also hosted at https://snowdevelopments.co/chronicle.

## Releases

A GitHub Actions workflow is the main publish path, and `deno task publish` on TheToaster is the backup. A release is cut only when a push to main contains a version bump in `plugin.json`. Each release gets a git tag such as `v0.1.0` for GitHub Releases and the audit trail. Each skill downloads the release that matches the version in `plugin.json`, and checks the executable against a SHA-256 checksum file published in the same release. GitHub Actions runs free on public repositories ([Billing and Usage](https://docs.github.com/en/actions/concepts/billing-and-usage)).

## Download Failures

When a skill cannot download or run its executable, it stops and tells the user what went wrong and why. Every skill has a Troubleshooting section that covers these problems, such as Cowork's network setting blocking github.com ([Cowork Network Access](https://claude.com/docs/cowork/guide/network-access)).

## Commit Messages

| Repository | Subject | Body |
| --- | --- | --- |
| `chronicle` | `Initial commit` | None |
| `illusion-of-thinking` | `Add "Chronicle" submodule: Tracks and archives agent work with records for people and agents` | Written with the git-guidance skill |

## Secrets

Transcripts are redacted before writing, raw transcripts are git-ignored, and a secret scan blocks any write that still holds a match.

## Future Work

| Item | Note |
| --- | --- |
| Command designs | Each command's inputs, outputs, confirmation steps and record homes get their own grilling in the plugin project |
| Secret classification | Which patterns count as secrets, decided in the plugin project |
| Publish workflow | Grilling, designing, writing and committing the GitHub Actions publish workflow and the `publish` task in `deno.json` |
| Marketing website | A page for Chronicle at https://snowdevelopments.co/chronicle, also listed in the README's Roadmap section, which also hosts the executables |
| QuickJS engine | Switch the executables to QuickJS once it ships in a stable Deno release |

## Sources

[Plugin Components](https://code.claude.com/docs/en/plugins/components), [Marketplace Reference](https://code.claude.com/docs/en/plugins/marketplace-reference), [Install Plugins](https://code.claude.com/docs/en/plugins/install), [Plugins Overview](https://claude.com/docs/plugins/overview), [Platform Support](https://claude.com/docs/plugins/platform-support), [Ledger Audit](Ledger%20Audit.md).
