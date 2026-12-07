# What a run is, and what the runtime owes its caller

Fiber ticket: aakshintala/fiber#5737. Written by design and surveyor.

## Question


**What is a run, and what does the runtime owe the caller that starts one?**

ADR 0012's gap list is the starting point:
- rules at start, including the reviewer
- the tools and prompt the caller picks
- long-running sessions that take steering
- a no-progress limit
- grants scoped by arguments
- an approval answer with edited arguments
- the log recording who answered
- memory scoped by audience

Decide which of these are the core, what's missing, and what leaves the core for the coding package (premise 3).

## Decisions

None yet.
