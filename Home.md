<html><head></head><body><h1>EasyRice — Rice Inspection App</h1>
<p>A full-stack web application for rice grain inspection. Users create inspections, the system classifies grains by composition and defects using configurable standards, and results are stored for viewing, editing, and searching.</p>
<p>Built as a one-week junior developer exam project.</p>
<hr>
<h2>Tech Stack</h2>

Layer | Technology
-- | --
Frontend | React 19, Vite 8, TypeScript, Tailwind CSS v4
Backend | Node.js, Express, TypeScript
Database | SQLite (better-sqlite3)
Shared Types | @easyrice/shared workspace package
Forms | react-hook-form + zod
Data Fetching | TanStack React Query v5, axios
Testing | Vitest, Supertest (60 tests total)
Package Manager | pnpm workspaces (monorepo)

</body></html># EasyRice — Rice Inspection App

A full-stack web application for rice grain inspection. Users create inspections, the system classifies grains by composition and defects using configurable standards, and results are stored for viewing, editing, and searching.

Built as a one-week junior developer exam project.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite 8, TypeScript, Tailwind CSS v4 |
| Backend | Node.js, Express, TypeScript |
| Database | SQLite (better-sqlite3) |
| Shared Types | `@easyrice/shared` workspace package |
| Forms | react-hook-form + zod |
| Data Fetching | TanStack React Query v5, axios |
| Testing | Vitest, Supertest (60 tests total) |
| Package Manager | pnpm workspaces (monorepo) |

---

## Quick Start

```bash
# 1. Install dependencies
pnpm install

# 2. Configure environment
cp apps/backend/.env.example apps/backend/.env

# 3. Build shared types
pnpm --filter @easyrice/shared build

# 4. Start both servers
pnpm dev
```

Frontend runs at `http://localhost:5173`, backend API at `http://localhost:3000`.

See [[Setup & Development](https://claude.ai/chat/Setup-&-Development)](Setup-&-Development) for detailed instructions.

---

## Wiki Pages

| Page | What it covers |
|---|---|
| [[Architecture](https://claude.ai/chat/Architecture)](Architecture) | Monorepo structure, backend layers, frontend organization |
| [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference) | All 6 REST endpoints with request/response examples |
| [[Calculation Logic](https://claude.ai/chat/Calculation-Logic)](Calculation-Logic) | How grains are classified into composition and defects |
| [[Data Flow](https://claude.ai/chat/Data-Flow)](Data-Flow) | End-to-end flows for create, view, edit, delete, search |
| [[Database Schema](https://claude.ai/chat/Database-Schema)](Database-Schema) | SQLite table structure and design decisions |
| [[Setup & Development](https://claude.ai/chat/Setup-&-Development)](Setup-&-Development) | Prerequisites, environment config, scripts, testing |

---

## Design Decisions

Key choices made during development:

| Decision | Choice | Why |
|---|---|---|
| Monorepo | pnpm workspaces with shared types package | Single source of truth for API contracts between FE and BE |
| Database | SQLite | Zero setup, file-based — appropriate for exam scope |
| ID generation | nanoid | Shorter and cleaner than UUID for display in the UI |
| State management | React Query (no Redux/Zustand) | Each page fetches its own data; global state not needed |
| Form validation | react-hook-form + zod | Schema-driven validation with TypeScript inference |
| File upload | JSON body (not multipart) | Frontend parses the .json file and sends `rawData` array in the request body |
| Calculation | Backend only | Spec requires server-side processing via POST /history |