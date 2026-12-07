<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Proyecto Tótem</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#100d20;color:white;font-family:Arial;text-align:center}
main{max-width:700px;margin:auto;padding:25px}h1{color:#e85cff}button{border:0;border-radius:12px;padding:16px 22px;margin:8px;background:linear-gradient(90deg,#704cff,#e83cff);color:#fff;font-size:17px;font-weight:bold}video,canvas{width:100%;max-height:60vh;border-radius:18px;background:#000}.hide{display:none}.styles button{display:block;width:100%}#qr{width:190px;background:#fff;padding:10px;border-radius:10px}
</style>
</head>
<body>
<main>
<h1>PROYECTO TÓTEM</h1>
<p id="msg">Crea tu avatar en segundos</p>

<section id="inicio">
<button onclick="iniciar()">Comenzar experiencia</button>
</section>

<section id="cam" class="hide">
<video id="video" autoplay playsinline></video><br>
<button onclick="foto()">Tomar foto</button>
</section>

<section id="prev" class="hide">
<canvas id="lienzo"></canvas><br>
<button onclick="mostrar('cam')">Reintentar foto</button>
<button onclick="mostrar('estilos')">Continuar</button>
</section>

<section id="estilos" class="hide styles">
<h2>Elige tu estilo</h2>
<button onclick="filtro('anime')">Anime moderno</button>
<button onclick="filtro('comic')">Cómic urbano</button>
<button onclick="filtro('futuro')">Avatar futurista</button>
</section>

<section id="resultado" class="hide">
<h2>¡Tu avatar está listo!</h2>
<canvas id="final"></canvas>
<p>Escanea para descargar tu imagen</p>
<img id="qr"><br>
<button onclick="location.reload()">Crear otro avatar</button>
</section>
</main>

<script>
let video=document.querySelector('#video'),l=document.querySelector('#lienzo'),f=document.querySelector('#final'),ctx=l.getContext('2d');
function mostrar(id){document.querySelectorAll('section').forEach(x=>x.classList.add('hide'));document.querySelector('#'+id).classList.remove('hide')}
async function iniciar(){mostrar('cam');video.srcObject=await navigator.mediaDevices.getUserMedia({video:{facingMode:'user'},audio:false})}
function foto(){l.width=video.videoWidth;l.height=video.videoHeight;ctx.drawImage(video,0,0,l.width,l.height);video.srcObject.getTracks().forEach(t=>t.stop());mostrar('prev')}
function filtro(tipo){f.width=l.width;f.height=l.height;let c=f.getContext('2d');c.filter=tipo==='anime'?'saturate(1.8) contrast(1.2)':tipo==='comic'?'contrast(1.8) saturate(1.5)':'hue-rotate(35deg) saturate(1.7)';c.drawImage(l,0,0);let url=f.toDataURL('image/jpeg',.9);document.querySelector('#qr').src='https://api.qrserver.com/v1/create-qr-code/?size=220x220&data='+encodeURIComponent(url);mostrar('resultado')}
</script>
</body>
</html>
