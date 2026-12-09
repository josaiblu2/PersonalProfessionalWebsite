---
title: "Por qué una red con muchas automatizaciones se vuelve menos predecible"
pubDate: 2026-12-07
description: "Calcula cuántas horas al día una celda está bajo dos lazos de automatización a la vez y por qué eso resta predictibilidad a la red RAN."
coverImage: "./automatizaciones-red-menos-predecible.jpg"
imageAlt: "Visualización cinematográfica en azul profundo y verde azulado de una celda RAN rodeada por varios anillos de luz concéntricos que se superponen parcialmente, con el rótulo overlap"
linkedinUrl: "https://lnkd.in/p/e2_xvYKw"
---

Automatizar una red promete el efecto contrario al que a veces produce. La expectativa es que cada función automática absorba una clase de decisión y deje el sistema más estable. Lo que se observa en muchas redes conforme el inventario de lazos crece es distinto: la red sigue cumpliendo sus KPI agregados, pero el comportamiento de una celda concreta en una tarde concreta se vuelve difícil de explicar y más difícil todavía de reproducir.

La causa casi nunca está dentro de las funciones. Cada lazo suele hacer exactamente aquello para lo que fue especificado. La pérdida de predictibilidad vive en el espacio entre ellos, y ese espacio crece de una forma que el inventario no deja ver.

## Las parejas crecen más rápido que los lazos

Un programa de automatización se mide por el número de funciones activas. Lo que determina la complejidad real es el número de parejas que pueden encontrarse sobre la misma celda, y eso crece con n(n-1)/2.

| Lazos activos sobre la celda | Parejas posibles |
|---|---|
| 2 | 1 |
| 4 | 6 |
| 6 | 15 |
| 8 | 28 |
| 12 | 66 |

Un piloto típico valida que cada función hace lo suyo, y en el mejor de los casos verifica dos o tres interacciones conocidas. Con ocho lazos, eso deja veinticinco parejas que llegan a producción sin haber sido observadas nunca juntas.

Ese crecimiento es la razón por la que la coordinación deja de ser opcional a partir de cierto nivel de [madurez de automatización](/insights/net-automation-maturity/).

## El solape es temporal antes que lógico

La intuición habitual es que dos funciones solo se estorban si escriben el mismo parámetro. Esa es la forma fácil del problema, y la propiedad exclusiva de parámetros la resuelve. La forma difícil es otra: dos funciones que nunca comparten un atributo sí comparten la celda y el tiempo. Una actúa mientras la otra todavía está midiendo el efecto de su propio cambio, y la segunda atribuye a su acción un movimiento de KPI que no produjo.

Por eso lo que hay que contar no son las escrituras, sino las ventanas de verificación abiertas al mismo tiempo sobre la misma celda.

### El cálculo, con un ejemplo

Supongamos una celda de capa media con cuatro lazos activos. Para cada uno interesa qué fracción del día la celda está dentro de su ventana de verificación.

| Lazo | Cadencia | Ventana de verificación | Horas al día con ventana abierta | Fracción del día |
|---|---|---|---|---|
| MRO (offsets de movilidad) | cada 6 h | 4 h por ejecución | 16 h | 0.667 |
| MLB (balanceo de carga) | cada 15 min | 1 h por ejecución | 24 h | 1.000 |
| Ahorro de energía | 2 transiciones al día | 2 h por transición | 4 h | 0.167 |
| CM masivo de planeación | 1 vez por semana | 24 h | 24 h / 7 días | 0.143 |

Si se tratan las ventanas como independientes entre sí, la probabilidad de que en un instante cualquiera haya una sola ventana abierta (la de MLB, que nunca cierra) es el producto de que las otras tres estén cerradas:

`(1 - 0.667) x (1 - 0.167) x (1 - 0.143) = 0.333 x 0.833 x 0.857 = 0.238`

Es decir, **el 76 % del tiempo hay al menos dos lazos observando la misma celda a la vez: unas 18 horas de cada 24.** Desglosado por pareja, en horas esperadas por día:

| Pareja | Horas al día de solape esperado |
|---|---|
| MRO y MLB | 16.0 |
| MLB y ahorro de energía | 4.0 |
| MLB y CM de planeación | 3.4 |
| MRO y ahorro de energía | 2.7 |
| MRO y CM de planeación | 2.3 |
| Ahorro de energía y CM de planeación | 0.6 |

Dos advertencias honestas sobre este cálculo. La independencia es una simplificación: en la realidad las ventanas están correlacionadas, porque varios lazos se disparan con el mismo evento de tráfico, y eso empuja el solape hacia arriba, no hacia abajo. Y las cadencias del ejemplo son ilustrativas; el ejercicio útil es rehacerlo con las cadencias y ventanas reales de cada red. El punto que sobrevive a cualquier variación de los números es el mismo: con cadencias ordinarias, la condición normal de una celda automatizada no es el aislamiento, es el solape.

## El estado depende del orden

La tercera pieza es la que más complica el diagnóstico. Cuando dos lazos escriben objetos distintos que afectan a la misma métrica, el estado resultante depende de la secuencia en que actuaron. Reproducir el comportamiento ya no consiste en reproducir una configuración, sino en reproducir un calendario: qué corrió, en qué minuto y con qué estado previo.

Un sistema así no es inestable en el sentido clásico. Es irreproducible, que operativamente es peor, porque un problema que no se reproduce tampoco se cierra.

## Lo que devuelve la predictibilidad

No se trata de automatizar menos. Se trata de hacer explícito lo que hoy está implícito:

- **Cadencia declarada por lazo.** Cada función publica cada cuánto evalúa y cuánto dura su ventana de verificación. Sin ese dato, el cálculo anterior no se puede hacer. El criterio para dimensionar esa ventana está en [Closed-Loop Verification Window: How Long to Wait Before Trusting a KPI](/insights/closed-loop-verification-window/).
- **Un escritor por clase de parámetro.** Elimina el solape lógico y deja a la vista el temporal, que es el que de verdad cuesta encontrar.
- **Precedencia decidida antes del incidente.** Cuando dos lazos quieren acciones opuestas, la regla ya debe existir; un árbitro que resuelve la precedencia es lo que impide que gane quien escribió al último. El modelo está desarrollado en [Conflict Arbitration: When Two Closed Loops Want Opposite Actions](/insights/closed-loop-conflict-arbitration/).
- **Inventario con ubicación.** Saber qué función vive en qué parte de la arquitectura y por qué interfaz actúa es la base de todo lo anterior: [De SON a rApps: dónde vive hoy cada función de automatización RAN](/insights/de-son-a-rapps-mapeo-funciones/).

La predictibilidad de una red automatizada no se gana limitando lo que las funciones pueden hacer, sino sabiendo cuándo lo hacen. Un inventario de lazos sin calendario describe capacidades; con calendario, describe comportamiento.

El solape en el tiempo es la mitad del problema. La otra mitad es qué funciones chocan cuando coinciden, y con qué consecuencia. Esa correspondencia, con la terminología de 3GPP y O-RAN y el guardarraíl mínimo de cada caso, está en [The SON-to-rApp Conflict Matrix](/insights/ran-automation-conflict-matrix/).

¿Estás dimensionando el solape entre lazos en un programa de automatización multivendor? [Hablemos](/#contact).
