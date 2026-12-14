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

What an app hands a run, the run profile filled by the platform, is decided in `app.md`, decision 8, with pressure-test amendments 6 and 8. The decisions below are the runtime's side: what the runtime does with that record, and what it owes the caller that started the run.

### 1. A run is its start record and its log, not a process

A run is one agent session: the model loop, its tools, the permission check and the reviewer, writing one log. It is defined by two things, its start record and its log. A process is only where it happens to be executing. A run that has nothing to do (waiting on an ask, a lease or a schedule) may exit, and it resumes from its log, on the same machine or another that holds the log and the record.

The caller asks for a run and gets a run id at once, before any process starts, as Fiber's hub does today (`docs/invocation.md`, "The hub"). Everything the caller does afterwards goes through that id: steer, read the log, stop, and get the result.

Rejected: a run as a live process, with memory snapshots as its state. It resumes faster, but a snapshot ties a run to one machine and one runtime version, and a run that lives for days must survive both changing.

### 2. The runtime checks the start record before it starts

The start record (`app.md`, decision 8) is the first entry in the log, written whole and never edited. Before the first model call, the runtime checks it, and refuses to start a run whose record it can't honour, with a reason the caller can read:
- a record version it doesn't support (protocol, aakshintala/fiber#5745);
- a tool, package, model or provider it doesn't have;
- a resolved model whose provider the record's data policy doesn't allow (`app.md`, amendment 7);
- a credential handle it can't reach;
- a principal or audience missing. Every run has both, including a solo coding session: there the principal and the audience are the one person.

The runtime never fills a gap with a default of its own. A record whose rules don't say whether the reviewer is on is refused, not run with the reviewer on or off (decision 11).

Rejected: the runtime starts what it can and reports what it skipped. Friendlier for a hand-written record, but a run with fewer rules than its caller meant is the failure this check exists to prevent.

### 3. Lifecycle: five states and a reason

A run is in one of five states, and the caller can read the state and the reason at any time:
- starting: the record is being checked, and the workspace set up;
- running: the model loop is working;
- waiting: blocked on an ask, a lease, a tool, a schedule or a reply in one or more threads, and named in the state. A run its progress policy holds waits on an ask named "stuck" (decision 4). A waiting run may exit and resume (decision 1);
- ended: done, stopped by the caller, failed, or replaced (`app.md`, amendment 8). The reason is one of those words plus a sentence;
- lost: the runtime can't find its process and hasn't recorded an end. A supervisor marks it lost and either resumes it from the log or ends it as failed. Lost is never silent.

Ending is always recorded in the log by the runtime itself, with the result and the usage, as `docs/events.md` records cost at exit today.

Rejected: success and failure as exit codes only. A caller supervising a run for days needs to know a run is waiting on a person, not stuck.

### 4. Progress: a replaceable policy that holds and asks

The budget lease is the only hard stop. Spend and held resources are physical, so the lease bounds them however good the model is. When it runs out, the run holds on the lease (`app.md`, decision 8, amendment 6), and only someone with the authority can renew it.

Whether a run is stuck is a guess about how models fail, so it's a policy the profile names, not runtime semantics (premise 9). A progress policy can only hold the run: it never ends it. When it fires, the run waits on an ask named "stuck" to whoever the role reports to (`coordination.md`, decision 2), with the last turns as the reason. The answer resumes the run, steers it, or stops it, and a stop is that person's recorded act. A policy may make the run more careful on its own judgement; it never loosens anything.

The shipped default policy:
- A run makes progress when a model turn finishes with a tool call that runs, or with a final message.
- The same tool call with the same arguments returning the same result, as many times in a row as the policy sets (3 by default), is not progress.
- The policy holds the run after as many turns without progress as the profile sets.

A model-judged detector can replace this default without a change to Fiber.

The runtime keeps the mechanism around any policy:
- Time in the waiting state never counts against it. A run waiting three days on a parent's answer is not stuck.
- A tool may declare a call as a poll (wait for CI, check an inbox), with its interval. Repeated calls to a declared poll put the run in the waiting state, named after what it polls, so the console can say what the run waits on. This stays in the runtime because a person must be able to read it (premise 9.4). Undeclared repetition is the policy's to judge.

Rejected: ending the run when the limit passes, as this chapter first said. A better model loops less, so the rule fires mostly on legitimate work: an agent-built tool that didn't declare a poll, a retry after a wait, a check run again on purpose. Ending the run there makes the guess harsher than the boundary, because an exhausted budget only holds the run.

Rejected: a wall-clock limit on the whole run. It ends a role that legitimately lives for weeks, and it never catches a run spinning fast.

### 5. The permission check: one order, every decision logged

Every tool call passes the same steps, in order, and the first that decides wins:
1. Rules (`app.md`, amendment 6). The runtime judges local rules. A verdict rule is judged by a platform call, and a call it cannot judge because the platform is down holds as a logged ask. A rule decides in one of three ways: it forbids the call, which blocks it; it requires named approvers ("over 1,000 needs both adults"), which sends the call to step 2, where only a grant those approvers gave satisfies it, and otherwise to step 4 with those approvers; or it doesn't apply. Law-marked rules (amendment 5) always apply.
2. Grants. A grant may be scoped by arguments: a tool plus conditions on its arguments ("send, to this thread only", "pay, this payee, up to this amount"). A call inside a grant whose lease is live is allowed. A call inside an expired or spent lease becomes an ask. A grant never satisfies a rule that requires approvers unless those approvers gave it, recorded in the grant: a standing yes from both adults for one payee covers that payee's payments over 1,000, and one adult's grant doesn't satisfy it alone. It counts toward the rule as that adult's answer, and the ask at step 4 goes only to the approvers who have not granted.
3. The reviewer, if a rule turns it on for this run (decision 11), with the policy and model kind the record names.
4. An ask to the rule's approvers, through the platform. Where no rule names approvers, the ask goes to whoever answers the run's asks (`app.md`, decision 8 and amendment 5).

The log records each decision with what decided it: the rule, the grant and its lease, the reviewer and its reason, or the answer and its provenance (decision 6). Fiber logs this today as `permission_resolved` with `decided_by`. The shape stays, and grows the new deciders.

The runtime has no "check off" switch (`people.md`, decision 6). Turning the check off is loosening rules, and the platform resolves the result. The record carries the rules still on for this run, and law-marked rules are always among them. When the run's principal or audience falls in a check-off scope, that scope is a standing grant like any other: it arrives as a lease, decides at step 2, and ends when its lease expires or is revoked. Rule changes during the run arrive as logged events and apply from the next call (`app.md`, decision 8). Every decision in the log names the rule or grant that made it, so a call allowed under a check-off scope says so.

Rejected: the reviewer before grants. A grant is the person's own yes given in advance, and asking a model to second-guess it adds cost and false blocks for nothing.

### 6. Asks, and the answer's provenance

When the check reaches an ask, the runtime writes an ask event and the run waits. The platform routes the ask: to whom, in whose inbox, and how many answers it needs (`app.md`, amendment 6). The runtime gets back one answer per approver, each with:
- the account that answered (`people.md`, decision 2);
- the channel: typed, tapped or spoken, and on which device;
- when;
- the verdict: yes, no, or yes with edited arguments.

Rules about how an answer came ("a spoken yes counts only below an amount") are local rules, judged by the runtime on this provenance. A person's edit replaces the call's arguments. The edited call goes through step 1 again, and the answering approver must be able to approve it: an edit is allowed only within what that person could have approved for the edited call, under the rules and their own powers (`people.md`, decision 3), not the run's grants. So a person can't edit a call past a law-marked rule, or raise an amount above their own limit. It doesn't go through the reviewer: the person has seen it. The log keeps both versions and the account that edited them.

An ask may carry an expiry the profile sets. An expired ask is never a yes: the act doesn't happen, and the log records the ask as expired, not as a refusal. The runtime sees only platform asks. An app's own asks are opaque to it (`people.md`, decision 13), and the app decides what their expiry means.

Rejected: answers as plain yes or no, with who answered left to the platform. The run's log is the audit record, and "who approved this payment" must be answerable from it alone.

### 7. The log: complete, append-only, content by reference

The log records every event of the run in order: the start record, model turns, tool calls and results, decisions, asks and answers, leases and shares as they arrive, steering, compaction and the end. Nothing in the run happens without an event.

Personal content is held by reference (`app.md`, amendment 7). Message text, tool results and attachments go to a content store, stamped with the run's audience. The log holds a reference and a hash. Erasing a person's data replaces the content with a tombstone, and the log's facts (who did what, when, under which decision) stay. A local Fiber keeps the content store beside the log, so a single-user session behaves as it does today.

Compaction never edits the log. It writes a compaction event, and the model's context is rebuilt from it. The log is still whole.

Rejected: content inline in the log, as Fiber writes it today. It's simpler, but then erasure means rewriting an audit record, and a log can't be kept longer than the content it holds.

### 8. Memory: stamped at write, filtered at read

Every memory item carries the audience of the run that wrote it, stamped at write and never edited (`people.md`, decision 5).

The record carries the run's read set, resolved by the platform at start: the audiences whose items this run may read. That means every audience the principal may read that includes the run's audience, plus those readable by it under a rule the app records. The platform provides that rule as a primitive and sets none itself; a parent reading a child's audience is a developer example. The runtime needs no audience graph of its own. Because the record is fixed, a change in who may read what ends the run (`app.md`, amendment 8).

The runtime filters at the read, in the memory and tool layer, before anything reaches the model. A release from a narrower audience arrives as a share event (item, target audience, who said yes, when). From then on the item is readable through that share, and revoking the share removes it. Content already shown to the model before a revoke stays in that run's history. That's a known limit: the share's next read fails, and the log shows when it was revoked.

Rejected: one memory store per audience, as ADR 0012's gap list first proposed. It's simple, but a principal's own run couldn't read their private notes and the shared notes together, and the read-by-rule edge has no home.

### 9. Credentials never enter the run

The record names credential handles, not secrets. For each action, the profile chooses between the principal's delegated credential and the deployment's bot identity (`app.md`, decision 7, item 4). When a call passes the check, the runtime asks the platform's broker for a short-lived credential for that call alone, and injects it into the tool's execution outside the model's context. It never appears in the log or the content store. A tool the model writes or runs can't read the credential of another call.

The workspace is set up before the run starts, by a step with wider rights than the run has: cloning, fetching packages and mounting stores. That step is logged, and its rights end before the first model call.

Rejected: credentials in the run's environment, as a local Fiber has them today. It's simple and works offline, but any tool call can read them, and a steered model can send them anywhere the network allows.

### 10. Isolation is the runtime's, its shape is machines'

Each run's tool execution is isolated from every other run's, and from the platform. Today that is Landlock and seccomp on Linux and the Seatbelt sandbox on macOS. A microVM per run follows (`premises.md`, the microVM decision). Which isolation a run gets, and on what machine, is a field of the record that the runtime enforces and refuses to start without. The choices and their costs are the machines chapter's (aakshintala/fiber#5744).

Open: the option this decision rejects is not yet recorded.

### 11. The reviewer's lasting job, and what leaves the core for the coding package

The reviewer does two jobs, and only one lasts (premise 9; `research/bitter-lesson-audit.md`, finding 2):
- It catches the acting model's mistakes. That fades as models improve, and a reviewer from the same family makes correlated mistakes anyway.
- It gives a second look from a context that the untrusted text the run read didn't steer. Prompt injection is a property of reading attacker-controlled text, not of being unintelligent, so this job lasts.

The core promises the lasting job and nothing about how it's done. The reviewer sees the proposed call, the run's rules, the work's agreement (`coordination.md`, decision 4) and where the call's inputs came from: which tool results, arrivals and messages, by reference. It returns allow or ask, with a reason, and the log records it (decision 5). Stages, cached chains and the verdict format are the default implementation. They are tuned to today's latency and cost, and the core doesn't promise them.

Open: v0.0.1's coding reviewer also reads the transcript, untrusted text included. Moving it to provenance only changes v0.0.1's behaviour (premise 7), so it waits until a measurement shows the narrower input still catches what the current one does.

Whether the reviewer is on is a setting a rule reads (`app.md`, amendment 2), not a profile field the app's author sets. Turning it on changes who answers for calls no rule or grant covers. With it off, a person answers each one at step 4. With it on, a model may allow them. So the setting is shown when the app is installed, and only the people who answer those asks can change it. Off is a supported state, not a degraded one. A deployment can turn the reviewer off, because ratification by people is enough or because models are good enough, without a change to Fiber. The coding package's default stays on, so v0.0.1's behaviour doesn't change.

The runtime keeps:
- the model loop and providers;
- the tool interface and extension hooks;
- the permission check and the reviewer check as promised above;
- asks, the log, the content store, memory, compaction, sleep and resume, credential injection and isolation.

The coding package takes:
- the built-in coding tools (edit, shell, search and the rest);
- the coding system prompt;
- the reviewer's coding policy. Its list of harms and its examples are about workspaces, branches and pushes, and they are a replaceable default.

A package supplies a reviewer policy the same way it supplies a system prompt, and the record names which one a run uses. The platform's general policy judges a call against the run's own rules and the work's agreement, not against a fixed list of harms. An app with no package of its own can still have the reviewer on, with that general policy.

This is staged. First a record selects among what exists, and the coding package is the default. Later the coding parts move behind a package key. v0.0.1's behaviour doesn't change (premise 7).

Rejected: the reviewer as part of the coding package. Every app with actions that matter wants an independent look before an action. Only the policy differs.

Rejected: reviewer on or off as a profile field. It decides who answers for everything unruled, which is a boundary, and an app's author shouldn't hold it alone.

### 12. A run starts other runs through the board, not as subagents

The runtime has one way to start a run, and a run that wants help uses it like any other caller. There are no subagents: no parent-child relationship between runs, and no second mechanism for "a run started by a run". v0.0.1's delegates (`docs/delegates.md`) stay as they are (premise 7).

- **Asking.** A run that wants help opens a thread on the board and posts the request there. The post starts the helper run through the post trigger (`coordination.md`, decision 1), so starting a run adds no new trigger. The helper has its own start record, checked as decision 2 says. Like every run's, its start record names the trigger that started it: here, the request post.
- **The answer.** The started run posts its result in that thread. The asking run waits in the waiting state, named after the threads it waits on (decision 3), and the platform delivers the reply. A wait can name several threads and wake once when all have replied, or at the first reply (`coordination.md`, decision 1). A helper that fails or is stopped before it posts still wakes its asker: the runtime posts its end in the thread.
- **Ending.** The record says how long a run lives. A run started to answer one request ends once it has posted its result. When a role's run ends is open; decision 3 says only how an end is recorded. The runtime ends runs, and any principal with authority over the work can stop one. No run ends because another one did.
- **Limits.** Runaway starting is held by the work's budget lease (`app.md`, decision 8 and amendment 6) and the progress policy (decision 4), not by a depth limit on a tree.
- **Permissions.** A started run's record is checked like any other (decision 2). A run may start only a run whose rules are no wider than its own, so starting a run can't widen what a run may do. It is an act the starting run delegates, under `app.md` amendment 12.
- **Fork** is a start record that also names the starting run's log up to now, so the new run continues from a copy of that conversation. It uses the same start, thread and wait.
- **Members.** A request thread's members are the two runs, and the piece of work joins it to the rest (`coordination.md`, decision 5).

The tool a model calls to get help is an API on top of this, chosen for ergonomics. If one call that starts five helpers and returns their five answers is easier for a model than start, post and wait, that call is kept and built from these primitives. The tool's shape is chosen by measuring models using it, not by the mechanism underneath.

Open: what a started run's cost, log and history trace through: the piece of work it serves, the run that asked, or both. Tracing by the asking run would be a record of who asked, not a parent's control over the run's life. Recording that needs more thought before it's decided.

Rejected: subagents as their own mechanism, with a parent tree, as v0.0.1's delegates are. A tree gives a depth limit and stop-with-parent for free. It also needs a second way to start a run, a second way to return a result and a second way to wake, beside the board's. The budget lease already limits runaway starting, and ending is the runtime's in both designs.

### What ADR 0012's gap list became

| Gap | Where it is answered |
|---|---|
| Rules set at start, including the reviewer | `app.md` D8; here, decisions 2, 5 and 11 |
| Picked tools and standing prompt | `app.md` D8; here, decision 11 |
| A versioned protocol | Record version, decision 2; the promise is aakshintala/fiber#5745 |
| Long-running steered sessions | Decisions 1, 3 and 7 |
| A no-progress limit | Decision 4, as a replaceable policy that holds and asks |
| Grants scoped by arguments | Decision 5 |
| An answer with edited arguments | Decision 6 |
| An answer records who gave it | Decision 6 |
| Memory scoped by audience | Decision 8, replacing the gap list's one store per audience |

Owed elsewhere: the protocol's version promise (aakshintala/fiber#5745); isolation choices and where runs execute (aakshintala/fiber#5744); how many runs a machine holds, and how a supervisor finds lost ones (aakshintala/fiber#5746); how a model kind resolves and what non-chat output looks like in the log (aakshintala/fiber#5749); the credential broker's own design (platform, with people, aakshintala/fiber#5739).

## Input to discuss

Not decisions. C and D come from `research/harness-plugins-2026-12.md`; E came up on the board, 2026-12-13.

### C. The compaction method is named in the start record

Decision 11 keeps compaction in the runtime. The idea is to treat it like the reviewer policy: a package supplies a compaction method, and the start record names which one a run uses. The runtime keeps a default.

- For: how a run rebuilds its context from the log is the part most likely to change as models change. Named in the record, a method can be swapped per app and compared on the same work, and a run's log says which one shaped its context.
- Against: one more field every record carries, and a method that drops the wrong thing loses context silently. The reviewer has a check against that; compaction has none yet.
- Already in Fiber: a `before_compaction` hook lets an extension write the summary, and `compaction_completed` names the extension. The swap point exists; only the start-record field is new.
- A concrete guarantee, whatever the method: compaction never edits the log, and asks, grants, the work's agreement and the last message from a person always survive into the rebuilt context. A method that drops any of them fails the compaction, and the runtime falls back to its default.
- To settle: whether that guarantee is the right set.

### D. A crashed connector has a restart budget

`app.md`, decision 1 supervises each connector as its own process. The idea adds a restart budget: a connector that fails is restarted with backoff, up to a fixed count within a window. Past that, it is held as failed until its configuration or its package changes, and the person is told which.

- For: a retry against an unchanged configuration usually fails the same way, and a restart loop hides the failure from the person who can fix it.
- Against: a budget is a number to pick, and a connector that fails slowly can spend it over hours.
- To settle: the count and the window.

### E. Decision points behind one seam, logged so a small policy can fill them

A run keeps reaching small decisions: a step failed, so retry, fix or escalate; a question came up, so who gets it; a result came back, so go on or check again. Today each is either a fixed rule or a whole model turn. Decision 4 already makes one of them, whether a run is stuck, a policy the profile names. The idea generalises that.

- Each decision point is named and has a fixed list of actions. A rule, a small tuned model or an agent turn can fill it, and the profile says which.
- Every decision is logged with the state it saw, the action chosen and, once known, how it turned out. Decision 7's log holds the choice today; this adds the state and the outcome. Those records are what a small policy would be trained and scored on.
- A new filler starts in shadow: it chooses beside the current one, its choice is only logged, and it takes over once the person with the authority agrees from the record.
- For: the decisions that recur most are the cheapest to hand to a small model, and the record that trains it also lets a person audit why a run did what it did.
- Against: naming every decision point fixes their shape early, and logging the state for each one grows the log.
- To settle: which decision points to name first, and how much state each logs.
