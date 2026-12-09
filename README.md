<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>Bancada: multímetro, fonte ATX e componentes</title>
<meta name="claude:search" content="Simulador de bancada técnica para treinar o multímetro digital: arraste as ponteiras vermelha e preta até os terminais. Mede tensão contínua e alternada, corrente, resistência, diodo e continuidade em fonte ATX de PC, tomada 220 V, pilha, resistor, fusível, diodo e cabo, com explicação de cada leitura.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link href="https://fonts.googleapis.com/css2?family=Barlow:wght@400;600;700&family=Share+Tech+Mono&display=swap" rel="stylesheet">
<style>
:root{--bg:#dfe6da;--panel:#f4f6ef;--ink:#1d2a22;--mute:#58675d;--line:#b9c5b4;--acc:#c9620f;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14201a;--panel:#1f2f26;--ink:#e8efe6;--mute:#9fb0a4;--line:#3c5245;--acc:#f2a024;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#14201a;--panel:#1f2f26;--ink:#e8efe6;--mute:#9fb0a4;--line:#3c5245;--acc:#f2a024;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.4 Barlow,system-ui,sans-serif}
#stage{position:relative;max-width:1180px;margin:auto;padding:14px 16px 40px}
h1{font-size:26px;margin:0 0 2px}
.lead{margin:0 0 12px;color:var(--mute);max-width:75ch}
main{display:grid;grid-template-columns:320px 1fr;gap:18px;align-items:start}
@media(max-width:860px){main{grid-template-columns:1fr}}
.mcol{position:sticky;top:8px}
@media(max-width:860px){.mcol{position:static}}
.meter{background:#f2a024;border-radius:26px 26px 36px 36px;padding:14px 16px 16px;color:#3a2200;box-shadow:0 7px 0 #b86f0a,0 12px 22px rgba(0,0,0,.3);position:relative;z-index:5}
.mname{display:flex;justify-content:space-between;font-weight:700;font-size:13px;margin-bottom:6px}
.lcd{background:#b9c9a3;border:4px solid #8a5a07;border-radius:8px;height:76px;display:flex;align-items:center;justify-content:flex-end;padding:0 14px;font:52px 'Share Tech Mono',monospace;color:#1b2a12;letter-spacing:2px;box-shadow:inset 0 3px 8px rgba(0,0,0,.35)}
.lcd.ol{justify-content:flex-start}
.mode{display:flex;justify-content:space-between;font-weight:700;font-size:13px;margin:4px 4px 0;min-height:20px}
.dial{position:relative;width:270px;height:270px;margin:2px auto 0}
.knob{position:absolute;left:50%;top:50%;width:92px;height:92px;margin:-46px 0 0 -46px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#ffb43d,#d9820c);border:3px solid #8a5a07;cursor:pointer;transition:transform .25s}
.knob::after{content:"";position:absolute;left:50%;top:-10px;width:16px;height:42px;margin-left:-8px;background:#3a2200;border-radius:8px 8px 4px 4px}
.pos{position:absolute;transform:translate(-50%,-50%);border:0;background:transparent;font:700 12px Barlow,sans-serif;color:#3a2200;padding:5px 4px;border-radius:7px;cursor:pointer;white-space:nowrap}
.pos.on{background:#3a2200;color:#ffd58a}
.jacks{display:flex;justify-content:space-around;margin-top:2px}
.jk{text-align:center;font:700 11px Barlow,sans-serif}
.jk i{display:block;width:26px;height:26px;margin:0 auto 2px;border-radius:50%;background:#2b1a00;border:4px solid var(--jc)}
.park{height:110px;margin-top:6px;border:2px dashed var(--line);border-radius:12px;color:var(--mute);font-size:13px;text-align:center;padding-top:4px}
.link{margin-top:6px;font-size:14px;color:var(--mute)}
.fz{display:none;width:100%;margin-top:6px;border:2px solid #3a2200;background:#ffd58a;border-radius:10px;padding:7px;font:700 14px Barlow,sans-serif;color:#3a2200;cursor:pointer}
button:focus-visible,.knob:focus-visible{outline:3px solid #1d63ff;outline-offset:2px}
.say{background:var(--panel);border:2px solid var(--acc);border-radius:14px;padding:10px 14px;margin-bottom:12px;min-height:66px}
.say b{display:block}
.cards{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:12px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:12px 14px}
.card.wide{grid-column:1/-1}
.card.danger{border:2px solid #d9480f}
.card h2{font-size:17px;margin:0 0 6px;display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap}
.card h2 span{font-weight:400;font-size:13px;color:var(--mute)}
.ctl{display:flex;flex-wrap:wrap;gap:4px 14px;margin-bottom:8px;font-size:14px}
.ctl label{display:flex;align-items:center;gap:5px;cursor:pointer}
select{font:inherit;background:var(--bg);color:var(--ink);border:1px solid var(--line);border-radius:8px;padding:2px 6px}
.pads{display:flex;flex-wrap:wrap;gap:10px 14px;align-items:flex-start}
.pw{display:flex;flex-direction:column;align-items:center;width:62px;text-align:center;font-size:11px;line-height:1.1;color:var(--mute);gap:3px}
.t{width:30px;height:30px;border-radius:50%;border:3px solid #222;background:var(--c);cursor:pointer;padding:0}
.t.r{box-shadow:0 0 0 3px #e03131}
.t.b{box-shadow:0 0 0 3px #888}
.t.hot{box-shadow:0 0 0 5px #1d63ff}
.row{display:flex;align-items:center}
.row .pw{width:70px}
.bar{flex:1;height:26px;border-radius:6px;margin:0 -2px 14px;display:flex;align-items:center;justify-content:center;font:600 11px Barlow,sans-serif}
.sub{font-size:12px;color:var(--mute);margin:6px 0 4px}
#cab{position:absolute;left:0;top:0;width:100%;height:100%;pointer-events:none;z-index:20;overflow:visible}
.probe{position:absolute;width:26px;height:66px;transform:translate(-50%,-100%);touch-action:none;cursor:grab;z-index:30;filter:drop-shadow(0 3px 3px rgba(0,0,0,.45))}
.ph{height:44px;border-radius:12px 12px 6px 6px;background:var(--pc);border:2px solid #000}
.pn{width:8px;height:22px;margin:0 auto;background:linear-gradient(#eee,#8c8c8c);clip-path:polygon(0 0,100% 0,60% 100%,40% 100%)}
.tip{font-size:13px;color:var(--mute);margin-top:10px}
</style>
</head>
<body>
<div id="stage">
<svg id="cab" aria-hidden="true"></svg>
<h1>Bancada de teste com multímetro</h1>
<p class="lead">Arraste as ponteiras (vermelha e preta) até os pontos coloridos da bancada. Gire o seletor para escolher a função. Em tela de toque, você também pode tocar num ponto para encostar a ponteira.</p>
<main>
<aside class="mcol">
<div class="meter">
<div class="mname"><span>DIGITAL MULTIMETER</span><span>DT830B+</span></div>
<div class="lcd" id="lcd" aria-live="polite">00.0</div>
<div class="mode"><span id="mlab">DESLIGADO</span><span id="beep"></span></div>
<div class="dial" id="dial"><div class="knob" id="knob" role="button" tabindex="0" aria-label="Girar seletor"></div></div>
<div class="jacks"><div class="jk" style="--jc:#d9d9d9"><i id="jA"></i>10A</div><div class="jk" style="--jc:#111"><i id="jC"></i>COM</div><div class="jk" style="--jc:#e03131"><i id="jV"></i>VΩmA</div></div>
<button class="fz" id="fz">Trocar fusível do multímetro</button>
</div>
<div class="park" id="park">Porta-ponteiras</div>
<div class="link" id="lk"></div>
</aside>
<section>
<div class="say" id="say" aria-live="polite"></div>
<div class="cards" id="cards"></div>
<p class="tip">Regras: tensão (V) mede-se com o circuito ligado, com as pontas em paralelo. Corrente (A) mede-se em série, abrindo o circuito. Resistência (Ω), diodo e continuidade só com tudo desligado.</p>
</section>
</main>
</div>
<script>
const st={mode:'off',red:null,blk:null,next:'red',plug:false,jump:false,bad:false,bat:true,fuse:true,cab:true,res:4700,mfuse:true};
const MODES=[['off','DESLIGADO','OFF',0],['acv600','V~ 600 V (CA)','V~600',30],['acv200','V~ 200 V (CA)','V~200',60],['a10','A⎓ 10 A','A 10',90],['a200m','A⎓ 200 mA','A 200m',120],['diode','DIODO / CONTINUIDADE','►|))',150],['r2m','Ω 2 MΩ','Ω 2M',180],['r200k','Ω 200 kΩ','Ω 200k',210],['r2k','Ω 2000 Ω','Ω 2k',240],['dcv20','V⎓ 20 V (CC)','V⎓20',270],['dcv200','V⎓ 200 V (CC)','V⎓200',300],['dcv600','V⎓ 600 V (CC)','V⎓600',330]];
const T={};const term=(id,label,grp,node,color)=>T[id]={id,label,grp,node,color};
const PSU=[['3v3','+3,3 V','#e8892b'],['5v','+5 V','#d33'],['12v','+12 V','#e6c200'],['n12','−12 V','#2a6fd6'],['5vsb','+5 VSB','#8a4fc4'],['pwok','PWR_OK','#999'],['pson','PS_ON','#2f9e44'],['gnd','GND','#222']];
PSU.forEach(p=>term('a_'+p[0],p[1],'psu',p[0],p[2]));
[['mx12','+12 V','12v','#e6c200'],['mxg1','GND','gnd','#222'],['mxg2','GND','gnd','#222'],['mx5','+5 V','5v','#d33']].forEach(p=>term(p[0],'Molex '+p[1],'psu',p[2],p[3]));
term('L','Fase','ac','L','#8b4513');term('N','Neutro','ac','N','#2a6fd6');term('PE','Terra','ac','PE','#3a9a3a');
term('bp','Pilha +','bat','bp','#ccc');term('bn','Pilha −','bat','bn','#555');
term('ca','Lacuna A','circ','ca','#e8892b');term('cb','Lacuna B','circ','cb','#e8892b');
term('r1','Terminal 1','res','r1','#ccc');term('r2','Terminal 2','res','r2','#ccc');
term('f1','Ponta 1','fus','f1','#ccc');term('f2','Ponta 2','fus','f2','#ccc');
term('da','Anodo','dio','da','#ccc');term('dk','Catodo','dio','dk','#555');
term('c1','Conector A','cab','c1','#ccc');term('c2','Conector B','cab','c2','#ccc');
const EXP={'3v3':[3.14,3.47,'+3,3 V'],'5v':[4.75,5.25,'+5 V'],'12v':[11.4,12.6,'+12 V'],'n12':[-12.6,-11.4,'−12 V'],'5vsb':[4.75,5.25,'+5 VSB']};
const f=n=>String(n).replace('.',',');
function nv(t){const n=t.node;
 if(t.grp==='psu'){let d=0;if(st.plug){if(n==='5vsb')d=5.03;else if(n==='pson')d=st.jump?0:4.92;else if(st.jump)d={'3v3':3.31,'5v':5.04,'12v':st.bad?10.1:12.14,'n12':-12.2,'pwok':st.bad?0:5.0,'gnd':0}[n]}return[d,0]}
 if(n==='bp')return[st.bat?3.08:.92,0];if(n==='L')return[0,221];if(n==='PE')return[0,.4];if(n==='ca')return[9,0];return[0,0]}
const fmt=(v,d)=>(v<0?'-':'')+Math.abs(v).toFixed(d).padStart(d?5:3,'0');
const isA=m=>m==='a10'||m==='a200m';
function short(){const R=T[st.red],B=T[st.blk];if(!R||!B||!isA(st.mode)||R.grp!==B.grp||!['psu','bat','ac'].includes(R.grp))return false;
 const a=nv(R),b=nv(B);return Math.abs(a[0]-b[0])>.5||Math.abs(a[1]-b[1])>5}
function measure(){
 const m=st.mode,R=T[st.red],B=T[st.blk],same=R&&B&&R.grp===B.grp;
 if(m==='off')return{s:'',n:'Multímetro desligado. Gire o seletor. Para a fonte ATX comece em V⎓ 20.'};
 if(m.startsWith('dcv')||m.startsWith('acv')){
  const ac=m[0]==='a',lim={dcv20:20,dcv200:200,dcv600:600,acv200:200,acv600:600}[m],dec={dcv20:2,dcv200:1,dcv600:0,acv200:1,acv600:0}[m];
  if(!R||!B)return{s:fmt(0,dec),n:'Arraste as duas ponteiras até pontos da bancada. A vermelha vai no ponto a medir e a preta no GND (ou no outro polo).'};
  let v=0,n='';
  if(!same)n='As ponteiras estão em circuitos diferentes: sem ligação entre elas, não há tensão para medir (≈ 0).';
  else{const a=nv(R),b=nv(B);v=a[+ac]-b[+ac];const o=Math.abs(a[+!ac]-b[+!ac]);
   if(R.grp==='psu'){
    if(ac)n=o>.5?'A fonte entrega corrente contínua (CC). Gire para V⎓.':'0 V CA: não existe tensão alternada na saída de uma fonte ATX.';
    else if(!st.plug)n='Fonte fora da tomada: tudo em 0 V. Marque “Cabo na tomada”.';
    else if(!st.jump&&Math.abs(v)<.05&&B.node==='gnd'&&!['5vsb','pson'].includes(R.node))n='Fonte na tomada, mas desligada: só +5 VSB (roxo) e PS_ON (verde) têm tensão. Coloque o jumper verde↔preto.';
    else if(B.node==='gnd'&&EXP[R.node]){const e=EXP[R.node];n=(v>=e[0]&&v<=e[1])?'Dentro da tolerância de ±5% para '+e[2]+' ('+f(e[0])+' a '+f(e[1])+' V). Linha OK.':'Fora da tolerância para '+e[2]+' ('+f(e[0])+' a '+f(e[1])+' V). Linha com defeito: fonte suspeita.'}
    else if(R.node==='pson'&&B.node==='gnd')n=st.jump?'PS_ON em 0 V: o jumper puxa o fio verde ao GND, e isso liga a fonte.':'PS_ON em ~5 V: fonte em espera, desligada.';
    else if(R.node==='pwok'&&B.node==='gnd')n=v>3?'PWR_OK ~5 V: a fonte avisa à placa-mãe que está tudo estável.':'PWR_OK em 0 V: a placa-mãe não liga.';
    else n='Meça com a preta no GND e a vermelha no fio que quer testar.';
    if(v<0&&!ac)n+=' O “−” indica tensão negativa (normal no −12 V) ou pontas invertidas.'}
   else if(R.grp==='ac'){
    if(!ac)n='A tomada é corrente alternada (CA). Gire para V~ (600 V).';
    else if(Math.abs(v)<5)n='Perto de 0 V: entre neutro e terra a tensão deve ser mínima.';
    else n='Tensão da rede: ~221 V (nominal 220 V). Fase↔Neutro e Fase↔Terra mostram ~220 V.';
    if(ac&&m==='acv200'&&Math.abs(v)>=200)n='Escala insuficiente (mostra 1): use V~ 600. '}
   else if(R.grp==='bat'||R.grp==='circ'){n=ac?'É corrente contínua (CC): use V⎓.':R.grp==='bat'?(v>=2.8?'Pilha CR2032 boa (3 V nominal).':v>=0?'Pilha fraca ('+f(v.toFixed(2))+' V). Troque.':'Pontas invertidas (valor negativo).'):'Tensão da lacuna do circuito aberto: 9 V da pilha. Em V a medição é em paralelo.'}
   else n='Componente sem tensão própria: 0 V.'}
  let s=Math.abs(v)>=lim?'1':fmt(v,dec);if(s==='1')n='Estouro de escala (1). Use uma escala maior. '+n;
  return{s,n}}
 if(isA(m)){
  const z=m==='a10'?'0.00':'000.0';
  if(short())return{s:z,n:'CURTO! Corrente se mede em série, nunca em paralelo com uma fonte. O fusível interno do multímetro queimou. Para tensão use V.'};
  if(!st.mfuse)return{s:z,n:'Fusível interno queimado: não mede corrente. Clique em “Trocar fusível do multímetro”.'};
  if(!R||!B)return{s:z,n:'Para medir corrente, abra o circuito e ligue o multímetro no meio. Teste na “Lacuna” do circuito com pilha 9 V.'};
  if(!same)return{s:z,n:'Ponteiras em circuitos diferentes: nada passa pelo multímetro.'};
  if(R.grp==='circ'){const I=.009;if(m==='a200m')return{s:(I*1000).toFixed(1).padStart(5,'0'),n:'Em série com o resistor de 1 kΩ: 9 V ÷ 1000 Ω = 9 mA. Medição correta.'};return{s:I.toFixed(2).padStart(4,'0'),n:'Escala de 10 A tem resolução baixa: 9 mA aparece como 0,01. Use A 200m para correntes pequenas.'}}
  return{s:z,n:'Nenhuma corrente passa por aqui. Corrente só existe em um circuito fechado.'}}
 if(m==='diode'){
  if(!R||!B)return{s:'1',n:'Encoste as ponteiras nos dois terminais do componente (com tudo desligado).'};
  if(R.grp==='psu'&&st.plug||R.grp==='ac'||R.grp==='circ')return{s:'1',n:'Circuito energizado: continuidade só com tudo desligado. Pode danificar o multímetro.'};
  if(!same)return{s:'1',n:'Sem ligação entre os pontos: circuito aberto (1).'};
  if(R.grp==='dio'){if(R.node==='da'&&B.node==='dk')return{s:'0.58',n:'Diodo polarizado direto: ~0,58 V. Diodo OK. Inverta as pontas e deve mostrar 1.'};return{s:'1',n:'Polarização reversa: mostra 1. Se mostrasse o mesmo valor nos dois sentidos, o diodo estaria ruim.'}}
  if(R.grp==='fus'||R.grp==='cab'){const ok=R.grp==='fus'?st.fuse:st.cab;return ok?{s:'0.00',beep:true,n:'Continuidade: ~0 e bipe. '+(R.grp==='fus'?'Fusível bom.':'Cabo íntegro.')}:{s:'1',n:(R.grp==='fus'?'Fusível queimado':'Cabo rompido')+': circuito aberto, sem bipe.'}}
  if(R.grp==='psu'){return R.node===B.node?{s:'0.00',beep:true,n:'Mesmo fio (GND↔GND): continuidade e bipe.'}:{s:'1',n:'Fios diferentes da fonte: sem continuidade.'}}
  return{s:'1',n:R.grp==='res'?'Resistor não é diodo: use as escalas de Ω.':'Pilha tem tensão: não use continuidade. Meça em V⎓.'}}
 const sc={r2k:2000,r200k:200000,r2m:2000000}[m];
 if(!R||!B)return{s:'1',n:'Encoste as ponteiras nos dois terminais do componente (com tudo desligado).'};
 if(R.grp==='psu'&&st.plug||R.grp==='ac'||R.grp==='circ'||R.grp==='bat')return{s:'1',n:'Nunca meça resistência em circuito energizado ou em pilha: pode queimar o multímetro. Tensão mede-se em V.'};
 let Rv=Infinity,n='';
 if(!same)n='Circuito aberto: ponteiras em componentes diferentes.';
 else if(R.grp==='res')Rv=st.res*1.012;
 else if(R.grp==='fus')Rv=st.fuse?.2:Infinity;
 else if(R.grp==='cab')Rv=st.cab?.3:Infinity;
 else if(R.grp==='psu'){if(R.node===B.node)Rv=.2;else n='A resistência interna da fonte não diz se ela funciona. Meça tensões.'}
 else n='Diodo: use a posição ►|. Em Ω não é confiável.';
 if(Rv<sc*.9995){const s=m==='r2k'?String(Math.round(Rv)).padStart(4,'0'):m==='r200k'?(Rv/1000).toFixed(1).padStart(5,'0'):(Rv/1e6).toFixed(3);
  if(R.grp==='res'){n='Resistor de '+(st.res>=1e6?f(st.res/1e6)+' MΩ':st.res>=1000?f(st.res/1000)+' kΩ':st.res+' Ω')+' (nominal). Leitura dentro da tolerância de 5%.';if(m==='r200k')n+=' Esta escala mostra em kΩ.';if(m==='r2m')n+=' Esta escala mostra em MΩ e tem pouca resolução para valores baixos.'}else if(Rv<1)n='~0 Ω: condutor bom.';return{s,n}}
 if(Rv!==Infinity)return{s:'1',n:'Estouro (1): o valor passa de '+(sc>=1e6?'2 MΩ':sc>=1e5?'200 kΩ':'2000 Ω')+'. Suba a escala.'};
 return{s:'1',n:n||((R.grp==='fus'?'Fusível queimado':'Cabo rompido')+': resistência infinita (1).')}}
// ---- UI
const $=id=>document.getElementById(id),SR=()=>$('stage').getBoundingClientRect();
const pad=id=>`<div class="pw"><button class="t" data-id="${id}" style="--c:${T[id].color}" aria-label="${T[id].label}"></button>${T[id].label}</div>`;
function resBar(){let v=st.res,e=0;while(v>=100){v/=10;e++}const C=['#000','#8b4513','#e00','#f80','#fd0','#2a2','#22f','#80f','#888','#fff'],d=[C[Math.floor(v/10)],C[v%10],C[e],'#c9a227'];
 return `linear-gradient(90deg,#d9b98a 0 14%,${d[0]} 14% 22%,#d9b98a 22% 30%,${d[1]} 30% 38%,#d9b98a 38% 46%,${d[2]} 46% 54%,#d9b98a 54% 80%,${d[3]} 80% 86%,#d9b98a 86%)`}
function build(){
 const two=(a,b,bar,sty)=>`<div class="row">${pad(a)}<div class="bar" id="${bar}" style="${sty}"></div>${pad(b)}</div>`;
 $('cards').innerHTML=`
 <div class="card wide"><h2>Fonte ATX de PC <span>conector de 24 pinos e molex</span></h2>
 <div class="ctl"><label><input type="checkbox" id="plug"> Cabo na tomada</label><label><input type="checkbox" id="jump"> Jumper verde↔preto (liga a fonte)</label><label><input type="checkbox" id="bad"> Fonte com defeito</label></div>
 <div class="pads">${PSU.map(p=>pad('a_'+p[0])).join('')}<span style="width:20px"></span>${['mx12','mxg1','mxg2','mx5'].map(pad).join('')}</div></div>
 <div class="card danger"><h2>Tomada 220 V <span>corrente alternada. Atenção</span></h2><div class="pads">${['L','N','PE'].map(pad).join('')}</div></div>
 <div class="card"><h2>Circuito com pilha 9 V <span>corrente em série</span></h2><div class="row">${pad('ca')}<div class="bar" style="background:repeating-linear-gradient(90deg,var(--line) 0 8px,transparent 8px 14px);color:var(--ink)">9 V + 1 kΩ</div>${pad('cb')}</div></div>
 <div class="card"><h2>Pilha CMOS CR2032 <span>tensão CC</span></h2><div class="ctl"><label><input type="checkbox" id="batok" checked> Pilha nova</label></div><div class="pads">${pad('bp')}${pad('bn')}</div></div>
 <div class="card"><h2>Resistor <span>ohms</span></h2><div class="ctl"><select id="rv" aria-label="Valor">${[[220,'220 Ω'],[1000,'1 kΩ'],[4700,'4,7 kΩ'],[10000,'10 kΩ'],[100000,'100 kΩ'],[1000000,'1 MΩ']].map(o=>`<option value="${o[0]}"${o[0]==4700?' selected':''}>${o[1]}</option>`).join('')}</select></div>${two('r1','r2','rb','background:'+resBar())}</div>
 <div class="card"><h2>Fusível <span>continuidade</span></h2><div class="ctl"><label><input type="checkbox" id="fok" checked> Fusível bom</label></div>${two('f1','f2','fb','background:#e9f1f0;border:2px solid #999')}</div>
 <div class="card"><h2>Diodo <span>posição ►|))</span></h2>${two('da','dk','db','background:linear-gradient(90deg,#222 0 85%,#ddd 85% 92%,#222 92%)')}</div>
 <div class="card"><h2>Cabo <span>continuidade</span></h2><div class="ctl"><label><input type="checkbox" id="cok" checked> Cabo íntegro</label></div>${two('c1','c2','cb2','background:#555;height:8px;margin-bottom:22px')}</div>`;
 const bind=(i,k,fn)=>$(i).onchange=e=>{st[k]=fn?fn(e.target):e.target.checked;upd()};
 bind('plug','plug');bind('jump','jump');bind('bad','bad');bind('batok','bat');bind('fok','fuse');bind('cok','cab');bind('rv','res',t=>+t.value);
 document.querySelectorAll('.t').forEach(b=>b.onclick=()=>{if(moved)return;const k=st.next;P[k].id=b.dataset.id;st[k]=b.dataset.id;st.next=k==='red'?'blk':'red';upd(true)});
}
function dial(){
 MODES.forEach(m=>{const a=m[3]*Math.PI/180,b=document.createElement('button');b.className='pos';b.dataset.m=m[0];b.textContent=m[2];b.style.left=135+108*Math.sin(a)+'px';b.style.top=135-108*Math.cos(a)+'px';b.onclick=()=>{st.mode=m[0];upd()};$('dial').appendChild(b)});
 $('knob').onclick=()=>{const i=MODES.findIndex(x=>x[0]===st.mode);st.mode=MODES[(i+1)%MODES.length][0];upd()};
 $('knob').onkeydown=e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();$('knob').click()}};
 $('fz').onclick=()=>{st.mfuse=true;upd()};
}
// probes
const P={red:{id:null,free:null,col:'#e03131'},blk:{id:null,free:null,col:'#222'}};
['red','blk'].forEach(k=>{const e=document.createElement('div');e.className='probe';e.id='pr_'+k;e.style.setProperty('--pc',P[k].col);e.innerHTML='<div class="ph"></div><div class="pn"></div>';$('stage').appendChild(e);
 const cp=document.createElementNS('http://www.w3.org/2000/svg','path');cp.id='cp_'+k;cp.setAttribute('fill','none');cp.setAttribute('stroke',k==='red'?'#e03131':'#222');cp.setAttribute('stroke-width','5');cp.setAttribute('stroke-linecap','round');$('cab').appendChild(cp)});
const ctr=el=>{const r=el.getBoundingClientRect(),s=SR();return[r.left+r.width/2-s.left,r.top+r.height/2-s.top]};
function draw(){
 ['red','blk'].forEach((k,i)=>{
  let x,y;const p=P[k];
  if(p.id){[x,y]=ctr(document.querySelector('.t[data-id="'+p.id+'"]'))}else if(p.free){[x,y]=p.free}else{const r=$('park').getBoundingClientRect(),s=SR();x=r.left-s.left+r.width*(i?.7:.3);y=r.bottom-s.top-8}
  const e=$('pr_'+k);e.style.left=x+'px';e.style.top=y+'px';
  const j=ctr(k==='red'?(st.mode==='a10'?$('jA'):$('jV')):$('jC')),ey=y-64;
  $('cp_'+k).setAttribute('d',`M${j[0]} ${j[1]} C${j[0]} ${j[1]+130},${x} ${ey-120},${x} ${ey}`)})}
let drag=null,moved=false;
function near(x,y){let best=null,bd=40;document.querySelectorAll('.t').forEach(b=>{const c=ctr(b),d=Math.hypot(c[0]-x,c[1]-y);if(d<bd){bd=d;best=b}});return best}
['red','blk'].forEach(k=>{const e=$('pr_'+k);
 e.onpointerdown=ev=>{e.setPointerCapture(ev.pointerId);const s=SR(),a=ctr(e);const ax=parseFloat(e.style.left),ay=parseFloat(e.style.top);drag={k,dx:ax-(ev.clientX-s.left),dy:ay-(ev.clientY-s.top)};moved=true;P[k].id=null;st[k]=null;e.style.cursor='grabbing'};
 e.onpointermove=ev=>{if(!drag||drag.k!==k)return;const s=SR(),x=ev.clientX-s.left+drag.dx,y=ev.clientY-s.top+drag.dy;P[k].free=[x,y];draw();const n=near(x,y);document.querySelectorAll('.t').forEach(b=>b.classList.toggle('hot',b===n))};
 e.onpointerup=ev=>{if(!drag||drag.k!==k)return;const n=near(...P[k].free);document.querySelectorAll('.t').forEach(b=>b.classList.remove('hot'));
  if(n){P[k].id=n.dataset.id;st[k]=n.dataset.id;P[k].free=null}drag=null;e.style.cursor='';setTimeout(()=>moved=false,50);upd(true)}});
let ac,last='';
function beep(){try{ac=ac||new(window.AudioContext||window.webkitAudioContext)();const o=ac.createOscillator(),g=ac.createGain();o.frequency.value=2400;g.gain.value=.08;o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+.18)}catch(e){}}
function upd(placed){
 if(isA(st.mode)&&st.mfuse&&short())st.mfuse=false;
 const mm=MODES.find(x=>x[0]===st.mode),r=measure();
 $('lcd').textContent=r.s;$('lcd').classList.toggle('ol',r.s==='1');$('mlab').textContent=mm[1];$('beep').textContent=r.beep?'♪ bipe':'';
 if(r.beep&&placed&&last!==st.red+st.blk)beep();last=st.red+st.blk;
 document.querySelectorAll('.pos').forEach(b=>b.classList.toggle('on',b.dataset.m===st.mode));
 $('knob').style.transform='rotate('+mm[3]+'deg)';
 $('fz').style.display=st.mfuse?'none':'block';
 $('lk').textContent='Vermelha: '+(st.red?T[st.red].label:'solta')+'  |  Preta: '+(st.blk?T[st.blk].label:'solta');
 document.querySelectorAll('.t').forEach(b=>{b.classList.toggle('r',st.red===b.dataset.id);b.classList.toggle('b',st.blk===b.dataset.id)});
 $('rb').style.background=resBar();$('fb').style.borderStyle=st.fuse?'solid':'dashed';
 $('cb2').style.background=st.cab?'#555':'repeating-linear-gradient(90deg,#555 0 40%,transparent 40% 60%,#555 60%)';
 $('say').innerHTML='<b>O que está acontecendo</b>'+r.n;draw();
}
build();dial();upd();addEventListener('resize',draw);addEventListener('scroll',draw,{passive:true});
document.fonts&&document.fonts.ready.then(draw);
</script>
</body>
</html>
