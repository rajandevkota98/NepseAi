# Arthashastra

**An agentic research and decision-support workstation for NEPSE professionals.**

Arthashastra turns NEPSE's structural data problem — a few hundred Devanagari
annual reports, SEBON circulars, Nepali-language news, and circuit-prone
illiquid stocks — into a structured, queryable knowledge graph that a serious
trader can reason over in natural language and act on within a governed,
auditable workflow.

> Status: pre-alpha. Architecture specified, implementation starting from the
> Marker + Mistral OCR pipeline over the 272-company × 10-year annual-report
> corpus.

---

## The bet

Every other NEPSE tool is a dashboard over the same public surface. This one
owns the extraction, enrichment, and decision-support stack.

1. The long tail of Devanagari PDFs and Nepali news becomes first-class
   queryable data.
2. A team of specialist agents turns a week of research into an hour of
   conversation, while preserving the audit trail that makes the conclusion
   defensible.
3. Circuits, thin liquidity, and no automated execution are treated as design
   constraints, not bugs.

**The frontier LLM is not the moat.** The moat is the Nepali financial
knowledge graph, the circuit/liquidity-aware simulation fabric, the
atomic-claim-indexed RAG with verified numeric grounding, and the governance
ledger that makes an LLM's output trustworthy enough for a PM to stake real
capital on.

## Who this is for

The **aspiring portfolio manager** — a licensed merchant-banker PMS analyst,
an NRN running their own capital, or a discretionary trader managing
NPR 50L–50Cr who needs institutional-grade workflow without an
institutional-grade team.

Not for: retail beginners (overkill), licensed institutional quants (they
have teams), or anyone looking for an automated "buy this stock" button
(Arthashastra will never press it).

## Architecture

Three concentric rings:

- **Inner ring — Supervisor.** A single Sonnet-class LLM acting as fund
  manager, orchestrated with LangGraph, checkpointed to Postgres at every
  super-step.
- **Middle ring — Specialist agents.** Fundamentals, Technicals,
  News/Sentiment, Risk, Compliance, Execution Planner. Each is a LangGraph
  subgraph with its own toolbelt, prompt, and eval harness.
- **Outer ring — MCP server fleet.** The only way any agent touches data, the
  portfolio, or execution.

### MCP server fleet

| Server | Scope | Purpose |
|---|---|---|
| `nepse-market-mcp` | read-only | OHLCV, floorsheet, order-book, circuits, screening |
| `nepse-filings-mcp` | read-only, quarantined | Annual reports, SEBON circulars, atomic-claim index |
| `nepse-news-mcp` | read-only, quarantined | ShareSansar, Merolagani, FB/Telegram, YouTube captions; returns structured summaries only |
| `nepse-portfolio-mcp` | read-write, user-scoped | Holdings, cash, manual trade blotter, what-if |
| `nepse-risk-mcp` | read-only compute | VaR/CVaR, bespoke 8-factor Nepali model, stress scenarios |
| `nepse-execution-mcp` | planning only | Circuit-aware multi-day execution plans for manual TMS entry |
| `nepse-compliance-mcp` | read-only | Insider flags, SEBON directives, PMS requirements, audit |

**Quarantine matters.** The news and filings surfaces can be attacked via
prompt injection in scraped content. Agents with access to those surfaces
are denied access to the portfolio and execution MCPs. The same server
design works unchanged in Claude Desktop, Claude Code, Cursor, and the
custom web client.

### Agent layer

Thin supervisor, specialist workers. Bull/Bear debate is reserved for
deep reviews or positions >2% portfolio weight — wasteful of tokens
otherwise. Sub-agents run on Haiku-class models; supervisor on Sonnet;
debate mode escalates to Opus/GPT-5.

### Memory

- **Short-term:** LangGraph state, summarized at super-step boundaries.
- **Semantic:** pgvector over thesis notes and PM annotations.
- **Episodic:** append-only trade memory linking every executed trade to
  the thesis ID, model version, and full LangGraph checkpoint that
  generated it. A year later, "what did I believe the last three times I
  bought NIC Asia" returns a grounded answer.

## Data layer

- **Bar data:** ArcticDB on S3, corporate-action-adjusted, bitemporal.
- **Research lake:** DuckDB + Parquet on S3.
- **OLTP + audit:** TimescaleDB (single Postgres) for blotter, portfolio
  history, append-only audit ledger.
- **Vector store:** pgvector + pgvectorscale; migrates to Qdrant past ~10M
  chunks.
- **Ingestion:** Marker (self-hosted Surya OCR for Devanagari) primary,
  Mistral OCR for burst, LlamaParse Premium for NFRS statements.
- **Embeddings:** BGE-M3 (dense + sparse + ColBERT from one pass).
- **Classification:** MuRIL-large fine-tuned on ~5k hand-labeled
  Nepali-financial-sentiment examples.
- **Reranker:** bge-reranker-v2-m3 self-hosted on a single L4.
- **Translation:** NLLB-200-3.3B for bulk Nepali↔English during ingestion.
- **Orchestration:** Dagster as a typed asset graph with freshness SLAs.

### The atomic-claim index

Every financial statement chunk is paired with an LLM-extracted atomic-
claim index — one statement per row, e.g. *"Revenue Q3 FY2082/83 was
NPR 4,231M, +12% YoY"* — each indexed separately with cell-level
provenance. This is what makes retrieval-grounded hallucination checks
tractable: any numeric claim the agent emits must appear verbatim (within
1% tolerance after unit normalization) in the cited chunk, or it is
stripped before reaching the user.

## Backtesting and signals

- **Validation:** Combinatorial Purged CV (López de Prado), Deflated Sharpe
  Ratio, Probability of Backtest Overfitting via CSCV. All three surface
  on every backtest display.
- **Survivorship:** delisted-tick universe maintained as an ingestion
  invariant. The NRB consolidation from 148 → 129 financial institutions
  cannot be glossed over.
- **Engine:** NautilusTrader with a custom NEPSE matching model — ±10%/±15%
  daily circuit bands, circuit-lock probability from historical
  frequency, T+2 settlement capital drag, ADV participation caps.
- **Signals:** LightGBM on cross-sectional features (momentum, size,
  value-via-PB, quality-via-ROE, low-vol, liquidity) + HMM regime
  conditioning, stacked with LLM-derived sentiment/event features in a
  ridge meta-learner. **LLMs never output trades directly.**

## Governance

- **Tracing:** OpenTelemetry / OpenInference semantic conventions into
  self-hosted Arize Phoenix.
- **Audit ledger:** `{model_version_pin, prompt_template_hash, tool_calls,
  retrieved_chunk_ids, output, user_approval_ts, trade_id}` — append-only
  Postgres with logical replication to S3 Object Lock (WORM).
- **Replay:** LangGraph checkpoints enable decision-level time travel under
  the then-current model and prompt.
- **Guardrails:** regex (Tier 1) → Llama Guard 4 (Tier 2) → LLM-as-judge
  (Tier 3) → domain rule engine that parses every supervisor output for
  order-like intent and forces it through the approval path.
- **Model governance:** pinned snapshots (never `latest`), versioned prompt
  templates, FinBen-derived NEPSE eval gate (~500 Nepali sentiment
  examples, ~300 statement-extraction pairs, ~200 thesis-coherence
  rubrics), 4–8 weeks shadow mode, then 8 weeks paper trading before any
  live suggestion to PM.

## Non-goals

- **Automated order execution.** SEBON has issued no algorithmic-trading
  framework as of April 2026. Arthashastra produces execution *plans* the
  PM enters manually into TMS.
- **End-to-end RL trading agents** on NEPSE. Data too thin, regimes too
  politically-driven.
- **Finance-specific foundation model.** BloombergGPT under-performed
  GPT-4 on release. Use frontier LLM + domain RAG; LoRA only where
  targeted.
- **Private-group rumor infiltration.** The product reasons over public
  Nepali news, public FB/Telegram groups, and public YouTube. It does
  not attempt to join invite-only Viber groups.

## Repo layout (planned)

```
arthashastra/
├── docs/                    # architecture notes, ADRs, vision
├── infra/                   # terraform, docker-compose, k8s manifests
├── pipelines/               # Dagster assets: ingestion, OCR, embedding, features
│   ├── ocr/                 # Marker + Mistral + LlamaParse wrappers
│   ├── atomic_claims/       # LLM extraction into claim index
│   ├── embeddings/          # BGE-M3, MuRIL classification
│   └── features/            # factor model, regime HMM, cross-sectional
├── mcp_servers/
│   ├── market/              # nepse-market-mcp
│   ├── filings/             # nepse-filings-mcp (quarantined)
│   ├── news/                # nepse-news-mcp (quarantined)
│   ├── portfolio/           # nepse-portfolio-mcp
│   ├── risk/                # nepse-risk-mcp
│   ├── execution/           # nepse-execution-mcp (planner only)
│   └── compliance/          # nepse-compliance-mcp
├── agents/
│   ├── supervisor/          # LangGraph fund-manager graph
│   ├── fundamentals/
│   ├── technicals/
│   ├── news_sentiment/
│   ├── risk/
│   ├── compliance/
│   ├── execution_planner/
│   └── debate/              # Bull/Bear/Critic for deep reviews
├── backtest/                # NautilusTrader + NEPSE matching model
├── evals/                   # FinBen-derived NEPSE eval harness
├── governance/              # audit ledger, guardrails, replay
└── web/                     # chat + canvas + portfolio dashboard
```

## Roadmap

- **M0 (weeks 0–4):** Marker + Mistral OCR pipeline; atomic-claim index
  for the top 50 names × 5 years; pgvector + BGE-M3 online;
  `nepse-filings-mcp` read-only behind Claude Desktop.
- **M1 (weeks 4–10):** `nepse-market-mcp` over NEPSE data API with
  corporate-action adjustment; `nepse-portfolio-mcp` with BS-calendar lot
  tracking; Fundamentals + Technicals agents; audit ledger.
- **M2 (weeks 10–18):** `nepse-news-mcp` with MuRIL classifier;
  quarantine enforcement; News/Sentiment agent; NautilusTrader backtest
  engine with NEPSE matching; Deflated Sharpe + PBO surfacing.
- **M3 (weeks 18–28):** `nepse-risk-mcp` with 8-factor Nepali model;
  `nepse-execution-mcp` planner; `nepse-compliance-mcp`; supervisor +
  debate; web app.
- **M4 (weeks 28–40):** Governance-grade v1. FinBen-derived eval gate in
  CI, shadow mode on M1 signals, paper-trading on M2 signals, first
  live-advisory alpha with three PMs.

## Cost envelope

Target < USD 2,000/month infrastructure for MVP:

- Self-hosted embeddings + reranker on a single L4 GPU.
- Postgres + ArcticDB on a mid-tier cloud VM.
- Claude / GPT API calls dominate marginal cost: ~USD 100–500/month per
  active PM, kept in range by using Haiku-class for sub-agents, Sonnet
  for supervisor, and Opus only for debate mode on positions >2%
  portfolio weight.

## License

TBD — pre-alpha. All rights reserved pending first external contributor.

## References

- Xiao et al., *TradingAgents*, arXiv 2412.20138.
- Xiao et al., *Trading-R1*, arXiv 2509.11420.
- FinBen (NeurIPS 2024), FinGPT (AI4Finance), FinRobot, FinAgent.
- MCP specification, 2025-11-25 revision.
- López de Prado, *Advances in Financial Machine Learning* (CPCV, DSR,
  PBO).
- NEPSE and SEBON public disclosures; NRB monetary-policy circulars.
