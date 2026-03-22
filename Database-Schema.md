<html><head></head><body><h1>Database Schema</h1>
<p>SQLite via <code>better-sqlite3</code>. Database file: <code>apps/backend/data.db</code> (auto-created on startup).</p>
<hr>
<h2>Table: <code>inspections</code></h2>
<pre><code class="language-sql">CREATE TABLE IF NOT EXISTS inspections (
  id             TEXT PRIMARY KEY,   -- nanoid
  name           TEXT NOT NULL,
  standard_id    TEXT NOT NULL,
  standard_name  TEXT NOT NULL,      -- denormalized (standards are from S3, not DB)
  image_url      TEXT,
  note           TEXT,
  price          REAL,
  sampling_point TEXT,               -- JSON array: '["Front End","Back End"]'
  sampling_date  TEXT,               -- ISO string
  total_sample   INTEGER NOT NULL,
  composition    TEXT NOT NULL,       -- JSON: CompositionRow[]
  defects        TEXT NOT NULL,       -- JSON: DefectRow[]
  created_at     TEXT NOT NULL,
  updated_at     TEXT NOT NULL
);
</code></pre>
<hr>
<h2>Design Choices</h2>
<p><strong>Single table with JSON columns</strong> — composition and defects are always read/written as a unit, never queried individually across inspections. One table keeps the code simple.</p>
<p><strong>Denormalized <code>standard_name</code></strong> — standards come from S3, not the database. Storing the name ensures display works without an external dependency.</p>
<p><strong>JSON boundary in the repo layer</strong> — <code>historyRepo.ts</code> handles all <code>JSON.parse()</code>/<code>JSON.stringify()</code>. Services always work with typed TypeScript objects.</p>
<p><strong>WAL mode</strong> — <code>pragma('journal_mode = WAL')</code> enables concurrent reads during writes.</p>
<hr>
<h2>Repository Functions</h2>

Function | Description
-- | --
insertInspection(i) | INSERT with JSON-serialized fields
findInspectionById(id) | Full Inspection with parsed JSON
findAllInspections(params?) | Lightweight HistoryListItem[] — supports inspectionId, fromDate, toDate filters
updateInspection(id, payload) | Update editable fields + set updated_at
deleteInspections(ids) | Bulk delete with parameterized IN (?)


<p>All filter values are parameterized — no SQL injection risk.</p>
<hr>
<h2>Reset</h2>
<pre><code class="language-bash">rm apps/backend/data.db apps/backend/data.db-shm apps/backend/data.db-wal
</code></pre>
<p>Table recreates on next startup.</p></body></html>