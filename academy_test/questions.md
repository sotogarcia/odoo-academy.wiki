# Las preguntas

Las preguntas constituyen el elemento central del módulo `academy_tests`, ya que permiten redactar cuestiones de tipo test con varias alternativas de respuesta, pudiendo definirse una o varias respuestas correctas. Son el recurso principal para la creación de evaluaciones y simulacros dirigidos al alumnado.

Cada pregunta puede clasificarse en una estructura jerárquica de dos niveles:

- **Tema**: representa el área temática principal a la que pertenece la pregunta.
- **Categoría**: subnivel dentro del tema, utilizado para una clasificación más específica.

Esta doble clasificación permite organizar de forma clara y estructurada el banco de preguntas, facilitando tanto su mantenimiento como la generación de exámenes equilibrados. Gracias a esta jerarquía, es posible diseñar cuestionarios que cubran de forma proporcional diferentes ámbitos de contenido dentro de un mismo examen o simulacro.

Además, es posible asignar a cada pregunta un **nivel de dificultad**, con el objetivo de calibrar la evaluación y adaptar la selección de preguntas al perfil del alumnado o al tipo de prueba. Esta funcionalidad permite, por ejemplo, priorizar preguntas básicas en niveles iniciales o incorporar cuestiones más exigentes en fases avanzadas de preparación.

También se incluye un apartado de **etiquetas**, que pueden utilizarse libremente para añadir palabras clave, clasificaciones adicionales o cualquier otra información que facilite búsquedas específicas, segmentación temática o identificación de aspectos pedagógicos.

A continuación se explican las acciones principales que pueden realizarse sobre las preguntas:

## Localizar

La acción **Vistas** permite acceder al conjunto de preguntas existentes en el sistema, incluyendo tanto las propias como aquellas creadas por otras personas con permisos para generar contenidos. Desde esta sección es posible consultar, buscar, filtrar y analizar preguntas mediante diferentes tipos de vista, cada una adaptada a un propósito específico.

> Ver más información general sobre [vistas en Odoo](common-views)

Las vistas disponibles son las siguientes:

### Vista Kanban

La vista **Kanban** muestra las preguntas en forma de tarjetas que permiten una lectura rápida de su enunciado. Esta presentación es especialmente útil para revisar visualmente el contenido de las preguntas sin necesidad de acceder a cada una individualmente. También permite identificar rápidamente las categorías, el autor o el estado, si están configurados para mostrarse en la tarjeta.

![Vista kanban](images/academy-tets-questions-kanban.png)

> Para más información puede consultar el documento sobre vistas en Odoo [Vistas](common-views#kanban)

### Vista Lista (Tree)

La vista **Lista**, también conocida como vista **Tree**, permite visualizar las preguntas en formato de tabla. Esta vista es especialmente relevante, ya que **es la única que permite seleccionar varias preguntas simultáneamente**, facilitando la ejecución de acciones masivas como eliminación, asignación de etiquetas, cambio de dificultad o categorización.

![Vista de lista](images/academy-tets-questions-tree.png)

Además, esta vista permite ordenar por cualquier columna (tema, categoría, dificultad, etc.) y aplicar filtros y agrupaciones según criterios personalizados.

> Para más información puede consultar el documento sobre vistas en Odoo [Vistas](common-views#lista)

### Vista Pivot

La vista **Pivot** permite obtener estadísticas sobre el conjunto de preguntas, agrupándolas por diversos campos como tema, autor, nivel de dificultad o estado. Esta vista está orientada al análisis cuantitativo y es útil para supervisar el equilibrio del banco de preguntas, detectar áreas con baja cobertura o identificar autores más activos.

![Vista pivot](images/academy-tets-questions-pivot.png)

> Para más información puede consultar el documento sobre vistas en Odoo [Vistas](common-views#pivot)

### Vista Formulario

La vista **Formulario** permite acceder al detalle completo de una única pregunta. Desde esta vista es posible revisar y editar tanto el enunciado como las respuestas alternativas, el nivel de dificultad, la categorización temática, las etiquetas y cualquier otro aspecto del registro.

![Vista de formulario](images/academy-tets-questions-form.png)

Esta es la vista principal para la creación y modificación individual de preguntas.

> Para más información puede consultar el documento sobre vistas en Odoo [Vistas](common-views#formulario)

> **TODO:**
> Explicar cada elemento de la ficha Kanban.
> Explicar cada columna de la vista lista.
> Explicar vista pivot predeterminada.


### Filtrar preguntas

El módulo de gestión de preguntas ofrece múltiples mecanismos para filtrar y localizar registros de forma eficaz. Estos mecanismos permiten reducir el conjunto de preguntas visibles según distintos criterios, ya sea de manera inmediata desde el cuadro de búsqueda, o mediante filtros más estructurados definidos por el sistema o personalizados por la persona usuaria.

A continuación se describen las distintas formas de aplicar filtros, comenzando por las opciones rápidas disponibles desde el campo de búsqueda.

> Ver más información general sobre [búsquedas en Odoo](common-search)

#### Filtros rápidos desde el campo de búsqueda

El cuadro de búsqueda situado en la parte superior de la vista permite realizar búsquedas rápidas introduciendo texto libre. Al comenzar a escribir, se despliega automáticamente una lista de sugerencias que permite seleccionar el campo concreto en el que aplicar la búsqueda.

Esta funcionalidad permite afinar la consulta de forma inmediata, sin necesidad de acceder al menú de filtros.

![Filtros rápidos desde el cuadro de búsqueda](images/academy-tets-questions-quick-filters.png)

Por ejemplo, al introducir el valor **"42"**, se muestran opciones como:

- **Buscar Enunciado para: 42**: localizará las preguntas que contengan «42» (sin comillas) en su enunciado.
- **Buscar Preámbulo para: 42**: localizará las preguntas que incluyan «42» (sin comillas) como parte de su preámbulo.
- **Buscar Test para: 42**: localizará las preguntas que hayan sido utilizadas en un test cuyo título contenga «42» (sin comillas).
- **Buscar Tema (Ley) para: 42**: localizará las preguntas asociadas a un tema cuyo nombre contenga «42» (sin comillas).
- **Buscar Categoría (Artículo) para: 42**: localizará las preguntas vinculadas a categorías cuyo nombre contenga «42» (sin comillas).
- **Buscar Dificultad para: 42**: localizará las preguntas que contengan «42» como parte del nombre del nivel de dificultad (no se encontrarán resultados en este caso concreto).
- **Buscar Etiquetas para: 42**: localizará las preguntas etiquetadas con términos cuyo nombre incluya «42» (sin comillas).
- **Buscar Responsable para: 42**: localizará las preguntas asignadas a personas cuya identificación o nombre contenga «42» (sin comillas).
- **Buscar Respuestas para: 42**: localizará las preguntas que incluyan «42» (sin comillas) en el texto de alguna de sus respuestas.
- **Buscar Adjuntos para: 42**: localizará las preguntas que tengan archivos adjuntos cuyo nombre contenga el fragmento «42» (sin comillas).
- **Buscar ID de pregunta para: 42**: localizará las preguntas cuyo identificador contenga «42» (sin comillas).


> NOTA: **Buscar Patrón para: 42** forma parte de un módulo diferente a academy_tests.

Seleccionar una de estas opciones aplica automáticamente un filtro sobre el campo indicado con el valor introducido. Esta herramienta resulta especialmente útil cuando se dispone de información concreta y se desea localizar rápidamente una pregunta por su contenido, identificación o clasificación.

#### Filtros predefinidos

El sistema incorpora una serie de filtros predefinidos que facilitan la localización de preguntas según distintos criterios. Estos filtros permiten acotar la búsqueda de forma rápida y eficiente, mostrando solo los registros relevantes según el contexto de uso.

![FP](images/academy-tets-questions-predefined-filters.png)

Los filtros predefinidos habitualmente son los siguientes:

- **Todas las preguntas disponibles**: muestra el banco completo de preguntas cuyo estado es «Lista» y que no dependen de otras preguntas.
- **Mis preguntas**: restringe los resultados a aquellas preguntas cuya responsabilidad recae sobre la persona usuaria actual.
- **Mis preguntas disponibles**: muestra únicamente aquellas preguntas propias (es decir, con responsabilidad asignada a la persona usuaria actual), cuyo estado es «Lista» y que no presentan dependencias con otras preguntas.
- **Mis preguntas con autoría disponibles**: incluye solo aquellas preguntas marcadas como de autoría propia, cuyo estado es «Lista», que no dependen de otras preguntas y cuya responsabilidad recae sobre la persona usuaria actual.
- **Preguntas sin categorizar**: muestra únicamente aquellas preguntas asociadas a temas o categorías provisionales o no definitivos.
- **Preguntas con duplicados**: restringe los resultados a aquellas preguntas cuya redacción ha sido detectada como duplicada en el sistema. La detección de duplicados no se realiza en tiempo real, sino que se calcula mediante una tarea programada que se ejecuta periódicamente.
- **Preguntas para revisar**: muestra únicamente aquellas preguntas que se encuentran en estado «Borrador», y por tanto requieren revisión o validación.
- **Preguntas dependientes**: muestra exclusivamente aquellas preguntas que requieren de otras preguntas previas para poder ser respondidas.

#### Filtros personalizados

Además de los filtros predefinidos, es posible construir **filtros personalizados** que permiten realizar búsquedas específicas combinando condiciones sobre distintos campos del modelo de preguntas. Esta funcionalidad se encuentra en la parte inferior del menú **Filtros**, bajo el título *Añadir filtro personalizado*.

![Filtro personalizado sobre preguntas](images/academy-tets-questions-custom-filters.png)

En este apartado pueden añadirse una o más condiciones, seleccionando el campo, el operador lógico (por ejemplo, *es igual a*, *contiene*, *no contiene*, etc.) y el valor correspondiente.

##### Ejemplo práctico

En la imagen anterior se han definido los siguientes criterios:

- **Tema contiene "constitución española"** (añadido como búsqueda de texto libre)
- **Categorías es igual a Artículo 13**
- **Categorías es igual a Artículo 49**

Estas dos últimas condiciones han sido agrupadas mediante lógica **OR**, lo que significa que la búsqueda devolverá preguntas que:

1. Pertenezcan a un tema que contenga el texto *"constitución española"*, **y además**
2. Estén clasificadas **en la categoría Artículo 13 o en la categoría Artículo 49**

La condición se puede expresar de forma lógica como:

```(Tema contiene "constitución española") Y (Categoría = Artículo 13 O Categoría = Artículo 49)```

Este tipo de combinaciones resulta especialmente útil para localizar conjuntos de preguntas que abordan distintos aspectos de un mismo bloque temático o normativo.

## Crear

Además de consultar y filtrar preguntas existentes, el sistema permite crear nuevas preguntas desde una interfaz sencilla y estructurada. Este proceso comienza con la acción de creación, disponible desde la vista principal del módulo.

### Acceso al botón de creación

El botón **Crear** se encuentra situado en la parte superior izquierda de la vista de listado de preguntas. Pulsar este botón inicia el proceso de alta de una nueva pregunta.

![Botón crear](images/academy-tets-questions-create-button.png)

### Formulario de creación de preguntas

Al pulsar el botón **Crear**, se abre un formulario diseñado para introducir toda la información necesaria asociada a una nueva pregunta.

![Nueva pregunta](images/academy-tets-questions-create-form.png)

El formulario está dividido en secciones que organizan los distintos elementos que componen una pregunta:

- **Preámbulo** (opcional): texto introductorio que puede preceder al enunciado.
- **Enunciado**: redacción principal de la pregunta.
- **Respuestas**: conjunto de opciones posibles, entre las cuales se debe indicar al menos una como correcta.

En la parte inferior se encuentran varias pestañas que agrupan configuraciones adicionales:

- **Propiedades**: incluye campos como tipo de pregunta (teórica, práctica, etc.), tema y categoría, nivel de dificultad, versión, etiquetas, etc.
- **Adjuntos**: permite añadir archivos relacionados con la pregunta. Si los archivos son imágenes entonces serán mostrados antes del preámbulo al generar el test.
- **Configuración**: opciones específicas como si será publicada o la justificación de la respuesta.
- **Dependencia**: configuración de preguntas cuya respuesta está condicionada o vinculadas a otra pregunta previa.

#### Propiedades

Esta pestaña permite definir los aspectos fundamentales que caracterizan a la pregunta. Aquí se establecen los valores relacionados con su tipología, clasificación temática, dificultad y metadatos vinculados a la gestión de versiones y propiedad intelectual.

![Propiedades](images/academy-tets-questions-create-form-tabs-properties.png)

Los campos disponibles son:

- **Tipo**: define la naturaleza de la pregunta (por ejemplo, teórica, práctica, etc.).
- **Dificultad**: permite asignar un nivel (bajo, medio, alto) que puede emplearse posteriormente para filtrar preguntas o equilibrar exámenes.
- **Tema** y **Categorías**: permiten clasificar la pregunta dentro de una estructura temática jerárquica.
- **Versiones**: se utiliza para asociar la pregunta a versiones específicas de una normativa o contenido.
- **Etiquetas**: campo abierto que admite palabras clave para facilitar búsquedas o segmentaciones.

En el bloque **Ownership** se indican:

- **Titular**: persona que ostenta la titularidad de la pregunta.
- **Delegar**: permite transferir la responsabilidad a otra persona en caso de que la persona titular no pueda hacerse cargo de la misma.
- **Autoría**: si está marcada se entiende que la pregunta fue creada por la persona titular, en caso contraro se presume que fue obtenida de otra fuente.

##### Adjuntos

La pestaña **Adjuntos** permite asociar documentos, imágenes u otros archivos relevantes a una pregunta concreta. Esta funcionalidad resulta especialmente útil cuando se necesita complementar la información con material gráfico o documentos de referencia.

![Adjuntos](images/academy-tets-questions-create-form-tabs-attachment.png)

Desde esta pestaña se pueden añadir nuevas líneas, seleccionando archivos desde el sistema y asociándolos directamente al registro de la pregunta.

##### Configuración

En esta pestaña se definen aspectos adicionales sobre la presentación o publicación de la pregunta.

![Configuración](images/academy-tets-questions-create-form-tabs-setup.png)

Los campos disponibles incluyen:

- **Descripción**: texto libre que puede utilizarse para aclaraciones, indicaciones para la edición, justificación pedagógica u observaciones internas.
- **Publicar**: casilla de verificación que determina si la pregunta está habilitada para su uso en test públicos o compartidos.

##### Dependencia

La pestaña **Dependencia** permite indicar relaciones entre preguntas, ya sea porque una pregunta requiere haber respondido a otra previamente, o porque está asociada a un test específico.

![Dependencia](images/academy-tets-questions-create-form-tabs-dependency.png)

Contiene dos bloques:

- **Tests**: muestra en qué pruebas ha sido utilizada la pregunta.
- **Preguntas** – *Dependencia directa*: permite seleccionar otra pregunta de la que dependa esta. Esta opción se usa en estructuras condicionales donde la respuesta a una pregunta determina si se presenta otra.

## Modificar

Para modificar una pregunta existente, primero es necesario acceder a su **vista de formulario**. Esto se hace haciendo clic sobre el título de la pregunta desde la vista de lista. Una vez dentro, se debe pulsar el botón **Editar**, situado en la parte superior izquierda.

![Editar](images/academy-tests-questions-edit.png)

Al activar el modo de edición, se habilitan todos los campos del formulario con los mismos atributos y opciones que están disponibles al crear una nueva pregunta. Esto incluye el enunciado, las respuestas, la clasificación temática, el nivel de dificultad, las etiquetas, los adjuntos y las configuraciones adicionales.

> Para más información sobre estos campos, consultar el apartado [## Crear](#crear).

Si durante la modificación no se finaliza completamente la revisión o aún quedan aspectos por definir (como el tema o la respuesta correcta), se recomienda cambiar el **estado de la pregunta a Borrador**. Esto evita que la pregunta sea utilizada en test mientras está pendiente de validación.

Una vez finalizada la edición, es importante asegurarse de que el estado se haya restablecido a **Lista**, de forma que la pregunta quede habilitada para su uso.

> Para más información sobre los estados funcionales de las preguntas, consultar el apartado [## Estados](#estados).

**Resumen de uso de estados durante la edición:**

- **Borrador**: se utiliza mientras la pregunta está siendo redactada, corregida o revisada.
- **Lista**: indica que la pregunta está finalizada y disponible para ser utilizada en pruebas evaluativas.


## Editar como texto

Además de la edición tradicional mediante formulario, el sistema permite modificar preguntas en formato de texto plano. Esta funcionalidad resulta especialmente útil para realizar correcciones rápidas, revisar múltiples preguntas en bloque o adaptar textos desde fuentes externas.

Para utilizar esta función, es necesario acceder a la **vista de lista**, activar las casillas de las preguntas deseadas y seleccionar la opción **Editar preguntas** desde el menú **Acción**.

![Editar como texto](images/academy-tests-questions-action-edit-as-text.png)

Al seleccionar esta opción, se abrirá una ventana emergente con un área de edición en la que se muestra el contenido de las preguntas seleccionadas en formato estructurado.

![Editar como texto](images/academy-tests-questions-form-edit-as-text.png)

El formato debe respetar la siguiente estructura:

- El **número de pregunta** aparece al inicio, seguido de punto y espacio.
- El **enunciado** se redacta a continuación del número.
- Las **respuestas** se indican con letras (`a)`, `b)`, etc.). La **respuesta correcta** se marca con `x)` en lugar de la letra correspondiente.
- Puede incluirse una **línea previa de descripción** iniciada con el carácter `>`, así como un **preámbulo** antes del enunciado.
- Debe dejarse **una línea en blanco entre preguntas** para facilitar su separación.

### Ejemplo de formato:

```
> Pregunta de ejemplo tradicional utilizada en contextos humorísticos y de lógica elemental.
Pregunta trampa... si no se lee con atención.
1. ¿De qué color es el caballo blanco de Santiago?
a) Negro
b) Marrón
x) Blanco
d) Gris
```

En este ejemplo pueden observarse todos los elementos admitidos en la edición como texto:

- `> Pregunta de ejemplo...`  
  Línea opcional de **descripción**. Se usa para registrar observaciones sobre la intención didáctica, el tipo de lógica aplicada o el uso habitual de la pregunta.

- `Pregunta trampa...`  
  Línea de **preámbulo**. Aparece justo antes del enunciado y sirve como introducción contextual. También puede utilizarse para formular escenarios o antecedentes.

- `1. ¿De qué color es el caballo blanco de Santiago?`  
  Línea del **enunciado**, que debe comenzar por el número de la pregunta seguido de punto y espacio. Es el texto central que plantea la cuestión.

- `a) Negro`, `b) Marrón`, `d) Gris`  
  Son las **alternativas de respuesta incorrectas**. Cada una debe comenzar con una letra seguida de paréntesis (`a)`, `b)`, `c)`, etc.), lo que permite identificarlas visualmente y mantener un formato estándar.

- `x) Blanco`  
  Es la **respuesta correcta**. En lugar de una letra, se utiliza el marcador especial `x)` para indicar que esa opción debe considerarse como válida. Solo debe emplearse una vez en preguntas de respuesta única.

Para que el sistema procese varias preguntas correctamente, es imprescindible dejar **una línea en blanco entre preguntas**.


## Estados

Cada pregunta del sistema puede encontrarse en uno de varios **estados funcionales**, que determinan su disponibilidad para ser utilizada en test y otros recursos evaluativos. El cambio de estado está relacionado con el ciclo de edición y validación de las preguntas, y puede gestionarse tanto de forma manual como automatizada.

El estado más habitual en el uso diario es el de **Lista**, correspondiente a las preguntas listas para ser utilizadas. No obstante, existen otros estados, como **Borrador**, que indican que la pregunta aún no está preparada para su uso.

### Borradores

Una pregunta se encuentra en estado **Borrador** cuando está pendiente de edición, revisión o categorización definitiva. En este estado, la pregunta no está disponible para ser añadida a cuestionarios ni evaluaciones, y debe considerarse como contenido en preparación.

![Estados](images/academy-tests-questions-status.png)

Existen tareas programadas que realizan labores de mantenimiento sobre el banco de preguntas. Algunas de estas tareas pueden devolver automáticamente una pregunta al estado **Borrador** si, por ejemplo, se detectan cambios en la estructura de temas o categorías asociadas.

Para modificar el estado de una pregunta individual, puede utilizarse el botón situado en la parte superior del formulario. Este botón mostrará la opción **"Marcar como lista"** si la pregunta está en borrador, o **"Marcar como borrador"** si la pregunta ya está marcada como lista.

También es posible actualizar el estado de varias preguntas simultáneamente mediante el **Asistente para categorización masiva**, que incluye entre sus funcionalidades la opción de cambiar el estado de publicación.

![Cambio masivo](images/academy-tests-questions-massive-status.png)

### Archivadas

El archivado es una alternativa prudente a la eliminación definitiva de preguntas. Esta funcionalidad permite retirar temporalmente preguntas del uso activo sin perder su historial, su contenido ni sus referencias. Es especialmente útil para conservar versiones anteriores, evitar duplicados activos o mantener organizado el banco de preguntas sin comprometer datos importantes.

Las preguntas se archivan mediante la opción **Acción > Archivar** disponible en la vista de formulario o en la vista de lista.

![Archivar](images/academy-tests-questions-archive.png)

Una vez archivada, la pregunta muestra una banda roja con el texto **"Archivada"** en la esquina superior derecha del formulario, indicando claramente su estado.

![Quitar de archivo](images/academy-tests-questions-archived.png)

Para volver a activar una pregunta archivada, basta con acceder nuevamente a **Acción > Desarchivar**.

Además, es posible archivar o desarchivar varias preguntas al mismo tiempo desde la vista de lista, utilizando la selección múltiple y el menú de acciones disponibles.

![Quitar de archivo](images/academy-tests-questions-massive-archive.png)

## Eliminar

La eliminación de preguntas es una acción irreversible que debe utilizarse con precaución. A diferencia del archivado, que permite recuperar la pregunta más adelante, la eliminación definitiva borra el contenido del sistema y lo desvincula de cualquier test, plantilla o historial asociado.

Una pregunta puede eliminarse individualmente desde la vista de formulario, utilizando el botón **Acción > Eliminar** o, en su caso, mediante la papelera si está habilitada.

![Eliminar una pregunta](images/academy-tests-questions-delete.png)

También es posible eliminar varias preguntas de forma simultánea desde la vista de lista. Para ello, se deben seleccionar los registros deseados y acceder a la opción **Acción > Eliminar**.

![Eliminación masiva de preguntas](images/academy-tests-questions-massive-delete.png)

Se recomienda utilizar esta opción solo cuando se tenga la certeza de que la pregunta no volverá a ser necesaria, y no está vinculada a resultados evaluativos, cuestionarios publicados o plantillas de uso habitual.


## Propiedad intelectual

Cada pregunta está asociada a una persona responsable, denominada **Titular**, que asume la responsabilidad de su creación, mantenimiento y posibles usos. Esta figura puede haber redactado directamente la pregunta o haberla recopilado de otras fuentes.

El titular es la persona encargada de garantizar la calidad, adecuación y vigencia del contenido, así como de autorizar su uso en evaluaciones, simulacros o publicaciones. También es quien puede realizar revisiones o aceptar propuestas de mejora.

**Sólo** en aquellos casos en los que la persona titular no pueda asumir estas funciones —de forma temporal o permanente— o autorice expresamente su gestión por otra persona, es posible designar una **Delegación**. Esta opción transfiere la capacidad de gestionar la pregunta a otra persona usuaria del sistema.

Los campos asociados a esta gestión se encuentran en la pestaña **Propiedades**, tanto en la creación como en la modificación de una pregunta.

![Propiedad intelectual](images/academy-tets-questions-create-form-tabs-properties.png)

Los campos relevantes son:

- **Titular**: persona a la que se asigna la responsabilidad sobre la pregunta.
- **Delegar**: persona designada para asumir temporal o complementariamente la gestión.
- **Autoría**: casilla que indica si la pregunta ha sido creada directamente por el titular.  
  - Si está **activada**, implica que la redacción es original del titular.
  - Si está **desactivada**, significa que la pregunta ha sido adaptada o recopilada desde otras fuentes, aunque su gestión sigue correspondiéndole.

> Estos campos pueden establecerse tanto al [crear](#crear) como al [modificar](#modificar) una pregunta.

> **NOTA:** Conviene leer el manifiesto en pro de la [Transparencia y respeto hacia el trabajo de las profesoras](educators-transparency)
