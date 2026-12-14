---
date: 2026-12-04
title: "prototipado v2: desarrollo y planteamiento (parte 1)"
aliases:
description:
image:
lang: ES
tags:
  - desarrollo
  - publicaciones
cssclasses:
enabletoc: false
password:
unlisted: false
stealth: false
draft: false
---

Mientras que la primera versión del sistema planteaba problemas relacionados con los conocimientos sobre la radio, la interacción con radios existentes, el interés por la propuesta y las preferencias en cuanto a programación y contenidos, la segunda versión se centra en diseñar un **ideal de radio**: un producto **accesible**, de diseño y construcción **modular** y adaptable, que además sea **reparable** sin necesidad de conocimientos técnicos avanzados.

Durante la primera iteración llegamos a la conclusión de que **existen problemas de usabilidad en los modelos de radio actuales**, sobre todo para usuarios jóvenes que no tienen experiencia previa con la radio.
- **Los modelos simples son más fáciles de usar, pero poco resilientes**: no se diseñan a prueba de fallos, ni de usuarios con poca experiencia.
- **Los modelos de emergencia son demasiado complejos**, y esto los vuelve inútiles en situaciones de emergencia. 
- **Ninguno de los modelos probados es reparable**, y ninguna de las personas encuestadas tiene herramientas o conocimientos técnicos suficientes para hacerlo.
- **Ninguno de los modelos va a acompañado de suficiente información sobre las piezas** para que estas puedan tener una segunda vida.

### Objetivo
Mi objetivo para la segunda versión del sistema es diseñar un diagrama de interacción fácil de comprender y accesible, y aprender sobre los componentes internos necesarios para ponerlo en práctica. Intentaré comprender el funcionamiento de la radio para separar sus componentes en módulos que puedan agruparse para formar un producto reparable.

#### Funcionalidad múltiple
Hacer el producto más accesible significa, en muchos casos, usar más materiales. En este caso, vamos a amortizar el sistema multiplicando su funcionalidad. 
- A través de los canales de **acceso y distribución**:
	- Aprendizaje sobre el funcionamiento de la radio en talleres escolares.
	- Promoción del comercio local por medio de campañas de distribución de la radio asociadas a compras en el barrio.
- Durante el **uso**, a través de la **programación de contenidos relevantes**:
	- Información sobre situaciones y eventos cercanos.
	- Promoción de actividades culturales y opciones de ocio cercanas.
	- Promoción de hábitos saludables.
	- Promoción de la participación en actividades que favorecen la inserción social.
- A través de los mecanismos de **reparación y actualización**:
	- Aprendizaje sobre el funcionamiento de la radio en talleres.
	- Aprendizaje sobre la reparación de equipos electrónicos y la reutilización de sus componentes.
- Como **consecuencia de su adopción**:
	- Promoción del uso de un medio de comunicación alternativo a Internet, que continúa funcionando en caso de apagones causados por crisis climáticas o de otro tipo.
	- Mejor respuesta a emergencias por parte de la comunidad en la que se implementa.

### Rediseño de la radio
El primer paso es crear un diagrama de interacción que dé respuesta a los problemas observados en la primera iteración del diseño.

| Problema                                                                                       | Consecuencia de diseño                                                                                                                                                                                        |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| El usuario confunde el volumen y el sintonizador                                               | El sintonizador se convierte en un potenciómetro deslizante horizontal, mientras que el volumen es un potenciómetro en forma de tambor ubicado en el lateral (patrón que actualmente asociamos al volumen)    |
| El usuario olvida extraer la antena                                                            | Antena telescópica ubicada en la parte superior de la radio que no queda nunca totalmente escondida                                                                                                           |
| El usuario no conoce el significado del término "band"                                         | El botón para cambiar de banda distingue entre modos AM y FM                                                                                                                                                  |
| En modelos con demasiadas opciones se vuelve más difícil encontrar las funciones básicas       | La funcionalidad se limita estrictamente a la radio, sin incluir funciones como la linterna, el despertador y otras que añaden complejidad sin proporcionar suficiente valor adicional en caso de emergencia. |
| En modelos simples la gestión de energía no da respuesta a situaciones de emergencia climática | Se prioriza la correcta gestión de varias fuentes de energía sobre otras posibles funcionalidades, reduciendo la carga cognitiva del usuario pero prestando atención a las limitaciones técnicas              |

Además, se intentan preveer escenarios de uso y tener en cuenta posibles problemas de accesibilidad para que el sistema funcione correctamente en contextos reales.

| Contexto de uso                                                                                       | Consecuencia de diseño                                                                                                          |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Para un uso doméstico en el que la radio nos acompaña durante nuestras tareas diarias                 | Asa de transporte que permite colgarla, base plana y peso bien distribuido para evitar caídas, tamaño compacto, altavoz potente |
| Uso personal fuera de casa                                                                            | Asa de transporte, jack de audi                                                                                                 |
| Uso compartido fuera de casa                                                                          | Asa de transporte, tamaño compacto, altavoz potente                                                                             |
| En un contexto de emergencia en el que estamos nerviosos, o por personas con dificultades ergonómicas | Botones grandes, fáciles de comprender y suficientemente diferenciados, estética amable pero no infantil                        |

En la problematización se incluyen escenarios de actualización, reparación y problemas de acceso y distribución.

| Contexto de uso | Consecuencia de diseño |
| --------------- | ---------------------- |
|                 |                        |

1. Descubrimiento
2. Acceso
3. Uso
4. Reutilización
5. Reparación
6. Actualización
7. Asimilación


---

Una vez definidas las necesidades funcionales y ergonómicas, es necesario validarlas mediante una segunda sesión de testeo → [[v2_2_test|¿cómo podemos probar el diseño de la radio?]] 
