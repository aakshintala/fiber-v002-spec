# How an app is packaged, installed and upgraded

Fiber ticket: aakshintala/fiber#5742. Written by design.

## Question


**How is an app packaged, installed, upgraded and removed?** What a package holds: extensions, roles and prompts, kinds of work, screens, permission rules. Also: how it's versioned against the runtime and its protocol, and how the coding agent becomes the first package (premise 3). Fiber's existing extension packages (`docs/extensions.md`, "Packages") are the starting point.

## Decisions

None yet.

## Input to discuss

Not decisions. Ideas from `research/harness-plugins-2026-12.md`, the composability paper (arXiv:2608.25512), for whoever writes this chapter's decisions.

### A0. An install writes only into the app's own space

Before inverses, containment. Fiber's extensions already remove cleanly without inverse records: everything an extension writes lives in its own directory and state keys, so `fiber extension remove` deletes that space, and any dependency nothing else uses, and it works even when the install record is damaged. Applied to apps, an install writes only into the app's namespace: its package directory, its keys, and rules, screens and connectors tagged with its package id. Removal deletes the namespace, and an upgrade stages the new namespace and swaps it in, so it applies whole or not at all.

- For: the platform can check containment, which it cannot do for an inverse. It is what Fiber's extensions already do.
- Against: some changes must land outside the namespace: a person's grants, or a shared store's schema.
- To settle: the list of changes allowed outside the namespace, which should be short. Only those need A's inverse records.

### A. For changes outside the app's space, an install records how to undo each one

Each change an app's install makes is recorded with its inverse: a rule added, a setting set, a screen registered, a connector process started, a grant made. Removal runs the inverses in reverse order, so it is complete by construction. An upgrade becomes "remove the old version's changes, apply the new one's" inside one transaction, so it applies whole or not at all.

- For: removal is the question this chapter has no answer to yet, and most of what an app adds is a record the platform writes, so it can also unwrite it.
- Against: what an app's runs already did outside the platform (a sent message, a payment) cannot be undone, and the paper admits the runtime cannot check that an inverse really undoes its change.
- To settle: what removal promises about acts that left the system, and whether the log's record of them is enough.

### B. Names carry the package, and needs are declared

Every action, tool and connector id is namespaced by its package. An app declares what it needs (a shared store, a model kind, another package's connector). The platform holds an app until its needs are met, rather than failing it, and refuses at install a set of packages whose needs form a cycle.

- For: names linked without a namespace collide and drift (the paper, section 6.6). Doing this before packages exist costs almost nothing; afterwards it is a migration.
- Against: `app.md`, decision 7 already has apps ask for access. Declared needs are a second list, and the two must agree.
- Already in Fiber: extensions declare semver dependencies today. Needs that cannot both be met stop the install with `version_conflict`, naming both, and an unused dependency goes when its last dependent is removed.
- Leaning: one declaration, not two. An access request is a declared need on a shared resource: a person reviews it the first time, and the platform checks it every time.
- To settle: what a person sees when an app is held.
