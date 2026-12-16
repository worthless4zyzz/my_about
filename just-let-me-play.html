<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><title>JUST LET ME PLAY!</title>
<style>
*{box-sizing:border-box;font-family:monospace}
body{margin:0;background:#17132b;color:#f4f0ff;display:flex;flex-direction:column;align-items:center;user-select:none}
#hud{width:806px;display:flex;justify-content:space-between;align-items:center;padding:8px}
#stage{position:relative;width:806px;height:456px;border:3px solid #ffd23f}
canvas{display:block}
#ui,#grid{position:absolute;inset:0;background:#2b2450;display:none;text-align:center;padding-top:30px;overflow:hidden}
button,input{font-size:16px;padding:8px 14px}
button{cursor:pointer;background:#eee;color:#000;border:0;border-radius:4px;margin:6px;touch-action:none}
.a{position:absolute;margin:0}
#hint{color:#ffd23f;height:20px;margin:6px}
</style></head><body>
<div id="hud"><b id="title"></b><span id="dc"></span><span id="tm"></span><button id="snd">Sound: on</button><button id="lv">Levels</button></div>
<div id="stage"><canvas id="c" width="800" height="450"></canvas><div id="ui"></div><div id="grid"></div></div>
<div id="hint"></div>
<div style="width:806px;display:flex;gap:24px"><p><b>worthless4zyzz</b></p><p>Move: arrows or A/D. Jump: Space, W or Up. Sneak: Shift. Restart: R.</p></div>
<script>
const $=i=>document.getElementById(i),ctx=$('c').getContext('2d'),ui=$('ui'),grid=$('grid'),MAX=30;
let save={u:1,d:0,t:0};try{Object.assign(save,JSON.parse(localStorage.jlmp))}catch(e){}
const store=()=>{try{localStorage.jlmp=JSON.stringify(save)}catch(e){}};
let cur=1,mode='platformer',L={},p={},fails={},shake=0,parts=[],keys={},dead=0,age=0,muted=false,ac,timers=[];

function tone(f,d=.1,type='square',to=f){if(muted)return;ac=ac||new AudioContext();ac.resume();const o=ac.createOscillator(),g=ac.createGain(),t=ac.currentTime;o.type=type;o.frequency.setValueAtTime(f,t);o.frequency.exponentialRampToValueAtTime(to,t+d);g.gain.setValueAtTime(.07,t);g.gain.exponentialRampToValueAtTime(.001,t+d);o.connect(g).connect(ac.destination);o.start();o.stop(t+d)}
const sfx={jump:()=>tone(300,.12,'square',600),click:()=>tone(900,.05),boom:()=>{tone(200,.35,'sawtooth',40);setTimeout(()=>tone(400,.12),250);setTimeout(()=>tone(300,.25,'square',180),390)},win:()=>[523,659,784,1047].forEach((f,i)=>setTimeout(()=>tone(f,.12),i*90))};

const R=(x,y,w,h)=>({x,y,w,h}),floor=(x,w)=>R(x,380,w,70),hit=(a,b)=>a.x<b.x+b.w&&a.x+a.w>b.x&&a.y<b.y+b.h&&a.y+a.h>b.y;
function tri(r){ctx.fillStyle='#ff4d6d';for(let x=r.x;x<r.x+r.w-1;x+=16){ctx.beginPath();ctx.moveTo(x,r.y+r.h);ctx.lineTo(x+8,r.y);ctx.lineTo(x+16,r.y+r.h);ctx.fill()}}

function el(tag,html,css){const e=document.createElement(tag);e.innerHTML=html;if(css){e.className='a';e.style.cssText=css}ui.append(e);return e}
function btn(t,fn,x,y){const b=el('button',t,x!=null?`left:${x}px;top:${y}px`:'');b.onclick=e=>{e.stopPropagation();sfx.click();fn()};return b}
function showUI(){mode='ui';ui.style.display='block';ui.innerHTML='';ui.onclick=ui.onpointermove=ui.onpointerdown=null}
function win(){sfx.win();save.u=Math.max(save.u,Math.min(cur+1,MAX));store();load(cur+1)}
function fail(){save.d++;fails[cur]=(fails[cur]||0)+1;shake=20;sfx.boom();store()}
function die(){if(dead)return;fail();dead=40;for(let i=0;i<30;i++)parts.push({x:p.x+10,y:p.y+10,vx:Math.random()*8-4,vy:Math.random()*8-6,l:40})}

const LV=[
{h:'Just jump the pit.',p:L=>L.solids=[floor(0,340),floor(430,370)]},
{h:'The floor near the door is fake. Jump early.',p:L=>{const t=floor(600,90);L.solids=[floor(0,600),t,floor(690,110)];L.tick=()=>{if(p.x>570)L.solids=L.solids.filter(r=>r!==t)}}},
{h:'Spikes rise in the middle. Jump just before halfway.',p:L=>L.tick=()=>{if(p.x>310&&!L.spikes.length){L.spikes=[R(360,364,48,16)];tone(120,.1)}}},
{h:'The door is shy. Let it flee, then walk back left.',p:L=>{const d=L.door;L.tick=()=>{if(d.x-p.x<110&&!L.fled)L.fled=L.locked=1;if(L.fled){d.x=Math.max(10,d.x-14);if(d.x===10)L.locked=0}}}},
{h:'Once it says DON\'T CLICK, click the empty background.',ui:()=>{let n=0;el('h2','Level 5');const b=btn('CLICK TO WIN',()=>{if(n>=5)fail()},320,200);b.style.cssText+=';background:#e11;color:#fff;font-size:22px';
 b.onpointerenter=()=>{if(n<5){n++;sfx.click();b.style.left=40+Math.random()*540+'px';b.style.top=80+Math.random()*300+'px';if(n==5)b.textContent="DON'T CLICK"}};
 ui.onclick=e=>{if(n>=5&&e.target===ui)win()}}},
{h:'Jump at the edge, walk the ceiling, jump again near the far side.',p:L=>{L.solids=[floor(0,300),floor(620,180),R(0,0,800,60)];L.jumped=()=>p.flip=10;L.tick=()=>{if(p.flip&&!--p.flip)L.g*=-1}}},
{h:'Past halfway, left means right.',p:L=>{L.solids=[floor(0,500),floor(580,220)];L.tick=()=>{if(p.x>380)L.inv=1}}},
{h:'The EXIT sign lies. The tall spikes on the left are fake.',p:L=>{L.start=[240,360];L.door=R(20,336,30,44);L.solids=[floor(0,400),floor(560,240),{...R(390,300,180,20),hide:1}];L.spikes=[R(400,434,160,16)];L.art=()=>{tri(R(100,320,64,60));ctx.fillStyle='#fff';ctx.fillText('EXIT →',620,340)}}},
{h:'Grab the loading bar and drag it to the end.',ui:()=>{const t=el('h2','Loading Level 9... 0%'),r=el('input','');let v=0,user=0;r.type='range';r.max=100;r.value=0;r.style.width='500px';
 timers.push(setInterval(()=>{if(!user&&v<99){r.value=++v;t.textContent=`Loading Level 9... ${v}%`}},25));
 r.oninput=()=>{user=1;t.textContent=`Loading Level 9... ${r.value}%`;if(+r.value===100)win()}}},
{h:'Jump onto the DEATHS block, then onto the ledge.',p:L=>{const d=L.door,c=R(360,310,150,20),ceil=R(0,-320,800,300);d.y=206;L.solids=[floor(0,800),c,R(620,250,180,20),ceil];let s=1;
 L.tick=()=>{if(p.x>250&&!L.go){L.go=1;L.solids[0]=floor(0,320)}if(L.go){if(ceil.y<-180)ceil.y+=1.5;if(p.coyote===7&&p.y+p.h===310)L.got=1;s=L.got?1:Math.max(.2,s-.008);d.w=30*s;d.h=44*s;d.y=250-d.h;L.locked=s<.9}};
 L.art=()=>{ctx.fillStyle='#000';ctx.fillText('DEATHS: '+save.d,c.x+25,c.y+15)}}},
{h:'Chase "Yes". It stops moving after three swaps.',ui:()=>{let n=0;el('h2','Are you sure you want to beat Level 11?');const y=btn('Yes',win,280,200),no=btn('No',fail,460,200);y.onpointerenter=no.onpointerenter=()=>{if(n<3){n++;const a=y.style.left;y.style.left=no.style.left;no.style.left=a}}}},
{h:'The door kills. Leave through the left edge.',p:L=>{L.start=[300,360];L.open=1;L.onDoor=die}},
{h:'Read the fine print. Click the x.',ui:()=>{el('h2','⚠ Game Crashed!');el('p','The game has stopped responding.');btn('Refresh',fail);btn('Close',fail);const x=el('small','© 2026 All right reserved ','left:260px;top:400px').appendChild(document.createElement('span'));x.textContent='x';x.style.cssText='cursor:pointer;padding:4px';x.onclick=win}},
{h:'Platforms move only behind your back. Keep facing right.',p:L=>{const m=[R(200,360,90,16),R(360,340,90,16),R(520,360,90,16)];m.forEach(r=>{r.b=r.y;r.a=0});L.solids=[floor(0,150),floor(650,150),...m];L.dark=1;L.tick=()=>m.forEach(r=>{if(p.face>0?r.x+r.w<p.x:r.x>p.x+p.w){r.a+=.03;r.y=r.b+60*Math.sin(r.a)}})}},
{h:'Your keyboard lies. Copy the bold text and paste it.',ui:()=>{el('h2','Type <b style="user-select:text">I AM A POTATO</b>');const i=el('input','');
 i.addEventListener('beforeinput',e=>{if(e.inputType==='insertText'){e.preventDefault();i.value+='QXZJKVW'[Math.random()*7|0];sfx.click()}});
 i.oninput=()=>{if(i.value.trim()==='I AM A POTATO')win()}}},
{h:'Never jump. Hold Shift and sneak across the pit.',p:L=>{const b=R(300,380,200,12),s=R(304,430,192,20);L.solids=[floor(0,300),floor(500,300)];L.spikes=[s];L.jumped=()=>{s.y-=60;s.h+=60};L.tick=sn=>{L.solids=L.solids.filter(r=>r!==b);if(sn)L.solids.push(b)}}},
{h:'Click the knob, catch it, drag it to the right end and let go.',ui:()=>{el('h2','Turn volume to 100% to unlock the door');el('div','','left:200px;top:150px;width:400px;height:8px;background:#999');el('span','100%','left:600px;top:175px');
 let x=180,y=135,vx=3,vy=0,loose=0,held=0;const k=btn('●',()=>{},x,y),place=()=>{k.style.left=x+'px';k.style.top=y+'px'};
 k.onpointerdown=e=>{if(!loose){loose=1;vy=-6;tone(600,.3,'sine',100)}else{held=1;k.setPointerCapture(e.pointerId)}};
 k.onpointermove=e=>{if(held){const b=ui.getBoundingClientRect();x=e.clientX-b.left-20;y=e.clientY-b.top-18;place()}};
 k.onpointerup=()=>{if(held){held=0;vy=0;if(Math.abs(x-580)<40&&Math.abs(y-135)<40)win()}};
 timers.push(setInterval(()=>{if(loose&&!held){vy+=.4;x+=vx;y+=vy;if(y>390){y=390;vy*=-.6;vx*=.96}if(x<0||x>750){vx*=-1;x=Math.max(0,Math.min(750,x))}place()}},16))}},
{h:'Jump on the small platform and touch the switch.',p:L=>{const sw=R(435,300,30,20);L.wind=-2;L.locked=1;L.solids.push(R(400,320,100,16));
 L.tick=()=>{if(hit(p,sw)&&!L.on){L.on=1;sfx.click()}if(L.on){const d=L.door;d.x+=Math.sign(p.x-d.x)*5;d.y+=Math.sign(p.y-24-d.y)*3;L.locked=0}};
 L.art=()=>{ctx.fillStyle=L.on?'#4ee6a8':'#ff9f1c';ctx.fillRect(435,310,30,10);ctx.fillStyle='#fff';ctx.fillText('<<< WIND <<<',180,200)}}},
{h:'One button is a slightly different colour.',ui:()=>{el('h2','Pick the right Next Level');const g=Math.random()*20|0;for(let i=0;i<20;i++){const b=btn('Next Level',()=>{if(i===g)win();else{fail();load(18)}},50+i%5*145,100+(i/5|0)*70);if(i===g){b.style.background='#d8d8f8';if(fails[19]>=5)b.style.outline='4px solid gold'}}}},
{h:'Die on the spikes three times to build stairs.',p:L=>{const b=[R(250,320,100,60),R(350,260,100,120),R(450,200,100,180)].slice(0,fails[20]||0);L.door=R(740,136,30,44);L.solids.push(R(560,180,240,20),...b);L.spikes=[R(160,364,48,16)];L.art=()=>b.forEach(r=>{ctx.fillStyle='#000';ctx.fillText('DEATHS',r.x+22,r.y+18)})}},
{h:'Look at the level number in the heading.',ui:()=>{const t=el('h2','Level <span style="cursor:pointer">21</span>');t.firstElementChild.onclick=win;el('h1','2 + 2 = ?');btn('4',fail);btn('22',fail);btn('Fish',fail)}},
{h:'Tap jump to flap. Wait by each laser for its gap, then go.',p:L=>{L.grav=.25;const w=[220,420,620].map((x,i)=>({a:i*2,t:{x,y:-80,w:12,h:0,laser:1},b:{x,y:0,w:12,h:0,laser:1}}));L.spikes=w.flatMap(q=>[q.t,q.b]);
 L.tick=()=>{p.coyote=0;if((keys.Space||keys.KeyW||keys.ArrowUp)&&!p.held){p.vy=-5;sfx.jump()}w.forEach(q=>{q.a+=Math.abs(p.x-q.t.x)<60?.045:.02;const g=120+80*Math.sin(q.a);q.t.h=g+80;q.b.y=g+130;q.b.h=250-g})}}},
{h:'Hands off the mouse. Ignore the fly.',ui:()=>{el('h2','Do nothing for 10 seconds to win.');const t=el('h1','10');let n=100,f;
 ui.onpointermove=ui.onpointerdown=()=>{if(n<=20)fail();n=100;if(f)f.remove();f=0};
 timers.push(setInterval(()=>{if(grid.style.display==='block')return;n--;t.textContent=Math.ceil(n/10);if(n===10){f=el('div','🪰','left:385px;top:220px;font-size:40px');f.style.pointerEvents='none'}if(n<=0)win()},100))}},
{h:'The screen is rotated: your right goes left.',p:L=>{L.mirror=1;L.solids=[floor(0,260),floor(350,450)];L.spikes=[R(520,364,48,16)]}},
{h:'Drag the update window out of the way, then click Next.',ui:()=>{el('h2','Please wait');btn('Next',win,370,200);const w=el('div','<b>Windows Update</b><h3></h3>Do not turn off your computer.','left:250px;top:130px;width:300px;height:160px;padding:10px;background:#ddd;color:#000;cursor:move;touch-action:none');
 let x=250,y=130,o,n=5;const m=w.querySelector('h3'),show=()=>m.textContent='Restarting in '+n+'...',place=()=>{w.style.left=x+'px';w.style.top=y+'px'};show();
 w.onpointerdown=e=>{o=[e.clientX-x,e.clientY-y];w.setPointerCapture(e.pointerId)};w.onpointermove=e=>{if(o){x=e.clientX-o[0];y=e.clientY-o[1];place()}};w.onpointerup=()=>o=0;
 timers.push(setInterval(()=>{if(--n<0){n=5;if(Math.abs(x-250)<150&&Math.abs(y-130)<90){fail();x=250;y=130;o=0;place()}}show()},1000))}},
{h:'Every jump zooms in. Jump only once per pit.',p:L=>{L.z=1;L.solids=[floor(0,200),floor(270,130),floor(470,130),floor(670,130)];L.jumped=()=>L.z=Math.min(6,L.z*1.2)}},
{h:'Click all nine squares, then press Skip.',ui:()=>{el('h2','Select all squares with spikes');let n=0;for(let i=0;i<9;i++){const b=btn('🌳',()=>{if(b.textContent!=='▲▲▲'){b.textContent='▲▲▲';n++}},280+i%3*80,90+(i/3|0)*80);b.style.cssText+=';width:76px;height:76px;padding:0'}
 btn('Verify',()=>{fail();load(27)},290,350);btn('Skip',()=>{if(n===9)win();else fail()},440,350)}},
{h:'Arrows now move the DOOR. Bring it to your square.',p:L=>{const d=L.door;d.x=700;d.y=60;L.spikes=[R(600,364,64,16)];
 L.tick=()=>{const k=(a,b)=>!!(keys[a]||keys[b]);p.vx=2.5;p.face=1;p.coyote=0;d.x+=5*(k('ArrowRight','KeyD')-k('ArrowLeft','KeyA'));d.y+=5*(k('ArrowDown','KeyS')-k('ArrowUp','KeyW'))}}},
{h:'Aim ahead of the dot. It slows down after five misses.',ui:()=>{el('h2','Click the button.');const b=btn('',win,100,100);b.style.cssText+=';width:24px;height:24px;padding:10px;background:#fff;background-clip:content-box';
 let x=100,y=100,vx=3,vy=2;ui.onclick=fail;timers.push(setInterval(()=>{const k=fails[29]>=5?.4:1;x+=vx*k;y+=vy*k;if(x<0)vx=3;if(x>776)vx=-3;if(y<80)vy=2;if(y>400)vy=-2;b.style.left=x+'px';b.style.top=y+'px'},16))}},
{h:'You can steer in mid-air. Let go of the arrows to drop straight down.',p:L=>{L.speed=9;L.jelly=1;L.solids=[floor(0,150),floor(330,100),floor(600,200)]}}
];

function load(n){
 timers.forEach(clearInterval);timers=[];grid.style.display='none';parts=[];dead=0;age=0;
 if(n>MAX){showUI();el('h1','You beat all 30 levels!');el('p','Levels 31–50 are not built yet.');age=-1e9;return}
 cur=n;$('title').textContent='Level '+n;const d=LV[n-1];
 showUI();
 if(d.ui){d.ui();return}
 mode='platformer';ui.style.display='none';
 L={solids:[floor(0,800)],spikes:[],door:R(740,336,30,44),start:[40,360],g:1};d.p(L);$('c').style.transform=L.mirror?'scale(-1,-1)':'';
 p={x:L.start[0],y:L.start[1],w:20,h:20,vx:0,vy:0,coyote:0,face:1};
}

function step(){
 const sneak=keys.ShiftLeft||keys.ShiftRight;
 let dir=(keys.ArrowRight||keys.KeyD?1:0)-(keys.ArrowLeft||keys.KeyA?1:0);if(L.inv)dir=-dir;
 if(dir)p.face=dir;p.vx=dir*(sneak?1.5:L.speed||4);
 const j=keys.Space||keys.KeyW||keys.ArrowUp;
 if(L.tick)L.tick(sneak);
 if(j&&!p.held&&p.coyote>0){p.vy=-10.5*L.g;p.coyote=0;sfx.jump();if(L.jumped)L.jumped()}
 p.held=j;
 p.vy=Math.max(-12,Math.min(12,p.vy+(L.grav||.55)*L.g));
 const dx=p.vx+(L.wind||0);p.x+=dx;
 if(dx)for(const r of L.solids)if(hit(R(p.x,p.y+6,p.w,8),r))p.x=dx>0?r.x-p.w:r.x+r.w;
 p.y+=p.vy;let ground=false;
 for(const r of L.solids)if(hit(p,r)){const above=p.y+p.h/2<r.y+r.h/2;p.y=above?r.y-p.h:r.y+r.h;if(above===(L.g>0)){ground=true;if(L.jelly)r.j=1}p.vy=0}
 p.coyote=ground?7:p.coyote-1;
 if(ground&&L.jelly){p.vy=-11;sfx.jump()}
 p.x=Math.min(780,L.open?p.x:Math.max(0,p.x));
 if(L.open&&p.x<-20)return win();
 if(L.spikes.some(r=>hit(p,r))||p.y>470||p.y<-60)die();
 else if(!L.locked&&hit(p,L.door))(L.onDoor||win)();
}

function draw(){
 ctx.save();ctx.fillStyle='#211b40';ctx.fillRect(0,0,800,450);ctx.font='16px monospace';
 if(shake)ctx.translate(Math.random()*shake-shake/2,Math.random()*shake-shake/2);
 if(L.z){ctx.translate(p.x+10,p.y+10);ctx.scale(L.z,L.z);ctx.translate(-p.x-10,-p.y-10)}
 for(const r of L.solids)if(!r.hide){ctx.fillStyle=r.j?'#7be495':'#8d86c9';ctx.fillRect(r.x,r.y,r.w,r.h)}
 L.spikes.forEach(r=>{if(r.laser){ctx.fillStyle='#ff4d6d';ctx.fillRect(r.x,r.y,r.w,r.h)}else tri(r)});
 const d=L.door;ctx.shadowBlur=20;ctx.shadowColor=ctx.fillStyle='#4ee6a8';ctx.fillRect(d.x,d.y,d.w,d.h);ctx.shadowBlur=0;
 if(L.art)L.art();
 if(!dead){ctx.fillStyle='#ffd23f';ctx.fillRect(p.x,p.y,20,20);ctx.fillStyle='#000';const e=p.face>0?8:2;ctx.fillRect(p.x+e,p.y+5,3,5);ctx.fillRect(p.x+e+7,p.y+5,3,5)}
 if(L.dark){const g=ctx.createRadialGradient(p.x+10,p.y+10,50,p.x+10,p.y+10,150);g.addColorStop(0,'rgba(0,0,0,0)');g.addColorStop(1,'#000');ctx.fillStyle=g;ctx.fillRect(-20,-20,840,490)}
 ctx.fillStyle='#ffd23f';parts.forEach(q=>ctx.fillRect(q.x,q.y,5,5));
 ctx.restore();
}

let last=performance.now(),acc=0;
function frame(now){
 acc+=Math.min(100,now-last);last=now;
 for(;acc>=1000/60;acc-=1000/60){
  if(grid.style.display==='block')continue;
  age++;save.t+=1/60;if(shake)shake--;
  parts=parts.filter(q=>(q.x+=q.vx,q.y+=q.vy+=.3,--q.l>0));
  if(mode==='platformer'){if(dead){if(!--dead)load(cur)}else step()}
 }
 if(mode==='platformer')draw();
 $('stage').style.transform=shake&&mode==='ui'?`translateX(${Math.random()*shake-shake/2}px)`:'';
 $('dc').textContent='Deaths: '+save.d;
 $('tm').textContent='Time '+(save.t/60|0)+':'+String(save.t%60|0).padStart(2,'0');
 $('hint').textContent=fails[cur]>=5||age>2700?'Hint: '+LV[cur-1].h:'';
 requestAnimationFrame(frame);
}

$('snd').onclick=e=>{muted=!muted;e.target.textContent='Sound: '+(muted?'off':'on');e.target.blur()};
$('lv').onclick=e=>{e.target.blur();keys={};if(grid.style.display==='block'){grid.style.display='none';return}
 grid.style.display='block';grid.innerHTML='<h2>Level select</h2><p>Green = unlocked. All are open for testing.</p>';
 for(let i=1;i<=MAX;i++){const b=document.createElement('button');b.textContent=i;b.style.cssText='width:110px;background:'+(i<=save.u?'#4ee6a8':'#bbb');b.onclick=()=>load(i);grid.append(b)}};
onkeydown=e=>{keys[e.code]=true;if(mode==='platformer'){if(/Space|Arrow/.test(e.code))e.preventDefault();if(e.code==='KeyR'&&!dead)load(cur)}};
onkeyup=e=>keys[e.code]=false;
onblur=()=>keys={};
onpagehide=store;
$('title').onclick=()=>{if(cur===21&&mode==='ui')win()};
load(Math.min(save.u,MAX));requestAnimationFrame(frame);
</script></body></html>
