# Otra ronda

Juegos para jugar con amigos: https://otraronda.vercel.app

- `sala.html`: **¿Qué edad tengo?**, **¿Cuánta plata tengo?**, **¿Quién soy?** y **El impostor** Salas por link, cada uno con su celular. Se sincronizan por relays MQTT públicos, con mensajes cifrados; la clave sale del link.
- `personajes.js`: los personajes de ¿Quién soy?, por categoría.
- `palabras.js`: las palabras de El impostor y Dígalo con mímica, por categoría.
- `mimica.html`: **Dígalo con mímica**, por equipos y con un solo celular.
- `qr.js`: genera el QR de la sala ([qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), licencia MIT).
- `cancion.html`: **¿Qué canción es?** Un solo celular, el del DJ. Reproduce listas públicas con el reproductor oficial de YouTube. No guarda música.
- `truco.html` y `generala.html`: **anotadores** para un solo celular. Todo queda guardado en ese teléfono.

- `privacidad.html`: privacidad y condiciones. Si cambia lo que se mide o se guarda, hay que actualizarla.

Para los buscadores:

- `impostor.html`, `quien-soy.html`, `que-edad-tengo.html` y `cuanta-plata-tengo.html`: reglas de cada juego de sala. `juegos-para-juntadas.html` y `juegos-para-previas.html`: guías para elegir. Comparten `guia.css`.
- `robots.txt`, `sitemap.xml` y `llms.txt`: si se suma o se saca una página, hay que actualizar los dos últimos.
- El `.txt` de 32 caracteres es la clave de IndexNow, para avisarle a Bing que hay cambios.
- `sala.html` queda afuera de los buscadores a propósito (`noindex`).
- Si cambian las reglas, las categorías o los tiempos de un juego, hay que corregir también su explicación y los datos `ld+json` de esa página.

Son páginas sueltas, sin servidor propio ni compilación. Cada cambio en `main` se publica solo. Lo publica Vercel, desde la cuenta de Diego; `vercel.json` hace que también anden las direcciones sin `.html`.
