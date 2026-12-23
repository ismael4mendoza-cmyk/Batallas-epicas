<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Duelo de Leyendas</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#10121b;color:#fff;font-family:Arial,sans-serif;overflow:hidden;touch-action:none}
#game{display:block;width:100vw;height:100vh;background:linear-gradient(#202944 0%,#111522 68%,#080a10 68%)}
#hud{position:fixed;top:10px;left:0;width:100%;display:flex;justify-content:space-between;padding:0 12px;gap:12px;pointer-events:none}
.panel{width:43%;text-align:center;text-shadow:0 2px 3px #000;font-weight:bold}.name{font-size:14px;margin-bottom:5px}
.bar{height:14px;background:#4b1e2b;border:2px solid #ddd;border-radius:10px;overflow:hidden}.life{height:100%;background:linear-gradient(90deg,#30db72,#a8f05c);width:100%;transition:width .15s}
#message{position:fixed;top:22%;width:100%;text-align:center;font-size:clamp(22px,6vw,38px);font-weight:900;text-shadow:0 3px 5px #000;pointer-events:none}
#controls{position:fixed;bottom:14px;width:100%;display:flex;justify-content:space-between;padding:0 14px;align-items:end}
.pad,.actions{display:flex;gap:8px;align-items:end}.btn{border:2px solid #ffffff88;background:#26334ddd;color:white;border-radius:14px;min-width:54px;height:55px;font-size:18px;font-weight:bold;box-shadow:0 4px 0 #090d18;touch-action:none}
.btn:active{transform:translateY(3px);box-shadow:0 1px 0 #090d18;background:#526b9c}
.btn.power{background:#7a2e91dd;min-width:64px;height:64px;font-size:13px}
#restart{position:fixed;top:58%;left:50%;transform:translateX(-50%);display:none;background:#f3b23c;color:#161616;border:0;padding:12px 22px;border-radius:12px;font-weight:bold;font-size:16px}
#hint{position:fixed;bottom:91px;width:100%;text-align:center;color:#c9d1e8;font-size:11px;pointer-events:none}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud">
 <div class="panel"><div class="name" id="pname">NINJA SOMBRA</div><div class="bar"><div class="life" id="phealth"></div></div></div>
 <div class="panel"><div class="name" id="ename">GUARDIÁN ÍGNEO</div><div class="bar"><div class="life" id="ehealth"></div></div></div>
</div>
<div id="message">DUelo DE LEYENDAS</div>
<div id="hint">Muévete, salta, golpea y usa tu poder especial</div>
<div id="controls">
 <div class="pad">
  <button class="btn" data-key="left">◀</button><button class="btn" data-key="right">▶</button><button class="btn" data-key="jump">⬆</button>
 </div>
 <div class="actions">
  <button class="btn" data-key="hit">GOLPE</button><button class="btn power" data-key="power">PODER<br>ESPECIAL</button>
 </div>
</div>
<button id="restart">JUGAR OTRA VEZ</button>
<script>
(()=>{
const c=document.getElementById('game'),ctx=c.getContext('2d');
let W=0,H=0,ground=0,last=0,ended=false,flash=0;
function resize(){W=c.width=innerWidth*devicePixelRatio;H=c.height=innerHeight*devicePixelRatio;ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);W=innerWidth;H=innerHeight;ground=H*.70}
addEventListener('resize',resize);resize();
const fighters=[
 {name:'NINJA SOMBRA',color:'#48c6dc',accent:'#e4faff',x:W*.24,hp:100,face:1,vx:0,vy:0,attack:0,cool:0,power:0},
 {name:'GUARDIÁN ÍGNEO',color:'#e65a36',accent:'#ffd06a',x:W*.76,hp:100,face:-1,vx:0,vy:0,attack:0,cool:0,power:0}
];
let p=fighters[0],e=fighters[1],keys={};
function reset(){fighters.forEach((f,i)=>{f.x=i?W*.76:W*.24;f.hp=100;f.vx=f.vy=f.attack=f.cool=f.power=0});ended=false;document.getElementById('restart').style.display='none';msg('¡PELEA!');}
function msg(t){document.getElementById('message').textContent=t}
function drawF(f){
 const y=ground-(f.y||0),x=f.x;
 ctx.save();ctx.translate(x,y);ctx.scale(f.face,1);
 ctx.fillStyle='#0008';ctx.beginPath();ctx.ellipse(0,2,25,6,0,0,Math.PI*2);ctx.fill();
 // legs and torso
 ctx.fillStyle=f.color;ctx.fillRect(-13,-54,26,34);
 ctx.fillStyle='#202536';ctx.fillRect(-12,-23,10,22);ctx.fillRect(3,-23,10,22);
 ctx.fillStyle=f.accent;ctx.fillRect(-14,-58,28,7);
 // head and mask
 ctx.fillStyle='#e9b995';ctx.beginPath();ctx.arc(0,-68,13,0,Math.PI*2);ctx.fill();
 ctx.fillStyle=f.color;ctx.fillRect(-14,-77,28,9);ctx.fillRect(-15,-68,30,5);
 ctx.fillStyle='#fff';ctx.fillRect(3,-70,5,3);
 // arm / attack
 ctx.fillStyle=f.color;ctx.save();ctx.translate(8,-48);
 let reach=f.attack>0?28:0;ctx.fillRect(0,-5,18+reach,10);ctx.restore();
 if(f.power>0){ctx.globalAlpha=.65;ctx.fillStyle=f.accent;ctx.beginPath();ctx.arc(0,-47,34+Math.random()*3,0,Math.PI*2);ctx.fill()}
 ctx.restore();
}
function projectile(x,y,dir,color){ctx.fillStyle=color;ctx.shadowBlur=18;ctx.shadowColor=color;ctx.beginPath();ctx.arc(x,y,12,0,Math.PI*2);ctx.fill();ctx.shadowBlur=0}
function update(dt){
 if(ended)return;
 p.face=e.x>p.x?1:-1;e.face=p.x>e.x?1:-1;
 if(keys.left)p.vx=-250;if(keys.right)p.vx=250;
 if(!keys.left&&!keys.right)p.vx*=.78;
 p.x+=p.vx*dt;p.x=Math.max(25,Math.min(W-25,p.x));
 if(keys.jump&&!p.y&&!p.jumped){p.vy=590;p.jumped=true}
 if(p.vy||p.y){p.y=(p.y||0)+p.vy*dt;p.vy-=1450*dt;if(p.y<=0){p.y=0;p.vy=0;p.jumped=false}}
 if(keys.hit&&p.cool<=0){p.attack=.18;p.cool=.42;if(Math.abs(p.x-e.x)<100&&Math.abs((p.y||0)-(e.y||0))<65){e.hp=Math.max(0,e.hp-8)}}
 if(keys.power&&p.power<=0){p.power=0.45;p.cool=.7; if(Math.abs(p.x-e.x)<W*.62)e.hp=Math.max(0,e.hp-19)}
 // simple opponent
 e.vx=(p.x-e.x>70? -90:p.x-e.x< -70?90:0);e.x+=e.vx*dt;e.x=Math.max(25,Math.min(W-25,e.x));
 e.cool-=dt;p.cool-=dt;p.attack=Math.max(0,p.attack-dt);p.power=Math.max(0,p.power-dt);
 if(e.cool<=0&&Math.abs(p.x-e.x)<78){p.hp=Math.max(0,p.hp-5);e.cool=.9;flash=.12}
 document.getElementById('phealth').style.width=p.hp+'%';document.getElementById('ehealth').style.width=e.hp+'%';
 if(e.hp<=0||p.hp<=0){ended=true;msg(e.hp<=0?'¡VICTORIA!':'¡INTÉNTALO OTRA VEZ!');document.getElementById('restart').style.display='block'}
}
function draw(){
 ctx.clearRect(0,0,W,H);
 // moon and skyline
 ctx.fillStyle='#d5e8ff';ctx.globalAlpha=.75;ctx.beginPath();ctx.arc(W*.78,H*.16,23,0,Math.PI*2);ctx.fill();ctx.globalAlpha=1;
 for(let i=0;i<12;i++){let bw=W/10;ctx.fillStyle=i%2?'#171e31':'#1c263d';ctx.fillRect(i*bw,ground-75-(i%3)*35,bw-3,110)}
 ctx.fillStyle='#35394a';ctx.fillRect(0,ground,W,H-ground);
 ctx.fillStyle='#62677a';ctx.fillRect(0,ground,W,4);
 for(let i=0;i<W;i+=45){ctx.fillStyle='#ffffff12';ctx.fillRect(i,ground+22,2,30)}
 drawF(p);drawF(e);
 if(p.power>0)projectile(p.x+p.face*45,ground-48-(p.y||0),p.face,p.accent);
 if(flash>0){ctx.fillStyle='#fff4';ctx.fillRect(0,0,W,H);flash-=.016}
}
function loop(t){let dt=Math.min(.032,(t-last)/1000||0);last=t;update(dt);draw();requestAnimationFrame(loop)}
requestAnimationFrame(loop);
document.querySelectorAll('[data-key]').forEach(b=>{
 const k=b.dataset.key;
 const down=e=>{e.preventDefault();keys[k]=true};
 const up=e=>{e.preventDefault();keys[k]=false};
 b.addEventListener('pointerdown',down);b.addEventListener('pointerup',up);b.addEventListener('pointerleave',up);b.addEventListener('pointercancel',up);
});
document.getElementById('restart').onclick=reset;
addEventListener('keydown',e=>{let map={ArrowLeft:'left',ArrowRight:'right',ArrowUp:'jump',z:'hit',x:'power'};if(map[e.key])keys[map[e.key]]=true});
addEventListener('keyup',e=>{let map={ArrowLeft:'left',ArrowRight:'right',ArrowUp:'jump',z:'hit',x:'power'};if(map[e.key])keys[map[e.key]]=false});
})();
</script>
</body></html>
