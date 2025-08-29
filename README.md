# Invitaci-n-carla-y-Roberto
Boda
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Invitación Carla & Roberto</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      font-family: 'Arial', sans-serif;
      text-align: center;
      background: #fdfdfd;
      color: #333;
      margin: 0;
      padding: 0;
    }
    header {
      padding: 20px;
      background: #fff;
    }
    h1 {
      font-size: 2.5em;
      margin: 10px 0;
    }
    .countdown {
      font-size: 1.5em;
      margin: 20px 0;
      font-weight: bold;
    }
    .section {
      padding: 25px;
      border-bottom: 1px solid #ddd;
    }
    .btn {
      display: inline-block;
      margin: 10px;
      padding: 12px 18px;
      border-radius: 12px;
      background: #333;
      color: #fff;
      text-decoration: none;
      font-size: 1em;
      transition: 0.3s;
    }
    .btn:hover {
      background: #666;
    }
    img {
      max-width: 90%;
      border-radius: 20px;
      margin: 15px 0;
    }
    footer {
      padding: 20px;
      font-size: 0.9em;
      background: #fafafa;
    }
  </style>
</head>
<body>

<!-- Música -->
<audio autoplay loop>
  <source src="https://your-audio-link.com/mi-amor-dreadmari.mp3" type="audio/mpeg">
</audio>

<header>
  <h1>Carla & Roberto</h1>
  <p>25 de abril de 2026</p>
</header>

<!-- Cuenta regresiva -->
<div class="countdown" id="countdown"></div>

<!-- Frase -->
<div class="section">
  <p><i>Este día es especial para nosotros, por lo que te pedimos nos acompañes al inicio de esta gran historia y nueva familia.</i></p>
  <p><i>Eres parte importante para nosotros y queremos que compartas todos tus recuerdos subiendo las fotos que tomes a nuestro álbum.</i></p>
</div>

<!-- Fotos personales -->
<div class="section">
  <h2>Nuestros momentos</h2>
  <img src="foto1.jpg" alt="Foto 1">
  <img src="foto2.jpg" alt="Foto 2">
</div>

<!-- Ceremonia -->
<div class="section">
  <h2>Ceremonia Religiosa</h2>
  <p>Parroquia de la Sagrada Familia - 17:30 hrs</p>
  <p>Puebla 144, Roma Nte., Cuauhtémoc, CDMX</p>
  <a class="btn" href="https://maps.google.com/?q=Parroquia+de+la+Sagrada+Familia+Puebla+144+Roma+CDMX" target="_blank">Ver en Maps</a>
</div>

<!-- Recepción -->
<div class="section">
  <h2>Recepción</h2>
  <p>Salón Royal Rizzo Lindavista - 20:00 hrs</p>
  <p>Av. Insurgentes Nte. 1970, Lindavista, CDMX</p>
  <a class="btn" href="https://maps.google.com/?q=Royal+Rizzo+Lindavista+Insurgentes+1970+CDMX" target="_blank">Ver en Maps</a>
</div>

<!-- Familia -->
<div class="section">
  <h2>Nuestra Familia</h2>
  <p><b>Padrinos de lazo:</b> Erika Valeriano y Osbaldo Garcilazo</p>
  <p><b>Padres de la novia:</b> María de Lourdes González & Miguel Ángel González</p>
  <p><b>Padres del novio:</b> Leonor Galván & Martín Cruz</p>
</div>

<!-- Confirmación -->
<div class="section">
  <h2>Confirma tu asistencia</h2>
  <a class="btn" href="https://wa.me/525572278843?text=Confirmo%20mi%20asistencia%20a%20la%20boda%20de%20Carla%20y%20Roberto" target="_blank">Confirmar (Carla)</a>
  <a class="btn" href="https://wa.me/525529641881?text=Confirmo%20mi%20asistencia%20a%20la%20boda%20de%20Carla%20y%20Roberto" target="_blank">Confirmar (Roberto)</a>
</div>

<!-- QR -->
<div class="section">
  <h2>Álbum de Recuerdos</h2>
  <p>Escanea el código QR para subir tus fotos</p>
  <img src="qr.png" alt="QR Álbum">
</div>

<footer>
  <p>Código de vestimenta: <b>Etiqueta</b></p>
</footer>

<!-- Script cuenta regresiva -->
<script>
  const targetDate = new Date("2026-04-25T17:30:00").getTime();
  const countdown = document.getElementById("countdown");

  setInterval(() => {
    const now = new Date().getTime();
    const diff = targetDate - now;

    const days = Math.floor(diff / (1000 * 60 * 60 * 24));
    const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
    const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
    const seconds = Math.floor((diff % (1000 * 60)) / 1000);

    countdown.innerHTML = `${days}d ${hours}h ${minutes}m ${seconds}s`;
  }, 1000);
</script>

</body>
</html>
