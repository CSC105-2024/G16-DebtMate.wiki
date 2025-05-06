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


<hr>
<h2>Project Structure</h2>
<h3>Frontend (<code inline="">/src</code>)</h3>
<ul>
<li>
<p><code inline="">components/</code> - reusable UI (Button, Avatar, FriendCard…)</p>
</li>
<li>
<p><code inline="">pages/</code> - pages (Login, SignUp, GroupList…)</p>
</li>
<li>
<p><code inline="">context/</code> - <code inline="">AuthContext.jsx</code></p>
</li>
<li>
<p><code inline="">utils/</code> - helper functions</p>
</li>
<li>
<p><code inline="">App.jsx</code> - main router</p>
</li>
</ul>
<h3>Backend (<code inline="">/backend</code>)</h3>
<ul>
<li>
<p><code inline="">controllers/</code> - (user, group, item, payment)</p>
</li>
<li>
<p><code inline="">routes/</code> - <code inline="">index.ts</code></p>
</li>
<li>
<p><code inline="">middleware/</code> - <code inline="">auth.middleware.ts</code></p>
</li>
<li>
<p><code inline="">models/</code> - data operations</p>
</li>
<li>
<p><code inline="">config/</code> - config files</p>
</li>
<li>
<p><code inline="">prisma/schema.prisma</code> - DB schema</p>
</li>
</ul>
<h3>Key Files</h3>
<ul>
<li>
<p><code inline="">src/index.ts</code> - server entry</p>
</li>
<li>
<p><code inline="">prisma/schema.prisma</code> - schema definition</p>
</li>
<li>
<p><code inline="">context/AuthContext.jsx</code> - client auth logic</p>
</li>
</ul>
</body>
</html>