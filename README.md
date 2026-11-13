# Biamay Art · portfolio

Sitio estático en [Astro](https://astro.build) para [biamayart.com](https://www.biamayart.com). Todo el contenido (textos, imágenes y vídeos) se edita en **Sanity**; Astro lo lee durante el build y cada publicación reconstruye el sitio.

## Cómo funciona

```
Sanity Studio ──publicar──▶ webhook ──▶ GitHub Actions ──▶ build de Astro ──▶ GitHub Pages
```

- **`studio/`**: Sanity Studio (alojado en Sanity, proyecto `0894bimb`, dataset `production`). Es lo que usa la persona que gestiona el contenido.
- **`src/`**: la web. `src/lib/cms.ts` concentra las consultas GROQ y hace una sola petición por recurso en cada build.
- **`scripts/`**: importación inicial del contenido a Sanity (`seed-data.mjs` y `migrate-to-sanity.mjs`).
- **`docs/plan-sanity-cms.md`**: plan de la migración a Sanity y fases posteriores (AWS).

## Desarrollo

Requiere Node >= 22.12.

```bash
# crea un .env con SANITY_PROJECT_ID=0894bimb (ver "Variables de entorno")
npm install
npm run dev            # http://localhost:4321
npm run build          # genera dist/
npm run preview        # sirve dist/
```

### Variables de entorno

| Variable | Dónde | Uso |
|---|---|---|
| `SANITY_PROJECT_ID` | `.env` y variable del repo en GitHub | **Obligatoria.** Sin ella el build falla. Valor: `0894bimb` |
| `SANITY_DATASET` | igual | Opcional, por defecto `production` |
| `SANITY_WRITE_TOKEN` | solo `.env` local | Solo para `npm run migrate`. Nunca se sube al repo |
| `ASTRO_SITE` / `ASTRO_BASE` | workflow | URL y subruta del despliegue (GitHub Pages usa `/biamayart`) |

En GitHub, `SANITY_PROJECT_ID` y `SANITY_DATASET` van en *Settings → Secrets and variables → Actions → Variables*.

## Gestionar el contenido (Sanity Studio)

```bash
cd studio
npm install
npm run dev      # Studio local
npm run deploy   # publica el Studio en Sanity (biamayart.sanity.studio)
```

El Studio organiza el contenido así:

| Sección | Contenido |
|---|---|
| Ajustes del sitio | Nombre, lema, SEO, email, Etsy, PDF de tarifas, navegación, redes, pie, logo, avatar, favicon, imagen OG |
| Textos de interfaz | aria-labels, texto del 404, etiquetas del formulario, "Todo", "Desliza", etc. |
| Páginas | Inicio, Sobre mí, Proyectos, Comisiones, Ilustración personalizada, Contacto, 404 |
| Proyectos | Ficha de cada proyecto (slug, título, hashtag, intro, miniatura, orden, filtro) |
| Ilustraciones y vídeos | Obras del mosaico, con alt, proyectos asociados y orden |
| Recorridos (reels) | Capítulos de vídeo con scroll: clips, pósters y piezas flotantes |
| Opiniones | Testimonios (cita, autor, rol, enlace) |

Las páginas de edición única no se crean ni se borran desde "Nuevo documento". El orden de ilustraciones, proyectos y reels lo marca el campo `order`.

Al **publicar** un cambio, el webhook de Sanity lanza el evento `sanity-publish` en GitHub Actions y la web se reconstruye y se despliega sola (unos minutos).

### Vídeos: `seconds` y `ratio`

Sanity no extrae la duración ni la proporción de un vídeo. Cada clip de un reel lleva `seconds` y las dimensiones a mano. Si faltan o son incorrectos, el recorrido se verá mal.

## Estructura del sitio

| Ruta | Contenido |
|---|---|
| `/` | Mosaico de ilustraciones (filtros y visor) intercalado con dos recorridos de vídeo por scroll, y opiniones |
| `/sobre-mi` | Bio y trayectoria |
| `/proyectos` | Índice de proyectos |
| `/proyectos/{slug}` | Ficha y galería (se generan desde los documentos `project`) |
| `/comisiones` | Servicios, pack, presupuesto, términos y opiniones |
| `/comisiones/ilustracion-personalizada` | Tarifas |
| `/contacto` | Formulario |

La Tienda enlaza a Etsy.

## Recorridos con vídeo (scroll)

La home alterna tramos de mosaico con dos "recorridos" a pantalla completa: [Reel.astro](src/components/Reel.astro), con datos que vienen de Sanity (`reel`).

- La sección se fija (`position: sticky`) y **el scroll controla el tiempo del vídeo**. La coreografía visual usa **CSS Scroll-Driven Animations** (`view-timeline` + `animation-range`).
- CSS no puede mover el `currentTime` de un `<video>`, así que un pequeño script lo sincroniza con el scroll. Descarga cada clip como blob para que los saltos sean instantáneos. **Los vídeos deben servirse con CORS y `Range`**.
- Sin soporte de SDA (Firefox estable) o con `prefers-reduced-motion`, cada recorrido pasa a ser una sección normal con vídeos con controles.
- Un clip ocupa `segundos × 30` dvh de scroll (entre 200 y 700). Se ajusta con `DVH_PER_SECOND` en `src/lib/cms.ts`. El vídeo nunca avanza a más de 2,5× la velocidad real.
- Para añadir un clip, recodifícalo con keyframes densos (clave para que el rebobinado sea fluido) y súbelo desde el Studio:

```bash
ffmpeg -i origen.mp4 -an -vf scale=640:-2 -c:v libx264 -preset slow -crf 29 \
  -g 6 -keyint_min 6 -sc_threshold 0 -pix_fmt yuv420p -movflags +faststart nombre.mp4
```

## Imágenes

Las imágenes se alojan en la CDN de Sanity (`cdn.sanity.io`) y Astro genera las versiones optimizadas en el build (`astro:assets`, dominio permitido en `astro.config.mjs`).

Las carpetas `src/assets/art` y `src/assets/brand` y `public/media` contienen los originales usados para la migración inicial (`npm run migrate`). La web ya no los lee directamente.

## Migración inicial a Sanity

```bash
npm run migrate            # no pisa documentos existentes (createIfNotExists)
npm run migrate -- --force # sobrescribe con el contenido inicial
```

Necesita `SANITY_WRITE_TOKEN` en `.env`. Es idempotente: usa ids deterministas (por ejemplo `artwork-<legacyId>`). **`--force` borra los cambios hechos desde el Studio**; úsalo con cuidado.

## Despliegue

`.github/workflows/deploy.yml` compila y publica en GitHub Pages en tres casos: push a `main`, evento `sanity-publish` o lanzamiento manual.

Dependabot revisa semanalmente las dependencias de la web, del Studio y de las Actions.

## Pendiente

- El formulario de contacto usa `mailto:` (sin backend). Valorar Formspree, Web3Forms o una función serverless en [MailtoForm.astro](src/components/MailtoForm.astro).
- El PDF de tarifas sigue enlazado desde el servidor de Wix (~150 MB). Conviene subir una versión optimizada y actualizar el campo `packPdf` en *Ajustes del sitio*.
- `public/_redirects` (301 desde las URLs antiguas de Wix) solo funciona en Netlify o Cloudflare Pages. Con GitHub Pages o S3 hay que resolverlo de otra forma (por ejemplo, una CloudFront Function).
- Fase 2 prevista: hosting en AWS S3 + CloudFront. Ver `docs/plan-sanity-cms.md`.
