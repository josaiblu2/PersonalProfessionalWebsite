# EXP-021 -- Fragmento de busqueda y ampliacion de `link-budget-la-ecuacion`

## Experiment ID
EXP-021 (origen: checkpoint semanal del 2026-11-27; incorpora la iniciativa I-10 del plan de la auditoria, prevista para el deploy D4 del 12-28 y adelantada por decision de Salvador).

## Observation
La consulta `link budget` paso de 58 a **327 impresiones en 28 dias** (2026-10-29 a 11-25) y acelera dentro de la semana: 10, 7, 20, 21, 34, 48 y 105 impresiones del 11-19 al 11-25. Posicion media 7.4 y **cero clics**, cuarto periodo consecutivo en primera pagina sin un solo clic. Toda la demanda apunta a una sola pagina, `/insights/link-budget-la-ecuacion/`.

## Evidence
- Search Console, 2026-10-29 a 11-25, dimensiones `query`+`page`: una sola fila, `link budget` -> `link-budget-la-ecuacion`, 327 impresiones, 0 clics, posicion 7.4.
- Reparto por pais: Argentina 51, Espana 50, Venezuela 41, Ecuador 40, Peru 39, Bolivia 24, Colombia 20, Mexico 19. **Todas de paises hispanohablantes**: no hay desajuste de idioma, buscan el termino tecnico en ingles como se usa en espanol. La pagina en espanol es la correcta.
- SERP observado el 2026-11-27 (Google, hl=es, desde Mexico): la pagina aparece en **posicion 3**, mejor que la media, con el titulo cortado como "LINK BUDGET: LA ECUACION QUE DEFINE TU ...". El resto de la primera pagina son **calculadoras** (Google Play 1, everythingRF 5, L3Harris 9, Pasternack 10), MathWorks "What Is a Link Budget?" en 2 y Wikipedia en 7.
- La pagina tenia 496 palabras, ningun valor numerico, ningun subtitulo, un H1 duplicado en el cuerpo (hallazgo S-4) y terminaba con los hashtags del post de LinkedIn del que se copio.

## Hypothesis
La intencion detras de `link budget` es calculadora o definicion. Un titulo de 75 caracteres en mayusculas que se corta antes de decir nada util no promete ninguna de las dos, y una pagina sin un solo numero no la satisface aunque se entre. Si el fragmento dice en menos de 60 caracteres que es y que aporta de distinto, y la pagina entrega un calculo verificable, una parte de esas impresiones se convertira en clics que no reboten.

## Target KPI
Clics organicos de `/insights/link-budget-la-ecuacion/` para la consulta `link budget`. Linea base: **0 clics sobre 327 impresiones en 28 dias**. Secundario: CTR, y si Google conserva el titulo propuesto o lo reescribe.

**Confusion de efectos, declarada.** Fragmento y contenido viajan juntos y comparten KPI a medio plazo. Regla de lectura acordada: el CTR de las primeras una o dos semanas es atribuible sobre todo al fragmento, porque el contenido no cambia lo que se ve en el resultado de busqueda; cualquier movimiento posterior de **posicion** o de impresiones puede venir del contenido y no debe atribuirse al titulo. Separarlos habria costado un deploy adicional y cuatro semanas mas de demanda sin aprovechar.

## Guardrail KPI
- Posicion media para `link budget`: no debe empeorar de forma sostenida.
- Impresiones totales de la pagina: no deben caer.
- Sin regresion de PageSpeed ni errores de consola.

## Baseline
2026-10-29 a 2026-11-25: 327 impresiones, 0 clics, posicion media 7.4, posicion 3 observada desde Mexico. Titulo anterior de 75 caracteres en mayusculas, descripcion de 113, pagina de 496 palabras.

## Proposed change (rama `content/link-budget-serp-snippet`)
1. `title`: **"Link budget 5G NR: cuando el uplink limita la cobertura"** (55 caracteres). Salvador pidio una formulacion menos categorica que la primera propuesta ("por que el uplink define tu cobertura"): "cuando" plantea una condicion, no una ley. Se descarto su variante en ingles ("5G NR Link Budget: Understanding Why Uplink Can Become the Coverage Limiting Factor") por dos motivos que el acepto: las 327 impresiones vienen de paises hispanohablantes y el titulo es lo que esos usuarios leen, y sus 83 caracteres se cortarian en el SERP. Posicionarse en ingles seria una pagina hermana, no este titulo.
2. `description`: 148 caracteres, con 5G NR, downlink, uplink y el argumento de la asignacion de PRB.
3. Se retira el H1 duplicado del cuerpo: la pagina pasa de 2 H1 a 1, adelantando para esta pagina parte del hallazgo S-4.
4. Se retira la linea de hashtags de LinkedIn.
5. **Ampliacion de contenido (I-10).** De 496 a 1,828 palabras, 5 subtitulos y 4 tablas, con el texto original de Salvador intacto como introduccion.

**Limitacion declarada:** la plantilla anade " | Salvador Ibarra", asi que el titulo efectivo son 73 caracteres y Google cortara el sufijo de marca. Los 55 utiles quedan completos.

## Revision tecnica de Salvador (2026-11-27)
Reviso los ocho supuestos del ejemplo y los aprobo con condiciones, que quedaron incorporadas al articulo: declarar que los 53 dBm son potencia **agregada** y mostrar su reparto por PRB; explicitar que los 25 dBi ya incluyen array y beamforming, sin doble conteo; presentar la SINR de −3 dB como punto de operacion (QPSK, BLER 10 %) y **no como umbral universal de cobertura**; referenciar potencia y ruido al mismo ancho de banda; declarar los margenes como supuestos del escenario, con el de sombra ligado a un objetivo estadistico (7 dB con sigma 8 dB ~ 81 % de fiabilidad en el borde); y aclarar que el exponente 3.5 es un modelo simplificado que **no sustituye a 3GPP TR 38.901**. Pidio ademas que el articulo distinga con claridad un ejercicio ilustrativo de ingenieria de un resultado de planificacion comercial, y que la metodologia resista la lectura de un ingeniero de planificacion RAN con experiencia.

**Su objecion principal, y como se resolvio.** Sospechaba que el MAPL de downlink estuviera mal normalizado, usando la potencia agregada de toda la AAU como si estuviera disponible en el ancho del ejemplo. Al normalizar a PRB resulta que **el MAPL de downlink es invariante al ancho asignado**: 154.6 dB con 4 PRB y 154.6 dB con 273, porque la potencia del gNB se reparte entre PRB y al estrechar la asignacion bajan por igual la senal y el ruido termico. El calculo original no estaba mal. Contraste de cordura adicional: el EIRP de 77.5 dBm coincide con lo publicado para una AAU 64T64R de 200 W, lo que descarta el doble conteo de ganancia de array.

**Pero la objecion destapo un error mayor.** El uplink **si** depende de la asignacion, porque los 23 dBm del terminal son potencia total fija: concentrarlos en menos PRB sube la densidad espectral. La brecha entre downlink y uplink va de **5.7 dB con 4 PRB a 24.0 dB con 273**. Presentar "12.6 dB" como la diferencia entre downlink y uplink habria sido justo la regla general que Salvador no queria publicar: ese valor solo describe una asignacion de 20 PRB. Aprobo (2026-11-27) sustituir el numero unico por la tabla de brecha contra asignacion y convertir el hallazgo en el argumento central: **la cobertura de uplink se compra estrechando la asignacion, y se paga en velocidad**.

| PRB | Ancho | MAPL DL | MAPL UL | Brecha | Alcance relativo del DL (n=3.5) |
|---:|---:|---:|---:|---:|---:|
| 4 | 1.4 MHz | 154.6 | 148.9 | 5.7 dB | 1.5x |
| 20 | 7.2 MHz | 154.6 | 141.9 | 12.6 dB | 2.3x |
| 50 | 18.0 MHz | 154.6 | 137.9 | 16.6 dB | 3.0x |
| 100 | 36.0 MHz | 154.6 | 134.9 | 19.6 dB | 3.6x |
| 273 | 98.3 MHz | 154.6 | 130.6 | 24.0 dB | 4.8x |

Las tablas del articulo se generan por script desde los mismos parametros, no se teclean, para que no haya discrepancias entre el texto y la aritmetica.

## Pre-change commit (rollback point)
`2b3e577` (main al 2026-11-27, despues del merge de I-11a).

## Risk
Bajo y reversible. Un cambio de titulo puede mover el posicionamiento ademas del CTR, por eso la posicion esta como guardarrail. No toca codigo ni plantillas. El riesgo real de la ampliacion es de credibilidad, no tecnico, y se mitiga con los supuestos declarados y la seccion "Que no demuestra este ejercicio".

## Approval status
Adelanto de I-10 autorizado por Salvador el 2026-11-27. Supuestos tecnicos revisados y aprobados con condiciones por el mismo dia, ya incorporadas. Titulo en espanol aprobado por el.

## Measurement window
4 semanas desde el despliegue, leidas en el checkpoint semanal. Search Console tarda 2 o 3 dias y un cambio de titulo tarda en reindexarse: la primera lectura util es a los 7 a 10 dias.

## Decision criteria
- **KEEP:** al menos 1 clic en la ventana sin que la posicion media empeore mas de 2 puestos.
- **ITERATE:** cero clics a las 4 semanas con las impresiones sostenidas. Con la ampliacion ya incluida, eso dejaria de apuntar al contenido y apuntaria a la consulta: `link budget` tendria una intencion de herramienta tan dominante que un articulo no la satisface, y la via seria competir por cola larga en vez de por el termino raiz.
- **REVERT:** la posicion media cae de forma sostenida por debajo de la primera pagina, o las impresiones se desploman.

## Cost in Netlify deploys
0 adicionales: viaja con el deploy del Lote 2 del lunes 2026-11-30.

## Quality Gate
Pendiente: build en clon limpio antes del push. Build local sin errores el 2026-11-27 (165 paginas; la pagina queda con 1 H1, 5 H2 y 4 tablas, y el estilo de tabla ya esta probado en produccion por los tres posts del lote 1).

## Result
Pendiente.

## Decision
Pendiente.

## Learning
**El diagnostico cambio tres veces, y cada paso invalidaba la conclusion del anterior.** (1) "327 impresiones y 0 clics en posicion 7.4" sugeria un problema de posicionamiento; no lo era. (2) El reparto por pais descarto el desajuste de idioma que parecia obvio al ver una consulta en ingles cayendo en una pagina en espanol. (3) Abrir el SERP real cambio el diagnostico otra vez: posicion 3, compitiendo contra cuatro calculadoras, Wikipedia y MathWorks. Leccion operativa: **ante un CTR anomalo, abrir el SERP antes de reescribir nada**, porque la cifra agregada no dice contra quien se compite ni que espera encontrar quien busca.

**Y la revision tecnica anadio una cuarta vuelta.** La objecion de Salvador sobre la normalizacion resulto infundada en su forma literal, pero correcta en su instinto: al comprobarla aparecio que la brecha entre downlink y uplink no es una constante sino una funcion de la asignacion. Leccion: **un numero unico que resume una asimetria casi siempre esconde una variable libre**; conviene buscarla antes de publicarlo. Sin esa revision, el articulo habria afirmado una regla general falsa con apariencia de rigor.
