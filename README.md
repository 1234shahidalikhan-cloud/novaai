{
  "name": "novaai",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "express-session": "^1.17.3",
    "passport": "^0.6.0",
    "passport-google-oauth20": "^2.0.0"
  },
  "engines": {
    "node": ">=18"
  }
}
const express = require("express");
const session = require("express-session");
const cors = require("cors");
const path = require("path");
const passport = require("passport");
const GoogleStrategy = require('passport-google-oauth20').Strategy;

const app = express();
app.use(cors());
app.use(express.json());
app.use(session({ secret: "nova-secret", resave: false, saveUninitialized: true }));
app.use(passport.initialize());
app.use(passport.session());
app.use(express.static("public"));

// --- Passport Google Login ---
passport.use(new GoogleStrategy({
  clientID: process.env.GOOGLE_CLIENT_ID,
  clientSecret: process.env.GOOGLE_CLIENT_SECRET,
  callbackURL: "/auth/google/callback"
}, (accessToken, refreshToken, profile, done) => {
  return done(null, profile);
}));
passport.serializeUser((user, done) => done(null, user));
passport.deserializeUser((obj, done) => done(null, obj));

app.get('/auth/google', passport.authenticate('google', { scope: ['profile','email'] }));
app.get('/auth/google/callback', passport.authenticate('google', { failureRedirect: '/' }),
  (req, res) => { res.redirect('/'); }
);

// --- In-memory user data ---
const users = { "guest": { plan:"free", used:0 } };
let config = { audio:true, video:true, membership:true };

// --- Chat API ---
app.post("/api/chat", (req,res)=>{
  const user = users[req.body.user || "guest"];
  if(user.plan==="free" && user.used>=10)
    return res.json({ answer:"❌ Daily limit reached. Upgrade to Pro." });
  user.used++;
  res.json({ answer:"NovaAI reply: " + req.body.prompt });
});

// --- Admin login ---
app.post("/admin/login", (req,res)=>{
  const { user, pass } = req.body;
  if(user===process.env.ADMIN_USER && pass===process.env.ADMIN_PASS){
    req.session.admin=true;
    res.sendStatus(200);
  } else res.sendStatus(401);
});

// --- Admin stats ---
app.get("/admin/stats",(req,res)=>{
  if(!req.session.admin) return res.sendStatus(403);
  res.json({ users:Object.keys(users).length, prompts:10, audio:0, video:0 });
});

// --- Admin config toggle ---
app.post("/admin/config",(req,res)=>{
  if(!req.session.admin) return res.sendStatus(403);
  Object.assign(config, req.body);
  res.sendStatus(200);
});

// --- Audio / Video placeholders ---
app.get("/audio/:id",(req,res)=>res.sendFile(__dirname+"/public/sample.mp3"));
app.get("/video/:id",(req,res)=>res.sendFile(__dirname+"/public/sample.mp4"));

// --- Start server ---
const PORT = process.env.PORT || 3000;
app.listen(PORT, ()=>console.log("NovaAI running on port " + PORT));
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
<button onclick="voice()">🎤</button>
<button onclick="video()">🎥</button>
<button onclick="googleLogin()">Login with Google</button>

<script src="app.js"></script>
</body>
</html>
body { background:#0f172a; color:white; font-family:Arial; padding:20px; }
input,button { padding:10px; margin:5px; }
async function send(){
  const q = prompt.value;
  const r = await fetch("/api/chat",{method:"POST", headers:{"Content-Type":"application/json"}, body:JSON.stringify({prompt:q})});
  const d = await r.json();
  chat.innerHTML += `<p><b>You:</b> ${q}</p><p><b>NovaAI:</b> ${d.answer}</p>`;
}
function voice(){ alert("🎤 Audio feature (Pro only)"); }
function video(){ alert("🎥 Video feature (Pro only)"); }
function googleLogin(){ window.location="/auth/google"; }
<h2>Admin Login</h2>
<input id="u" placeholder="user">
<input id="p" type="password" placeholder="pass">
<button onclick="login()">Login</button>

<script>
async function login(){
  const r = await fetch("/admin/login",{method:"POST", headers:{"Content-Type":"application/json"}, body:JSON.stringify({user:u.value, pass:p.value})});
  if(r.ok) location.href="/admin.html"; else alert("Wrong");
}
</script>
<h2>NovaAI Admin</h2>
<div id="stats"></div>
<button onclick="toggle('audio')">Toggle Audio</button>
<button onclick="toggle('video')">Toggle Video</button>

<script>
fetch("/admin/stats").then(r=>r.json()).then(d=>{ stats.innerHTML=`Users: ${d.users}<br>Prompts: ${d.prompts}<br>Audio: ${d.audio}<br>Video: ${d.video}`; });
function toggle(k){ fetch("/admin/config",{method:"POST", headers:{"Content-Type":"application/json"}, body:JSON.stringify({[k]:false})}); }
</script>
