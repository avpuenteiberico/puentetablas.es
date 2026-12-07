# puentetablas.es

Web de la AA.VV. Puente Ibérico (Puente Tablas, Jaén), publicada con GitHub Pages.

- `/halloween/` → Halloween 2026 · Hospital 1880 (web del evento + minijuego en `/halloween/juego/`)
- `/navidad/juego/` → Navidad 2026 · juego «Los elfos del Puente» (generado desde `juego_navidad.html`; la imagen `navidad/img/compartir.jpg` sale de `elfos.imagenEnlace()`)
- `/votar/` → atajo del QR del concurso de disfraces: redirige al formulario de Google (pegar el enlace en `FORMULARIO`); escrito a mano, no se genera
- `index.html` → portada: Navidad 2026 (programa, juego y cartel) y enlace a Halloween 2026. Se genera desde `inicio.html`
- `navidad/img/cartel.jpg` → recorte del cartel de `eventos/navidad_2026/publicidad/`
- `CNAME` → dominio personalizado `puentetablas.es`

Las páginas se generan desde `web/_fuentes/` con `python3 construir.py`; no editar a mano `halloween/index.html` ni `halloween/juego/index.html`.
