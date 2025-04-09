# Vistas

En Odoo, las vistas determinan cómo se muestra la información en la interfaz de usuario. Cada tipo de vista ofrece una forma distinta de interactuar con los datos, adaptándose a diferentes necesidades según el tipo de información o la acción que se desea realizar. Comprender cómo funcionan las vistas es fundamental para aprovechar todo el potencial de la plataforma.

## Kanban

La vista **Kanban** presenta los registros como tarjetas organizadas en columnas, lo que facilita una visión rápida del estado o categoría de cada elemento. Cada tarjeta puede mostrar información clave del registro, por lo que es una vista adecuada para obtener una visión preliminar de los elementos y acceder rápidamente a sus acciones más comunes.

![Vista Kanban](images/common-view-kanban.png)

En algunos casos, la vista Kanban puede representar flujos de trabajo visuales, como tableros de tareas o seguimiento de impugnaciones. En este tipo de situaciones es común la posibilidad de arrastrar las tarjetas de una columna a otra para actualizar su estado, facilitando así el control del progreso y la reorganización de los elementos.

![Cambiando el estado](images/common-view-kanban-changing-state.png)

## Lista

La vista **Lista** (o Tree) muestra los registros en forma de tabla, permitiendo visualizar múltiples atributos (columnas) al mismo tiempo. Es ideal para realizar búsquedas, filtrados masivos o análisis rápido de múltiples elementos.

Desde esta vista es posible seleccionar múltiples registros, aplicar acciones en lote y acceder rápidamente al detalle de cada uno mediante un clic. También permite ordenación por columnas y agrupación de datos.

## Pivot

La vista **Pivot** permite analizar datos de manera agregada, similar a una tabla dinámica en Excel. Es útil para visualizar indicadores clave, resúmenes y estadísticas agrupadas por distintos criterios (por ejemplo, total de matriculaciones por curso y mes).

En ella es posible reorganizar las dimensiones y aplicar medidas (como sumas, promedios o conteos), generando reportes dinámicos que se actualizan automáticamente según los filtros aplicados.

## Formulario

La vista **Formulario** está diseñada para trabajar con un único registro a la vez, mostrando todos sus campos de forma organizada. Es la vista principal para la creación, modificación y revisión detallada de datos.

En esta vista suelen integrarse, además, botones de acción específicos que permiten realizar sobre el registro individual las acciones más habituales, como generación de informes o cambios de estado. Esta disposición facilita una interacción precisa y contextualizada con cada elemento.

