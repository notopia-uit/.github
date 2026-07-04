<div align="center">

# Notopia

**A note-taking app with markdown editing and graph view — built as a playground for learning and experimenting with new technologies.**

[![Docs](https://img.shields.io/badge/docs-notopia.localhost-blue?style=flat-square&logo=gitbook)](https://notopia-uit.github.io/notopia/)
[![API Reference](https://img.shields.io/badge/api-reference-009688?style=flat-square&logo=openapiinitiative)](https://notopia-uit.github.io/notopia/api/index.html)

<br/>

</div>

## What is Notopia?

- A markdown note-taking app powered by [BlockNote](https://www.blocknotejs.org/)
- Graph-based navigation similar to Obsidian
- Real-time collaborative editing via CRDT ([Yjs](https://yjs.dev/) + [Hocuspocus](https://www.hocuspocus.dev/))
- Multi-workspace support with role-based access control
- Event-driven architecture with [Redpanda](https://www.redpanda.com/) (Kafka-compatible)
- **Not** intended to replace existing solutions — a learning sandbox and university project

## Repositories

| Repo | Description |
| --- | --- |
| [`notopia`](https://github.com/notopia-uit/notopia) | Main monorepo — apps, services, infrastructure |
| [`report`](https://github.com/notopia-uit/report) | Project report (Typst) |
| [`notopia-uit.github.io`](https://github.com/notopia-uit/notopia-uit.github.io) | Organization website (GitHub Pages) |
| [`renovate-config`](https://github.com/notopia-uit/renovate-config) | Shared Renovate configuration |
| [`se121-slide`](https://github.com/notopia-uit/se121-slide) | Presentation slides |

## Services

| Service | Stack | Description |
| --- | --- | --- |
| **Web** | Next.js 16, React 19, Tailwind CSS, shadcn/ui | Frontend application |
| **Document** | NestJS, BlockNote, Hocuspocus, TypeORM | Document editing, real-time collaboration, revision history |
| **Note** | Go, Clean Architecture, DDD, CQRS | Core business logic and note management |
| **Authorization** | Go, Casbin | Role-based access control, multi-workspace |
| **Search Worker** | NestJS, Meilisearch | Full-text search indexing and sync |
| **API Web** | Scalar | Interactive API documentation (OpenAPI spec) |

## Tech Stack

- **Frontend**: [Next.js](https://nextjs.org/) 16 · [React](https://react.dev/) 19 · [Tailwind CSS](https://tailwindcss.com/) 4 · [shadcn/ui](https://ui.shadcn.com/)
- **Backend (JS/TS)**: [NestJS](https://nestjs.com/) · [BlockNote](https://www.blocknotejs.org/) · [Hocuspocus](https://www.hocuspocus.dev/) · [TypeORM](https://typeorm.io/)
- **Backend (Go)**: [Gin](https://github.com/gin-gonic/gin) · [Casbin](https://casbin.org/) · [Watermill](https://watermill.io/)
- **Communication**: [gRPC](https://grpc.io/) (Protobuf) · [Kafka/Redpanda](https://www.redpanda.com/) (events)
- **Search**: [Meilisearch](https://www.meilisearch.com/)
- **Auth**: [Authentik](https://goauthentik.io/) (OIDC) · JWT / JWKS
- **API**: OpenAPI 3 · [Scalar](https://scalar.com/) · [Redocly](https://redocly.com/)
- **Infra**: [Traefik](https://traefik.io/) · [RustFS](https://github.com/rustfs/rustfs) (S3-compatible) · Docker Compose
- **Observability**: [OpenTelemetry](https://opentelemetry.io/) · [SonarCloud](https://sonarcloud.io/) · [Codecov](https://codecov.io/)
- **Monorepo**: [Nx](https://nx.dev/) · [pnpm](https://pnpm.io/) · [mise](https://mise.jdx.dev/) · [Buf](https://buf.build/)
- **Quality**: [oxlint](https://oxc.rs/) · [oxfmt](https://oxc.rs/) · [golangci-lint](https://golangci-lint.run/) · [Vitest](https://vitest.dev/)

## Documentation

- [**Docs**](https://notopia-uit.github.io/notopia/) — Architecture diagrams, class/sequence diagrams, database docs
- [**API Reference**](https://notopia-uit.github.io/notopia/api/index.html) — Interactive OpenAPI spec (Scalar)
