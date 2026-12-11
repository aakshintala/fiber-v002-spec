# What an app is

Fiber ticket: aakshintala/fiber#5738. Written by design.

## Question

**What is an app?** Its four parts and its screens (premise 1), and a manifest. Also: several apps in one deployment, what an app may and may not change in the platform, and the factory written as an app as the proof.

## Decisions

### 1. An app is declarations plus code the platform hosts

An app is a package: its kinds of work, permission rules, role charters and settings, plus connectors as code the platform starts, supervises and restarts. An app owns no server and calls no platform API from outside. Its screens are in its client, a program of its own built from Fiber's client kit (`client.md` decision 1), which is not part of the platform and uses the API as any client does (`reach.md` decisions 1 and 2).

Why: every act passes a run's permission check. That is a platform guarantee, built in, not a convention an app may skip. Turning the check off is loosening rules, each by its own approvers, or a standing grant over one person or audience (`people.md`, decision 6); it is never an app's choice. And the people these apps serve (a family, a solo realtor) can host one thing, not one per app.

Each connector runs as its own supervised process, sandboxed when an agent wrote it, so a crashing or bad connector hurts only itself. Heavy work (video rendering) is a model or service a connector calls.

Rejected: an app as an outside program that receives events and calls the platform with a token, as Slack and Shopify apps do. Any language, any host, and crash isolation, but its acts outside a run escape the permission check, and each app needs hosting.

Owed elsewhere: a public ingress for inbound events and strangers (machines, aakshintala/fiber#5744). Who may loosen which rule is `people.md`, decision 6.

### 2. Settings are an app's sixth part

An app is kinds of work, connectors, roles, permission rules, screens and settings. The app declares each setting with a default and a scope: everyone the app serves (the deployment), a group of them (an audience), or one person. People change the values; they never change the app's rules. A rule may read a setting ("payments above the amount need an adult"), and a rule need not have one (fair-housing wording is simply on).

Settings are held by the platform that hosts the app, because the app has no server of its own (decision 1). The run runtime does not know about settings; a run sees only what its start record and tools give it.

A record that never closes (a warranty) is a kind of work with no states. Audiences are the people model's (aakshintala/fiber#5739), not an app's part.

Rejected: a setting as a parameter of a permission rule. It keeps four parts and one place for every limit, but values that limit nothing (quiet hours, the heating range, the factory's model choices) would have no home.

### 3. A deployment is a group of people; a person spans deployments

A deployment is a group of people and the data they share: a household, a business. It runs several apps when the same people use them. When the people differ, the deployment differs: a realtor's business (him, co-workers, strangers, perhaps owned by a brokerage) and his household (him, his wife, later children) are two deployments.

A person may belong to several deployments. Most never see the word: they see their apps and, at work, a work app or work profile. Each deployment keeps its own inbox, and the person's client may show them together, labelled by where each item came from, unless a deployment requires its own managed client (`people.md`, decision 4); the data stays apart.

Context crosses deployments only through a share a person makes, narrow and named: his business deployment shares his calendar's busy times with his household, and nothing else. A share uses the same mechanism as two owners' deployments dealing with each other (`working/two-owners.md`), so that mechanism is a dependency of this chapter as well as coordination's. An agent that finds a gap asks for the share; the person's yes creates it.

Rejected: an app per deployment (the boundary is who is in it, not the feature set), and one deployment for all of a person's apps (his wife would sit in his business's store, and a brokerage could not own its part).

Owed: compliance. A business deployment shown on a personal phone beside a household's will need policy over how the client holds its data: remote wipe of its part, no copying across, retention, and the right to refuse the combined view. Mobile work profiles and managed-app policies are the model. Not specified for v0.0.2; it is a gate before any business use (reach, people, packaging).

### 4. An app adds; it never replaces the platform

An app adds kinds of work, roles, connectors, rules, screens and settings. Installing or upgrading an app never loosens a rule that is already in force. Replacing a part of the platform (how approvals work, how asks are drawn) is a platform extension, installed by the deployment's owner, not an app.

This is about the platform Fiber becomes, not today's Fiber: today's extensions replace built-in tools by name, and that stays true for the packages a run is built from.

Pressure point: two apps in one deployment that both want to handle the same incoming message (which app's role files it) need a routing choice owned by the deployment. Amendment 9 gives it: one app handles an arrival, and others may observe it.

Rejected: apps may replace platform parts as Fiber extensions do. Most flexible, but installing an app could then weaken approvals, and two apps replacing the same part conflict.

### 5. Rules: the app ships them, people tune them both ways

An app ships its rules with defaults. A rule may be about an action (paying above the amount needs an adult), content (no legal advice, fair-housing wording, checked on the send action by a model before a reply leaves), spend (a cap per stranger, per episode) or how an answer came (a spoken yes counts only below an amount). One rule language sits underneath, so a deployment can add rules across apps ("never more than $500 a week in total").

People tune rules in either direction. A person may make a standing yes for what keeps asking them ("always pay the electricity bill"), tighten a rule, or add one. Turning the check off is loosening every rule at once, each by its own approvers, or a standing grant over one person or audience (`people.md`, decision 6). What a person may loosen is bounded by whose approval the rule asks for: a rule that needs both adults needs both to loosen it. Every loosening is recorded and visible to the people it affects. An app never loosens a rule by being installed or upgraded (decision 4).

A content check by a model is sometimes wrong. For the strictest content rules the default is that a failed or uncertain check holds the reply for a person; it is never sent.

Rejected: the deployment owns every rule and apps only declare actions. One place for an organisation's rules and no upgrade can change them, but a family would install every app with no protection until someone wrote rules.

Owed: rules that need history, such as "25% above usual" (coordination, aakshintala/fiber#5740); where the check runs, in the runtime or the layer above it (run, aakshintala/fiber#5737, surveyor). Who may loosen which rule is `people.md`, decision 6.

### 6. Three layers: runtime, platform, apps

Fiber is three layers. The runtime runs one agent: a run, its log, its tools, sleep and resume, and the services around the model loop. The platform is everything above it: the board, people, the inbox, rules, settings, data, and hosting apps' code. Apps sit on top and only add (decision 4). "Fiber" means all three; write "platform layer" where "the platform" could be read as the whole product. Fiber also ships the client a person opens. It is a part of Fiber but not a layer: a module above the platform that uses only its API (`reach.md` decision 1, `client.md`).

Rules flow as a control plane to a data plane: the platform decides rules, budgets and on-behalf-of, fixes them in the start record, and the runtime enforces them locally at each tool call, holding while the platform is down. "Control plane" and "data plane" describe that flow; they are not names for the layers, because the platform also holds data and hosts code.

Rejected names: "engine" for the runtime (the model loop is one part of it, among the services around it); "team" (not descriptive of the layer); "coordination" (the board and asks are one part of the platform, and remain the coordination chapter's subject); "control plane" (the platform holds data); "OS" (overclaims, and "agent OS" is a crowded label); "host" (means a machine); "core" (reads as the innermost layer); "workspace" (closer to a deployment than a layer); "hub" (Fiber's ADR 0009 uses it).

### 7. Data: the phone model

An app declares its records and its sources, the long-running syncs that keep a cursor and resolve conflicts. The platform stores the data. Shared stores (people, calendar, files, media) belong to the platform, and an app asks for access, as a phone's apps ask for Contacts and Photos. Data policy (retention, sensitivity, where data may go) works like rules: the app ships defaults, the deployment tightens them, and the platform enforces them, so the policy holds against an app that gets it wrong.

A business with a system of record (a CRM, a listing database, a drive) need not copy it in: an app's source may read through, and the platform's policy decides what may be cached.

Rejected: each app owns its data and syncs entirely. Cleaner app boundaries, but two apps in one household sync the same contacts twice, the copies drift under two policies, and compliance controls hold only where each app follows them.

Tested against an enterprise factory reading Jira, and a family whose data is spread over Google, iCloud and their devices:

1. The platform rarely holds the main copy. It holds its own work state (board, threads, asks, decisions), records with no other home, and caches the data policy allows. Everything else is a source.
2. When a source is the system of record (a Jira issue), the platform's copy is a view of it plus the platform's own state, and changes go back through the source as actions under the rules.
3. A shared store is one interface over several backends (one adult's contacts in Google, the other's in iCloud) and merges duplicates. Some sources can run only on a person's device (a signed-in Mac or iPhone), so connectors may run there (machines, aakshintala/fiber#5744).
4. A run reaches a source either as the principal it acts for, with a delegated credential, or as its own bot identity (a Jira bot user, the assistant's own email address, a GitHub App). The profile chooses per action; the default is the principal's credential for reading their own data and the bot for acts others see. On-behalf-of is a person, or the organisation under a standing mandate (`people.md`, decision 7) granted to a role ("may merge green pull requests in these repos, up to $X a week"), which names who approved it and when. A bot's rights in a source never exceed what the run's audience may see. Every outside act records the bot and either the person or the mandate.
5. A model provider is a destination under data policy. A model kind resolves only to providers allowed for the data in the run (run, aakshintala/fiber#5737).

Owed: whether a source is a connector or its own kind of part (packaging); the shared stores' access model (people, aakshintala/fiber#5739; mandates are `people.md`, decision 7); large media (model kinds, aakshintala/fiber#5749).

### 8. What an app hands a run: a profile per role, filled by the platform

The app declares a run profile per role: tools, instructions, a progress policy (`run.md`, decision 4), and a model kind ("a speech-to-text model") rather than a model name. Whether the reviewer is on is not a profile field: it is a setting a rule reads (`run.md`, decision 11). At start the platform adds what only it knows: on-behalf-of (one principal, a person or the organisation under a standing mandate (decision 7), whose authority, grants and budget the run spends, and who answers its asks), audience (a set: who may see its output, and its memory scope), and the resolved data policy, against which the runtime checks the resolved model's provider (amendment 7; `run.md`, decision 2). Standing grants and the budget are leases, so they are not in the start record: the first ones arrive as logged events right after it (amendment 6). The runtime spends the budget lease locally and asks to renew it; running out holds the run, it does not fail it.

The runtime gets one start record with the full resolved contents, fixed for the run's life. It names the profile and its version as provenance, and both the model kind and the model it resolved to, so a run resumes after an app upgrade and "which model ran" is answerable from the log. Rule changes during a run, such as a new standing grant, arrive as logged events that apply from the next call.

Per-run precision comes from people's answers: a yes scoped to one bill and one amount becomes a grant scoped by arguments, not app code.

A rule may strip tools by who is in the audience. The platform sets no such rule itself: an app that serves children ships its own ("no payment tools when a child is in the audience"), and Fiber's developer examples show one (`people.md`, decision 12). A law-marked rule of this kind holds whatever another app declares, because installing never loosens a rule in force (decision 4) and only a separate recorded act by the person the rule names removes a law mark (amendment 5). Apps may narrow further.

A role is defined by its boundaries: its mandate, the principal it acts for, its audience, its tools and its budget. Fiber enforces those. Everything else an app ships about roles is a replaceable default: how the work is split among specialist roles, their charters' wording, and the steps of a kind of work, such as a lead's or a bill's. A role or a person may change those defaults (coordination decision 3) without a change to Fiber (premise 9).

Rejected: app code builds the start record per run. Most precise, but code decides permissions, and an app bug widens a run, against decision 4.

The runtime's side of this record (lifecycle, log, isolation, credentials) is surveyor's, in the run chapter (aakshintala/fiber#5737).

### 9. Fiber is an open-source framework; hosting other authors' apps is deferred

Fiber is an open-source framework for building agent apps: multi-provider, performant and efficient, with the people model in this design (audiences, delegation, the permission check, contacts) as what sets it apart. A developer builds an app with Fiber and runs it as one or more deployments. Several apps by one author may share a deployment, as Google's apps share one account. People install the app and never see Fiber.

What follows for the rest of this design:
- "The platform" in these chapters is the platform layer of Fiber as shipped (decision 6), run by the app's developer or by whoever self-hosts it. It is not a service run for others.
- The guarantees (`people.md`, decision 13) are Fiber's behaviour as shipped. No app's configuration and no deployment's policy turns one off. A developer who forks Fiber can, so they are not promises enforced against an app's own author.
- Decisions 1 to 8 hold unchanged. Each was needed for one app, or for several apps in one deployment.

Deferred: a host for apps by many authors, installed into one person's or one organisation's space, with the guarantees enforced against every app. That is a hosted platform, a business beside Vercel- and Lovable-style hosting with an app store, and is worth building only if Fiber or apps built on it find users. Amendment 10 is its starting point. Nothing in this design blocks it.

Rejected: a hosted platform now. It is the only shape in which the guarantees bind an app's author, and it is a much larger build that needs users before it is worth anything.

## Pressure test

Decisions 1 to 8 were tested against an autonomous factory, a hosted service, upgrades mid-run, hostile code, outages, children, guests, strangers, departing employees and regulation. The guarantees were stated about rules; capability also comes through connector code, upgrades, settings and start records. These amendments restate them in terms of what a run can do.

1. Connectors (decision 1). Every connector is sandboxed, not only agent-written ones. It reaches only the network hosts it declares, gets a credential per checked call rather than holding one, and serves one deployment. A person approves the manifest the sandbox enforces, not a description of it. Only a person's own request may start an agent-built connector, never an inbound message.
2. Settings (decision 2). A setting a rule reads takes that rule's limits: moving it the loose way needs the rule's approvers, is logged as a loosening, and reaches running runs.
3. Deployments (decision 3). A deployment is one owner (`people.md`, decision 2), one data policy and one key set. People inside it are kept apart by audiences, as the family's child and guests are. An organisation may nest deployments; whether a nested one inherits its parent's policy, members and provider is a setting on the nesting, on by default. What happens to each audience when a member leaves is the deployment's data policy, built from the platform's primitives (`people.md`, decision 11): kept, given to the leaver as an export, deleted, or deleted after a purpose-scoped review. The member's shares into it end, and anyone may end their own membership. The realtor's business and household are still two deployments: two owners, two policies.
4. Upgrades (decision 4). An upgrade is a diff. Any new or renamed tool, action or connector act asks a person before it may be used. A person's tightening binds to a stable action id; an upgrade that drops that id is held for the owner.
5. Approvers (decision 5). A rule's approver may be a person, a check (CI is green) or another role's verdict under a named mandate. Asks under a mandate go to the mandate's named owner. Rules may be marked as law (fair housing). Turning the check off leaves law-marked rules on; removing the mark is a separate recorded act by the person the rule names, by default the owner (`people.md`, decision 13).
6. Where rules are judged (decision 5; agreed with the run chapter). A rule is classed by the data it needs:
   - Local rules read the call, the start record and the run's own log, including the leases it holds. The runtime judges them. Content on send is local: the start record names the check's model kind and policy, and the runtime runs it, as it runs the reviewer.
   - Leases carry totals across runs (budget, "$500 a week across apps") and standing grants. Both expire; the lifetime is a profile setting. A call covered by an expired or spent lease becomes a held ask, so an outage fails closed and a lease's lifetime bounds how long a revoked grant keeps working. History limits ("25% above usual") are mostly leased too: the platform computes the threshold and leases it.
   - Several approvers ("both adults") is an ask needing N answers, with answer provenance, not a rule class.
   - Verdict rules, judged by the platform per call, are only what none of these can carry, and are listed so the class stays small.
   In every class, a call that cannot be judged holds as a logged ask; the run may sleep and resumes when the platform answers. Leases arrive as logged events during a run, not in the start record, so a new or renewed lease never ends a run.
7. Data policy (decision 7). It covers run logs and memory, by data subject. Logs hold personal content by reference, so erasure leaves a tombstone and the audit facts stay. Retention has two bounds, keep-at-least and delete-by, each tightened its own way; a legal hold beats a delete. Data shared into another deployment stays a live read-through under the sender's policy. Residency limits the machines and devices where runs and connectors execute, as well as model providers.
8. Start records (decision 8). A start record never changes. When a run's principal, audience or profile changes or ends (an employee leaves, a child joins the thread, an upgrade removes a tool), the run ends and a new run picks up the work from the log with a new record.
9. Inbound channels (decisions 4 and 7). A channel that serves one purpose (the realtor's business number) is bound to one app. A person's own channels (their phone, personal mail, voice notes) are platform stores. Apps declare filters on them ("voice notes and photos about bills", "clips for the episode"), as Android apps declare intent filters. A filter either handles or observes, as Android has intents (one receiver acts) and broadcasts (every registered receiver hears):
   - Handle: the app takes the work: files the arrival, owns the thread, acts. One app handles an arrival by default. When several handle filters match and no default is set, the platform's small fast model picks one; the person can move what it filed and set a default ("voice notes go to the family assistant"), as Android's "Always open with" does.
   - Observe: the app may read the arrival and start its own work from it, linked to the same arrival, not a copy. Any number of apps may observe; audiences and data policy apply to the read. A homework helper observes the school letter the family assistant handles.
   - More than one handler only when a person sets it: a receipt filed as a bill by the family assistant and recorded by a tax app is two pieces of work linked to one arrival, a duplication the person chose.
   Triage is a platform step, not each app's.

   Rejected: every channel bound to one app (fails for a person's own channels, which many apps care about); every app sees every arrival and claims its own (duplicates, and races when two claim).
10. A host above deployments (decision 3; from `working/generative-show.md`). Deferred with hosting other authors' apps (decision 9). A hosted service is the top owner over the unrelated deployments it runs. It may set floors that its deployments only tighten: spend floors under each household's caps, law-marked rules no deployment owner can remove, and moderation access for one recorded purpose, which data policy must allow and record. Nested deployments cover the inside of one organisation; the host covers unrelated tenants (machines, scale).
11. Connectors at scale (amendment 1). The rule is that a connector never crosses deployments. One process per deployment is one way to hold it; a connector shared by many deployments must isolate each call instead.
12. Delegated acts (decision 1). The guarantee covers every act a run takes or delegates. A game engine that makes real-time model calls outside any run acts under a budget lease and content rules a run granted; it is not an unchecked exception.
13. Setting scope (decision 2). A setting's scope may be any kind of work ("this series"), as well as the deployment, an audience or a person.

## Open

- The factory written as an app, which this chapter's question names as the proof: whether and when Yard is written as a Fiber app. Coordination decision 9 covers how coordination moves from Yard into Fiber, and `client.md` decision 1 makes Yard's client the first built from the kit; neither says Yard itself becomes a Fiber app.
