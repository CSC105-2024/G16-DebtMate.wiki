<html>
<body>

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