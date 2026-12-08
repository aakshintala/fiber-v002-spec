# The v0.0.2 design against the bitter lesson

Audited 2026-12-08 against `main` at 838f37d: `premises.md`, `chapters/app.md`, `chapters/run.md`, `chapters/coordination.md`, `working/people-frontier.md`, `working/realtor.md`, `working/family-assistant.md` and `working/two-owners.md`, with the stub chapters, `working/app-frontier.md`, `working/media-pipeline.md` and `working/generative-show.md` skimmed.

The lesson, from Rich Sutton's essay (http://www.incompleteideas.net/IncIdeas/BitterLesson.html, 2019): "general methods that leverage computation are ultimately the most effective, and by a large margin." Building in what we know "always helps in the short term", then "plateaus and even inhibits further progress". We should "build in only the meta-methods that can find and capture this arbitrary complexity", because "we want AI agents that can discover like we can, not which contain what we have discovered."

The classes used below:
- Class 1: a boundary that does not erode as models get smarter. Who may act, for whom, with whose money, on whose data, with what consent, and what is recorded. Class 1 (legibility) marks structure that exists so a person can read, audit or control the system.
- Class 2: scaffolding for today's models. Useful now, dead weight or harmful later.
- Class 3: a fixed taxonomy or rule that a general model would do better. It caps the system at its designers' foresight.

## Summary

Most of v0.0.2 is boundary, and correctly so. About two thirds of the mechanisms audited are class 1: the permission check, grants and leases, answer provenance, the append-only log, audiences, credentials outside the run, isolation, mandates, contacts with no powers. The lesson does not touch them. A smarter model does not change who may pay the roofer, whose consent a voice clone needs, or what the log must prove afterwards. A model that is better at the task is not harder to steer with text it reads, so identity by credential (people premise 1) gets more important, not less.

One distinction does most of the work. A rule that says what a person permits ("payments above 1,000 need both adults") records authority, and no model learns it better, because it is a fact about the person's will. A rule that says how to recognise something ("25% above usual", "300 submissions an hour is spam", "urgent, routine or noise") records the designer's knowledge, and that is what the lesson is about. The design mixes the two in a few places.

The design has already applied the lesson several times, and should keep doing so: it rejected fixed inbox kinds (people round two Q1), made standings presets over grants (Q2), refused a platform child floor (Q6), made pipelines data that roles change (coordination D3), made done an agreement the agent writes rather than one the app ships (coordination D4, which cites a general model in its rejection), names a model kind instead of a model (app D8), and lets agents build connectors under a manifest a person approves (amendment 1).

The scaffolding is concentrated in four places:
- the runtime's stop rules: the no-progress limit and the repeated-call count (run D4);
- the reviewer, which mixes a lasting boundary with a competence check that will fade (run D5, D11);
- cost-tier model gates and hand-written triage labels in the paper apps and the model-kinds question;
- roles and kinds of work drawn as a fixed org chart and fixed state machines.

Only one rule should be deleted: the repeated-call rule, as runtime semantics. Most of the rest become replaceable defaults. The changes worth making now, while the chapters are still open, are in findings 1, 2, 3 and 5.

Fixed trigger kinds (coordination D1) are a legibility boundary, not a flaw: they exist so the console can say why a run started. The judgement inside a trigger can still be a model's.

The opposite error is in two places. Consent on a person's behalf, and removing a law mark, can both be delegated to an agent account under premise 2's one kind of account. Neither is yet a framework guarantee. And the family assistant's concierge sets the audience of new work by its own reading.

## Table

| Mechanism | Where | Class | Recommendation | Replacement |
|---|---|---|---|---|
| Every act, taken or delegated, passes a run's permission check; an app owns no server | app D1, amendment 12 | 1 | Keep | |
| Connectors sandboxed, reaching declared hosts only, a credential per checked call, one deployment each; a person approves the enforced manifest | app amendments 1, 11 | 1 | Keep. Agents finding and building connectors is a general method replacing a hand-kept catalogue | |
| Only a person's own request starts an agent-built connector | app amendment 1; people "Framework guarantees" | 1 | Keep | |
| Settings with a default and a scope | app D2, amendment 13 | 1 (they hold the people's own values) | Keep. Settings that tune model behaviour (the factory's model choices) are class 2, and a setting is already the right home for them | |
| A setting a rule reads takes that rule's limits | app amendment 2 | 1 | Keep | |
| Deployment as the boundary; narrow, named shares across deployments | app D3, amendment 3 | 1 | Keep | |
| Apps add, never replace; install never loosens; an upgrade is a diff that asks | app D4, amendment 4 | 1 | Keep | |
| Rules on actions, spend and how an answer came; one rule language | app D5 | 1 | Keep. These encode authority, not knowledge | |
| Content rules (fair housing, no legal advice) checked by a model on send; the strictest fail closed to a person | app D5, amendment 6; realtor section 2 | 1 for the rule and for failing closed; the checker is replaceable | Keep. The checker is a model kind named in the record, so it improves without a design change | |
| Law mark: on when the check is off; removal a separate recorded act | app amendment 5; people "Framework guarantees" | 1 | Change now: removal is a person's act, never an agent account's (finding 5) | Add to the framework guarantees |
| A rule's approver may be a role's verdict under a named mandate | app amendment 5; coordination D3 | 1 | Keep, with the limits in finding 5 | |
| Runtime enforces rules locally from the fixed record and holds while the platform is down | app D6 | 1 | Keep | |
| Data held by the platform under data policy; model providers are destinations under it; residency | app D7, amendment 7 | 1 | Keep | |
| A bot's rights never exceed what the run's audience may see | app D7 amendment 4 | 1 | Keep | |
| Model kind in the profile, not a model name; the record logs both kind and resolved model | app D8; run D2 | 1 (provenance) | Keep. Late binding is what lets the system ride better models | |
| Profile: tools | app D8 | 1 (capability) | Keep | |
| Profile: instructions | app D8; run D11 | 2 | Keep, as a replaceable default. Expect them to shrink | |
| Profile: reviewer on or off | app D8 | 2, with a class 1 residue | Change now (finding 2) | Treat it as a setting a rule reads (amendment 2): it decides who answers calls no rule or grant covers |
| Profile: no-progress limit | app D8 | 2 | Change now (finding 1) | |
| Start record fixed for the run's life; a change of principal, audience or profile ends the run | app D8, amendment 8 | 1 (provenance) | Keep | |
| A rule may strip tools by who is in the audience | app D8 | 1 | Keep | |
| Leases for budgets, totals and standing grants; an expired lease becomes a held ask | app amendment 6 | 1 | Keep | |
| History limits ("25% above usual") computed by the platform and leased | app amendment 6; family assistant 3.4 | 3 for the detector; 1 for "an unusual bill asks a person" | Keep, as a replaceable default | The person's threshold stays as a floor. Any model in the run may also raise an anomaly ask on its own judgement, because an ask only tightens |
| Verdict rules listed so the class stays small | app amendment 6 | 1 | Keep | |
| Inbound arrivals: handle or observe; one handler by default | app amendment 9 | 1 (legibility: one actor acts, everyone can see who) | Keep | |
| Several handlers match: a small fast model picks, the person moves it and sets a default | app amendment 9 | Already a general method under a person's override | Keep | |
| Host floors | app amendment 10 | 1 | Keep (deferred) | |
| Retention bounds, legal hold, erasure as tombstone | app amendment 7 | 1 (legal fact) | Keep | |
| A run is its record and its log; it exits when idle and resumes from the log | run D1 | 1 (audit); suits long-horizon models | Keep | |
| The runtime refuses a record it cannot honour, and never fills a gap | run D2 | 1 | Keep | |
| Five run states and a reason | run D3 | 1 (legibility) | Keep. Rename "out of progress" if finding 1 is taken | |
| No-progress limit: a turn that ends in a running tool call or a final message is progress | run D4 | 2 | Change now (finding 1) | A replaceable supervisor policy in the profile whose outcome is a held ask to whoever the role reports to, not an end. The budget lease stays the hard stop |
| The same call, arguments and result three times in a row is not progress | run D4 | 2 | Delete from the runtime's semantics | Ship it as the default detector inside the replaceable policy above |
| A tool may declare a call as a poll, putting the run in a named waiting state | run D4 | 1 (legibility: the console can say what it waits on) | Keep | |
| Check order: rules, grants, reviewer, ask | run D5 | 1 | Keep | |
| No check-off switch; turning the check off is loosening rules, or a scoped standing grant | run D5; people round one Q4 | 1 | Keep | |
| Reviewer mechanism in the core: stages, cached chains, verdicts | run D5, D11 | 2 | Change now (finding 2) | The core promises a check that sees the proposed call and returns allow or ask with a reason, logged. Stages and chains are the default implementation |
| The reviewer's coding policy: a list of harms and examples | run D11 | 3 | Keep, as a replaceable default (already moved to the coding package) | The reviewer judges against the run's rules and the work's agreement (coordination D4); the harms list is one package's prompt |
| Answer provenance: account, channel, time, verdict; an edit bounded by the editor's own powers | run D6 | 1 | Keep | |
| An expired ask is never a yes | run D6; people "Framework guarantees" | 1 | Keep | |
| Log complete and append-only; content by reference | run D7 | 1 | Keep | |
| Compaction as a logged event; the log stays whole | run D7 | 1 for the event; the compaction strategy is 2 | Keep. The strategy is a replaceable default | |
| Memory stamped with its audience at write, filtered at read | run D8; people round one Q3 | 1 | Keep | |
| Credentials never enter the run; workspace setup with wider rights, logged, ended before the first model call | run D9 | 1 | Keep | |
| Isolation of each run's tools | run D10 | 1 | Keep | |
| Identity from a credential, never from a message's claim or a model's reading of it | people premise 1 | 1 | Keep. A better model is not harder to steer, so this matters more over time | |
| One kind of account; three limits on delegation | people premise 2 | 1 for the limits; one kind of account follows the lesson | Keep, with the limits in finding 5 | |
| What a person sees and what a person may do are separate; standings are presets over grants | people premise 3, round one Q2 | 1; the presets are already replaceable defaults | Keep | |
| No identity service of Fiber's own | people premise 4 | 1 | Keep | |
| An inbox per deployment, merged by the client | people premise 6 | 1 | Keep | |
| Audiences as named sets that contain one another or are readable under a recorded rule | people round one Q3 | 1 | Keep | |
| Release of narrower memory: a private run finds it, the principal approves the exact text | people round one Q3 | 1 (consent to disclose), with the search left to a model | Keep. The right split: the model searches, the person releases | |
| Mandates owned by the owner, with a named owner, as leases | people round one Q5 | 1 | Keep | |
| Contacts: no powers; links as expiring bearer capabilities; a one-time code before an outsider stands behind something | people round one Q6 | 1 | Keep | |
| The inbox holds only platform asks; no fixed kinds for app items | people round two Q1 | 1; rejecting fixed kinds already applies the lesson | Keep | |
| Asks needing N answers; answers so far visible; an edit voids earlier answers | people round two Q2 | 1 | Keep | |
| Urgency on the phone's own scale; default "about to expire is time-sensitive, the rest active" | people round two Q3 | 1 (legibility, platform fact) for the scale; 2 for the default | Keep. The default is replaceable | |
| Leaving: dispositions per audience; anyone may end their own membership | people round two Q4 | 1 | Keep | |
| Purpose-scoped access for a helper or a moderator | people round two Q4, Q5 | 1 | Keep | |
| Children: primitives and developer examples, no platform floor | people round two Q6 | 1, placed in the app | Keep | |
| Consent on a person's behalf (marketing, retention, likeness, voice) given only by that person | two-owners 3.4 and gap 6; people "Later rounds" | 1, not yet held | Change now (finding 5) | Add to the framework guarantees |
| Five fixed trigger kinds; the record names the trigger | coordination D1 | 1 (legibility) | Keep | Let a trigger's filter carry a predicate a model judges ("a lead mentions financing"), with the judgement logged. The kinds stay fixed; what fires inside them can be learned |
| Agents waking each other is normal; runaways stopped by the budget lease | coordination D1 | 1 (money) | Keep. Make the budget the only hard stop (finding 1) | |
| A rate ceiling per thread, a setting with a generous default | coordination D1 | 2 | Keep, as a replaceable default (already) | |
| Every piece of work has one owner; handoffs recorded; unowned work wakes someone | coordination D2 | 1 (accountability) | Keep | |
| Roles as an org chart (front desk, listing writer, gatekeeper; one role per technical area) | coordination D2; app D8; realtor 3.3; family assistant 3.3 | 2 for the division of labour; 1 for mandate, principal and audience | Keep, as a replaceable default (finding 4) | Define a role by its mandate, audience, tools and budget. How many agents share the work is the deployment's, changeable under coordination D3 |
| Kinds of work with fixed state lists (Lead, Bill, Showing) | app premise 1; coordination premise 3; realtor 3.1; family assistant 3.1 | 2 and 3 (states also serve legibility) | Keep, as a replaceable default (finding 4) | Work may have no kind (coordination premise 2 already). "Entering a step" is one trigger among five, not the only way work wakes |
| Pipelines are deployment data that roles change; tightening on the mandate, loosening by the rule's approvers | coordination D3 | Follows the lesson; 1 for loosening | Keep | |
| Mandates in conflict ordered by the deployment's policy | coordination premise 4 | 1 | Keep | |
| Done is an agreement the agent writes and the person approves; an ask-first condition is dropped only by the person | coordination D4 | 1 for approval; the agreement replaces app-defined done | Keep. The best application of the lesson in the design | |
| "At most a couple of questions"; no job without one outcome the person can see | coordination D4 | 2 | Keep, as default instructions rather than a platform rule | |
| A small fast decision model as its own model kind (`host.decide`) | model-kinds question; app-frontier Q5; family assistant 3.3a | 2 | Change now (finding 3) | Name kinds by input, output and contract (text in, one of these labels out; speech to text). State cost and latency as budgets in the profile, and let the resolver pick a model |
| Fixed arrival labels: urgent, routine or noise; worth keeping or not; usable, reminder or noise | family assistant 2, 3.3a; media pipeline 2 | 3 | Keep, as the app's default (finding 3) | The person's override stays. Labels and thresholds are app content, never a platform step |
| Spam: a rate limit plus a small model; a gatekeeper role | realtor 2, 3.3 | 2 for the detector; 1 for the spend cap | Keep, as the app's default | |
| A spend cap per stranger per day | realtor 3.4; two-owners gap 11 | 1 (money) | Keep | |
| Follow-ups on day 3, 10 and 21, then stop | realtor 2 | 3 | Keep, as the app's default | The schedule can be part of the lead's agreement (coordination D4) |
| The concierge sets the audience of new work when "the sender makes it plain" | family assistant 3.3 | Opposite error: a model decides who may see | Change now in the paper app (finding 5) | New work takes the narrowest audience of its source. Widening is a release the person approves (people round one Q3) |
| A spoken yes counts only below an amount; no card shown while the car moves | family assistant 3.4; run D6 | 1 (provenance, physical fact) | Keep | |

## The five most important findings

### 1. The runtime's stop rules are scaffolding; only the budget is a boundary

Run D4 sets a no-progress limit and counts three identical calls with identical results as no progress. Coordination D1 then names the no-progress limit and the budget lease as Fiber's two guards against runaways. Only one of them is a boundary. Spend and held resources are physical: the budget lease bounds them however good the model is. "Progress" is a guess about how today's models fail. A better model loops less, so the rule fires mostly on legitimate work: an agent-built tool whose author did not declare a poll, a retry after a wait, a check run again on purpose. And it ends the run, while running out of budget only holds it (app D8). That is the wrong way round: the guess is harsher than the boundary.

Change now. The runtime keeps the mechanism (a named waiting state, declared polls, the budget lease). The no-progress limit becomes a supervisor policy the profile names, with the repeat-three rule as its shipped default and room for a model-judged detector later. Its outcome is a held ask to whoever the role reports to (coordination D2 already says a stuck agent's ask goes there), not "ended, out of progress". The budget lease stays the only hard stop.

### 2. The reviewer does two jobs, and only one of them fades

The reviewer catches the acting model's mistakes. That job shrinks as models improve, and a reviewer from the same family makes correlated mistakes anyway: class 2. But a reviewer also gives an independent look from a context that never read the untrusted text that may have steered the actor. Prompt injection is a property of reading attacker-controlled text, not of being unintelligent, so that job does not fade: class 1.

Change now, in three parts:
- Write the lasting job into run D5 and D11: the reviewer sees the proposed call, the rules, the work's agreement and where the call's inputs came from, not the raw untrusted text.
- Take stages and cached chains out of the core's promise. They are an implementation tuned to today's latency and cost.
- Read the check order closely: with the reviewer off, a call no rule or grant covers goes to a person; with it on, a model may allow it. So the reviewer on or off decides who answers for everything unruled, and it sits in the app's profile (app D8), set by the app's author. Treat it as a setting a rule reads (amendment 2), shown when the app is installed and changed only by the people who answer those asks. That holds a boundary the design currently leaves to the app.

The coding package's list of harms is a class 3 taxonomy and is already a replaceable default. The general policy should judge against the run's own rules and agreement instead.

### 3. Cost tiers and triage labels are the textbook case

Every paper app puts "a small fast model" in front of the roles with fixed labels: urgent, routine or noise; worth keeping or not; usable, reminder or noise. The model-kinds chapter is asked to make "small fast decision model" a kind beside image and speech. This is exactly the pattern Sutton describes: structure added because compute is scarce today, which "always helps in the short term". Per-token prices keep falling, and the gate's mistakes cost more than the tokens it saves: a note from the school nurse filed as noise. The labels are the designers' theory of what matters in a household.

Change now, while model-kinds has no decisions. Name a kind by input, output and contract ("text in, one of these labels out", "speech to text"), not by size. Cost and latency belong in the profile as budgets, and the resolver picks a model that meets them. Keep the gates and labels as each app's defaults, with the person's override that the family assistant already gives. Amendment 9's triage step is routing between apps, which is legibility, and should not grow categories of its own. Rate limits and per-stranger spend caps stay: they are money and abuse, which are boundaries.

### 4. Roles and kinds of work mix authority with a theory of the job

The platform needs to know who acts (the mandate), for whom (the principal), who sees (the audience) and with what (tools and budget). Those are class 1. How a job is split among specialists (front desk, listing writer, transaction keeper, gatekeeper; "one role per technical area") and the state machines for Leads, Bills and Showings are the designers' theory of the work. A general agent may do better with one role per mandate and audience, or with a split no designer drew.

Coordination already leans the right way: work is optional structure on a thread (premise 2), pipelines are data that roles change (D3), and done is an agreement the agent writes (D4). Keep the org charts and state lists as replaceable defaults, and say so in `app.md`: a role is defined by its mandate, audience, tools and budget. How many agents share that, and which states a kind has, is deployment data that changes under coordination D3's rules. States and steps that people read on a screen are legibility and should stay where a person reads them.

### 5. The opposite error: consent and the law mark can be handed to a model

Premise 2 makes person and bot one kind of account and lets a deployment decide how far bots are restricted. That follows the lesson, and the three delegation limits hold authority well. But two acts should never be delegable to an agent account, because no capability changes who holds them:
- Consent on a person's behalf: marketing, data retention, a likeness, a voice clone. It is a legal fact about the data subject. Two-owners section 3.4 says "never decided by a role", and the people chapter lists consent as a later round, but it is not a framework guarantee. Today a deployment could grant it to a role.
- Removing a law mark. The remover is named on the rule and defaults to the owner, so a deployment can name a role. A role reads strangers' text, and a steered role that removes the fair-housing mark is the failure law marks exist to prevent.

Change now: add both to the framework guarantees. A consent is recorded only from the person's own answer, or a guardian's, with the one-time-code provenance of people round one Q6. A law mark is removed only by a person's recorded act.

A smaller instance of the same error: the family assistant's concierge decides alone which audience new work goes into when the sender "makes it plain". The run's fixed audience already bounds this in the runtime, but the paper app reads as if a model picks who may see adults' money. New work should take the narrowest audience of its source, and widening should be a release the person approves, as people round one Q3 already provides.

## A standing test for every future decision

Before a decision is taken, ask of each mechanism it adds: would we still want this if the model were much better tomorrow?

1. If it says who may act, for whom, with whose money, on whose data, with what consent, or records what happened, it is a boundary. Fiber holds it whatever a model says, and it fails closed.
2. If it says how to do the work, or guesses what a model will get wrong, it is a default. Ship it as a setting, preset or policy that a person or an app can replace, and leave room for a model's judgement to replace it without a change to Fiber.
3. A model may make the system more careful on its own judgement. Only a recorded act by someone with the authority makes it less careful.
4. A fixed list is allowed only where a person must read it. The judgement inside each entry may be a model's, and it is logged.
