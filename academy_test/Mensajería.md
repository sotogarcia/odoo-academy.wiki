Odoo disponde de una potente herramienta de mensajería integrada que permite centralizar la comunicación, el seguimiento de cambios y la planificación de actividades asociadas a un registro concreto. Su diseño busca mejorar la trazabilidad de las acciones realizadas y fomentar la colaboración entre usuarios y usuarias dentro del sistema.

---

## El chatter

El chatter es el área situada en la parte inferior derecha de la vista de formulario de muchos modelos en Odoo. A través de él se pueden registrar mensajes, notas internas, actividades programadas y cambios relevantes sobre el registro actual.

![El chatter](images/chatter.png)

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

El historial de actividad recoge, en orden cronológico, todas las acciones registradas en un documento: cambios en campos, mensajes, notas y otros eventos relevantes. Este registro permite conocer con detalle quién hizo qué, cuándo y cómo, favoreciendo la trazabilidad y la transparencia en la gestión.

Cada entrada en el historial muestra:
- La **fecha** del evento.
- La **persona o entidad** que lo realizó.
- El **tipo de acción** (cambio, mensaje, nota...).
- El **detalle del cambio** (por ejemplo, valores antes y después).

![El chatter](images/chatter.png)

En la imagen de ejemplo se observan dos eventos históricos destacados:

- **11 de mayo del 330**:  
  El usuario *Flavio Valerio Constantino* realizó un cambio en el campo **Nombre**, modificando el valor de *Byzántion* a *Kōnstantinoúpolis*.  
  Este evento está resaltado con una estrella dorada, indicando que ha sido marcado como importante.

- **Un buen día del 667 a.E.C.**:  
  *Byzas* registró una nota con el texto "Colonia creada", visible también en el historial como una acción anterior.

**Seguidores visibles**

En la parte superior derecha, se muestra que el usuario *Mehmed II* está siguiendo este registro. Los seguidores recibirán notificaciones cuando se produzcan cambios o se añadan mensajes.

> **NOTA:**
> Puesto que es el único seguidor y que se muestra el texto **Siguiendo** junto con un visto de color verde, podemos presumir que *Mehmed II* es el usuario activo en este momento.

**Marcar como favorito**

La estrella junto al nombre del autor indica que un evento puede destacarse. En la imagen, el cambio realizado por *Flavio Valerio Constantino* está marcado como favorito, mientras que la acción de *Byzas* muestra una estrella sin activar, indicando que también puede destacarse si se desea.

--- 

# Buenas prácticas de uso

El *chatter* de Odoo permite registrar mensajes, notas internas, actividades y cambios asociados a un registro. Su uso adecuado mejora la comunicación, el seguimiento y la transparencia en los procesos. A continuación se enumeran algunas recomendaciones clave para sacarle el máximo partido:

## Mantener la comunicación clara y profesional

- Emplear un lenguaje respetuoso, neutro y comprensible.
- Evitar expresiones ambiguas, jergas o abreviaciones innecesarias.
- Ante situaciones sensibles, optar por una redacción objetiva y conciliadora.

## Usar mensajes para la comunicación externa

- Utilizar **Enviar mensaje** para informar a las personas seguidoras del registro.
- Adjuntar archivos o hacer menciones cuando sea relevante.
- Revisar la lista de destinatarios antes de enviar el mensaje.

## Reservar las notas internas para el equipo

- Usar **Poner una nota** para registrar información útil para el equipo interno.
- Documentar decisiones, dudas o información técnica no visible externamente.

## Planificar actividades con propósito

- Crear actividades con fecha y persona responsable.
- Utilizar los tipos de actividad disponibles para diferenciar tareas (llamada, reunión...).
- Marcar como completadas las actividades una vez resueltas, añadiendo un comentario si es necesario.

## Gestionar seguidores con criterio

- Añadir solo a quienes realmente deban recibir actualizaciones del registro.
- Revisar y actualizar periódicamente la lista de seguidores.
- Usar **Añadir canales** para incluir grupos completos cuando proceda.

## Evitar la sobrecarga de notificaciones

- No usar el *chatter* como herramienta de chat.
- Evitar comentarios triviales o poco relevantes.
- Para conversaciones prolongadas, utilizar medios alternativos y dejar constancia en el *chatter* solo del resumen final.

## Usar las estrellas como marcador personal

- Activar la estrella para marcar mensajes importantes de forma personal.
- No confundir este marcador con tareas pendientes ni indicadores de seguimiento colectivo.

## Revisar el historial antes de actuar

- Leer las entradas previas del *chatter* antes de realizar cambios o responder.
- Verificar qué decisiones o acciones se han tomado anteriormente para evitar duplicidades.

