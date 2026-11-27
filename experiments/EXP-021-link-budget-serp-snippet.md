# EXP-021 -- Fragmento de busqueda de `link-budget-la-ecuacion`

## Experiment ID
EXP-021 (origen: checkpoint semanal del 2026-11-27 e iniciativa I-10 del plan de la auditoria, adelantada por decision de Salvador).

## Observation
La consulta `link budget` paso de 58 a **327 impresiones en 28 dias** (2026-10-29 a 11-25) y acelera dentro de la semana: 10, 7, 20, 21, 34, 48 y 105 impresiones del 11-19 al 11-25. Posicion media 7.4 y **cero clics**, cuarto periodo consecutivo en primera pagina sin un solo clic. Toda la demanda apunta a una sola pagina, `/insights/link-budget-la-ecuacion/`.

## Evidence
- Search Console, 2026-10-29 a 11-25, dimensiones `query`+`page`: una sola fila, `link budget` -> `link-budget-la-ecuacion`, 327 impresiones, 0 clics, posicion 7.4.
- Reparto por pais: Argentina 51, Espana 50, Venezuela 41, Ecuador 40, Peru 39, Bolivia 24, Colombia 20, Mexico 19. **Todas de paises hispanohablantes**, asi que no hay desajuste de idioma: buscan el termino tecnico en ingles, como se usa en espanol. La pagina en espanol es la correcta.
- SERP observado el 2026-11-27 (Google, hl=es, desde Mexico): la pagina aparece en **posicion 3**, mejor que la media. Su titulo sale cortado como "LINK BUDGET: LA ECUACION QUE DEFINE TU ...". El resto de la primera pagina son **calculadoras** (Google Play 1, everythingRF 5, L3Harris 9, Pasternack 10), MathWorks "What Is a Link Budget?" en 2 y Wikipedia en 7.
- La pagina tiene 496 palabras, ningun valor numerico (0 coincidencias de dBm/dBi/dB/MHz/GHz/km), ningun subtitulo, un H1 duplicado en el cuerpo ademas del de la plantilla (hallazgo S-4) y terminaba con la linea de hashtags del post de LinkedIn del que se copio.

## Hypothesis
La intencion detras de `link budget` es obtener una calculadora o una definicion rapida. Un titulo de 75 caracteres en mayusculas, que se corta antes de decir nada util, no promete ninguna de las dos. Si el fragmento de busqueda dice en 60 caracteres que es y que aporta de distinto, una parte de esas impresiones se convertira en clics.

## Target KPI
Clics organicos de `/insights/link-budget-la-ecuacion/` en Search Console para la consulta `link budget`. Linea base: **0 clics sobre 327 impresiones en 28 dias**. Secundario: CTR de la pagina y si Google conserva el titulo propuesto o lo reescribe.

## Guardrail KPI
- Posicion media de la pagina para `link budget`: no debe empeorar de forma sostenida (un cambio de titulo puede mover el posicionamiento, no solo el CTR).
- Impresiones totales de la pagina: no deben caer.
- Sin regresion de PageSpeed ni errores de consola (cambio de contenido, riesgo tecnico nulo).

## Baseline
2026-10-29 a 2026-11-25: 327 impresiones, 0 clics, posicion media 7.4, posicion 3 observada desde Mexico. Titulo anterior de 75 caracteres en mayusculas; descripcion de 113.

## Proposed change (rama `content/link-budget-serp-snippet`)
Cuatro cambios en `src/content/insights/link-budget-la-ecuacion/index.md`, todos de metadatos y limpieza, ninguno al argumento del texto:
1. `title`: "Link budget: que es y por que el uplink define tu cobertura" (59 caracteres, minusculas de oracion). Es definicional, como lo que busca la gente, y lidera con lo unico que ninguna calculadora ofrece: que la cobertura real la decide el uplink.
2. `description`: 146 caracteres, nombra LTE y 5G y el mismo diferenciador.
3. Se retira el H1 duplicado del cuerpo (la plantilla ya pinta el titulo como H1): la pagina pasa de 2 H1 a 1, lo que adelanta para esta pagina una parte del hallazgo S-4.
4. Se retira la linea de hashtags de LinkedIn, que no pinta nada en una pagina del sitio.

**Limitacion declarada:** la plantilla anade " | Salvador Ibarra" al titulo, asi que el titulo efectivo son 77 caracteres y Google cortara el sufijo de marca. Es lo normal y aceptable: los 59 caracteres utiles quedan completos antes del corte.

## Pre-change commit (rollback point)
`2b3e577` (main al 2026-11-27, despues del merge de I-11a).

## Risk
Bajo y reversible. Un cambio de titulo puede mover el posicionamiento ademas del CTR, por eso la posicion esta como guardarrail. No toca codigo ni plantillas: solo el frontmatter y dos lineas del cuerpo de un post.

## Approval status
Adelanto de I-10 autorizado por Salvador el 2026-11-27 ("puedes proceder si eso es lo que mas conviene"). El texto del titulo y la descripcion queda a su revision antes del merge, por la regla de que las afirmaciones profesionales son suyas.

## Measurement window
4 semanas desde el despliegue, leidas en el checkpoint semanal. Search Console tarda 2 o 3 dias, y un cambio de titulo tarda en reindexarse, asi que la primera lectura util es a los 7 a 10 dias.

## Decision criteria
- **KEEP:** al menos 1 clic en la ventana sin que la posicion media empeore mas de 2 puestos.
- **ITERATE:** cero clics a las 4 semanas con las impresiones sostenidas; entonces el problema no es el fragmento sino que la pagina no sirve la intencion, y toca la ampliacion de contenido (ver Learning).
- **REVERT:** la posicion media cae de forma sostenida por debajo de la primera pagina, o las impresiones se desploman.

## Cost in Netlify deploys
0 adicionales: viaja con el deploy del Lote 2 del lunes 2026-11-30.

## Quality Gate
Pendiente: build en clon limpio antes del push.

## Result
Pendiente.

## Decision
Pendiente.

## Learning
**Anotado de antemano, porque condiciona la lectura del resultado:** este experimento solo corrige el escaparate. La pagina sigue siendo un texto conceptual de 496 palabras sin un solo numero, compitiendo en una primera pagina llena de calculadoras. Si el fragmento trae clics, es probable que reboten. La correccion de fondo es la iniciativa I-10 del plan: ampliar la pagina con un ejemplo numerico paso a paso y una tabla de valores tipicos, que es justo lo que el SERP esta pidiendo y lo que una calculadora no explica. EXP-021 mide el escaparate; I-10 arregla la tienda.
