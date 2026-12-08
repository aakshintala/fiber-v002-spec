# What an app is (fiber #5738): the design tree

Inputs: ADR 0012 (fiber PR 5733), map #5736, yard `docs/design/workos.md`, and the paper apps beside this file: the family assistant (multimodal), the realtor, two owners, and the media pipeline. Fiber's extension packages (`docs/extensions.md`, "What a package holds") are what exists today.

## Premises

Flat statements this round rests on. Each says what changes if it is wrong.

1. An app is four parts (kinds of work, connectors, roles, permission rules) plus screens. Map premise 1 and ADR 0012 say so. If wrong, round one's question 2 becomes "what is an app made of" from scratch.
2. Coordination (board, cards, schedules, decisions, people) is the platform's, under every app. An app never brings its own board. Map premise 2. If wrong, each app could ship its own coordination, and questions 3 and 4 dissolve.
3. The software factory is an app: tickets, the pipeline, GitHub and lanes are its four parts, not coordination's. ADR 0012. If wrong, the factory's concepts leak into the platform and the family assistant inherits them.
4. Fiber runs are the only place a model acts. An app's roles reach the world only through runs and their tools. ADR 0012, "Fiber is the runs layer". If wrong, an app could act outside the permission check, and the permission rules question changes.
5. Apps are proven on paper in yard, then on yard, then built into Fiber. Map premise 2. If wrong, this ticket would need Fiber's packaging decided first (#5742) instead of after.
6. The proving apps are the family assistant and the factory. The Work OS, the realtor, two owners and the media pipeline are paper cases. Every app may take and give any model kind: text, images, audio, video, and small fast decision models (#5749). If wrong, the edge cases below change.
8. An app can be a person's only front end to AI. The realtor app replaces his chat apps, so it needs real screens, including a plain conversation with a role about nothing in particular. If wrong, an app could be tools another client calls, and Q1's option B gets stronger.
7. The coding agent is a Fiber package (extensions, tools, prompt), not an app. It has no kinds of work, board or people. ADR 0012, "The coding agent is Fiber's first package". If wrong, "package" and "app" are one concept and #5742 merges into this ticket.

Premise 7 is the one I am least sure of. ADR 0012 calls the coding agent Fiber's "first package" and lists the coding TUI under apps in its layer diagram. Both readings are in the ADR.

## Round one

Questions whose prerequisites are settled by the premises. Questions that touch the app/run seam with #5737, what the caller hands a run at start, are marked "Seam: surveyor".

### Q1. Is an app declarations, or a running program?

Context. An app could be a bundle of declarations (kinds, rules, role charters, screen layouts) plus extensions that run inside the platform's own hosts. Or it could be its own program, a server it runs, that calls the platform's API. This decides what installing means, where connectors run and who supervises them.

Options.
- A. Declarations plus hosted code. The app ships manifests and extensions. Its connectors are long-lived process extensions the hub supervises. It owns no server. Home Assistant integrations work this way (they run inside HA's process, configured by a manifest), as do VS Code extensions (an extension host the editor runs) and Salesforce packages (metadata plus Apex running on the platform). The platform sees every act, so permission rules hold everywhere. Install is copying a package.
- B. An outside program. The app is a service that receives events over HTTP and calls the platform's API with a token, as Slack apps and Shopify apps do. Any language, any hosting, and a crashing app cannot hurt the platform. But every act it takes outside a run escapes the run's permission check, and someone must host it, which for a family means a server they do not have.

Recommendation: A. Premise 4 needs every act to pass a run's check, and a family has nowhere to host B.

The realtor adds two tests. His agents find or build connectors as he needs them (`realtor.md` section 8): under A that is a new package of hosted code, approved before it runs; under B each one is another service someone must host. His app is his only front end (premise 8): under A the platform's client draws the app's screens; under B the app serves its own.

What breaks it: inbound webhooks and strangers. A bank or a shop that pushes events, and the realtor's web form, listing sites and calls, need a public URL. A needs the platform to offer an ingress that routes to an app's connector (#5744). Without it, connectors poll.

### Q2. Are four parts and screens the whole of an app?

Context. The family assistant found three things that fit none of the five: settings the people set after install (the payment threshold, quiet hours), records that are kept and never closed (a warranty), and the app's audiences (Adults, Household, Guest). Each could be folded into an existing part or named as its own.

Options.
- A. Six parts: add settings. Kinds, connectors, roles, rules, screens, and settings with defaults that people change. A Record is a kind of work with no states. Audiences are people-model data (#5739), set by people, not declared by the app. Salesforce packages and Shopify apps both separate the package's metadata from the settings an admin fills in at install. Home Assistant's config flow does the same.
- B. Keep five, and fold settings into permission rules. A threshold is a rule's parameter, so it lives with the rule. Fewer concepts, and the ADR's four parts stay as written. But quiet hours and the heating range are not permission rules, and they would need a home anyway.
- C. Open-ended: an app may declare any data type. Most flexible, as Salesforce custom objects are. It invites each app to rebuild coordination in its own tables, which premise 2 rules out.

Recommendation: A. Settings show up in every paper app: the factory's thresholds and models, the Work OS's "may reply", the family's amount, the realtor's per-stranger spend cap, and the media pipeline's cost per episode.

What breaks it: an app that needs a setting per person ("my quiet hours"), not per deployment. Settings need a scope: deployment, audience or person.

### Q3. Several apps in one deployment, or one deployment per app?

Context. Workos.md runs the Work OS as its own deployment because it holds an employer's data. One person may use the family assistant and the Work OS. If apps share a deployment, they share people, the inbox and the board. If not, each person has an inbox per deployment.

Options.
- A. Many apps per deployment. The deployment is the data and trust boundary (whose data, whose keys). An app is a feature boundary inside it. A Slack workspace runs many apps, a Home Assistant install runs many integrations, and a Salesforce org runs many packages. One inbox and one set of people. The Work OS is a separate deployment because of whose data it holds, not because it is a separate app.
- B. One app per deployment. Simpler isolation: an app's roles cannot see another app's threads because the store holds only one. Each app versions alone. But a person has an inbox per app, which the inbox ticket (#5750) set out to end, and people and audiences are entered again per app.

Recommendation: A, with apps' threads and work visible to another app's roles only through audiences, never by default.

What breaks it: two apps that both want the same connector account (A's mail read by the family assistant and the Work OS). Who owns the connector, and which app's concierge files a message? A needs a rule for a shared connector, or an account bound to one app.

### Q4. What may an app change in the platform?

Context. Fiber extensions may replace built-in tools by name. The question is whether an app may do the same to the platform: replace how cards work, loosen the keep list, change who may approve.

Options.
- A. Apps add only. An app adds kinds, roles, connectors, rules, screens and settings. Its permission rules may only tighten the platform's floor (the deployment's keep list). Replacing a platform part stays a Fiber extension, installed by whoever owns the deployment, not by an app. VS Code works this way: extensions contribute to named points and cannot change the editor's core. So does Shopify's app model.
- B. Apps may replace, as Fiber extensions do. An app could ship its own card renderer or its own approval flow. Most flexible. It means installing an app can loosen what people approve, which is what the keep list exists to stop, and two apps that replace the same part conflict.

Recommendation: A.

What breaks it: the factory, written as an app, needs a pipeline that runs builds and merges. That is the app's own kind of work and connectors (GitHub), so A holds, but only if coordination gives hooks for a kind's check to call out to CI. That is #5740's to give.

### Q5. What does an app hand a run when one of its roles starts? Seam: surveyor

Context. ADR 0012's gap list says the caller passes rules, tools, prompt, reviewer, audience key and a no-progress limit at start. The question is who composes that start record: the app's declarations, coordination at start time, or app code.

Options.
- A. The app declares a run profile per role: tools, prompt, reviewer on or off, no-progress limit, model kind. Coordination adds what only it knows at start: the audience, the person the run acts for, standing grants from people, and the budget. Fiber gets one start record, fixed when the run begins (the "one start record" taken from Google's ax, #5747). Kubernetes pod templates and GitHub Actions jobs both work this way: declared shape, filled at dispatch.
- B. App code builds the start record per run. A hook in the app sees the piece of work and picks tools and grants for this run. Most precise: the bookkeeper gets the pay tool only for the bill in hand. But code decides permissions, and an app bug widens a run.

Recommendation: A. The per-run precision B wants comes from grants scoped by arguments (ADR item 6), which coordination issues from people's answers, not from app code.

The paper apps add two fields. A role is given a model kind, not a model name: "a speech-to-text model" (`media-pipeline.md`). And three apps put a small fast model in front of the roles to sort what arrives; that is either a role with a cheap profile, or a platform step before any role wakes. Budget is per piece of work across kinds that bill differently (per minute, per image, per token), in all four apps.

What breaks it: a role whose tools depend on the audience. The helper for C must never get the pay tool, even if a profile lists it. A needs profiles that may vary by audience, or a platform rule that strips tools by audience.

Surveyor input: whether Fiber's start record takes a run profile by name or the full contents, and whether the audience key and the "acting for" person are two fields or one.

### Q6. Who writes an app's permission rules, and in what shape? Seam: surveyor, partly

Context. Workos.md's rules are per action and recipient. The family assistant's add amounts, history and who answers (one, either, both). The question for this ticket is the shape and who sets the values. Who "both" means depends on the people model (#5739), so only the shape is round one.

Options.
- A. The app declares rules over its connectors' actions: an action, conditions on its arguments, and who must answer. It ships defaults. People change values (the amount) and give or take standing mays, but never remove a rule the app declared. Salesforce approval processes and Shopify's staff permissions are close: the shape comes with the package, the values with the admin.
- B. The platform has one rule language and people write rules. The app declares only its actions and their arguments. Most flexible for an organisation. A family will not write rules.

Recommendation: A, with B's language underneath so an organisation can add its own rules later.

The paper apps add three kinds of rule that are not about an action's arguments. Rules about content: the realtor's replies must give no legal advice and follow fair-housing wording, and the media pipeline bans real faces without consent. Rules about spend: a cap per stranger, per episode. Rules about how the answer came: a spoken yes counts only below an amount. A content rule checks what a run says, not only what it does, so it cannot be enforced only at the tool call.

What breaks it: a rule that needs history ("25% above usual"). Arguments alone are not enough; the rule needs a query. Either the check is a role's job before it asks, or the rule language reads the app's records. That is the line between #5738 and #5740.

Surveyor input: Fiber enforces the check at the tool call. Whether Fiber evaluates argument conditions itself, or asks coordination for a verdict per call.

## Later rounds

| Question | Waits on |
|---|---|
| The package format: manifest, directories, versioning against the runtime | Q1, Q2; then #5742 |
| How screens are built: a catalogue of native components the app and the model compose at runtime (generative UI), with a sandboxed web component for the rare screen the catalogue cannot draw | Q1 (settled), Q3; then #5741 |
| Who installs an app, and who may | Q3, #5739 (people and roles of people) |
| Which apps' threads a role may read across apps | Q3, #5739 audiences |
| A person's inbox across apps | Q3; then #5750 |
| Upgrading an app whose kinds' states changed, with work in flight | Q2, #5742 |
| Removing an app: its threads, records and grants | Q3, #5742 |
| A shared connector account used by two apps | Q3 |
| An inbound ingress for connectors | Q1, #5744 |
| The factory rewritten as an app, as the proof | Q1 to Q6, #5740 |
| Billing per app in a shared deployment | Q3; the map lists billing as not yet specified |
| People with no account who start or join work: leads, a plumber, another owner's agent | Q3, #5739 |
| Who approves a connector an agent found or built, and what it may do at first | Q1, Q4, Q6; then #5742 |
| A plain conversation with a role, attached to nothing: the platform's or each app's | Q1, premise 8; then #5741 |
| Large files (photos, audio, video) as part of the work: where they live and how posts refer to them | Q2; then #5749 |
