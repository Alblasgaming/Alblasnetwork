<!doctype html>
<html lang="nl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#090914">
<title>Alblas Network</title>
<style>
:root{--bg:#090914;--panel:#121225;--panel2:#191932;--line:#29294b;--text:#f4f3ff;--muted:#aaa8c6;--purple:#985cff;--blue:#477cff;--good:#5be0a0}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 75% -10%,#30205c 0,transparent 42%),var(--bg);color:var(--text);font:15px/1.5 Inter,system-ui,Segoe UI,sans-serif}
button,input{font:inherit}button{cursor:pointer;border:0;color:white;background:linear-gradient(110deg,var(--purple),var(--blue));padding:10px 15px;border-radius:11px;font-weight:700}button.secondary{background:#242442;border:1px solid var(--line)}button:hover{filter:brightness(1.12)}
header{height:72px;display:flex;align-items:center;justify-content:space-between;padding:0 5vw;border-bottom:1px solid #ffffff14;background:#090914d9;position:sticky;top:0;z-index:5;backdrop-filter:blur(16px)}
.brand{font-weight:900;font-size:21px;letter-spacing:-.7px}.brand b{color:#b18aff}.brand small{display:block;font-size:10px;letter-spacing:2px;color:var(--muted)}
nav{display:flex;gap:8px;flex-wrap:wrap}nav button{background:transparent;color:var(--muted);padding:9px 12px}nav button.active,nav button:hover{background:#242442;color:white}
main{max-width:1180px;margin:34px auto;padding:0 22px}.hero{padding:34px;border:1px solid #ffffff18;border-radius:22px;background:linear-gradient(115deg,#20153c,#11152d 70%);display:flex;align-items:center;justify-content:space-between;gap:24px}.eyebrow{color:#c5a6ff;font-size:12px;font-weight:800;letter-spacing:2px}.hero h1{font-size:clamp(30px,5vw,52px);line-height:1.04;margin:10px 0}.hero p{color:var(--muted);max-width:570px}.hero-mark{font-size:76px;filter:drop-shadow(0 0 25px #915cff80)}
.section{margin-top:32px}.section-head{display:flex;align-items:center;justify-content:space-between;gap:15px;margin-bottom:15px}.section h2{margin:0;font-size:22px}.muted{color:var(--muted)}.search{width:min(310px,100%);background:var(--panel);border:1px solid var(--line);border-radius:11px;padding:11px 13px;color:white;outline:none}
.games{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:15px}.game{background:var(--panel);border:1px solid var(--line);border-radius:16px;overflow:hidden}.game-art{height:112px;display:grid;place-items:center;font-size:43px;background:linear-gradient(135deg,#35215c,#1b315a)}.game:nth-child(3n) .game-art{background:linear-gradient(135deg,#512c64,#203b61)}.game:nth-child(3n+1) .game-art{background:linear-gradient(135deg,#263a70,#48265c)}.game-info{padding:14px}.game-info h3{margin:0 0 4px}.game-info p{margin:0 0 12px;color:var(--muted);font-size:13px}.game-info button{width:100%}
.layout{display:grid;grid-template-columns:1fr 1fr;gap:16px}.panel{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:19px}.panel h3{margin:0 0 12px}.field{width:100%;background:#0b0b19;border:1px solid var(--line);border-radius:10px;color:white;padding:11px;margin:6px 0 12px}.row{display:flex;gap:9px;align-items:center;flex-wrap:wrap}.notice{border:1px solid #7754b8;background:#241b3d;color:#d9c8ff;border-radius:11px;padding:12px;font-size:13px;margin-top:12px}
.server{padding:12px;border:1px solid var(--line);border-radius:12px;margin:9px 0;background:#0d0d1d}.server strong{display:block}.server span{font-size:12px;color:var(--muted)}
#gameView{display:none;position:fixed;inset:0;background:#05050b;z-index:10;padding:12px}#gameView iframe{width:100%;height:calc(100% - 52px);border:1px solid var(--line);border-radius:12px;background:white}#gameView .bar{height:44px;display:flex;justify-content:space-between;align-items:center}
footer{text-align:center;color:#77758f;padding:40px 15px;font-size:12px}
@media(max-width:700px){header{height:auto;min-height:68px;padding:12px 18px;align-items:flex-start;gap:12px;flex-direction:column}.hero{padding:24px}.hero-mark{font-size:50px}.layout{grid-template-columns:1fr}.section-head{align-items:flex-start;flex-direction:column}}
</style>
</head>
<body>
<header>
 <div class="brand">ALBLAS <b>NETWORK</b><small>PLAY • CONNECT • CREATE</small></div>
 <nav aria-label="Hoofdnavigatie">
  <button class="active" data-page="home">Home</button><button data-page="games">Games</button><button data-page="servers">Servers & chat</button><button data-page="profile">Profiel</button><button data-page="owner">Owner</button>
 </nav>
</header>
<main>
<section id="home" class="page">
 <div class="hero" style="position:relative;overflow:hidden"><img src="alblas-network-banner.png" alt="Alblas Network neon gaming banner" style="position:absolute;inset:0;width:100%;height:100%;object-fit:cover;opacity:.34;pointer-events:none"><div style="position:relative;z-index:1"><div class="eyebrow">JOUW GAMING COMMUNITY</div><h1>Play together.<br><span style="color:#b18aff">Stay connected.</span></h1><p>Ontdek games, maak een eigen server en nodig vrienden uit. Welkom bij Alblas Network.</p><div class="row"><button onclick="showPage('games')">Ontdek games</button><button class="secondary" onclick="showPage('servers')">Maak een server</button></div></div><div class="hero-mark" style="position:relative;z-index:1">🎮</div></div>
 <div class="section"><div class="section-head"><h2>Populaire games</h2><button class="secondary" onclick="showPage('games')">Alle games →</button></div><div class="games" id="featured"></div></div>
</section>
<section id="games" class="page" hidden>
 <div class="eyebrow">GROTE GAMEBIBLIOTHEEK</div><h2>Alle games van onze gamepartners</h2>
 <p class="muted">Kies een bibliotheek. De volledige catalogus wordt hieronder in een iframe geopend.</p>
 <div class="row" style="margin:18px 0">
  <button onclick="showGamePortal('ubg')">UBG Hyper – alle games</button>
  <button class="secondary" onclick="showGamePortal('classroom')">Classroom Center – alle games</button>
  <button class="secondary" onclick="openPortalExternal()">Open in nieuw tabblad ↗</button>
 </div>
 <div class="panel" style="padding:10px">
  <div class="row" style="justify-content:space-between;padding:4px 5px 12px">
   <strong id="portalTitle">UBG Hyper – volledige gamebibliotheek</strong>
   <span class="muted" style="font-size:12px">Ingebed via iframe</span>
  </div>
  <iframe id="portalFrame" title="Gamebibliotheek" src="https://ubghyper.github.io/all-games.html" allow="fullscreen; autoplay; gamepad" allowfullscreen style="display:block;width:100%;height:76vh;min-height:520px;border:1px solid var(--line);border-radius:12px;background:#fff"></iframe>
 </div>
 <p class="notice">Let op: dit embedt de volledige catalogus van de aanbieders. Als Classroom Center of UBG Hyper iframe-weergave op hun server blokkeert, kan de browser die inhoud niet tonen. Dat kunnen we niet vanuit Alblas Network omzeilen. In dat geval gebruik je ‘Open in nieuw tabblad’.</p>
</section>
<section id="servers" class="page" hidden>
 <div class="eyebrow">COMMUNITY</div><h2>Servers & chat</h2><p class="muted">Maak een ruimte voor je vrienden of voeg een server toe met een uitnodigingscode.</p>
 <div class="layout">
  <div class="panel"><h3>＋ Nieuwe server maken</h3><label for="serverName">Servernaam</label><input id="serverName" class="field" placeholder="Bijv. De game squad"><button onclick="createServer()">Server maken</button><div class="notice">In deze HTML-demo worden servers alleen lokaal in deze browser bewaard. Voor echte online chat is een backend/database nodig.</div></div>
  <div class="panel"><h3>↗ Uitnodiging gebruiken</h3><label for="joinCode">6-cijferige code</label><input id="joinCode" class="field" inputmode="numeric" maxlength="6" placeholder="123456"><button class="secondary" onclick="joinServer()">Code controleren</button><div id="joinResult" class="muted" style="margin-top:10px"></div></div>
 </div>
 <div class="section"><h2>Jouw servers</h2><div id="serverList" class="panel"><span class="muted">Nog geen servers. Maak hierboven je eerste server.</span></div></div>
</section>
<section id="profile" class="page" hidden>
 <div class="eyebrow">JOUW ACCOUNT</div><h2>Profiel</h2><div class="panel" style="max-width:540px"><div style="font-size:42px">👤</div><label for="displayName">Weergavenaam</label><input id="displayName" class="field" placeholder="Jouw gamenaam"><label for="about">Over mij</label><input id="about" class="field" placeholder="Vertel iets over jezelf"><button onclick="saveProfile()">Profiel lokaal opslaan</button><p id="profileMsg" class="muted"></p><div class="notice">Dit is nog geen echt account. Voor veilige login en synchronisatie tussen apparaten is een backend nodig.</div></div>
</section>
<section id="owner" class="page" hidden>
 <div class="eyebrow">BEHEER</div><h2>Alblas Network Owner Dashboard</h2><div class="layout"><div class="panel"><h3>Overzicht</h3><p class="muted">Servers in deze browser: <strong id="serverCount">0</strong></p><p class="muted">Gamekaarten: <strong>6 voorbeeldgames</strong></p></div><div class="panel"><h3>Beheerfuncties</h3><p class="muted">De echte beheeromgeving vereist accounts met rollen en server-side toegangscontrole.</p><button class="secondary" onclick="showPage('servers')">Servers bekijken</button></div></div>
 <div class="notice">Beveiliging: verberg een beheerpagina niet als enige beveiliging. Owner- en moderatorrechten moeten op de server worden gecontroleerd.</div>
</section>
</main>
<div id="gameView"><div class="bar"><strong id="playingTitle">Game</strong><button class="secondary" onclick="closeGame()">✕ Sluiten</button></div><iframe id="gameFrame" title="Gamevenster" src="about:blank" allowfullscreen></iframe></div>
<footer>ALBLAS NETWORK · Een eerste HTML-prototype · Niet verbonden met een echte gameserver</footer>
<script>
const games=[
 {name:"Drive Mad",category:"UBG Hyper · Racing",icon:"🚙",desc:"Rij door lastige parcoursen.",url:"https://ubghyper.github.io/games/Drive-Mad.html"},
 {name:"Slope",category:"UBG Hyper · Arcade",icon:"🟣",desc:"Rol zo ver mogelijk zonder te vallen.",url:"https://ubghyper.github.io/games/Slope.html"},
 {name:"Cuphead",category:"UBG Hyper · Action",icon:"☕",desc:"Actie en uitdagende levels.",url:"https://ubghyper.github.io/games/Cuphead.html"},
 {name:"Retro Bowl",category:"UBG Hyper · Sports",icon:"🏈",desc:"American-football management.",url:"https://ubghyper.github.io/games/Retro-Bowl.html"},
 {name:"Cookie Clicker",category:"UBG Hyper · Idle",icon:"🍪",desc:"Bouw je koekjesimperium.",url:"https://ubghyper.github.io/games/Cookie-Clicker.html"},
 {name:"Happy Wheels",category:"UBG Hyper · Arcade",icon:"🚴",desc:"Physics-based hindernisgame.",url:"https://ubghyper.github.io/games/Happy-Wheels.html"},
 {name:"Snow Rider 3D",category:"Classroom Center",icon:"🏂",desc:"Vermijd obstakels op de piste.",url:"https://sites.google.com/classroom.center/view-1/home"},
 {name:"Moto X3M Winter",category:"Classroom Center",icon:"🏍️",desc:"Motorcross door winterlevels.",url:"https://sites.google.com/classroom.center/view-1/home"},
 {name:"Basketball Stars",category:"Classroom Center",icon:"🏀",desc:"Basketbalwedstrijd.",url:"https://sites.google.com/classroom.center/view-1/home"},
 {name:"GTA Simulator",category:"Classroom Center",icon:"🚘",desc:"Open-world rijgame.",url:"https://sites.google.com/classroom.center/view-1/home"},
 {name:"Gunspin",category:"Classroom Center",icon:"🎯",desc:"Arcade schietspel.",url:"https://sites.google.com/classroom.center/view-1/home"},
 {name:"Football Bros",category:"Classroom Center",icon:"⚽",desc:"Voetbalactie in de browser.",url:"https://sites.google.com/classroom.center/view-1/home"}
];
function gameCard(g){return `<article class="game"><div class="game-art">${g.icon}</div><div class="game-info"><h3>${g.name}</h3><p>${g.category} · ${g.desc}</p><button onclick="openGame('${g.name.replace(/'/g,"")}', '${g.url}')">Open game</button></div></article>`}
let activeProvider='all';function filterProvider(provider){activeProvider=provider;renderGames()}function renderGames(){const q=(document.getElementById('gameSearch')?.value||'').toLowerCase();const html=games.filter(g=>(g.name+' '+g.category).toLowerCase().includes(q)&&(activeProvider==='all'||g.category.includes(activeProvider))).map(gameCard).join('')||'<p class="muted">Geen games gevonden.</p>';document.getElementById('allGames').innerHTML=html;document.getElementById('featured').innerHTML=games.slice(0,3).map(gameCard).join('')}

let currentPortal='ubg';
const portalUrls={ubg:'https://ubghyper.github.io/all-games.html',classroom:'https://sites.google.com/classroom.center/view-1/home'};
function showGamePortal(which){currentPortal=which;const url=portalUrls[which];document.getElementById('portalFrame').src=url;document.getElementById('portalTitle').textContent=which==='ubg'?'UBG Hyper – volledige gamebibliotheek':'Classroom Center – volledige gamebibliotheek'}
function openPortalExternal(){window.open(portalUrls[currentPortal],'_blank','noopener')}

function showPage(id){document.querySelectorAll('.page').forEach(p=>p.hidden=p.id!==id);document.querySelectorAll('nav button').forEach(b=>b.classList.toggle('active',b.dataset.page===id));if(id==='servers'||id==='owner')renderServers();window.scrollTo(0,0)}
document.querySelectorAll('nav button').forEach(b=>b.addEventListener('click',()=>showPage(b.dataset.page)));
function openGame(name,url){document.getElementById('playingTitle').textContent=name;document.getElementById('gameFrame').src=url;document.getElementById('gameView').style.display='block'}
function closeGame(){document.getElementById('gameView').style.display='none';document.getElementById('gameFrame').src='about:blank'}
function readServers(){try{return JSON.parse(localStorage.getItem('alblasServers')||'[]')}catch{return []}}
function writeServers(s){localStorage.setItem('alblasServers',JSON.stringify(s))}
function createServer(){const name=document.getElementById('serverName').value.trim();if(!name){alert('Vul eerst een servernaam in.');return}const servers=readServers();let code;do{code=String(Math.floor(100000+Math.random()*900000))}while(servers.some(s=>s.code===code));servers.push({name,code});writeServers(servers);document.getElementById('serverName').value='';renderServers();alert('Demo-server aangemaakt. Uitnodigingscode: '+code)}
function joinServer(){const code=document.getElementById('joinCode').value.trim();const found=readServers().find(s=>s.code===code);document.getElementById('joinResult').textContent=found?'Server gevonden: '+found.name+'. In deze demo is er nog geen echte online deelname.':'Geen lokale demo-server met die code gevonden.'}
function renderServers(){const s=readServers();document.getElementById('serverCount').textContent=s.length;document.getElementById('serverList').innerHTML=s.length?s.map(x=>`<div class="server"><strong>${escapeHtml(x.name)}</strong><span>Uitnodigingscode: ${x.code}</span> <button class="secondary" onclick="copyCode('${x.code}')">Kopieer code</button></div>`).join(''):'<span class="muted">Nog geen servers. Maak hierboven je eerste server.</span>'}
function escapeHtml(t){return t.replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function copyCode(code){navigator.clipboard?.writeText(code).then(()=>alert('Code gekopieerd.')).catch(()=>alert('Uitnodigingscode: '+code))}
function saveProfile(){localStorage.setItem('alblasProfile',JSON.stringify({name:document.getElementById('displayName').value,about:document.getElementById('about').value}));document.getElementById('profileMsg').textContent='Profiel lokaal opgeslagen op dit apparaat.'}
document.getElementById('gameSearch').addEventListener('input',renderGames);
renderGames();renderServers();
</script>
</body></html>
