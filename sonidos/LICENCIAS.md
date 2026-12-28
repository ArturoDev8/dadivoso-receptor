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
