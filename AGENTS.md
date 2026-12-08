# Apply this agent workflow

Give this file to an agent and say **"Install this workflow."** An attachment, pasted text or a file with another name works. You can also provide your worker source, installation scope and preferred CLI in the same message.

**Agent instructions.** An explicit install or apply request starts the interview below. The user chooses how workers are accessed and where the workflow is installed. You discover the documented commands, configure the chosen tools and run the checks. The user handles private key entry or interactive sign-in. Ask for specific write or execution access only if needed to finish. An ordinary project task uses **Everyday work** below.

Use a check the project can own whenever it can decide whether work is correct. The techniques in **Everyday work** draw on Lauren's post. The installation and worker procedures below are adaptations for this guide. [Original post by @poteto](https://x.com/poteto/status/2130046873268334977)

## 1. Ask how and where the user wants to run workers

For a bare "install" or "apply", your first reply is the **first unanswered question** in this table. Present its choices in the user's language and **wait for the answer** before moving to the next row. Accept multiple answers in a single reply. Use explicit choices already given, including "this project" as an answer to the scope question. If the user explicitly asks for rules without workers, skip the source question. Begin discovery, credential checks and writes only after the applicable questions have answers.

| Decision | Ask the user | Choices to offer |
|---|---|---|
| Worker source | How would you like to run your workers? | A custom API provider with an API key · subscription accounts through signed-in CLIs such as agy, Codex CLI or Claude Code · both API and subscription accounts |
| Install scope | Where should this workflow be available? | Across projects on this machine for your current OS account · this project only |
| CLI or app | Which CLI or app should run the orchestrator? | agy · Codex CLI · Claude Code · another CLI or agent app (give its name) |

The last row selects the agent that reads the workflow. Its worker accounts may use different CLIs. For example, Codex CLI can be the selected host while a Claude Code account is a requested worker route, subject to documented support. Ask about worker tools and session management in step 2.

### Inspect the selected scope

Discover only the selected host, its configuration at the chosen scope and the runtimes needed for that setup. For project-only installation, identify the target root, its instructions and verification commands. For machine installation, find the documented user-level instruction and configuration locations for the chosen CLI and version. This path requires no existing project. Reuse a matching profile only within the scope, machine and account the user chose.

| Setup | Choose it when | Evidence required |
|---|---|---|
| **Local only** | The user explicitly wants instructions without workers | Install the instructions at the chosen scope, verify that the host can load them, then go to step 5. |
| **Single worker** | Jobs run one at a time on a route selected for each job | Verify access, limits and one representative behavioral check for each route to be enabled. Start with concurrency 1. |
| **Worker pool** | The user needs parallel jobs, ranked alternatives or automatic failover | Qualify the routes, measure the requested concurrency and rehearse recovery. A serial failover pool can keep concurrency 1. |

Choose the mode from the requested workload after the intake. Selecting both sources can still mean one worker at a time. Keep the user's choices of source, scope and host independent of concurrency.

Keep one copy within the chosen scope. Preserve existing instructions and reuse a matching pointer on reapply.

- **Project only.** Use the selected host's project-instruction entry point. An empty project can use `AGENTS.md`. If that name is already in use, save the guide at an unused path and add one reference to it. For Claude Code, `CLAUDE.md` can import a guide at the root with `@AGENTS.md`. Verify the actual relative path from the target project. Reuse an approved existing CLI login without changing account-wide defaults.
- **On this machine.** Install for the current OS user using the host's documented user-level mechanism. Verify loading from two unrelated directories without project-level copies. Reference a single shared copy if the user selected multiple supported hosts. If a host supports only explicit reads, offer that limitation or project-only setup and let the user choose. Changing other OS users' configuration requires its own explicit request.

## 2. Ask only for decisions that change the setup

Once source, scope and host are known, bundle only the remaining questions that apply. Reuse answers already given.

- **Custom API.** Ask which provider or compatible endpoint, credential variable name and model or selection rule to use. Read the provider's documentation and use its supported authentication.
- **Subscription.** Ask which worker CLI(s) and signed-in account alias(es) to use, plus the permitted plan allowance. Verify that the CLI supports the requested worker operation under that account. Use its documented sign-in mechanism. Switching to API-key billing requires permission for the API route.
- **Both.** Collect the applicable details for each source. Ask how jobs should be routed, which source goes first and whether switching between them is allowed. Track API spend and subscription usage separately.
- **Worker launcher.** Ask whether to call the selected workers directly or manage sessions via Orca, Herdr or another named tool. Resolve the manager from its official documentation as described below.
- **Data.** For each source, may it receive synthetic test inputs? Which projects, directories or data may it receive during real work? What must stay local?
- **Limits.** Record the numeric setup and operating ceilings for each route, using the applicable currency or subscription quota unit and period. For a pool, include the target number of simultaneous jobs. A zero monetary cap permits only verified zero-cost operations and still requires permission to send the input.
- **Fallback and installation.** If a worker fails, should the current agent finish locally or use a specific alternate route? If a selected tool is missing, identify the official package and install scope and obtain permission for that installation. Use an existing approval for the exact action.

The user may authorize a rule such as "choose the cheapest model that passes within this cap." Apply that rule to the observed candidates. If the catalog or price is needed for an informed decision, obtain the permitted metadata, show the eligible choices and the estimated cost of the proposed trial or batch, and ask only for the remaining choice. Record the answers as you go. A draft can be resumed after a failed probe or a later reply.

## 3. Read the docs, configure the route and test access

**Before installing, configuring or driving Orca, Herdr or any unfamiliar provider, CLI or session manager, find and read its official documentation.** Start with the product's official site, published package or upstream repository. Check the installed version and its `--help` where available. If the name is ambiguous or the source cannot be verified, ask for its exact URL and continue the independent setup work. Record the URL and version used. A session manager controls worker sessions. Identify the account and model behind it separately.

1. **Configure.** Use the selected tool's supported configuration at the chosen installation scope or reuse a suitable existing launcher. If installation would require a broader scope, surface that choice before proceeding. For an API, confirm the SDK base URL, full HTTP endpoint, authentication header, model-list semantics, rate limits and output format. For a CLI or native worker, establish how to select a model, submit work, read status and output, set a deadline and cancel. Record an exact command or native action for checking access and running a job.
2. **Authenticate.** Give the user the hidden-entry or interactive sign-in method for the selected route. Store only a variable name or account alias in the profile. When a key was saved after the process started, load it into the intended process or reopen that process. Never ask the user to paste a key, token or authentication header into chat.
3. **Probe the actual route.** Run a bounded, non-generating authenticated check if supported. Intersect the account's allowed IDs with the available models for the intended task. Verify that the selected ID is in that intersection. A public catalog alone is insufficient to establish access. If the provider can prove access only by generation, use the approved synthetic trial in step 4. If credentials exist only in the user's interactive session, give them the exact probe to run and request only the redacted result.
4. **Verify the entry point.** Run the recorded check from a different working directory, using an absolute path or an explicit project argument where needed. For a manager, exercise open, send, read, bounded wait and cancel in a disposable session. Reuse the qualification task below for the send/read check where possible. Count billable actions against the approved setup cap. Capture the model ID, status and redacted error. A failed check leaves that route pending.

As soon as the required answers and credentials are available, proceed through qualification and write the working configuration. A second blanket confirmation is unnecessary. If a specific permission or tool is unavailable, finish the authorized local parts, save the draft and identify the one missing action.

## 4. Qualify only what will be used

List the eligible models with exact IDs, modality, context window, maximum output, input/output price and rate-limit windows. For a single worker, focus on the selected model and any choices the user still needs to make. Label estimates and unknowns. Check the data scope, deadline, allowance and context **before every generation**, including benchmarks and retries.

- **Single worker.** Send one small synthetic task typical of its intended use with a known result. For example, ask a JSON-processing worker to sort and deduplicate `[4,1,4]` and require the parsed result `[1,4]`. Use the same invocation, response parser and timeout that real jobs will use. Inspect returned code before running it in isolation. Record the input, pass criterion and actual result. A serial route with one passing trial is qualified only for the tested task class.
- **Worker pool.** Run three distinct representative tasks with executable gates for each candidate. Use identical tasks across candidates. Record pass counts, successful requests/attempts, latency, token usage and actual or bounded cost. A **primary** needs all three behavioral passes and at least 90% successful requests at the intended load. A **backup** needs at least two passes and 70% success. Record the denominator and keep intentional overload tests separate. Enable a pool when at least one primary qualifies. Within a group, rank by tests passed, then a version-matched Artificial Analysis score when available, price and latency. An unpublished score can be left blank.
- **Capacity and recovery.** For parallel work, increase from one to the requested bound in small batches within all applicable limits. Stop increasing on a 429 or a success rate below 90%. Record in-flight concurrency separately from requests per time window. Test recovery with a simulated failure and a late result; a single-provider pool may use the approved local fallback. Report which parts used fixtures and which reached a live route.

A non-generating probe can leave a route **Configured, awaiting authorized trial**. Compare the first billed usage with the quoted price in the same units. If the bill exceeds the estimate by more than a factor of two, pause further paid calls and resolve the discrepancy. Promote a route to **Ready** only for the task, data scope and capacity actually authorized and verified. A synthetic-only approval leaves real project data out of scope. On reapply, reuse still-valid evidence for the same account, model/version, tool configuration and task class. Recheck access and rerun only invalidated tests within the existing authorization.

### Context and spending check

Set the actual request's output cap to the reserved output. Count the full brief, conversation, tools and checkpoint as input. Count provider-added tokens once. Use the model tokenizer when available. If a conservative bound cannot be established for a model's context, output or charge, resolve that detail or choose another approved route.

Use at most 80% of the context window including output and overhead. Before launching a batch, reserve its entire maximum charge along with any already in flight. Use integer units for currency or quota, round estimates up and the ceiling down. If a CLI has both a cost ceiling and a subscription allowance, check both. The following reference runs in JavaScript; an agent can implement the same comparisons in the project's existing runtime.

```javascript
function withinWorkerLimits({ context, maxOutput, input, output, overhead }, { limit, spent, reserved, next }) {
    const values = [context, maxOutput, input, output, overhead, limit, spent, reserved, next];
    if (!values.every(value => Number.isSafeInteger(value) && value >= 0)) return false;
    return output > 0 && output <= maxOutput
        && input + output + overhead <= Math.floor(context * 0.8)
        && spent + reserved + next <= limit;
}

const tokens = { context: 1000, maxOutput: 300, input: 550, output: 200, overhead: 50 };
const money = { limit: 10, spent: 4, reserved: 5, next: 1 };
if (!withinWorkerLimits(tokens, money)
    || withinWorkerLimits({ ...tokens, input: 551 }, money)
    || withinWorkerLimits(tokens, { ...money, next: 2 })) throw Error("Limit check failed");
```

## 5. Finish and verify the installation

For project worker setups, create or reuse a private `WORKERS.md` in the chosen project and keep it out of version control. For machine setups, keep the private profile in the selected host's user configuration area and identify the owning OS account. Bind permission to send data to the specific projects or paths approved for each source. Installing instructions across projects grants no new data access. If a profile path is already owned by someone else, tracked or serving another purpose, choose an unused private path. Carry unanswered fields forward as `PENDING`.

| Evidence | What to save or check |
|---|---|
| Installation | Chosen scope and host, actual guide/profile paths and evidence that the host loads the instructions at that scope. For project-only setup, include the target root and a relevant project check. For machine setup, include both loading checks. |
| Authorization | Selected source type, named provider(s) or CLI account(s), model choices, data scopes, setup/operating caps and fallback. For both sources, record the routing decision and separate allowances. |
| Route | Official docs and version, actual configuration and invocations, credential variable name, bounded access-check result, selected model and route-specific token/price limits. |
| Qualification | Date, task class, expected and observed behavior, validated concurrency, deadlines and usage. For a pool, include ranking, capacity evidence and recovery outcome. |
| Handoff | State for each route, outstanding items, a command or native action for the first job and how to resume. Mark a blocked route individually when another qualified route can serve the approved setup. |

Use this decision check or its equivalent. Set `scope` when the destination matches the user's choice and `entryPoint` when loading has been verified there for the chosen host. For worker modes, `sources` requires the user's source selection and named routes. Evaluate access, authorization, limits and behavior for each requested route. If one of two requested sources is pending, report the working route separately and keep the combined setup pending. For a pool, `capacity` includes verifying a requested serial bound of one.

```javascript
function missingSetupChecks(mode, evidence = {}) {
    if (!["local", "single", "pool"].includes(mode)) throw Error("Unknown setup mode");
    const required = ["scope", "entryPoint"];
    if (mode !== "local") required.push("sources", "authorization", "docs", "configured", "access", "limits", "behavior");
    if (mode === "pool") required.push("ranking", "capacity", "recovery");
    return required.filter(name => evidence[name] !== true);
}

if (missingSetupChecks("local", { scope: true, entryPoint: true }).length
    || !missingSetupChecks("local", { entryPoint: true }).includes("scope")
    || !missingSetupChecks("single", { scope: true, entryPoint: true }).includes("sources")
    || !missingSetupChecks("pool", {}).includes("recovery")) throw Error("Readiness check failed");
```

Report the selected source(s), scope, host, mode, installed paths and checks actually run. With no missing checks, report **Ready** for that scope. With missing checks, report **Pending** and name the missing evidence and who can supply it. If the user also gave you a job, start it once its route is ready. Otherwise the applicable setup checks complete installation.

## Everyday work

Start with the acceptance criterion. Use the least expensive check that can distinguish a correct result from the failure that matters. Preserve the project's required checks.

| Change | Proportionate workflow |
|---|---|
| Wording, a link or a reversible one-file edit | Fix it locally. Inspect the rendered text or run the relevant link, format or syntax check. |
| Bug, feature or refactor | Reproduce the bug or define a behavior check first. For a refactor, capture passing behavior first. Make the smallest complete change, check callers and run the project's applicable type, lint and test commands. |
| Concurrency, permissions, money, data loss or a broad migration | Add checks for the costly failure: invariants, contracts, rollback, deterministic simulation or staged validation as appropriate. Use independent workers only when their work can be isolated and checked. |

Choose among code structure and types, static analysis, behavioral tests, formal methods, runtime checks, CI feedback and agent judgment. These are tools to choose from. For example, use properties for parsers, differential tests for rewrites, and contracts for two communicating services. When a failure recurs, capture it at the lowest layer that catches it. For a judgment-only rule, compare the same cases with and without the rule and retain an improvement. Report the command and observed result.

### When delegating a job

Give each worker one outcome, necessary context, allowed files/data, constraints, a deadline, the gate and required output. A text worker needs the relevant content in its brief. A coding agent needs an isolated working directory and file scope. The orchestrator owns integration. Record the job, attempt ID, assigned files, worker/session, deadline and reserved cost in a private ledger before launch. Use the project's private ledger or `.workers/ledger.md` for project-only setups. For machine setups, keep separate project ledgers under the private profile's directory. At session start, reconcile unfinished attempts before issuing replacements.

- **Output and review.** Enforce one active writer per file. Read the result and run the gate independently. Discard truncated answers, split oversized tasks and recalculate context before every handoff. For a long CLI session, checkpoint around 70% of the context window. If context usage is hidden, keep the material to read below 30% per session. After two unsuccessful repair attempts, split or reassign the job or use the approved fallback.
- **Bounded waits.** Honor `Retry-After` and shared windows for 429. For a timeout, disconnect or 5xx, retry once if the deadline and budget allow. On a second consecutive failure, probe the source. If the source fails, skip all its models. For 401/402/403, stop using the affected credential or allowance. For 400/404, correct the endpoint, payload or model ID before retrying.
- **Handoff.** Cancel the old attempt. Confirm a writer has stopped or isolate its workspace. Invalidate its attempt ID so late output cannot be merged. Keep uncertain charges reserved, save verified changes and the last error, then repeat the data, context and budget checks for the next approved route. When all routes fail, use the authorized fallback. Record the change of route and report the result of the final gate.
