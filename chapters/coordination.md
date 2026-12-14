# Coordination's primitives

Fiber ticket: aakshintala/fiber#5740. Written by design.

## Question

**What are coordination's primitives?** Pieces of work and their states and checks, threads, asks, schedules and date wakes, decisions and their record, and post-only-if-unchanged. Decide which are general and which are factory-only.

## Premises

1. Agents are co-workers, not errand runners. A standing agent works for the business or household under a mandate (`people.md`, decision 7), mostly in the background, and most runs start without a person typing. It is a member of the threads it works in, as a person is.
2. The thread is where work happens. A piece of work is optional structure on a thread: the household rarely files one; Yard and a team do.
3. The starting set of primitives is what Yard proves, plus two the four apps need (premise 8):
   - pieces of work, whose kinds declare steps (an app's pipeline);
   - threads;
   - asks;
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

The same triggers wake a run waiting on an outside event (`run.md`, decision 3), and the run's log names the trigger that woke it, as its start record names the one that started it. A wait on a lease, a tool or a declared poll ends on the runtime's own events, which the log names in the same way.

**A wait on several threads.** A run that waits on threads names them, and the wait is one trigger with one setting:
- `all`: the run wakes once, when every named thread holds a post by another member that the run has not read;
- `first`: the run wakes at the first such post. The other threads stay threads it is a member of, so a later post in one is an ordinary post trigger.

A wait on one thread is either setting. The wait may carry a date, which is the schedule trigger: at the date the run wakes with whatever has arrived, and is told which threads have not replied. A wait with no date is allowed, because waiting on a person has no deadline. Time spent waiting never counts against the progress policy (`run.md`, decision 4). What keeps a dateless wait from being forgotten is that it is seen: it shows as open in the inbox of each person it waits on (`people.md`, decision 4) until they reply or the run stops waiting.

A thread whose other member is a run can fall silent for good: that run may fail or be stopped before it posts. When a run that is a member of a thread ends without having posted there, the runtime posts its end in the thread, with the state and the reason. That is a post by another member, so the waiting run wakes by the rule above, and no new kind of trigger is needed.

Agents waking each other with posts and mentions is part of the job, not a fault. Fiber stops only runaway activity, with limits that already exist: the budget lease (app.md decision 8) holds a run when its spend runs out, and the profile's progress policy holds a run that is going nowhere (`run.md`, decision 4). A rate ceiling per thread is a setting with a generous default, for an app to tighten.

Rejected:
- Any event matching a filter starts a run. This is the most powerful option, but a run can start for a reason no one can read, and apps would each invent trigger kinds.
- Only pieces of work start runs. This is the most auditable option and is what Yard does. But a household's "the bill is due Friday" would have to become a ticket to wake anyone.
- A tight per-thread limit on runs started by other agents' posts. It treats conversation between agents as a fault.

### 2. Work is owned, as in an organisation

A deployment is run like an organisation. Its members are people and agent roles. Each role has a charter and reports to someone, a person or another role: in Yard, three roles report to the owner; in a team, many roles (performance, service health, roll-out, one per technical area); in a household, perhaps one assistant per person, each reporting to its person and working with everyone. Reporting to someone is the mandate's named owner (`people.md`, decision 7), who answers the role's asks. Roles set up and run pipelines, whose steps are staffed by other agents.

Every piece of work has one owner at a time: a member (a person or a role) or a team. A team is a named group of members that owns work together, such as the builders or the reviewers at one step of a pipeline. How a team shares out work among its members is the team's own business. A change of owner is a recorded handoff. A step of a pipeline names its default owner. Work with no owner shows as unowned. If it stays unowned past a set time, a date trigger (decision 1) goes to whoever the pipeline's owner names.

An agent that is stuck stays the owner of its work. Its ask goes to the person or role it reports to.

Rejected:
- Strictly one member at a time, with helpers only as thread members. A step staffed by several builders or reviewers is a team, and forcing one lead on it adds a role nobody needs.
- No ownership, where responsibility follows thread membership as in Slack. Then "who has this?" has no answer.

### 3. Roles change their pipelines while the deployment runs

An app ships its starting pipelines. A pipeline is then deployment data. A role whose mandate covers a pipeline changes it while the deployment runs: it adds or removes steps, changes who staffs a step, and changes a step's settings. Each change is recorded.

A change that adds a step or staff, or tightens a check, goes through on the role's mandate. A change that removes or weakens a check, review or approval loosens a rule (`app.md` decision 5), so it needs that rule's approvers. A rule's approvers may include a role. A person who wants a role to loosen rules within its own area names it among the approvers, and so hands that power to the role. A change that moves who answers an ask still needs the account the ask is addressed to (`people.md`, decision 2).

For most people who use an app, pipelines are invisible. An agent sets them up and runs them on the person's behalf, and the person sees only what is being handled for them (decision 4).

Rejected:
- Pipelines are declared only in the app, so a role proposes a change as a new app version. This is the most auditable option. But a role could then only ask for changes to a pipeline it runs, and adding a check in a household would need a software release. Yard's pipeline is still in its code today, but only because the move to data has been deferred. The decision to make it data is already taken.
- The steps are declared in the app and only the staffing is data. This is safe, but adding a canary step or an extra check still needs a release.

### 4. What done means: an agreement in outcomes, kept current by corrections

A piece of work carries its done criteria and its ask-first conditions. In Yard, design writes them as a ticket's "Done when". In a personal assistant, the agent and the person agree on them in conversation.

Before an agent takes on a job, it writes an agreement in a few plain lines:
- what it handles;
- what handled looks like, as outcomes the person can see ("paid by the due date, receipt filed");
- when it asks first ("anything over $200, or a new payee");
- what it reports afterwards.

The person approves it once. The pipeline behind it stays out of sight. Each outcome report says done in the agreement's own words.

When the person corrects an outcome, the agent proposes a one-line change to the agreement, and nothing changes silently. An ask-first condition is dropped only when the person agrees ("you have approved the electric bill eight times; pay it without asking?"). That is a loosening and the person's recorded act.

A vague request gets at most a couple of questions. If the agent cannot write at least one outcome the person can see, it does not take the job. Until the agreement is approved, the agent may prepare, such as gathering bills or drafting a payment, but acts on no grant it does not already hold.

Rejected:
- Learning from corrections alone, with nothing agreed up front. This is how a new employee learns, but the early mistakes land on real bills, and the agent's idea of done is never written where the person can read or change it.
- Jobs that apps ship with done already defined. This fails on the first job the app's developer did not foresee, and a general model writing the agreement should do better than a fixed list of jobs.

### 5. A thread's members are its audience

Everyone in a thread sees everything posted in it. A thread's members, people, agents and contacts, are its audience (`people.md`, decisions 5 and 8), and a post has no audience of its own. A remark that some members must not see goes in a separate thread with a narrower audience.

A member may be a run. A run started to answer one request (`run.md`, decision 12) is a member of its request thread in its own right, so its post there is a post by another member even when both runs act for the same agent. A thread a run opens has an audience no wider than that run's own (`run.md`, decision 12).

When work involves an outsider, the agent opens two threads together, joined by the piece of work: one the outsider is in, and an internal one without them. The realtor's notes on a lead go in the internal thread, and the read rule keeps them from the lead. No per-post setting exists to get wrong.

A reply that draws on the internal thread is drafted by a run in the internal thread, which may read it. A run in the outsider's thread never reads the internal one, because the internal thread's audience does not include the outsider's (`run.md`, decision 8). The person whose content it is releases the drafted text into the outsider's thread (`people.md`, decisions 5 and 13). An app may show both threads side by side, so the realtor still has one screen per lead.

Rejected: a per-post audience inside one thread, as Front's and Zendesk's internal notes do. Everything stays in one place, but every post carries a visibility, and one wrong choice sends an internal note to the outsider.

### 6. A decision is a record

Fiber keeps decisions as records. A record holds:
- what was decided;
- why;
- the option rejected;
- who decided;
- who ratified it;
- what it supersedes.

A run cites the decisions it relied on. Which decisions are relevant to a piece of work is the model's judgement. Whether a decision needs ratifying is a rule with approvers (run.md D5), and the approvers may include a role. In a household the record is one line, written by the assistant and approved by a person, as the agreement in decision 4 is. Yard's rulings and an engineering team's architecture decision records are this record.

Rejected: decisions as ordinary posts, found by search. This adds no primitive, but leaves no checkable answer to "is this still in force?" or "who agreed?", and superseding a decision becomes guesswork.

### 7. The rest of the starting set

- **Post-only-if-unchanged.** A post or an act is refused if the thread or piece of work it depends on changed since the agent last read it. This is a correctness rule and is general.
- **An ask is the platform's** (`reach.md` decision 2). Coordination adds no other kind of request to a person.
- **Schedules and date wakes** are decision 1's schedule trigger.
- **Conflicting mandates** (premise 4). When two mandates disagree about one act, the act is held and both mandates' owners are asked. This follows from the fail-closed guarantee. A deployment may set an order between mandates ("the security freeze wins over merges"). That order is a rule with approvers, so it cannot be loosened silently.

Open: the option each of these rejects is not yet recorded.

### 8. Work between two owners: messages, or a share

Work between two deployments, such as a carpool between two households, a purchase from a shop's agent, or a team working with a vendor's team, takes one of three forms. Fiber does not pick between them. The agents or the app pick per arrangement (premise 9).
- **Messages only.** Each side keeps its own piece of work, and the sides keep in step through the crossing thread (decision 5). Fiber adds nothing for this.
- **Each side's own copy, kept in step by messages.** These are structured messages, which an app builds on the first form. Fiber adds nothing for this either.
- **A share across deployments.** This is the one primitive.
  - One side hosts a thread or a piece of work and holds its data under its own policy. It invites the other side's people or agents as guests.
  - A guest posts and edits within what the host grants. A guest's edit is a write to the host's object, but it is never an approval and never a loosening, as for contacts (`people.md`, decision 8).
  - The host side's rules decide who may create and revoke a share. The guest side's rules decide who may join one. On the guest side, anything that goes into the share is a release (`people.md`, decision 13).
  - Each guest side keeps its own copy, in its own log, of everything it saw and sent. Leaving or being removed costs it no record, and a dispute ("you said Tuesdays") can be settled from either side's log.

From `working/two-owners.md`, the other gaps are settled as follows:
- **The thread with two halves (gap 3):** decision 5.
- **An outside request is never an approval (gap 4):** contacts.
- **Sharing the fewest fields (gap 5):** a release, with standing grants per counterpart.
- **Consent (gap 6):** a framework guarantee (`people.md`, decision 13).
- **Payment requests (gap 7):** this side's connector pays after this side's approval, and signs outside the run.
- **Disputes (gap 10):** the log.
- **Rate and spend toward a counterpart (gap 11):** the per-stranger caps.
- **Introducing a counterpart (gap 2):** a person adds it as a contact.
- **Who sent a message, A2A as the wire, and a deployment's identity (gaps 1, 8 and 9):** these go to the protocol chapter (aakshintala/fiber#5745).

The other side often runs no Fiber. A neighbour has no assistant, and the shop has no agent. The shared object is then usually outside both, such as a Google Sheet, a shared calendar or a WhatsApp group. To this side it is a source (app.md decision 7): Fiber reaches it through a connector, reads it into the arrangement's audience, and writes back to it as acts under the rules. Anything written to it is a release, as for a share. The person on the other side is a contact. So the shared object may be hosted by this side (a share), by the other side, or by an outside service (a source). The same rules hold for all three.

Rejected: one form for all cross-owner work. Messages alone leave out the shared sheet people already use. A shared object alone makes one owner host every arrangement.

### 9. How coordination gets into Fiber: proven in Yard, then lifted or rebuilt

Yard proves the decisions where its coordination differs from this chapter before Fiber depends on them (premise 2). Pipelines as data (decision 3) is already designed for Yard (`pipeline.md`) and is built in its normal order, ahead of nothing. Yard already has all five triggers of decision 1: its commitments wake a role on a schedule, a ticket event or a post kind, an answer restarts a parked lane, and an issue filed on GitHub is an arrival on a channel. Yard's `yardd` already does most of the rest.

Ownership by a team (decision 2) has nothing in Yard to prove it today: every park has one taker and every lane one ticket. Whether the team app is Yard grown for a team at work, or a separate app on Fiber, is open. It is decided when the team app starts.

Whether Fiber then takes `yardd`'s code or rebuilds from this chapter is decided when coordination moves into Fiber, module by module. The test is Fiber's own requirements: efficiency, binary size and resource use. Code that meets them moves, adapted where the chapter differs. Code that does not is rebuilt. Either way, `yardd` is the reference for behaviour, and its tests are where Fiber's parity tests start.

Rejected:
- Lifting `yardd` as it stands now. It reuses working code, but it carries the factory's assumptions and has not been measured against Fiber's requirements.
- Building fresh and moving Yard across at parity. It is clean, but it rebuilds what works, and parity is a moving target while Yard keeps changing.
