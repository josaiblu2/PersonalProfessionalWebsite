# Backlog de Optimizacion -- AI Closed-Loop Website Optimization

Este archivo registra hallazgos y mejoras identificadas que aun no se convierten en un experimento formal (EXP-XXX). Cada item sigue el formato requerido por Work Project Instructions v1.6 (OBSERVATION, EVIDENCE, IMPACT, RECOMMENDATION, PRIORITY, RISK, REUSABILITY), mas Status y fecha de registro. Antes de iniciar cualquier sesion de trabajo, revisar este archivo junto con el ledger de /experiments/ para determinar el estado actual del sistema.

---

## BL-001 -- Proteccion anti-spam en formularios de Netlify Forms [CERRADO -- hallazgo original incorrecto]

**Status:** Cerrado -- el hallazgo original era incorrecto, ver Correccion abajo.
**Registrado:** 2026-09-22
**Corregido:** 2026-09-23

**Correccion (2026-09-23):** Al iniciar la implementacion de este item, se reviso el codigo fuente real de ambos formularios y se confirmo que **ambos ya cuentan con proteccion honeypot nativa de Netlify**, usando el atributo correcto `netlify-honeypot="bot-field"` (sin el prefijo `data-` que se busco erroneamente durante la auditoria original) mas su campo oculto `bot-field` correspondiente. El honeypot de `contact` existe desde el commit `bb37d7c` (6 de febrero de 2026); el honeypot de `cv-request` existe desde su commit de implementacion original, `cf66f49` (EXP-003). El hallazgo original de este item ("Ninguno de los dos formularios... tiene proteccion anti-spam activa") fue un error de auditoria: se busco el atributo `data-netlify-honeypot`, que no es el nombre de atributo que usa el codigo (ni el que documenta Netlify), en lugar de `netlify-honeypot`. No se requiere ninguna implementacion adicional para este item. Se deja este registro (en lugar de borrarlo) para dejar constancia del error y evitar que se repita en auditorias futuras.

**Observation original (incorrecta, mantenida por transparencia):** Ninguno de los dos formularios en produccion (`contact` y `cv-request`, ambos via Netlify Forms) tiene proteccion anti-spam activa. Ambos son formularios publicos accesibles por cualquier visitante o bot.

**Evidence original (incorrecta, mantenida por transparencia):** Revision del codigo de ambos formularios (`Contact.astro`, `Hero.astro` / modal de CV) confirma que no se implemento el atributo honeypot nativo de Netlify (`data-netlify-honeypot`) ni ningun otro mecanismo (reCAPTCHA, rate limiting, validacion adicional). Salvador pregunto explicitamente donde se almacenan los correos capturados por `cv-request` (respuesta: en el panel de Netlify Forms, sin base de datos propia), lo cual expuso esta brecha durante la revision.

**Impact:** Riesgo de que envios de spam/bots contaminen la lista de correos capturados en `cv-request` (pensada para generar leads reales de oportunidades profesionales) y el buzon de notificaciones del formulario `contact`. Impacto indirecto en la calidad de datos usada para medir el KPI Tier 1 (descargas de CV / contactos), pudiendo inflar artificialmente los conteos de EXP-002 y EXP-003 si no se corrige antes de que el volumen de spam sea significativo.

**Recommendation:** Agregar el campo honeypot nativo de Netlify Forms (`data-netlify-honeypot="bot-field"` en el `<form>` + campo oculto correspondiente) a ambos formularios. Es la mitigacion mas simple, sin costo, sin dependencias externas, y sin fricción para el usuario real. Evaluar tambien si conviene revisar periodicamente el panel de Forms de Netlify en busca de patrones de spam antes de invertir en algo mas robusto (reCAPTCHA) si el honeypot no fuera suficiente.

**Priority:** Media (importante, no urgente -- confirmado por Salvador).

**Risk:** Bajo. Cambio aislado, no toca la logica de negocio ni los eventos de GA4 ya instrumentados; debe seguir el flujo completo de gobernanza (Proposal -> Aprobacion -> Build local -> Rama -> PR -> Merge) antes de tocar produccion.

**Reusability:** Alta -- el mismo patron (honeypot) aplica igual a cualquier formulario futuro de Netlify Forms en este u otros proyectos con la misma arquitectura (framework reusable segun el Contexto Estrategico del proyecto).

---

## BL-002 -- Tags HTML sin cerrar al final de Contact.astro

**Status:** Abierto -- pendiente de priorizacion
**Registrado:** 2026-09-22 (detectado originalmente durante Fase 1, Tarea 2)

**Observation:** `Contact.astro` presenta una estructura preexistente con un `<div>`/`<section>` sin cerrar correctamente al final del archivo.

**Evidence:** Observado al instrumentar el evento GA4 del formulario de contacto (EXP-002); no se corrigio en ese momento para mantener el diff de esa tarea minimo y enfocado en una sola variable (Causal Discipline).

**Impact:** Bajo riesgo funcional inmediato (los navegadores toleran HTML mal cerrado y el renderizado actual no muestra problemas visibles), pero es deuda tecnica que podria complicar futuras modificaciones de este componente.

**Recommendation:** Corregir en un ciclo futuro de mantenimiento/limpieza tecnica, como cambio aislado de una sola variable, no combinado con cambios funcionales.

**Verificacion adicional (2026-09-23, durante auditoria de SEO/adquisicion):** Se confirmo mediante inspeccion directa de `dist/index.html` (build de produccion) que el compilador de Astro infiere y cierra correctamente el `<div>` y el `<section>` faltantes en el HTML generado (`...</script></div></section> </main> <footer...`). **No existe ningun defecto de renderizado, anidacion de DOM ni impacto en SEO en produccion hoy.** El hallazgo sigue siendo valido como deuda tecnica en el codigo fuente (riesgo de que una edicion futura del archivo, combinada con un cambio en el compilador de Astro, produzca un resultado distinto), pero se confirma que no es causa contribuyente de los problemas de posicionamiento identificados en la auditoria de la Fase 3.

**Priority:** Baja (confirmado: no aporta a la falta de posicionamiento).

**Risk:** Bajo.

**Reusability:** N/A (fix especifico de este archivo).

---

## BL-003 -- Cache de build de Netlify para el pipeline de optimizacion de imagenes [PROMOVIDO A EXP-006]

**Status:** Promovido a experimento formal EXP-006 (ver experiments/EXP-006-netlify-build-cache.md) el 2026-09-23.
**Registrado:** 2026-09-23 (detectado durante EXP-004b, migracion de imagenes)

**Observation:** No existe archivo `netlify.toml` en el repositorio, por lo que no hay configuracion explicita de cache de build. A partir de EXP-004a/EXP-004b, cada build de produccion procesa con Sharp las imagenes de los posts que usan el nuevo campo `coverImage` (141 posts tras la migracion), algo que antes no ocurria (0 imagenes procesadas por build).

**Evidence:** Validacion local de EXP-004b: un build limpio (sin cache) con las 141 imagenes reales excede varios minutos de procesamiento solo en la etapa de optimizacion de imagenes (estimado >3 minutos, extrapolado de una muestra real de 3 imagenes pesadas). Sin persistencia del cache de imagenes de Astro entre builds de Netlify, este costo se repetiria en cada deploy futuro, incluso para cambios que no toquen imagenes (ej. una correccion de texto en un solo post).

**Impact:** Incremento en el tiempo de build de Netlify en cada deploy, lo cual consume minutos de build que forman parte del modelo de creditos del proyecto (300 creditos/mes). Si no se cachea, este costo se paga de forma innecesaria y repetida en cada iteracion futura, incluso cuando ninguna imagen cambio.

**Recommendation:** Configurar el cache de build de Netlify (via `netlify.toml`, seccion `[build]` con `cache` o el mecanismo equivalente vigente en la documentacion de Netlify al momento de implementar) para persistir el directorio de cache de imagenes de Astro (tipicamente bajo `.astro/` o `node_modules/.astro/` -- confirmar la ruta exacta segun la version de Astro en uso al implementar) entre builds. Esto evitaria reprocesar imagenes que no cambiaron desde el build anterior.

**Priority:** Media (importante, no urgente -- confirmado por Salvador).

**Risk:** Bajo. Cambio de configuracion de infraestructura de build, no toca codigo de la aplicacion ni contenido. Debe validarse que el cache efectivamente reduce el tiempo de build en un Deploy Preview real antes de confiar en el ahorro de creditos.

**Reusability:** Alta -- aplica a cualquier proyecto Astro/Netlify que use optimizacion de imagenes en build.

---

## BL-004 -- Datos estructurados (JSON-LD) y lastmod en sitemap para los posts de Insights [PROMOVIDO A EXP-005]

**Status:** Promovido a experimento formal EXP-005 (ver experiments/EXP-005-structured-data-sitemap-lastmod.md) el 2026-09-23.
**Registrado:** 2026-09-23 (detectado durante revision de campos del frontmatter con Salvador)

**Observation:** El campo `pubDate` de cada post de Insights no tiene ninguna funcion de SEO actualmente. Se usa unicamente para ordenar el feed y mostrar la fecha visible al lector en la UI. No existen datos estructurados (JSON-LD) en las paginas de posts, y el sitemap generado por `@astrojs/sitemap` no expone `lastmod` por URL.

**Evidence:** Revision del codigo (`src/layouts/MainLayout.astro`, `src/pages/insights/[slug].astro`, `astro.config.mjs`): `MainLayout.astro` no incluye ningun bloque `<script type="application/ld+json">`; la configuracion de `sitemap()` en `astro.config.mjs` no tiene una funcion `serialize` personalizada, por lo que no anota `lastmod` a partir de `pubDate`. Se confirmo mediante `grep` que `pubDate` solo aparece en `InsightsFeed.astro` (ordenamiento) y en `[slug].astro` (fecha visible), nunca en metadatos de SEO.

**Impact:** Se pierden dos señales que Google usa activamente para contenido tipo articulo/blog: (1) datos estructurados `Article` (headline, description, image, datePublished, author) que habilitan resultados enriquecidos (rich results) en busqueda; (2) `lastmod` en el sitemap, que ayuda a Google a priorizar el rastreo de contenido nuevo o actualizado. Para un sitio cuyo objetivo es posicionamiento y autoridad en Telecomunicaciones/RAN, esto es una oportunidad de mejora mas directa que optimizaciones menores como `imageAlt` (que ya tiene funcion, aunque acotada).

**Recommendation:** 1) Agregar un bloque JSON-LD tipo `Article` (o `BlogPosting`) en `src/pages/insights/[slug].astro`, poblado con `title`, `description`, `pubDate` (como `datePublished`), la imagen (`coverImage`/`image` resuelta), y datos del autor (Salvador Ibarra). 2) Configurar una funcion `serialize` en la integracion `sitemap()` de `astro.config.mjs` para anotar `lastmod` de cada URL de insight usando `pubDate` (y, si se agrega en el futuro, una fecha de actualizacion). Ambos cambios son aditivos, no requieren modificar el frontmatter existente de los 141 posts (ya cuentan con `pubDate`), y siguen la misma disciplina de "un cambio, una variable" antes de cualquier despliegue.

**Priority:** Media (importante, no urgente -- identificado durante revision conjunta con Salvador el 2026-09-23).

**Risk:** Bajo. Cambios aditivos en metadatos/build config, no tocan contenido editorial ni URLs existentes. Debe validarse con Google's Rich Results Test y una revision de sitemap.xml generado antes de considerar el cambio cerrado.

**Reusability:** Alta -- el patron de JSON-LD `Article`/`BlogPosting` y `lastmod` en sitemap aplica a cualquier sitio Astro con contenido tipo blog/insights.

## BL-005 -- Imagen del Hero (headshot) sin optimizar, causando LCP movil de 8.7s en el homepage [CERRADO -- KEEP via EXP-007]

**Status:** Promovido a experimento formal EXP-007 el 2026-09-23, implementado, mergeado a produccion y validado con datos reales de PageSpeed Insights. Decision: KEEP. Resultado: LCP movil 8.7s -> 4.4s (-49%), performance score movil 67 -> 75, imagen del Hero 1,030 KB -> 22.7 KB (-97.8%), sin regresion en desktop ni en las 141 imagenes de Insights. Ver experiments/EXP-007-hero-headshot-optimization.md para el detalle completo.
**Registrado:** 2026-09-23 (detectado durante la primera linea base de PageSpeed Insights, tras el deploy de EXP-004a/EXP-004b/EXP-005/EXP-006)

**Observation:** El homepage obtiene un Performance score de solo 67/100 en movil (vs. 92/100 en escritorio), con un Largest Contentful Paint (LCP) de **8.7 segundos** en movil -- calificacion "poor" segun los umbrales de Google (>4s). El mismo problema no aparece en escritorio (LCP 1.7s) ni en las paginas de Insights ya migradas a `astro:assets` en EXP-004a/EXP-004b.

**Evidence:** Consulta real a la PageSpeed Insights API v5 (2026-09-23) sobre `https://salvadoribarra.tech/`, estrategia mobile. El detalle `network-requests` de la auditoria identifica `https://salvadoribarra.tech/assets/Salvador_Headshot_Primary.png` como el recurso mas pesado de la pagina: **1,030 KB** de transferencia. Confirmado en codigo (`src/components/Hero.astro`, linea 33): la imagen se renderiza con una etiqueta `<img src="/assets/Salvador_Headshot_Primary.png">` plana, sirviendose directamente desde `public/assets/` (1,054,779 bytes en disco, PNG sin comprimir) -- exactamente el mismo patron de defecto que EXP-004a/EXP-004b ya corrigio para las 141 imagenes de posts de Insights, simplemente nunca se aplico a esta imagen del Hero porque no pertenece a la coleccion de contenido `insights`.

**Impact:** El homepage es la pagina de entrada mas importante del sitio -- desde ahi se accede directamente a los dos eventos Tier 1 (Contact, CV download). Un LCP de 8.7s en movil esta muy por encima del umbral "poor" de Google (4s), lo cual perjudica tanto la experiencia real del visitante (la imagen principal tarda casi 9 segundos en aparecer) como senales de SEO relacionadas con Core Web Vitals. Es, ademas, el hallazgo de mayor impacto individual detectado hasta ahora en cualquier auditoria de rendimiento del proyecto.

**Recommendation:** Migrar `Salvador_Headshot_Primary.png` al pipeline de `astro:assets` (mover a `src/assets/` o a la coleccion correspondiente, usar `<Image />` con un ancho maximo razonable para el tamano real de renderizado del circulo del Hero, y formato WebP/AVIF), siguiendo exactamente el mismo patron ya implementado y validado dos veces en EXP-004a/EXP-004b. Es un cambio de una sola imagen, de alcance minimo y riesgo bajo.

**Priority:** Alta -- es el hallazgo de mayor impacto medido objetivamente hasta ahora (LCP "poor" en la pagina de entrada principal del sitio), y la solucion es de bajo riesgo por ser un patron ya probado.

**Risk:** Bajo. Cambio de una sola imagen en un solo componente (`Hero.astro`), mismo patron ya validado en produccion dos veces. Validar visualmente que el circulo del Hero se siga viendo nitido al nuevo ancho de renderizado antes de dar por cerrado el cambio.

**Reusability:** Alta -- el mismo patron de auditoria (buscar imagenes servidas fuera de `astro:assets` via el detalle `network-requests` de PageSpeed Insights) es reutilizable para detectar cualquier imagen similar que se agregue al sitio en el futuro fuera del flujo de Insights.

## BL-006 -- Script de Google Tag Manager sin `async`, bloqueando el render inicial del homepage [CERRADO -- KEEP via EXP-008]

**Status:** Cerrado 2026-09-23 con decision KEEP (ver experiments/EXP-008-gtag-async.md). Confirmado con PageSpeed Insights real en produccion: `gtag.js` ya no aparece como render-blocking, FCP movil del homepage mejoro 19% (3.6s -> 2.9s). El LCP movil no bajo de 4.4s -- el cuello de botella restante es la hoja de estilo de Google Fonts, candidato natural para una futura iteracion.

**Registrado:** 2026-09-23 (detectado durante el re-medicion de PageSpeed Insights post-EXP-007 contra produccion)

**Observation:** Con la imagen del Hero ya optimizada (EXP-007), el LCP movil del homepage bajo de 8.7s a 4.4s, pero el First Contentful Paint (FCP) no se movio (3.6s, igual que antes del fix). El nuevo elemento LCP de la pagina ya no es la imagen sino el titular `<h1>` ("Industrializing SON Outcomes via SMO-Driven Automation"), y el desglose de PageSpeed Insights (`lcp-breakdown-insight`) le atribuye un "Element render delay" de **2,363 ms** -- es decir, el texto del titular tarda mas de 2.3 segundos en pintarse una vez que el navegador ya podria hacerlo, porque algo esta bloqueando el render inicial.

**Evidence:** El audit `render-blocking-insight` de la misma medicion identifica tres recursos render-blocking en el homepage, con su ahorro estimado si se corrigen:
- `https://www.googletagmanager.com/gtag/js?id=G-Q023R5XBS1` -- 176,981 bytes de transferencia, **2,710 ms** de ahorro estimado (por mucho el mayor).
- `https://fonts.googleapis.com/css2?family=Inter...&display=swap` (hoja de estilo de Google Fonts) -- 1,597 bytes, 751 ms de ahorro estimado.
- `_astro/index.DV0xYDeC.css` (CSS critico propio del sitio) -- 8,682 bytes, 183 ms de ahorro estimado.

Confirmado en codigo: `src/components/GoogleAnalytics.astro` linea 1 carga el script de GTM asi: `<script is:inline src="https://www.googletagmanager.com/gtag/js?id=G-Q023R5XBS1"></script>` -- **sin el atributo `async` ni `defer`**. Por comportamiento estandar del navegador, un `<script>` externo sin `async`/`defer` bloquea el parseo del HTML (y por tanto el primer render) hasta que se descarga y ejecuta completamente. La guia oficial de Google para gtag.js recomienda explicitamente `<script async src="...">`. La hoja de fuentes de Google (`src/layouts/MainLayout.astro`, lineas 57-59) ya tiene `rel="preconnect"` a ambos dominios de Google Fonts (buena practica ya implementada), pero el `<link rel="stylesheet">` en si sigue siendo render-blocking por naturaleza de ese tipo de recurso.

**Impact:** El homepage es la pagina de entrada principal del sitio. Aunque el hallazgo mas grande (BL-005, imagen del Hero) ya se corrigio, el LCP movil (4.4s) sigue en la zona "needs improvement" de Google (2.5s-4s) y muy cerca del umbral "poor" (4s) -- el render-blocking de gtag.js es, segun la propia estimacion de Lighthouse, el factor individual mas grande que queda por corregir para acercarse a "good" (<2.5s).

**Recommendation:** Agregar el atributo `async` al script de GTM en `GoogleAnalytics.astro` (`<script async is:inline src="...">`), siguiendo la recomendacion oficial de Google. Este cambio no afecta la funcionalidad de medicion: el snippet inline que define `dataLayer`/`gtag()` ya funciona por diseno de cola (queue) independientemente de cuando termine de cargar el script externo, por lo que los eventos Tier 1 (`tier1_cv_download_conversion`, `tier1_contact_conversion`) seguiran disparando igual. Opcionalmente, en una iteracion posterior, evaluar si vale la pena aplicar la tecnica de carga no bloqueante para la hoja de estilo de Google Fonts (patron `media="print" onload`), aunque su impacto estimado (751 ms) es bastante menor que el de GTM.

**Priority:** Alta -- es el mayor contribuyente identificado y cuantificado al render delay actual, y la correccion propuesta es un cambio de una sola palabra (`async`) en un solo archivo.

**Risk:** Bajo. Cambio aditivo de un atributo HTML estandar, sin tocar la logica de medicion de GA4 ni los eventos Tier 1 ya validados. Debe validarse en Deploy Preview que los eventos `tier1_cv_download_conversion` y `tier1_contact_conversion` sigan disparando correctamente (usando la misma bandera de opt-out de GA4 que se uso para las validaciones anteriores) antes de dar por cerrado el cambio.

**Reusability:** Alta -- `async`/`defer` en scripts de terceros no criticos para el primer render es una practica general aplicable a cualquier script de analytics/marketing que se agregue al sitio en el futuro.

## BL-007 -- Limpieza de `public/assets/posts/` (405MB de imagenes originales sin optimizar, ya no utilizadas) [CERRADO -- KEEP via EXP-009]

**Status:** Cerrado 2026-09-23 con decision KEEP (ver experiments/EXP-009-cleanup-legacy-posts-assets.md). Confirmado en produccion: cero regresion en las 141 imagenes de Insights ni en el Hero, repositorio 405MB mas ligero.

**Registrado:** 2026-09-23 (evaluado tras confirmar en produccion que EXP-004a/EXP-004b y EXP-007 funcionan correctamente)

**Observation:** El directorio `public/assets/posts/` sigue existiendo en el repositorio con 148 archivos (405MB en total), dejado intencionalmente como red de seguridad durante EXP-004a/EXP-004b (ver Netlify Credit Model en el documento de gobernanza). Se evaluo si ya es seguro eliminarlo ahora que ambas migraciones de imagenes (Insights y Hero) estan confirmadas funcionando en produccion.

**Evidence:** Verificacion exhaustiva en el codigo actual (2026-09-23):
1. El esquema de la coleccion de contenido (`src/content/config.ts`, linea 17) define `coverImage: image().optional()` -- el campo moderno, optimizado por `astro:assets`.
2. **Los 141 posts de Insights tienen el campo `coverImage` poblado; 0 posts dependen unicamente del campo legacy `image`** (verificado programaticamente sobre los 141 archivos de contenido).
3. `coverImage` apunta a un archivo local dentro de la propia carpeta del post en `src/content/insights/<slug>/` (ejemplo verificado: `coverImage: "./l4-autonomous-networks.png"` en `src/content/insights/l4-autonomous-networks/`), **completamente independiente de `public/assets/posts/`**.
4. Las unicas 3 referencias restantes a `assets/posts` en el codigo (`src/components/InsightsFeed.astro`, `src/pages/insights/[slug].astro`, y un comentario en `config.ts`) son ramas de **fallback legacy** (`post.data.coverImage ? <Image ...> : post.data.image && <img src={`/assets/posts/...`}>`), que solo se ejecutarian si un post NO tuviera `coverImage` -- condicion que hoy no se cumple para ningun post.

En conjunto, esto confirma que `public/assets/posts/` es contenido huerfano: no se sirve a ningun visitante real bajo el estado actual del contenido.

**Impact:** Los 405MB no representan necesariamente consumo activo de creditos de ancho de banda de Netlify (solo se facturan bytes efectivamente servidos, y ningun codigo activo los solicita hoy), pero: (a) siguen incrementando el tamano del repositorio y el tiempo/peso de cada deploy, ya que Netlify publica todo el contenido de `public/` al CDN en cada build; y (b) URLs directas a estos archivos pudieron quedar indexadas externamente (buscadores, cache de redes sociales) de cuando el sitio los serviá activamente antes de EXP-004a/EXP-004b, por lo que podrian seguir generando trafico residual esporadico a archivos que ya no tienen proposito.

**Recommendation:** Eliminar el directorio `public/assets/posts/` completo (148 archivos, 405MB) del repositorio, y en el mismo cambio retirar las dos ramas de fallback legacy en `InsightsFeed.astro` y `[slug].astro` que referencian esa ruta (simplificando el codigo, ya que nunca se ejecutan con el contenido actual). Esta es una accion de **borrado de contenido**, que segun la Governance del proyecto requiere autorizacion explicita del humano antes de ejecutarse, incluso estando confirmada como segura.

**Priority:** Media -- no afecta ningun KPI de conversion ni de performance medido hoy (ya se confirmo que no se sirve), por lo que no es urgente, pero es limpieza de bajo esfuerzo con beneficio claro (tamano de repo/deploy) una vez autorizada.

**Risk:** Bajo, condicionado a la verificacion ya realizada (0 posts dependen del campo legacy). El unico escenario de riesgo seria que, en el futuro, alguien agregue un post nuevo usando el campo `image` legacy en vez de `coverImage` -- por eso se recomienda retirar tambien esas ramas de fallback en el mismo cambio, para que el esquema de contenido quede consistente (solo `coverImage`) y no vuelva a depender silenciosamente de una carpeta que ya no existira.

**Reusability:** Alta -- el patron de verificacion (confirmar en el esquema de contenido que 100% de los registros usan el campo moderno antes de borrar el legacy) es reutilizable para cualquier migracion futura de este tipo.


## BL-008 -- Canonical tag auto-referencial y ausencia de `trailingSlash` fijo -- duplicacion de URLs (con/sin `/` final) fragmentando la senal de posicionamiento [CERRADO -- KEEP via EXP-014 (corrige EXP-010)]

**Status:** Cerrado 2026-10-23 con decision KEEP de EXP-014 (ver experiments/EXP-014-trailing-slash-always.md). Objetivo cumplido y estable: una sola URL por post, la forma con `/` (canonica desde EXP-014, PR #10, 2026-10-07), por cuarta revision consecutiva del checkpoint semanal; 0 URLs sin `/` con impresiones en todo el sitio en la semana 2026-10-15 a 10-21 (0 de 56, vs. 7 de 52 antes de EXP-014); sitemap con 0 errores y 0 advertencias. Retirado del checkpoint semanal (Work Project Instructions v1.25). Historial: la direccion original de EXP-010 (sin `/`) quedo superada por EXP-014. Antes: [EN PRODUCCION desde 2026-09-24] Fusionado a `main` (PR #7, commit 6c07776) y confirmado en vivo en salvadoribarra.tech: canonical normalizado sin diagonal final, sitemap sin URLs con diagonal final, sin loop de redirecciones. Redirect 301 activo revertido a su forma sin forzar (`!`) tras detectar un loop infinito en Deploy Preview -- la consolidacion de las 2 URLs ya indexadas depende del canonical+sitemap corregidos, no de un redirect activo (ver EXP-010, seccion Result). En periodo de medicion de negocio (Search Console) hasta ~2026-10-22.
**Registrado:** 2026-09-23 (Fase 3, auditoria de SEO/adquisicion)

**Observation:** Multiples posts de Insights aparecen indexados por Google Search Console como dos URLs distintas -- con y sin `/` final (ej. `/insights/ee-tradeoff` y `/insights/ee-tradeoff/`) -- cada una acumulando impresiones por separado para las mismas queries.

**Evidence:** Consulta de Search Console (`dimensions=["query","page"]`, 2026-06-21 a 2026-09-21) muestra el par duplicado para al menos 2 posts de alto trafico: `ee-tradeoff` (138 impresiones sin slash vs. 2 con slash) y `massive-mimo-not-deliver-gains` (121 vs. 153 impresiones, practicamente divididas a la mitad). Verificado en codigo: `astro.config.mjs` no define `trailingSlash`, por lo que Astro usa el default (`ignore`) y genera `dist/insights/<slug>/index.html`, servible por Netlify en ambas formas de URL. Ademas, `MainLayout.astro` linea 18 genera el canonical como `new URL(Astro.url.pathname, siteUrl)` -- es decir, **el canonical se autorreferencia a la URL exacta solicitada, en vez de apuntar siempre a una sola forma fija**. Esto significa que ambas variantes se autodeclaran como "canonicas de si mismas" ante Google, en lugar de que una le diga a Google "la version correcta es la otra". El tag canonical existe (no es una ausencia total de la senal), pero esta implementado de una forma que no resuelve la duplicacion -- la refuerza.

**Impact:** Medio-Alto para las paginas afectadas. Fragmentar impresiones/clics entre dos URLs diluye la senal de relevancia que Google usa para posicionar; consolidar podria, en el mejor caso, sumar el potencial de ambas variantes en una sola URL con mas autoridad.

**Recommendation:** (1) Fijar `trailingSlash: 'never'` (o `'always'`, a decidir, pero una sola forma) en `astro.config.mjs`; (2) corregir el calculo de `canonicalURL` en `MainLayout.astro` para que siempre normalice a la forma elegida, sin importar la URL con la que se accedio a la pagina; (3) agregar una regla de redireccion 301 en Netlify (`netlify.toml` o `_redirects`) de la forma no elegida hacia la elegida, para consolidar tambien las URLs ya indexadas por Google.

**Priority:** Alta.

**Risk:** Medio -- un cambio de redireccion mal configurado puede afectar temporalmente URLs ya indexadas o enlaces externos existentes (ej. los `linkedinUrl` en el frontmatter no se ven afectados, pero conviene validar en Deploy Preview antes de fusionar).

**Reusability:** Alta -- el fix en `astro.config.mjs` y `MainLayout.astro` corrige el problema para las 141 paginas de Insights a la vez, no solo las 2 identificadas con evidencia directa.

---

## BL-009 -- Canibalizacion de keywords entre pares de posts de Insights [PROMOVIDO A EXP-011]

**Status:** [EN PRODUCCION desde 2026-09-24] Fusionado a `main` (PR #7, commit 6c07776) junto con EXP-010. Confirmado en vivo: los 4 enlaces internos y las 3 descripciones actualizadas estan publicados en salvadoribarra.tech. En periodo de medicion de negocio (Search Console) hasta ~2026-10-22.
**Registrado:** 2026-09-23 (Fase 3, auditoria de SEO/adquisicion)

**Observation:** Dos pares de posts compiten entre si por las mismas queries de alto valor, en vez de que un solo post concentre toda la senal de relevancia para cada tema.

**Evidence:** Search Console (mismo periodo) muestra: (1) para "ran monitoring", `data-in-ran` (154 impr., pos. 84.4) y `ai-ran-where-adds-value` (105 impr., pos. 78.9) compiten; para "ran analytics", el mismo par vuelve a competir (`data-in-ran` 113 impr. pos. 70.0 vs. `ai-ran-where-adds-value` 27 impr. pos. 92.9). (2) Para "network slicing automation", `network-slicing-automation` (92 impr., pos. 47.5 -- la mejor posicion de toda la auditoria) compite con `networkslicing` (35 impr., pos. 81.9).

**Impact:** Medio. La canibalizacion no solo divide impresiones -- historicamente Google puede alternar cual de las dos paginas muestra para una misma query de una busqueda a otra, lo que genera inestabilidad de posicion ademas de dilucion de autoridad.

**Recommendation:** Para cada par: (1) decidir explicitamente cual pagina es la "primaria" para cada query (recomendacion inicial basada en posicion actual: `network-slicing-automation` como primaria de las queries de slicing/automation; entre `data-in-ran` y `ai-ran-where-adds-value` se requiere diferenciar mejor el angulo -- uno enfocado en "monitoring/observability" y el otro en "AI value-add" -- antes de declarar un ganador); (2) diferenciar el enfoque de contenido de cada pagina para que targeteen sub-intenciones distintas en vez de la misma query exacta; (3) enlazar internamente de la pagina secundaria hacia la primaria con anchor text relacionado, para consolidar autoridad en vez de competir.

**Priority:** Media-Alta.

**Risk:** Bajo -- es un cambio de contenido/enlaces, reversible, sin tocar codigo de infraestructura.

**Reusability:** Media -- el patron de diagnostico (cruzar query-page de Search Console para detectar canibalizacion) es reutilizable para el resto del catalogo de 141 posts en auditorias futuras.

---

## BL-010 -- Ausencia total de encabezados H2/H3 y de enlaces internos entre los posts de Insights de alto valor

**Status:** Abierto -- pendiente de priorizacion
**Registrado:** 2026-09-23 (Fase 3, auditoria de SEO/adquisicion)
**Actualizacion 2026-11-14 (auditoria estrategica):** 150 de 159 posts no reciben ningun enlace interno y 155 no tienen un solo H2. Se ejecuta por pilar, no post por post: ver BL-023 (pilar 1) y BL-024 (pilar 2).

**Observation:** Los 7 posts que generan impresiones en las 9 queries de expertise de Salvador tienen exactamente 0 encabezados `##`/`###` cada uno (solo el H1 del titulo, seguido de parrafos corridos), y no existe ni un solo enlace interno de un post de Insights hacia otro.

**Evidence:** Verificado directamente en el codigo fuente (`grep -c "^##"` = 0 en los 7 archivos `.md` de `network-slicing-automation`, `networkslicing`, `data-in-ran`, `ai-ran-where-adds-value`, `ee-tradeoff`, `cloud-ran`, `oran-plain`), y busqueda de enlaces internos (`href="/insights/` o `](/insights/` dentro del contenido de los posts) con resultado vacio.

**Impact:** Medio. La estructura de encabezados ayuda a Google a segmentar semanticamente el contenido (y es requisito practico para aparecer en featured snippets / "People Also Ask"); el enlazado interno entre contenido relacionado es una practica estandar de topic clusters que ayuda a distribuir autoridad y a que Google entienda la relacion tematica entre paginas (relevante tambien para mitigar BL-009).

**Recommendation:** Al reescribir/expandir cada post (ver BL-011), estructurar el contenido en 3-5 secciones con encabezados `##` que incluyan variaciones naturales de las queries objetivo, y agregar 2-3 enlaces internos contextuales hacia otros posts relacionados del catalogo.

**Priority:** Media.

**Risk:** Bajo.

**Reusability:** Alta -- aplica como estandar de calidad para los 141 posts existentes y para todo contenido futuro.

---

## BL-011 -- Profundidad de contenido insuficiente en los posts insignia de expertise (278-422 palabras) [PROMOVIDO A EXP-016 -- piloto `data-in-ran`]

**Status:** Promovido a EXP-016 el 2026-10-23 (aprobado por Salvador): piloto en `data-in-ran` (422 -> ~1,050 palabras, foco "RAN monitoring"), rama `content/bl-011-data-in-ran`, pendiente de push/Deploy Preview. Formato acordado con Salvador: la version larga vive solo en el sitio; LinkedIn lleva un post corto con el enlace en el primer comentario (no se duplica el texto completo como articulo de LinkedIn). El resto del catalogo queda abierto para iteraciones posteriores. Antes: Abierto -- pendiente de priorizacion
**Registrado:** 2026-09-23 (Fase 3, auditoria de SEO/adquisicion)

**Observation:** Los 7 posts auditados tienen entre 278 y 422 palabras de cuerpo. Para terminos B2B tecnicos competitivos (ej. "o-ran", "cloud ran", "network slicing automation"), el contenido que suele posicionar en la primera pagina de resultados normalmente tiene mayor profundidad (multiples secciones, ejemplos, datos o cifras de respaldo).

**Evidence:** Conteo de palabras verificado directamente en los 7 archivos `.md` (`wc -w`): `network-slicing-automation` 278, `networkslicing` 384, `data-in-ran` 422, `ai-ran-where-adds-value` 371, `ee-tradeoff` 410, `cloud-ran` 396, `oran-plain` 345.

**Impact:** Medio. Nota importante de honestidad de diagnostico: incluso los posts con mejor alineacion de titulo a la query exacta (`cloud-ran` para "cloud ran", `oran-plain` para "o-ran") solo alcanzan posicion 66-73, no primera pagina -- por lo que la profundidad de contenido por si sola probablemente no sea suficiente para saltar a primera pagina (ver BL-012 sobre autoridad de dominio), pero es una palanca de bajo costo con impacto incremental razonable.

**Recommendation:** Expandir los 7 posts identificados (prioridad) y progresivamente el resto del catalogo, incorporando: mas profundidad tecnica/ejemplos concretos de la experiencia de Salvador, encabezados H2/H3 (BL-010), y alineacion mas precisa de titulo/primer parrafo con la query objetivo donde aplique (ver BL-009 para los casos de titulo desalineado: `networkslicing` no menciona "market" pese a targetear "network slicing market"; `data-in-ran`/`ai-ran-where-adds-value` no mencionan "monitoring"/"analytics" explicitamente).

**Priority:** Media.

**Risk:** Bajo. Nota de esfuerzo: a diferencia de la mayoria de items tecnicos de este backlog, este requiere trabajo de redaccion/contenido sostenido, no un cambio de codigo puntual.

**Reusability:** Alta -- el mismo trabajo de expansion aplica al resto del catalogo de posts.

---

## BL-012 -- Autoridad de dominio y perfil de backlinks casi nulo como factor estructural (no resoluble solo con cambios on-page)

**Status:** En curso (plan acordado con Salvador el 2026-10-25, sin cambios de codigo). Pasos: (1) enlaces desde perfiles propios; (2) republicar en Medium con el sitio como fuente original (canonical); (3) articulos invitados / comentarios en medios del sector (RCR Wireless, TelecomTV, Light Reading); (4) un recurso citable (ej. glosario O-RAN o guia de KPIs RAN). Regla: nada de compra de enlaces ni directorios de baja calidad. Medicion: informe de enlaces de Search Console y trafico de referencia (GA4, ya sin trafico propio desde EXP-018).
- **Paso 1 completado (2026-10-25/26, por Salvador, guiado por voz):** LinkedIn -> Informacion de contacto con `https://salvadoribarra.tech/` (tipo "Cartera"); Destacados reordenado: 1) enlace al sitio (nuevo), 2) Physics Behind 5G Throughput, 3) RAN Optimization, 4) enlace a `data-in-ran/` (nuevo), 5) SON is not dead, 6) rApps y xApps; se retiro la publicacion del lanzamiento del sitio. GitHub -> perfil con sitio web, nombre "Salvador Ibarra", bio, ubicacion "Mexico City, Mexico", hora local y foto del sitio; correo no publico.
- **Paso 2 iniciado (2026-10-26):** cuenta de Medium (plan gratuito) con nombre, foto y bio iguales. Importados con la funcion "Import a story" (fuente original = el sitio): `ai-ran-where-adds-value` (temas: Artificial Intelligence, 5G, Telecommunications, Wireless, Networking) y `l4-autonomous-networks`. `data-in-ran` se importa despues de cerrar la ventana de EXP-016 (~2026-11-20). Se recomienda no publicar mas en Medium por ahora y revisar en unas semanas si traen visitas.
- **Actualizacion 2026-12-14 (revision del canal Medium, con datos): el paso 2 NO esta dando lo que BL-012 buscaba, y se verifico en vez de suponerlo.**
  - **Rendimiento de por vida (22-oct a 14-dic, 7.5 semanas):** 4 piezas publicadas, **36 presentaciones, 4 vistas, 0 lecturas, 0 seguidores**. En diciembre: 13 presentaciones y 0 vistas. Ultima publicacion 27-nov.
  - **Trafico de referencia al sitio desde medium.com, GA4 del 22-oct al 14-dic: CERO sesiones.** En la misma ventana si hubo referencias de `linkedin.com` (5), `aocr.org` (9), `facebook.com` (3) y una de `gemini.google.com`.
  - **Hallazgo decisivo, comprobado en el HTML de una publicacion propia** (`when-parameter-tuning-makes-things-worse-d2832dca1e47`): la **canonica apunta correctamente al sitio**, de modo que Medium cede el posicionamiento y no hay riesgo de contenido duplicado; pero el unico enlace al sitio lleva **`rel="noopener ugc nofollow"`**. **Es nofollow: no transfiere autoridad de dominio.** El objetivo del paso 2 era precisamente autoridad por backlinks, asi que protege contra duplicado pero no cumple su proposito original.
  - **Matiz de honestidad: el canal nunca se probo bien.** Las 4 piezas se publicaron en el perfil propio, que tiene **0 seguidores**, y Medium reparte audiencia a traves de **publicaciones**, no de perfiles personales. Las 36 presentaciones son consistentes con eso. No se concluye que Medium no sirva, solo que asi no sirve.
  - **Busqueda de publicaciones del sector (2026-12-14), resultado negativo:** se reviso el directorio de publicaciones de Medium con los terminos "telecommunications", "5G", "network engineering" y "telecom network automation". **No existe una publicacion de telecom o RAN con audiencia real.** Las que salen son dormidas, de un solo autor o de relleno: por ejemplo `medium.com/5g-nr`, topicamente perfecta, tiene **una sola historia** (EventHelix, 28-oct). La unica publicacion viable por audiencia es **Towards AI** (152K seguidores, 5+ editores, boletin de 73K suscriptores, activa).
  - **Bloqueo decisivo en la unica via viable:** la guia de autores de Towards AI exige **"unpublished drafts" de 850+ palabras**. Es decir, **no acepta contenido ya publicado**, que es exactamente lo que hace la importacion con canonica del paso 2. **La estrategia de republicar en Medium es incompatible con la unica publicacion que tendria audiencia.**
  - **Conclusion del paso 2 de BL-012: agotado.** Las cuatro piezas no se retiran (la canonica es correcta y no hacen dano), pero **el canal no entrega autoridad de dominio ni trafico y no hay via de mejora dentro de la estrategia de republicacion**. No se republican la pagina pilar ni el activo citable.
  - **DECIDIDO por Salvador el 2026-12-14: la prueba se hace en enero, con tema de IA, y es la ultima.** Se abandona la via telecom en Medium porque no existe publicacion del sector con audiencia. Se escribe **una pieza original e inedita** para **Towards AI** (152K seguidores, boletin de 73K), por audiencia y no por backlinks, con el angulo de **agentes de IA en la RAN**, que es novedoso en esa publicacion y lo sostiene con su experiencia de campo. Es produccion de contenido nuevo, no distribucion.
  - **Criterio de evaluacion, fijado por adelantado para que en enero no se discuta:** la prueba se considera **exitosa** si se cumplen las dos condiciones: (1) la pieza es **aceptada y publicada** por Towards AI; y (2) genera **al menos 5 sesiones de referencia a `salvadoribarra.tech` medidas en GA4** en las 4 semanas siguientes a su publicacion, contra la linea base actual de **0 sesiones en 7.5 semanas**. Si la pieza es rechazada, o es aceptada pero no llega a esas 5 sesiones, **se da de baja la rama de Medium como via de autoridad y se cierra BL-012 paso 2 como INCONCLUSIVE o FAILED segun el caso**, sin reintentos.
  - **Requisitos de la pieza (de la guia de autores de Towards AI):** inedita, 850+ palabras (5 minutos de lectura), imagen propia o de banco con credito al pie, referencias numeradas [1][2] y nada de contenido copiado por encima del 10%. No admite temas de finanzas, bolsa ni cripto.
  - **Reparto de trabajo acordado:** el borrador lo prepara el agente con la voz de Salvador, el lo revisa, y el envio a la publicacion lo hace el desde su cuenta.
  - **Postura de fondo de Salvador:** es un experimento y se evalua como tal; si no funciona se aprende y se desiste en vez de seguir invirtiendo tiempo.
  - **Pendiente obsoleto detectado:** el pendiente 17 de la gobernanza pide importar `data-in-ran` en Medium; ya se publico el 2026-10-22. Retirar del snapshot.
**Registrado:** 2026-09-23 (Fase 3, auditoria de SEO/adquisicion)
**Actualizacion 2026-11-14 (auditoria estrategica):** la medicion y el formato de los posts de LinkedIn pasan a BL-021; la cola de Medium (solo posts ya ampliados o que no se van a consolidar) y los articulos invitados quedan en el plan de la auditoria.

**Observation:** El dominio `salvadoribarra.tech` tiene aproximadamente 7 meses de antiguedad (primer commit del repositorio: 2026-02-04) y, hasta donde esta auditoria puede verificar con las herramientas disponibles (Search Console, GA4, PSI -- ninguna mide backlinks de terceros), no hay evidencia de un perfil de enlaces externos hacia el sitio.

**Evidence:** Fecha del primer commit verificada en el historial de git. GA4 (2026-06-21 a 2026-09-21, `sessionDefaultChannelGroup`) muestra 102 sesiones "Direct", 12 "Organic Search" y 2 "Organic Social" en 3 meses -- ningun canal de "Referral" (enlaces desde otros sitios) aparece en absoluto, lo cual es consistente con (aunque no prueba de forma concluyente) un perfil de backlinks minimo o nulo.

**Impact:** Alto, pero de plazo largo. Este es el matiz mas importante a compartir sobre el diagnostico de Salvador (ver seccion de respuesta al punto 4, mas abajo): incluso si BL-008 a BL-011 se implementan perfectamente, es razonable esperar que un dominio de 7 meses sin backlinks tarde varios meses adicionales en escalar posiciones para terminos B2B tecnicos competitivos, independientemente de la calidad del contenido on-page. No es un defecto corregible con un cambio de codigo.

**Recommendation:** Complementar el trabajo on-page con una estrategia de autoridad externa: (1) enlazar desde los posts de LinkedIn (donde Salvador ya publica cada Insight, segun el campo `linkedinUrl`) hacia la version del sitio, en vez de que el contenido viva solo nativamente en LinkedIn; (2) buscar oportunidades de contribucion/mencion en publicaciones o directorios reconocidos del sector RAN/O-RAN/5G; (3) considerar que la ventana de tiempo esperada para ver movimiento en posicionamiento por autoridad de dominio se mide en meses, no en semanas -- ajustar expectativas de medicion de KPI en consecuencia.

**Priority:** Alta (estrategica), pero fuera del ciclo normal de "experimento de codigo" de este proyecto.

**Risk:** N/A -- no es un cambio tecnico.

**Reusability:** N/A.

---

## BL-013 -- Hoja de estilos de Google Fonts bloqueando el render (780ms estimados)

**Status:** Cerrado -- EXP-015 KEEP (2026-10-16, PR #12, merge e61f72c): Google Fonts fuera de render-blocking; FCP movil 2.9 s -> 1.8 s, score 75 -> 82; LCP movil 4.5 s -> 4.3 s (marginal). Promovido a EXP-015 el mismo dia (aprobado por Salvador: autoalojar fuentes; rama feat/self-host-fonts). Antes: abierto -- pendiente de priorizacion (candidato ya identificado durante el cierre de EXP-008, formalizado ahora)
**Registrado:** 2026-09-23 (formalizado durante Fase 3; identificado originalmente el 2026-09-23 al cerrar EXP-008)

**Observation:** Tras resolver el render-blocking de `gtag.js` en EXP-008, el audit `render-blocking-insight` de PageSpeed Insights sigue mostrando la hoja de estilos de Google Fonts como recurso render-blocking, con un ahorro estimado de 751-780ms. El LCP movil del homepage se mantuvo sin cambio (4.4s) tras EXP-008 pese a la mejora de FCP, lo que sugiere que este recurso podria estar co-bloqueando el elemento LCP (el `<h1>` del titular).

**Evidence:** Documentado en `experiments/EXP-008-gtag-async.md` (seccion Evidence) y en `claude/pagespeed-insights-readonly-access.md` (Project doc), medicion de produccion del 2026-09-23.

**Impact:** Medio para performance/UX; indirecto para SEO (Core Web Vitals es un factor de posicionamiento menor, pero no es la causa principal del problema de adquisicion diagnosticado en esta sesion -- ver respuesta al punto 4).

**Recommendation:** Evaluar la tecnica `media="print" onload="this.media='all'"` para la hoja de estilos de Google Fonts, o alternativamente autoalojar (`self-host`) las fuentes para eliminar la dependencia de un origen externo.

**Priority:** Media.

**Risk:** Bajo.

**Reusability:** N/A (fix especifico de este recurso).

## BL-014 -- Las visitas de verificacion de Salvador cuentan en GA4 como trafico normal [CERRADO -- KEEP via EXP-018]

**Status:** Cerrado 2026-10-25 con decision KEEP de EXP-018 (PR #15, merge 3159af4). **Iteracion 2026-11-02:** el UA de PSI ya no trae `Chrome-Lighthouse` (Reporte-SEO-2026-10-30); se agrega `?no_ga=1` (rama `feat/psi-no-ga`, sin push) y el script de PSI lo usa por defecto. GA4: 0 hits de PSI registrados del 2026-09-24 al 2026-10-31 (correccion 0); detalle en EXP-018. Salvador activo `?internal=on` en sus navegadores de computadora y celular el 2026-10-24; produccion verificada con 0 hits desde navegador marcado. Antes: Promovido a EXP-018 el 2026-10-24 (rama `feat/internal-traffic-optout`, pendiente de push/Deploy Preview). Metodo aprobado por Salvador el 2026-10-23 (aprobacion explicita de cambio de analitica): opcion 1b -- interruptor persistente por navegador (`?internal=on` / `?internal=off`, marca local que activa `ga-disable-G-Q023R5XBS1` antes de `gtag('config')`), mas exclusion de visitas con user agent de Lighthouse/PageSpeed. Implementacion pospuesta por Salvador al 2026-10-24 (pendiente de crear EXP). Antes: Abierto -- punto para la evaluacion de la proxima semana.
**Registrado:** 2026-10-16

**Observation:** Salvador visita su propio sitio para verificar actualizaciones (despues de deploys, contenido nuevo, etc.). Esas visitas cargan GA4 igual que las de cualquier visitante, por lo que inflan `page_view`, `session_start`, `first_visit` y los canales (probablemente "Direct").

**Evidence:** `src/components/GoogleAnalytics.astro` configura `gtag('config', 'G-Q023R5XBS1')` sin ninguna exclusion de trafico interno. Volumen de contexto del checkpoint del 2026-10-16 (desde 2026-09-24): 102 `page_view`, 45 `session_start`, 36 sesiones Direct. Con un volumen tan bajo, unas pocas visitas propias pueden ser una fraccion relevante; con los datos actuales **no se puede cuantificar** cuantas son de Salvador (GA4 no lo distingue de forma retroactiva). Las validaciones del agente ya evitan GA4 (fetch desde una pestana de sitemap o la bandera `ga-disable` puesta en la consola antes de cargar).

**Impact:** Medio para la calidad de los KPI de contexto (Tier 2/Tier 3, trafico, canales). Nulo para Tier 1 mientras Salvador no envie formularios ni descargue el CV en sus pruebas (hoy ambos en 0). Si llega a probar esos flujos en produccion sin exclusion, contaminaria directamente el KPI principal.

**Recommendation (opciones a discutir):**
1. **Opt-out en sus navegadores.** (a) Complemento oficial de Google "Google Analytics Opt-out" en los navegadores de escritorio: sin tocar el sitio, pero bloquea GA en todos los sitios y no cubre el celular. (b) Hacer persistente la bandera `ga-disable-G-Q023R5XBS1` con una marca local (p. ej. visitar una URL especial una vez y guardar un indicador en el navegador): cubre tambien el celular, pero requiere un cambio de codigo en `GoogleAnalytics.astro` (cambio de configuracion de analitica -> requiere aprobacion explicita).
2. **Filtro de trafico interno por IP en GA4** (regla "internal traffic" en el flujo de datos + filtro de datos activado). Sin tocar el sitio, pero es cambio de configuracion de GA4 (requiere aprobacion y lo hace Salvador en la interfaz; la cuenta de servicio es solo lectura). Limitaciones: si la IP de su proveedor es dinamica, o navega con datos moviles, el filtro deja de aplicar; solo actua hacia adelante, no limpia datos pasados. Conviene probar primero en modo "Prueba" antes de "Activo".
Pueden combinarse (p. ej. 1a en escritorio + 2 en casa). Pregunta abierta para la evaluacion: si las corridas de PageSpeed/Lighthouse generan hits en GA4 (no verificado). Respuesta 2026-11-02: no se registran en GA4 (0 coincidencias en las 4 ventanas de corridas documentadas; ver EXP-018, iteracion 2026-11-02).

**Priority:** Media (barata; mejora la confiabilidad de los datos sobre los que se toman decisiones).

**Risk:** Bajo. Opcion 1b toca codigo de analitica (riesgo de dejar de medir a visitantes reales si se implementa mal; se valida en Deploy Preview).

**Reusability:** Alta: todo tenant necesita excluir el trafico propio; el patron (opt-out persistente o filtro por IP) es reutilizable.

---

## BL-015 -- El sitemap y los datos estructurados no reflejan actualizaciones sustanciales de un post [CERRADO -- KEEP via EXP-017]

**Status:** Cerrado 2026-10-23 con decision KEEP de EXP-017 (PR #14, merge 70ed7f0; `data-in-ran/` con `lastmod` y `dateModified` 2026-10-23 en produccion, sitemap reenviado 2026-10-24T04:01:56Z). Antes: Promovido a EXP-017 el 2026-10-23 (aprobado por Salvador: "actualizalo... si no es complicado, no rompe nada, no hay riesgos, adelante"). Rama `feat/updated-date`, pendiente de push/Deploy Preview.
**Registrado:** 2026-10-23 (detectado al verificar EXP-016 en produccion)

**Observation:** Tras ampliar `data-in-ran` (EXP-016), el `lastmod` del sitemap siguio en 2026-04-02 porque se deriva de `pubDate` (BL-004), y el JSON-LD `BlogPosting` no tiene `dateModified`. Google no recibe una senal explicita de que el contenido cambio.

**Recommendation:** Campo opcional `updatedDate` en el schema de insights. Si existe: `lastmod` del sitemap, `dateModified` del JSON-LD y una etiqueta visible "Updated <fecha>" en el post. `pubDate` no cambia (fecha original, orden del listado, `datePublished`). Se descarto modificar `pubDate`: alteraria el orden del listado y declararia una fecha de publicacion falsa.

**Priority:** Media (bajo costo, habilita la medicion de EXP-016 y de futuras ampliaciones de BL-011).

**Risk:** Bajo. Campo opcional: los posts sin `updatedDate` conservan su comportamiento (dateModified = pubDate, mismo lastmod). Regla de uso: solo ante cambios sustanciales de contenido, nunca para "refrescar" fechas sin cambios reales.

---

## BL-016 -- Doble `<h1>` en todos los posts de Insights

**Status:** Abierto -- pendiente de priorizacion
**Registrado:** 2026-10-23 (hallazgo colateral del Quality Gate de EXP-016)
**Actualizacion 2026-11-14 (auditoria estrategica):** la revision actual cuenta 158 posts con dos `<h1>` y 1 con tres, y `/insights/` sin `<h1>`. Se propone resolverlo en la plantilla, sin editar los archivos, junto con BL-026.

**Observation:** Los 147 posts renderizan dos `<h1>`: el layout pinta `title` como `<h1>` y el cuerpo Markdown repite `# titulo`.

**Recommendation:** Quitar el `# titulo` del Markdown de los posts (o degradarlo en el render). Cambio masivo de contenido: validar en Deploy Preview que no se pierde ningun titulo.

**Priority:** Baja-Media (senal on-page menor; no rompe nada).

**Risk:** Bajo, pero toca 147 archivos: hacerlo en un PR propio, separado de experimentos con KPI.

## BL-017 -- Trafico automatizado de centros de datos (EE.UU., user agent reducido) contado en GA4 como visitas Direct al homepage

**Status:** Abierto. Registrado 2026-11-02 durante la iteracion de EXP-018 (analisis de solo lectura). Sin accion todavia; pendiente de decision de Salvador.
**Registrado:** 2026-11-02
**Actualizacion 2026-11-14 (auditoria estrategica):** el 2026-11-11 aparecio un patron adicional (18 sesiones Direct desde Singapur y China, Windows, un post distinto por sesion, 0 s) que el criterio original no cubre. Salvador aprobo ampliar el criterio de lectura del checkpoint semanal para descontarlo, sin filtrar nada en GA4.

**Observation:** Entre el 2026-09-24 y el 2026-10-31, GA4 registra visitas Direct al homepage desde centros de datos de EE.UU. Su navegador reporta una version reducida (`Chrome 152/154/155/156.0.0.0`), sin modelo de dispositivo y a veces sin ciudad. No son PSI (no coinciden con ninguna corrida ni con su perfil) y `?no_ga=1` / `?internal=on` no las filtran.

**Evidence:** GA4 Data API, `dateHourMinute` + dispositivo/navegador/ciudad (detalle en EXP-018, iteracion 2026-11-02). Casos: San Jose 2026-10-10 23:19 y 2026-10-27 06:18/07:24/07:41 (1600x1200, Chrome 154.0.0.0); 2026-10-30 12:36 (Windows 10, 1920x1080, Chrome 155/152.0.0.0, 4 `page_view` / 3 `session_start`); The Dalles 2026-10-31 07:04 (1280x1280, Chrome 156.0.0.0). En total 9 `page_view` / 8 `session_start` de 122/63. Dudoso, aunque no incluido en ese total: 2026-10-14 21:02 (EE.UU., Chrome 142, 4/2).

**Impact:** Bajo en volumen absoluto, pero relevante en proporcion. Desde el corte de EXP-018 (2026-10-24) el trafico real es muy bajo, asi que estas visitas inflan `session_start`, `first_visit` y el canal Direct. No afectan Tier 1 (0 eventos de conversion en esos hits).

**Recommendation (opciones a discutir):**
1. No hacer nada y descontarlo en los reportes con el mismo criterio heuristico (barato, pero manual).
2. Explorar en GA4 (interfaz, cambio de configuracion de Salvador) si un filtro de datos o una exclusion de referencias/IP aplica; la cuenta de servicio es solo lectura.
3. Agregar al checkpoint semanal un conteo informativo de "visitas sospechosas de centro de datos" con el criterio de arriba, sin filtrar nada.

**Priority:** Baja.

**Risk:** Bajo. Cualquier filtro mal definido podria excluir visitantes reales (p. ej. usuarios corporativos con Chrome reducido); por eso la opcion 3 es la menos riesgosa.

**Reusability:** Alta. El cruce por minuto y huella de dispositivo (`dateHourMinute` + `deviceCategory`/`screenResolution`/`browserVersion`/`city`) sirve para auditar cualquier fuente de trafico no humano en otros tenants.

---

## BL-018 -- Eventos intermedios de analitica: no se mide el clic del hero, la apertura del modal del CV ni la llegada a la seccion de contacto [PROPUESTO -- aprobado en concepto, pendiente de implementar como EXP-019 fase A]

**Status:** Propuesto. Concepto y alcance aprobados por Salvador el 2026-11-14; la implementacion sigue el flujo normal de gobernanza (rama, Quality Gate, Deploy Preview, PR).
**Registrado:** 2026-11-14 (auditoria estrategica 2026-11, hallazgos C-4, R-1 a R-3)

**Observation:** Con el trafico actual, la conversion Tier 1 seguira cerca de cero, y hoy no existe ningun evento que mida pasos previos a ella: el clic del boton principal del hero (EXP-001 nunca pudo medir su KPI), la apertura de la ventana del CV (EXP-003) ni la llegada a la seccion de contacto.

**Evidence:** Revision de EXP-001 a EXP-003 y diagnostico de conversion de la auditoria (detalle en la carpeta de auditoria, fuera de git).

**Impact:** Alto como habilitador: sin estos eventos no se puede evaluar ningun cambio de conversion con tan poco trafico.

**Recommendation:** Eventos GA4 `mailto_click`, `cv_modal_open`, `contact_section_view` y `post_cta_click` (este ultimo queda listo para BL-019). Sin cambiar textos, diseno ni los eventos tier1 existentes; con la exclusion de trafico propio de EXP-018 intacta. Dos semanas de linea base antes de BL-019.

**Priority:** Alta.

**Risk:** Bajo (analitica). Probar que cada evento se dispara una vez y ninguno con la marca interna.

**Reusability:** Alta. El patron de eventos intermedios sirve para cualquier sitio con trafico bajo.

---

## BL-019 -- Los posts, que son la pagina de entrada de la mayoria de los visitantes, no ofrecen ningun camino al contacto [PROPUESTO -- EXP-019 fase B]

**Status:** Propuesto. Texto del bloque aprobado por Salvador el 2026-11-14 (version A). Depende de BL-018 (2 semanas de linea base) y del cierre de EXP-016.
**Registrado:** 2026-11-14 (auditoria estrategica 2026-11, hallazgo C-1)

**Observation:** Aproximadamente 5 de cada 6 visitantes reales entran por un post y la plantilla de posts no incluye autor ni llamada a la accion.

**Evidence:** GA4, ventana 2026-10-25 a 2026-11-11, con el trafico automatizado descontado (detalle en la carpeta de auditoria).

**Impact:** Alto: multiplica las oportunidades de conversion sin una visita adicional.

**Recommendation:** Bloque de autor y disponibilidad al final de cada post, con botones "Request my CV" (abre la ventana existente) y "Get in touch" (a `/#contact` hasta que exista BL-020). Ventana de 6 a 8 semanas con criterios mecanicos (clics en el bloque), no con tasas de conversion.

**Priority:** Alta.

**Risk:** Bajo-medio: cambia la plantilla de los 159 posts. Validar en Deploy Preview rendimiento y que no tape contenido.

**Reusability:** Alta.

---

## BL-020 -- El sitio no dice para que roles o colaboraciones esta disponible su autor [PROPUESTO -- EXP-020]

**Status:** Propuesto. Audiencia decidida el 2026-11-14: empleadores y colaboraciones conjuntas. Detalles (roles, modalidad, disponibilidad) pendientes de Salvador. Depende de la primera ventana de BL-019.
**Registrado:** 2026-11-14 (auditoria estrategica 2026-11, hallazgos C-3 y E-3)

**Observation:** Ninguna pagina explica que tipo de rol o colaboracion se busca ni como iniciar el contacto.

**Evidence:** Diagnostico de conversion y comparacion con referentes de la auditoria.

**Impact:** Alto a medio plazo; sin oferta, el bloque de BL-019 no tiene a donde llevar al lector.

**Recommendation:** Pagina "trabajar conmigo" con primer paso concreto (pedir el CV o conversar sobre un rol o proyecto). KPI: descargas de CV y contactos de tipo colaboracion.

**Priority:** Alta, secuenciada despues de BL-019.

**Risk:** Medio: son afirmaciones profesionales; toda redaccion requiere aprobacion de Salvador.

**Reusability:** Media.

---

## BL-021 -- Los enlaces de LinkedIn al sitio no se pueden medir y los posts de LinkedIn sustituyen al del sitio en lugar de llevar a el [PROPUESTO]

**Status:** Propuesto. Convencion y checkpoint semanal v8 aprobados en concepto el 2026-11-14; falta probar los UTM antes de adoptarlos.
**Registrado:** 2026-11-14 (auditoria estrategica 2026-11, hallazgos D-1 y D-2; ampliacion de BL-012)

**Observation:** Desde que GA4 excluye el trafico propio llego una sola sesion desde linkedin.com en 21 dias, a pesar de publicar casi cada post del sitio.

**Evidence:** GA4, 2026-10-25 a 2026-11-14.

**Impact:** Medio. Es el canal con audiencia existente.

**Recommendation:** (1) Enlaces con `utm_source=linkedin&utm_medium=social&utm_campaign=...` tras probar que no interfieren con el canonical, la redireccion a la forma con diagonal ni la exclusion de trafico propio. (2) Formato de post con una pieza que solo vive en el sitio y el enlace en el primer comentario. (3) Checkpoint semanal v8 con indicadores adelantados y el ruido descontado.

**Priority:** Alta (costo casi nulo).

**Risk:** Bajo.

**Reusability:** Alta.

---

## BL-022 -- Defectos visibles en posts publicados [PROPUESTO]

**Status:** Propuesto. Cada correccion requiere aprobacion explicita antes de editar.
**Registrado:** 2026-11-14 (auditoria estrategica 2026-11, hallazgos P-5 y S-8)

**Observation:** Varios posts muestran un error de edicion: descripcion de otro post, descripcion en otro idioma o de 17 caracteres, erratas en titulos, parrafos o subtitulos rotos, un parrafo duplicado y una etiqueta cortada. Seis de siete posts con URL que no corresponde al contenido tienen ademas una descripcion que no corresponde.

**Evidence:** Lectura de los cuerpos de los 159 posts (detalle por post en la carpeta de auditoria).

**Impact:** Bajo-medio en busqueda, medio en credibilidad ante un visitante profesional.

**Recommendation:** Un solo lote de mantenimiento, sin cambiar el sentido de ningun texto ni afirmaciones profesionales. Las comprobaciones (descripcion duplicada, idioma, encabezados mal formados) se pueden automatizar en el Quality Gate. Decision aparte: unificar la cifra de anos de experiencia entre posts. **RESUELTA el 2026-12-06: ver BL-030**, que fija el estandar y se lleva el retrofit de los dos posts afectados.

**Priority:** Media.

**Risk:** Bajo (contenido). Viaja con el siguiente deploy de contenido.

**Reusability:** Media.

---

## BL-023 -- Pilar 1 (de SON a rApps): demanda de "closed loop automation" sin camino a un contenido de SON, y activo citable [PROPUESTO]

**Status:** Propuesto. Pagina pilar `net-automation-maturity` y activo citable (opcion B, matriz de conflictos con arbitro de precedencia) decididos el 2026-11-14. El activo requiere verificar referencias de normas y una revision tecnica independiente antes de publicarse. No empezar antes del cierre de EXP-016.
**Registrado:** 2026-11-14 (auditoria estrategica 2026-11, hallazgos P-1 y P-2)

**Observation:** Las consultas de "closed loop automation" llegan casi todas a un post de network slicing que no enlaza al tema de SON, y el catalogo casi no tiene enlazado interno.

**Evidence:** Search Console, 16 meses, cruce consulta-pagina.

**Impact:** Alto para el posicionamiento profesional; los clics tardaran porque la posicion actual es cercana a 60.

**Recommendation:** Enlace desde `network-slicing-automation` (registrar en el ledger de EXP-011), estructura de pagina pilar, malla de enlaces entre satelites y publicacion del activo. Amplia BL-010 por pilar.

**Priority:** Alta.

**Risk:** Bajo-medio. Toca un post bajo medicion en EXP-011: registrar el cambio alli.

**Reusability:** Alta.

---

## BL-024 -- Pilar 2 en espanol: el unico pilar con traccion no tiene estructura propia [PROPUESTO]

**Status:** Propuesto. Independiente de EXP-016.
**Registrado:** 2026-11-14 (auditoria estrategica 2026-11, hallazgo P-4)

**Observation:** Los posts en espanol tienen la mejor posicion del sitio y una parte desproporcionada de los clics organicos, sin pagina que los agrupe.

**Evidence:** Search Console, 16 meses, por idioma del post.

**Impact:** Medio-alto: es la via mas corta a visitas organicas.

**Recommendation:** Ampliar `link-budget-la-ecuacion` con ejemplo numerico, H2/H3 e indice en espanol que enlace a los posts del pilar. Mantener un post en espanol de cada tres. Cifras tecnicas con fuente o marcadas como ejemplo.

**Priority:** Alta.

**Risk:** Bajo.

**Reusability:** Media.

---

## BL-025 -- Identidad del homepage: imagen para compartir inexistente y sin datos estructurados de persona [PROPUESTO]

**Status:** Propuesto. Salvador aporta la imagen y confirma cargo y perfiles.
**Registrado:** 2026-11-14 (auditoria estrategica 2026-11, hallazgos S-2, S-3, S-11 y R-5)

**Observation:** La imagen `og:image` del homepage responde 404, el homepage no declara una entidad `Person` y los posts declaran un autor sin enlace a ella.

**Evidence:** Peticiones HTTP a produccion y HTML generado (2026-11-12).

**Impact:** Medio: la busqueda por nombre y el enlace compartido son el primer contacto de un reclutador.

**Recommendation:** Imagen de 1200x630, JSON-LD `Person` con `sameAs` y autor de `BlogPosting` enlazado a ella. Medir con la prueba de resultados enriquecidos y la vista previa al compartir.

**Priority:** Media-alta.

**Risk:** Bajo.

**Reusability:** Alta.

---

## BL-026 -- Todas las paginas declaran `lang="es"` aunque la mayoria esta en ingles [PROPUESTO]

**Status:** Propuesto. No empezar antes del cierre de EXP-016; hacerlo en un deploy propio.
**Registrado:** 2026-11-14 (auditoria estrategica 2026-11, hallazgo S-1)

**Observation:** El atributo `lang` del HTML es siempre espanol. Ningun post es traduccion de otro, por lo que `hreflang` no aplica.

**Evidence:** HTML generado; clasificacion de idioma de los 159 posts. **Reconfirmado el 2026-12-07** en el Deploy Preview #25: las cuatro piezas nuevas del lote 3, tres de ellas en ingles, salen con `lang="es"`, igual que los posts antiguos. El atributo esta escrito a mano en `src/layouts/MainLayout.astro` (linea 40), asi que entra en el defecto toda pagina nueva sin excepcion.

**Impact:** Medio-bajo.

**Recommendation:** `lang` por post resuelto en la plantilla, sin editar los archivos. Combinar con la correccion de BL-016 en el mismo cambio de render. **Y con BL-031**, que es el otro defecto de idioma del mismo render y se arregla en la misma pasada.

**Priority:** Media.

**Risk:** Bajo.

**Reusability:** Alta.

---

## BL-027 -- Sin menu en movil y el formulario de contacto queda a unas 112 pantallas del inicio [PROPUESTO -- aplazado]

**Status:** Propuesto, sin fecha. Aplazado a proposito: cambiar el enlazado del homepage altera tambien la senal de SEO hacia los posts y conviene medirlo despues de BL-019.
**Registrado:** 2026-11-14 (auditoria estrategica 2026-11, hallazgos C-2 y S-6)

**Observation:** En movil no hay menu y el formulario esta debajo de las tarjetas de todos los posts.

**Evidence:** Revision del layout y de la longitud del homepage.

**Impact:** Medio.

**Recommendation:** Menu movil y homepage mas corto (posts destacados y enlace a `/insights/`).

**Priority:** Media.

**Risk:** Medio: cambio visual y de enlazado.

**Reusability:** Media.

---

## BL-028 -- Sin seguimiento del consumo de creditos de Netlify por categoria [PROPUESTO]

**Status:** Propuesto. Lo ejecuta Salvador en cada revision quincenal (ve el panel).
**Registrado:** 2026-11-14 (auditoria estrategica 2026-11, hallazgo R-2)

**Observation:** La gobernanza pide un total por categoria en cada revision, pero los experimentos de imagenes y rendimiento nunca registraron el consumo posterior.

**Evidence:** Revision de EXP-004a, EXP-004b y EXP-006.

**Impact:** Medio: protege el presupuesto y permite cerrar con su KPI los experimentos cuyo objetivo fue ancho de banda.

**Recommendation:** Anotar en el ledger de cada revision quincenal los creditos por categoria (deploys, ancho de banda, solicitudes) del periodo.

**Priority:** Media.

**Risk:** Ninguno.

**Reusability:** Alta.

---

## BL-029 -- 45 posts repiten una idea que otro ya cubre [PROPUESTO -- por pilar]

**Status:** Propuesto. Cada consolidacion con redireccion 301 requiere aprobacion y verificar antes el comportamiento del servidor.
**Registrado:** 2026-11-14 (auditoria estrategica 2026-11, hallazgo P-3)

**Observation:** 45 posts se pueden consolidar en 27 posts base, y hay dos series de cinco partes sin enlaces entre si.

**Evidence:** Clasificacion de los 159 posts (detalle y destino de cada uno en la carpeta de auditoria).

**Impact:** Medio. Los grupos con mas impresiones y peor posicion son Cloud RAN, energia y Massive MIMO.

**Recommendation:** Consolidar al ampliar cada pagina pilar, conservando los enlaces de LinkedIn de los posts recientes.

**Priority:** Media.

**Risk:** Medio (redirecciones).

**Reusability:** Alta.


## BL-030 -- Estandar de la cifra de anos de experiencia [DECIDIDO, retrofit PROPUESTO]

**Status:** El estandar queda **DECIDIDO y vigente** desde el 2026-12-06 para todo contenido nuevo. El retrofit de los dos posts afectados queda propuesto, de baja prioridad.
**Registrado:** 2026-12-06 (sesion en vivo con Salvador; se desprende de BL-022 y del pendiente 9 de la v1.36)

**Observation:** La afirmacion de anos de experiencia estaba escrita a mano en 11 lugares, con tres formas distintas: "over / more than two decades" en 8 (bloque de autor `PostAuthorBlock.astro`, schema del homepage `index.astro` y 6 posts en ingles), "mas de 25 anos" en 2 posts en espanol (`errores-mas-caros`, `los-3-errores`) y "mas de dos decadas" en 1 (`buen-consultor`).

**Evidence:** Busqueda en `src/` del 2026-12-06. Trayectoria aclarada por Salvador el mismo dia: **telecomunicaciones desde 2000**, y wireless desde esa fecha contando enlaces de microondas punto a punto; **RAN / RF de manera formal desde 2005-2006**. De ahi, dos lecturas validas: ~26 anos en telecomunicaciones y ~20-21 anos en RAN/RF.

**Impact:** Medio en credibilidad. El defecto de los dos posts en espanol no es solo de consistencia: su propio alcance declarado es "optimizacion de redes moviles" y "diseno y optimizacion de redes moviles", es decir RAN/RF, donde la cifra real es ~20-21 anos. **"Mas de 25 anos" sobreafirma dentro de su propio alcance**, y no solo discrepa del resto del sitio.

**Decision (estandar vigente):** Usar **"more than two decades" / "mas de dos decadas"** en todo contenido nuevo, bloque de autor, schema y biografias, incluido el activo citable, que ya la usa y no requiere cambio. Tres razones:
1. **Es la unica forma verdadera bajo las dos lecturas**, la de telecomunicaciones y la de RAN/RF. Cualquier cifra concreta es exacta solo en una de las dos y sobreafirma en la otra.
2. **Cero mantenimiento.** Una cifra exacta obliga a actualizarla cada ano en todos los lugares donde aparece; esta no caduca.
3. **Limita la inferencia de edad** mientras la busqueda de posicion sigue activa, consideracion que Salvador puso explicitamente sobre la mesa. Un ano de inicio o una cifra alta permiten aproximarla.
El cuerpo del activo citable ya acredita la trayectoria con detalle operativo verificable (la plataforma de 2014 a 2024, cinco vendors), que pesa mas que una cifra en una linea de biografia.

**Recommendation (retrofit, baja prioridad):** Cambiar "mas de 25 anos" por "mas de dos decadas" en `errores-mas-caros` y `los-3-errores`. Dos ediciones de prosa, sin tocar el sentido del texto. Salvador decidio el 2026-12-06 **no corregirlos ahora**: el estandar aplica de hoy en adelante y el retrofit espera a un lote de contenido con holgura. Viaja con BL-022 cuando ese lote se arme.

**Mejora relacionada, aparte del retrofit:** la frase vive escrita a mano en 11 archivos, y por eso se desincronizo. Vale la pena extraer la de los elementos estructurales (`PostAuthorBlock.astro` y el schema de `index.astro`) a una constante unica y referenciarla, para que una decision futura de este tipo se aplique en un solo lugar. La prosa de los posts seguira embebida por naturaleza.

**Priority:** Baja para el retrofit. El estandar ya rige y no requiere deploy.

**Risk:** Bajo (contenido). Ninguna correccion cambia una afirmacion profesional a la baja respecto de la realidad; la acerca a ella.

**Reusability:** Alta. El patron de una sola fuente de verdad para afirmaciones profesionales sirve para cualquier dato repetido en el sitio.


## BL-031 -- Los dos enlaces de retorno de un post estan en idiomas distintos [PROPUESTO]

**Status:** Propuesto. Correccion de plantilla, sin tocar el contenido de ningun post.
**Registrado:** 2026-12-07 (validacion del Deploy Preview #25, lote 3)

**Observation:** Cada post muestra dos enlaces de vuelta al listado y cada uno esta en un idioma fijo y distinto: el de arriba dice "Back to Insights" y el del pie "Volver a Insights". No depende del idioma del post, asi que **siempre uno de los dos esta en el idioma equivocado**: en un post en ingles desentona el del pie, y en uno en espanol el de la cabecera.

**Evidence:** `src/pages/insights/[slug].astro`, lineas 77 y 168, las dos cadenas escritas a mano. Comprobado el 2026-12-07 sobre el Deploy Preview #25 en siete paginas, cuatro nuevas y tres anteriores (`blast-radius-ran-automation`, `rollback-cost-ran-automation`, `closed-loop-readiness-scorecard`): las siete devuelven el mismo par mezclado. Es un defecto preexistente, ya en produccion, no introducido por el lote 3.

**Impact:** Bajo en busqueda, **medio en la percepcion de cuidado editorial** de un visitante profesional, que es justo el lector que el sitio quiere. Un post en ingles que remata con una etiqueta en espanol se lee como descuido, no como bilinguismo.

**Recommendation:** Resolver las dos cadenas desde la misma fuente que decida el idioma del post. Es el mismo dato que necesita BL-026 para el atributo `lang`, y vive en el mismo render, asi que **las dos entradas deben viajar juntas**: una vez que la plantilla sepa el idioma de la pieza, las dos correcciones son de una linea cada una. Hacerlas por separado significa resolver dos veces el mismo problema de fondo.

**Priority:** Baja por si sola; **media si se arrastra con BL-026**, que ya esta en media.

**Risk:** Bajo. Cambio de plantilla sin efecto en URLs, datos estructurados ni contenido.

**Reusability:** Alta. El mecanismo que fije el idioma por pieza sirve para cualquier cadena de interfaz que el sitio tenga que decir en los dos idiomas.

## BL-032 -- Destacar el activo citable en el listado o el homepage [EN CURSO]

**Status:** En curso. Diseno aprobado por Salvador el 2026-12-09 (bloque propio sobre la rejilla, homepage y /insights). Implementado en la rama `feat/bl-032-activo-destacado`, medido como **EXP-023**.
**Registrado:** 2026-12-07 (decision de visibilidad del activo citable, v1.37 (5))

**Observation:** El activo citable `ran-automation-conflict-matrix` es cualitativamente distinto de un post normal: matriz normativa con referencias verificadas, checklist de 16 puntos y practica de campo atribuida. Salvador lo describe como "remarkable" frente al resto del catalogo y no quiere que se diluya con las publicaciones de las semanas siguientes. **Hoy el sitio no tiene forma de destacarlo.**

**Evidence:** Revision del 2026-12-07. El schema de `insights` en `src/content/config.ts` no declara ningun campo de destacado; `src/components/InsightsFeed.astro` linea 6 ordena unica y estrictamente por `pubDate` descendente y mapea todo el listado sin excepciones. Con una pieza por semana, el activo queda fuera de la primera pantalla en pocas semanas.

**Impact:** Medio. El activo es la pieza que debe recibir y retener la demanda del pilar 1; perder su visibilidad en el listado desperdicia el unico canal que hoy rinde (busqueda organica: 1,632 impresiones contra 1,251 de LinkedIn, y 3 clics contra 0).

**Recommendation:** Campo opcional `featured: z.boolean().optional()` en el schema de `insights`, y en `InsightsFeed.astro` ordenar primero por `featured` y luego por `pubDate` descendente, de modo que el comportamiento actual no cambie para ningun post que no lo declare. Opcionalmente, un bloque en el homepage que lo presente con su descripcion. **Alternativa descartada por ahora:** crear una seccion nueva para una sola pieza, que es prematuro y agrega riesgo (ver BL-034 para cuando haya 2 o 3).

**Priority:** Media. Despues de publicar, no antes.

**Risk:** Bajo. El campo es opcional y el orden degrada al comportamiento actual si nadie lo usa. Cambia una plantilla compartida, asi que entra con validacion de Deploy Preview.

**Reusability:** Alta. Sirve para cualquier activo citable futuro.

## BL-033 -- Version descargable en PDF del activo citable, con evento GA4 [EN CURSO]

**Status:** En curso. Diseno aprobado por Salvador el 2026-12-09. Implementado en la rama `feat/bl-033-field-kit`; se mide como KPI secundario de **EXP-023**, sin ledger propio.
**Registrado:** 2026-12-07 (formato hibrido aprobado, v1.37 (7))

**Implementacion (2026-12-09):**
- **Archivo:** `public/assets/field-kit/ran-automation-conflict-matrix-field-kit.pdf` (90 KB), servido en `/assets/field-kit/`. PDF de **8 paginas, tamano Carta**.
- **Sin verja de correo:** enlace directo con atributo `download`.
- **Dos puntos de descarga** en el post, solo si su frontmatter declara `fieldKit` (campo opcional nuevo del schema): una linea discreta antes del texto, debajo de la portada, y una tarjeta al cierre, antes del bloque de autor. Componente `FieldKitDownload.astro`.
- **Evento GA4 secundario `field_kit_download`**, `event_category: Content_Engagement`, `event_label` = slug del post. **Sin prefijo `tier1_`** por decision de Salvador, para no contaminar la serie Tier 1. Un solo manejador para los dos botones; respeta el opt-out de EXP-018 (`?no_ga=1`) y la descarga funciona aunque `gtag` no exista.

**Observation:** Salvador quiere que el activo se perciba como un entregable, "como si fuera un documento, un libro, un ebook", no solo como una pagina mas. La idea original incluia portada, vista propia y descarga a cambio de correo. **La verja se descarto** (ver BL-034 y v1.37 (8)); lo que se conserva es la sensacion de entregable.

**Evidence:** Precedente propio: el CV esta detras de una verja de correo y lleva **0 descargas en 11 semanas**, con ~10 visitantes reales al mes. A esa escala una verja captaria casi cero y, en esta pieza, romperia su razon de ser: que se indexe, se enlace y se cite.

**Impact:** Medio en percepcion de valor y medio en medicion. Da un segundo evento intermedio en una pagina que hoy solo tendria lectura, y refuerza el camino que EXP-019 fase A abrio.

**Recommendation:** Formato hibrido en cuatro partes:
1. La pagina completa queda **abierta e indexable** en Insights. Nada del contenido se mueve detras de nada.
2. Dentro de ella, un **PDF descargable con portada y diseno cuidado**, con la matriz de conflictos y el checklist de 16 puntos en formato utilizable durante una revision de diseno.
3. **Sin pedir correo.** La descarga se mide con un **evento en GA4**, al modo de `cv_modal_open`, con su `event_label` propio. La dimension `event_label` ya quedo registrada y verificada el 12-04, asi que no hay trabajo de instrumentacion pendiente.
4. El correo se pide **mas adelante**, cuando el trafico justifique una verja, y preferentemente sobre varios activos juntos (BL-034).

**Estandar de calidad (Salvador, 2026-12-07):** **"debe quedar excelso"**. Autorizado traer informacion, ejemplos y skills que hagan falta para lograrlo, con una condicion: que sean **ad hoc a lo ya implementado** y no introduzcan dependencias ajenas al stack (Astro, Netlify, el pipeline de imagenes existente).

**Priority:** Media-alta. Explicitamente **fuera del deploy de publicacion**, pero ya **no por presupuesto**: al desaparecer la restriccion de creditos el 12-07, el PDF va en un **deploy propio y separado**, que es justo lo que mantiene simple y de bajo riesgo el deploy de publicacion. Puede ir en la misma semana.

**Risk:** Bajo-medio. El PDF es un activo estatico; el riesgo real es de peso de pagina y de mantener el PDF sincronizado con la pagina si esta cambia. Conviene generarlo desde la misma fuente.

**Reusability:** Alta. El patron pagina abierta mas PDF medido sirve para todo activo citable posterior.

## BL-034 -- Seccion propia de activos citables y landing tipo ebook [IDEA, prioridad baja]

**Status:** Idea conservada a peticion explicita de Salvador el 2026-12-07, para que no se pierda al retomar el tema en semanas. **No se trabaja ahora.**
**Registrado:** 2026-12-07 (v1.37 (8))

**Observation:** Con 2 o 3 activos citables publicados, tiene sentido agruparlos en una seccion propia del sitio, al estilo "Frameworks" o "Resources", con una landing que los presente como entregables y ofrezca la descarga a cambio de correo.

**Evidence:** Hoy existe **un solo** activo de este tipo, aun sin publicar. El trafico es de ~10 visitantes reales al mes y la verja del CV lleva 0 descargas en 11 semanas. Una verja a esta escala captaria casi cero, y aplicada al activo romperia la indexacion, el enlazado y el envio de trafico desde LinkedIn, que son su razon de ser.

**Impact:** Alto cuando se cumplan las condiciones; nulo o negativo si se adelanta.

**Recommendation:** Revisar esta entrada cuando se cumplan **las dos condiciones**: (a) existen 2 o 3 activos citables publicados, y (b) el volumen de visitantes calificados justifica una verja, es decir, cuando la restriccion que manda haya dejado de ser adquisicion. Entonces evaluar seccion propia, landing con portadas y captura de correo por descarga. Mientras no se cumplan, cada activo nuevo sigue el patron de BL-033: pagina abierta mas PDF sin verja.

**Priority:** Baja. Entrada de memoria, no de ejecucion.

**Risk:** El riesgo esta en adelantarla, no en posponerla.

**Reusability:** N/A.


## BL-035 -- Tablas anchas recortadas en movil y fecha dependiente de la zona del build [RESUELTO 2026-12-08]

**Status:** Resuelto en la rama `fix/tablas-moviles-y-zona-horaria`, desplegado fuera de ciclo el 2026-12-08 por urgencia.
**Registrado:** 2026-12-08, durante la revision en local de la pagina pilar con el navegador integrado.

**Observation (1), el grave.** El contenedor de `prose` no permitia desplazamiento horizontal, asi que **las tablas mas anchas que la pantalla se recortaban en lugar de poder arrastrarse**. En movil, las columnas de la derecha quedaban inalcanzables. No se nota a simple vista porque la pagina en si no se desborda.

**Evidence.** Medido en el navegador a 375 px de ancho el 2026-12-08:
- `ran-automation-conflict-matrix`, la matriz de conflictos: tabla de **699 px dentro de un contenedor de 325 px**. Cuatro de sus seis columnas inalcanzables, incluidas referencia 3GPP, clase O-RAN y guardarrail minimo.
- `net-automation-maturity`, el mapa de preguntas: 411 px en 325 px; la tercera columna, la de los enlaces, cortada.
- `document.scrollWidth == clientWidth`: la pagina no se desborda, solo recorta el contenido de la tabla.

**Impact.** Alto y urgente. El activo citable estaba en produccion desde ese mismo dia y su post de LinkedIn salia a la manana siguiente; el trafico de LinkedIn es mayoritariamente movil, de modo que el lanzamiento habria mandado a los lectores a una matriz con mas de la mitad de sus columnas inaccesibles. Afecta a **14 posts con tabla**, no solo a estos dos.

**Fix.** Cuatro lineas en el bloque `<style>` que ya existia en la plantilla de posts: `display: block`, `width: max-content`, `max-width: 100%` y `overflow-x: auto` sobre `.prose table`. Verificado en vivo antes de commitear: en movil la matriz pasa a desplazable, 699 px accesibles dentro de 261 px visibles; en escritorio queda igual que antes, 750 px dentro de un contenedor de 846, sin desplazamiento.

**Observation (2), menor.** `pubDate` se formateaba con `toLocaleDateString` **sin** `timeZone`, mientras que `updatedDate`, tres lineas mas abajo en el mismo archivo, si lo pasaba. Como `pubDate` sin hora se interpreta como medianoche UTC, en cualquier build hecho al oeste de UTC la fecha mostrada retrocedia un dia. Produccion no estaba afectada porque Netlify construye en UTC, pero todos los builds locales de Salvador mostraban un dia menos en los 169 posts.

**Fix (2).** Se anade `timeZone: 'UTC'` a las dos llamadas que lo omitian, en `[slug].astro` y en `InsightsFeed.astro`. No es endurecimiento especulativo: alinea `pubDate` con lo que el mismo archivo ya hacia para `updatedDate`.

**Risk.** Bajo, pero toca plantillas compartidas por los 169 posts, asi que entra en su propio PR y con revision de Deploy Preview.

**Learning.** Las dos cosas llevaban tiempo ahi y ninguna aparecio en los builds ni en las revisiones de escritorio. Se encontraron al mirar la pagina en un navegador real con viewport de movil. **Un Quality Gate que solo compila no ve lo que el lector ve.**

## BL-036 -- Separadores de caracteres de dibujo, negritas haciendo de titulo y flechas de Wingdings [RESUELTO 2026-12-08, entra con el deploy del pilar 1]

**Status:** Corregido en la rama `content/i-8-pilar-1`. Viaja con el deploy de la pagina pilar del 2026-12-15. Lo detecto Salvador mirando la pagina en produccion.
**Registrado:** 2026-12-08.

**Observation (1): lineas de guiones que no son una regla.** Dos posts usaban una fila de cuarenta caracteres `─` (U+2500, dibujo de caja) como separador de seccion, heredada de cuando el texto se escribio para LinkedIn. **Markdown no los interpreta como regla horizontal** -- eso requiere `---` o `***` -- asi que los imprimia como texto. Peor: no habia linea en blanco entre el separador, el titulo en negrita y el parrafo, de modo que markdown fundia los tres en **un solo parrafo**. El lector veia la linea, el titulo y el cuerpo corriendo juntos.

**Observation (2): negritas haciendo de encabezado.** Los mismos posts no tenian ni un `##`: las secciones se marcaban con `**texto en negrita**`. Como la plantilla pinta toda negrita en teal (`prose-strong:text-teal`) y el teal es tambien el color de los enlaces, **esos titulos parecian enlaces y no lo eran**. Ademas no generaban estructura de encabezados para buscadores ni para lectores de pantalla.

**Observation (3): flechas de Wingdings.** Seis caracteres **U+F0E0**, del area de uso privado de Unicode, repartidos en dos posts. Son flechas pegadas desde Word o PowerPoint: no son texto valido y se ven como un hueco o un cuadro segun la fuente. Aparecian justo en dos secuencias que dependen de la flecha para entenderse: `Data → Intent → Action → Verify` y `Measure → Decide → Act → Learn`.

**Evidence.** Barrido de los 169 posts el 2026-12-08: solo **2 posts** con lineas de dibujo (`net-automation-maturity`, 6 lineas, y `ric-smo-explained`, 10) y solo **2 posts** con caracteres de uso privado (`SON-101` y `ric-smo-explained`, 3 cada uno). Se descarto un falso positivo: `human-in-the-loop-autonomy-levels` y `parameter-ownership-automated-ran` usan negrita como entradilla dentro del parrafo, que es un estilo deliberado y se ve bien.

**Fix.** `net-automation-maturity` queda resuelto por la reescritura de I-8, que ya nace con nueve `##` y sin caracteres de dibujo. En `ric-smo-explained`: once negritas convertidas en `##` reales, diez lineas de dibujo eliminadas, **H1 duplicado del cuerpo retirado** (hallazgo S-4, el mismo de I-11b) y una errata corregida en un titulo ("your nework"). En `SON-101` y `ric-smo-explained`, las seis flechas U+F0E0 sustituidas por `→`. Sin cambios de sentido en ningun texto.

**Impact.** Medio en legibilidad y en estructura. `ric-smo-explained` es ademas uno de los once satelites del pilar 1, asi que gana encabezados justo cuando empieza a recibir trafico del pilar.

**Decision pendiente aparte (no se toca aqui).** La regla `prose-strong:text-teal` pinta toda negrita del mismo color que los enlaces en los 169 posts. Resuelto el caso concreto de estos dos posts, queda la pregunta de fondo: si conviene que negrita y enlace compartan color. Es un cambio de plantilla que afecta a todo el catalogo y lo decide Salvador.

**Learning.** El mismo patron que BL-035: ninguno de estos defectos rompe el build, y los tres llevaban meses publicados. Se encontraron **mirando la pagina**, no compilandola.
## BL-037 -- La fecha legible por maquina sale a medianoche UTC y los consumidores externos la retrasan un dia [PROPUESTO]

**Status:** Propuesto. Hallazgo de la validacion de produccion del PR #32.
**Registrado:** 2026-12-21, al revisar los tres rastreos del LinkedIn Post Inspector despues del merge.

**Observation.** El JSON-LD de cada post emite `datePublished` y `dateModified` como **medianoche UTC** (`2026-12-14T00:00:00.000Z`). Cualquier consumidor externo que localice esa marca a la zona del lector muestra **el dia anterior** para todo el hemisferio occidental. No es el mismo defecto que BL-035: alli el problema era el formateo de la fecha *visible* en la plantilla, resuelto con `timeZone: 'UTC'`, y sigue funcionando. Este es el dato que leen las maquinas.

**Evidence.** Medido el 2026-12-21 sobre produccion:
- `who-monitors-ran-automation` y `explicabilidad-automatizacion-ran`: JSON-LD `datePublished: 2026-12-14T00:00:00.000Z`; la pagina muestra correctamente "DECEMBER 14, 2026".
- LinkedIn Post Inspector, con el rastreo refrescado, muestra en los dos **"Publish date: 12/13/2026, 6:00:00 PM"** -- exactamente medianoche UTC convertida a UTC-6.
- `article:published_time` y `article:modified_time` estan **ausentes** en la plantilla, de modo que LinkedIn toma la fecha del JSON-LD. Anadir esas etiquetas con la misma marca de medianoche no arreglaria nada.

**Impact.** Medio, y concentrado justo en la audiencia objetivo. El desglose de visitantes del 2026-12-18 situa el nucleo en CDMX (13.3%), Dallas-Fort Worth (11.7%) y Nueva York (5%), todas al oeste de UTC: para ese lector cada pieza aparenta publicarse un dia antes de la fecha que el propio sitio muestra, y la incoherencia es visible en la tarjeta al compartir en LinkedIn, que es el canal principal. Afecta al catalogo entero, no a estos dos posts.

**Fix.** Emitir la marca de tiempo al **mediodia UTC** (`T12:00:00.000Z`) en vez de a medianoche al serializar `datePublished` y `dateModified`. Con eso la fecha lee igual en America y en Europa, porque ninguna zona horaria poblada se aleja doce horas del meridiano. No cambia el `pubDate` de ningun post ni la fecha visible: es una linea en la serializacion de la plantilla.

**Risk.** Bajo. Toca la plantilla compartida por el catalogo, asi que pide revision de Deploy Preview, pero no altera contenido ni URLs. Conviene comprobar despues que el `lastmod` del sitemap no se mueva de dia por el mismo motivo.

**Learning.** La fecha visible y la fecha legible por maquina se arreglan por separado. BL-035 dejo la primera correcta y eso oculto que la segunda seguia mal durante trece dias.

## BL-038 -- El listado /insights/ no tiene H1 [PROPUESTO]

**Status:** Propuesto. Hallazgo de la validacion del Deploy Preview del PR #32.
**Registrado:** 2026-12-21.

**Observation.** La pagina de listado `/insights/` **no declara ningun H1**: su primer encabezado es el H2 "LATEST THOUGHTS". Las piezas individuales y el homepage si tienen exactamente uno, verificado en el mismo barrido.

**Evidence.** Medido el 2026-12-21 en el Deploy Preview #32 y confirmado en produccion: `document.querySelectorAll('h1').length` devuelve **0** en `/insights/` y **1** en el homepage y en cada post revisado.

**Impact.** Bajo pero desaprovechado. `/insights/` es destino de la malla de enlaces del pilar 1 y la segunda puerta de entrada del sitio despues del homepage; un hub sin H1 renuncia a la senal de encabezado mas barata que hay y deja el tema de la pagina sin declarar.

**Fix.** Convertir "LATEST THOUGHTS" en H1, o anadir un H1 propio con el tema del listado y dejar el H2 como esta. Dos lineas en `insights.astro`. Se decide junto con el texto, porque el H1 deberia nombrar el dominio (automatizacion de RAN, SON, O-RAN) y no solo "Insights".

**Risk.** Bajo. Un archivo, sin efecto sobre URLs ni sobre las piezas. No toca la pagina pilar, asi que no interfiere con EXP-022.

**Nota de alcance.** Preexistente: la rama del PR #32 solo tocaba `MainLayout.astro`, `index.astro` y `.gitattributes`, asi que no lo introdujo ni lo podia corregir.
