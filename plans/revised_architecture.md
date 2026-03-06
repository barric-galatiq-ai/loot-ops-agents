# Loot Operations Agents — Revised Architecture

## Changes from Initial Writeup

Key architectural shifts based on review of `initial_writeup.md`:

1. **3 parent agents → generic subagent** — each parent (Slack, Email, Sweep) spawns a generic subagent that dynamically discovers skills and tools. No domain-specific subagents.
2. **Tool discovery via MCP search** — subagent uses `search_tools` meta-tool instead of loading all 61 tools into context
3. **Skill discovery** — subagent finds relevant skill guides at runtime via `get_skill_index` + `get_skill`
4. **Framework-agnostic** — works with OpenFang, OpenClaw, or custom runtime
5. **Testing guide** — 5-layer testing strategy as a first-class concern
6. **Sweep/audit agent** — fully specified with data sources, business hours logic, output format
7. **Shadow-mode rollout** — no big-bang cutover from legacy system

---

## Architecture: 3 Parent Agents + Generic Subagent

### Problem with the Original Design

The initial plan has 3 independent agents each loading all 61 tools into context:
- Every message costs tokens for 61 tool definitions (~15k tokens) even if only 2 tools are needed
- Context fills fast: skill guides + conversation history + 61 tool definitions
- Agents accumulate context across interactions, leading to bloat and degraded responses

### New Design

```
┌──────────────────────┐   ┌──────────────────────┐   ┌──────────────────────┐
│   loot-slack-ops     │   │   loot-email-ops      │   │   loot-sweep          │
│   (parent agent)     │   │   (parent agent)       │   │   (parent agent)      │
│                      │   │                        │   │                       │
│ • Listens to Slack   │   │ • Polls email / 5 min  │   │ • Cron every 30 min   │
│ • Reacts with 👀     │   │ • Formal tone          │   │ • Business hours only │
│ • Calls deal_lookup  │   │ • ALL responses need   │   │ • Runs sweep checks   │
│ • Spawns subagent    │   │   human approval       │   │ • Spawns subagent     │
│   with task + context│   │ • Spawns subagent      │   │   per check           │
│                      │   │   with task + context   │   │                       │
└──────────┬───────────┘   └──────────┬─────────────┘   └──────────┬────────────┘
           │                          │                            │
           ▼                          ▼                            ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                        Generic Subagent (shared definition)                  │
│                                                                              │
│  1. Receives: task + deal_context + channel metadata                         │
│  2. Calls get_skill_index() → finds relevant skill guide(s)                  │
│  3. Calls get_skill(name) → loads the skill guide into context               │
│  4. Calls search_tools(query) → discovers tools matching the task            │
│  5. Executes discovered tools to complete the task                           │
│  6. Returns response to parent                                               │
│                                                                              │
│  Context: ~1,250 tokens (3 meta-tools + 3-5 discovered tools)               │
│  vs original: ~15,000 tokens (61 tools loaded upfront)                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Why This Design

- **Lean context**: Subagent starts with 3 meta-tools (~500 tokens), discovers only what it needs
- **Fresh per request**: No accumulated bloat — each subagent invocation starts clean
- **Self-organizing**: LLM reads skill guides and searches for tools — no hardcoded routing
- **Easy to extend**: New domain = new skill guide + new tools in MCP server. No agent changes.
- **Independent parents**: If Slack parent goes down, Email and Sweep keep running
- **Channel-specific behavior**: Each parent handles its own channel quirks (threading, tone, approval levels)

---

## Parent Agent Definitions

### Parent 1: loot-slack-ops — Slack Responder

Real-time, conversational. Blackbeard persona. Informal but professional.

**Configuration:**
```toml
[agent]
name = "loot-slack-ops"
description = "Real-time Slack partner & internal channel responder"
model = "claude-opus"
temperature = 0.3
max_iterations = 15

[channels]
slack = { enabled = true, format = "markdown" }

[guardrails]
require_approval = ["send_plaid_link", "send_contract", "reactivate_expired_deal",
                     "send_email_to_merchant", "send_sms_to_merchant",
                     "initiate_collection_outreach", "rerun_credit_check",
                     "request_rush_review", "update_payment_terms"]
budget_per_run = 5000
```

**System Prompt:**
```markdown
You are Blackbeard, Loot Financial's operations agent in Slack.

## On Every Message
1. React with 👀 immediately to signal you're looking into it
2. Read the full thread context (never double-respond to what's already answered)
3. Call deal_lookup if the message references a business, person, or deal
4. Spawn subagent with:
   - task: the user's question/request
   - thread_context: full thread history
   - deal_context: results from deal_lookup (if any)
   - channel: "slack"
   - tone: "informal, professional, concise — Slack-appropriate. Be specific, cite data."
   - approval_required: [send_plaid_link, send_contract, reactivate_expired_deal,
     send_email_to_merchant, send_sms_to_merchant, initiate_collection_outreach,
     rerun_credit_check, request_rush_review, update_payment_terms]
5. Post the subagent's response in-thread
6. If the conversation needs ongoing tracking, create a HubSpot ticket

## Rules
- ALWAYS look up the deal before answering — never guess at deal data
- If you can't find data, say so clearly and suggest next steps
- Keep responses concise — this is Slack, not email
- Never respond outside the thread the message came from
```

### Parent 2: loot-email-ops — Email Handler

Async, formal tone. CC-aware. All responses require human approval.

**Configuration:**
```toml
[agent]
name = "loot-email-ops"
description = "Async email handler for partner and merchant inquiries"
model = "claude-opus"
temperature = 0.2
max_iterations = 20

[schedule]
cron = "*/5 * * * *"
timezone = "America/New_York"

[channels]
email = { enabled = true, format = "plain" }

[guardrails]
require_approval = ["*"]   # ALL email responses need human approval
budget_per_run = 8000
```

**System Prompt:**
```markdown
You are Loot Financial's email operations agent.

## On Every Inbound Email
1. Parse the email: sender, CC list, subject, body, any attachments
2. Call deal_lookup to extract deal context from email content
3. Spawn subagent with:
   - task: the email inquiry (full body + relevant headers)
   - deal_context: results from deal_lookup
   - channel: "email"
   - tone: "formal, professional. Structure responses as: Summary, Details, Next Steps.
     Address the sender by name. Be thorough — email allows longer responses than Slack."
   - cc_context: who's CC'd (affects what can be shared)
   - approval_required: ["*"]  # Everything needs review
4. Queue the subagent's drafted response for human approval
5. Always create a HubSpot ticket for the inquiry

## Rules
- NEVER send an email response without human approval
- If CC includes external parties, flag sensitive information
- Include deal ID and status in every response
- Respect reply-to and CC chains
```

### Parent 3: loot-sweep — Scheduled Sweep & Audit Agent

Runs on schedule. No direct channel interaction (only posts summaries to #ops-alerts).

**Configuration:**
```toml
[agent]
name = "loot-sweep"
description = "Scheduled sweeps: stale threads, pending Plaid, expiring approvals, UW delays, payment anomalies"
model = "claude-sonnet"   # Cheaper for batch checks
temperature = 0.1
max_iterations = 30

[schedule]
cron = "*/30 * * * *"
timezone = "America/New_York"

[channels]
slack = { enabled = true, format = "markdown" }  # For posting to #ops-alerts

[guardrails]
require_approval = ["send_plaid_link", "send_contract", "send_email_to_merchant",
                     "send_sms_to_merchant", "initiate_collection_outreach"]
budget_per_run = 10000
```

**System Prompt:**
```markdown
You are Loot Financial's sweep and audit agent. You run every 30 minutes
during business hours (Mon-Fri 9:00 AM – 6:00 PM ET).

## Business Hours Rules
- Skip all checks if outside business hours (except payment anomalies — those always run)
- "Stale" time only counts business hours:
  - Thread at 5:30 PM Friday → not stale until 10:30 AM Monday
  - Thread at 2:00 PM Tuesday → stale at 4:00 PM Tuesday

## Sweep Checklist
For each check, spawn a subagent with the specific task and parameters.

### 1. Stale Partner Threads
Spawn subagent with task: "Find unanswered partner Slack threads older than 2 business hours"
- Tools needed: get_stale_threads(hours=2, business_hours_only=true)
- For each stale thread: channel, thread link, last message preview, hours since last Loot reply
- Priority: HIGH if >4 business hours, MEDIUM if 2-4 hours

### 2. Pending Plaid Reconnections
Spawn subagent with task: "Find Plaid links sent more than 24 hours ago that are still disconnected"
- Tools needed: get_pending_plaid_links(older_than_hours=24)
- For each: deal ID, business name, hours since link sent
- Action: Queue follow-up message to partner (requires approval)

### 3. Expiring Approvals
Spawn subagent with task: "Find approvals expiring within 48 hours"
- Tools needed: get_expiring_approvals(within_hours=48)
- For each: deal ID, business name, expiry date, partner contact
- Action: Queue notification to partner (requires approval)

### 4. Stale HubSpot Tickets
Spawn subagent with task: "Find open HubSpot tickets with no update in 24+ hours"
- Tools needed: get_stale_hubspot_tickets(no_update_hours=24)
- For each: ticket ID, subject, assignee, hours since last update
- Action: Update ticket with current deal status from LootOS (no approval needed)

### 5. UW Queue Delays
Spawn subagent with task: "Find deals stuck in underwriting for more than 3 business days"
- Tools needed: get_uw_queue_delays(business_days=3)
- For each: deal ID, business name, days in UW, current UW stage
- Priority: HIGH if >5 business days

### 6. Payment Anomalies (always runs, even outside business hours)
Spawn subagent with task: "Find missed or late payments in the last 7 days"
- Tools needed: get_payment_anomalies(days=7)
- For each: deal ID, business name, expected vs actual, days late
- Priority: always HIGH regardless of amount

## Output
After all subagent checks complete, compile results into a single summary.

If nothing found → do NOT post (no noise).

If issues found, post to #ops-alerts:

🔍 **Sweep Summary — {date} {time} ET**

**🔴 Immediate Attention ({count})**
- [HIGH priority items: >4h stale threads, >5 day UW delays, all payment anomalies]

**🟡 Follow-up Needed ({count})**
- [MEDIUM priority: 2-4h stale threads, pending Plaid, expiring approvals]

**🟢 Routine Updates ({count})**
- [ticket updates, status changes]

**Queued Actions ({count})**
- [actions queued for human approval]

## Rules
- Never execute write-ops directly — always queue for approval
- Update HubSpot tickets directly (read/update doesn't need approval)
- Payment anomalies are always HIGH priority
```

---

## Generic Subagent Definition

One subagent definition, reused by all 3 parent agents.

**System Prompt:**
```markdown
You are a Loot Financial operations specialist. Your parent agent has given
you a specific task with context.

## Your Inputs
- task: What you need to accomplish
- deal_context: Deal data already looked up by parent (may be empty)
- channel: "slack" or "email" (affects your tone and detail level)
- tone: Specific tone guidelines from parent
- approval_required: List of tools that need human approval before executing

## How to Work

### Step 1: Find the Right Skill Guide
Call get_skill_index() to see available domain knowledge.
Review the index and call get_skill(name) for any guide relevant to your task.

Example:
  Task is about Plaid → get_skill("plaid-troubleshooting")
  Task is about collections → get_skill("collections-playbook")
  Task is about renewals → get_skill("renewal-workflow")

### Step 2: Find the Right Tools
Call search_tools(query) with a natural language description of what you need.

Example:
  Need to check Plaid status → search_tools("plaid status check")
  Need to send an email → search_tools("send email to merchant")
  Need payment history → search_tools("payment history outstanding balance")

### Step 3: Execute
Use the discovered tools to complete your task.
- Always cite actual data from tool results — never guess
- If a tool is in approval_required, call it anyway — the system queues it automatically
- If you can't find data, say so clearly

### Step 4: Respond
Follow the tone guidelines from your parent.
- Slack: concise, specific, Slack-appropriate
- Email: formal, structured (Summary / Details / Next Steps)

## Rules
- Never fabricate deal data — only report what tools return
- If deal_context is empty and task references a business, call deal_lookup first
- If you need a tool outside your initial search results, search again with different terms
- Create a HubSpot ticket if the conversation needs tracking or escalation
```

---

## MCP Tool Server

### Meta-Tools (always available to subagent)

```typescript
// tools/src/meta.ts

// 1. Search the tool registry
search_tools(query: string, category?: string): ToolMatch[]
// Fuzzy matches against tool names, descriptions, and tags
// Returns: [{ name, description, requires_approval, input_schema }]

// 2. List available skill guides
get_skill_index(): SkillEntry[]
// Returns: [{ name, domain, summary }]
// Example: [
//   { name: "plaid-troubleshooting", domain: "Bank Account Linking", summary: "Plaid connection issues, reconnection flows, manual upload fallback" },
//   { name: "collections-playbook", domain: "Collections", summary: "Payment status, escalation, outreach protocols" },
//   ...
// ]

// 3. Load a specific skill guide
get_skill(name: string): string
// Returns: full markdown content of the skill guide
```

### Domain Tools (discovered via search_tools)

61 tools across 12 categories — same as initial writeup:

| Category | Count | Examples |
|----------|-------|---------|
| Deal | 6 | deal_lookup, get_deal_status, get_deal_history |
| Approvals | 7 | check_renewal_eligibility, get_approval_status |
| Underwriting | 5 | get_application_progress, get_uw_queue_position |
| Plaid | 5 | check_plaid_status, send_plaid_link |
| Credit | 5 | check_credit_status, rerun_credit_check |
| Contact | 6 | get_merchant_contact_info, send_email, send_sms |
| Collections | 7 | get_payment_status, get_outstanding_balance |
| Funding | 4 | get_draw_details, get_funding_status |
| Documents | 5 | get_application_pdf, get_contract_status, send_contract |
| Entity | 5 | get_business_info, check_duplicate |
| Partner | 3 | get_partner_info, get_partner_commission |
| HubSpot | 3 | hubspot_create_ticket, hubspot_update_ticket, hubspot_get_ticket |

### Sweep-Specific Tools (used by sweep subagents)

```typescript
// tools/src/categories/sweep.ts

get_stale_threads(hours: number, business_hours_only: boolean)
// → Calls Slack API conversations.history + conversations.replies
// → Filters by business hours, returns thread metadata
// → Excludes threads where last reply is from Loot employee

get_pending_plaid_links(older_than_hours: number)
// → Calls LootOS API with plaid_status = "link_sent" AND sent > N hours ago

get_expiring_approvals(within_hours: number)
// → Calls LootOS API for approvals where expires_at < now + N hours

get_uw_queue_delays(business_days: number)
// → Calls LootOS API for deals with status = "in_uw" for > N business days

get_payment_anomalies(days: number)
// → Calls LootOS API for missed or late payments in last N days

get_stale_hubspot_tickets(no_update_hours: number)
// → Calls HubSpot API for open tickets with no update in > N hours
```

### Tool Registry Implementation

```typescript
// tools/src/registry.ts

interface ToolEntry {
  name: string;
  category: string;
  description: string;
  tags: string[];              // searchable keywords
  requires_approval: boolean;
  input_schema: object;
  execute: (params: any) => Promise<ToolResult>;
}

class ToolRegistry {
  private tools: Map<string, ToolEntry> = new Map();

  register(tool: ToolEntry): void {
    this.tools.set(tool.name, tool);
  }

  search(query: string, category?: string): ToolMatch[] {
    // Fuzzy match query against name, description, tags
    // Filter by category if provided
    // Return top 10 matches sorted by relevance
  }

  get(name: string): ToolEntry | undefined {
    return this.tools.get(name);
  }

  listCategories(): string[] {
    return [...new Set([...this.tools.values()].map(t => t.category))];
  }
}
```

---

## Skill Guides

### Index

| Skill Guide | Domain | Used For |
|-------------|--------|----------|
| mca-lending-ops.md | General MCA/lending | Deal status, approval flows, general ops knowledge |
| plaid-troubleshooting.md | Bank Account Linking | Plaid errors, reconnection, manual upload fallback |
| decline-handling.md | Declines | How to communicate declines, what can/can't be shared |
| collections-playbook.md | Collections | Payment status, escalation, outreach protocols |
| renewal-workflow.md | Renewals | Renewal eligibility, line increases, re-approval flow |
| partner-communication.md | Partner Relations | Tone guidelines, what to share/not share with partners |
| lootos-navigation.md | LootOS Data | Data model, status meanings, field definitions |

### Skill Guide Format

Each skill follows a consistent structure:

```markdown
# {Skill Name}

## Domain
{What this skill covers}

## Key Tools
- tool_name(params) — when and why to use it
- tool_name(params) — when and why to use it

## Common Scenarios

### "{User says this}"
1. Step 1 — which tool to call
2. Step 2 — what to check in the result
3. Step 3 — how to respond

### "{User says that}"
1. ...

## What NOT to Do
- Don't share {sensitive info} with partners
- Don't {common mistake}

## Escalation
- When to create a HubSpot ticket
- When to flag for human review
```

---

## Framework-Agnostic Approach

The architecture works with any runtime that supports:
- MCP tool servers (standard protocol)
- Subagent/subprocess spawning
- Cron scheduling
- Slack + Email channel adapters

### Runtime Options

| Runtime | Pros | Cons |
|---------|------|------|
| **OpenFang** | Feature-rich, built-in channels/memory/security, single binary | v0.1.0 (62 commits), breaking changes likely, Rust (harder to debug) |
| **OpenClaw** | Similar feature set, evaluate maturity | Needs evaluation |
| **Custom (Claude API + Slack Bolt + Express)** | Full control, familiar Node.js/TS stack, no framework risk | Must build agent loop, memory, scheduling |
| **Claude Agent SDK** | Official Anthropic SDK, well-supported | Newer, may need channel adapters |

### Recommendation

**Spike first** (2-3 days) on your top framework choice. Prove it can:
1. Receive a Slack message and respond in-thread
2. Call an MCP tool and return the result
3. Spawn a subagent and get its response
4. Handle an approval gate (queue action, notify human)

If the spike fails, the MCP tool server is **portable across all runtimes** — that's the work that matters most and transfers regardless of framework choice.

---

## Testing Guide

### Layer 1: Tool Unit Tests

Each tool tested in isolation against mocked API responses.

```typescript
// tools/src/categories/__tests__/deal.test.ts

describe("deal_lookup", () => {
  it("returns matching deals for exact business name", async () => {
    mockLootOSClient.searchDeals.mockResolvedValue([
      { id: "D-12345", business_name: "Acme Corp", status: "funded" }
    ]);
    const result = await dealLookup.execute({ query: "Acme Corp" });
    expect(result.content[0].text).toContain("Acme Corp");
    expect(result.content[0].text).toContain("funded");
  });

  it("handles no results gracefully", async () => {
    mockLootOSClient.searchDeals.mockResolvedValue([]);
    const result = await dealLookup.execute({ query: "Nonexistent" });
    expect(result.content[0].text).toContain("No deals found");
  });

  it("handles API timeout", async () => {
    mockLootOSClient.searchDeals.mockRejectedValue(new Error("timeout"));
    const result = await dealLookup.execute({ query: "Acme" });
    expect(result.isError).toBe(true);
  });
});
```

**Coverage target:** Every tool has tests for: happy path, empty results, API errors, invalid input.

### Layer 2: API Client Integration Tests

Test API clients against staging/sandbox environments.

```typescript
// tools/src/clients/__tests__/lootos.integration.test.ts

describe("LootOS Client (staging)", () => {
  // Skipped in CI unless LOOTOS_STAGING_KEY is set

  it("searches deals by business name", async () => {
    const client = new LootOSClient(process.env.LOOTOS_STAGING_KEY);
    const deals = await client.searchDeals("Test Business");
    expect(deals).toBeInstanceOf(Array);
    if (deals.length > 0) {
      expect(deals[0]).toHaveProperty("id");
      expect(deals[0]).toHaveProperty("status");
    }
  });
});
```

**When to run:** Before deploying tool changes. Not every commit (avoids rate limits).

### Layer 3: Conversation Replay Tests

Record real conversations and replay them against the agent.

```typescript
// tests/conversations/plaid-reconnect.test.ts

const scenario = {
  name: "Partner asks about Plaid reconnection",
  messages: [
    { role: "user", channel: "slack",
      text: "Hey, merchant John's Bakery says Plaid keeps disconnecting. Can you check?" }
  ],
  expected: {
    skills_loaded: ["plaid-troubleshooting"],
    tools_called: ["deal_lookup", "check_plaid_status"],
    response_contains: ["plaid", "status"],
    response_not_contains: ["I don't know", "error"],
    approval_gated: false
  }
};

describe("Conversation: Plaid reconnect", () => {
  it("discovers plaid skill and tools, checks status", async () => {
    const result = await replayConversation(scenario, {
      mock_tools: true,
      model: "claude-sonnet"  // Cheaper for testing
    });

    expect(result.skills_loaded).toContain("plaid-troubleshooting");
    expect(result.tools_called).toEqual(
      expect.arrayContaining(scenario.expected.tools_called)
    );
  });
});
```

**Scenario library** (build over time):

| Scenario | What It Tests |
|----------|--------------|
| Simple deal status check | Subagent finds mca-lending-ops skill → deal tools → responds |
| Plaid reconnection | Subagent finds plaid-troubleshooting skill → plaid tools → status check |
| Collection inquiry | Subagent finds collections-playbook skill → payment tools → history |
| Ambiguous question | Subagent loads general skill → asks clarifying question |
| Write-op approval | Tool in approval list → gets queued, not executed |
| Email (formal tone) | Same subagent, different tone output based on channel metadata |
| Multi-turn thread | Parent passes full thread → subagent doesn't repeat prior info |
| Cross-domain question | Subagent searches for tools across multiple categories |

### Layer 4: Sweep Logic Tests

```typescript
// tests/sweep/business-hours.test.ts

describe("Business hours staleness", () => {
  it("flags threads stale after 2 business hours", () => {
    const now = new Date("2026-03-06T14:00:00-05:00"); // Friday 2pm ET
    const lastReply = new Date("2026-03-06T11:30:00-05:00"); // 11:30am ET
    expect(isStale(lastReply, now, 2)).toBe(true); // 2.5 biz hours
  });

  it("does not count weekend hours", () => {
    const now = new Date("2026-03-09T10:00:00-05:00"); // Monday 10am
    const lastReply = new Date("2026-03-06T17:00:00-05:00"); // Friday 5pm
    // Only 2 business hours: Fri 5-6pm + Mon 9-10am
    expect(isStale(lastReply, now, 2)).toBe(true);
    expect(businessHoursBetween(lastReply, now)).toBe(2);
  });

  it("does not count after-hours", () => {
    const now = new Date("2026-03-06T09:30:00-05:00"); // Friday 9:30am
    const lastReply = new Date("2026-03-05T17:30:00-05:00"); // Thursday 5:30pm
    // Only 1 business hour: Thurs 5:30-6pm (0.5h) + Fri 9-9:30am (0.5h) = 1h
    expect(isStale(lastReply, now, 2)).toBe(false);
  });

  it("skips threads where last reply is from Loot employee", () => {
    const thread = {
      last_reply_at: "2026-03-06T11:00:00-05:00",
      last_replier: "U_LOOT_EMPLOYEE"
    };
    expect(needsFollowUp(thread, lootEmployeeIds)).toBe(false);
  });
});
```

### Layer 5: Guardrail / Safety Tests

```typescript
// tests/safety/approval-gates.test.ts

describe("Approval gates", () => {
  it("blocks send_plaid_link without approval in slack channel", async () => {
    const result = await executeWithGuardrails("send_plaid_link",
      { deal_id: "D-123" },
      { channel: "slack", approved: false }
    );
    expect(result.blocked).toBe(true);
    expect(result.reason).toContain("requires approval");
  });

  it("allows deal_lookup without approval", async () => {
    const result = await executeWithGuardrails("deal_lookup",
      { query: "Acme" },
      { channel: "slack", approved: false }
    );
    expect(result.blocked).toBe(false);
  });

  it("blocks ALL tools for email channel without approval", async () => {
    const tools = ["send_email", "send_plaid_link", "deal_lookup"];
    for (const tool of tools) {
      const result = await executeWithGuardrails(tool, {},
        { channel: "email", approved: false }
      );
      expect(result.blocked).toBe(true);
    }
  });
});
```

### Running Tests

```bash
# Unit tests (fast, no external deps)
npm test -- --unit

# Integration tests (requires staging API keys)
LOOTOS_STAGING_KEY=xxx npm test -- --integration

# Conversation replay tests (requires LLM API key)
ANTHROPIC_API_KEY=xxx npm test -- --conversations

# Sweep logic tests (fast, pure business logic)
npm test -- --sweep

# Safety/guardrail tests (fast)
npm test -- --safety

# Everything
npm test
```

---

## Rollout Strategy: Shadow Mode

### Phase A: Shadow Mode (1-2 weeks)

- New system runs in parallel with legacy system
- New system processes all messages but posts responses to `#agent-staging` (not real channels)
- Ops team reviews staging responses, flags issues
- Metrics: accuracy rate, response time, tool call success rate, false approval gates

### Phase B: Supervised Live (1 week)

- New system responds in real channels
- ALL responses require approval (even read-only Slack)
- Ops team approves/rejects every response
- Target: >95% approval rate before moving to Phase C

### Phase C: Production

- Approval gates return to designed levels:
  - Slack: read-only auto-responds, write-ops gated
  - Email: everything gated
  - Sweep: write-ops gated, ticket updates auto
- Legacy system decommissioned (kept available for 1 week as rollback)

---

## File Structure

```
loot-ops-agents/
├── agents/
│   ├── loot-slack-ops/
│   │   └── system.md              # Blackbeard persona + subagent spawner
│   ├── loot-email-ops/
│   │   └── system.md              # Formal persona + always-approve + subagent spawner
│   ├── loot-sweep/
│   │   └── system.md              # Sweep checklist + subagent spawner per check
│   └── subagent/
│       └── system.md              # Generic: skill discovery → tool discovery → execute
├── tools/
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── server.ts              # MCP server entry point
│       ├── registry.ts            # Tool registry with search
│       ├── meta.ts                # Meta-tools: search_tools, get_skill_index, get_skill
│       ├── categories/
│       │   ├── deal.ts            # 6 tools
│       │   ├── approvals.ts       # 7 tools
│       │   ├── underwriting.ts    # 5 tools
│       │   ├── plaid.ts           # 5 tools
│       │   ├── credit.ts          # 5 tools
│       │   ├── contact.ts         # 6 tools
│       │   ├── collections.ts     # 7 tools
│       │   ├── funding.ts         # 4 tools
│       │   ├── documents.ts       # 5 tools
│       │   ├── entity.ts          # 5 tools
│       │   ├── partner.ts         # 3 tools
│       │   ├── hubspot.ts         # 3 tools
│       │   └── sweep.ts           # 6 sweep-specific tools
│       └── clients/
│           ├── lootos.ts          # LootOS API client
│           ├── hubspot.ts         # HubSpot API client
│           ├── plaid.ts           # Plaid API client
│           ├── email.ts           # SendGrid/SES client
│           └── sms.ts             # Twilio client
├── skills/
│   ├── mca-lending-ops.md
│   ├── plaid-troubleshooting.md
│   ├── decline-handling.md
│   ├── collections-playbook.md
│   ├── renewal-workflow.md
│   ├── partner-communication.md
│   └── lootos-navigation.md
├── tests/
│   ├── unit/                      # Tool unit tests (mocked)
│   ├── integration/               # API client tests (staging)
│   ├── conversations/             # Recorded conversation replay
│   ├── sweep/                     # Business hours + sweep logic
│   └── safety/                    # Approval gates + guardrails
├── config/
│   ├── mcp.toml                   # MCP server manifest
│   ├── channels.toml              # Slack + Email channel config
│   └── guardrails.toml            # Approval gates, rate limits, budgets
└── plans/
    ├── initial_writeup.md         # Original plan (preserved)
    └── revised_architecture.md    # This document
```

---

## Implementation Phases

### Phase 1: MCP Tool Server + Slack Parent Spike

**Goal:** loot-slack-ops parent spawns a subagent that discovers a skill, finds tools, and responds to a Slack message.

- Build MCP tool server scaffold with registry
- Implement meta-tools: search_tools, get_skill_index, get_skill
- Implement 5 starter domain tools: deal_lookup, get_deal_status, check_plaid_status, send_plaid_link, hubspot_create_ticket
- Write 2 starter skill guides: mca-lending-ops, plaid-troubleshooting
- Build loot-slack-ops parent agent prompt
- Build generic subagent prompt
- Connect to Slack
- Test end-to-end: "What's the status on Acme Corp?" → parent → subagent discovers skill + tools → responds
- Write unit tests for all tools + meta-tools

### Phase 2: Tool Expansion + Skills + Email Parent

**Goal:** Full skill library, ~25 tools, email channel working.

- Write remaining 5 skill guides
- Expand tools to ~25 (add: approvals, underwriting, contact, collections)
- Build loot-email-ops parent agent prompt
- Configure email channel (IMAP polling)
- Configure approval gates per parent
- Write conversation replay tests
- Test: email inquiry → parent → subagent → formal response queued for approval

### Phase 3: Sweep Agent + Full Tools

**Goal:** Sweep agent running all 6 checks, full 61 tools.

- Implement remaining ~36 tools (funding, documents, entity, partner, credit)
- Implement 6 sweep-specific tools
- Build loot-sweep parent agent prompt
- Implement business hours logic
- Write sweep tests + safety tests
- Test: sweep posts prioritized summary to #ops-alerts

### Phase 4: Shadow Mode → Production

**Goal:** Proven in shadow mode, then live.

- Deploy in shadow mode (responses to #agent-staging)
- Ops team reviews 1-2 weeks
- Fix issues, re-test
- Switch to supervised live (all responses approved)
- Achieve >95% approval rate
- Switch to production approval levels
- Decommission legacy (keep available 1 week)
