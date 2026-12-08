# Landscape check for Fiber v0.0.2, December 2026

Researched 2026-12-07 from official docs, repos and announcement posts. Each claim cites a URL. UNCONFIRMED means no primary source was found, or the source could not be read in full. A few claims rest on secondary sources such as TechCrunch or vendor blogs, and each one says so.

The page has two parts. Part 1 compares Fiber with hosted agent platforms, and was written when Fiber v0.0.2 was framed as a hosted platform. Part 2 compares it with open-source agent frameworks, which is what Fiber v0.0.2 now is.

# Part 1: hosted agent platforms

The seven points are Fiber's own claims, from `chapters/app.md`, `chapters/run.md` and `working/people-frontier.md`:

1. Many people in one deployment, with private and shared memory in named nested audiences, and narrower content released into a shared thread only by its owner.
2. Authority by recorded delegation. Person and bot are one kind of account. Approvals carry provenance. Grants are scoped by arguments and are leases. Mandates belong to the organisation and have a named owner.
3. A permission check on every tool call: rules, then grants, then a reviewer model, then a person. The inbox holds only platform asks.
4. Contacts: people with no account, reached through scoped, expiring links, with no powers.
5. Third-party apps installed by people who never see the platform. The platform gives primitives, not policy, plus guarantees no app can override.
6. Identity from existing providers, and no identity service of Fiber's own.
7. Content stored by reference in an append-only log. Credentials never enter the run.

## Summary

No product covers Fiber's distinctive layer. Every product checked is built either for one operator or developer, or for an enterprise IT department working through its own directory. Some consumer agents (Grok Bot, Instinct, Meta Muse) reach a person or a small team, but they give that team roles and switches, not audiences or delegation. None of them has all of these:

- a deployment shared by a household or small firm, with private and shared memory under one read rule
- recorded delegation chains
- people with no account
- third-party apps installed by people who never see the platform, under guarantees an app cannot override

Points that are commodity:

- Point 6, identity from existing providers. Every enterprise stack and Grok Bot does it. Microsoft goes further and is the identity provider.
- The credential half of point 7. AgentCore Gateway and Identity, Google's Agent Identity auth manager, and Grok Bot's Vault all keep secrets out of the model's context.
- The rules half of point 3. AgentCore Policy checks every tool call outside the agent's code, using default-deny Cedar rules that can test the call's arguments. Every product has per-tool confirmation (ADK, Bedrock Agents, Agno, Muse, Grok Bot).

Points that are open:

- Point 1, audiences and release. The nearest are flat per-user scopes (Agno `user_id`, AgentCore `actorId` namespaces, Memory Bank scope, ADK `user:` and `app:` prefixes) and permission-trimmed retrieval in Microsoft 365 Copilot and Gemini Enterprise.
- Point 2, delegation. Microsoft's Entra Agent ID is the nearest, with a required human sponsor and time-limited access packages. Nobody enforces "no one hands on more than they hold", argument-scoped leases, or answer provenance.
- Point 4, contacts. No product has them.
- Point 5, app guarantees. Catalogues exist (Microsoft's agent store, the Gemini Enterprise Agent Gallery, Meta Muse's connector review). All are gated by an admin or a vendor, and none states a guarantee such as "installing never loosens a rule".
- The log half of point 7. Only Muse Code has an append-only event log, and it is local and single-user. Nobody documents content by reference with erasure by tombstone.

Recommendation per point:

| Point | Recommendation |
|---|---|
| 1 Audiences | Build. No one has it, and it is the reason a household or small firm would choose Fiber. Borrow permission-trimmed retrieval from Microsoft 365 Copilot and Gemini Enterprise for the "principal may read" half, and the private chat inside a shared bot from Grok Bot. |
| 2 Delegation | Build the chain and the leases. Borrow Entra Agent ID's sponsor model: a mandate always has a named owner, passes to a fallback when the owner leaves, and is flagged when it has no owner. Also borrow time-limited access that warns its sponsor before expiry, delegated tokens that record both subject and actor, and disabling idle bots by default. |
| 3 Check order | Borrow the rule engine and build the order and the inbox. AgentCore Policy shows the shape: permit and forbid, default deny, a log-only mode before enforcing, and session-history conditions. Grok Bot's Auto-review matches the reviewer step, and its "ask first beats allow" matches rules before grants. |
| 4 Contacts | Build, kept small. No one has it, and it costs little. |
| 5 App guarantees | Build. This is the most open point. Borrow connector review before listing (Meta Muse), and the admin publish step with Private, Suspended and Disabled states (Microsoft, Gemini Enterprise). |
| 6 Identity | Borrow; it is commodity. Use OIDC, SAML through the organisation's provider, and passkeys. Consider short-lived workload certificates for bots, as Google's SPIFFE IDs do. |
| 7 Log and credentials | Borrow the credential broker (AgentCore Gateway injection, Google's auth manager, Grok Bot's Vault by reference). Build the content-by-reference log; Muse Code's local append-only log shows the resume side works. |

No point should be dropped: each is either missing everywhere or cheap to borrow. The risk is in points 1, 2 and 5, which only Fiber is attempting. They need the most design work and the strongest proof from the paper apps.

## Table

FULL, PARTLY or NONE, judged against Fiber's exact claim. "Unconf." means UNCONFIRMED.

| Product | 1 Audiences | 2 Delegation | 3 Check order | 4 Contacts | 5 App guarantees | 6 Identity | 7 Log, credentials |
|---|---|---|---|---|---|---|---|
| Agno AgentOS | PARTLY: `user_id` isolation | PARTLY: scopes, service accounts | PARTLY: scopes, confirmation, hooks | NONE | NONE | FULL: JWT from any provider | NONE |
| AWS AgentCore (with Bedrock Agents, AWS Quick) | PARTLY: `actorId` namespaces | NONE: on-behalf-of in preview | PARTLY: Cedar Policy on every Gateway call | NONE | PARTLY: builder hosts, no guarantees | FULL | PARTLY: Gateway injects credentials; no reference log |
| Google (Agent Platform, ADK, Gemini Enterprise, A2A) | PARTLY: `user:` and `app:` state, ACL search | PARTLY: agent as IAM principal | PARTLY: callbacks, confirmation | NONE | PARTLY: partner gallery, admin approval | FULL | PARTLY: auth manager broker; ADK keeps tokens in session state |
| Microsoft (Entra Agent ID, Agent 365, Copilot) | PARTLY: permission-trimmed grounding | PARTLY: sponsors, leases, subject and actor | PARTLY: Conditional Access at action | NONE (unconf.) | PARTLY: admin-gated agent store | NONE: Entra is the identity service | PARTLY: Entra tokens; activity export |
| Grok Bot (xAI / SpaceXSI, with Cursor) | PARTLY: private chats in shared bots | NONE to PARTLY: allow once or always | PARTLY: rules, Auto-review, ask | NONE (unconf.) | NONE | FULL: SSO, SCIM | PARTLY: Vault by reference |
| Instinct (personal agent) | NONE (unconf.) | NONE | Unconf. | NONE | NONE | Unconf. | Unconf. |
| Meta Muse (and Muse Code) | NONE (unconf.) | NONE | PARTLY: approve before send, publish, spend | Unconf. | PARTLY: reviewed third-party connectors | Unconf. | Muse Code: local append-only log |

## Products

### Agno AgentOS

What it is: a runtime that a developer deploys on their own infrastructure, with a hosted control plane for operators (https://docs.agno.com/agent-os/introduction). The user is a developer. It hosts the developer's own app for its end users over REST, MCP, A2A, AG-UI, Slack and other channels, with no marketplace or third-party install.

1. PARTLY. `AgentOS(user_isolation=True)` scopes sessions, memories and stored components to the JWT `sub` claim, and admins bypass it. Shared knowledge has no `user_id`. There are no groups or audiences. Sharing between users "requires an application policy" (https://docs.agno.com/agent-os/security/authorization/user-isolation). Memory is keyed by `user_id` (https://docs.agno.com/memory/agent/overview). The shared, agent-learned Culture feature was removed in v3, according to a search summary of https://docs.agno.com/culture/overview (UNCONFIRMED).
2. PARTLY. Scopes have the form `resource:action` or `resource:<id>:action`, and roles are named bundles of scopes (https://docs.agno.com/agent-os/security/authorization/scopes, https://docs.agno.com/agent-os/security/authorization/overview). Service accounts hold `agno_pat_` tokens and appear as principal `sa:<name>` (https://docs.agno.com/agent-os/security/overview). An approval lists the agent, tool, arguments and the user who requested it. The approver, channel, time, expiry and argument scoping are not documented (https://docs.agno.com/agent-os/approvals/overview).
3. PARTLY. Scopes are checked per endpoint, and MCP tool calls are checked against the scopes of the matching route (https://docs.agno.com/agent-os/mcp/mcp). A tool may set `requires_confirmation` or `external_execution`, and pre-hooks and post-hooks act as guardrails (https://docs.agno.com/hitl/overview). There is no reviewer model, no fixed order and no personal inbox.
4. NONE. Channel interfaces verify their own webhooks, and there are no expiring links (https://docs.agno.com/agent-os/security/overview).
5. NONE. Without verified authentication, user controls are "advisory only" (same page). Custom routes must apply isolation themselves (https://docs.agno.com/reference/agent-os/jwt-middleware, from a search summary).
6. FULL. It accepts JWTs from its own control plane, the developer's backend, or a provider such as WorkOS, Auth0 or Okta, verified through JWKS (https://docs.agno.com/agent-os/middleware/jwt). It also issues its own service-account tokens.
7. NONE. Storage is a database the developer configures, with ordinary deletes. No outbound credential broker is documented.

What Fiber would borrow:

- A scope grammar with a resource id, such as `agents:my-agent:run`.
- A hidden tool parameter that the server fills from the verified subject, so the model cannot spoof it.
- A lesson: isolation that turns off when authentication is missing is the opposite of failing closed.

### AWS: Bedrock AgentCore, Bedrock Agents and AWS Quick

What it is: AgentCore is a set of managed services for developers and platform teams in their own AWS account: Runtime, Identity, Memory, Gateway, Policy, Evaluations and Observability. A builder can serve its own customers, who never see AgentCore. There is no app store or install model.

- Runtime gives each session its own microVM. On platform V2, a session is pinned to the user who created it, identified by JWT `sub` and `iss` (https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-sessions.html).
- Identity is a directory of agent workload identities plus a token vault for OAuth tokens and API keys. The vault releases a token only to a proven workload identity (https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/key-features-and-benefits.html).
- Gateway turns APIs into MCP tools, handles inbound authentication and injects outbound credentials per target. It also forwards MCP elicitation to the client (https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-mcp-elicitation.html).
- Policy evaluates every request through a Gateway against Cedar or Dogwood policies, outside the agent's code. Policies can test user identity and tool inputs, and can be written in natural language and checked by automated reasoning (https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html). Policy was announced in preview at re:Invent 2025 (https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-bedrock-agentcore-policy-evaluations-preview). Its general availability is UNCONFIRMED.

1. PARTLY. Short-term memory events carry `actorId` and `sessionId`. Long-term memory goes into hierarchical namespaces such as `/strategy/{id}/actor/{actorId}/session/{sessionId}/` (https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-organization.html). There is no audience-cover rule and no recorded release. AWS Quick, the successor to Amazon Q Business, filters retrieval by document ACLs synced from the source, by default every 24 hours (https://aws.amazon.com/blogs/machine-learning/restrict-access-to-sensitive-documents-in-your-amazon-quick-knowledge-bases-for-amazon-s3/, https://docs.aws.amazon.com/quicksuite/latest/userguide/what-is.html).
2. NONE. The December 2026 release notes list "Agent and workload identity (Preview)" with on-behalf-of token exchange, and matching agent identity in policies (https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html). How they work is UNCONFIRMED. There are no leases, no limit on handing on authority, and no mandates. Bedrock Agents' user confirmation records CONFIRM or DENY, with no approver, device or time (https://docs.aws.amazon.com/bedrock/latest/userguide/agents-userconfirmation.html).
3. PARTLY. Policy is a default-deny check on every Gateway call: a call needs a `permit` and no `forbid`, and a log-only mode comes before enforcing. Temporal policies can require, for example, that an approval happened earlier in the session, or keep a running total under a budget (https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-temporal.html). There is no reviewer model and no inbox. An ask is an MCP elicitation returned to the calling client. Bedrock Agents' return of control hands an action back to the app (https://docs.aws.amazon.com/bedrock/latest/userguide/agents-returncontrol.html).
4. NONE. Every user arrives with a JWT from a provider.
5. PARTLY. Policy gives guardrails that sit outside the agent's code, but none of Fiber's guarantees.
6. FULL. Inbound JWT authorizers and OAuth credential providers delegate to outside providers (https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity-overview.html).
7. PARTLY. Gateway keeps credentials outside the model's context. The SDK decorator `@requires_access_token` does hand the raw token to agent code (https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity-authentication.html). There is no reference log. Memory records have a TTL.

Products built on it:

- AWS Transform's agent builder toolkit: custom agents are built in Kiro, deployed to AgentCore Runtime, and invoked by Transform (https://aws.amazon.com/blogs/migration-and-modernization/simplify-how-you-build-and-publish-custom-agents-with-aws-transform-agent-builder-toolkit/).
- Swisscom's internal developer agents (https://aws.amazon.com/blogs/alps/how-swisscom-accelerates-developer-productivity-with-kiro/, not read in full).

Both are enterprise or first-party uses. No consumer or household product built on AgentCore was found.

What Fiber would borrow:

- Policy judged outside the agent's code, with permit and forbid and default deny.
- A log-only mode before enforcing.
- Session-history conditions for lease-like limits.
- Natural-language rule authoring checked for rules that are too loose, too strict or can never be met.
- A session pinned to the principal that created it.

### Google: Gemini Enterprise Agent Platform, ADK, Gemini Enterprise, A2A

Naming: Vertex AI became the Gemini Enterprise Agent Platform in April 2026 (https://cloud.google.com/blog/products/ai-machine-learning/the-new-gemini-enterprise-one-platform-for-agent-development). Agentspace became Gemini Enterprise.

Users:

- The Agent Platform and ADK are for developers.
- Gemini Enterprise is for an enterprise IT department, whose staff are the end users.
- A2A is an open protocol hosted by the Linux Foundation (https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year).

Gemini Enterprise's Agent Gallery lists validated partner agents from Google Cloud Marketplace, such as Atlassian Rovo, Agentforce, ServiceNow and Workday. Employees request them and admins approve (https://cloud.google.com/blog/products/ai-machine-learning/partner-built-agents-available-in-gemini-enterprise). The end users are staff who know the product, so this is not hosting for people who never see the platform.

1. PARTLY.
   - ADK state has `user:` (shared across one user's sessions), `app:` (shared across all users) and `temp:` (https://adk.dev/sessions/state/).
   - Memory Bank is "organized by your defined scope, such as user ID" (https://cloud.google.com/blog/products/ai-machine-learning/vertex-ai-memory-bank-in-public-preview). Whether scopes nest is UNCONFIRMED.
   - Gemini Enterprise search shows each user only what their own account can read in the source (https://docs.cloud.google.com/gemini/enterprise/docs/identity).
   - There is no audience-cover rule and no recorded release.
2. PARTLY. Agent Identity makes each agent an IAM principal with a SPIFFE ID and a 24-hour certificate, and supports both user-delegated and agent-own authority (https://docs.cloud.google.com/iam/docs/agent-identity-overview). Bindings are left behind when an agent is deleted. There is no grant chain, no argument-scoped lease, and no record of who answered, by what channel and when. AP2 mandates are signed, chained verifiable credentials that go from an open intent to a closed cart or payment (https://ap2-protocol.org/, https://github.com/google-agentic-commerce/AP2). They are per-transaction commerce credentials, not standing organisational authority.
3. PARTLY. `before_tool_callback(tool, args, tool_context)` can inspect arguments and skip the tool (https://adk.dev/callbacks/design-patterns-and-best-practices/). `require_confirmation` raises an `adk_request_confirmation` event, but it is not supported with the database or Vertex session services (https://adk.dev/tools-custom/confirmation/). There is no fixed order and no inbox. In A2A, `INPUT_REQUIRED` and `AUTH_REQUIRED` are interrupted states, not terminal ones (https://a2a-protocol.org/latest/specification/).
4. NONE. A2A and Gemini Enterprise expect authenticated callers.
5. PARTLY. The gallery's admin approval, and agent states (Private, Suspended, Disabled), are the nearest thing to guarantees (https://docs.cloud.google.com/gemini/enterprise/docs/agents-overview).
6. FULL. Google Cloud IAM and workforce single sign-on. A2A agent cards declare OIDC, OAuth2 and mTLS. The details of connecting a third-party provider to Gemini Enterprise are UNCONFIRMED.
7. PARTLY. The Agent Identity auth manager is a credential vault and broker outside tool code (agent identity page above). But ADK's own tool authentication puts tokens in session state, and the docs warn to encrypt it (https://adk.dev/tools-custom/authentication/). There is no reference log.

Built on it:

- Gurunavi's UMAME! restaurant app uses Memory Bank (https://cloud.google.com/blog/products/ai-machine-learning/introducing-gemini-enterprise-agent-platform). It is the one consumer-facing example found.
- The Gemini Enterprise partner agents listed above.

What Fiber would borrow:

- The agent as a principal with a short-lived certificate, and a broker that issues it tool credentials.
- A2A's interrupted `INPUT_REQUIRED` state, resumed by task id. It maps onto Fiber's waiting state.
- Signed agent cards for the two-owners protocol.
- AP2's staging from open to closed mandates, as a model of constrained standing authority.

### Microsoft: Entra Agent ID, Agent 365, Microsoft 365 Copilot

What it is: identity and governance for agents across a tenant. The user is an enterprise IT, security and identity administrator. Employees use agents from the Copilot agent store inside Teams and Outlook, with an admin choosing who may install each one (https://learn.microsoft.com/microsoft-365/copilot/copilot-agent-store). Microsoft adds one thing the others lack: an agent as a directory account with an accountable human.

1. PARTLY. Copilot "only accesses data that users are authorized to access", and sensitivity labels and DLP apply on top (https://learn.microsoft.com/en-us/copilot/plan/security-microsoft-copilot). There are no audiences and no recorded release.
2. PARTLY, and the closest match of any product.
   - An agent identity is a service principal made from a reusable blueprint. It may be paired with an agent user account in the directory (https://learn.microsoft.com/entra/agent-id/agent-identities).
   - Every agent needs a human sponsor. When the sponsor leaves, sponsorship passes to their manager. Access packages expire and notify the sponsor first. Idle agents are disabled by default (https://learn.microsoft.com/en-us/entra/id-governance/agent-id-governance-overview).
   - A delegated token records the user as subject and the agent as actor.
   - There is no "no more than you hold" rule, no argument-scoped grant, and no answer provenance.
3. PARTLY. Conditional Access for agents is evaluated "at the point of action, not only at sign-in" and can require approval, according to the Ignite 2026 post (https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753, https://learn.microsoft.com/en-us/entra/identity/conditional-access/agent-id). There is no reviewer model and no fixed order.
4. NONE. Entra B2B guests were not researched (UNCONFIRMED).
5. PARTLY. Store agents run inside a blueprint the tenant's IT approved. Admins can block or remove them and see publisher and certification details. None of Fiber's guarantees.
6. NONE, by design. Entra is the identity service. Agents on AgentCore, Vertex, Agentforce and local tools such as Claude Code get Entra Agent IDs in the registry (Ignite 2026 post above).
7. PARTLY. Agents use Entra tokens. Activity can be exported to Azure Monitor. Credentials sit on the blueprint. No tombstones.

What Fiber would borrow:

- Every mandate has a named sponsor, passes to a fallback when the sponsor leaves, and is flagged when it has no owner.
- A blueprint and instance split, so one switch disables every bot of a kind.
- Leases that warn their sponsor before expiry, where silence means expiry.
- An idle-bot policy.

Do not borrow credentials held on the blueprint. Fiber's per-call broker is stronger.

### Grok Bot (xAI, now published as SpaceXSI, with Cursor)

Identification: high confidence. "Grok Bot is your team of always-on agents", launched in beta on 2026-08-11. Each bot has its own cloud computer, and it is sold through SuperGrok and Cursor plans (https://grok.com/news/introducing-grok-bot). The page footer credits SpaceX Super Intelligence LLC and lists "Cursor is now Grok Build" (30 November 2026).

Users: individuals, Cursor teams, and enterprise IT. People know they are using Grok Bot, and it hosts no third-party apps.

1. PARTLY. A member shares a bot with the team or with named people or groups. "Each member's chat is private, including from the owner and the Bot's Managers." Team bots in Slack share one computer, and "secrets, apps, and files the owner or a Manager adds to a Team Bot are available in every teammate's chat" (https://docs.grok.com/grok-bot/teams-and-enterprises). Sharing is a switch on the whole bot, not a set of audiences.
2. NONE to PARTLY.
   - Approvals offer Allow once, Always allow and Deny (https://docs.x.ai/grok-bot/approvals-security-and-privacy).
   - "Allow Shared Logins" lets everyone act through a Manager's account (teams page above). That is the opposite of Fiber's rule that a bot's reach never exceeds what the run's audience may see.
   - There is no chain, lease or provenance. Whether approvals record the channel is UNCONFIRMED.
3. PARTLY, and the closest in shape to Fiber's order. Team rules ("Ask first" beats "Allow automatically") come first. Auto-review checks each action and either runs it or stops to ask. Sends, publishes, purchases, deletes and permission changes need approval (approvals page above). There is no grant layer with leases, and no platform-only inbox.
4. NONE found (UNCONFIRMED).
5. NONE. Connectors come from a catalogue or custom MCP servers, added by admins (https://docs.x.ai/grok/connector-management).
6. FULL. Cursor single sign-on (SAML with Okta, Entra or Google Workspace) and SCIM (https://docs.grok.com/grok-bot/identity-and-access).
7. PARTLY. Vault logins are filled "by reference", saved passwords "never reach the model", and connector tokens stay on the backend. The Vault is not available on team bots (https://docs.grok.com/grok-bot/security). Audit is an Enterprise log plus opt-in Action Recording, which keeps metadata only. There is no append-only reference log.

What Fiber would borrow:

- Vault entries filled by reference.
- "Ask first" beats "allow".
- A private chat per member inside a shared bot.
- Audit as metadata without arguments, which fits content by reference.

### Instinct

Identification: medium to high confidence. Instinct is a consumer personal agent from Noah Shinn's company, at https://instinct.com/. TechCrunch reports it has its own email address, logs in to accounts through 1Password, and pays through Stripe (https://techcrunch.com/2026/09/09/viral-ai-assistant-instinct-now-has-its-own-email-address/, secondary). No other agent product called Instinct was found. Whether the owner meant something else is UNCONFIRMED.

The user is a single consumer. It hosts no third-party apps.

- Points 1, 2, 4 and 5: NONE found.
- Points 3, 6 and 7: UNCONFIRMED. The official site documents none of them. A vendor blog reports that an email was sent without a check (https://www.vellum.ai/md/blog/official-instinct-breakdown, secondary).

What Fiber would borrow: the agent's own email address, so third parties deal with a bot rather than the person. Fiber's bot identities (app.md D7 amendment 4) already do this. Instinct also shows the risk that third parties cannot tell who they are dealing with.

### Muse (Meta)

Identification: ambiguous, so both candidates were compared.

- Meta Muse is a personal agent app, extended to small businesses in September 2026 (https://about.fb.com/news/2026/09/introducing-muse-small-business/amp/). This is the closer fit for a platform comparison.
- Muse Code is Meta's terminal coding agent on Muse Spark 1.2, in beta (https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2). The owner's mention of "Muse Code" points to this one.

The user is a consumer or small-business owner (Muse), or a single developer (Muse Code).

Meta Muse:

1. NONE. The small-business post does not mention team sharing. A "Shared Agents" feature has been spotted but not announced (https://www.testingcatalog.com/meta-to-announce-shared-agents-for-muse-at-meta-connect, secondary).
2. NONE.
3. PARTLY. "Nothing publishes, sends, or spends without your approval" (Meta post above). No rule or grant model is documented.
4. UNCONFIRMED. Meta Business Agent handles customer messaging, but it was not verified.
5. PARTLY, and the nearest of the consumer products. Connectors include Shopify, Stripe and QuickBooks, plus custom connectors (Meta post above). Outside developers submit connectors for functional, security and legal review (https://cryptobriefing.com/meta-muse-developer-connector-api-access/, secondary). No guarantees are documented.
6. and 7. UNCONFIRMED.

Muse Code:

- `/plan` "turns a task into an approval-gated plan".
- "a local event log in which every model call, tool run, approval, and edit is appended" is the single source of truth for resuming (same Meta post).
- Every other point is NONE, because it is single-user.

What Fiber would borrow:

- Connector review before listing.
- Consent per connection.
- Muse Code's event log as evidence that Fiber's run-as-log resume (run.md D1) works.

# Part 2: open-source agent frameworks

Fiber v0.0.2 is now an open-source framework for building agent apps, not a hosted platform. Fiber is written in Rust under the MIT licence (`~/work/fiber/Cargo.toml`: `license = "MIT"`, `edition = "2024"`). Its README says it is "built to use little memory and to talk to many model providers: Anthropic, OpenAI and ChatGPT/codex, Gemini, AWS Bedrock, Azure, OpenRouter, OpenCode and others".

Stars and latest releases were read with `gh api` on 2026-12-07 (US time). Each claim cites the repository, the docs or a release post. UNCONFIRMED means no primary source was found, or the page could not be read in full.

## How to read the tables

The engine columns:

- E1 multi-provider: more than one model provider through one interface.
- E2 durable runs: a run can sleep and resume, and can be replayed from a log or rebuilt from a checkpoint.
- E3 per-call check: a permission check on each tool call, with asks routed to a person.
- E4 credentials out of the run: neither the model nor the agent's code holds a raw secret.
- E5 performance: published performance or footprint claims, with numbers where given.

The people-and-app columns are Fiber's seven points from Part 1:

1. Audiences
2. Delegation
3. Check order and inbox
4. Contacts
5. App guarantees
6. Identity from existing providers
7. Content by reference, and no credentials in the run

Fiber's own row is its v0.0.2 design (`chapters/run.md`, `chapters/app.md`), with the measured v0.0.1 figures where they exist. Fiber v0.0.1 resumes a session from its log and last compaction (`docs/state.md`, "Sessions and resume"). It refuses tool calls that touch its own `credentials/` directory (`docs/permissions.md`, "Credentials"). It still keeps credentials in the run's environment, which run.md D9 replaces.

## Basics

| Framework | Language | Licence | Stars | Latest release |
|---|---|---|---|---|
| Fiber (aakshintala/fiber) | Rust | MIT | private repo | none yet |
| LangGraph (langchain-ai/langgraph) | Python (JS port) | MIT | 45,980 | 1.2.25, 2026-12-01 |
| OpenAI Agents SDK (openai/openai-agents-python, -js) | Python, TypeScript | MIT | 31,092 (Python), 4,073 (JS) | v0.26.2 and 0.23.1, 2026-12-01 |
| Claude Agent SDK (anthropics/claude-agent-sdk-python, -typescript) | Python, TypeScript | Python MIT; TypeScript under Anthropic's Commercial Terms, not open source | 8,745 (Python), 1,929 (TS) | v0.2.190, 2026-12-04; v0.3.339, 2026-12-07 |
| Google ADK (google/adk-python, adk-go, adk-java, adk-js) | Python, Go, Java, TypeScript, Kotlin | Apache-2.0 | 22,596 (Python), 9,060 (Go), 1,791 (Java), 1,518 (JS) | Python v2.16.0, 2026-12-03 |
| Agno (agno-agi/agno) | Python | Apache-2.0 | 43,427 | v3.3.1, 2026-12-07 |
| Mastra (mastra-ai/mastra) | TypeScript | Apache-2.0, except `ee/` directories under an enterprise licence | 30,079 | @mastra/core 1.87.0, 2026-12-03 |
| Pydantic AI (pydantic/pydantic-ai) | Python | MIT | 21,595 | v2.79.0, 2026-12-04 |
| CrewAI (crewAIInc/crewAI) | Python | MIT | 61,622 | 1.15.50, 2026-12-04 |
| Microsoft Agent Framework (microsoft/agent-framework) | Python, .NET (Go in preview) | MIT | 216 (as GitHub reports it; it looks low for a project this size) | python-1.26.0, 2026-11-13; dotnet-1.28.0, 2026-11-06 |
| Strands Agents (strands-agents/sdk-python, sdk-typescript) | Python, TypeScript, Rust | Apache-2.0 | 9,425 (Python), 694 (TS) | python/v1.69.0, 2026-12-03 |
| Vercel AI SDK (vercel/ai), with Workflow (vercel/workflow) | TypeScript | Apache-2.0 | 28,436; Workflow 2,558 | ai@7.1.1, 2026-12-04; workflow@5.9.0, 2026-12-03 |
| Letta (letta-ai/letta, now letta-ai/letta-code) | Python server (archived); TypeScript | Apache-2.0 | 25,682; letta-code 3,979 | letta 0.16.8, 2026-05-14; letta-code v0.34.97, 2026-12-08 |
| Rig (0xPlaygrounds/rig) | Rust | MIT | 9,408 | v0.47.2, 2026-12-02 |
| Goose (block/goose) | Rust | Apache-2.0 | 57,423 | v1.62.0, 2026-12-04 |
| Codex CLI core (openai/codex, `codex-rs`) | Rust | Apache-2.0 | 137,592 | rust-v0.174.0, 2026-12-04 |
| Swiftide (bosun-ai/swiftide) | Rust | MIT | 818 | v0.34.1, 2026-12-01 |
| Cloudflare Agents (cloudflare/agents) | TypeScript | MIT | 6,246 | @cloudflare/ai-chat 0.12.4, 2026-12-04 |
| OpenHands (OpenHands/OpenHands) | Python | MIT | 95,120 | v1.50.0, 2026-12-07 |
| Temporal (temporalio/temporal) | Go server; SDKs in many languages | MIT | 24,946 | v1.32.3, 2026-12-07 |
| Restate (restatedev/restate) | Rust server; TypeScript, Java, Kotlin, Python, Go, Rust SDKs | not named by GitHub (UNCONFIRMED); TypeScript SDK MIT | 4,796 | v1.8.1, 2026-10-21 |
| DBOS (dbos-inc/dbos-transact-py) | Python | MIT | 1,729 | 3.7.0, 2026-11-24 |
| Inngest AgentKit (inngest/agent-kit) | TypeScript | Apache-2.0 | 974 | 0.13.2, 2025-11-13 (little activity since) |

Also checked, with star and release data only:

- LlamaIndex: 53,188 stars, MIT.
- DSPy: 39,426, MIT. It optimises programs and prompts, and is not a runtime.
- smolagents: 30,720, Apache-2.0.
- AG2: 5,114, Apache-2.0.
- BeeAI Framework: 3,462, Apache-2.0.
- AutoAgents, a Rust framework: 806, Apache-2.0.
- rmcp, the official MCP SDK for Rust (modelcontextprotocol/rust-sdk): 4,209. It is a protocol library, not a framework.

## Engine columns

| Framework | E1 multi-provider | E2 durable runs | E3 per-call check and ask | E4 credentials out of the run | E5 performance |
|---|---|---|---|---|---|
| Fiber | FULL: many providers (README) | FULL by design: a run is its start record plus an append-only log, may exit while waiting, and resumes on any machine that holds them (run.md D1, D3) | FULL by design: rules, grants, reviewer, person, each decision logged (run.md D5, D6) | FULL by design: a broker injects a short-lived credential per checked call (run.md D9); v0.0.1 does not yet | Measured budgets: idle headless session 14,336 KiB peak RSS, busy session 46,720 KiB, session start 20 ms, 2 fsyncs per tool call (`docs/performance.md`) |
| LangGraph | PARTLY: through LangChain integrations; list not verified | FULL: checkpointers per thread (SQLite, Postgres), replay and fork from a checkpoint; snapshots, not a log | PARTLY: `interrupt()`; `HumanInTheLoopMiddleware` with approve, edit, reject | PARTLY: only in the licensed Agent Server, and graph code still reads the token | NONE |
| OpenAI Agents SDK | FULL: Responses API default; others via Chat Completions, `ModelProvider`, LiteLLM (beta) | PARTLY: `RunState` serialises for approval pauses only; Temporal integration for crashes | PARTLY: `needs_approval` (a boolean or a function), `state.approve()`; MCP `require_approval` | NONE | NONE |
| Claude Agent SDK | NONE: Claude models only (Bedrock and Vertex routing UNCONFIRMED) | PARTLY: JSONL sessions resume and fork; `SessionStore` mirrors them elsewhere; `PreToolUse` `defer` lets the process exit and resume | FULL check, PARTLY routing: hooks, deny rules, ask rules, mode, allow rules, `canUseTool`; `auto` mode uses a classifier model | PARTLY: docs recommend a proxy outside the agent that injects credentials (Envoy, mitmproxy) | NONE |
| Google ADK | FULL: Gemini, Claude, LiteLLM, Ollama, vLLM, model router | PARTLY: `ResumabilityConfig` rebuilds state from logged Events and reuses completed tool results | PARTLY: `require_confirmation`, `before_tool_callback`, plugins including a judge model | PARTLY: OAuth tokens land in session state, and tool code receives them | NONE |
| Agno | FULL: provider pages per model | PARTLY: `continue_run(run_id)` from stored session state | PARTLY: `requires_confirmation`, user input, external execution, admin Approvals | NONE found | Vendor benchmark: agent construction 3.2 µs and 5.2 KiB median, against LangGraph 1,092.8 µs and 145.4 KiB, and CrewAI 18,297.6 µs and 23.6 KiB, with no model call |
| Mastra | FULL: 40+ providers | FULL for workflows: `suspend()` snapshots, `.sleep()`, resume by run id; PARTLY for agents | PARTLY: `requireApproval`, or a per-call function; approvals survive restarts | UNCONFIRMED | NONE |
| Pydantic AI | FULL: "virtually every model and provider", with fallback | FULL with Temporal, DBOS or Prefect: journalled model and tool calls; PARTLY on its own | PARTLY: `requires_approval`, `ApprovalRequired`, `ToolApproved(override_args=...)`; `answered_by` not verified | NONE: secrets go in `deps`; Temporal history holds them in plaintext unless encrypted | NONE |
| CrewAI | FULL: native SDKs for major providers, LiteLLM for others | PARTLY: Flow `@persist` snapshots, resume or fork by state id | NONE per tool call: `@human_feedback` gates a flow step | UNCONFIRMED | Vendor claim: "5.76x faster" than LangGraph "in certain cases", in a linked notebook |
| Microsoft Agent Framework | FULL: Foundry, Azure OpenAI, OpenAI, Anthropic, Ollama | FULL for workflows: checkpoint per superstep, file or Cosmos DB; pickled in Python | PARTLY: `approval_mode="always_require"`, middleware, "don't ask again" rules | PARTLY: Azure managed identity recommended; no per-call broker | NONE |
| Strands Agents | FULL: Bedrock, Anthropic, OpenAI, Gemini, Ollama | PARTLY: `SnapshotSessionManager` to file or S3; one writer per session | PARTLY: hooks raise named interrupts; answers can come later, in a new session | NONE found | NONE |
| Vercel AI SDK, with Workflow | FULL: 23 official, 41 community providers | NONE in the SDK; FULL in Workflow: event log with deterministic replay, `sleep()`, webhooks | PARTLY: `toolApproval` per tool, which may be a function; `tool-approval-request` and `-response` parts by `approvalId` | PARTLY: `toolsContext` gives each tool its own key; tool code holds it | Not checked |
| Letta | FULL in letta-code | PARTLY: stateful server agents; no log replay | PARTLY: `requires_approval` per tool and per agent; client permission modes | UNCONFIRMED | NONE |
| Rig | FULL: 20+ providers | NONE | NONE: typed hooks only | NONE | NONE |
| Goose | FULL: 85+ providers | PARTLY: saved conversations; `oi-kit` (alpha) resume | PARTLY: Always Allow, Ask Before, Never Allow per tool | NONE found | NONE |
| Codex CLI core | PARTLY: provider list UNCONFIRMED | UNCONFIRMED | PARTLY to FULL: sandbox mode plus approval policy; `auto_review` reviewer agent that fails closed | PARTLY: Codex Cloud removes secrets before the agent phase | NONE |
| Swiftide | FULL: about 10 providers and any OpenAI-compatible endpoint | PARTLY: pause, resume, persisted state | PARTLY: `ApprovalRequired`, then resume | NONE | NONE |
| Cloudflare Agents | PARTLY: Workers AI, OpenAI Agents SDK | FULL for workflows; per-agent Durable Object with SQL state that sleeps when idle; replay from a durable log on approval | PARTLY: `waitForApproval`, `requiresApproval` on connector tools, MCP elicitation; pending asks survive hibernation | UNCONFIRMED | Scale claim only: "tens of millions of instances" |
| OpenHands | not examined | not examined | none described in README | Docker sandbox per conversation | NONE |
| Temporal | PARTLY: wraps OpenAI Agents SDK, ADK, Strands, Vercel AI SDK | FULL: every model and tool call is an activity in Event History | PARTLY: Signals recipe, written by the app | NONE | NONE |
| Restate | PARTLY: wraps Vercel AI SDK, OpenAI Agents SDK, ADK, Pydantic AI | FULL: durable steps; suspends while waiting for a person, webhook or timer | PARTLY: suspend and wait | NONE | "milliseconds per step"; no hard numbers |
| DBOS | PARTLY: wraps Pydantic AI, OpenAI Agents SDK | FULL: checkpoints in Postgres or SQLite | PARTLY, UNCONFIRMED | NONE | NONE |
| Inngest AgentKit | PARTLY | PARTLY: on Inngest | PARTLY: `waitForEvent()` | NONE | NONE |

Agno's figures measure building an agent object in Python, with no model call (https://www.agno.com/benchmarks, M4 Max, median of 1,000 runs). Fiber's figures are whole-process memory for a running session. The two are not comparable, and no other framework publishes either kind.

## Fiber's seven points

Every framework is NONE on point 2 (delegation, except the partial cases below), point 4 (contacts) and point 5 (app guarantees), so the table lists only what something does.

| Framework | 1 Audiences | 2 Delegation | 3 Check order, inbox | 6 Identity | 7 Content by reference, credentials |
|---|---|---|---|---|---|
| Fiber | FULL by design | FULL by design | FULL by design | FULL by design | FULL by design |
| LangGraph | PARTLY: namespaced cross-thread store | NONE | NONE | PARTLY: server auth handler scopes resources to an owner | NONE: full-state checkpoints |
| OpenAI Agents SDK | NONE: session ids authenticate no one | NONE | PARTLY | NONE | PARTLY: `EncryptedSession` with TTL; history can be popped |
| Claude Agent SDK | NONE | PARTLY: `updatedPermissions` saves allow rules, untraced and unleased | PARTLY: layered order, no inbox | NONE | PARTLY: JSONL transcripts; proxy injection advice |
| Google ADK | PARTLY: `user:` and `app:` state | NONE | PARTLY | PARTLY: tool OAuth via providers | NONE |
| Agno | PARTLY: `user_id` isolation | PARTLY: scopes, service accounts | PARTLY | FULL: JWT from any provider | NONE |
| Mastra | PARTLY: memory by resource and thread | NONE | PARTLY | UNCONFIRMED: `auth/ee` | NONE |
| Pydantic AI | NONE | PARTLY: `answered_by`, unverified | PARTLY | NONE | NONE |
| CrewAI | NONE | NONE | NONE | NONE | NONE |
| Microsoft Agent Framework | NONE | NONE: standing approvals in session | PARTLY | PARTLY: Entra and managed identity for services | NONE |
| Strands Agents | NONE | NONE | PARTLY | UNCONFIRMED | NONE |
| Vercel AI SDK, with Workflow | NONE | NONE | PARTLY | NONE | PARTLY: Workflow event log, no erasure |
| Letta | PARTLY: memory blocks shared across agents, optionally read-only | NONE | PARTLY | UNCONFIRMED | PARTLY: MemFS history in git |
| Rust frameworks, Cloudflare Agents, durable engines | NONE | NONE | PARTLY (Codex, Goose, Swiftide, Cloudflare) | NONE | NONE |

Vercel Workflow's webhook URL, which wakes a suspended run when someone outside calls it, is the only thing near point 4. Whether it expires or is scoped is UNCONFIRMED.

## Notes per framework

LangGraph has the most users of the Python graph frameworks. Its durability is checkpoints per thread, and replay re-runs nodes, so model calls may differ (https://docs.langchain.com/oss/python/langgraph/persistence, https://docs.langchain.com/oss/python/langgraph/use-time-travel). Approval comes from `interrupt()` and `HumanInTheLoopMiddleware` (https://docs.langchain.com/oss/python/langchain/human-in-the-loop). Auth, MCP and A2A endpoints are in the Agent Server, which needs a licence key to run in production (https://docs.langchain.com/langsmith/deployments). The server's per-user tokens reach graph code (https://docs.langchain.com/langsmith/custom-auth).

OpenAI Agents SDK: `needs_approval` is a boolean or a per-call function, and the run pauses with `interruptions` (https://openai.github.io/openai-agents-python/human_in_the_loop/). The docs say the SDK does not authenticate who submits a resumed state. MCP tools left out of a `require_approval` map run without approval, including tools a server adds later (https://openai.github.io/openai-agents-python/mcp/). Crash durability comes from Temporal, which went GA in March 2026 (https://temporal.io/blog/announcing-openai-agents-sdk-integration).

Claude Agent SDK drives the Claude Code binary. Its check order is the nearest to Fiber's: hooks, then deny rules, ask rules, the mode, allow rules and the `canUseTool` callback, with a classifier model in `auto` mode (https://code.claude.com/docs/en/agent-sdk/permissions). `PreToolUse` can return `defer`, which lets the process exit and resume later from the saved session (https://code.claude.com/docs/en/agent-sdk/user-input). The secure-deployment guide puts credential injection in a proxy outside the agent's boundary (https://code.claude.com/docs/en/agent-sdk/secure-deployment). The TypeScript package is under Anthropic's Commercial Terms, not an open-source licence (https://code.claude.com/docs/en/agent-sdk/overview).

Google ADK has five languages and A2A built in. Resume rebuilds state from the session's logged Events and reuses completed tool results, so only the interrupted call runs again (https://adk.dev/runtime/resume/). This is the closest to Fiber's resume from a log. Confirmation is not supported with the database or Vertex session services (https://adk.dev/tools-custom/confirmation/). Tool OAuth tokens are stored in session state, and the docs warn about it (https://adk.dev/tools-custom/authentication/).

Agno publishes the only footprint benchmark (https://www.agno.com/benchmarks), and its harness is in the repo (`cookbook/09_evals/performance/comparison`). Human-in-the-loop pauses and resumes a run by id (https://docs.agno.com/hitl/overview). Part 1 covers AgentOS, its server.

Mastra's workflows suspend to a snapshot, sleep, and resume by run id (https://mastra.ai/docs/workflows/suspend-and-resume). Agent tool approval may be a function per call, and pending approvals survive restarts. The docs advise binding an approval to the exact tool name and arguments (https://mastra.ai/docs/agents/agent-approval). Auth is in the enterprise-licensed `ee/` code (https://github.com/mastra-ai/mastra/blob/main/LICENSE.md).

Pydantic AI has the richest approval answer:

- `ToolApproved(override_args=...)` or `ToolDenied(message)`, with the edited arguments validated again. This matches Fiber's "yes with edited arguments".
- An `ApprovalRequiredToolset` wraps whole MCP servers.
- The docs say plainly: "Approval is not an authorization boundary against an untrusted client" (https://pydantic.dev/docs/ai/tools-toolsets/deferred-tools/).

Durability comes from Temporal, DBOS or Prefect, one engine per agent (https://pydantic.dev/docs/ai/integrations/durable_execution/overview/).

CrewAI has the most stars of the Python multi-agent frameworks. It has Flow persistence (https://docs.crewai.com/en/concepts/flows), but no approval for each tool call.

Microsoft Agent Framework succeeds Semantic Kernel and AutoGen (https://learn.microsoft.com/en-us/agent-framework/overview/). It checkpoints workflows at each superstep, and warns never to load a checkpoint from an untrusted source (https://learn.microsoft.com/en-us/agent-framework/workflows/checkpoints). Tool approval answers only match a pending request recorded in the session (https://learn.microsoft.com/en-us/agent-framework/agents/tools/tool-approval).

Strands Agents: hooks raise named interrupts, and the answers can arrive later, in a new session (https://strandsagents.com/latest/documentation/docs/user-guide/concepts/interrupts/). Snapshots are immutable UUID v7 records on file or S3 (https://strandsagents.com/latest/documentation/docs/user-guide/concepts/agents/session-management/). A2A is experimental (https://strandsagents.com/docs/user-guide/concepts/multi-agent/agent-to-agent/).

Vercel AI SDK has the widest provider list (https://ai-sdk.dev/docs/foundations/providers-and-models). Its tool approval is a state per call, set by a function. The app answers with a `tool-approval-response` matched by `approvalId`, and approval reasons are kept for audit and never sent to the model (https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling). Workflow, a separate package, replays deterministic code from an event log and sleeps for free (https://workflow-sdk.dev/docs/foundations/workflows-and-steps). The MCP client treats tool annotations as untrusted and fingerprints tools to catch drift (https://ai-sdk.dev/docs/ai-sdk-core/mcp-tools).

Letta moved from a Python server, now archived, to letta-code (https://github.com/letta-ai/letta-code). Its memory blocks are labelled, size-limited, always-visible units, shareable across agents and optionally read-only. A write replaces the whole block (https://docs.letta.com/guides/core-concepts/memory/memory-blocks). Tool approval stops the agent until it is answered (https://docs.letta.com/guides/agents/human-in-the-loop).

Rust:

- Rig is a library: one interface over 20+ providers and a dozen vector stores, with no runtime, durability or approvals (https://github.com/0xPlaygrounds/rig).
- Goose (85+ providers, MCP as its extension protocol, ACP for editors) and the Codex CLI core are products rather than frameworks.
- Codex has the strongest per-call design in Rust: an OS sandbox (Seatbelt, bwrap with seccomp), an approval policy, and an `auto_review` reviewer agent that fails closed (https://learn.chatgpt.com/docs/agent-approvals-security). Goose has a per-tool allow, ask or never setting (https://goose-docs.ai/docs/guides/managing-tools/tool-permissions).
- Swiftide pauses for approval and resumes from persisted state (https://github.com/bosun-ai/swiftide).

No Rust project is a durable, multi-provider runtime with a permission check.

Cloudflare Agents gives each agent a Durable Object with its own SQL state. The object sleeps when idle, wakes on demand, and keeps pending approvals through hibernation (https://developers.cloudflare.com/agents/, https://developers.cloudflare.com/agents/concepts/human-in-the-loop/). This is the closest product shape to Fiber's run that exits while waiting. It runs only on Cloudflare.

Durable engines (Temporal, Restate, DBOS, Inngest) wrap other frameworks instead of competing with them (https://docs.temporal.io/ai-cookbook, https://docs.restate.dev/ai, https://docs.dbos.dev/integrations/openai-agents, https://github.com/inngest/agent-kit). Restate is closest to Fiber's sleep and resume anywhere: it suspends while waiting for a person or timer, even on serverless. It is a separate server, not a log the run owns.

## Fiber's real competition

These frameworks reach for the same ground as Fiber:

- Google ADK: multi-language and multi-provider, resume from an event log, A2A built in.
- Pydantic AI: the best approval model, edited arguments, durability through engines.
- Vercel AI SDK with Workflow: the widest provider list, per-call approval, an event log with replay.
- Claude Agent SDK: the nearest check order, deferral across process exit, proxy credential injection.
- Microsoft Agent Framework: the enterprise default for .NET and Python.
- LangGraph: the incumbent by use, behind a licensed server for the production pieces.

In Rust, the competition is Rig for the library layer, and Goose and the Codex core as the proof that Rust agents with per-call permissions ship. Cloudflare Agents is the competition for the "durable agent that sleeps cheaply" shape, on a single vendor.

The rest (CrewAI, Agno, Mastra, Letta, Strands) compete for developer attention, but none is close on durability and the permission check together.

## Fiber's pitch

Every framework here leaves three things to the app:

- who the agent acts for
- who may see what it remembers
- who answered its questions

Each also needs a second system to survive a crash: Temporal, Restate, DBOS, a licensed server, or a cloud vendor. Fiber is one MIT-licensed Rust binary that holds all of it. A run is a start record and an append-only log, so it sleeps for days and resumes on any machine without an outside engine. Every tool call passes one fixed check (rules, grants, a reviewer model, a person), and each decision is logged with who answered, how and when. Credentials are injected per call and never reach the model or the log. Memory is stamped with an audience and filtered before the model sees it, so one deployment can serve a household or a team without leaking between them. It talks to every major provider in about 14 MiB of memory at idle and starts a session in 20 ms. No framework here publishes a whole-process figure to compare against, so Fiber should measure the others like for like before claiming it is smaller.

## Where to adopt or interoperate rather than build

- MCP: adopt fully. Every framework speaks it. Use the official Rust SDK, rmcp, which implements the 2026-07-28 specification (https://github.com/modelcontextprotocol/rust-sdk). Route MCP elicitation into Fiber's asks, as Gateway, Cloudflare and Claude do. Follow the Vercel AI SDK in treating tool annotations as untrusted and fingerprinting tools, and follow the OpenAI SDK's lesson: a tool a server adds later must not run without the check.
- A2A: interoperate. ADK, Strands, Microsoft Agent Framework, CrewAI and the LangGraph server expose agents over it (https://a2a-protocol.org/latest/specification/). Its interrupted `INPUT_REQUIRED` state maps onto Fiber's waiting state, and signed agent cards suit the two-owners protocol. Fiber should not invent its own agent-to-agent wire.
- ACP (the editor protocol used by Goose and OpenHands): interoperate, so editors can drive a Fiber run as they drive Goose and Claude Code.
- The approval answer shape: copy it. Pydantic AI's `ToolApproved(override_args)` and `ToolDenied(message)`, and the Vercel AI SDK's request and response parts matched by an id with audit-only reasons, already express run.md D6. Fiber's wire format should look like them, with answer provenance added.
- Credential injection: adopt the proxy pattern the Claude Agent SDK documents (Envoy `credential_injector`, https://code.claude.com/docs/en/agent-sdk/secure-deployment) as the first implementation of run.md D9's broker, rather than writing a new broker.
- Memory model: borrow Letta's memory block as the unit of an audience-stamped item: a label, a description, a value, a size limit and read-only. ADK's `user:` and `app:` prefixes are the two-audience special case. Neither has audiences, so Fiber still builds the read rule.
- Durable engines: do not depend on one. Fiber's log is its durability. Offer an adapter only if users ask to run Fiber inside Temporal or Restate.
- Benchmarks: run Agno's public comparison harness, and publish whole-process memory figures beside it, so Fiber's performance claim is checkable.
