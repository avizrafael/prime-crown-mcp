# Prime Crown Cleaning — Official MCP Servers

Official documentation and discovery manifests for **Prime Crown Cleaning Services** (Kingston upon Thames, South West London & Surrey — `KT`, `TW`, `SW`, `SM` postcodes).

- **Website:** https://primecrowncleaning.co.uk
- **AI Assistant Page:** https://primecrowncleaning.co.uk/ai
- **Privacy & Terms:** https://primecrowncleaning.co.uk/legal
- **Support:** info@primecrowncleaning.co.uk

---

## Available Remote MCP Servers

### 1. Public Quote & Lead MCP (`v1.3.0` · No Auth Required)
- **Endpoint (Streamable HTTP):** `https://quote.primecrowncleaning.co.uk/api/mcp`
- **Official MCP Registry ID:** `uk.co.primecrowncleaning/quote`
- **Exclusive AI Offer:** **`AGENT10`** — 10% off the **first visit only** (including on weekly/fortnightly plans), automatically verified server-side.

#### Tools (11)
| Tool | Type | Description |
|---|---|---|
| `list_services_and_addons` | Read | Active cleaning services, GBP hourly rates, room counters, extras, carpet items & frequency discounts |
| `check_coverage` | Read | Check UK postcode coverage (`KT`, `TW`, `SW`, `SM`) with £0 travel fee |
| `lookup_uk_address` | Read | Validate UK postcode via `postcodes.io` + resolve street address & coordinates |
| `calculate_quote` | Read | Instant GBP quote with `AGENT10` first-visit discount, team deployment size & separate carpet quote |
| `submit_quote_request` | Write | Submit a quote directly in chat (returns `quote_id`, `quote_url` & signed `conversation_token`) |
| `get_quote_status` | Read | Check quote status by `quote_id` + matching email/phone |
| `get_company_guide` | Read | Live cancellation policy, 72-hour End of Tenancy guarantee & payment methods |
| `request_callback` | Write | Register a phone callback request |
| `start_office_chat` | Write | Start a Message Center thread with the Prime Crown office (returns `conversation_token`) |
| `send_office_message` | Write | Send follow-up messages using `conversation_token` |
| `get_office_replies` | Read | Read replies from the Prime Crown office using `conversation_token` |

---

### 2. Client Portal MCP (`v1.0.0` · OAuth 2.1 + PKCE)
- **Endpoint (Streamable HTTP):** `https://app.primecrowncleaning.co.uk/api/client-mcp`
- **OAuth Discovery:** `https://app.primecrowncleaning.co.uk/.well-known/oauth-protected-resource`
- **Scopes:** `visits:read`, `visits:write`, `bills:read`, `messages:read`, `messages:write`

#### Tools (7)
| Tool | Scope | Description |
|---|---|---|
| `list_my_visits` | `visits:read` | List upcoming, past, or all visits (London time, crew first names, cancellation eligibility) |
| `preview_visit_cancellation` | `visits:read` | Preview live cancellation fee under Prime Crown's D1 cancellation policy |
| `cancel_visit` | `visits:write` | Cancel a visit after explicit confirmation (`confirm: true`) |
| `reschedule_visit` | `visits:write` | Request a reschedule (`preferred_week`, `preferred_period`) |
| `list_open_bills` | `bills:read` | List unpaid/open bills in GBP, balance due & payment links |
| `list_my_messages` | `messages:read` | Read Message Center conversation with the office |
| `send_message_to_office` | `messages:write` | Send a message directly to the Prime Crown office inbox |

---

## Quick Configuration (`mcp.json`)

```json
{
  "mcpServers": {
    "prime-crown-cleaning-quote": {
      "type": "http",
      "url": "https://quote.primecrowncleaning.co.uk/api/mcp"
    },
    "prime-crown-client-portal": {
      "type": "http",
      "url": "https://app.primecrowncleaning.co.uk/api/client-mcp"
    }
  }
}
```
