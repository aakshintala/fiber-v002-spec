# The runtime, started again from one sentence

A working draft. The runtime is designed first; the platform and the apps are deferred. The chapters, `run.md` included, are a source of ideas here, not rules. Something enters this page only because the runtime needs it.

## What the runtime is

> A program hands Fiber some work, with the models, tools and limits it may use. Fiber does the work within those limits, logs everything, survives a restart and returns the result.

The program can be yard, the terminal or a short script. Fiber doesn't need to know which.

## Settled

- **Work is one of two kinds.** An agent, where a model leads and uses tools, or a single model call with no agent, such as transcribing a file.
- **The runtime doesn't depend on the platform.** No message board, inbox, household or app is needed to run work.
- **Fiber's `main` crate is split as Fiber2 is built, not before.** Session code gets its own crate, the only new one: the hub, the TUI and most commands already have theirs. `main` keeps reading the command line, starting the right piece, and the code that connects the TUI to settings and extensions. New session code starts there, and each old piece moves when it is reworked.

## Proposed, not settled

- Fiber is a service only, and work carries on when the program closes. A small client starts the service when it's needed. There is no public library until a program needs one. The reasons are below.
- Limits, the log and cost work the same for both kinds of work.
- The basic unit is a piece of work, not an agent session. An agent session is one kind of it.
- An agent gets help by handing Fiber more work, the way a program does. This would replace `run.md` decision 12, which goes through the platform's board.
- Each model declares what it takes in, what it gives out, and whether it answers at once or takes minutes.
- Images, audio and video are stored beside the log, which points to them.
- Live two-way voice is left until later.

## Open

- Where the runtime runs, and what isolates one piece of work from another.
- What the protocol between a program and Fiber promises.
- How much work one machine can hold at once.
- What a restart may repeat: a model call or a tool call that was half done.

## Service, library, or both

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

Who would embed it:

| Program | Does it need a library? |
|---|---|
| A phone app that runs a model on the phone itself | On an iPhone, yes: iOS doesn't let an app start a second program, and suspends the app soon after it leaves the screen. Android is looser but still restricts background work. |
| A short script or a CI job | No. A small client starts the service and waits. |
| A desktop app that ships as one download | No. It can carry the `fiber` program inside it. |
| An app's own tests | No. They can start a service with fake models. |

Proposed: a service only, with a small client that starts it when needed. No public library until an app with a model on the phone, or something like it, is really wanted. Code that assembles and runs work stays out of the command-line crate, so a library remains possible later.
