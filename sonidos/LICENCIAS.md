# Sonidos de la partida

Los 8 sonidos son **síntesis propia** hecha con `ffmpeg` (filtros `aevalsrc`, `aecho`, `loudnorm`...). No contienen
muestras ni material de terceros: no hay licencia ajena que cumplir ni atribución que dar, y se pueden usar
comercialmente.

| Archivo | Qué es |
|---|---|
| `dadoRueda.mp3` | dado rodando: ráfaga de golpecitos secos |
| `dadoCae.mp3` | el dado queda quieto: golpe y dos rebotes |
| `paso.mp3` | paso de ficha: «toc» corto de madera |
| `aCazuela.mp3` | frijolitos que caen en la cazuela de barro |
| `aJugador.mp3` | frijolitos que llegan al jugador |
| `reclamo.mp3` | campana de mano, dos golpes |
| `teToca.mp3` | dos notas ascendentes de marimba |
| `final.mp3` | fanfarria corta con platillo |

Se regeneran, desde `web/`, con `node guiones/sonidos.mjs` (necesita `ffmpeg` en el PATH). El guion es determinista
(misma salida cada vez) y deja mono, 44.1 kHz, mp3 a 64 kbps y volumen igualado a -21 LUFS con `loudnorm` en dos pasos.
Para cambiar un sonido por otro basta reemplazar el `.mp3` con el mismo nombre: el código no depende de cómo se hizo.

Creado el 2026-12-18.

## Música de fondo

Dos pistas descargadas de Pixabay el 2026-12-28 bajo la Pixabay Content License
(`https://pixabay.com/service/license-summary/`): uso gratuito y comercial, sin atribución obligatoria, con
modificaciones; no se pueden distribuir sueltas, sin trabajo propio encima.

| Archivo | Pista | Autor | Página |
|---|---|---|---|
| `../musica1.mp4` («Fiesta») | Band Felicidad - Uplifting Latin Mexican Music Loop | Sonican | `https://pixabay.com/music/folk-band-felicidad-uplifting-latin-mexican-music-loop-432662/` |
| `../musica2.mp4` («Cómica») | Comical-Style Mexican Event Song BGM | ArnCep | `https://pixabay.com/music/cartoons-comical-style-mexican-event-song-bgm-arncep-395416/` |

Van como pista de audio (AAC a 96 kbps, volumen igualado a -21 LUFS) de un vídeo de 64x64 igual a `quieto.mp4`: en la
tele por Cast la música suena en el mismo `<video>` que la mantiene despierta. Los originales están en
`_avance/Dadivoso-f1/musica/`.
