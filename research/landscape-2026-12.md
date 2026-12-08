# Landscape check for Fiber v0.0.2, December 2026

Researched 2026-12-07 from official docs, repos and announcement posts. Each claim cites a URL. UNCONFIRMED means no primary source was found, or the source could not be read in full. A few claims rest on secondary sources such as TechCrunch or vendor blogs, and each one says so.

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
