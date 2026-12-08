# How people are modelled (fiber #5739, with the inbox, #5750): the design tree

Inputs: `chapters/app.md` (decisions 1 to 8 and pressure-test amendments 1 to 13), `premises.md`, `chapters/people.md`, and the paper apps beside this file: the family assistant, the realtor, two owners, the media pipeline and the generative show. Yard's `docs/design/identities.md` is the nearest thing built: one owner with a passkey, roles and lanes with tokens, and the rule that the service decides who is asking from a credential, never from an argument. Yard's `workos.md` gap 10 ("acting for whom") is the first statement of on-behalf-of.

## What the app chapter already settles

Quoted, not reopened:

- A deployment is one owner, one data policy and one key set. People inside it are kept apart by audiences. Deployments may nest under an organisation, inheriting its policy by a setting on the nesting. What happens to each audience when a member leaves is the deployment's data policy, built from primitives (round two Q4); the member's shares into it end. (D3, amendment 3 as revised)
- A person may belong to several deployments, which they see as their apps and, at work, a work app or profile. Each keeps its own inbox, and the client may show them together, labelled by origin (premise 6). Context crosses deployments only through a share a person makes, narrow and named, on the two-owners mechanism. (D3)
- What a person may loosen is bounded by whose approval the rule asks for. Every loosening is recorded and visible to the people it affects. Turning the check off is loosening rules, or a standing grant over one person or audience (round one Q4). (D5)
- A rule's approver may be a person, a check, or another role's verdict under a named mandate. Asks under a mandate go to the mandate's named owner. Law-marked rules stay on when the check is off; removing the mark is a separate, recorded act by the deployment's owner. (amendment 5)
- A run acts for one principal: a person, or the organisation under a standing mandate granted to a role, which names who approved it and when. A run reaches a source with the principal's delegated credential or its own bot identity. A bot's rights never exceed what the run's audience may see. Every outside act records the bot and the person or mandate. (D7 amendment 4, D8)
- A run's audience is a set fixed in its start record. A change to principal or audience ends the run, and a new run picks up from the log. A rule may strip tools by who is in the audience; the platform sets no such rule itself (round two Q6). (D8, amendment 8)
- "Both adults" is an ask that needs N answers, with answer provenance. (amendment 6)
- A host above deployments sets floors its tenants only tighten, including moderation access for one recorded purpose. (amendment 10)

## Premises

Flat statements this round rests on. Each says what changes if it is wrong.

1. Who is asking comes from a credential, never from an argument, a message's claim or a model's reading of it. Yard's identities.md holds this for roles and lanes; it holds for people too. A text from a client's number is evidence about who sent it, not proof. If wrong, an inbound message could answer a card, and Q6 dissolves into "trust the channel".
2. One kind of account. Person or bot is a property of an account, not a different kind of actor. Authority comes only by recorded delegation from the owner, as a company's does once it is written down for access control. The platform holds three limits, none of them about bots: every grant of authority traces back to the owner through recorded steps; no one hands on more than they hold; and a card addressed to a named account is answered by that account, or by a delegate that account named, never by one the system picks. How far bot accounts are restricted is the deployment's to set, and the default restricts them. Rejected: two kinds of account, with authority (owning, loosening, removing a law mark, granting a mandate) held only by people. Authority is delegated top-down for roles as for people, so a separate kind adds a second mechanism without adding a guarantee; the risk of a bot steered by text it reads is met by default restrictions and by D5's approvers.
3. What a person may do and what a person may see are separate. An audience says what someone sees; something else says what they may approve, spend, tune or administer. The realtor's helper H administers and sees no client content; the child C sees the Household audience and approves nothing. If wrong, standing is derived from audience membership, and Q2 and Q3 merge.
4. Fiber runs no identity service of its own; it verifies identity through ones that already exist. An organisation uses its identity provider; a household uses Google, Apple or passkeys, which need no provider since the deployment holds only the public key. A hosted Fiber identity service, if one comes, is one more provider and a swap, not a redesign.
5. Most people a deployment deals with have no account in it. Leads, the plumber, the babysitter, the other side's agent, a lawyer emailing a draft, a podcast guest. They outnumber members in every paper app except the factory. If wrong, outsiders could be handled as an edge case after members, and Q6 moves to a later round.
6. Holds, as revised: each deployment has its own inbox. The person's client may show them merged, or merged by schedule ("work stops at 6"), and a deployment may refuse to be merged and require its own managed client, as Android's work profile and iOS managed apps do. Where a work deployment allows it, the personal inbox may show a count of what is waiting at work without its content. The earlier premise, one inbox per person across every deployment, was dropped because it removes the line between work and home that a person needs to keep.

   What the person sees. Most people never learn the word deployment. They install an app, and for a solo user or a household the deployment is simply that install. Where deployments differ, the person sees it as the phone shows it: a separate work app or work profile. The deployment is the boundary underneath; this chapter's decisions are stated in what the person sees (an app, a work profile, a person, an ask), with the deployment named only where it is the mechanism.

Premise 3 holds after discussion. Named standings (owner, member, guest) are presets that set powers and audiences together, so the common case reads like Slack; the two stay separate underneath because the helper, an IT administrator and an outside auditor each need one without the other. Rejected: one role bundling both, as Slack, Google Workspace and Apple Family Sharing do.

With premises 2 to 4 settled, Q1 and Q2 mostly follow: a member record per deployment, signing in through a provider or a passkey (B, one global Fiber account, is ruled out by premise 4); powers are grants traced to the owner, and standings are presets (Q2's A over C). The platform defines no standings of its own: the named ones in Q2's option A (owner, member, limited member, guest, administrator) and the owner's rule ("either" for most things, "both" to remove a member) are presets an app ships, and Fiber's developer examples show them (round two Q6). Round one's open questions start at Q3.

The owner of a deployment is one entity (a person, a couple, the parents, a company), not necessarily one person. Which people act for it, and by what rule, is Q2.

## Round one

Questions whose prerequisites are settled by the app chapter and the premises. Q1 comes first because every other question needs to say what a person is.

### Q1. What is a person to a deployment?

Context. A deployment must know who someone is to show them an audience, count their answer, or stop their access when they leave. People also have accounts elsewhere (Google, iCloud, a work identity provider, Jira) that runs use as delegated credentials (D7 amendment 4). And one person may be in a household, a business and an employer's factory at once (D3).

Options.
- A. A member record per deployment. Each deployment holds its own list of members. A member signs in with a passkey the deployment enrols, or through an identity provider the deployment configures (Google, Apple, an organisation's single sign-on). Outside accounts (A's Google, A's iCloud, the realtor's MLS login) are credentials linked to the member, used by connectors, not the member's identity. The person across deployments exists only in their client, which holds one sign-in per deployment and draws the combined inbox. A share names a member of the other deployment through the two-owners introduction. Slack works this way per workspace; Matrix ties a person to one home server; a Home Assistant install has its own users. Nothing is held centrally, and leaving one deployment touches no other.
- B. One global Fiber account that joins deployments. The person has one identity, as a Google account or an Apple ID does, and a deployment adds that identity as a member. Cross-deployment features are simple: one sign-in, one inbox server-side, shares addressed to a known identity. Discord and GitHub work this way. It needs someone to run the identity service, which premise 4 forbids as a requirement, and it joins a person's household, business and employer under one key an employer's policy cannot reach.
- C. The outside identity provider is the identity. A member is whoever Google, Apple or the organisation's provider says they are; the deployment maps provider subjects to audiences and standings. Tailscale and most business software work this way. Strong for an organisation (joining and leaving follow the directory, with SCIM). A family on a box would depend on Google to sign in to their own house, and a child or a guest without a provider account has no way in.

Recommendation: A, with C as a sign-in method a deployment may configure. An organisation points its deployments at its provider and gets joining and leaving from its directory; a household enrols passkeys and needs nothing outside. Whether a nested deployment inherits its parent's members and provider is a setting on the nesting; the default is "A nested deployment inherits its parent's members and provider."

Bot identities fit A as accounts the deployment holds in outside systems (a Jira bot user, the assistant's own email address, a GitHub App), each with an owner who is a member. They are linked to the deployment, not to a person.

What breaks it: the combined inbox. Under A the server-side inbox is per deployment, and the merge happens in the client. A person who opens the web console on a new laptop sees one app or work profile at a time until they sign in to each. That is the cost of having no central account. The second break is proving to deployment 2 that its member A is the same person as deployment 1's member A, when a share wants to name them; the two-owners introduction carries that, and it is the protocol chapter's to make safe.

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

Decided. A, with memory read by the principal's access. Audiences are named sets that may contain one another or be readable by another under a recorded rule. A run reads an item when its principal may read it and the item's audience includes the run's audience (or is readable by it under a recorded rule); the runtime enforces this at the memory and tool read, before anything reaches the model. Alone with the assistant, adult A's run reads A's private memory, the adults' shared memory, the household's and the public. A run speaks only within its audience, fixed in its start record (amendment 8). Content from an audience narrower than the run's reaches it only by release: in a shared thread the run never loads narrower memory itself; a separate private run, acting for the principal with the principal's audience, looks for relevant narrower memory and asks the principal privately ("I have something from your notes on X. Use it here?"). A yes releases that one item into the wider audience as a recorded narrow share (D3 within a deployment), and only then does the shared run see it. Every memory item carries the audience of the run that wrote it, stamped at write and never edited. A release does not relabel the item: it writes a share record (item, target audience, who said yes, when) as a log event, and revoking deletes the share. The private run's output goes only to the principal, as an ask showing the exact text to be shared, never back to the shared run, so the shared run cannot probe private memory through its answers. Who may release an audience's items is a rule naming its approvers; the default an app's household setup ships is "A's private memory is A's to release; the adults' shared memory either adult's, and a rule may require both; a child's private audience is the reading parent's to release." Rejected: memory fixed to the run's audience, which made "what did we decide about the insurance?" unanswerable outside the adults' screen; and asking after loading narrower memory into the shared run, which leaks by inference (a surprise gift steers the reply without being quoted). Google's Gemini and Microsoft's Copilot answer from what the asking user may open; none of them gates a shared context this way.

### Q4. Who may turn the check off, loosen a rule, or remove a law mark?

Context. D5 says loosening is bounded by whose approval the rule asks for, and is recorded. D1 says a deployment may turn the check off. Amendment 5 says the owner removes a law mark, by a separate recorded act. Amendment 10 lets a host set floors. What is open: whether turning the check off is the owner's act alone, and what happens to rules whose approvers include someone who is not the owner.

Options.
- A. The owner turns the check off alone. The deployment is the owner's (amendment 3). Simple, and it is what "YOLO mode" means for a solo user or a factory owner. In a household with two adults, if the owner is A alone, A can switch off the rule that a payment above 1,000 needs B.
- B. Turning the check off is loosening every rule at once, so it follows D5. Each rule stays on until its own approvers agree to loosen it. For a solo realtor that is one yes from R. For a household it is both adults for the "both" rules and either adult for the rest. Rules protecting a limited member (a child's purchases, a child's audience) are marked like law: they stay on with the check off, and only the owner, by the owner's rule, may remove the mark. For an organisation, rules approved under a mandate need the mandate's owner.
- C. The check can only be turned off for an audience or a role, never for the deployment. "No approvals in my own work" is a standing grant over A alone. Narrower, and it never touches anyone else. It denies the solo owner and the factory the simple switch they ask for.

Recommendation: B. It is D5 applied, not a new rule, and it gives A's answer to anyone who holds every approval themselves. The child-protection mark answers what the owner-as-set (Q2) leaves open: in a household whose owner is "either adult", one adult still cannot remove a child's protections alone if the owner's rule for that act is "both".

What breaks it: a rule whose approver is a check (CI green). No person approved it, so who agrees to loosen it? The rule's author does: the app's default stays until the owner's rule loosens it. That makes a check-approved rule the owner's to loosen, which is the right answer for the factory and needs saying.

Decided. B and C together. Turning the check off for the whole deployment is loosening every rule at once (D5): each rule stays on until its own approvers agree, and law-marked rules stay on regardless; which rules are marked like law is the app's setup (round two Q6). Every rule names who may loosen it, and a rule that names no one is the owner's to loosen; the default for a rule approved by a check (CI green) is "the owner's to loosen, by the owner's rule." The check may also be turned off for one account or one audience only ("no approvals in my own work"), as a standing grant over that scope, which never touches anyone else; a household can then run different rules for each person. Both are recorded, the record of every run says what is off, and every decision in the log shows it (run.md D5). Who loosens traces to whoever was given the approval (premise 2), not to who holds the owner title.

### Q5. Mandates: who grants one, who owns it, who answers its asks?

Context. D7 amendment 4 lets a run act for the organisation under a standing mandate granted to a role ("may merge green pull requests in these repos, up to $X a week"), naming who approved it and when. Amendment 5 sends asks under a mandate to its named owner. Amendment 6 makes standing grants leases with a lifetime. Open: who may grant a mandate, whether it can exceed its granter's own authority, and what happens when the granter or owner leaves. A person's own standing grant ("always pay the electricity bill") is a different thing: the run acts for that person.

Options.
- A. A mandate is a delegation from a member who holds the authority. Any member may give a role a mandate within their own powers. It never exceeds the granter's authority, and it ends when the granter leaves or loses the power. Like OAuth delegation and a power of attorney. Simple to check. In the factory, mandates granted by an engineer vanish when they leave, and the factory stops.
- B. A mandate is the organisation's, granted by the owner's rule, with a named owner who answers its asks. The owner (or a standing the owner names, such as an administrator for spend) grants it. Its owner is a member or an audience ("the platform team"), who answers asks the mandate does not cover, and who may be reassigned. It survives any one person leaving: when the owner leaves, its asks go to the deployment's owner until someone is named. AWS IAM roles with owners, GitHub Apps installed by an organisation owner, and Google Workspace service accounts are this shape.
- C. No mandates in families; only organisations have them. Households act only for a person. A family assistant's "add school dates to the shared calendar" is then a standing grant from one adult, which ends if that adult leaves, and the assistant acts as that adult on a calendar both own.

Recommendation: B, and every mandate is a lease (amendment 6) whose lifetime the granter sets, so a forgotten mandate expires rather than lives forever. A person's standing grant stays the A shape: it is theirs, it acts for them, and it ends with their membership. The family case uses both: "add school dates to the shared calendar" is a household mandate owned by Adults; "always pay the electricity bill" is A's grant.

What breaks it: two mandates whose owners disagree about one act (the platform team's merge mandate and the security team's freeze). The act needs a rule that orders them, and that is coordination's (#5740) to give.

Decided. B. A mandate is the owner's: granted under the owner's rule by whoever the owner delegated that to, never wider than that authority (premise 2). It names an owner, an account or an audience, who answers asks the mandate does not cover and may be reassigned. It survives any one person leaving; a mandate names where its asks go when its named owner leaves; the default is "its asks go to the deployment's owner until someone is named." Every mandate is a lease whose lifetime the granter sets (amendment 6), so a forgotten mandate expires. A person's own standing grant is A's shape: it acts for that person and ends with their membership. A family uses both: school dates on the shared calendar are a household mandate owned by Adults; the electricity bill is one adult's grant. Conflicting mandates (a merge mandate and a code freeze) need an ordering rule, which is coordination's (#5740). Rejected: A, mandates owned by their granter, which stop a factory when an engineer leaves; C, no mandates in households, which makes a shared chore stop when one adult leaves.

### Q6. People with no account

Context. Premise 5: outsiders outnumber members. The paper apps need: a lead whose first message creates their own audience and work; a client who sees their page for the length of a transaction; a babysitter with a link that expires at 02:00; a plumber who replies to a text; another owner's agent (two-owners); a podcast guest whose recorded consent permits a voice clone. Premise 1 says an outsider's message is evidence, not proof.

Options.
- A. An outsider is a contact, known by a channel address (a phone number, an email address, an agent link) or by a link the deployment issued. A contact is in exactly the audiences the work gives them (one lead, one client, one guest evening), and has no powers: their messages are arrivals, never answers to a card, never approvals, never loosening. A link is a bearer capability: scoped to one audience, expiring, revocable, logged per use. For anything a person must stand behind (a client's signature, a guest's consent to a voice clone), the outsider proves control of the address once with a one-time code, and the deployment records that proof with the consent. Shopify customers without accounts, Calendly bookings and "anyone with the link" sharing in Google Docs are this shape.
- B. Light accounts for everyone who interacts. Every outsider signs in by magic link, as Slack Connect guests and Notion guests do. Every act is tied to a verified identity, which is stronger for consent and for a long transaction. Most leads will not sign in to ask whether a house is available, so the front desk loses them at the first message.
- C. Outsiders are the other side's problem. An outsider is reached only through a connector (text, email) and never appears in the people model. The simplest. A client's page, a babysitter's link and a guest's consent then have nowhere to live, and the content rules have no "who is this stranger" to apply their spend caps to.

Recommendation: A. Contacts are people the deployment knows about, not people who know the deployment. A contact can be promoted to a guest or member by a member's invitation, which keeps their audiences and history.

What breaks it: a long bearer link. A client's page that lasts four months is a four-month secret sent by text. A needs the link to require the one-time code again on a new device, and the client to be told when it was opened. A second break: a contact who is also a member somewhere else (the plumber's own deployment, another household). Under A they are two unrelated identities until someone introduces them, which is premise 4's cost again.

Decided. A. An outsider is a contact, known by a channel address or a link the deployment issued, in exactly the audiences the work gives them, with no powers. A link is a bearer capability: one audience, expiring, revocable, logged per use; a link may be bound to a device and may tell its holder when it is opened, by settings whose default for a long-lived link is "asks for the one-time code again on a new device, and its holder is told when it is opened." Where an outsider must stand behind something (a signature, consent to a voice clone), they prove control of the address once with a one-time code, recorded with the consent. A member may invite a contact to be a guest or member, keeping their audiences and history. A contact who is a member elsewhere stays a separate identity until linked; linking by an identity their own provider vouches for (premise 4) is a later round, with two-owners. Rejected: B, a light account for every outsider, which loses leads at the first message; C, outsiders outside the model, which leaves client pages, sitter links and consent nowhere to live.

## Round two

The inbox and the life of a membership. It rests on round one's decisions and premise 6 as revised: an inbox per deployment, merged by the client, and seen by the person as their apps and, at work, a work profile.

### Q1. What kinds of item does an inbox hold, and how does each leave?

Context. Every paper app puts things in front of a person: a payment to approve, a listing that went live, a reply R is waiting for, a bin day. If every item looks alike, the approval drowns in the notices; if each app invents its own kinds, the merged inbox of premise 6 has nothing to merge on. Each kind also needs a way out, or the inbox only grows: answered, read, done, snoozed, expired, or withdrawn because the run that asked has ended.

Options.
- A. A small fixed set the platform defines. Decide (a card: someone must answer; leaves when answered, expired or withdrawn), know (a notice; leaves when read or dismissed), waiting (an ask of yours that others owe; leaves when they answer or you withdraw it), and reminder (a date; leaves when done or snoozed). Apps fill the content and never add a kind. Gmail's split of primary and updates, and GitHub's "review requested" against "subscribed", are this shape. The merged view sorts across deployments on the kind, and a person learns four words once.
- B. Kinds per app. An app declares its own ("showing request", "permission slip") with its own way out. Closest to each domain, and how most phone notifications work today. The merged view can only sort by time, and an app can make its notices look like cards that need an answer.
- C. One kind with properties. Every item has: needs an answer or not, a due date or not, who owes it. The platform derives the rest. Most general, the same mechanism underneath A. The client has to rebuild A's names to show it to anyone.

Recommendation: A, built as C underneath. Kinds are presets of properties, as standings are presets of grants (premise 3). The decide kind belongs to the platform alone: only an ask from a run's permission check (run.md D6) or an N-answer ask creates one, so an app cannot dress a notice up as a decision. An item withdrawn because its run ended leaves with a line saying why, never silently.

What breaks it: digests. A realtor wants "12 new leads" as one item, not twelve. That is a know item holding a list, which A allows; it breaks if a digest must hold a decide item inside it, which A forbids on purpose.

Decided, replacing the options above. The inbox holds only the platform's own asks: questions a run's permission check puts to a person (run.md D5 step 4), and asks a person started that wait on others. Only an answer to one of these is an approval, recorded with its provenance (run.md D6). Apps' items are opaque to Fiber. An app may use the platform's notification service: the platform delivers the item to the person's devices, under the phone's notification settings (Q3), and returns any response to the app as an arrival, which is input to the app and never an approval. A notification may offer to start a session from it. Kinds, digests and sorting of app items are each app's business. Rejected: fixed platform kinds (A); app-defined kinds in the inbox (B); app items in the inbox with platform properties (C), which builds a second notification centre on top of the phone's.

### Q2. A card that one, either or both must answer

Context. Amendment 6 gives an ask that needs N answers, and run.md D6 records provenance per approver. What each approver sees is still open. A and B both get "pay the roofer 4,200". A says yes. What does B see? What if A edits the amount first? What if B says no after A's yes?

Options.
- A. Shown in each approver's inbox, with partial state visible to them all ("A said yes, waiting on you"). The rule decides the end: either needs one yes, both needs every yes, any no ends a "both" card. An edit by one approver voids the answers given to the old version and asks the others again with the edit shown. Each answer is logged as it arrives.
- B. Answers hidden until the card resolves. Each approver decides without seeing the others, as sealed votes do. No one approves because the other did. Slower, and a household finds it strange that B cannot see A already said yes.
- C. One person answers and forwards. A answers and the card moves to B. Simple, and how paper permission slips go. It orders two equals, and a card waits on whoever is first.

Recommendation: A. A household and a team both expect to see where a decision stands. Sealed answers suit a board vote, which a rule can still ask for as an option ("answers hidden until all are in"). An edit voiding earlier answers follows from D6: an answer approves the exact arguments it saw. A card that waits past its expiry ends as expired for those who did not answer, recorded per approver.

What breaks it: one approver who never answers. "Both" with B away for two weeks means the roofer is not paid. A rule may name a fallback after a time ("both, or A alone after 3 days"); that fallback is a loosening and needs B's agreement when the rule is set (Q4 of round one).

Decided. A, without the sealed option. An ask needing several answers shows in each approver's inbox with the answers so far. The rule decides the end: either needs one yes, both needs every yes, and any no ends a both ask. An edit voids answers given to the old version and asks the others again with the edit shown, since an answer approves the exact arguments it saw (run.md D6). An expired ask is recorded as expired for each approver who did not answer. A fallback ("both, or A alone after 3 days") is a loosening, agreed by B when the rule is set (round one Q4). Rejected: B, sealed answers, because sealed judgements (hiring panels, board votes, blind review) are app content collected through the notification service, not approvals of an act; C, passing the ask along, which orders two equals.

### Q3. Notifications and quiet hours

Context. Premise 6 lets a person keep work out of the evening. Notifications are the other half: which items wake a phone, when, and on which channel. A payment card at 2am, a bin day reminder, a security alert, a voice assistant in the car reading a card aloud. Channel rules belong to #5741; this question is who sets what.

Options.
- A. The person sets. Quiet hours and what wakes them, per deployment, as iOS Focus does. The deployment may mark a narrow class that breaks through (on call, a safety alert), and the person sees that class when joining. An app declares urgency on a fixed scale; it does not choose when a phone rings.
- B. The deployment sets. An organisation decides when its people are reached, as on-call tools do. Predictable for the team, and it puts the employer in charge of a person's evening.
- C. The app sets. Each app knows its own urgency. Most apps then say everything is urgent.

Recommendation: A. The deployment's break-through class is a rule like any other: visible, recorded, and shown to the person before they join. A decide item that expires during quiet hours expires; it is not a reason to wake someone unless its urgency is in the break-through class. On a channel that cannot show a card (driving), a card is read aloud only where a rule allows a spoken answer for it (run.md D6); otherwise it waits.

What breaks it: a parent's alert about a child (C asked to be picked up). That is a household's break-through class, which A allows. It breaks if the person may not turn it off for themselves at all, which A leaves to the deployment's rule.

Decided, replacing the options above. A and C together, through the phone's own controls. The app declares each notification's urgency on the platform's fixed scale (on iOS: passive, active, time-sensitive, critical; on Android, channels and their importance), and Fiber passes it through without inventing a scale of its own. The person decides what reaches them with the phone's settings: per app, and Focus or Do Not Disturb. Fiber builds no quiet hours of its own. For the platform's own asks, the rule or the run's profile sets the urgency; the default is "one about to expire is time-sensitive, the rest active." Breaking through quiet hours is the phone's mechanism: critical needs the platform vendor's approval, and time-sensitive is a per-app switch the person can turn off; a household's pickup alert is time-sensitive. Channels the phone does not cover (the desktop client, voice in the car, email or SMS fallback) honour the same urgency; which channel is used is reach's (#5741). A managed work app or work profile gets its own notification settings from the phone (premise 6). Rejected: B, the deployment sets, which puts an employer in charge of a person's evening and is a setting no one would find; per-deployment quiet hours in Fiber, which duplicate the phone's controls in a place most people never see.

### Q4. A member leaving

Context. Amendment 3, as first written, gave the owner the data when a member leaves (this decision replaced it), and ends the member's shares into it. Round one adds: a person's standing grants end with the membership, and mandates they own pass to the owner until someone is named (Q5). Open: the leaver's private audience, runs acting for them, and a household of two equals splitting up, where the owner is "A and B" and neither can be the one who keeps everything.

Options.
- A. Amendment 3 as written. The owner keeps everything, including the leaver's private audience. Right for a company with legal holds. In a household it means one adult keeps the other's private notes.
- B. A person's private audience is theirs. On leaving they take an export, and the deployment deletes it, unless its data policy holds it (an organisation, a legal hold), which the person sees when joining. Shared audiences stay.
- C. B, and co-owners split. A co-owner may leave alone at any time, without the other's agreement, and takes their private audience and a copy of every shared audience they belonged to. The remaining co-owner keeps the deployment. Nobody removes a co-owner; a co-owner only leaves.

Recommendation: C, which amends amendment 3. The default follows the data policy: an organisation's keeps (A), a household's lets go (B). Leaving never needs another person's approval, because a person leaving an abusive household must not need the abuser's yes; for the same reason, leaving can be done quietly, with the others told it happened and not before. Runs acting for the leaver end, recorded as ended because the principal left. Children's audiences are Q6's, not split by this rule.

What breaks it: the shared copy. A leaving co-owner taking a copy of the household's shared audiences takes B's half of shared history too. That is the paper equivalent of both keeping the photo albums, and it is the default; a deployment may set its data policy to keep shared audiences on leaving, as a rule both agreed to.

Decided, replacing the options above. The platform encodes no leaving policy; it gives the primitives one is written with. Who keeps what differs by company, household and jurisdiction, so it is the deployment's policy, and the household and company setups are what apps ship, not platform rules; Fiber ships developer examples of both (round two Q6).
1. Membership ending is a recorded event that apps and policies act on.
2. Each audience carries a disposition for a member's leaving: kept, given to the leaver as an export, deleted, or deleted after a review. The deployment sets it; an app may propose a default for its own data.
3. Export of an audience.
4. Purpose-scoped access: a grant naming one recorded purpose, its items or audience, and an expiry, logged per read and visible to the people whose data it covers while it is live. It is amendment 10's moderation access and the company's review before deletion.
5. On membership ending, runs acting for the leaver end ("principal left") and grants they made end with their leases (run.md D3, amendment 6).
6. The policy is readable before joining: an invitation shows it.
One guarantee stays, as a primitive, not a policy: anyone may end their own membership. Membership is a delegation, and a delegation can always be renounced by its holder, as a person can always leave a Slack workspace or a Google family. What happens to the data then is the policy's; the leaving is not. It covers a person leaving an abusive household. Rejected: a platform rule for who keeps private and shared data, which is policy that differs by deployment and jurisdiction.

### Q5. The helper reading client content

Settled by Q4's primitive 4. H reads client content only under a purpose-scoped grant: one recorded purpose, the items or audience, an expiry, logged per read and visible to R while it is live. Who may grant it (R, or someone the owner's rule names) and whether a client's consent is also required (a law-marked rule, with round one Q6's consent record) are the deployment's policy. Diagnostics without content (errors, run logs with content references and hashes, usage; run.md D7) need no grant.

### Q6. Children

Context. By the Q4 rule the platform gives primitives, not policy. The decisions so far already give: a limited member who may ask but not approve or spend (round one Q2), a parent's read edge into a child's audience under a recorded rule (Q3), law-marked rules that stay on with the check off (round one Q4), and leases with a lifetime (amendment 6). Consent ages and what changes at majority differ by jurisdiction (13 in the US for online services, 13 to 16 under GDPR, 18 for majority in most places).

The primitives children add:
- An attribute on an account recording a date such as majority, with its source: the identity provider where it carries one (Apple and Google family accounts), otherwise the statement of the person who set it, recorded as theirs.
- Rules and read edges that end or begin on a date, which leases already give.

Options.
- A. Primitives only. The platform sets no child protection itself. A household template, the default when a household is set up, sets the protections (no spending, no outside contact without a parent's grant, no ask answered on the child's behalf by a run), marks them like law, and ends the parents' read edge at majority. A jurisdiction's rules ship as templates too.
- B. Primitives plus a fixed floor. The platform itself enforces a few protections for any account marked a minor, whatever the template: no spending, no outside contact without a parent's grant. Nothing a household does removes them. Safer if a template is missing or edited; it puts one jurisdiction's idea of childhood in the platform, and a 17-year-old with a summer job cannot be paid through it.
- C. Children through a provider's family account only. Fiber inherits Apple's or Google's controls. Consistent with premise 4; households across providers, or with none, have no children.

Recommendation: A. It is the Q4 rule applied, and the template being the household default means a family that never opens settings still has the protections. A law-marked rule can be removed only by the owner's separate recorded act (amendment 5), so a protection is never lost by accident.

What breaks it: a household that edits the template and removes a protection. That is the owner's recorded act and visible to the other adult (D5). Whether a child's protections may be removed at all is a jurisdiction's question, which its template answers.

Decided. A, primitives only, with no templates. The platform sets no child protection itself, and Fiber ships no default household, company or child setup. It ships developer examples instead: a household example with child protections (no spending, no outside contact without a parent's grant, no ask answered on the child's behalf by a run, those rules marked like law, the parents' read edge ending at majority) and a company example. An app that creates a household or child accounts owns that setup and its rules, and the duties that come with children's data fall on it as the service's operator. Two framework guarantees keep an app's protections in force: installing or upgrading an app never loosens a rule already in force (app.md decision 4), so a second app cannot weaken them, and a law mark is removed only by the owner's separate recorded act (amendment 5). Wherever this chapter says a setup or default is shipped, an app ships it; Fiber ships examples. Rejected: B, a fixed platform floor for minors, which puts one jurisdiction's idea of childhood in the platform; C, children only through a provider's family account, which leaves households across providers, or with none, without children.

## Framework guarantees

Fiber provides primitives and encodes no policy. These few are Fiber's behaviour as shipped, below any app's setup, because each is what makes the primitives checkable or safe. No app's configuration and no deployment's policy turns one off. A developer who forks Fiber can, so these are framework behaviour, not promises enforced against an app's own author (app.md decision 9).

- Only a person's own request starts an agent-built connector, never an inbound message (app.md amendment 1). An inbound message is a stranger's text; if a setup could let one start a build, an outsider's email could get code installed.
- Premise 2's three limits: every grant traces to the owner through recorded steps; no one hands on more than they hold; "a card addressed to a named account is answered by that account, or by a delegate that account named, never by one the system picks." Delegation is checkable only if these hold everywhere.
- Outsiders have no powers: "their messages are arrivals, never answers to a card, never approvals, never loosening" (round one Q6). It follows from premise 1, identity by credential.
- Fail closed. An expired platform ask is never a yes: the act does not happen, and the ask is recorded as expired, not as a refusal (run.md D6). A call that cannot be judged holds as a logged ask (amendment 6). An app's own asks are opaque to Fiber; their expiry is reported to the app as expired, for the app to interpret.
- A bot's reach: "A bot's rights in a source never exceed what the run's audience may see" (D7 amendment 4). Otherwise a run reads through its bot what its audience may not.
- An answer binds to what was seen: an edit voids answers given to the old version (round two Q2, from run.md D6). A yes to one payment must not approve another.
- Anyone may end their own membership (round two Q4). Membership is a delegation, and its holder can always renounce it; what happens to the data is the policy's.

- Installing or upgrading an app never loosens a rule already in force (app.md decision 4, amendment 4's diff-asks). An upgrade that asks for more asks a person; one that changes nothing or tightens goes through silently. If this were policy, an app's author would choose its own limits, and one app's update could weaken the protections another app set up (round two Q6).

- The law mark: a law-marked rule stays on when the check is off and through any bulk loosening, and removing the mark is always a separate recorded act, visible to the people it affects (amendment 5). Who may remove it is named on the rule, as for any rule's approvers, defaulting to the owner (round one Q4 as revised). Whoever is named must be a person; it is never delegated to an agent account, which may have been steered by text it read. Every protection an app marks like law rests on it.

- Consent comes only from the person: their own answer, or a guardian's, or an outsider's proof of their address with a one-time code (round one Q6). It is never given by an agent account on anyone's behalf, whatever a delegation says. Likeness, voice, marketing and data retention are consents.

- New work starts in the narrowest audience of what started it: a lead's text starts in that lead's audience, and an arrival in one person's channel starts in that person's private audience. Widening is a release (premise 3) by the person whose content it is. An agent proposes the release; it never makes the release itself.

Deferred with hosting other authors' apps (app.md decision 9): host floors, which a host sets and its tenants only tighten (amendment 10). A floor a tenant could loosen is not a floor.

## Later rounds

| Question | Waits on |
|---|---|
| Order, grouping and the combined view across deployments, labelled by origin | Q1 (where the merge happens), D3 |
| What a sender sees: delivered, read, answered; and whether that is itself visible to the audience | Q3 |
| A guest's stay ending: links revoked, memory of the stay, what the guest may keep | Q3, Q6 |
| Who may grant a share across deployments, what it carries, and how it is revoked | Q1, Q3; the two-owners mechanism (#5740, #5745) |
| Access to shared stores (people, calendar, files, media) by app and by audience; merging A's Google and B's iCloud contacts | Q3, D7; then #5742 |
| Who installs, upgrades and removes an app | Q2 |
| Who approves an agent-built connector's manifest (amendment 1): the owner, the helper, or a check | Q2, Q4 |
| Consent as a recorded fact: likeness, voice, marketing, data retention; which only the person may give | Q6 |
| Acting at one person's request on another's account (C asks, A's account pays, recorded as A's act at C's request), and the sender of record for words R dictated | Q2, Q5; #5737 for the log |
| An organisation's directory: joining and leaving from its identity provider, nested deployments inheriting members | Q1, Q2; then #5746 |
| Compliance on a personal phone holding a business deployment (D3's owed gate) | Q1; then #5741, #5742 |
| A host's moderators reading a deployment's media for one recorded purpose (amendment 10) | Deferred with hosting (app.md decision 9) |
