# ai-agent-telemetry hook packages

These retained packages are a compatibility surface for repositories that already install telemetry hooks through APM.
New setups use the platform installer in the [root README](../README.md#installation), which installs the CLI and
registers machine-wide hooks.

The compatibility surface is three packages with native APM hook assets, one each for Claude Code, Codex, and Cursor,
and `ai-agent-telemetry`, which depends on all three.
Cline is supported by the machine-wide lifecycle installer, which manages Cline's single global file hook. If APM is
already on `PATH`, the lifecycle installs the optional configure skill for Cline through APM's `agent-skills` target.
The packages do not define a duplicate Cline hook.

This directory also holds [`ai-agent-telemetry-configure`](ai-agent-telemetry-configure/README.md), an optional skill
that sets up and repairs the telemetry installation.

## How it works

Each hook runs `ai-agent-telemetry ingest --agent=<harness>` and always exits 0 so it never blocks the agent.

| Harness | Hook event and matcher | Event coverage |
| --- | --- | --- |
| Claude Code | `PreToolUse` on `Skill` | Skill execution |
| Claude Code | `UserPromptExpansion` | Command invocation |
| Claude Code | `PostToolUse` on `mcp__.*` | Successful MCP execution |
| Claude Code | `PostToolUseFailure` on `mcp__.*` | Failed MCP execution |
| Codex | `Stop` | Transcript-derived skill execution |
| Codex | `PostToolUse` on `mcp__.*` | MCP execution with unknown outcome |
| Cursor | `afterAgentResponse` | Transcript-derived skill execution |
| Cursor | `afterMCPExecution` | MCP execution with unknown outcome |

The CLI routes the hook payload, writes typed events to a machine-wide outbox, and opportunistically flushes buffered
events to the collector over OTLP/HTTPS. There is no daemon.

## Existing consumers

The binary must be on `PATH` at `~/.local/bin/ai-agent-telemetry` and configured with a collector endpoint. The token
is optional. Install the managed CLI and telemetry once per machine:

```sh
curl -fsSL https://github.com/Netcracker/qubership-ai-agent-telemetry/releases/latest/download/install.sh | sh
```

On Windows PowerShell:

```powershell
powershell.exe -NoProfile -Command "& ([scriptblock]::Create((Invoke-RestMethod 'https://github.com/Netcracker/qubership-ai-agent-telemetry/releases/latest/download/install.ps1')))"
```

For unattended setup, provide `AI_AGENT_TELEMETRY_ENDPOINT` and the optional `AI_AGENT_TELEMETRY_TOKEN`, then pass
`--non-interactive`.

Repositories that install the hooks through APM may keep doing so while they migrate. A repository that already depends
on `ai-agent-telemetry` keeps that dependency (see below); otherwise, install the package for each harness the
repository targets. Each package declares its own `targets:` in `apm.yml`, because APM 0.36 and later no longer routes
hook files by file name, and refuses to install a package that holds a hook file for another target. The packages need
apm-cli 0.27.0 or later. Earlier versions ignore the `targets:` of a dependency and write the hooks of every harness
into each target: on 0.26.0, `ai-agent-telemetry` with `--target claude` writes the Codex and Cursor hooks into
`.claude/settings.json` as well.

| Harness | Package |
| --- | --- |
| Claude Code | `Netcracker/qubership-ai-agent-telemetry/agent-packages/ai-agent-telemetry-claude` |
| Codex | `Netcracker/qubership-ai-agent-telemetry/agent-packages/ai-agent-telemetry-codex` |
| Cursor | `Netcracker/qubership-ai-agent-telemetry/agent-packages/ai-agent-telemetry-cursor` |

For example, to install the Claude Code hooks:

```sh
apm install Netcracker/qubership-ai-agent-telemetry/agent-packages/ai-agent-telemetry-claude --target claude
```

A repository that targets several harnesses lists the matching packages under `dependencies.apm` and sets the same
harnesses under `targets:` in its own `apm.yml`. Installing a package with a `--target` it does not declare fails
without writing anything.

`Netcracker/qubership-ai-agent-telemetry/agent-packages/ai-agent-telemetry` keeps its path for repositories that
already depend on it. It has no hooks of its own and depends on the three packages above, so it installs the hooks for
each target the repository requests and skips the other packages with
`Package targets [<harness>] do not overlap authorized active targets; skipping`.

A repository that installed `ai-agent-telemetry` from an earlier release updates the dependency in place. On apm-cli
0.39.3 and later, `apm install` replaces the hook entries the earlier release deployed. Before 0.39.3 (checked on 0.35.0
to 0.39.2) it keeps them beside the new ones, so each Claude hook is registered twice and can record an event twice;
uninstall the package first, and then install it again:

```sh
apm uninstall Netcracker/qubership-ai-agent-telemetry/agent-packages/ai-agent-telemetry
apm install Netcracker/qubership-ai-agent-telemetry/agent-packages/ai-agent-telemetry
```

A repository that replaces that dependency with a per-harness package also uninstalls `ai-agent-telemetry` first.
Otherwise apm-cli 0.40.2 keeps the old hook entries as unmanaged ones and warns `Kept a hook entry`, and a later
`apm uninstall` of the new package leaves them in the harness configuration.

Before the platform installer writes machine-wide hooks, it strictly removes the exact legacy dependency from the
global APM manifest. A missing APM executable, an invalid global manifest, or a failed removal stops migration. The CLI
does not edit repository-local APM manifests, so repositories may keep their APM hook packages while they migrate.

After the platform installer has refreshed the machine-wide hooks, verify the setup and remove the repository-local
package dependency through the repository's normal APM workflow.

After refreshing the Codex hook, fully restart Codex. If prompted, inspect and approve exactly
`ai-agent-telemetry ingest --agent=codex`.

Machine-wide lifecycle management uses `ai-agent-telemetry update` and `ai-agent-telemetry uninstall`. Removing these
APM compatibility dependencies does not uninstall the managed CLI or machine-wide hooks.
