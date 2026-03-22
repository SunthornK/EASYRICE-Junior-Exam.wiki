<html><head></head><body><h1>Architecture</h1>
<h2>Monorepo Structure</h2>
<pre><code>EasyRice/
├── apps/
│   ├── backend/          # Express API (port 3000)
│   └── frontend/         # Vite + React SPA (port 5173)
├── packages/
│   └── shared/           # TypeScript types only — no runtime code
└── pnpm-workspace.yaml
</code></pre>
<p><code>@easyrice/shared</code> is a types-only package. Both apps import from it at build time.</p>
<hr>
<h2>System Diagram</h2>
<pre><code class="language-mermaid">graph TB
    subgraph Frontend
        Pages["Pages: Create · Result · Edit · History"]
        RQ["React Query"] --&gt; API["axios client"]
    end
    Pages --&gt; RQ
    API -- "/api proxy" --&gt; Router

    subgraph Backend
        Router["Routes"] --&gt; Svc["Services"]
        Svc --&gt; Repo["Repository"]
    end

    Repo --&gt; DB[(SQLite)]
    Svc -- "startup" --&gt; S3S["standards.json (S3)"]
    Svc -- "per-request" --&gt; S3R["raw.json (S3)"]
</code></pre>
<hr>
<h2>Backend Layers</h2>

Layer | Location | Responsibility
-- | -- | --
Routes | src/routes/ | Parse HTTP request → call service → return response. No business logic.
Services | src/services/ | inspectionService — grain calculation. standardService — fetch + cache standards from S3.
Repository | src/db/ | All SQLite queries. JSON parse/stringify happens here only — services get typed objects.


<p><strong>Routes:</strong> <code>/</code> → Create · <code>/result/:id</code> → View · <code>/result/:id/edit</code> → Edit · <code>/history</code> → History</p>
<p><strong>Key libraries:</strong> React Router v7, TanStack React Query v5, react-hook-form + zod, Tailwind CSS v4</p>
<p><strong>Dev proxy:</strong> Vite forwards <code>/api</code> → <code>http://localhost:3000</code> (no CORS issues in dev).</p></body></html>