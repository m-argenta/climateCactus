---
date: 2026-11-24
title: "prototipado v1: ¿cómo podemos probar el sistema diseñado?"
aliases:
  - ¿cómo podemos probar un sistema?
description:
image:
lang: ES
tags:
  - desarrollo
  - prototipado
  - publicaciones
cssclasses:
enabletoc: false
password:
unlisted: false
stealth: false
draft: false
---
### ¿Cómo podemos probar un sistema?
Mientras que en el diseño de producto el objetivo es evaluar la funcionalidad del mismo a través de la interacción, cuando gran parte del diseño es sistémico puede ser difícil poner a prueba esos sistemas. He tratado de **centrarme en obtener la información que necesito para poder continuar con el desarrollo del sistema**, en lugar de comenzar a desarrollar un producto.

#### Cuestionario
Primero se presentará a cada potenciar usuario con un cuestionario con preguntas sobre la radio, su barrio o su interés en diferentes programas sugeridos. De estar forma tratan de identificarse las posibles problemáticas que pueden surgir a la hora de implementar el sistema diseñado, e identificarse áreas de acción sobre las que el proyecto debe incidir.

- **¿Cuáles son los dispositivos de radio más comunes, con los que el potencial usuario puede estar más familiarizado?** Se pregunta al usuario cuáles de los siguientes tipos de radio tiene a su disposición:
	- Radio de sobremesa
	- Radio despertador
	- Radio del coche
	- Equipo de música con radio
	- Radio portátil con pilas o batería
	- Radio en el móvil, a través de internet
	- Radio incorporada en otros dispositivos
	- Radio de acampada o de supervivencia
- **¿Cuántos conocimientos tiene, hoy en día, un potencial usuario sobre el funcionamiento de una radio?** Para poder medir el nivel de conocimientos que tiene el potencial usuario sobre el funcionamiento de la radio, se les pide indicar si las siguientes afirmaciones son verdaderas o falsas:
	- La radio FM es una tecnología más nueva, y por tanto tiene un alcance mucho mayor que la radio AM.
	- La radio AM tiene mejor calidad de sonido que la radio FM.
	- Los smartphones suelen tener receptor de radio, es una función básica.
	- En caso de apagón, solo funcionan las frecuencias AM. Las FM no funcionan.
	- La señal de radio no tiene nada que ver con la cobertura del teléfono. Puedes escuchar la radio aunque no tengas cobertura.
	- Algunas radios son capaces de encontrar automáticamente las frecuencias y no es necesario girar un dial para buscarlas a mano.
- **¿Cuántas personas disponen de una radio que se mantiene funcional en caso de emergencia o evento climático?** Se pregunta al potencial usuario si tiene una radio que funcione con pilas, carga solar, manivela o batería recargable. También si, en caso de haber un apagón de 72 horas, dispone de los siguientes recursos: baterías externas, agua embotellada, comida no perecedera, mochila de evacuación.
- **¿Qué relación tiene el potencial usuario con los vecinos de su barrio? ¿Disponen de redes de apoyo en las que confiarían en caso de evento climático?** Se trata de medir la confianza del potencial usuario en su entorno con las siguientes preguntas:
	- ¿Con cuántos vecinos del barrio sueles interactuar a lo largo de la semana?
	- Si necesitases pedir ayuda, ¿cuánto confías en poder recibirla de alguno de tus vecinos?
- **¿Qué barrios se beneficiarían más de la implantación de un proyecto de _Radio vecinal para la acción climática_?** Se pregunta a cada potencial usuario por su código postal y el número de idiomas diferentes que suelen escuchar en su barrio, como forma de medir la diversidad cultural a la que deberá dar respuesta el proyecto.
- **¿Qué tipo de contenido o programación diaria puede interesar a un potencial usuario?** Se mide el nivel de interés del usuario en algunas sugerencias de programación:
	- Un programa de música que te ayuda a descubrir grupos pequeños en tu zona. Te mantiene informado sobre conciertos baratos en locales cercanos.
	- Un programa en el que se leen las cartas que los vecinos mandan a la emisora a través de un buzón o el formulario de contacto de la página web.
	- Un programa de entrevistas con comerciantes del barrio, en el que un periodista les invita a contar la historia de su negocio.
	- Un programa de entretenimiento en directo que hace preguntas a las personas que pasean por la calle.
	- Un programa de música en el que cada día de la semana se dedica a un colectivo local.
	- Un programa de debate en el que los vecinos del barrio denuncian problemas comunes, proponen soluciones posibles y discuten su viabilidad, buscando tener un impacto positivo en la zona.
	- Un programa de entrevistas dedicado a las personas mayores, en el que cuentan su historia y experiencias.
	- Un programa centrado en las iniciativas culturales que se llevan a cabo en tu barrio: exposiciones, talleres, rutas guiadas, jornadas de puertas abiertas, eventos...
	- Interrupciones de la programación habitual para avisar de situaciones que puedan afectarte, como cortes de calles o retrasos en el transporte.
	- Un programa que promueve el ejercicio ofreciendo sesiones guiadas fáciles de seguir con música en varios idiomas.

#### Interacción
La segunda prueba es de interacción. Se presenta al usuario con dos modelos de radio existentes: una radio AM simple y una radio AM/FM de emergencia con funciones adicionales: carga solar, carga con manivela, despertador, función de alarma, doble linterna, altavoz bluetooth. En ambos casos, su objetivo es **sintonizar cualquier emisora**. 

El objetivo es dar respuesta a las siguientes preguntas:
- **¿Cuáles son los errores de interacción más comunes?**
- **¿Es necesario diseñar un modelo de radio más intuitivo, que facilite la interacción en caso de emergencia o por personas que no están familiarizadas con la radio?**
- **¿Qué conocimientos adicionales necesita el usuario para poder utilizar la radio de manera más eficiente? ¿Se pueden proporcionar por medio de cambios en el objeto?**

---

Puedes ver los resultados de las pruebas en la siguiente parte → [[v1_3_feedback|conclusiones de la primera iteración]]

