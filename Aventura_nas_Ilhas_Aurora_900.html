<!doctype html><html lang="pt-BR"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Aventura nas Ilhas Aurora</title>
<meta name="claude:search" content="Jogo de plataforma original em português com uma jornada de 14 cenários diferentes, chefes, poderes, montaria e três espaços de salvamento. Funciona com teclado ou botões de toque.">
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@600;800&display=swap" rel="stylesheet">
<style>
:root{box-sizing:border-box;color-scheme:dark;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}*{box-sizing:border-box}
html,body{height:100%;margin:0}body{background:#132348;color:#fff;font:600 15px 'Baloo 2',system-ui,sans-serif;overflow:hidden;touch-action:manipulation;user-select:none;-webkit-user-select:none}
canvas{position:absolute;inset:0;width:100%;height:100%;object-fit:contain}
#ui{position:absolute;inset:0;overflow:auto;display:flex;padding:12px}#ui:empty{display:none}
.p{margin:auto;width:min(430px,100%);text-align:center}.card{background:#132348e8;border-radius:22px;padding:14px}
h1{font-size:clamp(28px,8vw,46px);line-height:1;margin:0 0 12px;color:#ffe28a;text-shadow:0 4px #b8456b}h2,h3{margin:6px}
button{font:inherit;border:0;border-radius:14px;padding:9px 14px;margin:4px;background:#ffcf5c;color:#1b2450;box-shadow:0 4px #b4742a;cursor:pointer;transition:transform .12s}
button:hover{transform:scale(1.05)}button:active{transform:scale(.95)}button:disabled{opacity:.35}button.w{display:block;width:100%;margin:10px 0;font-size:20px}
label{display:flex;justify-content:space-between;align-items:center;margin:6px;gap:8px}
#pad{position:fixed;inset:0;display:none;pointer-events:none}#pad>*,#pad button{position:absolute;pointer-events:auto;touch-action:none}
#joy{left:14px;bottom:calc(14px + env(safe-area-inset-bottom,0px));width:calc(var(--t)*1.8);height:calc(var(--t)*1.8);border-radius:50%;background:#fff2;border:2px solid #fff6}
#knob{position:absolute;left:30%;top:30%;width:40%;height:40%;border-radius:50%;background:#fffb;pointer-events:none}
#pad button{width:var(--t);height:var(--t);border-radius:50%;margin:0;padding:0;opacity:.8;background:radial-gradient(circle at 35% 30%,#fff6cf,#ffb938);border:2px solid #fffa;bottom:calc(14px + env(safe-area-inset-bottom,0px));right:14px;font-size:20px}
#pad [data-k=act]{right:calc(var(--t) + 26px)}#pad [data-k=pause]{bottom:auto;top:calc(8px + env(safe-area-inset-top,0px));width:34px;height:34px;font-size:13px}
.g{display:grid;grid-template-columns:repeat(6,1fr)}.g button{padding:6px 0}
#pad [data-k=down]{bottom:calc(var(--t) + 26px + env(safe-area-inset-bottom,0px))}
</style></head><body><canvas id="c"></canvas><div id="ui"></div>
<div id="pad"><div id="joy"><div id="knob"></div></div><button data-k="act" aria-label="Atacar">✦</button><button data-k="jump" aria-label="Pular">▲</button><button data-k="down" aria-label="Agachar">▼</button><button data-k="pause">II</button></div>
<script>
const $=s=>document.querySelector(s),cv=$('#c'),g=cv.getContext('2d');
const load=(k,d)=>{try{return JSON.parse(localStorage.getItem(k))??d}catch(e){return d}},store=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
const DEF={mus:5,sfx:7,hq:1,res:2,touch:56,keys:{left:'ArrowLeft',right:'ArrowRight',down:'ArrowDown',jump:'Space',act:'KeyX',pause:'Escape'}};
let cfg=Object.assign(structuredClone(DEF),load('av_cfg',{}));
const W=512,H=288,T=24;
function apply(){cv.width=W*cfg.res;cv.height=H*cfg.res;document.documentElement.style.setProperty('--t',cfg.touch+'px');store('av_cfg',cfg)}apply();
// nome, céu, chão, topo, tom, chefe
const WORLDS=[['Praia Coral','#6fd3ff','#d9a05b','#58c46b',262,'Caranguejão'],['Gruta de Cristal','#241b46','#5b4a78','#8ee6e0',196,'Toupeira-Rei'],['Mar Profundo','#0d5c8f','#2f7f77','#f0cf7a',220,'Polvo Capitão'],['Serra Gelada','#b9d9ff','#6f8fc9','#fff',294,'Iéti Ranzinza'],['Reino das Nuvens','#ffc3d8','#b9a7ee','#fff',330,'Gavião Trovão'],['Vulcão Sombrio','#3b0f24','#4a2e35','#ff7a3d',175,'Dragão Brasa']];
const HEROES=[['Téo','#e8503a',1,1],['Nina','#8b5cf6',1,1.12],['Bia','#12a594',1.22,1],['Cacau','#a0622d',1.1,1.05]];
const CAPI=[['#b07a45','come inimigos'],['#d9483b','cospe fogo'],['#3d86d8','plana'],['#e6b422','esmaga o chão']];
WORLDS.push(['A Grande Caverna','#141032','#4b3f6b','#7df9ff',196],['O Túnel Misterioso','#17110f','#6b4a32','#c99a4b',220],['A Aventura do Trem','#ff9a62','#7a5236','#8aa84f',294],['O Reino do Gelo','#7fd8ff','#4f86c6','#eaffff',330],['A Montanha de Neve','#8295b8','#5c6784','#fff',175],['A Aventura na Lua','#05061a','#777b90','#c9ccdd',147,'Devorador Lunar']);
// jornada: nome,céu,céu2,chão,topo,cenário,inimigos,obstáculo,movimento,segmentos,objetivo,melodia,timbre
const J=[
['Floresta Verde','#7ad7ff','#e6ffd0','#7a4f2d','#4cc24a','tree','🐛🦔🐝🦋','🌵','fixo',[0,1,3,2],['🌸','Flores',3],[0,4,7,4,9,7,4,2],'triangle'],
['Praia Tropical','#38c6ff','#fff0c2','#e0b872','#f7dc97','beach','🦀🐡🐦🪼','🥥','cai',[0,4,5,2],['🐚','Conchas',4],[7,9,12,-1,9,7,4,-1,5,9],'sine'],
['Verão nas Montanhas','#ff9d4d','#ffe58a','#8a5a32','#a8c23a','summer','🦎🐍🦜🐝','🪨','rola',[3,1,8,0],['🥭','Mangas',5],[0,7,5,9,7,12,9,5],'square'],
['Floresta Misteriosa','#16213f','#4a2f6b','#2d2438','#4f7a5a','mist','🐸🕷🦉👻','🟣','gira',[2,9,3,6],['🗝','Chaves secretas',3],[0,3,-1,6,-1,3,1,-1],'sine'],
['Caverna de Cristais','#0b0a1f','#24305c','#4b4470','#7df9ff','cave','🐌🦂🦇👻','🔻','cai',[3,8,9,7],['💎','Cristais',4],[12,-1,7,-1,10,-1,3,-1],'triangle'],
['Túnel Misterioso','#120c0a','#3a2618','#5a4030','#c99a4b','tunnel','🐀🕷🦇👻','⚙','pendulo',[9,2,4,6],null,[0,1,0,-1,0,6,5,-1],'sawtooth'],
['Sobre o Trem','#ff8a65','#ffd9a0','#6d4a38','#c2413b','train','🐀🦔🦅🐝','🚧','vem',[0],null,[0,0,7,0,0,7,9,10],'square'],
['Reino Congelado','#6fd0ff','#e8fbff','#5b93cc','#dff8ff','ice','🐧🦭🕊👻','🧊','cai',[5,7,0,4],['❄','Flocos',4],[12,16,19,16,14,11,14,-1],'sine'],
['Montanhas de Neve','#7f8fb5','#dfe6f5','#59647f','#ffffff','snow','🐺🦔🦅👻','⚪','rola',[3,4,7,1],['🚩','Bandeiras',3],[0,-1,7,-1,8,7,3,-1],'triangle'],
['Vulcão','#2a0611','#c2431f','#3a2328','#ff7a3d','volcano','🦂🐲🦇👹','🔥','jato',[4,5,0,8],['🥚','Ovos de dragão',3],[0,0,3,0,6,5,3,1],'sawtooth'],
['Castelo Misterioso','#1a1036','#6a3d7a','#4e4a5e','#9a93ab','castle','🐀💀🦇👻','⛓','pendulo',[1,9,3,2],['👑','Coroa do rei',1],[0,3,7,8,7,3,2,-1],'square'],
['Lua','#02030c','#151a38','#777b90','#c9ccdd','moon','👾🤖🛸👽','☄','cai',[7,5,0,8,4],null,[0,7,12,14,16,14,12,7],'sine'],
['Deserto das Pirâmides','#5ec0e8','#ffe2a8','#b9813f','#edc66a','desert','🦂🐍🦅👻','🌀','rola',[0,6,1,5],['🏺','Relíquias',4],[0,1,4,5,7,8,7,4],'triangle'],
['Cidade Neon','#090420','#3b1366','#25214a','#ff3fd0','city','🤖📦🛸👾','⚡','jato',[5,2,9,4],['🔋','Baterias',5],[0,-1,12,7,-1,10,5,7],'square']];
J.forEach((j,i)=>WORLDS.push([j[0],j[1],j[3],j[4],[262,294,330,175,196,147,247,392,220,131,165,147,277,233][i],'']));
function journey(o,i,n){const j=J[i];if(i==6)mission(o,2,n);if(i==11){mission(o,5,n)}o.rel=[];
const q=j[10];if(q)for(let k=0;k<q[2];k++)o.rel.push({x:(11+12*Math.floor((k+1)*(n-1)/q[2]))*T,y:150,w:18,h:22});
for(let k=1;k<n;k+=i==11?3:2){const x=(12+12*k-1)*T;o.Z2.push({x,x0:x,y:218,w:18,h:18,f:k})}
if(i==5)o.lim=75;o.goal=q?q[1]:i==5?'Escape em 75s':i==11?'Vença o chefe':'Atravesse os vagões';o.nq=q?q[2]:0}
function hazard(z,m){const a=L.time*2+z.f;if(m=='cai'){z.y=((a*.45)%1)*260-20}if(m=='rola')z.x=z.x0+Math.sin(a)*60;if(m=='gira'){z.x=z.x0+Math.cos(a)*40;z.y=170+Math.sin(a)*40}if(m=='pendulo'){z.x=z.x0+Math.sin(a)*55;z.y=200-Math.abs(Math.sin(a))*50}if(m=='jato')z.y=218-Math.max(0,Math.sin(a))*90;if(m=='vem')z.x=z.x0+96-(a*70%192)}
const E_=(c,x,y,n=22)=>{g.font=n+'px sans-serif';g.fillStyle='#fff';g.fillText([...c].join(''),x,y)};
function cen(w,cx){const j=J[w-12],k=j[5],gr=g.createLinearGradient(0,0,0,H);gr.addColorStop(0,j[1]);gr.addColorStop(1,j[2]);g.fillStyle=gr;g.fillRect(0,0,W,H);
const P3=(c,a)=>{g.fillStyle=c;g.beginPath();a.forEach((p,i)=>i?g.lineTo(...p):g.moveTo(...p));g.fill()},rep=(gap,v,f)=>{for(let i=0;i<9;i++)f(((i*gap-cx*v)%(gap*9)+gap*9)%(gap*9)-100,i)};
if('mist cave tunnel city moon castle'.includes(k))for(let i=0;i<40;i++)R((i*89)%W,(i*47)%170,2,2,'#fff8');else O(420,55,26,'#fff3a8');
if(k=='moon'){O(90,60,34,'#3b82f6');O(80,52,12,'#4ade80');rep(120,.3,x=>{R(x,215,100,50,'#50546a',25);R(x+30,225,36,9,'#33364a',4)})}
if(k=='tree'||k=='mist')for(const[v,c,h]of[[.15,k=='tree'?'#6fbf73':'#2b2350',90],[.4,k=='tree'?'#2e8b45':'#14102c',140]])rep(75,v,(x,i)=>{const y=246-h-i%3*14;R(x,y,10,270-y,k=='tree'?'#6b432f':'#0d0a1e');O(x+5,y,28,c);O(x-14,y+18,20,c);O(x+24,y+18,20,c)});
if(k=='beach'){R(0,165,W,123,'#1497c9');for(let i=0;i<30;i++)R((i*71+t*20)%W,172+(i*13)%90,22,2,'#fff9');rep(140,.4,x=>{R(x,130,9,130,'#8a5a32',4);for(const[a,b]of[[-45,20],[45,20],[-32,-22],[32,-22]])P3('#1f9d55',[[x+4,130],[x+a,130+b],[x+a*.5,130+b*.2-14]])})}
if(k=='summer'||k=='snow'||k=='volcano'||k=='desert'){const c={summer:'#6e8f3a',snow:'#8b9bc0',volcano:'#3b1a22',desert:'#d39a4e'}[k];rep(150,.2,(x,i)=>{const h=120+i%3*35;P3(c,[[x-110,288],[x,288-h],[x+110,288]]);if(k=='snow')P3('#fff',[[x-30,318-h],[x,288-h],[x+30,318-h]]);if(k=='volcano'){O(x,288-h,14+Math.sin(t*5+i)*4,'#ff7a1e');R(x-4,290-h,8,60,'#ff5a1e',4)}});if(k=='summer')rep(110,.5,x=>E_('🌿',x,250,48))}
if(k=='cave'||k=='ice'||k=='tunnel')rep(90,.35,(x,i)=>{const c=k=='cave'?['#4de8ff','#c77dff'][i%2]:k=='ice'?'#bdeeff':'#46301f';P3(c,[[x,0],[x+18,60+i%3*30],[x+36,0]]);P3(c,[[x+30,260],[x+50,200-i%3*28],[x+70,260]]);if(k=='tunnel'){R(x,0,10,260,'#6b4a2c');O(x+5,90,6+Math.sin(t*8+i),'#ffb347')}});
if(k=='castle'||k=='city')rep(100,.3,(x,i)=>{const y=90+i%4*25;R(x,y,62,200,k=='city'?'#17103a':'#2d2444');if(k=='castle')for(let a=0;a<62;a+=22)R(x+a,y-14,14,16,'#2d2444');for(let a=10;a<55;a+=18)for(let b=y+14;b<240;b+=28)R(x+a,b,8,12,(a+b+i)%3?k=='city'?'#36f1ff':'#ffd166':'#0006')});
if(k=='train'){rep(160,.9,x=>O(x,300,110,'#9c6b4a'));for(let i=0;i<6;i++){const x=600-(t*260+i*110)%660;R(x,120,6,140,'#4a3426');R(x-14,128,34,4,'#4a3426')}}}
// áudio
let ac,step=0;const audio=()=>{ac??=new AudioContext();ac.resume()};
function tone(f,d,v,type='square'){if(!ac||!v)return;const o=ac.createOscillator(),a=ac.createGain();o.type=type;o.frequency.value=f;a.gain.setValueAtTime(v/150,ac.currentTime);a.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.connect(a).connect(ac.destination);o.start();o.stop(ac.currentTime+d)}
const sfx=f=>{tone(f,.12,cfg.sfx);setTimeout(()=>tone(f*1.5,.1,cfg.sfx),60)};
setInterval(()=>{if(mode=='pause')return;const w=L?L.w:0;if(w>11){const j=J[w-12],m=j[11],f=WORLDS[w][4],v=m[step++%m.length];if(v>=0)tone(f*2**(v/12),.2,cfg.mus,j[12]);if(step%4==1)tone(f/2,.3,cfg.mus,'sine');return}const boss=L&&L.boss,base=WORLDS[w][4],n=(boss?[0,0,3,0,6,0,3,1]:[[0,4,7,9,7,4,2,-1,5,9,12,9,7,-1,4,2],[0,-1,3,-1,7,6,3,-1],[7,-1,9,12,-1,9,4,-1],[12,11,7,-1,9,7,4,-1],[0,7,12,14,16,14,12,7],[0,1,0,5,3,1,0,-1]][w%6])[step++%(boss?8:[16,8,8,8,8,8][w%6])];if(boss)tone(base/4,.15,cfg.mus,'sawtooth');if(mode=='play'&&step%23==0)tone([1900,950,420,1300,1600,80][w],.18,cfg.sfx/2,'sine');if(n>=0)tone(base*2**(n/12),.2,cfg.mus,'triangle');if(step%4==1)tone(base/2,.3,cfg.mus,'sine')},210);
// estado
let S,slot,L,P,mode='menu',t=0,cam=0,K={},hit={};
const save=()=>{store('av_s'+slot,S);store('av_last',slot)};
const ui=(h,c='card')=>{$('#ui').innerHTML=h?`<div class="p ${c}">${h}</div>`:''};
const btn=(txt,fn,cls='',off)=>`<button class="${cls}" ${off?'disabled':''} onclick="audio();${fn}">${txt}</button>`;
let prog=s=>`${HEROES[s.hero][0]}: ${Object.keys(s.done).filter(k=>!k.endsWith('k')&&parseInt(k)<6).length}/144 fases antigas, jornada ${s.fase||0}/14, ${s.lives} vidas, ${s.score} pontos`;
function menu(){mode='menu';L=null;$('#pad').style.display='none';const n=load('av_last',null),s=n!=null&&load('av_s'+n,null);ui(`<h1>Aventura nas<br>Ilhas Aurora</h1>${btn('Continuar','cont()','w',!s)}<div>${s?prog(s):'Nenhum jogo salvo'}</div>${btn('Novo jogo','slots()','w')}${btn('Configurações','config()','w')}${btn('⛶ Tela cheia','full()','w')}`,'')}
function cont(){slot=load('av_last',0);S=load('av_s'+slot);map()}
function slots(){ui('<h2>Escolha um espaço</h2>'+[0,1,2].map(i=>{const s=load('av_s'+i);return btn(`Espaço ${i+1}: ${s?prog(s):'vazio'}`,`pick(${i},${!!s},this)`,'w')}).join('')+btn('Voltar','menu()'))}
function pick(i,used,el){if(used&&!el.dataset.ok){el.dataset.ok=1;el.textContent='Toque de novo para substituir este save';return}slot=i;ui('<h2>Quem vai explorar?</h2>'+HEROES.slice(0,3).map((h,j)=>btn(h[0]+['<br><small>equilibrado</small>','<br><small>pula alto</small>','<br><small>corre muito</small>'][j],`start(${j})`)).join('')+'<p>Cacau é liberado ao vencer 2 chefes.</p>'+btn('Voltar','slots()'))}
function start(h){S={hero:h,lives:5,coins:0,score:0,done:{},pow:0};save();map()}
const open=(w,s)=>s?!!S.done[w+'-'+(s-1)]:!w||!!S.done[w-1+'-23'];
let mw=0;
let antigo=0;function map(){if(antigo)return mapa();mode='map';L=null;$('#pad').style.display='none';ui(`<h2>Jornada das Ilhas</h2><div>${prog(S)}</div>${J.map((j,i)=>btn(((S.fase||0)>i?'✓ ':'')+(i+1)+'. '+j[0],`play(${i+12},0)`,'',i>(S.fase||0))).join('')}<h3>Herói</h3>${HEROES.map((h,j)=>btn((S.hero==j?'● ':'')+h[0],`S.hero=${j};save();map()`,'',j==3&&WORLDS.slice(0,6).filter((_,w)=>S.done[w+'-23']).length<2)).join('')}<br>${btn('Fases antigas','antigo=1;map()')}${btn('Menu inicial','menu()')}`)}
function mapa(){mode='map';L=null;$('#pad').style.display='none';const bosses=WORLDS.filter((_,w)=>S.done[w+'-23']).length;
ui(`<h2>${WORLDS[mw][0]}</h2><div>${prog(S)}</div><div>${WORLDS.slice(0,6).map((w,i)=>btn(i+1,`mw=${i};map()`,'',!open(i,0))).join('')}</div><div class="g">${[...Array(24)].map((_,s)=>btn(s==23?'🏰':(S.done[mw+'-'+s]?'✓':'')+(s+1),`play(${mw},${s})`,'',!open(mw,s))).join('')}</div><h3>Herói</h3>`+HEROES.map((h,j)=>btn((S.hero==j?'● ':'')+h[0],`S.hero=${j};save();map()`,'',j==3&&bosses<2)).join('')+'<br>'+btn('🚀 Missões especiais','missions()','w')+btn('Voltar à Jornada','antigo=0;map()')+btn('Menu inicial','menu()'))}
function missions(){ui('<h2>Missões especiais</h2>'+WORLDS.slice(6).map((m,i)=>btn((S.done[i+6+'-0']?'✓ ':'')+m[0],`play(${i+6},0)`,'w',i&&!S.done[i+5+'-0'])).join('')+btn('Voltar','map()'))}
function config(){const r=(k,n,a,b,s=1)=>`<label>${n}<input type="range" min="${a}" max="${b}" step="${s}" value="${cfg[k]}" oninput="cfg.${k}=+this.value;apply()"></label>`;
const names={left:'Esquerda',right:'Direita',down:'Descer',jump:'Pular',act:'Ação/correr',pause:'Pausa'};
ui('<h2>Configurações</h2>'+r('mus','Música',0,10)+r('sfx','Efeitos',0,10)+r('res','Resolução',1,3)+r('touch','Tamanho dos botões de toque',44,72,4)+btn('Gráficos: '+(cfg.hq?'altos (sombras e partículas)':'leves'),'cfg.hq^=1;apply();config()')+btn('Tela cheia','full()')+'<h3>Teclas</h3>'+Object.keys(names).map(k=>btn(names[k]+': '+cfg.keys[k],`bind('${k}',this)`)).join('')+'<br>'+btn('Restaurar padrão','cfg=structuredClone(DEF);apply();config()')+btn('Voltar','menu()'))}
let waiting;function bind(k,el){waiting=k;el.textContent='Aperte uma tecla…'}
function noFull(){const d=document.createElement('div');d.textContent='Este navegador bloqueou a tela cheia. Abra o link no Chrome e vire o celular de lado.';d.style.cssText='position:fixed;top:8px;left:8%;right:8%;padding:10px;background:#000d;border-radius:12px;text-align:center;z-index:9';document.body.append(d);setTimeout(()=>d.remove(),4500)}
function full(){const d=document;if(d.fullscreenElement){d.exitFullscreen();return}const r=d.documentElement.requestFullscreen?.();if(!r)return noFull();r.then(()=>screen.orientation?.lock?.('landscape').catch(()=>{})).catch(noFull)}
// fases: cada uma tem semente própria; a dificuldade cresce com s
function build(w,s){let seed=w*977+s*131+17;const rnd=n=>(seed=(seed*16807)%2147483647)%n;
const s0=s;if(w>5)s=w>11?3+((w-12)>>1):14;const boss_=s==23,n=boss_?6:6+(s>>2),N=12+12*n+(boss_?22:14),gap=s==0?2:s<3?3:s<12?3+rnd(2):4;
const m=[...Array(12)].map((_,y)=>Array(N).fill(y>9?1:0)),E=[],C=[],M=[];let key=null;
const set=(x,y,v)=>m[y][x]=v,hole=(x,l)=>{for(let j=0;j<l;j++){set(x+j,10,0);set(x+j,11,0)}};
const coin=(x,y,o)=>C.push({x:x*T+6,y:y*T+4,w:12,h:16,...o});
const pool=s==0?[0,1,2]:s<3?[0,1,2,3,6]:[0,1,3,4,5,6,7,8,9];if(w>11){pool.length=0;pool.push(...J[w-12][9])}else if(w>5){pool.length=0;pool.push(...[[3,8,9,6,7],[9,5,2,4,8],[0],[0,5,7,6,4],[3,4,7,0,8],[7,5,0,8,4]][w-6])}let k=-1;
for(let i=0;i<n;i++){const x=12+i*12;let q=pool[rnd(pool.length)];if(q==k)q=pool[(pool.indexOf(q)+1)%pool.length];k=q;
if(q==0){hole(x+3,gap);for(let j=2;j<gap+4;j++)coin(x+j,6)}
else if(q==1){for(let j=0;j<5;j++){set(x+j,7,j==2?3:2);coin(x+j,5)}set(x+7,6,6);if(s%5==2&&!key)key={x:(x+4)*T,y:4*T,w:16,h:20}}
else if(q==2){set(x+3,9,4);set(x+7,9,4);set(x+7,8,4)}
else if(q==3){for(let j=1;j<5;j++)for(let r=0;r<j;r++)set(x+j,9-r,2);hole(x+5,s<3?2:3);coin(x+6,4)}
else if(q==4){hole(x,9);const pw=s<10?2:1;for(let a=2;a<9;a+=pw+2)for(let j=0;j<pw&&a+j<9;j++){set(x+a+j,10,2);coin(x+a+j,8)}}
else if(q==5){hole(x,8);M.push({x:x*T,y:240,w:s<12?56:40,h:10,x0:x*T+70,y0:240,ax:64,ay:0});coin(x+4,7)}
else if(q==6){for(let j=0;j<Math.min(gap,4);j++)set(x+3+j,10,8)}
else if(q==7){hole(x,9);for(const[a,y]of[[1,9],[4,7],[7,9]]){set(x+a,y,2);if(s<16)set(x+a+1,y,2);coin(x+a,y-2)}}
else if(q==8){hole(x+1,3);hole(x+6,3);set(x+4,7,8);coin(x+4,4,{big:1})}
else{set(x+3,9,7);set(x+3,8,7);for(let j=0;j<5;j++){set(x+5+j,3,2);coin(x+5+j,2,{big:j==4})}}
if(i%2==0)coin(x-1,8,{heart:1});
for(let j=0;j<(s==0?i%2:s<12?1:2);j++){const ty=s==0?0:rnd(s<3?2:4),ex=(x+10+j)*T,y=ty>1?150-j*40:216;E.push({x:ex,y,y0:y,w:20,h:20,vx:-30-s*2-Math.min(w,5)*4,vy:0,ty})}}
set(7,7,3);
for(let i=1;i<n;i+=2)M.push({x:(12+i*12)*T,y:135,w:40,h:24,x0:(12+i*12)*T,y0:135,ax:0,ay:28});
const boss=boss_?{x:(N-9)*T,y:180,w:48,h:56,vx:-60-w*10,vy:0,hp:3+(w>2)+(w>4),inv:0,cd:2}:null;
const o={w,s:s0,N,m,E,C,M,key,boss,shots:[],fx:[],flag:(N-4)*T,cp:11+12*(n>>1),time:0,Z:[],rel:[]};o.Z2=[];if(w>11)journey(o,w-12,n);else if(w>5)mission(o,w-6,n);return o}
function mission(o,i,n){const N=o.N;
if(i==2){for(const r of o.m)r.fill(0,8,N-8);o.M=[];o.C=[];o.E=o.E.filter(e=>e.ty>1);const c=Math.floor((N-22)/7),h=c>>1;for(let a=0;a<=c;a++)o.M.push({x:(8+a*7)*T,y:216,w:120,h:20,x0:(8+a*7)*T,y0:216,ax:a&&a!=h?(a%2?20:-20):0,ay:0,train:1});o.cp=10+h*7}
if(i<2)for(let a=1;a<n;a+=2)if(a!=n>>1)o.Z.push({x:(10+12*a)*T,y:200,w:36,h:21});
if(i<5)for(const f of[.25,.5,.75])o.rel.push({x:(11+12*Math.floor(n*f))*T,y:150,w:18,h:22});
else{for(let y=0;y<12;y++)o.m[y].fill(y>9?1:0,N-20,N);o.boss={x:(N-10)*T,y:136,w:96,h:104,vx:-70,vy:0,hp:10,inv:0,cd:2,moon:1,a:0}}}
function play(w,s,cp){L=build(w,s);mw=w<6?w:0;const start=cp?L.cp*T:48;P={x:start,y:180,w:16,h:S.pow?30:22,vx:0,vy:0,pow:S.pow,hp:100,inv:1,star:0,mount:null,face:1,ground:0,air:0,cool:0,at:cp||0};
L.E=L.E.filter(e=>Math.abs(e.x-start)>150);L.egg=s%3==1||w>11&&w%3==1?{x:9*T,y:216,w:24,h:24,c:(w+s)%4}:0;cam=Math.max(0,start-200);K={};mode='play';ui('');$('#pad').style.display='block'}
function pause(){if(mode=='play'){mode='pause';ui(`<h2>Pausa</h2>${btn('Continuar',"mode='play';ui('')",'w')}${btn('Reiniciar fase',`play(${L.w},${L.s})`,'w')}${btn('⛶ Tela cheia','full()','w')}${btn('Voltar ao mapa','map()','w')}`)}else if(mode=='pause'){mode='play';ui('')}}
function dust(x,y){if(cfg.hq)for(let i=-1;i<2;i++)L.fx.push({x,y,vx:i*30,vy:-18,l:.3,c:'#eadcbbcc'})}
function die(){if(mode!='play')return;mode='lose';L.wt=1.2;if(P.y>280&&L.w!=4)burst(P.x,265,L.w==5?'#ffb03a':'#bfefff');P.vy=-420;sfx(120)}
function die2(){S.lives--;S.pow=0;sfx(140);const{w,s}=L,at=P.at;if(S.lives<=0){S.lives=5;S.score=0;save();mode='over';ui(`<h2>Fim das vidas</h2><p>Sua pontuação zerou, mas as fases continuam liberadas.</p>${btn('Voltar ao mapa','map()','w')}`)}else{save();play(w,s,at)}}
function win(){mode='win';const{w,s}=L;S.done[w+'-'+s]=1;if(w>11)S.fase=Math.max(S.fase||0,w-11);S.pow=P.pow;S.score+=1000;S.best=Math.max(S.best||0,S.score);save();sfx(660);setTimeout(()=>sfx(880),200);L.wt=2.5;K={};
ui(`<h1>${w>11?'Fase '+(w-11)+' concluída!':w>5?'MISSÃO CONCLUÍDA':'Fase '+(s+1)+' vencida!'}</h1><div>Jogo salvo. ${S.score} pontos</div>`,'')}
function next(){const{w,s}=L;if(w>11){if(w<25){mode='trans';L.nw=w+1;L.wt=3;ui('')}else{mode='over';ui(`<h2>Jornada completa!</h2>${btn('Ver fases','map()','w')}`)}return}if(w>5&&w<11)play(w+1,0);else if(w<6&&s<23)play(w,s+1);else if(w<5)play(w+1,0);else{mode='over';ui(`<h2>Você salvou as Ilhas Aurora!</h2><p>${S.score} pontos (recorde ${S.best})</p>${btn('Ir ao mapa','map()','w')}`)}}
function hurt(){if(P.inv>0||P.star>0)return;P.inv=1.5;sfx(180);if(P.mount!=null){P.mount=null;return}P.hp-=L.w<6&&L.s<3?20:L.s<16?34:50;if(P.pow){P.pow=P.pow>1?1:0;if(!P.pow)P.h=22}if(P.hp<=0)die()}
const over=(a,b)=>a.x<b.x+b.w&&a.x+a.w>b.x&&a.y<b.y+b.h&&a.y+a.h>b.y;
const tile=(x,y)=>x<0||x>=L.N?1:y<0||y>11?0:L.m[y][x];
function move(o,dt){o.ground=0;for(const a of['x','y']){const v=o['v'+a]*dt;o[a]+=v;for(let y=Math.floor(o.y/T);y<=Math.floor((o.y+o.h-.01)/T);y++)for(let x=Math.floor(o.x/T);x<=Math.floor((o.x+o.w-.01)/T);x++){const k=tile(x,y);if(!k||(k==6&&!(o==P&&a=='y'&&v<0)))continue;
if(a=='x'){o.x=v>0?x*T-o.w:(x+1)*T;o.wall=1}else{if(v>0){o.y=y*T-o.h;o.ground=1;if(k==8&&o==P)L.spk=1}else{o.y=(y+1)*T;if(o==P&&(k==3||k==6))bump(x,y)}o.vy=0}}}}
function bump(x,y){L.m[y][x]=5;sfx(520);S.score+=100;const p=P.pow;if(x%5==0&&y==6){S.lives++}else if(p<1){P.pow=1;P.y-=8;P.h=30}else if(p==1)P.pow=2+(x%2);else if(x%3==0)P.star=8;else addCoin(5)}
function addCoin(n){S.coins+=n;S.score+=n*10;if(S.coins>=100){S.coins-=100;S.lives++}sfx(880)}
function kill(e){e.dead=1;S.score+=200;sfx(330);burst(e.x,e.y,'#fff');burst(e.x+10,e.y+10,'#ffd43b');L.fx.push({x:e.x,y:e.y,vx:0,vy:-40,l:.8,c:'#fff',s:'+200'})}
function burst(x,y,c){if(cfg.hq)for(let i=0;i<8;i++)L.fx.push({x,y,vx:Math.cos(i)*80,vy:Math.sin(i)*80,l:.4,c})}
function update(dt){L.time+=dt;const w=L.w,h=HEROES[S.hero],water=w==2||L.fis=='agua',run=K.act||K.run?1.45:1,dir=(K.right?1:0)-(K.left?1:0);
if(dir)P.face=dir;const grip=L.fis=='gelo'||w==3||w==9||w==19?2:12,low=K.down||K.jd,full=P.pow?30:22,want=low?14:full,ty_=Math.floor((P.y+P.h-full)/T);if(want<P.h||want>P.h&&!tile(Math.floor(P.x/T),ty_)&&!tile(Math.floor((P.x+15)/T),ty_)){P.y+=P.h-want;P.h=want}P.duck=P.h<full;P.vx+=(dir*125*h[2]*run*(P.duck&&(P.ground||P.ride)?.5:1)-P.vx)*Math.min(1,dt*grip);
P.coy=P.ground||P.ride?.1:(P.coy||0)-dt;P.buf=hit.jump?.12:(P.buf||0)-dt;if(P.buf>0&&(water?hit.jump:P.coy>0)||(hit.jump&&S.hero==3&&P.air<1)){if(P.coy<=0&&!water)P.air++;P.coy=P.buf=0;P.vy=water?-230:-610*h[3]*(w==11||w==23||L.fis=='lua'?.82:1)*(P.mount!=null?1.05:1);sfx(400)}

P.vy+=(water?500:w==11||w==23||L.fis=='lua'?700:1400)*dt;const glide=K.jump&&P.vy>0&&(P.pow==3||P.mount==2);P.vy=Math.min(P.vy,glide?55:water?110:520);
const fall=P.vy;P.wall=0;L.spk=0;move(P,dt);if(P.ground&&fall>250){tone(80,.12,cfg.sfx);dust(P.x+8,P.y+P.h)}if(P.ground&&Math.abs(P.vx)>60&&(L.st=(L.st||0)-dt)<0){L.st=.24;tone(130,.04,cfg.sfx/3);dust(P.x+8-P.face*8,P.y+P.h)}if(L.spk){hurt();P.vy=-330;if(mode!='play')return}if(P.ground)P.air=0;P.ride=0;
for(const p of L.M){const ox=p.x,a=Math.sin(L.time*1.2);p.x=p.x0+p.ax*a;p.y=p.y0+p.ay*a;if(P.vy>=0&&P.x+P.w>p.x&&P.x<p.x+p.w&&P.y+P.h>p.y-4&&P.y+P.h<p.y+14){P.y=p.y-P.h;P.vy=0;P.ride=1;P.x+=p.x-ox;P.air=0}}
if(low&&P.ground&&tile(Math.floor((P.x+8)/T),Math.floor((P.y+P.h+2)/T))==7){P.x+=2*T;P.y=10;sfx(250)}
P.cool-=dt;P.inv-=dt;P.star-=dt;
if(hit.act&&P.cool<=0&&(P.pow==2||P.mount==1)){L.shots.push({x:P.x+8,y:P.y+8,w:8,h:8,vx:P.face*300,vy:0,l:1.2});P.cool=.3;sfx(600)}
if(hit.act&&P.mount==0){const z={x:P.face>0?P.x:P.x-60,y:P.y-4,w:76,h:P.h+8};L.E.forEach(e=>over(z,e)&&kill(e))}
if((hit.down||hit.jd)&&P.mount==3&&!P.ground){P.vy=600;L.E.forEach(e=>Math.abs(e.x-P.x)<90&&kill(e))}
if(L.lim&&L.time>L.lim){die();return}for(const z of L.Z2){hazard(z,J[w-12][8]);if(over(P,z)){hurt();if(mode!='play')return}}
for(const z of L.Z)if(over(P,z)){hurt();if(mode!='play')return}L.rel=L.rel.filter(r=>{if(!over(P,r))return 1;sfx(990)});
if(L.egg&&over(P,L.egg)){P.mount=L.egg.c;L.egg=0;sfx(700)}
if(P.x>L.cp*T&&!P.at&&L.s!=23){P.at=1;sfx(500)}
L.C=L.C.filter(c=>{if(!over(P,c))return 1;if(c.heart){P.hp=Math.min(100,P.hp+35);S.ap=(S.ap||0)+1;if(S.ap%5==0)S.lives++;sfx(760)}else addCoin(c.big?20:1)});
if(L.key&&over(P,L.key)){L.key=null;S.lives++;sfx(990)}
for(const s of L.shots){s.l-=dt;s.x+=s.vx*dt;s.y+=s.vy*dt;if(s.foe){if(over(P,s))hurt()}else{for(const e of L.E)if(!e.dead&&over(s,e)){kill(e);s.l=0}if(L.boss&&over(s,L.boss)){damage(.34);s.l=0}}}
for(const e of L.E){if(Math.abs(e.x-P.x)>420)continue;
if(e.ty==2){e.x+=e.vx*dt;e.y=e.y0+Math.sin(L.time*3)*30}else if(e.ty==3){e.x+=Math.sign(P.x-e.x)*28*dt;e.y+=Math.sign(P.y-e.y)*28*dt}else{e.vy+=900*dt;e.wall=0;const v=e.vx;move(e,dt);if(e.wall)e.vx=-v}
if(over(P,e)){if(P.star>0)kill(e);else if(P.vy>60&&P.y+P.h<e.y+14&&e.ty!=1&&e.ty!=3){kill(e);P.vy=-300}else hurt()}}
const b=L.boss;if(b){b.inv-=dt;b.cd-=dt;b.vy+=900*dt;b.wall=0;const v=b.vx;move(b,dt);if(b.wall||b.x<(L.N-20)*T)b.vx=b.x<(L.N-20)*T?Math.abs(v):-v;
if(b.cd<0&&Math.abs(b.x-P.x)<400){b.cd=b.moon?(b.hp<5?1.1:1.7):b.k??2.4-w*.2;const A=b.at??w;const d=Math.sign(P.x-b.x)||1,sh=(x,y,vx,vy)=>L.shots.push({x,y,w:10,h:10,vx,vy,l:3,foe:1});if((A==0||A==5)&&b.ground)b.vy=-420;if(A==0){sh(b.x,228,-150,0);sh(b.x+40,228,150,0)}if(A==1)for(let i=-1;i<2;i++)sh(P.x+i*60,0,0,150);if(A==2||A==5)for(let i=-1;i<2;i++)sh(b.x+20,b.y+20,d*140,i*45);if(A==3){sh(b.x+20,228,d*210,0);sh(b.x+20-d*50,228,d*210,0)}if(A==4){const l=Math.hypot(P.x-b.x,P.y-b.y)||1;sh(b.x+20,b.y+20,(P.x-b.x)/l*190,(P.y-b.y)/l*190)}if(b.moon){b.a=(b.a+1)%3;if(b.a==0)for(let i=-2;i<3;i++)sh(P.x+i*55,-Math.abs(i)*30,0,170);if(b.a==1){const l=Math.atan2(P.y-b.y-40,P.x-b.x-48);for(const q of[-.3,0,.3])sh(b.x+48,b.y+40,Math.cos(l+q)*200,Math.sin(l+q)*200)}if(b.a==2){b.vy=-450;sh(b.x,228,-190,0);sh(b.x+90,228,190,0)}}sfx(160)}
if(over(P,b)){if(P.vy>60&&P.y+P.h<b.y+22){damage(1);P.vy=-420}else if(b.inv<=0)hurt()}}
if(mode!='play')return;
L.E=L.E.filter(e=>!e.dead&&e.y<320);L.shots=L.shots.filter(s=>s.l>0);
for(const f of L.fx){f.x+=f.vx*dt;f.y+=f.vy*dt;f.l-=dt}L.fx=L.fx.filter(f=>f.l>0);
if(P.y>300)die();else if(!L.boss&&P.x+P.w>L.flag+12&&!L.rel.length)win();
cam+=(Math.max(0,Math.min(L.N*T-W,P.x-200+P.face*35))-cam)*Math.min(1,dt*6)}
function damage(n){const b=L.boss;if(!b||b.inv>0)return;b.hp-=n;b.inv=n<1?.2:1.2;sfx(220);burst(b.x+24,b.y,'#ffd54a');if(b.hp<=.05){S.score+=3000;L.boss=null;L.shots=[];P.inv=2}}
// desenho
const R=(x,y,w,h,c,r=0)=>{g.fillStyle=c;g.beginPath();g.roundRect(x,y,w,h,r);g.fill()},O=(x,y,r,c)=>{g.fillStyle=c;g.beginPath();g.arc(x,y,r,0,7);g.fill()};
const eyes=(x,y,d)=>{for(const o of[0,7]){O(x+o,y,3,'#fff');O(x+o+d,y,1.6,'#14142b')}};
function scene(w,cx){if(w>11)return cen(w,cx);const W_=WORLDS[w],gr=g.createLinearGradient(0,0,0,H);gr.addColorStop(0,W_[1]);gr.addColorStop(1,w==1||w==5?'#8a3d52':'#ffe7b8');g.fillStyle=gr;g.fillRect(0,0,W,H);
g.globalAlpha=.3;O(410,55,48,'#fff6c9');g.globalAlpha=1;O(410,55,26,'#fff1a8');
for(let l=1;l<3;l++)for(let i=0;i<7;i++){const x=((i*140+l*60-cx*l*.2)%980+980)%980-200;g.fillStyle=l==1?W_[2]+'77':W_[3]+'bb';g.beginPath();g.moveTo(x,H);g.quadraticCurveTo(x+100,60+l*60+(i%3)*25,x+200,H);g.fill()}
for(let i=0;i<5;i++){const x=(i*130+t*9)%650-70,y=30+i%3*25;R(x,y,54,14,'#ffffffaa',9);O(x+24,y+2,12,'#ffffffaa')}
for(let i=0;i<6;i++){if(w>5)break;const x=((i*173-cx*.7)%1040+1040)%1040-60,s=Math.sin(t*2+i)*4;if(w==1){for(const[a,h,c]of[[-9,40,'#4fd6d0'],[0,66,'#9ff5ee'],[10,30,'#b18cff']]){g.fillStyle=c;g.beginPath();g.moveTo(x+a-7,246);g.lineTo(x+a,246-h);g.lineTo(x+a+7,246);g.fill()}continue}R(x,180,8,66,w==5?'#24131a':'#6b432f',3);if(w==5){R(x-14+s/3,190,18,4,'#24131a',2);R(x+4+s/3,176,18,4,'#24131a',2);continue}const c=[['#1f7a50','#43b56d'],0,['#c2487a','#ff86ad'],['#a9c8e8','#f4fbff'],['#d8c8ff','#fff']][w];for(const[a,b]of[[-15,6],[15,6],[-7,-8],[9,-9],[0,3]]){O(x+4+a+s,180+b,14,c[0]);O(x+1+a+s,176+b,9,c[1])}}amb(w,cx)}
function mis(w,cx){const i=w-6,at=(k,gap,sp)=>((k*gap-cx*sp)%720+720)%720-100,tri=(x,y,w_,h,c)=>{g.fillStyle=c;g.beginPath();g.moveTo(x-w_,y);g.lineTo(x,y-h);g.lineTo(x+w_,y);g.fill()};
if(i==5){for(let k=0;k<60;k++)R((k*89)%W,(k*47)%200,2,2,'#fff');O(400,60,34,'#3b82f6');O(390,52,12,'#4ade80');O(110,45,16,'#f59e0b');R(84,43,52,4,'#fde68a',2);for(let k=0;k<6;k++){const x=at(k,130,.3);R(x,225,90,35,'#4b4e63',18);R(x+20,232,40,8,'#2b2d3f',4)}return}
for(let k=0;k<7;k++){const x=at(k,103,.4);if(i<2){tri(x,0,22,-60-k%3*25,i?'#3a2a20':'#2c2352');if(i){R(x-4,0,8,260,'#5a3d28');R(x-52,70,104,9,'#5a3d28');O(x+30,100,7+Math.sin(t*8+k),'#ffb347')}else tri(x+40,260,10,45+k%3*14,['#7df9ff','#c77dff'][k%2])}
else if(i==2){tri(x,260,110,90+k%3*25,'#b9684a');R(x,150,4,100,'#4a3426');R(x-10,156,24,3,'#4a3426')}
else{tri(x,260,100,i==4?190-k%2*50:110,'#e8f4ff');tri(x+45,250,18,55,i==4?'#2f6d63':'#8fe3ff');if(i==4&&k%3==0){O(x,215,14,'#fff');O(x,195,10,'#fff');R(x-2,194,9,3,'#f97316')}}}
if(i>2&&i<5&&cfg.hq)for(let k=0;k<45;k++)O(((k*83-t*(i==4?160:25)-cx)%W+W)%W,(k*37+t*50)%H,1.5,'#fff')}
function moon(b){const x=b.x+48,y=b.y+52+Math.sin(t*4)*4;for(let k=0;k<6;k++)for(let j=1;j<4;j++)O(x-50+k*20+Math.sin(t*5+k+j)*7,y+25+j*9,9-j*1.6,'#5b21b6');O(x,y,48,'#7c3aed');O(x,y-6,39,'#8b5cf6');for(const d of[-28,28])R(x+d-5,y-62,10,26,'#fbbf24',5);for(const d of[-18,0,18]){O(x+d,y-10,9,'#fff');O(x+d+Math.sign(P.x-b.x)*3,y-10,4,'#dc2626')}R(x-24,y+10,48,14+Math.sin(t*9)*3,'#22052e',7);for(let k=0;k<6;k++)R(x-21+k*8,y+10,4,6,'#fff')
g.fillStyle='#fff';g.font='800 12px sans-serif';g.fillText('Devorador Lunar',cam+150,50);R(cam+150,54,200,9,'#0008',4);R(cam+150,54,Math.max(0,b.hp)*20,9,'#f43f5e',4);if(b.cd<.5){g.font='800 26px sans-serif';g.fillStyle='#ffe600';g.fillText('!',x-4,y-66)}}
function amb(w,cx){if(w>5)return mis(w,cx);if(w==0||w==2||w==3){const x=((620-cx*.35)%900+900)%900-150;R(x,120,34,140,w==3?'#dff6ffcc':'#8fe3ffbb',8);for(let i=0;i<9;i++)R(x+4+i%3*10,120+(t*90+i*31)%125,3,14,'#fff',2);O(x+17,250,22+Math.sin(t*8)*3,'#ffffff88')}if(!cfg.hq)return;g.globalAlpha=.08;g.fillStyle='#fff';for(let i=0;i<3;i++){g.beginPath();g.moveTo(400,50);g.lineTo(60+i*120+Math.sin(t+i)*15,H);g.lineTo(110+i*120,H);g.fill()}g.globalAlpha=1;for(let i=0;i<18;i++){const x=((i*97+Math.sin(t+i)*30-cx*.5)%540+540)%540,up=w==2||w==5,y=((i*53+(up?-t:t)*(18+i%4*6))%260+260)%260;if(w==2)O(x,y,2+i%3,'#ffffff66');else R(x,y,w==3?3:5,3,['#7ed957','#9ff5ee',0,'#fff','#ffd6e7','#ff9a3d'][w],2)}for(let i=0;i<3;i++){const x=(t*28+i*190)%620-50,y=60+i*22+Math.sin(t*2+i)*8,f=Math.sin(t*10+i)*4;g.strokeStyle='#2b2d55';g.lineWidth=2;g.beginPath();g.moveTo(x-7,y-f);g.lineTo(x,y);g.lineTo(x+7,y-f);g.stroke();if(w==0||w==4){const bx=((i*211-cx+Math.sin(t*1.7+i)*40)%540+540)%540,by=190+Math.sin(t*3+i)*18,q=Math.abs(Math.sin(t*14+i))*4+1;O(bx-q,by,q,'#ff8ad0');O(bx+q,by,q,'#ffd43b')}}}
function hero(x,y,h,face,mv,c,pow,md){const a=mv?Math.sin(t*16)*4:0,up=md=='win'||md=='air';const sw=mv?Math.sin(t*16)*4:0;R(x+2+sw,y+h-6,6,6,'#3b2a3f',2);R(x+9-sw,y+h-6,6,6,'#3b2a3f',2);
if(pow==3)R(x+8-face*14,y+10,12,h-12+Math.sin(t*9)*3,'#ffd43b',5);
R(x+1,y+10,14,h-15,pow==2?'#fff2d0':c,5);O(x+8,y+7,8,'#f2b98a');R(x,y-2,16,6,c,4);R(x+(face>0?10:-4),y+2,10,3,c,2);R(x+2,y+h-10,12,3,'#3b2a3f');O(x+8,y+h-9,1.5,'#ffd43b');O(x+8,y+14,1.5,'#fff');R(x-2,up?y+5:y+12+a/2,4,8,'#f2b98a',2);R(x+14,up?y+5:y+12-a/2,4,8,'#f2b98a',2);if(md=='x'){g.fillStyle='#14142b';g.font='700 8px sans-serif';g.fillText('× ×',x+3,y+9)}else if(Math.sin(t*1.7+x*0)>.985)R(x+4,y+7,9,1.5,'#14142b');else eyes(x+5+face*2,y+7,face);if(md=='air'||md=='hurt')O(x+8+face*2,y+12,2,'#7a2e3a');else R(x+6+face*2,y+11,5,md=='win'?3:1.5,'#7a2e3a',2)}
function capi(x,y,c,face,mv){const s=mv?Math.sin(t*16)*3:0;R(x-8,y,32,16,c,8);R(x+(face>0?16:-14),y-8,16,15,c,6);O(x+(face>0?20:-6),y-9,3,c);O(x+(face>0?27:-9),y-3,1.8,'#111');R(x-4+s,y+13,6,7,'#57351f',2);R(x+14-s,y+13,6,7,'#57351f',2)}
function draw(){g.setTransform(cfg.res,0,0,cfg.res,0,0);if(mode=='trans'){const a=Math.min(1,(3-L.wt)/1.4);scene(L.w,cam);g.save();g.beginPath();g.arc(W/2,H/2,a*320,0,7);g.clip();scene(L.nw,t*90);g.restore();g.textAlign='center';R(86,108,340,66,'#132348dd',14);g.fillStyle='#ffe28a';g.font='800 14px sans-serif';g.fillText('FASE '+(L.nw>99?L.nw-100:L.nw-11),W/2,132);g.font='800 24px sans-serif';g.fillText(WORLDS[L.nw][0],W/2,160);g.textAlign='left';return}if(!L){scene(mode=='map'?3:0,t*30);for(let x=0;x<W;x+=T){R(x,246,T,42,'#d9a05b');R(x,244,T,8,'#58c46b',3)}
HEROES.slice(0,3).forEach((h,i)=>hero(40+i*34,222-Math.abs(Math.sin(t*3+i))*18,22,1,1,h[1],0));capi(440,224+Math.sin(t*2)*2,'#b07a45',-1,0);return}
const W_=WORLDS[L.w];scene(L.w,cam);g.save();g.translate(-Math.round(cam),0);
for(let y=0;y<12;y++)for(let x=Math.floor(cam/T);x<cam/T+23&&x<L.N;x++){const k=L.m[y][x],X=x*T,Y=y*T;
if(k==1){R(X,Y,T,T,W_[2]);if(y==10)R(X,Y,T,7,W_[3],3);O(X+8,Y+15,2,'#0003');if(y==10){const near=P&&Math.abs(P.x-X)<18&&P.y>190,b=near?P.face*6:Math.sin(t*3+x)*2;if(L.w<5)for(let j=3;j<22;j+=7){g.strokeStyle='#2f9e68';g.lineWidth=2;g.beginPath();g.moveTo(X+j,Y);g.lineTo(X+j+b,Y-(near?4:7));g.stroke()}if(x%5==1&&L.w<5){O(X+12+b,Y-8,3,x%2?'#ff6fa5':'#fff176');O(X+12+b,Y-8,1,'#7a3b00')}if(x%7==3)R(X+6,Y-5,12,7,'#8b8fa8',4)}}
else if(k==2){R(X+1,Y+1,22,22,W_[2],5);R(X+4,Y+3,16,4,'#fff5',2)}else if(k==3||k==5){R(X+1,Y+1,22,22,k==3?'#ffbe2e':'#9a7b62',6);if(k==3){g.fillStyle='#fff';g.font='800 16px sans-serif';g.fillText('★',X+4,Y+18+Math.sin(t*5)*2)}}
else if(k==8){R(X,Y+8,T,16,'#57243a');for(let i=0;i<24;i+=8){g.fillStyle='#ffe0d0';g.beginPath();g.moveTo(X+i,Y+9);g.lineTo(X+i+4,Y);g.lineTo(X+i+8,Y+9);g.fill()}}else if(k==4||k==7){R(X,Y,T,T,k==7?'#e85d9e':'#21a67a');R(X+4,Y,5,T,'#fff4');if(!tile(x,y-1))R(X-3,Y,30,8,k==7?'#ff8cc0':'#3fd29b',3)}}
if(![4,8,11,16,17,18,22,23].includes(L.w))for(let x=Math.floor(cam/12)*12;x<cam+W;x+=12)if(!tile(Math.floor(x/T),11))R(x,268+Math.sin(t*4+x/20)*4,13,22,L.w==5||L.w==21?'#ff6b2c':'#38bdf8cc',5),R(x+2,270+Math.sin(t*4+x/20)*4,6,2,'#fff8');
for(const p of L.M){if(p.train){R(p.x,p.y,p.w,p.h,'#c2413b',4);for(let a=8;a<100;a+=26)R(p.x+a,p.y+5,18,8,'#ffe9a8',2);for(const a of[18,100]){O(p.x+a,p.y+24,8,'#222');O(p.x+a,p.y+24,3,'#aaa')}R(p.x-30,p.y+32,p.w+60,3,'#554');continue}R(p.x,p.y,p.w,p.h,'#a96f42',4);R(p.x-2,p.y-2,p.w+4,8,'#3fbf5f',4);for(let i=4;i<p.w;i+=9)R(p.x+i,p.y-7,3,7,'#2f9e68',2)}
for(const c of L.C){if(c.heart){O(c.x+6,c.y+9,8,'#ef3b4f');O(c.x+3,c.y+6,2,'#fff8');R(c.x+5,c.y-3,2,6,'#6b432f');R(c.x+7,c.y-3,7,4,'#3fbf5f',2);continue}const s=Math.abs(Math.sin(t*4+c.x))*5+2;R(c.x+6-s,c.y,s*2,c.big?22:15,c.big?'#ff5fa2':'#ffd43b',s)}
for(const z of L.Z){R(z.x,0,z.w,z.y,'#0005');R(z.x,z.y,z.w,z.h-6,'#8b5e3c',3);for(let a=0;a<36;a+=9)R(z.x+a+2,z.y+z.h-7,5,7,'#e5e7eb',2)}for(const z of L.Z2)E_(J[L.w-12][7],z.x-2,z.y+16);for(const r of L.rel){if(L.w>11){E_(J[L.w-12][10][0],r.x-3,r.y+18+Math.sin(t*4)*3);continue}O(r.x+9,r.y+11,11+Math.sin(t*5),'#7df9ff88');R(r.x+4,r.y+2,10,18,'#7df9ff',5)}
if(L.key){O(L.key.x+8,L.key.y+6,6,'#fff176');R(L.key.x+6,L.key.y+8,4,14,'#fff176')}
if(L.egg){const e=L.egg;capi(e.x,e.y+4,CAPI[e.c][0],-1,0);g.fillStyle='#fff';g.font='600 9px sans-serif';g.fillText(CAPI[e.c][1],e.x-12,e.y-10)}
for(const e of L.E){const X=e.x,Y=e.y,d=e.vx<0?-1:1;if(L.w>11){E_([...J[L.w-12][6]][e.ty],X-2,Y+19);continue}if(e.ty==3){g.globalAlpha=.8;R(X,Y,20,22,'#eef',10);g.globalAlpha=1}else if(e.ty==2){O(X+10,Y+10,9,'#7c5cff');const f=Math.sin(t*14)*8;R(X-8,Y+6-f,10,5,'#fff',3);R(X+18,Y+6-f,10,5,'#fff',3)}else{R(X,Y+4,20,15,e.ty?'#d9365e':L.w==2?'#ff9f43':'#4d9a46',8);if(e.ty)for(let i=2;i<20;i+=7){R(X+i,Y-1,3,7,'#fff',1)}R(X+2+Math.sin(t*12)*2,Y+17,6,4,'#222');R(X+12-Math.sin(t*12)*2,Y+17,6,4,'#222')}eyes(X+6,Y+10,d);if(e.ty<2)R(X+3,Y+5,14,2,'#14142b')}
const b=L.boss;if(b&&b.moon){if(!(b.inv>0&&t*16%2<1))moon(b)}else if(b&&!(b.inv>0&&t*16%2<1)){const c=['#e0533d','#8d6e63','#a855f7','#dbeafe','#64748b','#dc2626'][b.at??L.w];const bob=Math.sin(t*6)*2;R(b.x,b.y+bob,48,50,c,18);for(const i of[2,32])R(b.x+i,b.y+46,14,10,'#222',4);for(const i of[-10,44])O(b.x+i+4,b.y+26+Math.sin(t*5+i)*6,9,c);R(b.x+10,b.y-9+bob,28,10,'#ffd43b',2);eyes(b.x+16,b.y+18+bob,Math.sign(P.x-b.x));g.fillStyle='#fff';g.font='800 11px sans-serif';g.fillText(W_[5],cam+150,50);b.max??=b.hp;R(cam+150,54,200,8,'#0008',4);R(cam+150,54,Math.max(0,b.hp/b.max)*200,8,'#f43f5e',4);if(b.cd<.5){g.fillStyle='#ffe600';g.font='800 22px sans-serif';g.fillText('!',b.x+20,b.y-14)}}
for(const s of L.shots)O(s.x+4,s.y+4,s.w/2+Math.sin(t*20),s.foe?'#c026d3':'#ff8a1e');
for(const f of L.fx)if(f.s){g.fillStyle=f.c;g.font='800 12px sans-serif';g.fillText(f.s,f.x,f.y)}else O(f.x,f.y,Math.max(0,f.l*7),f.c);
R(L.cp*T,190,4,50,'#eee');R(L.cp*T+4,192,18,12,P.at?'#22c55e':'#94a3b8');
if(!L.boss){const F=L.flag;g.shadowColor='#fff';g.shadowBlur=14+Math.sin(t*4)*8;R(F-6,144,60,96,'#fff',[30,30,0,0]);g.shadowBlur=0;R(F+4,156,40,84,'#bfefff',[20,20,0,0]);for(let i=0;i<6;i++)O(F+24+Math.cos(t*2+i)*14,200+Math.sin(t*3+i*2)*34,2,'#fff')}
if(cfg.hq){g.globalAlpha=.25;R(P.x-2,P.y+P.h-2,20,4,'#000',2);g.globalAlpha=1}
if(!(P.inv>0&&t*14%2<1)){const mt=P.mount!=null;if(mt)capi(P.x,P.y+P.h-18,CAPI[P.mount][0],P.face,P.ground&&Math.abs(P.vx)>20);if(P.star>0)O(P.x+8,P.y+P.h/2,20,`hsla(${t*600},90%,65%,.5)`);const fh=P.pow?30:22,ft=P.y+P.h-(mt?12:0);g.save();if(P.duck){g.translate(0,ft);g.scale(1,.62);g.translate(0,-ft)}hero(P.x,ft-fh,fh,P.face,Math.abs(P.vx)>20,HEROES[S.hero][1],P.pow,mode=='win'?'win':mode=='lose'?'x':P.inv>.8&&P.hp<100?'hurt':!P.ground&&!P.ride?'air':'');g.restore()}
g.restore();R(6,6,300,34,'#132348cc',9);g.fillStyle='#fff';g.font='600 11px sans-serif';g.fillText(`${W_[0]} ${L.w>11?L.goal+(L.nq?' '+(L.nq-L.rel.length)+'/'+L.nq:''):L.w>5?(L.rel.length?'Cristais '+(3-L.rel.length)+'/3':L.boss?'Vença o chefe':'Vá ao portal'):L.s+1+'/24'}   ● ${S.coins}   ${S.score}`,14,19);R(14,25,120,8,'#0008',4);R(14,25,Math.max(0,P.hp)*1.2,8,P.hp>50?'#4ade80':P.hp>25?'#facc15':'#f43f5e',4);g.fillStyle='#fff';g.fillText(Math.max(0,P.hp)+'%',140,33);g.font='800 15px sans-serif';g.fillStyle='#ff4d6d';g.fillText('♥'.repeat(Math.max(0,Math.min(5,S.lives)))+(S.lives>5?' +'+(S.lives-5):''),180,34)}
// entrada
function press(k,v){if(v&&!K[k]){hit[k]=1;if(k=='pause')pause()}K[k]=v}
addEventListener('keydown',e=>{if(waiting){cfg.keys[waiting]=e.code;waiting=null;apply();config();return}const k=Object.keys(cfg.keys).find(k=>cfg.keys[k]==e.code);if(k&&(mode=='play'||mode=='pause')){e.preventDefault();press(k,true)}});
addEventListener('keyup',e=>{const k=Object.keys(cfg.keys).find(k=>cfg.keys[k]==e.code);if(k)K[k]=false});
document.querySelectorAll('#pad button').forEach(b=>{b.onpointerdown=e=>{e.preventDefault();audio();b.setPointerCapture(e.pointerId);press(b.dataset.k,true)};b.onpointerup=b.onpointercancel=b.onlostpointercapture=()=>K[b.dataset.k]=false});
const joy=$('#joy'),knob=$('#knob');let jid=null;
function stick(e){const r=joy.getBoundingClientRect(),h=r.width/2;let x=(e.clientX-r.left-h)/h,y=(e.clientY-r.top-h)/h;const d=Math.max(1,Math.hypot(x,y));x/=d;y/=d;knob.style.transform=`translate(${x*h*1.5}%,${y*h*1.5}%)`;knob.style.transform=`translate(${x*75}%,${y*75}%)`;K.left=x<-.25;K.right=x>.25;K.run=Math.abs(x)>.85;press('jd',y>.6)}
function free(e){if(e.pointerId!==jid)return;jid=null;knob.style.transform='';K.left=K.right=K.run=K.jd=false}
joy.onpointerdown=e=>{e.preventDefault();audio();jid=e.pointerId;joy.setPointerCapture(jid);stick(e)};joy.onpointermove=e=>{if(e.pointerId===jid)stick(e)};joy.onpointerup=joy.onpointercancel=joy.onlostpointercapture=free;
addEventListener('blur',()=>{K={};if(mode=='play')pause()});
let last=0;function loop(n){const dt=Math.min(.033,(n-last)/1000||0);last=n;t+=dt;if(mode=='play'){update(dt);hit={}}else if(mode=='lose'){L.wt-=dt;P.vy+=900*dt;P.y+=P.vy*dt;for(const f of L.fx){f.x+=f.vx*dt;f.y+=f.vy*dt;f.l-=dt}L.fx=L.fx.filter(f=>f.l>0);if(L.wt<=0)die2()}else if(mode=='trans'){L.wt-=dt;if(L.wt<=0)play(L.nw,0)}else if(mode=='win'){L.wt-=dt;P.y+=Math.cos(t*10)*1.5;if(Math.random()<.3)burst(cam+Math.random()*W,40+Math.random()*120,`hsl(${Math.random()*360},90%,65%)`);for(const f of L.fx){f.x+=f.vx*dt;f.y+=f.vy*dt;f.l-=dt}L.fx=L.fx.filter(f=>f.l>0);if(L.wt<=0)next()}draw();requestAnimationFrame(loop)}
menu();requestAnimationFrame(loop);
</script><script>
// ===== 900 FASES: 30 mundos x 30 fases =====
// nome|céu|horizonte|chão|topo|cenário|4 inimigos|obstáculo|movimento|física|enfeite
const MU=`Campos Verdes|#6fd3ff|#e6ffd0|#8a5a32|#4cc24a|tree|🐛🦔🐝👻|🌵|fixo||🌼
Floresta Antiga|#4aa88a|#cfe8a0|#5a3d28|#2f8f46|tree|🐌🐍🦉👻|🍄|rola||🌲
Praia Dourada|#38c6ff|#fff0c2|#e0b872|#f7dc97|beach|🦀🐡🐦👻|🥥|cai||🐚
Serra Nevada|#8fa8d8|#eef4ff|#59647f|#ffffff|snow|🐺🐧🦅👻|⚪|rola|gelo|⛄
Deserto das Pirâmides|#5ec0e8|#ffe2a8|#b9813f|#edc66a|desert|🦂🐍🦅👻|🌀|rola||🌵
Terra de Lava|#2a0611|#c2431f|#3a2328|#ff7a3d|volcano|🦂🐲🦇👹|🔥|jato|lava|🌋
Recifes Submersos|#0a4a7a|#2aa5a0|#2f6f6a|#f0cf7a|sea|🐠🦀🐙🦑|💣|gira|agua|🌿
Fortaleza Cinzenta|#1a1036|#6a3d7a|#4e4a5e|#9a93ab|castle|🐀💀🦇👻|⛓|pendulo||🔥
Bosque dos Cogumelos|#ff9ec4|#ffe9f3|#7a4a6a|#ff5f7a|mush|🐸🐌🐝👻|🟣|gira||🍄
Arquipélago das Nuvens|#79b8ff|#ffd9ee|#b9a7ee|#ffffff|sky|🐥🐝🦅👻|⚡|jato|lua|🎈
Cavernas de Cristal|#0b0a1f|#24305c|#4b4470|#7df9ff|cave|🐌🦂🦇👻|🔻|cai||💎
Oficina das Engrenagens|#3d3530|#b08a5a|#57534e|#d4a24c|gear|🤖🐀🛸👾|⚙|pendulo||🔩
Vale da Meia-Noite|#050a24|#2b3a6f|#1f2a44|#5aa98a|mist|🐸🕷🦉👻|🟣|gira||🌙
Estação Estelar|#02030c|#1c1450|#5c607a|#c9ccdd|space|👾🤖🛸👽|☄|cai|lua|🚀
Reino Congelado|#6fd0ff|#e8fbff|#5b93cc|#dff8ff|ice|🐧🦭🕊👻|🧊|cai|gelo|❄
Bambuzal Sereno|#bfe8c0|#f6ffd8|#6b5a34|#86c440|bamboo|🐼🐍🦜👻|🎍|rola||🎋
Pântano Borbulhante|#3f5a3a|#a8b86a|#3f3424|#6f8f3a|swamp|🐊🐸🦟👻|🫧|jato||🌾
Terra dos Doces|#ffb3de|#fff4c2|#b5653a|#ff8cc0|candy|🐜🐞🐝👻|🍬|rola||🍭
Ruínas Perdidas|#e8a05a|#ffe6b0|#6f6a52|#a8b060|ruins|🦎🐒🦜👻|🗿|cai||🏺
Cidade Neon|#090420|#3b1366|#25214a|#ff3fd0|city|🤖📦🛸👾|⚡|jato||💡
Minas Profundas|#120c0a|#3a2618|#5a4030|#c99a4b|tunnel|🐀🕷🦇👻|⚙|pendulo||⛏
Montanhas do Verão|#ff9d4d|#ffe58a|#8a5a32|#a8c23a|summer|🦎🐍🦜🐝|🪨|rola||🌻
Jardim das Cerejeiras|#ffc6d9|#fff2f6|#6f4a4a|#8fd07a|sakura|🐛🐝🐦👻|🌸|cai||🌷
Porto dos Piratas|#f0846a|#ffd59a|#6a4226|#c79a5a|ship|🦀🦜🐙💀|💣|vem||⚓
Savana Dourada|#ffb347|#fff0a8|#9a6a2f|#d8c04a|savanna|🦁🦏🦅🐍|🪨|vem||🌾
Glaciar da Aurora|#06122e|#1f6f6a|#34567f|#bdf4ff|aurora|🐧🐺🦉👻|🧊|pendulo|gelo|✨
Ferrovia Selvagem|#ff8a65|#ffd9a0|#6d4a38|#c2413b|train|🐀🦔🦅🐝|🚧|vem||🚦
Lua Silenciosa|#000005|#0c1030|#777b90|#c9ccdd|moon|👾🤖🛸👽|☄|cai|lua|🛰
Dimensão dos Sonhos|#3a1a7a|#ff8ad0|#4a2a8a|#7dffd4|dream|🦄🦋🐙👻|🔮|gira|lua|⭐
Cidadela do Eclipse|#120008|#7a1030|#2a1a26|#e04050|castle|💀🐲🦇👹|🔥|jato|lava|🕯`.split('\n').map(l=>l.split('|'));
const LUGAR=['Trilha','Passagem','Colinas','Refúgio','Travessia','Mirante','Desfiladeiro','Jardim','Ponte','Segredo','Escalada','Vereda','Abismo','Torres','Ilhotas','Ruela','Salto','Enseada','Platô','Garganta','Labirinto','Degraus','Bosque','Fenda','Corrida','Santuário','Muralha','Cume','Portal','Castelo'];
const HORA=['rgba(0,0,0,0)','rgba(255,120,60,.18)','rgba(20,20,90,.35)','rgba(255,255,255,.13)','rgba(120,0,130,.18)'];
const nomeF=n=>n==900?'O Último Castelo de Aurora':LUGAR[(n-1)%30]+' · '+MU[(n-1)/30|0][0];
function fase(n){const w=100+n,mi=(n-1)/30|0,f=(n-1)%30,M_=MU[mi],d=n/900,fim=n==900,chefe=f==29;
let seed=n*7919+13;const rnd=k=>(seed=(seed*16807)%2147483647)%k;for(let i=0;i<4;i++)rnd(9);
J[w-12]=[nomeF(n),M_[1],M_[2],M_[3],M_[4],M_[5],M_[6],M_[7],M_[8],[],null,[0,3+mi%3,7,-1,5+mi%5,7,12-mi%4,mi%7,9,7,4,-1],['triangle','sine','square'][mi%3]];
WORLDS[w]=[nomeF(n),M_[1],M_[3],M_[4],220,fim?'Imperador do Eclipse':'Guardião: '+M_[0]];
const segs=fim?26:n==1?6:Math.min(14,6+(d*6|0)+rnd(3)),N=12+12*segs+22;
const m=[...Array(12)].map((_,y)=>Array(N).fill(y>9?1:0)),E=[],C=[],P_=[],Z2=[],dec=[];let key=null;
const set=(x,y,v)=>m[y][x]=v,hole=(x,l)=>{for(let j=0;j<l;j++){set(x+j,10,0);set(x+j,11,0)}},coin=(x,y,o)=>C.push({x:x*T+6,y:y*T+4,w:12,h:16,...o});
const col=(x,h,v=1)=>{for(let y=10-h;y<10;y++)set(x,y,v)};
const plat=(x,y,ax,ay,wd)=>P_.push({x:x*T,y:y*T,w:wd,h:10,x0:x*T,y0:y*T,ax,ay});
// cada mundo tem seu conjunto próprio de terrenos
const base=[mi%13,(mi*5+2)%13,(mi*3+7)%13,(mi*7+4)%13,(mi+9)%13],pool=n<4?[0,1,2,3]:[...base,rnd(13),...(d>.3?[5,6]:[]),...(d>.6?[10,12]:[])];
let last=-1;
for(let i=0;i<segs;i++){const x=12+i*12;let q=n==1?[1,0,2,3,1,0][i]:pool[rnd(pool.length)];if(q==last)q=(q+1+rnd(5))%13;last=q;
const g2=2+(d>.25?rnd(2):0),h=1+rnd(3);
if(q==0){hole(x+4,g2);for(let j=0;j<5;j++)coin(x+3+j,6)}
else if(q==1){for(let j=0;j<5;j++){set(x+3+j,7,j==rnd(5)?3:2);coin(x+3+j,5)}}
else if(q==2){col(x+3,1,4);col(x+7,1+(d>.15?1:0),4);coin(x+5,6)}
else if(q==3){const p=2+rnd(3);for(let j=0;j<8;j++)col(x+2+j,Math.min(j+1,8-j,p),2);coin(x+5,8-p,{big:1})}
else if(q==4){hole(x+2,8);for(let j=0;j<2;j++){const a=x+3+j*4,hh=rnd(3);set(a,10,2);set(a+1,10,2);set(a,11,1);set(a+1,11,1);col(a,hh,2);col(a+1,hh,2);coin(a,7-hh)}}
else if(q==5){hole(x+2,8);P_.push({x:(x+2)*T,y:240,w:d<.5?56:44,h:10,x0:(x+2)*T+70,y0:240,ax:64,ay:0});coin(x+6,7)}
else if(q==6){const l=d<.4?2:3;for(let j=0;j<l;j++){set(x+4+j,10,8);coin(x+4+j,6)}}
else if(q==7){for(let j=2;j<10;j++)col(x+j,j<4?2:j<8?2+(h>1?2:0):2);coin(x+5,4);coin(x+6,4)}
else if(q==8){hole(x+2,8);for(const[a,y]of[[3,9],[5+rnd(2),7+rnd(2)],[8,9]]){set(x+a,y,2);set(x+a+1,y,2);coin(x+a,y-2)}}
else if(q==9){for(let j=2;j<10;j++){set(x+j,5,2);coin(x+j,4,{big:j==9})}col(x+5+rnd(2),1,2)}
else if(q==10){hole(x+2,7);plat(x+2,8,0,36,44);plat(x+6,8,0,-36,44);coin(x+5,5,{big:1})}
else if(q==11){for(const[a,hh]of[[3,h],[6,1+rnd(3)],[9,1]]){col(x+a,hh,2);coin(x+a,8-hh)}}
else{set(x+3,10,8);set(x+8,10,8);for(let j=4;j<8;j++){set(x+j,7,j==5?3:2);coin(x+j,5)}}
if(n>3&&i%4==2)coin(x-1,8,{heart:1});
const qt=n==1?i%2:1+(d>.35?rnd(2):0)+(d>.75?1:0);
for(let j=0;j<qt;j++){const ty=n<6?0:rnd(n<20?2:n<100?3:4),ex=(x+9+j)*T,y=ty>1?140-j*30:216-(m[9][x+9+j]?72:0);E.push({x:ex,y,y0:y,w:20,h:20,vx:-(30+d*55+rnd(12)),vy:0,ty})}
if(n>40&&i%(d>.5?2:4)==1)Z2.push({x:(x+11)*T,x0:(x+11)*T,y:218,w:18,h:18,f:i})}
for(let x=2;x<N-4;x+=2+rnd(5))if(m[10][x]==1&&!m[9][x])dec.push([x*T,M_[10],14+rnd(22)]);
if(n>10&&rnd(3)==0)key={x:(20+rnd(segs*12-16))*T,y:3*T,w:16,h:20};
const bx=(N-10)*T,boss=!chefe?null:fim?{x:bx,y:136,w:96,h:104,vx:-80,vy:0,hp:24,inv:0,cd:2,moon:1,a:0}:{x:bx,y:180,w:48,h:56,vx:-(55+d*70),vy:0,hp:3+(d*5|0),inv:0,cd:2,at:mi%6,k:2.4-d*1.2};
return{w,s:0,N,m,E,C,M:P_,key,boss,shots:[],fx:[],flag:(N-4)*T,cp:11+12*(segs>>1),time:0,Z:[],Z2,rel:[],dec,goal:chefe?'Vença o chefe':'Chegue ao portal',nq:0,fis:M_[9],lava:M_[9]=='lava',n,wind:n>200&&f%7==3?(f%2?22:-22):0,
look:{hora:f==0&&!mi?0:(f+mi)%5,clima:n==1?9:(f*7+mi)%6,forma:(f+mi*3)%5,sd:n*37%997}}}
const build0=build;build=(w,s)=>w>=100?fase(w-100):build0(w,s);
// cenários: base antiga + temas novos + marco, clima e hora exclusivos
const cen0=cen;cen=(w,cx)=>{cen0(w,cx);if(w<100||!L||!L.look)return;const k=J[w-12][5],o=L.look,wrap=(x,p)=>((x%p)+p)%p-80;
for(let i=0;i<7;i++){const x=wrap(i*(130+o.sd%60)+o.sd-cx*.25,900),h=50+(o.sd*(i+3))%90,c=L.n%2?'#0003':'#fff3';
if(o.forma==0){R(x,246-h,30,h,c,6);R(x-8,246-h,46,10,c)}else if(o.forma==1){g.strokeStyle=c;g.lineWidth=14;g.beginPath();g.arc(x,246,h*.7,3.14,6.28);g.stroke()}else if(o.forma==2){const y=60+h*.6+Math.sin(t+i)*6;R(x,y,70,12,c,6);R(x+14,y+10,40,14,c,12)}else if(o.forma==3){O(x,246,h*.65,c)}else{for(let j=0;j<4;j++)R(x+j*7,246-h+j*h/4,40-j*14+20,h/4,c)}}
for(let i=0;i<8;i++){const x=wrap(i*92-cx*.55,736),y=246;
if(k=='mush'){const h=50+i%3*30;R(x,y-h,14,h,'#fbe7c8',5);R(x-22,y-h-18,58,24,['#ff5f7a','#ffb347','#b26bff'][i%3],18);O(x+7,y-h-8,5,'#fff')}
if(k=='bamboo')for(let j=0;j<3;j++){R(x+j*13,60+j*20,6,200,'#5f9e3a',3);for(let a=90;a<240;a+=34)R(x+j*13-2,a,10,3,'#2f6a24')}
if(k=='candy'){R(x,y-80,6,80,'#fff');O(x+3,y-88,22,i%2?'#ff5fa2':'#6ad8ff');O(x+3,y-88,11,'#fff9')}
if(k=='sakura'){R(x,y-70,10,70,'#6b432f');for(const a of[-20,0,20])O(x+5+a,y-78-(a?0:14),22,'#ffa6c9')}
if(k=='swamp'){R(x,y-90,9,90,'#2f2a1c');R(x-20,y-78,30,5,'#2f2a1c');O(x+30,y-8-((t*20+i*13)%50),4,'#cfe86a88')}
if(k=='ruins'){R(x,y-60-i%3*30,22,90,'#b9ad87');R(x-6,y-66-i%3*30,34,10,'#d8cda5')}
if(k=='gear'){const gy=70+i%3*55,r=20+i%2*14;O(x,gy,r,'#0004');for(let a=0;a<8;a++)O(x+Math.cos(a*.785+t*(i%2?1:-1))*r,gy+Math.sin(a*.785+t*(i%2?1:-1))*r,6,'#c8913c')}
if(k=='ship'){R(x,170,60,20,'#5a3418',10);R(x+28,100,4,70,'#5a3418');R(x+32,105,28,40,'#f5ecd5',6)}
if(k=='savanna'){R(x,y-70,8,70,'#5a3d1e');R(x-34,y-84,76,18,'#6f8f2a',12)}
if(k=='sea'){for(let j=0;j<6;j++)O(x+Math.sin(t*2+j+i)*6,y-j*13,8-j,'#2fbf7a');O(x+40,(240-(t*30+i*47)%230),3,'#fff8')}
if(k=='sky'){R(x,80+i%3*45,56,16,'#fffc',10);O(x+26,80+i%3*45,15,'#fffc')}
if(k=='space'||k=='dream'){O(x,50+i%4*38,6+i%3*8,`hsl(${(o.sd+i*50)%360},70%,65%)`);if(i%3==0)R(x-22,50+i%4*38,44,3,'#fff7')}
if(k=='aurora'){g.globalAlpha=.25;R(x,20+Math.sin(t+i)*20,34,120,i%2?'#3dffa0':'#a06bff',17);g.globalAlpha=1}}
g.font='16px sans-serif';for(const[x,c,z]of L.dec){const X=x-cx;if(X<-30||X>W)continue;g.font=z+'px sans-serif';g.fillStyle='#fff';g.fillText(c,X,240)}
g.fillStyle=HORA[o.hora];g.fillRect(0,0,W,H);
if(o.clima<5&&cfg.hq)for(let i=0;i<30;i++){const c=o.clima,x=wrap(i*71-cx*.4-(c==1?t*90:0),620)+60,y=((i*47+(c==3?-t:t)*[30,220,25,20,50][c])%270+270)%270;
if(c==0)O(x,y,2,'#fff');else if(c==1)R(x,y,1,10,'#cfe8ff99');else if(c==2)O(x,y,1+Math.sin(t*3+i),'#fff59d');else if(c==3)O(x,y,2+i%3,'#fff4');else R(x,y,6,3,['#ff9ac0','#ffb347','#8ed06a'][i%3],2)}};
const upd0=update;update=dt=>{if(L.wind)P.x+=L.wind*dt;upd0(dt)};
// progresso
const feitas=()=>S.u||0;let mv=0,ver=false;
prog=(o=>s=>s.u?`Fase ${Math.min(900,s.u+1)} de 900`:'Fase 1 de 900')(prog);
map=()=>{mode='map';L=null;$('#pad').style.display='none';const u=feitas(),at=Math.min(900,u+1);if(!ver)mv=(at-1)/30|0;ver=false;
ui(`<h2>${MU[mv][0]}</h2><div>Mundo ${mv+1} de 30. Você está na fase ${at} de 900; faltam ${900-u}.</div><progress max="900" value="${u}" style="width:90%"></progress><div>${btn('◀',`mv=${mv-1};ver=true;map()`,'',!mv)}${btn('Jogar fase '+at,`play(${100+at},0)`)}${btn('▶',`mv=${mv+1};ver=true;map()`,'',mv==29)}</div><div class="g">${[...Array(30)].map((_,i)=>{const n=mv*30+i+1;return btn((n<=u?'✓':'')+n+(i==29?'🏰':''),`play(${100+n},0)`,'',n>at)}).join('')}</div><h3>Herói</h3>${HEROES.map((h,j)=>btn((S.hero==j?'● ':'')+h[0],`S.hero=${j};save();map()`,'',j==3&&u<60)).join('')}<br>${btn('Menu inicial','menu()')}`)};
const win0=win;win=()=>{if(L.w<100)return win0();mode='win';const n=L.n;S.u=Math.max(feitas(),n);S.pow=P.pow;S.score+=1000;S.best=Math.max(S.best||0,S.score);save();sfx(660);setTimeout(()=>sfx(880),200);L.wt=2.5;K={};ui(`<h1>Fase ${n} concluída!</h1><div>Faltam ${900-S.u}. ${S.score} pontos</div>`,'')};
const next0=next;next=()=>{if(L.w<100)return next0();const n=L.n;if(n<900){mode='trans';L.nw=101+n;fase(n+1);L.wt=3;ui('')}else{mode='over';ui(`<h1>Aurora está salva!</h1><p>Você venceu as 900 fases com ${S.score} pontos.</p>${btn('Ver o mapa','map()','w')}`)}};

</script>
</body></html>
