# Models that aren't chat: image, video, audio, embedding, decision

Fiber ticket: aakshintala/fiber#5749. Written by surveyor.

## Question


**How does the runtime support models that aren't chat models?** That means image, video, audio (speech in and out, realtime), embedding, and small fast decision models.

Decide:
- how the catalog names a model's kind: ADR 0012 recommends a `kind` field, with chat by default
- how a run, a tool or an extension calls a non-chat model, such as `host.decide` and its peers
- how inputs and outputs that aren't text travel in the log and the protocol
- what providers must declare, given that providers stay extensions (ADR 0007)

Fiber's model routing (`docs/model-routing.md`) and its catalog are the starting point.

## Decisions

None yet.
