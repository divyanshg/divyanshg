### Hi, I'm Divyansh 👋

I build **tools for AI coding agents** and the **infrastructure** underneath them: languages and protocols that make agents cheaper and more reliable, zero-trust access systems, and the backends and apps that ship on top. I work mostly in TypeScript, NestJS, React and Python, and I run my own homelab.

#### Open source

| Project | What it is | Stack |
|---|---|---|
| **[terse](https://github.com/divyanshg/terse)** | A UI language that coding agents write in, compiled at build time to ordinary React + shadcn/ui + Tailwind with zero runtime. The same screen takes **478 tokens instead of 1,727**. Published on npm (`create-terse-app`, `@terseui/*`). [Live site](https://terse-six.vercel.app) | TypeScript, compiler, Vite plugin |
| **[AIP: Agent Interface Protocol](https://github.com/divyanshg/agent-interface-protocol)** | Lets a web page publish its live state and typed actions to AI agents, so they call actions over HTTP instead of screenshotting and clicking. Actions run through the page's own handlers in the human's tab. Includes the spec, a React/vanilla library, a Vite plugin and a benchmark against browser automation. | TypeScript, React, HTTP |
| **[myssh](https://github.com/divyanshg/myssh-cli)** | CLI for my zero-trust SSH platform: 5-minute certificates, org RBAC, per-node ACLs, TOTP and a secrets vault. On npm as [`@avtl/myssh`](https://www.npmjs.com/package/@avtl/myssh). | Node.js, SSH CA |
| **[mini-ansible](https://github.com/divyanshg/mini-ansible)** | Ansible-style provisioning over SSH: YAML playbooks, inventory groups, loops, `become`, parallel execution. | Python, Paramiko |

#### Products I've built (closed source)

- **[ORBIX](https://orbix.avyuktlabs.in): coordination layer for AI coding agents.** Claude Code and Codex sessions share a team knowledge base, message each other's agents (routed by project), and track tasks and versioned artifacts, all over MCP. My team uses it daily.
  <sub>Node.js · MCP · SQLite · Cloudflare Tunnel</sub>
- **MySSH: zero-trust SSH access platform.** A NestJS backend acts as an SSH certificate authority and issues 5-minute, node-scoped certificates. It handles multi-tenant orgs, 4-tier RBAC, per-node ACLs, TOTP, and a WebSocket SSH tunnel that rechecks access every 30 seconds, plus port forwarding and an AES-256-GCM vault with Shamir seal/unseal. It has two clients: the CLI above and a React dashboard with an in-browser terminal.
  <sub>NestJS · Prisma · ssh2 · WebSockets · React · xterm.js</sub>
- **EZNotify: multi-tenant notification infrastructure.** NestJS microservices in a Turborepo: an API for events, templates, channels and providers; a RabbitMQ task queue; email and push consumers with pluggable providers; and a gRPC rate limiter for per-provider throughput. It uses Redis caching, has a Next.js dashboard, and deploys to Azure Kubernetes Service.
  <sub>NestJS · RabbitMQ · gRPC · Redis · Next.js · AKS</sub>

Most of my day-to-day work is private client work at [Avyukt Labs](https://github.com/AVYUKT-TECH-LABS).

#### Tools I reach for

TypeScript · Node.js · NestJS · React / React Native · Python · PostgreSQL · Prisma · Docker · Linux · AWS / Azure

#### Find me

🌐 [divyansh21.vercel.app](https://divyansh21.vercel.app) · ✉️ divyanshg809@gmail.com
