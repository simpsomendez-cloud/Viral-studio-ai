
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#080d1c">
<title>VIRAL STUDIO AI</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080d1c;color:white;font-family:Arial,sans-serif}
header{background:#111d34;padding:24px}
h1{color:#35d8ff;font-size:26px;margin:0}
header p{color:#b5c4d8}
main{max-width:850px;margin:auto;padding:16px}
.card{background:#13223a;border:1px solid #304762;border-radius:14px;padding:18px;margin-bottom:16px}
h2{color:#42d9ff;font-size:19px}
label{display:block;margin:13px 0 7px}
input,select,textarea{width:100%;padding:13px;border-radius:8px;border:1px solid #405573;background:#091629;color:white;font-size:15px}
textarea{min-height:90px}
button{background:#087ed0;color:white;border:0;border-radius:8px;padding:13px;margin-top:12px;font-weight:bold;cursor:pointer}
.secondary{background:#304762}
.danger{background:#a83242}
.result{background:#091629;padding:14px;border-radius:9px;white-space:pre-wrap;line-height:1.6;overflow-wrap:anywhere}
.project{background:#091629;padding:12px;border-radius:8px;margin:10px 0}
footer{text-align:center;padding:25px;color:#849bb4}
</style>
</head>
<body>
<header>
<h1>🚀 VIRAL STUDIO AI</h1>
<p>Estudio profesional de producción audiovisual</p>
</header>
<main>

<section class="card">
<h2>🎬 CREAR PROYECTO</h2>
<label>Nombre del proyecto</label>
<input id="name" placeholder="Nombre del video">
<label>Tema del video</label>
<textarea id="topic" placeholder="Describe qué video quieres crear"></textarea>

<label>Formato</label>
<select id="format">
<option>YouTube largo 16:9</option>
<option>YouTube Shorts 9:16</option>
<option>TikTok 9:16</option>
<option>Instagram Reels 9:16</option>
</select>

<label>Duración</label>
<select id="duration">
<option>30 segundos</option>
<option>60 segundos</option>
<option>3 minutos</option>
<option>5 minutos</option>
<option>8 minutos</option>
<option>10 minutos</option>
<option>15 minutos</option>
<option>20 minutos</option>
</select>

<label>Calidad</label>
<select id="quality">
<option>1080p Full HD</option>
<option>2K</option>
<option>4K Ultra HD</option>
</select>

<label>Estilo cinematográfico</label>
<select id="style">
<option>Cinematográfico realista</option>
<option>Documental profesional</option>
<option>Educativo</option>
<option>Viral dinámico</option>
<option>Publicidad profesional</option>
</select>

<label>Narración</label>
<select id="voice">
<option>Masculina grave</option>
<option>Masculina natural</option>
<option>Femenina profesional</option>
<option>Sin narración</option>
</select>

<button onclick="generate()">GENERAR GUION</button>
</section>

<section class="card">
<h2>📝 GUION PROFESIONAL</h2>
<div id="result" class="result">Tu guion aparecerá aquí.</div>
<button onclick="copyScript()">COPIAR GUION</button>
<button class="secondary" onclick="downloadScript()">DESCARGAR GUION</button>
<button class="secondary" onclick="saveProject()">GUARDAR PROYECTO</button>
</section>

<section class="card">
<h2>✂️ CORTES DE VIDEO</h2>
<label>Duración de cada escena (segundos)</label>
<input id="cutTime" type="number" value="5" min="1">
<label>Cantidad de escenas</label>
<input id="cutCount" type="number" value="10" min="1" max="200">
<button onclick="makeCuts()">CREAR PLAN DE CORTES</button>
<div id="cuts" class="result">Aquí aparecerán los cortes.</div>
</section>

<section class="card">
<h2>📁 MIS PROYECTOS</h2>
<div id="projects">No tienes proyectos guardados.</div>
</section>

<section class="card">
<h2>⚙️ PRODUCCIÓN IA</h2>
<p>Panel preparado para integrar generadores de video, voz IA, música, efectos de sonido y edición.</p>
<p>La generación y exportación de videos requiere conectar servicios externos.</p>
</section>

</main>
<footer>VIRAL STUDIO AI · Tu creatividad sin límites</footer>

<script>
let currentScript="";

function generate(){
const topic=document.getElementById("topic").value.trim();
if(!topic){alert("Escribe el tema del video");return;}

const name=document.getElementById("name").value||topic;
const format=document.getElementById("format").value;
const duration=document.getElementById("duration").value;
const quality=document.getElementById("quality").value;
const style=document.getElementById("style").value;
const voice=document.getElementById("voice").value;

currentScript=
"VIRAL STUDIO AI\n\n"+
"PROYECTO: "+name+"\n"+
"TEMA: "+topic+"\n"+
"FORMATO: "+format+"\n"+
"DURACIÓN: "+duration+"\n"+
"CALIDAD OBJETIVO: "+quality+"\n"+
"ESTILO: "+style+"\n"+
"NARRACIÓN: "+voice+"\n\n"+
"1. GANCHO INICIAL\n"+
"Crear una apertura impactante que despierte curiosidad.\n\n"+
"2. INTRODUCCIÓN\n"+
"Presentar el tema y explicar lo que aprenderá el espectador.\n\n"+
"3. DESARROLLO\n"+
"Explicar "+topic+" paso a paso, con información comprobable y ejemplos.\n\n"+
"4. ESCENAS\n"+
"Crear escenas cinematográficas con primeros planos y movimientos de cámara.\n\n"+
"5. NARRACIÓN\n"+
"Voz en español latino neutro, natural y profesional.\n\n"+
"6. AUDIO\n"+
"Música ambiental, efectos sonoros y narración sincronizada.\n\n"+
"7. EDICIÓN\n"+
"Cortes limpios, transiciones profesionales y subtítulos legibles.\n\n"+
"8. FINAL\n"+
"Conclusión y llamada a suscribirse.\n\n"+
"9. PUBLICACIÓN\n"+
"Preparar título, descripción, etiquetas y miniatura.\n\n"+
"IMPORTANTE: Verificar todos los datos. Este es un guion inicial, no un video generado.";

document.getElementById("result").textContent=currentScript;
}

function copyScript(){
if(!currentScript){alert("Primero genera un guion");return;}
navigator.clipboard.writeText(currentScript)
.then(()=>alert("Copiado correctamente"))
.catch(()=>alert("Selecciona el texto y cópialo manualmente"));
}

function downloadScript(){
if(!currentScript){alert("Primero genera un guion");return;}
const blob=new Blob([currentScript],{type:"text/plain;charset=utf-8"});
const url=URL.createObjectURL(blob);
const a=document.createElement("a");
a.href=url;
a.download="viral-studio-guion.txt";
a.click();
URL.revokeObjectURL(url);
}

function makeCuts(){
const seconds=Math.max(1,Number(document.getElementById("cutTime").value));
const count=Math.min(200,Math.max(1,Number(document.getElementById("cutCount").value)));
let output="PLAN DE EDICIÓN\n\n";
for(let i=1;i<=count;i++){
output+="ESCENA "+i+": "+((i-1)*seconds)+"s a "+(i*seconds)+"s\n";
output+="Plano visual, narración y transición.\n\n";
}
document.getElementById("cuts").textContent=output;
}

function saveProject(){
if(!currentScript){alert("Primero genera un guion");return;}
let projects=JSON.parse(localStorage.getItem("viralProjects")||"[]");
projects.unshift({
id:Date.now(),
name:document.getElementById("name").value||"Nuevo proyecto",
script:currentScript
});
localStorage.setItem("viralProjects",JSON.stringify(projects));
showProjects();
alert("Proyecto guardado en este dispositivo");
}

function showProjects(){
let projects=JSON.parse(localStorage.getItem("viralProjects")||"[]");
let area=document.getElementById("projects");
area.innerHTML="";
if(!projects.length){
area.textContent="No tienes proyectos guardados.";
return;
}
projects.forEach(p=>{
let div=document.createElement("div");
div.className="project";
let title=document.createElement("strong");
title.textContent=p.name;
let open=document.createElement("button");
open.textContent="ABRIR";
open.onclick=()=>{
currentScript=p.script;
document.getElementById("result").textContent=p.script;
};
let del=document.createElement("button");
del.textContent="ELIMINAR";
del.className="danger";
del.onclick=()=>{
if(confirm("¿Eliminar proyecto?")){
localStorage.setItem("viralProjects",JSON.stringify(projects.filter(x=>x.id!==p.id)));
showProjects();
}
};
div.append(title,document.createElement("br"),open,del);
area.appendChild(div);
});
}
showProjects();
</script>
</body>
</html>
