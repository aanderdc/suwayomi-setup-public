# Puente gratuito Multi-fuente para Modo Directo (sin PC)

Este puente gratuito permite que la app móvil (`/movil/`) busque y lea **con tu PC completamente apagado** desde **3 fuentes** con Mangas, Manhwas y Manhuas:

1. **MangaDex** (`ES / ES-LA / EN`) — Mangas, Manhwas y Manhuas, con etiquetas y filtro `+18`.
2. **LeerCapitulo** (`ES`) — Mangas, **Manhwas** y Manhuas **en español**.
3. **WeebCentral** (`EN`) — Gran catálogo de **Manhwas y Mangas**.

> Seguridad: ambos scripts solo aceptan peticiones `GET` hacia esas 3 fuentes y sus servidores de imágenes (no actúan como proxy abierto).

---

## Opción 1 (Recomendada en España): Deno Deploy (gratis, sin bloqueos de LaLiga)

**Por qué elegir Deno Deploy:** corre en `*.deno.dev` fuera de las IPs de Cloudflare, así que **no se cae los fines de semana por los bloqueos de LaLiga** en operadoras españolas. Plan gratuito: 1.000.000 de peticiones/mes sin tarjeta.

1. Entra en [dash.deno.com](https://dash.deno.com/) e inicia sesión con GitHub.
2. Pulsa **New Playground**.
3. Borra el código de ejemplo, pega el contenido completo de [`deno-bridge.ts`](deno-bridge.ts) y pulsa **Save & Deploy**.
4. Copia la URL que te da Deno (por ejemplo `https://tu-puente.deno.dev`).
5. En tu móvil abre **Suwayomi Móvil → Ajustes → Modo de conexión → Directo (sin PC)**, pega esa URL y pulsa **Guardar y probar**.

---

## Opción 2: Cloudflare Workers (gratis, 100k req/día)

1. Entra en [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create Worker** (o abre el existente y pulsa **Edit code**).
2. Pega el contenido completo de [`mangadex-worker.js`](mangadex-worker.js) y pulsa **Deploy**.
3. Copia tu URL (`https://tu-worker.workers.dev`) y pégala en **Ajustes → Modo de conexión → Directo (sin PC)**.

> Nota para España: durante partidos de fútbol, algunas operadoras bloquean temporalmente las IPs de `*.workers.dev`. Si te pasa, usa **Deno Deploy** (Opción 1) o activa una VPN como `1.1.1.1 / WARP`.
