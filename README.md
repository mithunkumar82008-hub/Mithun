<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#173b75">
<title>EduSmart Pro</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<header class="topbar">
  <div class="brand"><div class="logo">E</div><div><b>EduSmart Pro</b><small>Smart Learning • Smart Teaching</small></div></div>
  <button id="logoutBtn" class="ghost hidden">Logout</button>
</header>
<main>
<section id="welcome" class="hero">
  <div class="hero-copy">
    <span class="eyebrow">YOUR DIGITAL CLASSROOM</span>
    <h1>Learn smarter.<br><em>Grow together.</em></h1>
    <p>Students, teachers और administrators के लिए एक सरल learning platform.</p>
  </div>
  <div class="login-card">
    <h2>Welcome back</h2><p class="muted">अपना account type चुनें</p>
    <div class="role-tabs">
      <button class="role active" data-role="student">Student</button>
      <button class="role" data-role="teacher">Teacher</button>
      <button class="role" data-role="admin">Admin</button>
    </div>
    <form id="loginForm">
      <label>Email address<input id="email" type="email" autocomplete="username" placeholder="you@example.com" required></label>
      <label>Password<input id="password" type="password" autocomplete="current-password" placeholder="Password" required minlength="6"></label>
      <button class="primary full" type="submit">Login as <span id="loginRole">Student</span></button>
      <p id="loginMessage" class="message" aria-live="polite"></p>
    </form>
    <div class="note">Account access Admin द्वारा बनाया/approve किया जाएगा।</div>
  </div>
</section>

<section id="dashboard" class="hidden">
  <div class="dash-head"><div><span class="eyebrow" id="roleLabel">STUDENT PORTAL</span><h1 id="welcomeName">Dashboard</h1><p class="muted" id="dashSubtitle">आपके learning space में स्वागत है।</p></div><div class="avatar" id="avatar">S</div></div>
  <div id="stats" class="stats"></div>
  <div id="dashContent" class="dash-grid"></div>
</section>
</main>
<footer>© <span id="year"></span> EduSmart Pro <span>•</span> Learn with confidence</footer>
<div id="toast" class="toast" role="status"></div>
<script type="module" src="app.js"></script>
</body></html>
