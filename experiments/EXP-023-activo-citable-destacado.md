# EXP-023 -- Activo citable destacado en el listado (bloque propio sobre la rejilla)

## Experiment ID
EXP-023 (origen: BL-032, decision de Salvador del 2026-12-08 sobre el orden de trabajo, y decisiones de diseno del 2026-12-09). Es independiente de EXP-022: ese mide la estructura y el enlazado del pilar 1; este mide solo la prominencia del activo citable en el listado de Insights.

## Observation
El activo citable `/insights/ran-automation-conflict-matrix/` se publico el 2026-12-08 y Salvador lo considera la pieza mas sobresaliente del catalogo. En el sitio, sin embargo, aparece como una tarjeta identica a las demas: `InsightsFeed.astro` ordena los 171 posts unicamente por `pubDate` descendente, sin campo `featured` en el schema ni distintivo visual. Hoy esta primero por fecha, y con la cadencia de 2 a 3 publicaciones por semana se hunde en la rejilla en dias.

## Evidence
- `src/content/config.ts`: el schema de la coleccion `insights` no declara ningun campo de destacado (verificado 2026-12-09).
- `src/components/InsightsFeed.astro`: una sola ordenacion, `b.data.pubDate.valueOf() - a.data.pubDate.valueOf()`, y una sola plantilla de tarjeta para todos los posts.
- El mismo componente alimenta la homepage (`src/pages/index.astro`) y `/insights` (`src/pages/insights.astro`), asi que el defecto se repite en los dos lugares.
- Cadencia vigente: 3 posts por semana en temporada normal, 2 en la quincena de fiestas.

## Hypothesis
Si el activo citable se presenta en un bloque propio sobre la rejilla, con etiqueta de referencia y una llamada a la accion distinta de la de un post normal, entonces una proporcion mayor de las visitas al listado llegara a la pagina del activo, y esa pagina sostendra visitas despues de que el empujon de LinkedIn se apague, en lugar de depender de la posicion por fecha.

## Variable principal
**Prominencia del activo en el listado de Insights.** Una sola variable: posicion y tratamiento visual. No se toca el texto del activo, ni su portada, ni su enlazado interno, ni la pagina pilar.

## Target KPI
Sesiones y `page_view` de `/insights/ran-automation-conflict-matrix/` en GA4, y la proporcion de esas visitas cuya pagina anterior es `/` o `/insights`. Secundario a partir de BL-033: descargas del field kit en PDF (evento de GA4 `field_kit_download`, dado de alta el 2026-12-09) por visita al activo.

## Guardrail KPI
- PSI de la homepage y de `/insights` sin regresion frente a 98 mobile / 100 desktop, CLS 0. El bloque no agrega imagenes: la portada del activo se mueve de la rejilla al bloque, no se duplica.
- CLS especificamente en `/insights`, donde el bloque pasa a ser el primer elemento del listado y cambia el reparto vertical por encima del pliegue.
- Ninguna otra pieza pierde su sitio: con varios posts marcados como destacados solo asciende el mas reciente, y los demas permanecen en la rejilla.

## Baseline
**Capturada el 2026-12-09 con la GA4 Data API (propiedad 524000683), ventana del 2026-12-08 (publicacion en produccion) al 2026-12-09.**
- `/insights/ran-automation-conflict-matrix/`: **5 page_views, 2 usuarios activos, 2 sesiones.**
- Origen de esas 5 vistas: `pageReferrer` **vacio en las 5**, es decir trafico directo o sin referente (lnkd.in no lo propaga). **Visitas al activo con origen interno en `/` o `/insights`: 0.** Ese 0 es la linea base del KPI principal de este experimento.
- Denominador en la misma ventana: `/insights/` **1 page_view**; `/` **0 page_views**. El sitio completo: 19 page_views en 12 paginas distintas.
- Contexto de las dos semanas previas a la publicacion (2026-11-24 al 2026-12-07): 128 page_views en todo el sitio, de los cuales `/` 7 y `/insights/` 4.

**Lectura honesta de la linea base:** el listado recibe del orden de una visita cada dos dias, y la homepage cero en la ventana medida. La prominencia interna solo puede redistribuir un flujo minimo, asi que el techo de este experimento es estructuralmente bajo. Eso no invalida el cambio -- el activo deja de depender del orden por fecha, que era el defecto -- pero fija la expectativa: si el resultado es "sin movimiento", la conclusion correcta no es que el bloque no sirva, sino la ya conocida, que la restriccion que manda es adquisicion.

## Proposed change (rama `feat/bl-032-activo-destacado`)
1. `src/content/config.ts`: campo `featured: z.boolean().default(false)` en el schema de `insights`. Opcional y retrocompatible con los 171 posts existentes.
2. `src/components/InsightsFeed.astro`: se separa el destacado de la rejilla, se excluye de ella y se renderiza en un bloque propio sobre la rejilla, en dos columnas desde el breakpoint `md`, con etiqueta "Reference" y la llamada "Read the reference".
3. `src/content/insights/ran-automation-conflict-matrix/index.md`: `featured: true` en el frontmatter.
Commit aparte en el mismo push, por la norma Pre-Push LinkedIn URL Sync: `linkedinUrl` del activo (`https://lnkd.in/p/eKXjUSRa`, post publicado el 2026-12-09).

## Decisiones de Salvador registradas
- 2026-12-08: BL-032 va primero, antes de BL-033.
- 2026-12-09: se destaca en la homepage y en `/insights`, no en uno solo.
- 2026-12-09: tratamiento elegido = bloque propio sobre la rejilla, no tarjeta fijada dentro de la rejilla.
- 2026-12-09: lleva ledger de experimento propio, no se registra como cambio de UX de bajo riesgo.
- 2026-12-09: el `linkedinUrl` del activo viaja con este push, no espera al del pilar del 12-14.
- 2026-12-09: la implementacion y la verificacion se hacen en Claude Code dentro de VS Code; aqui se decidio el diseno y se preparo el paquete.

## Pre-change commit (rollback point)
`5ea8749` (PR #27, 2026-12-08). La rama sale de `main` en ese punto, no de `content/i-8-pilar-1`.

## Risk
Bajo. Tres archivos, ningun contenido reescrito, reversion trivial: quitar `featured: true` devuelve el activo a la rejilla sin tocar codigo. Los riesgos concretos son de forma, no de datos: que el bloque se vea mal en movil, y que el cambio obligue a rebasar `content/i-8-pilar-1` si se mergea antes del 12-14.

## Approval status
Diseno aprobado por Salvador el 2026-12-09, con las cuatro decisiones de arriba. Push y merge pendientes de su accion, como siempre.

## Measurement window
4 semanas desde el merge, con lectura intermedia en el checkpoint semanal. Se cruza a proposito con la ventana de EXP-022: son variables distintas y paginas distintas, y el guardarrail de EXP-022 no toca el listado.

## Decision criteria
KEEP si, pasado el pico de LinkedIn, el activo sostiene visitas con origen en `/` o `/insights` por encima de lo que tenia una tarjeta normal en esa posicion. REVERT solo si se dispara un guardarrail de PSI o CLS. Si no hay movimiento, la lectura no es que el bloque no sirva, sino que el listado recibe tan pocas visitas que la prominencia interna no puede mover nada: confirmaria una vez mas que la restriccion que manda es adquisicion.

## Cost in Netlify deploys
1 deploy de produccion (15 creditos). Sin restriccion practica en el periodo actual, verificado el 2026-12-07; el periodo cierra el 2026-12-20.

## Quality Gate
Pendiente, lo corre Salvador en VS Code. Checklist completa en `AI-Closed-Loop-Website-Optimization/bl-032-activo-destacado/paquete-implementacion.md`, apartado 5. Incluye revision en viewport de movil en navegador real, no solo build, por la leccion del 2026-12-08.

### 2026-12-09 -- PSI del Deploy Preview #28: guardarrail disparado y corregido
Medicion de Salvador sobre el Deploy Preview, con `no_ga=1` y Lighthouse 13.7.0:

| Pagina | Produccion | Preview #28 |
|---|---|---|
| `/insights` movil | 99 (LCP 1.9 s) | **85 (LCP 4.2-4.3 s)** |
| `/insights` escritorio | 100 (LCP 0.6 s) | 99 (LCP 0.8 s) |
| Homepage movil | 98 | 98 |
| Homepage escritorio | 100 | 100 |

**Guardarrail disparado en `/insights` movil.** Elemento LCP: la portada del bloque destacado (`div.max-w-7xl > article.bg-navy-light/50 > a.block > img.w-full`). La auditoria `lcp-discovery-insight` falla con score 0: `eagerlyLoaded: false` (la imagen usaba `loading="lazy"`), `priorityHinted: false` (sin `fetchpriority="high"`); `requestDiscoverable: true` es correcto. El tramo mayor del desglose del LCP es un resource load delay de 475 ms.

Dos causas:
1. **Prioridad:** la portada, ahora elemento LCP de `/insights`, cargaba en `lazy` y sin `fetchpriority`.
2. **Tamano:** se servia a 1672x941 para un hueco de ~362x224 en movil, porque el `<Image>` no declaraba `widths` ni `sizes`.

**Arreglo aplicado (opcion B, aprobada por Salvador):**
- `InsightsFeed.astro` recibe la prop `featuredPriority` (por defecto `false`). Con ella activa, la portada del bloque usa `loading="eager"` y `fetchpriority="high"`; sin ella, `lazy` y `auto`, como antes.
- Solo `src/pages/insights.astro` la pasa. La homepage no: ahi el bloque esta muy por debajo del pliegue y adelantar su descarga competiria con el LCP del hero.
- La portada del bloque declara `widths={[400, 800, 1200]}` y `sizes="(min-width: 1328px) 512px, (min-width: 768px) calc((100vw - 48px) * 0.4), calc(100vw - 48px)"`, que corresponde al hueco real: ancho completo menos el `px-6` de la seccion en movil, 2/5 del contenedor `max-w-7xl` desde `md`.
- Las imagenes de la rejilla no se tocan: siguen en `lazy` y sin `widths`.

Verificado en local: build limpio; HTML de `/insights` con `eager` + `high` y el de homepage con `lazy` + `auto`; a 375 px el bloque mide lo mismo que antes (articulo 312x599, imagen 310x224, sin desborde) y el navegador elige la variante de 800w en lugar de la de 1672. La nueva medicion de PSI sobre el preview actualizado se registra abajo.

### 2026-12-09 -- PSI final sobre el Deploy Preview #28 (commit `ff347bd`): guardarrail SUPERADO
Medicion de Salvador y Claude en la sesion del Project: PSI con `no_ga=1`, Lighthouse 13.7.0, **3 corridas por lado, se reporta la mediana**.

| Pagina | Produccion (control) | Preview #28 |
|---|---|---|
| `/insights` movil | 99 (LCP 1827 ms) | **100 (LCP 1646 ms)** |
| `/insights` escritorio | -- | 100 (LCP 0.4 s) |
| Homepage movil | -- | 100 (LCP 1.1 s) |
| Homepage escritorio | -- | 100 (LCP 0.3 s) |

- `lcp-discovery-insight`: de score 0 a **score 1**; los tres puntos en verde (`eagerlyLoaded`, `priorityHinted`, `requestDiscoverable`).
- Resource load delay del LCP: de 475 ms a **273 ms**.
- **Guardarrail de PSI: SUPERADO.** El preview quedo por encima del control de produccion en `/insights` movil y sin regresion en las demas mediciones.

**Leccion de metodo.** La primera corrida sobre el preview recien desplegado marco 96 con LCP de 2.5 s, una cifra enganosa causada por el borde del CDN en frio. **A partir de ahora, PSI sobre un Deploy Preview se mide con 3 corridas y se reporta la mediana, nunca una sola corrida.**

**Hits de validacion (regla de no contaminar metricas).** 15 analisis de PSI en total: 10 contra el host del Deploy Preview y 5 contra produccion (`/insights`, movil y escritorio), el 2026-12-09 entre 22:12 y 22:27 UTC. Todos con `no_ga=1`, por lo que el sitio no cargo `gtag.js` y no se envio ningun hit a GA4: **no hay nada que descontar**.

### 2026-12-14 -- Quality Gate cerrado sobre PRODUCCION y descarga validada de extremo a extremo
Comprobado por el agente contra `https://salvadoribarra.tech` el 2026-12-14, con el despliegue del PR #29 (`55d0ce2`) ya asentado y despues del PR #30.

- **Pagina del activo:** `/insights/ran-automation-conflict-matrix/` responde **200**.
- **Bloque destacado, presente en los dos sitios previstos:** aparece una vez en la homepage y una vez en `/insights/`, con la etiqueta "Reference". No aparece duplicado en la rejilla.
- **Descarga de extremo a extremo:** el enlace del field kit apunta a `/assets/field-kit/ran-automation-conflict-matrix-field-kit.pdf`, lleva el atributo `download`, y el archivo responde **200 con 90,812 bytes y `content-type: application/pdf`**. Es decir, la ruta completa (boton -> archivo servido) funciona en produccion, no solo en el preview.
- **Instrumentacion viva:** el manejador del boton envia `field_kit_download` con `event_category: Content_Engagement`, `event_label` tomado de `data-field-kit` y `transport_type: beacon`. El evento esta presente en el HTML servido.
- **Guardarrail de PSI:** ya superado en la medicion del 2026-12-09 sobre el Deploy Preview #28 (seccion anterior) y confirmado en la lectura de produccion del checkpoint del 2026-12-11, donde el unico criterio que se movio fue el CLS de movil, atribuido al cambio de Lighthouse a 13.7.0 y muy por debajo del umbral.

**Hits de validacion: ninguno.** Todas las comprobaciones de esta entrada se hicieron con peticiones HTTP desde el entorno del agente, que no ejecuta scripts, de modo que `gtag.js` no se cargo y no se envio ningun hit a GA4. **No hay nada que descontar.**

**Con esto queda cerrado el pendiente 1 de la gobernanza v1.39.** El Quality Gate de este experimento deja de estar pendiente; lo que sigue abierto es el `## Result`, que depende de la ventana de medicion de 4 semanas abierta el 2026-12-09.

## Result
Pendiente.

## Decision
Pendiente.

## Learning
Pendiente.
