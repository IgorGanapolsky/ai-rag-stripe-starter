# ai-rag-stripe-starter

> Production-ready scaffolding for Agentic RAG + Stripe Connect SaaS apps, built by [Igor Ganapolsky](https://thumbgate.ai/about). Stripe Connect marketplace, Stripe Billing usage metering, LanceDB / pgvector / FAISS retrieval, Claude API + OpenAI API hybrid, LangGraph + LangChain orchestration, FastAPI + Next.js, Patchright browser automation, ThumbGate pre-action governance.

## Why this exists

Most AI/RAG starters skip the **money plumbing** — escrow, Stripe Connect marketplace splits, usage-based metering, webhook idempotency, refund flows. Most Stripe starters skip the **AI plumbing** — RAG, eval harnesses, agent governance, cost instrumentation. This repo is the union: a working scaffold where the agent loop, the retrieval layer, and the payment plumbing all coexist with tests and observability.

## Stack

- **Backend**: FastAPI + SQLAlchemy + Alembic + Redis (Celery queue)
- **AI**: Anthropic Claude (Opus 4.7 + Haiku 4.5), OpenAI GPT-5.4, LangGraph (deterministic agent graphs), LangChain (RAG), ThumbGate (agent governance)
- **RAG**: LanceDB (vectors), pgvector (Postgres-native), FAISS (in-memory baseline). Hybrid retrieval (BM25 + dense + reranker).
- **Payments**: Stripe Connect (marketplace), Stripe Billing (usage-based metering), webhook idempotency middleware, dispute + refund handlers.
- **Frontend**: Next.js 15 (App Router), TailwindCSS, shadcn/ui, Stripe Checkout + Embedded Components.
- **Browser automation**: Patchright (Chromium-patched-pre-launch for CF Turnstile bypass), Claude Computer Use rescue layer.
- **Observability**: OpenTelemetry, Plausible analytics, structured logs to BigQuery / DuckDB.
- **DX**: pre-commit hooks (ruff, mypy, prettier), pytest + Playwright e2e, GitHub Actions CI.

## Quickstart

```bash
git clone https://github.com/IgorGanapolsky/ai-rag-stripe-starter
cd ai-rag-stripe-starter
cp .env.example .env.local
# fill in: ANTHROPIC_API_KEY, OPENAI_API_KEY, STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET
make dev   # boots FastAPI + Next.js + Stripe webhook listener + Celery worker + Postgres + Redis
```

## Project layout

```
.
├── apps/
│   ├── api/                 # FastAPI — auth, RAG, Stripe webhooks
│   ├── web/                 # Next.js — checkout, dashboard, embedded components
│   └── worker/              # Celery — async ingest, embedding, eval runs
├── packages/
│   ├── rag/                 # Retrieval primitives (lancedb, pgvector, FAISS)
│   ├── agents/              # LangGraph state machines + ThumbGate gates
│   ├── stripe/              # Connect, Billing, webhook idempotency
│   └── eval/                # LLM eval harness (deepeval + custom rubrics)
├── infra/
│   ├── docker-compose.yml
│   ├── alembic/
│   └── terraform/           # Railway + Supabase (or AWS) deploys
└── tests/
    ├── unit/
    ├── integration/         # real Stripe stripe-mock, real Postgres
    └── e2e/                 # Patchright + Claude Computer Use rescue
```

## Patterns you actually need

### Stripe Connect marketplace with platform fee + escrow

```python
# packages/stripe/connect.py
intent = stripe.PaymentIntent.create(
    amount=2000_00,                                # $2,000 (cents)
    currency="usd",
    application_fee_amount=200_00,                 # platform takes 10%
    transfer_data={"destination": vendor_acct_id}, # rest goes to vendor on capture
    capture_method="manual",                       # escrow until milestone approval
    metadata={"milestone_id": str(m.id), "agent_run_id": run_id},
    idempotency_key=f"intent:{m.id}:{run_id}",
)
```

### Stripe Billing usage-based metering for LLM cost passthrough

```python
# packages/stripe/billing.py
stripe.billing.MeterEvent.create(
    event_name="llm_tokens_input",
    payload={"value": str(input_tokens), "stripe_customer_id": cust_id},
    timestamp=int(time.time()),
    identifier=f"req:{request_id}",  # idempotency
)
```

### Agentic RAG with eval-driven retriever swapping

```python
# packages/rag/router.py
class HybridRetriever:
    """BM25 + dense + LLM reranker. Routes by query complexity (eval-driven)."""
    def retrieve(self, query: str, k: int = 8) -> list[Chunk]:
        if self.classifier.is_factual(query):
            return self.bm25.search(query, k)
        candidates = self.dense.search(query, k * 3)
        return self.reranker.top_k(query, candidates, k)
```

### ThumbGate pre-action gate before money/destructive actions

```python
# packages/agents/gates.py
@thumbgate.pre_action(
    rule="stripe-charge-requires-milestone-funded",
    block_on=["unfunded_milestone", "duplicate_idempotency_key"],
)
def charge_milestone(milestone_id: str):
    ...
```

## Production checklist

- [ ] Stripe webhook idempotency middleware (replay-safe)
- [ ] Connect: KYC + payout schedule + tax forms (1099-K / 1099-NEC)
- [ ] Billing: usage-meter idempotency keys + reconciliation cron
- [ ] RAG: eval harness with ≥ 50 golden queries, regression-blocked CI
- [ ] Agents: ThumbGate gates on every money / destructive / customer-facing action
- [ ] Observability: Plausible + OTEL + structured logs to a warehouse
- [ ] Recovery: webhook DLQ + replay tool, idempotency keys everywhere

## Background

Built by [Igor Ganapolsky](https://thumbgate.ai/about) — Senior AI & Mobile Engineer, Coral Springs FL. Available for high-leverage Stripe Connect, Agentic RAG, and React Native contract engagements. See [thumbgate.ai/about](https://thumbgate.ai/about) for hire info.

## Related

- [ThumbGate](https://thumbgate.ai/) — agent-governance / pre-action defense layer this starter integrates
- [Anthropic Claude API](https://docs.anthropic.com/)
- [Stripe Connect docs](https://docs.stripe.com/connect)
- [LangGraph docs](https://langchain-ai.github.io/langgraph/)
- [Patchright (anti-detect Playwright)](https://patchright.dev/)

## License

MIT. Use this however you want. Stars appreciated, attribution required for derived works.
