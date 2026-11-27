index.html
<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#101827">
<title>Mentes Maestras</title>
<style>
:root{--bg:#0b1220;--panel:#121e30;--panel2:#192940;--line:#293b55;--text:#f3f6fb;--muted:#a9b8cc;--blue:#78baff;--gold:#f0c56b;--green:#70d6a5}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 80% -10%,#203a5d 0,transparent 35%),var(--bg);color:var(--text);font:15px/1.5 system-ui,-apple-system,Segoe UI,sans-serif}
button{font:inherit;cursor:pointer;border:0}.wrap{max-width:1100px;margin:auto;padding:22px}.top{display:flex;align-items:center;justify-content:space-between;gap:14px;margin-bottom:25px}.brand{display:flex;align-items:center;gap:12px;font-weight:850;letter-spacing:.08em}.logo{width:45px;height:45px;border-radius:14px;background:linear-gradient(145deg,#244b76,#17263c);display:grid;place-items:center;color:var(--blue);font-size:24px}.tag{font-size:11px;color:var(--green);border:1px solid #326b58;border-radius:99px;padding:5px 10px}
.hero{padding:30px;border:1px solid var(--line);border-radius:24px;background:linear-gradient(115deg,#1b304b,#142238 65%,#1d2c40);display:grid;grid-template-columns:1.4fr .6fr;gap:20px;align-items:center}.eyebrow{color:var(--blue);font-size:12px;font-weight:800;letter-spacing:.15em}.hero h1{font-size:clamp(32px,6vw,54px);line-height:1.05;margin:10px 0}.hero p{color:#c2d0e2;max-width:590px}.hero-art{font-size:105px;text-align:center;filter:drop-shadow(0 8px 20px #07101d)}
.btn{background:var(--blue);color:#071321;padding:11px 17px;border-radius:12px;font-weight:800}.btn.secondary{background:#263b56;color:var(--text);border:1px solid var(--line)}.btn:disabled{opacity:.45;cursor:not-allowed}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:18px 0 30px}.stat,.card,.content{background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:17px}.stat strong{display:block;font-size:23px}.stat span,.muted{color:var(--muted);font-size:13px}
.sectionhead{display:flex;justify-content:space-between;align-items:end;gap:10px;margin:28px 0 14px}.sectionhead h2{margin:0;font-size:23px}.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:13px}.card{transition:.2s}.card:hover{transform:translateY(-3px);border-color:#5c88b6}.emoji{font-size:34px}.card h3{margin:7px 0 3px}.card p{color:var(--muted);font-size:13px;min-height:40px}.card button{width:100%;margin-top:10px}
nav{display:flex;gap:8px;flex-wrap:wrap;margin:20px 0}.navbtn{padding:9px 14px;background:transparent;color:var(--muted);border:1px solid var(--line);border-radius:11px}.navbtn.active{background:#203957;color:white;border-color:#4c78a5}
.hidden{display:none!important}.content{margin-top:15px}.content h2{margin-top:0}.pill{display:inline-block;padding:4px 9px;border-radius:99px;background:#233b58;color:#a9d3ff;font-size:11px;font-weight:800}
.lesson{border-left:3px solid var(--blue);padding:10px 14px;background:#17273b;border-radius:0 12px 12px 0;margin:12px 0}.options{display:grid;gap:9px;margin:12px 0}.option{text-align:left;background:#1a2a40;border:1px solid var(--line);color:var(--text);padding:12px;border-radius:11px}.option.selected{border-color:var(--blue);background:#203c5d}.feedback{padding:12px;border-radius:12px;background:#1b3a35;color:#c9f4df;margin-top:12px}
footer{text-align:center;color:#7f91a9;font-size:12px;padding:30px 0 10px}
@media(max-width:700px){.wrap{padding:15px}.hero{grid-template-columns:1fr;padding:22px}.hero-art{display:none}.grid{grid-template-columns:repeat(2,1fr)}.stats{gap:8px}.stat{padding:12px}.stat strong{font-size:19px}}
@media(max-width:420px){.grid{grid-template-columns:1fr}.top{align-items:flex-start}}
</style>
</head>
<body>
<div class="wrap">
<header class="top">
 <div class="brand"><div class="logo">🧠</div><div>MENTES MAESTRAS<div class="muted">CENTRO DE APRENDIZAJE</div></div></div>
 <span class="tag">VERSIÓN DEMO 1.0</span>
</header>
<section class="hero">
 <div><div class="eyebrow">APRENDE · RAZONA · CRECE</div><h1>Entrena tu mente.<br><span style="color:var(--blue)">Amplía tu futuro.</span></h1>
 <p>Explora profesiones, desarrolla habilidades y aprende con clases, desafíos y simulaciones adaptadas a tu nivel.</p>
 <button class="btn" onclick="document.querySelector('#academias').scrollIntoView({behavior:'smooth'})">Explorar academias →</button></div>
 <div class="hero-art">⚖️ 🩺</div>
</section>
<section class="stats">
 <div class="stat"><strong id="count">0</strong><span>Lecciones completadas</span></div>
 <div class="stat"><strong id="points">0 XP</strong><span>Experiencia</span></div>
 <div class="stat"><strong id="courses">6</strong><span>Academias disponibles</span></div>
</section>
<nav>
 <button class="navbtn active" data-tab="academias">Academias</button>
 <button class="navbtn" data-tab="misiones">Misiones</button>
 <button class="navbtn" data-tab="progreso">Mi progreso</button>
</nav>
<main>
<section id="academias">
 <div class="sectionhead"><div><div class="eyebrow">ELIGE TU CAMINO</div><h2>Explora las academias</h2></div><span class="muted">6 áreas de aprendizaje</span></div>
 <div class="grid" id="careerGrid"></div>
</section>
<section id="misiones" class="hidden">
 <div class="sectionhead"><div><div class="eyebrow">PON A PRUEBA TU CRITERIO</div><h2>Misiones de entrenamiento</h2></div></div>
 <div class="content"><span class="pill">MISIÓN 01</span><h2>El objeto perdido</h2><p>En una escuela desaparece un teléfono. Una persona fue vista cerca de la mochila, pero no hay más información.</p><p><b>Tu objetivo:</b> identificar qué información falta antes de sacar conclusiones.</p><button class="btn" onclick="openAcademy('Juez')">Resolver en Academia de Juez</button></div>
 <div class="content"><span class="pill">MISIÓN 02</span><h2>Organiza una cocina segura</h2><p>Diseña una rutina que mantenga las manos, utensilios y superficies limpios antes de preparar alimentos.</p><button class="btn secondary" onclick="openAcademy('Cocinero')">Ir a Academia Culinaria</button></div>
</section>
<section id="progreso" class="hidden">
 <div class="sectionhead"><div><div class="eyebrow">TU CAMINO</div><h2>Mi progreso</h2></div></div>
 <div class="content"><h3 id="progressTitle">¡Tu aprendizaje comienza aquí!</h3><p class="muted">Completa lecciones y desafíos para ganar experiencia. El progreso se guarda en este navegador.</p><div style="height:10px;background:#26374d;border-radius:99px;overflow:hidden"><div id="bar" style="height:100%;width:0;background:var(--green)"></div></div><p id="progressText" class="muted">0 de 6 academias iniciadas</p></div>
</section>
<section id="course" class="hidden"></section>
</main>
<footer>MENTES MAESTRAS · Aprende para la vida · Demo educativa</footer>
</div>
<script>
const careers=[
{name:"Juez",emoji:"⚖️",desc:"Justicia, leyes, pruebas y razonamiento.",level:"Academia de Justicia",lesson:"Pensamiento imparcial",body:"Un juez escucha a las partes, examina las pruebas y aplica las leyes. No debe decidir por rumores, simpatías ni prejuicios.",example:"En una escuela desaparece un teléfono. Pedro vio a Lucas cerca de una mochila. Eso, por sí solo, no demuestra que Lucas tomó el teléfono.",challenge:"¿Qué debería hacer primero quien analiza el caso?",opts:["Acusar a Lucas inmediatamente","Escuchar las versiones y buscar información verificable","Decidir según quién parece más convincente"],answer:1,why:"Escuchar las distintas versiones y buscar información verificable evita sacar conclusiones apresuradas."},
{name:"Cocinero",emoji:"👨‍🍳",desc:"Técnicas, recetas e higiene alimentaria.",level:"Academia Culinaria",lesson:"La cocina segura",body:"La buena cocina combina organización, técnica e higiene. Antes de preparar alimentos hay que lavarse las manos, limpiar las superficies y evitar la contaminación cruzada.",example:"Vas a preparar verduras después de manipular alimentos crudos. Debes lavarte las manos y limpiar los utensilios y superficies antes de continuar.",challenge:"¿Qué práctica ayuda a evitar la contaminación cruzada?",opts:["Usar la misma tabla sin limpiarla","Separar utensilios y limpiar las superficies","Dejar alimentos sin refrigerar por horas"],answer:1,why:"Separar y limpiar utensilios y superficies ayuda a evitar que microorganismos pasen de un alimento a otro."},
{name:"Militar",emoji:"🎖️",desc:"Disciplina, liderazgo y trabajo en equipo.",level:"Academia de Liderazgo",lesson:"Liderazgo responsable",body:"El liderazgo profesional implica comunicar con claridad, mantener la calma, cuidar al equipo y actuar dentro de normas y responsabilidades.",example:"Un equipo tiene poco tiempo para completar una tarea. Su líder escucha al grupo, reparte funciones seguras y comprueba que todos entiendan el plan.",challenge:"¿Qué demuestra un liderazgo responsable?",opts:["Ignorar las preocupaciones del equipo","Comunicar, escuchar y coordinar","Dar órdenes sin explicar objetivos"],answer:1,why:"Un buen liderazgo combina comunicación, escucha, coordinación y responsabilidad."},
{name:"Guardaespaldas",emoji:"🛡️",desc:"Prevención, observación y protección responsable.",level:"Academia de Protección",lesson:"Prevención de riesgos",body:"La protección profesional prioriza la prevención, la observación del entorno, la comunicación y la búsqueda de ayuda adecuada. No se trata de provocar enfrentamientos.",example:"En un evento notas una salida bloqueada y mucha gente acumulada. Informas al personal responsable para que gestione el flujo de personas.",challenge:"¿Cuál es una respuesta preventiva adecuada?",opts:["Crear una confrontación","Avisar al personal responsable y buscar una ruta segura","Ignorar el riesgo"],answer:1,why:"Comunicar el riesgo y recurrir al personal responsable ayuda a prevenir accidentes."},
{name:"Profesor",emoji:"📚",desc:"Enseñanza, comunicación y pensamiento crítico.",level:"Academia de Educación",lesson:"Explicar para enseñar",body:"Enseñar no es solo hablar: es conocer al estudiante, explicar con claridad, comprobar la comprensión y adaptar los ejemplos.",example:"Si un estudiante no entiende una fracción, el profesor puede usar una pizza dividida en partes iguales como ejemplo visual.",challenge:"¿Qué conviene hacer si alguien no comprende una explicación?",opts:["Repetir exactamente lo mismo más fuerte","Probar otro ejemplo y comprobar si lo entiende","Decirle que no estudió"],answer:1,why:"Cambiar el ejemplo y comprobar la comprensión permite adaptar la enseñanza."},
{name:"Médico",emoji:"🩺",desc:"Anatomía, prevención y conocimientos de salud.",level:"Academia de Medicina",lesson:"Cuidar la salud con criterio",body:"La medicina estudia el cuerpo y la salud. Los profesionales evalúan información, explican opciones y reconocen cuándo se necesita atención médica.",example:"Una persona se siente mal durante una actividad. Lo responsable es avisar a un adulto o profesional de salud y seguir sus indicaciones.",challenge:"¿Qué debe hacerse ante un problema de salud preocupante?",opts:["Confiar en un diagnóstico de internet","Buscar evaluación de un profesional de salud","Tomar medicamentos al azar"],answer:1,why:"Un profesional cualificado puede evaluar la situación y recomendar la atención apropiada."}
];
let state=JSON.parse(localStorage.getItem('mm-progress')||'{"done":[],"xp":0,"started":[]}');
function save(){localStorage.setItem('mm-progress',JSON.stringify(state));updateStats()}
function updateStats(){document.getElementById('count').textContent=state.done.length;document.getElementById('points').textContent=state.xp+' XP';document.getElementById('progressText').textContent=state.started.length+' de 6 academias iniciadas';document.getElementById('bar').style.width=(state.started.length/6*100)+'%';document.getElementById('progressTitle').textContent=state.done.length?'¡Buen trabajo! Sigue aprendiendo.':'¡Tu aprendizaje comienza aquí!'}
function renderCards(){document.getElementById('careerGrid').innerHTML=careers.map(c=>`<article class="card"><div class="emoji">${c.emoji}</div><h3>${c.name}</h3><p>${c.desc}</p><span class="muted">${c.level}</span><button class="btn secondary" onclick="openAcademy('${c.name}')">Entrar a la academia →</button></article>`).join('')}
function openAcademy(name){let c=careers.find(x=>x.name===name);if(!state.started.includes(name)){state.started.push(name);save()}document.querySelectorAll('main>section').forEach(s=>s.classList.add('hidden'));let el=document.getElementById('course');el.classList.remove('hidden');el.innerHTML=`<div class="content"><button class="navbtn" onclick="back()">← Volver</button><p><span class="pill">NIVEL PRINCIPIANTE</span></p><div class="emoji">${c.emoji}</div><div class="eyebrow">${c.level}</div><h2>${c.name}: ${c.lesson}</h2><h3>1. Explicación</h3><p>${c.body}</p><div class="lesson"><b>2. Ejemplo práctico</b><p>${c.example}</p></div><h3>3. Desafío</h3><p>${c.challenge}</p><div class="options">${c.opts.map((o,i)=>`<button class="option" onclick="answer('${c.name}',${i},this)">${o}</button>`).join('')}</div><div id="feedback"></div><div class="muted">Contenido introductorio. Para decisiones reales, consulta siempre a profesionales cualificados.</div></div>`;window.currentCareer=name;window.currentAnswered=false}
function answer(name,n,btn){if(window.currentAnswered)return;let c=careers.find(x=>x.name===name),f=document.getElementById('feedback');document.querySelectorAll('.option').forEach(b=>b.disabled=true);if(n===c.answer){f.className='feedback';f.innerHTML='✓ ¡Correcto! '+c.why;if(!state.done.includes(name)){state.done.push(name);state.xp+=100;save()}window.currentAnswered=true}else{f.className='feedback';f.style.background='#453522';f.style.color='#ffe1a6';f.textContent='Todavía no. '+c.why+' Puedes volver a intentarlo.';document.querySelectorAll('.option').forEach((b,i)=>{if(i!==n)b.disabled=false});}}
function back(){document.getElementById('course').classList.add('hidden');document.getElementById('academias').classList.remove('hidden');document.querySelectorAll('.navbtn').forEach(b=>b.classList.toggle('active',b.dataset.tab==='academias'))}
function openTab(tab){document.querySelectorAll('main>section').forEach(s=>s.classList.add('hidden'));document.getElementById(tab).classList.remove('hidden');document.querySelectorAll('.navbtn').forEach(b=>b.classList.toggle('active',b.dataset.tab===tab))}
document.querySelectorAll('.navbtn').forEach(b=>b.addEventListener('click',()=>openTab(b.dataset.tab)));
renderCards();updateStats();
</script>
</body>
</html>
