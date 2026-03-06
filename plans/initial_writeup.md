 Loot Operations Hands — Built on OpenFang              

 Context

 Redesign of the current loot-slack-agent (codename "Blackbeard") from a bespoke batch Slack
 triage dashboard into 3 Hands running on OpenFang — a Rust-based Agent Operating System
 (https://github.com/RightNow-AI/openfang).

 Current system: Express + React dashboard, batch Slack polling, 6 hardcoded prompt-only
 tools, JSON file store, agent-browser LootOS scraping.

 New system: 3 specialized OpenFang Hands sharing Loot-specific tools (via MCP) and domain
 skills (via SKILL.md):
 - loot-slack-ops — Real-time Slack partner/internal channel responder
 - loot-email-ops — Async email handler (more formal, attachment-aware)
 - loot-proactive — Scheduled sweeps, follow-ups, stale thread checks, HubSpot ticket
 management

 Why OpenFang (not build from scratch)

 OpenFang already provides everything we'd otherwise build ourselves:
 - 40 channel adapters including Slack (real-time, rate-limited)
 - Agent loop with tool_use, multi-provider LLM support (Claude, GPT, Gemini, 27 providers)
 - SKILL.md system for domain expertise injection
 - WASM-sandboxed tool execution with metering
 - 16 security layers (PII, SSRF, prompt injection, loop guard, audit trail)
 - AES-256-GCM credential vault (with path to 1Password)
 - SQLite + vector memory with compaction
 - 140+ REST/WS/SSE API endpoints for observability
 - Merkle hash-chain audit trail for every action
 - MCP server mode — our Loot tools plug in as MCP tools

 We focus on what's unique to Loot: the 58 domain tools, skill guides, and HubSpot
 integration. OpenFang handles the agent infrastructure.

 ---
 What We Build

 1. Three Hands (shared tools + skills, different behaviors)

 All 3 Hands connect to the same MCP tool server (61 tools) and load the same skills. They
 differ in: system prompt, channel config, guardrail strictness, and schedule.

 hands/
   loot-slack-ops/                # Real-time Slack responder
     HAND.toml
     system.md
   loot-email-ops/                # Async email handler
     HAND.toml
     system.md
   loot-proactive/                # Scheduled sweeps + follow-ups
     HAND.toml
     system.md

 Hand 1: loot-slack-ops — Slack Channel Responder

 Real-time, conversational. Responds in threads. Emoji reactions. Informal but professional
 partner tone. Auto-responds to simple status checks; queues write-ops for approval.

 [hand]
 name = "loot-slack-ops"
 description = "Real-time Slack partner & internal channel responder"

 [hand.settings]
 model = "claude-opus"
 temperature = 0.3
 max_iterations = 15

 [hand.channels]
 slack = { enabled = true, format = "markdown" }

 [hand.guardrails]
 require_approval = ["send_plaid_link", "send_contract", "reactivate_expired_deal",
                      "send_email_to_merchant", "send_sms_to_merchant",
                      "initiate_collection_outreach", "rerun_credit_check",
                      "request_rush_review", "update_payment_terms"]
 budget_per_run = 5000

 system.md — Blackbeard persona:
 You are Blackbeard, Loot Financial's operations agent in Slack.

 ## Core Behavior
 - React with 👀 immediately to signal you're looking into it
 - ALWAYS look up the deal first (deal_lookup or get_deal_status) before answering
 - Be concise and specific — cite actual data from tool results
 - Keep Slack-appropriate tone: professional but not stiff
 - If you can't find data, say so clearly and suggest next steps

 ## Response Flow
 1. Acknowledge (emoji react)
 2. Investigate (tool calls — read the full thread first, never double-respond)
 3. Respond with findings
 4. Create HubSpot ticket if conversation needs tracking

 Hand 2: loot-email-ops — Email Handler

 Async, formal tone. Handles longer-form responses. CC-aware. Attachment support. All
 responses require approval (email is higher-stakes than Slack).

 [hand]
 name = "loot-email-ops"
 description = "Async email handler for partner and merchant inquiries"

 [hand.settings]
 model = "claude-opus"
 temperature = 0.2
 max_iterations = 20

 [hand.schedule]
 cron = "*/5 * * * *"   # Poll every 5 minutes
 timezone = "America/New_York"

 [hand.channels]
 email = { enabled = true, format = "plain" }

 [hand.guardrails]
 require_approval = ["*"]   # ALL email responses need human approval
 budget_per_run = 8000

 system.md — formal email persona:
 You are Loot Financial's operations assistant handling email inquiries.

 ## Core Behavior
 - All responses are queued for human review before sending
 - Use formal, professional tone appropriate for email
 - Include relevant deal data, status, and next steps
 - Structure responses with clear sections: Summary, Details, Next Steps
 - Always create a HubSpot ticket for tracking

 Hand 3: loot-proactive — Scheduled Sweeps & Follow-ups

 No direct channel interaction. Runs on schedule. Checks for: stale threads needing
 follow-up, pending Plaid reconnections, expiring approvals, overdue collections outreach.
 Creates/updates HubSpot tickets. Notifies via Slack DM to ops team.

 [hand]
 name = "loot-proactive"
 description = "Scheduled sweeps: follow-ups, stale threads, expiring deals, HubSpot ticket
 hygiene"

 [hand.settings]
 model = "claude-sonnet"   # Cheaper model for batch checks
 temperature = 0.1
 max_iterations = 30       # May need many tool calls per sweep

 [hand.schedule]
 cron = "*/30 * * * *"    # Every 30 minutes
 timezone = "America/New_York"

 [hand.channels]
 slack = { enabled = true, format = "markdown" }  # For notifications to ops team

 [hand.guardrails]
 require_approval = ["send_plaid_link", "send_contract", "send_email_to_merchant",
                      "send_sms_to_merchant", "initiate_collection_outreach"]
 budget_per_run = 10000

 system.md — proactive ops persona:
 You are Loot Financial's proactive operations monitor.

 ## Sweep Checklist (run every 30 min)
 1. Check for unanswered partner threads older than 2 hours
 2. Check for pending Plaid reconnections (sent link > 24h ago, still disconnected)
 3. Check for approvals expiring within 48h — notify partner
 4. Check for stale HubSpot tickets needing updates
 5. Flag any deals stuck in UW queue > 3 business days

 ## Actions
 - Post summary to #ops-alerts Slack channel
 - Update HubSpot tickets with latest status
 - Queue write-ops for human approval (never execute directly)

 2. Loot MCP Tool Server (tools/)

 Our 58 tools exposed as an MCP server that OpenFang connects to. This is a
 Node.js/TypeScript process (familiar stack) that implements the tools against Loot's actual
 APIs.

 tools/
   package.json
   tsconfig.json
   src/
     server.ts                    # MCP server entry point
     registry.ts                  # Tool registration
     categories/
       deal.ts                    # 6 tools: deal_lookup, get_deal_status, ...
       approvals.ts               # 7 tools: check_renewal_eligibility, ...
       underwriting.ts            # 5 tools: get_application_progress, ...
       plaid.ts                   # 5 tools: check_plaid_status, send_plaid_link, ...
       credit.ts                  # 5 tools: check_credit_status, rerun_credit_check, ...
       contact.ts                 # 6 tools: get_merchant_contact_info, send_email, ...
       collections.ts             # 7 tools: get_payment_status, get_outstanding_balance, ...
       funding.ts                 # 4 tools: get_draw_details, get_funding_status, ...
       documents.ts               # 5 tools: get_application_pdf, get_contract_status, ...
       entity.ts                  # 5 tools: get_business_info, check_duplicate, ...
       partner.ts                 # 3 tools: get_partner_info, get_partner_commission, ...
     clients/
       lootos.ts                  # LootOS API client (or agent-browser bridge for now)
       hubspot.ts                 # HubSpot API client
       plaid.ts                   # Plaid API client
       email.ts                   # SendGrid/SES client
       sms.ts                     # Twilio client
   mcp.toml                       # MCP server manifest for OpenFang

 mcp.toml (registered with OpenFang):
 [mcp]
 name = "loot-tools"
 command = ["node", "tools/dist/server.js"]
 env = { LOOTOS_API_KEY = "${LOOTOS_API_KEY}" }

 [[tools]]
 name = "deal_lookup"
 description = "Search deals by business name, owner name, or email (fuzzy match)"
 input_schema = { type = "object", properties = { query = { type = "string" } }, required =
 ["query"] }

 [[tools]]
 name = "get_deal_status"
 description = "Get current deal status: Pre-Approved, Approved, Declined, Funded, Expired,
 In UW"
 input_schema = { type = "object", properties = { deal_id = { type = "string" } }, required =
  ["deal_id"] }

 # ... all 58 tools

 3. Skill Guides (skills/)

 SKILL.md files injected at runtime by OpenFang's skill system:

 skills/
   mca-lending-ops.md             # General MCA/lending operations knowledge
   plaid-troubleshooting.md       # Plaid connection issues playbook
   decline-handling.md            # How to handle decline inquiries
   collections-playbook.md        # Collections process and escalation
   renewal-workflow.md            # Renewal/line increase workflow
   partner-communication.md       # Tone, what to share, what NOT to share
   lootos-navigation.md           # LootOS data model and status meanings

 Each skill uses OpenFang's SKILL.md format:
 # Plaid Troubleshooting Skill

 ## Domain: Bank Account Linking
 - Tool: check_plaid_status(deal_id) — always check first
 - Tool: send_plaid_link(deal_id) — requires approval
 - Tool: check_manual_bank_upload_option(deal_id) — fallback

 ## Common Scenarios
 ### "Plaid won't connect"
 1. Check if Plaid is in error state or just unlinked
 2. If error → offer manual bank statement upload
 3. If unlinked → send fresh Plaid link
 4. Schedule follow-up check in 24h

 ### "Can they link a second account?"
 1. Check if additional bank linking is allowed for this deal type
 2. Use link_additional_bank_account if yes
 ...

 4. HubSpot Integration

 OpenFang doesn't bundle HubSpot, so we add it as an MCP tool in our tool server:

 // tools/src/categories/ticketing.ts
 export const createTicket: ToolDefinition = {
   name: "hubspot_create_ticket",
   description: "Create a HubSpot ticket for a conversation that needs tracking or
 escalation",
   input_schema: { /* subject, description, priority, deal_id */ },
   async execute(params) {
     const client = new HubSpotClient(process.env.HUBSPOT_API_KEY);
     const ticket = await client.crm.tickets.basicApi.create({ properties: { ... } });
     return { content: [{ type: "text", text: JSON.stringify(ticket) }] };
   }
 };

 export const updateTicket: ToolDefinition = { ... };
 export const getTicket: ToolDefinition = { ... };

 This adds 3 more tools (61 total) exposed via the same MCP server.

 5. Conversation Memory

 OpenFang has built-in SQLite + vector memory (openfang-memory crate). We use it:
 - Successful conversations auto-stored after resolution
 - Similar past conversations retrieved via vector search before agent responds
 - Seeded initially from existing src/data/analysis.json (2,745 analyzed threads)

 No custom code needed — OpenFang's memory system handles storage, compaction, and retrieval.

 6. Observability

 OpenFang exposes 140+ API endpoints including:
 - GET /api/agents/{id} — agent state
 - WS /api/agents/{id}/stream — real-time updates
 - GET /api/memory/sessions/{id} — conversation history
 - POST /api/memory/search — vector similarity search
 - GET /api/tools — registered tools
 - GET /api/hands/{name}/status — Hand execution status

 Plus its web dashboard (React-based). We may customize the dashboard later, but the built-in
  one covers: conversation traces, tool call chains, agent reasoning, and execution stats.

 ---
 What OpenFang Provides (we don't build)

 ┌──────────────────────────┬──────────────────────────────────────────────────────┐
 │        Capability        │                  OpenFang Component                  │
 ├──────────────────────────┼──────────────────────────────────────────────────────┤
 │ Slack real-time listener │ openfang-channels (40 adapters, rate-limited)        │
 ├──────────────────────────┼──────────────────────────────────────────────────────┤
 │ Email channel            │ openfang-channels (IMAP/SMTP)                        │
 ├──────────────────────────┼──────────────────────────────────────────────────────┤
 │ Agent loop + tool_use    │ openfang-runtime (3 LLM drivers, 27 providers)       │
 ├──────────────────────────┼──────────────────────────────────────────────────────┤
 │ Tool sandboxing          │ WASM dual-metered sandbox                            │
 ├──────────────────────────┼──────────────────────────────────────────────────────┤
 │ Guardrails (16 layers)   │ PII, SSRF, prompt injection, loop guard, audit trail │
 ├──────────────────────────┼──────────────────────────────────────────────────────┤
 │ Credential vault         │ AES-256-GCM (openfang-extensions)                    │
 ├──────────────────────────┼──────────────────────────────────────────────────────┤
 │ Memory + RAG             │ SQLite + vector embeddings (openfang-memory)         │
 ├──────────────────────────┼──────────────────────────────────────────────────────┤
 │ Observability API        │ 140+ REST/WS/SSE endpoints (openfang-api)            │
 ├──────────────────────────┼──────────────────────────────────────────────────────┤
 │ Dashboard                │ Built-in React web UI                                │
 ├──────────────────────────┼──────────────────────────────────────────────────────┤
 │ Audit trail              │ Merkle hash-chain (openfang-kernel)                  │
 ├──────────────────────────┼──────────────────────────────────────────────────────┤
 │ Scheduling               │ Cron-based Hand scheduling                           │
 ├──────────────────────────┼──────────────────────────────────────────────────────┤
 │ MCP server/client        │ 25 MCP templates (openfang-extensions)               │
 ├──────────────────────────┼──────────────────────────────────────────────────────┤
 │ 1Password (future)       │ Vault extension point                                │
 └──────────────────────────┴──────────────────────────────────────────────────────┘

 What We Build (Summary)

 ┌───────────────────────┬────────────────────────────────────────────────────────────────┐
 │       Component       │                          Description                           │
 ├───────────────────────┼────────────────────────────────────────────────────────────────┤
 │ hands/loot-slack-ops/ │ HAND.toml + system.md — real-time Slack responder              │
 ├───────────────────────┼────────────────────────────────────────────────────────────────┤
 │ hands/loot-email-ops/ │ HAND.toml + system.md — async email handler (all responses     │
 │                       │ need approval)                                                 │
 ├───────────────────────┼────────────────────────────────────────────────────────────────┤
 │ hands/loot-proactive/ │ HAND.toml + system.md — scheduled sweeps, follow-ups, ticket   │
 │                       │ hygiene                                                        │
 ├───────────────────────┼────────────────────────────────────────────────────────────────┤
 │ tools/ (MCP server)   │ 61 Loot-specific tools as a Node.js MCP server (shared by all  │
 │                       │ 3 Hands)                                                       │
 ├───────────────────────┼────────────────────────────────────────────────────────────────┤
 │ skills/               │ 7+ domain skill guides in markdown (shared by all 3 Hands)     │
 ├───────────────────────┼────────────────────────────────────────────────────────────────┤
 │ Seed data             │ Migrate 2,745 analyzed conversations into OpenFang memory      │
 ├───────────────────────┼────────────────────────────────────────────────────────────────┤
 │ tools/src/clients/    │ API clients for LootOS, HubSpot, Plaid, SendGrid, Twilio       │
 └───────────────────────┴────────────────────────────────────────────────────────────────┘

 ---
 Implementation Phases

 Phase 1: OpenFang + Slack Hand (Week 1)

 Goal: loot-slack-ops Hand processing one Slack thread end-to-end

 - Install OpenFang (openfang init)
 - Configure Slack channel in openfang.toml
 - Create hands/loot-slack-ops/HAND.toml + system.md (Blackbeard persona)
 - Build MCP tool server scaffold (tools/package.json, tools/src/server.ts)
 - Implement 5 starter tools: deal_lookup, get_deal_status, check_plaid_status,
 send_plaid_link, hubspot_create_ticket
 - Register MCP server in OpenFang config (mcp.toml)
 - Store Slack token + LootOS creds in OpenFang vault
 - Activate Hand: openfang hand activate loot-slack-ops
 - Test: post in Slack → agent reacts 👀, calls tools, responds with data

 Phase 2: Skills + Memory + Second Hand (Week 2)

 Goal: Domain expertise, conversation memory, and email Hand

 - Write 5 skill guides: mca-lending-ops, plaid-troubleshooting, decline-handling,
 collections-playbook, renewal-workflow
 - Seed OpenFang memory with existing analysis data (2,745 threads)
 - Expand tools to ~25 (add: approvals, underwriting, contact, collections categories)
 - Configure approval gates for write tools in loot-slack-ops HAND.toml
 - Create hands/loot-email-ops/HAND.toml + system.md (formal email persona, all responses
 need approval)
 - Configure email channel in openfang.toml
 - Test: Slack agent references skills + past conversations; email agent drafts for review

 Phase 3: Full Coverage + Proactive Hand (Week 3-4)

 Goal: All 61 tools, HubSpot, proactive sweeps

 - Implement remaining ~36 tools (funding, documents, entity, partner, credit categories)
 - Build HubSpot client (tools/src/clients/hubspot.ts) — create/update/get tickets
 - Create hands/loot-proactive/HAND.toml + system.md (scheduled sweep persona)
 - Configure proactive sweep: stale threads, pending Plaid, expiring approvals, UW queue
 delays
 - Write remaining skill guides (partner-communication, lootos-navigation)
 - Test: proactive Hand posts sweep summaries to #ops-alerts, updates HubSpot tickets

 Phase 4: Production Hardening (Week 4-5)

 Goal: Reliable, auditable, monitored

 - Review OpenFang audit trail for compliance needs
 - Configure per-tool rate limits and budget caps per Hand
 - Test guardrails: PII blocked, write-ops queued, email responses always reviewed
 - Customize OpenFang dashboard if needed (or use built-in)
 - Set up 1Password vault integration for service login credentials
 - Load test: simulate high-volume Slack + email activity with all 3 Hands active
 - Deploy to production (Docker or binary)

 What Gets Thrown Away (entire current codebase)

 - server/ — Express server, analyzer, investigator, store, slack-sync, slack-api
 - src/ — React dashboard, hooks, components, types
 - scripts/ — one-off analysis scripts
 - package.json, vite.config.ts, tsconfig.json, tailwind.config.ts — all frontend/backend
 config

 What Gets Preserved (as knowledge, not code)

 - Domain categories from analyzer.ts → skill guide tags
 - System prompts from analyzer.ts → system.md + skill guides
 - Slack user ID mappings → OpenFang channel config
 - Business name extraction patterns → tool implementations
 - LootOS page structure knowledge from investigator.ts → lootos.ts client
 - 2,745 analyzed conversations → seeded into OpenFang memory

 ---
 Verification

 After Phase 1 (Slack Hand)

 1. openfang hand status loot-slack-ops shows "active"
 2. Post "What's the status on Acme Corp?" in partner Slack channel
 3. Agent reacts with 👀, calls deal_lookup("Acme Corp"), responds with deal status
 4. Check GET /api/hands/loot-slack-ops/status shows execution trace
 5. Post a follow-up in same thread — agent reads latest state, doesn't double-respond
 6. Check OpenFang audit trail shows tool calls + response

 After Phase 2 (Skills + Memory + Email Hand)

 7. Post a Plaid issue in Slack — agent's response references Plaid Troubleshooting skill
 8. Post a similar question to one in memory — agent references prior successful pattern
 9. Trigger a write-op tool — approval gate fires, action queued
 10. Send email inquiry — loot-email-ops drafts formal response, queued for approval

 After Phase 3 (Full Coverage + Proactive Hand)

 11. All 61 tools callable from Slack and email conversations
 12. Complex multi-tool workflows work (check Plaid → send link → schedule follow-up → create
  ticket)
 13. HubSpot tickets created for escalated conversations
 14. loot-proactive posts sweep summary to #ops-alerts: stale threads, pending Plaid,
 expiring approvals
 15. All 3 Hands: openfang hand status loot-slack-ops loot-email-ops loot-proactive — all
 active
╌╌╌╌╌╌╌╌╌