
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Stijn Unblocked Games</title>

<style>
:root {
  --bg:#111820;
  --panel:#1d2b35;
  --panel2:#30434e;
  --accent:#49b6d2;
  --gold:#e5ad55;
  --text:#fff;
  --muted:#a9bdc3;
}

* {box-sizing:border-box}

body {
  margin:0;
  background:var(--bg);
  color:var(--text);
  font-family:Arial,sans-serif;
}

header {
  background:#192630;
  padding:18px;
  border-bottom:2px solid var(--accent);
  position:sticky;
  top:0;
  z-index:10;
}

.logo {
  font-size:25px;
  font-weight:900;
}

.logo span {color:var(--accent)}

nav {
  display:flex;
  flex-wrap:wrap;
  gap:8px;
  margin-top:15px;
}

button {
  cursor:pointer;
  border:0;
  border-radius:8px;
  padding:10px 14px;
  font-weight:bold;
}

nav button {
  background:var(--panel2);
  color:white;
}

nav button:hover {
  background:var(--accent);
  color:#111820;
}

main {
  max-width:1400px;
  padding:22px;
  margin:auto;
}

.hero {
  background:linear-gradient(120deg,#294b59,#536044);
  border-radius:15px;
  padding:30px;
  margin-bottom:22px;
}

.hero h1 {
  font-size:35px;
  margin:0 0 10px;
}

#search {
  width:100%;
  padding:15px;
  background:var(--panel);
  color:white;
  border:1px solid #49616d;
  border-radius:10px;
  font-size:16px;
  margin-bottom:20px;
}

.games {
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(175px,1fr));
  gap:15px;
}

.game {
  background:var(--panel);
  border:1px solid #40525e;
  border-radius:12px;
  overflow:hidden;
  transition:.2s;
}

.game:hover {
  transform:translateY(-5px);
  border-color:var(--accent);
}

.game-image {
  height:105px;
  background:linear-gradient(135deg,#315565,#52604d);
  display:flex;
  justify-content:center;
  align-items:center;
  font-size:40px;
}

.game-info {padding:12px}

.game-info h3 {
  margin:0 0 10px;
  font-size:16px;
}

.play {
  width:100%;
  background:var(--gold);
  color:#202020;
}

.favorite {
  background:#344d59;
  color:white;
  width:100%;
  margin-top:6px;
}

#player {
  display:none;
  background:#080d11;
  border:1px solid #40525e;
  border-radius:12px;
  margin-bottom:25px;
  overflow:hidden;
}

.player-top {
  background:#263944;
  padding:12px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  flex-wrap:wrap;
  gap:10px;
}

.player-top button {
  background:var(--accent);
  color:#111820;
}

iframe {
  width:100%;
  height:70vh;
  border:0;
  background:#000;
}

.notice {
  padding:10px;
  color:var(--muted);
  font-size:12px;
}

#languageMenu {
  display:none;
  position:absolute;
  right:15px;
  top:100%;
  background:#263944;
  padding:15px;
  border-radius:10px;
  width:270px;
  max-height:350px;
  overflow-y:auto;
  animation:appear .2s ease;
}

@keyframes appear {
  from {opacity:0;transform:translateY(-10px)}
  to {opacity:1;transform:translateY(0)}
}

#languageSearch {
  width:100%;
  padding:10px;
  margin-bottom:10px;
}

.language-option {
  display:block;
  width:100%;
  margin-bottom:5px;
  background:#344d59;
  color:white;
  text-align:left;
}

footer {
  text-align:center;
  padding:30px;
  color:var(--muted);
}

@media(max-width:600px) {
  main {padding:12px}
  .hero h1 {font-size:27px}
  iframe {height:60vh}
}
</style>
</head>

<body>

<header>
  <div class="logo">STIJN <span>UNBLOCKED GAMES</span></div>

  <nav>
    <button onclick="showCategory('Alles')">Home</button>
    <button onclick="showCategory('Car Games')">🚗 Cars</button>
    <button onclick="showCategory('Horror')">👻 Horror</button>
    <button onclick="showCategory('Shooting')">🔫 Shooting</button>
    <button onclick="showCategory('Minecraft')">⛏️ Minecraft</button>
    <button onclick="showCategory('Obby')">🏃 Obby</button>
    <button onclick="showCategory('Favorieten')">♥ Favorieten</button>
    <button onclick="toggleLanguages()">🌐 Language</button>
  </nav>

  <div id="languageMenu">
    <input id="languageSearch" placeholder="Zoek een taal..." oninput="filterLanguages()">
    <div id="languageList"></div>
  </div>
</header>

<main>

<section class="hero">
  <h1>Welkom bij Stijn Unblocked Games!</h1>
  <p>Ontdek, zoek en speel jouw favoriete games.</p>
  <p>🎮 Meer games. Meer plezier.</p>
</section>

<section id="player">
  <div class="player-top">
    <strong id="gameTitle">Game</strong>
    <div>
      <button onclick="fullscreenGame()">⛶ Fullscreen</button>
      <button onclick="closeGame()">✕ Sluiten</button>
    </div>
  </div>
  <iframe id="gameFrame" allowfullscreen allow="fullscreen; autoplay; gamepad"></iframe>
  <div class="notice">Sommige games blokkeren iframe-weergave. Probeer dan een andere game.</div>
</section>

<input id="search" placeholder="🔎 Zoek een game..." oninput="renderGames()">

<div class="games" id="games"></div>

</main>

<footer>© 2026 Stijn Unblocked Games</footer>

<script>
const games = [
  ["Drive Mad","Car Games","https://ubghyper.github.io/games/Drive-Mad.html","🏎️"],
  ["Drift Hunters","Car Games","https://ubghyper.github.io/games/Drift-Hunters.html","🚗"],
  ["Poly Track","Car Games","https://ubghyper.github.io/games/Poly-Track.html","🏁"],
  ["Madalin Stunt Cars 3","Car Games","https://ubghyper.github.io/games/Madalin-Stunt-Cars-3.html","🚘"],
  ["Escape Road 2","Car Games","https://ubghyper.github.io/games/Escape-Road-2.html","🚔"],
  ["Nitro Car","Car Games","https://nitro.car/","🏎️"],
  ["Slope","Obby","https://ubghyper.github.io/games/Slope.html","🔵"],
  ["Geometry Dash Lite","Obby","https://ubghyper.github.io/games/Geometry-Dash-Lite.html","🔺"],
  ["Vex 7","Obby","https://ubghyper.github.io/games/Vex-7.html","🏃"],
  ["Minecraft Eaglercraft","Minecraft","https://eaglercraft.com/","⛏️"],
  ["Minecraft Classic","Minecraft","https://ubghyper.github.io/games/Minecraft-Classic-Online.html","🧱"],
  ["Granny","Horror","https://ubghyper.github.io/games/Granny.html","👻"],
  ["FNAF","Horror","https://ubghyper.github.io/games/Five-Nights-at-Freddys.html","🐻"],
  ["Buckshot Roulette","Horror","https://ubghyper.github.io/games/Buckshot-Roulette.html","🎲"],
  ["Hazmob FPS","Shooting","https://hazmob.com/","🎯"],
  ["Shell Shockers","Shooting","https://ubghyper.github.io/games/Shell-Shockers.html","🥚"],
  ["1v1.LOL","Shooting","https://ubghyper.github.io/games/1v1-LOL.html","🔫"],
  ["GTA 5","Car Games","https://playgta5.com/","🚓"],
  ["Retro Bowl","Sport","https://ubghyper.github.io/games/Retro-Bowl.html","🏈"],
  ["Basketball Stars","Sport","https://ubghyper.github.io/games/Basketball-Stars.html","🏀"],
  ["Subway Surfers","Alles","https://ubghyper.github.io/games/Subway-Surfers.html","🚆"],
  ["Among Us","Alles","https://ubghyper.github.io/games/Among-Us-Online.html","🚀"],
  ["Cookie Clicker","Alles","https://ubghyper.github.io/games/Cookie-Clicker.html","🍪"],
  ["Happy Wheels","Alles","https://ubghyper.github.io/games/Happy-Wheels.html","🚴"],
  ["Hihoy Games","Alles","https://www.hihoy.com/","🎮"],
  ["Classroom Resources Games","Alles","https://sites.google.com/view/drive-u-7-home/latest-games","🎲"]
];

let category = "Alles";
let favorites = JSON.parse(localStorage.getItem("stijnFavorites") || "[]");

function renderGames() {
  const search = document.getElementById("search").value.toLowerCase();
  const container = document.getElementById("games");

  container.innerHTML = "";

  games.forEach((game,index) => {
    const [name,type,url,emoji] = game;

    if(category !== "Alles" && category !== "Favorieten" && category !== type) return;
    if(category === "Favorieten" && !favorites.includes(index)) return;
    if(!name.toLowerCase().includes(search)) return;

    const card = document.createElement("div");
    card.className = "game";

    const art = document.createElement("div");
    art.className = "game-image";
    art.textContent = emoji;

    const info = document.createElement("div");
    info.className = "game-info";

    const title = document.createElement("h3");
    title.textContent = name;

    const play = document.createElement("button");
    play.className = "play";
    play.textContent = "SPEEL NU →";
    play.onclick = () => openGame(name,url);

    const favorite = document.createElement("button");
    favorite.className = "favorite";
    favorite.textContent = favorites.includes(index) ? "♥ Favoriet" : "♡ Favoriet";
    favorite.onclick = () => {
      if(favorites.includes(index)) {
        favorites = favorites.filter(x => x !== index);
      } else {
        favorites.push(index);
      }
      localStorage.setItem("stijnFavorites",JSON.stringify(favorites));
      renderGames();
    };

    info.append(title,play,favorite);
    card.append(art,info);
    container.appendChild(card);
  });
}

function showCategory(type) {
  category = type;
  renderGames();
}

function openGame(name,url) {
  document.getElementById("gameTitle").textContent = name;
  document.getElementById("gameFrame").src = url;
  document.getElementById("player").style.display = "block";
  document.getElementById("player").scrollIntoView({behavior:"smooth"});
}

function closeGame() {
  document.getElementById("gameFrame").src = "about:blank";
  document.getElementById("player").style.display = "none";
}

function fullscreenGame() {
  const frame = document.getElementById("gameFrame");
  if(frame.requestFullscreen) frame.requestFullscreen();
}

const languages = [
  "Nederlands","English","Deutsch","Français","Español",
  "Italiano","Português","Polski","Türkçe","Русский",
  "العربية","中文","日本語","한국어","हिन्दी",
  "Vlaams","Fries","Limburgs","Brabants","Twents",
  "Gronings","Drents","Achterhoeks","Zeeuws",
  "West-Vlaams","Oost-Vlaams","Surinaams-Nederlands",
  "Afrikaans","Dansk","Norsk","Svenska","Suomi",
  "Ελληνικά","Українська","Română","Magyar",
  "Čeština","Slovenčina","Hrvatski","Српски",
  "Български","עברית","فارسی","اردو","ไทย",
  "Tiếng Việt","Bahasa Indonesia","Bahasa Melayu",
  "Filipino","বাংলা","தமிழ்","తెలుగు","Kiswahili",
  "Català","Euskara","Galego","Íslenska",
  "Esperanto","Luxemburgs","Jiddisch","Papiaments"
];

function toggleLanguages() {
  const menu = document.getElementById("languageMenu");
  menu.style.display = menu.style.display === "block" ? "none" : "block";
  renderLanguages(languages);
}

function renderLanguages(list) {
  const container = document.getElementById("languageList");
  container.innerHTML = "";

  list.forEach(language => {
    const button = document.createElement("button");
    button.className = "language-option";
    button.textContent = language;
    button.onclick = () => {
      document.getElementById("languageMenu").style.display = "none";
      alert(language + " geselecteerd. Volledige vertaling vereist een vertaalbestand.");
    };
    container.appendChild(button);
  });
}

function filterLanguages() {
  const query = document.getElementById("languageSearch").value.toLowerCase();
  renderLanguages(languages.filter(x => x.toLowerCase().includes(query)));
}

renderGames();
</script>

</body>
</html>
