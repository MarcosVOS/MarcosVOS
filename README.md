<h1 align="center">Marcos Silva</h1>
<h3 align="center">Senior Software Engineer | Backend & Cloud | Go (Golang) · TypeScript · Node.js | AI/RAG · MCP · Agents | AWS · Kubernetes · Terraform · CI/CD</h3>  
<p align="center">
  <a href="https://marckdev.com">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/marcosoliveiradeveloper/">LinkedIn</a> ·
  <a href="mailto:Marcos.OliveiraDEV@gmail.com">Email</a>
</p>

---

## About

- 🧩 **Sole owner of the Go core backend** at AskLisa — a B2B SaaS that resolves corporate support tickets with AI, in production for **13 enterprise customers**. I run every production deploy and review all code merged by a team of 3 engineers.
- 🤖 Building that platform's AI support **since 2022** — the Microsoft Teams and Slack bots first, then the service layer over the **Go RAG engine** (OpenAI, Gemini) with session management and streamed responses, and now its transformation into an **MCP server** that exposes the platform's capabilities as standardized tools for LLMs and agents.
- 🔐 Integrated each enterprise customer with **its own identity provider** (PingFederate, Entra ID via MSAL) — multi-tenant credential isolation and RBAC encrypted in Redis, across food, petrochemical and healthcare customers.
- 📨 Designed the email-to-ticket pipeline: SES writes the message to S3, which publishes to an SQS queue consumed by a Go worker, with multi-tenant isolation. Rejected SNS over its message size limit; the SES message ID is the idempotency key.
- ⚡ Cut the platform's most-requested endpoint by **85%** in response time (2s → 300ms) and **99.5%** in payload (~2.6MB → ~10KB) — Base64 attachments moved to S3 URLs, cursor pagination, `omitempty` JSON in Go.


## 🛠️ Tech Stack

**Core — daily drivers**
<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=go,typescript,nodejs,react,nextjs,postgres,mongodb,redis,docker,githubactions,aws" />
  </a>
</p>

**Also working with**
<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=java,spring,python,fastapi,rust,azure,gcp,kubernetes,terraform,kafka,rabbitmq,prometheus,grafana" />
  </a>
</p>

<h3 align="center"><sub><b>AI systems:</b> RAG pipeline in production (OpenAI, Gemini) · MCP server · AI agents · spec-driven development</sub></h3>

<h3 align="center"><sub><b>Security & identity:</b> Enterprise SSO (PingFederate, Entra ID) · OIDC · OAuth2 · JWT · RBAC · OWASP secure coding</sub></h3>

<h3 align="center"><sub><b>Architecture & APIs:</b> Microservices · Clean Architecture · SOLID · GraphQL · gRPC · NestJS</sub></h3>

<h3 align="center"><sub><b>Observability & testing:</b> OpenTelemetry · Jaeger · New Relic · Prometheus · Grafana · Go integration tests · Cypress (E2E) · Vitest · TDD</sub></h3>

## 🚀 Featured Projects

- 📚 **[ia-study](https://github.com/MarcosVOS/ia-study)** – Study-question platform generated from course PDFs, in **Go**.
  → API + workers on a Postgres-backed queue, contract-first OpenAPI, versioned migrations, OTLP traces. [24 ADRs](https://github.com/MarcosVOS/ia-study/tree/main/docs/adr) and a hexagonal layout.

- 🔑 **[jaws](https://github.com/MarcosVOS/jaws)** – Offline JWT inspection CLI in **Go** · 🚧 active development
  → Decode & inspect tokens locally, without pasting them into a website — built for SSO work. Zero third-party dependencies; gofmt, vet, race tests and golangci-lint in CI; ADRs.

- 🎨 **[img2audio API](https://github.com/MarcosVOS/img2audioAPI)** – Accessibility API in **Python / FastAPI** · proof of concept
  → Turns images into spoken audio — OpenAI Vision for text extraction, TTS for narration.


- 🥗 **[Daily Diet API](https://github.com/MarcosVOS/daily-diet-api)** – Meal-tracking API in **Node.js / Fastify / Knex / TypeScript**.
  → Three CI gates before a merge: 50 end-to-end tests against a real PostgreSQL, formatting, and Conventional Commits. Dockerized Postgres; Postman collection.


## 🎤 Talks & Learning

- **Golang Day · Golang SP** (Aug 2023) — *"Golang e a migração de uma API Node.js"*: the incremental, feature-by-feature rewrite and the latency gains measured endpoint by endpoint.

## Training
- **Ardan Labs** — Ultimate AI and Ultimate Software Design, in person with Bill Kennedy (São Paulo, 2026); Ultimate Go Bundle and Practical Go Development with AI Agents (2026).


