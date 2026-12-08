# What an app is

Fiber ticket: aakshintala/fiber#5738. Written by design.

## Question

**What is an app?** Its four parts and its screens (premise 1), and a manifest. Also: several apps in one deployment, what an app may and may not change in the platform, and the factory written as an app as the proof.

## Decisions

### 1. An app is declarations plus code the platform hosts

An app is a package: its kinds of work, permission rules, role charters, screen layouts and settings, plus connectors as code the platform starts, supervises and restarts. An app owns no server and calls no platform API from outside.

Why: every act passes a run's permission check. That is a platform guarantee, built in, not a convention an app may skip. A deployment may turn the check off; that is a deployment choice, not an app's. And the people these apps serve (a family, a solo realtor) can host one thing, not one per app.

Each connector runs as its own supervised process, sandboxed when an agent wrote it, so a crashing or bad connector hurts only itself. Heavy work (video rendering) is a model or service a connector calls.

Rejected: an app as an outside program that receives events and calls the platform with a token, as Slack and Shopify apps do. Any language, any host, and crash isolation, but its acts outside a run escape the permission check, and each app needs hosting.

Owed elsewhere: a public ingress for inbound events and strangers (machines, aakshintala/fiber#5744); how far an app's screens go beyond what the client draws (reach, aakshintala/fiber#5741); who may turn the check off, and for what (people, aakshintala/fiber#5739).

### 2. Settings are an app's sixth part

An app is kinds of work, connectors, roles, permission rules, screens and settings. The app declares each setting with a default and a scope: the deployment, an audience, or a person. People change the values; they never change the app's rules. A rule may read a setting ("payments above the amount need an adult"), and a rule need not have one (fair-housing wording is simply on).

Settings are held by the platform that hosts the app, because the app has no server of its own (decision 1). The run runtime does not know about settings; a run sees only what its start record and tools give it.

A record that never closes (a warranty) is a kind of work with no states. Audiences are the people model's (aakshintala/fiber#5739), not an app's part.

Rejected: a setting as a parameter of a permission rule. It keeps four parts and one place for every limit, but values that limit nothing (quiet hours, the heating range, the factory's model choices) would have no home.

### 3. A deployment is a group of people; a person spans deployments

A deployment is a group of people and the data they share: a household, a business. It runs several apps when the same people use them. When the people differ, the deployment differs: a realtor's business (him, co-workers, strangers, perhaps owned by a brokerage) and his household (him, his wife, later children) are two deployments.

A person may belong to several deployments. The client signs in to each and may show them together, one inbox labelled by where each item came from; the data stays apart.

Context crosses deployments only through a share a person makes, narrow and named: his business deployment shares his calendar's busy times with his household, and nothing else. A share uses the same mechanism as two owners' deployments dealing with each other (`working/two-owners.md`), so that mechanism is a dependency of this chapter as well as coordination's. An agent that finds a gap asks for the share; the person's yes creates it.

Rejected: an app per deployment (the boundary is who is in it, not the feature set), and one deployment for all of a person's apps (his wife would sit in his business's store, and a brokerage could not own its part).

Owed: compliance. A business deployment shown on a personal phone beside a household's will need policy over how the client holds its data: remote wipe of its part, no copying across, retention, and the right to refuse the combined view. Mobile work profiles and managed-app policies are the model. Not specified for v0.0.2; it is a gate before any business use (reach, people, packaging).
