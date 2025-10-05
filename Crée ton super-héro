<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Créateur de Super-Héros</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Bangers&display=swap');

  body {
    font-family: 'Bangers', cursive;
    background: radial-gradient(circle at center, #111 40%, #000);
    color: #fff;
    text-align: center;
    margin: 0;
    padding: 20px;
  }

  h1 {
    color: #ffeb3b;
    text-shadow: 3px 3px red;
    font-size: clamp(28px, 6vw, 44px);
    margin-bottom: 10px;
  }

  .creator-box {
    background: #222;
    border: 4px solid yellow;
    border-radius: 15px;
    box-shadow: 0 0 20px red;
    padding: 25px;
    max-width: 400px;
    margin: auto;
  }

  select, input {
    font-family: 'Bangers', cursive;
    width: 90%;
    font-size: 18px;
    margin: 8px 0;
    padding: 10px;
    border-radius: 8px;
    border: none;
    text-align: center;
  }

  button {
    background: #ff4444;
    color: white;
    border: none;
    padding: 12px 20px;
    border-radius: 10px;
    font-size: 20px;
    cursor: pointer;
    transition: 0.3s;
    width: 90%;
  }
  button:hover { background: #ff6666; transform: scale(1.05); }

  .hero-card {
    display: none;
    margin-top: 20px;
    background: #000;
    border: 3px solid #ffeb3b;
    padding: 15px;
    border-radius: 10px;
    box-shadow: 0 0 15px #ffeb3b;
  }

  .hero-emoji {
    font-size: 50px;
    margin-bottom: 10px;
  }

  .hero-name {
    font-size: 28px;
    color: #ffeb3b;
    text-shadow: 2px 2px red;
  }

  .hero-line {
    margin: 8px 0;
    font-size: 18px;
  }

  .devise {
    font-style: italic;
    color: #00e5ff;
  }
</style>
</head>
<body>

<h1>🦸 Crée ton Super-Héros 🦸</h1>

<div class="creator-box">
  <input type="text" id="heroName" placeholder="Nom de ton héros...">
  
  <select id="heroPower">
    <option value="">-- Choisis un pouvoir --</option>
    <option>Contrôle du feu 🔥</option>
    <option>Super vitesse ⚡</option>
    <option>Télépathie 🧠</option>
    <option>Force surhumaine 💪</option>
    <option>Invisibilité 👻</option>
    <option>Technologie avancée 🤖</option>
    <option>Maîtrise du temps ⏳</option>
    <option>Énergie cosmique 🌌</option>
  </select>
  
  <select id="heroOrigin">
    <option value="">-- Choisis une origine --</option>
    <option>New York 🇺🇸</option>
    <option>Wakanda 🌍</option>
    <option>Asgard 🌩️</option>
    <option>Gotham City 🌃</option>
    <option>Tokyo 🇯🇵</option>
    <option>Krypton 💫</option>
    <option>Atlantis 🌊</option>
  </select>

  <select id="heroEmoji">
    <option value="">-- Choisis un avatar --</option>
    <option>🕷️</option>
    <option>🦇</option>
    <option>🦸</option>
    <option>🦹</option>
    <option>🤖</option>
    <option>🐆</option>
    <option>⚡</option>
    <option>🔥</option>
    <option>💀</option>
  </select>

  <input type="text" id="heroMotto" placeholder="Devise héroïque...">

  <button onclick="generateHero()">✨ Créer mon héros</button>
  <button onclick="generateRandomHero()">🎲 Générer aléatoirement</button>
</div>

<div class="hero-card" id="heroCard">
  <div class="hero-emoji" id="displayEmoji">🦸</div>
  <div class="hero-name" id="displayName">Nom du héros</div>
  <div class="hero-line" id="displayPower"></div>
  <div class="hero-line" id="displayOrigin"></div>
  <div class="hero-line devise" id="displayMotto"></div>
</div>

<script>
const randomNames = [
  "Night Volt", "Iron Claw", "Star Pulse", "Shadow Nova",
  "Crimson Bolt", "Aqua Phantom", "Mega Spark", "Phantom Gear",
  "Lunar Hawk", "Thunder Fist", "Echo Storm", "Inferno Blade"
];

const randomPowers = [
  "Contrôle du feu 🔥", "Téléportation 💫", "Super vitesse ⚡",
  "Vision laser 👁️", "Invisibilité 👻", "Télépathie 🧠",
  "Force surhumaine 💪", "Technologie avancée 🤖", "Énergie cosmique 🌌"
];

const randomOrigins = [
  "New York 🇺🇸", "Wakanda 🌍", "Asgard 🌩️",
  "Gotham City 🌃", "Tokyo 🇯🇵", "Krypton 💫",
  "Atlantis 🌊", "Metropolis 🏙️", "Mars 🪐"
];

const randomMottos = [
  "La justice avant tout !", 
  "Le pouvoir, c’est la responsabilité.",
  "Je ne recule jamais.",
  "Toujours vers la lumière !",
  "Rien n’est impossible pour un héros.",
  "Mon feu brûle pour la justice.",
  "L’ombre protège les innocents.",
  "Chaque coup compte !"
];

const randomEmojis = ["🦸","🦹","🕷️","🤖","⚡","🔥","🐆","💀","🦇"];

function getRandom(arr) {
  return arr[Math.floor(Math.random() * arr.length)];
}

function generateHero() {
  const name = document.getElementById('heroName').value.trim() || "Héros mystère";
  const power = document.getElementById('heroPower').value || "Pouvoir inconnu";
  const origin = document.getElementById('heroOrigin').value || "Origine secrète";
  const emoji = document.getElementById('heroEmoji').value || "🦸";
  const motto = document.getElementById('heroMotto').value.trim() || "La justice triomphe toujours !";

  displayHero(name, power, origin, emoji, motto);
}

function generateRandomHero() {
  const name = getRandom(randomNames);
  const power = getRandom(randomPowers);
  const origin = getRandom(randomOrigins);
  const emoji = getRandom(randomEmojis);
  const motto = getRandom(randomMottos);

  displayHero(name, power, origin, emoji, motto);
}

function displayHero(name, power, origin, emoji, motto) {
  document.getElementById('displayEmoji').innerText = emoji;
  document.getElementById('displayName').innerText = name;
  document.getElementById('displayPower').innerText = "Pouvoir : " + power;
  document.getElementById('displayOrigin').innerText = "Origine : " + origin;
  document.getElementById('displayMotto').innerText = `"${motto}"`;

  const card = document.getElementById('heroCard');
  card.style.display = 'block';
  card.classList.add("pop");
  setTimeout(() => card.classList.remove("pop"), 400);
}
</script>

</body>
</html>
