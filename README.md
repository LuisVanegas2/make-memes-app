# make-memes-app

Aplicación web multijugador para crear y votar memes en tiempo real con amigos, desplegable en **Vercel**.

## Stack propuesto

- **Next.js + TypeScript + Tailwind CSS** — Interfaz y API en un solo proyecto desplegado en Vercel.
- **Supabase** — Base de datos PostgreSQL, almacenamiento de imágenes y sincronización en tiempo real.
- **Acceso rápido sin cuentas al inicio** — Entrada con apodo + código de sala mediante sesión anónima.

> Se elige Supabase Realtime sobre WebSockets propios en Vercel para evitar sincronizar conexiones distribuidas entre distintas instancias serverless (por ejemplo, con Redis).

## Flujo del juego

```text
Lobby → Escribir (60 s) → Votar meme por meme (15 s) → Resultados → Siguiente ronda → Podio
```

### Modelo de datos (tablas)

- `rooms` — Salas, código de unión, fase actual y `phase_ends_at`.
- `players` — Jugadores por sala (sesión anónima, apodo, puntaje).
- `packs` — Colecciones de plantillas (públicas o privadas).
- `templates` — Imágenes base de memes asociadas a un pack.
- `rounds` — Rondas de cada partida.
- `submissions` — Memes enviados por cada jugador en la ronda (texto y posición como datos).
- `votes` — Votos anónimos por submission.

## Principios de arquitectura

1. **El servidor manda:** Fases, votos y puntos se validan siempre en el servidor, nunca en el navegador.
2. **Temporizador basado en fecha:** Se guarda `phase_ends_at` y cada dispositivo calcula el tiempo restante. Al vencer, cualquier cliente puede solicitar avanzar y el servidor realiza la transición una sola vez.
3. **Reconexión:** Si alguien bloquea el celular o recarga la página, regresa a la misma sala conservando sus puntos.
4. **Texto como datos:** El texto y su posición sobre la imagen se guardan como datos estructurados; el PNG final solo se renderiza al descargar.
5. **Votación justa:** Votos anónimos y validación para impedir votar por uno mismo.
6. **Imágenes livianas:** Conversión a WebP (~100 KB) al subir plantillas.

## Límites de referencia (plan gratuito de Supabase)

- **Realtime:** 200 conexiones simultáneas y 100 mensajes por segundo.
- **Storage y transferencia:** 1 GB de archivos (~10.000 imágenes de 100 KB) y 5 GB de transferencia + 5 GB en caché.
- **Inactividad:** El proyecto se pausa tras una semana sin uso.
- **Cuello de botella estimado:** La transferencia (aprox. 150 partidas/mes de 8 jugadores y 5 rondas, sin contar caché).

## Orden de trabajo (Roadmap)

- [ ] **Paso 1:** Sala con código y lobby en vivo.
- [ ] **Paso 2:** Una ronda completa con 20 memes fijos. *(Probar con amigos aquí para validar si es divertido.)*
- [ ] **Paso 3:** Puntos, varias rondas y podio.
- [ ] **Paso 4:** Subida de memes y packs propios.
- [ ] **Paso 5:** Sonidos, animaciones, GIF y modos nuevos.

## Notas si se publica

- Usar nombre y diseño propios.
- Agregar botón de reportar y moderación de imágenes.
- Para fotos de amigos, pedir permiso explícito y mantener esos packs como privados.
