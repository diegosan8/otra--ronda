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

Son páginas sueltas, sin servidor propio ni compilación. Cada cambio en `main` se publica solo.
