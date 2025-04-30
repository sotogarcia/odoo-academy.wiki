Los **test** constituyen la forma principal de presentar al alumnado las preguntas que previamente se han ido añadiendo al banco de preguntas de la plataforma.

El flujo de trabajo habitual consiste en añadir primero las preguntas al banco, clasificarlas adecuadamente, y a partir de ellas construir los test que se utilizarán.

La **incorporación de preguntas existentes** a un test puede realizarse de dos formas:

- **Manual**: seleccionando directamente las preguntas deseadas de forma individual.
- **Automática**: utilizando filtros o criterios de búsqueda para que el sistema seleccione un conjunto de preguntas de forma dinámica.

Además, es posible crear **[plantillas de test](templates)**, que permiten definir estructuras o patrones de selección automáticos. A partir de estas plantillas pueden generarse múltiples test personalizados, adaptados a diferentes grupos, convocatorias o niveles de dificultad.

También se puede, aunque es menos frecuente, usar directamente el asistente para **[Importar un conjunto de preguntas](#importar-un-conjunto-de-preguntas)** e importar estas, si no existen en el banco de preguntas, a la vez que se añaden al test.

Los test generados en la plataforma no están concebidos para tener carácter **permanente** o **definitivo**. La filosofía del módulo está orientada a que los test se **generen en el momento en el que van a ser utilizados**, asegurando así que incorporan la información más actualizada y adecuada al contexto de aplicación.

No obstante, el sistema también permite **guardar** los test generados, conservarlos para futuras revisiones, o utilizarlos como referencia para nuevos procesos de evaluación o ajuste de contenidos. Estos test almacenados se puden clasificar mediante etiquetas para localizarlos con rapidez.

---

## Localizar

Antes de poder crear o modificar un test, es importante saber cómo localizar los tests existentes en la plataforma. Para ello, el sistema ofrece diversas herramientas de búsqueda y visualización que permiten acceder de forma rápida y eficiente a los registros ya creados.

> **NOTA:**
> Puede consultar más información sobre las vistas en Odoo en el documento [vistas](common-views).

### Vistas disponibles

El módulo pone a disposición varias vistas que permiten consultar los tests en distintos formatos, según la información que se desee priorizar. Estas vistas facilitan tanto la navegación general como la obtención de detalles específicos o estadísticas.

- **Vista Kanban:** muestra cada test como una tarjeta con información básica, como el título, número de preguntas o el número de veces que se ha utilizado.

![Vista Kanban](images/test-views-kanban.png)

- **Vista de lista:** presenta los tests en forma de tabla, lo que facilita la visualización de información adicional como tema, responsable, número de preguntas o fecha de última edición.

![Vista de lista](images/test-views-list.png)

- **Vista Pivot:** permite obtener estadísticas agrupadas, por ejemplo, número de tests por responsable o por etiquetas.

![Vista Pivot](images/test-views-pivot.png)

Cada vista puede ser utilizada según las necesidades del momento: exploración general, búsqueda rápida o análisis de datos.

### Filtrado de resultados

Para acotar el número de resultados mostrados y localizar tests concretos de forma más precisa, el sistema ofrece diferentes opciones de filtrado. Estas opciones incluyen filtros rápidos, filtros predefinidos y la posibilidad de construir filtros personalizados en función de las necesidades de búsqueda.

> **NOTA:**
> Puede consultar más información al respecto el el documento [Cuadro de búsqueda](common-search).

#### Filtros rápidos desde el campo de búsqueda

El campo de búsqueda situado en la parte superior permite realizar búsquedas de texto libre.  

![Filtros rápidos](images/test-views-search-quick-filter.png)

Al comenzar a escribir, se despliega automáticamente una lista de sugerencias que permite buscar directamente en campos específicos como:

- **Nombre**: filtra los resultados mostrando únicamente aquellos tests cuyo nombre contenga el texto introducido.
- **Tema**: filtra los resultados mostrando únicamente los tests vinculados a un tema cuyo nombre contenga el texto introducido.
- **Etiquetas**: filtra los resultados mostrando únicamente los tests asociados a etiquetas cuyo nombre contenga el texto introducido.
- **Responsable**: filtra los resultados mostrando únicamente los tests cuya persona responsable contenga el texto introducido en su nombre.
- **Tipo de test**: filtra los resultados mostrando únicamente los tests cuyo tipo contenga el texto introducido.
- **ID del test**: filtra los resultados mostrando únicamente los tests cuyo identificador contenga, en orden, las cifras introducidas.

Esto permite localizar rápidamente un test si se conoce algún dato relevante.

#### Filtros predefinidos

El menú **Filtros** incluye filtros preconfigurados que permiten acotar la búsqueda:

![Filtros predefinidos](images/test-views-search-predefined-filters.png)

Los filtros predefinidos actualmente disponibles son los siguientes:

- **Mis tests:** muestra únicamente los tests cuya responsabilidad recae sobre la persona usuaria actual.
- **No usado:** muestra los tests que todavía no han sido asignados o utilizados.

Estos filtros facilitan acceder rápidamente a los tests relevantes en función del contexto de uso.

#### Filtros personalizados

Además de las opciones de búsqueda rápidas y los filtros predefinidos, el sistema permite construir [filtros personalizados](common-search#búsquedas-avanzadas). Esta funcionalidad resulta especialmente útil cuando se requiere localizar tests basándose en combinaciones específicas de criterios o condiciones avanzadas.

> **NOTA:**
> Puede consultar más información al respecto en el apartado [búsquedas avanzadas](common-search#búsquedas-avanzadas).

---

## Crear

Un test puede configurarse manualmente añadiendo preguntas una a una o automáticamente utilizando criterios de selección, como temas, niveles de dificultad o etiquetas.

Además, la plataforma permite generar **[plantillas de test](las-plantillas)** que posteriormente pueden ser utilizadas para crear instancias reales de tests, ya sea de forma manual o automática.

El módulo fue ideado para crear test a partir de las preguntas previamente existentes en la base de datos. Aunque es posible crearlas directamente en su interior no se recomienda.

Aunque es posible guardar los tests para su reutilización, la filosofía de desarrollo promueve generar los tests en el momento en que van a ser utilizados, garantizando así que estén actualizados y adaptados al contexto de uso.

### Localización del botón Crear

El botón **Crear** está disponible en la vista de lista o kanban de los tests, en la parte superior izquierda de la pantalla.

![Botón crear test](images/test-views-kanban-create-button.png)


### El formulario de test

Una vez pulsado el botón **Crear**, se accede a un formulario que permite configurar todos los aspectos del test.  
Este formulario está organizado en varias pestañas para facilitar una gestión ordenada y modular de la información: **Preguntas**, **Detalles** y **Opciones**.  
Cada pestaña recoge un conjunto específico de atributos que definen el contenido, la estructura y las condiciones de uso del test.  

![Formulario - Pestaña Preguntas](images/test-form-view-questions.png)

A continuación se describen las principales funcionalidades de cada una de ellas.

#### Preguntas

La pestaña **Preguntas** del formulario de creación o edición de un test permite gestionar el listado de preguntas que formarán parte del mismo.  
Desde esta sección es posible añadir preguntas manualmente, reorganizarlas según el orden deseado y consultar su contenido.

##### Añadir preguntas manualmente

Para añadir preguntas de forma manual al test:

1. Pulsa el botón **Añadir una línea** disponible en la parte inferior de la tabla de preguntas.
2. Se abrirá un cuadro de búsqueda que permitirá localizar preguntas existentes en la base de datos.
3. Una vez localizada la pregunta deseada, selecciónala para incorporarla al listado.

![Añadir pregunta manualmente](images/test-views-form-manually-append-question.png)

Este procedimiento puede repetirse tantas veces como sea necesario para conformar el test de manera personalizada.

##### Ordenar preguntas

El orden en el que aparecen las preguntas puede ser modificado fácilmente:

1. Sitúa el puntero del ratón sobre el icono de **arrastre** situado a la izquierda de cada fila.
2. Arrastra la pregunta hacia arriba o hacia abajo hasta situarla en la posición deseada.

![Cambiar orden de las preguntas](images/test-views-form-change-sequence.png)

El orden definido en esta pestaña será el que se respete posteriormente al presentar el test al alumnado, salvo que se active la opción de orden aleatorio en la pestaña **Opciones**.

##### Consultar el contenido de una pregunta

Para revisar el contenido de una pregunta añadida al test:

1. Haz clic sobre el nombre de la pregunta en el listado.
2. Se abrirá una ventana emergente mostrando el contenido completo de la pregunta, sus respuestas alternativas y su configuración asociada.

![Abrir contenido de la pregunta](images/test-views-form-open-question.png)

Esta funcionalidad resulta especialmente útil para comprobar la adecuación de las preguntas seleccionadas sin necesidad de abandonar el formulario de creación del test.

#### Detalles

En esta pestaña se definen los aspectos principales del test, tales como:

![Formulario - Pestaña Detalles](images/test-form-view-details.png)

- **Descripción**
	- **Última edición:** fecha en la que se realizaron las últimas modificaciones relevantes en el test. Este campo se actualiza automáticamente.
	- **Descripción:** texto libre que permite resumir el contenido, la finalidad o el contexto del test. Es útil para identificarlo rápidamente o para proporcionar información adicional a otras personas usuarias.

- **Clasificación**
	- **Código:** identificador interno opcional que permite referenciar el test de forma rápida en comunicaciones internas o informes.
	- **Etiquetas:** conjunto de etiquetas asociadas al test que permiten su clasificación adicional según criterios libres o transversales, facilitando su localización mediante filtros.

- **Titularidad:**

	Véase el documento [Propiedad intelectual](propiedad-intelectual) para más información sobre cómo se asigna y gestiona la responsabilidad del test.
	  
- **Temas:**

	Relación de nombres de temas (únicos) asociados a las preguntas que forman parte del test.  
	Esta información se genera de manera automática a partir de las preguntas incluidas, permitiendo identificar rápidamente el ámbito temático del test.

#### Opciones

Desde esta pestaña se configuran parámetros de presentación y comportamiento, entre los cuales destacan:

![Formulario - Pestaña Opciones](images/test-form-view-setup.png)

- **Presentación**
  - **Tipo de test:** permite seleccionar el tipo de cuestionario que se desea generar de entre los disponibles.
  - **Repetir imágenes:** determina si las imágenes asociadas a preguntas deben ser mostradas en todas las páginas donde las preguntas aparezcan o solo en su primer uso.

- **Bloques**
  - **Bloques de texto:** permite activar la separación del test en bloques temáticos o lógicos, añadiendo encabezados de texto al comienzo de cada grupo de preguntas.
  - **Organizar bloques:** organiza automáticamente las preguntas siguiendo el orden de los bloques definidos, garantizando que las preguntas de un mismo bloque se presenten juntas.
  - **Reiniciar numeración:** al activar esta opción, la numeración de las preguntas se reiniciará en cada nuevo bloque, comenzando siempre desde 1.
  - **Saltos de página:** permite insertar un salto de página automático al comienzo de cada bloque cuando el test se genera en formato imprimible.

- **Escala de corrección** (opciones útiles sólo para el frontend de test)
  - **Escala de corrección:** define seleccionar el esquema de valoración utilizado en la corrección del test (por ejemplo, respuestas correctas suman puntos, respuestas incorrectas restan, etc.).
  - **Tiempo por:** establece la unidad de tiempo asociada a cada pregunta o bloque de preguntas (por ejemplo, minutos por bloque o minutos por test completo).
  - **Tiempo:** define el límite total de tiempo disponible para completar el test. Puede fijarse manualmente o calcularse automáticamente en función del número de preguntas y la unidad de tiempo seleccionada.
  - **Bloquear tiempo:** si está activado, el límite de tiempo fijado será estricto y no podrá ser modificado posteriormente por la persona usuaria que realice el test.

---

## Modificar

Es posible actualizar cualquiera de sus atributos o componentes de un test: cambiar su título, su configuración, su listado de preguntas o cualquier otra propiedad.

Para modificar un test es necesario primero acceder a su **vista de formulario**.  
Desde la vista de kanban, lista o pivot, haz clic sobre el nombre del test que deseas editar.

Una vez dentro del formulario, pulsa el botón **Editar** ubicado en la esquina superior izquierda.

![Botón Editar en test](images/test-views-edit-button.png)

### Edición del test

Cuando el formulario se encuentra en modo edición, es posible modificar cualquiera de las pestañas disponibles.  
Los atributos modificables y las funcionalidades ofrecidas son exactamente las mismas que durante el proceso de creación del test.

Las pestañas editables son:

- **Preguntas:** permite añadir nuevas preguntas, eliminar preguntas existentes o reorganizar su orden dentro del test.
- **Detalles:** permite actualizar la descripción del test, cambiar la persona titular, añadir o modificar colaboradores, actualizar la autoría o asociar nuevos temas derivados de las preguntas incorporadas.
- **Opciones:** permite ajustar parámetros como el tipo de test, la escala de corrección, el tiempo total asignado o la configuración relativa a los bloques de preguntas.

Para consultar una descripción detallada de cada pestaña y de sus opciones disponibles, véase el apartado [El formulario de test](#el-formulario-de-test).

> **NOTA:** Es muy importante asegurarse de **guardar** los cambios pulsando el botón **Guardar** en la parte superior de la pantalla una vez terminada la edición, para que las modificaciones se apliquen correctamente.

---

## Importar un conjunto de preguntas

Existe la posibilidad de emplear el **[Asistente de importación](asistente-de-importación)** directamente desde el formulario de test. Este permite incorporar las preguntas al test a la par que se importan al banco de preguntas.

![Iniciar el Asistente](images/test-form-view-import-question-set.png)

---

## Rellenar aleatoriamente

Una vez creado el test, lo más apropiado suele ser emplear el  **[Asistente para incorporar preguntas](asistente-para-incorporar-preguntas)** directamente desde el formulario de test. Este permite seleccionar preguntas del banco en base a criterios dados y vincularlas directamente al cuestionario.

![Rellenar aleatoriamente](images/test-form-view-random-questions-action.png)

---

## Archivar y Desarchivar

En el sistema de gestión de tests, **archivar** un test es una acción recomendable para aquellos casos en los que se desea retirar un test de uso habitual sin eliminarlo permanentemente. Archivar un test permite conservarlo para consultas futuras, estadísticas o para posibles reutilizaciones posteriores, mientras se oculta de la operativa normal.

Para archivar un test:

1. Accede a la vista de formulario del test que deseas archivar.
2. Haz clic en el botón **Acción** y selecciona **Archivar**.

![Archivar test](images/test-form-view-archive.png)

Una vez archivado, el test mostrará una **banda roja** en la esquina superior derecha con la etiqueta **ARCHIVADO**.

Para desarchivar un test:

1. Abre el test archivado.
2. Haz clic nuevamente en **Acción** y selecciona **Desarchivar**.

![Desarchivar test](images/test-form-view-unarchive.png)

---

## Eliminar

La eliminación de un test es un proceso irreversible. Se debe utilizar esta opción únicamente cuando se esté seguro de que el test ya no es necesario, y no se precisa conservarlo ni siquiera como referencia.

Para eliminar un test:

1. En la vista de formulario del test que deseas eliminar, haz clic en el botón **Acción**.
2. Selecciona **Suprimir**.

![Eliminar test](images/test-form-view-delete.png)

> **NOTA:** El sistema puede solicitar confirmación antes de realizar la eliminación efectiva para evitar pérdidas accidentales.

