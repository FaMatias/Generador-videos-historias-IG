# Generador de Efectos de Texto para Videos

Herramienta que armé para poner texto animado sobre un video, pensado para historias de Instagram, sin instalar ningún editor.

**Probalo acá:** https://famatias.github.io/Generador-videos-historias-IG/

## Cómo se usa

1. Cargás un video desde tu dispositivo.
2. Escribís tu mensaje y elegís fuente (hay diez, de Inter a Pacifico y Bebas Neue), color y efecto de animación: fade in, deslizar hacia arriba, glitch, rebote, giro, pulso, vibración, escáner, zoom, onda o giro y zoom.
3. Tocás «Reproducir» para ver cómo queda sobre el video.
4. Con «Exportar Video» descargás el resultado.

Todo pasa en tu navegador: el video no se sube a ningún servidor.

## Detalles técnicos

Un solo `index.html` con Tailwind y Google Fonts por CDN. El texto se dibuja en un canvas encima del video y la exportación graba ese canvas con `MediaRecorder`, así que el archivo que baja es un **WebM** (`video_animado.webm`), sin la pista de audio original. Instagram no siempre acepta WebM de una: si te lo rechaza, hay que convertirlo a MP4 antes de subirlo. Lo dejo anotado porque es la limitación real de la herramienta.

## Estado

Funciona para lo que lo hice: videos cortos con texto animado, rápido y sin cuentas. La exportación a MP4 directo queda pendiente, porque en el navegador no sale gratis.
