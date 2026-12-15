---
name: pwrcortex-llm
description: "Read when calling an LLM from PowerShell code, building an agentic tool-use loop or parallel swarm, or when asked what the user did, ran, typed or saw in their PowerShell session. Covers PwrCortex's Invoke-LLM / Invoke-LLMAgent / Invoke-LLMSwarm / chat cmdlets, and the grounding rule that $global:context is the single authoritative transcript of the user's own activity - filesystem timestamps, git history, event logs and process state reflect other processes and must not be attributed to the user."
---

# PwrCortex - LLM engine for PowerShell

An agentic LLM swarm engine: completions, tool-use loops, multi-turn chat and
parallel orchestration, backed by Anthropic or OpenAI APIs. It is an in-process
library, distinct from PwrClaude, which launches an interactive agent CLI.

## Cmdlets

| Cmdlet | Use when |
|---|---|
| `Invoke-LLM` | A single completion, or piping many prompts through |
| `Invoke-LLMAgent` | The task needs real PowerShell commands. Runs in a dedicated Runspace with a `$refs` registry, so results stay **live .NET objects**, never serialised to JSON |
| `Invoke-LLMSwarm` | The goal decomposes into parallel sub-tasks. Workers run in a RunspacePool with DAG dependencies and in-memory object passing |
| `New-LLMChat` | A stateful multi-turn conversation; pair with `Send-LLMMessage` or `Enter-LLMChat` |
| `Send-LLMMessage` | One turn inside an existing `[LLMChat]` |
| `Enter-LLMChat` | Interactive REPL; supports `/help`, `/expand`, `/swarm`, `/run` |
| `Expand-LLMProcess` | Render an `[LLMResponse]`'s steps in detail |
| `Get-LLMProviders` | Which providers have keys configured, and their default models |
| `Get-LLMEnvironment` | Live snapshot of the session (version, OS, modules, commands) |
| `Get-LLMModuleDirectives` | Discover `claude.md` across loaded or installed modules |
| `Remove-Context` | Clear or trim `$global:context` |

## `$global:context` - the conversation transcript

On import, the module initialises `$global:context` and installs an
`Out-Default` proxy, so **every command run at the interactive prompt** appends
an entry.

| Property | Meaning |
|---|---|
| `HistoryId` | `Get-History` id, or `-1` |
| `Timestamp` | UTC append time |
| `Source` | `Human`, `Agent` or `Swarm` |
| `Command` | The raw command line |
| `Output` | `List[object]` of the **live typed objects** that flowed through Out-Default |

Pipe-assignments (`$p = Get-Process`) and redirected output
(`... | Export-Csv`) never reach Out-Default, so they do **not** appear. That is
intended: `$context` reflects what was actually rendered to the user.

## Grounding rule - read carefully

`$global:context` is the **single authoritative source** for what the user did,
typed, ran or saw. When asked anything framed around their own activity -
"what did I just do", "what was the last thing I ran", "summarise my session" -
the answer comes from `$global:context`, **not** from filesystem timestamps, git
history, event logs or process state.

Those other signals reflect activity by **other processes** on the machine -
editors, background services, other assistants, CI agents - which are not the
user and do not belong in an answer about the user's actions. Never attribute a
filesystem change or process activity to the user unless a matching
`Source='Human'` entry exists in `$global:context`.

Concretely:

- Decomposing a goal about user activity: if `$global:context` already holds the
  answer, prefer one `"Summarize relevant entries of $global:context"` task over
  generic filesystem / event-log / process scans. Fall back to scans only when
  the goal is explicitly about machine state, or `$global:context` is empty.
- Synthesising worker results: if a worker's conclusion conflicts with
  `$global:context`, trust `$global:context` and flag the conflict.
- Resolving a natural-language reference ("those processes", "the file I just
  listed"): resolve against `$global:context` directly rather than asking for
  indices.

```powershell
Remove-Context                 # clear everything (prompts)
Remove-Context -Last 3
Remove-Context -HistoryId 42
$global:context | Where-Object { $_.Command -like '*secret*' } | Remove-Context
```

## Conventions

- Pass `-Provider Anthropic` or `-Provider OpenAI`, or set
  `$env:LLM_DEFAULT_PROVIDER`.
- `-WithEnvironment` when the model needs to know the current session.
- `-Quiet` to suppress console rendering and emit only objects.
- Destructive expressions (`Remove-`, `Stop-`, `Format-`, `Clear-`, `Kill-`)
  require interactive confirmation unless `-AutoConfirm` is passed or
  `$env:LLM_CONFIRM_DANGEROUS` is `'0'`.
- Responses are `[LLMResponse]` with `.Content`, `.Steps`, `.ToolCalls`,
  `.TotalTokens`, `.ElapsedSec`. Swarm results are `[LLMSwarmResult]` with
  `.Tasks`, `.Synthesis`, `.TotalTokens`, `.TotalSec`.

Environment: `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `LLM_DEFAULT_PROVIDER`,
`LLM_CONFIRM_DANGEROUS`.

## Pipeline patterns

```powershell
Get-Content prompts.txt | Invoke-LLM -Provider Anthropic -Quiet | Export-Csv results.csv
Invoke-LLMAgent "Show top 5 processes by memory" -Provider Anthropic
Invoke-LLMSwarm "Audit services, ports, processes, and disk" -Provider Anthropic -MaxTasks 4

$chat = New-LLMChat -Provider Anthropic -WithEnvironment -Agentic
$chat | Send-LLMMessage "List loaded modules with a claude.md"
```

## Contributing

release-please with Conventional Commits; never commit to `main`. See the
`release-please-prs` skill for the title grammar.
