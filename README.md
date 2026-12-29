
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ultimate Car Racing</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101820;color:white;
 font-family:Arial;overflow:hidden;
}
canvas{display:block;width:100vw;height:100vh}
#hud{
 position:absolute;top:15px;left:15px;
 font-size:18px;font-weight:bold;
 text-shadow:2px 2px 4px black;
}
#controls{
 position:absolute;bottom:25px;width:100%;
 display:flex;justify-content:space-between;
 padding:0 25px;
}
.control{
 width:75px;height:75px;border-radius:50%;
 border:2px solid white;background:#ffffff33;
 color:white;font-size:32px;
}
#overlay{
 position:absolute;inset:0;
 background:#000b;display:flex;
 flex-direction:column;justify-content:center;
 align-items:center;text-align:center;
}
#overlay h1{font-size:35px;color:#ffcc00}
#overlay button{
 padding:14px 35px;border:0;border-radius:12px;
 background:#ffcc00;font-size:20px;font-weight:bold;
}
.hidden{display:none!important}
</style>
</head>
<body>

<canvas id="game"></canvas>

<div id="hud">
 SCORE: <span id="score">0</span><br>
 SPEED: <span id="speed">0</span> KM/H
</div>

<div id="controls">
<button class="control" id="left">◀</button>
<button class="control" id="right">▶</button>
</div>

<div id="overlay">
<h1>🏎️ CAR RACING</h1>
<p>Drive carefully and avoid traffic!</p>
<button id="start">START GAME</button>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
let W,H,roadX,roadW;
function resize(){
 W=canvas.width=innerWidth;
 H=canvas.height=innerHeight;
 roadX=W/2;
 roadW=Math.min(W*.82,650);
}
resize();
addEventListener("resize",resize);

let player,traffic,trees,score,speed,running,frame;
let left=false,right=false;

function reset(){
 player={x:W/2,y:H*.78};
 traffic=[];
 trees=[];
 score=0;speed=5;frame=0;
 running=true;
 document.getElementById("overlay").classList.add("hidden");
}

function car(x,y,color,scale=1){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(scale,scale);
 ctx.fillStyle="#0007";
 ctx.beginPath();
 ctx.ellipse(0,22,25,12,0,0,Math.PI*2);
 ctx.fill();

 ctx.fillStyle="#171717";
 ctx.fillRect(-27,-30,9,55);
 ctx.fillRect(18,-30,9,55);

 let g=ctx.createLinearGradient(-20,0,20,0);
 g.addColorStop(0,"#222");
 g.addColorStop(.5,color);
 g.addColorStop(1,"#222");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.moveTo(-20,28);ctx.lineTo(-25,-12);
 ctx.lineTo(-16,-35);ctx.lineTo(16,-35);
 ctx.lineTo(25,-12);ctx.lineTo(20,28);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#8bdcff";
 ctx.beginPath();
 ctx.moveTo(-15,-10);ctx.lineTo(-12,-29);
 ctx.lineTo(12,-29);ctx.lineTo(15,-10);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#ff3333";
 ctx.fillRect(-18,17,9,6);
 ctx.fillRect(9,17,9,6);
 ctx.restore();
}

function drawTree(x,y,s){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(s,s);
 ctx.fillStyle="#54351d";
 ctx.fillRect(-5,-5,10,35);
 let g=ctx.createRadialGradient(-8,-30,3,0,-20,35);
 g.addColorStop(0,"#7bd45a");
 g.addColorStop(1,"#14512a");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.arc(0,-30,29,0,Math.PI*2);
 ctx.arc(-16,-12,19,0,Math.PI*2);
 ctx.arc(17,-12,19,0,Math.PI*2);
 ctx.fill();
 ctx.restore();
}

function road(){
 let horizon=H*.28;
 let bottom=H;
 let topW=roadW*.35;

 ctx.fillStyle="#6a9b43";
 ctx.fillRect(0,0,W,H);

 // sky
 let sky=ctx.createLinearGradient(0,0,0,horizon);
 sky.addColorStop(0,"#54b5ec");
 sky.addColorStop(1,"#d7efff");
 ctx.fillStyle=sky;
 ctx.fillRect(0,0,W,horizon);

 // distant mountains
 ctx.fillStyle="#54765a";
 ctx.beginPath();
 ctx.moveTo(0,horizon);
 for(let x=0;x<=W;x+=70)
 ctx.lineTo(x,horizon-35-Math.sin(x*.02)*20);
 ctx.lineTo(W,horizon);ctx.fill();

 // road
 ctx.fillStyle="#303238";
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.closePath();ctx.fill();

 // road edges
 ctx.strokeStyle="white";ctx.lineWidth=5;
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.moveTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.stroke();

 // lane markings
 for(let i=0;i<12;i++){
 let p=((i/12+frame*.012)%1);
 let y=horizon+(bottom-horizon)*p*p;
 let width=2+p*5;
 let len=8+p*35;
 ctx.fillStyle="#fff";
 for(let lane of [-1/3,1/3]){
 ctx.fillRect(W/2+roadW*lane,y,width,len);
 }
 }
}

function spawn(){
 let lane=[-.3,0,.3][Math.floor(Math.random()*3)];
 traffic.push({
 x:W/2+roadW*lane,
 y:H*.30,
 color:["#e53935","#2196f3","#ffb300","#eeeeee"][Math.floor(Math.random()*4)],
 scale:.35
 });
}

function draw(){
 if(!running)return;
 frame++;
 ctx.clearRect(0,0,W,H);
 road();

 // roadside trees
 if(frame%35===0){
 trees.push({side:Math.random()<.5?-1:1,y:H*.30,
 size:.5+Math.random()*.8});
 }
 trees.forEach(t=>{
 t.y+=speed*.8;
 let p=(t.y-H*.28)/(H*.72);
 let x=W/2+t.side*(roadW*.55+p*W*.15);
 drawTree(x,t.y,t.size*(.3+p));
 });
 trees=trees.filter(t=>t.y<H+100);

 if(frame%75===0)spawn();

 traffic.forEach(t=>{
 t.y+=speed;
 let p=(t.y-H*.28)/(H*.72);
 let x=t.x+(t.x-W/2)*p*.7;
 car(x,t.y,t.color,.4+p*.65);

 if(Math.abs(x-player.x)<34 && Math.abs(t.y-player.y)<45){
 running=false;
 document.getElementById("overlay").classList.remove("hidden");
 document.querySelector("#overlay h1").textContent="GAME OVER!";
 document.querySelector("#overlay p").textContent="Your Score: "+score;
 document.getElementById("start").textContent="PLAY AGAIN";
 }
 });
 traffic=traffic.filter(t=>t.y<H+100);

 if(left)player.x-=7;
 if(right)player.x+=7;
 player.x=Math.max(W/2-roadW*.43,Math.min(W/2+roadW*.43,player.x));

 car(player.x,player.y,"#00d9ff",1.15);

 score++;
 speed=Math.min(13,5+score/1000);

 document.getElementById("score").textContent=score;
 document.getElementById("speed").textContent=Math.floor(speed*20);

 requestAnimationFrame(draw);
}

function startGame(){
 reset();
 draw();
}
document.getElementById("start").onclick=startGame;

function control(id,direction){
 const b=document.getElementById(id);
 b.addEventListener("pointerdown",e=>{
 e.preventDefault();direction(true);
 });
 ["pointerup","pointerleave","pointercancel"].forEach(ev=>
 b.addEventListener(ev,()=>direction(false)));
}
control("left",v=>left=v);
control("right",v=>right=v);

addEventListener("keydown",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=true;
 if(e.key==="ArrowRight"||e.key==="d")right=true;
});
addEventListener("keyup",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=false;
 if(e.key==="ArrowRight"||e.key==="d")right=false;
});
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ultimate Car Racing</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101820;color:white;
 font-family:Arial;overflow:hidden;
}
canvas{display:block;width:100vw;height:100vh}
#hud{
 position:absolute;top:15px;left:15px;
 font-size:18px;font-weight:bold;
 text-shadow:2px 2px 4px black;
}
#controls{
 position:absolute;bottom:25px;width:100%;
 display:flex;justify-content:space-between;
 padding:0 25px;
}
.control{
 width:75px;height:75px;border-radius:50%;
 border:2px solid white;background:#ffffff33;
 color:white;font-size:32px;
}
#overlay{
 position:absolute;inset:0;
 background:#000b;display:flex;
 flex-direction:column;justify-content:center;
 align-items:center;text-align:center;
}
#overlay h1{font-size:35px;color:#ffcc00}
#overlay button{
 padding:14px 35px;border:0;border-radius:12px;
 background:#ffcc00;font-size:20px;font-weight:bold;
}
.hidden{display:none!important}
</style>
</head>
<body>

<canvas id="game"></canvas>

<div id="hud">
 SCORE: <span id="score">0</span><br>
 SPEED: <span id="speed">0</span> KM/H
</div>

<div id="controls">
<button class="control" id="left">◀</button>
<button class="control" id="right">▶</button>
</div>

<div id="overlay">
<h1>🏎️ CAR RACING</h1>
<p>Drive carefully and avoid traffic!</p>
<button id="start">START GAME</button>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
let W,H,roadX,roadW;
function resize(){
 W=canvas.width=innerWidth;
 H=canvas.height=innerHeight;
 roadX=W/2;
 roadW=Math.min(W*.82,650);
}
resize();
addEventListener("resize",resize);

let player,traffic,trees,score,speed,running,frame;
let left=false,right=false;

function reset(){
 player={x:W/2,y:H*.78};
 traffic=[];
 trees=[];
 score=0;speed=5;frame=0;
 running=true;
 document.getElementById("overlay").classList.add("hidden");
}

function car(x,y,color,scale=1){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(scale,scale);
 ctx.fillStyle="#0007";
 ctx.beginPath();
 ctx.ellipse(0,22,25,12,0,0,Math.PI*2);
 ctx.fill();

 ctx.fillStyle="#171717";
 ctx.fillRect(-27,-30,9,55);
 ctx.fillRect(18,-30,9,55);

 let g=ctx.createLinearGradient(-20,0,20,0);
 g.addColorStop(0,"#222");
 g.addColorStop(.5,color);
 g.addColorStop(1,"#222");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.moveTo(-20,28);ctx.lineTo(-25,-12);
 ctx.lineTo(-16,-35);ctx.lineTo(16,-35);
 ctx.lineTo(25,-12);ctx.lineTo(20,28);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#8bdcff";
 ctx.beginPath();
 ctx.moveTo(-15,-10);ctx.lineTo(-12,-29);
 ctx.lineTo(12,-29);ctx.lineTo(15,-10);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#ff3333";
 ctx.fillRect(-18,17,9,6);
 ctx.fillRect(9,17,9,6);
 ctx.restore();
}

function drawTree(x,y,s){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(s,s);
 ctx.fillStyle="#54351d";
 ctx.fillRect(-5,-5,10,35);
 let g=ctx.createRadialGradient(-8,-30,3,0,-20,35);
 g.addColorStop(0,"#7bd45a");
 g.addColorStop(1,"#14512a");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.arc(0,-30,29,0,Math.PI*2);
 ctx.arc(-16,-12,19,0,Math.PI*2);
 ctx.arc(17,-12,19,0,Math.PI*2);
 ctx.fill();
 ctx.restore();
}

function road(){
 let horizon=H*.28;
 let bottom=H;
 let topW=roadW*.35;

 ctx.fillStyle="#6a9b43";
 ctx.fillRect(0,0,W,H);

 // sky
 let sky=ctx.createLinearGradient(0,0,0,horizon);
 sky.addColorStop(0,"#54b5ec");
 sky.addColorStop(1,"#d7efff");
 ctx.fillStyle=sky;
 ctx.fillRect(0,0,W,horizon);

 // distant mountains
 ctx.fillStyle="#54765a";
 ctx.beginPath();
 ctx.moveTo(0,horizon);
 for(let x=0;x<=W;x+=70)
 ctx.lineTo(x,horizon-35-Math.sin(x*.02)*20);
 ctx.lineTo(W,horizon);ctx.fill();

 // road
 ctx.fillStyle="#303238";
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.closePath();ctx.fill();

 // road edges
 ctx.strokeStyle="white";ctx.lineWidth=5;
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.moveTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.stroke();

 // lane markings
 for(let i=0;i<12;i++){
 let p=((i/12+frame*.012)%1);
 let y=horizon+(bottom-horizon)*p*p;
 let width=2+p*5;
 let len=8+p*35;
 ctx.fillStyle="#fff";
 for(let lane of [-1/3,1/3]){
 ctx.fillRect(W/2+roadW*lane,y,width,len);
 }
 }
}

function spawn(){
 let lane=[-.3,0,.3][Math.floor(Math.random()*3)];
 traffic.push({
 x:W/2+roadW*lane,
 y:H*.30,
 color:["#e53935","#2196f3","#ffb300","#eeeeee"][Math.floor(Math.random()*4)],
 scale:.35
 });
}

function draw(){
 if(!running)return;
 frame++;
 ctx.clearRect(0,0,W,H);
 road();

 // roadside trees
 if(frame%35===0){
 trees.push({side:Math.random()<.5?-1:1,y:H*.30,
 size:.5+Math.random()*.8});
 }
 trees.forEach(t=>{
 t.y+=speed*.8;
 let p=(t.y-H*.28)/(H*.72);
 let x=W/2+t.side*(roadW*.55+p*W*.15);
 drawTree(x,t.y,t.size*(.3+p));
 });
 trees=trees.filter(t=>t.y<H+100);

 if(frame%75===0)spawn();

 traffic.forEach(t=>{
 t.y+=speed;
 let p=(t.y-H*.28)/(H*.72);
 let x=t.x+(t.x-W/2)*p*.7;
 car(x,t.y,t.color,.4+p*.65);

 if(Math.abs(x-player.x)<34 && Math.abs(t.y-player.y)<45){
 running=false;
 document.getElementById("overlay").classList.remove("hidden");
 document.querySelector("#overlay h1").textContent="GAME OVER!";
 document.querySelector("#overlay p").textContent="Your Score: "+score;
 document.getElementById("start").textContent="PLAY AGAIN";
 }
 });
 traffic=traffic.filter(t=>t.y<H+100);

 if(left)player.x-=7;
 if(right)player.x+=7;
 player.x=Math.max(W/2-roadW*.43,Math.min(W/2+roadW*.43,player.x));

 car(player.x,player.y,"#00d9ff",1.15);

 score++;
 speed=Math.min(13,5+score/1000);

 document.getElementById("score").textContent=score;
 document.getElementById("speed").textContent=Math.floor(speed*20);

 requestAnimationFrame(draw);
}

function startGame(){
 reset();
 draw();
}
document.getElementById("start").onclick=startGame;

function control(id,direction){
 const b=document.getElementById(id);
 b.addEventListener("pointerdown",e=>{
 e.preventDefault();direction(true);
 });
 ["pointerup","pointerleave","pointercancel"].forEach(ev=>
 b.addEventListener(ev,()=>direction(false)));
}
control("left",v=>left=v);
control("right",v=>right=v);

addEventListener("keydown",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=true;
 if(e.key==="ArrowRight"||e.key==="d")right=true;
});
addEventListener("keyup",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=false;
 if(e.key==="ArrowRight"||e.key==="d")right=false;
});
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ultimate Car Racing</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101820;color:white;
 font-family:Arial;overflow:hidden;
}
canvas{display:block;width:100vw;height:100vh}
#hud{
 position:absolute;top:15px;left:15px;
 font-size:18px;font-weight:bold;
 text-shadow:2px 2px 4px black;
}
#controls{
 position:absolute;bottom:25px;width:100%;
 display:flex;justify-content:space-between;
 padding:0 25px;
}
.control{
 width:75px;height:75px;border-radius:50%;
 border:2px solid white;background:#ffffff33;
 color:white;font-size:32px;
}
#overlay{
 position:absolute;inset:0;
 background:#000b;display:flex;
 flex-direction:column;justify-content:center;
 align-items:center;text-align:center;
}
#overlay h1{font-size:35px;color:#ffcc00}
#overlay button{
 padding:14px 35px;border:0;border-radius:12px;
 background:#ffcc00;font-size:20px;font-weight:bold;
}
.hidden{display:none!important}
</style>
</head>
<body>

<canvas id="game"></canvas>

<div id="hud">
 SCORE: <span id="score">0</span><br>
 SPEED: <span id="speed">0</span> KM/H
</div>

<div id="controls">
<button class="control" id="left">◀</button>
<button class="control" id="right">▶</button>
</div>

<div id="overlay">
<h1>🏎️ CAR RACING</h1>
<p>Drive carefully and avoid traffic!</p>
<button id="start">START GAME</button>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
let W,H,roadX,roadW;
function resize(){
 W=canvas.width=innerWidth;
 H=canvas.height=innerHeight;
 roadX=W/2;
 roadW=Math.min(W*.82,650);
}
resize();
addEventListener("resize",resize);

let player,traffic,trees,score,speed,running,frame;
let left=false,right=false;

function reset(){
 player={x:W/2,y:H*.78};
 traffic=[];
 trees=[];
 score=0;speed=5;frame=0;
 running=true;
 document.getElementById("overlay").classList.add("hidden");
}

function car(x,y,color,scale=1){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(scale,scale);
 ctx.fillStyle="#0007";
 ctx.beginPath();
 ctx.ellipse(0,22,25,12,0,0,Math.PI*2);
 ctx.fill();

 ctx.fillStyle="#171717";
 ctx.fillRect(-27,-30,9,55);
 ctx.fillRect(18,-30,9,55);

 let g=ctx.createLinearGradient(-20,0,20,0);
 g.addColorStop(0,"#222");
 g.addColorStop(.5,color);
 g.addColorStop(1,"#222");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.moveTo(-20,28);ctx.lineTo(-25,-12);
 ctx.lineTo(-16,-35);ctx.lineTo(16,-35);
 ctx.lineTo(25,-12);ctx.lineTo(20,28);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#8bdcff";
 ctx.beginPath();
 ctx.moveTo(-15,-10);ctx.lineTo(-12,-29);
 ctx.lineTo(12,-29);ctx.lineTo(15,-10);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#ff3333";
 ctx.fillRect(-18,17,9,6);
 ctx.fillRect(9,17,9,6);
 ctx.restore();
}

function drawTree(x,y,s){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(s,s);
 ctx.fillStyle="#54351d";
 ctx.fillRect(-5,-5,10,35);
 let g=ctx.createRadialGradient(-8,-30,3,0,-20,35);
 g.addColorStop(0,"#7bd45a");
 g.addColorStop(1,"#14512a");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.arc(0,-30,29,0,Math.PI*2);
 ctx.arc(-16,-12,19,0,Math.PI*2);
 ctx.arc(17,-12,19,0,Math.PI*2);
 ctx.fill();
 ctx.restore();
}

function road(){
 let horizon=H*.28;
 let bottom=H;
 let topW=roadW*.35;

 ctx.fillStyle="#6a9b43";
 ctx.fillRect(0,0,W,H);

 // sky
 let sky=ctx.createLinearGradient(0,0,0,horizon);
 sky.addColorStop(0,"#54b5ec");
 sky.addColorStop(1,"#d7efff");
 ctx.fillStyle=sky;
 ctx.fillRect(0,0,W,horizon);

 // distant mountains
 ctx.fillStyle="#54765a";
 ctx.beginPath();
 ctx.moveTo(0,horizon);
 for(let x=0;x<=W;x+=70)
 ctx.lineTo(x,horizon-35-Math.sin(x*.02)*20);
 ctx.lineTo(W,horizon);ctx.fill();

 // road
 ctx.fillStyle="#303238";
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.closePath();ctx.fill();

 // road edges
 ctx.strokeStyle="white";ctx.lineWidth=5;
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.moveTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.stroke();

 // lane markings
 for(let i=0;i<12;i++){
 let p=((i/12+frame*.012)%1);
 let y=horizon+(bottom-horizon)*p*p;
 let width=2+p*5;
 let len=8+p*35;
 ctx.fillStyle="#fff";
 for(let lane of [-1/3,1/3]){
 ctx.fillRect(W/2+roadW*lane,y,width,len);
 }
 }
}

function spawn(){
 let lane=[-.3,0,.3][Math.floor(Math.random()*3)];
 traffic.push({
 x:W/2+roadW*lane,
 y:H*.30,
 color:["#e53935","#2196f3","#ffb300","#eeeeee"][Math.floor(Math.random()*4)],
 scale:.35
 });
}

function draw(){
 if(!running)return;
 frame++;
 ctx.clearRect(0,0,W,H);
 road();

 // roadside trees
 if(frame%35===0){
 trees.push({side:Math.random()<.5?-1:1,y:H*.30,
 size:.5+Math.random()*.8});
 }
 trees.forEach(t=>{
 t.y+=speed*.8;
 let p=(t.y-H*.28)/(H*.72);
 let x=W/2+t.side*(roadW*.55+p*W*.15);
 drawTree(x,t.y,t.size*(.3+p));
 });
 trees=trees.filter(t=>t.y<H+100);

 if(frame%75===0)spawn();

 traffic.forEach(t=>{
 t.y+=speed;
 let p=(t.y-H*.28)/(H*.72);
 let x=t.x+(t.x-W/2)*p*.7;
 car(x,t.y,t.color,.4+p*.65);

 if(Math.abs(x-player.x)<34 && Math.abs(t.y-player.y)<45){
 running=false;
 document.getElementById("overlay").classList.remove("hidden");
 document.querySelector("#overlay h1").textContent="GAME OVER!";
 document.querySelector("#overlay p").textContent="Your Score: "+score;
 document.getElementById("start").textContent="PLAY AGAIN";
 }
 });
 traffic=traffic.filter(t=>t.y<H+100);

 if(left)player.x-=7;
 if(right)player.x+=7;
 player.x=Math.max(W/2-roadW*.43,Math.min(W/2+roadW*.43,player.x));

 car(player.x,player.y,"#00d9ff",1.15);

 score++;
 speed=Math.min(13,5+score/1000);

 document.getElementById("score").textContent=score;
 document.getElementById("speed").textContent=Math.floor(speed*20);

 requestAnimationFrame(draw);
}

function startGame(){
 reset();
 draw();
}
document.getElementById("start").onclick=startGame;

function control(id,direction){
 const b=document.getElementById(id);
 b.addEventListener("pointerdown",e=>{
 e.preventDefault();direction(true);
 });
 ["pointerup","pointerleave","pointercancel"].forEach(ev=>
 b.addEventListener(ev,()=>direction(false)));
}
control("left",v=>left=v);
control("right",v=>right=v);

addEventListener("keydown",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=true;
 if(e.key==="ArrowRight"||e.key==="d")right=true;
});
addEventListener("keyup",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=false;
 if(e.key==="ArrowRight"||e.key==="d")right=false;
});
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ultimate Car Racing</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101820;color:white;
 font-family:Arial;overflow:hidden;
}
canvas{display:block;width:100vw;height:100vh}
#hud{
 position:absolute;top:15px;left:15px;
 font-size:18px;font-weight:bold;
 text-shadow:2px 2px 4px black;
}
#controls{
 position:absolute;bottom:25px;width:100%;
 display:flex;justify-content:space-between;
 padding:0 25px;
}
.control{
 width:75px;height:75px;border-radius:50%;
 border:2px solid white;background:#ffffff33;
 color:white;font-size:32px;
}
#overlay{
 position:absolute;inset:0;
 background:#000b;display:flex;
 flex-direction:column;justify-content:center;
 align-items:center;text-align:center;
}
#overlay h1{font-size:35px;color:#ffcc00}
#overlay button{
 padding:14px 35px;border:0;border-radius:12px;
 background:#ffcc00;font-size:20px;font-weight:bold;
}
.hidden{display:none!important}
</style>
</head>
<body>

<canvas id="game"></canvas>

<div id="hud">
 SCORE: <span id="score">0</span><br>
 SPEED: <span id="speed">0</span> KM/H
</div>

<div id="controls">
<button class="control" id="left">◀</button>
<button class="control" id="right">▶</button>
</div>

<div id="overlay">
<h1>🏎️ CAR RACING</h1>
<p>Drive carefully and avoid traffic!</p>
<button id="start">START GAME</button>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
let W,H,roadX,roadW;
function resize(){
 W=canvas.width=innerWidth;
 H=canvas.height=innerHeight;
 roadX=W/2;
 roadW=Math.min(W*.82,650);
}
resize();
addEventListener("resize",resize);

let player,traffic,trees,score,speed,running,frame;
let left=false,right=false;

function reset(){
 player={x:W/2,y:H*.78};
 traffic=[];
 trees=[];
 score=0;speed=5;frame=0;
 running=true;
 document.getElementById("overlay").classList.add("hidden");
}

function car(x,y,color,scale=1){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(scale,scale);
 ctx.fillStyle="#0007";
 ctx.beginPath();
 ctx.ellipse(0,22,25,12,0,0,Math.PI*2);
 ctx.fill();

 ctx.fillStyle="#171717";
 ctx.fillRect(-27,-30,9,55);
 ctx.fillRect(18,-30,9,55);

 let g=ctx.createLinearGradient(-20,0,20,0);
 g.addColorStop(0,"#222");
 g.addColorStop(.5,color);
 g.addColorStop(1,"#222");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.moveTo(-20,28);ctx.lineTo(-25,-12);
 ctx.lineTo(-16,-35);ctx.lineTo(16,-35);
 ctx.lineTo(25,-12);ctx.lineTo(20,28);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#8bdcff";
 ctx.beginPath();
 ctx.moveTo(-15,-10);ctx.lineTo(-12,-29);
 ctx.lineTo(12,-29);ctx.lineTo(15,-10);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#ff3333";
 ctx.fillRect(-18,17,9,6);
 ctx.fillRect(9,17,9,6);
 ctx.restore();
}

function drawTree(x,y,s){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(s,s);
 ctx.fillStyle="#54351d";
 ctx.fillRect(-5,-5,10,35);
 let g=ctx.createRadialGradient(-8,-30,3,0,-20,35);
 g.addColorStop(0,"#7bd45a");
 g.addColorStop(1,"#14512a");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.arc(0,-30,29,0,Math.PI*2);
 ctx.arc(-16,-12,19,0,Math.PI*2);
 ctx.arc(17,-12,19,0,Math.PI*2);
 ctx.fill();
 ctx.restore();
}

function road(){
 let horizon=H*.28;
 let bottom=H;
 let topW=roadW*.35;

 ctx.fillStyle="#6a9b43";
 ctx.fillRect(0,0,W,H);

 // sky
 let sky=ctx.createLinearGradient(0,0,0,horizon);
 sky.addColorStop(0,"#54b5ec");
 sky.addColorStop(1,"#d7efff");
 ctx.fillStyle=sky;
 ctx.fillRect(0,0,W,horizon);

 // distant mountains
 ctx.fillStyle="#54765a";
 ctx.beginPath();
 ctx.moveTo(0,horizon);
 for(let x=0;x<=W;x+=70)
 ctx.lineTo(x,horizon-35-Math.sin(x*.02)*20);
 ctx.lineTo(W,horizon);ctx.fill();

 // road
 ctx.fillStyle="#303238";
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.closePath();ctx.fill();

 // road edges
 ctx.strokeStyle="white";ctx.lineWidth=5;
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.moveTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.stroke();

 // lane markings
 for(let i=0;i<12;i++){
 let p=((i/12+frame*.012)%1);
 let y=horizon+(bottom-horizon)*p*p;
 let width=2+p*5;
 let len=8+p*35;
 ctx.fillStyle="#fff";
 for(let lane of [-1/3,1/3]){
 ctx.fillRect(W/2+roadW*lane,y,width,len);
 }
 }
}

function spawn(){
 let lane=[-.3,0,.3][Math.floor(Math.random()*3)];
 traffic.push({
 x:W/2+roadW*lane,
 y:H*.30,
 color:["#e53935","#2196f3","#ffb300","#eeeeee"][Math.floor(Math.random()*4)],
 scale:.35
 });
}

function draw(){
 if(!running)return;
 frame++;
 ctx.clearRect(0,0,W,H);
 road();

 // roadside trees
 if(frame%35===0){
 trees.push({side:Math.random()<.5?-1:1,y:H*.30,
 size:.5+Math.random()*.8});
 }
 trees.forEach(t=>{
 t.y+=speed*.8;
 let p=(t.y-H*.28)/(H*.72);
 let x=W/2+t.side*(roadW*.55+p*W*.15);
 drawTree(x,t.y,t.size*(.3+p));
 });
 trees=trees.filter(t=>t.y<H+100);

 if(frame%75===0)spawn();

 traffic.forEach(t=>{
 t.y+=speed;
 let p=(t.y-H*.28)/(H*.72);
 let x=t.x+(t.x-W/2)*p*.7;
 car(x,t.y,t.color,.4+p*.65);

 if(Math.abs(x-player.x)<34 && Math.abs(t.y-player.y)<45){
 running=false;
 document.getElementById("overlay").classList.remove("hidden");
 document.querySelector("#overlay h1").textContent="GAME OVER!";
 document.querySelector("#overlay p").textContent="Your Score: "+score;
 document.getElementById("start").textContent="PLAY AGAIN";
 }
 });
 traffic=traffic.filter(t=>t.y<H+100);

 if(left)player.x-=7;
 if(right)player.x+=7;
 player.x=Math.max(W/2-roadW*.43,Math.min(W/2+roadW*.43,player.x));

 car(player.x,player.y,"#00d9ff",1.15);

 score++;
 speed=Math.min(13,5+score/1000);

 document.getElementById("score").textContent=score;
 document.getElementById("speed").textContent=Math.floor(speed*20);

 requestAnimationFrame(draw);
}

function startGame(){
 reset();
 draw();
}
document.getElementById("start").onclick=startGame;

function control(id,direction){
 const b=document.getElementById(id);
 b.addEventListener("pointerdown",e=>{
 e.preventDefault();direction(true);
 });
 ["pointerup","pointerleave","pointercancel"].forEach(ev=>
 b.addEventListener(ev,()=>direction(false)));
}
control("left",v=>left=v);
control("right",v=>right=v);

addEventListener("keydown",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=true;
 if(e.key==="ArrowRight"||e.key==="d")right=true;
});
addEventListener("keyup",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=false;
 if(e.key==="ArrowRight"||e.key==="d")right=false;
});
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ultimate Car Racing</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101820;color:white;
 font-family:Arial;overflow:hidden;
}
canvas{display:block;width:100vw;height:100vh}
#hud{
 position:absolute;top:15px;left:15px;
 font-size:18px;font-weight:bold;
 text-shadow:2px 2px 4px black;
}
#controls{
 position:absolute;bottom:25px;width:100%;
 display:flex;justify-content:space-between;
 padding:0 25px;
}
.control{
 width:75px;height:75px;border-radius:50%;
 border:2px solid white;background:#ffffff33;
 color:white;font-size:32px;
}
#overlay{
 position:absolute;inset:0;
 background:#000b;display:flex;
 flex-direction:column;justify-content:center;
 align-items:center;text-align:center;
}
#overlay h1{font-size:35px;color:#ffcc00}
#overlay button{
 padding:14px 35px;border:0;border-radius:12px;
 background:#ffcc00;font-size:20px;font-weight:bold;
}
.hidden{display:none!important}
</style>
</head>
<body>

<canvas id="game"></canvas>

<div id="hud">
 SCORE: <span id="score">0</span><br>
 SPEED: <span id="speed">0</span> KM/H
</div>

<div id="controls">
<button class="control" id="left">◀</button>
<button class="control" id="right">▶</button>
</div>

<div id="overlay">
<h1>🏎️ CAR RACING</h1>
<p>Drive carefully and avoid traffic!</p>
<button id="start">START GAME</button>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
let W,H,roadX,roadW;
function resize(){
 W=canvas.width=innerWidth;
 H=canvas.height=innerHeight;
 roadX=W/2;
 roadW=Math.min(W*.82,650);
}
resize();
addEventListener("resize",resize);

let player,traffic,trees,score,speed,running,frame;
let left=false,right=false;

function reset(){
 player={x:W/2,y:H*.78};
 traffic=[];
 trees=[];
 score=0;speed=5;frame=0;
 running=true;
 document.getElementById("overlay").classList.add("hidden");
}

function car(x,y,color,scale=1){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(scale,scale);
 ctx.fillStyle="#0007";
 ctx.beginPath();
 ctx.ellipse(0,22,25,12,0,0,Math.PI*2);
 ctx.fill();

 ctx.fillStyle="#171717";
 ctx.fillRect(-27,-30,9,55);
 ctx.fillRect(18,-30,9,55);

 let g=ctx.createLinearGradient(-20,0,20,0);
 g.addColorStop(0,"#222");
 g.addColorStop(.5,color);
 g.addColorStop(1,"#222");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.moveTo(-20,28);ctx.lineTo(-25,-12);
 ctx.lineTo(-16,-35);ctx.lineTo(16,-35);
 ctx.lineTo(25,-12);ctx.lineTo(20,28);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#8bdcff";
 ctx.beginPath();
 ctx.moveTo(-15,-10);ctx.lineTo(-12,-29);
 ctx.lineTo(12,-29);ctx.lineTo(15,-10);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#ff3333";
 ctx.fillRect(-18,17,9,6);
 ctx.fillRect(9,17,9,6);
 ctx.restore();
}

function drawTree(x,y,s){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(s,s);
 ctx.fillStyle="#54351d";
 ctx.fillRect(-5,-5,10,35);
 let g=ctx.createRadialGradient(-8,-30,3,0,-20,35);
 g.addColorStop(0,"#7bd45a");
 g.addColorStop(1,"#14512a");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.arc(0,-30,29,0,Math.PI*2);
 ctx.arc(-16,-12,19,0,Math.PI*2);
 ctx.arc(17,-12,19,0,Math.PI*2);
 ctx.fill();
 ctx.restore();
}

function road(){
 let horizon=H*.28;
 let bottom=H;
 let topW=roadW*.35;

 ctx.fillStyle="#6a9b43";
 ctx.fillRect(0,0,W,H);

 // sky
 let sky=ctx.createLinearGradient(0,0,0,horizon);
 sky.addColorStop(0,"#54b5ec");
 sky.addColorStop(1,"#d7efff");
 ctx.fillStyle=sky;
 ctx.fillRect(0,0,W,horizon);

 // distant mountains
 ctx.fillStyle="#54765a";
 ctx.beginPath();
 ctx.moveTo(0,horizon);
 for(let x=0;x<=W;x+=70)
 ctx.lineTo(x,horizon-35-Math.sin(x*.02)*20);
 ctx.lineTo(W,horizon);ctx.fill();

 // road
 ctx.fillStyle="#303238";
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.closePath();ctx.fill();

 // road edges
 ctx.strokeStyle="white";ctx.lineWidth=5;
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.moveTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.stroke();

 // lane markings
 for(let i=0;i<12;i++){
 let p=((i/12+frame*.012)%1);
 let y=horizon+(bottom-horizon)*p*p;
 let width=2+p*5;
 let len=8+p*35;
 ctx.fillStyle="#fff";
 for(let lane of [-1/3,1/3]){
 ctx.fillRect(W/2+roadW*lane,y,width,len);
 }
 }
}

function spawn(){
 let lane=[-.3,0,.3][Math.floor(Math.random()*3)];
 traffic.push({
 x:W/2+roadW*lane,
 y:H*.30,
 color:["#e53935","#2196f3","#ffb300","#eeeeee"][Math.floor(Math.random()*4)],
 scale:.35
 });
}

function draw(){
 if(!running)return;
 frame++;
 ctx.clearRect(0,0,W,H);
 road();

 // roadside trees
 if(frame%35===0){
 trees.push({side:Math.random()<.5?-1:1,y:H*.30,
 size:.5+Math.random()*.8});
 }
 trees.forEach(t=>{
 t.y+=speed*.8;
 let p=(t.y-H*.28)/(H*.72);
 let x=W/2+t.side*(roadW*.55+p*W*.15);
 drawTree(x,t.y,t.size*(.3+p));
 });
 trees=trees.filter(t=>t.y<H+100);

 if(frame%75===0)spawn();

 traffic.forEach(t=>{
 t.y+=speed;
 let p=(t.y-H*.28)/(H*.72);
 let x=t.x+(t.x-W/2)*p*.7;
 car(x,t.y,t.color,.4+p*.65);

 if(Math.abs(x-player.x)<34 && Math.abs(t.y-player.y)<45){
 running=false;
 document.getElementById("overlay").classList.remove("hidden");
 document.querySelector("#overlay h1").textContent="GAME OVER!";
 document.querySelector("#overlay p").textContent="Your Score: "+score;
 document.getElementById("start").textContent="PLAY AGAIN";
 }
 });
 traffic=traffic.filter(t=>t.y<H+100);

 if(left)player.x-=7;
 if(right)player.x+=7;
 player.x=Math.max(W/2-roadW*.43,Math.min(W/2+roadW*.43,player.x));

 car(player.x,player.y,"#00d9ff",1.15);

 score++;
 speed=Math.min(13,5+score/1000);

 document.getElementById("score").textContent=score;
 document.getElementById("speed").textContent=Math.floor(speed*20);

 requestAnimationFrame(draw);
}

function startGame(){
 reset();
 draw();
}
document.getElementById("start").onclick=startGame;

function control(id,direction){
 const b=document.getElementById(id);
 b.addEventListener("pointerdown",e=>{
 e.preventDefault();direction(true);
 });
 ["pointerup","pointerleave","pointercancel"].forEach(ev=>
 b.addEventListener(ev,()=>direction(false)));
}
control("left",v=>left=v);
control("right",v=>right=v);

addEventListener("keydown",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=true;
 if(e.key==="ArrowRight"||e.key==="d")right=true;
});
addEventListener("keyup",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=false;
 if(e.key==="ArrowRight"||e.key==="d")right=false;
});
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ultimate Car Racing</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101820;color:white;
 font-family:Arial;overflow:hidden;
}
canvas{display:block;width:100vw;height:100vh}
#hud{
 position:absolute;top:15px;left:15px;
 font-size:18px;font-weight:bold;
 text-shadow:2px 2px 4px black;
}
#controls{
 position:absolute;bottom:25px;width:100%;
 display:flex;justify-content:space-between;
 padding:0 25px;
}
.control{
 width:75px;height:75px;border-radius:50%;
 border:2px solid white;background:#ffffff33;
 color:white;font-size:32px;
}
#overlay{
 position:absolute;inset:0;
 background:#000b;display:flex;
 flex-direction:column;justify-content:center;
 align-items:center;text-align:center;
}
#overlay h1{font-size:35px;color:#ffcc00}
#overlay button{
 padding:14px 35px;border:0;border-radius:12px;
 background:#ffcc00;font-size:20px;font-weight:bold;
}
.hidden{display:none!important}
</style>
</head>
<body>

<canvas id="game"></canvas>

<div id="hud">
 SCORE: <span id="score">0</span><br>
 SPEED: <span id="speed">0</span> KM/H
</div>

<div id="controls">
<button class="control" id="left">◀</button>
<button class="control" id="right">▶</button>
</div>

<div id="overlay">
<h1>🏎️ CAR RACING</h1>
<p>Drive carefully and avoid traffic!</p>
<button id="start">START GAME</button>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
let W,H,roadX,roadW;
function resize(){
 W=canvas.width=innerWidth;
 H=canvas.height=innerHeight;
 roadX=W/2;
 roadW=Math.min(W*.82,650);
}
resize();
addEventListener("resize",resize);

let player,traffic,trees,score,speed,running,frame;
let left=false,right=false;

function reset(){
 player={x:W/2,y:H*.78};
 traffic=[];
 trees=[];
 score=0;speed=5;frame=0;
 running=true;
 document.getElementById("overlay").classList.add("hidden");
}

function car(x,y,color,scale=1){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(scale,scale);
 ctx.fillStyle="#0007";
 ctx.beginPath();
 ctx.ellipse(0,22,25,12,0,0,Math.PI*2);
 ctx.fill();

 ctx.fillStyle="#171717";
 ctx.fillRect(-27,-30,9,55);
 ctx.fillRect(18,-30,9,55);

 let g=ctx.createLinearGradient(-20,0,20,0);
 g.addColorStop(0,"#222");
 g.addColorStop(.5,color);
 g.addColorStop(1,"#222");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.moveTo(-20,28);ctx.lineTo(-25,-12);
 ctx.lineTo(-16,-35);ctx.lineTo(16,-35);
 ctx.lineTo(25,-12);ctx.lineTo(20,28);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#8bdcff";
 ctx.beginPath();
 ctx.moveTo(-15,-10);ctx.lineTo(-12,-29);
 ctx.lineTo(12,-29);ctx.lineTo(15,-10);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#ff3333";
 ctx.fillRect(-18,17,9,6);
 ctx.fillRect(9,17,9,6);
 ctx.restore();
}

function drawTree(x,y,s){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(s,s);
 ctx.fillStyle="#54351d";
 ctx.fillRect(-5,-5,10,35);
 let g=ctx.createRadialGradient(-8,-30,3,0,-20,35);
 g.addColorStop(0,"#7bd45a");
 g.addColorStop(1,"#14512a");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.arc(0,-30,29,0,Math.PI*2);
 ctx.arc(-16,-12,19,0,Math.PI*2);
 ctx.arc(17,-12,19,0,Math.PI*2);
 ctx.fill();
 ctx.restore();
}

function road(){
 let horizon=H*.28;
 let bottom=H;
 let topW=roadW*.35;

 ctx.fillStyle="#6a9b43";
 ctx.fillRect(0,0,W,H);

 // sky
 let sky=ctx.createLinearGradient(0,0,0,horizon);
 sky.addColorStop(0,"#54b5ec");
 sky.addColorStop(1,"#d7efff");
 ctx.fillStyle=sky;
 ctx.fillRect(0,0,W,horizon);

 // distant mountains
 ctx.fillStyle="#54765a";
 ctx.beginPath();
 ctx.moveTo(0,horizon);
 for(let x=0;x<=W;x+=70)
 ctx.lineTo(x,horizon-35-Math.sin(x*.02)*20);
 ctx.lineTo(W,horizon);ctx.fill();

 // road
 ctx.fillStyle="#303238";
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.closePath();ctx.fill();

 // road edges
 ctx.strokeStyle="white";ctx.lineWidth=5;
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.moveTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.stroke();

 // lane markings
 for(let i=0;i<12;i++){
 let p=((i/12+frame*.012)%1);
 let y=horizon+(bottom-horizon)*p*p;
 let width=2+p*5;
 let len=8+p*35;
 ctx.fillStyle="#fff";
 for(let lane of [-1/3,1/3]){
 ctx.fillRect(W/2+roadW*lane,y,width,len);
 }
 }
}

function spawn(){
 let lane=[-.3,0,.3][Math.floor(Math.random()*3)];
 traffic.push({
 x:W/2+roadW*lane,
 y:H*.30,
 color:["#e53935","#2196f3","#ffb300","#eeeeee"][Math.floor(Math.random()*4)],
 scale:.35
 });
}

function draw(){
 if(!running)return;
 frame++;
 ctx.clearRect(0,0,W,H);
 road();

 // roadside trees
 if(frame%35===0){
 trees.push({side:Math.random()<.5?-1:1,y:H*.30,
 size:.5+Math.random()*.8});
 }
 trees.forEach(t=>{
 t.y+=speed*.8;
 let p=(t.y-H*.28)/(H*.72);
 let x=W/2+t.side*(roadW*.55+p*W*.15);
 drawTree(x,t.y,t.size*(.3+p));
 });
 trees=trees.filter(t=>t.y<H+100);

 if(frame%75===0)spawn();

 traffic.forEach(t=>{
 t.y+=speed;
 let p=(t.y-H*.28)/(H*.72);
 let x=t.x+(t.x-W/2)*p*.7;
 car(x,t.y,t.color,.4+p*.65);

 if(Math.abs(x-player.x)<34 && Math.abs(t.y-player.y)<45){
 running=false;
 document.getElementById("overlay").classList.remove("hidden");
 document.querySelector("#overlay h1").textContent="GAME OVER!";
 document.querySelector("#overlay p").textContent="Your Score: "+score;
 document.getElementById("start").textContent="PLAY AGAIN";
 }
 });
 traffic=traffic.filter(t=>t.y<H+100);

 if(left)player.x-=7;
 if(right)player.x+=7;
 player.x=Math.max(W/2-roadW*.43,Math.min(W/2+roadW*.43,player.x));

 car(player.x,player.y,"#00d9ff",1.15);

 score++;
 speed=Math.min(13,5+score/1000);

 document.getElementById("score").textContent=score;
 document.getElementById("speed").textContent=Math.floor(speed*20);

 requestAnimationFrame(draw);
}

function startGame(){
 reset();
 draw();
}
document.getElementById("start").onclick=startGame;

function control(id,direction){
 const b=document.getElementById(id);
 b.addEventListener("pointerdown",e=>{
 e.preventDefault();direction(true);
 });
 ["pointerup","pointerleave","pointercancel"].forEach(ev=>
 b.addEventListener(ev,()=>direction(false)));
}
control("left",v=>left=v);
control("right",v=>right=v);

addEventListener("keydown",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=true;
 if(e.key==="ArrowRight"||e.key==="d")right=true;
});
addEventListener("keyup",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=false;
 if(e.key==="ArrowRight"||e.key==="d")right=false;
});
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ultimate Car Racing</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101820;color:white;
 font-family:Arial;overflow:hidden;
}
canvas{display:block;width:100vw;height:100vh}
#hud{
 position:absolute;top:15px;left:15px;
 font-size:18px;font-weight:bold;
 text-shadow:2px 2px 4px black;
}
#controls{
 position:absolute;bottom:25px;width:100%;
 display:flex;justify-content:space-between;
 padding:0 25px;
}
.control{
 width:75px;height:75px;border-radius:50%;
 border:2px solid white;background:#ffffff33;
 color:white;font-size:32px;
}
#overlay{
 position:absolute;inset:0;
 background:#000b;display:flex;
 flex-direction:column;justify-content:center;
 align-items:center;text-align:center;
}
#overlay h1{font-size:35px;color:#ffcc00}
#overlay button{
 padding:14px 35px;border:0;border-radius:12px;
 background:#ffcc00;font-size:20px;font-weight:bold;
}
.hidden{display:none!important}
</style>
</head>
<body>

<canvas id="game"></canvas>

<div id="hud">
 SCORE: <span id="score">0</span><br>
 SPEED: <span id="speed">0</span> KM/H
</div>

<div id="controls">
<button class="control" id="left">◀</button>
<button class="control" id="right">▶</button>
</div>

<div id="overlay">
<h1>🏎️ CAR RACING</h1>
<p>Drive carefully and avoid traffic!</p>
<button id="start">START GAME</button>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
let W,H,roadX,roadW;
function resize(){
 W=canvas.width=innerWidth;
 H=canvas.height=innerHeight;
 roadX=W/2;
 roadW=Math.min(W*.82,650);
}
resize();
addEventListener("resize",resize);

let player,traffic,trees,score,speed,running,frame;
let left=false,right=false;

function reset(){
 player={x:W/2,y:H*.78};
 traffic=[];
 trees=[];
 score=0;speed=5;frame=0;
 running=true;
 document.getElementById("overlay").classList.add("hidden");
}

function car(x,y,color,scale=1){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(scale,scale);
 ctx.fillStyle="#0007";
 ctx.beginPath();
 ctx.ellipse(0,22,25,12,0,0,Math.PI*2);
 ctx.fill();

 ctx.fillStyle="#171717";
 ctx.fillRect(-27,-30,9,55);
 ctx.fillRect(18,-30,9,55);

 let g=ctx.createLinearGradient(-20,0,20,0);
 g.addColorStop(0,"#222");
 g.addColorStop(.5,color);
 g.addColorStop(1,"#222");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.moveTo(-20,28);ctx.lineTo(-25,-12);
 ctx.lineTo(-16,-35);ctx.lineTo(16,-35);
 ctx.lineTo(25,-12);ctx.lineTo(20,28);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#8bdcff";
 ctx.beginPath();
 ctx.moveTo(-15,-10);ctx.lineTo(-12,-29);
 ctx.lineTo(12,-29);ctx.lineTo(15,-10);
 ctx.closePath();ctx.fill();

 ctx.fillStyle="#ff3333";
 ctx.fillRect(-18,17,9,6);
 ctx.fillRect(9,17,9,6);
 ctx.restore();
}

function drawTree(x,y,s){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(s,s);
 ctx.fillStyle="#54351d";
 ctx.fillRect(-5,-5,10,35);
 let g=ctx.createRadialGradient(-8,-30,3,0,-20,35);
 g.addColorStop(0,"#7bd45a");
 g.addColorStop(1,"#14512a");
 ctx.fillStyle=g;
 ctx.beginPath();
 ctx.arc(0,-30,29,0,Math.PI*2);
 ctx.arc(-16,-12,19,0,Math.PI*2);
 ctx.arc(17,-12,19,0,Math.PI*2);
 ctx.fill();
 ctx.restore();
}

function road(){
 let horizon=H*.28;
 let bottom=H;
 let topW=roadW*.35;

 ctx.fillStyle="#6a9b43";
 ctx.fillRect(0,0,W,H);

 // sky
 let sky=ctx.createLinearGradient(0,0,0,horizon);
 sky.addColorStop(0,"#54b5ec");
 sky.addColorStop(1,"#d7efff");
 ctx.fillStyle=sky;
 ctx.fillRect(0,0,W,horizon);

 // distant mountains
 ctx.fillStyle="#54765a";
 ctx.beginPath();
 ctx.moveTo(0,horizon);
 for(let x=0;x<=W;x+=70)
 ctx.lineTo(x,horizon-35-Math.sin(x*.02)*20);
 ctx.lineTo(W,horizon);ctx.fill();

 // road
 ctx.fillStyle="#303238";
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.closePath();ctx.fill();

 // road edges
 ctx.strokeStyle="white";ctx.lineWidth=5;
 ctx.beginPath();
 ctx.moveTo(W/2-topW/2,horizon);
 ctx.lineTo(W/2-roadW/2,bottom);
 ctx.moveTo(W/2+topW/2,horizon);
 ctx.lineTo(W/2+roadW/2,bottom);
 ctx.stroke();

 // lane markings
 for(let i=0;i<12;i++){
 let p=((i/12+frame*.012)%1);
 let y=horizon+(bottom-horizon)*p*p;
 let width=2+p*5;
 let len=8+p*35;
 ctx.fillStyle="#fff";
 for(let lane of [-1/3,1/3]){
 ctx.fillRect(W/2+roadW*lane,y,width,len);
 }
 }
}

function spawn(){
 let lane=[-.3,0,.3][Math.floor(Math.random()*3)];
 traffic.push({
 x:W/2+roadW*lane,
 y:H*.30,
 color:["#e53935","#2196f3","#ffb300","#eeeeee"][Math.floor(Math.random()*4)],
 scale:.35
 });
}

function draw(){
 if(!running)return;
 frame++;
 ctx.clearRect(0,0,W,H);
 road();

 // roadside trees
 if(frame%35===0){
 trees.push({side:Math.random()<.5?-1:1,y:H*.30,
 size:.5+Math.random()*.8});
 }
 trees.forEach(t=>{
 t.y+=speed*.8;
 let p=(t.y-H*.28)/(H*.72);
 let x=W/2+t.side*(roadW*.55+p*W*.15);
 drawTree(x,t.y,t.size*(.3+p));
 });
 trees=trees.filter(t=>t.y<H+100);

 if(frame%75===0)spawn();

 traffic.forEach(t=>{
 t.y+=speed;
 let p=(t.y-H*.28)/(H*.72);
 let x=t.x+(t.x-W/2)*p*.7;
 car(x,t.y,t.color,.4+p*.65);

 if(Math.abs(x-player.x)<34 && Math.abs(t.y-player.y)<45){
 running=false;
 document.getElementById("overlay").classList.remove("hidden");
 document.querySelector("#overlay h1").textContent="GAME OVER!";
 document.querySelector("#overlay p").textContent="Your Score: "+score;
 document.getElementById("start").textContent="PLAY AGAIN";
 }
 });
 traffic=traffic.filter(t=>t.y<H+100);

 if(left)player.x-=7;
 if(right)player.x+=7;
 player.x=Math.max(W/2-roadW*.43,Math.min(W/2+roadW*.43,player.x));

 car(player.x,player.y,"#00d9ff",1.15);

 score++;
 speed=Math.min(13,5+score/1000);

 document.getElementById("score").textContent=score;
 document.getElementById("speed").textContent=Math.floor(speed*20);

 requestAnimationFrame(draw);
}

function startGame(){
 reset();
 draw();
}
document.getElementById("start").onclick=startGame;

function control(id,direction){
 const b=document.getElementById(id);
 b.addEventListener("pointerdown",e=>{
 e.preventDefault();direction(true);
 });
 ["pointerup","pointerleave","pointercancel"].forEach(ev=>
 b.addEventListener(ev,()=>direction(false)));
}
control("left",v=>left=v);
control("right",v=>right=v);

addEventListener("keydown",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=true;
 if(e.key==="ArrowRight"||e.key==="d")right=true;
});
addEventListener("keyup",e=>{
 if(e.key==="ArrowLeft"||e.key==="a")left=false;
 if(e.key==="ArrowRight"||e.key==="d")right=false;
});
</script>
</body>
</html>
