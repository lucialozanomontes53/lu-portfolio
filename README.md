# Lu · Portfolio

Portfolio interactivo de Lucía Lozano: un escritorio con ventanas que se abren, se mueven y se cierran.

- **Proyectos**: Steady, mi app de finanzas personales (Angular + TypeScript), funcionando dentro de su propia ventana.
- **Vídeos**: gym, montaña y motos.
- **Sobre mí** y **Mensajes** para contacto.

Es una web estática: `index.html` en la raíz y la build de Steady en `steady/`. Se despliega en Vercel sin paso de build.

## Añadir vídeos

1. Copia el archivo a `videos/` (MP4 en H.264, horizontal).
2. En `index.html`, busca `const cats` y pon la ruta en `src`, por ejemplo `{title: 'Pierna', src: 'videos/gym-1.mp4'}`.
