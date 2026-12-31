<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Decibelios | Música emergente</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>

  <header>
    <a href="#" class="logo"><span>Decibelios</span></a>
    <nav>
      <a href="#novedades">Novedades</a>
      <a href="#artistas">Artistas</a>
      <a href="#playlist">Playlist</a>
      <a href="#newsletter">Newsletter</a>
    </nav>
  </header>

  <div class="hero">
    <h1>Decibelios</h1>
    <p>Descubre la música emergente que está sonando ahora. Voces nuevas, sonidos frescos.</p>
    <a href="#playlist" class="btn">Escuchar ahora</a>
  </div>

  <section id="novedades">
    <h2>Novedades</h2>
    <div class="grid">
      <article class="card">
        <div class="img"></div>
        <span class="etiqueta">Single</span>
        <h3>Título del lanzamiento</h3>
        <p>Breve descripción de la novedad musical.</p>
      </article>
      <article class="card">
        <div class="img"></div>
        <span class="etiqueta">Álbum</span>
        <h3>Título del lanzamiento</h3>
        <p>Breve descripción de la novedad musical.</p>
      </article>
      <article class="card">
        <div class="img"></div>
        <span class="etiqueta">Entrevista</span>
        <h3>Título del artículo</h3>
        <p>Breve descripción de la novedad musical.</p>
      </article>
    </div>
  </section>

  <section id="artistas">
    <h2>Artistas</h2>
    <div class="grid">
      <div class="card artista">
        <div class="avatar"></div>
        <h3>Nombre Artista</h3>
        <p>Indie · Ciudad</p>
      </div>
      <div class="card artista">
        <div class="avatar"></div>
        <h3>Nombre Artista</h3>
        <p>Pop · Ciudad</p>
      </div>
      <div class="card artista">
        <div class="avatar"></div>
        <h3>Nombre Artista</h3>
        <p>Rap · Ciudad</p>
      </div>
      <div class="card artista">
        <div class="avatar"></div>
        <h3>Nombre Artista</h3>
        <p>Electrónica · Ciudad</p>
      </div>
    </div>
  </section>

  <section id="playlist" class="playlist">
    <h2>Playlist</h2>
    <ul>
      <li><div><strong>Nombre de la canción</strong><br><small>Artista</small></div><span>3:24</span></li>
      <li><div><strong>Nombre de la canción</strong><br><small>Artista</small></div><span>2:58</span></li>
      <li><div><strong>Nombre de la canción</strong><br><small>Artista</small></div><span>3:41</span></li>
      <li><div><strong>Nombre de la canción</strong><br><small>Artista</small></div><span>4:02</span></li>
    </ul>
    <!-- Aquí puedes incrustar un iframe de Spotify o YouTube -->
  </section>

  <section id="newsletter">
    <h2>Newsletter</h2>
    <p>Recibe cada semana nuevos artistas y lanzamientos en tu correo.</p>
    <form action="#" method="post">
      <input type="email" placeholder="tucorreo@ejemplo.com" required>
      <button class="btn" type="submit">Suscribirme</button>
    </form>
  </section>

  <footer>© 2027 Decibelios · Hecho con ♪ para la música emergente</footer>

</body>
</html>
:root {
  --azul: #a9cdf0;
  --azul-claro: #e3f0fc;
  --azul-oscuro: #3f6a96;
  --amarillo: #fbe9a0;
  --amarillo-claro: #fff7d6;
  --texto: #2b3a4a;
  --radio: 18px;
}

* { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }

body {
  font-family: "Trebuchet MS", "Segoe UI", sans-serif;
  color: var(--texto);
  background: var(--azul-claro);
  line-height: 1.6;
}

a { color: inherit; text-decoration: none; }

/* Cabecera */
header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: var(--amarillo);
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 6%;
  border-bottom: 3px solid var(--azul);
}
.logo {
  font-size: 1.6rem;
  font-weight: 800;
  letter-spacing: 1px;
  color: var(--azul-oscuro);
}
.logo span {
  background: var(--azul);
  padding: 0 8px;
  border-radius: 10px;
}
nav a {
  margin-left: 20px;
  font-weight: 600;
  padding: 6px 12px;
  border-radius: 20px;
  transition: .2s;
}
nav a:hover { background: var(--azul); color: #fff; }

/* Portada */
.hero {
  text-align: center;
  padding: 90px 6% 80px;
  background: linear-gradient(135deg, var(--azul) 0%, var(--amarillo-claro) 100%);
}
.hero h1 {
  font-size: clamp(2.6rem, 8vw, 5rem);
  color: var(--azul-oscuro);
  letter-spacing: 2px;
}
.hero p {
  max-width: 560px;
  margin: 14px auto 28px;
  font-size: 1.1rem;
}

/* Botón */
.btn {
  display: inline-block;
  background: var(--amarillo);
  color: var(--texto);
  font-weight: 700;
  padding: 12px 28px;
  border-radius: 30px;
  border: 2px solid var(--azul-oscuro);
  transition: .2s;
  cursor: pointer;
  font-size: 1rem;
}
.btn:hover { transform: translateY(-3px); background: #fff3b8; }

/* Secciones */
section { padding: 70px 6%; }
section h2 {
  font-size: 2rem;
  color: var(--azul-oscuro);
  margin-bottom: 28px;
  display: inline-block;
  border-bottom: 6px solid var(--amarillo);
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 24px;
}
.card {
  background: #fff;
  border-radius: var(--radio);
  padding: 22px;
  box-shadow: 0 6px 16px rgba(63, 106, 150, .12);
  transition: .2s;
}
.card:hover { transform: translateY(-5px); }
.card .img {
  height: 140px;
  border-radius: 12px;
  background: var(--azul);
  margin-bottom: 14px;
}
.card:nth-child(even) .img { background: var(--amarillo); }
.etiqueta {
  display: inline-block;
  font-size: .75rem;
  font-weight: 700;
  background: var(--amarillo-claro);
  padding: 2px 10px;
  border-radius: 12px;
  margin-bottom: 6px;
}

/* Artistas */
#artistas { background: var(--amarillo-claro); }
.artista { text-align: center; }
.avatar {
  width: 110px;
  height: 110px;
  border-radius: 50%;
  background: var(--azul);
  margin: 0 auto 12px;
  border: 4px solid var(--amarillo);
}

/* Playlist */
.playlist ul { list-style: none; max-width: 700px; }
.playlist li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #fff;
  padding: 14px 20px;
  border-radius: 14px;
  margin-bottom: 12px;
  border-left: 8px solid var(--amarillo);
}
.playlist li:nth-child(even) { border-left-color: var(--azul); }
.playlist small { color: #6b7c8d; }

/* Newsletter */
#newsletter { background: var(--azul); text-align: center; }
#newsletter h2 { border-color: var(--amarillo); color: #fff; }
form {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  justify-content: center;
  margin-top: 10px;
}
input[type=email] {
  padding: 12px 20px;
  border-radius: 30px;
  border: none;
  min-width: 260px;
  font-size: 1rem;
}

/* Pie */
footer {
  text-align: center;
  padding: 24px;
  background: var(--amarillo);
  font-size: .9rem;
}

@media (max-width: 600px) {
  nav a { margin-left: 6px; padding: 4px 8px; font-size: .9rem; }
}
