# The client: what a person opens

Spec issue: #76. Written by design.

## Question

**What is the program a person opens to use an app?** On the web, on a phone and in a terminal: what it shows, how an app's screens sit in it, and how it tells a person that something needs them.

The client is a part of Fiber, beside the runtime and the platform and not a layer of either (`app.md` decision 6). It uses the platform only through its API (`reach.md` decision 1), and it owns every screen (`reach.md` decision 2).

## Decisions

### 1. One generic client, and the factory is its first app

The client draws whatever apps a deployment has installed. The inbox, threads and asks are built into it, and each app adds its screens. A person with two apps in one deployment opens one program and has one inbox.

It is built in this order: first the inbox, threads and asks, which every app needs; then the factory's screens, as the first app's. Yard's console is where those screens start.

Why: the second app then costs only its screens, and the people model already gives a deployment one inbox (`people.md`, #5750).

Rejected: one complete app, the factory's console on the platform's API, with each later app bringing its own client. Nothing in it is designed on a guess and it ships sooner, but every app rebuilds the inbox, threads and asks, and a person with two apps has two inboxes.

### 2. The screen catalogue grows from use

The catalogue of parts an app's screens are made from holds only parts some app's screen uses. In v0.0.2 that app is the factory. A part another app needs is added when that app is built, not before.

Why: a catalogue designed for apps that do not exist yet is a guess, and a generic client designed in advance is the usual way such a client goes wrong.

Rejected: a catalogue designed up front from the four test apps (premise 8). It would be ready when the second app arrives, but three of the four exist only on paper, and their screens would be designed without anyone using them.

### 3. The client module ships push delivery

The platform decides who is told about what, and when (`reach.md` decision 4). The client module ships the push connector: a server-side process that runs in the deployment beside the platform, reads notices through the API, holds the phone app's push keys and sends to Apple's and Google's push services. The device only receives a notice and shows it; what a notice says and looks like on each device is the client's. A deployment that installs the client installs its push connector with it.

Why in the client module: a push key belongs to one published phone app, so the platform cannot hold it without being tied to one client. A second client ships its own connector with its own keys.

Changed 2026-12-10: the first wording, "the client delivers notifications", read as if the device delivers. It does not; the connector is server-side.

## Open

- What the client shows first, and how an app's screens sit beside the inbox and threads.
- The phone, the web and the terminal: one program or three, and whether they share one screen format.
- How Fiber's existing TUI and its extension-owned views and overlays (#4833, #5637) relate to the client.
- Showing several deployments together, labelled by where each item came from (`app.md` decision 3), and the compliance limits on it.
- A deployment that does not hold the phone app's push keys, because someone else runs it, reaches devices through a push gateway run by the app's publisher: each deployment sends notices to the gateway, which holds the keys (the Matrix model; Signal and ntfy do the same). Whether Fiber runs one, which is a hosted service with its own cost, is decided when a second party self-hosts with the published phone app. Until then the keys sit in the one deployment.
- The toolkit the client is built with.
