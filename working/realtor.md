# Design on paper: a realtor's front desk

Status: a paper exercise for fiber #5738, "What an app is". Nothing here is built. It is the third paper app, beside the Work OS (yard `docs/design/workos.md`) and the family assistant (`family-assistant.md`). Those two serve people who know each other. This one serves strangers, and its owner is not technical. Every place it needs something the platform does not give is in "Gaps" at the end, with the chapter it lands in.

## 1. Who it serves

- R, a solo residential realtor. R sells and buys homes for clients in one town. R is good with people and not technical. Today R uses the Claude and ChatGPT desktop apps to draft emails and listing text, and nothing more. R will not edit a settings file, read a log or restart a service.
- H, the helper: a technical friend who sets the app up and supports R from a distance. H is not part of the business. H may change settings and fix things, but may not read client conversations or documents unless R grants it for a stated reason and time.
- Leads: strangers who write in from R's website form, from listing sites, by text or by calling R's number. A lead has no account. Most will never become clients. Some are spam, scams or bots.
- Clients: leads who sign with R, as buyers or sellers. A client may be one person or a couple. A client sees their own matters and nothing of anyone else's.
- Others R deals with: the other side's agent, a lender, an inspector, a title company. They are reached by email or text. They have no account either.

Audiences that follow from this:

| Audience | Who | Holds |
|---|---|---|
| R alone | R | All leads, all clients, R's notes, prices R is thinking about, commission |
| One client | R, that client (both people of a couple) | Their search or sale, their showings, their documents, their deadlines |
| One lead | R, that lead | The conversation so far, nothing else |
| Public | Anyone | Listings as published, R's open-house times |
| Setup | R, H | Settings, connectors, costs, errors. No client content |

The Setup audience is new: a person who administers the app without being in the audiences that hold its data.

## 2. What it does, by example

- At 22:40 someone fills in the form on a listing: "Is 14 Elm still available? Can we see it Saturday?" The front desk answers within a minute: yes it is available, here are two Saturday slots from R's calendar, and three questions (pre-approved for a mortgage? buying with someone? working with another agent?). The lead picks 10:30. The showing is booked on R's calendar as tentative, and R gets one line in the morning digest: "New lead for 14 Elm, showing Sat 10:30, pre-approved, no agent."
- A text arrives from an unknown number: "Hi, what's the lowest the seller will take on 14 Elm?" The front desk does not answer the price question. It says R will reply personally, and puts a card in R's inbox with the question and the lead's history. Anything about price, offers or negotiation goes to R.
- A lead asks, "Is this a safe neighbourhood? Are there many families?" Fair housing rules forbid steering by who lives somewhere. The front desk answers with what it may say: it points to public crime maps and school ratings and says R cannot characterise a neighbourhood's people. This answer is fixed by a content rule, not left to the model's judgement.
- A seller's lawyer emails a draft contract. The front desk reads it, makes a one-page summary for R (price, contingencies, dates), and adds the deadlines to R's calendar: inspection by the 12th, financing by the 20th. It does not tell the client what the clauses mean. If the client asks, the answer is "R will go through it with you", and R gets the card.
- R walks through a new listing and sends 40 phone photos and a two-minute voice note: "three bed, new roof 2023, the kitchen is the selling point, the basement smells a bit, don't mention that." The front desk sorts the photos, picks a cover shot, writes a listing description in R's voice, checks it against the fair housing rules, and makes two virtually staged images of the empty living room, each marked "virtually staged". R gets a card to approve the text and images before anything is published.
- A lead who saw a house three weeks ago has gone quiet. The follow-up schedule sends a short, personal-sounding note on day 3, day 10 and day 21, then stops. Any reply wakes the front desk. If the lead says "we bought elsewhere", the lead is closed.
- 300 form submissions arrive in an hour from the same few addresses, all with links. The front desk treats them as spam, answers none, and spends nothing on a large model to decide that: a small fast model and a rate limit do it. R sees one line: "Blocked 300 spam submissions."
- A missed call goes to voicemail. The voicemail is transcribed, the caller's question is answered by text if it is a simple one ("what time is the open house?"), and R gets the rest.
- H gets a message: "the calendar stopped working." H opens the Setup screen, sees that the calendar connector's sign-in expired, and sends R a link to sign in again. H never sees which showings were on it.

## 3. The app in four parts

### 3.1 Kinds of work

| Kind | States | Done when | Audience |
|---|---|---|---|
| Lead | new, answered, qualified, showing booked, gone quiet, became a client, closed | It becomes a client, or is closed (no reply after the schedule, bought elsewhere, spam) | One lead |
| Showing | proposed, booked, confirmed, done, cancelled | It happens and R adds a note, or it is cancelled | One client or one lead |
| Listing | draft, approved, published, under offer, sold, withdrawn | It is sold or withdrawn | Public once published; R alone while a draft |
| Transaction (a sale or a purchase under contract) | under contract, inspection, financing, closing, closed, fell through | It closes or falls through | One client |
| Deadline | upcoming, due, met, missed | R marks it met, or it passes | One client |
| Document (contract, disclosure, inspection report) | received, summarised | Never: it is kept | One client |

### 3.2 Connectors

| Connector | Brings in | Does |
|---|---|---|
| Website form | A stranger's message and contact details | Nothing outbound |
| Listing sites (inquiry email or feed) | Inquiries on R's listings | Nothing outbound |
| Text (R's business number) | Texts from anyone | Send texts (to leads, behind the content rules) |
| Phone | Missed calls and voicemail audio | None at first. Later: answer calls with a voice model |
| Email (R's) | Messages from clients, lawyers, lenders | Draft; send to leads under the content rules; to anyone else behind R's approval |
| Calendar (R's) | R's free and busy times | Add tentative showings (standing may); confirm or move behind approval |
| Photos (R's phone) | Listing photos | Nothing outbound |
| The listing service (MLS) | Listing status | Publish and update a listing, behind R's approval |
| Image models | | Virtual staging, photo touch-up |

### 3.3 Roles

| Role | Serves | Standing duty | May decide alone | Asks R |
|---|---|---|---|---|
| Front desk | Leads | Answers every new inquiry, qualifies it, books showings, runs follow-ups | Answers within the content rules; tentative bookings; closing a lead as spam | Price, offers, anything legal, anything outside the rules |
| Listing writer | R | Turns photos and notes into listing text, images and flyers | Drafts | Publishing anything |
| Transaction keeper | Each client | Reads documents, summarises, tracks deadlines, reminds | Summaries for R, deadlines on R's calendar | Anything sent to a client about a document's meaning |
| Gatekeeper | The app | Spam and abuse filtering, rate limits, cost caps | Dropping spam; slowing a sender | Nothing: it reports a daily count |

### 3.4 Permission and content rules

| Action | Who approves | Rule |
|---|---|---|
| Reply to a lead | Standing may | Only within the content rules below. Price, offers, legal meaning and anything about who lives in a neighbourhood go to R |
| Book a showing | Standing may, as tentative | R confirms or moves it |
| Publish or change a listing | R | Text passes the fair housing check first; staged images are marked as staged |
| Send a client anything about a document | R | Always |
| Spend on one stranger | No one: a cap | The app stops spending model time on one sender after a set amount per day and hands the rest to R |
| H reads client content | R | A grant naming what, why and until when. It is logged and R can see it |

Content rules are a new kind of rule. They do not gate an action. They constrain what a reply may say: no legal advice, no statements about price or negotiation, no characterising who lives somewhere, required disclosures such as "virtually staged". Some are law (fair housing), some are R's choice. They must hold on every reply to a stranger, without R reading each one.

## 4. Screens

| Screen | For | Shows |
|---|---|---|
| Today | R | The morning digest: new leads, today's showings, deadlines this week, cards waiting |
| Inbox | R | Cards: a price question, a listing to approve, a client question about a contract |
| Leads | R | Every lead, its state, last contact, next follow-up |
| A client's page | R, and that client | Showings, documents with summaries, deadlines. The client reaches it by a link |
| Listing draft | R | Photos, text, staged images, side by side, with Approve |
| Setup | R, H | Connectors and their health, costs this month, spam counts, errors. No client content |
| Phone | R | Notifications for cards, and a way to reply by voice while driving |

## 5. A day

07:30. R opens Today on the phone: three new leads overnight, two showings booked, one card about a price question, one reminder that the inspection on Oak Street is due Friday.

08:10. R answers the price card by voice: "Tell them the seller's firm on price but flexible on closing date." The front desk turns it into a reply in R's voice, and because it came from R it may say it.

10:30. At a showing, R sends a voice note: "the Smiths loved it, they want to talk numbers tonight." The note goes to the Smiths' client thread. The front desk sets a reminder for 19:00.

14:00. R approves the listing draft for Maple Avenue from the phone, with one word changed.

22:40. A stranger fills in a form. The front desk answers and books. R is asleep and is not woken. It is in the morning digest.

## 6. Where it runs, and who pays

R will not run a server. The candidates, all within premise 6:

- On R's laptop. It must be awake and online for leads to be answered at 22:40. It isn't, often.
- On H's box at home. It is always on, but R's client data then lives in H's house, and H can read the disk.
- A hosted service. It is always on and someone else operates it. Premise 6 allows it and does not require it. No such service exists yet.
- A small cloud machine R pays for, set up by H. It is always on and R's own, but someone must keep it patched.

Who pays for the models. R pays for a ChatGPT subscription and a Claude subscription. They work differently:

- The ChatGPT subscription works through Fiber. Fiber signs in with R's ChatGPT/Codex credential, and the roles' runs are paid by it.
- The Claude subscription does not work through Fiber. Claude is reached as a harness that coordination starts: Claude Code, or Claude in the cloud (premise 4). A role that should run on Claude is started that way, not called from inside a Fiber run.

Where a role needs more than the subscriptions give, R needs a spend cap R understands ("at most 50 a month, then ask me").

## 7. It replaces the chat apps

The realtor app replaces R's Claude and ChatGPT desktop apps; it does not sit behind them. Those apps give R a blank box and no memory of his business. The realtor app knows his leads, listings, calendar and documents, and brings him what needs him instead of waiting to be asked.

So everything R does in a chat app today must work in the app's own screens: drafting an email, rewriting listing text, asking a one-off question with no lead or listing attached. A plain conversation with a role, about nothing in particular, is a first-class screen, not a fallback.

MCP is how the app gains abilities, not how R reaches it. Most connectors the agents find (section 8) are existing MCP servers: for a listing site, an e-signature service, a calendar. The app installs one as a connector, under its permission rules. Fiber's MCP client already exists (`premises.md`); serving MCP outward is not needed here.

## 8. The app grows its own connectors

R's business uses tools no one has planned for: a local listing site, a showing service, a particular e-signature product. The app does not wait for someone to write a connector. Its agents find and install one, or build one when none exists, through an interview with R:

- The front desk notices R keeps forwarding showing confirmations from a service the app cannot read. It asks R: "You use a showing service. Shall I connect to it so I can book showings there?"
- R says yes. The agent finds an existing connector, or builds one against the service's interface.
- R is shown what the new tool will read and do, in plain words, and approves it. Until then it does nothing.

This is a capability of the app: it grows its own connectors. It raises gaps 17 to 20.

## Gaps

Each line is a thing this app needs that the platform, as ADR 0012, `premises.md` and the chapter questions describe it, does not give. The chapter it lands in is in brackets.

1. People with no account who start the work: a stranger whose first message creates a lead, is answered by a role, and is identified only by a phone number or email address. (people, reach)
2. What a stranger may see: only their own conversation, never another lead's, never R's notes. An audience per stranger, created by their first message. (people)
3. Content rules that constrain what a reply may say, as distinct from permission rules that gate an action: no legal advice, no price talk, fair housing, required disclosures. They must hold without a person reading each reply. (app, run)
4. Abuse and spam control in front of the model: rate limits per sender, a small fast model to filter, and a cap on spend per stranger per day. (app, scale, model-kinds)
5. An administrator who is not in the data's audiences: H changes settings and fixes connectors but cannot read client content without a grant that names what, why and until when, which R can see. (people)
6. A non-technical owner: install, sign-in to connectors, renewal of expired sign-ins and every error has to be reachable by a person who will not read a log. Repairs happen through a remote helper. (packaging, reach)
7. An always-on home for a small business that does not run a server, with the client data kept where R, not H, controls it. (machines)
8. Paying for it across two subscriptions that reach the platform differently: the ChatGPT subscription signs in to Fiber, the Claude subscription only through a harness coordination starts. Which roles run on which, and a spend cap a non-technical owner can set and read for anything beyond them. (run, coordination)
9. Voice and photos in, images out: voice notes from R, voicemail transcription, 40 photos sorted and touched up, virtually staged images marked as staged, and later a voice model answering calls. (model-kinds)
10. Answering a phone call live with a voice model: a run that is a real-time audio conversation, not a turn-taking text exchange. (model-kinds, run)
11. A client's page reached by a link with no account, showing only that client's matters, that lasts the length of a transaction. (people, reach)
12. Follow-up schedules per lead that stop on a reply or on a set end: many small date wakes, each tied to one piece of work. (coordination)
13. R's answer turned into a reply in R's voice: who is the sender of record when a role sends words R dictated. (people, run)
14. Records kept for years for legal reasons (contracts, disclosures), with a retention rule, and deleted on a client's request where the law allows. (coordination, people)
15. Publishing to a public place (the listing service, R's website) behind one approval, and keeping it in step when the listing changes. (app)
16. The app is R's only AI front end, replacing his chat apps: a plain conversation with a role, attached to no lead or listing, is a first-class screen, and connectors found by agents are mostly existing MCP servers installed under the app's rules. (reach, app)
17. Who reviews and approves a tool an agent found or built, before it runs: the owner, the helper, or a check. (app, people)
18. How a found or built tool is versioned, packaged and updated, and how it is removed. (packaging)
19. What permission rules a new tool starts with: none until approved, then the narrowest that fits what the owner approved. (app)
20. How a non-technical owner can tell what a tool will do before approving it: what the tool will read and do, in plain words. (reach)
