<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Syed Zohaib Ali Shah – Computer Science Student, Air University</title>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,800&family=Figtree:wght@400;500;700&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>
:root{
  --bg:#f4f1ec; --ink:#16131f; --muted:#5d586b; --amber:#c4570a; --sky:#1f6fb5; --violet:#6d4fd8;
  --glass:rgba(255,255,255,.66); --edge:rgba(22,19,31,.16);
  --display:"Fraunces",Georgia,serif; --body:"Figtree","Helvetica Neue",Arial,sans-serif;
  color-scheme:light; box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){
  --bg:#0a0c14; --ink:#eef1f8; --muted:#a3a9bd; --amber:#ffb86b; --sky:#7cc4ff; --violet:#b49cff;
  --glass:rgba(18,22,36,.58); --edge:rgba(255,255,255,.15); color-scheme:dark;}}
:root[data-theme="dark"]{
  --bg:#0a0c14; --ink:#eef1f8; --muted:#a3a9bd; --amber:#ffb86b; --sky:#7cc4ff; --violet:#b49cff;
  --glass:rgba(18,22,36,.58); --edge:rgba(255,255,255,.15); color-scheme:dark;}
html{scroll-behavior:smooth;scroll-padding-top:5rem}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--ink);font:400 1.1rem/1.65 var(--body);overflow-x:hidden}
#scene{position:fixed;inset:0;width:100%;height:100%;z-index:0}
main,header,footer{position:relative;z-index:2}
a{color:inherit}
:focus-visible{outline:3px solid var(--amber);outline-offset:3px;border-radius:4px}
.skip{position:absolute;left:-999px;top:0;background:var(--amber);color:#000;padding:.6rem 1rem;z-index:99}.skip:focus{left:0}
#prog{position:fixed;top:0;left:0;height:3px;width:100%;transform-origin:left;transform:scaleX(0);background:var(--amber);z-index:20}
.wrap{max-width:70rem;margin:0 auto;padding:0 1.5rem}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:10;display:flex;justify-content:space-between;align-items:center;max-width:70rem;margin:0 auto;padding:1rem 1.5rem}
header .mark{font:800 1.3rem var(--display);text-decoration:none}
nav{display:flex;align-items:center;gap:1.4rem}
nav a{text-decoration:none;color:var(--muted);font-weight:500}nav a:hover{color:var(--ink)}
.login-btn{background:var(--glass);border:1px solid var(--edge);color:var(--ink);padding:.4rem 1rem;border-radius:999px;font:700 1rem var(--body);cursor:pointer;backdrop-filter:blur(10px)}
.hero{min-height:88vh;display:flex;flex-direction:column;justify-content:center;max-width:36rem}
.badge{display:inline-flex;align-items:center;gap:.5rem;align-self:flex-start;border:1px solid var(--edge);background:var(--glass);backdrop-filter:blur(10px);border-radius:999px;padding:.3rem .9rem;margin-bottom:1.5rem;font-weight:500}
.badge i{width:.55rem;height:.55rem;border-radius:50%;background:#3ddc97;animation:pulse 2s infinite}
@keyframes pulse{50%{opacity:.3}}
h1{font:800 clamp(2.6rem,7vw,5.4rem)/.98 var(--display);letter-spacing:-.03em;margin:0 0 1.25rem}
h1 .ch{display:inline-block;opacity:0;transform:translateY(.5em) rotateX(-70deg);animation:in .8s cubic-bezier(.2,.8,.2,1) forwards;animation-delay:calc(var(--i)*55ms + 200ms)}
@keyframes in{to{opacity:1;transform:none}}
.lead{font-size:1.3rem;color:var(--muted);margin:0 0 2rem}
.btn{display:inline-block;background:var(--amber);color:#1a1020;padding:.85rem 1.6rem;border-radius:999px;font:700 1rem var(--body);text-decoration:none;border:0;cursor:pointer;margin:0 .6rem .6rem 0}
.btn.alt{background:var(--glass);color:var(--ink);border:1px solid var(--edge)}
.marquee{overflow:hidden;border-block:1px solid var(--edge);background:var(--glass);backdrop-filter:blur(10px);padding:.9rem 0}
.track{display:flex;gap:2.5rem;width:max-content;font:600 1.6rem var(--display);animation:slide 30s linear infinite}
.track span{white-space:nowrap}.track span:nth-child(even){color:var(--amber)}
@keyframes slide{to{transform:translateX(-50%)}}
section{padding:6rem 0 1rem}
h2{font:800 clamp(2rem,5vw,3.4rem)/1.05 var(--display);letter-spacing:-.02em;margin:0 0 2rem}
.panel{background:var(--glass);border:1px solid var(--edge);border-radius:1.2rem;padding:1.6rem;backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px)}
.col{max-width:34rem}.col.r{margin-left:auto}
.stats{display:grid;grid-template-columns:repeat(2,1fr);gap:1rem;max-width:34rem}
.stat b{display:block;font:800 2.4rem/1.1 var(--display);color:var(--amber)}.stat span{color:var(--muted)}
.cards{display:grid;gap:1.2rem;max-width:34rem;perspective:900px}
.card{transition:transform .2s ease-out;transform-style:preserve-3d}
.card h3{font:800 1.5rem var(--display);margin:0 0 .2rem}
.card .meta{color:var(--violet);font-weight:700;margin:0 0 .8rem}
.card p{margin:0 0 .9rem}
.tags{display:flex;flex-wrap:wrap;gap:.4rem;padding:0;margin:0 0 .9rem;list-style:none}
.tags li{border:1px solid var(--edge);border-radius:999px;padding:.1rem .7rem;font-size:.9rem;color:var(--muted)}
.card a{font-weight:700;color:var(--sky)}
.tl{position:relative;padding-left:1.8rem;border-left:1px solid var(--edge)}
.tl::before{content:"";position:absolute;left:-2px;top:0;width:3px;height:calc(var(--p,0)*100%);background:var(--amber)}
.job{position:relative;padding-bottom:2rem}
.job::before{content:"";position:absolute;left:-2.25rem;top:.6rem;width:.8rem;height:.8rem;border-radius:50%;background:var(--bg);border:2px solid var(--amber)}
.job time{color:var(--amber);font-weight:700}.job h3{font:800 1.25rem var(--display);margin:.1rem 0 .3rem}.job p{margin:0;color:var(--muted)}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:0 1rem}
.field{margin-bottom:1rem}.field label{display:block;font-weight:700;margin-bottom:.3rem}
.field input,.field select,.field textarea{width:100%;background:transparent;color:var(--ink);border:1px solid var(--edge);border-radius:.6rem;padding:.7rem .8rem;font:inherit}
.field select option{color:#000}
.msg{min-height:1.4rem;color:var(--amber);margin:.4rem 0 0}.note{color:var(--muted);font-size:.95rem;margin:.3rem 0 0}
.mail{font:800 clamp(1.3rem,4vw,2rem) var(--display);color:var(--amber);word-break:break-word}
.instr{position:fixed;left:50%;bottom:calc(1rem + env(safe-area-inset-bottom,0px));transform:translateX(-50%);width:min(38rem,calc(100% - 2rem));z-index:12;background:var(--glass);border:1px solid var(--edge);border-radius:1.2rem;padding:.8rem 1rem;backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px)}
.ihead{display:flex;justify-content:space-between;align-items:center}
.ihead button{background:none;border:0;color:var(--muted);font:inherit;cursor:pointer;text-decoration:underline}
.iread{margin:.4rem 0 .6rem;color:var(--muted)}
.chips{display:flex;flex-wrap:wrap;gap:.4rem;margin-bottom:.6rem}
.chip{background:transparent;border:1px solid var(--edge);color:var(--ink);border-radius:999px;padding:.2rem .8rem;font:600 .95rem var(--body);cursor:pointer}
.chip.on{background:var(--amber);color:#1a1020;border-color:var(--amber)}
.instr .btn{padding:.5rem 1.1rem;margin:0}
.instr+footer{padding-bottom:10rem}
.demos{display:grid;grid-template-columns:repeat(auto-fit,minmax(18rem,1fr));gap:1.2rem}
.demo h3{font:800 1.3rem var(--display);margin:0 0 .2rem}.demo .meta{color:var(--violet);font-weight:700;margin:0 0 1rem}
.row{display:flex;gap:.6rem;align-items:center;flex-wrap:wrap}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0)}
.sw{display:inline-flex;align-items:center;gap:.6rem;background:none;border:0;color:var(--ink);font:600 1rem var(--body);cursor:pointer;padding:0}
.sw i{width:2.6rem;height:1.5rem;border-radius:999px;background:var(--edge);position:relative;transition:background .2s}
.sw i::after{content:"";position:absolute;top:3px;left:3px;width:1.1rem;height:1.1rem;border-radius:50%;background:var(--ink);transition:transform .2s}
.sw[aria-checked="true"] i{background:var(--amber)}.sw[aria-checked="true"] i::after{transform:translateX(1.1rem);background:#1a1020}
.nl{list-style:none;padding:0;margin:.8rem 0 0;max-height:11rem;overflow:auto}
.nl li{padding:.4rem 0;border-top:1px solid var(--edge);display:flex;justify-content:space-between;gap:.6rem}
.pill{border-radius:999px;padding:0 .7rem;font-size:.85rem;font-weight:700;border:1px solid var(--edge);white-space:nowrap;align-self:center}
.pill.local{color:var(--amber);border-color:var(--amber)}.pill.syncing{color:var(--sky);border-color:var(--sky)}.pill.synced{color:#2fbf86;border-color:#2fbf86}
.inv{margin:.4rem 0 1rem;padding:1rem;border:1px dashed var(--edge);border-radius:.8rem}
.inv div{display:flex;justify-content:space-between;gap:.6rem}.inv .tot{font:800 1.5rem var(--display);color:var(--amber);margin-top:.4rem}
.scrub{max-width:44rem}.scrub input[type=range]{width:100%;accent-color:var(--amber)}
.cr-out b{font:800 3rem/1 var(--display);color:var(--amber);display:block}.cr-out span{display:block;color:var(--muted)}
.bgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(9rem,1fr));gap:1rem}.bgrid b{display:block;font:800 1.8rem var(--display);color:var(--sky)}.bgrid span{color:var(--muted)}
dialog{background:var(--bg);color:var(--ink);border:1px solid var(--edge);border-radius:1.2rem;padding:1.6rem;width:min(26rem,calc(100% - 2rem))}
dialog::backdrop{background:rgba(0,0,0,.6);backdrop-filter:blur(4px)}
dialog h3{font:800 1.5rem var(--display);margin:0 0 1rem}
footer{padding:3rem 1.5rem;text-align:center;color:var(--muted)}
@media (max-width:700px){.grid2{grid-template-columns:1fr}.col.r{margin-left:0}nav a{display:none}.hero{min-height:80vh}}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}.track,.badge i{animation:none}h1 .ch{animation:none;opacity:1;transform:none}}
</style>
</head>
<body>
<a class="skip" href="#content">Skip to content</a>
<div id="prog"></div>
<canvas id="scene" aria-hidden="true"></canvas>
<header><a class="mark" href="#top">Zohaib Shah</a><nav><a href="#work">Work</a><a href="#demos">Try it</a><a href="#education">Education</a><a href="#apply">Apply</a><a href="#contact">Contact</a><button class="login-btn" id="openLogin" type="button">Log in</button></nav></header>

<main id="top"><div id="content" class="wrap">
  <div class="hero">
    <div class="badge"><i></i>Open to internships</div>
    <h1 id="h1" aria-label="Syed Zohaib Ali Shah">Syed Zohaib Ali Shah</h1>
    <p class="lead">Computer Science student at Air University, Islamabad. I build web software and enjoy learning how things work underneath. The skills orbiting here are the ones I use most.</p>
    <div><a class="btn" href="#work">See my work</a><a class="btn alt" href="#apply">Get in touch</a></div>
  </div>
</div>

<div class="marquee" aria-hidden="true"><div class="track" id="track"><span>TypeScript</span><span>React</span><span>Node.js</span><span>Python</span><span>PostgreSQL</span><span>Go</span><span>Docker</span><span>AWS</span></div></div>

<div class="wrap">
  <section><div class="stats col r" style="margin-left:auto">
    <div class="panel stat"><b data-count="4">0</b><span>years at Air University</span></div>
    <div class="panel stat"><b data-count="8">0</b><span>projects built</span></div>
    <div class="panel stat"><b data-count="300" data-suffix="+">0</b><span>GitHub commits</span></div>
    <div class="panel stat"><b data-count="32">0</b><span>courses completed</span></div>
  </div></section>

  <section id="work"><h2>Projects</h2><div class="cards">
    <article class="panel card"><h3>Final Year Project</h3><p class="meta">[Your project title]</p><p>Supervised by [Professor name]. Describe the problem, your approach, and the result in two sentences.</p><ul class="tags"><li>Python</li><li>Machine learning</li></ul><a href="#">View report</a></article>
    <article class="panel card"><h3>Fieldnote</h3><p class="meta">Web Engineering course project</p><p>Notes that work without a connection and sync when you’re back online. Built to learn offline-first design and data synchronization.</p><ul class="tags"><li>React</li><li>TypeScript</li><li>IndexedDB</li></ul><a href="#">View project</a></article>
    <article class="panel card"><h3>Ledgerly</h3><p class="meta">Database Systems course project</p><p>A REST API and dashboard for invoices, reminders and payments, backed by a normalized PostgreSQL schema.</p><ul class="tags"><li>FastAPI</li><li>PostgreSQL</li><li>Stripe</li></ul><a href="#">View project</a></article>
    <article class="panel card"><h3>Trailhead CLI</h3><p class="meta">Personal open-source project</p><p>A command-line tool that creates a new project from a template in under ten seconds.</p><ul class="tags"><li>Go</li><li>Docker</li><li>GitHub Actions</li></ul><a href="#">View project</a></article>
  </div></section>

  <section id="demos"><h2>Try the work</h2><div class="demos">
    <div class="panel demo"><h3>Fieldnote</h3><p class="meta">Switch on airplane mode, then add notes</p>
      <button class="sw" id="fnSw" type="button" role="switch" aria-checked="false"><i></i>Airplane mode</button>
      <form id="fnForm" class="row" style="margin-top:1rem"><label class="sr" for="fnIn">New note</label><input id="fnIn" placeholder="Write a note" style="flex:1;min-width:9rem;background:transparent;color:var(--ink);border:1px solid var(--edge);border-radius:.6rem;padding:.6rem .8rem;font:inherit"><button class="btn" type="submit" style="margin:0">Add</button></form>
      <p class="msg" id="fnStatus" role="status"></p><ul class="nl" id="fnList"></ul></div>
    <div class="panel demo"><h3>Ledgerly</h3><p class="meta">Build and send an invoice</p>
      <div class="field"><label for="lgC">Client</label><input id="lgC" value="Acme Studio"></div>
      <div class="grid2"><div class="field"><label for="lgH">Hours</label><input id="lgH" type="number" min="0" value="12"></div><div class="field"><label for="lgR">Hourly rate ($)</label><input id="lgR" type="number" min="0" value="95"></div></div>
      <div class="inv"><div><strong id="lgBill"></strong><span class="pill" id="lgPill"></span></div><div><span>Subtotal</span><span id="lgSub"></span></div><div><span>Tax (8%)</span><span id="lgTax"></span></div><div class="tot"><span>Total</span><span id="lgTot"></span></div></div>
      <p class="note" id="lgNote" role="status" style="margin:0 0 .8rem"></p><button class="btn" id="lgBtn" type="button" style="margin:0"></button></div>
  </div></section>

  <section id="career"><h2>Scrub my journey</h2><div class="panel scrub">
    <p class="note" style="margin-top:0">Drag the slider and watch the skills orbiting in the 3D scene appear as I learned them.</p>
    <label class="sr" for="cr">Year</label><input id="cr" type="range" min="2023" max="2026" step="1" value="2026">
    <div class="row" style="justify-content:space-between"><span class="note">2023</span><span class="note">2026</span></div>
    <div class="cr-out" id="crOut" role="status"></div><button class="btn alt" id="crPlay" type="button" style="margin:1rem 0 0">Play from 2023</button></div></section>

  <section id="education"><h2 class="col r" style="margin-left:auto">Education and experience</h2><div class="tl col r" id="tl" style="margin-left:auto">
    <div class="job"><time>2023 – Now</time><h3>BS Computer Science, Air University</h3><p>Islamabad. Expected graduation 2027. Coursework includes data structures, algorithms, databases, operating systems and artificial intelligence.</p></div>
    <div class="job"><time>Summer 2025</time><h3>Software Intern, [Company name]</h3><p>Describe what you built and what you learned in one sentence.</p></div>
    <div class="job"><time>2024 – Now</time><h3>Member, [Society name], Air University</h3><p>Helped organize events and workshops for fellow students.</p></div>
  </div></section>

  <section id="apply"><h2>Get in touch</h2>
    <form class="panel" id="applyForm" style="max-width:40rem">
      <div class="grid2">
        <div class="field"><label for="aName">Full name</label><input id="aName" name="name" autocomplete="name" required></div>
        <div class="field"><label for="aEmail">Email</label><input id="aEmail" name="email" type="email" autocomplete="email" required></div>
        <div class="field"><label for="aType">What is this about?</label><select id="aType" name="type"><option>Research or supervision</option><option>Internship opportunity</option><option>Project collaboration</option><option>Something else</option></select></div>
        <div class="field"><label for="aTime">Timeline</label><input id="aTime" name="timeline" placeholder="For example, start in January"></div>
      </div>
      <div class="field"><label for="aText">Tell me about it</label><textarea id="aText" name="message" rows="5" required></textarea></div>
      <button class="btn" type="submit">Send message</button>
      <p class="msg" id="aMsg" role="status"></p><p class="note">Sending opens your email app with this message filled in.</p>
    </form>
  </section>

  <section id="contact"><h2>Let’s build something.</h2>
    <div class="panel" style="max-width:40rem"><a class="mail" href="mailto:hello@zohaibshah.dev">hello@zohaibshah.dev</a>
      <p><button class="btn" id="copy" type="button">Copy email</button><a class="btn alt" href="#">GitHub</a><a class="btn alt" href="#">LinkedIn</a></p></div>
  </section>
<section id="build"><h2>Under the hood</h2><div class="panel"><div class="bgrid">
    <div><b id="bFps">…</b><span>frames per second</span></div><div><b id="bParts">0</b><span>particles</span></div><div><b id="bCalls">0</b><span>draw calls</span></div><div><b id="bTris">0</b><span>triangles</span></div><div><b id="bLoad">0</b><span>ms to load</span></div><div><b id="bDpr">1</b><span>pixel ratio</span></div></div>
    <p class="note">Measured live in your browser. One HTML file, Three.js r128, no frameworks.</p></div></section>
</div></main>

<dialog id="loginDlg" aria-labelledby="loginTitle">
  <h3 id="loginTitle">Log in</h3>
  <form id="loginForm">
    <div class="field"><label for="lEmail">Email</label><input id="lEmail" type="email" autocomplete="email" required></div>
    <div class="field"><label for="lPass">Password</label><input id="lPass" type="password" autocomplete="current-password" minlength="8" required></div>
    <button class="btn" type="submit">Log in</button><button class="btn alt" id="closeLogin" type="button">Cancel</button>
    <p class="msg" id="lMsg" role="status"></p><p class="note">Demo form: nothing is sent or stored. Connect a backend to make logins real.</p>
  </form>
</dialog>
<aside class="instr" id="instr" aria-label="Orbit instrument">
  <div class="ihead"><strong>Play the orbit</strong><button id="itoggle" type="button" aria-expanded="true" aria-controls="ibody">Hide</button></div>
  <div id="ibody"><p class="iread" id="iread" role="status">Click a skill to hear it, or click the labels orbiting in the scene.</p><div class="chips" id="chips"></div><button class="btn" id="itheme" type="button">Play my theme</button></div>
</aside>
<footer>Air University, Islamabad. © 2026 Syed Zohaib Ali Shah</footer>

<script>
(function(){
  var reduce = matchMedia('(prefers-reduced-motion: reduce)').matches, $ = function(s){return document.querySelector(s);};
  var mobile = innerWidth < 700;
  // headline letter reveal
  var h1=$('#h1'), t=h1.textContent; h1.textContent='';
  var wd=document.createElement('span'); wd.className='wd'; wd.style.display='inline-block'; h1.appendChild(wd);
  for(var i=0;i<t.length;i++){ if(t[i]===' '){ h1.appendChild(document.createTextNode(' ')); wd=document.createElement('span'); wd.className='wd'; wd.style.display='inline-block'; h1.appendChild(wd); continue; }
    var s=document.createElement('span'); s.className='ch'; s.setAttribute('aria-hidden','true'); s.style.setProperty('--i',i); s.textContent=t[i]; wd.appendChild(s); }
  var tr=$('#track'); tr.innerHTML+=tr.innerHTML;

  // ---- Three.js scene: skill orbit ----
  var cols={};
  function readCols(){ var s=getComputedStyle(document.documentElement); ['--amber','--sky','--violet'].forEach(function(k){cols[k]=s.getPropertyValue(k).trim();}); }
  readCols();
  var scene, camera, renderer, core, wire, group, pts, sprites=[], rings=[];
  if (window.THREE) {
    renderer = new THREE.WebGLRenderer({canvas:$('#scene'),antialias:true,alpha:true});
    renderer.setPixelRatio(Math.min(devicePixelRatio||1,2));
    scene = new THREE.Scene(); camera = new THREE.PerspectiveCamera(50,1,.1,100); camera.position.set(0,0,8);
    group = new THREE.Group(); scene.add(group);
    wire = new THREE.Mesh(new THREE.IcosahedronGeometry(1.4,1), new THREE.MeshBasicMaterial({color:cols['--sky'],wireframe:true,transparent:true,opacity:.55}));
    core = new THREE.Mesh(new THREE.IcosahedronGeometry(.8,0), new THREE.MeshBasicMaterial({color:cols['--amber'],wireframe:true}));
    group.add(wire,core);
    // particles
    var n = mobile?500:1400, pos=new Float32Array(n*3);
    for(i=0;i<n;i++){ var r=3.5+Math.random()*5, th=Math.random()*6.283, ph=Math.acos(2*Math.random()-1); pos[i*3]=r*Math.sin(ph)*Math.cos(th); pos[i*3+1]=r*Math.sin(ph)*Math.sin(th); pos[i*3+2]=r*Math.cos(ph); }
    var pg=new THREE.BufferGeometry(); pg.setAttribute('position',new THREE.BufferAttribute(pos,3));
    pts=new THREE.Points(pg,new THREE.PointsMaterial({color:cols['--violet'],size:.04,transparent:true,opacity:.8}));
    scene.add(pts);
    // orbiting skill labels
    function label(text,color){
      var c=document.createElement('canvas'); c.width=320; c.height=96; var x=c.getContext('2d');
      x.fillStyle='rgba(10,12,20,.82)'; x.beginPath(); x.roundRect?x.roundRect(4,8,312,80,40):x.rect(4,8,312,80); x.fill();
      x.strokeStyle=color; x.lineWidth=3; x.stroke();
      x.fillStyle='#fff'; x.font='600 38px sans-serif'; x.textAlign='center'; x.textBaseline='middle'; x.fillText(text,160,50);
      var sp=new THREE.Sprite(new THREE.SpriteMaterial({map:new THREE.CanvasTexture(c),transparent:true})); sp.scale.set(1.5,.45,1); return sp;
    }
    var skills=['TypeScript','React','Node.js','Python','PostgreSQL','Go','Docker','AWS'];
    skills.forEach(function(name,k){
      var ring=k%2, sp=label(name,ring?cols['--violet']:cols['--amber']); sp.userData={a:k/skills.length*6.283,ring:ring}; sprites.push(sp); group.add(sp);
    });
    [2.3,3.1].forEach(function(rad,k){
      var g=new THREE.BufferGeometry(), v=[]; for(var a=0;a<=96;a++){ v.push(Math.cos(a/96*6.283)*rad,0,Math.sin(a/96*6.283)*rad); }
      g.setAttribute('position',new THREE.Float32BufferAttribute(v,3));
      var l=new THREE.Line(g,new THREE.LineBasicMaterial({color:k?cols['--violet']:cols['--amber'],transparent:true,opacity:.35})); l.rotation.x=k?-.5:.45; group.add(l); rings.push(l);
    });
  }
  var mouse={x:0,y:0}, prog=0, tx=0, W,H;
  function resize(){ W=innerWidth; H=innerHeight; mobile=W<700; if(renderer){ renderer.setSize(W,H,false); camera.aspect=W/H; camera.updateProjectionMatrix(); } }
  resize(); addEventListener('resize',function(){resize(); if(reduce) render(0);});
  addEventListener('pointermove',function(e){ mouse.x=e.clientX/W-.5; mouse.y=e.clientY/H-.5; });
  matchMedia('(prefers-color-scheme: dark)').addEventListener('change',function(){ readCols(); if(!renderer)return; wire.material.color.set(cols['--sky']); core.material.color.set(cols['--amber']); pts.material.color.set(cols['--violet']); });
  function render(time){
    if(!renderer) return;
    var ang=time*.0004;
    // object slides left/right as you scroll; centered and higher on phones
    var target = mobile ? 0 : Math.cos(prog*Math.PI*3)*2.6 + (prog<.08?0:0);
    tx += (target-tx)*.06; group.position.x=tx; group.position.y = mobile ? 1.6 : 0;
    var sc = (mobile?.62:1)*(1+.25*Math.sin(prog*12)); group.scale.setScalar(sc);
    group.rotation.y = prog*Math.PI*2 + (reduce?0:ang*.5); group.rotation.x = mouse.y*.5;
    wire.rotation.x=ang; core.rotation.y=-ang*1.6; core.rotation.x=ang; corePulse=(corePulse||0)*.92; core.scale.setScalar(1+corePulse*.8);
    sprites.forEach(function(s){ var a=s.userData.a+ang*(s.userData.ring?-1.1:1.3), rad=s.userData.ring?3.1:2.3, tilt=s.userData.ring?-.5:.45;
      var x=Math.cos(a)*rad, z=Math.sin(a)*rad; s.position.set(x, -z*Math.sin(tilt), z*Math.cos(tilt));
      var pu=s.userData.pulse||0; if(pu>0){ pu*=.93; s.userData.pulse=pu<.01?0:pu; } var kk=1+pu*.6; s.scale.set(1.5*kk,.45*kk,1); });
    pts.rotation.y=ang*.3+prog*2;
    camera.position.x += (mouse.x*1.2-camera.position.x)*.05; camera.position.y += (-mouse.y*.8-camera.position.y)*.05; camera.lookAt(0,0,0);
    renderer.render(scene,camera);
  }
  var running=true;
  function loop(t){ if(running) render(t); requestAnimationFrame(loop); }
  document.addEventListener('visibilitychange',function(){ running=!document.hidden; });
  if(reduce) render(0); else requestAnimationFrame(loop);

  // ---- scroll: progress, timeline ----
  var bar=$('#prog'), tl=$('#tl');
  function onScroll(){ var m=document.documentElement.scrollHeight-innerHeight; prog=m>0?scrollY/m:0; bar.style.transform='scaleX('+prog+')';
    var r=tl.getBoundingClientRect(); tl.style.setProperty('--p',Math.max(0,Math.min(1,(innerHeight*.7-r.top)/r.height))); if(reduce) render(0); }
  addEventListener('scroll',onScroll,{passive:true}); onScroll();
  // card tilt
  document.querySelectorAll('.card').forEach(function(c){
    c.addEventListener('pointermove',function(e){ if(reduce)return; var r=c.getBoundingClientRect(),px=(e.clientX-r.left)/r.width,py=(e.clientY-r.top)/r.height; c.style.transform='rotateX('+((.5-py)*7)+'deg) rotateY('+((px-.5)*9)+'deg)'; });
    c.addEventListener('pointerleave',function(){ c.style.transform=''; });
  });
  // count-up
  var io=new IntersectionObserver(function(es){ es.forEach(function(e){ if(!e.isIntersecting)return; io.unobserve(e.target);
    var el=e.target,end=parseFloat(el.dataset.count),dec=+el.dataset.dec||0,suf=el.dataset.suffix||'',t0=performance.now();
    (function step(n){ var p=reduce?1:Math.min((n-t0)/1400,1),v=end*(1-Math.pow(1-p,3)); el.textContent=v.toLocaleString(undefined,{minimumFractionDigits:dec,maximumFractionDigits:dec})+suf; if(p<1)requestAnimationFrame(step); })(t0); }); },{threshold:.6});
  document.querySelectorAll('[data-count]').forEach(function(el){io.observe(el);});

  // ---- orbit instrument: every skill is a note ----
  var corePulse=0, actx, notes=[261.63,293.66,329.63,392,440,523.25,587.33,659.25];
  var names=['TypeScript','React','Node.js','Python','PostgreSQL','Go','Docker','AWS'];
  var facts=['TypeScript: my main language, used in every project above.','React: the interface behind Fieldnote.','Node.js: the sync server that keeps Fieldnote consistent.','Python: FastAPI powers Ledgerly.','PostgreSQL: Ledgerly’s source of truth.','Go: used in my command-line project.','Docker: ships every project the same way everywhere.','AWS: where I deploy my course projects.'];
  function tone(k){ try{ actx=actx||new (window.AudioContext||window.webkitAudioContext)(); if(actx.state==='suspended') actx.resume();
    var o=actx.createOscillator(), g=actx.createGain(), t0=actx.currentTime; o.type='triangle'; o.frequency.value=notes[k];
    var o2=actx.createOscillator(); o2.type='sine'; o2.frequency.value=notes[k]*2; o2.connect(g); o2.start(t0); o2.stop(t0+1.3);
    g.gain.setValueAtTime(0,t0); g.gain.linearRampToValueAtTime(.5,t0+.02); g.gain.exponentialRampToValueAtTime(.0001,t0+1.2);
    o.connect(g); g.connect(actx.destination); o.start(t0); o.stop(t0+1.3); }catch(e){} }
  function unlock(){ try{ actx=actx||new (window.AudioContext||window.webkitAudioContext)(); if(actx.state==='suspended') actx.resume(); var bf=actx.createBuffer(1,1,22050), sr=actx.createBufferSource(); sr.buffer=bf; sr.connect(actx.destination); sr.start(0); }catch(e){} }
  ['pointerdown','touchend','click','keydown'].forEach(function(ev){ addEventListener(ev,unlock,{passive:true}); });
  var chipEls=[], chipsBox=$('#chips');
  names.forEach(function(n,k){ var b=document.createElement('button'); b.type='button'; b.className='chip'; b.textContent=n; b.addEventListener('click',function(){ play(k); }); chipsBox.appendChild(b); chipEls.push(b); });
  function play(k){ tone(k); setTimeout(function(){ if(!actx||actx.state!=='running') $('#iread').textContent='Sound is blocked or muted. Turn up your volume, switch off silent mode, then tap again.'; },250); if(sprites[k]) sprites[k].userData.pulse=1; corePulse=1; $('#iread').textContent=facts[k];
    chipEls[k].classList.add('on'); setTimeout(function(){ chipEls[k].classList.remove('on'); },350); if(reduce&&renderer) render(performance.now()); }
  var themeBtn=$('#itheme');
  themeBtn.addEventListener('click',function(){ themeBtn.disabled=true; [0,2,4,5,7,5,4,2,0].forEach(function(k,j){ function go(){ play(k); if(j===8) themeBtn.disabled=false; } if(j===0) go(); else setTimeout(go,j*320); }); });
  var ib=$('#ibody'), it=$('#itoggle');
  function setOpen(o){ ib.hidden=!o; it.textContent=o?'Hide':'Show'; it.setAttribute('aria-expanded',o); }
  it.addEventListener('click',function(){ setOpen(ib.hidden); }); setOpen(innerWidth>=700);
  // click the orbiting labels directly in the 3D scene
  if(renderer){ var ray=new THREE.Raycaster(), v2=new THREE.Vector2();
    function hit(e){ v2.set(e.clientX/W*2-1,-(e.clientY/H)*2+1); ray.setFromCamera(v2,camera); var h=ray.intersectObjects(sprites); return h.length?sprites.indexOf(h[0].object):-1; }
    addEventListener('pointerdown',function(e){ if(e.target.closest&&e.target.closest('a,button,input,select,textarea,dialog,label,.panel,.instr')) return; var k=hit(e); if(k>-1&&sprites[k].visible) play(k); });
    addEventListener('pointermove',function(e){ var over=e.target.closest&&e.target.closest('a,button,input,select,textarea,.panel,.instr'); document.body.style.cursor=(!over&&hit(e)>-1)?'pointer':''; }); }
  // ---- demo 1: Fieldnote offline sync ----
  var fnNotes=[{text:'Welcome to Fieldnote',state:'synced'}], online=true, fnList=$('#fnList');
  function fnRender(){ fnList.innerHTML=''; fnNotes.slice().reverse().forEach(function(nt){ var li=document.createElement('li'); li.appendChild(document.createTextNode(nt.text)); var s=document.createElement('span'); s.className='pill '+nt.state; s.textContent=nt.state==='synced'?'synced':(nt.state==='syncing'?'syncing…':'saved on device'); li.appendChild(s); fnList.appendChild(li); });
    var w=fnNotes.filter(function(x){return x.state!=='synced';}).length; $('#fnStatus').textContent=(online?'Online':'Airplane mode')+': '+w+' note'+(w===1?'':'s')+' waiting to sync.'; }
  function fnSync(){ if(!online) return; var nt=fnNotes.filter(function(x){return x.state==='local';})[0]; if(!nt) return; nt.state='syncing'; fnRender();
    setTimeout(function(){ nt.state=online?'synced':'local'; fnRender(); fnSync(); },500); }
  $('#fnForm').addEventListener('submit',function(e){ e.preventDefault(); var inp=$('#fnIn'), v=inp.value.trim(); if(!v) return; fnNotes.push({text:v,state:'local'}); inp.value=''; fnRender(); fnSync(); });
  var sw=$('#fnSw'); sw.addEventListener('click',function(){ online=!online; sw.setAttribute('aria-checked',String(!online)); fnRender(); if(online) fnSync(); }); fnRender();
  // ---- demo 2: Ledgerly invoice ----
  var inv=0, stLabels=['Draft','Sent','Paid'], stCls=['local','syncing','synced'];
  function money(x){ return '$'+x.toLocaleString(undefined,{minimumFractionDigits:2,maximumFractionDigits:2}); }
  function lg(){ var h=+$('#lgH').value||0, r=+$('#lgR').value||0, c=$('#lgC').value.trim()||'Client', sub=h*r, tax=sub*.08;
    $('#lgBill').textContent='Invoice #1042 for '+c; $('#lgSub').textContent=money(sub); $('#lgTax').textContent=money(tax); $('#lgTot').textContent=money(sub+tax);
    var p=$('#lgPill'); p.textContent=stLabels[inv]; p.className='pill '+stCls[inv];
    $('#lgBtn').textContent=['Send invoice','Mark as paid','Start over'][inv]; $('#lgNote').textContent=['Not sent yet.','Reminder scheduled for 7 days from now.','Payment received. Receipt sent.'][inv]; }
  ['#lgC','#lgH','#lgR'].forEach(function(s){ $(s).addEventListener('input',lg); });
  $('#lgBtn').addEventListener('click',function(){ inv=(inv+1)%3; lg(); }); lg();
  // ---- career scrubber drives the 3D scene ----
  var skillYear=[2025,2024,2024,2023,2024,2026,2025,2026], cr=$('#cr'), crTimer;
  function career(){ var y=+cr.value, role=y<2024?'Year 1: Foundations at Air University':(y<2025?'Year 2: Core computer science':(y<2026?'Year 3: Specialization and projects':'Year 4: Final year project')),
      known=skillYear.filter(function(s){return s<=y;}).length, shipped=[2024,2025,2026].filter(function(s){return s<=y;}).length;
    sprites.forEach(function(s,k){ s.visible=skillYear[k]<=y; }); corePulse=.6;
    var out=$('#crOut'); out.innerHTML=''; var b=document.createElement('b'); b.textContent=y; out.appendChild(b);
    [role, known+' of 8 skills, '+shipped+' of 3 projects shipped'].forEach(function(t){ var s=document.createElement('span'); s.textContent=t; out.appendChild(s); });
    cr.setAttribute('aria-valuetext',y+': '+role); if(reduce&&renderer) render(performance.now()); }
  cr.addEventListener('input',function(){ clearInterval(crTimer); $('#crPlay').disabled=false; career(); }); career();
  $('#crPlay').addEventListener('click',function(){ var btn=this; btn.disabled=true; cr.value=2023; career(); clearInterval(crTimer);
    crTimer=setInterval(function(){ if(+cr.value>=2026){ clearInterval(crTimer); btn.disabled=false; return; } cr.value=+cr.value+1; career(); },800); });
  // ---- live build stats ----
  var nav0=performance.getEntriesByType&&performance.getEntriesByType('navigation')[0];
  $('#bLoad').textContent=nav0?Math.round(nav0.domContentLoadedEventEnd):'n/a';
  if(renderer){ $('#bParts').textContent=pts.geometry.attributes.position.count.toLocaleString(); $('#bDpr').textContent=renderer.getPixelRatio(); }
  var frames=0, lastT=performance.now();
  (function cnt(now){ frames++; if(now-lastT>=1000){ $('#bFps').textContent=reduce?'static':Math.round(frames*1000/(now-lastT)); frames=0; lastT=now;
      if(renderer){ $('#bCalls').textContent=renderer.info.render.calls; $('#bTris').textContent=renderer.info.render.triangles.toLocaleString(); } }
    requestAnimationFrame(cnt); })(lastT);
  // ---- forms ----
  var dlg=$('#loginDlg'), ob=$('#openLogin');
  ob.addEventListener('click',function(){ if(dlg.showModal) dlg.showModal(); else dlg.setAttribute('open',''); });
  $('#closeLogin').addEventListener('click',function(){ dlg.close(); });
  dlg.addEventListener('click',function(e){ if(e.target===dlg) dlg.close(); });
  $('#loginForm').addEventListener('submit',function(e){ e.preventDefault(); var em=$('#lEmail').value.trim(), m=$('#lMsg');
    if($('#lPass').value.length<8){ m.textContent='Password must be at least 8 characters.'; return; }
    m.textContent='Signed in as '+em+' (demo).'; ob.textContent=em.split('@')[0];
    setTimeout(function(){ dlg.close(); $('#lPass').value=''; m.textContent=''; },1100); });
  $('#applyForm').addEventListener('submit',function(e){ e.preventDefault();
    var d=new FormData(e.target), body='Name: '+d.get('name')+'\nEmail: '+d.get('email')+'\nType: '+d.get('type')+'\nTimeline: '+d.get('timeline')+'\n\n'+d.get('message');
    $('#aMsg').textContent='Opening your email app. If nothing opens, email hello@zohaibshah.dev directly.';
    location.href='mailto:hello@zohaibshah.dev?subject='+encodeURIComponent('Message: '+d.get('type'))+'&body='+encodeURIComponent(body); });
  $('#copy').addEventListener('click',function(){ var b=this; try{ navigator.clipboard.writeText('hello@zohaibshah.dev'); b.textContent='Copied'; }catch(x){ b.textContent='Copy it from the link'; } setTimeout(function(){ b.textContent='Copy email'; },1800); });
})();
</script>
</body>
</html>
