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
