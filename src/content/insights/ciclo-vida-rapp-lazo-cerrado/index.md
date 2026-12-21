---
title: "El ciclo de vida de un rApp: de la idea al lazo cerrado en producción"
pubDate: 2026-11-30
description: "Recorre el ciclo de vida de un rApp en siete etapas, con el criterio de entrada, el artefacto que entrega cada una y quién la firma."
coverImage: "./ciclo-vida-rapp-lazo-cerrado.jpg"
imageAlt: "Ilustración cinematográfica de una línea de siete bloques luminosos que avanza hacia un lazo cerrado sobre un nodo 5G, con el rótulo RAPP LIFECYCLE en la parte superior"
linkedinUrl: "https://lnkd.in/p/g4_jsTfT"
---

La mayor parte del material sobre rApps describe el destino: una función que observa la red, decide y actúa sin intervención humana. El camino para llegar ahí se trata como un detalle de implementación, y es justo donde se consumen los trimestres.

Un rApp que funciona en laboratorio y un rApp con permiso de escritura en la red viva están separados por varias etapas, cada una con su propia pregunta y su propio criterio para avanzar. Cuando esas etapas no están escritas, el proyecto avanza por conversaciones y el salto a producción acaba decidiéndose por calendario comercial.

## Las siete etapas y el artefacto que entrega cada una

| # | Etapa | Criterio de entrada | Artefacto que entrega | Quién lo firma |
|---|---|---|---|---|
| 1 | Idea | Un problema de red que hoy alguien resuelve a mano y que se repite | Enunciado del problema, KPI objetivo y KPI de guardia | Ingeniería de optimización |
| 2 | Viabilidad de datos | Existe el dato, con la granularidad y el retardo que la decisión necesita | Inventario de datos consumidos, con productor y periodicidad de cada uno | Dueño del dato en OSS |
| 3 | Diseño de la decisión | El dato alcanza y la escala de tiempo cabe en el Non-RT RIC | Lógica de decisión, parámetros que escribirá y límite de celdas por corrida | Arquitectura de automatización |
| 4 | Integración y onboarding | La plataforma expone por R1 los servicios que el rApp pidió | Registro de identidad y roles, y pruebas de consumo de datos | Plataforma SMO |
| 5 | Sombra | El rApp calcula sobre tráfico real sin escribir | Comparación entre su decisión y la del ingeniero, caso por caso | Ingeniería de optimización |
| 6 | Recomendación | Su acierto en sombra es aceptable y el rollback está probado | Tasa de propuestas aprobadas sin modificación | Operaciones |
| 7 | Lazo cerrado supervisado | Scorecard de preparación aprobado, con blast radius acotado | Política de activación, umbrales y procedimiento de congelación | Operaciones y arquitectura |

La tabla sirve en las dos direcciones. Hacia adelante, dice qué falta para avanzar. Hacia atrás, explica por qué un rApp lleva ocho meses detenido: casi siempre está esperando un artefacto de la etapa 2 que nadie se asignó.

## Donde se detienen de verdad los rApps

La etapa 2 es la que más proyectos frena, y no por falta de modelos. Una función solo puede decidir con lo que la plataforma le entrega: los servicios de exposición de datos del framework llevan hasta el rApp lo que producen los productores de datos del SMO, de modo que el rApp es consumidor y no dueño de su propia entrada.

Eso convierte tres preguntas en requisitos de arranque, no en hallazgos de integración:

- **Qué contadores, trazas o alarmas necesita la decisión**, con nombre y no por categoría.
- **Con qué granularidad y con qué retardo llegan**, porque un dato correcto que llega tarde no sostiene una decisión rápida.
- **Quién es el productor**, ya que si el dato lo expone otro sistema, el rApp hereda la disponibilidad de ese sistema.

Es la misma conclusión que desarrollé en [el verdadero reto de los rApps](/insights/real-challenge-rapps/): el obstáculo rara vez es el algoritmo. Y antes de la etapa 3 conviene tener resuelto dónde vive la función y por dónde escribe, que es el mapa de [De SON a rApps](/insights/de-son-a-rapps-mapeo-funciones/).

## El onboarding es un trámite de identidad

La etapa 4 suele presupuestarse como un despliegue de contenedor y se comporta como un alta de usuario con privilegios. Un rApp debe registrar su identidad, sus roles y sus metadatos operativos precisamente para que la autorización pueda ser granular, y su comunicación con los servicios del framework viaja sobre TLS mutuo. En términos prácticos, lo que se negocia en esta etapa es un permiso: qué objetos puede leer esa función y sobre cuáles puede escribir.

Hay un detalle de diseño de O-RAN que conviene tener presente en todo el recorrido. El ciclo de vida del rApp está desacoplado a propósito del ciclo de vida del Non-RT RIC, del SMO y de la propia RAN, para que una empresa distinta a la del proveedor de la plataforma pueda desarrollarlo y actualizarlo por su cuenta. La consecuencia operativa es que la madurez no se hereda: que la plataforma esté integrada y certificada no dice nada sobre si esa función concreta está lista para escribir. Cada rApp pasa sus propias etapas, incluso el quinto rApp del mismo proveedor.

## Las dos etapas que casi todos se saltan

El salto que más daño hace es ir de la etapa 4 a la 7 porque la demostración salió bien. Las etapas 5 y 6 existen para producir evidencia que ninguna demostración puede dar.

En **sombra**, el rApp consume datos reales, calcula su decisión y no escribe nada. Lo valioso no es que no rompa, sino la comparación: para el mismo caso, qué habría hecho el rApp y qué hizo el ingeniero. Las discrepancias se revisan una por una, y de ahí salen la mitad de los ajustes de umbrales.

En **recomendación**, el rApp escribe con aprobación humana. Esta etapa produce una métrica difícil de discutir, la proporción de propuestas que se aprueban sin modificación. Mientras ese número sea bajo, el humano no es un trámite, es el control de calidad. Cuando se sostiene alto durante varias semanas y sobre casos variados, quitar la aprobación deja de ser un acto de fe.

El criterio para entrar a la etapa 7 es el único que no conviene improvisar, y para eso sirve el [Closed-Loop Readiness Scorecard](/insights/closed-loop-readiness-scorecard/): ventana de verificación definida, disparador de rollback probado, blast radius acotado, conflictos listados y congelación en un paso.

## El retiro, la etapa que nadie diseña

Un rApp se apaga por muchas razones: el proveedor cambia, la función se absorbe en otra, el caso de uso deja de existir. El framework del Non-RT RIC permite dar de alta, desplegar y terminar rApps, así que apagarlo es sencillo. El problema es lo que queda.

Cuando una función se retira, los parámetros se quedan en el último valor que ella eligió. Ese valor fue correcto bajo una lógica que ya no está, nadie lo reconoce como propio y sobrevive a la siguiente auditoría porque nada lo marca como anómalo. Cuatro reglas evitan esa herencia:

1. Dejar registrado, desde la etapa 3, el conjunto exacto de parámetros que el rApp puede escribir.
2. Guardar el valor previo a la primera escritura del rApp, no solo el de la última.
3. Decidir en el retiro, parámetro por parámetro, si se congela el valor actual o se devuelve al de referencia.
4. Reasignar la propiedad de esos parámetros a una persona o a otra función, nunca dejarlos sin dueño.

El ciclo de vida de un rApp no termina en el lazo cerrado. Termina cuando alguien puede explicar, después de apagarlo, por qué la red quedó configurada como quedó.

El ciclo de vida de un rApp supone un modelo operativo que lo sostenga. Dónde encaja ese modelo, de los scripts a los lazos gobernados, está en [Closed-Loop Automation in the RAN](/insights/net-automation-maturity/).

Si estás ordenando el recorrido de un portafolio de rApps y quieres una segunda opinión sobre las puertas entre etapas, [conversemos](/#contact).
