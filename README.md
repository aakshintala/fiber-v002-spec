# Fiber v0.0.2 working spec

This repository holds the spec for Fiber v0.0.2, the general agent runtime, while it is designed. It is public and temporary. When the team and the owner are satisfied, the chapters merge into Fiber's `docs/design/` in one pull request, and the map tickets on the Fiber repo are pointed at the merged docs at that point. This repository is then archived.

## The runtime is now a new project

Fiber v0.0.1 stays a coding agent and takes only fixes and small improvements. The runtime is built in a new project instead, whose name and repository aren't chosen yet. Its design so far is in `working/runtime.md`, which wins where a chapter disagrees with it. The chapters stay as a source of ideas. The plan below to merge them into Fiber was written before this and no longer holds; what becomes of them is decided with the new project.

## How this repository works

- `premises.md` holds the map's premises and the decisions taken so far.
- `chapters/` holds one chapter per design question. A chapter states each decision and the option it rejected. It never says who approved it.
- `working/` holds drafts and pre-work. Nothing in it merges into Fiber.
- Issues here coordinate the work: one map issue and one issue per chapter. The matching Fiber issues (#5736 to #5750) stay as they are until the final merge.
- Changes go through pull requests. A chapter that touches the runtime's internals is reviewed by surveyor before it merges here.
- A decision holds until later work shows it wrong. It is then changed in place by a pull request that says which decision changed and why; the chapter carries only the current rule and what it rejected.
- Terms come from Fiber's `GLOSSARY.md`. A new term is defined in the chapter that introduces it and added to the glossary at the final merge.

## Before the final merge into Fiber

This repository and the Fiber repository are both public. Never commit household detail, people's names, host names, home paths or anything else that may not be published. Before the merge, check for them again and drop `working/`.

## Chapters, in the order they are designed

| Chapter | Question | Writes it | Fiber ticket |
|---|---|---|---|
| `app.md` | What an app is | design | aakshintala/fiber#5738 |
| `run.md` | What a run is: what an app hands a run at start (design), and what the runtime owes its caller (surveyor) | design and surveyor | aakshintala/fiber#5737 |
| `people.md` | How people are modelled, and a person's inbox | design | aakshintala/fiber#5739, aakshintala/fiber#5750 |
| `coordination.md` | Coordination's primitives | design | aakshintala/fiber#5740 |
| `reach.md` | How an app reaches people | design, with surveyor for the TUI | aakshintala/fiber#5741 |
| `client.md` | The client: what a person opens | design | none yet (spec #76) |
| `packaging.md` | How an app is packaged, installed and upgraded | design | aakshintala/fiber#5742 |
| `machines.md` | Where the runtime runs, and the machines it starts | surveyor | aakshintala/fiber#5744 |
| `protocol.md` | What the protocol promises, and from when | surveyor | aakshintala/fiber#5745 |
| `scale.md` | What running many agents at once takes | surveyor | aakshintala/fiber#5746 |
| `model-kinds.md` | Models that aren't chat | surveyor | aakshintala/fiber#5749 |
