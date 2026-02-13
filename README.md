<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Will You Be My Valentine?</title>

<style>
body{
  margin:0;
  font-family:'Poppins',Arial,sans-serif;
  background: radial-gradient(circle at top,#ffd1e8,#ff6fb1,#ff2f92);
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
  overflow:hidden;
}

/* Floating hearts */
.heart{
  position:fixed;
  bottom:-30px;
  font-size:24px;
  animation:floatUp linear infinite;
  opacity:.9;
  filter:drop-shadow(0 0 6px rgba(255,0,150,.7));
}
@keyframes floatUp{
  from{transform:translateY(0);}
  to{transform:translateY(-120vh);}
}

/* Card */
.container{
  text-align:center;
  background:linear-gradient(135deg,rgba(255,255,255,.4),rgba(255,255,255,.15));
  backdrop-filter:blur(15px);
  padding:36px;
  border-radius:30px;
  border:2px solid rgba(255,255,255,.5);
  box-shadow:0 0 40px rgba(255,0,150,.6);
  width:330px;
  z-index:2;
  animation:pop .7s ease;
}
@keyframes pop{
  from{transform:scale(.7);opacity:0;}
  to{transform:scale(1);opacity:1;}
}

h1{
  color:#ff0066;
  margin-bottom:12px;
  text-shadow:0 0 10px rgba(255,0,150,.6);
}

.heartsRow{
  font-size:28px;
  margin-bottom:15px;
}

button{
  font-size:18px;
  padding:12px 28px;
  margin:10px;
  border:none;
  border-radius:18px;
  cursor:pointer;
  transition:.25s;
}

#yesBtn{
  background:linear-gradient(135deg,#ff4da6,#ff0066);
  color:white;
  box-shadow:0 0 15px rgba(255,0,150,.8);
}

#noBtn{
  background:linear-gradient(135deg,#888,#444);
  color:white;
  position:relative;
}

#musicBtn{
  background:linear-gradient(135deg,#ffb3d9,#ff4da6);
  color:white;
  font-size:14px;
  margin-top:15px;
}

button:hover{
  transform:scale(1.15);
}

/* Heart explosion */
.boom{
  position:fixed;
  font-size:30px;
  animation:explode 1s forwards;
  pointer-events:none;
}
@keyframes explode{
  from{transform:scale(1);opacity:1;}
  to{transform:scale(2) translate(var(--x),var(--y));opacity:0;}
}
</style>
</head>

<body>

<!-- Cupid music -->
<audio id="bgMusic" autoplay loop>
  <source src="https://www.dropbox.com/scl/fi/0knhtf1x5opqzgj6v6b6b/cupid.mp3?raw=1" type="audio/mpeg">
</audio>

<div class="container">
  <div class="heartsRow">💖 💕 💗 💘 💝 💞 💓 💜 💟</div>
  <h1 id="text">Will you be my Valentine? 💕</h1>

  <div id="buttons">
    <button id="yesBtn" onclick="yesClick()">Yes 💘</button>
    <button id="noBtn" onmouseover="moveNo()">No 💔</button>
  </div>

  <button id="musicBtn" onclick="toggleMusic()">🔊 Music ON</button>
</div>

<script>
/* YES click */
function yesClick(){
  document.getElementById("text").innerHTML=
  "You just made my whole day brighter 💖✨";
  document.getElementById("buttons").innerHTML="";
  heartExplosion();
}

/* NO button runs */
function moveNo(){
  const btn=document.getElementById("noBtn");
  const x=Math.random()*200-100;
  const y=Math.random()*200-100;
  btn.style.transform=`translate(${x}px,${y}px)`;
}

/* Floating hearts */
function createHeart(){
  const hearts=["💖","💕","💗","💘","💝","💞","💓","💜","💟","❤️","🩷"];
  const heart=document.createElement("div");
  heart.className="heart";
  heart.innerHTML=hearts[Math.floor(Math.random()*hearts.length)];
  heart.style.left=Math.random()*100+"vw";
  heart.style.animationDuration=(2+Math.random()*4)+"s";
  document.body.appendChild(heart);
  setTimeout(()=>heart.remove(),6000);
}
setInterval(createHeart,220);

/* Heart explosion */
function heartExplosion(){
  const hearts=["💖","💕","💗","💘","💝","💞","💓","💜","💟","❤️","🩷"];
  for(let i=0;i<55;i++){
    const boom=document.createElement("div");
    boom.className="boom";
    boom.innerHTML=hearts[Math.floor(Math.random()*hearts.length)];
    boom.style.left="50%";
    boom.style.top="50%";
    boom.style.setProperty("--x",(Math.random()*600-300)+"px");
    boom.style.setProperty("--y",(Math.random()*600-300)+"px");
    document.body.appendChild(boom);
    setTimeout(()=>boom.remove(),1000);
  }
}

/* Music ON / OFF */
const music=document.getElementById("bgMusic");
let musicOn=true;
function toggleMusic(){
  if(musicOn){
    music.pause();
    document.getElementById("musicBtn").innerHTML="🔇 Music OFF";
  }else{
    music.play();
    document.getElementById("musicBtn").innerHTML="🔊 Music ON";
  }
  musicOn=!musicOn;
}
</script>

</body>
</html>
