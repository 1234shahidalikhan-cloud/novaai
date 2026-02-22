# novaai
{   "name": "novaai",   "version": "1.0.0",   "main": "server.js",   "scripts": {     "start": "node server.js"   },   "dependencies": {     "express": "^4.18.2",     "cors": "^2.8.5",     "express-session": "^1.17.3"   },   "engines": {     "node": ">=18"   } }
const express = require("express");
const session = require("express-session");
const cors = require("cors");
const path = require("path");

const app = express();
app.use(cors());
app.use(express.json());

app.use(session({
  secret: "nova-secret",
  resave: false,
  saveUninitialized: true
}));

// Serve frontend
app.use(express.static("public"));

// Chat API
app.post("/api/chat", (req, res) => {
  const prompt = req.body.prompt || "";
  res.json({
    answer: "NovaAI reply: " + prompt
  });
});

// Admin login
app.post("/admin/login", (req, res) => {
  const { user, pass } = req.body;
  if (user === "admin" && pass === "nova123") {
    req.session.admin = true;
    res.sendStatus(200);
  } else {
    res.sendStatus(401);
  }
});

// Admin stats
app.get("/admin/stats", (req, res) => {
  if (!req.session.admin) return res.sendStatus(403);
  res.json({
    users: 1,
    prompts: 10,
    audio: 0,
    video: 0
  });
});

// Start server
const PORT = process.env.PORT || 3000;
app.listen(PORT, () =>
  console.log("NovaAI running on port " + PORT)
);
<!DOCTYPE html>
<html>
<head>
  <title>NovaAI</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<h2>🌌 NovaAI</h2>

<div id="chat"></div>

<input id="prompt" placeholder="Ask NovaAI">
<button onclick="send()">Send</button>

<script src="app.js"></script>
</body>
</html>
body {
  background:#0f172a;
  color:white;
  font-family:Arial;
  padding:20px;
}
input,button {
  padding:10px;
  margin:5px;
}
async function send(){
  const q = prompt.value;
  const r = await fetch("/api/chat",{
    method:"POST",
    headers:{"Content-Type":"application/json"},
    body:JSON.stringify({prompt:q})
  });
  const d = await r.json();
  chat.innerHTML += `<p><b>You:</b> ${q}</p><p><b>NovaAI:</b> ${d.answer}</p>`;
}
<!DOCTYPE html>
<html>
<body>
<h2>Admin Login</h2>
<input id="u" placeholder="user">
<input id="p" type="password" placeholder="pass">
<button onclick="login()">Login</button>

<script>
async function login(){
  const r = await fetch("/admin/login",{
    method:"POST",
    headers:{"Content-Type":"application/json"},
    body:JSON.stringify({user:u.value, pass:p.value})
  });
  if(r.ok) location.href="/admin.html";
  else alert("Wrong");
}
</script>
</body>
</html>
<!DOCTYPE html>
<html>
<body>
<h2>NovaAI Admin</h2>
<div id="stats"></div>

<script>
fetch("/admin/stats")
.then(r=>r.json())
.then(d=>{
 stats.innerHTML = `
 Users: ${d.users}<br>
 Prompts: ${d.prompts}<br>
 Audio: ${d.audio}<br>
 Video: ${d.video}
 `;
});
</script>
</body>
</html>
