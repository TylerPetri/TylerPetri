# Tyler Petri

**Software Engineer | Backend & Platform Engineering | Distributed Systems**

Go · PostgreSQL · TypeScript · Docker · Linux

I design, build, and operate software across the stack, with a particular focus on backend architecture, distributed systems, and production reliability.

My work spans the entire engineering lifecycle, from system design and implementation to performance qualification, deployment, infrastructure management, and incident recovery.

## Selected Work

### [Velvet Hours Studio](https://velvethours.studio) — Multi-Tenant Commerce Platform

Founder and engineer behind an independently developed commerce platform powering custom storefronts and merchant administration.

The platform provides shared commerce infrastructure while allowing each storefront to maintain its own identity, functionality, and customer experience.

**Architecture**

- 12 Go microservices with domain-specific PostgreSQL databases.
- Redis for distributed rate limiting and cart storage.
- Redpanda for asynchronous, event-driven communication.
- Public REST APIs with OpenAPI contracts, JWT authentication, role-based authorization, and tenant isolation.
- Stripe payment processing, gift certificates, bookings, inventory management, and checkout recovery.
- SvelteKit and TypeScript storefronts and merchant administration.
- Containerized Linux infrastructure with production monitoring and recovery procedures.

**Measured Engineering Results**

| Metric | Result |
| --- | --- |
| Controlled workload | 69,514 attempted operations |
| Completed operations | 34,595 |
| Catalog throughput | 343 requests/sec at a tested operating point |
| Simulated confirmed orders reconciled | 399 |
| Production container memory footprint | Approximately 500 MiB |
| Inventory migration rehearsal | 50,000 reservations in approximately 1.2 seconds |

Performance and workload measurements are from controlled qualification environments. Resource measurements are from the running production infrastructure.

**Engineering Highlights**

- Designed atomic inventory reservation transactions with tenant-scoped operation identities, concurrency controls, and transactional outbox processing.
- Implemented idempotent payment and order recovery to handle interrupted workflows and uncertain dependency responses.
- Replaced Elasticsearch with native PostgreSQL search, reducing infrastructure complexity and resource overhead.
- Developed schema-aware deployment and recovery safeguards for coordinated microservice releases.
- Restored production container networking following infrastructure failure, eliminating competing Docker daemons and temporary connectivity workarounds.
- Manage production deployments, database migrations, security, monitoring, and operational recovery.

The core platform is private and actively serving customers. Public storefront experiences are accessible through [Velvet Hours Studio](https://velvethours.studio).

### [Peer-to-Peer Networking Engine](https://github.com/TylerPetri/p2p-networking-project) — Distributed Networking SDK

A reusable peer-to-peer networking engine developed in Go to support decentralized applications independently of centralized application infrastructure.

**Core capabilities**

- Cryptographic peer identities and authenticated communication.
- Distributed hash tables, bootstrap mechanisms, and peer discovery.
- Encrypted transport using the Noise protocol.
- Acknowledged messaging, reconnection, and stable operation identities.
- Dedicated streams for bulk data transfer.
- Resumable file transfers with integrity verification.
- Cross-platform support.

**Qualification**

- Multi-process communication and reconnection testing.
- Transfer recovery across sender and receiver process restarts.
- Exact-byte resume verification with matching SHA-256 file integrity.
- Unauthorized peer rejection.
- Go race detection and concurrency testing.

The engine is designed as an independent SDK, with application-level implementations exploring decentralized workspaces, file sharing, and live streaming.

### Agent Company — Autonomous Multi-Agent Infrastructure

An experimental orchestration platform for coordinating specialized AI agents through persistent identities, structured responsibilities, and controlled execution.

The project explores how autonomous systems can operate reliably within explicit financial, computational, and security constraints.

**Engineering focus**

- Multi-agent task delegation and hierarchical coordination.
- Persistent agent identities, instructions, and operational state.
- Provider-independent inference architecture.
- Financial admission controls and inference budget enforcement.
- Durable execution records and restart recovery.
- Independent verification and human authorization boundaries.
- Resource-bounded execution and Linux service isolation.
- Deterministic tooling alongside model-driven reasoning.

Built primarily in Go with SQLite-backed state and independently controlled execution environments.

Currently under active development.

## Additional Projects

| Project | Focus |
| --- | --- |
| [Go Microservices SDK](https://github.com/TylerPetri/1m-sdk-microservices) | Go, gRPC, PostgreSQL, authentication, generated contracts, and observability. |
| [P2P Streaming](https://github.com/TylerPetri/p2p-streaming) | Decentralized live streaming, authenticated signaling, WebRTC, and peer discovery. |
| [Moth Milk](https://github.com/TylerPetri/moth-milk) | Interactive SvelteKit storefront and fiction library combining commerce with distinctive digital experiences. |

## Technical Stack

| Area | Technologies & Practices |
| --- | --- |
| **Backend** | Go, REST, gRPC, Microservices, OpenAPI |
| **Databases** | PostgreSQL, Redis, SQLite, pgx, sqlc |
| **Distributed Systems** | Event-driven architecture, Redpanda, P2P networking, concurrency, idempotency |
| **Infrastructure** | Docker, BuildKit, Linux, systemd, Cloudflare, GitHub Actions |
| **Security** | JWT, RBAC, mTLS, tenant isolation, encrypted communication, secrets management |
| **Reliability** | Transactional outbox, fault tolerance, integration testing, load testing, race detection, disaster recovery |
| **AI Engineering** | Agent orchestration, LLM integration, OpenAI API, Codex, automated verification |
| **Frontend** | TypeScript, JavaScript, SvelteKit, React, Next.js, SCSS |
| **Additional Languages** | Python, Rust, C++ |

## Engineering Philosophy

I am particularly interested in the difference between building software that works and engineering systems that continue to work under real-world conditions.

I value clear interfaces, measurable performance, deliberate architectural trade-offs, and correctness under failure. I approach engineering with an emphasis on understanding the underlying system rather than relying solely on abstractions.

## Connect

Open to opportunities in backend engineering, platform engineering, distributed systems, and developer infrastructure.

[LinkedIn](https://www.linkedin.com/in/tylerpetri93/) · [Velvet Hours Studio](https://velvethours.studio) · [Email](mailto:tyler.petri.contact@gmail.com)
