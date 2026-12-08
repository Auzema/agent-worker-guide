# Agent Worker Guide

Give your coding agent one Markdown file to set up the workers you want it to use. The agent you talk to is the **orchestrator**. It configures your chosen API providers or signed-in CLI accounts, checks which models actually work, and records how to use them within your budget.

## Quick start

1. Open a coding agent that can read files, write configuration at your chosen scope, and run commands.
2. Download, attach, or paste [AGENTS.md](AGENTS.md).
3. Say **“Install this workflow.”**

On a fresh installation the agent asks these questions in order, in your language. You can also answer all three in your first message.

| Question | Your choices |
|---|---|
| Where should workers come from? | A custom API provider, signed-in subscription accounts, or both |
| Where should the workflow apply? | This project only, or across projects for your current OS account |
| Which CLI or app should coordinate the work? | agy, Codex CLI, Claude Code, or another host you name |

For example, someone who uses two sources could start with this request.

> Install this workflow for this project. Use Codex CLI as the orchestrator. Use my subscription first and my custom API only if the subscription runs out of quota. Use synthetic inputs for setup. Ask me for the API spending cap before running a paid trial.

The agent asks for any remaining choices, such as the account, permitted data, spending limits, and fallback. You enter the key in a hidden prompt or sign in through the selected CLI. Keep credentials out of chat. If you choose a session manager such as Orca or Herdr, the agent checks its official documentation and installed version before using it.

## What the agent verifies

| Setup | What happens |
|---|---|
| Instructions only | Installs the guide at the chosen scope, preserves existing instructions, and checks that the host loads it. |
| One worker at a time | Verifies account access to the exact model and runs a small task with a known result through each enabled route. |
| Worker pool | Runs the same three tasks on each candidate, measures the requested concurrency, ranks models, and rehearses recovery from a failed worker. |

You choose **source priority**, such as subscription first and API second. In a pool, **model priority** comes from measurements. A primary must pass all three tasks and complete at least 90% of requests at the intended load. A backup must pass at least two tasks and complete at least 70%. Within a group, the guide ranks candidates by tests passed, then a version-matched Artificial Analysis score when available, price, and latency.

## After setup

The agent reports **Ready** for the verified scope or **Pending** with the missing evidence. For worker setups, it saves a private profile with the chosen routes, limits, checks, and how to start the first job. Before dispatching work, it checks the data scope, model context window, and remaining budget, including the cost reserved for requests already in flight.

For ordinary edits, the guide scales verification to the task. A link change can use a link check. A bug fix gets a behavior test. Changes involving money, permissions, or concurrency get checks for the failures that matter.

The verification approach draws on Lauren’s post about moving repeatable decisions into tools the project owns. The worker setup and routing procedures are adaptations for this guide. [Original post by @poteto](https://x.com/poteto/status/2130046873268334977)
