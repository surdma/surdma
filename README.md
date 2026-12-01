## Sodiq Oladejo

Backend and AI Systems Engineer working in Python and TypeScript. I build the parts of software that still have to hold up under bad networks, strict security boundaries, and unpredictable model outputs.

### What I build

- **Real-time & geospatial backends:** PostGIS proximity matching, Redis state layers, WebSocket reconnection with message acknowledgements, and fallback push delivery so live dispatch does not drop updates.
- **Bounded AI & LLM systems:** Multi-step LangGraph, LangChain, and Vercel AI SDK agents with strict tool schemas, token/step/time budgets, human-in-the-loop approval gates, and low-evidence abstention instead of silent hallucinations.
- **Payment & ledger infrastructure:** Checkout flows, order lifecycles, refunds, payouts, and double-entry financial records across Paystack and Flutterwave, backed by PostgreSQL and automated Playwright/Pytest verification.
- **Security & encrypted data pipelines:** End-to-end encryption using AWS KMS and per-user AES-256-GCM keys, role-based access control, and strict per-user data isolation.
- **Async processing & data extraction:** High-throughput background queues with BullMQ, Celery, and RabbitMQ, plus FastAPI OCR pipelines that turn raw documents into structured, validated records.

### Selected code

- **[Utomator](https://github.com/surdma/utomator):** Local-first Fastify and Playwright workflow runner gated by human approval, paired with a Groq-backed agent proposing schema-validated edits under step caps, loop guards, and per-user AES-256-GCM key encryption.
- **[Festacol](https://github.com/surdma/festacol):** Timed school exam platform (Next.js, PostgreSQL) built for answer integrity: continuous persistence across refreshes and dropped connections, candidate access control, and grading. ([Preview](https://festacol.vercel.app/))
- **[FlutterwaveDjango](https://github.com/surdma/FlutterWaveDjango):** Open-source Django integration library for Flutterwave card charges, transaction verification, OTP/PIN validation, transfers, and payouts. ([PyPI](https://pypi.org/project/flutterwavedjango/))
- **[Path-Planning-Algorithms](https://github.com/surdma/Path-Planning-Algorithms):** From-scratch Python implementations of Dijkstra, A\*, RRT, and RRT\* with pathfinding demonstrations.

### Core stack

**Languages:** Python · TypeScript · JavaScript · SQL · Dart  
**Backend & APIs:** FastAPI · Django · NestJS · Fastify · Node.js · GraphQL · WebSockets · SSE  
**AI & LLM Systems:** LangGraph · LangChain · Vercel AI SDK · Groq · OpenAI & Google APIs · Tool Calling · Structured Outputs · OCR  
**Data & Queues:** PostgreSQL · PostGIS · Redis · MongoDB · Prisma · SQLAlchemy · BullMQ · Celery · RabbitMQ  
**Security & Infra:** AWS KMS · AES-256-GCM (E2EE) · Better Auth · Docker · Linux · AWS · Hetzner · GitHub Actions · Playwright · Pytest

### Elsewhere

[Portfolio](https://founder.relvor.org/) · [LinkedIn](https://linkedin.com/in/surdma) · [X](https://x.com/surdma) · [devsurdma@gmail.com](mailto:devsurdma@gmail.com)