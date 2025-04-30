Odoo disponde de una potente herramienta de mensajería integrada que permite centralizar la comunicación, el seguimiento de cambios y la planificación de actividades asociadas a un registro concreto. Su diseño busca mejorar la trazabilidad de las acciones realizadas y fomentar la colaboración entre usuarios y usuarias dentro del sistema.

---

## El chatter

El chatter es el área situada en la parte inferior derecha de la vista de formulario de muchos modelos en Odoo. A través de él se pueden registrar mensajes, notas internas, actividades programadas y cambios relevantes sobre el registro actual.

![El chatter](images\chatter.png)

No todos los modelos de Odoo disponen de chatter. Además, cuando está presente, las funcionalidades disponibles pueden variar: algunos modelos pueden no permitir la planificación de actividades o mostrar solo el historial de cambios.

Su principal objetivo es ofrecer un canal contextualizado de comunicación y seguimiento para cada registro, ya sea una persona usuaria, una impugnación, una tarea, una oportunidad comercial o cualquier otro objeto del sistema.

--- 

## Elementos

El chatter de Odoo está compuesto por varios bloques funcionales que permiten registrar información, intercambiar mensajes y gestionar tareas asociadas al registro. Cada uno de estos elementos cumple una función específica dentro del flujo de trabajo.

### Mensajes

Permiten enviar comunicaciones visibles a otros usuarios y usuarias del sistema. Estos mensajes pueden incluir comentarios, preguntas o cualquier tipo de intercambio relacionado con el registro.

Para enviar un mensaje:
1. Pulsa en **Enviar mensaje**.
2. Escribe el texto deseado.
3. Opcionalmente, menciona a personas mediante `@nombre`.
4. Pulsa el botón de **Enviar**.

Los mensajes se notifican a través del sistema interno de Odoo y pueden llegar también por correo electrónico si la persona destinataria tiene habilitado ese canal.

### Notas internas

Son anotaciones privadas que no generan notificaciones y están pensadas para uso interno del equipo. Sirven, por ejemplo, para documentar decisiones, observaciones o acciones realizadas que no requieren comunicación externa.

Para dejar una nota:
1. Pulsa en **Poner una nota**.
2. Escribe el contenido.
3. Guarda o cierra la edición.

Las notas aparecen dentro del hilo del chatter, claramente diferenciadas de los mensajes externos.


### Actividades

Las actividades permiten planificar acciones futuras relacionadas con el registro: llamadas, tareas de revisión, reuniones, etc. Estas tareas quedan asociadas al objeto y ayudan a dar seguimiento estructurado a los procesos.

Para planificar una actividad:
1. Pulsa en **Planificar actividad**.
2. Selecciona el tipo (por ejemplo: *Llamada*, *Tarea*, *Correo*).
3. Asigna una persona responsable y una fecha límite.
4. Añade una nota si es necesario y guarda.

Las actividades pendientes aparecerán destacadas en el chatter, y Odoo puede enviar recordatorios automáticamente según la configuración.

--- 

## Seguimiento

Además de permitir la comunicación y planificación de actividades, el chatter incluye un sistema de seguimiento que ayuda a mantener informadas a las personas interesadas en un registro específico.

### Seguidores

Las personas que figuran como **seguidores** recibirán notificaciones cuando se produzcan ciertos cambios o mensajes en el registro. Esto puede incluir actualizaciones de estado, nuevas actividades o respuestas en el hilo del chatter.

Cuando una persona está siguiendo un registro, aparece una marca de verificación verde junto al texto **Siguiendo** en la parte superior derecha del chatter.

Para seguir o dejar de seguir un registro:
- Haz clic en **Siguiendo** (o **Seguir**, si aún no lo haces).
- Marca o desmarca la opción según tu preferencia.

Para gestionar seguidores:
1. Pulsa en el icono de personas junto a **Siguiendo**.
2. Se desplegará una lista con las personas que ya siguen el registro.
3. Desde ahí puedes:
   - Añadir seguidores/as (buscando por nombre).
   - Eliminar seguidores/as existentes pulsando el icono de "x".

### Canales

Los **canales** son grupos de usuarios o usuarias que reciben notificaciones colectivas. Pueden representar departamentos, equipos de trabajo o intereses comunes.

Para añadir un canal:
1. Haz clic en **Siguiendo**.
2. Selecciona **Añadir canales**.
3. Elige uno o varios canales del sistema.

Los canales actúan como seguidores grupales, por lo que cualquier mensaje o acción relevante en el chatter también se compartirá con todas las personas miembros del canal.

--- 

## Historial de actividad

## Historial de actividad

El historial de actividad muestra de forma cronológica todas las acciones relevantes que han tenido lugar sobre un registro. Esto incluye mensajes, notas, cambios realizados en los campos, actualizaciones de estado, y cualquier otra interacción registrada en el chatter.

Gracias a este historial, es posible seguir la evolución completa de un registro, identificar cuándo y por qué se produjeron ciertos cambios, y saber quién los llevó a cabo.

![El chatter](images\chatter.png)

En el ejemplo proporcionado:

- **29 de mayo de 1453**: El usuario "Mehmed II" realizó un cambio en el campo *Nombre*, modificando el valor de "Konstantinoupolis" a "İstanbul". Este cambio queda registrado automáticamente por el sistema, sin necesidad de intervención manual.
  
- **Un buen día del 667 a.E.C.**: El usuario "Byzas" añadió una nota histórica indicando que la colonia fue fundada. Este mensaje aparece en el historial con su respectiva fecha.

Cada entrada en el historial incluye:
- La fecha del evento.
- El nombre de la persona que realizó la acción.
- Una breve descripción de lo que ocurrió.
- (En algunos casos) Un desglose de los campos modificados y sus nuevos valores.

Este historial se encuentra siempre en la parte inferior del chatter, y se actualiza automáticamente con cada interacción registrada.

--- 

# Buenas prácticas de uso

<desarrollar>
