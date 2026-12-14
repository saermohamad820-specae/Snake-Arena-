
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<meta name="theme-color" content="#10090f">
<title>Snake Arena</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#10090f;color:white;font-family:Arial;overflow:hidden}
canvas{position:fixed;inset:0;width:100%;height:100%;touch-action:none}
.top{position:absolute;top:7%;left:0;width:100%;text-align:center;pointer-events:none}
.players{font-size:17px;color:#eee}
.prize{font-size:60px;font-weight:900;color:#eee;margin:5px}
.prize span{color:#27e65e}
.subtitle{font-size:12px;color:#aaa}
.menu{position:absolute;top:15px;right:15px;z-index:3}
.menu select{background:#24202b;color:white;border:0;padding:9px;border-radius:12px}
.side{position:absolute;left:20px;bottom:17%;display:flex;flex-direction:column;gap:23px;font-size:29px}
.bottom{position:absolute;bottom:25px;left:0;width:100%;padding:15px;display:flex;justify-content:space-between;align-items:center}
button{border:0;border-radius:30px;padding:13px 20px;background:#17664f;color:white;font-size:16px;font-weight:bold}
#joystick{position:absolute;bottom:110px;right:25px;width:115px;height:115px;border-radius:50%;background:#ffffff16;border:2px solid #ffffff35;touch-action:none}
#stick{position:absolute;width:45px;height:45px;left:33px;top:33px;border-radius:50%;background:#ffffff80}
#message{position:absolute;top:45%;left:50%;transform:translate(-50%,-50%);background:#111c26;padding:24px;border-radius:18px;text-align:center;width:85%;max-width:350px;display:none;z-index:5}
#message button{margin-top:12px}
.profile{font-size:13px;color:#ddd}
#stats{position:absolute;top:24%;right:15px;background:#101820cc;padding:10px;border-radius:12px;font-size:13px;line-height:1.9}
</style>
</head>
<body>

<canvas id="game"></canvas>

<div class="menu">
<select id="language" onchange="setLanguage(this.value)">
<option value="ar">العربية</option>
<option value="en">English</option>
</select>
</div>

<div class="top">
<div class="players" id="players">4 لاعبين متبقين</div>
<div class="prize"><span>$</span><b id="prize">0.00</b></div>
<div class="subtitle" id="subtitle">SNAKE ARENA</div>
</div>

<div id="stats">
<div id="scoreText">النقاط: 0</div>
<div id="levelText">المستوى: 1</div>
<div id="balanceText">الرصيد: 0 نقطة</div>
</div>

<div class="side">
<span>♡</span><span>♧</span><span>➤</span><span>☰</span>
</div>

<div id="joystick"><div id="stick"></div></div>

<div class="bottom">
<div class="profile">🐍 Snake Arena</div>
<button id="startButton" onclick="startGame()">تشغيل اللعبة ▶</button>
</div>

<div id="message">
<h2 id="endTitle">انتهت الجولة!</h2>
<p id="endText"></p>
<button onclick="restart()" id="againButton">العب مجدداً</button>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");

let W=0,H=0,DPR=1;
function resize(){
DPR=Math.min(devicePixelRatio||1,2);
W=innerWidth;H=innerHeight;
canvas.width=W*DPR;
canvas.height=H*DPR;
ctx.setTransform(DPR,0,0,DPR,0,0);
}
addEventListener("resize",resize);
resize();

const WORLD=1100;
const levels=[
{min:10,max:50,food:50},
{min:50,max:100,food:100},
{min:100,max:300,food:150},
{min:300,max:500,food:200},
{min:500,max:1000,food:250},
{min:1000,max:Infinity,food:300}
];

const translations={
ar:{
players:"لاعبون متبقون",start:"تشغيل اللعبة ▶",
again:"العب مجدداً",score:"النقاط",level:"المستوى",
balance:"رصيد النقاط",ready:"استعد للمنافسة",
playing:"اللعب مستمر",over:"انتهت الجولة!",
result:"نتيجتك",food:"الطعام",
control:"حرّك عصا التحكم لتوجيه الثعبان",
win:"انتصرت!",lost:"انتهت جولتك",
subtitle:"SNAKE ARENA"
},
en:{
players:"Players left",start:"PLAY ▶",again:"PLAY AGAIN",
score:"Points",level:"Level",balance:"Point balance",
ready:"Get ready",playing:"Playing",over:"Round over!",
result:"Your score",food:"Food",
control:"Move the joystick to steer the snake",
win:"You won!",lost:"Round finished",
subtitle:"SNAKE ARENA"
}
};

let lang="ar";
let player,bots,foods;
let running=false,ended=false;
let score=0,bankPoints=0;
let direction=0,targetDirection=0;
let lastTime=0;
let elapsed=0;
let botCount=3;

function tr(k){return translations[lang][k]}

function currentLevel(points){
let dollars=points/100;
let i=levels.findIndex(x=>dollars>=x.min&&dollars<x.max);
return i<0?0:i;
}

function makeSnake(x,y,color,isBot=false){
let body=[];
for(let i=0;i<35;i++)
body.push({x:x-i*5,y:y});
return{
body,color,isBot,alive:true,
angle:Math.random()*6.28,
speed:isBot?1.5:2.3,
think:0,
target:0
};
}

function newFood(){
let a=Math.random()*Math.PI*2;
let r=Math.sqrt(Math.random())*WORLD*.48;
return{
x:Math.cos(a)*r,
y:Math.sin(a)*r,
value:1+Math.floor(Math.random()*levels[currentLevel(bankPoints+score)].food),
color:["#ffed88","#f7a8ff","#a8ffcb","#9eeaff","#ff9b78"][Math.floor(Math.random()*5)]
};
}

function createWorld(){
player=makeSnake(0,0,"#20cbb0");
bots=[
makeSnake(180,130,"#e94dbb",true),
makeSnake(-210,-100,"#a54bff",true),
makeSnake(100,-230,"#ffae45",true)
];
foods=Array.from({length:220},newFood);
score=0;
elapsed=0;
direction=0;
targetDirection=0;
ended=false;
running=false;
updateUI();
draw();
}

function updateUI(){
let total=bankPoints+score;
let lvl=currentLevel(total);
document.getElementById("players").textContent=
`${1+bots.filter(b=>b.alive).length} ${tr("players")}`;

document.getElementById("scoreText").textContent=tr("score")+": "+score;
document.getElementById("levelText").textContent=tr("level")+": "+(lvl+1);
document.getElementById("balanceText").textContent=tr("balance")+": "+total;
document.getElementById("prize").textContent=(total/100).toFixed(2);
}

function startGame(){
if(running||ended)return;
running=true;
lastTime=performance.now();
document.getElementById("startButton").style.display="none";
document.getElementById("subtitle").textContent=tr("playing");
requestAnimationFrame(loop);
}

function steer(angle){
targetDirection=angle;
}

function moveSnake(s,dt){
let diff=Math.atan2(Math.sin(s.target-s.angle),Math.cos(s.target-s.angle));
s.angle+=Math.max(-2.8*dt,Math.min(2.8*dt,diff));

let head=s.body[0];
let speed=s.speed*dt*60;
let nx=head.x+Math.cos(s.angle)*speed;
let ny=head.y+Math.sin(s.angle)*speed;

s.body.unshift({x:nx,y:ny});

let length=s===player?35+Math.floor(score/8):35;
while(s.body.length>length)s.body.pop();

if(Math.hypot(nx,ny)>WORLD*.49){
if(s===player)finish(false);
else s.alive=false;
}
}

function updateBots(dt){
bots.forEach(bot=>{
if(!bot.alive)return;

bot.think-=dt;
if(bot.think<=0){
let h=bot.body[0];
let f=foods[Math.floor(Math.random()*foods.length)];
bot.target=Math.atan2(f.y-h.y,f.x-h.x);
bot.think=.7+Math.random()*1.2;
}
bot.target=bot.target;
moveSnakeBot(bot,dt);
});
}

function moveSnakeBot(s,dt){
let diff=Math.atan2(Math.sin(s.target-s.angle),Math.cos(s.target-s.angle));
s.angle+=Math.max(-2.0*dt,Math.min(2.0*dt,diff));
let h=s.body[0];
let speed=s.speed*dt*60;
s.body.unshift({x:h.x+Math.cos(s.angle)*speed,y:h.y+Math.sin(s.angle)*speed});
while(s.body.length>35)s.body.pop();
if(Math.hypot(s.body[0].x,s.body[0].y)>WORLD*.49)s.alive=false;
}

function update(dt){
if(!running)return;

elapsed+=dt;
let diff=Math.atan2(Math.sin(targetDirection-player.angle),Math.cos(targetDirection-player.angle));
player.angle+=Math.max(-2.8*dt,Math.min(2.8*dt,diff));
let h=player.body[0];
let speed=player.speed*dt*60;
player.body.unshift({
x:h.x+Math.cos(player.angle)*speed,
y:h.y+Math.sin(player.angle)*speed
});
while(player.body.length>35+Math.floor(score/8))player.body.pop();

if(Math.hypot(player.body[0].x,player.body[0].y)>WORLD*.49){
finish(false);return;
}

updateBots(dt);

let head=player.body[0];
for(let i=0;i<foods.length;i++){
let f=foods[i];
if(Math.hypot(head.x-f.x,head.y-f.y)<17){
score+=f.value;
foods[i]=newFood();
updateUI();
}
}

for(let bot of bots){
if(!bot.alive)continue;
let bh=bot.body[0];
if(Math.hypot(head.x-bh.x,head.y-bh.y)<12){
finish(false);return;
}
}

if(bots.every(b=>!b.alive)){
finish(true);
return;
}

if(elapsed>180){
finish(score>0);
return;
}
}

function drawSnake(s){
if(!s.alive)return;
ctx.beginPath();
s.body.forEach((p,i)=>{
if(i===0)ctx.moveTo(p.x,p.y);
else ctx.lineTo(p.x,p.y);
});
ctx.strokeStyle=s.color;
ctx.lineWidth=20;
ctx.lineCap="round";
ctx.lineJoin="round";
ctx.shadowBlur=12;
ctx.shadowColor=s.color;
ctx.stroke();
ctx.shadowBlur=0;

let h=s.body[0];
ctx.fillStyle="white";
ctx.beginPath();
ctx.arc(h.x-5,h.y-5,4,0,Math.PI*2);
ctx.arc(h.x+5,h.y-5,4,0,Math.PI*2);
ctx.fill();
ctx.fillStyle="#111";
ctx.beginPath();
ctx.arc(h.x-5,h.y-5,2,0,Math.PI*2);
ctx.arc(h.x+5,h.y-5,2,0,Math.PI*2);
ctx.fill();
}

function draw(){
ctx.setTransform(DPR,0,0,DPR,0,0);
ctx.clearRect(0,0,W,H);

let scale=Math.min(W,H)*.82/WORLD;
let head=player.body[0];

ctx.save();
ctx.translate(W/2,H*.51);
ctx.scale(scale,scale);
ctx.translate(-head.x,-head.y);

ctx.fillStyle="#170b12";
ctx.fillRect(-WORLD,-WORLD,WORLD*2,WORLD*2);

ctx.strokeStyle="#9c263a";
ctx.lineWidth=12;
ctx.beginPath();
ctx.arc(0,0,WORLD*.49,0,Math.PI*2);
ctx.stroke();

for(let f of foods){
ctx.fillStyle=f.color;
ctx.shadowBlur=9;
ctx.shadowColor=f.color;
ctx.beginPath();
ctx.arc(f.x,f.y,4,0,Math.PI*2);
ctx.fill();
ctx.shadowBlur=0;
}

bots.forEach(drawSnake);
drawSnake(player);

ctx.restore();
}

function loop(now){
if(!running)return;
let dt=Math.min((now-lastTime)/1000,.04);
lastTime=now;
update(dt);
draw();
if(running)requestAnimationFrame(loop);
}

function finish(won){
if(ended)return;
running=false;
ended=true;
bankPoints+=score;
localStorage.setItem("snakeArena.points",bankPoints);
updateUI();

document.getElementById("messageTitle").textContent=
won?tr("win"):tr("over");
document.getElementById("endText").textContent=
tr("result")+": "+score+" points";
document.getElementById("message").style.display="block";
document.getElementById("subtitle").textContent=tr("over");
}

function restart(){
createWorld();
document.getElementById("message").style.display="none";
document.getElementById("startButton").style.display="block";
document.getElementById("subtitle").textContent=tr("ready");
}

function setLanguage(v){
lang=v;
document.documentElement.lang=v;
document.documentElement.dir=v==="ar"?"rtl":"ltr";
document.getElementById("startButton").textContent=tr("start");
document.getElementById("againButton").textContent=tr("again");
document.getElementById("subtitle").textContent=running?tr("playing"):tr("ready");
updateUI();
}

// Joystick
const joystick=document.getElementById("joystick");
const stick=document.getElementById("stick");
let dragging=false;

function joystickMove(e){
let rect=joystick.getBoundingClientRect();
let x=e.clientX-(rect.left+rect.width/2);
let y=e.clientY-(rect.top+rect.height/2);
let length=Math.hypot(x,y);
let max=37;
if(length>max){x=x/length*max;y=y/length*max;}
stick.style.transform=`translate(${x}px,${y}px)`;
if(Math.hypot(x,y)>5)steer(Math.atan2(y,x));
}

joystick.addEventListener("pointerdown",e=>{
dragging=true;
joystick.setPointerCapture(e.pointerId);
joystickMove(e);
});
joystick.addEventListener("pointermove",e=>{
if(dragging)joystickMove(e);
});
function releaseStick(){
dragging=false;
stick.style.transform="translate(0,0)";
}
joystick.addEventListener("pointerup",releaseStick);
joystick.addEventListener("pointercancel",releaseStick);

// Keyboard
document.addEventListener("keydown",e=>{
const keys={
ArrowUp:-Math.PI/2,
ArrowDown:Math.PI/2,
ArrowLeft:Math.PI,
ArrowRight:0
};
if(keys[e.key]!==undefined){
e.preventDefault();
steer(keys[e.key]);
}
});

// Swipe
let touch=null;
canvas.addEventListener("touchstart",e=>{
touch={x:e.touches[0].clientX,y:e.touches[0].clientY};
},{passive:true});

canvas.addEventListener("touchend",e=>{
if(!touch)return;
let p=e.changedTouches[0];
let x=p.clientX-touch.x;
let y=p.clientY-touch.y;
if(Math.hypot(x,y)>15)steer(Math.atan2(y,x));
touch=null;
},{passive:true});

bankPoints=Number(localStorage.getItem("snakeArena.points")||0);
createWorld();
document.getElementById("subtitle").textContent=tr("ready");
</script>
</body>
</html>
