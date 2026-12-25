# The runtime, started again from one sentence

A working draft. The runtime is designed first; the platform and the apps are deferred. The chapters, `run.md` included, are a source of ideas here, not rules. Something enters this page only because the runtime needs it.

## What the runtime is

> A program hands Fiber some work, with the models, tools and limits it may use. Fiber does the work within those limits, logs everything, survives a restart and returns the result.

The program can be yard, the terminal or a short script. Fiber doesn't need to know which.

## Settled

- **Work is one of two kinds.** An agent, where a model leads and uses tools, or a single model call with no agent, such as transcribing a file.
- **The runtime doesn't depend on the platform.** No message board, inbox, household or app is needed to run work.

## Proposed, not settled

- Limits, the log and cost work the same for both kinds of work.
- The basic unit is a piece of work, not an agent session. An agent session is one kind of it.
- An agent gets help by handing Fiber more work, the way a program does. This would replace `run.md` decision 12, which goes through the platform's board.
- Each model declares what it takes in, what it gives out, and whether it answers at once or takes minutes.
- Images, audio and video are stored beside the log, which points to them.
- Live two-way voice is left until later.

## Open

- Does work carry on when the program that started it goes away?
- Where the runtime runs, and what isolates one piece of work from another.
- What the protocol between a program and Fiber promises.
- How much work one machine can hold at once.
- What a restart may repeat: a model call or a tool call that was half done.
