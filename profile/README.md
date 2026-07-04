<div align="center">

# Notopia

**Markdown notes with real-time collaboration and graph view.**

[![Docs](https://img.shields.io/badge/docs-blue?style=for-the-badge&logo=gitbook)](https://notopia-uit.github.io/notopia/)
[![API Reference](https://img.shields.io/badge/api-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white)](https://notopia-uit.github.io/notopia/api/index.html)

</div>

## What is Notopia?

- A markdown note-taking app powered by [BlockNote](https://www.blocknotejs.org/)
- Graph-based navigation similar to Obsidian
- Real-time collaborative editing via CRDT ([Yjs](https://yjs.dev/) + [Hocuspocus](https://www.hocuspocus.dev/))
- Multi-workspace support with role-based access control
- Event-driven architecture with [Redpanda](https://www.redpanda.com/)
- **Not** intended to replace existing solutions — a learning sandbox and university project

## Tech Stack

### Frontend

![Next.js](https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn/ui-000?style=for-the-badge&logo=shadcnui&logoColor=white)
![BlockNote](https://img.shields.io/badge/BlockNote-2b3d69?style=for-the-badge)

### Backend

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-008ECF?style=for-the-badge&logo=gin&logoColor=white)
![Casbin](https://img.shields.io/badge/Casbin-3F8E00?style=for-the-badge&logo=casbin&logoColor=white)
![sqlc](https://img.shields.io/badge/sqlc-17dae0?style=for-the-badge)
![Watermill](https://img.shields.io/badge/Watermill-95d8ff?style=for-the-badge)
![gRPC](https://img.shields.io/badge/gRPC-000000?style=for-the-badge&logo=grpc&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white)

### Data & Storage

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Meilisearch](https://img.shields.io/badge/Meilisearch-EA76CB?style=for-the-badge&logo=meilisearch&logoColor=white)

### Infrastructure

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=white)
![Authentik](https://img.shields.io/badge/Authentik-FE640B?style=for-the-badge&logo=authentik&logoColor=white)
![RustFS](https://img.shields.io/badge/RustFS-000?style=for-the-badge&logo=rustfs&logoColor=white)
![Redpanda](https://img.shields.io/badge/Redpanda-B91C1C?style=for-the-badge&logo=redpanda&logoColor=white)

### Observability

![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000?style=for-the-badge&logo=opentelemetry&logoColor=white)

### Management

![Nx](https://img.shields.io/badge/Nx-143055?style=for-the-badge&logo=nx&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white)
![mise](https://img.shields.io/badge/mise-c75b7a?style=for-the-badge)
![Buf](https://img.shields.io/badge/Buf-0e5df5?style=for-the-badge&logo=buf&logoColor=white)

### Quality

![oxlint](https://img.shields.io/badge/oxlint-E63946?style=for-the-badge&logo=oxc&logoColor=white)
![golangci-lint](https://img.shields.io/badge/golangci--lint-00A7E6?style=for-the-badge&logo=go&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![SonarCloud](https://img.shields.io/badge/SonarCloud-F48024?style=for-the-badge&logo=sonarcloud&logoColor=white)
![Codecov](https://img.shields.io/badge/Codecov-F01F7A?style=for-the-badge&logo=codecov&logoColor=white)

## Services

| Service           | Stack                                         | Description                                                 |
| ----------------- | --------------------------------------------- | ----------------------------------------------------------- |
| **Web**           | Next.js 16, React 19, Tailwind CSS, shadcn/ui | Frontend application                                        |
| **Document**      | NestJS, BlockNote, Hocuspocus, TypeORM        | Document editing, real-time collaboration, revision history |
| **Note**          | Go, Clean Architecture, DDD, CQRS             | Core business logic and note management                     |
| **Authorization** | Go, Casbin                                    | Role-based access control, multi-workspace                  |
| **Search Worker** | NestJS, Meilisearch                           | Full-text search indexing and sync                          |
| **API Web**       | Scalar                                        | Interactive API documentation (OpenAPI spec)                |

## Repositories

| Repo                                                                            | Description                                    |
| ------------------------------------------------------------------------------- | ---------------------------------------------- |
| [`notopia`](https://github.com/notopia-uit/notopia)                             | Main monorepo — apps, services, infrastructure |
| [`report`](https://github.com/notopia-uit/report)                               | Project report (Typst)                         |
| [`notopia-uit.github.io`](https://github.com/notopia-uit/notopia-uit.github.io) | Organization website (GitHub Pages)            |
| [`renovate-config`](https://github.com/notopia-uit/renovate-config)             | Shared Renovate configuration                  |
| [`se121-slide`](https://github.com/notopia-uit/se121-slide)                     | Presentation slides                            |
