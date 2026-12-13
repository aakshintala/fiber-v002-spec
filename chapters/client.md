# The client: what a person opens

Spec issue: #76. Written by design.

## Question

**What is the program a person opens to use an app?** On the web, on a phone and in a terminal: what Fiber gives an app to build it from, and how it tells a person that something needs them.

The client is a part of Fiber, beside the runtime and the platform and not a layer of either (`app.md` decision 6). It uses the platform only through its API (`reach.md` decision 1), and screens are its side of the line (`reach.md` decision 2).

## Decisions

### 1. The client is a kit, and each app builds its own program from it

Fiber's client is a kit: the parts every app's client needs. Signing in to a deployment, the inbox, threads and the reply box, asks and how they are answered, notification settings and push, and the parts and theme screens are made from. Each app builds its own client program from the kit and adds its own screens. An app chooses its own first screen, layout and navigation.

There are two reference apps. Yard, the factory, is built first; its console is where its screens start. The second is a personal assistant for a household. The apps designed on paper (premise 8) are further tests of the kit.

Why: the two apps have very different requirements, and a program that had to hold both would fit neither. What they share is the inbox, threads and asks, and the kit is exactly that.

Rejected: one generic client that draws every installed app, each app a section of it. A person would open one program and have one inbox, but every app's navigation and first screen would be bent to one frame. Rejected: each app writes its whole client. Nothing is designed on a guess, but every app rebuilds the inbox, threads and asks, and they drift apart.

### 2. The kit grows from use

The kit gains a part when both reference apps need it, or when one needs it and an app designed on paper plainly will. A part only one app needs stays in that app.

Why: a kit designed for apps that do not exist yet is a guess.

Rejected: a kit designed up front from the four test apps (premise 8). Three of the four exist only on paper, and their parts would be designed without anyone using them.

### 3. Each app's client ships its push delivery

The platform decides who is told about what, and when (`reach.md` decision 4). The kit holds the push connector: a server-side process that runs in the deployment beside the platform, reads notices through the API, holds a phone app's push keys and sends to Apple's and Google's push services. The device only receives a notice and shows it; what a notice says and looks like on each device is the client's. Each app's client is its own published phone app with its own keys, so each ships the connector with its keys, and a deployment that installs the app installs that connector with it.

Why with the client and not the platform: a push key belongs to one published phone app, so the platform cannot hold it without being tied to one client.

Rejected: the platform delivers push itself, holding the push keys (`reach.md` decision 4). Delivery code and the phone app's keys would sit inside the platform.

## Open

- One program that every person installs, in which an app is not a build but screens described as data, written and changed by a person or their agent. It would be a third program built from the kit, whose parts are what such a screen is composed from. It fits a product where agents do the work, needs one install and one set of push keys, and makes a small app cost almost nothing. It needs a screen format rich enough for the factory's pages and simple enough for an agent to write correctly, and an answer to a generated screen that misleads. It is revisited once both reference apps run, because their screens are the evidence the format would be designed from. Until then, a kit part is kept describable as data where that costs nothing.
- How an app changes a kit part: whether an app takes the kit's inbox as it is or reshapes it.
- The phone, the web and the terminal: one program or three per app, and whether they share one screen format.
- How Fiber's existing TUI and its extension-owned views and overlays (#4833, #5637) relate to the kit.
- Showing several deployments together, labelled by where each item came from (`app.md` decision 3), and the compliance limits on it. With a program per app, nothing holds two apps' inboxes together: either a person opens each app, or the kit's inbox also runs on its own.
- A deployment that does not hold the phone app's push keys, because someone else runs it, reaches devices through a push gateway run by the app's publisher: each deployment sends notices to the gateway, which holds the keys (the Matrix model; Signal and ntfy do the same). Whether Fiber runs one, which is a hosted service with its own cost, is decided when a second party self-hosts with the published phone app. Until then the keys sit in the one deployment.
- The toolkit the client is built with.
