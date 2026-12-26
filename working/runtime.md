# The runtime, started again from one sentence

The runtime's design so far, and the starting point for the new project described below. The runtime is designed first; the platform and the apps are deferred. The chapters, `run.md` included, are a source of ideas here, not rules. Something enters this page only because the runtime needs it.

**"Settled" here means agreed for now.** Every decision on this page is work in progress, and can be reopened as more of the design is explored.

## What the runtime is

> A program hands Fiber some work, with the models, tools and limits it may use. Fiber does the work within those limits, logs everything, survives a restart and returns the result.

The program can be yard, the terminal or a short script. Fiber doesn't need to know which.

### What belongs in the runtime

The owner's test for every feature: does it have to sit in the part that talks to models and executes the tool calls they make? If not, it most likely belongs in the program that calls the runtime.

Two things settled earlier failed this test and have moved out of the runtime:

**Queueing agents over a machine limit: the program holds them back, not the hub.**

- The program knows which of its agents matters most. The hub would only know which came first.
- The hub keeps a ceiling on how many agents work at once on the machine, as a safety stop. A start over it is refused at once with a clear reason, and the program decides when to try again.
- An agent that wakes after waiting is let in even over the ceiling, so agents waiting for helpers can't get stuck.
- A helper over the ceiling, or over the program's cap on helpers, is refused too. The agent that asked is told, and can do the work itself or ask later. The library does the same.
- Unchanged: single calls over a provider account's limit still wait their turn, because that is about talking to models. Live calls are still refused at once.
- The cost: every program that starts many agents writes its own queue, and two programs on one machine compete for places with no fair order between them.

**Worktrees, and the file commands the terminal uses: the program does these.**

- No model calls them. Fiber is given a folder and works in it. The program that wants a worktree makes it and removes it.
- With them go the rules for removing a worktree when a session ends, making it again on resume, and pruning old ones.
- The agent keeps its folder, shell and file tools. In the computer group, only those stay.
- A helper that needs a worktree of its own: the agent makes one in its shell, or the program supplies a tool for it. The new folder must be inside what the asker may write to.
- The cost: a program connected to a hub on another machine can't make a worktree or search files there through the hub. An app that needs this runs a small service of its own on that machine, beside the hub.

v0.0.1 today, read at aakshintala/fiber `7f5c1396fdb4` (`docs/invocation.md`, "Isolation", "Deleting and pruning", "Remote clients" and "What the hub speaks"): Fiber makes a worktree for a delegate, for the terminal's "new worktree" switch and for `fiber ask --worktree`; removes it at the end if nothing would be lost; makes it again on resume; and prunes kept ones. A remote client has exactly the terminal's powers.

### A new project, and what happens to Fiber and yard

Settled. The runtime is built in a new project, not inside Fiber. The name isn't chosen; this page says "Fiber" for the runtime until it is.

| Project | What it is |
|---|---|
| Fiber | The coding agent. Frozen: bug fixes, and small improvements needed for daily work or for yard. It keeps its own hub, worktrees and delegates. |
| yard | The software factory that builds all of these |
| The new project | The framework for agentic work, in one repository: the runtime, the platform and example apps |

Inside the new repository:

| Part | Where it starts from | May depend on |
|---|---|---|
| Runtime | Pieces of Fiber: hub, keeper, sessions, providers, tools, log, media | Nothing else here |
| Platform | The pieces of yard that survive | The runtime |
| Example apps | New | The platform, or the runtime alone |

- **Copied piece by piece,** as each is reworked, not all at once. It waited for the single-call measurements, so that less is copied and then thrown away. Those are done ("Measuring what the hub adds to a call" below).
- **The cost:** a fix to shared code may be needed in both places. Of 304 pull requests merged in aakshintala/fiber from 2026-12-11 to 2026-12-25, at least 81 changed code the runtime would also use. The freeze should lower that rate.

Proposed: the runtime comes first, with one example app built alongside it so that something uses it daily. A platform piece is added when an app needs it.

## Settled

- **Work is one of two kinds.** An agent, where a model leads and uses tools, or a single model call with no agent, such as transcribing a file.
- **The runtime doesn't depend on the platform.** No message board, inbox, household or app is needed to run work.
- **The runtime is a new project; Fiber is frozen** ("A new project, and what happens to Fiber and yard" above). Session code gets its own crate there. This replaces splitting Fiber's `main` crate.
- **There are two ways in, over one session crate.** The hub suits work on a computer, and work started through it carries on after the program closes. The library runs a session inside the program, for a program that wants to run the loop itself with its own tools, or that can't afford the extra step to the hub.
- **Fiber2 is for any kind of model, live ones included.**
- **The library offers a Rust API and an experimental C API at first.** Other languages can go through C. Neither promises compatibility yet.
- **The hub's API changes for Fiber2.** v0.0.1's is built around coding-agent sessions.
- **The coding commands stay in the hub, as their own group.** Changing things on a computer is useful well beyond code, so this page calls the group "computer". Nothing in the other groups depends on it.
- **Each agent started through the hub gets its own process,** as in v0.0.1. A crash or a stuck call ends that agent only.
- **What a restart may repeat:** the four rules in "What a restart may repeat" below.
- **A dropped live call is picked up again where possible:** rejoin the same session, else continue from what the provider kept, else start a new call from the log. Recording at the provider is off unless the program asks ("Getting back into a live call" below).
- **No workflow engine underneath,** and Fiber doesn't call itself durable execution. An engine can call Fiber ("Workflow engines" below).
- **The hub makes five promises to a program:** accepted means saved, asking twice does it once, nothing logged is missed, every request gets one final result, and a version only gains things. No promise yet that old versions keep working ("What the hub promises a program" below).
- **Agents over the machine's limit are refused, and the program tries again.** Single calls over a provider account's limit wait their turn. Live calls over it are refused at once ("When there is too much work" below).
- **Worktrees and the terminal's file commands are not in the runtime** ("What belongs in the runtime" above).
- **The runtime runs work in the environment it is given; the platform or the program prepares that environment** ("Who prepares the environment" below).
- **A sandbox is on by default only for work in a plain folder.** Work with a container or virtual machine of its own gets none from Fiber ("Where it runs, and what keeps work apart" below).
- Fiber runs on a machine you choose, with one hub per machine ("Where it runs, and what keeps work apart" below).
- The hub's API has a small core for any kind of work, with agent and computer commands in groups beside it ("The hub's API" below).
- A small client starts the hub when it's needed.
- Limits, the log and cost work the same for both kinds of work.
- The basic unit is a piece of work, not an agent session. An agent session is one kind of it.
- Each model declares what it takes in, what it gives out, and whether it answers at once or takes minutes.
- Images, audio and video are stored beside the log, which points to them.
- A program can supply tools of its own. When an agent calls one and the program isn't connected, the work waits until it is, up to a time limit the program sets.
- A call can take an earlier call's result as input by naming it, without the program fetching the file and sending it back.
- A single call started through the hub gets its own process, as an agent does ("A process for each single call" below). In the library, everything runs in the program's process, except the commands an agent runs.
- An agent gets help by starting another piece of work through the hub, the way a program does. v0.0.1's delegate code is deleted, not carried over. This replaces `run.md` decision 12, which goes through the platform's board ("How an agent gets help" below).
- Without a hub, a one-off command such as `fiber ask` starts one, and the library runs helpers inside the program ("Work that has no hub" below).
- A program passes a secret, such as a password, by name, so the model and the log see only the name. It can also delete a piece of work's log and files. Screenshots can still show private things.
- Live is a way of connecting to a model, open to both kinds of work: live translation is a single call, and a voice model that uses tools is an agent.
- Code mode is the default for an agent with no computer, and each tool declares its effects ("Checking a script before it runs" below).

## Proposed, not settled

- A live call stays open, with input and output flowing at once ("Live models" below).
- The library's API passes plain data, which keeps the C API thin.
- For an agent, the computer group can come down to a folder and a shell, or a folder and code the model writes to call its tools. A further tool, such as a separate edit tool, is added only if it measurably helps. The set is chosen per model, because smaller models may still do better with more tools. The TUI's own commands, such as file search, are separate from the agent's tools.
- Every tool, whether Fiber's own, the program's, an extension's or an MCP server's, reaches the agent the same way ("MCP and code mode" below).
- An agent can start with none of Fiber's own tools. aakshintala/fiber#6542 adds that switch to v0.0.1. It also covers script-only tools: hidden from the model, still callable from a code mode script.

## Open

- The new project's name.
- Which example app is built first.
- Which pieces of yard the platform takes, and whether yard itself later runs on the framework.
- The default limits on how much work runs at once, which need measuring.

## The hub's API

What v0.0.1 has, read at aakshintala/fiber `a5318aea7113` (`docs/invocation.md`, "What the hub speaks"; `crates/contract/src/commands/hub.rs`):

- `start` requires a workspace folder, and what it starts is always an agent session.
- Commands for coding sit beside the general ones: worktrees, searching a workspace, reading and writing its files.
- Nothing starts a single model call.

Settled shape:

| Group | Commands | Applies to |
|---|---|---|
| Core | Start work, list it, watch it, send it input, answer its questions, stop it, fetch its result and files | Every kind of work |
| Agent | Steer, compact, rewind, switch model | Agents only |
| Computer | A folder, a shell, and the agent's file tools | Work that changes things on a computer, code included |

A folder becomes an optional part of starting work. Transcribing a recording needs none.

The computer group acts on the hub's machine, which may not be the one the program runs on.

### What the hub promises a program

Settled. Either side can crash or lose the connection at any moment. These promises let a program recover without guessing:

| Promise | v0.0.1 today |
|---|---|
| **Accepted means saved.** Once Fiber accepts work, a crash of the program, the hub or Fiber's worker doesn't lose it. | To check when this is built. |
| **Asking twice does it once.** The program gives each request an id. If it never got an answer, it sends the same request again, and Fiber returns the first one's result. This holds for as long as Fiber keeps the work's log. | Only for commands to a session, and only while that session's process runs. A copy is rejected as a duplicate. Commands to the hub itself, which include starting a session, aren't resent. |
| **Nothing logged is missed.** A program that reconnects names the last line it saw and gets everything after it. | Reconnecting replays the session's log, then goes live. |
| **Every request gets one final result:** a single call, or each message to an agent. It is done, failed, stopped, limit reached or outcome unknown. | Each turn ends as completed, interrupted or failed. |
| **A version only gains things.** A program ignores what it doesn't recognise. Removing or changing something raises the version number, and Fiber gives that number when the program connects. | The same. |

Not promised: replaying text as it streamed in (the finished text is in the log), replaying live sound or video, or keeping old versions of the API working. The last can wait until other people's programs depend on it.

With the library, work stops when the program does, and resumes from the log when the program starts it again.

v0.0.1's behaviour was read at aakshintala/fiber `4222929781146267238f278e5bd7e12aea7285bc` (`docs/invocation.md`, "The command line", "What each command does" and "Shutdown"; `docs/events.md`, "Versioning").

## Measuring what the hub adds to a call

Measured on 2026-12-25 with a throwaway build of v0.0.1, which is not merged. The same request, a 960 KB audio file, was sent to a stand-in server that waits one second: directly, from inside one program as the library would, and through the hub with a process for each call.

| Calls at once | Library adds, median | Hub adds, median | Hub adds, 95th percentile |
|---|---|---|---|
| 1 | 3.9 ms | 12.5 ms | 25.9 ms |
| 10 | 5.1 ms | 14.9 ms | 29.5 ms |
| 50 | 8.8 ms | 25.9 ms | 67.3 ms |

- **Memory:** each waiting call's process holds 2.8 MiB of its own, 0.9 MiB of it the audio file. At 50 at once that is about 139 MiB through the hub and 60 MiB in a library.
- **Starting the process is not the main cost.** It takes under 2 ms at the median. The largest step for a call made alone is building the HTTP client, about 4 ms, which loads the system's certificates in every new process. A library does that once.
- **At 50 at once, calls queue at the hub,** about 8 ms at the median, because the prototype starts processes one after another on the thread that reads the program's connection. Starting them elsewhere should shorten that; it wasn't tried.
- **Starting the hub** takes 16 ms at the median. The first call after that took 47 ms, against 9 ms for the second, because it also waits for the hub to read the login shell's environment.

**Not measured:** real transcription, and the time to open a new connection to a real provider, which a process for each call pays every time. The machine was also running other builds, and only Linux x86_64 was tried.

Real transcription is separate work: code for a provider's transcription API, and an account billed per use.

The figures, the prototype and how to repeat them are in aakshintala/fiber `1d9ad51bfe56`, `research/single-call-cost/README.md`.

## Three ways to use Fiber

Proposed. Each adds one command group to the one before.

| Use | Groups | Example |
|---|---|---|
| A single model call | Core | Transcribe a voice note |
| An agent with no computer | Core, agent | Make a picture for an invitation, look at it, and try again until it fits the request |
| An agent with a computer | Core, agent, computer | What v0.0.1 does for code; assembling a video |

An agent with no computer starts with no folder, no shell and no file tools. It has only the tools and models the program hands it.

## What a single call looks like

Proposed. A model may loop inside itself, as a diffusion model does when it refines noise into a picture over many steps. Fiber sees none of that: it sends one request and gets one result. Calls differ in how the result arrives:

| Result arrives | Typical of |
|---|---|
| At once, whole | Images, transcribing a short recording, small decision models |
| In pieces as it is made | Text, speech |
| Minutes later, as a job to check on | Video, long recordings |

Changing a result is a new call that takes the earlier result as input. Some providers can also keep the earlier turns on their side.

Generating, judging and trying again is a loop around calls. A model leading it makes it an agent.

Live models fit none of these rows; the next section covers them.

### A process for each single call

Settled, replacing an earlier idea that single calls share one worker process.

- **For:** one rule for all work. A crash or a stuck call ends that call only, and there is no second kind of process to build and look after.
- **Against:** each call pays for a start and some memory, and can't reuse another call's open connection to the provider. v0.0.1's CI holds a session's start, without the hub, to 20 ms, and an idle session has about 3 MiB of its own. Measured, a call through the hub takes a median of 12.5 ms longer than a direct one, or 25.9 ms with 50 at once, and its process holds 2.8 MiB ("Measuring what the hub adds to a call" above). The lost connection reuse isn't measured.
- **The measurements don't change this.** Beside a call that takes a second, the added time is 1.3% to 2.6% at the median. It matters more for calls that take a few tens of milliseconds, which is what the library is for.
- **Rejected: one shared worker.** It saves those costs, but a crash interrupts every call in it.
- **Rejected: inside the hub.** It is the least to build, but a crash there cuts every program's connection.

Sharing can be added later without changing the hub's API, if measuring shows it is needed. A program that makes many calls a second uses the library.

The 20 ms is from aakshintala/fiber `a6d230be0980`, `docs/performance.md`, "Budgets" (Linux x86_64).

## Live models

Proposed. Input and output flow at the same time for as long as the call is open: a voice conversation, or a world model that draws a game's next frame from the player's last move. What Fiber needs for them:

| Need | Why |
|---|---|
| A call that stays open | The program sends input at any moment and output arrives at any moment. |
| Sound and video that skip the hub | They go between the program and the model directly, or through the library in the program. Fiber keeps a control connection for tools, limits and the log. OpenAI's live API supports this split: WebRTC carries the audio while a second "sideband" connection receives events, runs tools and steers the same session. |
| Interruption | When someone talks over the model, the log must keep what was heard, not everything generated. Over a WebSocket, the program has to report how much was played. |
| Reconnecting | Connections drop, and some providers limit how long one lasts: about 60 minutes on `gemini-live-1` and `gemini-4-live`, about 10 on earlier Gemini conversational live models. See "Getting back into a live call" below. |
| Tools that don't block | A slow tool runs beside the conversation instead of silencing it. |
| A cap that works mid-call | Cost grows while the call is open, so Fiber has to be able to end it. |

The log keeps the events and any transcript, and keeps the sound or video only if the program asks.

Providers differ in transport and events, so each needs its own adapter. World-model services are the least settled: fal calls its WebRTC route for them experimental. Voice comes first, then world models over the same open call.

Sources, read 2026-12-25: OpenAI, [server controls](https://developers.openai.com/api/docs/guides/realtime-server-controls) and [interruption](https://developers.openai.com/api/docs/guides/realtime-conversations); Google, [live sessions](https://ai.google.dev/gemini-api/docs/live-session); fal, [WMA](https://fal.ai/docs/documentation/development/wma).

### Getting back into a live call

Settled. The words and pictures lost while disconnected can't be replayed, but the conversation can often go on. Fiber tries these in order, and tells the program which one happened:

1. **Rejoin the same session,** if the provider still has it open.
2. **Continue it in a new session** from what the provider kept, if it kept anything.
3. **Start a new call** with the conversation so far, taken from the log. The words carry over; the tone of voice and anything the model saw don't.

| What broke | OpenAI (GPT-Live) | Gemini Live |
|---|---|---|
| Fiber's control connection only | The sound runs between the program and the model, so Fiber attaches to the same session again. OpenAI replays the last 3 seconds of events. | Its guide describes one connection carrying everything, so this is the next row. |
| The program's sound or video connection | A new session forked from the stored recording, but only if storing was switched on at the start and the recording was completed. Otherwise step 3. | The same session over a new connection, using a token Fiber saved: up to 2 hours later on `gemini-4-live` and earlier models, 1 hour on `gemini-live-1`. |

What this asks of Fiber:

- Log the session id, and each new resume token, as soon as it arrives.
- Ignore replayed events it has already logged, by event id, so that a tool isn't run twice. A tool call half done at the crash follows the rule in "What a restart may repeat".
- Keep storing at the provider off unless the program asks, because it leaves a recording there.
- After a restart, check the spending cap first. While Fiber is down, a call that is still open keeps costing money and nothing enforces the cap.

Not tested: that an OpenAI session stays open while Fiber's control connection is gone. The guide describes reattaching but doesn't say how long the session waits.

Sources, read 2026-12-25: OpenAI, [server controls](https://developers.openai.com/api/docs/guides/realtime-server-controls) and [live conversations](https://developers.openai.com/api/docs/guides/live-conversations); Google, [live sessions](https://ai.google.dev/gemini-api/docs/live-session).

## Checking a script before it runs

Settled. In code mode the agent writes a script that calls its tools. If tools are the script's only way to affect anything, and each declares its effects (reads files, changes files, uses the network, spends money, asks a person, acts on an outside account), Fiber can list the effects a script could have before running it. Policy or a person can then allow or refuse the whole script.

- **Acting on an outside account** means sending, buying, booking or deleting something there. The tool also says whether it can be undone.
- **What it can't tell:** values worked out while the script runs, such as which file gets deleted. Each call is still checked as it happens.
- **Bash breaks it.** A script that may call a shell can do anything the shell can. The check is strong for an agent with only the program's tools, and weak for one with a shell.
- **The language:** a small subset of one that models already write well, with no way to run text as code or to pick a tool by a computed name. A new language would have no training behind it.

v0.0.1 already has the base: its code mode runs Lua whose only host call is `host.tool`, and later permission reviews see the inner calls (`docs/extensions.md`, "Code mode"; `docs/permissions.md`, "The reviewer"; read at aakshintala/fiber `f010fac1855f`). Today only the script as a whole is reviewed; an inner call gets the denies and hooks, but no review of its own. Working out a script's effects before it runs, and checking each inner call against them, would be new.

Evidence on tool sets: Microsoft's [FreeHand](https://github.com/microsoft/FreeHand), with one bash tool, reports the best score and lowest cost in all 11 settings with frontier models, and worse scores than first-party harnesses with three lower-tier ones. These are its authors' own results, and its README doesn't test code mode. [Philipp Schmid](https://www.philschmid.de/code-mode) reports Factory's Droid gaining 3.5 points on Terminal-Bench 4 after moving to code mode.

## MCP and code mode

Proposed. They answer different questions. MCP is how Fiber connects to a tool someone else runs. Code mode is how the agent calls tools, wherever they come from. So a script calls an MCP tool as a function, like any other, and the agent can't tell the difference.

The real choice is how to supply a tool:

| | Function in the program | Fiber extension | MCP server |
|---|---|---|---|
| Suits | A program that embeds Fiber | A tool shared across programs on one machine | Someone else's service, or a tool other harnesses use too |
| Runs in | The program | Fiber's process, or one of its own | Its own process, or a remote machine |
| Effects | Declared per call | Declared per call | Hints per tool, the same whatever the arguments |

- **MCP servers can outweigh the agent.** v0.0.1 starts a session's local servers separately for each session, on first use. One written in Node takes 43 to 93 MiB, more than the session itself (`docs/mcp.md`, "Where servers run"; macOS arm64).
- **Scripts need to know what a tool returns.** MCP lets a server declare it, but not every server does. Without it, a script has to print the result and look first.
- **A local MCP server is a program on the computer.** An agent with no computer gets remote servers only, unless the program allows a local one.

## An agent with no computer

Settled. Code mode suits this kind best. With no shell, tools are a script's only way out, so the check before it runs is at its strongest. The agent starts with one script tool, and the program's functions are what the script can call.

What "by default" means:

- **An agent with no computer** sees one script tool. The program can switch to showing the model each tool directly, for a model that writes poor scripts.
- **An agent with a computer** keeps its shell and can use code mode beside it, as in v0.0.1. The check before a script runs is weak there, so it isn't the reason to use it.
- **A tool that declares no effects** counts as able to do anything, so a script that uses it can't be cleared on declarations alone.
- **Starting a helper from a script** returns at once with the helper's id. The script doesn't wait for it, since scripts are short.

Not measured: how well smaller models do with one script tool compared with direct tools.

## What a session costs in memory

From v0.0.1's CI budgets on Linux x86_64 (aakshintala/fiber `b4bafe896c98`, `docs/performance.md`):

| Session | Peak memory | Private to the session |
|---|---|---|
| Idle | about 13 MiB, limit 14 | about 3 MiB |
| Busy or resumed | limit 46 MiB | not listed |
| After a busy turn | not listed | limit 16 MiB |

The rest is mostly program code, which sessions share. So 100 sessions that have each done a turn need up to about 1.5 GiB of private memory, before the commands and MCP servers they start. That is light enough for a process per agent.

## How an agent gets help

Settled. An agent that wants help starts another piece of work, with the same start a program uses. The helper can be an agent on any model, or a single call. There is no separate kind of work called a delegate or subagent, and v0.0.1's delegate code is deleted. The model may still get one convenient tool, such as "start five and return five answers", built on top.

What ties a helper to the agent that asked:

| | Rule |
|---|---|
| Permissions | Never wider than the asker's |
| Money | Counts against the asker's cap, so helpers of helpers do too |
| Stopping | Stopping the asker stops its helpers, unless a helper was started to carry on |
| The asker finishes first | It is told once that helpers are still running, then waits for them. A helper started to carry on is not waited for, and its result goes to the program |
| A crash of the asker | The helpers carry on, and the asker collects their results when it resumes |
| Who can see it | The program sees each helper as ordinary work, with the id of the work that asked for it |

- **No depth limit.** The money cap and the machine's limit hold back runaway starting. Work on a subscription has no money cost, so the program can also cap the total number of helpers.
- **Gained:** one way to start, watch, stop and pay for work, and a helper can be any kind of model.
- **The cost:** more freedom to start work than v0.0.1's fixed limits allow, so a poor default cap would waste more.
- **Different from `chapters/run.md`, decision 12:** help there goes through the platform's board, and nothing ends because another run did. The runtime has no board, and helpers left running after a stop would spend money for nobody. The platform can still build board requests on this.

v0.0.1 today, read at aakshintala/fiber `a6d230be0980` (`docs/delegates.md`, "What a delegate is", "Limits" and "Lifetime"; `docs/loop.md`, "Spending budget"): a delegate is an agent session started as a job of its parent, at most 10 at once and 2 levels deep. Its spending counts towards the parent's budget, stopping reaches every descendant, and it carries on if the parent's process dies without a shutdown.

### Work that has no hub

Settled. v0.0.1 runs a session without the hub in one case, `fiber ask`, and Fiber2 adds the library. They get different answers:

| | How helpers start |
|---|---|
| A one-off command, such as `fiber ask` | It becomes a small client: it starts the hub if none is running, and its work goes through the hub like any other. The hub exits when it is no longer needed. |
| The library | The agent uses the same start, but the library inside the program answers it. Helpers run in the program's process. |

So an agent asks for help one way, and whatever started the agent answers: the hub or the library. Neither needs separate delegate code.

What differs in the library:

- **Helpers stop when the program stops or crashes,** as all library work does. Each resumes from its log when the program starts it again.
- **The program sets how many helpers may run at once.** One over the limit is refused, and a waiting agent doesn't count. The hub's machine limit doesn't see them.
- **A crash in one can take down the rest,** since they share a process. A program that needs them apart uses the hub.

Rejected:

- **The library always sends helpers to a hub.** An iPhone app can't start a second program, and the program's own tools would have to be reached from another process.
- **No helpers in the library.** An agent would then lose an ability because of how it was started.

The cost for `fiber ask`: a run in a script or CI also starts a hub. In the single-call prototype that took 16 ms at the median, and the first call after it was about 38 ms slower than the second. The same cost for an agent isn't measured. The hub must also stay up while any single call is queued. If the hub is at its limit, the command tries again up to a time limit.

v0.0.1 today, read at aakshintala/fiber `111bc83496eb` (`docs/invocation.md`, "Two doors", "Processes" and "The hub"; `docs/tools.md`, "The keeper"): `fiber ask` hosts its session in its own process, and the keeper starts delegates, so no hub is involved. A hub started by a client exits once no client has been connected for a set time.

## When there is too much work

Settled. The program queues its own agents, because it knows which matters most. The hub keeps a limit only as a safety stop, and queues only single calls.

| Work | Limit | Over the limit |
|---|---|---|
| Agents | How many may be working at once on this machine | Refused at once, with the reason; the program tries again |
| Single calls | How many may be open at once per provider account, since the provider's limits matter more than this machine's | Waits its turn |
| Live calls | The provider's limit for the account | Refused at once, because a person is waiting to talk |

- **An agent that is only waiting doesn't count.** It may be waiting for a person, for the program, or for work it handed to Fiber. If a waiting agent kept its place, agents waiting for helpers could fill every place and the helpers would never start. When what it waited for arrives, it is let in even over the limit.
- **An agent that waits a long time gives up its process** and comes back from its log. v0.0.1 does this after 30 idle minutes, but not while the agent has helpers or other jobs running.
- **The program can see that a single call is queued,** and can set a time after which it no longer wants it. A call dropped that way ends as "limit reached".
- **The limits are settings.** The defaults should come from measuring, not from a guess.

What this doesn't control is what the agents run. One build can use more memory than many agents ("What a session costs in memory" above), and Fiber can't tell beforehand. A program that starts heavy work, as yard does with builds, keeps its own limit on that.

The library has no queue across programs: each program decides how much it starts.

v0.0.1 today, read at aakshintala/fiber `4222929781146267238f278e5bd7e12aea7285bc`: a session runs at most 10 delegates, and the eleventh is refused, not queued (`docs/delegates.md`, "Limits"); idle exit is in `docs/invocation.md`, "Lifecycle". I found no limit for the whole machine in the docs I checked.

## Where it runs, and what keeps work apart

**Where.** Settled. Fiber runs on a machine you choose: your own, or one you rent. It is the same program on each, and one hub looks after one machine. A program that wants to use several machines connects to the hub on each. Left out for now: a hosted service shared by many customers, Fiber renting machines itself, and moving work from one machine to another while it runs.

**What keeps work apart.** Settled. A process per agent contains crashes, not file access: every agent runs under the same account. What keeps files apart depends on the environment the work is given ("Who prepares the environment" below):

- **A container or virtual machine of its own:** that is the boundary. Fiber adds no sandbox inside it, which would mostly repeat the same limits. Whoever starts the container sets its files and network.
- **A plain folder on a machine shared with a person or other work:** nothing else separates it, so the operating system confines the commands the agent runs. This is on unless the program turns it off, and the rest of this section is about it. Several pieces of work inside one container count as this case.

For a plain folder:

| | By default | The program can |
|---|---|---|
| Changing files | Only the work's own folder and the temp folder | Add folders |
| Reading files | Anything the account can read, except Fiber's credentials and paths the person has blocked | Narrow it to the work's own folder and the system's programs |
| Network | Off | Turn it on. The hub's own socket stays blocked either way. |

- **Going further needs approval.** A command that needs more than this goes through the permission check, as in v0.0.1.
- **If the machine can't confine commands, the work is refused,** unless the program said it may run without.
- **Two pieces of work given the same folder share it.** For code, the program can make a separate git worktree for each.
- **The temp folder is one per piece of work.** A shared one would let them change each other's files.
- **An agent with no computer runs no commands,** so none of this applies to it. The program's own tools and MCP servers aren't confined: they run with whatever rights they already have.
- **The library confines commands the same way,** because they run as processes of their own.

**What this doesn't protect against.** All work still shares one account and one operating system, so it suits an agent that makes mistakes, not hostile code. For that, give the work a container or a virtual machine of its own. A small virtual machine per agent would be stronger than a container and can come later as another kind of environment (`chapters/run.md`, decision 10); its memory cost isn't measured here.

**To check when this is built:** network on with the hub's socket still blocked. v0.0.1 blocks every socket or none.

v0.0.1 today, read at aakshintala/fiber `38990825342d` (`docs/sandbox.md`, "The rule", "What a confined call can do" and "What it cannot do"; `docs/permissions.md`, "Confinement"): the sandbox exists on Linux and macOS but is off by default. When on, commands write only to the workspace, the shared temp folder and granted paths, read nearly everything, and have no network. If it is on but unavailable, commands run unconfined, after review when the reviewer is enabled.

### Who prepares the environment

Settled. An environment is what a piece of work finds when it starts: the operating system, the installed programs, the files. The work splits in two:

| Job | Whose |
|---|---|
| Run the work in the environment it is given, enforce its limits, log which one it was, and refuse to start if it isn't there | The runtime |
| Decide what goes in it, build it, version it, store it, and choose which work gets which | The program, or the platform once there is one |

- **Why the split falls there:** a program with no platform still needs its work confined, so running and enforcing can't wait for the platform. What to install depends on the job, which the runtime doesn't know.
- **At first an environment is a folder on the machine,** with whatever is installed there. A container or virtual machine image would be another kind the runtime accepts by name, using existing image formats and not one of Fiber's own.
- **Only the agent's commands run inside it.** The model loop, the log and the credentials stay outside, so an image needs no copy of Fiber and holds no keys (`chapters/run.md`, decision 9).
- **The cost:** without the platform, each program prepares its own environments.

## What a restart may repeat

Settled. After a crash, finished work is read from the log and never done again. For work that was half done:

| Half done | What Fiber does |
|---|---|
| A tool call | Doesn't run it again. The agent is told the outcome is unknown and decides. This is v0.0.1's rule. |
| A single call running as a provider's job, such as a video | Logs the job's id as soon as the provider returns it, then checks on that job instead of starting another. |
| Any other single call | Marks it "outcome unknown" and tells the program. It is sent again only if the program allowed that when it started the call. |
| An agent's own model call | When the agent is resumed, it carries on with a new model call. The lost reply may be paid for twice. |

If Fiber dies after sending a job but before logging its id, the job falls under the third row.

v0.0.1's rule was read at aakshintala/fiber `4222929781146267238f278e5bd7e12aea7285bc` (`docs/events.md`): Fiber re-runs no call a crash left without a result, even one that only reads. The one exception is a call that was waiting on a person, which asks again.

A live call is different: see "Getting back into a live call" above.

## Workflow engines

Settled: Fiber isn't built on a workflow engine such as Temporal, Restate or DBOS, and doesn't call what it does "durable execution", because that name promises what those engines provide. Nothing here needs timed sleeps, schedules or work spread over several machines yet. A program that uses an engine can call Fiber as one of its steps.

What Fiber does is narrower: it keeps finished work and doesn't redo it.

**A program with a loop of its own** can use that, through "Asking twice does it once" above. It gives each request a fixed id, such as `scene-12-voice`. After a crash it runs from the top and sends the same ids, and Fiber answers the finished ones from the log. The same id with different input is refused, so a changed program can't be given an old answer. The program's own steps, such as sending an email, are not covered. The same ids make an engine's automatic retries safe.

**Left out for now: resuming a code mode script halfway.** Fiber could run the script again and answer its finished calls from the log. That would need scripts that make the same calls every time, and a log that keeps every result whole. Scripts are short (v0.0.1 stops them at 60 seconds), so a crashed script follows the rule for any tool call: the agent is told the outcome is unknown and decides. Worth another look if scripts start to run long or spend much.

Sources, read 2026-12-25: Temporal, [workflow definition](https://docs.temporal.io/workflow-definition); Restate, [key concepts](https://docs.restate.dev/foundations/key-concepts); DBOS, [architecture](https://docs.dbos.dev/architecture); v0.0.1, `docs/extensions.md`, "Code mode", at aakshintala/fiber `4222929781146267238f278e5bd7e12aea7285bc`.

## Tested on paper against three programs

`generative-show.md` and `media-pipeline.md` work through a show, a game and a podcast in more detail.

| | Generative game | Generative YouTube | CAD |
|---|---|---|---|
| Single calls | A character's reply, a texture, a sound | Clips, voices, music, picking what to show next | Turning a sketch or photo into a first shape |
| Agent with no computer | Writes levels and quests; plays a character through the game's own tools | Writes the script, judges each clip, asks for another | Edits the design through the CAD program's own tools |
| Agent with a computer | Writes the game's code | Assembles the clips with a video tool | Writes the part as code, renders it, measures it, tries again |
| Stays in the program | The world's state, the physics, drawing each frame | The player, the feed, the audience | The geometry engine, the design file, undo |

The three groups hold: every use lands in one. Five things were missing or wrong:

1. **The program's own tools.** In the game and in CAD, the agent acts through the program ("open the gate", "round this edge"). When the program closes, those tools go with it, so work can carry on only until it needs one.
2. **Results that feed other calls.** A video is dozens of calls, each using files from earlier ones. A restart must not pay again for the clips already made.
3. **Live is wider than voice.** A game drawn frame by frame by a world model needs the same open, two-way call ("Live models" above).
4. **Many small, quick calls.** Game characters may need several replies a second. A program like this embeds the library, which starts no process for a call ("A process for each single call" above).
5. **More kinds of file.** 3D shapes go in and out as well as text, images, audio and video. Fiber should carry a file's type without having to understand it.

## Tested on paper against five more programs

The first three programs make things. These five were picked because they work differently. Fixes 1, 2, 3, 6 and 7 follow from how sessions already work or from what is settled, and are part of the rules above. 4 and 5 are left out for now.

| Program | What it asks of the runtime | What holds | What breaks |
|---|---|---|---|
| A chat bot, or the terminal: one conversation, open for weeks | Sleep between messages, come back with its history | Giving up the process and resuming from the log | 1 |
| A voice assistant that starts longer jobs | Talk, start work, hang up, hear the result later | Live calls, helpers | 2, 3 |
| yard: many agents on one ticket, over hours and several machines | Survive restarts, share one budget, stop everything for a ticket | One hub per machine, the program choosing the machine, a sandbox or container per job | 4 |
| Transcribing 10,000 recordings overnight | Cheap, and not in a hurry | The queue, the limit per provider account, asking twice does it once | 5 |
| An agent using websites as the person: booking, buying, sending | Look at the screen, log in, ask before anything final | Agents with only the program's tools, spending caps | 6, 7 |

1. **A conversation has no final result.** The promise said every piece of work ends in one, which was loose wording. It is each message that gets a result, as each turn does in v0.0.1. The session sleeps in between and resumes from its log.
2. **A live model with tools is an agent.** This page used to call a live call a kind of single call, but a voice model that uses tools and starts helpers leads its own work. Fix: live is a way of connecting to a model, open to both kinds of work. Live translation is a live single call; a voice assistant is a live agent.
3. **An asker that finishes before its helper.** The rules cover stopping and crashing, not finishing. Fix: an agent about to finish with helpers running is told once, then waits for them, as v0.0.1 does with jobs. A helper started to carry on is not waited for, and its result goes to the program. A voice assistant would use that when the person hangs up.
4. **A budget for work the program started separately.** A cap covers an agent and its helpers, but yard's build, review and fix are separate starts. Left out: yard spreads a ticket over several machines, so a cap held by one hub wouldn't cover it. The program tracks what is left and sets each new start's cap from it.
5. **Cheaper calls that can wait.** OpenAI and Google sell calls answered within about 24 hours at half price, sent many to a job. Left out until a program needs it. It can be added later as an option on a single call: Fiber would gather such calls into one provider job, and they would hold no process while waiting.
6. **Effects outside the computer.** The declared effects had no word for sending a message, buying or deleting something in someone's account. Fix: add "acts on an outside account", and let a tool say whether that can be undone.
7. **Secrets in the log.** Logging everything as it is would keep a password typed into a page, and screenshots of private pages. Fix: the program passes a secret by name, so the model and the log see only the name. The program can also delete a piece of work's log and files. Screenshots can still show private things.

Sources for 5, read 2026-12-25: OpenAI, [batch](https://developers.openai.com/api/docs/guides/batch); Google, [batch](https://ai.google.dev/gemini-api/docs/batch-api). For 1 and 3, v0.0.1: `docs/events.md`, "turn_completed"; `docs/delegates.md`, "Lifetime".

## Service, library, or both

Settled: both, over one session crate. What the program can do with the library:

- **Run Fiber's agent loop inside itself,** with its own tools as direct function calls. They can't vanish separately from the work.
- **Write its own loop** and use Fiber for each model call, with the same log, limits and cost.

What that adds to the work: a session can no longer assume it owns its process. The working directory becomes a value it is given, and signals and exit belong to the program. Embedded work stops when the program does and resumes from the log. The hub doesn't see it, and a spending cap covers one program only.

The library also saves time: at the median it adds 3.9 ms to a call made alone, against 12.5 ms through the hub. Control over the loop and tools is still the main reason for it.

The comparison that led here follows.

"Service" here means Fiber's background processes: the hub, which programs connect to, and the session processes it starts. The commands and the terminal are not part of it; they are programs that use it.

As a service, Fiber runs apart from the program, and work carries on when the program that started it goes away. As a library, Fiber runs inside the program, and the work stops when the program does; it can resume later from the log.

| | For | Against |
|---|---|---|
| Service | Work outlives the program. Several programs can watch or steer the same work. One place can hold a spending cap across programs. Any language can use it. | A process to start, update and connect to. Its protocol has to stay compatible. |
| Library | Nothing else to run. Easy to embed and to test. Direct calls, with no protocol between. | Work stops with the program, and a crash in either takes both down. Rust only, unless bindings are written. Caps and state are per program. |
| Both | Each program picks what suits it. One engine under both. | Two ways of running to test and explain. The library's API becomes a second promise beside the protocol. |

What v0.0.1 has today, read at aakshintala/fiber `7cd5cbff1fd9`:

- Most modules are already library crates, the model loop, tools, providers and log among them.
- The code that assembles a session from them is in the `main` crate, which nothing may depend on (`docs/architecture.md`, "The call rules").
- A session assumes it owns its process: it changes the working directory, handles signals and exits.
- ADR 0009 gives each session its own process, so that a crash or a stuck call ends one session only.

Who else would need it, from the earlier look, which left out programs that run their own loop:

| Program | Does it need a library? |
|---|---|
| A phone app that runs a model on the phone itself | On an iPhone, yes: iOS doesn't let an app start a second program, and suspends the app soon after it leaves the screen. Android is looser but still restricts background work. |
| A short script or a CI job | No. A small client starts the service and waits. |
| A desktop app that ships as one download | No. It can carry the `fiber` program inside it. |
| An app's own tests | No. They can start a service with fake models. |
