# How an app reaches people: one shared console or one per app

Fiber ticket: aakshintala/fiber#5741. Written by design.

## Question


**How does an app reach people?** One console and phone app shared by every app, with each app adding its asks and screens, or one per app. The answer covers Fiber's TUI too: extension-owned views and overlays (#4833, #5637) are the same seam.

## Decisions

### 1. The platform ends at its API, and the client is a module of Fiber on top of it

The client is the program a person opens: on the web, on a phone, in a terminal. It is a part of Fiber, a module of its own that uses the platform only through the API. It has no private route: a call the client needs is added to the API first, where any other client can use it too.

The client kit lives in Fiber's repository in v0.0.2, released with it (`client.md` decision 1). One repository means an API change and the kit's change land together. Each app's client program is built from the kit and lives with its app. The kit becomes its own project when that buys something concrete: faster or cheaper CI, or a release pace of its own. Because the kit already uses only the API, the split is a move of files.

How the build holds the client to the API is Fiber's build design (surveyor).

Why: the line between the platform and what is built on it is expensive to move later, and the repository count is cheap. A client that grew up on internals could be separated only by redesigning the API under a working product.

Rejected: two projects from the first day. It forces the API to be versioned and documented early and makes the two separate bets, but it adds a second release and a compatibility promise before anyone outside needs them. Rejected: the client as part of the platform layer, free to use internals. Simplest to build, and it leaves no API a second client or an app's own front end could stand on.

### 2. The platform defines what is said, as data; the client defines every screen

The platform defines what runs and people say to each other: runs, threads, posts, the inbox, rules, and the ask a run makes of a person with its answer. Each is data in the API. The platform defines nothing about how any of it looks.

An ask is the request a run makes of a person. It is the platform's because a run stops on it and resumes on its answer, and the permission check reads that answer. The platform fixes its kind (a question, an approval, a permission, a sign-in), its fields and options, who may answer, when it expires, and the answer's shape. MCP defines its elicitation the same way, a schema and no appearance, and an ask is carried to an MCP tool as an elicitation where one applies. The word is "ask", not "card": a card is one way a client may draw it.

Screens are the client's (`client.md`). The parts a screen is made from and how an ask is drawn belong to the client module. So an app has two halves: what the platform hosts (kinds of work, roles, rules, connectors, settings, data) and its screens, which are in its own client program, built from the client kit (`client.md` decision 1).

Consequences:
- An app's screens live in that app's client. Whether the web, phone and terminal programs share one screen format is the client's decision.
- A client that draws an ask misleadingly cannot make it pass: the platform checks every answer against who may give it. It can only present it badly.
- Fiber is the runtime, the platform and the client. An app is built on the platform, and its client is built from the client kit.

Rejected: the screen and ask formats both on the platform's side, as HTML is to browsers, so any client could draw any app. v0.0.2 does not need that, because each app's client draws its own screens (`client.md` decision 1), and it puts a user interface format inside the platform.

### 3. People outside a deployment are reached through connectors

A person with no account in the deployment, such as a realtor's lead or client, is reached on a channel they already use: email, SMS or a chat service. A connector sends on that channel and carries a reply back in as a post, under the same rules as any post. Who such a person is, as a contact, is `people.md` decision 8.

A portal for outsiders, a web page a realtor's clients sign in to, is a program a developer may build on the platform's API. It is outside Fiber.

Rejected: outsiders get accounts and use the client. Every lead would need a sign-up before a first reply, which is the step that loses them.

### 4. The platform decides who is told; connectors deliver

When something needs a person (an ask addressed to them, a thread waiting on them, a reminder), the platform decides whether, when and how urgently they are told. It applies the person's settings: quiet hours, urgency, a reminder when an ask goes unanswered, and moving to another channel after a time. It records each notice and what became of its delivery. A notice carries only what the person may see.

Delivery is done by connectors. Push to the person's devices is a server-side connector the client module ships (`client.md` decision 3); email, SMS and chat are connectors of their own, the ones decision 3 uses. With no delivery installed, a notice still waits in the person's inbox.

Why: the rules about telling a person hold once, whatever the channel, and no delivery code or device key is in the platform.

Rejected: the platform publishes events and each client decides what to notify. It keeps delivery out of the platform entirely, but a closed client notifies no one, so each client needs its own server, and quiet hours and reminders are rebuilt per client and do not apply to email or SMS. Rejected: the platform delivers itself, holding push keys and email senders. One place for everything, but delivery code and the phone app's keys sit inside the platform.

## Open

- The client's own questions, from what it shows first to the toolkit, are in `client.md`.
