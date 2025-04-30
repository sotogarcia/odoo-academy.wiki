Las plantillas son estructuras reutilizables que permiten generar tests automáticamente a partir de criterios definidos previamente. Para gestionar o reutilizar una plantilla, el primer paso es localizarla dentro del sistema. 

---

## Localizar

El módulo ofrece varias herramientas de búsqueda que permiten encontrar fácilmente la plantilla deseada en función del nombre, la persona responsable, el tipo de formación u otros atributos asociados.

### Vistas

El sistema proporciona diferentes vistas para facilitar la consulta y edición de las plantillas: Kanban, Lista y Formulario. Cada vista se adapta a distintos usos: desde la exploración visual rápida hasta la edición detallada de criterios. En función del objetivo, se puede alternar entre ellas para una experiencia más eficiente y contextualizada.

#### Vista Kanban

La vista Kanban presenta cada plantilla como una tarjeta visual, mostrando información clave como el nombre, número de criterios configurados, número de preguntas estimadas y tipo de formación asociado.
Además, incluye un botón Nuevo test que permite generar directamente un test a partir de la plantilla seleccionada.

![Vista kanban](images/test-template-kanban.png)

Esta vista resulta especialmente útil para una revisión rápida y para la creación inmediata de tests desde plantillas conocidas.

#### Vista de lista

La vista de lista muestra las plantillas organizadas en una tabla, lo que facilita una visión más estructurada y ordenada de los datos. Se incluyen columnas como:

- Nombre de la plantilla.
- Responsable que la ha creado o gestiona.
- Formación a la que está asociada.
- Nº de programados, que indica cuántos tests han sido generados a partir de esa plantilla.

![Vista de lista](images/test-template-list.png)

Esta vista es especialmente útil para ordenar, filtrar o comparar múltiples plantillas de un vistazo.

#### Vista de Formulario

La vista de formulario permite acceder al detalle completo de una plantilla para su creación o edición. Está dividida en varias pestañas:

- **Criterios:** Define los criterios que se aplicarán para seleccionar las preguntas del banco.
- **Configuración del test:** Permite establecer parámetros generales como el tipo de test, titularidad o formación vinculada.
- **Opciones**: Define aspectos como el número total de preguntas o la aleatoriedad.

![Vista de formulario](images/test-template-form.png)

Esta vista es imprescindible para el diseño y mantenimiento de plantillas personalizadas.

### Filtros

Para facilitar la localización de plantillas dentro de grandes volúmenes de datos, se dispone de múltiples opciones de filtrado. Estas incluyen filtros rápidos mediante texto libre, filtros predefinidos como “Mis plantillas”, y filtros personalizados que permiten definir condiciones complejas. Estas opciones agilizan el acceso a las plantillas más relevantes en cada momento.

#### Filtros rápidos

Filtros rápidos
La barra de búsqueda situada en la parte superior permite realizar búsquedas inmediatas introduciendo texto libre. Al escribir una palabra clave, el sistema ofrece sugerencias que permiten filtrar directamente por campos como el Nombre de la plantilla.

![Filtros rápidos](images/test-template-quick-filter.png)

Este método es útil cuando se conoce parte del título o algún término relacionado, agilizando así la localización de una plantilla específica.

#### Filtros predefinidos

El sistema ofrece también filtros predefinidos accesibles desde el menú desplegable Filtros. Entre ellos se encuentra el filtro Mis plantillas, que muestra únicamente las plantillas creadas o gestionadas por la persona usuaria actual.

![Filtros predefinidos](images/test-template-predefined-filter.png)

Este tipo de filtro resulta especialmente práctico para focalizarse en el trabajo propio, sin interferencias de plantillas ajenas.

#### Filtros personalizados

Además de las opciones de búsqueda rápidas y los filtros predefinidos, el sistema permite construir [filtros personalizados](common-search#búsquedas-avanzadas). Esta funcionalidad resulta especialmente útil cuando se requiere localizar tests basándose en combinaciones específicas de criterios o condiciones avanzadas.

---

---

## Crear

Al crear una nueva plantilla se está definiendo un conjunto de criterios que podrán ser utilizados posteriormente para generar tests de forma automática. 

Las plantillas pueden utilizarse tanto de forma directa —creando un nuevo test a partir de ellas— como integradas dentro del [Asistente para incorporar preguntas](asistente-para-incorporar-preguntas), que permite poblar tests ya existentes o crear nuevos ejercicios desde cero a partir del banco de preguntas.

![Botón Crear](images/test-template-kanban-create-button.png)

Una vez que se pulsa el botón Crear, ya sea en la vista Kanban o en la vista Lista (tree), se accede al formulario de creación de una nueva plantilla. Desde este formulario es posible completar directamente la información básica, que permite identificar la plantilla de forma clara en la vista general y durante su uso posterior.

- **Nombre:**
    Título representativo de la plantilla. Será el nombre con el que se muestre en las vistas de lista y kanban, así como en el asistente para generar tests. Se recomienda utilizar un nombre descriptivo y conciso, como por ejemplo: Repaso de Word – Formato de página o Simulacro C1 AGE – Tema 12.
- **Descripción:**
    Campo opcional que permite ampliar información sobre la finalidad o el contenido de la plantilla. Puede emplearse para indicar criterios pedagógicos, nivel de dificultad global, destinatarios o recomendaciones de uso.

A continuación, se deberán definir los criterios que determinarán qué preguntas serán seleccionadas automáticamente del banco cuando se utilice esta plantilla. Estos se configuran en la pestaña Criterios, mediante líneas individuales que pueden agruparse, combinarse o excluirse según las necesidades.

### Criterios

Las plantillas de test se basan en uno o varios criterios de selección que definen cómo se extraerán las preguntas desde el banco general de preguntas. Cada línea de criterio actúa como una regla que filtra y selecciona preguntas en función de distintos parámetros como el tema, la dificultad, el tipo de pregunta, la autoría o incluso criterios específicos relacionados con tests ya existentes.

![Criterios](images/test-template-criteria.png)

Para añadir un nuevo criterio, simplemente haz clic en el enlace Agregar línea. Esto abrirá un formulario donde podrás definir las condiciones de selección que se deben cumplir para que una pregunta sea considerada.

Una misma plantilla puede contener varias líneas de criterio, lo que permite construir tests con secciones diferenciadas (por ejemplo, una parte teórica y otra práctica), o incorporar criterios excluyentes y contextuales para un mayor control del contenido.

En los siguientes subapartados se describirá en detalle cada una de las pestañas del formulario de criterio:

- **[Criterios · General](#criterios--general)**
- **[Criterios · Categorización](#criterios--categorización)**
- **[Criterios · Tests](#criterios--tests)**
- **[Criterios · Preguntas](#criterios--preguntas)**
- **[Criterios · Especial](#criterios--especial)**

Cada pestaña permite establecer filtros complementarios, ampliar la personalización del criterio y afinar la selección de preguntas según el propósito de la plantilla.

#### Criterios · General

En esta pestaña se definen las condiciones básicas del criterio de selección de preguntas. Cada uno de estos campos actúa como filtro sobre el banco de preguntas.

![General](images/test-template-criteria-general.png)

Los campos disponibles en la ficha **General** son:

- **Nombre:** Nombre interno del criterio. Aunque puede generarse automáticamente, es recomendable personalizarlo para que refleje el objetivo o función del criterio (por ejemplo: Preguntas prácticas de nivel medio).
- **Description:** Campo opcional para explicar brevemente el propósito del criterio, su uso previsto o cualquier otra observación relevante para su identificación.
- **Tipos:** Permite seleccionar uno o varios tipos de pregunta (por ejemplo: Teórica, Supuesto, Práctica). Las preguntas seleccionadas deberán coincidir con al menos uno de los tipos indicados. Puede marcarse la opción Excluir para eliminar del conjunto aquellas que coincidan con los tipos seleccionados.
- **Niveles:** Equivale a los niveles de dificultad. Selecciona las preguntas con los niveles indicados (Fácil, Medio, Difícil, etc.). También permite excluir los niveles seleccionados activando la casilla Excluir.
- **Respuestas:** Permite definir una rango para la cantidad de respuestas alternativas que debe presentar la respuesta para poder ser incorporada al cuestionario. La opción Excluir invierte la condición y elimina del conjunto las que cumplan el rango.
    - **Mínimo:** número mínimo de respuestas que debe tener una pregunta para ser considerada.
    - **Máximo:** número máximo de respuestas que debe tener una pregunta para ser considerada.
- **Responsables:** Permite incluir o excluir preguntas en función de las personas responsables. Esto resulta útil, por ejemplo, para excluir contenido en revisión o no validado.
- **Autoría:** Filtra las preguntas según si han sido redactadas directamente por su titular (**Propia**) o si han sido recopiladas o adaptadas de otras fuentes (**De terceros**). Se selecciona en forma de lista desplegable: Sí, No, Indiferente.
- **Adjuntos:** Filtra por la existencia de archivos adjuntos. Útil para incluir (o excluir) preguntas con soporte gráfico, capturas de pantalla, documentos PDF, etc.

#### Criterios · Categorización

Esta pestaña permite filtrar preguntas según su estructura clasificatoria formal: temas, versiones, categorías y etiquetas. Es útil para ajustar la selección de contenidos de manera precisa y coherente con la organización del banco de preguntas.

![Categorización](images/test-template-criteria-categorization.png)

Los campos disponibles en la ficha **Categorización** son:

- **Agregar línea**

    - **Tema:**  
      Permite seleccionar uno o varios temas a los que deben pertenecer las preguntas. Al pulsar en **Agregar línea**, se despliega una tabla que permite asociar cada tema con versiones y categorías concretas.

    - **Versiones:**  
      Para cada tema seleccionado, es posible acotar aún más el criterio especificando una o varias versiones. De este modo, solo se tendrán en cuenta las preguntas vigentes para las versiones indicadas.

    - **Lista de categorías:**  
      Al asociar un tema, se puede precisar qué categorías (artículos, secciones, apartados…) deben incluirse dentro de ese tema. Esta triple vinculación (tema, versión, categoría) permite un filtrado extremadamente específico.

- **Excluir:** (para líneas de categoría) 
    Permite usar las líneas añadidas para excluir las coincidencias en lugar de incluirlas.

- **Etiquetas:**  
    Posibilita incluir o excluir preguntas con etiquetas concretas. Estas etiquetas pueden representar estados, temáticas transversales, grupos de interés u otros criterios personalizados.  
    Marcar la casilla **Excluir** invertirá el comportamiento, eliminando del conjunto las preguntas que tengan esas etiquetas.

- **Excluir:** (para etiquetas) 
    También permite excluir las preguntas vinculadas a las etiquetas seleccionadas en lugar de incluirlas.

> Esta pestaña permite realizar una segmentación temática detallada, muy útil cuando se desea construir pruebas sobre normativas concretas, temas específicos o con un control riguroso sobre versiones y subclasificaciones.

#### Criterios · Tests

Esta pestaña permite seleccionar preguntas en función de los tests en los que ya han sido utilizadas anteriormente. Es especialmente útil para evitar repeticiones o, por el contrario, para reutilizar contenido validado en situaciones similares.

![Tests](images/test-template-criteria-tests.png)

Los campos disponibles en la ficha **Test** son:

- **Agregar línea:**  
    Permite añadir uno o varios tests como referencia. Una vez seleccionados, se podrá aplicar el criterio de inclusión o exclusión de las preguntas que forman parte de esos tests.  
    Por ejemplo, se pueden seleccionar tests previos para **excluir** sus preguntas del nuevo test que se va a generar, evitando así repeticiones.

- **Excluir:** 
    Permite excluir las preguntas empleadas en las etiquetas seleccionadas en lugar de incluirlas.

- **Usar contexto:**  
    Esta opción activa el uso del **contexto actual** de forma que se usen automáticamente todos los test asociados a la formación indicada en las [opciones](#opciones) de la plantilla.
    Es útil cuando se desea incluir (o excluir) automáticamente las preguntas ya presentadas al alumnado con anterioridad.

#### Criterios · Preguntas

Esta pestaña permite incluir o excluir preguntas específicas de forma manual, independientemente de los criterios establecidos en otras pestañas.

![Preguntas](images/test-template-criteria-questions.png)

Los campos disponibles en la ficha **Preguntas** son:

- **Agregar línea:**  
  Permite seleccionar directamente preguntas concretas del banco y añadirlas como parte del criterio. Estas preguntas se añadirán al test generado siempre que se cumplan las condiciones del criterio global, salvo que se indique lo contrario.

- **Usar contexto:**  
  Activa el uso de preguntas que ya estén siendo manejadas en el contexto actual (por ejemplo, durante la edición de un test). Esto puede servir para asegurar que no se repitan preguntas en distintas secciones del mismo test o para mantener una coherencia entre distintos bloques.

- **Excluir:**  
  Al marcar esta opción, las preguntas seleccionadas serán excluidas del conjunto resultante, aunque cumplan el resto de condiciones del criterio.  
  Es especialmente útil para evitar preguntas desactualizadas, no deseadas o que ya han sido utilizadas previamente en ejercicios similares.

#### Criterios · Especial

Esta pestaña permite definir opciones avanzadas de organización dentro del test generado, en particular la vinculación de las preguntas seleccionadas mediante esta línea con un **bloque específico** del test.

![Especial](images/test-template-criteria-special.png)

El único campo disponible en la ficha **Especial** es:

- **Bloque de test:**  
  Permite asignar todas las preguntas obtenidas por esta línea de criterio a un bloque concreto dentro del test.  
  Los bloques de test permiten dividir el cuestionario en secciones diferenciadas (por ejemplo: *Parte teórica*, *Práctica informática*, *Preguntas de repaso*, etc.).

### Configuración del test

Esta sección permite definir los parámetros generales que se aplicarán automáticamente al test generado a partir de la plantilla.

![Configuración del test](images/test-template-test.png)

Los campos disponibles en la ficha **Preguntas** son:

- **Tipo de test:**  
  Define la categoría o naturaleza del test que se va a generar (por ejemplo: *simulacro*, *repaso*, *evaluación final*). Este valor se asignará automáticamente al test resultante.

- **Patrón de nombre:**  
  Permite establecer un nombre dinámico para los tests generados a partir de esta plantilla. Se puede utilizar texto fijo combinado con variables entre llaves, que serán sustituidas en tiempo real por sus valores correspondientes.

  Las variables disponibles son:

  - `{template}`: nombre de la plantilla.
  - `{training}`: nombre de la formación relacionada (si se ha indicado).
  - `{uid}`: nombre del usuario activo en el momento de generar el test.
  - `{owner}`: nombre de la persona titular.
  - `{scale}`: nombre de la escala de corrección aplicada.
  - `{kind}`: tipo de test definido.
  - `{sequence}`: número de secuencia automática asignado al test.
  - `{extra}`: campo auxiliar para añadir información adicional en ciertos contextos específicos.

  > **Nota:**  
  > También se aceptan los argumentos de la función [`strftime`](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes) para formatear fechas, como `%Y` (año), `%m` (mes), `%d` (día), etc.

  > **Nota:**  
  > Para más información sobre los campos **Titular** y **Delegar**, consulte la sección sobre [propiedad intelectual](propiedad-intelectual).

- **Realización**: (opciones para el frontend)

    - **Escala de corrección:**  
      Define el sistema de evaluación que se aplicará al test (por ejemplo: puntuación directa, penalización por error, respuestas en blanco, etc.). Esta escala será utilizada al corregir automáticamente los resultados.

    - **Tiempo por:**  
      Determina si el tiempo asignado al test se calcula **por número de preguntas** o si se establece de forma **fija**.  
      - Si se selecciona *por número de preguntas*, el campo **Tiempo** definirá los minutos por cada pregunta (por ejemplo: 1 minuto/pregunta).  
      - Si se elige un valor fijo, el campo **Tiempo** indicará la duración total del test en minutos.

    - **Tiempo:**  
      Tiempo total asignado al test (en minutos). Su interpretación depende del modo seleccionado en **Tiempo por**.

    - **Bloquear el tiempo:**  
      Si está activado, no se permitirá modificar el tiempo en el test generado desde la plantilla. Esto asegura que todos los tests derivados mantengan la duración establecida originalmente.

- **Preámbulo:**  
  Texto introductorio que aparecerá antes del inicio del test. Puede incluir instrucciones, advertencias, contexto o normas para la realización del cuestionario.

- **Descripción:**  
  Campo libre para añadir información adicional que no será visible directamente durante la ejecución del test, pero que puede ser útil para los responsables del mismo o para futuras ediciones.

### Opciones

![Opciones](images/test-template-setup.png)

Esta sección incluye parámetros complementarios que definen el comportamiento del sistema al generar tests a partir de la plantilla. Permiten establecer cómo y dónde se generará el test, y qué hacer en caso de errores durante el proceso.

- **Formación:**  
    Permite asociar la plantilla a una formación (actividad, acción, módulo,...) concreta. Esta vinculación sirve para contextualizar los tests generados y, en algunos casos, completar automáticamente otras propiedades como el nombre (si se usa `{training}` en el patrón).

- **Auto-asignar:**  
    Si está activado, los tests generados a partir de esta plantilla se asignarán automáticamente a la formación indicada arriba.  
    Esta opción es útil para automatizar flujos de trabajo y distribuir los tests de forma inmediata.

- **Incremental:**  
    Indica que la plantilla puede utilizarse en múltiples ocasiones para construir un test de forma excluyendo las preguntas ya empleadas.
    
- **Saltar errores:**  
    Si se activa esta opción, el sistema **continuará generando el test incluso si se encuentra con errores** en algunas líneas de criterio (por ejemplo, si no se encuentran preguntas que cumplan los filtros).  
    Las líneas fallidas se ignorarán silenciosamente. Si está desactivado, el proceso se interrumpirá al primer error.

---

---

## Crear desde programa formativo

Las plantillas también pueden generarse automáticamente a partir de los temas asociados a una acción formativa concreta. Para ello, basta con pulsar el botón **Plantilla base**, disponible en la vista de lista o kanban de plantillas.

![Plantilla base](images/test-template-based-on-training-button.png)

Al hacerlo, se abrirá un asistente que permite configurar la generación de la plantilla a partir de la estructura del programa formativo.

![Opciones de creación](images/test-template-based-on-training.png)

El asistente solicitará el **Tipo de plantilla:** que determinará cuántas y cómo se añadirán las líneas a la plantilla. Se puede optar por:
- **Básica**  
    Se generará una línea de criterios para cada **unidad de competencia** o **módulo de formación**.
- **Extendida**  
    Se generará una línea de criterios para cada **tema de test** vinculado a las unidades de competencia.

> La opción extendida permite un mayor grado de segmentación, útil cuando los temas cubren contenidos muy específicos o cuando se necesita un control más preciso sobre los criterios de inclusión de preguntas.

- **Reserva:**  
  Permite indicar el **número de preguntas de reserva** que se desea añadir. Estas preguntas se seleccionarán aplicando el conjunto de criterios de todas las líneas generadas, usando una lógica **OR** entre línea (es decir, que cumplan cualquiera de las líneas de criterios).

- **Bloque:**  
  Define el **bloque de test** al cual se asociarán las preguntas de reserva. Esta opción es útil para mantener agrupadas las preguntas extra o generar secciones específicas dentro del test.

Una vez configurados estos parámetros, basta con pulsar **Nueva plantilla** para que el sistema genere automáticamente la estructura inicial.


---

---

## Modificar

Modificar una plantilla permite actualizar cualquiera de sus atributos: nombre, descripción, líneas de criterios, configuración del test o parámetros de ejecución.

Para realizar cualquier cambio, primero es necesario acceder a la **vista de formulario** de la plantilla. Una vez allí, pulsa el botón **Editar**, situado en la parte superior izquierda de la pantalla.

![Botón Editar](images/test-template-form-edit-button.png)

Al activar el modo edición, podrás:

- Cambiar el nombre o descripción de la plantilla.
- Añadir, modificar o eliminar líneas de criterios.
- Ajustar las opciones de configuración del test.

> **NOTA**
> Los atributos y **[criterios](#criterios)** modificables son los mismos explicados en la sección **[Crear](#crear)**.

Recuerda que todos los cambios realizados deben guardarse antes de abandonar el formulario, usando el botón **Guardar** que aparecerá tras activar el modo de edición.

---

---

## Editar las líneas

El botón **Editar líneas**, ubicado en la parte superior del formulario, muestra las líneas que componen la plantilla actual en vista de lista, de forma que cada una de ellas pueda ser editada cómodamente.

![Editar líneas](images/academy-tets-template-edit-lines.png)

> **NOTA**:
> También es posible modificar las líneas directamente en el formulario de la plantilla.

---

---

## Archivar y desarchivar

En Odoo, archivar una plantilla no significa eliminarla, sino ocultarla de las vistas habituales del sistema. Esta funcionalidad es útil para mantener organizada la lista de plantillas, evitando mostrar aquellas que ya no están en uso pero que podrían necesitarse en el futuro.

La opción **Archivar** está disponible en el menú desplegable **Acción**, ubicado en la parte superior de la vista de formulario y también en la vista de lista.

![Archivar](images/academy-tets-template-archive.png)

Una vez archivada, la plantilla dejará de mostrarse en los listados normales. Para localizar plantillas archivadas, se debe aplicar un filtro en el buscador estableciendo el campo **Activo** como **Falso** (`activo = False`).

Para volver a activar una plantilla archivada, utiliza la opción **Desarchivar**, que también se encuentra en el botón **Acción** de la vista de formulario o de lista.

![Desarchivar](images/academy-tets-template-unarchive.png)

---

---

## Eliminar

Eliminar una plantilla en Odoo supone su **borrado definitivo** de la base de datos. Esta acción es **irreversible**, por lo que debe usarse con precaución. Siempre que sea posible, se recomienda **archivar** la plantilla en lugar de suprimirla, ya que así se mantiene accesible en caso de necesitarla más adelante.

La opción **Suprimir** está disponible desde el botón **Acción** que aparece en la parte superior tanto de la **vista de formulario** como de la **vista de lista** de plantillas.

![Suprimir](images/academy-tets-template-delete.png)

---

---

## Crear un test

El botón **Nuevo test**, situado en la parte superior derecha de la vista de formulario de una plantilla, permite generar de forma inmediata un test utilizando las preguntas que cumplan los criterios establecidos en dicha plantilla.

![Nuevo test](images/academy-tets-template-new-test.png)

Una vez pulsado, el sistema seleccionará automáticamente las preguntas del banco que coincidan con las condiciones definidas en las líneas de criterios, y las organizará en un nuevo test listo para su edición o uso.

Los tests generados a partir de una plantilla pueden consultarse fácilmente desde el mismo formulario de la plantilla. Para ello, basta con hacer clic en el botón **Ver tests**, ubicado en la parte superior.

![Ver tests](images/academy-tets-template-view-tests.png)

