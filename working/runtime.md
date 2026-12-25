# The runtime, started again from one sentence

A working draft. The runtime is designed first; the platform and the apps are deferred. The chapters, `run.md` included, are a source of ideas here, not rules. Something enters this page only because the runtime needs it.

## What the runtime is

> A program hands Fiber some work, with the models, tools and limits it may use. Fiber does the work within those limits, logs everything, survives a restart and returns the result.

The program can be yard, the terminal or a short script. Fiber doesn't need to know which.

## Settled

- **Work is one of two kinds.** An agent, where a model leads and uses tools, or a single model call with no agent, such as transcribing a file.
- **The runtime doesn't depend on the platform.** No message board, inbox, household or app is needed to run work.
- **Fiber's `main` crate is split as Fiber2 is built, not before.** Session code gets its own crate, the only new one: the hub, the TUI and most commands already have theirs. `main` keeps reading the command line, starting the right piece, and the code that connects the TUI to settings and extensions. New session code starts there, and each old piece moves when it is reworked.

- **The hub is the expected way in.** Programs use Fiber through the hub, and work started that way carries on after the program closes.
- **The session crate has an internal API and can be used without the hub.** That API carries no compatibility promise. It can be standardized later if something needs it.
- **The hub's API changes for Fiber2.** v0.0.1's is built around coding-agent sessions.
- **The coding commands stay in the hub, as their own group.** Changing things on a computer is useful well beyond code, so this page calls the group "computer". Nothing in the other groups depends on it.

## Proposed, not settled

- The hub's API has a small core for any kind of work, with agent and computer commands in groups beside it ("The hub's API" below).
- A small client starts the hub when it's needed.
- Limits, the log and cost work the same for both kinds of work.
- The basic unit is a piece of work, not an agent session. An agent session is one kind of it.
- An agent gets help by handing Fiber more work, the way a program does. This would replace `run.md` decision 12, which goes through the platform's board.
- Each model declares what it takes in, what it gives out, and whether it answers at once or takes minutes.
- Images, audio and video are stored beside the log, which points to them.
- Live models, voice or video, are left until later. The core lets a program send input to running work, so that they can be added.
- For an agent, the computer group can come down to a folder and a shell, or a folder and code the model writes to call its tools. A further tool, such as a separate edit tool, is added only if it measurably helps. The TUI's own commands, such as file search, are separate from the agent's tools.
- A program can supply tools of its own. When an agent calls one and the program isn't connected, the work waits until it is, up to a time limit the program sets.
- A call can take an earlier call's result as input by naming it, without the program fetching the file and sending it back.
- A single call doesn't get a process of its own.

## Open

- Where the runtime runs, and what isolates one piece of work from another.
- What the protocol between a program and Fiber promises.
- How much work one machine can hold at once.
- What a restart may repeat: a model call or a tool call that was half done.

## The hub's API

What v0.0.1 has, read at aakshintala/fiber `a5318aea7113` (`docs/invocation.md`, "What the hub speaks"; `crates/contract/src/commands/hub.rs`):

- `start` requires a workspace folder, and what it starts is always an agent session.
- Commands for coding sit beside the general ones: worktrees, searching a workspace, reading and writing its files.
- Nothing starts a single model call.

Proposed shape:

| Group | Commands | Applies to |
|---|---|---|
| Core | Start work, list it, watch it, send it input, answer its questions, stop it, fetch its result and files | Every kind of work |
| Agent | Steer, compact, rewind, switch model | Agents only |
| Computer | A folder, a shell, worktrees, file search, reading and editing files | Work that changes things on a computer, code included |

A folder becomes an optional part of starting work. Transcribing a recording needs none.

The computer group acts on the hub's machine, which may not be the one the program runs on. A terminal connected to a remote hub needs it there.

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

Live models fit none of these rows. Input and output flow at the same time for as long as the call is open: a voice conversation, or a world model that draws a game's next frame from the player's last move.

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
3. **Live is wider than voice.** A game drawn frame by frame by a world model needs the same open, two-way call.
4. **Many small, quick calls.** Game characters may need several replies a second. v0.0.1 gives each session its own process, which is too heavy for one short call.
5. **More kinds of file.** 3D shapes go in and out as well as text, images, audio and video. Fiber should carry a file's type without having to understand it.

## Service, library, or both

Settled as above: the hub is the way in, and the session crate's API stays internal. The comparison that led there follows.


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
