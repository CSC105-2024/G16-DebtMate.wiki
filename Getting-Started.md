<html>
<body>

<h1>Getting Started</h1>
<h2>Prerequisites</h2>
<ul>
<li>
<p>Node.js (v16+) &amp; npm (v7+)</p>
</li>
<li>
<p>Git</p>
</li>
<li>
<p>VS Code (or similar)</p>
</li>
<li>
<p>Docker Desktop (optional for PG mode)</p>
</li>
</ul>
<h2>Installation</h2>
<ol>
<li>
<p>Clone the repo</p>
<pre><code class="language-bash">git clone https://github.com/CSC105-2024/G16-DebtMate.git
</code></pre>
</li>
<li>
<p>Go to the project folder</p>
<pre><code class="language-bash">cd G16-DebtMate
</code></pre>
</li>
<li>
<p>Run setup</p>
<pre><code class="language-bash">npm run setup
</code></pre>
</li>
</ol>
<h2>Env Setup</h2>
<pre><code class="language-bash">cd backend
cp .env.example .env
# edit .env (JWT_SECRET, DATABASE_URL etc)
cd ..
db init
npm run db:setup
</code></pre>
<h2>Running</h2>
<ul>
<li>
<p><strong>Frontend only:</strong></p>
<pre><code class="language-bash">npm run dev
# → http://localhost:5173
</code></pre>
</li>
<li>
<p><strong>Backend only:</strong></p>
<pre><code class="language-bash">npm run server
# → http://localhost:3000
</code></pre>
</li>
<li>
<p><strong>Both frontend &amp; backend:</strong></p>
<pre><code class="language-bash">npm run dev:all
</code></pre>
</li>
</ul>
<h2>Default Accounts</h2>

user | pass | role
-- | -- | --
testuser | password | Regular User


</body>
</html>