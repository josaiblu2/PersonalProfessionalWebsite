---
title: "Link budget 5G NR: cuándo el uplink limita la cobertura"
pubDate: 2026-09-09
description: "Cómo se calcula un link budget en 5G NR, downlink y uplink paso a paso, y por qué la cobertura de uplink se compra estrechando la asignación de PRB."
coverImage: "./LinkBudgetLaEcuacion.png"
imageAlt: "Diagrama técnico de Link Budget para una red celular LTE y 5G mostrando estación base, EIRP, pérdidas de propagación, ganancias de antena, usuario y potencia recibida."
linkedinUrl: "https://www.linkedin.com/posts/salvador-ibarra-luna_rfengineering-ran-linkbudget-activity-7503474863467212802-pXWA?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAHdUJ4B2MN4INncxmIAgZdmF3VYSr1J55o"
---

Antes de instalar una antena.
Antes de hacer un drive test.
Antes de revisar RSRP, SINR o throughput.
Ya deberíamos tener una buena idea de hasta dónde puede llegar nuestra cobertura.
¿Cómo?
Con una de las herramientas más básicas y poderosas de RF: el Link Budget.
En términos simples, un Link Budget contabiliza todo lo que ganamos y perdemos desde que la señal sale del transmisor hasta que llega al receptor.
La lógica parece sencilla:
Potencia transmitida + ganancias − pérdidas = potencia recibida.
Pero detrás de esa ecuación hay prácticamente una historia completa de RF.

* La potencia de transmisión determina con cuánta energía comenzamos el enlace.
* La ganancia de antena ayuda a concentrar esa energía en determinadas direcciones.
* Las pérdidas en feeders, conectores y otros elementos reducen parte de esa potencia antes de radiarla.
* La propagación introduce pérdidas por distancia, frecuencia, obstáculos, penetración y características del entorno.
* La sensibilidad del receptor establece finalmente qué tan débil puede ser la señal antes de que la comunicación deje de ser confiable.

Y todavía necesitamos algo más: margen.
Porque una red celular no opera en condiciones ideales.
Hay edificios, vegetación, vehículos, usuarios indoor, fading y muchas otras variables que hacen que una predicción perfecta en papel pueda convertirse en una experiencia muy diferente en campo.
Por eso el Link Budget no debería responder solamente:
"¿Hasta dónde llega mi señal?"
Debería ayudarnos a responder:
"¿Hasta dónde puedo mantener un servicio confiable bajo las condiciones para las que estoy diseñando?"
Y aquí aparece un error importante.
El Link Budget debe analizarse en ambas direcciones.
Puedes tener suficiente potencia desde la estación base hacia el usuario y, aun así, descubrir que el UE no tiene suficiente margen para cerrar correctamente el uplink.
En ese caso, la cobertura real no necesariamente termina donde deja de escucharse el sitio.
Puede terminar donde el sitio deja de escuchar al usuario.
Esta idea sigue siendo fundamental en LTE, 5G y seguirá siéndolo en las generaciones que vengan.
Podemos tener Massive MIMO, beamforming, automatización, AI y herramientas de planificación cada vez más sofisticadas.
Pero ninguna tecnología elimina la física del enlace.
Después de muchos años trabajando en diseño y optimización de redes, sigo considerando el Link Budget una de esas bases que todo ingeniero RAN debería dominar.
Porque antes de optimizar una red...
primero tenemos que entender si el enlace puede existir.

## La ecuación, término por término

| Término | Qué representa | Signo |
|---|---|---|
| Potencia de transmisión | Con cuánta energía arranca el enlace | Suma |
| Ganancia de antena | Cuánto se concentra esa energía en una dirección | Suma |
| Pérdidas de feeder, conectores y jumpers | Lo que se pierde antes de radiar | Resta |
| Pérdida de propagación | Distancia, frecuencia, obstáculos, penetración | Resta |
| Márgenes | La variabilidad que no está en la media | Resta |
| Sensibilidad del receptor | Hasta qué señal tan débil se sostiene el servicio | Umbral |

La sensibilidad no es un número arbitrario: sale del ruido térmico del ancho de banda que se usa, más la figura de ruido del receptor, más la relación señal a ruido que exige el punto de operación elegido.

## Un ejemplo de ingeniería, no un resultado de planificación

Lo que sigue es un **ejercicio ilustrativo** con valores de referencia de una macro urbana en banda n78, 100 MHz de portadora y una AAU 64T64R. **No es el resultado de planificar una red comercial.** En un proyecto real estos números salen de las hojas de datos del fabricante, de la morfología concreta y de modelos de propagación calibrados. Aquí sirven para enseñar el procedimiento y, sobre todo, una asimetría que se pasa por alto.

**Supuestos declarados, y por qué cada uno es discutible**

- **Potencia agregada de 53 dBm (200 W).** Es la potencia total de la AAU sobre toda la portadora, no la que recibe un usuario. Repartida entre los 273 PRB de 100 MHz con 30 kHz de separación, da una densidad de **28.6 dBm por PRB**.
- **Ganancia de 25 dBi.** Incluye ya la ganancia de array y el beamforming; no se suma nada por encima. Contraste de cordura: el EIRP total resultante son **77.5 dBm**, que es el orden que se publica para una AAU 64T64R de 200 W.
- **SINR de −3 dB.** Punto de operación asumido para QPSK con codificación robusta y un objetivo de BLER del 10 %. **No es un umbral universal de cobertura**: cambia con el esquema de modulación y codificación, con el objetivo de calidad y con las condiciones de recepción.
- **Márgenes.** Sombra 7 dB, cuerpo 3 dB e interferencia 3 dB en downlink y 2 en uplink. El margen de sombra responde a un objetivo estadístico: con una desviación típica de 8 dB, 7 dB equivalen a una fiabilidad en el borde de celda de aproximadamente el 81 %. Subir el objetivo sube el margen y recorta el alcance.
- **Figuras de ruido** de 7 dB en el terminal y 2.5 dB en la estación base, razonables para FR1.

**Downlink, con una asignación de 20 PRB**

| Concepto | Valor | Cómo sale |
|---|---|---|
| Potencia agregada de la AAU | 53.0 dBm | 200 W sobre 273 PRB |
| Densidad por PRB | 28.6 dBm | 53.0 − 10·log₁₀(273) |
| Potencia en 20 PRB | 41.6 dBm | 28.6 + 10·log₁₀(20) |
| Ganancia de antena (array y beamforming incluidos) | 25.0 dBi | |
| Pérdidas de feeder y jumpers | 0.5 dB | AAU integrada |
| **EIRP en esos 20 PRB** | **66.1 dBm** | 41.6 + 25.0 − 0.5 |
| Ruido térmico en 7.2 MHz | -105.4 dBm | −174 + 10·log₁₀(7.2·10⁶) |
| Piso de ruido en el terminal | -98.4 dBm | ruido + 7.0 dB de figura de ruido |
| **Potencia recibida necesaria** | **-101.4 dBm** | piso + (-3.0) |
| Márgenes | 13.0 dB | 7 + 3 + 3 |
| **Pérdida de trayecto máxima admisible** | **154.6 dB** | |

**Uplink, con la misma asignación de 20 PRB**

| Concepto | Valor | Cómo sale |
|---|---|---|
| Potencia del terminal | 23.0 dBm | clase de potencia 3, **potencia total fija** |
| Ganancia de antena del terminal | 0.0 dBi | |
| Ruido térmico en 7.2 MHz | -105.4 dBm | mismo ancho que el downlink |
| Piso de ruido en la estación base | -102.9 dBm | ruido + 2.5 dB de figura de ruido |
| **Potencia recibida necesaria** | **-105.9 dBm** | piso + (-3.0) |
| Ganancia de antena en recepción | 25.0 dBi | |
| Márgenes | 12.0 dB | 7 + 3 + 2 |
| **Pérdida de trayecto máxima admisible** | **141.9 dB** | |

Con esta asignación el uplink admite **12.6 dB menos** de pérdida de trayecto que el downlink. Pero ese número no es una propiedad de la red: es una propiedad de la asignación.

## La brecha no es un número, es una función del ancho asignado

| PRB asignados | Ancho | MAPL downlink | MAPL uplink | Brecha | Alcance relativo del DL |
|---:|---:|---:|---:|---:|---:|
| 4 | 1.4 MHz | 154.6 dB | 148.9 dB | **5.7 dB** | 1.5× |
| 20 | 7.2 MHz | 154.6 dB | 141.9 dB | **12.6 dB** | 2.3× |
| 50 | 18.0 MHz | 154.6 dB | 137.9 dB | **16.6 dB** | 3.0× |
| 100 | 36.0 MHz | 154.6 dB | 134.9 dB | **19.6 dB** | 3.6× |
| 273 | 98.3 MHz | 154.6 dB | 130.6 dB | **24.0 dB** | 4.8× |

Dos lecturas, y la segunda es la que importa.

**El downlink no se mueve.** 154.6 dB con 4 PRB y 154.6 dB con los 273. La potencia de la estación base se reparte entre los PRB, así que al estrechar la asignación bajan por igual la señal y el ruido térmico, y el efecto se cancela. El alcance de downlink es, a efectos prácticos, independiente del ancho que se asigne.

**El uplink sí se mueve, y mucho:** de 130.6 a 148.9 dB. La razón es que los 23 dBm del terminal son potencia *total* y no se reparten: al concentrarlos en menos PRB sube la densidad espectral de la señal mientras el ruido baja con el ancho. Esos 18.3 dB de diferencia entre los dos extremos no los da ningún equipo nuevo, los da el planificador al decidir cuánto ancho asigna en el borde.

De ahí la conclusión práctica: **la cobertura de uplink se compra estrechando la asignación**, y se paga en velocidad. No es una limitación que se resuelva, es un intercambio que se administra.

La columna de alcance relativo traduce la brecha a distancia con un exponente de propagación de 3.5, típico de entorno urbano. Es una aproximación para dar escala, **no un sustituto de los modelos de propagación de 3GPP TR 38.901** que se usan en planificación de NR: con exponente 3.0 las distancias salen mayores y con 4.0, menores.

## Qué se hace cuando el uplink limita

- **Estrechar la asignación en el borde.** Es la palanca de la tabla anterior: menos PRB, más alcance, menos velocidad.
- **Repetición y agregación de slots.** Enviar la misma información varias veces acumula energía en recepción.
- **Uplink suplementario en banda baja.** Mover el uplink a una portadora de menor frecuencia, donde la propagación perdona más, manteniendo el downlink en la banda alta.
- **Mejorar la recepción en el sitio.** Más ramas de recepción y mejor figura de ruido actúan sobre el término que más pesa del lado de la estación base.
- **Fijar el radio de celda con el uplink.** Si se dimensiona con el downlink, el borde se diseña sobre una cobertura que el enlace de retorno no sostiene.

## Qué no demuestra este ejercicio

No demuestra que el uplink limite siempre, ni por cuánto. Demuestra que **la pregunta está mal planteada si no dice con qué asignación**, y que las dos direcciones hay que calcularlas por separado, cada una con su ancho real y su propia sensibilidad, para quedarse con la más restrictiva. Cambia la clase de potencia del terminal, la figura de ruido del receptor, el objetivo de BLER o el margen de sombra, y la tabla se mueve entera.

**La cobertura comienza mucho antes del primer drive test.**
