# Estructura

Antes de clasificar preguntas, es necesario comprender cómo se organiza la estructura temática en el sistema. Esta estructura permite mantener el contenido ordenado y facilita el trabajo colaborativo, ya que todas las personas implicadas comparten un mismo marco de referencia al seleccionar o revisar preguntas.

## Elementos de clasificación

Estos elementos permiten organizar las preguntas de manera lógica, facilitar su localización, asegurar la vigencia de los materiales y adaptar los cuestionarios a las necesidades específicas de cada convocatoria o formación. A continuación, se describen los criterios de clasificación utilizados en la plataforma.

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


## Ampliación de la estructura de clasificación

El módulo de test no permite la creación libre de nuevos temas ni versiones por parte de las personas usuarias. Para mantener la coherencia estructural y evitar duplicidades, la incorporación de nuevos contenidos temáticos debe ser gestionada por una persona **administradora** o un **técnico o técnica de formación habilitado/a**.

Para ello, se recomienda formalizar una **solicitud** clara, indicando la información necesaria según el caso.

### Nuevo tema

Cuando se desee incorporar un nuevo tema al banco de preguntas, la solicitud debe incluir:

- **Nombre del tema**: nombre que se mostrará en el sistema y que servirá para localizar preguntas asociadas.
- **Descripción**: nombre largo o texto explicativo que amplía el significado o alcance del nombre.
- **Provisional**: indicar **Sí** o **No** según si el tema es definitivo o temporal (por ejemplo, borradores en construcción o normativas en proyecto).
- **Versión inicial**: fecha o identificador correspondiente a la primera versión del tema.
- **Categorías**: subdivisión dentro del tema que actuará como segundo nivel de clasificacion. Para cada una de las categorías debe figurar:
  - **Categoría**: nombre de la categoría que se asociará dentro del tema.
  - **Descripción**: nombre largo o texto breve que aclare el contenido o finalidad de la categoría.
  - **Palabras clave**: términos o expresiones regulares, separados por comas, que servirán para autoclasificar preguntas en esta categoría.
  - **Provisional**: indicar **Sí** o **No** según si la categoría debe considerarse definitiva o de carácter temporal.

> *NOTA:* Las palabras clave admite expresiones regulares y NO hacen distición entre mayúsculas y minúsculas.

> **NOTA:** Una tarea programada del sistema informará a las personas responsables de las preguntas vinculadas a temas o categorías provisionales sobre la necesidad de reclasificarlas. Este aviso facilita el mantenimiento actualizado y estructurado del banco de preguntas, promoviendo que todas las preguntas queden finalmente vinculadas a elementos definitivos.


#### Formato sugerido 

Para garantizar una correcta interpretación y tramitación de la solicitud, se recomienda seguir el siguiente formato estructurado. Este esquema permite detallar de forma clara y ordenada toda la información necesaria para incorporar nuevas versiones dentro de un tema existente.

```
Nombre del tema: ____________________________________________________
Descripción....: ____________________________________________________
Provisional....: ____________________________________________________
Versión inicial: ____________________________________________________

Categorías.....:
┌────────────────┬─────────────────┬──────────────────┬─────────────┐
│ Categoría      │ Descripción     │ Palabras clave   │ Provisional │
├────────────────┼─────────────────┼──────────────────┼─────────────┤
│                │                 │                  │             │
├────────────────┼─────────────────┼──────────────────┼─────────────┤
                ···               ···                ···
├────────────────┼─────────────────┼──────────────────┼─────────────┤
│                │                 │                  │             │
└────────────────┴─────────────────┴──────────────────┴─────────────┘
```

#### Ejemplo 

Solicito la creación del tema **Resolución de 7 de mayo de 2014** con versión inicial **23/05/2014**, incluyendo las siguientes categorías y palabras clave asociadas:

---

**Nombre del tema:** *Resolución de 7 de mayo de 2014, de la Secretaría de Estado de Administraciones Públicas*

**Descripción:** *Resolución de 7 de mayo de 2014, de la Secretaría de Estado de Administraciones Públicas, por la que se establece el procedimiento de aprobación y gestión de listas de candidatos a personal funcionario interino de los Cuerpos de la Administración General del Estado, cuya selección se encomienda a la Comisión Permanente de Selección*

**Provisional:** *No*

**Versión inicial:** *23/05/2014*

<div style="font-size: 10pt">

| Categoría  | Descripción                                     | Palabras clave                  | Provisional |
| ---------- | ----------------------------------------------- | ------------------------------- | ----------- |
| Preámbulo  |                                                 | \<pre[aá]mbulo\>                | No          |
| Artículo 1 | Objeto                                          | \<Art[íi]culo 1\>,\<Art\.? ?1\> | No          |
| Artículo 2 | Aprobación de las listas de candidatos          | \<Art[íi]culo 2\>,\<Art\.? ?2\> | No          |
| Artículo 3 | Gestión y selección de las listas de candidatos | \<Art[íi]culo 3\>,\<Art\.? ?3\> | No          |
| Artículo 4 | Nombramiento de funcionarios interinos          | \<Art[íi]culo 4\>,\<Art\.? ?4\> | No          |
| Artículo 5 | Recursos                                        | \<Art[íi]culo 5\>,\<Art\.? ?5\> | No          |
| Disposición derogatoria única |                              | \<disposici[oó]n\>              | No          |
| Firma      |                                                 | \<firma\>                       | No          |
| Miscelánea |                                                 |                                 | No          |
| Sin categoría |                                              |                                 | Sí          |

</div>

---


### Nueva versión

En caso de que un tema ya existente sufra una modificación normativa o estructural, se debe solicitar la incorporación de una **nueva versión** indicando:

- **Tema:** nombre completo del tema al que pertenece la nueva versión.
- **Versión:** fecha o identificador que distingue la nueva versión (por ejemplo, "02/08/2024").
- **Categorías afectadas:** categorías existentes que deben actualizarse o adaptarse debido a los cambios de versión.
- **Categorías a añadir:** nuevas categorías que deben incorporarse como parte de la versión.
- **Categorías a archivar:** categorías que quedarán obsoletas y deben ser desactivadas o archivadas.

> **NOTA:**  
> Si las **categorías a añadir** requieren información adicional, como **descripción**, **palabras clave** o su carácter **provisional**, debe incluirse una tabla complementaria siguiendo el formato establecido para la solicitud de [nuevos temas](#nuevo-tema).  
> Esto permite registrar de manera precisa todos los datos necesarios para la correcta configuración de las nuevas categorías en el sistema.

#### Formato sugerido 

Para garantizar una correcta interpretación y tramitación de la solicitud, se recomienda seguir el siguiente formato estructurado. Este esquema permite detallar de forma clara y ordenada toda la información necesaria para incorporar nuevas versiones dentro de un tema existente.

```
┌──────┬───────────┬──────────────────────┬──────────────────────┬─────────────────────────┐
│ Tema │ Versión   │ Categorías afectadas │ Categorías a añadir  │ Categorías a archivar   │
├──────┼───────────┼──────────────────────┼──────────────────────┼─────────────────────────┤
│      │           │                      │                      │                         │
├──────┼───────────┼──────────────────────┼──────────────────────┼─────────────────────────┤
      ···         ···                    ···                    ···
├──────┼───────────┼──────────────────────┼──────────────────────┼─────────────────────────┤
│      │           │                      │                      │                         │
└──────┴───────────┴──────────────────────┴──────────────────────┴─────────────────────────┘
```

#### Ejemplo 

Solicito la incorporación de una nueva versión para el tema *Ley 40/2015, de 1 de octubre, de Régimen Jurídico del Sector Público*, con fecha **02/08/2024**, en los siguientes términos:

| Tema | Versión | Categorías afectadas | Categorías a añadir | Categorías a archivar |
| --- | --- | --- | --- | --- |
| Ley 40/2015, de 1 de octubre, de Régimen Jurídico del Sector Público | 02/08/2024 | Artículo 54 | Artículo 55 Bis, Artículo 84 Bis | / |


#### Procedimiento de incorporación de una nueva versión

Cuando se solicita la incorporación de una nueva versión para un tema existente, el sistema lleva a cabo el siguiente procedimiento de actualización:

- **Preguntas no afectadas:**  
  La nueva versión se **añade automáticamente** a todas las preguntas vinculadas al tema que **no están relacionadas** con las categorías afectadas por los cambios. Estas preguntas no requieren modificación de su contenido, por lo que continúan disponibles sin necesidad de revisión.

- **Preguntas afectadas:**  
  Las preguntas vinculadas a las **categorías afectadas** serán **duplicadas**.  
  - La copia original mantiene su vinculación a las versiones anteriores.
  - La nueva copia se crea en **estado Borrador** y se vincula exclusivamente a la nueva versión.
  - Estas nuevas copias deberán ser revisadas, actualizadas y validadas por las personas responsables antes de poder ser utilizadas en test.

- **Notificación a responsables:**  
  Una vez completado el proceso, el sistema enviará una **notificación automática** a las personas responsables de las preguntas duplicadas.  
  Esta notificación informará de que tienen preguntas pendientes de revisión y validación, facilitando así la actualización controlada del banco de preguntas.

> **NOTA:** Las preguntas duplicadas permanecerán en estado **Borrador** hasta que sean editadas y marcadas como **Lista** tras su revisión.

