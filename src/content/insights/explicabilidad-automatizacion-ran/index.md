---
title: "Explicabilidad en automatización RAN: cómo justificar un cambio que nadie decidió a mano"
pubDate: 2026-12-14
description: "Reconstruye un cambio automatizado en la RAN con una ruta de seis pasos, la fuente de datos de cada uno y la retención mínima que exige cada registro."
coverImage: "./explicabilidad-automatizacion-ran.jpg"
imageAlt: "Render cinematográfico en azul profundo y verde azulado de una línea de tiempo luminosa horizontal con varios puntos de inflexión conectados hacia atrás por un haz de luz, con el rótulo trace"
linkedinUrl: "https://lnkd.in/p/gcMsk9xy"
---

Hay una pregunta que aparece siempre que una red automatizada tiene un mal día, y que nadie anticipa al diseñar el programa de automatización: ¿por qué la red está así, si nadie la dejó así?

El cambio existe, es trazable hasta un lazo, y ese lazo hizo exactamente lo que se le especificó. Aun así, la organización no puede justificarlo ante quien pregunta, que puede ser el cliente, el regulador o el propio comité interno que aprobó la automatización. Esa brecha entre un cambio correcto y un cambio defendible es el verdadero problema de explicabilidad en RAN.

## La explicabilidad no es un atributo del modelo

La discusión técnica suele reducirse a elegir algoritmos interpretables frente a cajas negras. Es una discusión legítima y resuelve poco del problema operativo, por dos motivos.

El primero es que la mayoría de los cambios automatizados en una red no vienen de un modelo de aprendizaje: vienen de funciones deterministas con umbrales, y aun así resultan inexplicables meses después, porque nadie guardó qué condición se cumplió.

El segundo es que la explicación útil no es la del algoritmo, sino la del episodio. Nadie pregunta cómo funciona un MRO en general. Preguntan por qué esa celda, ese martes, a esa hora.

Por eso la explicabilidad se decide en el instante de la escritura. Es una propiedad del registro, y lo que no se capturó mientras ocurría no se recupera reconstruyendo. La exigencia tampoco es la misma en todos los casos: crece con el grado de autonomía del lazo, a lo largo del recorrido de los guiones sueltos a los lazos gobernados que traza [Closed-Loop Automation in the RAN: From Scripts to Governed Loops](/insights/net-automation-maturity/).

## La ruta de reconstrucción, paso a paso

Supongamos el caso típico: degradación de un KPI de movilidad en un clúster, detectada el jueves, con sospecha de origen en un cambio automatizado de días anteriores. Esta es la secuencia que permite cerrar el caso, con la fuente que debe responder a cada paso y la retención mínima que hay que exigirle a esa fuente para que el paso sea posible.

| # | Pregunta que resuelve | Fuente que debe responderla | Retención mínima razonable |
|---|---|---|---|
| 1 | ¿Qué atributos difieren hoy respecto del plan o de la línea base? | Comparación CM contra la configuración de referencia | Línea base vigente más histórico de 12 meses |
| 2 | ¿Cuándo cambió cada uno y cuál era su valor anterior? | Registro de cambios CM con valor previo y nuevo | 12 meses |
| 3 | ¿Qué entidad escribió, por qué interfaz y bajo qué identidad? | Log de aprovisionamiento del SMO o del EMS | 12 meses |
| 4 | ¿Qué estado observaba ese lazo al decidir? | Snapshot de entradas que el propio lazo escribe al actuar | 6 meses |
| 5 | ¿Qué regla, política o umbral se cumplió? | Versionado de políticas y de configuración del lazo | Toda la vida del lazo |
| 6 | ¿Qué efecto midió después y qué concluyó? | Resultado de la ventana de verificación del lazo | 6 meses |

Los pasos 1 a 3 los cubre razonablemente bien cualquier operación madura: son gestión de configuración clásica. Los pasos 4 a 6 son los que faltan casi siempre, y son justo los que convierten una traza en una explicación.

La diferencia práctica se ve al redactar la conclusión del caso. Con los tres primeros pasos se puede escribir: "el lazo de movilidad modificó el offset de 3 a 1 dB en 42 celdas el lunes a las 02:15". Con los seis se puede escribir: "lo hizo porque observaba una tasa de handover fallido por encima del umbral configurado en la política vigente desde octubre, sobre una ventana de 4 horas, y verificó una mejora que resultó ser estacional". La primera frase describe. La segunda permite decidir si hay que corregir el lazo, la política o el umbral.

### Las tres piezas que casi nadie guarda

- **El estado observado en el momento de decidir.** Los contadores PM siguen existiendo, pero reconstruir a posteriori qué veía el lazo exige saber exactamente qué agregación y qué ventana usó. Es más barato que el lazo escriba su propia instantánea de entradas junto con la acción.
- **La versión de la política vigente ese día.** Un umbral que hoy es 2 % pudo ser 5 % en septiembre. Sin versionado, la explicación de un cambio de septiembre se juzga con la regla de diciembre, y parece un error cuando no lo fue.
- **El veredicto de la verificación.** Qué midió el lazo después de actuar y qué concluyó. Un lazo que no deja constancia de su propia evaluación obliga a repetir el análisis entero para saber si se equivocó al decidir o al evaluar.

## Relojes, identidad y el límite de la correlación

Dos detalles de implementación echan a perder la ruta anterior con más frecuencia que cualquier decisión de arquitectura.

El primero es la sincronización de tiempo entre los sistemas que participan. Si el SMO, el EMS y la plataforma de PM difieren en segundos, los pasos 2 y 4 dejan de poder cruzarse con confianza, y un cambio puede aparecer antes del evento que lo motivó.

El segundo es la identidad del escritor. Cuando un lazo actúa a través de una función de otro proveedor, el registro guarda la identidad del ejecutor y no la del solicitante. El cambio queda atribuido al sistema equivocado, y la investigación se detiene en una capa intermedia. Mantener un inventario con esa cadena explícita, en la línea de [The Automation Inventory: You Cannot Govern Loops You Have Not Listed](/insights/automation-inventory-ran-governance/), evita ese callejón.

Vale la pena cerrar con una distinción que ahorra discusiones. Explicabilidad no es lo mismo que precedencia: saber por qué un lazo actuó no dice quién debía ganar cuando dos querían cosas opuestas, que es un problema de diseño tratado en [Conflict Arbitration: When Two Closed Loops Want Opposite Actions](/insights/closed-loop-conflict-arbitration/). Y tampoco es lo mismo que observabilidad: tener los datos disponibles es la condición previa, no la explicación, como se desarrolla en [RAN Monitoring Starts with Data: Building Observability That Operations Can Trust](/insights/data-in-ran/).

Una red automatizada madura no es la que nunca toma una decisión discutible. Es la que, cuando la toma, puede poner por escrito con qué información la tomó.

¿Estás definiendo requisitos de trazabilidad para un programa de automatización RAN? [Hablemos](/#contact).
