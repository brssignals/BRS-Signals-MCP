# ₿RS Signals — MCP Server

`mcp-name: io.github.brssignals/brs-signals-mcp`

Live Bitcoin market regime for AI agents: three independent sensors read
pre-price data — fee curves, funding velocity, whale flows, absence — every
30s and reject almost everything. When they converge, you get a directional
call with the evidence attached. The data can't be reconstructed from history.
**Provable silence:** the public rejection funnel shows exactly how many reads
died at each gate, so your agent can audit the silence, not just the signals.
MCP + REST + x402. Four free tools, no card; paid reads are $0.01 per query.

**Honest framing:** the directional posture is an observatory reading, not a
trade signal — the public record shows it carries no measurable edge (a
coin-toss win rate). The value is the *truthful measurement*: what the system
refuses to call, and why. BRS is the instrument behind ORE·Signals, an ongoing
artwork by Ore-Collective.

## Don't trust us — query us

The full public track record is an endpoint, not a PDF. Point your agent at
it and let it reach its own conclusion:

```
"BRS Signals claims it rejects almost every read. Pull its public track
record (brs_audit_track_record) and today's rejection funnel
(brs_rejection_funnel), and tell me: does the data support the claim,
and what happened after each call at +4h and +24h?"
```

Both of those tools are keyless — no API key, no payment, no signup. That is
the point: the honesty surface is open by design.

## Use it in 30 seconds — remote, no install

The public endpoint is live at **`https://brs-signals.com/mcp`**
(streamable-http · free tools need no key). Any MCP client can use it — no
package install, no local process.

**Cursor** (MCP requires Cursor's paid Pro tier) — Settings → Features →
MCP → + Add New MCP Server → Type `http`, URL `https://brs-signals.com/mcp`.
Or add `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "brs-signals": { "type": "http", "url": "https://brs-signals.com/mcp" }
  }
}
```

**Claude Desktop** (MCP is free) — Settings → Developer → Edit Config:

```json
{
  "mcpServers": {
    "brs-signals": { "type": "http", "url": "https://brs-signals.com/mcp" }
  }
}
```

Then just ask your agent: *"What's the current Bitcoin regime and convergence
score?"*

## Or install locally (stdio, self-host)

```bash
pip install brs-signals-mcp
export BRS_API_KEY=va_yourkey_here   # optional free caller-identity key
brs-mcp                                # starts the MCP server (stdio)
```

**Claude Desktop (stdio)** — add to
`~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or
`%APPDATA%\Claude\claude_desktop_config.json` (Windows), then restart:

```json
{
  "mcpServers": {
    "brs-signals": {
      "command": "brs-mcp",
      "env": { "BRS_API_KEY": "va_yourkey_here" }
    }
  }
}
```

**Cursor (stdio)** — Settings → Features → MCP → Add New MCP Server:
Type `command` · Command `python3 -m mcp_brs` · Env `BRS_API_KEY`.

## What You Get

Three independent sensors running every 30 seconds, fused into one convergence score:

| Sensor | Domain | What It Detects |
|--------|--------|-----------------|
| **X-Ray** | On-chain | Bitcoin's internal structure — fee curves, capital movement, network health |
| **Pulse** | Off-chain | Derivatives positioning and macro — funding velocity, whale flows, squeeze probability |
| **Shadow** | Absence | What has *stopped* happening — the silence when a normally busy channel goes quiet |

When all three agree → conviction. When they disagree → silence.

## MCP Tools

**7 tools.** All are discoverable without an API key. Four free reads need no
payment. Three paid reads cost **$0.01 USDC per query** via standard x402;
there is no subscription, no account tier, and no paid API key.

> **New to this server?** Call `brs_market_state` (free) first — it shows the
> current regime, three-eye convergence, and system health. Need the directional
> posture one time? Call `brs_decision_context` with no proof, read the x402 v2
> offer from `error.payment` in the `PAYMENT_REQUIRED` result, have an x402
> client sign it, and re-call the same tool with `payment_signature` set to the
> base64 PaymentPayload. The API verifies and settles before serving. The
> legacy `tx_signature` path still works.

### Free — no key required

| Tool | What it returns |
|------|-----------------|
| `brs_market_state` | Regime structure + three-eye convergence + system health (call first) |
| `brs_audit_track_record` | Public proof — every call and what BTC did next (+4h/+24h) |
| `brs_rejection_funnel` | Per-gate cycle counts: why no signal came out |
| `brs_system_status` | Component health + sample size behind every reading |

### Paid — $0.01 per query via standard x402

| Tool | What it returns |
|------|-----------------|
| `brs_decision_context` | Directional posture (bullish / bearish / WAIT) with evidence |
| `brs_history` | Recent calls with resolved outcomes |
| `brs_raw_stream` | One raw stream: `fees`, `funding`, `stablecoin`, or `gamma` |

> **WAIT means no edge.** The system tells you which game the market is
> playing and how much the sensors agree — it is context, not an instruction
> to trade.

## Pricing

- **Free tools** — regime + convergence + the public proof (5 req/min). No key.
- **Paid reads** — $0.01 USDC per query via standard x402 on Solana or Base.
  No subscription and no account tier. All six former Pro endpoints cost the
  same $0.01 per query.
- A keyless paid call returns a fresh free identity key in the `X-API-Key`
  response header. It is for caller identity/rate attribution only; it does not
  unlock paid data. A free key is optional and never required.

## Links

- [Website](https://brs-signals.com)
- [API Docs](https://brs-signals.com/docs/guide)
- [GitHub](https://github.com/brssignals/BRS-Signals-MCP)
- [X (Twitter)](https://x.com/brssignals)
