# How people are modelled: identity, teams, audiences, who answers

Fiber ticket: aakshintala/fiber#5739. Written by design.

## Question


**How are people modelled?** Identity and login, teams, audiences (who may see a subject), who answers an ask (one, either, or both), and acting on someone's behalf.

## Premises

1. Who is asking comes from a credential, never from an argument, a message's claim or a model's reading of it. A text from a client's number is evidence about who sent it, not proof. Yard holds this for roles and lanes, and it holds for people too.
2. Most people a deployment deals with have no account in it: leads, the plumber, the babysitter, the other side's agent, a lawyer emailing a draft, a podcast guest. They outnumber members in every paper app except the factory.

## Decisions

The decisions are stated in what a person sees: an app, a work profile, a person, an ask. Most people never learn the word deployment. They install an app, and for a solo user or a household the deployment is that install. Where deployments differ, the person sees them as the phone shows them: a separate work app or work profile. The deployment is named only where it is the mechanism.

### 1. A person is a member record in each deployment; Fiber runs no identity service

Each deployment holds its own list of members. Fiber verifies identity through services that already exist and runs none of its own. A member signs in with a passkey the deployment enrols, which needs no provider because the deployment holds only the public key, or through an identity provider the deployment configures (Google, Apple, an organisation's single sign-on). An organisation points its deployments at its provider and gets joining and leaving from its directory. A household enrols passkeys and needs nothing outside. A hosted Fiber identity service, if one comes, is one more provider.

Outside accounts (a Google account, an iCloud account, the realtor's listing-service login) are credentials linked to the member and used by connectors. They are not the member's identity. Bot identities (a Jira bot user, the assistant's own email address, a GitHub App) are accounts the deployment holds in outside systems, each owned by a member and linked to the deployment, not to a person.

The person across deployments exists only in their client, which holds one sign-in per deployment. Leaving one deployment touches no other. Whether a nested deployment inherits its parent's members and provider is a setting on the nesting, on by default (`app.md`, amendment 3).

The cost: a person on a new laptop sees one app or work profile at a time until they sign in to each. Proving to one deployment that its member is the same person as another deployment's member, when a share names them, is carried by the two-owners introduction and is the protocol chapter's to make safe (aakshintala/fiber#5745).

Rejected: one global Fiber account that joins deployments, as Discord and GitHub accounts do. It needs someone to run the identity service, and it joins a person's household, business and employer under one key an employer's policy cannot reach. Rejected: the outside identity provider as the identity. A family would depend on Google to sign in to their own house, and a child or a guest with no provider account would have no way in. It stays as a sign-in method a deployment may configure.

### 2. One kind of account; authority comes by recorded delegation from the owner

Person or bot is a property of an account, not a different kind of actor. Authority comes only by recorded delegation from the owner, as a company's does once it is written down for access control. The platform holds three limits, none of them about bots:
- every grant of authority traces back to the owner through recorded steps;
- no one hands on more than they hold;
- an ask addressed to a named account is answered by that account, or by a delegate that account named, never by one the system picks.

How far bot accounts are restricted is the deployment's to set, and the default restricts them.

The owner of a deployment is one entity: a person, a couple, the parents or a company. It is not necessarily one person. Which people act for it, and by what rule, is decision 3.

Rejected: two kinds of account, with authority (owning, loosening, removing a law mark, granting a mandate) held only by people. Authority is delegated top-down for roles as for people, so a separate kind adds a second mechanism without adding a guarantee. The risk of a bot steered by text it reads is met by default restrictions and by each rule's approvers (`app.md`, decision 5).

### 3. What a person may do is separate from what they may see

An audience says what someone sees (decision 5). Powers say what they may approve, spend, tune or administer, and a power is a grant traced to the owner (decision 2). The realtor's helper administers and sees no client content. A child sees the household's audience and approves nothing.

Named standings (owner, member, limited member, guest, administrator) are presets that set powers and audiences together, so the common case reads like Slack. The platform defines no standings of its own. The standings, and the owner's rule ("either" for most things, "both" to remove a member), are presets an app ships, and Fiber's developer examples show them (decision 12). An organisation may add bundles of its own without a second mechanism. Who approves a particular action stays the rule's (`app.md`, decision 5).

Rejected: one role bundling powers and audiences, as Slack, Google Workspace and Apple Family Sharing do. The helper, an IT administrator and an outside auditor each need one without the other.

### 4. Each deployment keeps its own inbox

Each deployment has its own inbox. The person's client may show them merged, or merged by schedule ("work stops at 6"). A deployment may refuse to be merged and require its own managed client, as Android's work profile and iOS managed apps do. Where a work deployment allows it, the personal inbox may show a count of what is waiting at work, without its content.

Rejected: one inbox per person across every deployment. It removes the line between work and home that a person needs to keep.

### 5. Audiences, and memory read by the principal's access

An audience is a named set of members and contacts. It may contain another audience (Household contains Adults), and it may be readable by another audience under a recorded rule that its own members can see ("Adults may read the child's audience"). People make audiences, and a kind of work may make one per piece of work, such as a lead's audience, created by the lead's first message. Every thread, record, memory item and run carries one audience. Audiences are cheap: a per-lead audience costs a row, not a decision. An item that two audiences which do not nest should each partly see (a school letter for the adults and the child) becomes two pieces of work linked to one arrival (`app.md`, amendment 9).

A run reads an item when its principal may read it and the item's audience includes the run's audience, or is readable by it under a recorded rule. The runtime enforces this at the memory and tool read, before anything reaches the model (`run.md`, decision 8). Alone with the assistant, an adult's run reads that adult's private memory, the adults' shared memory, the household's and the public. A run speaks only within its audience, fixed in its start record (`app.md`, amendment 8).

Content from an audience narrower than the run's reaches it only by release. In a shared thread the run never loads narrower memory itself. A separate private run, acting for the principal with the principal's audience, looks for relevant narrower memory and asks the principal privately ("I have something from your notes on X. Use it here?"). The private run's output goes only to the principal, as an ask showing the exact text to be shared, never back to the shared run, so the shared run cannot probe private memory through its answers. A yes releases that one item into the wider audience, and only then does the shared run see it.

Every memory item carries the audience of the run that wrote it, stamped at write and never edited. A release does not relabel the item. It writes a share record (item, target audience, who said yes, when) as a log event, and revoking deletes the share. Who may release an audience's items is a rule naming its approvers. An app's household setup ships this default: an adult's private memory is that adult's to release; the adults' shared memory is either adult's, and a rule may require both; a child's private audience is the reading parent's to release.

Rejected: memory fixed to the run's audience. "What did we decide about the insurance?" becomes unanswerable outside the adults' screen. Rejected: asking after loading narrower memory into the shared run. It leaks by inference: a surprise gift steers the reply without being quoted.

### 6. Turning the check off, and who loosens a rule

Turning the check off for the whole deployment is loosening every rule at once (`app.md`, decision 5). Each rule stays on until its own approvers agree, and law-marked rules stay on regardless. Which rules are marked like law is the app's setup (decision 12). For a solo realtor that is one yes. For a household it is both adults for the rules that need both, and either adult for the rest.

Every rule names who may loosen it, and a rule that names no one is the owner's to loosen. The default for a rule approved by a check (CI is green) is the owner's to loosen, by the owner's rule. Who loosens traces to whoever was given the approval (decision 2), not to who holds the owner title.

The check may also be turned off for one account or one audience only ("no approvals in my own work"), as a standing grant over that scope. It never touches anyone else, so a household can run different rules for each person.

Both are recorded. The record of every run says what is off, and every decision in the log shows it (`run.md`, decision 5).

Rejected: the owner turns the check off alone. In a household whose owner is one adult, that adult could switch off the rule that a payment above 1,000 needs the other.

### 7. Mandates are the owner's, with a named owner, as leases

A mandate lets a run act for the organisation or the household rather than for one person (`app.md`, decision 7, item 4). It is the owner's: granted under the owner's rule by whoever the owner delegated that to, and never wider than that authority (decision 2). It names an owner, an account or an audience, who answers asks the mandate does not cover and may be reassigned. It survives any one person leaving. A mandate names where its asks go when its named owner leaves; the default is the deployment's owner until someone is named. Every mandate is a lease whose lifetime the granter sets (`app.md`, amendment 6), so a forgotten mandate expires.

A person's own standing grant is different: it acts for that person and ends with their membership. A family uses both. School dates on the shared calendar are a household mandate owned by Adults; the electricity bill is one adult's grant.

Conflicting mandates (a merge mandate and a code freeze) need an ordering rule, which is coordination's (`coordination.md`, premise 4 and decision 7).

Rejected: mandates owned by their granter, which stop a factory when an engineer leaves. Rejected: no mandates in households, which makes a shared chore stop when one adult leaves.

### 8. People with no account are contacts

An outsider is a contact, known by a channel address (a phone number, an email address, an agent link) or by a link the deployment issued. A contact is in exactly the audiences the work gives them (one lead, one client, one evening's babysitting), and has no powers. Their messages are arrivals: never answers to an ask, never approvals, never loosening. Contacts are people the deployment knows about, not people who know the deployment.

A link is a bearer capability: one audience, expiring, revocable, logged per use. A link may be bound to a device and may tell its holder when it is opened, by settings. The default for a long-lived link asks for the one-time code again on a new device, and tells its holder when it is opened.

Where an outsider must stand behind something (a signature, consent to a voice clone), they prove control of the address once with a one-time code, and the deployment records that proof with the consent.

A member may invite a contact to be a guest or a member, keeping their audiences and history. A contact who is a member elsewhere stays a separate identity until linked. Linking by an identity their own provider vouches for (decision 1) is a later round, with the two-owners work.

Rejected: a light account for every outsider, as Slack Connect and Notion guests have. Most leads will not sign in to ask whether a house is available, so the app loses them at the first message. Rejected: outsiders outside the people model, reached only through connectors. Client pages, sitter links and consent then have nowhere to live.

### 9. An ask that several people must answer

An ask needing several answers (`app.md`, amendment 6) shows in each approver's inbox with the answers so far. The rule decides the end: either needs one yes, both needs every yes, and any no ends an ask that needs both. An edit voids answers given to the old version and asks the others again with the edit shown, since an answer approves the exact arguments it saw (`run.md`, decision 6). An expired ask is recorded as expired for each approver who did not answer. A fallback ("both, or either alone after 3 days") is a loosening, agreed by the other approvers when the rule is set (decision 6).

Rejected: sealed answers, hidden until every answer is in. Sealed judgements (hiring panels, board votes, blind review) are app content, not approvals of an act. Rejected: passing the ask from one approver to the next, which orders two equals.

### 10. Notifications: the app declares urgency, the person decides with the phone's controls

The app declares each notification's urgency on the phone platform's own scale (on iOS: passive, active, time-sensitive, critical; on Android, channels and their importance). Fiber passes it through and invents no scale of its own. The person decides what reaches them with the phone's settings: per app, and Focus or Do Not Disturb. For the platform's own asks, the rule or the run's profile sets the urgency. The default is time-sensitive for an ask about to expire, and active for the rest.

Breaking through is the phone's mechanism. Critical needs the phone vendor's approval. Time-sensitive is a per-app switch the person can turn off; a household's pickup alert is time-sensitive. Channels the phone does not cover (the desktop client, voice in the car, email or SMS) honour the same urgency. Which channel is used is `reach.md` decision 4's. A managed work app or work profile gets its own notification settings from the phone (decision 4).

Rejected: the deployment sets when its people are reached. It puts an employer in charge of a person's evening, and it is a setting no one would find.

### 11. Leaving: primitives, not a policy

Who keeps what when a member leaves differs by company, household and jurisdiction, so it is the deployment's policy. Fiber encodes none. It gives the primitives a policy is written with:
1. Membership ending is a recorded event that apps and policies act on.
2. Each audience carries a disposition for a member's leaving: kept, given to the leaver as an export, deleted, or deleted after a review. The deployment sets it; an app may propose a default for its own data.
3. Export of an audience.
4. Purpose-scoped access: a grant naming one recorded purpose, its items or audience, and an expiry. It is logged per read and visible, while it is live, to the people whose data it covers. A host's moderation access (`app.md`, amendment 10) and a company's review before deletion both use it.
5. When a membership ends, runs acting for the leaver end, and grants the leaver made end with their leases (`app.md`, amendments 6 and 8).
6. The policy is readable before joining: an invitation shows it.

Household and company setups are what apps ship, not platform rules. Fiber ships developer examples of both (decision 12).

Anyone may end their own membership. This is a primitive, not a policy: membership is a delegation, and its holder can always renounce it, as a person can always leave a Slack workspace or a Google family. What happens to the data is the policy's; the leaving is not. It covers a person leaving an abusive household.

The realtor's helper reads client content only under a purpose-scoped grant, visible to the realtor while it is live. Who may grant it, and whether a client's consent is also needed, are the deployment's policy. Diagnostics without content (errors, run logs with content references and hashes, usage; `run.md`, decision 7) need no grant.

Rejected: a platform rule for who keeps private and shared data. That is policy, and it differs by deployment and jurisdiction.

### 12. Children: primitives, and developer examples instead of setups

The platform sets no child protection itself, and Fiber ships no default household, company or child setup. Children add two primitives:
- an attribute on an account recording a date such as majority, with its source: the identity provider where it carries one (Apple and Google family accounts), otherwise the statement of the person who set it, recorded as theirs;
- rules and read edges that end or begin on a date, which leases already give.

Fiber ships developer examples: a household example with child protections, and a company example. The household example's protections are no spending, no outside contact without a parent's grant, and no ask answered on the child's behalf by a run, with those rules marked like law and the parents' read edge ending at majority. An app that creates a household or child accounts owns that setup and its rules, and the duties that come with children's data fall on it as the service's operator. Two framework guarantees keep an app's protections in force (decision 13): installing or upgrading an app never loosens a rule in force, so a second app cannot weaken them, and a law mark is removed only by a separate recorded act. Wherever this chapter says a setup or default is shipped, an app ships it; Fiber ships examples.

Rejected: a fixed platform floor for minors. It puts one jurisdiction's idea of childhood in the platform. Rejected: children only through a provider's family account. Households across providers, or with none, would have no children.

### 13. Framework guarantees

Fiber provides primitives and encodes no policy. These few are Fiber's behaviour as shipped, below any app's setup, because each one makes the primitives checkable or safe. No app's configuration and no deployment's policy turns one off. A developer who forks Fiber can, so they are framework behaviour, not promises enforced against an app's own author (`app.md`, decision 9).
- Only a person's own request starts an agent-built connector, never an inbound message (`app.md`, amendment 1). Otherwise an outsider's email could get code installed.
- Decision 2's three limits hold everywhere: every grant traces to the owner through recorded steps; no one hands on more than they hold; an ask addressed to a named account is answered by that account, or by a delegate it named, never by one the system picks. Delegation is checkable only if these hold.
- Contacts have no powers. Their messages are arrivals, never answers to an ask, never approvals, never loosening (decision 8). This follows from premise 1.
- Fail closed. An expired platform ask is never a yes: the act does not happen, and the ask is recorded as expired, not as a refusal (`run.md`, decision 6). A call that cannot be judged holds as a logged ask (`app.md`, amendment 6). An app's own asks are opaque to Fiber; their expiry is reported to the app as expired, for the app to interpret.
- A bot's rights in a source never exceed what the run's audience may see (`app.md`, decision 7, item 4). Otherwise a run reads through its bot what its audience may not.
- An answer binds to what was seen: an edit voids answers given to the old version (decision 9). A yes to one payment must not approve another.
- Anyone may end their own membership (decision 11).
- Installing or upgrading an app never loosens a rule already in force (`app.md`, decision 4 and amendment 4). An upgrade that asks for more asks a person; one that changes nothing or tightens goes through silently.
- The law mark. A law-marked rule stays on when the check is off and through any bulk loosening. Removing the mark is always a separate recorded act, visible to the people it affects (`app.md`, amendment 5). Who may remove it is named on the rule, as for any rule's approvers, and the default is the owner (decision 6). Whoever is named must be a person, never an agent account, which may have been steered by text it read. Every protection an app marks like law rests on it.
- Consent comes only from the person: their own answer, a guardian's, or a contact's proof of their address with a one-time code (decision 8). An agent account never gives it on anyone's behalf, whatever a delegation says. Likeness, voice, marketing and data retention are consents.
- New work starts in the narrowest audience of what started it. A lead's text starts in that lead's audience, and an arrival in one person's channel starts in that person's private audience. Widening is a release (decision 5) by the person whose content it is. An agent proposes the release; it never makes the release itself.

Deferred with hosting other authors' apps (`app.md`, decision 9): host floors, which a host sets and its tenants only tighten (`app.md`, amendment 10). A floor a tenant could loosen is not a floor.

Rejected: any of these as policy that an app or a deployment sets. An app's author would then choose its own limits, and one app's update could weaken the protections another app set up.

## The inbox (#5750)

**What is a person's inbox?** Within a deployment (decision 4), it is the one place where everything addressed to a person lands, from every app and every role:
- things to decide (questions, approvals, permission asks);
- things to read (reports, research findings);
- threads where someone is waiting on them;
- things they asked to be reminded of.

It replaces yard's Needs you page, which lists only threads where the person owes the next post, so a report to read has nowhere to show (yard console, 2026-12-07).

To settle:
- the kinds of item, and how each one leaves the inbox: answered, read, done, snoozed or expired;
- order and grouping;
- what the sender sees: delivered, read, answered;
- how notifications follow from it;
- how it works with several people. An ask that one, either or both must answer appears in each of their inboxes, and it leaves the other inbox when one answers;
- how audiences limit what shows.

## Open

- What the inbox holds. Two texts disagree, and this is to settle. This chapter's first draft decided: "The inbox holds only the platform's own asks: questions a run's permission check puts to a person (run.md D5 step 4), and asks a person started that wait on others. Only an answer to one of these is an approval, recorded with its provenance (run.md D6). Apps' items are opaque to Fiber. An app may use the platform's notification service: the platform delivers the item to the person's devices, under the phone's notification settings (Q3), and returns any response to the app as an arrival, which is input to the app and never an approval." It rejected "app items in the inbox with platform properties (C), which builds a second notification centre on top of the phone's." `reach.md` decision 4 says: "When something needs a person (an ask addressed to them, a thread waiting on them, a reminder), the platform decides whether, when and how urgently they are told" and "With no delivery installed, a notice still waits in the person's inbox." The inbox section above also lists things to read and reminders.
- Quiet hours. Two texts disagree, and this is to settle. This chapter's first draft decided: "Fiber builds no quiet hours of its own." It rejected "per-deployment quiet hours in Fiber, which duplicate the phone's controls in a place most people never see." `reach.md` decision 4 says the platform "applies the person's settings: quiet hours, urgency, a reminder when an ask goes unanswered, and moving to another channel after a time", and rejects client-side notification because "quiet hours and reminders are rebuilt per client and do not apply to email or SMS".
- Order, grouping and the combined view across deployments, labelled by origin.
- What a sender sees (delivered, read, answered), and whether that is itself visible to the audience.
- A guest's stay ending: links revoked, memory of the stay, and what the guest may keep.
- Access to shared stores (people, calendar, files, media) by app and by audience, and merging two people's contacts held with different providers.
- Who installs, upgrades and removes an app.
- Who approves an agent-built connector's manifest (`app.md`, amendment 1): the owner, the helper, or a check.
- Consent as a recorded fact: which consents only the person may give.
- Acting at one person's request on another's account (a child asks, an adult's account pays, recorded as the adult's act at the child's request), and the sender of record for words a person dictated.
- An organisation's directory: joining and leaving from its identity provider, and nested deployments inheriting members.
- Compliance on a personal phone holding a business deployment (`app.md`, decision 3).
- Linking a contact who is a member elsewhere (decision 8).
- A host's moderators reading a deployment's media for one recorded purpose. Deferred with hosting (`app.md`, decision 9).
