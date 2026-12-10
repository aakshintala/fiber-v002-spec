# How an app reaches people: one shared console or one per app

Fiber ticket: aakshintala/fiber#5741. Written by design.

## Question


**How does an app reach people?** One console and phone app shared by every app, with each app adding its asks and screens, or one per app. The answer covers Fiber's TUI too: extension-owned views and overlays (#4833, #5637) are the same seam.

## Decisions

### 1. Fiber ends at its API, and the client is a separate module on top of it

The client is the program a person opens: on the web, on a phone, in a terminal. It is a module of its own that uses Fiber only through the API. It has no private route: a call the client needs is added to the API first, where any other client can use it too.

The client lives in Fiber's repository in v0.0.2, released with it. One repository means an API change and its client change land together, with no compatibility matrix to keep. It becomes its own project when that buys something concrete: faster or cheaper CI, a second client, or a release pace of its own. Because the client already uses only the API, the split is a move of files.

How the build holds the client to the API is Fiber's build design (surveyor).

Why: the line between the platform and what is built on it is expensive to move later, and the repository count is cheap. A client that grew up on internals could be separated only by redesigning the API under a working product.

Rejected: two projects from the first day. It forces the API to be versioned and documented early and makes the two separate bets, but it adds a second release and a compatibility promise before anyone outside needs them. Rejected: the client as part of the platform layer, free to use internals. Simplest to build, and it leaves no API a second client or an app's own front end could stand on.

### 2. Fiber defines what is said, as data; the client defines every screen

Fiber is an agent framework with a coordination platform. It defines what runs and people say to each other: runs, threads, posts, the inbox, rules, and the ask a run makes of a person with its answer. Each is data in the API. Fiber defines nothing about how any of it looks.

An ask is the request a run makes of a person. It is Fiber's because a run stops on it and resumes on its answer, and the permission check reads that answer. Fiber fixes its kind (a question, an approval, a permission, a sign-in), its fields and options, who may answer, when it expires, and the answer's shape. MCP defines its elicitation the same way, a schema and no appearance, and an ask is carried to an MCP tool as an elicitation where one applies. The word is "ask", not "card": a card is one way a client may draw it.

Screens are the client's. The catalogue of parts a screen is made from, its sandboxed escape hatch (`app.md` decision 4), and how an ask is drawn all belong to the client module. So an app has two halves: what Fiber hosts (kinds of work, roles, rules, connectors, settings, data) and its screens, written for a client.

Consequences:
- An app's screens are tied to the client they were written for. Whether the web, phone and terminal programs share one screen format is the client's decision.
- A client that draws an ask misleadingly cannot make it pass: the platform checks every answer against who may give it. It can only present it badly.
- "Agent app framework" names Fiber and the client together, not Fiber.

Rejected: the screen and request formats both on Fiber's side, as HTML is to browsers, so any client could draw any app. It solves for several clients, which nothing in v0.0.2 has, and it puts a user interface format inside an agent framework.

## Open

- Whether the client is generic, drawing any app installed in a deployment, or one complete app with its own interface.
- What the client shows first: the inbox (`people.md`, #5750), and how an app's screens sit beside it.
- How people outside a deployment are reached (channels through connectors).
