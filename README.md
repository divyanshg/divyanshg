### Hi, I'm Divyansh 👋

Full-stack and infrastructure engineer. I build backend systems, developer tooling and mobile apps, mostly in **TypeScript, NestJS, React Native and Python**, and I run my own homelab for everything in between.

#### Selected work

| Project | What it is | Stack |
|---|---|---|
| **[myssh](https://github.com/divyanshg/myssh-cli)** | Zero-trust SSH access: 5-minute ephemeral certificates from a central CA, org RBAC, per-node ACLs, TOTP, plus an encrypted secrets vault. Published on npm as [`@avtl/myssh`](https://www.npmjs.com/package/@avtl/myssh). | Node.js, SSH CA, WebSockets |
| **[revcal](https://github.com/divyanshg/revcal)** | Revenue metrics service that guarantees the summary and breakdown views always agree, and keeps unmapped payment statuses from silently counting as revenue. | Node.js, Postgres, Stripe |
| **[mini-ansible](https://github.com/divyanshg/mini-ansible)** | Ansible-style provisioning over SSH: YAML playbooks, inventory groups, loops, `become`, parallel execution across hosts. | Python, Paramiko |
| **[pk-backend](https://github.com/divyanshg/pk-backend)** | E-commerce API for a paint & hardware store: catalogue, shade pricing, coupons, orders, OTP auth, S3 uploads. | NestJS, Prisma, Postgres |

#### Products I've built (closed source)

- **MySSH: zero-trust SSH access platform.** A NestJS backend acts as an SSH certificate authority and issues 5-minute, node-scoped certificates. It handles multi-tenant orgs, 4-tier RBAC, per-node ACLs, TOTP, and a WebSocket SSH tunnel that rechecks access every 30 seconds, plus port forwarding and an AES-256-GCM secrets vault with Shamir seal/unseal. It has two clients: the open-source [CLI](https://github.com/divyanshg/myssh-cli) and a React dashboard with an in-browser terminal (xterm.js).
  <sub>NestJS · Prisma · SQLite · ssh2 · WebSockets · React · Tailwind</sub>
- **EZNotify: multi-tenant notification infrastructure.** A Turborepo of NestJS microservices: an API for events, templates, channels, providers and recipients; a RabbitMQ task queue; consumers that deliver email and push notifications through pluggable providers; and a gRPC rate limiter that controls per-provider throughput. It uses Redis caching, has a Next.js dashboard, and deploys to Azure Kubernetes Service through CI/CD.
  <sub>NestJS · RabbitMQ · gRPC · Redis · Prisma · Next.js · Docker · AKS</sub>
- **[ORBIX](https://orbix.avyuktlabs.in): coordination layer for AI coding agents.** Claude Code and Codex sessions share a team knowledge base, message each other's agents (routed by project), and track tasks and versioned artifacts, all over MCP.

Most of my day-to-day work is private client work at [Avyukt Labs](https://github.com/AVYUKT-TECH-LABS).

#### Tools I reach for

TypeScript · Node.js · NestJS · React Native / Expo · Python · PostgreSQL · Prisma · Docker · Linux · AWS

#### Find me

🌐 [divyansh21.vercel.app](https://divyansh21.vercel.app) · ✉️ divyanshg809@gmail.com
