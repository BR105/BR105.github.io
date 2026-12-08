# Traspaso — intros, hub y página de Flies Must Die (dic-7 2026)

## Carpetas
- Intro de Gecko Games: `H:\Documentos E\Github\BR105.github.io\_herramientas\intros.html` (videos en `video\`). `_herramientas` no se publica (Jekyll ignora `_`).
- Hub: `H:\Documentos E\Github\BR105.github.io` (index.html, sitemap.xml). **app-ads.txt nunca se borra.**
- Página del juego: `H:\Documentos E\Github\fliesmustdie-releases` → https://br105.github.io/fliesmustdie-releases/ (testers en `testers.html`).
- Arte original del juego: `D:\Dev\FliesMustDie\arte` — solo leer/copiar, no editar.

## Estado (todo subido: BR105 a28ffc4, fliesmustdie-releases 665f7c0)
- Intro Games (escena B, modo liso, 4,4 s): G del lettering + Kolker Brush. La imagen nítida entra detrás de las partículas (gecko: del centro a las puntas; fila: barrido por palabra). G finales separadas (`PASO_G = .92`). Filtro VHS: grano 0.17, líneas .38, fantasma 0.21, viñeta y parpadeo; sin banda de tracking; `?vhs=0` lo apaga.
- Videos: `intro-games.mp4` 1080p CRF17 (~23 MB por el grano), `intro-games-app.mp4` 1080p CRF24 (~8,4 MB), `intro-games-app-720.mp4` (~2,9 MB).
- Página del juego: visor (tráiler + 2 clips de jugabilidad) y dos mosaicos con imágenes cinemáticas y 4 capturas. Sin modelos: Bruno dirá cuáles poner cuando el juego esté listo.
- Hub: sección "Juegos" y columna en el pie con Flies Must Die.

## Pendiente / abierto
- Aprobación final del ruido VHS (último cambio: más grano y líneas, sin banda).
- El grano infla los videos; si pesan mucho para la app, bajar el grano.
- Audio de la intro Games (lo hace Bruno; los tiempos son de 4,4 s).
- El artefacto de claude.ai de las intros (https://claude.ai/artifact/6hYqC5ADwYnxRVdNQ6TcWt) sigue con la intro vieja.
- Las capturas reales del juego muestran al Zix anterior.
- La G de la intro viene de una fuente de Photoshop sin identificar (licencia sin confirmar).

## Cómo grabar la intro
Servidor: `node servir.js "H:\Documentos E\Github\BR105.github.io" 8733`; cada cuadro con Edge headless en `/_herramientas/intros.html?captura=B&t=<ms>` a 1920x1080, 30 fps, 132 cuadros; se juntan con el ffmpeg de Medal (`%LOCALAPPDATA%\Medal\recorder-*\ffmpeg7.exe`), x264 CRF 17, yuv420p, faststart. Versiones de app: CRF 24 a 1080p y a 720p.

## Reglas de Bruno
- Mostrar resumen/diff antes de commitear; push permitido. Publicar versiones (Play/release) se pregunta.
- Confirmar toda descarga extra (qué, peso, de dónde, para qué).
- "¿Cómo hago X?" = darle pasos, no hacerlo.
- No subir `sonidos/`, `.clave-privada`, `.clave-panel.txt`.
- Prototipos nunca como rutas públicas del sitio (van en `_herramientas`).
