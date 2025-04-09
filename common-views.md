# Vistas

En Odoo, las vistas determinan cómo se muestra la información en la interfaz de usuario. Cada tipo de vista ofrece una forma distinta de interactuar con los datos, adaptándose a diferentes necesidades según el tipo de información o la acción que se desea realizar. Comprender cómo funcionan las vistas es fundamental para aprovechar todo el potencial de la plataforma.

## Kanban

La vista **Kanban** presenta los registros como tarjetas organizadas en columnas, lo que facilita una visión rápida del estado o categoría de cada elemento. Cada tarjeta puede mostrar información clave del registro, por lo que es una vista adecuada para obtener una visión preliminar de los elementos y acceder rápidamente a sus acciones más comunes.

![Vista Kanban](images/common-view-kanban.png)

En algunos casos, la vista Kanban puede representar flujos de trabajo visuales, como tableros de tareas o seguimiento de impugnaciones. En este tipo de situaciones es común la posibilidad de arrastrar las tarjetas de una columna a otra para actualizar su estado, facilitando así el control del progreso y la reorganización de los elementos.

![Cambiando el estado](images/common-view-kanban-changing-state.png)

## Lista

La vista **Lista** (o Tree) muestra los registros en forma de tabla, permitiendo visualizar múltiples atributos (columnas) al mismo tiempo. Es ideal para realizar búsquedas, filtrados masivos o análisis rápido de múltiples elementos.

![Vista Kanban](images/common-view-tree.png)

Desde esta vista es posible seleccionar múltiples registros, aplicar acciones en lote y acceder rápidamente al detalle de cada uno mediante un clic. También permite ordenación por columnas y agrupación de datos.

## Pivot

La vista **Pivot** permite analizar datos de manera agregada, similar a una tabla dinámica en Excel. Es útil para visualizar indicadores clave, resúmenes y estadísticas agrupadas por distintos criterios (por ejemplo, total de matriculaciones por curso y mes).

![Vista Pivot](images/common-view-pivot.png)

En ella es posible reorganizar las dimensiones y aplicar medidas (como sumas, promedios o conteos), generando reportes dinámicos que se actualizan automáticamente según los filtros aplicados.

## Formulario

La vista **Formulario** está diseñada para trabajar con un único registro a la vez, mostrando todos sus campos de forma organizada. Es la vista principal para la creación, modificación y revisión detallada de datos.

![Vista Formulario](images/common-view-form.png)

En esta vista suelen integrarse, además, botones de acción específicos que permiten realizar sobre el registro individual las acciones más habituales, como generación de informes o cambios de estado. Esta disposición facilita una interacción precisa y contextualizada con cada elemento.

La vista de formulario puede tener, entre otros elementos, los siguientes:

1. **Barra de estado**
2. **Encabezado**
3. **Chatter**

### Barra de estado

La barra de estado aparece generalmente en la parte superior del formulario y muestra la fase actual del registro dentro de un flujo de trabajo. Puede presentar varios estados, tales como "Borrador", "En progreso" o "Cerrado", según el modelo funcional. También es posible avanzar o retroceder entre estados mediante botones de transición.

Este componente resulta especialmente útil para visualizar el progreso de un proceso o ciclo de vida de un registro.

### Encabezado

El encabezado del formulario suele incluir información destacada, como el nombre o título principal del registro. En muchos casos, también se presentan **botones inteligentes**, que ofrecen accesos rápidos a vistas relacionadas, como respuestas, documentos vinculados o tareas asociadas. Estos botones suelen aparecer a la derecha del encabezado, como ocurre con el contador de **Respuestas** en las encuestas.

### Chatter

El **chatter** es un área interactiva ubicada en la parte inferior del formulario. Permite registrar comunicaciones internas y externas relacionadas con el registro, así como planificar acciones futuras. Incluye las siguientes funciones:

- **Enviar mensaje**: útil para comunicaciones internas y externas, como el envío de mensajes entre los usuarios involucrados con el elemento editado.
- **Poner una nota**: para registrar anotaciones internas visibles solo por el equipo.
- **Planificar actividad**: permite programar tareas futuras vinculadas al registro.
- **Adjuntos**: se pueden añadir archivos directamente al registro.
- **Seguir**: permite activar o desactivar las notificaciones sobre el registro.
- **Seguidores**: muestra el número de usuarios que recibirán actualizaciones sobre los cambios en el registro.

La integración del chatter contribuye a centralizar la gestión de la comunicación y la trazabilidad de acciones sobre cada elemento.
