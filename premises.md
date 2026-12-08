# Premises and decisions so far

Copied from the Fiber map, #5736, when this repository started. Kept here from now on.

## Premises


1. **The primitives are the same for every app:** runs, supervision, coordination and machines. An app adds its four parts (kinds of work, connectors, roles, permission rules) and its screens. Everything else is the platform.
2. **Coordination is proven in yard first,** then taken into Fiber. Yard stays its own app in its own repository.
3. **The coding agent becomes a package on the runtime,** not its core.
4. **No harness is fixed.** Coordination may still start Claude Code where a subscription pays for it. Fiber doesn't start other harnesses.
5. **The primitives are designed so they can reach an organisation** (thousands of people and agents, teams, tenancy), and built and proven at family and factory size.
6. **Fiber sends nothing anywhere the person didn't configure** (ADR 0010). An organisation's observability is an extension it installs. The runtime runs on machines you own, on a host you pick, or as a hosted service, and none of these is required.
7. **v0.0.1 ships first, unchanged.**
8. **Fiber is a framework, tested against four real apps:**
   - Yard;
   - a personal assistant for a household of two adults;
   - a business assistant for a non-technical solo realtor, whose leads and clients have no account;
   - a team at work: several colleagues and their agents in one deployment, working in shared threads, with mandates owned by the team. The shape is a chat app with agents as co-workers, the shape of Yard's console, rather than an editor with an agent beside it.

   A decision none of the four needs is deferred. If the four apps can be built on Fiber, the framework is general. Children are not among the four. Where a decision yields a primitive children need, the primitive stays, and work specific to children is sequenced after the four. Hosting other authors' apps is deferred (app.md decision 9).

9. **Every decision passes the bitter-lesson test** (`research/bitter-lesson-audit.md`). Ask of each mechanism: would we still want it if models were much better tomorrow?
   1. If it says who may act, for whom, with whose money, on whose data or with what consent, or if it records what happened, it is a boundary. Fiber holds it, whatever a model says, and fails closed.
   2. If it says how to do the work, or guesses what a model will get wrong, it is a default. It ships as a setting, preset or policy that a person or an app can replace, and leaves room for a model's judgement without a change to Fiber.
   3. A model may make the system more careful on its own judgement. Only a recorded act by someone with the authority makes it less careful.
   4. A fixed list is allowed only where a person must read it. The judgement inside each entry may be a model's, and is logged.

## Notes
## Decisions so far

- [Which open agent protocols the runtime speaks: A2A, AP2, UCP, MCP](https://github.com/aakshintala/fiber/issues/5748): keep the MCP client, and later serve MCP for coordination only. A2A later, as a server adapter in front of the hub, so the hub's run states stay a superset of A2A's task states. AP2 and UCP never go in core: at most they are app connectors, with signing kept outside the run.
- [What Google's ax and agent-substrate do, and what Fiber should take from them](https://github.com/aakshintala/fiber/issues/5747): neither has a model loop; Fiber is that part. Take: a cheap always-on presence with runs that exit when idle and resume from the log, credentials injected outside the run, one start record fixed when the run begins, workspace setup with wider rights than the run, a scope key everywhere, and a protocol versioned now but promised late. Leave: Kubernetes as the floor, memory snapshots as state, an OCI image as the app package.
- [microVM options for isolating a run on macOS and Linux](https://github.com/aakshintala/fiber/issues/5743): libkrun is the lead (one code path on macOS HVF and Linux KVM, virtio-fs, a Rust crate). Virtualization.framework is the Mac fallback, and Cloud Hypervisor or Firecracker the Linux alternatives. Every figure is vendor-claimed, and cloud hosts need `/dev/kvm` (nested virtualisation is limited).

## Not yet specified

- How coordination moves from yard into Fiber: which parts move as they are and which are rewritten. This waits on the coordination primitives and on yard settling.
- Billing and spend across many people and agents, for a hosted service or an organisation.
- Observability extensions: what an organisation's collector receives, and the schema.
- How a role's state survives a machine move, from Mac to box to cloud.
- The README line and Fiber's name for itself.

## Out of scope

- Running a hosted Fiber service as a business. That's a later effort. This map designs nothing that rules it out.

