# Design on paper: two owners' agents dealing with each other

Status: a paper exercise for fiber #5738, "What an app is". Nothing here is built. The Work OS, the family assistant and the realtor's front desk each live in one deployment with one owner. This paper puts two deployments, each with its own owner and its own rules, into one conversation. Every place it needs something the platform does not give is in "Gaps" at the end, with the chapter it lands in.

Two cases:
- A carpool between two households, each running its own family assistant.
- A household's assistant buying from a shop that runs its own sales agent.

## 1. Who is involved

| Side | People | Their agent | Their rules |
|---|---|---|---|
| Household 1 | Adults A and B, child C | Family assistant on deployment 1 | Payments above an amount need both adults; C's details are shared only with people the adults approve |
| Household 2 | Adults D and E, child F | Family assistant on deployment 2 | Their own: D answers alone for school matters |
| Shop | The shop's staff | A sales agent on the shop's deployment | Discounts above 10% need a manager; refunds within 30 days |

No side can read another side's board, threads or memory. Each side sees only what crosses between them.

## 2. What happens, by example

### The carpool

- On Sunday, A tells their assistant: "Set up a carpool with the Joneses for swimming, Tuesdays and Thursdays." A has D's contact. Household 1's assistant knows how to reach Household 2's assistant only because D gave A an address for it last month.
- Assistant 1 sends assistant 2 a proposal: the two days, pickup times, and whose turn first. It sends only what the carpool needs: C's first name and the pickup address. It does not send A's calendar.
- Assistant 2 does not decide. Its rules say school and activity arrangements go to D. D gets a card in their own inbox: "The Smiths propose a swimming carpool: you drive Tuesdays, they drive Thursdays." D answers "yes, but swap the days." Assistant 2 sends the counter.
- Assistant 1 has a standing may from A for "carpool times within 15:00 to 18:00". The counter fits, so it agrees without asking A, and tells A afterwards.
- Both assistants put the schedule on their own family calendars. Each later change, such as "Thursday cancelled, F is sick", is a message between the two assistants, shown in a thread on each side.
- What each side's people see: on side 1, a thread "Swimming carpool with the Joneses" holding the messages that crossed and their own assistant's notes. On side 2, the same messages and its own notes. Neither side sees the other's notes or the other's internal cards.

### Buying from a shop's agent

- B asks the assistant to buy a replacement dishwasher under 700, delivered this week.
- Assistant 1 asks the shop's sales agent for models in stock and delivery dates. The shop's agent answers with three options and a price for each.
- Assistant 1 asks for a discount. The shop's agent may give up to 10% alone. It offers 8%.
- Assistant 1 has no standing may to spend 644. It posts a card to either adult. B says yes. The household's rule (both above 1,000) does not apply.
- Payment: the shop's agent sends a payment request. Assistant 1 cannot sign it: signing happens outside the run, in the household's payment connector, after B's yes. The connector pays, and the shop's agent confirms the order.
- The shop's agent then asks: "May we keep your details for warranty and marketing?" Assistant 1's rules say marketing consent is a person's decision. It says yes to warranty and asks B about marketing. B says no.
- Delivery is late. Assistant 1 asks the shop's agent for a refund of the delivery fee. The shop's agent's own rules decide. The household sees only the outcome.

## 3. The app in four parts

This is not one app. It is one app on each side, plus a protocol between them. The parts below are what each side's app adds to deal with the other.

### 3.1 Kinds of work

| Kind | States | Done when | Audience |
|---|---|---|---|
| Arrangement (a carpool, a shared babysitter) | proposed, countered, agreed, running, ended | One side ends it | The adults on each side, separately |
| Purchase from an agent | asked, quoted, approved, paid, delivered, disputed | It is delivered, or refunded | The approvers on the buying side |

### 3.2 Connectors

| Connector | Brings in | Does |
|---|---|---|
| Agent link (to another deployment's agent) | Messages and requests from that agent | Sends messages and requests to it |
| Payment | Payment requests from a seller | Pays after a person's yes; signs outside the run |
| Contacts | Which other agents this side knows, and how to reach them | Adds one when a person introduces it |

### 3.3 Roles

No new roles. The concierge and the bookkeeper of the family assistant deal with the other side. What is new is that their counterpart is not a person and not one of their own roles.

### 3.4 Permission rules

| Action | Who approves | Rule |
|---|---|---|
| Share a person's details with another side | The person, or an adult for a child | Only the fields the arrangement needs. A standing may can be given per counterpart |
| Agree an arrangement | Standing may within a range, else an adult | The other side's agreement does not count as approval here |
| Pay another side | The household's payment rule | The other side's payment request is a proposal, never an approval |
| Consent on a person's behalf (marketing, data retention) | That person | Never decided by a role |
| Accept a new counterpart | An adult | A counterpart is known only after a person introduces it |

## 4. Screens

| Screen | For | Shows |
|---|---|---|
| A thread with another side | The people in the arrangement on this side | Every message that crossed, marked as from the other side, and this side's own notes, marked as private |
| Contacts | The adults | Known counterparts, what each may be told, standing mays per counterpart, a way to remove one |
| Inbox | Each person | Cards raised by the other side's requests, marked with who asked |

## Gaps

1. A message from another deployment's agent, as a kind of post: who sent it, on whose behalf, and whether it can be trusted to be from them. (coordination, protocol)
2. Introducing a counterpart: one side learns how to reach another side's agent only through a person, and can remove it later. (people, protocol)
3. A thread with two halves: what crossed between the sides, which both see, and each side's private notes, which only that side sees. (coordination)
4. The other side's rules stay theirs: a request from outside is never an approval here, and this side never learns why the other side decided. (app, coordination)
5. Sharing the fewest fields: a rule that names which of a person's details may cross to which counterpart, for what. (people, app)
6. Consent decisions that only a person may make, such as marketing or data retention, marked so no role can answer them. (app, people)
7. A payment request from outside, paid through this side's payment connector after this side's people approve, signed outside the run. (app, protocol)
8. A2A as the wire between two deployments: which run states and messages it carries, and how a long arrangement (months of carpool changes) maps onto its tasks. (protocol)
9. Identity of a deployment: how assistant 1 knows it is talking to the Joneses' assistant and not an impostor, without a central directory. (protocol, people)
10. Disputes and records: each side keeps its own record of what was agreed. When they disagree ("you said Tuesdays"), each side's record must show the exact message that crossed. (coordination)
11. Rate limits and spend toward a counterpart: an agent that keeps asking cannot run up this side's model costs. (scale, run)
