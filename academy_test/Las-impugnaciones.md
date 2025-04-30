Una **impugnación** es una petición formal realizada por una persona usuaria (generalmente un/a estudiante) para revisar, corregir o justificar una pregunta específica incluida en un test. Estas impugnaciones suelen estar motivadas por errores percibidos, ambigüedades, discrepancias en la corrección o falta de claridad en el enunciado o las respuestas propuestas.

--- 

## Cómo se generan

Las impugnaciones se generan desde herramientas frontend de evaluación conectadas a la plataforma Odoo. Estas herramientas permiten al alumnado resolver cuestionarios e impugnar directamente preguntas mientras los realizan o revisan. Los datos recogidos son almacenados, gestionados y clasificados en Odoo, donde se lleva a cabo todo el seguimiento por parte del equipo docente o de soporte. Una vez atendidas, las respuestas volverán a presentarse en la plataforma original, cerrando así el ciclo de comunicación entre estudiante y gestor/a.

--- 

## Sus estados

El sistema de impugnaciones utiliza una serie de estados para facilitar su seguimiento y organización a lo largo de todo el proceso de revisión. Estos estados permiten al personal encargado priorizar y gestionar las impugnaciones de manera eficiente.

- **Abierto:** La impugnación ha sido registrada, pero aún no ha recibido respuesta por parte del equipo revisor.
- **Contestado:** La impugnación ha sido revisada y se ha emitido una respuesta, aunque permanece abierta por si se requiere una aclaración adicional.
- **Discusión:** El estudiante, al no estar conforme con la respuesta recibida o al necesitar más explicaciones, solicita aclaraciones, plantea una réplica o expone dudas complementarias.
- **Cerrado:** La revisión se da por concluida, impidiendo nuevas interacciones por parte del estudiante. Se considera resuelta por parte del equipo docente o del personal responsable.

![Vistan Kanban](images/impugnments-view-kanban.png)

En la vista Kanban, cada estado se representa como una columna. Las impugnaciones se mueven automáticamente de una columna a otra al realizar acciones como **contestar** o **cerrar**, permitiendo una visión clara del estado actual de cada solicitud.

--- 

## Localizar

Las impugnaciones registradas en el sistema pueden localizarse fácilmente mediante las distintas vistas que ofrece la interfaz de Odoo. Cada vista permite visualizar la información desde una perspectiva diferente, adaptada a las tareas que se desean realizar: desde una consulta general hasta acciones concretas como responder, cerrar o eliminar una impugnación.

### Vistas

Las impugnaciones pueden visualizarse en cuatro tipos de vista principales: **Kanban**, **Lista**, **Pivot** y **Formulario**. Cada una ofrece ventajas específicas en función de las necesidades de navegación, análisis o intervención.

#### Kanban

La vista Kanban organiza las impugnaciones en columnas que corresponden a sus diferentes estados: *Abierto*, *Discusión*, *Contestado* y *Cerrado*.

![Vista Kanban](images/impugnments-view-kanban.png)

Cada tarjeta en esta vista muestra información clave como el identificador de la impugnación, el nombre del estudiante que la ha presentado y la fecha de creación. Esta vista resulta especialmente útil para tener una panorámica rápida del estado general de las impugnaciones activas.

#### Lista (tree)

La vista de lista presenta las impugnaciones en forma de tabla, facilitando la navegación masiva y la comparación rápida de valores entre registros.

![Vista de lista](images/impugnments-view-list.png)

Entre las columnas disponibles se incluyen el nombre del estudiante, el título (ID de la impugnación), la persona responsable y el creador del registro. Esta vista resulta ideal para aplicar filtros, agrupar información o realizar acciones en lote.

#### Pivot

La vista pivot permite realizar análisis estadísticos sobre las impugnaciones, agrupando datos por campos como el estado, el estudiante o el responsable.

![Vista pivot](images/impugnments-view-pivot.png)

Se puede consultar, por ejemplo, cuántas impugnaciones se encuentran en cada estado por usuario responsable, o por fechas. Esta vista es especialmente útil para supervisores o responsables de seguimiento.

#### Formulario

La vista de formulario ofrece el detalle completo de una impugnación concreta.

![Vista de formulario](images/impugnments-view-form.png)

Incluye información sobre el estudiante, el titular, el contenido de la pregunta impugnada, las respuestas dadas, las réplicas y el estado actual.  
Esta será la vista que permita **[contestar](#contestar)**, **[cerrar](#cerrar-y-o-archivar)** o **[eliminar](#eliminar)** las impugnaciones.

### Filtros

La localización eficiente de impugnaciones en el sistema se ve facilitada por el uso de filtros. Estos permiten refinar la búsqueda según distintos criterios, bien sea para encontrar rápidamente una impugnación específica o para visualizar un conjunto relevante de casos. Odoo ofrece filtros rápidos, predefinidos y personalizados.

#### Rápidos

Los filtros rápidos están disponibles desde el propio campo de búsqueda, situado en la parte superior de la vista. Basta con comenzar a escribir un valor (por ejemplo, un número o nombre), y el sistema desplegará sugerencias basadas en los campos más comunes como *Título*, *Estudiante* o *Responsable*.

![Filtros rápidos](images/impugnments-filters-quick.png)

Esta opción resulta útil cuando se dispone de un dato concreto que permite localizar la impugnación de forma directa.

#### Predefinidos

El menú **Filtros** incluye varias opciones predefinidas, diseñadas para responder a las necesidades más frecuentes del equipo revisor. Entre ellos se incluyen:

- **Mis impugnaciones**: muestra únicamente aquellas vinculadas a preguntas del usuario actual.
- **Impugnaciones activas**: limita la búsqueda a aquellas que aún no han sido resueltas por completo.

![Filtros predefinidos](images/impugnments-filters-predefined.png)

Estos filtros permiten acceder rápidamente a los registros que requieren intervención o seguimiento.

#### Filtros personalizados

Además de los filtros predefinidos, es posible construir **filtros personalizados** que permiten realizar búsquedas específicas combinando condiciones sobre distintos campos del modelo de impugnaciones. Esta funcionalidad se encuentra en la parte inferior del menú **Filtros**, bajo el título *Añadir filtro personalizado*.

En este apartado pueden añadirse una o más condiciones, seleccionando el campo, el operador lógico (por ejemplo, *es igual a*, *contiene*, *no contiene*, etc.) y el valor correspondiente.

Consulte el [este documento](common-search) para saber más sobre los filtros personalizados.

--- 

## Contestar

Una vez recibida una impugnación, el equipo docente o gestor puede emitir una respuesta directamente desde la plataforma. Este proceso se denomina **contestar** y permite registrar oficialmente una réplica, aportando aclaraciones, correcciones o argumentos frente a lo planteado por el alumno o alumna.

![Botón editar](images/impugnments-view-form-edit-button.png)

Para iniciar la respuesta, haz clic en el botón **Editar**, situado en la parte superior izquierda del formulario de la impugnación. Una vez activado el modo de edición, desplázate hacia la parte inferior y pulsa el enlace **Agregar línea** en el apartado **Réplicas**.

![Edición](images/impugnments-view-form-edit.png)

Esto abrirá un asistente en dos pasos para introducir y gestionar la respuesta.

### Paso 1 · Réplica

En la primera pestaña del asistente, se muestra un resumen de la pregunta impugnada, incluyendo su texto y las opciones de respuesta. Debajo, aparece la última réplica registrada (si la hubiera), y se habilita un campo para introducir la nueva respuesta o aclaración.

![Réplica](images/impugnments-answer-reply.png)

Este paso permite responder directamente a los argumentos del estudiante. La respuesta se mostrará en el histórico de réplicas y quedará vinculada a la impugnación.

### Paso 2 · Opciones

La segunda pestaña muestra información técnica adicional sobre el usuario y la impugnación, como la fecha de creación y el usuario que realiza la respuesta.

![Opciones](images/impugnments-answer-options.png)

> **NOTA:**  
> Esta pestaña es opcional y puede ser completamente ignorada si no se necesita modificar datos adicionales. El foco principal debe estar en la redacción de la réplica en el paso anterior.

--- 

## Cerrar

Una vez una impugnación ha sido atendida y no requiere más interacción, se puede **cerrar** para dejar constancia de que se ha resuelto definitivamente.  
Esto se hace pulsando el botón **Cerrar** en la parte superior derecha del formulario.

![Botón cerrar](images/impugnments-view-form-close-button.png)

---

## Archivar y desarchivar

Además de cerrar, una impugnación también puede **archivarse**. Esta acción oculta la impugnación de las vistas habituales sin eliminarla, permitiendo conservarla para referencia futura.  
Para archivarla, pulsa **Acción > Archivar** en la vista de formulario.

![Acción de archivar](images/impugnments-view-form-archive.png)

Para volver a activarla, localízala con un filtro personalizado (`Activo = Falso`) y pulsa **Acción > Desarchivar**.

![Acción de desarchivar](images/impugnments-view-form-unarchive.png)

---

## Eliminar

En caso necesario, una impugnación puede **eliminarse permanentemente**, aunque esta acción es irreversible.  
Por esta razón, se recomienda **archivar** en lugar de eliminar, salvo que se trate de un error evidente o duplicado.

La opción **Suprimir** se encuentra en el menú **Acción** en la parte superior de la vista de formulario.

![Acción de eliminar](images/impugnments-view-form-delete.png)

--- 

# Directrices para responder impugnaciones

Al atender impugnaciones planteadas por el alumnado, es fundamental mantener un enfoque profesional, pedagógico y respetuoso. A continuación, se presentan una serie de buenas prácticas que deben seguirse en todo momento:

## 1. Usar un tono cordial y respetuoso

Evitar cualquier forma de condescendencia o juicio. Comenzar con un saludo breve y finalizar con una despedida amable, si procede.

> Ejemplo:  
> *Gracias por tu consulta. Vamos a revisar el planteamiento.*

## 2. Mensajes claros, directos y transparentes

Responder de forma comprensible, evitando tecnicismos innecesarios. Explicar los motivos de la corrección aplicada y justificar la respuesta con base normativa o argumentativa, si procede.

> Ejemplo:  
> *La respuesta correcta es la opción b) porque así lo indica el artículo X de la normativa Y...*

## 3. Reconocer los errores si los hubiera

Si la impugnación está justificada, admitir el error sin rodeos, explicar la causa (si se conoce) y detallar las medidas correctivas aplicadas.

> Ejemplo:  
> *Efectivamente, la clave estaba equivocada. Ya ha sido corregida y se actualizarán los resultados del test.*

## 4. Evitar respuestas genéricas

Personalizar la respuesta teniendo en cuenta el contenido específico impugnado. El alumnado valora que su consulta haya sido revisada con atención.

## 5. Fomentar el aprendizaje

Aprovechar la impugnación como oportunidad para reforzar contenidos, aclarar conceptos o recomendar recursos complementarios.

> Ejemplo:  
> *Este tema suele generar confusión. Se recomienda revisar la página 42 del manual o el vídeo del tema 5.*

## 6. Actuar con imparcialidad

Evaluar las impugnaciones aplicando los mismos criterios en todos los casos, sin dejarse influir por la identidad de quien presenta la consulta.

## 7. Dejar constancia adecuada

Registrar claramente la respuesta dada en la plataforma. Esto facilita el seguimiento y la trazabilidad de la decisión tomada.

> **Nota final:**  
> La comunicación en torno a impugnaciones forma parte del proceso formativo y puede influir en la confianza del alumnado en el sistema de evaluación. Es una oportunidad para fortalecer la credibilidad y demostrar el compromiso con la calidad educativa.

