# cr7-rumo-a-lend4
<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<meta name="theme-color" content="#071b12">
<title>CR7 — Rumo à Lenda</title>
<style>
:root{--lime:#b7ff38;--dark:#071b12;--panel:rgba(4,15,11,.86)}
*{box-sizing:border-box}
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#071b12;font-family:system-ui,sans-serif;color:white;touch-action:none}
canvas{display:block}
#hud{position:fixed;inset:0;pointer-events:none}
.top{position:absolute;top:8px;left:50%;transform:translateX(-50%);display:flex;align-items:center;gap:10px;background:var(--panel);border:1px solid #ffffff35;border-radius:16px;padding:7px 14px;backdrop-filter:blur(8px);min-width:230px;justify-content:center}
.team{font-size:11px;font-weight:900;letter-spacing:1px;color:#d6e6d9}
.score{font-size:25px;font-weight:950;letter-spacing:2px}
.clock{font-size:12px;color:var(--lime);font-weight:900;margin-left:8px}
#status{position:absolute;top:62px;left:50%;transform:translateX(-50%);font-size:11px;font-weight:900;background:#06140fcc;padding:6px 12px;border-radius:20px;white-space:nowrap}
#controls{position:absolute;inset:auto 0 max(12px,env(safe-area-inset-bottom)) 0;display:flex;justify-content:space-between;align-items:end;padding:0 16px;gap:12px}
.pad{display:grid;grid-template-columns:48px 48px 48px;grid-template-rows:48px 48px 48px;gap:4px;pointer-events:auto}
.ctrl{border:1px solid #ffffff55;background:#10281ddd;color:white;border-radius:14px;font-weight:900;font-size:18px;box-shadow:0 4px 0 #0006;touch-action:none;user-select:none}
.ctrl:active,.ctrl.down{background:var(--lime);color:#10200e;transform:translateY(2px)}
#up{grid-column:2;grid-row:1}#left{grid-column:1;grid-row:2}#down{grid-column:2;grid-row:2}#right{grid-column:3;grid-row:2}
.actions{display:grid;grid-template-columns:repeat(2,minmax(64px,78px));gap:8px;pointer-events:auto}
.action{height:60px;border:2px solid #ffffff55;border-radius:17px;color:white;font-weight:950;font-size:10px;letter-spacing:.5px;box-shadow:0 5px 0 #0007;touch-action:none}
.action small{display:block;font-size:19px;line-height:22px}
#pass{background:linear-gradient(145deg,#1478df,#06418c)}
#shoot{background:linear-gradient(145deg,#f04a36,#a51c17)}
#sprint{background:linear-gradient(145deg,#20a85c,#096236)}
#dribble{background:linear-gradient(145deg,#8d4ce8,#4c1b9b)}
#menu{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:linear-gradient(180deg,#04130de8,#04130d9c);z-index:5;padding:18px}
.card{width:min(440px,100%);background:rgba(5,20,13,.96);border:1px solid #b7ff3855;border-radius:25px;padding:24px 20px;text-align:center;box-shadow:0 20px 70px #0009}
.logo{font-size:12px;color:var(--lime);font-weight:950;letter-spacing:4px}
.card h1{font-size:clamp(29px,7vw,46px);line-height:1;margin:10px 0}
.card p{color:#c6d5ca;font-size:13px;line-height:1.5}
.start{border:0;background:var(--lime);color:#10200e;font-weight:950;font-size:16px;padding:15px;border-radius:15px;width:100%;margin-top:10px}
.hint{font-size:10px!important;color:#91a899!important}
#toast{position:absolute;left:50%;top:43%;transform:translate(-50%,-50%);font-size:clamp(20px,5vw,30px);font-weight:1000;color:var(--lime);text-shadow:0 3px 12px #000;opacity:0;transition:opacity .2s;white-space:nowrap}
#rotate{display:none;position:fixed;inset:0;z-index:10;background:#071b12;color:white;align-items:center;justify-content:center;text-align:center;padding:30px;font-weight:900}
@media(orientation:portrait){
 #rotate{display:flex}
}
@media(orientation:landscape){
 #controls{padding:0 18px 10px}
 .pad{transform:scale(.88);transform-origin:bottom left}
 .actions{grid-template-columns:repeat(4,68px);gap:6px}
 .action{height:55px}
 .top{top:5px}
 #status{top:49px}
}
@media(min-width:850px){
 #controls{padding:0 5vw 18px}
 .pad{transform:scale(1.05);transform-origin:bottom left}
 .actions{grid-template-columns:repeat(4,82px)}
 .action{height:66px}
}
</style>
</head>
<body>
<div id="rotate">📱<br><br>VIRE O CELULAR PARA JOGAR NA HORIZONTAL</div>

<div id="hud">
 <div class="top">
  <span class="team">CR7 FC</span>
  <span class="score" id="score">0 - 0</span>
  <span class="team">RIVAIS</span>
  <span class="clock" id="clock">02:00</span>
 </div>
 <div id="status">PEGUE A BOLA E ATAQUE!</div>
 <div id="toast"></div>

 <div id="controls">
  <div class="pad">
   <button class="ctrl" id="up">▲</button>
   <button class="ctrl" id="left">◀</button>
   <button class="ctrl" id="down">▼</button>
   <button class="ctrl" id="right">▶</button>
  </div>
  <div class="actions">
   <button class="action" id="pass"><small>➜</small>TOCAR</button>
   <button class="action" id="shoot"><small>⚽</small>CHUTAR</button>
   <button class="action" id="sprint"><small>⚡</small>CORRER</button>
   <button class="action" id="dribble"><small>↝</small>DRIBLAR</button>
  </div>
 </div>
</div>

<div id="menu">
 <div class="card">
  <div class="logo">MODO CARREIRA • 3D</div>
  <h1>CR7<br>RUMO À LENDA</h1>
  <p>Entre em campo, drible os rivais, faça tabelas e marque gols. Agora há dois gols, dois goleiros e adversários que tentam roubar a bola.</p>
  <button class="start" id="start">JOGAR AGORA</button>
  <p class="hint">Jogue na horizontal • requer internet para carregar o motor 3D.</p>
 </div>
</div>

<script type="importmap">
{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"}}
</script>

<script type="module">
import * as THREE from 'three';

const scene=new THREE.Scene();
scene.background=new THREE.Color(0x8bc9ed);
scene.fog=new THREE.Fog(0x8bc9ed,48,105);

const camera=new THREE.PerspectiveCamera(57,innerWidth/innerHeight,.1,180);
const renderer=new THREE.WebGLRenderer({antialias:true,powerPreference:'high-performance'});
renderer.setPixelRatio(Math.min(devicePixelRatio,1.6));
renderer.setSize(innerWidth,innerHeight);
renderer.shadowMap.enabled=true;
renderer.shadowMap.type=THREE.PCFSoftShadowMap;
renderer.outputColorSpace=THREE.SRGBColorSpace;
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xffffff,0x315b3d,2.1));
const sun=new THREE.DirectionalLight(0xffffff,2.3);
sun.position.set(-8,20,12);
sun.castShadow=true;
sun.shadow.mapSize.set(1024,1024);
scene.add(sun);

const mat=(c,r=.8)=>new THREE.MeshStandardMaterial({color:c,roughness:r});
const grass=mat(0x238442),white=mat(0xf5f5f0),black=mat(0x171b20);
const skin=mat(0xb8794e),red=mat(0xe83d36),yellow=mat(0xffd82e);

const field=new THREE.Mesh(new THREE.PlaneGeometry(34,54),grass);
field.rotation.x=-Math.PI/2;
field.position.y=-.06;
field.receiveShadow=true;
scene.add(field);

for(let z=-24;z<26;z+=6){
 const stripe=new THREE.Mesh(new THREE.PlaneGeometry(34,6),mat((Math.round((z+24)/6)%2)?0x258a45:0x207b3d));
 stripe.rotation.x=-Math.PI/2;
 stripe.position.set(0,-.045,z+3);
 scene.add(stripe);
}
function line(x,z,w,h){
 const m=new THREE.Mesh(new THREE.PlaneGeometry(w,h),white);
 m.rotation.x=-Math.PI/2;
 m.position.set(x,.006,z);
 scene.add(m);
}
line(0,-26,34,.16);line(0,26,34,.16);
line(-17,0,.16,52);line(17,0,.16,52);
line(0,0,34,.13);
line(0,-19,16,.13);line(0,19,16,.13);
line(-8,-22,.13,6);line(8,-22,.13,6);
line(-8,22,.13,6);line(8,22,.13,6);

const circle=new THREE.Mesh(new THREE.RingGeometry(5.9,6.05,64),white);
circle.rotation.x=-Math.PI/2;circle.position.y=.012;scene.add(circle);
const centerSpot=new THREE.Mesh(new THREE.CircleGeometry(.13,20),white);
centerSpot.rotation.x=-Math.PI/2;centerSpot.position.y=.015;scene.add(centerSpot);

function box(w,h,d,material,x,y,z,parent=scene){
 const o=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),material);
 o.position.set(x,y,z);o.castShadow=true;o.receiveShadow=true;parent.add(o);return o;
}

function makeGoal(z,dir){
 const g=new THREE.Group();
 const netMat=new THREE.MeshStandardMaterial({color:0xe8eeee,wireframe:true,transparent:true,opacity:.55});
 const depth=1.25;
 box(.16,2.5,.16,white,-3.2,1.25,z,g);
 box(.16,2.5,.16,white,3.2,1.25,z,g);
 box(6.5,.16,.16,white,0,2.5,z,g);
 // Rede de fundo e laterais
 box(6.3,2.35,.035,netMat,0,1.2,z+dir*depth,g);
 box(.035,2.35,depth,netMat,-3.15,1.2,z+dir*depth/2,g);
 box(.035,2.35,depth,netMat,3.15,1.2,z+dir*depth/2,g);
 box(6.3,.035,depth,netMat,0,2.35,z+dir*depth/2,g);
 for(let x=-3;x<=3;x+=.5)box(.018,2.3,.018,white,x,1.15,z+dir*depth,g);
 for(let y=.3;y<2.4;y+=.4)box(6.2,.018,.018,white,0,y,z+dir*depth,g);
 return g;
}
makeGoal(-26,1);
makeGoal(26,-1);

function makePlayer(color,number=7,isHero=false){
 const root=new THREE.Group();
 scene.add(root);
 const shirt=mat(color),shorts=mat(isHero?0xeeeeee:0x17243b);
 const sock=mat(isHero?0xffffff:0x17243b);
 const torso=new THREE.Mesh(new THREE.CylinderGeometry(.38,.48,.9,12),shirt);
 torso.position.y=1.35;torso.castShadow=true;root.add(torso);
 const head=new THREE.Mesh(new THREE.SphereGeometry(.27,14,12),skin);
 head.position.y=2.02;head.castShadow=true;root.add(head);
 const hair=new THREE.Mesh(new THREE.SphereGeometry(.275,12,8,0,Math.PI*2,0,Math.PI*.48),black);
 hair.position.y=2.13;root.add(hair);
 const shortsMesh=new THREE.Mesh(new THREE.BoxGeometry(.65,.25,.42),shorts);
 shortsMesh.position.y=.91;root.add(shortsMesh);
 const limbs=[];
 for(const side of [-1,1]){
  const arm=new THREE.Mesh(new THREE.CapsuleGeometry(.105,.48,4,8),skin);
  arm.position.set(side*.48,1.37,0);arm.rotation.z=side*.18;root.add(arm);
  const legPivot=new THREE.Group();
  legPivot.position.set(side*.2,.83,0);root.add(legPivot);
  const leg=new THREE.Mesh(new THREE.CapsuleGeometry(.13,.56,4,8),sock);
  leg.position.y=-.34;legPivot.add(leg);
  const shoe=new THREE.Mesh(new THREE.BoxGeometry(.23,.12,.38),black);
  shoe.position.set(0,-.67,-.08);legPivot.add(shoe);
  limbs.push(legPivot);
 }
 const badge=new THREE.Mesh(new THREE.BoxGeometry(.25,.22,.025),mat(0xffd82e));
 badge.position.set(0,1.5,-.39);root.add(badge);
 root.userData={limbs,phase:Math.random()*6,isHero};
 return root;
}

const hero=makePlayer(0xe6e9ed,7,true);
hero.position.set(0,0,14);
const teammates=[
 makePlayer(0xe6e9ed,9,true),
 makePlayer(0xe6e9ed,11,true)
];
teammates[0].position.set(-8,0,7);
teammates[1].position.set(8,0,1);

const enemies=[
 makePlayer(0xd52d2d),makePlayer(0xd52d2d),
 makePlayer(0xd52d2d),makePlayer(0xd52d2d)
];
enemies.forEach((p,i)=>p.position.set((i%2?1:-1)*5,0,-4-i*5));

const keeperTop=makePlayer(0xffd42a);
keeperTop.scale.set(.85,.85,.85);
keeperTop.position.set(0,0,-24.5);
const keeperBottom=makePlayer(0xffd42a);
keeperBottom.scale.set(.85,.85,.85);
keeperBottom.position.set(0,0,24.5);

const ball=new THREE.Group();
scene.add(ball);
const sphere=new THREE.Mesh(new THREE.SphereGeometry(.34,20,16),white);
sphere.castShadow=true;ball.add(sphere);
for(let i=0;i<5;i++){
 const patch=new THREE.Mesh(new THREE.SphereGeometry(.345,8,6),black);
 patch.scale.set(.34,.12,.3);patch.rotation.y=i*1.256;ball.add(patch);
}
const ballShadow=new THREE.Mesh(
 new THREE.CircleGeometry(.38,20),
 new THREE.MeshBasicMaterial({color:0x000000,transparent:true,opacity:.25})
);
ballShadow.rotation.x=-Math.PI/2;ballShadow.position.y=-.015;ball.add(ballShadow);

let ballVel=new THREE.Vector3();
let owner='hero'; // hero, mate, enemy, free
let ownerIndex=0;
let scoreA=0,scoreB=0,timeLeft=120,elapsed=0;
let playing=false,gameOver=false;
let dribbleTime=0,dribbleCooldown=0,dribbleSide=1;
let passTimer=0,toastTimer=0;
const keys={};
const dirs={up:[0,-1],down:[0,1],left:[-1,0],right:[1,0]};

for(const [id] of Object.entries(dirs)){
 const b=document.getElementById(id);
 const on=e=>{e.preventDefault();keys[id]=true;b.classList.add('down')};
 const off=e=>{e.preventDefault();keys[id]=false;b.classList.remove('down')};
 b.addEventListener('pointerdown',on);
 ['pointerup','pointercancel','pointerleave'].forEach(ev=>b.addEventListener(ev,off));
}

let sprint=false;
const sprintBtn=document.getElementById('sprint');
sprintBtn.addEventListener('pointerdown',e=>{
 e.preventDefault();sprint=true;sprintBtn.classList.add('down');
});
['pointerup','pointercancel','pointerleave'].forEach(ev=>sprintBtn.addEventListener(ev,e=>{
 sprint=false;sprintBtn.classList.remove('down');
}));

function forward(){
 return new THREE.Vector3(Math.sin(hero.rotation.y),0,-Math.cos(hero.rotation.y)).normalize();
}
function showToast(t){
 const el=document.getElementById('toast');
 el.textContent=t;el.style.opacity=1;toastTimer=1.1;
}
function setStatus(t){document.getElementById('status').textContent=t}
function giveBallToHero(){
 owner='hero';ownerIndex=0;ballVel.set(0,0,0);
 setStatus('VOCÊ ESTÁ COM A BOLA!');
}
function nearestMate(){
 return teammates.reduce((best,p)=>p.position.distanceTo(hero.position)<best.position.distanceTo(hero.position)?p:best,teammates[0]);
}
function actionPass(){
 if(!playing||gameOver)return;
 if(owner!=='hero'){showToast('RECUPERE A BOLA!');return}
 const target=nearestMate();
 const dir=target.position.clone().sub(ball.position);
 dir.y=0;dir.normalize();
 owner='free';ballVel.copy(dir.multiplyScalar(15));ballVel.y=.8;
 passTimer=1.2;showToast('PASSE!');
}
function actionShoot(){
 if(!playing||gameOver)return;
 if(owner!=='hero'){showToast('A BOLA NÃO ESTÁ COM VOCÊ');return}
 const dir=forward();
 dir.z=-Math.abs(dir.z)-.22;dir.normalize();
 owner='free';ballVel.copy(dir.multiplyScalar(25));ballVel.y=5;
 showToast('CHUTE!');
}
function actionDribble(){
 if(!playing||gameOver)return;
 if(owner!=='hero'){showToast('PEGUE A BOLA PRIMEIRO');return}
 if(dribbleCooldown>0){showToast('DRIBLE RECARREGANDO');return}
 dribbleTime=.65;dribbleCooldown=1.25;
 dribbleSide=keys.left?-1:keys.right?1:(Math.random()>.5?1:-1);
 const f=forward();
 const side=new THREE.Vector3(f.z,0,-f.x).multiplyScalar(dribbleSide);
 hero.position.add(side.multiplyScalar(1.15));
 hero.rotation.y+=dribbleSide*.42;
 ball.position.copy(hero.position).add(forward().multiplyScalar(1.05));
 showToast('DRIBLE!');
}
document.getElementById('pass').addEventListener('pointerdown',e=>{e.preventDefault();actionPass()});
document.getElementById('shoot').addEventListener('pointerdown',e=>{e.preventDefault();actionShoot()});
document.getElementById('dribble').addEventListener('pointerdown',e=>{e.preventDefault();actionDribble()});

function resetPositions(){
 hero.position.set(0,0,14);hero.rotation.y=0;
 teammates[0].position.set(-8,0,7);
 teammates[1].position.set(8,0,1);
 enemies.forEach((p,i)=>p.position.set((i%2?1:-1)*5,0,-4-i*5));
 keeperTop.position.set(0,0,-24.5);
 keeperBottom.position.set(0,0,24.5);
 ball.position.set(0,.35,12.5);
 ballVel.set(0,0,0);owner='hero';ownerIndex=0;
}
function updateScore(){
 document.getElementById('score').textContent=scoreA+' - '+scoreB;
}
function score(goalFor){
 if(goalFor){scoreA++;showToast('GOOOOOOL DO CR7!')}
 else{scoreB++;showToast('GOL DOS RIVAIS!')}
 updateScore();resetPositions();
}
function movePlayerToward(p,target,speed,dt){
 const delta=target.clone().sub(p.position);delta.y=0;
 if(delta.length()>.15){
  const dir=delta.normalize();
  p.position.add(dir.multiplyScalar(speed*dt));
  p.rotation.y=Math.atan2(-dir.x,-dir.z);
 }
}
function clampPlayers(){
 hero.position.x=THREE.MathUtils.clamp(hero.position.x,-15.7,15.7);
 hero.position.z=THREE.MathUtils.clamp(hero.position.z,-24.5,24.5);
 enemies.forEach(p=>{
  p.position.x=THREE.MathUtils.clamp(p.position.x,-15.5,15.5);
  p.position.z=THREE.MathUtils.clamp(p.position.z,-24.5,24.5);
 });
}
function updateTeammates(dt){
 teammates.forEach((p,i)=>{
  const target=new THREE.Vector3(
   THREE.MathUtils.clamp(hero.position.x+(i===0?-6:6),-13,13),
   0,
   THREE.MathUtils.clamp(hero.position.z-5-i*2,-22,22)
  );
  if(owner==='mate'&&ownerIndex===i){
   // Companheiro conduz por um instante e devolve a bola.
   const goal=new THREE.Vector3(0,0,-22);
   movePlayerToward(p,goal,3.4,dt);
   if(passTimer<=0||p.position.distanceTo(hero.position)<7){
    const d=hero.position.clone().sub(p.position);d.y=0;d.normalize();
    owner='free';ballVel.copy(d.multiplyScalar(14));ballVel.y=.7;
    passTimer=0;showToast('TABELA!');
   }
  }else{
   movePlayerToward(p,target,2.5,dt);
  }
 });
}
function updateEnemies(dt){
 const target=owner==='hero'?hero.position:
  owner==='mate'?teammates[ownerIndex].position:ball.position;

 enemies.forEach((p,i)=>{
  const t=target.clone();
  t.x+=((i%2)*2-1)*1.4;
  t.z+=i*.65;
  movePlayerToward(p,t,owner==='enemy'&&ownerIndex===i?3.3:3.1,dt);
  p.userData.phase+=dt*9;

  if(owner==='hero'&&p.position.distanceTo(hero.position)<1.05){
   owner='enemy';ownerIndex=i;ballVel.set(0,0,0);
   showToast('ROUBARAM A BOLA!');
  }
  if(owner==='mate'&&p.position.distanceTo(teammates[ownerIndex].position)<.9){
   owner='enemy';ownerIndex=i;ballVel.set(0,0,0);
   showToast('RIVAL INTERCEPTOU!');
  }
  if(owner==='free'&&p.position.distanceTo(ball.position)<.85&&ball.position.y<1.1){
   owner='enemy';ownerIndex=i;ballVel.set(0,0,0);
   showToast('RIVAL PEGOU A BOLA!');
  }
 });
}
function updateKeepers(dt){
 keeperTop.position.x=THREE.MathUtils.clamp(ball.position.x,-2.5,2.5);
 keeperBottom.position.x=THREE.MathUtils.clamp(ball.position.x,-2.5,2.5);
 keeperTop.position.z=-24.5;keeperBottom.position.z=24.5;
 keeperTop.rotation.y=Math.PI;keeperBottom.rotation.y=0;

 // Defesa simples: o goleiro bloqueia bolas próximas da área.
 if(owner==='free'&&Math.abs(ball.position.x)<3.2){
  if(ball.position.z<-23.8&&ball.position.z>-26.5&&ball.position.y<2.7){
   ballVel.z=Math.abs(ballVel.z)*.72;
   ballVel.x+=(keeperTop.position.x-ball.position.x)*1.8;
   showToast('DEFESA DO GOLEIRO!');
  }
  if(ball.position.z>23.8&&ball.position.z<26.5&&ball.position.y<2.7){
   ballVel.z=-Math.abs(ballVel.z)*.72;
   ballVel.x+=(keeperBottom.position.x-ball.position.x)*1.8;
   showToast('DEFESA DO GOLEIRO!');
  }
 }
}
function updateBall(dt){
 if(owner==='hero'){
  const f=forward();
  const extra=dribbleTime>0?1.15:.78;
  ball.position.set(hero.position.x+f.x*extra,.35,hero.position.z+f.z*extra);
  ball.rotation.x+=dt*7;ball.rotation.z+=dt*7;
 }else if(owner==='mate'){
  const p=teammates[ownerIndex];
  ball.position.set(p.position.x,.35,p.position.z-.7);
 }else if(owner==='enemy'){
  const p=enemies[ownerIndex];
  ball.position.set(p.position.x,.35,p.position.z+.7);
  movePlayerToward(p,new THREE.Vector3(0,0,24),3.1,dt);
  if(p.position.z>20){
   const d=new THREE.Vector3(0,0,1);
   owner='free';ballVel.copy(d.multiplyScalar(13));ballVel.y=3;
   showToast('RIVAL CHUTOU!');
  }
 }else{
  ball.position.add(ballVel.clone().multiplyScalar(dt));
  ballVel.multiplyScalar(Math.pow(.982,dt*60));
  ballVel.y-=9.8*dt;
  ball.position.y+=ballVel.y*dt;
  if(ball.position.y<.35){
   ball.position.y=.35;
   ballVel.y=Math.abs(ballVel.y)*.38;
   if(Math.abs(ballVel.y)<1)ballVel.y=0;
  }
  ball.rotation.x+=dt*ballVel.z*2;
  ball.rotation.z-=dt*ballVel.x*2;

  if(ball.position.distanceTo(hero.position)<1.05&&ball.position.y<.9&&ballVel.length()<13){
   giveBallToHero();showToast('VOCÊ RECUPEROU!');
  }
  teammates.forEach((p,i)=>{
   if(owner==='free'&&ball.position.distanceTo(p.position)<.9&&ball.position.y<.8){
    owner='mate';ownerIndex=i;passTimer=1.1;ballVel.set(0,0,0);
    showToast('COMPANHEIRO RECEBEU!');
   }
  });
 }
}
function animatePlayers(dt,move){
 [hero,...teammates,...enemies,keeperTop,keeperBottom].forEach(p=>{
  const moving=p!==hero||move.lengthSq()>0||owner==='enemy';
  p.userData.phase+=dt*(moving?10:2);
  p.userData.limbs.forEach((l,i)=>{
   l.rotation.x=moving?Math.sin(p.userData.phase+i*Math.PI)*.62:0;
  });
 });
}
let last=performance.now();
function animate(now){
 requestAnimationFrame(animate);
 const dt=Math.min((now-last)/1000,.04);last=now;

 if(playing&&!gameOver){
  elapsed+=dt;
  timeLeft=Math.max(0,120-elapsed);
  document.getElementById('clock').textContent=
   String(Math.floor(timeLeft/60)).padStart(2,'0')+':'+
   String(Math.floor(timeLeft%60)).padStart(2,'0');

  if(timeLeft<=0){
   gameOver=true;showToast('FIM DE JOGO!');
   setStatus('RESULTADO FINAL: '+scoreA+' - '+scoreB);
  }
  passTimer-=dt;
  dribbleTime=Math.max(0,dribbleTime-dt);
  dribbleCooldown=Math.max(0,dribbleCooldown-dt);

  const move=new THREE.Vector3(
   (keys.right?1:0)-(keys.left?1:0),
   0,
   (keys.down?1:0)-(keys.up?1:0)
  );
  if(move.lengthSq()>0){
   move.normalize();
   const speed=(sprint?10.5:6.2)*(dribbleTime>0?1.22:1);
   hero.position.add(move.clone().multiplyScalar(speed*dt));
   hero.rotation.y=Math.atan2(-move.x,move.z);
  }

  clampPlayers();
  updateTeammates(dt);
  updateEnemies(dt);
  updateBall(dt);
  updateKeepers(dt);

  if(ball.position.z<-25.8&&Math.abs(ball.position.x)<3.05&&ball.position.y<2.5){
   score(true);
  }else if(ball.position.z>25.8&&Math.abs(ball.position.x)<3.05&&ball.position.y<2.5){
   score(false);
  }else if(Math.abs(ball.position.x)>17||Math.abs(ball.position.z)>28){
   ball.position.set(0,.35,0);ballVel.set(0,0,0);owner='free';
   showToast('BOLA FORA!');
  }

  animatePlayers(dt,move);
  setStatus(owner==='hero'?'VOCÊ ESTÁ COM A BOLA! ATAQUE!':
   owner==='enemy'?'OS RIVAIS ESTÃO COM A BOLA!':
   owner==='mate'?'SEU COMPANHEIRO ESTÁ COM A BOLA!':'DISPUTE A BOLA!');
  if(toastTimer>0){
   toastTimer-=dt;
   if(toastTimer<=0)document.getElementById('toast').style.opacity=0;
  }
 }

 const target=new THREE.Vector3(hero.position.x*.45,0,hero.position.z-2);
 const desired=new THREE.Vector3(hero.position.x*.55,16,hero.position.z+23);
 camera.position.lerp(desired,.065);
 camera.lookAt(target);
 renderer.render(scene,camera);
}
requestAnimationFrame(animate);

document.getElementById('start').addEventListener('click',()=>{
 document.getElementById('menu').style.display='none';
 playing=true;gameOver=false;elapsed=0;timeLeft=120;
 scoreA=0;scoreB=0;updateScore();resetPositions();
 document.getElementById('clock').textContent='02:00';
 setStatus('VÁ PARA FRENTE E MARQUE!');
});

addEventListener('resize',()=>{
 camera.aspect=innerWidth/innerHeight;
 camera.updateProjectionMatrix();
 renderer.setSize(innerWidth,innerHeight);
});
</script>
</body>
</html>
