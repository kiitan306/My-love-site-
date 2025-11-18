# My-love-site-
My spaghetti 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Love</title>
<style>
  body {
    background-color: pink;
    font-family: Arial, sans-serif;
    text-align: center;
    padding: 50px;
    position: relative;
    overflow: hidden;
  }
  .corner-img {
    width: 60px;
    position: absolute;
  }
  #top-left { top: 10px; left: 10px; }
  #top-right { top: 10px; right: 10px; }
  #bottom-left { bottom: 10px; left: 10px; }
  #bottom-right { bottom: 10px; right: 10px; }
  button {
    margin: 10px;
    padding: 10px 20px;
    font-size: 16px;
    cursor: pointer;
  }
  #balloons {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    pointer-events: none;
    overflow: hidden;
  }
  .balloon {
    position: absolute;
    font-size: 30px;
    animation: floatUp linear forwards;
  }
  .heart {
    position: absolute;
    font-size: 25px;
    animation: floatUp linear forwards;
  }
  @keyframes floatUp {
    0% { transform: translateY(100vh) rotate(0deg); opacity: 1; }
    100% { transform: translateY(-50px) rotate(360deg); opacity: 0; }
  }
</style>
</head>
<body>

<!-- Baby dolls in corners -->
<img id="top-left" class="corner-img" src="https://i.imgur.com/1XK7R6v.png" alt="baby doll">
<img id="top-right" class="corner-img" src="https://i.imgur.com/1XK7R6v.png" alt="baby doll">
<img id="bottom-left" class="corner-img" src="https://i.imgur.com/1XK7R6v.png" alt="baby doll">
<img id="bottom-right" class="corner-img" src="https://i.imgur.com/1XK7R6v.png" alt="baby doll">

<h1>I'm sorry 😔❤️</h1>
<p>I love and miss you so much 😔❤️</p>

<!-- Short love note -->
<p>You’re my happiness, my peace, my heart. I cherish every moment with you. 💖</p>

<!-- Yes / No buttons -->
<div>
  <button id="yesBtn">Yes <img src="https://i.imgur.com/6LZ7Lvg.png" alt="teddy" style="width:24px; vertical-align: middle;"> pls say yes</button>
  <button id="noBtn">No</button>
</div>

<!-- Balloon container -->
<div id="balloons"></div>

<script>
const emojis = ["🎈","❤️","🎉","💖","💞","✨"];
const hearts = ["❤️","💖","💘","💞","💗"];

// Create a single balloon or heart
function createElement(isHeart=false) {
  const container = document.getElementById('balloons');
  const el = document.createElement('div');
  el.textContent = isHeart ? hearts[Math.floor(Math.random()*hearts.length)] : emojis[Math.floor(Math.random()*emojis.length)];
  el.className = isHeart ? "heart" : "balloon";
  el.style.left = Math.random() * window.innerWidth + 'px';
  el.style.fontSize = (20 + Math.random()*40) + 'px';
  el.style.color = `hsl(${Math.random()*360}, 80%, 60%)`;
  container.appendChild(el);
  setTimeout(() => el.remove(), 7000);
}

// Continuous balloons for No button
let balloonInterval;
function startBalloons(message) {
  if (balloonInterval) clearInterval(balloonInterval);
  balloonInterval = setInterval(() => createElement(false), 300);
  setTimeout(() => alert(message), 500);
}

// Heart explosion for Yes button
function heartExplosion(message) {
  for(let i=0; i<80; i++){
    setTimeout(() => createElement(true), i*50);
  }
  setTimeout(() => alert(message), 500);
}

document.getElementById('yesBtn').onclick = () => heartExplosion("Yay! Thank you ❤️");
document.getElementById('noBtn').onclick = () => startBalloons("I’ll wait… I’m patient 😌");
</script>

</body>
</html>
