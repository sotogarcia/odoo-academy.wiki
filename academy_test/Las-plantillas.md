Las plantillas son estructuras reutilizables que permiten generar tests automáticamente a partir de criterios definidos previamente. Para gestionar o reutilizar una plantilla, el primer paso es localizarla dentro del sistema. 

## Localizar

El módulo ofrece varias herramientas de búsqueda que permiten encontrar fácilmente la plantilla deseada en función del nombre, la persona responsable, el tipo de formación u otros atributos asociados.

## Vistas

El sistema proporciona diferentes vistas para facilitar la consulta y edición de las plantillas: Kanban, Lista y Formulario. Cada vista se adapta a distintos usos: desde la exploración visual rápida hasta la edición detallada de criterios. En función del objetivo, se puede alternar entre ellas para una experiencia más eficiente y contextualizada.


### Vista Kanban

La vista Kanban presenta cada plantilla como una tarjeta visual, mostrando información clave como el nombre, número de criterios configurados, número de preguntas estimadas y tipo de formación asociado.
Además, incluye un botón Nuevo test que permite generar directamente un test a partir de la plantilla seleccionada.

![Vista kanban](images/test-template-kanban.png)

Esta vista resulta especialmente útil para una revisión rápida y para la creación inmediata de tests desde plantillas conocidas.

### Vista de lista

La vista de lista muestra las plantillas organizadas en una tabla, lo que facilita una visión más estructurada y ordenada de los datos. Se incluyen columnas como:

- Nombre de la plantilla.
- Responsable que la ha creado o gestiona.
- Formación a la que está asociada.
- Nº de programados, que indica cuántos tests han sido generados a partir de esa plantilla.

![Vista de lista](images/test-template-list.png)

Esta vista es especialmente útil para ordenar, filtrar o comparar múltiples plantillas de un vistazo.

### Vista de Formulario

La vista de formulario permite acceder al detalle completo de una plantilla para su creación o edición. Está dividida en varias pestañas:

- **Criterios:** Define los criterios que se aplicarán para seleccionar las preguntas del banco.
- **Configuración del test:** Permite establecer parámetros generales como el tipo de test, titularidad o formación vinculada.
- **Opciones**: Define aspectos como el número total de preguntas o la aleatoriedad.

![Vista de formulario](images/test-template-form.png)

Esta vista es imprescindible para el diseño y mantenimiento de plantillas personalizadas.


## Filtros

Para facilitar la localización de plantillas dentro de grandes volúmenes de datos, se dispone de múltiples opciones de filtrado. Estas incluyen filtros rápidos mediante texto libre, filtros predefinidos como “Mis plantillas”, y filtros personalizados que permiten definir condiciones complejas. Estas opciones agilizan el acceso a las plantillas más relevantes en cada momento.

### Filtros rápidos

Filtros rápidos
La barra de búsqueda situada en la parte superior permite realizar búsquedas inmediatas introduciendo texto libre. Al escribir una palabra clave, el sistema ofrece sugerencias que permiten filtrar directamente por campos como el Nombre de la plantilla.

![Filtros rápidos](images/test-template-quick-filter.png)

Este método es útil cuando se conoce parte del título o algún término relacionado, agilizando así la localización de una plantilla específica.

### Filtros predefinidos

El sistema ofrece también filtros predefinidos accesibles desde el menú desplegable Filtros. Entre ellos se encuentra el filtro Mis plantillas, que muestra únicamente las plantillas creadas o gestionadas por la persona usuaria actual.

![Filtros predefinidos](images/test-template-predefined-filter.png)

Este tipo de filtro resulta especialmente práctico para focalizarse en el trabajo propio, sin interferencias de plantillas ajenas.

### Filtros personalizados

Además de las opciones de búsqueda rápidas y los filtros predefinidos, el sistema permite construir [filtros personalizados](common-search#búsquedas-avanzadas). Esta funcionalidad resulta especialmente útil cuando se requiere localizar tests basándose en combinaciones específicas de criterios o condiciones avanzadas.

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

![Categorización](images/test-template-criteria-categorization.png)

- **Tema:**
- **Versiones:**
- **Lista de categorías:**
- **Etiquetas:**

#### Criterios · Tests

![Tests](images/test-template-criteria-tests.png)

- **Agregar línea:**
- **Usar contexto:**

#### Criterios · Preguntas

![Preguntas](images/test-template-criteria-questions.png)

- **Agregar línea:**
- **Usar contexto:**

#### Criterios · Especial

![Especial](images/test-template-criteria-special.png)

- **Bloque de test:**

### Configuración del test

![Configuración del test](images/test-template-test.png)


- **Tipo de test:** 
- **Patrón de nombre:** 
    - `{template}` para el nombre de la plantilla
    - `{training}` para el nombre de la formación relacionada (si se ha establecido)
    - `{uid}` para el nombre del usuario activo
    - `{owner}` para el nombre del titular
    - `{scale}` para el nombre de la escala de corrección
    - `{kind}` para el nombre del tipo de test
    - `{sequence}` para la secuencia automática para tests
    - `{extra}` para información extra (este solo puede ser usado en algunos métodos)

> **Nota:** 
> También se se aceptan los argumentos de la función [strftime](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes).

> **Nota:**
> Para saber más sobre los argumentos **Titular** y **Delegar** vea la página sobre [propiedad intelectual](propiedad-intelectual)

#### Realización

- **Escala de corrección:** 
- **Tiempo por:** 
- **Tiempo:** 
- **Bloquear el tiempo:** 

- **Preámbulo:** 
- **Descripción:** 

### Opciones

![Opciones](images/test-template-setup.png)

- **Formación:**
- **Auto-asignar:**
- **Incremental:**
- **Saltar errores:**

## Crear desde programa formativo

![Plantilla base](images/test-template-based-on-training-button.png)

![Opcones de creación](images/test-template-based-on-training.png)

## Modificar

![Botón Editar](images/test-template-form-edit-button.png)

## Archivar y desarchivar

## Eliminar
