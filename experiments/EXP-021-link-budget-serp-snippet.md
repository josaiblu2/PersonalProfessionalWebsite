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
0 adicionales: viajo con el deploy del Push 2 del lunes 2026-11-30 (PR #24), no con el del Lote 2 (PR #23) como estaba previsto.

## Quality Gate
Build local sin errores el 2026-11-27 (165 paginas). **Repetido el 2026-11-30 sobre `main` ya con el Lote 2:** build limpio de 169 paginas; la pagina queda con **1 H1** (titulo de 55 caracteres), 5 H2, 4 tablas, 0 hashtags, `lang="es"` y `pubDate` sin tocar (2026-09-09, porque es una pieza existente que se amplia, no una nueva). Validado en el Deploy Preview #24 y en produccion tras el merge: responde 200, conserva el titulo y las 4 tablas, y lleva el bloque de autor de la fase B de EXP-019, que entro en el mismo deploy.

## Result
**Estado de salida (2026-11-30).** El cambio entro en produccion en el PR #24, no en el del Lote 2 (PR #23) como estaba previsto en la gobernanza v1.32: la rama `content/link-budget-serp-snippet` se quedo fuera al armar el Lote 2 y se recupero el mismo dia, en el segundo push. Sin coste adicional de deploys: la semana cerro con 2 de los 3 autorizados.

Aun no hay resultado que medir. Lo que queda fijado como punto de partida, para que la primera lectura tenga contra que compararse:

| Metrica | Linea base (2026-10-29 a 11-25) |
|---|---|
| Impresiones, 28 dias | **327** |
| Clics | **0** |
| Posicion media | **7.4** |
| Pagina destino | `/insights/link-budget-la-ecuacion/`, unica |
| Impresiones diarias 11-19 a 11-25 | 10, 7, 20, 21, 34, 48, **105** |

La curva venia acelerando dentro de la propia semana previa al cambio, asi que un aumento de impresiones en la primera lectura **no es efecto del experimento**: la metrica de exito son los clics.

Seguimiento a partir del checkpoint del 2026-12-04, con el bloque B2 del prompt v10: clics e impresiones de la raiz "link budget" con `dimensions=["query","page"]`, la posicion media como guardarrail (si cae de forma sostenida por debajo de 10, posible regresion del cambio de titulo) y la nota de si Google conserva el titulo nuevo o lo reescribe en el SERP. Google tarda semanas en recalcular un fragmento: **las dos primeras lecturas son linea de salida, no resultado**, y no justifican revertir.


**Primera lectura posterior al cambio (checkpoint semanal del 2026-12-04, bloque B2).** Datos de Search Console hasta el **2026-12-02**, es decir **3 dias** de serie posteriores al despliegue del 11-30. Es linea de salida, no resultado.

| Metrica | Linea base (10-29 a 11-25) | 28 dias (11-05 a 12-02) | 7 dias (11-26 a 12-02) |
|---|---|---|---|
| Impresiones de la consulta `link budget` | 327 | **824** | **500** |
| Clics de la consulta `link budget` | 0 | **0** | **0** |
| Posicion media | 7.4 | **7.5** | **7.5** |
| Pagina destino | `link-budget-la-ecuacion`, unica | la misma, unica | la misma (500 de 501 impr.) |

Impresiones diarias de `link budget`: 64, 76, 61, 48, **85, 98, 68** del 11-26 al 12-02 (las tres ultimas, posteriores al cambio). La aceleracion de la semana previa (hasta 105 el 11-25) se mantiene en un rango alto y estable; **como quedo advertido al fijar la linea base, el aumento de impresiones no es efecto del experimento** y la metrica de exito son los clics.

**Hallazgo que la consulta sola no muestra: la pagina si recibio 2 clics, el 2026-12-01.** A nivel de `page`, `/insights/link-budget-la-ecuacion/` registra **2 clics / 112 impresiones el 12-01**, un dia despues del despliegue, y **2 clics / 916 impresiones / posicion 7.3 en los 28 dias**, contra 1 clic / 68 impresiones / posicion 5.8 en los 28 anteriores. Son los primeros clics de la pagina desde el 2026-11-04 (su historia completa de clics es 1 el 09-29, 1 el 10-02, 1 el 11-04 y 2 el 12-01) y **la primera vez que recibe 2 en un mismo dia**.
**Lo que no se puede afirmar.** La fila de `query`+`page` de `link budget` sigue marcando **0 clics**: Search Console no atribuye esos 2 clics a ninguna consulta porque la fila queda por debajo de su umbral de anonimizacion. Dado que `link budget` aporta 500 de las 501 impresiones de la pagina en la semana, lo probable es que vengan de esa consulta o de una variante cercana, **pero la API no lo confirma y no se cuenta como clic de la metrica de exito**. Queda anotado para la lectura de la semana que viene: si el patron se repite, el KPI a nivel de consulta deberia empezar a moverse.
**Guardarrail: sin senal de regresion.** La posicion media se mantiene en 7.5 (base 7.4), muy por encima del umbral de 10, y las impresiones no caen sino que se multiplican por 2.5 contra la linea base. PSI sin regresion en la misma corrida (mobile 98, desktop 100, `lighthouseVersion` 13.6.0), pese a que la pagina paso de 496 a 1,828 palabras con 4 tablas.
**Titulo en el SERP: no comprobable con esta corrida.** La API de Search Console no devuelve el titulo ni el fragmento que Google muestra, asi que **no se puede saber por esta via si conserva "Link budget 5G NR: cuando el uplink limita la cobertura" o lo reescribe**; no se supone ni en un sentido ni en otro. Comprobarlo requiere abrir el SERP a mano, como se hizo el 11-27.
**Sin cambio de estado.** Segunda de las dos lecturas de linea de salida: no justifica revertir ni iterar. La ventana de 4 semanas cierra hacia el 2026-12-28.

**Segunda lectura posterior al cambio (checkpoint semanal del 2026-12-11, bloque B2).** Datos de Search Console hasta el **2026-12-09**, es decir **10 dias** de serie posteriores al despliegue del 11-30. Es la segunda de las dos lecturas declaradas de linea de salida, no resultado.

| Metrica | Linea base (10-29 a 11-25) | 28 dias (11-12 a 12-09) | 7 dias (12-03 a 12-09) | 7 dias previos (11-26 a 12-02) |
|---|---|---|---|---|
| Impresiones de la consulta `link budget` | 327 | **1,330** | **512** | 500 |
| Clics de la consulta `link budget` | 0 | **0** | **0** | 0 |
| Posicion media | 7.4 | **7.4** | **7.2** | 7.5 |
| Pagina destino | `link-budget-la-ecuacion`, unica | la misma, unica | la misma, unica | la misma |

Impresiones diarias de `link budget` del 12-03 al 12-09: **91, 74, 56, 48, 78, 80, 85**. La curva deja de acelerar y se asienta en una meseta de 48 a 98 impresiones diarias, el mismo rango de la semana previa (64 a 98). La consulta sigue siendo, con mucha distancia, la de mas demanda del catalogo.

**Los 2 clics del 12-01 no se repitieron.** A nivel de `page`, `/insights/link-budget-la-ecuacion/` registra **0 clics / 523 impresiones / posicion 7.6 en los ultimos 7 dias**, y **2 clics / 1,416 impresiones / posicion 7.4 en los 28 dias**: esos 2 clics siguen siendo los del 12-01 y no hay ninguno nuevo. La semana cierra con 523 impresiones en primera pagina y cero clics, tanto a nivel de consulta como a nivel de pagina. Es la **quinta semana consecutiva en primera pagina sin un clic atribuible a la consulta**.

**Guardarrail: sin senal de regresion.** La posicion media de la consulta queda en **7.2 a 7.4**, mejor que la linea base de 7.4 y muy por encima del umbral de 10; las impresiones no caen sino que se mantienen cuadruplicadas contra la linea base. No se cumple ninguna condicion de REVERT.

**Titulo en el SERP: sigue sin ser comprobable con esta corrida.** La API de Search Console no devuelve el titulo ni el fragmento que Google muestra, asi que **no se puede saber por esta via si conserva "Link budget 5G NR: cuando el uplink limita la cobertura" o lo reescribe**; no se supone ni en un sentido ni en otro. Comprobarlo requiere abrir el SERP a mano, como se hizo el 11-27.

**Sin cambio de estado, y sin accion.** Se cumplen las dos lecturas de linea de salida previstas. La ventana de 4 semanas cierra hacia el **2026-12-28** y el pendiente 7 de la gobernanza v1.39 dice expresamente no tocar EXP-021 hasta esa fecha. Lo que la lectura del 12-28 tendra que decidir es si el caso es ITERATE: con 1,330 impresiones en 28 dias, posicion 7.4 sostenida y cero clics de consulta, la hipotesis de que el problema era el fragmento empieza a competir con la de que `link budget` tiene una intencion de herramienta que un articulo no satisface, que es justamente el criterio de ITERATE ya escrito arriba. No se adelanta la decision con esta semana.


**Tercera lectura posterior al cambio (checkpoint semanal del 2026-12-18, bloque B2).** Datos de Search Console hasta el **2026-12-16**, es decir **17 dias** de serie posteriores al despliegue del 11-30. Las dos lecturas de linea de salida ya se cumplieron el 12-04 y el 12-11; esta es la primera que trae un movimiento que no es de asentamiento.

| Metrica | Linea base (10-29 a 11-25) | 28 dias (11-19 a 12-16) | 7 dias (12-10 a 12-16) | 7 dias previos (12-03 a 12-09) |
|---|---|---|---|---|
| Impresiones de la consulta `link budget` | 327 | **1,409** | **152** | 512 |
| Clics de la consulta `link budget` | 0 | **0** | **0** | 0 |
| Posicion media de la consulta | 7.4 | **7.1** | **5.7** | 7.2 |
| Pagina destino | `link-budget-la-ecuacion`, unica | la misma, mas 9 impr. de `link-budget-uplink-5g` | idem, 143 vs 9 | la misma, unica |

Impresiones diarias de `link budget` del 12-10 al 12-16: **50, 48, 27, 5, 11, 6, 5**. **La meseta se rompe hacia abajo el 12-13:** de un rango de 48 a 98 diarias sostenido durante dos semanas a un rango de 5 a 11, una caida de alrededor del 90% en cuatro dias. Las 152 impresiones de la semana son **menos de la tercera parte** de las 512 de la semana previa, y arrastran consigo el total del catalogo, que cae de 1,615 a 1,163 impresiones (bloque C).
**La posicion no se deteriora, mejora.** La posicion media de la consulta pasa de 7.2 a **5.7** en la semana y a 4.6 a 2.8 en los ultimos dias de la serie, es decir que la pagina sube mientras las impresiones se desploman. Esa combinacion --menos impresiones con mejor posicion-- **no es una penalizacion ni una perdida de visibilidad**, sino lo que se observa cuando cae el volumen de busquedas o cuando Google deja de mostrar el resultado en consultas largas y lo concentra en las nucleares. **Hipotesis que esta lectura no puede separar:** (a) estacionalidad de fin de ano, que afectaria al catalogo entero y es la mas simple; (b) fin de una expansion temporal de la consulta, consistente con que la curva nunca habia sido estable antes del 11-19; (c) un cambio en el SERP. No se adelanta ninguna; la lectura del 12-28 tendra 12 dias mas y el contraste con el resto del catalogo lo resolvera.
**Primer clic atribuible a la pagina desde el 12-01.** A nivel de `page`, `/insights/link-budget-la-ecuacion/` registra **1 clic / 156 impresiones / posicion 5.6 en los ultimos 7 dias** y **3 clics / 1,469 impresiones / posicion 7.2 en los 28 dias**: los 2 del 12-01 mas **uno nuevo del 12-13**. **A nivel de `query` la consulta `link budget` sigue en 0 clics**, de modo que el clic del 12-13 llego por una consulta que Google anonimizo y no se le puede poner nombre. **GA4 lo confirma por el otro lado:** 12-13, Espana/Mataro, Organic Search, 5 s de interaccion, landing exactamente en esa pagina. **Es la primera visita humana identificable que la pagina recibe desde el 12-01** (Mexico/Acapulco, 39 s), y es el unico clic organico de todo el sitio en la semana.
**Aparece una segunda pagina en la consulta: `link-budget-uplink-5g`.** Con 9 impresiones en posicion 9.4 en los 28 dias (17 impr. en posicion 11.8 a nivel de pagina), frente a las 1,400 de `link-budget-la-ecuacion`. Es un reparto de 155 a 1 y **no hay canibalizacion que tratar hoy**, pero queda anotado porque es el patron que EXP-011 vigila y porque es la primera vez que la consulta objetivo de este experimento toca dos URLs.
**Guardarrail: sin senal de regresion.** La posicion media queda en **5.7 a 7.1**, mejor que la linea base de 7.4 y muy por encima del umbral de 10. No se cumple ninguna condicion de REVERT.
**Titulo en el SERP: sigue sin ser comprobable con esta corrida.** La API de Search Console no devuelve el titulo ni el fragmento que Google muestra, asi que **no se puede saber por esta via si conserva "Link budget 5G NR: cuando el uplink limita la cobertura" o lo reescribe**; no se supone ni en un sentido ni en otro. Comprobarlo requiere abrir el SERP a mano, como se hizo el 11-27.
**Sin cambio de estado, y sin accion.** El pendiente 5 de la gobernanza v1.40 dice expresamente no tocar EXP-021 hasta el **2026-12-28**, fecha en que cierra la ventana de 4 semanas, y nada de esta lectura justifica adelantarla: el guardarrail esta sano y la caida de impresiones no es una condicion de decision del experimento. Lo que si cambia es la pregunta que tendra que responder la lectura del 12-28, que ya no es solo "el fragmento nuevo convierte" sino tambien "habia una base de impresiones real que convertir".


**Cuarta lectura posterior al cambio (checkpoint semanal del 2026-12-25, bloque B2).** Datos de Search Console hasta el **2026-12-24**, es decir **24 dias** de serie posteriores al despliegue del 11-30. Es la ultima lectura antes del cierre de la ventana de 4 semanas, fijado en el **2026-12-28**.

| Metrica | Linea base (10-29 a 11-25) | 28 dias (11-27 a 12-24) | 7 dias (12-18 a 12-24) | 7 dias previos (12-11 a 12-17) |
|---|---|---|---|---|
| Impresiones de la consulta `link budget` | 327 | **1,108** | **6** | 104 |
| Clics de la consulta `link budget` | 0 | **0** | **0** | 0 |
| Posicion media de la consulta | 7.4 | **7.1** | **8.3** | 5.1 |
| Pagina destino | `link-budget-la-ecuacion`, unica | 1,097 impr. frente a 11 de `link-budget-uplink-5g` | 4 frente a 2 | 96 frente a 8 |

**Aviso de comparabilidad:** el corte de Search Console adelanta de 12-16 a 12-24, de modo que las ventanas de 7 dias de esta lectura estan desplazadas 2 dias respecto de las del 12-18; la columna "7 dias previos" (12-11 a 12-17, 104 impresiones) no es la misma ventana que el 12-18 declaro como actual (12-10 a 12-16, 152 impresiones).

**La consulta practicamente desaparece.** Impresiones diarias del 12-18 al 12-24: **4, 0, 0, 1, 0, 0, 1**. Tres dias de la semana no registran ninguna impresion de `link budget`, cosa que no habia ocurrido desde que la consulta entro en la serie. La caida que el 12-18 se describia como "la meseta se rompe hacia abajo" llega a su extremo: de 512 impresiones semanales el 12-03 a 12-09, a 152 el 12-10 a 12-16, a **6** esta semana. En 28 dias siguen contando 1,108 impresiones, pero esa cifra es memoria de la ventana, no demanda presente.

**Lo que esto le hace a la pregunta del experimento.** La hipotesis que se estaba probando --que el problema era el fragmento de busqueda y no el posicionamiento-- **ya no se puede contrastar con esta ventana**: no hay impresiones que convertir. La posicion media se mantiene en 8.3, dentro del umbral de 10, asi que **el guardarrail no se dispara y no hay nada que revertir**; sencillamente desaparecio el volumen. La lectura del 12-28 tendra que decidir sobre un experimento cuya metrica de exito, los clics, nunca tuvo ocasion de moverse despues del 12-13. **Las tres causas candidatas que el 12-18 no podia separar siguen sin separarse**, pero el contraste con el catalogo que entonces se esperaba ya existe y apunta en contra de la estacionalidad simple: el catalogo completo cae un 39% entre semanas (1,079 a 656 impresiones, bloque C), mientras `link budget` cae un 94%. **La caida es especifica de la consulta, no general del sitio.**

**Sin clics nuevos en la pagina.** A nivel de `page`, `/insights/link-budget-la-ecuacion/` registra **0 clics / 4 impresiones / posicion 8.0 en los ultimos 7 dias** y **3 clics / 1,141 impresiones / posicion 7.2 en los 28 dias**: siguen siendo los 2 del 12-01 y el del 12-13, sin ninguno nuevo. `link-budget-uplink-5g` suma 29 impresiones en posicion 13.0 en los 28 dias, sin clics; el reparto del par no cambia de forma relevante.

**Titulo en el SERP: sigue sin ser comprobable con esta corrida.** La API de Search Console no devuelve el titulo ni el fragmento que Google muestra, asi que **no se puede saber por esta via si conserva "Link budget 5G NR: cuando el uplink limita la cobertura" o lo reescribe**; no se supone ni en un sentido ni en otro. Comprobarlo requiere abrir el SERP a mano, como se hizo el 11-27.

**Sin cambio de estado, y sin accion.** El pendiente 3 de la gobernanza v1.40 dice expresamente no tocar EXP-021 hasta el **2026-12-28**. Esta lectura no lo adelanta, pero deja escrito lo que la del 12-28 tendra que ponderar: **cerrar sobre clics seria cerrar sobre una ventana sin impresiones**, y antes de decidir ITERATE o KEEP conviene comprobar a mano si la pagina sigue apareciendo en el SERP de `link budget` y con que titulo.


## Decision
Pendiente.

## Learning
**El diagnostico cambio tres veces, y cada paso invalidaba la conclusion del anterior.** (1) "327 impresiones y 0 clics en posicion 7.4" sugeria un problema de posicionamiento; no lo era. (2) El reparto por pais descarto el desajuste de idioma que parecia obvio al ver una consulta en ingles cayendo en una pagina en espanol. (3) Abrir el SERP real cambio el diagnostico otra vez: posicion 3, compitiendo contra cuatro calculadoras, Wikipedia y MathWorks. Leccion operativa: **ante un CTR anomalo, abrir el SERP antes de reescribir nada**, porque la cifra agregada no dice contra quien se compite ni que espera encontrar quien busca.

**Y la revision tecnica anadio una cuarta vuelta.** La objecion de Salvador sobre la normalizacion resulto infundada en su forma literal, pero correcta en su instinto: al comprobarla aparecio que la brecha entre downlink y uplink no es una constante sino una funcion de la asignacion. Leccion: **un numero unico que resume una asimetria casi siempre esconde una variable libre**; conviene buscarla antes de publicarlo. Sin esa revision, el articulo habria afirmado una regla general falsa con apariencia de rigor.
