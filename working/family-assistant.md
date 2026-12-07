# Design on paper: a family assistant on the runtime

Status: a paper exercise for fiber #5738, "What an app is". Nothing here is built. It is the second paper app, beside the Work OS (yard `docs/design/workos.md`). The Work OS section 6a sketched a shared household case in one table. This takes that case all the way through, with the people the Work OS did not have: a child, a guest, and two adults who must both approve some things. Every place it needs something the platform does not give is in "Gaps" at the end, with the map ticket it lands in.

## 1. Who it serves

- Two adults, A and B, who run the household together. Either may answer most things. Some things need both.
- A child, C, aged 12. C may ask the assistant for help and may be given chores. C may not spend money or see the adults' money and private matters.
- Guests: a grandparent staying for a week, a babysitter for an evening. A guest sees the house notes and what concerns them, for a set time, and nothing else.

Audiences that follow from this (an audience is the set of people who may see a subject):

| Audience | Who | Holds |
|---|---|---|
| A alone | A | A's own mail and calendar, A's private plans (B's birthday) |
| B alone | B | The same for B |
| Adults | A, B | Money, bills, contracts, the child's school matters that the adults discuss |
| Household | A, B, C | The family calendar, chores, the shopping list, trips |
| C alone | C | C's homework help, C's own reminders. The adults may see it (a parent's right), C is told so |
| Guest g | A, B, g | House notes, the babysitting evening, the guest's stay |

Two things here are new beyond ADR 0012's three audiences for two people. Audiences nest: Household holds Adults' people and more. And one audience, C alone, is visible to people outside it by a stated rule.

## 2. What it does, by example

- An insurance renewal arrives in B's mail, addressed to both. The bookkeeper makes a Bill for Adults, finds two quotes, and posts a card: "Renew at 612, or switch to the other at 540". Either adult may answer. A answers first; B sees the answer in the thread and the card leaves B's inbox.
- The renewal is 1,250. The household's rule says a payment above 1,000 needs both. After A's yes the card stays in B's inbox, marked "A said yes". The payment runs only after B's yes. If B says no, it does not run, and A is told.
- The water bill is 40% above its usual amount. The bookkeeper does not pay it, even though it is below the threshold, and posts a card to either adult with last year's bills beside it.
- C asks the assistant to buy a game for 25. C cannot spend. The request becomes a card to either adult, "C asks to buy this", and if approved the purchase is made on the adult's account and recorded as the adult's act, at C's request.
- Every Sunday the keeper posts a digest for Household: next week's calendar, chores, bills due. It needs no answer. It leaves each person's inbox when they open it.
- The school newsletter arrives in A's mail. The keeper summarises it for Adults and adds the two dates in it to the family calendar. Adding a date to the shared calendar is a standing "may" the adults gave.
- A plans B's birthday with the planner. That thread, its work and what the planner remembers of it are in "A alone". When the planner books the restaurant it uses A's account, and the booking must not appear on the shared calendar.
- The babysitter gets a link on Friday at 17:00 that opens the guest page: the house notes, C's bedtime, the adults' phone numbers. It stops working on Saturday at 02:00. The babysitter has no account.
- The boiler warranty is kept as a record. When the boiler fails in March, the keeper finds it and posts it in the repair thread.

Much of what comes in is not typed text:

- C photographs a crumpled school letter and sends it. The concierge reads the photo, finds a trip on the 14th with a 12 payment and a form to sign, and files it as a Bill and a Reminder for Adults. C sees "sent to your parents".
- A photographs a receipt at the hardware shop. A small fast model decides first whether it is worth keeping: a 3 coffee receipt is dropped, a 400 drill receipt is filed as a Record with its warranty date. The large model never sees the coffee receipt.
- B sends a screenshot of a group chat: "Swim gala moved to Saturday 9:00". The scheduler reads it, moves the event on the shared calendar under its standing may, and tells B.
- A sends a voice note while walking: "remind me to call the dentist, and add oat milk to the list." It is transcribed and split into a Reminder for A alone and a line on the Household list.
- A is driving. A asks aloud, "what's on tonight?" The answer is spoken: "C has swimming at 18:00, B is picking up." No card is shown while the car is moving. A card that needs a yes is held until A stops, unless A answers by voice and the rule allows a spoken answer.
- Every message that arrives passes a small fast model first: is it urgent (the school nurse), routine (a newsletter) or noise (a sale). Urgent wakes a role at once and notifies a person. Routine waits for the next batch. Noise is filed with no model call beyond the first.
- For C's birthday, the planner makes three invitation designs with an image model. A picks one. C's photo is not sent to the image model unless an adult says yes.

## 3. The app in four parts

### 3.1 Kinds of work

| Kind | States | Done when | Audience |
|---|---|---|---|
| Bill | new, quoted, chosen, approved, paid, filed | It is paid and its receipt is filed, or an adult closes it | Adults |
| Purchase | asked, approved, bought, arrived | It arrives, or an adult closes it | Whoever asked, plus the approvers |
| Booking (repair, appointment, restaurant) | wanted, proposed, booked, done | The visit happens and a follow-up is posted | The person it is for, or Household |
| Plan (a trip, a birthday) | open, booked, done | Its date passes and every booking in it is done | Set when made, often one person |
| Chore | assigned, done, checked | An adult checks it | Household |
| Reminder | set, due, done | Its person marks it done | Its person |
| Record (warranty, policy, passport expiry) | (none) | Never: it is kept | Set when made |

A Record has no states and no check. The Work OS had no such kind. It is data the roles find and quote, with dates that may wake a role ("the passport expires in 90 days").

### 3.2 Connectors

| Connector | Whose | Brings in | Does |
|---|---|---|---|
| Mail | A's, B's, each separately | A message to that person | Draft, send (behind approval), label |
| Calendar | A's, B's, and the shared one | Events, changes, invitations | Add to the shared one (standing may); others behind approval |
| Bank and cards | The joint account; each person's own card | Balances, a bill's amount, a payment's result | Pay (behind approval, signed outside the run) |
| Shops | The joint account | Order status, delivery | Order (behind approval) |
| School portal | Adults | Newsletters, dates, reports | Read only |
| Messages to tradespeople | The adult acting | A reply from a plumber | Send (behind approval) |
| Home (lights, heating) | Household | Device state | Set heating (standing may within a range) |
| Phone (each person's) | Each person | Voice notes, photos, screenshots, spoken questions | Speak an answer; notify |
| Car (through the phone) | The driver | Spoken questions; whether the car is moving | Speak an answer, never show a card while moving |

Each connector knows whose account it reads and acts with. A payment is signed outside the run: the run proposes, the person approves, the platform or the bank's own flow signs (fiber #5748).

### 3.3 Roles

| Role | Serves | Standing duty | May decide alone | Asks |
|---|---|---|---|---|
| Concierge | Everyone | Reads what comes in, files it as work in the right audience, answers simple questions | Filing; the audience of a new piece of work when the sender makes it plain | The audience when it is not plain: "Is this for both of you?" |
| Bookkeeper | Adults | Bills, renewals, payments, receipts | Filing receipts; quotes | Every payment; any bill outside its usual range |
| Scheduler | Household, and each person | The calendars, bookings, conflicts | Adding to the shared calendar from a trusted source | Any booking; anything on one person's own calendar |
| Planner | The person who asks | Trips, events, surprises | Research and drafts | Every booking and every send |
| Keeper | Household | Records, reminders, the Sunday digest, chores | Reminders, the digest | Dropping a reminder someone set |
| Helper | C | Homework help, C's reminders, C's asks | Help and explanations | Anything that spends or sends: it becomes an adult's card |

A role runs once per audience it works in. The bookkeeper that read Adults' bank statement cannot post in Household.

### 3.3a Models it uses

| Model kind | Used for | Who calls it |
|---|---|---|
| Small fast decision model | Is this urgent, routine or noise; is this receipt worth keeping; which audience is this for, when it is plain | The concierge, on every arrival, before any large model |
| Vision model | Reading a school letter, a receipt, a screenshot | The concierge |
| Speech to text | Voice notes and spoken questions | The concierge |
| Text to speech | Spoken answers in the car | Whichever role answers |
| Chat model | Everything else: summaries, drafts, plans | Every role |
| Image model | Invitations, a picture for C's homework | The planner, the helper |

The decision model is a gate in front of the roles, not a role. It decides where a thing goes and whether a large model sees it at all. It is wrong sometimes, so each of its decisions is kept and a person can move a thing it filed.

### 3.4 Permission rules

| Action | Who may approve | Rule |
|---|---|---|
| Pay a bill or buy something | Either adult up to an amount the adults set (default 1,000); both above it | A bill more than 25% above its usual amount needs a yes even under a standing grant |
| A purchase C asks for | Either adult | C can never approve |
| Send a message outside the household | The person it is sent for | Always asks, unless that person gave a standing may for that thread |
| Add to the shared calendar | Standing may, given by either adult, taken back by either | |
| Change the heating | Standing may within 17 to 22 degrees | Outside the range asks either adult |
| Share a record with someone outside | The record's audience; both adults for Adults' records | Card names every recipient |
| Give a guest a link | Either adult | Expires at the time on the card |
| Make a piece of work private, or widen it | The person whose matter it is | Widening needs that person's yes, every time |

A rule names an action, a value the action carries (amount, recipient, range), and who answers: one named person, either, or both. The thresholds are the household's to set, not the app author's. The app ships the rule and a default.

## 4. Screens

| Screen | For | Shows |
|---|---|---|
| Inbox | Each person | What waits on them across the app: cards to answer, things to read, reminders due |
| Money | Adults | Bills due, paid this month, against last year; waiting approvals |
| The week | Household | The family calendar, chores, bookings |
| Lists | Household | The shopping list, packing lists. Anyone adds; the concierge orders from it behind approval |
| C's page | C | C's chores, reminders and asks, in plain words |
| Guest page | One guest | House notes and the guest's own items, behind a link that expires |
| Settings | Adults | Thresholds, standing mays, who is in the household, guests |
| Phone notifications | Each person | Only cards that wait on them, and reminders; quiet hours per person |
| Voice | Each person, driving or busy | Spoken questions and answers, no screen. Cards are read aloud only if the rule allows a spoken yes |

## 4a. A day

07:10. The decision model has sorted 23 overnight messages: one urgent (the school nurse: C has a rash, please call), four routine, eighteen noise. A's phone shows one notification, the nurse.

07:40. C photographs the trip letter at breakfast. A Bill and a Reminder appear for Adults.

08:30. B, driving, asks aloud what is left to pay this week. The answer is spoken: the trip, 12, and the insurance renewal, waiting on B's yes. B says "yes to the trip". The trip is below the amount where a spoken yes is allowed, so it is paid. The insurance card stays on the screen until B stops: it is above that amount.

12:15. A photographs a drill receipt. It is filed as a Record with a two-year warranty.

17:30. A sends a voice note: "babysitter Friday, the usual one, 18:00 to midnight." The scheduler proposes the booking. A taps yes. The babysitter's link is made for Friday.

20:00. A asks the planner for invitation designs for C's party. Three images arrive. A picks one.

## 5. What it uses from the platform unchanged

Threads, one per piece of work. Question cards and recorded answers. Roles with charters and May decide. Waking on a post and on the clock. Spend limits on the models. The console and the phone app.

## Gaps

Each line is a thing the family assistant needs that the platform primitives, as ADR 0012 and workos.md describe them, do not give. The map ticket it lands in is in brackets.

1. A card that needs both people, with the threshold set by the household, and a partial state ("A said yes") that both see. (#5739, #5740)
2. A permission rule that reads a value from the call's arguments (an amount, a recipient, a range) and picks who must answer from it. Grants scoped by arguments are on ADR 0012's list; approvers chosen by argument are not. (#5737, #5738)
3. A rule that compares a call with history ("25% above usual") before it decides who must answer. (#5740 checks, #5738)
4. Audiences that nest (Household holds Adults' people) and an audience visible by rule to people outside it (a parent and C alone). ADR 0012 counts three for two people; this house has six kinds. (#5739)
5. People with limited standing: a child who may ask but never approve or spend, and whose requests become an adult's card. (#5739)
6. A guest with no account: a link that expires, scoped to one audience, with nothing to log in to. (#5739, #5741)
7. Acting for one person at another's request: bought on A's account, recorded as A's act, at C's request. Workos gap 10 covers "for whom"; "at whose request" is new. (#5739, #5737 who-answered in the log)
8. Things to read with no answer: a digest that leaves the inbox when opened, and a sender that can see it was read. (#5750)
9. A kind of work with no states, a Record, that is kept and searched and whose dates wake roles. (#5740)
10. Values the people set after install (the amount, the heating range, quiet hours), declared by the app with defaults. Neither workos nor ADR 0012 has a place for an app's settings. (#5738, #5742)
11. A payment connector whose act is signed outside the run, after the people's yes, with the result reported back to the thread. (#5748 decided the shape; the declaration is #5742)
12. A role that runs once per audience, so a run bound to Adults can never post to Household. ADR 0012 item 9 scopes memory by audience; the board's posting needs the same bound. (#5737, #5740)
13. Per-app screens: Money, The week, Lists, C's page, the guest page. (#5741)
14. Reaching someone with no app: the babysitter, a plumber. (#5741)
15. Removing a person: a guest's stay ends, or an adult leaves the household. What happens to their audience's threads, memory and standing grants. (#5739)
16. One person in two apps: A also runs the Work OS for their job. A's inbox, and whether the two apps share a deployment, people and audiences. (#5738, #5750)
17. A small fast decision model as a gate before any role wakes: it sorts arrivals by urgency and audience, and decides whether a large model sees a thing at all. Its decisions are kept and a person can overturn them. (#5749, #5740)
18. Photos and screenshots as input: a school letter or a receipt read by a vision model, with the image kept beside the work it became. (#5749)
19. Voice in and out: voice notes and spoken questions transcribed, answers spoken in the car. (#5749, #5741)
20. Answers whose rule depends on the channel: a spoken yes allowed below an amount, no card shown while the car moves. A permission rule that reads how the person answered, not only who. (#5738, #5741)
21. Generated images out, and a rule on what may be sent to an image model (C's photo needs an adult's yes). (#5749, #5738)
22. Cost by model kind: most arrivals should cost one small-model call. The household sees what the large models cost against what the gate saved. (#5749, #5746)
