<html><head></head><body><h1>Setup &amp; Development</h1>
<h2>Prerequisites</h2>
<ul>
<li>Node.js 18+</li>
<li>pnpm (<code>npm install -g pnpm</code>)</li>
</ul>
<hr>
<h2>Quick Start</h2>
<pre><code class="language-bash">pnpm install
cp apps/backend/.env.example apps/backend/.env
pnpm --filter @easyrice/shared build
pnpm dev
</code></pre>
<p>Frontend: http://localhost:5173 · Backend: http://localhost:3000</p>
<hr>
<h2>Environment Variables (<code>apps/backend/.env</code>)</h2>

Variable | Default | Description
-- | -- | --
RAW_JSON_URL | S3 URL | Default grain data source
STANDARDS_JSON_URL | S3 URL | Rice inspection standards
PORT | 3000 | Backend port

</body></html>