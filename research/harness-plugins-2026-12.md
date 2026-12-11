# What an agent harness is missing: Ramp's article and DeepSeek's composability paper, against fiber2

Researched 2026-12-10. Sources: Ramp Glass, "What every agent harness is missing" (9 December 2026), and arXiv:2608.25512. UNVERIFIED marks a claim with no primary source.


Prepared for the yard design role, 10 December 2026.

Sources read in full:
- the article: Alexander Osmonov, "What every Agent Harness is missing", Glass News (Ramp), 9 December 2026, https://glass.ramp.com/news/what-every-agent-harness-is-missing
- the paper: Yifan Shi, Wei Zhang, Tianyi Cui, "A Programming Paradigm for Spatiotemporal Composability", arXiv:2608.25512, dated 26 August 2026, 92 pages, https://arxiv.org/abs/2608.25512 (full text read from the arXiv PDF; arXiv has no HTML version of it)
- the fiber2 spec: `README.md`, `premises.md`, every file in `chapters/`, and the relevant parts of `working/app-frontier.md` and `working/people-frontier.md`

One note on the spec before the detail. It has no chapter called harness, sessions, tools, context or memory. Those subjects sit in two chapters: `chapters/run.md` (the run, its log, compaction, memory, what the runtime keeps) and `chapters/app.md` (what an app adds, the start record, connectors, upgrades). The other eight chapters state their question and record "None yet" under decisions. Fiber documents the spec cites but does not hold (`docs/extensions.md`, ADR 0007, ADR 0009, ADR 0012) were not read. Anything that depends on them is marked UNVERIFIED.

A naming clash: the paper calls one running instance of a component a "fiber". That has nothing to do with Fiber the product. This report writes "paper-fiber" where it matters.

## 1. The article

The article argues that an agent harness should be built so that every part of it is a plugin. It credits the paper for the idea. Its claims, and what each rests on:

| # | Claim | What it rests on |
|---|---|---|
| 1 | The paper is "one of the most important papers of 2026", and "none of the major harnesses on the market have taken its central idea seriously". | Assertion. No survey of harnesses is given. |
| 2 | The paper's practical idea is that "everything in the harness is a plugin". | The author's reading. The paper is about dynamic composition of components in general, and names agent harnesses as one of two motivating examples (paper, section 1.2.2). It does not say a harness should be all plugins. |
| 3 | The author ported the paper's library, Cordis, from TypeScript to Python as Pydis, and it is open source. | A link to a GitHub repository. Not inspected: UNVERIFIED. |
| 4 | Ramp's harness, Laminar, "runs millions of sessions a day across 100+ agents". | Ramp's own figure. UNVERIFIED. |
| 5 | A harness is not a product. The harness is "the headless for-loop that owns the runtime underneath": durability, tool execution, context and core primitives. Codex and Claude Code are products on top of one. | Analogy: you would not call Salesforce a database. |
| 6 | "Half of what we build in harnesses today will either be obsolete with better models or replaced by better patterns", so a harness should let you swap a plugin, measure, and keep building. | Assertion, with three hypothetical examples: compaction made moot by 10M-token windows, Code Mode made moot by models emitting parallel tool-call graphs, swarm orchestration beaten by one stronger model. No data. |
| 7 | Many teams (support, finance, ops, sales) should share one harness and add their own plugins, so each gets platform improvements and keeps its bespoke "last 20%" in house rather than waiting on a vendor roadmap. | Assertion, plus a quoted post by Aaron Levie. |
| 8 | A team can swap the persistence service for one that encrypts each session with its own AWS KMS key and stores it in a separate bucket, "a one-line change", without affecting other agents. A plain tool could not do this. | A code example. It is illustrative; nothing shows it running. |
| 9 | Companies should control their harness as they are told to control their models. | Appeal to statements by Satya Nadella and Nikesh Arora (linked, not checked: UNVERIFIED). |
| 10 | A legible harness with clear plugin boundaries lets an agent (Glass) write, test and store plugins for each company. | A stated vision. No evidence offered. |

The article is a position piece by the lead of a product team. Its one concrete artefact is the persistence example. Its strongest point for us is claim 6, the advice to design for parts that may become obsolete.

## 2. The paper

Title: A Programming Paradigm for Spatiotemporal Composability.
Authors: Yifan Shi (Peking University and DeepSeek-AI), Wei Zhang (Peking University), Tianyi Cui (DeepSeek-AI) (paper, page 1).
Link: https://arxiv.org/abs/2608.25512. PDF: https://arxiv.org/pdf/2608.25512.

The article calls it a DeepSeek paper. Two of the three authors list DeepSeek-AI; the first author also lists Peking University.

### The problem

Software increasingly loads and unloads components while it runs: plugin systems and, the authors expect, agent harnesses that change their own parts while serving requests (section 1.2.2). Current practice restarts a process to remove a component, losing its state (section 1.2.3). The paper names two needs:
- temporal composability: when a component is removed, everything it changed must be undone completely and safely;
- spatial composability: components declare what they depend on, and the runtime manages them as dependencies appear, disappear or change (section 1.1).

### The method

- Revertible effects. Every change to the shared context goes through one call, `ctx.effect`, and returns its own inverse. The runtime holds the inverses and runs them in reverse order when the component is removed. Removing a parent removes its children (sections 3.1, 5.1.1, Algorithm 1).
- Reactive coeffects. A component declares the keys it needs. Each change to the context is classed as activating, deactivating or neutral for each component. A component whose needs are met loads; one whose provider leaves tears down first, while it can still read the provider (sections 3.2, 5.1.2, 5.1.3).
- The context paradigm. Effects and dependencies go through one context type. The authors prove that components' effects interleave without disturbing one another (section 3.3).
- A calculus with proofs. Among them: the system always settles (Theorem 73), and where it settles depends only on the final configuration, not the order of loads and unloads (Theorem 80) (section 4).
- Cordis, the implementation in TypeScript. It has a core library, a declarative loader that reconciles a configuration tree, and hot module replacement that reloads changed modules as one transaction, rolling back if any fails (section 5).
- Access control. A component can only reach what it declared. The declarations are known before it runs, so an operator can review them at load time. Policy metadata ("intercept") on the context can narrow a dependency, such as read-only database access, without reloading anything (section 6.3).

### Results

The paper has no benchmarks, performance figures or controlled comparison. Its numbers are:
- of the top 100 VS Code extensions by installs, 87 contain code and so need a host restart to remove; 7 declare dependencies on other extensions (section 1.2.1, data from 9 June 2026);
- restarting to rebuild state "takes seconds to minutes", citing other work (section 1.2.3);
- Koishi, a chatbot framework built on Cordis, has over four years of development and over 4,000 community plugins. It disables plugins from its console and reloads edited plugins in place (section 5.3). Koishi runs Cordis v3; the paper describes v4 (section 5.3, footnote 4).

The rest of the result is formal: the theorems in section 4.

### Limits the paper admits

- The evidence is one ecosystem in one language. It is "observational rather than a controlled comparison", "an existence-and-adoption result rather than a quantitative one". Overhead and productivity are not measured (section 5.3, "Threats to validity").
- The runtime does not check that an inverse really undoes its effect. That is "an obligation on the component author" (section 5.1.1).
- Acts that leave the system cannot be reverted: a sent message, a written file others read, a payment. The only remedies are to withhold the act until it is certain, or to compensate afterwards, and the proofs do not cover compensation (section 6.1).
- The settling proof excludes failed components: whether a component fails can depend on order (section 4.4, "Failure").
- Language-level access control is no defence against untrusted code, which needs an outside sandbox (section 6.3).
- Dependencies link by key name only. Interface drift and key collision are open problems (section 6.6).
- Mutual dependencies leave both components inactive for ever. Breaking them up can multiply components quadratically (section 6.5).
- A provider that overwrites its own binding in place is not noticed by dependents (section 5.1.3).

## 3. Each idea against the fiber2 spec

Source key: A = article claim number; P = paper section.

| # | Idea | In fiber2's spec? | How it fits fiber2, or why not | Rough cost |
|---|---|---|---|---|
| 1 | Harness and product are separate layers (A5). | Yes. `chapters/app.md`, decision 6: "Fiber is three layers. The runtime runs one agent: a run, its log, its tools, sleep and resume, and the services around the model loop. The platform is everything above it". | Already settled, with a sharper split than the article's (runtime, platform, apps). Nothing to add. | None. |
| 2 | Everything in the harness is a plugin, including persistence, loops and swarms (A2, A8). | Partly. `chapters/run.md`, decision 11: the runtime keeps "the tool interface and extension hooks"; `chapters/app.md`, decision 4: "today's extensions replace built-in tools by name, and that stays true for the packages a run is built from". But `chapters/app.md`, decision 1: "every act passes a run's permission check. That is a platform guarantee, built in, not a convention an app may skip." | Fiber deliberately makes the check, the log and the start record fixed parts that no app can replace (decision 4: "An app adds; it never replaces the platform"). Plugins fit below that line (tools, providers, connectors, reviewer policy), not across it. Taking the article's idea whole would undo decisions 1 and 4. | Whole: high, and against settled decisions. |
| 3 | Swap a part, measure, keep building: design for parts that may go obsolete, such as compaction (A6). | Partly. `chapters/run.md`, decision 11 lists compaction as a runtime part: "asks, the log, the content store, memory, compaction, sleep and resume". The reviewer is already swappable: "A package supplies a reviewer policy the same way it supplies a system prompt, and the record names which one a run uses." Models are named by kind: `chapters/app.md`, decision 8, "a model kind ... rather than a model name". | Treat compaction (and how context is rebuilt from the log) like the reviewer policy: a named strategy in the start record, with the runtime's mechanism fixed. `chapters/run.md`, decision 7 already makes compaction an event that never edits the log, so two strategies can be compared on the same log. | Low: one field in the record and a seam in the runtime. |
| 4 | Persistence as a swappable slot; a team's own encryption key and separate store (A8). | Partly. `chapters/run.md`, decision 7: "Message text, tool results and attachments go to a content store, stamped with the run's audience. The log holds a reference and a hash." `chapters/app.md`, amendment 3: "A deployment is one owner, one data policy and one key set." | The per-team key fits as a deployment's content-store backend and key set, chosen by the deployment's owner as a platform extension (decision 4), not by an app. Spec does not yet say whether the key set may be held outside the platform, as the article's KMS example needs. | Medium; belongs to machines or packaging. |
| 5 | One shared harness for many teams, each adding its own parts; one team's part reused by others (A7). | Yes. `premises.md`, premise 1: "The primitives are the same for every app ... An app adds its four parts ... Everything else is the platform." | Already settled. | None. |
| 6 | Extend the harness natively for gaps such as pausing a loop for approval or steering a subagent mid-turn (A5). | Partly. Approval: `chapters/run.md`, decision 6, "When the check reaches an ask, the runtime writes an ask event and the run waits." Steering: decision 1, "Everything the caller does afterwards goes through that id: steer, read the log, stop". Subagents: not covered; `chapters/coordination.md` records "None yet." | Approval and steering are there. How a run starts and steers another run belongs to coordination. | Owed to coordination. |
| 7 | An agent writes, tests and stores plugins for each company (A10); a harness that changes its own parts while serving (P1.2.2). | Partly, and gated. `chapters/app.md`, amendment 1: "Every connector is sandboxed ... A person approves the manifest the sandbox enforces ... Only a person's own request may start an agent-built connector, never an inbound message." | Fiber allows agent-built connectors under a person's approval. It does not let a run change the runtime. Keep it that way; the paper itself says language-level checks do not stop untrusted code (section 6.3). | Widening: not advised. |
| 8 | Revertible effects: every change a component makes is recorded with its inverse, and removal undoes all of it in reverse order (P3.1, P5.1.1). | Not at all. `chapters/packaging.md` asks how an app is "removed" and records "None yet." | Good fit for app removal and upgrade. An app is declarations plus hosted code (`chapters/app.md`, decision 1), so most of what installing adds (rules, settings, filters, screens, connector processes, grants) is a record the platform writes and can unwrite. Recording each with its inverse makes removal complete by construction, and lets an upgrade be "remove old, add new" as one step. | Medium; a packaging decision now, code later. |
| 9 | The system boundary: acts that leave the system cannot be undone; withhold them or compensate (P6.1). | Partly. `chapters/app.md`, decision 5: "a failed or uncertain check holds the reply for a person; it is never sent." `chapters/run.md`, decision 5: every tool call passes the check before it acts. | Fiber already withholds risky acts behind the check. What is missing is a plain statement, in packaging, that removing an app cannot undo what its runs already sent or paid, and what the record of those acts is (the log). Compensation, such as a refund, would be the app's own kind of work. | Low: a paragraph. |
| 10 | Declared dependencies, with parts that load when what they need is present and hold when it leaves (P3.2, P5.1.3). | Partly. `chapters/app.md`, decision 7: "an app asks for access, as a phone's apps ask for Contacts and Photos." `chapters/run.md`, decision 2: the runtime refuses to start a run with "a tool, package, model or provider it doesn't have". | Fits the platform layer: connectors, sources and apps could declare what they need (a shared store, a model kind, another app's connector), and the platform holds a part until its needs are met rather than failing it. It does not fit a running run: the start record is fixed (`chapters/app.md`, amendment 8, "the run ends and a new run picks up the work from the log"). | Medium; packaging. |
| 11 | Dependency cycles are visible from declarations and reported at load (P6.5). | Not at all. | Free once idea 10 exists: refuse to install an app whose declared needs form a cycle. | Low, after idea 10. |
| 12 | Declared needs are capabilities, reviewable before load; undeclared access fails (P6.3). | Yes, for connectors. `chapters/app.md`, amendment 1: a connector "reaches only the network hosts it declares, gets a credential per checked call rather than holding one ... A person approves the manifest the sandbox enforces". Amendment 4: "Any new or renamed tool, action or connector act asks a person before it may be used." | Already the spec's approach, and stronger than the paper's: Fiber enforces in a sandbox, the paper only in the language. | None. |
| 13 | Narrow a dependency per consumer with policy metadata, without reloading (P3.2.3, P6.3). | Partly. `chapters/run.md`, decision 5: "A grant may be scoped by arguments: a tool plus conditions on its arguments". `chapters/app.md`, decision 8: "Rule changes during a run ... arrive as logged events that apply from the next call." | Fiber's rules and argument-scoped grants already do this at the permission check. Nothing to add. | None. |
| 14 | Declarative configuration, reconciled; the end state depends only on the final configuration (P5.2.1, Theorem 80). | Not at all. | Could shape how a deployment records its installed apps and settings: one declared configuration the platform reconciles, so a sequence of installs, upgrades and removals ends where a fresh install of the final set would. Useful for moving a deployment between machines (`premises.md`, "How a role's state survives a machine move" is not yet specified). | Medium to high. |
| 15 | Transactional reload: an upgrade either fully applies or fully rolls back (P5.2.2, Algorithm 10). | Partly. `chapters/app.md`, amendment 4: "An upgrade is a diff. Any new or renamed tool, action or connector act asks a person before it may be used." | Add "an upgrade applies whole or not at all" to packaging. Running runs are not reloaded: amendment 8 already ends and restarts them from the log. | Low to state; medium to build. |
| 16 | Live replacement of a running component without restart (P5.2.2, HMR). | Not at all, by design. `chapters/run.md`, decision 1: "A run is its start record and its log, not a process ... it resumes from its log". | Fiber's answer to restarts is that a run is cheap to restart because its state is the log. That removes most of the cost the paper attributes to restarts. Live reload inside a run would conflict with the fixed start record. | Skip. |
| 17 | Several providers behind one interface; rolling updates; cross-process calls (P6.2). | Partly. `chapters/app.md`, decision 7, test 3: "A shared store is one interface over several backends". Decision 8: a model kind resolves to a model. | The pattern exists for stores and models. Rolling updates of connectors matter only at organisation scale (`premises.md`, premise 5: "built and proven at family and factory size"). | Defer to scale. |
| 18 | A failure stays on the component; siblings keep running; it is not retried until its configuration changes (P4.4). | Partly. `chapters/app.md`, decision 1: "Each connector runs as its own supervised process ... so a crashing or bad connector hurts only itself." | The retry rule is not stated. "Do not retry against an unchanged configuration" is a cheap, useful rule for the supervisor. | Low. |
| 19 | Versioning: dependencies linked by name drift or collide; use namespaced keys or version ranges (P6.6). | Partly. `chapters/app.md`, amendment 4: "A person's tightening binds to a stable action id". `chapters/run.md`, decision 2 checks the record version. | Packaging should namespace action and connector ids by package, which removes collisions. | Low, if decided before packages exist. |
| 20 | Keep the model call legible; every abstraction must earn its place (A article, final section). | Not stated in the spec. | A design value, not a spec item. | None. |

## 4. Recommendations

### Top three to adopt

1. Revertible install records for app removal and upgrade (ideas 8, 9 and 15). `chapters/packaging.md` must decide how an app is removed, and has no decision yet. Recording every change an install makes with its inverse makes removal complete without each app writing an uninstall path, which is the paper's strongest argument (section 5.3). It fits because an app is mostly declarations the platform already holds (`chapters/app.md`, decision 1). State the boundary at the same time: removing an app never undoes what its runs did outside, and the log is the record of those acts. Make an upgrade apply whole or not at all.

2. Declared needs for apps and connectors, with hold-until-present and cycle checks (ideas 10, 11 and 19). The spec already has declared capabilities for connectors (amendment 1) and access requests for shared stores (decision 7). Extending the manifest to name what a part needs, namespaced by package, lets the platform hold a part until its needs are met, report cycles at install, and avoid name collisions. Keep it at the platform layer; a running run stays fixed to its start record.

3. Compaction as a named strategy in the start record (idea 3). This is the article's one practical point that the spec does not yet cover. The reviewer already works this way (`chapters/run.md`, decision 11). Doing the same for compaction costs one field, keeps the mechanism in the runtime, and lets two strategies be compared on the same log, because compaction never edits the log (decision 7).

### Ideas to skip

- "Everything is a plugin", taken whole (idea 2). It would let an app replace the permission check, the log or the start record, which `chapters/app.md`, decisions 1 and 4, rule out for good reasons. Fiber's plugin points sit below the guarantees, not across them.
- Live reload inside a running run (idea 16). A run is its start record and its log, and a change ends the run and restarts it from the log (`chapters/app.md`, amendment 8). That already removes the restart cost the paper is solving.
- An agent writing and installing harness parts by itself (idea 7). Fiber already allows agent-built connectors only on a person's request, sandboxed, with an approved manifest. The paper's own limits (section 6.3) support keeping that gate.
- Service brokers and rolling updates (idea 17). Useful at organisation scale; premise 5 says build and prove at family and factory size first.
- Using Cordis or Pydis as a library. Neither was inspected (UNVERIFIED), the paper gives no overhead figures, and Fiber's implementation language is not stated in this spec (UNVERIFIED). Take the ideas, not the code.

A caution on weight of evidence: the paper proves properties of its own model, and shows one framework uses it widely. It does not show that the approach is faster, cheaper or more reliable than the alternative, and says so (section 5.3). The article adds argument, not evidence.
