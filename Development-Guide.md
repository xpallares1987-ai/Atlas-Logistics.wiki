# 💻 Local Development Guide — Atlas Logistics

This guide walks through configuring your local environment, running backend and frontend services, managing databases, and executing tests in Atlas Logistics.

---

## 1. Prerequisites

* **Node.js**: `v20.x` or `v22.x` (LTS recommended)
* **Package Manager**: `pnpm` v9+ or v11+ (`corepack enable pnpm`)
* **Database**: Embedded SQLite (Zero installation required — initialized automatically)
* **Operating System**: Windows, macOS, or Linux

---

## 2. Initial Setup

```bash
# 1. Clone the repository
git clone https://github.com/xpallares1987-ai/Atlas-Logistics.git
cd Atlas-Logistics

# 2. Install dependencies across all monorepo workspaces
pnpm install

# 3. Initialize local environment file
cp .env.example .env.local

# 4. Verify code quality and leak prevention guardrails
pnpm audit:leaks
pnpm eslint
pnpm run type-check
```

---

## 3. Development Workflows

Atlas Logistics utilizes a two-terminal workflow:

### Terminal 1: Fastify Backend API
```bash
pnpm dev:backend
# Starts Fastify on http://localhost:3001
# Automatically ensures tables, seeds dev data, and serves API endpoints
```

### Terminal 2: React 19 Frontend Workspace
```bash
pnpm --filter @atlas/frontend dev
# Starts Vite dev server on http://localhost:3000
```

---

## 4. Database & Storage Utilities

| Command | Description |
| :--- | :--- |
| `node src/scripts/backup-db.js` | Creates an ACID snapshot of SQLite using native `VACUUM INTO`. |
| `pnpm run clean:documents` | Runs the Document Garbage Collector dry-run, identifying orphaned disk files. |
| `npx tsx src/scripts/documents-garbage-collector.ts --purge` | Purges orphaned files from disk. |
| `pnpm run seed` | Seeds deterministic enterprise logistics data across all 5 phases. |

---

## 5. Testing & Verification

```bash
# Run all unit and integration tests
pnpm test

# Run a specific test suite
pnpm vitest run tests/external-governance-lean.test.ts

# Run leak detection on staged git files
pnpm run audit:leaks:staged

# Verify frontend page file sizes (< 1,000 lines ADR 0020 guardrail)
pnpm run check:file-sizes
```
