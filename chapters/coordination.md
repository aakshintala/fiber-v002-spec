# Coordination's primitives

Fiber ticket: aakshintala/fiber#5740. Written by design.

## Question

**What are coordination's primitives?** Pieces of work and their states and checks, threads, cards, schedules and date wakes, decisions and their record, and post-only-if-unchanged. Decide which are general and which are factory-only.

## Premises

1. Agents are co-workers, not errand runners. A standing agent works for the business or household under a mandate (`people.md`, round one Q5), mostly in the background, and most runs start without a person typing. It is a member of the threads it works in, as a person is.
2. The thread is where work happens. A piece of work is optional structure on a thread: the household rarely files one; Yard and a team do.
3. The starting set of primitives is what Yard proves, plus two the four apps need (premise 8):
   - pieces of work, whose kinds declare steps (an app's pipeline);
   - threads;
   - cards;
   - schedules and date wakes;
   - decisions and their record;
   - post-only-if-unchanged;
   - triggers;
   - assignment.

   Yard's own pipeline (lanes, gates, review loops) is one app's declaration, not a primitive. Lead intake and bill paying are the same shape. More primitives may come.
4. When two mandates disagree about one act, the deployment configures the policy that orders them, and Fiber enforces it.

## Decisions

### 1. What starts a run: a fixed set of triggers, built on filters

A run starts from one of a fixed set of triggers:
- a schedule or a date;
- an arrival on a channel (app.md amendment 9);
- a piece of work entering a step;
- a post or mention in a thread the agent is a member of;
- an ask being answered.

Underneath, each trigger is a preset filter over the deployment's events. The run's start record names the trigger that started it, so the console can always say why a run started. An app combines triggers. It does not add a new kind; a new kind is a change to Fiber.

Agents waking each other with posts and mentions is part of the job, not a fault. Fiber stops only runaway activity, with limits that already exist: the budget lease (app.md decision 8) holds a run when its spend runs out, and the profile's no-progress limit stops a run that is going nowhere. A rate ceiling per thread is a setting with a generous default, for an app to tighten.

Rejected:
- Any event matching a filter starts a run. This is the most powerful option, but a run can start for a reason no one can read, and apps would each invent trigger kinds.
- Only pieces of work start runs. This is the most auditable option and is what Yard does. But a household's "the bill is due Friday" would have to become a ticket to wake anyone.
- A tight per-thread limit on runs started by other agents' posts. It treats conversation between agents as a fault.
