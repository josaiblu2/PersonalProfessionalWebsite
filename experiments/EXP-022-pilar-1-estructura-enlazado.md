# EXP-022 -- Estructura y enlazado del pilar 1 (de SON a rApps, automatizacion en lazo cerrado)

## Experiment ID
EXP-022 (origen: iniciativa I-8 del plan de la auditoria estrategica 2026-11, apartados 4.1 de `03-estrategia-pilares.md` y hallazgos P-1, P-2, S-7). Es el experimento que cubre **toda** la accion 3 de la auditoria, incluida la publicacion del activo citable, que se adelanto al 2026-12-08.

## Observation
El pilar 1 agrupa 23 posts con **1,140 impresiones, 0 clics y posicion ponderada 52.1** en 16 meses. **22 de los 23 no reciben ningun enlace interno.** La demanda existe y es coherente con el posicionamiento de Salvador, pero llega a la pagina equivocada: las consultas de "closed loop automation" y variantes suman 543 impresiones y **552 de las 555 caen en `network-slicing-automation`**, un post de slicing en posicion ~60 que hasta el 2026-12-08 no enlazaba a ninguna pieza de SON o rApps (hallazgo P-1). La pagina designada como pilar, `net-automation-maturity`, tenia 993 palabras, un solo H1 en el cuerpo duplicando el de la plantilla, ningun H2 y **3 impresiones en posicion 95.7**.

## Evidence
- Search Console, 16 meses, dimensiones `query`+`page`: `closed loop automation` 249 impresiones, `closed loop network automation` 157, `closed-loop automation` 137, todas a `network-slicing-automation` en posiciones 59 a 63.
- `auditoria-estrategica-2026-11/work/posts/posts-por-pilar.csv`: 23 filas con pilar P1; `enlaces_internos_entrantes` = 0 en 22 de ellas.
- Clasificacion de la auditoria para esas 23: 1 pagina pilar, 1 puente de demanda, 4 guia base, 7 satelites, 8 a consolidar, 2 de baja prioridad.

## Hypothesis
Si la pagina pilar cubre el tema completo con estructura de H2, y los satelites del pilar enlazan hacia ella mientras ella enlaza hacia ellos, entonces las consultas del pilar deberian subir en impresiones y mejorar posicion ponderada, y la pagina pilar deberia empezar a recibir las consultas que hoy caen en `network-slicing-automation`.

## Variable principal
**Estructura y enlazado del pilar 1.** Se mueve como un solo bloque; no se separan la ampliacion de la pagina pilar, la malla de enlaces y la publicacion del activo, porque el plan los definio como una sola intervencion.

## Target KPI
Impresiones y posicion ponderada de las consultas del pilar en Search Console. Secundario: que `net-automation-maturity` aparezca como pagina receptora de "closed loop automation" y variantes, hoy en 0.

## Guardrail KPI
- `network-slicing-automation` no debe perder posicion en "network slicing automation" frente a `slicinginreallife`: es la pagina primaria del par que mide **EXP-011**, y recibio dos enlaces salientes nuevos (registrados en ese ledger).
- Las dos redirecciones 301 no deben generar 404 ni cadenas de redireccion.
- PSI sin regresion en la pagina pilar, que pasa de 993 a ~3,300 palabras y cambia de portada.

## Baseline
Pilar 1 al 2026-11-12: 1,140 impresiones, 0 clics, posicion ponderada 52.1, 22 de 23 posts sin enlaces entrantes. `net-automation-maturity`: 3 impresiones, posicion 95.7, 993 palabras.

## Proposed change (rama `content/i-8-pilar-1`)
1. **Activo citable publicado** el 2026-12-08 en `/insights/ran-automation-conflict-matrix/` (PR #26). Primera mitad de la variable; ya desplegada.
2. **Pagina pilar reescrita.** `net-automation-maturity` pasa de 993 a ~3,300 palabras con los ocho H2 del apartado 4.1. Absorbe el borrador del mapa de gobernanza previsto para el 12-21 (1,243 palabras) y el contenido de los dos posts que se consolidan. Titulo nuevo, con la consulta objetivo al frente: "Closed-Loop Automation in the RAN: From Scripts to Governed Loops". `description` realineada a 156 caracteres. Portada cambiada. **Se elimina el H1 duplicado del cuerpo** (hallazgo S-4). `pubDate` se conserva; se anade `updatedDate` (EXP-017).
3. **Malla de enlaces: 27 entrantes y 17 salientes.** Entrantes desde los 11 satelites y guias base de la auditoria, desde `network-slicing-automation` (el puente de demanda) y desde las 12 piezas del cluster de lazo cerrado publicadas despues de la auditoria. Cada enlace es contextual y continua el argumento del post donde vive; en los posts que ya habian recibido un parrafo de enlace al cierre, el enlace nuevo va **en el cuerpo**, para no formar un pie de enlaces.
4. **Dos consolidaciones con redireccion 301** a la pagina pilar: `ran-optimization-sw-apps` y `oran-ric-near-rt-real-time`. Sus carpetas se eliminan del repositorio en el mismo commit, porque Netlify ignora la regla cuando existe el archivo estatico (ver la nota de EXP-014 en `public/_redirects`).

**Fecha de despliegue adelantada (2026-12-14).** El plan era push el 12-14 y merge el 12-15; Salvador decidio fusionar el mismo dia. Se bajo el `updatedDate` de la pagina pilar de 2026-12-15 a 2026-12-14 para que no quede con fecha de actualizacion futura (EXP-017), y se alineo la fecha del comentario de `public/_redirects`. La ventana de medicion de EXP-022 arranca, por tanto, el 2026-12-14.

**Ajuste del 2026-12-14 (rebase sobre produccion).** La rama se armo antes del despliegue del lote 4, asi que la pagina pilar enlazaba a `ai-agents-ran-reasoning-decision`, `explicabilidad-automatizacion-ran` y `who-monitors-ran-automation` sin que esas tres devolvieran el enlace. Con el lote 4 ya en produccion (PR #30, `adfb91f`) se anadieron los tres enlaces de retorno, contextuales y en el cuerpo, de modo que la malla arranca completa: **27 entrantes**, no 24. Decision de Salvador del 2026-12-14, con el argumento de que empezar la ventana con la malla a medias mete una variable que despues no se puede separar del efecto medido.

## Decisiones de Salvador registradas
- **2026-12-08, fundir el mapa con la pagina pilar.** `ran-closed-loop-governance-map` no se publica como pieza propia. Publicarlo habria creado dos hub para el mismo cluster con trece dias de diferencia, la canibalizacion que EXP-011 corrigio en otro par. El post de LinkedIn del 12-21 se mantiene y su comentario apunta a la pagina pilar.
- **2026-12-08, redireccion antes que convivencia** para los dos posts consolidados.
- **2026-12-08, titulo** elegido entre cinco variantes rankeadas, priorizando CTR sobre coincidencia maxima de consulta: el pilar tiene 1,140 impresiones y 0 clics, asi que el margen esta en el clic, no en aparecer mas arriba.
- **2026-12-08, confidencialidad.** La experiencia de campo de la seccion "Where each decision lives" se escribe con terminologia estandar y sin nombres de producto (ver la seccion propia del WPI).

## Pre-change commit (rollback point)
`dd6b9df` (PR #26, 2026-12-08), que ya incluye el activo citable y la primera malla de enlaces.

## Risk
Medio. Toca 24 archivos de contenido, reescribe la pagina pilar y elimina dos URLs. Los riesgos concretos: una redireccion mal servida, una regresion de PSI por el tamano de la pagina, y el ruido sobre EXP-011 descrito en el guardarrail.

## Approval status
Texto y titulo aprobados por Salvador el 2026-12-08. Deploy pendiente de su autorizacion explicita.

## Measurement window
**6 a 8 semanas** desde el deploy. La ventana arranco de hecho el 2026-12-08 con la publicacion del activo; el resto de la variable entra en el mismo experimento para no partir la medicion.

## Decision criteria
KEEP si a las 6-8 semanas las consultas del pilar suben en impresiones y mejora la posicion ponderada, o si `net-automation-maturity` empieza a recibir consultas de "closed loop automation". REVERT solo si se dispara un guardarrail. Si no hay movimiento, no es fallo del enlazado sino senal de que la restriccion sigue siendo adquisicion y el pilar necesita demanda externa, no estructura interna.

## Cost in Netlify deploys
1 deploy de produccion (15 creditos). Sin restriccion practica en el periodo actual.

## Quality Gate
Pendiente: build local de Salvador, revision del Deploy Preview, y comprobacion de que las dos redirecciones 301 devuelven un solo salto a la URL canonica con diagonal final.

## Validacion en produccion (2026-12-14, PR #31, merge `4e340bf`)
Desplegado el mismo dia que el lote 4 (PR #30), segundo deploy de produccion de la semana.

**Estructura.** Pagina pilar en 200, titulo nuevo, **3,316 palabras**, **9 H2**, un solo H1, `dateModified` 2026-12-14 en el JSON-LD y canonica propia.

**Consolidaciones.** `/insights/ran-optimization-sw-apps/` y `/insights/oran-ric-near-rt-real-time/` devuelven **301 a `/insights/net-automation-maturity/` en un solo salto**, con y sin diagonal final. **Cero cadenas de redireccion y cero 404**: el guardarrail de las 301 queda superado. Las dos URLs ya no estan en el sitemap, que pasa de 177 a **175**.

**Malla.** 27 entrantes y 17 salientes; los 17 salientes resuelven en 200 desde produccion. Los tres enlaces de retorno del lote 4 estan vivos, uno por pieza.

**Guardarrail de PSI: SUPERADO.** Mediana de 3 corridas por estrategia, con parametro anticache y `no_ga=1`:

| Metrica | Control antes del cambio (misma pagina, 993 palabras, 2026-12-14 22:07Z) | Despues (3,316 palabras) |
|---|---|---|
| Score movil | 100 | **100** |
| LCP movil | 0.9 s | **1.1 s** (+0.2 s, umbral +0.3 s) |
| CLS movil | 0 | **0.007** |
| Score escritorio | -- | 100 |
| LCP escritorio | -- | 0.5 s |
| CLS escritorio | -- | 0 |

Ninguno de los tres criterios de regresion se dispara salvo el de CLS, que pasa de 0 a **0.007**: catorce veces por debajo del umbral de 0.1 de Google y por debajo del 0.015 de la lectura del 2026-12-11, que se decidio no tocar. Las dos imagenes de la pagina declaran `width`, `height` y `aspect-ratio`, de modo que el espacio esta reservado; la hipotesis mas probable es reflujo de texto en una pagina de 3,300 palabras con nueve encabezados. **No se revierte ni se itera por esta lectura**; se vuelve a mirar en el checkpoint del 2026-12-18.

**Leccion de metodo (extiende la del 2026-12-09).** Sobre el Deploy Preview #31 la misma pagina media **98 / LCP 1.8 s**, es decir LCP +0.9 s contra produccion, y parecia una regresion clara del cambio. Se midio entonces **una pagina que la rama no toca** (`link-budget-la-ecuacion`) en los dos hosts: **preview 99 / LCP 1.7 s contra produccion 100 / LCP 0.9 s**, la misma brecha de ~0.8 s. La diferencia era del host del Deploy Preview, no del contenido, y produccion lo confirmo despues (1.1 s). **Regla que se deriva: comparar PSI de un Deploy Preview contra produccion exige medir tambien una pagina identica en ambos hosts; las tres corridas con mediana evitan el borde frio del CDN pero no separan infraestructura de contenido.** El CLS si quedo atribuido al cambio por esta misma via: la pagina de control marca CLS 0 en el preview.

**Hits de validacion: ninguno.** Las comprobaciones de estructura se hicieron por HTTP sin ejecutar scripts, las del navegador con `no_ga=1` (cero scripts de gtag cargados, cero peticiones a `/g/collect`) y las 20 corridas de PSI con `no_ga=1`. **Nada que descontar.**

**Sitemap reenviado por el agente** (regla del 2026-12-14): `lastSubmitted` 2026-12-14T22:20:03Z, 0 errores, 0 advertencias. `lastDownloaded` 2026-12-14T21:14:52Z, es decir Google ya descargo el sitemap tras el primer reenvio del dia.

**Copia local sincronizada:** `main` local = `origin/main` = `4e340bf`, arbol limpio, las dos carpetas consolidadas eliminadas tambien en local.

**La ventana de medicion de EXP-022 arranca el 2026-12-14.**

## Result
Pendiente de deploy.

## Decision
Pendiente.

## Learning
Pendiente. Observacion ya registrada en la v1.38 del WPI: revalidar un plan de cuatro semanas contra los archivos antes de ejecutarlo evito tres errores -- enlazar ocho posts destinados a desaparecer, escribir desde cero contenido que ya existia, y publicar un segundo hub para el mismo cluster.
