# How people are modelled (fiber #5739, with the inbox, #5750): the design tree

Inputs: `chapters/app.md` (decisions 1 to 8 and pressure-test amendments 1 to 13), `premises.md`, `chapters/people.md`, and the paper apps beside this file: the family assistant, the realtor, two owners, the media pipeline and the generative show. Yard's `docs/design/identities.md` is the nearest thing built: one owner with a passkey, roles and lanes with tokens, and the rule that the service decides who is asking from a credential, never from an argument. Yard's `workos.md` gap 10 ("acting for whom") is the first statement of on-behalf-of.

## What the app chapter already settles

Quoted, not reopened:

- A deployment is one owner, one data policy and one key set. People inside it are kept apart by audiences. Deployments may nest under an organisation. The owner keeps the data when a member leaves, and the member's shares into it end. (D3, amendment 3)
- A person may belong to several deployments. The client signs in to each and may show them together, one inbox labelled by where each item came from. Context crosses deployments only through a share a person makes, narrow and named, on the two-owners mechanism. (D3)
- What a person may loosen is bounded by whose approval the rule asks for. Every loosening is recorded and visible to the people it affects. A deployment may run with the check off. (D5)
- A rule's approver may be a person, a check, or another role's verdict under a named mandate. Asks under a mandate go to the mandate's named owner. Law-marked rules stay on when the check is off; removing the mark is a separate, recorded act by the deployment's owner. (amendment 5)
- A run acts for one principal: a person, or the organisation under a standing mandate granted to a role, which names who approved it and when. A run reaches a source with the principal's delegated credential or its own bot identity. A bot's rights never exceed what the run's audience may see. Every outside act records the bot and the person or mandate. (D7 amendment 4, D8)
- A run's audience is a set fixed in its start record. A change to principal or audience ends the run, and a new run picks up from the log. Tools are stripped by audience by a platform rule. (D8, amendment 8)
- "Both adults" is an ask that needs N answers, with answer provenance. (amendment 6)
- A host above deployments sets floors its tenants only tighten, including moderation access for one recorded purpose. (amendment 10)

## Premises

Flat statements this round rests on. Each says what changes if it is wrong.

1. Who is asking comes from a credential, never from an argument, a message's claim or a model's reading of it. Yard's identities.md holds this for roles and lanes; it holds for people too. A text from a client's number is evidence about who sent it, not proof. If wrong, an inbound message could answer a card, and Q6 dissolves into "trust the channel".
2. One kind of account. Person or bot is a property of an account, not a different kind of actor. Authority comes only by recorded delegation from the owner, as a company's does once it is written down for access control. The platform holds three limits, none of them about bots: every grant of authority traces back to the owner through recorded steps; no one hands on more than they hold; and a card addressed to a named account is answered by that account, or by a delegate that account named, never by one the system picks. How far bot accounts are restricted is the deployment's to set, and the default restricts them. Rejected: two kinds of account, with authority (owning, loosening, removing a law mark, granting a mandate) held only by people. Authority is delegated top-down for roles as for people, so a separate kind adds a second mechanism without adding a guarantee; the risk of a bot steered by text it reads is met by default restrictions and by D5's approvers.
3. What a person may do and what a person may see are separate. An audience says what someone sees; something else says what they may approve, spend, tune or administer. The realtor's helper H administers and sees no client content; the child C sees the Household audience and approves nothing. If wrong, standing is derived from audience membership, and Q2 and Q3 merge.
4. Fiber runs no identity service of its own; it verifies identity through ones that already exist. An organisation uses its identity provider; a household uses Google, Apple or passkeys, which need no provider since the deployment holds only the public key. A hosted Fiber identity service, if one comes, is one more provider and a swap, not a redesign.
5. Most people a deployment deals with have no account in it. Leads, the plumber, the babysitter, the other side's agent, a lawyer emailing a draft, a podcast guest. They outnumber members in every paper app except the factory. If wrong, outsiders could be handled as an edge case after members, and Q6 moves to a later round.
6. Revised, still open: each deployment has its own inbox. The person's client may show them merged, or merged by schedule ("work stops at 6"), and a deployment may refuse to be merged and require its own managed client, as Android's work profile and iOS managed apps do. Where a work deployment allows it, the personal inbox may show a count of what is waiting at work without its content. The earlier premise, one inbox per person across every deployment, was dropped because it removes the line between work and home that a person needs to keep.

Premise 3 holds after discussion. Named standings (owner, member, guest) are presets that set powers and audiences together, so the common case reads like Slack; the two stay separate underneath because the helper, an IT administrator and an outside auditor each need one without the other. Rejected: one role bundling both, as Slack, Google Workspace and Apple Family Sharing do.

With premises 2 to 4 settled, Q1 and Q2 mostly follow: a member record per deployment, signing in through a provider or a passkey (B, one global Fiber account, is ruled out by premise 4); powers are grants traced to the owner, and standings are presets (Q2's A over C). Round one's open questions start at Q3.

The owner of a deployment is one entity (a person, a couple, the parents, a company), not necessarily one person. Which people act for it, and by what rule, is Q2.

## Round one

Questions whose prerequisites are settled by the app chapter and the premises. Q1 comes first because every other question needs to say what a person is.

### Q1. What is a person to a deployment?

Context. A deployment must know who someone is to show them an audience, count their answer, or stop their access when they leave. People also have accounts elsewhere (Google, iCloud, a work identity provider, Jira) that runs use as delegated credentials (D7 amendment 4). And one person may be in a household, a business and an employer's factory at once (D3).

Options.
- A. A member record per deployment. Each deployment holds its own list of members. A member signs in with a passkey the deployment enrols, or through an identity provider the deployment configures (Google, Apple, an organisation's single sign-on). Outside accounts (A's Google, A's iCloud, the realtor's MLS login) are credentials linked to the member, used by connectors, not the member's identity. The person across deployments exists only in their client, which holds one sign-in per deployment and draws the combined inbox. A share names a member of the other deployment through the two-owners introduction. Slack works this way per workspace; Matrix ties a person to one home server; a Home Assistant install has its own users. Nothing is held centrally, and leaving one deployment touches no other.
- B. One global Fiber account that joins deployments. The person has one identity, as a Google account or an Apple ID does, and a deployment adds that identity as a member. Cross-deployment features are simple: one sign-in, one inbox server-side, shares addressed to a known identity. Discord and GitHub work this way. It needs someone to run the identity service, which premise 4 forbids as a requirement, and it joins a person's household, business and employer under one key an employer's policy cannot reach.
- C. The outside identity provider is the identity. A member is whoever Google, Apple or the organisation's provider says they are; the deployment maps provider subjects to audiences and standings. Tailscale and most business software work this way. Strong for an organisation (joining and leaving follow the directory, with SCIM). A family on a box would depend on Google to sign in to their own house, and a child or a guest without a provider account has no way in.

Recommendation: A, with C as a sign-in method a deployment may configure. An organisation points its deployments at its provider and gets joining and leaving from its directory; a household enrols passkeys and needs nothing outside. A nested deployment inherits its parent's members and provider.

Bot identities fit A as accounts the deployment holds in outside systems (a Jira bot user, the assistant's own email address, a GitHub App), each with an owner who is a member. They are linked to the deployment, not to a person.

What breaks it: the combined inbox. Under A the server-side inbox is per deployment, and the merge happens in the client. A person who opens the web console on a new laptop sees one deployment at a time until they sign in to each. That is the cost of having no central account. The second break is proving to deployment 2 that its member A is the same person as deployment 1's member A, when a share wants to name them; the two-owners introduction carries that, and it is the protocol chapter's to make safe.

### Q2. What may a person do, apart from what they may see?

Context. Premise 3 splits standing from visibility. The paper apps need these powers, each held by some people and not others: answer a card, approve under a rule, spend, tune a rule either way, invite and remove people, install and upgrade apps, administer connectors and settings, turn the check off, remove a law mark. The paper apps' people: two equal adults; a child who may ask but never approve or spend; a guest for a week; H, who fixes things and reads nothing; a brokerage that may own the realtor's business. App amendment 3 says a deployment has one owner, and a household of two equal adults does not obviously have one.

Options.
- A. A few fixed standings the platform defines, separate from audiences. Owner (holds every power, may be a set of people acting by a rule), member, limited member (may ask, may be given work, never approves or spends; their asks become another member's card), guest (time-limited member of named audiences only, no powers), and administrator (connectors, settings, health, errors; in no content audience unless granted for a stated reason and time). Apple Family Sharing (organiser, parent or guardian, adult, child), Google Family Link and Slack (owner, admin, member, guest) are this shape. A family understands it with no setup. The owner as a set fixes the household: the owner is "A and B", and an owner act needs the owner's rule ("either" for most things, "both" to remove a member or turn the check off).
- B. Custom roles of people, defined per deployment or per app. An app or an organisation defines "finance approver" or "listing editor" and grants powers to it, as Salesforce profiles and AWS IAM do. Fits an organisation of thousands. A family would face a role editor, and an app could ship a role that quietly grants powers the platform meant to keep with the owner.
- C. Powers as grants only. No standings: every power is a grant from someone who holds it, scoped and logged. Most precise, and the same mechanism as standing grants for runs. Nobody can answer "what may C do?" without reading a list of grants, and the first grant has to come from somewhere.

Recommendation: A, with C underneath. Standings are named bundles of grants, so an organisation can later add its own bundles (B) without a second mechanism. Who approves a particular action stays the rule's business (D5): a rule names its approvers by person, audience or standing ("either adult" is "either member of Adults"), so "finance approver" is an audience a rule names, not a new standing.

What breaks it: a brokerage that owns the realtor's business deployment while R runs it day to day. The owner is the brokerage, R is a member, and R cannot loosen the brokerage's rules. That holds if the brokerage's deployment is the parent and R's is nested (amendment 3). It breaks if R's business is R's own and the brokerage only supervises some of it: that is two deployments and a share, which is heavier than the relationship.

### Q3. What is an audience?

Context. An audience is the set of people who may see a subject (D2, D8). The family assistant has six kinds for five people; audiences nest (Household holds Adults' people), and one is visible to people outside it by a stated rule (a parent sees C alone, and C is told so). The realtor has one audience per lead and one per client, created by the work: thousands over a year. H's Setup audience holds settings and errors and no content. A run's audience is fixed for its life (amendment 8), and memory is scoped by it.

Options.
- A. An audience is a named set of members and outsiders, with two kinds of edge. It may contain another audience (Household contains Adults), and it may be visible to another audience by a recorded rule that its own members can see ("Adults may read C alone"). People make audiences, and a kind of work may make one per piece of work (a lead's audience, created by the first message). Every thread, record, memory and run carries one audience. Matrix rooms, Slack channels and Discord roles with channel permissions are close; none has the visible-by-rule edge, which is the parent's right.
- B. Access lists per item. Each thread, record and file lists who may read it, as Google Drive and Dropbox do. The most precise: one document shared with one extra person is easy. A run's audience becomes a computed intersection of its items' lists, memory scope is unclear, and a child's privacy rule must be re-applied item by item.
- C. Levels of clearance. Items carry a level (public, household, adults, private), and people hold levels, as security labels and some school systems do. Simple to explain. It cannot express "R and this one client", which is the realtor's main case, and two adults' private matters are not ordered levels.

Recommendation: A. Audiences are cheap and many: a per-lead audience costs a row, not a decision by R. One item needed by two audiences that do not nest (a school letter both Adults and C should see parts of) becomes two pieces of work linked to one arrival, as inbound channels do (amendment 9).

What breaks it: memory. A run in Household cannot recall what it learned in Adults, by design (amendment 8). A family will ask the assistant "what did we decide about the insurance?" from the Household screen, and the honest answer is "ask from Adults". The cost is real; the alternative is a child reading the adults' money.

Decided. A, with memory read by the principal's access. Audiences are named sets that may contain one another or be readable by another under a recorded rule. A run reads an item when its principal may read it and the item's audience includes the run's audience (or is readable by it under a recorded rule); the runtime enforces this at the memory and tool read, before anything reaches the model. Alone with the assistant, adult A's run reads A's private memory, the adults' shared memory, the household's and the public. A run speaks only within its audience, fixed in its start record (amendment 8). Content from an audience narrower than the run's reaches it only by release: in a shared thread the run never loads narrower memory itself; a separate private run, acting for the principal with the principal's audience, looks for relevant narrower memory and asks the principal privately ("I have something from your notes on X. Use it here?"). A yes releases that one item into the wider audience as a recorded narrow share (D3 within a deployment), and only then does the shared run see it. Every memory item carries the audience of the run that wrote it, stamped at write and never edited. A release does not relabel the item: it writes a share record (item, target audience, who said yes, when) as a log event, and revoking deletes the share. The private run's output goes only to the principal, as an ask showing the exact text to be shared, never back to the shared run, so the shared run cannot probe private memory through its answers. A's private memory is A's to release; the adults' shared memory either adult's, and a rule may require both; a child's private audience is the reading parent's to release. Rejected: memory fixed to the run's audience, which made "what did we decide about the insurance?" unanswerable outside the adults' screen; and asking after loading narrower memory into the shared run, which leaks by inference (a surprise gift steers the reply without being quoted). Google's Gemini and Microsoft's Copilot answer from what the asking user may open; none of them gates a shared context this way.

### Q4. Who may turn the check off, loosen a rule, or remove a law mark?

Context. D5 says loosening is bounded by whose approval the rule asks for, and is recorded. D1 says a deployment may turn the check off. Amendment 5 says the owner removes a law mark, by a separate recorded act. Amendment 10 lets a host set floors. What is open: whether turning the check off is the owner's act alone, and what happens to rules whose approvers include someone who is not the owner.

Options.
- A. The owner turns the check off alone. The deployment is the owner's (amendment 3). Simple, and it is what "YOLO mode" means for a solo user or a factory owner. In a household with two adults, if the owner is A alone, A can switch off the rule that a payment above 1,000 needs B.
- B. Turning the check off is loosening every rule at once, so it follows D5. Each rule stays on until its own approvers agree to loosen it. For a solo realtor that is one yes from R. For a household it is both adults for the "both" rules and either adult for the rest. Rules protecting a limited member (a child's purchases, a child's audience) are marked like law: they stay on with the check off, and only the owner, by the owner's rule, may remove the mark. For an organisation, rules approved under a mandate need the mandate's owner.
- C. The check can only be turned off for an audience or a role, never for the deployment. "No approvals in my own work" is a standing grant over A alone. Narrower, and it never touches anyone else. It denies the solo owner and the factory the simple switch they ask for.

Recommendation: B. It is D5 applied, not a new rule, and it gives A's answer to anyone who holds every approval themselves. The child-protection mark answers what the owner-as-set (Q2) leaves open: in a household whose owner is "either adult", one adult still cannot remove a child's protections alone if the owner's rule for that act is "both".

What breaks it: a rule whose approver is a check (CI green). No person approved it, so who agrees to loosen it? The rule's author does: the app's default stays until the owner's rule loosens it. That makes a check-approved rule the owner's to loosen, which is the right answer for the factory and needs saying.

Decided. B and C together. Turning the check off for the whole deployment is loosening every rule at once (D5): each rule stays on until its own approvers agree, and law-marked rules stay on regardless, with rules protecting a child marked like law. A rule approved by a check (CI green) is the owner's to loosen, by the owner's rule. The check may also be turned off for one account or one audience only ("no approvals in my own work"), as a standing grant over that scope, which never touches anyone else; a household can then run different rules for each person. Both are recorded, the record of every run says what is off, and every decision in the log shows it (run.md D5). Who loosens traces to whoever was given the approval (premise 2), not to who holds the owner title.

### Q5. Mandates: who grants one, who owns it, who answers its asks?

Context. D7 amendment 4 lets a run act for the organisation under a standing mandate granted to a role ("may merge green pull requests in these repos, up to $X a week"), naming who approved it and when. Amendment 5 sends asks under a mandate to its named owner. Amendment 6 makes standing grants leases with a lifetime. Open: who may grant a mandate, whether it can exceed its granter's own authority, and what happens when the granter or owner leaves. A person's own standing grant ("always pay the electricity bill") is a different thing: the run acts for that person.

Options.
- A. A mandate is a delegation from a member who holds the authority. Any member may give a role a mandate within their own powers. It never exceeds the granter's authority, and it ends when the granter leaves or loses the power. Like OAuth delegation and a power of attorney. Simple to check. In the factory, mandates granted by an engineer vanish when they leave, and the factory stops.
- B. A mandate is the organisation's, granted by the owner's rule, with a named owner who answers its asks. The owner (or a standing the owner names, such as an administrator for spend) grants it. Its owner is a member or an audience ("the platform team"), who answers asks the mandate does not cover, and who may be reassigned. It survives any one person leaving: when the owner leaves, its asks go to the deployment's owner until someone is named. AWS IAM roles with owners, GitHub Apps installed by an organisation owner, and Google Workspace service accounts are this shape.
- C. No mandates in families; only organisations have them. Households act only for a person. A family assistant's "add school dates to the shared calendar" is then a standing grant from one adult, which ends if that adult leaves, and the assistant acts as that adult on a calendar both own.

Recommendation: B, and every mandate is a lease (amendment 6) whose lifetime the granter sets, so a forgotten mandate expires rather than lives forever. A person's standing grant stays the A shape: it is theirs, it acts for them, and it ends with their membership. The family case uses both: "add school dates to the shared calendar" is a household mandate owned by Adults; "always pay the electricity bill" is A's grant.

What breaks it: two mandates whose owners disagree about one act (the platform team's merge mandate and the security team's freeze). The act needs a rule that orders them, and that is coordination's (#5740) to give.

Decided. B. A mandate is the owner's: granted under the owner's rule by whoever the owner delegated that to, never wider than that authority (premise 2). It names an owner, an account or an audience, who answers asks the mandate does not cover and may be reassigned. It survives any one person leaving; when its named owner leaves, its asks go to the deployment's owner until someone is named. Every mandate is a lease whose lifetime the granter sets (amendment 6), so a forgotten mandate expires. A person's own standing grant is A's shape: it acts for that person and ends with their membership. A family uses both: school dates on the shared calendar are a household mandate owned by Adults; the electricity bill is one adult's grant. Conflicting mandates (a merge mandate and a code freeze) need an ordering rule, which is coordination's (#5740). Rejected: A, mandates owned by their granter, which stop a factory when an engineer leaves; C, no mandates in households, which makes a shared chore stop when one adult leaves.

### Q6. People with no account

Context. Premise 5: outsiders outnumber members. The paper apps need: a lead whose first message creates their own audience and work; a client who sees their page for the length of a transaction; a babysitter with a link that expires at 02:00; a plumber who replies to a text; another owner's agent (two-owners); a podcast guest whose recorded consent permits a voice clone. Premise 1 says an outsider's message is evidence, not proof.

Options.
- A. An outsider is a contact, known by a channel address (a phone number, an email address, an agent link) or by a link the deployment issued. A contact is in exactly the audiences the work gives them (one lead, one client, one guest evening), and has no powers: their messages are arrivals, never answers to a card, never approvals, never loosening. A link is a bearer capability: scoped to one audience, expiring, revocable, logged per use. For anything a person must stand behind (a client's signature, a guest's consent to a voice clone), the outsider proves control of the address once with a one-time code, and the deployment records that proof with the consent. Shopify customers without accounts, Calendly bookings and "anyone with the link" sharing in Google Docs are this shape.
- B. Light accounts for everyone who interacts. Every outsider signs in by magic link, as Slack Connect guests and Notion guests do. Every act is tied to a verified identity, which is stronger for consent and for a long transaction. Most leads will not sign in to ask whether a house is available, so the front desk loses them at the first message.
- C. Outsiders are the other side's problem. An outsider is reached only through a connector (text, email) and never appears in the people model. The simplest. A client's page, a babysitter's link and a guest's consent then have nowhere to live, and the content rules have no "who is this stranger" to apply their spend caps to.

Recommendation: A. Contacts are people the deployment knows about, not people who know the deployment. A contact can be promoted to a guest or member by a member's invitation, which keeps their audiences and history.

What breaks it: a long bearer link. A client's page that lasts four months is a four-month secret sent by text. A needs the link to require the one-time code again on a new device, and the client to be told when it was opened. A second break: a contact who is also a member somewhere else (the plumber's own deployment, another household). Under A they are two unrelated identities until someone introduces them, which is premise 4's cost again.

## Later rounds

| Question | Waits on |
|---|---|
| The inbox's kinds of item (decide, read, waiting on you, reminder) and how each leaves: answered, read, done, snoozed, expired | Q2 (who may answer), Q3 (what shows) |
| Order, grouping and the combined view across deployments, labelled by origin | Q1 (where the merge happens), D3 |
| What a sender sees: delivered, read, answered; and whether that is itself visible to the audience | Q3 |
| Notifications: which items wake a person, quiet hours per person, channel rules (no card while driving) | Q2, the inbox kinds; then #5741 |
| A card that one, either or both must answer: shown in each inbox, partial state ("A said yes"), leaving the others when answered | Q2, amendment 6's N-answer ask |
| A member leaving: their alone audience, their standing grants, mandates they own, runs acting for them. Amendment 3 gives the owner the data; a household of two equals splitting up may need that amended for "A alone" | Q1, Q2, Q5 |
| A guest's stay ending: links revoked, memory of the stay, what the guest may keep | Q3, Q6 |
| Who may grant a share across deployments, what it carries, and how it is revoked | Q1, Q3; the two-owners mechanism (#5740, #5745) |
| The helper H: reading client content under a grant naming what, why and until when, visible to R | Q2 (administrator standing), Q3 |
| Access to shared stores (people, calendar, files, media) by app and by audience; merging A's Google and B's iCloud contacts | Q3, D7; then #5742 |
| Who installs, upgrades and removes an app | Q2 |
| Who approves an agent-built connector's manifest (amendment 1): the owner, the helper, or a check | Q2, Q4 |
| Consent as a recorded fact: likeness, voice, marketing, data retention; which only the person may give | Q6 |
| Acting at one person's request on another's account (C asks, A's account pays, recorded as A's act at C's request), and the sender of record for words R dictated | Q2, Q5; #5737 for the log |
| Children: age, the platform marks on their protections, and a child becoming an adult | Q2, Q4 |
| An organisation's directory: joining and leaving from its identity provider, nested deployments inheriting members | Q1, Q2; then #5746 |
| Compliance on a personal phone holding a business deployment (D3's owed gate) | Q1; then #5741, #5742 |
| A host's moderators reading a deployment's media for one recorded purpose (amendment 10) | Q2; then #5746 |
