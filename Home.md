
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Feliz cumpleaños Leydy 💖</title>

<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Pacifico&family=Quicksand:wght@400;600;700&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  background: radial-gradient(circle at center, #351044, #100018 70%);
  color: white;
  font-family: 'Quicksand', sans-serif;
  overflow-x: hidden;
  text-align: center;
}

#fireworks {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 0;
}

.stars {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 1;
}

.star {
  position: absolute;
  color: #ffd700;
  animation: twinkle 2s infinite alternate;
}

@keyframes twinkle {
  from { opacity: .2; transform: scale(.7); }
  to { opacity: 1; transform: scale(1.3); }
}

.scene {
  position: relative;
  z-index: 2;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 35px 15px;
}

.subtitle {
  font-size: 14px;
  letter-spacing: 5px;
  color: #ffd6ed;
  animation: appear 1.5s ease;
}

h1 {
  font-family: 'Pacifico', cursive;
  font-size: clamp(30px, 7vw, 65px);
  background: linear-gradient(90deg, #ffd700, #ff72b6, #d5a2ff, #ffd700);
  background-size: 300%;
  -webkit-background-clip: text;
  color: transparent;
  animation: shine 4s linear infinite;
  filter: drop-shadow(0 0 15px #ff72b6);
}

.name {
  font-family: 'Dancing Script', cursive;
  font-size: clamp(65px, 13vw, 115px);
  color: #ff9bd0;
  text-shadow: 0 0 15px #ff4da6, 0 0 40px #c026d3;
  animation: appear 2s ease;
}

@keyframes shine {
  to { background-position: 300%; }
}

@keyframes appear {
  from { opacity: 0; transform: translateY(25px); }
  to { opacity: 1; transform: translateY(0); }
}

/* PASTEL */

.cake-area {
  margin-top: 35px;
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  50% { transform: translateY(-12px); }
}

.candles {
  display: flex;
  justify-content: center;
  gap: 20px;
  align-items: end;
  height: 65px;
}

.candle {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.flame {
  width: 14px;
  height: 22px;
  background: radial-gradient(#fff, #ffd700 45%, #ff6800);
  border-radius: 50% 50% 35% 35%;
  box-shadow: 0 0 15px #ffb700;
  animation: flicker .5s infinite alternate;
}

@keyframes flicker {
  to { transform: rotate(8deg) scale(.8, 1.2); }
}

.candle-body {
  width: 12px;
  height: 30px;
  border-radius: 4px;
  background: linear-gradient(#ff8ecb, #a855f7);
}

.cake {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.tier {
  display: flex;
  justify-content: center;
  align-items: center;
  border: 3px solid #ffffff55;
  border-radius: 10px;
  box-shadow: 0 0 25px #ff72b6;
  font-size: 20px;
}

.tier1 {
  width: 110px;
  height: 48px;
  background: linear-gradient(135deg, #ff72b6, #9b5de5);
}

.tier2 {
  width: 165px;
  height: 55px;
  background: linear-gradient(135deg, #38bdf8, #6366f1);
  margin-top: -2px;
}

.tier3 {
  width: 220px;
  height: 62px;
  background: linear-gradient(135deg, #34d399, #059669);
  margin-top: -2px;
}

.tier4 {
  width: 270px;
  height: 70px;
  background: linear-gradient(135deg, #ffd700, #ff8c00);
  margin-top: -2px;
}

.plate {
  width: 300px;
  height: 15px;
  background: linear-gradient(90deg, #b8860b, white, #b8860b);
  border-radius: 50%;
}

.message {
  margin: 25px 0;
  max-width: 500px;
  line-height: 1.8;
  color: #ffe0f0;
  font-size: 16px;
}

.buttons {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 12px;
  margin-top: 10px;
}

button {
  border: 1px solid #ffffff66;
  padding: 14px 22px;
  border-radius: 30px;
  background: linear-gradient(135deg, #ff4da6, #9333ea);
  color: white;
  font-family: inherit;
  font-size: 14px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 0 18px #ff4da688;
  transition: .3s;
  touch-action: manipulation;
}

button:active {
  transform: scale(.92);
}

button:hover {
  box-shadow: 0 0 30px #ff4da6;
  transform: translateY(-3px);
}

/* REGALO */

.gift {
  font-size: 75px;
  cursor: pointer;
  margin-top: 25px;
  animation: giftMove 1.5s infinite;
  user-select: none;
}

@keyframes giftMove {
  50% { transform: rotate(8deg) scale(1.12); }
}

.gift-text {
  color: #ffd6ed;
  font-size: 13px;
  margin-top: 5px;
}

.modal {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 10;
  background: #100018ed;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.letter {
  background: linear-gradient(145deg, #571b61, #251039);
  border: 1px solid #ff9bd0;
  border-radius: 25px;
  padding: 35px 25px;
  max-width: 430px;
  width: 100%;
  box-shadow: 0 0 45px #ff4da688;
  animation: appear .6s ease;
}

.letter h2 {
  font-family: 'Dancing Script', cursive;
  color: #ff9bd0;
  font-size: 38px;
  margin-bottom: 15px;
}

.letter p {
  line-height: 1.8;
  color: #ffe5f2;
}

.letter button {
  margin-top: 20px;
}

.heart {
  position: fixed;
  pointer-events: none;
  z-index: 8;
  animation: heartUp 1.5s forwards;
}

@keyframes heartUp {
  to {
    transform: translateY(-130px) rotate(30deg) scale(1.8);
    opacity: 0;
  }
}

footer {
  margin-top: 25px;
  font-size: 12px;
  color: #e8b5e1;
}
</style>
</head>

<body>

<canvas id="fireworks"></canvas>
<div class="stars" id="stars"></div>

<main class="scene">

  <div class="subtitle">✨ HOY ES UN DÍA ESPECIAL ✨</div>

  <h1>¡Feliz cumpleaños!</h1>

  <div class="name">Leydy 💖</div>

  <p class="message">
    Hoy el universo celebra la hermosa persona que eres.
    Que tu vida esté llena de alegría, amor, sonrisas
    y momentos inolvidables. 🌹
  </p>

  <div class="cake-area">

    <div class="candles" id="candles">

      <div class="candle">
        <div class="flame"></div>
        <div class="candle-body"></div>
      </div>

      <div class="candle">
        <div class="flame"></div>
        <div class="candle-body"></div>
      </div>

      <div class="candle">
        <div class="flame"></div>
        <div class="candle-body"></div>
      </div>

      <div class="candle">
        <div class="flame"></div>
        <div class="candle-body"></div>
      </div>

      <div class="candle">
        <div class="flame"></div>
        <div class="candle-body"></div>
      </div>

    </div>

    <div class="cake">
      <div class="tier tier1">💜</div>
      <div class="tier tier2">💙</div>
      <div class="tier tier3">💚</div>
      <div class="tier tier4">🌟</div>
    </div>

    <div class="plate"></div>

  </div>

  <div class="buttons">
    <button onclick="blowCandles()">🕯️ Apagar velitas</button>
    <button onclick="celebrate()">🎆 ¡Celebrar!</button>
  </div>

  <div class="gift" onclick="openGift()">🎁</div>
  <div class="gift-text">Toca el regalo para descubrir tu sorpresa 💌</div>

  <footer>Hecho con mucho cariño para Leydy ❤️</footer>

</main>

<!-- CARTA SORPRESA -->

<div class="modal" id="modal">
  <div class="letter">
    <h2>💌 Para ti, Leydy</h2>

    <p>
      En este día tan especial quiero desearte lo mejor del mundo.
      Que nunca te falten motivos para sonreír, fuerzas para cumplir
      tus sueños y personas que hagan bonito tu camino.
      <br><br>
      Que cada nuevo año de vida te regale nuevas oportunidades,
      momentos maravillosos y mucha felicidad.
      <br><br>
      ¡Nunca dejes de brillar! ✨
      <br><br>
      <strong>¡Feliz cumpleaños, Leydy! 🎂❤️</strong>
    </p>

    <button onclick="closeGift()">Cerrar 💖</button>
  </div>
</div>

<script>

// ESTRELLAS
const stars = document.getElementById("stars");

for(let i = 0; i < 45; i++) {
  const star = document.createElement("div");
  star.className = "star";
  star.textContent = ["✦","✨","⭐","💫"][Math.floor(Math.random()*4)];
  star.style.left = Math.random()*100 + "vw";
  star.style.top = Math.random()*100 + "vh";
  star.style.fontSize = (10+Math.random()*20)+"px";
  star.style.animationDelay = Math.random()*3+"s";
  stars.appendChild(star);
}

// VELAS
let candlesOff = false;

function blowCandles() {
  const flames = document.querySelectorAll(".flame");

  candlesOff = !candlesOff;

  flames.forEach(flame => {
    flame.style.visibility = candlesOff ? "hidden" : "visible";
  });

  if(candlesOff) {
    alert("¡Pide un deseo, Leydy! 💖✨");
    celebrate();
  }
}

// REGALO
function openGift() {
  document.getElementById("modal").style.display = "flex";
  celebrate();
}

function closeGift() {
  document.getElementById("modal").style.display = "none";
}

// FUEGOS ARTIFICIALES
const canvas = document.getElementById("fireworks");
const ctx = canvas.getContext("2d");

let particles = [];

function resize() {
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  canvas.width = window.innerWidth*dpr;
  canvas.height = window.innerHeight*dpr;
  ctx.setTransform(dpr,0,0,dpr,0,0);
}

resize();
window.addEventListener("resize",resize);

function explode(x,y) {
  const colors = ["#ff4da6","#ffd700","#a855f7","#38bdf8","#34d399"];

  for(let i=0;i<90;i++) {
    const angle = Math.random()*Math.PI*2;
    const speed = 1+Math.random()*5;

    particles.push({
      x,y,
      vx:Math.cos(angle)*speed,
      vy:Math.sin(angle)*speed,
      life:1,
      color:colors[Math.floor(Math.random()*colors.length)]
    });
  }
}

function animate() {
  ctx.fillStyle="rgba(16,0,24,0.20)";
  ctx.fillRect(0,0,window.innerWidth,window.innerHeight);

  particles.forEach((p,i)=>{
    p.x+=p.vx;
    p.y+=p.vy;
    p.vy+=0.035;
    p.vx*=0.985;
    p.life-=0.014;

    ctx.globalAlpha=Math.max(0,p.life);
    ctx.fillStyle=p.color;
    ctx.shadowBlur=12;
    ctx.shadowColor=p.color;
    ctx.beginPath();
    ctx.arc(p.x,p.y,3,0,Math.PI*2);
    ctx.fill();

    if(p.life<=0) particles.splice(i,1);
  });

  ctx.globalAlpha=1;
  ctx.shadowBlur=0;

  requestAnimationFrame(animate);
}

animate();

function celebrate() {
  for(let i=0;i<5;i++) {
    setTimeout(()=>{
      explode(
        50+Math.random()*(window.innerWidth-100),
        50+Math.random()*(window.innerHeight*0.6)
      );
    },i*300);
  }
}

// INTERACCIÓN TÁCTIL
document.addEventListener("pointerdown",function(e) {

  if(e.target.closest("button") || e.target.closest(".gift") ||
     e.target.closest(".letter")) return;

  const heart = document.createElement("div");
  heart.className="heart";
  heart.textContent=["💖","💕","✨","❤️","🌸"][Math.floor(Math.random()*5)];

  heart.style.left=e.clientX+"px";
  heart.style.top=e.clientY+"px";
  heart.style.fontSize="25px";

  document.body.appendChild(heart);

  setTimeout(()=>heart.remove(),1500);
});

// FUEGOS AUTOMÁTICOS
setInterval(()=>{
  if(Math.random()>0.4) {
    explode(
      50+Math.random()*(window.innerWidth-100),
      50+Math.random()*(window.innerHeight*0.55)
    );
  }
},1800);

</script>

</body>
</html>

