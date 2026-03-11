<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Darck Nova Elite</title>

<style>

/* ===================== */
/* Estilos generales */
/* ===================== */
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Segoe UI, sans-serif;
}

body{
color:white;
background:#020617;
overflow-x:hidden;
}

/* 🌌 Fondo de estrellas */
.stars{
position:fixed;
width:100%;
height:100%;
background:url("https://www.transparenttextures.com/patterns/stardust.png");
z-index:-1;
animation:starsMove 120s linear infinite;
}

@keyframes starsMove{
from{background-position:0 0;}
to{background-position:2000px 2000px;}
}

/* ===================== */
/* Header y navegación */
/* ===================== */
header{
text-align:center;
padding:30px;
background:rgba(0,0,0,0.4);
backdrop-filter:blur(10px);
}

header h1{
font-size:42px;
color:#facc15;
}

nav{
margin-top:15px;
}

nav a{
color:white;
margin:0 15px;
text-decoration:none;
font-weight:bold;
transition:0.3s;
}

nav a:hover{
color:#38bdf8;
}

/* ===================== */
/* Secciones y botones */
/* ===================== */
.hero{
text-align:center;
padding:120px 20px;
}

.hero h2{
font-size:40px;
margin-bottom:20px;
}

.hero p{
max-width:700px;
margin:auto;
font-size:18px;
opacity:0.9;
}

.button{
display:inline-block;
margin-top:35px;
padding:15px 40px;
background:#22c55e;
color:white;
border-radius:12px;
text-decoration:none;
font-size:18px;
transition:0.3s;
}

.button:hover{
background:#16a34a;
transform:scale(1.05);
}

section{
padding:80px 20px;
max-width:1000px;
margin:auto;
}

h2{
text-align:center;
margin-bottom:40px;
font-size:32px;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:25px;
}

.card{
background:rgba(30,41,59,0.8);
padding:25px;
border-radius:12px;
text-align:center;
transition:0.3s;
}

.card:hover{
transform:translateY(-5px);
}

footer{
text-align:center;
padding:40px;
background:#020617;
margin-top:60px;
}

/* ============================= */
/* 📜 Pergaminos de la Biblioteca */
/* ============================= */
.pergamino{
background-image:url("https://www.transparenttextures.com/patterns/aged-paper.png");
background-color:#f3e6c8;
color:#3b2f1b;
border:4px solid #c8a96b;
border-radius:12px;
margin:30px 0;
overflow:hidden;
cursor:pointer;
box-shadow:0 15px 40px rgba(0,0,0,0.7);
transition:transform 0.4s;
}

.pergamino:hover{
transform:scale(1.02);
}

.pergamino-titulo{
padding:18px;
font-weight:bold;
font-size:18px;
text-align:center;
background:rgba(200,169,107,0.4);
}

.pergamino-contenido{
max-height:0;
overflow:hidden;
padding:0 25px;
transition:max-height 1s ease,padding 0.8s ease;
line-height:1.7;
}

.pergamino.activo .pergamino-contenido{
max-height:3000px;
padding:25px;
}

/* efecto de extremos de pergamino */
.pergamino::before,
.pergamino::after{
content:"";
display:block;
height:12px;
background:#c8a96b;
box-shadow:inset 0 0 6px rgba(0,0,0,0.6);
}

</style>
</head>
<body>

<div class="stars"></div>

<header>
<h1>👑 Darck Nova Elite</h1>
<nav>
<a href="#historia">Historia</a>
<a href="#rangos">Rangos</a>
<a href="#territorios">Territorios</a>
<a href="#reglas">Reglas</a>
<a href="#unirse">Unirse</a>
<a href="#biblioteca">Biblioteca</a>
</nav>
</header>

<section class="hero">
<h2>El Reino Digital de la Estrategia</h2>
<p>
Darck Nova Elite es una comunidad creada para reunir a personas que buscan
desafíos, convivencia y crecimiento dentro de un reino digital único.
Participa en eventos, debates y retos mientras formas parte de la élite.
</p>
<a class="button" href="https://chat.whatsapp.com/ELzul684VLqA4zrK3rcLCR?mode=gi_t" target="_blank">
⚔ Entrar al Reino
</a>
</section>

<section id="historia">
<h2>📜 Historia del Reino</h2>
<p>
Darck Nova Elite nació con el objetivo de crear un espacio diferente dentro
del mundo digital. Un lugar donde la inteligencia, la estrategia y el respeto
fueran la base de una comunidad fuerte.
</p>
<p>
Con el paso del tiempo el reino creció, formando territorios como la Arena
Nova, el Bosque de las Luces Antiguas y el Consejo Astral. Cada miembro
que llega aporta una nueva historia al reino.
</p>
</section>

<section id="rangos">
<h2>⚔ Rangos del Reino</h2>
<div class="cards">
<div class="card"><h3>👑 Rey</h3><p>Fundadores y máxima autoridad del reino (los creadores del reino).</p></div>
<div class="card"><h3>🌌 Consejo Astral</h3><p>Administradores que mantienen el orden, ayudando a los creadores a mantener el control.</p></div>
<div class="card"><h3>⚔ Guardia Nova</h3><p>Soldados que protegen a los ciudadanos y a los demás del reino al igual que así mismos.</p></div>
<div class="card"><h3>✨ Hijos del Hechizo Antiguo</h3><p>Aquellos poseedores de magia antigua jamás traducida por los nuevos hechiceros.</p></div>
<div class="card"><h3>🌑 Habitantes</h3><p>Todos los integrantes del reino.</p></div>
</div>
</section>

<section id="territorios">
<h2>🗺 Territorios del Reino</h2>
<div class="cards">
<div class="card"><h3>👑 Salón Central "Plaza del Reino"</h3><p>Chat principal del reino donde los integrantes podrán rolear libremente.</p></div>
<div class="card"><h3>🌿Salón de conversaciones</h3><p>Para todos los integrantes del reino para hablar fuera de rol y socializar.</p></div>
<div class="card"><h3>⚔ Arena Nova</h3><p>Desafíos y competencias para todos los integrantes del reino.</p></div>
<div class="card"><h3>🌲 Bosque del Antiguo Imperio</h3><p>Exploración de ruinas antiguas y misteriosas.</p></div>
<div class="card"><h3>✨ Cueva de las Estrellas</h3><p>Exploraciones para recolectar minerales, objetos y secretos.</p></div>
<div class="card"><h3>🌌 Presentaciones</h3><p>Ingreso de nuevos miembros y presentación de fichas.</p></div>
<div class="card"><h3>📜 Sala del Juramento</h3><p>Registro de personajes.</p></div>
<div class="card"><h3>📜 Tablón de Misiones</h3><p>Punto de partida de aventuras y misiones del reino.</p></div>
</div>
</section>

<section id="reglas">
<h2>📜 Reglas del Reino</h2>
<p>• Respeto entre todos los miembros.</p>
<p>• No spam ni publicidad.</p>
<p>• Mantener el orden en los grupos.</p>
<p>• Seguir indicaciones del Consejo Astral.</p>
<p>• Justificar inactividad para no ser eliminado.</p>
<p>• Buscar ayuda de administradores si hay problemas de integración.</p>
<p>• Todos tenemos vida fuera de la pantalla.</p>
</section>

<section id="unirse">
<h2>🌌 Únete al Reino</h2>
<p style="text-align:center;">Si deseas formar parte de Darck Nova Elite y comenzar tu historia dentro del
reino, entra mediante el portal oficial.</p>
<div style="text-align:center;">
<a class="button" href="https://chat.whatsapp.com/ELzul684VLqA4zrK3rcLCR?mode=gi_t" target="_blank">Entrar a Darck Nova Elite</a>
</div>
</section>

<section id="biblioteca">
<h2>📚 Gran Biblioteca del Reino</h2>
<p style="text-align:center;max-width:800px;margin:auto;margin-bottom:40px;">
Aquí se guardan los registros más antiguos del reino, las historias olvidadas y las leyendas que dieron origen a Darck Nova Elite.
</p>

<div class="pergamino" onclick="abrirPergamino(this)">
<div class="pergamino-titulo">⚔ La Guerra Antigua del Reino</div>
<div class="pergamino-contenido">
<p>Mucho antes de que el nombre Darck Nova Elite fuera conocido por los habitantes actuales, estas tierras fueron escenario de una guerra devastadora. Un antiguo imperio intentó controlar la energía de la Nova Oscura. Sus experimentos provocaron caos, criaturas extrañas y finalmente la destrucción del imperio.</p>
<p>En aquella época existía un imperio poderoso que dominaba estas regiones. Sus ciudades eran enormes, sus torres alcanzaban los cielos y sus sabios estudiaban las energías más antiguas del universo. Durante años aquel imperio prosperó, creyendo que su conocimiento lo convertiría en una civilización eterna.</p>
<p>Sin embargo, todo cambió cuando los astrónomos del imperio descubrieron un fenómeno celestial que jamás habían visto: una estrella oscura que apareció repentinamente en el firmamento.</p> 
<p<Aquella estrella emitía una energía desconocida, una energía que parecía alterar el equilibrio del mundo.
Los sabios comenzaron a llamarla la Nova Oscura. Algunos aconsejaban estudiar aquel poder con precaución, otros vieron en la Nova una oportunidad para alcanzar un poder absoluto.Fue entonces cuando un grupo
de hechiceros y estrategas del imperio comenzó a investigar
formas de controlar la energía que emanaba del cielo.</p>
<p>
Lo que empezó como un experimento pronto se convirtió
en una ambición peligrosa. Aquellos hechiceros intentaron
extraer el poder de la Nova para crear armas, dominar
territorios y someter a quienes se opusieran a ellos.
</p>
<p>
Sus experimentos alteraron el equilibrio del imperio.
Extrañas criaturas comenzaron a aparecer en los bosques,
las montañas se volvieron inestables y la energía que
fluía por la tierra comenzó a corromperse lentamente.
</p>
<p>
Los habitantes del imperio se dividieron. Algunos
apoyaban el uso de aquel poder, creyendo que su nación
se volvería invencible. Otros se opusieron firmemente,
advirtiendo que estaban jugando con fuerzas que no
comprendían completamente.
</p>
<p>
La tensión finalmente estalló cuando un grupo de
guardianes y sabios decidió rebelarse contra aquellos
que intentaban controlar la Nova Oscura.
</p>
<p>Comenzó la guerra que más tarde sería conocida como la Guerra Antigua del Reino. Batallas se extendieron durante años, ciudades destruidas, templos reducidos a ruinas, y surgieron guerreros legendarios y hechiceros capaces de controlar energías olvidadas. Un ritual fallido de los hechiceros oscuros provocó la catástrofe final, destruyendo gran parte del imperio. La naturaleza reclamó las tierras, formándose el Bosque del Antiguo Imperio.</p>
</div>
</div>

<div class="pergamino" onclick="abrirPergamino(this)">
<div class="pergamino-titulo">🌌 El Origen de Darck Nova Elite</div>
<div class="pergamino-contenido">
<p>Muchos años después de la caída del antiguo imperio, las tierras que habían sido devastadas por la guerra quedaron en silencio durante generaciones.</p> 
<p>Las ruinas permanecían ocultas entre los árboles y las historias de la guerra se transformaron en leyendas y muy pocos se atrevian a acercarse a aquel territorio olvidado.</p> 
<p>Sin embargo, la Nova Oscura seguía presente en el cielo.Su brillo oscuro continuaba observando el mundo
como si esperara el momento adecuado para volver
a influir en el destino de esas tierras.</p>
<p>Con el paso del tiempo comenzaron a llegar viajeros, aventureros, sabios, exploradores y demás atraídos por los rumores sobre las antiguas ruinas y la misteriosa energía que aún permanecía en la región. Algunos buscaban conocimiento perdido, otros simplemente deseaban comenzar una nueva vida lejos de los conflictos del resto del mundo. Todos se reunieron en el lugar donde siglos atrás había caído el imperio.</p>
<p>Fue entonces cuando comenzó a surgir una nueva comunidad que aprendería de los errores del pasado y que buscaría construir algo diferente a todo lo que había existido antes.</p> 
<p>Con el tiempo, el asentamiento creció, sus habitantes formaron alianzas, crearon nuevas estructuras y dieron nombre a su nuevo hogar: <strong>Darck Nova Elite</strong>. Un reino que se levantaría sobre las cenizas del pasado, decidido a escribir una historia completamente nueva bajo la mirada eterna de la Nova Oscura.</p>
</div>
</div>

<div class="pergamino" onclick="abrirPergamino(this)">
<div class="pergamino-titulo">👑 Los Fundadores Misteriosos</div>
<div class="pergamino-contenido">
<p>Aunque muchos conocen el nombre de Darck Nova Elite, pocos conocen la identidad de quienes dieron forma al reino en sus primeros días.</p> 
<p>Las antiguas historias hablan de un pequeño grupo de figuras desconocidas que apareció cuando los primeros asentamientos comenzaban a formarse. Nadie sabía de dónde venían ni su verdadero propósito.</p>
<p>Algunos afirmaban que eran viajeros que habían recorrido innumerables tierras, otros creían que eran sabios que estudiaban la energía de la Nova desde mucho antes que el resto del mundo. Poseían una visión clara del futuro del reino.</p>
<p>Organizaron a los primeros habitantes, establecieron las bases de la comunidad y propusieron la creación del Consejo Astral y la Guardia Nova. Nunca buscaron reconocimiento ni poder absoluto. Trabajaron en las sombras, guiando el crecimiento del reino mientras permitían que sus habitantes escribieran su propia historia.</p>
<p>Con el paso del tiempo, aquellos misteriosos líderes desaparecieron de la misma mamera en que aparecieron sin dejar rastro. Algunos creen que simplemente abandonaron el reino cuando su misión termino, otros creen que aún observan desde las sombras, esperando el momento en que Darck Nova Elite vuelva a necesitar su guía. Sus nombres se perdieron, pero su legado sigue presente en cada rincón del reino.</p>
</div>
</div>

</section>

<footer>
<p>© 2026 Darck Nova Elite — Reino Digital</p>
</footer>

<script>
function abrirPergamino(pergamino){
const abiertos=document.querySelectorAll(".pergamino.activo");
abiertos.forEach(p=>{
if(p!==pergamino){ p.classList.remove("activo"); }
});
pergamino.classList.toggle("activo");
}
</script>

</body>
</html>
