<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OTV Studio</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  background: #101014;
  color: white;
  font-family: Arial, sans-serif;
}
header {
  padding: 20px;
  background: #19191f;
  display: flex;
  justify-content: space-between;
}
h1 { color: #a78bfa; }
main { padding: 20px; }
.panel {
  background: #202027;
  padding: 20px;
  border-radius: 14px;
  margin-bottom: 15px;
}
button {
  background: #9065ff;
  border: none;
  padding: 13px 20px;
  border-radius: .9px;
  color: white;
  font-weight: bold;
}
.track {
  padding: 15px;
  background: #30303a;
  border-radius: 8px;
  margin-top: 10px;
}
</style>
</head>
<body>
<header>
  <strong>OTV STUDIO</strong>
  <span>● READY</span>
</header>
<main>
  <h1>Your Studio.</h1>
  <p>Create. Record. Mix. Master.</p>
  <div class="panel">
    <h2>My Projects</h2>
    <button onclick="alert('New project created!')">
      + New Project
    </button>
  </div>
  <div class="panel">
    <h2>Multitrack Studio</h2>
    <div class="track">🎤 Vocal Track</div>
    <div class="track">🎵 Beat Track</div>
    <div class="track">🎧 Master Track</div>
  </div>
</main>
</body>
</html>