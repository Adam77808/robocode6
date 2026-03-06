<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RoboKids 🤖</title>
<link href="https://fonts.googleapis.com/css2?family=Fredoka+One&family=Nunito:wght@400;700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --sky: #1a1a2e;
    --purple: #16213e;
    --card1: #e63946;
    --card2: #f4a261;
    --card3: #2a9d8f;
    --card4: #457b9d;
    --card5: #8338ec;
    --card6: #fb5607;
    --star: #ffd60a;
    --white: #ffffff;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--sky);
    font-family: 'Nunito', sans-serif;
    min-height: 100vh;
    overflow-x: hidden;
    cursor: default;
  }

  /* STARS BACKGROUND */
  .stars {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    pointer-events: none;
    z-index: 0;
  }
  .star {
    position: absolute;
    background: white;
    border-radius: 50%;
    animation: twinkle 2s infinite alternate;
  }
  @keyframes twinkle {
    from { opacity: 0.2; transform: scale(1); }
    to   { opacity: 1;   transform: scale(1.4); }
  }

  /* HEADER */
  header {
    position: relative;
    z-index: 10;
    text-align: center;
    padding: 32px 16px 8px;
  }

  .logo-robot {
    font-size: 80px;
    display: inline-block;
    animation: bounce 1.2s infinite alternate;
    filter: drop-shadow(0 0 20px #a78bfa);
  }
  @keyframes bounce {
    from { transform: translateY(0) rotate(-5deg); }
    to   { transform: translateY(-16px) rotate(5deg); }
  }

  .title {
    font-family: 'Fredoka One', cursive;
    font-size: clamp(2.5rem, 7vw, 5rem);
    color: var(--star);
    letter-spacing: 2px;
    text-shadow: 0 0 30px #ffd60a88, 4px 4px 0 #c77700;
    line-height: 1;
  }

  .subtitle {
    font-size: clamp(1rem, 3vw, 1.4rem);
    color: #c0c7ff;
    margin-top: 6px;
    font-weight: 700;
    letter-spacing: 1px;
  }

  /* ROBOT CHARACTER */
  .robot-face {
    display: inline-flex;
    flex-direction: column;
    align-items: center;
    gap: 3px;
    font-size: 50px;
    line-height: 1;
  }

  /* MAIN GRID */
  main {
    position: relative;
    z-index: 10;
    max-width: 900px;
    margin: 0 auto;
    padding: 24px 16px 40px;
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
  }

  @media (min-width: 640px) {
    main { grid-template-columns: repeat(3, 1fr); }
  }

  /* CARDS */
  .card {
    border-radius: 28px;
    padding: 24px 12px 20px;
    text-align: center;
    cursor: pointer;
    position: relative;
    overflow: hidden;
    transition: transform 0.15s, box-shadow 0.15s;
    box-shadow: 0 8px 0 rgba(0,0,0,0.35);
    border: 4px solid rgba(255,255,255,0.18);
    user-select: none;
  }

  .card::before {
    content: '';
    position: absolute;
    top: -40%;
    left: -20%;
    width: 80%;
    height: 60%;
    background: rgba(255,255,255,0.12);
    border-radius: 50%;
    pointer-events: none;
  }

  .card:hover  { transform: translateY(-6px) scale(1.04); box-shadow: 0 14px 0 rgba(0,0,0,0.3); }
  .card:active { transform: translateY(2px) scale(0.97);  box-shadow: 0 3px 0 rgba(0,0,0,0.3); }

  .card.c1 { background: var(--card1); }
  .card.c2 { background: var(--card2); }
  .card.c3 { background: var(--card3); }
  .card.c4 { background: var(--card4); }
  .card.c5 { background: var(--card5); }
  .card.c6 { background: var(--card6); }

  .card-emoji {
    font-size: clamp(3rem, 10vw, 4.5rem);
    display: block;
    margin-bottom: 10px;
    filter: drop-shadow(0 4px 6px rgba(0,0,0,0.25));
    transition: transform 0.3s;
  }
  .card:hover .card-emoji { transform: scale(1.15) rotate(-8deg); }

  .card-label {
    font-family: 'Fredoka One', cursive;
    font-size: clamp(1rem, 3.5vw, 1.35rem);
    color: white;
    text-shadow: 2px 2px 0 rgba(0,0,0,0.25);
    line-height: 1.2;
  }

  .card-stars {
    margin-top: 8px;
    font-size: 1rem;
    color: var(--star);
  }

  /* MODAL OVERLAY */
  .overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,10,0.82);
    z-index: 100;
    align-items: center;
    justify-content: center;
    padding: 16px;
  }
  .overlay.open { display: flex; }

  .modal {
    background: #16213e;
    border-radius: 36px;
    max-width: 520px;
    width: 100%;
    padding: 36px 28px 32px;
    text-align: center;
    border: 4px solid rgba(255,255,255,0.15);
    box-shadow: 0 20px 60px rgba(0,0,0,0.6);
    position: relative;
    animation: popIn 0.3s cubic-bezier(.34,1.56,.64,1);
  }
  @keyframes popIn {
    from { transform: scale(0.5); opacity: 0; }
    to   { transform: scale(1);   opacity: 1; }
  }

  .modal-emoji { font-size: 5rem; margin-bottom: 12px; display: block; }
  .modal-title {
    font-family: 'Fredoka One', cursive;
    font-size: 2rem;
    color: var(--star);
    margin-bottom: 16px;
  }

  /* SEQUENCE GAME AREA */
  .game-area {
    background: rgba(255,255,255,0.06);
    border-radius: 20px;
    padding: 20px;
    margin: 12px 0 20px;
  }

  .arrows-row {
    display: flex;
    gap: 10px;
    justify-content: center;
    flex-wrap: wrap;
    margin-bottom: 16px;
  }

  .arrow-btn {
    font-size: 2.2rem;
    background: #2a2a5a;
    border: 3px solid rgba(255,255,255,0.2);
    border-radius: 16px;
    width: 64px;
    height: 64px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: transform 0.1s, background 0.1s;
    color: white;
  }
  .arrow-btn:hover  { background: #3a3a8a; transform: scale(1.1); }
  .arrow-btn:active { transform: scale(0.92); }

  .sequence-display {
    min-height: 68px;
    background: rgba(0,0,0,0.3);
    border-radius: 16px;
    padding: 10px 16px;
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
    font-size: 2rem;
    justify-content: center;
    border: 2px dashed rgba(255,255,255,0.2);
  }

  .seq-item {
    background: #3730a3;
    border-radius: 10px;
    width: 50px;
    height: 50px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.6rem;
    animation: slideIn 0.2s ease;
  }
  @keyframes slideIn {
    from { transform: scale(0) rotate(-30deg); }
    to   { transform: scale(1) rotate(0); }
  }

  /* ROBOT PATH */
  .path-grid {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 6px;
    margin: 12px 0;
  }
  .path-cell {
    aspect-ratio: 1;
    background: rgba(255,255,255,0.07);
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.4rem;
    border: 2px solid rgba(255,255,255,0.1);
    transition: background 0.3s;
  }
  .path-cell.active { background: rgba(255, 214, 10, 0.35); border-color: var(--star); }
  .path-cell.target { background: rgba(46, 213, 115, 0.25); border-color: #2ed573; }
  .path-cell.obstacle { background: rgba(230, 57, 70, 0.25); border-color: #e63946; }

  /* BUTTONS */
  .btn-go {
    background: linear-gradient(135deg, #ffd60a, #f4a261);
    border: none;
    border-radius: 20px;
    font-family: 'Fredoka One', cursive;
    font-size: 1.4rem;
    color: #1a1a2e;
    padding: 14px 36px;
    cursor: pointer;
    box-shadow: 0 6px 0 #c77700;
    transition: transform 0.1s, box-shadow 0.1s;
    margin: 6px;
  }
  .btn-go:hover  { transform: translateY(-3px); box-shadow: 0 9px 0 #c77700; }
  .btn-go:active { transform: translateY(3px); box-shadow: 0 2px 0 #c77700; }

  .btn-close {
    position: absolute;
    top: 14px; right: 14px;
    background: rgba(255,255,255,0.1);
    border: none;
    color: white;
    font-size: 1.6rem;
    width: 44px;
    height: 44px;
    border-radius: 50%;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: background 0.2s;
  }
  .btn-close:hover { background: rgba(255,255,255,0.22); }

  /* EMOTION GAME */
  .emotion-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
    margin: 12px 0;
  }
  .emotion-card {
    background: rgba(255,255,255,0.07);
    border-radius: 18px;
    padding: 18px 10px;
    cursor: pointer;
    border: 3px solid transparent;
    transition: all 0.15s;
    font-size: 2.4rem;
    text-align: center;
  }
  .emotion-card:hover { background: rgba(255,255,255,0.15); transform: scale(1.05); }
  .emotion-card.correct { border-color: #2ed573; background: rgba(46,213,115,0.2); }
  .emotion-card.wrong   { border-color: #e63946; background: rgba(230,57,70,0.2); }
  .emotion-label {
    font-family: 'Fredoka One', cursive;
    font-size: 0.95rem;
    color: #c0c7ff;
    margin-top: 6px;
  }

  /* LOOP GAME */
  .loop-display {
    display: flex;
    align-items: center;
    gap: 8px;
    justify-content: center;
    font-size: 2rem;
    flex-wrap: wrap;
    padding: 10px;
    background: rgba(0,0,0,0.25);
    border-radius: 14px;
    margin: 10px 0;
  }
  .loop-count {
    background: #8338ec;
    border-radius: 12px;
    padding: 4px 14px;
    font-family: 'Fredoka One', cursive;
    font-size: 1.4rem;
    color: white;
  }

  .num-btns {
    display: flex;
    gap: 10px;
    justify-content: center;
    flex-wrap: wrap;
    margin: 12px 0;
  }
  .num-btn {
    width: 60px;
    height: 60px;
    background: #2a2a5a;
    border: 3px solid rgba(255,255,255,0.2);
    border-radius: 16px;
    font-family: 'Fredoka One', cursive;
    font-size: 1.8rem;
    color: white;
    cursor: pointer;
    transition: transform 0.1s, background 0.1s;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .num-btn:hover  { background: #3a3a8a; transform: scale(1.1); }
  .num-btn:active { transform: scale(0.9); }
  .num-btn.selected { background: #8338ec; border-color: #c084fc; }

  /* FEEDBACK */
  .feedback {
    font-family: 'Fredoka One', cursive;
    font-size: 1.5rem;
    padding: 12px 20px;
    border-radius: 14px;
    margin-top: 10px;
    display: none;
    animation: popIn 0.3s;
  }
  .feedback.good { background: rgba(46,213,115,0.2); color: #2ed573; display: block; }
  .feedback.bad  { background: rgba(230,57,70,0.2);  color: #ff6b6b; display: block; }

  /* SCORE STARS */
  .score-row {
    display: flex;
    gap: 6px;
    justify-content: center;
    margin: 10px 0;
    font-size: 1.6rem;
  }

  /* CONFETTI */
  .confetti-piece {
    position: fixed;
    width: 12px;
    height: 12px;
    border-radius: 3px;
    pointer-events: none;
    z-index: 999;
    animation: fall 1.2s ease-in forwards;
  }
  @keyframes fall {
    from { transform: translateY(-20px) rotate(0deg); opacity: 1; }
    to   { transform: translateY(100vh) rotate(720deg); opacity: 0; }
  }

  /* VARIABLE GAME */
  .robot-display {
    font-size: 3rem;
    margin: 8px 0;
    transition: all 0.4s;
  }
  .var-choices {
    display: flex;
    gap: 10px;
    justify-content: center;
    flex-wrap: wrap;
    margin: 12px 0;
  }
  .var-btn {
    background: rgba(255,255,255,0.08);
    border: 3px solid rgba(255,255,255,0.18);
    border-radius: 16px;
    font-size: 2rem;
    padding: 12px 18px;
    cursor: pointer;
    color: white;
    font-family: 'Fredoka One', cursive;
    transition: all 0.15s;
  }
  .var-btn:hover { background: rgba(255,255,255,0.18); transform: scale(1.08); }

  /* DEBUG GAME */
  .code-sequence {
    display: flex;
    gap: 8px;
    justify-content: center;
    flex-wrap: wrap;
    margin: 10px 0;
  }
  .code-step {
    background: #1e3a5f;
    border: 3px solid rgba(255,255,255,0.15);
    border-radius: 14px;
    padding: 10px 14px;
    font-size: 2rem;
    cursor: pointer;
    transition: all 0.15s;
    position: relative;
  }
  .code-step:hover { transform: scale(1.1); border-color: #f4a261; }
  .code-step.buggy { border-color: #e63946; animation: wobble 0.5s ease; }
  .code-step.fixed  { border-color: #2ed573; }

  @keyframes wobble {
    0%,100% { transform: rotate(0); }
    25% { transform: rotate(-8deg); }
    75% { transform: rotate(8deg); }
  }

  /* Progress dots */
  .progress-dots {
    display: flex;
    gap: 8px;
    justify-content: center;
    margin-bottom: 12px;
  }
  .dot {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background: rgba(255,255,255,0.2);
    transition: background 0.3s;
  }
  .dot.done { background: var(--star); }
</style>
</head>
<body>

<!-- STARS -->
<div class="stars" id="stars"></div>

<!-- HEADER -->
<header>
  <div class="logo-robot">🤖</div>
  <div class="title">RoboKids</div>
  <div class="subtitle">Apprends à coder avec ton robot ! 🚀</div>
</header>

<!-- CARDS MENU -->
<main id="mainMenu">

  <div class="card c1" onclick="openGame('sequence')">
    <span class="card-emoji">🏃</span>
    <div class="card-label">Bouge le robot !</div>
    <div class="card-stars">⭐⭐⭐</div>
  </div>

  <div class="card c2" onclick="openGame('emotions')">
    <span class="card-emoji">😄</span>
    <div class="card-label">Les émotions</div>
    <div class="card-stars">⭐⭐⭐</div>
  </div>

  <div class="card c3" onclick="openGame('boucle')">
    <span class="card-emoji">🔁</span>
    <div class="card-label">Répète !</div>
    <div class="card-stars">⭐⭐⭐</div>
  </div>

  <div class="card c4" onclick="openGame('variable')">
    <span class="card-emoji">🧩</span>
    <div class="card-label">Relie les blocs !</div>
    <div class="card-stars">⭐⭐⭐</div>
  </div>

  <div class="card c5" onclick="openGame('debug')">
    <span class="card-emoji">🐛</span>
    <div class="card-label">Trouve l&apos;erreur !</div>
    <div class="card-stars">⭐⭐⭐</div>
  </div>

  <div class="card c6" onclick="openGame('musique')">
    <span class="card-emoji">🎵</span>
    <div class="card-label">Mélodie du robot</div>
    <div class="card-stars">⭐⭐⭐</div>
  </div>

</main>

<!-- MODAL -->
<div class="overlay" id="overlay" onclick="handleOverlayClick(event)">
  <div class="modal" id="modal">
    <button class="btn-close" onclick="closeGame()">✕</button>
    <div id="gameContent"></div>
  </div>
</div>

<script>
// =====================
// STARS
// =====================
(function() {
  var s = document.getElementById('stars');
  for (var i = 0; i < 60; i++) {
    var d = document.createElement('div');
    d.className = 'star';
    var sz = Math.random() * 3 + 1;
    d.style.width  = sz + 'px';
    d.style.height = sz + 'px';
    d.style.left   = Math.random() * 100 + '%';
    d.style.top    = Math.random() * 100 + '%';
    d.style.animationDelay    = Math.random() * 2 + 's';
    d.style.animationDuration = (1.5 + Math.random() * 2) + 's';
    s.appendChild(d);
  }
})();

// =====================
// AUDIO
// =====================
var ctx;
function getCtx() {
  if (!ctx) ctx = new (window.AudioContext || window.webkitAudioContext)();
  return ctx;
}
function playTone(freq, dur, type) {
  try {
    var c = getCtx();
    var o = c.createOscillator();
    var g = c.createGain();
    o.connect(g); g.connect(c.destination);
    o.type = type || 'sine';
    o.frequency.setValueAtTime(freq, c.currentTime);
    g.gain.setValueAtTime(0.3, c.currentTime);
    g.gain.exponentialRampToValueAtTime(0.001, c.currentTime + dur);
    o.start(c.currentTime);
    o.stop(c.currentTime + dur);
  } catch(e) {}
}
function playSuccess() {
  playTone(523, 0.15); 
  setTimeout(function(){ playTone(659, 0.15); }, 120);
  setTimeout(function(){ playTone(784, 0.3); }, 240);
}
function playError() {
  playTone(220, 0.3, 'sawtooth');
}
function playClick() {
  playTone(440, 0.08, 'square');
}
function playNote(freq) {
  playTone(freq, 0.4, 'sine');
}

// =====================
// CONFETTI
// =====================
function confetti() {
  var colors = ['#ffd60a','#e63946','#2a9d8f','#8338ec','#f4a261','#2ed573','#ff6b6b','#74b9ff'];
  for (var i = 0; i < 50; i++) {
    (function(i) {
      setTimeout(function() {
        var d = document.createElement('div');
        d.className = 'confetti-piece';
        d.style.left = Math.random() * 100 + 'vw';
        d.style.top = '-20px';
        d.style.background = colors[Math.floor(Math.random() * colors.length)];
        d.style.animationDuration = (0.8 + Math.random() * 0.8) + 's';
        d.style.animationDelay = (Math.random() * 0.5) + 's';
        document.body.appendChild(d);
        setTimeout(function() { d.remove(); }, 2000);
      }, i * 30);
    })(i);
  }
}

// =====================
// MODAL
// =====================
function openGame(id) {
  playClick();
  document.getElementById('overlay').classList.add('open');
  var content = '';
  if (id === 'sequence')  content = buildSequenceGame();
  if (id === 'emotions')  content = buildEmotionGame();
  if (id === 'boucle')    content = buildBoucleGame();
  if (id === 'variable')  content = buildVariableGame();
  if (id === 'debug')     content = buildDebugGame();
  if (id === 'musique')   content = buildMusiqueGame();
  document.getElementById('gameContent').innerHTML = content;
  initGame(id);
}

function closeGame() {
  playClick();
  document.getElementById('overlay').classList.remove('open');
}

function handleOverlayClick(e) {
  if (e.target === document.getElementById('overlay')) closeGame();
}

function initGame(id) {
  if (id === 'sequence')  initSequence();
  if (id === 'emotions')  initEmotions();
  if (id === 'boucle')    initBoucle();
  if (id === 'variable')  initVariable();
  if (id === 'debug')     initDebug();
  if (id === 'musique')   initMusique();
}

// =====================
// GAME 1 : SÉQUENCE (8 niveaux progressifs)
// =====================

// Niveaux définis à la main — grilles 5x5 (indices 0-24)
// robot=position départ, target=étoile, obstacles=liste de murs
// cols=largeur grille (toujours 5), maxSteps=limite de flèches
// bonus: collectibles optionnels (bonus de score), teleport (portail)
var SEQ_LEVELS = [
  // Niveau 1 : 1 obstacle, chemin direct 2 pas
  { robot:20, target:22, obstacles:[21], cols:5, maxSteps:6,
    title:'Niveau 1 ⭐', hint:'🟢 Facile !' },
  // Niveau 2 : chemin en L, 2 obstacles sur le chemin direct
  { robot:0,  target:14, obstacles:[5,10], cols:5, maxSteps:8,
    title:'Niveau 2 ⭐⭐', hint:'Va à droite puis en bas !' },
  // Niveau 3 : chemin en L inversé, 3 obstacles
  { robot:24, target:2,  obstacles:[14,9,4], cols:5, maxSteps:9,
    title:'Niveau 3 ⭐⭐', hint:'Remonte par la gauche !' },
  // Niveau 4 : couloir à gauche, mur central
  { robot:20, target:4,  obstacles:[1,2,3,6,7,8,11,12,13,16,17,18], cols:5, maxSteps:10,
    title:'Niveau 4 ⭐⭐⭐', hint:'Le couloir est à gauche !' },
  // Niveau 5 : zigzag — murs alternés colonne 1 et 3
  { robot:0,  target:24, obstacles:[1,6,11,16,3,8,13,18], cols:5, maxSteps:12,
    title:'Niveau 5 ⭐⭐⭐', hint:'Zigzague entre les murs !' },
  // Niveau 6 : serpentin — chemin en S
  { robot:0,  target:20, obstacles:[1,2,3,4,6,7,8,9,11,12,13,14,16,17,18,19], cols:5, maxSteps:12,
    title:'Niveau 6 🔥', hint:'Suis le serpentin !' },
  // Niveau 7 : collectible obligatoire au milieu + labyrinthe
  { robot:0,  target:24, obstacles:[2,4,6,8,11,13,16,18,22], cols:5, maxSteps:14,
    collectibles:[12], title:'Niveau 7 🔥🔥', hint:'Collecte le 💎 en chemin !' },
  // Niveau 8 : labyrinthe dense — chemin unique en zigzag
  { robot:4,  target:20,
    obstacles:[0,1,2,3,5,7,9,10,12,14,15,17,19,21,23,24], cols:5, maxSteps:16,
    collectibles:[6,18], title:'Niveau 8 💀', hint:'Trouve le seul chemin !' },
];

var seqLevel = 0;
var seqSteps = [];
var seqCurrentRobot = 0;
var seqRunning = false;
var seqCollected = [];

function buildSequenceGame() {
  return '<span class="modal-emoji">🏃</span>' +
    '<div class="modal-title">Bouge le robot !</div>' +
    '<div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:4px;">' +
      '<span id="seqLevelTitle" style="font-family:Fredoka One;color:#ffd60a;font-size:1.1rem;"></span>' +
      '<span id="seqHint" style="color:#c0c7ff;font-size:0.85rem;font-weight:700;"></span>' +
    '</div>' +
    '<div class="progress-dots" id="seqDots"></div>' +
    '<div class="game-area" style="padding:12px 8px;">' +
      '<div id="seqPath" class="path-grid" style="margin-bottom:10px;"></div>' +
      '<div style="display:flex;justify-content:center;gap:8px;margin-bottom:8px;">' +
        '<div style="display:flex;flex-direction:column;align-items:center;gap:6px;">' +
          '<button class="arrow-btn" onclick="addStep(\'U\')">⬆️</button>' +
          '<div style="display:flex;gap:6px;">' +
            '<button class="arrow-btn" onclick="addStep(\'L\')">⬅️</button>' +
            '<button class="arrow-btn" onclick="addStep(\'D\')">⬇️</button>' +
            '<button class="arrow-btn" onclick="addStep(\'R\')">➡️</button>' +
          '</div>' +
        '</div>' +
        '<div style="display:flex;flex-direction:column;gap:8px;justify-content:center;margin-left:10px;">' +
          '<button class="btn-go" style="padding:10px 20px;font-size:1.1rem;" onclick="runSequence()">▶️ GO !</button>' +
          '<button class="btn-go" style="padding:8px 16px;font-size:1rem;background:rgba(255,255,255,0.1);color:white;box-shadow:none;" onclick="resetSeqLevel()">🗑️ Effacer</button>' +
        '</div>' +
      '</div>' +
      '<div id="seqDisplay" class="sequence-display" style="min-height:52px;"></div>' +
      '<div style="color:#8a8fcc;font-size:0.8rem;margin-top:4px;text-align:right;" id="seqStepCount"></div>' +
    '</div>' +
    '<div id="seqFeedback" class="feedback"></div>' +
    '<div style="display:flex;gap:8px;justify-content:center;margin-top:6px;">' +
      '<button class="btn-go" style="padding:8px 18px;font-size:0.95rem;background:#2a2a6a;color:white;box-shadow:none;" onclick="seqPrevLevel()">◀ Avant</button>' +
      '<button class="btn-go" style="padding:8px 18px;font-size:0.95rem;background:#2a2a6a;color:white;box-shadow:none;" onclick="seqNextLevel()">Après ▶</button>' +
    '</div>';
}

function initSequence() {
  seqSteps = [];
  seqCollected = [];
  seqRunning = false;
  var lv = SEQ_LEVELS[seqLevel];
  seqCurrentRobot = lv.robot;
  renderSeqDots();
  renderSeqLevelInfo();
  renderSeqGrid();
  renderSeqDisplay();
  hideFeedback('seqFeedback');
}

function renderSeqDots() {
  var el = document.getElementById('seqDots');
  if (!el) return;
  el.innerHTML = '';
  for (var i = 0; i < SEQ_LEVELS.length; i++) {
    var d = document.createElement('div');
    d.className = 'dot' + (i < seqLevel ? ' done' : (i === seqLevel ? ' done' : ''));
    d.style.background = i < seqLevel ? '#2ed573' : (i === seqLevel ? '#ffd60a' : 'rgba(255,255,255,0.15)');
    d.style.cursor = 'pointer';
    (function(idx) { d.onclick = function() { seqLevel = idx; initSequence(); }; })(i);
    el.appendChild(d);
  }
}

function renderSeqLevelInfo() {
  var lv = SEQ_LEVELS[seqLevel];
  var t = document.getElementById('seqLevelTitle');
  var h = document.getElementById('seqHint');
  if (t) t.textContent = lv.title;
  if (h) h.textContent = lv.hint;
}

function renderSeqGrid() {
  var el = document.getElementById('seqPath');
  if (!el) return;
  var lv = SEQ_LEVELS[seqLevel];
  el.style.gridTemplateColumns = 'repeat(5, 1fr)';
  el.innerHTML = '';
  for (var i = 0; i < 25; i++) {
    var d = document.createElement('div');
    d.className = 'path-cell';
    var isObs = lv.obstacles.indexOf(i) !== -1;
    var isColl = lv.collectibles && lv.collectibles.indexOf(i) !== -1 && seqCollected.indexOf(i) === -1;
    if (i === seqCurrentRobot)      { d.textContent = '🤖'; d.classList.add('active'); }
    else if (i === lv.target)        { d.textContent = '⭐'; d.classList.add('target'); }
    else if (isObs)                  { d.textContent = '🧱'; d.classList.add('obstacle'); }
    else if (isColl)                 { d.textContent = '💎'; d.style.background = 'rgba(100,200,255,0.2)'; d.style.border = '2px solid #74b9ff'; }
    else if (seqCollected.indexOf(i) !== -1) { d.textContent = '✨'; }
    el.appendChild(d);
  }
}

function addStep(dir) {
  if (seqRunning) return;
  playClick();
  var lv = SEQ_LEVELS[seqLevel];
  if (seqSteps.length >= lv.maxSteps) return;
  seqSteps.push(dir);
  renderSeqDisplay();
  updateSeqStepCount();
}

function renderSeqDisplay() {
  var el = document.getElementById('seqDisplay');
  if (!el) return;
  el.innerHTML = '';
  var arrows = { U:'⬆️', D:'⬇️', L:'⬅️', R:'➡️' };
  seqSteps.forEach(function(s) {
    var d = document.createElement('div');
    d.className = 'seq-item';
    d.textContent = arrows[s] || s;
    el.appendChild(d);
  });
}

function updateSeqStepCount() {
  var el = document.getElementById('seqStepCount');
  var lv = SEQ_LEVELS[seqLevel];
  if (el) el.textContent = seqSteps.length + ' / ' + lv.maxSteps + ' flèches';
}

function resetSeqLevel() {
  playClick();
  initSequence();
}

function seqNextLevel() {
  playClick();
  if (seqLevel < SEQ_LEVELS.length - 1) { seqLevel++; initSequence(); }
}
function seqPrevLevel() {
  playClick();
  if (seqLevel > 0) { seqLevel--; initSequence(); }
}

function seqMovePos(pos, dir) {
  if (dir === 'R' && pos % 5 < 4) return pos + 1;
  if (dir === 'L' && pos % 5 > 0) return pos - 1;
  if (dir === 'D' && pos < 20)    return pos + 5;
  if (dir === 'U' && pos > 4)     return pos - 5;
  return pos; // wall / bord
}

function runSequence() {
  if (seqRunning || seqSteps.length === 0) return;
  seqRunning = true;
  playClick();
  hideFeedback('seqFeedback');
  var lv = SEQ_LEVELS[seqLevel];
  var pos = lv.robot;
  var collected = [];
  var delay = 0;
  var hitWall = false;
  var hitBorder = false;

  // Pre-simulate to detect wall collisions for visual feedback
  var positions = [pos];
  var collectedAt = [];
  var wallHitAt = -1;
  for (var i = 0; i < seqSteps.length; i++) {
    var newPos = seqMovePos(pos, seqSteps[i]);
    if (lv.obstacles.indexOf(newPos) !== -1) { wallHitAt = i; break; }
    if (lv.collectibles && lv.collectibles.indexOf(newPos) !== -1 && collected.indexOf(newPos) === -1) {
      collectedAt.push({ step: i, pos: newPos });
      collected.push(newPos);
    }
    pos = newPos;
    positions.push(pos);
  }

  // Animate step by step
  for (var j = 0; j < positions.length; j++) {
    (function(step, p, collAt) {
      setTimeout(function() {
        seqCurrentRobot = p;
        // Check collectible
        if (collAt !== null) {
          seqCollected.push(collAt);
          playTone(880, 0.15, 'sine');
        }
        renderSeqGrid();
        playTone(350 + step * 30, 0.08, 'square');
      }, delay);
      delay += 280;
    })(j, positions[j], function() {
      for (var k = 0; k < collectedAt.length; k++) {
        if (collectedAt[k].step === j - 1) return collectedAt[k].pos;
      }
      return null;
    }());
  }

  // Final result
  var finalPos = positions[positions.length - 1];
  var success = (finalPos === lv.target) && (wallHitAt === -1);
  var allCollected = !lv.collectibles || lv.collectibles.every(function(c) { return collected.indexOf(c) !== -1; });

  setTimeout(function() {
    seqRunning = false;
    if (wallHitAt !== -1) {
      showFeedback('seqFeedback', '💥 Aïe ! Le robot a frappé un mur !', false);
      playError();
    } else if (finalPos === lv.target) {
      if (lv.collectibles && !allCollected) {
        showFeedback('seqFeedback', '⭐ Presque ! Tu as oublié un 💎 en chemin !', false);
        playError();
      } else {
        showFeedback('seqFeedback', '🎉 Bravo ! Niveau réussi !', true);
        playSuccess(); confetti();
        setTimeout(function() {
          if (seqLevel < SEQ_LEVELS.length - 1) { seqLevel++; initSequence(); }
          else { showFeedback('seqFeedback', '🏆 Champion ! Tous les niveaux terminés !', true); confetti(); }
        }, 1600);
      }
    } else {
      showFeedback('seqFeedback', '😅 Pas tout à fait... Réessaie !', false);
      playError();
    }
  }, delay + 100);
}

// =====================
// GAME 2 : ÉMOTIONS
// =====================
var emotionData = [
  { emoji: '😄', label: 'Joyeux', correct: 0 },
  { emoji: '😢', label: 'Triste', correct: 1 },
  { emoji: '😡', label: 'En colère', correct: 2 },
  { emoji: '😨', label: 'Effrayé', correct: 3 },
  { emoji: '😴', label: 'Fatigué', correct: 4 },
  { emoji: '🤩', label: 'Surpris', correct: 5 },
];
var emoQ = 0, emoScore = 0, emoTotal = 4;
var emoOrder = [];

function buildEmotionGame() {
  return '<span class="modal-emoji">😄</span>' +
    '<div class="modal-title">Comment il se sent ?</div>' +
    '<div class="progress-dots" id="emoDots"></div>' +
    '<div class="game-area">' +
      '<div id="emoRobot" style="font-size:4rem;margin-bottom:8px;"></div>' +
      '<div id="emoQuestion" style="color:#c0c7ff;font-family:Fredoka One;font-size:1.1rem;margin-bottom:12px;"></div>' +
      '<div class="emotion-grid" id="emoChoices"></div>' +
    '</div>' +
    '<div id="emoFeedback" class="feedback"></div>' +
    '<div id="emoScore" class="score-row"></div>';
}

function initEmotions() {
  emoQ = 0; emoScore = 0;
  emoOrder = [];
  var pool = emotionData.slice();
  for (var i = 0; i < emoTotal; i++) {
    var idx = Math.floor(Math.random() * pool.length);
    emoOrder.push(pool.splice(idx, 1)[0]);
  }
  renderEmoDots();
  renderEmoQuestion();
}

function renderEmoDots() {
  var el = document.getElementById('emoDots');
  if (!el) return;
  el.innerHTML = '';
  for (var i = 0; i < emoTotal; i++) {
    var d = document.createElement('div');
    d.className = 'dot' + (i < emoQ ? ' done' : '');
    el.appendChild(d);
  }
}

function renderEmoQuestion() {
  if (emoQ >= emoTotal) { showEmoResult(); return; }
  var q = emoOrder[emoQ];
  var robotEmojis = { 0:'🤖😄', 1:'🤖😢', 2:'🤖😡', 3:'🤖😨', 4:'🤖😴', 5:'🤖🤩' };
  var robot = document.getElementById('emoRobot');
  var quest = document.getElementById('emoQuestion');
  var choices = document.getElementById('emoChoices');
  if (!robot) return;
  robot.textContent = robotEmojis[q.correct] || '🤖';
  quest.textContent = '👆 Touche la bonne émotion !';

  // Make 4 choices: correct + 3 wrong
  var opts = [q];
  var pool2 = emotionData.filter(function(e) { return e.correct !== q.correct; });
  for (var i = 0; i < 3; i++) {
    var r = Math.floor(Math.random() * pool2.length);
    opts.push(pool2.splice(r, 1)[0]);
  }
  // Shuffle
  opts.sort(function() { return Math.random() - 0.5; });

  choices.innerHTML = '';
  opts.forEach(function(opt) {
    var d = document.createElement('div');
    d.className = 'emotion-card';
    d.innerHTML = '<div>' + opt.emoji + '</div><div class="emotion-label">' + opt.label + '</div>';
    d.onclick = function() { checkEmotion(opt.correct === q.correct, d); };
    choices.appendChild(d);
  });
  hideFeedback('emoFeedback');
}

function checkEmotion(correct, el) {
  playClick();
  var all = document.querySelectorAll('.emotion-card');
  all.forEach(function(c) { c.onclick = null; });
  if (correct) {
    el.classList.add('correct');
    emoScore++;
    playSuccess();
    showFeedback('emoFeedback', '🎉 Ouiii !', true);
    confetti();
  } else {
    el.classList.add('wrong');
    playError();
    showFeedback('emoFeedback', '😅 Pas tout à fait...', false);
  }
  emoQ++;
  renderEmoDots();
  setTimeout(function() { renderEmoQuestion(); }, 1200);
}

function showEmoResult() {
  var robot = document.getElementById('emoRobot');
  var quest = document.getElementById('emoQuestion');
  var choices = document.getElementById('emoChoices');
  var score = document.getElementById('emoScore');
  if (!robot) return;
  robot.textContent = emoScore >= 3 ? '🤖🎉' : '🤖';
  quest.textContent = emoScore >= 3 ? 'Bravo champion !' : 'Continue à t\'entraîner !';
  choices.innerHTML = '';
  var stars = '';
  for (var i = 0; i < emoScore; i++) stars += '⭐';
  score.innerHTML = stars || '🌙';
  if (emoScore >= 3) { confetti(); playSuccess(); }
}

// =====================
// GAME 3 : BOUCLE
// =====================
var boucleTarget = 3;
var boucleSelected = null;
var boucleQ = 0;

var boucleQuestions = [
  { action: '👣', target: 3, question: 'Le robot avance 3 fois !' },
  { action: '💃', target: 4, question: 'Le robot danse 4 fois !' },
  { action: '⭐', target: 2, question: 'Le robot fait briller 2 étoiles !' },
  { action: '🔔', target: 5, question: 'Le robot sonne 5 fois !' },
];

function buildBoucleGame() {
  return '<span class="modal-emoji">🔁</span>' +
    '<div class="modal-title">Combien de fois ?</div>' +
    '<div class="progress-dots" id="boucDots"></div>' +
    '<div class="game-area">' +
      '<div id="boucQuestion" style="color:#ffd60a;font-family:Fredoka One;font-size:1.2rem;margin-bottom:8px;"></div>' +
      '<div class="loop-display" id="boucLoop"></div>' +
      '<div class="num-btns" id="numBtns"></div>' +
    '</div>' +
    '<button class="btn-go" onclick="checkBoucle()">✅ OK !</button>' +
    '<div id="boucFeedback" class="feedback"></div>';
}

function initBoucle() {
  boucleQ = 0; boucleSelected = null;
  renderBoucDots();
  renderBoucQuestion();
}

function renderBoucDots() {
  var el = document.getElementById('boucDots');
  if (!el) return;
  el.innerHTML = '';
  for (var i = 0; i < boucleQuestions.length; i++) {
    var d = document.createElement('div');
    d.className = 'dot' + (i < boucleQ ? ' done' : '');
    el.appendChild(d);
  }
}

function renderBoucQuestion() {
  if (boucleQ >= boucleQuestions.length) { boucleQ = 0; }
  var q = boucleQuestions[boucleQ];
  boucleTarget = q.target;
  boucleSelected = null;
  var qEl = document.getElementById('boucQuestion');
  var loop = document.getElementById('boucLoop');
  var btns = document.getElementById('numBtns');
  if (!qEl) return;
  qEl.textContent = q.question;

  // Show animation of action repeated
  loop.innerHTML = '<span class="loop-count">🔁 × ?</span> <span>' + q.action + '</span>';

  // Number buttons 1-6
  btns.innerHTML = '';
  for (var i = 1; i <= 6; i++) {
    (function(n) {
      var b = document.createElement('button');
      b.className = 'num-btn';
      b.textContent = n;
      b.onclick = function() {
        playClick();
        document.querySelectorAll('.num-btn').forEach(function(x) { x.classList.remove('selected'); });
        b.classList.add('selected');
        boucleSelected = n;
        // Animate loop
        var items = '';
        for (var j = 0; j < n; j++) items += '<span>' + q.action + '</span>';
        loop.innerHTML = '<span class="loop-count">🔁 × ' + n + '</span> ' + items;
      };
      btns.appendChild(b);
    })(i);
  }
  hideFeedback('boucFeedback');
}

function checkBoucle() {
  if (boucleSelected === null) return;
  playClick();
  if (boucleSelected === boucleTarget) {
    showFeedback('boucFeedback', '🎉 Parfait !', true);
    playSuccess(); confetti();
    boucleQ++;
    renderBoucDots();
    setTimeout(function() { renderBoucQuestion(); hideFeedback('boucFeedback'); }, 1400);
  } else {
    showFeedback('boucFeedback', '😅 Recompte bien !', false);
    playError();
  }
}

// =====================
// GAME 4 : RELIE LES BLOCS
// =====================
// Chaque question : on montre UN bloc de code (visuel),
// l'enfant doit le relier à son effet parmi 3 images/emojis.

var blocQ = 0;
var blocScore = 0;

var blocData = [
  {
    // Boucle infinie
    bloc: ['🔁','∞'],
    blocLabel: 'Pour toujours',
    blocColor: '#8338ec',
    effect: '♾️ ... ♾️ ... ♾️',
    effectLabel: 'Sans jamais s\'arrêter',
    distractors: [
      { effect: '1️⃣', label: 'Une seule fois' },
      { effect: '3️⃣', label: 'Trois fois' },
    ]
  },
  {
    // Boucle x3
    bloc: ['🔁','3'],
    blocLabel: 'Répéter 3 fois',
    blocColor: '#457b9d',
    effect: '👣👣👣',
    effectLabel: '3 fois exactement',
    distractors: [
      { effect: '♾️ ... ♾️', label: 'Sans jamais s\'arrêter' },
      { effect: '👣', label: 'Une seule fois' },
    ]
  },
  {
    // Condition SI
    bloc: ['❓','➡️'],
    blocLabel: 'Si ... alors',
    blocColor: '#e63946',
    effect: '🌧️ ➡️ ☂️',
    effectLabel: 'S\'il pleut, prendre un parapluie',
    distractors: [
      { effect: '👣👣👣', label: '3 fois exactement' },
      { effect: '♾️ ... ♾️', label: 'Sans jamais s\'arrêter' },
    ]
  },
  {
    // Variable = boîte
    bloc: ['📦','=','⭐'],
    blocLabel: 'Stocker une valeur',
    blocColor: '#f4a261',
    effect: '📦 garde ⭐',
    effectLabel: 'La boîte garde une valeur',
    distractors: [
      { effect: '1️⃣', label: 'Une seule fois' },
      { effect: '🌧️ ➡️ ☂️', label: 'S\'il pleut, parapluie' },
    ]
  },
  {
    // Séquence = ordre
    bloc: ['1️⃣','2️⃣','3️⃣'],
    blocLabel: 'Dans l\'ordre',
    blocColor: '#2a9d8f',
    effect: '⬆️ puis ➡️ puis ⬇️',
    effectLabel: 'Étape par étape, dans l\'ordre',
    distractors: [
      { effect: '📦 garde ⭐', label: 'La boîte garde une valeur' },
      { effect: '♾️ ... ♾️', label: 'Sans jamais s\'arrêter' },
    ]
  },
  {
    // Sinon
    bloc: ['❓','❌','➡️'],
    blocLabel: 'Sinon',
    blocColor: '#fb5607',
    effect: '☀️ ➡️ 😎',
    effectLabel: 'Sinon (s\'il fait beau), lunettes',
    distractors: [
      { effect: '📦 garde ⭐', label: 'La boîte garde une valeur' },
      { effect: '👣👣👣', label: '3 fois exactement' },
    ]
  },
];

function buildVariableGame() {
  return '<span class="modal-emoji">🧩</span>' +
    '<div class="modal-title">Relie les blocs !</div>' +
    '<div class="progress-dots" id="blocDots"></div>' +
    '<div class="game-area">' +
      '<div style="color:#c0c7ff;font-weight:700;font-size:0.85rem;margin-bottom:10px;">👆 Quel effet fait ce bloc ?</div>' +
      '<div id="blocBloc" style="display:flex;align-items:center;justify-content:center;gap:6px;background:rgba(0,0,0,0.3);border-radius:16px;padding:14px 10px;margin-bottom:14px;"></div>' +
      '<div id="blocChoices" style="display:flex;flex-direction:column;gap:10px;"></div>' +
    '</div>' +
    '<div id="blocFeedback" class="feedback"></div>';
}

function initVariable() {
  blocQ = 0; blocScore = 0;
  renderBlocDots();
  renderBlocQ();
}

function renderBlocDots() {
  var el = document.getElementById('blocDots');
  if (!el) return;
  el.innerHTML = '';
  for (var i = 0; i < blocData.length; i++) {
    var d = document.createElement('div');
    d.className = 'dot';
    d.style.background = i < blocQ ? '#2ed573' : (i === blocQ ? '#ffd60a' : 'rgba(255,255,255,0.15)');
    el.appendChild(d);
  }
}

function renderBlocQ() {
  if (blocQ >= blocData.length) { showBlocEnd(); return; }
  var q = blocData[blocQ];

  // Afficher le bloc
  var blocEl = document.getElementById('blocBloc');
  if (!blocEl) return;
  var blocHtml = '';
  q.bloc.forEach(function(part) {
    blocHtml += '<span style="font-size:2rem;background:' + q.blocColor + ';border-radius:10px;padding:6px 10px;margin:2px;">' + part + '</span>';
  });
  blocHtml += '<span style="font-family:Fredoka One;color:white;font-size:0.9rem;margin-left:8px;">' + q.blocLabel + '</span>';
  blocEl.innerHTML = blocHtml;

  // Préparer les 3 choix (mélangés)
  var options = [
    { effect: q.effect, label: q.effectLabel, correct: true },
    { effect: q.distractors[0].effect, label: q.distractors[0].label, correct: false },
    { effect: q.distractors[1].effect, label: q.distractors[1].label, correct: false },
  ];
  options.sort(function() { return Math.random() - 0.5; });

  var choicesEl = document.getElementById('blocChoices');
  choicesEl.innerHTML = '';
  options.forEach(function(opt) {
    var btn = document.createElement('button');
    btn.style.cssText = 'display:flex;align-items:center;gap:12px;background:rgba(255,255,255,0.07);border:3px solid rgba(255,255,255,0.15);border-radius:16px;padding:12px 16px;cursor:pointer;width:100%;transition:all 0.15s;';
    btn.innerHTML = '<span style="font-size:1.8rem;min-width:60px;text-align:center;">' + opt.effect + '</span>' +
      '<span style="font-family:Fredoka One;color:#e0e7ff;font-size:0.95rem;text-align:left;">' + opt.label + '</span>';
    (function(isCorrect, b) {
      b.onmouseover = function() { b.style.background = 'rgba(255,255,255,0.14)'; };
      b.onmouseout  = function() { b.style.background = isCorrect && b.classList.contains('chosen') ? '' : 'rgba(255,255,255,0.07)'; };
      b.onclick = function() {
        playClick();
        document.querySelectorAll('#blocChoices button').forEach(function(x) { x.onclick = null; x.onmouseover = null; });
        if (isCorrect) {
          b.style.background = 'rgba(46,213,115,0.25)';
          b.style.border = '3px solid #2ed573';
          blocScore++;
          playSuccess(); confetti();
          showFeedback('blocFeedback', '🎉 Exactement !', true);
        } else {
          b.style.background = 'rgba(230,57,70,0.2)';
          b.style.border = '3px solid #e63946';
          playError();
          showFeedback('blocFeedback', '😅 Pas tout à fait...', false);
          // Montrer la bonne réponse
          document.querySelectorAll('#blocChoices button').forEach(function(x, xi) {
            if (options[xi] && options[xi].correct) {
              x.style.background = 'rgba(46,213,115,0.15)';
              x.style.border = '3px solid #2ed573';
            }
          });
        }
        blocQ++;
        renderBlocDots();
        setTimeout(function() { renderBlocQ(); hideFeedback('blocFeedback'); }, 1500);
      };
    })(opt.correct, btn);
    choicesEl.appendChild(btn);
  });
  hideFeedback('blocFeedback');
}

function showBlocEnd() {
  var blocEl = document.getElementById('blocBloc');
  var choicesEl = document.getElementById('blocChoices');
  if (!blocEl) return;
  blocEl.innerHTML = '<span style="font-size:3rem">🤖🏆</span>';
  choicesEl.innerHTML = '<div style="font-family:Fredoka One;color:#ffd60a;font-size:1.3rem;text-align:center;">' + blocScore + ' / ' + blocData.length + ' ⭐</div>';
  confetti(); playSuccess();
}

// =====================
// GAME 5 : DEBUG
// =====================
var debugQ = 0;
var debugQuestions = [
  {
    good:  ['⬆️','⬆️','➡️','⭐'],
    buggy: ['⬆️','⬇️','➡️','⭐'],
    bugIdx: 1,
    hint: 'Un pas va dans le mauvais sens !'
  },
  {
    good:  ['➡️','➡️','⬆️','🏁'],
    buggy: ['➡️','⬅️','⬆️','🏁'],
    bugIdx: 1,
    hint: 'Le robot recule au lieu d\'avancer !'
  },
  {
    good:  ['⬇️','⬇️','➡️','⭐'],
    buggy: ['⬇️','⬇️','⬆️','⭐'],
    bugIdx: 2,
    hint: 'La direction n\'est pas bonne !'
  },
];

function buildDebugGame() {
  return '<span class="modal-emoji">🐛</span>' +
    '<div class="modal-title">Trouve l\'erreur !</div>' +
    '<div class="progress-dots" id="dbgDots"></div>' +
    '<div class="game-area">' +
      '<div style="color:#ffd60a;font-family:Fredoka One;font-size:1rem;margin-bottom:10px;" id="dbgHint"></div>' +
      '<div style="color:#c0c7ff;font-size:0.9rem;font-weight:700;margin-bottom:8px;">👆 Clique sur la mauvaise étape !</div>' +
      '<div class="code-sequence" id="dbgSeq"></div>' +
    '</div>' +
    '<div id="dbgFeedback" class="feedback"></div>';
}

function initDebug() {
  debugQ = 0;
  renderDbgDots();
  renderDebugQ();
}

function renderDbgDots() {
  var el = document.getElementById('dbgDots');
  if (!el) return;
  el.innerHTML = '';
  for (var i = 0; i < debugQuestions.length; i++) {
    var d = document.createElement('div');
    d.className = 'dot' + (i < debugQ ? ' done' : '');
    el.appendChild(d);
  }
}

function renderDebugQ() {
  if (debugQ >= debugQuestions.length) { showDbgEnd(); return; }
  var q = debugQuestions[debugQ];
  var hint = document.getElementById('dbgHint');
  var seq = document.getElementById('dbgSeq');
  if (!hint) return;
  hint.textContent = '💡 ' + q.hint;
  seq.innerHTML = '';
  q.buggy.forEach(function(step, i) {
    var d = document.createElement('div');
    d.className = 'code-step';
    d.textContent = step;
    (function(idx) {
      d.onclick = function() {
        playClick();
        if (idx === q.bugIdx) {
          d.classList.add('fixed');
          d.textContent = q.good[idx];
          playSuccess(); confetti();
          showFeedback('dbgFeedback', '🎉 Trouvé ! Tu es un super débogueur !', true);
          document.querySelectorAll('.code-step').forEach(function(x) { x.onclick = null; });
          debugQ++;
          renderDbgDots();
          setTimeout(function() { renderDebugQ(); hideFeedback('dbgFeedback'); }, 1500);
        } else {
          d.classList.add('buggy');
          playError();
          showFeedback('dbgFeedback', '😅 Ce n\'est pas ça... Cherche encore !', false);
          setTimeout(function() { d.classList.remove('buggy'); }, 600);
        }
      };
    })(i);
    seq.appendChild(d);
  });
  hideFeedback('dbgFeedback');
}

function showDbgEnd() {
  var hint = document.getElementById('dbgHint');
  var seq = document.getElementById('dbgSeq');
  if (!hint) return;
  hint.textContent = '🏆 Super débogueur !';
  seq.innerHTML = '<div style="font-size:3rem">🤖🎉</div>';
  confetti(); playSuccess();
}

// =====================
// GAME 6 : REPRODUIS LA MÉLODIE
// =====================
// On joue une mélodie au robot, l'enfant doit la reproduire
// dans le bon ordre en appuyant sur les bons instruments.

var MELODIES = [
  // Niveau 1 : 2 notes identiques
  { notes: [0, 0],        label: '🌟 Facile' },
  // Niveau 2 : 3 notes croissantes
  { notes: [0, 1, 2],     label: '⭐⭐' },
  // Niveau 3 : 3 notes avec répétition
  { notes: [1, 2, 1],     label: '⭐⭐' },
  // Niveau 4 : 4 notes
  { notes: [0, 2, 1, 3],  label: '⭐⭐⭐' },
  // Niveau 5 : 4 notes avec retour
  { notes: [2, 3, 2, 0],  label: '⭐⭐⭐' },
  // Niveau 6 : 5 notes
  { notes: [0, 1, 3, 2, 4], label: '🔥' },
  // Niveau 7 : 5 notes complexes
  { notes: [3, 1, 4, 0, 2], label: '🔥🔥' },
  // Niveau 8 : 6 notes
  { notes: [0, 2, 4, 3, 1, 5], label: '💀' },
];

var MUSIC_NOTES = [
  { emoji: '🔴', freq: 261, name: 'Do' },
  { emoji: '🟠', freq: 294, name: 'Ré' },
  { emoji: '🟡', freq: 329, name: 'Mi' },
  { emoji: '🟢', freq: 349, name: 'Fa' },
  { emoji: '🔵', freq: 392, name: 'Sol' },
  { emoji: '🟣', freq: 440, name: 'La' },
];

var melLevel = 0;
var melPlayerSeq = [];
var melIsPlaying = false;
var melListened = false;

function buildMusiqueGame() {
  return '<span class="modal-emoji">🎵</span>' +
    '<div class="modal-title">Reproduis la mélodie !</div>' +
    '<div class="progress-dots" id="melDots"></div>' +
    '<div class="game-area">' +
      '<div id="melLevelLabel" style="font-family:Fredoka One;color:#ffd60a;font-size:1rem;margin-bottom:6px;"></div>' +
      '<div id="melRobot" style="font-size:2.8rem;margin-bottom:6px;">🤖🎵</div>' +
      '<div id="melTarget" style="display:flex;gap:6px;justify-content:center;flex-wrap:wrap;min-height:52px;background:rgba(0,0,0,0.25);border-radius:14px;padding:10px;margin-bottom:10px;"></div>' +
      '<button class="btn-go" style="margin-bottom:12px;" onclick="listenMelody()">👂 Écouter !</button>' +
      '<div style="display:flex;gap:8px;justify-content:center;flex-wrap:wrap;" id="melBtns"></div>' +
      '<div id="melPlayerDisplay" style="display:flex;gap:6px;justify-content:center;flex-wrap:wrap;min-height:52px;background:rgba(255,255,255,0.05);border-radius:14px;padding:10px;margin-top:10px;border:2px dashed rgba(255,255,255,0.15);"></div>' +
    '</div>' +
    '<button class="btn-go" onclick="checkMelody()">✅ Valider !</button>' +
    '<button class="btn-go" style="background:rgba(255,255,255,0.1);color:white;box-shadow:none;" onclick="clearMelPlayer()">🗑️</button>' +
    '<div style="display:flex;gap:8px;justify-content:center;margin-top:6px;">' +
      '<button class="btn-go" style="padding:8px 16px;font-size:0.9rem;background:#2a2a6a;color:white;box-shadow:none;" onclick="melPrevLevel()">◀</button>' +
      '<button class="btn-go" style="padding:8px 16px;font-size:0.9rem;background:#2a2a6a;color:white;box-shadow:none;" onclick="melNextLevel()">▶</button>' +
    '</div>' +
    '<div id="melFeedback" class="feedback"></div>';
}

function initMusique() {
  melLevel = 0; melPlayerSeq = []; melIsPlaying = false; melListened = false;
  renderMelDots();
  renderMelLevel();
}

function renderMelDots() {
  var el = document.getElementById('melDots');
  if (!el) return;
  el.innerHTML = '';
  for (var i = 0; i < MELODIES.length; i++) {
    var d = document.createElement('div');
    d.className = 'dot';
    d.style.background = i < melLevel ? '#2ed573' : (i === melLevel ? '#ffd60a' : 'rgba(255,255,255,0.15)');
    d.style.cursor = 'pointer';
    (function(idx) { d.onclick = function() { melLevel = idx; melPlayerSeq = []; renderMelDots(); renderMelLevel(); }; })(i);
    el.appendChild(d);
  }
}

function renderMelLevel() {
  var lv = MELODIES[melLevel];
  var label = document.getElementById('melLevelLabel');
  var targetEl = document.getElementById('melTarget');
  var btnsEl = document.getElementById('melBtns');
  var playerEl = document.getElementById('melPlayerDisplay');
  if (!label) return;

  label.textContent = lv.label + '  — ' + lv.notes.length + ' notes';
  melListened = false;
  melPlayerSeq = [];

  // Target zone : points d\'interrogation (révélés après écoute)
  targetEl.innerHTML = '';
  lv.notes.forEach(function() {
    var d = document.createElement('div');
    d.className = 'seq-item';
    d.style.background = '#2a2a6a';
    d.style.opacity = '0.6';
    d.textContent = '❓';
    targetEl.appendChild(d);
  });

  // Player input zone vide
  playerEl.innerHTML = '';

  // Boutons des notes (seulement les notes utilisées dans ce niveau + 1-2 leurres)
  var usedIdx = [];
  lv.notes.forEach(function(n) { if (usedIdx.indexOf(n) === -1) usedIdx.push(n); });
  // Ajouter 1-2 leurres selon niveau
  var allIdx = [0,1,2,3,4,5];
  var lures = allIdx.filter(function(i) { return usedIdx.indexOf(i) === -1; });
  lures.sort(function() { return Math.random()-0.5; });
  var numLures = melLevel < 3 ? 0 : (melLevel < 6 ? 1 : 2);
  var showIdx = usedIdx.concat(lures.slice(0, numLures));
  showIdx.sort(function() { return Math.random()-0.5; });

  btnsEl.innerHTML = '';
  showIdx.forEach(function(ni) {
    var note = MUSIC_NOTES[ni];
    var b = document.createElement('button');
    b.className = 'arrow-btn';
    b.style.cssText = 'width:56px;height:56px;font-size:1.8rem;background:#1e2a5e;border-color:rgba(255,255,255,0.2);';
    b.textContent = note.emoji;
    b.setAttribute('data-ni', ni);
    b.onclick = function() {
      if (!melListened) {
        showFeedback('melFeedback', '👂 Écoute d\'abord la mélodie !', false);
        return;
      }
      if (melIsPlaying) return;
      playNote(note.freq);
      melPlayerSeq.push(ni);
      renderMelPlayerDisplay();
      // Flash du bouton
      b.style.background = '#3a3a9e';
      setTimeout(function() { b.style.background = '#1e2a5e'; }, 180);
    };
    btnsEl.appendChild(b);
  });

  hideFeedback('melFeedback');
}

function listenMelody() {
  if (melIsPlaying) return;
  melIsPlaying = true;
  playClick();
  var lv = MELODIES[melLevel];
  var targetEl = document.getElementById('melTarget');
  var robot = document.getElementById('melRobot');

  // Vider player au re-écoute
  melPlayerSeq = [];
  renderMelPlayerDisplay();
  hideFeedback('melFeedback');

  // Animer le robot
  robot.textContent = '🤖🎶';

  // Jouer note par note avec animation de la cible
  lv.notes.forEach(function(ni, i) {
    setTimeout(function() {
      playNote(MUSIC_NOTES[ni].freq);
      // Allumer la case cible
      var cells = targetEl.querySelectorAll('.seq-item');
      if (cells[i]) {
        cells[i].textContent = MUSIC_NOTES[ni].emoji;
        cells[i].style.background = '#3730a3';
        cells[i].style.opacity = '1';
        cells[i].style.transform = 'scale(1.2)';
        setTimeout(function() {
          cells[i].style.transform = 'scale(1)';
          // Remettre en point d\'interrogation si pas encore validé
          setTimeout(function() {
            cells[i].textContent = '❓';
            cells[i].style.background = '#2a2a6a';
            cells[i].style.opacity = '0.6';
          }, 300);
        }, 300);
      }
    }, i * 500);
  });

  setTimeout(function() {
    melIsPlaying = false;
    melListened = true;
    robot.textContent = '🤖🎵';
  }, lv.notes.length * 500 + 400);
}

function renderMelPlayerDisplay() {
  var el = document.getElementById('melPlayerDisplay');
  if (!el) return;
  el.innerHTML = '';
  melPlayerSeq.forEach(function(ni) {
    var d = document.createElement('div');
    d.className = 'seq-item';
    d.style.background = '#1a6a3a';
    d.textContent = MUSIC_NOTES[ni].emoji;
    el.appendChild(d);
  });
}

function clearMelPlayer() {
  playClick();
  melPlayerSeq = [];
  renderMelPlayerDisplay();
  hideFeedback('melFeedback');
}

function checkMelody() {
  var lv = MELODIES[melLevel];
  if (!melListened) { showFeedback('melFeedback', '👂 Écoute d\'abord !', false); return; }
  if (melPlayerSeq.length !== lv.notes.length) {
    showFeedback('melFeedback', '🎵 Il manque des notes !', false); playError(); return;
  }
  var ok = true;
  for (var i = 0; i < lv.notes.length; i++) {
    if (melPlayerSeq[i] !== lv.notes[i]) { ok = false; break; }
  }
  if (ok) {
    showFeedback('melFeedback', '🎉 Parfait ! Même mélodie !', true);
    playSuccess(); confetti();
    // Révéler la target en vert
    var targetEl = document.getElementById('melTarget');
    var cells = targetEl.querySelectorAll('.seq-item');
    lv.notes.forEach(function(ni, i) {
      if (cells[i]) { cells[i].textContent = MUSIC_NOTES[ni].emoji; cells[i].style.background = '#1a6a3a'; cells[i].style.opacity = '1'; }
    });
    setTimeout(function() {
      if (melLevel < MELODIES.length - 1) { melLevel++; melPlayerSeq = []; renderMelDots(); renderMelLevel(); hideFeedback('melFeedback'); }
      else { showFeedback('melFeedback', '🏆 Tu es un génie de la musique !', true); confetti(); }
    }, 1800);
  } else {
    showFeedback('melFeedback', '😅 Pas tout à fait... Écoute encore !', false);
    playError();
    clearMelPlayer();
  }
}

function melNextLevel() { playClick(); if (melLevel < MELODIES.length-1) { melLevel++; melPlayerSeq=[]; renderMelDots(); renderMelLevel(); } }
function melPrevLevel() { playClick(); if (melLevel > 0) { melLevel--; melPlayerSeq=[]; renderMelDots(); renderMelLevel(); } }

// =====================
// HELPERS
// =====================
function showFeedback(id, msg, good) {
  var el = document.getElementById(id);
  if (!el) return;
  el.textContent = msg;
  el.className = 'feedback ' + (good ? 'good' : 'bad');
}
function hideFeedback(id) {
  var el = document.getElementById(id);
  if (!el) return;
  el.className = 'feedback';
}
</script>
</body>
</html>
