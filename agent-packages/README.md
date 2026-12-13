# ai-agent-telemetry hook packages

These retained packages are a compatibility surface for repositories that already install telemetry hooks through APM.
New setups use the platform installer in the [root README](../README.md#installation), which installs the CLI and
registers machine-wide hooks.

The compatibility surface is three packages with native APM hook assets, one each for Claude Code, Codex, and Cursor.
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

Repositories that install the hooks through APM may keep doing so while they migrate. Install the package for each
harness the repository targets. Each package declares its own `targets:` in `apm.yml`, because APM 0.36 and later no
longer routes hook files by file name, and refuses to install a package that holds a hook file for another target.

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

The former single package, `agent-packages/ai-agent-telemetry`, no longer exists. A repository that depends on it
uninstalls it first, so that APM removes the hooks it deployed, and then installs the packages above:

```sh
apm uninstall Netcracker/qubership-ai-agent-telemetry/agent-packages/ai-agent-telemetry
apm install Netcracker/qubership-ai-agent-telemetry/agent-packages/ai-agent-telemetry-claude --target claude
```

If the dependency is only edited in `apm.yml`, `apm install` keeps the old hook entries as unmanaged ones and warns
`Kept a hook entry`; a later `apm uninstall` of the new package then leaves them in the harness configuration.

Before the platform installer writes machine-wide hooks, it strictly removes the exact legacy dependency from the
global APM manifest. A missing APM executable, an invalid global manifest, or a failed removal stops migration. The CLI
does not edit repository-local APM manifests, so repositories may keep their APM hook packages while they migrate.

After the platform installer has refreshed the machine-wide hooks, verify the setup and remove the repository-local
package dependency through the repository's normal APM workflow.

After refreshing the Codex hook, fully restart Codex. If prompted, inspect and approve exactly
`ai-agent-telemetry ingest --agent=codex`.

Machine-wide lifecycle management uses `ai-agent-telemetry update` and `ai-agent-telemetry uninstall`. Removing these
APM compatibility dependencies does not uninstall the managed CLI or machine-wide hooks.
