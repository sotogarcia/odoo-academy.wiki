# Los test

Los **test** constituyen la forma principal de presentar al alumnado las preguntas que previamente se han ido añadiendo al banco de preguntas de la plataforma.

El flujo de trabajo habitual consiste en añadir primero las preguntas al banco, clasificarlas adecuadamente, y a partir de ellas construir los test que se utilizarán.

La **incorporación de preguntas existentes** a un test puede realizarse de dos formas:

- **Manual**: seleccionando directamente las preguntas deseadas de forma individual.
- **Automática**: utilizando filtros o criterios de búsqueda para que el sistema seleccione un conjunto de preguntas de forma dinámica.

Además, es posible crear **[plantillas de test](templates)**, que permiten definir estructuras o patrones de selección automáticos. A partir de estas plantillas pueden generarse múltiples test personalizados, adaptados a diferentes grupos, convocatorias o niveles de dificultad.

También se puede, aunque es menos frecuente, usar directamente el asistente para **[Importar un conjunto de preguntas](#importar-un-conjunto-de-preguntas)** e importar estas, si no existen en el banco de preguntas, a la vez que se añaden al test.

Los test generados en la plataforma no están concebidos para tener carácter **permanente** o **definitivo**. La filosofía del módulo está orientada a que los test se **generen en el momento en el que van a ser utilizados**, asegurando así que incorporan la información más actualizada y adecuada al contexto de aplicación.

No obstante, el sistema también permite **guardar** los test generados, conservarlos para futuras revisiones, o utilizarlos como referencia para nuevos procesos de evaluación o ajuste de contenidos. Estos test almacenados se puden clasificar mediante etiquetas para localizarlos con rapidez.

## Localizar

> **NOTA:** Para más información general sobre [búsquedas en Odoo](common-search).

Los tests existentes en el sistema pueden localizarse a través de las distintas vistas disponibles y empleando tanto filtros rápidos como filtros avanzados.

### Vistas disponibles

Odoo proporciona diferentes vistas para facilitar la gestión y localización de los tests:

- **Vista Kanban:** muestra cada test como una tarjeta con información básica, como el título, número de preguntas o el número de veces que se ha utilizado.

![Vista Kanban](images/test-views-kanban.png)

- **Vista de lista:** presenta los tests en forma de tabla, lo que facilita la visualización de información adicional como tema, responsable, número de preguntas o fecha de última edición.

![Vista de lista](images/test-views-list.png)

- **Vista Pivot:** permite obtener estadísticas agrupadas, por ejemplo, número de tests por responsable o por etiquetas.

![Vista Pivot](images/test-views-pivot.png)

Cada vista puede ser utilizada según las necesidades del momento: exploración general, búsqueda rápida o análisis de datos.

### Filtros rápidos desde el campo de búsqueda

El campo de búsqueda situado en la parte superior permite realizar búsquedas de texto libre. Al comenzar a escribir, se despliega automáticamente una lista de sugerencias que permite buscar directamente en campos específicos como:

- **Nombre**
- **Tema**
- **Etiquetas**
- **Responsable**
- **Tipo de test**
- **ID del test**

Esto permite localizar rápidamente un test si se conoce algún dato relevante.

![Filtros rápidos](images/test-views-search-quick-filter.png)

### Filtros predefinidos

El menú **Filtros** incluye filtros preconfigurados que permiten acotar la búsqueda:

- **Mis tests:** muestra únicamente los tests cuya responsabilidad recae sobre la persona usuaria actual.
- **No usado:** muestra los tests que todavía no han sido asignados o utilizados.

Estos filtros facilitan acceder rápidamente a los tests relevantes en función del contexto de uso.

![Filtros predefinidos](images/test-views-search-predefined-filters.png)


## Crear

Para crear un nuevo test es necesario partir de preguntas previamente existentes en la base de datos. Los tests no contienen preguntas originales creadas directamente en su interior, sino que seleccionan, organizan y presentan preguntas que ya han sido creadas y categorizadas.

Un test puede configurarse manualmente añadiendo preguntas una a una o automáticamente utilizando criterios de selección, como temas, niveles de dificultad o etiquetas.

Además, la plataforma permite generar **plantillas de test** que posteriormente pueden ser utilizadas para crear instancias reales de tests, ya sea de forma manual o automática.

Aunque es posible guardar los tests para su reutilización, la filosofía de la plataforma promueve generar los tests en el momento en que van a ser utilizados, garantizando así que estén actualizados y adaptados al contexto de uso.

### Localización del botón Crear

El botón **Crear** está disponible en la vista de lista o kanban de los tests, en la parte superior izquierda de la pantalla.

![Vista kanban de tests](images/test-views-kanban.png)


### Formulario de creación de test

Al pulsar el botón **Crear** se abrirá un formulario de configuración compuesto por varias pestañas: **Preguntas**, **Detalles** y **Opciones**.


### Preguntas

En esta pestaña se gestionan las preguntas que formarán parte del test. Desde aquí se pueden:

- Añadir preguntas manualmente.
- Editar el orden de las preguntas.
- Visualizar el contenido de cada una de ellas.

![Formulario - Pestaña Preguntas](images/tests-form-view-questions.png)


### Detalles

En esta pestaña se definen los aspectos principales del test, tales como:

- **Descripción:** Información general sobre el contenido del test.
- **Clasificación:** Códigos o etiquetas internas de organización.
- **Titularidad:** Persona responsable del test, autoría y colaboradores.
- **Temas asociados:** Temas o bloques de contenido sobre los cuales versa el test.

![Formulario - Pestaña Detalles](images/tests-form-view-details.png)


### Opciones

Desde esta pestaña se configuran parámetros de presentación y comportamiento, entre los cuales destacan:

- **Tipo de test:** Común, de práctica, de supuestos, etc.
- **Bloques de texto:** Agrupar preguntas en bloques o mantenerlas de forma individual.
- **Escala de corrección:** Cómo se evaluarán las respuestas.
- **Tiempo asignado:** Tiempo máximo disponible para completar el test.
- **Organización de las preguntas:** Saltos de página, reinicio de numeraciones, etc.

![Formulario - Pestaña Opciones](images/tests-form-view-setup.png)


## Modificar

Modificar un test consiste en actualizar cualquiera de sus atributos o componentes: cambiar su título, su configuración, su listado de preguntas o cualquier otra propiedad.

Para modificar un test es necesario primero acceder a su **vista de formulario**. Desde la vista de kanban, lista o pivot, haz clic sobre el nombre del test que deseas editar.

Una vez dentro del formulario, pulsa el botón **Editar** ubicado en la esquina superior izquierda.

![Botón Editar en test](images/academy-tests-questions-edit.png)


### Edición de las secciones del test

Cuando el formulario se encuentra en modo edición, es posible modificar cualquiera de las siguientes pestañas:

- **Preguntas:** Añadir, eliminar o reorganizar las preguntas existentes.
- **Detalles:** Actualizar la descripción, cambiar el titular, añadir colaboradores, modificar la autoría o asociar nuevos temas.
- **Opciones:** Ajustar el tipo de test, la escala de corrección, el tiempo asignado, el comportamiento de los bloques de preguntas, entre otros.

Cada una de estas pestañas corresponde a las mismas opciones disponibles durante la creación de un nuevo test.  
(Véase el apartado [Crear](#crear)).


### Cambios en el estado del test

Si durante la modificación se realizan cambios importantes que afectan a la estructura o contenido esencial del test, conviene revisar su estado y, si procede, actualizarlo o pasar a borrador mientras se completan las revisiones necesarias.  
(Véase también [Estados](#estados)).


> **NOTA:** Es muy importante asegurarse de **guardar** los cambios pulsando el botón **Guardar** en la parte superior de la pantalla una vez terminada la edición, para que las modificaciones se apliquen correctamente.

## Importar un conjunto de preguntas

Existe la posibilidad de emplear el **[Asistente para importación de preguntas](import-wizard)** directamente desde el formulario de test. Este permite incorporar las preguntas al test a la par que se importan al banco de preguntas.

![Iniciar el Asistente](images/tests-form-view-import-question-set.png)

## Archivar y desarchivar

En el sistema de gestión de tests, **archivar** un test es una acción recomendable para aquellos casos en los que se desea retirar un test de uso habitual sin eliminarlo permanentemente. Archivar un test permite conservarlo para consultas futuras, estadísticas o para posibles reutilizaciones posteriores, mientras se oculta de la operativa normal.

Para archivar un test:

1. Accede a la vista de formulario del test que deseas archivar.
2. Haz clic en el botón **Acción** y selecciona **Archivar**.

![Archivar test](images/tests-form-view-archive.png)

Una vez archivado, el test mostrará una **banda roja** en la esquina superior derecha con la etiqueta **ARCHIVADO**.

Para desarchivar un test:

1. Abre el test archivado.
2. Haz clic nuevamente en **Acción** y selecciona **Desarchivar**.

![Desarchivar test](images/tests-form-view-unarchive.png)


## Eliminar

La eliminación de un test es un proceso irreversible. Se debe utilizar esta opción únicamente cuando se esté seguro de que el test ya no es necesario, y no se precisa conservarlo ni siquiera como referencia.

Para eliminar un test:

1. En la vista de formulario del test que deseas eliminar, haz clic en el botón **Acción**.
2. Selecciona **Suprimir**.

![Eliminar test](images/tests-form-view-delete.png)

> **NOTA:** El sistema puede solicitar confirmación antes de realizar la eliminación efectiva para evitar pérdidas accidentales.

