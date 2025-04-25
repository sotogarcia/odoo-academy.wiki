# Categorización

La categorización del banco de preguntas es un aspecto clave en su organización y posterior utilización. Una correcta clasificación facilita tanto la búsqueda como la selección eficiente de preguntas en los procesos de elaboración de cuestionarios, ya sea de forma automatizada mediante filtros o de forma manual durante el diseño de las pruebas.


## Estructura

Antes de clasificar preguntas, es necesario comprender cómo se organiza la estructura temática en el sistema. Esta estructura permite mantener el contenido ordenado y facilita el trabajo colaborativo, ya que todas las personas implicadas comparten un mismo marco de referencia al seleccionar o revisar preguntas.


### Temas y categorías

La clasificación principal consta de dos niveles: **Tema** y **Categoría**.

- El **Tema** representa un bloque temático amplio que agrupa un conjunto de contenidos relacionados entre sí.
- La **Categoría** es una subdivisión interna del tema, que permite clasificar las preguntas con mayor precisión.


```
├ Tema
│  │ 
│  ├ Categoría
│  │   │ 
│  │   ├ Pregunta
¦  ¦   ¦
```

Por ejemplo, si el tema es la **Constitución Española**, las categorías podrían corresponder a artículos específicos:


```
├ Constitución Española
│  │ 
│  ├ Artículo 1
│  │   │ 
│  │   ├ 1. ¿La soberanían nacional reside en...?
¦  ¦   ¦
```

Este sistema jerárquico permite localizar, filtrar y agrupar las preguntas de forma coherente y reutilizable.

### Versiones

Dado que los contenidos normativos y formativos pueden variar con el tiempo, el sistema incorpora el concepto de **versiones**.

Un **tema** puede tener asignadas una o varias versiones, que corresponden a distintas vigencias legales, actualizaciones curriculares o periodos de aplicación. Cada pregunta puede estar asociada a una o más de estas versiones, lo que permite mantener distintas redacciones válidas para el mismo contenido.

Por ejemplo, en el caso de la **Constitución Española**:

- Artículo 13 fue modificado en 1992.
- Artículo 135, en 2011.
- Artículo 49, en 2024.

Las preguntas asociadas a esos artículos deben especificar a qué versión hacen referencia. En el caso del artículo 49, es recomendable mantener al menos dos redacciones diferentes: una válida hasta 2023 y otra válida a partir de 2024.

### Tipología

Las preguntas pueden tener diferentes finalidades y grados de complejidad funcional. Aunque en los cuestionarios predominan las preguntas de tipo **teórico**, el sistema contempla otras tipologías con fines evaluativos diversos.

De forma predeterminada, el módulo incluye los siguientes tipos:

- **Teórica:** requiere el conocimiento previo de contenidos. No implica resolver situaciones ni utilizar herramientas.
- **Supuesto:** plantea un escenario o situación que debe ser analizado o resuelto por la persona que responde.
- **Práctica:** exige aplicar procedimientos, utilizar herramientas o realizar tareas concretas, habitualmente en contextos simulados o reales.

### Dificultad

Las preguntas pueden presentar distintos niveles de dificultad, lo que permite modular la exigencia de los cuestionarios. Los niveles predefinidos son los siguientes:

- **Muy fácil:** se responde con conocimientos mínimos o muy básicos; suele utilizarse como introducción o refuerzo.
- **Fácil:** implica un conocimiento simple y directo del tema tratado, sin necesidad de razonamiento complejo.
- **Medio:** requiere una comprensión adecuada del contenido y cierta capacidad de análisis.
- **Difícil:** implica un alto grado de comprensión, memoria o aplicación, y puede generar duda entre opciones plausibles.
- **Muy difícil:** exige un conocimiento especializado, atención a matices o un razonamiento avanzado.

La dificultad puede combinarse con otros criterios (tipo, tema, versión) para equilibrar la construcción de exámenes o simulacros.

### Etiquetas

Además de los sistemas estructurados de clasificación, el módulo permite aplicar **etiquetas personalizadas**. Las etiquetas ofrecen una forma flexible de organizar el contenido según criterios propios o contextuales (por ejemplo, “tema transversal”, “pendiente de validación”, “uso interno”, etc.).

Las etiquetas pueden ser:

- **Personales**: visibles únicamente por la persona que las crea. Se utilizan para organización individual.
- **Públicas**: compartidas entre todas las personas usuarias de la plataforma. Requieren privilegios elevados para su creación o modificación.

Este sistema proporciona libertad clasificatoria adicional sin interferir en la estructura temática oficial, facilitando enfoques más versátiles en la gestión de preguntas.


## Categorización manual

El módulo de test ofrece una vista de lista que facilita la categorización manual de las preguntas. Hay dos formas de acceder a ella:

- La primera y más frecuente es marcando la opción **Verificación posterior** en el asistente para **Importar un conjunto de preguntas** (Véase [Asistente para importación](import-wizard).)
- La segunda forma, si las preguntas ya están en el sistema se requiere modificar su clasificación, consiste en seleccionarlas en la vista de lista (Véase como [localizar preguntas](questions#localizar).) y emplear la **Acción** denominada **Categorización manual**.

![Acceder a la vista](images/academy-tests-questions-manual-massive-categorization-action.png)

![Seleccionar las columnas](images/academy-tests-questions-manual-massive-categorization-options.png)
![La vista de categorización manual](images/academy-tests-questions-manual-massive-categorization-view.png)

## Categorización masiva

![massive-categorization](images/academy-tests-questions-wizard-massive-categorization-action.png)

### Paso 1

![massive-categorization](images/academy-tests-questions-wizard-massive-categorization-step1.png)

### Paso 2

![massive-categorization](images/academy-tests-questions-wizard-massive-categorization-step2.png)


## Solicitudes

## Nuevo tema

| Nombre del tema | Versión | Categorías a añadir |
| --- | --- | --- |
| &nbsp; |     |     |
| &nbsp; |     |     |
| &nbsp; |     |     |


### Ejemplo 

| Nombre del tema | Versión | Categorías a añadir |
| --- | --- | --- |
| Resolución de 7 de mayo de 2014 | 23/05/2014 | Artículo 1, Artículo 2, Artículo 3, Artículo 4, Artículo 5 |

## Adición de una versión


| Tema | Versión inicial | Categorías afectadas | Categorías a añadir | Categorías a archivar |
| --- | --- | --- | --- | --- |
| &nbsp; |     |     |
| &nbsp; |     |     |
| &nbsp; |     |     |


### Ejemplo 

| Tema | Versión | Categorías afectadas | Categorías a añadir | Categorías a archivar |
| --- | --- | --- | --- | --- |
| Ley 40/2015, de 1 de octubre, de Régimen Jurídico del Sector Público | 02/08/2024 | Artículo 54 | Artículo 55 Bis, Artículo 84 Bis | / |

