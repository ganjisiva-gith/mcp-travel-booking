# MCP Multi-Agent Travel Booking (Flight + Hotel + Email)

A working example of the **Model Context Protocol (MCP)** used to build three
independent agents that collaborate on a trip-booking task:

| Agent | File | Exposes (MCP tools) |
|---|---|---|
| ✈️ **Flight Agent** | `servers/flight_agent.py` | `search_flights`, `book_flight` |
| 🏨 **Hotel Agent** | `servers/hotel_agent.py` | `search_hotels`, `book_hotel` |
| 📧 **Email Agent** | `servers/email_agent.py` | `send_email` |
| 🧠 **Orchestrator** | `orchestrator/coordinator.py` | connects to all three agents and uses Claude to coordinate them |

Each agent is a **standalone MCP server** (runs over the `stdio` transport).
The **Orchestrator** is an MCP **client** that launches all three servers as
subprocesses, discovers their tools automatically, and uses Claude (via the
Anthropic API) in an agentic tool-use loop to:

1. Ask the **Flight Agent** to search and book a flight
2. Feed the flight's destination/arrival date into the **Hotel Agent** to
   search and book a matching hotel — this is the "agent-to-agent" hand-off:
   the output of Agent 1 becomes the input to Agent 2, decided live by the LLM
3. Compose a confirmation summary and ask the **Email Agent** to send it to
   your inbox

```
                         ┌─────────────────────────┐
                         │   orchestrator/          │
                         │   coordinator.py         │
                         │  (Claude + MCP Client)   │
                         └───────────┬──────────────┘
                     stdio (subprocess) │ MCP protocol
              ┌──────────────┬──────────┴───────────┬───────────────┐
              ▼              ▼                      ▼
     ┌─────────────────┐ ┌─────────────────┐ ┌──────────────────┐
     │  Flight Agent    │ │  Hotel Agent     │ │  Email Agent      │
     │  (MCP Server)    │ │  (MCP Server)    │ │  (MCP Server)     │
     │  search_flights  │ │  search_hotels   │ │  send_email       │
     │  book_flight     │ │  book_hotel      │ │  (SMTP)           │
     └─────────────────┘ └─────────────────┘ └──────────────────┘
```

> This project uses **mock data** (`mock_data/flights.json`,
> `mock_data/hotels.json`) for flight/hotel inventory so you can run it
> immediately with no external booking API keys. Swap in a real flight/hotel
> API later — the MCP tool interfaces stay the same.

---

## 1. Prerequisites

- Python **3.10+**
- An **Anthropic API key** (for the orchestrator's Claude-driven reasoning) —
  get one at https://console.anthropic.com/settings/keys
- An email account you can send from via SMTP (Gmail, Outlook, etc.)

---

## 2. Download the project

Download/unzip the project folder you were given (`mcp-travel-booking/`), or
if you're setting it up from scratch, recreate this folder structure:

```
mcp-travel-booking/
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
├── test_agents.py
├── mock_data/
│   ├── flights.json
│   └── hotels.json
├── servers/
│   ├── flight_agent.py
│   ├── hotel_agent.py
│   └── email_agent.py
└── orchestrator/
    └── coordinator.py
```

---

## 3. Install dependencies

```bash
cd mcp-travel-booking

# (recommended) create a virtual environment
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

This installs:
- `mcp` — the official Python MCP SDK (server + client, `FastMCP` API)
- `anthropic` — the Claude API SDK, used by the orchestrator
- `python-dotenv` — loads your `.env` file

---

## 4. Configure your credentials

Copy the example env file and fill in your real values:

```bash
cp .env.example .env
```

Edit `.env`:

```ini
ANTHROPIC_API_KEY=sk-ant-...your key...

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_16_char_app_password

TRAVELER_NAME=John Doe
ORIGIN=DEL
DESTINATION=BOM
TRAVEL_DATE=2026-09-10
NIGHTS=3
RECIPIENT_EMAIL=you@example.com   # <-- your email, where the confirmation is sent
```

### Getting a Gmail App Password (most common setup)
Gmail blocks plain-password SMTP logins. You need an **App Password**:
1. Turn on 2-Step Verification on your Google account: https://myaccount.google.com/signinoptions/two-step-verification
2. Go to https://myaccount.google.com/apppasswords
3. Create an app password (choose "Mail" / "Other") and copy the 16-character code
4. Paste it into `SMTP_PASSWORD` in `.env` (not your normal Gmail password)

Using Outlook/Office365 instead? Set `SMTP_HOST=smtp.office365.com`, `SMTP_PORT=587`,
and use your normal account credentials (or an app password if MFA is enabled).

---

## 5. (Optional) Sanity-check the agents directly

Before involving Claude, you can verify the three MCP servers start up and
respond correctly by running the included smoke test:

```bash
python test_agents.py
```

Expected output: it lists each agent's tools, books a sample flight and
hotel using the mock data, and attempts a test email (it will show an SMTP
error until you've configured `.env` correctly — that's expected).

---

## 6. Run the full multi-agent booking flow

```bash
python orchestrator/coordinator.py
```

By default it books a trip using the values from your `.env`
(`ORIGIN` → `DESTINATION` on `TRAVEL_DATE`, staying `NIGHTS` nights, emailing
`RECIPIENT_EMAIL`). You'll see logs like:

```
[orchestrator] Connected to 'flight' agent (flight_agent.py)
[orchestrator] Connected to 'hotel' agent (hotel_agent.py)
[orchestrator] Connected to 'email' agent (email_agent.py)
[orchestrator] 5 tools available across all agents

[orchestrator] Calling flight__search_flights with {'origin': 'DEL', 'destination': 'BOM', 'date': '2026-09-10'}
[orchestrator] Result: {"status": "ok", "flights": [...]}

[orchestrator] Calling flight__book_flight with {'flight_id': '6E345', 'passenger_name': 'John Doe'}
[orchestrator] Result: {"status": "confirmed", "confirmation_code": "FL-XXXXXX", ...}

[orchestrator] Calling hotel__search_hotels with {'city': 'BOM', 'checkin': '2026-09-10', 'checkout': '2026-09-13'}
[orchestrator] Calling hotel__book_hotel with {...}
[orchestrator] Calling email__send_email with {...}

=== Final summary from orchestrator ===
Booked flight 6E345 (IndiGo, DEL → BOM)... Booked The Orchid Hotel for 3 nights...
Confirmation email sent to you@example.com.
```

Check your inbox — you'll receive an HTML email with both confirmation
codes, dates, prices, and the total trip cost.

### Running with a custom request
You can also pass a free-form request as command-line arguments, and Claude
will figure out the right tool calls:

```bash
python orchestrator/coordinator.py "Book a flight from JFK to LAX on 2026-09-15 for Jane Smith, 2 nights at a hotel in LAX, and email the confirmation to jane@example.com"
```

---

## 7. How the "agent-to-agent" communication works

MCP itself defines the **client ↔ server** protocol (tool discovery + tool
calls over JSON-RPC, here via stdio). It does not define agent-to-agent
messaging directly — instead, the standard pattern (used here) is:

- Each specialist (flight, hotel, email) is its own **MCP server**, isolated
  and independently runnable/testable.
- A single **orchestrating client** (`coordinator.py`) connects to *all* of
  them at once, merges their tools into one list, and gives that combined
  tool list to an LLM (Claude).
- Claude reasons across turns: it calls a Flight Agent tool, reads the JSON
  result, and **decides what to pass into the Hotel Agent's tool** (e.g. the
  city and arrival date come from the flight confirmation) — this hand-off
  of state between agents, driven by the model rather than hardcoded glue
  code, is the "agent-to-agent" collaboration.
- Finally it hands the combined flight+hotel results to the Email Agent to
  deliver a single, unified confirmation.

You can extend this pattern to more agents (car rental, activities, etc.) by
writing another `FastMCP` server and adding it to the `SERVERS` dict in
`orchestrator/coordinator.py` — no changes needed to the other agents.

---

## 8. Swapping mock data for real APIs

- `servers/flight_agent.py` and `servers/hotel_agent.py` currently read from
  `mock_data/*.json`. Replace `_load_flights()` / `_load_hotels()` with real
  API calls (e.g. Amadeus, Skyscanner, Booking.com affiliate APIs) — the
  `@mcp.tool()` function signatures and return format can stay the same, so
  the orchestrator needs no changes.
- `servers/email_agent.py` uses SMTP directly; swap in SendGrid/SES/Postmark
  if you prefer a transactional email provider.

---

## 9. Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError: No module named 'mcp.server.fastmcp'` | You have a newer/incompatible `mcp` package installed. Run `pip install "mcp==1.9.4" --force-reinstall` |
| `send_email` returns `SMTP_USER / SMTP_PASSWORD not set` | Make sure `.env` exists (copied from `.env.example`) and is in the project root; the servers call `load_dotenv()` on startup |
| Gmail: `535, b'5.7.8 Username and Password not accepted'` | You're using your normal password — generate an **App Password** instead (see step 4) |
| `anthropic.AuthenticationError` | Check `ANTHROPIC_API_KEY` in `.env` is correct and has no extra spaces |
| No flights/hotels found | The mock data only covers a few fixed routes/dates/cities (`DEL→BOM` on `2026-09-10`, `JFK→LAX` on `2026-09-15`) — adjust `mock_data/*.json` or your request to match, or add more entries |

---

## 10. Project files reference

- **`servers/flight_agent.py`** — FastMCP server; `search_flights(origin, destination, date)`, `book_flight(flight_id, passenger_name)`
- **`servers/hotel_agent.py`** — FastMCP server; `search_hotels(city, checkin, checkout)`, `book_hotel(hotel_id, guest_name, checkin, checkout)`
- **`servers/email_agent.py`** — FastMCP server; `send_email(to_email, subject, body)` via SMTP
- **`orchestrator/coordinator.py`** — MCP client that spawns all three servers, merges tools, and runs the Claude tool-use loop that performs the agent-to-agent booking flow
- **`test_agents.py`** — direct MCP client test of all three agents' tools (no Claude/API key required)
- **`mock_data/flights.json`, `mock_data/hotels.json`** — sample inventory
- **`.env.example`** — template for your credentials (copy to `.env`)
- **`requirements.txt`** — pinned Python dependencies
