---
title: "Link budget: qué es y por qué el uplink define tu cobertura"
pubDate: 2026-09-09
description: "Qué es el link budget en redes LTE y 5G: potencia, ganancias, pérdidas y margen, y por qué la cobertura real la decide el uplink y no el downlink."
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
| Margen de desvanecimiento | Variabilidad del canal que no está en la media | Resta |
| Sensibilidad del receptor | Hasta qué señal tan débil se sostiene el servicio | Umbral |

La sensibilidad no es un número arbitrario: sale del ruido térmico del ancho de banda que se usa, más la figura de ruido del receptor, más la relación señal a ruido que exige el esquema de modulación y codificación del borde de celda.

## Un ejemplo numérico: 5G NR en 3.5 GHz

Valores típicos de una macro urbana en banda n78 con una AAU 64T64R y 100 MHz de portadora. El objetivo no son las cifras exactas, que cambian con el fabricante y el entorno, sino la estructura y la asimetría que aparece al final.

**Downlink, de la estación base al usuario**

| Concepto | Valor | Cómo sale |
|---|---|---|
| Potencia total de transmisión | 53.0 dBm | 200 W |
| Ganancia de antena, con beamforming | 25.0 dBi | |
| Pérdidas de feeder y jumpers | 0.5 dB | AAU integrada |
| **EIRP** | **77.5 dBm** | 53.0 + 25.0 − 0.5 |
| Ruido térmico en 100 MHz | −94.0 dBm | −174 + 10·log₁₀(100·10⁶) |
| Figura de ruido del UE | 7.0 dB | |
| Piso de ruido en el UE | −87.0 dBm | −94.0 + 7.0 |
| SINR requerida en borde de celda | −3.0 dB | QPSK, codificación robusta |
| **Potencia recibida necesaria** | **−90.0 dBm** | −87.0 + (−3.0) |
| Márgenes: sombra 7 + cuerpo 3 + interferencia 3 | 13.0 dB | |
| **Pérdida de trayecto máxima admisible** | **154.5 dB** | 77.5 + 90.0 − 13.0 |

**Uplink, del usuario a la estación base**

| Concepto | Valor | Cómo sale |
|---|---|---|
| Potencia de transmisión del UE | 23.0 dBm | clase de potencia 3 |
| Ganancia de antena del UE | 0.0 dBi | |
| Ancho de banda asignado | 7.2 MHz | 20 PRB × 12 subportadoras × 30 kHz |
| Ruido térmico en 7.2 MHz | −105.4 dBm | −174 + 10·log₁₀(7.2·10⁶) |
| Figura de ruido de la estación base | 2.5 dB | |
| Piso de ruido en la estación base | −102.9 dBm | −105.4 + 2.5 |
| SINR requerida | −3.0 dB | |
| **Potencia recibida necesaria** | **−105.9 dBm** | −102.9 + (−3.0) |
| Ganancia de antena en recepción | 25.0 dBi | |
| Márgenes: sombra 7 + cuerpo 3 + interferencia 2 | 12.0 dB | |
| **Pérdida de trayecto máxima admisible** | **141.9 dB** | 23.0 + 25.0 + 105.9 − 12.0 |

## El resultado: 12.6 dB que no se ven en el mapa de cobertura

El downlink admite 154.5 dB de pérdida de trayecto y el uplink solo 141.9. La diferencia es de **12.6 dB**, y toda a favor del downlink.

Esos 12.6 dB no son un detalle de hoja de cálculo. Traducidos a distancia, con un exponente de propagación de 3.5 típico de entorno urbano, el downlink alcanza **2.3 veces más lejos** que el uplink, lo que equivale a unas **5.2 veces más área**. Con exponente 3.0 la distancia sube a 2.6 veces y con 4.0 baja a 2.1.

Dicho de otro modo: el usuario sigue viendo barras de señal en el teléfono mucho después de que la estación base ha dejado de escucharlo. La cobertura útil terminó antes, y el mapa de downlink no lo muestra.

La causa principal está a la vista en las dos tablas. El UE transmite con 23 dBm contra los 53 de la estación base, y además concentra su potencia en una fracción del ancho de banda. Esa segunda parte juega a su favor en el ruido, porque menos ancho de banda es menos ruido térmico, pero no alcanza a compensar los 30 dB de diferencia en potencia.

## Qué se hace cuando el uplink limita

- **Reducir los PRB asignados en el borde.** Menos ancho de banda baja el piso de ruido y sube la pérdida admisible, a costa de velocidad. Es cambiar throughput por cobertura.
- **Repetición y agregación de slots.** Enviar la misma información varias veces acumula energía en recepción.
- **Uplink suplementario en banda baja.** Mover el uplink a una portadora de menor frecuencia, donde la propagación perdona más, manteniendo el downlink en la banda alta.
- **Mejorar la recepción en el sitio.** Más ramas de recepción y mejor figura de ruido actúan directamente sobre el término que más pesa.
- **Diseñar con el uplink como referencia.** Si el radio de celda se fija con el downlink, el borde se diseña sobre una cobertura que no existe en la práctica.

## Qué se asumió aquí

Las cifras son valores de referencia de una macro urbana en n78, no medidas de una red concreta. Cambian con el fabricante, la configuración de la AAU, la carga, la altura de antena y el entorno de propagación. Lo que no cambia es el procedimiento: calcular las dos direcciones por separado, con el ancho de banda real de cada una, y quedarse con la más restrictiva.

**La cobertura comienza mucho antes del primer drive test.**
