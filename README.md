<!DOCTYPE html>
<html lang="ky">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Балким, сен менин тагдырымдырсың... ❤️</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,600;0,700;1,600&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box}
html,body{height:100%;overflow:hidden;background:#02031a;color:#fff;font-family:'Cormorant Garamond',Georgia,serif;-webkit-tap-highlight-color:transparent}
canvas,#veil{position:fixed;inset:0;width:100%;height:100%}
#veil{background:radial-gradient(circle,#fff1f6,#ff6fa8 25%,#12001f 70%);opacity:0;transition:opacity .8s;pointer-events:none}
#veil.on{opacity:.92}
#nm{position:fixed;top:8%;width:100%;text-align:center;font-size:clamp(56px,18vw,120px);color:#ffdc85;pointer-events:none;text-shadow:0 1px #d6a63c,0 2px #c2922c,0 3px #ad7f20,0 4px #976c17,0 5px #815a10,0 10px 18px #000,0 0 40px #fb4;animation:turn 4s ease-in-out infinite alternate}
@keyframes turn{from{transform:perspective(500px) rotateY(-22deg)}to{transform:perspective(500px) rotateY(22deg)}}
#tx{position:fixed;left:6%;right:6%;bottom:calc(7% + env(safe-area-inset-bottom,0px));text-align:center;font-style:italic;font-size:clamp(23px,6.4vw,36px);line-height:1.35;text-shadow:0 2px 8px #000,0 0 18px #000,0 0 26px #ff5c9d;opacity:0;transform:translateY(18px);transition:.9s;pointer-events:none}
#tx.on{opacity:1;transform:none}
#tx.glow{font-size:clamp(28px,8vw,44px);color:#ffe3a3;animation:pulse 1.6s infinite alternate}
@keyframes pulse{to{text-shadow:0 0 14px #fff,0 0 40px #ff2d75}}
.end #tx{bottom:auto;top:24%}
button{font:600 19px 'Cormorant Garamond',Georgia,serif;color:#fff;border:1px solid #ffb3cf;border-radius:40px;padding:14px 22px;background:linear-gradient(135deg,#d92568dd,#6a23a8dd);box-shadow:0 0 22px #ff3d7f88;cursor:pointer}
button:active{transform:scale(.95)}
#start{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:22px;padding:30px;text-align:center;background:#02031acc;font-size:20px}
#start h1{font-size:clamp(34px,9vw,54px);text-shadow:0 0 24px #ff5c9d}
#end,#ans{position:fixed;left:6%;right:6%;max-width:420px;margin:0 auto;display:flex;flex-direction:column;gap:12px;animation:up 1.2s}
#end{bottom:calc(4% + env(safe-area-inset-bottom,0px))}
#ans{top:36%;align-items:center;text-align:center;background:#1a0222d9;border:1px solid #ff8fb8;border-radius:24px;padding:26px 20px;box-shadow:0 0 40px #ff3d7f88}
#ans p{font-size:clamp(24px,6.6vw,32px);line-height:1.4}
@keyframes up{from{opacity:0;transform:translateY(40px)}}
#snd{position:fixed;top:calc(8px + env(safe-area-inset-top,0px));right:8px;padding:7px 11px}
[hidden]{display:none!important}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="veil"></div>
<h2 id="nm"></h2>
<p id="tx" aria-live="polite"></p>
<div id="start">
  <h1>Балким, сен менин тагдырымдырсың... ❤️</h1>
  <p>Ширинге арналат 🌹</p>
  <button id="go">Ачуу ✨</button>
  <p>🎧 Үнүн жандырып кой<br>Кийинки сөз үчүн экранга тий</p>
</div>
<div id="end" hidden>
  <button data-r="0">❤️ Мен да сени жакындан тааныгым келет</button>
  <button data-r="1">🥰 Сен мени жылмайттың</button>
  <button data-r="2">🌙 Мага бир аз убакыт бер</button>
</div>
<div id="ans" hidden><p></p><button id="re">↻ Кайра көрүү</button></div>
<button id="snd" aria-label="Үн" hidden>🔊</button>
<script>
const $=id=>document.getElementById(id),c=$('c'),x=c.getContext('2d');
const R=(a=1,b=0)=>b+Math.random()*(a-b),many=(n,f)=>Array.from({length:n},f);
let W,H;
function size(){const d=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;c.width=W*d;c.height=H*d;x.setTransform(d,0,0,d,0,0)}
addEventListener('resize',size);size();

const TEXT=[
['Кээ бир адамдар жашооңо жөн гана келбейт экен...','Алар жүрөгүңдө өзгөчө орунду ээлеп калышат...'],
['Ширин... Сенин атыңды укканда эле эмнегедир жылмайып кетем...','Эмне үчүн экенин өзүм да толук түшүндүрө албайм...'],
['Кээ бир сезимдерди сөз менен жеткирүү кыйын экен...','Кээде айткың келет, бирок жүрөгүң толкуп, сөз таба албай калат экенсиң...','Менин да сага айта албай жүргөн сөздөрүм бар...'],
['Кээде келечегимди элестеткенде, жанымда кандай адам болсо экен деп ойлоном...','Мээримдүү, түшүнүктүү, жүрөгү таза...','Балким, ошол адам сендирсиң, Ширин...'],
['Мен келечекти алдын ала билбейм...','Ким менин тагдырым экенин да билбейм...','Бирок кээ бир адамдарды жүрөгүң өзгөчө жакын көрөт экен...','Сен мен үчүн ошондой адамсың...'],
['Ширин, балким бул жөн гана кооз сөздөрдөй сезилер...','Бирок менин сага болгон мамилем жөн гана тааныштык эмес...','Сени жакындан таанып, кубанычыңды бөлүшүп, кыйын күндөрүңдө жаныңда болгум келет...','Балким, тагдыр бизге бирге бактылуу болууга мүмкүнчүлүк берер...','Баарын убакыт көрсөтөт... ❤️']];
const REPLY=['Анда шашпай, бири-бирибизди жүрөгүбүз менен таанып көрөлү... ❤️','Сенин жылмайганың мен үчүн да чоң бакыт... 🥰','Албетте, Ширин. Ар бир сезимге убакыт керек. Мен сенин тандооңду сыйлайм. ❤️'];
const SKY=[['#02031a','#1c1250'],['#12021a','#51102f'],['#030a28','#2a3a75'],['#3a1d63','#ff9e6d'],['#0b0220','#45155a'],['#1c0214','#75103c']];

const stars=many(600,()=>({x:R(1,-1),y:R(1,-1),z:R(1,.05),p:R(7)}));
const dust=many(70,()=>({x:R(),y:R(),s:R(2.4,.7),v:R(.06,.015)}));
const HP=many(850,()=>{const a=R(6.283),k=R()**.3,s=Math.sin(a);return[16*s*s*s*k,-(13*Math.cos(a)-5*Math.cos(2*a)-2*Math.cos(3*a)-Math.cos(4*a))*k,R(5,-5)*(1.1-k),R(1.8,.7)]});
const town=many(26,(_,i)=>({x:i/26,h:R(.2,.05),w:R(.065,.035),p:R(99)}));
const petals=many(150,()=>({u:R(1,-1),z:R(),h:R(20,-15)}));
const rise=many(110,()=>({x:R(),y:R(),s:R(26,7),v:R(.13,.04),h:R(365,325)}));
let burst=[];

function disc(px,py,r,col){x.fillStyle=col;x.beginPath();x.arc(px,py,r,0,7);x.fill()}
function oval(px,py,a,b,rot,col){x.fillStyle=col;x.beginPath();x.ellipse(px,py,a,b,rot,0,7);x.fill()}
function poly(col,...p){x.fillStyle=col;x.beginPath();x.moveTo(p[0],p[1]);for(let i=2;i<p.length;i+=2)x.lineTo(p[i],p[i+1]);x.fill()}
function glow(px,py,r,col){const g=x.createRadialGradient(px,py,0,px,py,r);g.addColorStop(0,col);g.addColorStop(1,'rgba(0,0,0,0)');x.fillStyle=g;x.fillRect(px-r,py-r,r*2,r*2)}
function mini(px,py,s){x.beginPath();x.moveTo(px,py+s*.4);x.bezierCurveTo(px-s,py-s*.3,px-s*.45,py-s,px,py-s*.35);x.bezierCurveTo(px+s*.45,py-s,px+s,py-s*.3,px,py+s*.4);x.fill()}
function moon(px,py,r){glow(px,py,r*3.5,'rgba(190,205,255,.35)');disc(px,py,r,'#f6f2df');[[-.3,-.2,.22],[.35,.25,.16],[-.1,.45,.1]].forEach(([a,b,k])=>disc(px+a*r,py+b*r,k*r,'rgba(150,150,170,.25)'))}

function heart(cx,cy,s,t){
  glow(cx,cy,s*28,'rgba(255,40,110,.4)');
  const a=Math.sin(t*.8)*.9,ca=Math.cos(a),sa=Math.sin(a),beat=1+.08*Math.max(0,Math.sin(t*4.5))**6;
  x.globalCompositeOperation='lighter';x.fillStyle='rgba(255,55,120,.75)';
  for(const[X,Y,Z,r]of HP){const p=60/(60+Z*ca-X*sa),q=s*beat*p;x.fillRect(cx+(X*ca+Z*sa)*q,cy+Y*q,r*p*1.6,r*p*1.6)}
  x.globalCompositeOperation='source-over';
}
function rose(px,py,r,rot){
  if(r<1)return;
  x.save();x.translate(px,py);
  x.strokeStyle='#236b39';x.lineWidth=r*.1;x.beginPath();x.moveTo(0,0);x.quadraticCurveTo(r*.4,r*1.6,0,r*3);x.stroke();
  oval(r*.65,r*1.7,r*.6,r*.24,-.6,'#2b8a46');
  x.rotate(rot);x.strokeStyle='#4d0018';x.lineWidth=1;
  for(let i=0;i<18;i++){const a=i*2.4,d=r*(1-i/21);oval(Math.cos(a)*d*.35,Math.sin(a)*d*.35,d*.68,d*.5,a+1.57,`hsl(${345+i%3*4},85%,${22+i*1.9}%)`);x.stroke()}
  x.restore();
}
function butterfly(t){
  const f=Math.abs(Math.cos(t*9))*.8+.2;
  x.save();x.translate((t*.12%1.4-.2)*W,H*.27+Math.sin(t*1.8)*H*.05);x.rotate(.25+Math.sin(t)*.2);x.shadowColor='#7fe8ff';x.shadowBlur=22;
  for(const k of[-1,1]){oval(k*15*f,-9,17*f,12,k*.5,'#9fe3ff');oval(k*11*f,8,11*f,9,-k*.6,'#c69bff')}
  oval(0,0,2.5,14,0,'#fff');x.restore();
}
function person(px,py,s,dress,step){
  const col='#08040f';x.strokeStyle=col;x.lineWidth=s*.14;x.lineCap='round';
  x.beginPath();x.moveTo(px-s*.07,py-s*.7);x.lineTo(px-s*.1-step,py);x.moveTo(px+s*.07,py-s*.7);x.lineTo(px+s*.1+step,py);x.stroke();
  const b=dress?.36:.17,y=py-s*(dress?.4:.65);
  poly(col,px-s*.17,py-s*1.45,px+s*.17,py-s*1.45,px+s*b,y,px-s*b,y);
  disc(px,py-s*1.68,s*.19,col);
  if(dress)oval(px+s*.08,py-s*1.58,s*.19,s*.32,-.25,col);
}
function city(t){
  moon(W*.8,H*.15,Math.min(W,H)*.07);
  for(const b of town){const top=H*(.7-b.h);x.fillStyle='#0c1130';x.fillRect(b.x*W,top,b.w*W+2,H-top);
    x.fillStyle='#ffd77a';for(let yy=top+6;yy<H*.7;yy+=11)for(let xx=b.x*W+3;xx<(b.x+b.w)*W-3;xx+=9)if(Math.sin(xx*12.9+yy*78.2+b.p)>.55)x.fillRect(xx,yy,3,4)}
  x.fillStyle='#050314';x.beginPath();x.moveTo(0,H*.75);x.quadraticCurveTo(W*.25,H*.66,W,H*.8);x.lineTo(W,H);x.lineTo(0,H);x.fill();
  person(W*.28,H*.718,H*.075,false,3);
}
function garden(t){
  const hz=H*.5;
  glow(W/2,hz-30,W*.8,'rgba(255,190,110,.8)');disc(W/2,hz-30,Math.min(W,H)*.11,'#ffe2a6');
  x.fillStyle='#1b2b1e';x.fillRect(0,hz,W,H-hz);
  poly('#6e3b36',W/2-8,hz,W/2+8,hz,W*.98,H,W*.02,H);
  petals.forEach((p,i)=>{const z=(p.z+t*.035)%1,k=z*z,y=hz+k*(H-hz),half=8+k*(W*.48-8);
    oval(W/2+p.u*half,y,1+k*8,.6+k*4,p.h,`hsl(${345+p.h},80%,60%)`);
    if(i%2){const fx=W/2+(p.u<0?-1:1)*(half+6+Math.abs(p.u)*W*.4*k);x.fillStyle='#3f7a46';x.fillRect(fx,y-k*24,1+k*2,k*24);disc(fx,y-k*24,1+k*7,i%4==1?'#ff8fb8':'#fff0d0')}});
  const s=H*.08,py=H*.68,st=Math.sin(t*3)*s*.18;
  person(W/2-s*.4,py,s,false,st);person(W/2+s*.4,py,s*.93,true,st*.4);
  x.lineWidth=s*.08;x.beginPath();x.moveTo(W/2-s*.27,py-s*.85);x.lineTo(W/2+s*.25,py-s*.8);x.stroke();
}
function ring(cx,cy,r,t){
  const turn=Math.sin(t*.7)*1.15,c1=Math.cos(turn),s1=Math.sin(turn);
  const pt=a=>{const X=Math.cos(a)*r,Y=Math.sin(a)*r,Z=-X*s1,p=400/(400+Y*.38+Z*.92);return[cx+X*c1*p,cy+(Y*.92-Z*.38)*p,p]};
  x.save();x.shadowColor='#ffd36b';x.shadowBlur=16;x.lineCap='round';
  for(let i=0;i<64;i++){const a=i/64*6.283,A=pt(a),B=pt(a+.11);x.strokeStyle=`hsl(43,90%,${60+28*Math.sin(a*2+t*2)}%)`;x.lineWidth=8*A[2];x.beginPath();x.moveTo(A[0],A[1]);x.lineTo(B[0],B[1]);x.stroke()}
  const[gx,gy]=pt(-1.5708);x.shadowColor='#bff';x.shadowBlur=26;
  poly('#eaffff',gx-12,gy-10,gx-6,gy-18,gx+6,gy-18,gx+12,gy-10,gx,gy+4);x.restore();
}

let scene=0,since=0,prev=0;
function draw(ms){
  const t=ms/1000,dt=Math.min(.05,t-prev),lt=t-since,m=Math.min(W,H);prev=t;
  const g=x.createLinearGradient(0,0,0,H);g.addColorStop(0,SKY[scene][0]);g.addColorStop(1,SKY[scene][1]);x.fillStyle=g;x.fillRect(0,0,W,H);
  if(scene!=3)for(const s of stars){s.z-=dt*.015;if(s.z<.05)s.z=1;
    x.globalAlpha=.5+.5*Math.sin(t*2+s.p);disc(W/2+s.x/s.z*W*.4,H*.4+s.y/s.z*H*.35,(1.1-s.z)*1.4,'#fff')}
  x.globalAlpha=1;
  if(scene==0){moon(W*.78,H*.14,m*.09);heart(W/2,H*.44,m/52,t)}
  if(scene==1){
    [[.12,.55,.13],[.88,.53,.12],[.3,.63,.11],[.72,.64,.13],[.51,.55,.16]].forEach(([a,b,r],i)=>rose(a*W,b*H,m*r*Math.max(0,Math.min(1,(lt-i*.6)/2.5)),i+t*.08));
    butterfly(t)}
  if(scene==2)city(t);
  if(scene==3)garden(t);
  if(scene==4){heart(W/2,H*.27,m/85,t);ring(W/2,H*.54,m*.17,t)}
  if(scene==5){
    for(const h of rise){h.y-=h.v*dt;if(h.y<-.05){h.y=1.05;h.x=R()}x.globalAlpha=.7;x.fillStyle=`hsl(${h.h},95%,62%)`;mini(h.x*W+Math.sin(t+h.s)*12,h.y*H,h.s)}
    x.globalAlpha=1;heart(W/2,H*.48,m/75,t)}
  x.fillStyle='#ffe9b0';for(const d of dust){d.y=(d.y+d.v*dt)%1;x.globalAlpha=.3;disc(d.x*W+Math.sin(t+d.s*9)*9,d.y*H,d.s*2.4,'#ffd98a');x.globalAlpha=.9;disc(d.x*W+Math.sin(t+d.s*9)*9,d.y*H,d.s*.8,'#fff')}
  burst=burst.filter(b=>(b.l-=dt*.35)>0);
  for(const b of burst){b.x+=b.vx*dt*60;b.y+=b.vy*dt*60;b.vy+=dt*5;x.globalAlpha=Math.min(1,b.l);x.fillStyle=b.c;mini(b.x,b.y,b.s)}
  x.globalAlpha=1;requestAnimationFrame(draw);
}
requestAnimationFrame(draw);

/* Original music, generated live */
let A,M,bus,bar=0,sound=true;
const CHORDS=[[220,261.63,329.63],[174.61,220,261.63],[261.63,329.63,392],[196,246.94,293.66]];
function note(f,t,len,vol,att,type){const o=A.createOscillator(),g=A.createGain();o.type=type;o.frequency.value=f;
  g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol,t+att);g.gain.exponentialRampToValueAtTime(.0001,t+len);o.connect(g);g.connect(bus);o.start(t);o.stop(t+len)}
function play(){if(A.state!=='running')return;const ch=CHORDS[bar++%4],t=A.currentTime+.05;
  ch.forEach(f=>note(f,t,4.8,.05,1.3,'triangle'));note(ch[0]/2,t,4.5,.09,.6,'sine');
  [0,1,2,1,2,0,2,1].forEach((k,n)=>note(ch[k]*(n==5?4:2),t+n*.5,1.6,.07,.02,'sine'))}
function music(){
  const AC=window.AudioContext||window.webkitAudioContext;A=new AC();
  M=A.createGain();M.gain.value=.7;M.connect(A.destination);
  bus=A.createGain();const d=A.createDelay(),f=A.createGain();d.delayTime.value=.38;f.gain.value=.35;
  bus.connect(M);bus.connect(d);d.connect(f);f.connect(d);d.connect(M);
  A.resume().then(()=>{play();setInterval(play,4000)});
}
document.addEventListener('visibilitychange',()=>{if(A)document.hidden?A.suspend():A.resume()});

/* Story */
let si=0,li=0,on=false,busy=0,t1,t2;
function change(i){$('veil').classList.add('on');setTimeout(()=>{scene=i;since=performance.now()/1000;$('nm').textContent=i==1?'ШИРИН':i==5?'Ширин':'';$('veil').classList.remove('on')},800)}
function show(){
  clearTimeout(t1);clearTimeout(t2);busy=Date.now();const p=$('tx'),v=TEXT[si][li],last=si==5&&li==TEXT[5].length-1;p.className='';
  t1=setTimeout(()=>{p.textContent=v;p.className=last?'on glow':'on'},900);
  t2=setTimeout(next,4800+v.length*35);
}
function next(){
  if(++li>=TEXT[si].length){
    if(si==5){on=false;clearTimeout(t1);clearTimeout(t2);document.body.classList.add('end');$('end').hidden=false;return}
    li=0;change(++si)}
  show();
}
c.addEventListener('click',()=>{if(on&&Date.now()-busy>1500)next()});
$('go').onclick=()=>{try{music()}catch(e){}$('start').hidden=true;$('snd').hidden=false;on=true;since=performance.now()/1000;show()};
$('snd').onclick=()=>{if(!M)return;sound=!sound;M.gain.value=sound?.7:0;$('snd').textContent=sound?'🔊':'🔇'};
document.querySelectorAll('[data-r]').forEach(btn=>btn.onclick=()=>{
  const n=+btn.dataset.r;$('end').hidden=true;$('tx').className='';
  $('ans').querySelector('p').textContent=REPLY[n];$('ans').hidden=false;
  burst=many(n==2?40:130,()=>({x:W/2,y:H*.45,vx:R(5,-5),vy:R(2,-8),l:R(2,1),s:R(20,8),c:n==2?'#c9b6ff':['#ff3d7f','#ff8fb8','#ffd36b'][R(3)|0]}));
});
$('re').onclick=()=>{$('ans').hidden=true;document.body.classList.remove('end');si=li=0;on=true;change(0);show()};
</script>
</body>
</html>
