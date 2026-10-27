# Protocolos de adición de datos

El presente documento establece los criterios para registrar, actualizar y relacionar la información relativa a la formación y a la categorización de preguntas de test.

Su finalidad es garantizar que los datos sean completos, homogéneos y suficientemente precisos, independientemente de que sean introducidos directamente por la persona responsable o comunicados al personal técnico encargado de su incorporación.

Para cada elemento se especifican los datos necesarios, su significado, el formato que deben adoptar y, cuando corresponda, los valores admitidos.

Se aplicarán los siguientes criterios generales:

- Todos los datos son **obligatorios**, salvo aquellos identificados expresamente como opcionales.
- Los códigos, denominaciones y demás identificadores que hagan referencia a registros existentes deberán coincidir exactamente con los registrados en Odoo, salvo que se indique otra posibilidad.
- Las personas podrán identificarse mediante su NIF o dirección de correo electrónico, permitiendo así localizar inequívocamente su registro en Odoo.
- Los valores de respuesta binaria se expresarán exclusivamente mediante **Sí** o **No**.
- Las fechas se expresarán en formato **DD/MM/AAAA**, salvo que se indique expresamente otro formato.
- Las listas de valores se separarán mediante punto y coma (`;`), excepto cuando se especifique otro separador.
- Cuando un dato no resulte aplicable o no deba cumplimentarse, se dejará vacío únicamente si se identifica como opcional.
- Cuando se comunique una modificación, deberá identificarse inequívocamente el registro afectado y especificarse qué información debe cambiar.

## Catálogo de formación

El catálogo de formación se organiza en tres elementos relacionados: programas formativos, unidades del programa y módulos formativos. Las unidades pertenecen a un programa y cada una enlaza con un módulo, que puede ser compartido por varias unidades de distintos programas.

A efectos de este protocolo, se utilizarán las siguientes denominaciones:

| Denominación en este protocolo | Denominación en Odoo |
| ------------------------------ | ------------------------------------- |
| Programa formativo             | Actividad formativa                   |
| Unidad del programa            | Unidad de competencia                 |
| Módulo formativo               | Módulo formativo                      |

Un **programa formativo** define la estructura general de una formación y agrupa las unidades que lo componen. Puede utilizarse en diferentes grupos formativos.

Las **unidades del programa** representan los distintos puntos, temas o apartados del programa y permiten incorporar módulos formativos al mismo. Cada unidad pertenece a un solo programa y se vincula a un módulo, que también puede utilizarse en otras unidades.

Los **módulos formativos** representan contenidos formativos independientes de los programas en los que se utilizan. Son los elementos a los que se vinculan los temas, versiones y categorías de preguntas de test.

La relación entre estos elementos puede representarse mediante el siguiente esquema:

```text
 +--------------------------------+         +--------------------------------+
 |       PROGRAMA FORMATIVO        |         |       PROGRAMA FORMATIVO        |
 |       OP-MAP-C1-L-2024         |         |       OP-MAP-C1-L-2025         |
 +---------------+----------------+         +---------------+----------------+
                 |                                          |
        +--------+--------+                        +--------+--------+
        |                 |                        |                 |
 +------v------+   +------v------+          +------v------+   +------v------+
 |  UNIDAD 1   |   |  UNIDAD 2   |          |  UNIDAD 1   |   |  UNIDAD 2   |
 |  UC...T01   |   |  UC...T02   |          |  UC...T01   |   |  UC...T02   |
 +------+------+   +------+------+          +------+------+   +------+------+
        |                 |                        |                 |
        |                 |                        |                 |
        |                 v                        |                 v
        |          +-------------+                 |          +-------------+
        |          |   MÓDULO 2  |                 |          |   MÓDULO 3  |
        |          | MF...24T02  |                 |          | MF...25T02  |
        |          +------+------+                 |          +------+------+
        |                 |                        |                 |
        |                 v                        |                 v
        |          Temas, versiones                |          Temas, versiones
        |           y categorías                   |           y categorías
        |                                          |
        +-----------------+  +---------------------+
                          |  |
                          v  v
                 +--------------------+
                 |  MÓDULO COMPARTIDO |
                 |   MFAGEC1PCT01     |
                 +---------+----------+
                           |
                           v
                    Temas, versiones
                      y categorías
                     de preguntas
```

Esta organización permite **reutilizar un mismo módulo en diferentes programas formativos**, evitando duplicar contenidos y facilitando su mantenimiento.

Por ejemplo, cuando dos programas de preparación de oposiciones incluyen una misma materia, cada programa tendrá su propia unidad, pero ambas podrán vincularse al mismo módulo formativo.

De este modo, las vinculaciones con los temas, versiones y categorías de preguntas de test se gestionan en el módulo, con independencia de los programas que lo utilicen.

Esta separación ofrece dos ventajas principales:

- **Independencia de los programas**: cada programa conserva su estructura, códigos y denominaciones oficiales, aunque comparta contenidos con otros.
- **Mantenimiento centralizado**: las vinculaciones con temas, versiones y categorías se gestionan en el módulo y se comparten entre las unidades que lo utilizan. Una modificación de estas vinculaciones puede afectar a todos los programas relacionados con ese módulo.

Por tanto, antes de crear un módulo nuevo deberá comprobarse si existe otro que pueda reutilizarse. Si ya existe, se indicará su código exacto en Odoo al registrar la unidad. Si es nuevo, podrán comunicarse conjuntamente sus datos y los de la unidad. **Cuando se necesiten vinculaciones diferentes para dos convocatorias, deberá valorarse el uso de módulos distintos**, para no alterar indirectamente el histórico de un programa cerrado.

### Programas formativos / Actividades formativas

Los programas formativos constituyen la estructura principal de la formación que se impartirá en los grupos que se deriven de ellos.

Cada programa debe registrarse una única vez y podrá utilizarse en tantos grupos formativos como corresponda.

Cada nueva convocatoria de un proceso selectivo debería dar lugar a un programa formativo independiente, aunque su contenido sea idéntico o muy similar al de convocatorias anteriores. Esto permitiría mantener un histórico de convocatorias cerradas, con sus datos y resultados congelados, del que obtener estadísticas fiables y realizar comparaciones entre convocatorias, mientras los programas correspondientes a las convocatorias en curso continúan actualizándose sin alterar la información histórica.

En Odoo, los programas formativos aparecen como **actividades formativas**.

#### Datos generales

Para registrar un programa formativo deberán facilitarse los siguientes datos:

- **Código**: identificador único del programa formativo. Generalmente corresponde a la parte inicial del código que será común a todos los grupos formativos vinculados al programa. No debe contener espacios y se recomienda utilizar solo letras mayúsculas no acentuadas, números y guiones.
- **Nombre**: denominación completa del programa formativo, incluyendo el año de la convocatoria cuando corresponda. Debe permitir identificar inequívocamente la formación.
- **Escala de corrección**: denominación exacta de una escala de corrección existente en Odoo o, si todavía no está registrada, los tres valores de puntuación correspondientes a una pregunta correcta, incorrecta y en blanco, respectivamente. En este último caso se indicarán separados por puntos y coma, utilizando coma como separador decimal cuando sea necesario. Por ejemplo: `1; -0,33; 0`.
- **Titular**: NIF o dirección de correo electrónico de la persona responsable de mantener actualizada la información del programa formativo.

**Ejemplo de código**

```
OP-MAP-C1-L-2025
```

Este código sería adecuado para un programa de preparación de oposiciones al Cuerpo General Administrativo de la Administración del Estado (C1), por el turno libre, correspondiente a la convocatoria de 2025.

Se recomienda mantener una estructura de codificación homogénea para facilitar la identificación y agrupación de los programas.

### Unidades del programa / Unidades de competencia

Las unidades del programa representan cada uno de los puntos o apartados que componen el contenido de un programa formativo.

En Odoo aparecen como **unidades de competencia** y establecen la relación entre el programa formativo y los módulos en los que se almacenan las vinculaciones con temas, versiones y categorías de preguntas.

Cada unidad debe pertenecer a un programa formativo previamente registrado y estar vinculada a un módulo formativo.

El módulo puede estar registrado previamente en Odoo o crearse conjuntamente con la unidad. Si ya existe, deberá indicarse su código exacto en Odoo; si es nuevo, se facilitarán su código propuesto y sus datos generales junto con los de la unidad. Los criterios de codificación y registro se detallan más adelante, en «Módulos formativos».

#### Datos generales

Para cada unidad deberán facilitarse los siguientes datos:

- **Programa formativo**: código o denominación exacta del programa formativo al que pertenece la unidad. Deberá estar registrado previamente en Odoo.
- **Módulo**: código exacto del módulo formativo al que se vinculará la unidad. Si el módulo ya existe en Odoo, será suficiente con indicar su código. Si se trata de un módulo nuevo, deberá indicarse su código propuesto y facilitarse conjuntamente la información necesaria para crearlo, de acuerdo con el apartado «Módulos formativos».
- **Código**: identificador único de la unidad dentro del sistema. Generalmente se construye concatenando, sin espacios ni separadores:
  - El literal `UC`.
  - El código del programa formativo, eliminando los guiones.
  - La abreviatura del bloque al que pertenece, por ejemplo `PC` para «Parte común».
  - La letra `T` seguida del número del tema, expresado con dos dígitos, por ejemplo `T01`, `T02` o `T15`.
- **Nombre**: denominación oficial y completa de la unidad, reproducida exactamente, carácter a carácter, tal y como aparece publicada en el BOE o en el documento oficial que establezca el programa.
- **Responsable**: NIF o dirección de correo electrónico de la persona responsable de mantener actualizada la definición de la unidad y de comunicar qué módulo debe utilizar. La actualización de las vinculaciones con temas, versiones y categorías corresponde al módulo formativo.
- **Publicar**: indicar **Sí** o **No** según se desee que la unidad aparezca en Odoo junto con los grupos formativos que la utilicen.
- **Preguntas**: número entero mayor o igual que cero que representa la cantidad de preguntas previstas para esta unidad en el examen oficial. Se recomienda establecer este valor tomando como referencia la distribución de preguntas del examen oficial de la convocatoria anterior.

**Ejemplo de código**

```
UCOPMAPC1L2025PCT01
```

Este código sería adecuado para identificar el tema 1 de la parte común del programa de preparación de oposiciones al Cuerpo General Administrativo de la Administración del Estado (C1), turno libre, convocatoria de 2025.

El código incorpora el identificador del programa, la abreviatura del bloque y el número del tema, lo que facilita su identificación.

**Ejemplos de vinculación con módulos**

Una unidad podrá vincularse tanto a un módulo específico como a uno compartido.

| Programa formativo | Unidad del programa    | Módulo formativo      |
| ------------------ | ---------------------- | --------------------- |
| `OP-MAP-C1-L-2025` | `UCOPMAPC1L2025PCT01`  | `MFOPMAPC1L2025PCT01` |
| `OP-XUNTA-C1-2025` | `UCOPXUNTAC12025PCT01` | `MFXUNTAC1C2T01`      |
| `OP-XUNTA-C2-2025` | `UCOPXUNTAC22025PCT01` | `MFXUNTAC1C2T01`      |

En el primer caso se utiliza un módulo específico cuyo código mantiene correspondencia directa con el de la unidad.

En los dos casos siguientes se reutiliza un mismo módulo compartido en unidades pertenecientes a programas formativos distintos.

Esta separación entre unidades y módulos permite que cada programa conserve su propia estructura y denominaciones oficiales, mientras que los contenidos comunes pueden mantenerse de forma unificada.

### Módulos formativos

Los módulos formativos constituyen las unidades de contenido reutilizables del catálogo de formación.

Su principal característica es que **pueden vincularse a diferentes unidades de distintos programas formativos**, siempre que el contenido que representan sea equivalente.

Esta posibilidad permite reducir la duplicación de información, mantener criterios homogéneos de clasificación y simplificar las actualizaciones de los contenidos y de las preguntas de test vinculadas.

Se distinguen dos tipos de módulos según su ámbito de utilización:

- **Módulos específicos**: se crean para una unidad concreta de un programa formativo y, en principio, no está previsto reutilizarlos en otros programas.
- **Módulos compartidos**: representan contenidos comunes a varios programas formativos y se diseñan expresamente para permitir su reutilización.

Antes de solicitar la creación de un módulo, deberá comprobarse si existe otro que represente el mismo contenido y que pueda reutilizarse.

#### Código en módulos específicos

Cuando un módulo se crea exclusivamente para una unidad de un programa formativo, se recomienda que su código coincida con el de la unidad correspondiente, diferenciándose únicamente en los dos primeros caracteres: `MF` para el módulo y `UC` para la unidad.

- **Código**: identificador único del módulo dentro del sistema. Generalmente se construye concatenando, sin espacios ni separadores:
  - El literal `MF`.
  - El código del programa formativo, eliminando los guiones.
  - La abreviatura del bloque al que pertenece, por ejemplo `PC` para «Parte común».
  - La letra `T` seguida del número del tema, expresado con dos dígitos, por ejemplo `T01`, `T02` o `T15`.

**Ejemplo**

```
Módulo: MFOPMAPC1L2025PCT01
Unidad: UCOPMAPC1L2025PCT01
```

En este caso, el módulo se ha creado específicamente para el primer tema de la parte común del programa `OP-MAP-C1-L-2025`.

La coincidencia entre ambos códigos permite identificar fácilmente su relación.

#### Código en módulos compartidos

Los módulos compartidos se utilizan cuando un contenido formativo es común a varios programas. Un caso habitual son las materias de la parte común de diferentes oposiciones de una misma Administración pública.

A diferencia de los módulos específicos, su código no debe depender de un programa formativo concreto ni de una convocatoria determinada, ya que el mismo módulo puede emplearse en programas diferentes.

- **Código**: identificador único del módulo dentro del sistema. Generalmente se construye concatenando, sin espacios ni separadores:
  - El literal `MF`.
  - Un identificador corto de la Administración para cuyos programas se utilizará, por ejemplo `XUNTA`, `AGE` o `SERGAS`.
  - Un identificador que describa el conjunto de programas formativos que lo comparten dentro de dicha Administración, por ejemplo `C1`, `C2` o `C1C2`.
  - El número de orden del contenido, cuando este sea común a todos los programas que utilizan el módulo, o un sufijo identificativo único en los demás casos.

**Ejemplo**

```
MFXUNTAC1C2T01
```

Este código podría identificar un módulo correspondiente a una materia común de los programas de preparación de oposiciones de los subgrupos C1 y C2 de la Xunta de Galicia.

El mismo módulo podría vincularse a las unidades correspondientes de diferentes programas formativos, aunque estas tengan códigos propios y pertenezcan a convocatorias distintas.

Los identificadores y sufijos deberán elegirse de manera que el código sea único y permita reconocer el ámbito de utilización del módulo.

#### Otros atributos

Además del código, cada módulo formativo debe disponer de los siguientes datos:

- **Nombre**: nombre completo del contenido que representa el módulo. Cuando se trate de un módulo específico, generalmente coincidirá con la denominación oficial de la unidad correspondiente, reproducida exactamente tal y como aparece en el BOE o en el documento oficial que establezca el programa. En los módulos compartidos deberá utilizarse una denominación suficientemente general para que resulte válida en todos los programas que lo utilicen.
- **Responsable**: NIF o dirección de correo electrónico de la persona encargada de mantener actualizadas las vinculaciones del módulo con los temas, versiones y categorías de preguntas de test. Estas vinculaciones se establecen a nivel de módulo formativo y, por tanto, son compartidas por todas las unidades del programa que utilicen dicho módulo.
- **Horas** (opcional): duración estimada del módulo, expresada como un número de horas mayor que cero. Se admiten valores decimales, utilizando coma como separador decimal cuando corresponda, por ejemplo `2,5`.

#### Registro y reutilización de módulos

Para vincular un módulo formativo a una unidad del programa se distinguen dos situaciones:

**1. El módulo formativo ya existe en Odoo**

Deberá indicarse exclusivamente su **código exacto en Odoo**, sin necesidad de volver a facilitar sus datos generales.

No deberá crearse un módulo nuevo cuando el contenido pueda asociarse a otro existente.

**2. El módulo formativo todavía no existe en Odoo**

Podrán facilitarse **conjuntamente los datos del nuevo módulo formativo y los de la unidad del programa** a la que se vinculará.

En este caso, no será necesario registrar previamente el módulo mediante una solicitud independiente. Bastará con proporcionar todos los datos obligatorios de ambos elementos, indicando claramente el código propuesto para el nuevo módulo.

La persona encargada de su incorporación podrá crear el módulo y establecer su vinculación con la unidad dentro de la misma operación de incorporación de datos.

Este procedimiento se aplicará tanto a los módulos específicos como a los compartidos. En este último caso, una vez creado el módulo, las unidades de otros programas podrán reutilizarlo indicando únicamente su código existente en Odoo.

## Formación

La formación se organiza en grupos formativos que permiten trasladar los programas definidos en el catálogo a la actividad docente. Cada grupo constituye una impartición concreta de un programa formativo, con sus propios alumnos, responsables y condiciones de desarrollo, manteniendo la estructura de unidades y módulos establecida en el programa al que pertenece. De este modo, un mismo programa puede impartirse simultáneamente o en distintos períodos a diferentes grupos de alumnado, sin necesidad de duplicar su definición.

### Grupos formativos / Acciones formativas

Los grupos formativos representan la impartición concreta de un programa formativo a un conjunto determinado de alumnos, con sus correspondientes fechas, responsables, centro, aula y otras características.

Varios grupos formativos pueden compartir un mismo programa formativo.

En Odoo, los grupos formativos aparecen como **acciones formativas**.

#### Datos generales

Para registrar un grupo formativo deberán facilitarse los siguientes datos:

- **Código**: identificador único y exacto del grupo formativo. Debe ser común a Odoo, GAP y Pipedrive, ya que se utiliza para sincronizar información entre las diferentes plataformas. No debe modificarse una vez establecido sin coordinar previamente sus implicaciones.
- **Nombre**: denominación completa del grupo formativo, tal y como será mostrada al alumnado. Debe permitir diferenciarlo de otros grupos del mismo programa.
- **Fecha de inicio**: fecha de inicio del grupo formativo, expresada en formato `DD/MM/AAAA`.
- **Fecha de finalización** (opcional): fecha prevista de finalización del grupo formativo, expresada en formato `DD/MM/AAAA`. Si se informa, deberá ser igual o posterior a la fecha de inicio.
- **Programa formativo**: código o denominación exacta del programa formativo previamente registrado al que pertenece el grupo.
- **Responsable**: NIF o dirección de correo electrónico de la persona que tutorizará el grupo.
- **Centro**: centro de formación al que pertenece el grupo. Se admiten exclusivamente los siguientes valores:
  - `AP3 CALLE ZAMORA`
  - `AP3 PONTEVEDRA`
  - `OPOSTAL`
- **Aula**: número o identificador exacto del aula predeterminada para el grupo en el centro indicado. Es obligatorio, ya que Odoo utiliza este dato para determinar el centro asociado. El aula debe existir previamente y pertenecer al centro indicado.
- **Publicar**: indicar **Sí** o **No** según se desee que el grupo aparezca en Odoo.
- **Auto-suscribir**: indicar **Sí** o **No** según se desee que las nuevas inscripciones en el grupo generen automáticamente una inscripción en Odoo.

**Consideraciones**

El código debe coincidir exactamente en todas las plataformas implicadas. Cualquier diferencia, incluidos espacios, guiones o caracteres adicionales, puede impedir que las sincronizaciones identifiquen correctamente el grupo.

La publicación y la suscripción automática son propiedades independientes. Por tanto, deben informarse expresamente ambas, aunque habitualmente se utilicen de manera conjunta.

## Categorización de preguntas

La categorización permite organizar las preguntas de test en temas y categorías, controlar las versiones de los contenidos y establecer su vinculación con los módulos formativos. Son las unidades de competencia las que incorporan estos módulos a los distintos programas.

Esta organización facilita la reutilización de preguntas en diferentes programas y convocatorias, así como su mantenimiento cuando se producen modificaciones normativas o cambios en los contenidos.

La información se estructura en tres elementos principales:

- **Temas**: identifican materias o contenidos concretos sobre los que se formulan preguntas.
- **Categorías**: representan subdivisiones de los temas que permiten clasificar las preguntas con mayor precisión.
- **Versiones**: identifican los distintos estados de un tema a lo largo del tiempo y permiten controlar los cambios que afectan a las preguntas.

Los temas, sus versiones y categorías deben registrarse antes de vincularlos con los módulos formativos.

### Temas y categorías

Cada tema constituye una entidad de clasificación independiente, que puede vincularse con uno o varios módulos formativos y, a través de estos, utilizarse en diferentes programas.

Un tema puede corresponder a una norma legal completa, una materia específica o cualquier otro contenido que resulte adecuado para clasificar preguntas.

Cada tema podrá disponer de tantas categorías como sean necesarias para organizar su contenido.

```text
                       TEMA: Norma legal
                              |
                  +-----------+-----------+
                  |                       |
            VERSIÓN 2024  ----------> VERSIÓN 2025
                  |                       |
             +----+----+             +----+----+
             |    |    |             |    |    |
           Art.1 Art.2 Art.3       Art.1 Art.2 Art.4
                                        (*)   (+)

             (*) Artículo modificado respecto a 2024
             (+) Artículo incorporado en 2025
             El artículo 3 deja de estar vigente en 2025.
             Su categoría y sus preguntas históricas se conservan.
```

#### Cabecera del tema

La cabecera recoge los datos generales que identifican el tema y establecen las responsabilidades sobre su mantenimiento.

Deberán facilitarse los siguientes datos:

- **Nombre**: nombre completo del tema, suficientemente descriptivo para que cualquier persona pueda identificar su contenido sin necesidad de conocer el programa formativo al que se destina. Cuando el tema corresponda a una norma legal, se utilizará la denominación oficial de la norma.
- **Descripción** (opcional): información complementaria que permita precisar el alcance del tema, su contenido o cualquier particularidad relevante para su utilización.
- **Versión**: denominación exacta de la versión inicial con la que se registrará el tema. Cuando corresponda a una norma legal, se utilizará la fecha de publicación en el boletín oficial de la versión normativa que resulte adecuada para la oposición a la que inicialmente se destina, expresada en formato `DD/MM/AAAA`.
- **Responsable**: NIF o dirección de correo electrónico de la persona encargada de comunicar las modificaciones que deban realizarse en el tema, especialmente las derivadas de cambios legislativos o actualizaciones de contenido.
- **Es norma**: indicar **Sí** o **No** según el tema corresponda o no a una norma legal.
- **Boletín**: denominación o siglas del boletín oficial en el que se haya publicado la norma, por ejemplo `BOE`, `DOG` o `BOP de Pontevedra`. Este dato será obligatorio cuando **Es norma** sea **Sí** y no se cumplimentará cuando sea **No**.

**Consideraciones**

La denominación de los temas debe mantenerse independiente de los programas formativos en los que se utilicen.

Por ejemplo, una ley que forme parte de los temarios de varias oposiciones deberá registrarse como un único tema, siempre que se trate de la misma norma y pueda gestionarse mediante sus correspondientes versiones.

#### Categorías

Las categorías permiten subdividir cada tema en unidades de contenido más concretas, facilitando la clasificación, búsqueda, selección y mantenimiento de las preguntas.

Para las normas legales se ha acordado utilizar como categorías sus divisiones normativas, principalmente **artículos, disposiciones y otros elementos equivalentes**.

Con carácter general, se creará una categoría por cada artículo de la norma, así como por cada disposición adicional, transitoria, derogatoria o final que resulte relevante.

En los temas que no correspondan a normas legales, las categorías deberán definirse atendiendo a una división lógica y estable del contenido.

Para cada categoría deberán facilitarse los siguientes datos:

- **Nombre**: identificador de la categoría dentro del tema. En el caso de los artículos se utilizará preferentemente el formato `Artículo 1`, `Artículo 2`, `Artículo 3`, etc. Para las disposiciones se utilizarán denominaciones como `Disposición adicional primera` o `Disposición final segunda`. La denominación deberá ser única dentro del tema.
- **Descripción** (opcional): explicación del contenido o alcance de la categoría, especialmente cuando su denominación no resulte suficientemente descriptiva.
- **Palabras clave** (opcional): conjunto de palabras o expresiones que utilizará la plataforma para autocategorizar las preguntas relacionadas con la categoría. Se separarán mediante comas y podrán incluir expresiones regulares. Por ejemplo: `artículo 14, art. 14, art\.?\s*14\b`.

> **CONSEJO**: En el caso del articulado, en aquellos casos en los cuales el tema corresponde a una norma legal, se aconseja emplear como nombre «Artículo n» y como descripción el título del artículo, p/ej.: para «_Artículo 14. Igualdad ante la ley_», la denominación sería «_Artículo 14_» y la descripción «_Igualdad ante la ley_».

**Criterios de categorización**

Cuando una norma contenga artículos con numeración especial, como `Artículo 15 bis`, esta se conservará en la denominación de la categoría.

Las palabras clave deberán elegirse procurando que permitan identificar las preguntas correspondientes sin producir coincidencias con otros artículos o categorías. 

Cuando se empleen expresiones regulares, deberán respetar la sintaxis del módulo estándar `re` de Python, cuya documentación oficial, incluyendo los operadores, caracteres especiales y reglas de coincidencia admitidos, puede consultarse en [Expresiones regulares en Python](https://docs.python.org/es/3/library/re.html). Se recomienda comprobar que las expresiones identifican correctamente los contenidos deseados y evitan coincidencias no previstas.

Las categorías deberán ser suficientemente específicas para permitir identificar qué preguntas resultan afectadas cuando se modifica una parte concreta del tema.

### Versiones

Las versiones permiten mantener un historial de los diferentes estados de un tema y controlar la actualización de las preguntas vinculadas a él.

Se registrará una nueva versión cuando se produzca una modificación del contenido que deba quedar diferenciada de la versión anterior. En el caso de las normas legales, esto puede suceder por modificaciones, derogaciones o incorporaciones de artículos y disposiciones.

**La creación de una nueva versión afecta también a las preguntas existentes**, por lo que será necesario identificar qué categorías han cambiado y cuáles pueden conservar sus preguntas sin revisión.

Para registrar una nueva versión deberán facilitarse los siguientes datos:

- **Tema**: denominación exacta del tema previamente registrado al que corresponde la nueva versión.
- **Nombre**: identificador exacto de la nueva versión. En las normas legales se utilizará la fecha de publicación oficial correspondiente, expresada en formato `DD/MM/AAAA`. La denominación no podrá coincidir con otra versión del mismo tema.
- **Categorías a retirar** (opcional): lista de denominaciones exactas de las categorías que dejan de estar vigentes en la nueva versión, separadas por puntos y coma. Estas categorías serán archivadas, no eliminadas, para conservar su historial y las relaciones existentes.
- **Categorías a añadir** (opcional): lista de denominaciones exactas de las nuevas categorías que deben incorporarse al tema, separadas por puntos y coma.
- **Categorías a modificar** (opcional): lista de cambios de denominación de categorías existentes. Cada cambio se expresará mediante la denominación anterior y la nueva, separadas por una barra inclinada (`/`). Los diferentes cambios se separarán mediante puntos y coma. Por ejemplo: `Varios / Miscelánea; Artículo 3 / Artículo 3 bis`.
- **Categorías afectadas** (opcional): lista de denominaciones exactas de las categorías cuyas preguntas deben revisarse debido a los cambios introducidos en la nueva versión, separadas por puntos y coma.

Si no existen categorías que añadir, retirar, modificar o revisar, los campos correspondientes podrán dejarse vacíos.

#### Tratamiento de las preguntas existentes

Al registrar una nueva versión se aplicarán las siguientes reglas:

1. **Preguntas de categorías no afectadas**: la nueva versión se añadirá a las preguntas existentes vinculadas al tema, siempre que no pertenezcan a ninguna de las categorías identificadas como afectadas. Estas preguntas conservarán sus versiones anteriores y su estado actual.
2. **Preguntas de categorías afectadas**: las preguntas existentes se clonarán para generar nuevas preguntas vinculadas a la nueva versión. Las copias se crearán en estado **borrador**, para que las personas responsables puedan revisarlas y adaptarlas al nuevo contenido.
3. **Conservación del historial**: las preguntas originales conservarán su vinculación con las versiones anteriores, permitiendo mantener la trazabilidad de los contenidos y de las preguntas utilizadas.
4. **Categorías retiradas**: las categorías que dejen de estar vigentes serán archivadas, sin eliminar sus registros ni las relaciones históricas con las preguntas.

**Ejemplo**

Supongamos que se registra una nueva versión de una norma en la que se modifican los artículos 3 y 5, se incorpora un artículo 5 bis y se deroga el artículo 8.

Los datos correspondientes serían:

- **Categorías a retirar**: `Artículo 8`
- **Categorías a añadir**: `Artículo 5 bis`
- **Categorías a modificar**: vacío.
- **Categorías afectadas**: `Artículo 3; Artículo 5; Artículo 8`

Las preguntas de los artículos 3, 5 y 8 serán clonadas y sus copias quedarán en borrador para revisión. Las preguntas de los restantes artículos recibirán directamente la nueva versión.

La nueva categoría `Artículo 5 bis` quedará disponible para incorporar las preguntas que correspondan.

**Importante:** las categorías afectadas deben identificarse expresamente, aunque ya aparezcan en las listas de categorías a retirar o modificar. Estas listas tienen finalidades diferentes: unas describen cambios en la estructura del tema y la otra determina qué preguntas deben revisarse.

### Vinculación a formación

La vinculación a formación determina qué temas, versiones y categorías de preguntas corresponden a cada **módulo formativo**. Estas relaciones se almacenan en el módulo, no en las unidades de competencia ni en los grupos formativos.

Cuando una unidad se vincula con un módulo, el programa al que pertenece utiliza las vinculaciones de dicho módulo. En consecuencia, si varias unidades comparten el mismo módulo, comparten también sus temas, versiones y categorías asociados.

**Importante:** antes de actualizar estas vinculaciones deberá comprobarse qué unidades y programas utilizan el módulo. Si una convocatoria cerrada debe conservar intactos sus contenidos y resultados, no se modificarán las vinculaciones de su módulo compartido sin evaluar el impacto sobre esa convocatoria.

#### Por cada módulo

Cada módulo formativo podrá tener **cero, una o varias vinculaciones** con temas, versiones y categorías.

Para establecerlas deberá identificarse el módulo correspondiente:

- **Módulo formativo**: código exacto del módulo registrado en Odoo. Si es nuevo, se podrá comunicar esta información junto con sus datos de alta y los de la primera unidad que lo utilizará.

A continuación, se facilitará una tabla con una fila por cada combinación de tema y versión que deba vincularse al módulo:

| Tema | Versión | Categorías |
|---|---|---|
| | | |

Cada columna se cumplimentará conforme a los siguientes criterios:

- **Tema**: nombre completo y exacto del tema registrado en Odoo. Deberá existir previamente.
- **Versión**: nombre exacto de la versión registrada en Odoo. Deberá existir previamente y pertenecer al tema indicado.
- **Categorías**: nombres exactos de las categorías correspondientes al tema, separados por puntos y coma. También se admitirán rangos de artículos expresados mediante dos números separados por un guion (`-`).

**Ejemplo de vinculación**

Módulo formativo: `MFOPMAPC1L2025PCT01`

| Tema | Versión | Categorías |
|---|---|---|
| Constitución Española de 1978 | 29/12/1978 | Artículo 1; Artículo 2; Artículo 3 |
| Ley de ejemplo | 15/06/2025 | 1-5; Artículo 8; Disposición final primera |

En el ejemplo, el rango `1-5` incluye todos los artículos cuya numeración principal esté comprendida entre 1 y 5, ambos inclusive, también las numeraciones especiales, como `5 bis`, si existen.

**Criterios para la vinculación**

- Los temas, las versiones y las categorías deberán estar registrados antes de establecer las vinculaciones.
- Las categorías deberán pertenecer al tema indicado y estar disponibles en la versión seleccionada.
- **Rangos de artículos**: los rangos incluirán todos los artículos comprendidos entre los números indicados, ambos extremos incluidos, así como los que tengan numeraciones especiales, como `bis`, `ter` o `quater`, cuando su numeración principal esté dentro del intervalo. Por ejemplo, `5-6` incluirá los artículos `5`, `5 bis`, `5 ter` y `6`, siempre que existan en el tema correspondiente.
- Cuando deban incluirse categorías no consecutivas, estas se enumerarán individualmente o se combinarán rangos y nombres exactos.
- Cuando el módulo no deba tener preguntas vinculadas, se indicará expresamente **Sin vinculaciones**.
- Cuando se comunique una actualización, deberá especificarse si la información sustituye por completo a las vinculaciones existentes o si únicamente se pretende añadir o retirar algunas de ellas.

La versión vinculada al módulo deberá ser adecuada para **todos los programas que lo utilicen**. Si distintas convocatorias requieren versiones o selecciones de categorías diferentes, deberán utilizarse módulos diferenciados o una solución que preserve expresamente las vinculaciones históricas.

## Comunicación y actualización de datos

Los protocolos anteriores se aplican tanto a las altas iniciales como a las modificaciones posteriores.

Cuando la información sea comunicada al personal técnico para su incorporación, deberá organizarse siguiendo los apartados de este documento y respetando los nombres de los campos y los formatos establecidos.

Para evitar interpretaciones ambiguas, cada comunicación deberá indicar si se trata de:

- **Alta**: creación de un nuevo registro que todavía no existe.
- **Modificación**: actualización de determinados datos de un registro existente, identificado mediante su código o denominación exacta.
- **Sustitución de vinculaciones**: reemplazo completo de las vinculaciones actuales de un módulo por las facilitadas.
- **Ampliación de vinculaciones**: incorporación de nuevas vinculaciones sin alterar las existentes.
- **Retirada de vinculaciones**: eliminación de determinadas relaciones entre un módulo y los temas, versiones o categorías, sin eliminar los registros originales.

Los datos obligatorios deberán estar completos antes de proceder al alta. Cuando se solicite una modificación, bastará con identificar el registro y proporcionar los campos que deban cambiar, salvo que la operación requiera información adicional.

En todos los casos, las denominaciones y los códigos deberán respetar los valores registrados en Odoo, evitando abreviaturas improvisadas, referencias ambiguas o interpretaciones que puedan dar lugar a errores.

El objetivo es que cualquier solicitud pueda ejecutarse de manera inequívoca, sin necesidad de deducir valores que no hayan sido facilitados expresamente.

Tienes razón. El protocolo de atención debe estar dirigido a las personas que atienden al alumnado por teléfono, correo electrónico, WhatsApp u otros canales, para que puedan orientarles, realizar las comprobaciones mediante preguntas y, cuando corresponda, trasladar una incidencia técnica suficientemente documentada. No presupone que tengan acceso al dispositivo del alumno.

También es importante distinguir cuatro operaciones: matricular, inscribir, dar de alta y dar de baja. He reorganizado la introducción para dejar clara su independencia y he corregido las condiciones de vigencia conforme al intervalo semiabierto `[inicio, fin)`.

## Plataforma de test

La plataforma de test, accesible desde [www.testsoposiciones.es](https://www.testsoposiciones.es), es una aplicación independiente de Odoo, aunque ambas comparten información relacionada con la formación, los contenidos y el alumnado.

Desde Odoo pueden administrarse los contenidos formativos que estarán disponibles en la plataforma de test, la publicación de los grupos y las inscripciones del alumnado.

Es importante distinguir las siguientes operaciones:

- **Matricular**: registrar al alumno en el centro de formación. La matrícula es una operación administrativa que no implica necesariamente el acceso a la plataforma de test ni la inscripción en un grupo formativo.
- **Inscribir**: vincular al alumno con un grupo formativo determinado. Una persona puede estar inscrita en varios grupos, y cada inscripción tiene sus propias fechas de vigencia. La operación inversa es **desuscribir**.
- **Dar de alta**: crear una cuenta de usuario para el alumno en la plataforma de test, permitiéndole autenticarse en ella. Esta operación es independiente de sus inscripciones en los grupos formativos.
- **Dar de baja**: retirar al alumno el acceso a la plataforma de test. No implica necesariamente cancelar su matrícula ni las inscripciones que tenga registradas en Odoo.

Una vez iniciada la sesión, el alumnado podrá acceder a los contenidos de los grupos formativos en los que tenga una inscripción vigente, siempre que estos se encuentren activos y publicados. Por tanto, **una persona puede disponer de una cuenta de usuario en la plataforma sin tener acceso a ningún contenido ni poder realizar test**, si no tiene inscripciones que le otorguen dicho acceso.

A efectos de vigencia, tanto los grupos formativos como las inscripciones utilizan intervalos de fecha y hora **semiabiertos**, expresados como `[inicio, fin)`. Esto significa que el instante inicial está incluido y el final excluido. Un grupo o inscripción estará vigente cuando la fecha y hora actuales sean iguales o posteriores a su inicio y anteriores a su finalización. Si no existe fecha de finalización, no se establece un límite temporal superior.

### Publicar grupos

La publicación de un grupo formativo determina si sus contenidos estarán disponibles en la plataforma de test para el alumnado que tenga una inscripción vigente en él.

Para publicar un grupo o modificar sus condiciones de publicación deberán facilitarse los siguientes datos:

- **Grupo**: código o nombre completo del grupo formativo, tal y como aparece registrado en Odoo.
- **Publicar**: indicar **Sí** o **No** según se desee que el grupo esté publicado en la plataforma de test.
- **Alta automática**: indicar **Sí** o **No** según se desee que las nuevas inscripciones en el grupo conlleven automáticamente el alta del alumnado en la plataforma de test, cuando todavía no disponga de una cuenta.

**Importante:** publicar un grupo o activar el alta automática no implica dar de alta retroactivamente al alumnado previamente inscrito. Este procedimiento deberá realizarse por separado, conforme al apartado siguiente.

### Acceso del alumnado

El acceso a la plataforma de test se gestiona independientemente de las inscripciones en los grupos formativos. Las siguientes operaciones afectan a la cuenta de usuario del alumnado, no directamente a sus matrículas o inscripciones.

#### Alta

El alta permite crear una cuenta de usuario para el alumnado que todavía no dispone de ella.

Para solicitarla deberán facilitarse los siguientes datos:

- **Alumno**: NIF/NIE o dirección de correo electrónico de la persona que debe darse de alta.
- **Grupo**: código o nombre completo del grupo formativo en el que se encuentra inscrita.

Antes de tramitar el alta deberá comprobarse que:

1. La persona no dispone todavía de una cuenta de usuario en la plataforma de test.
2. Existe una inscripción en un grupo formativo.
3. El grupo está publicado en la plataforma de test.
4. El grupo está activo: no está archivado y su intervalo de vigencia incluye el instante actual.
5. La inscripción también está vigente, conforme a su intervalo de fechas y horas.

Si la persona ya dispone de una cuenta de usuario, no será necesario darla de alta nuevamente. En ese caso, si no puede acceder a los contenidos, deberán revisarse las condiciones de sus inscripciones.

#### Baja

La baja permite retirar a una persona el acceso a su cuenta de usuario en la plataforma de test.

Antes de solicitarla deberá comprobarse que la persona ya dispone de una cuenta de usuario.

Para tramitarla deberán facilitarse los siguientes datos:

- **Alumno**: NIF/NIE o dirección de correo electrónico de la persona afectada.

**Importante:** no es posible retirar individualmente el acceso de una persona a un grupo formativo publicado mientras mantenga una inscripción vigente que le otorgue dicho acceso. Para impedir el acceso a los contenidos de un grupo concreto deberá gestionarse la desuscripción correspondiente en Odoo.

La baja en la plataforma de test y la desuscripción de un grupo son operaciones diferentes.

#### Restablecimiento de contraseña

El restablecimiento de contraseña permite recuperar el acceso a una cuenta de usuario existente.

Antes de solicitarlo deberá comprobarse que la persona dispone de una cuenta de usuario en la plataforma de test.

Deberá facilitarse:

- **Alumno**: NIF/NIE o dirección de correo electrónico de la persona afectada.

Es aconsejable confirmar con el alumno que la dirección de correo electrónico de contacto registrada en Odoo es correcta y continúa siendo accesible para él.

### Protocolo de atención al alumnado

Antes de trasladar una incidencia técnica, la persona que atienda al alumnado, por teléfono, correo electrónico, WhatsApp o cualquier otro canal, deberá realizar las comprobaciones siguientes mediante las preguntas e indicaciones que correspondan.

El objetivo es descartar problemas de acceso, inscripción, conexión o dispositivo que puedan resolverse sin intervención técnica.

#### Comprobaciones previas

1. **Conexión a Internet**
   - Preguntar si puede acceder normalmente a otras páginas web.
   - En caso de duda, sugerir que pruebe otra red o utilice datos móviles.
2. **Dirección correcta**
   - Confirmar que accede a [https://www.testsoposiciones.es](https://www.testsoposiciones.es).
   - Una dirección incorrecta puede provocar errores de página no encontrada, como el código `404`.
3. **Acceso desde la página principal**
   - Indicar que entre desde la página principal, inicie sesión y navegue hasta el recurso.
   - Evitar enlaces antiguos o guardados en favoritos, que pueden haber caducado y provocar errores como el `419`.
4. **Inicio de sesión**
   - Preguntar si ha iniciado sesión correctamente.
   - Recordar que debe autenticarse en [https://www.testsoposiciones.es/login](https://www.testsoposiciones.es/login) para crear y realizar test.
5. **Credenciales correctas**
   - Si aparece «Estas credenciales no coinciden con nuestros registros», preguntar si ha comprobado la contraseña, las mayúsculas, los espacios y el correo electrónico utilizado.
   - Recordar que el correo de acceso puede haberse modificado desde la propia plataforma y no coincidir con el registrado inicialmente en la matrícula.
   - Comprobar también si la persona dispone de una cuenta activa y cumple las condiciones de acceso.
6. **Inscripción vigente**
   - Comprobar en Odoo que la persona tiene una inscripción vigente en el grupo correspondiente.
   - Confirmar que el grupo está publicado, no está archivado y se encuentra dentro de su intervalo de vigencia.
7. **Navegador**
   - Preguntar qué navegador utiliza y si está actualizado.
   - Sugerir que pruebe en modo incógnito o con otro navegador, como Chrome, Firefox, Edge o Safari.
8. **Caché, cookies y extensiones**
   - Si la plataforma no carga correctamente o presenta comportamientos anómalos, sugerir que borre la caché y las cookies del sitio.
   - Indicar que compruebe las preferencias de cookies y si alguna extensión del navegador está interfiriendo.
9. **Bloqueos o interrupciones de red**
   - Preguntar si utiliza una VPN o una red corporativa.
   - Sugerir que pruebe otra conexión si existen sospechas de bloqueos o microcortes.

#### Comunicación de incidencias

Si el problema persiste después de las comprobaciones anteriores, podrá trasladarse al personal técnico encargado de la plataforma.

**Toda incidencia deberá incluir, como mínimo, dos datos obligatorios:**

- **Alumno**: NIF/NIE o dirección de correo electrónico de la persona afectada. No serán suficientes el nombre, el grupo ni otras referencias que no permitan identificarla inequívocamente.
- **Descripción de la incidencia**: explicación detallada de qué sucede, qué intentaba hacer la persona, qué resultado obtuvo y, si existe, el mensaje o código de error.

Además, se recomienda aportar, siempre que sea posible:

- **Grupo**: código o nombre completo del grupo formativo y fecha de inicio de la inscripción.
- **Fecha y hora**: momento en que se produjo el problema.
- **Mensaje de error**: texto y código exactos, si existen.
- **Captura de pantalla**: imagen facilitada por la persona afectada que permita identificar el problema.
- **Dispositivo y navegador**: tipo de dispositivo y navegador utilizados.
- **Comprobaciones realizadas**: indicaciones que se han facilitado al alumno y resultado de las pruebas.

**Importante:** las solicitudes que no incluyan los dos datos mínimos obligatorios no serán tramitadas hasta que se aporte la información necesaria.

La intervención del personal técnico se centrará principalmente en las incidencias de funcionamiento de la plataforma. Las dudas de uso, cuestiones organizativas, académicas o de tutoría deberán resolverse por los cauces correspondientes.

He mantenido los nombres de los campos y los valores admitidos en las dos tablas originales, adaptándolos al estilo de los protocolos anteriores. En particular, he diferenciado los datos de identificación, el acceso a empresas y los permisos de Odoo, así como los datos generales y los criterios de puntuación por bloque de las calculadoras.

## Otros

Este apartado recoge los protocolos correspondientes a funcionalidades complementarias de Odoo que no forman parte directamente de la estructura del catálogo de formación ni de la gestión de los grupos formativos, pero que requieren criterios homogéneos para su configuración y mantenimiento.

### Usuarios de Odoo

Las cuentas de usuario permiten acceder a Odoo y utilizar las distintas aplicaciones conforme a los permisos asignados. Cada cuenta está asociada a una persona y puede disponer de acceso a una o varias empresas, con diferentes niveles de autorización según la aplicación.

Para crear una cuenta de usuario es necesario contar con sus datos de identificación y contacto, las empresas a las que podrá acceder y los permisos que le correspondan. Esta información determina tanto el acceso inicial a Odoo como las operaciones que podrá realizar.

#### Datos de la cuenta

Los datos generales permiten identificar a la persona usuaria y establecer sus condiciones básicas de acceso a Odoo.

- **Nombre**: nombre y apellidos completos de la persona a la que pertenecerá la cuenta.
- **NIF/NIE/ID**: identificador oficial de la persona. Se utilizará uno de los siguientes formatos:
  - Para documentos españoles, NIF o NIE completo, sin espacios ni separadores.
  - Para documentos extranjeros, código de país de dos letras conforme a la norma [ISO 3166-1 alfa-2](https://www.iso.org/iso-3166-country-codes.html), seguido del número de identificación extranjero, sin espacios ni separadores. Por ejemplo: `PT501234568`.
- **Email**: dirección de correo electrónico de la persona usuaria.
- **Teléfono**: número de teléfono corporativo de contacto.
- **Acción inicial**: pantalla que se mostrará al acceder a Odoo. Se admiten exclusivamente los valores `Menú de tests` y `Menú de academia`.

#### Acceso a empresas

Odoo permite que una misma cuenta de usuario tenga acceso a varias empresas. Para cada una deberá establecerse si la persona está autorizada a trabajar con sus datos.

Las empresas disponibles y sus posibles valores de acceso son los siguientes:

| Empresa                               | Valores admitidos |
| ------------------------------------- | ----------------- |
| ACADEMIA POSTAL 3 VIGO SL             | Sí / No           |
| BOOTCAMP FORMACION Y CONSULTORIA, S.L | Sí / No           |
| CLICTIC, S.L.                         | Sí / No           |
| EDUCATIC GAP PUE SL                   | Sí / No           |
| G12 GRUPO EMPRESARIAL DE SERVICIOS SL | Sí / No           |
| MOBA SKILL TRAINING SL                | Sí / No           |

Además de establecer el acceso a cada empresa, deberá identificarse la que se utilizará de forma predeterminada:

- **Empresa predeterminada**: denominación exacta de una de las empresas para las que se haya establecido **Sí** en el acceso. Será la empresa seleccionada inicialmente cuando la persona acceda a Odoo.

La cuenta deberá tener acceso al menos a una empresa. No será válido establecer como predeterminada una empresa para la que se haya indicado **No**.

#### Permisos

Los permisos determinan las operaciones que una persona podrá realizar en cada aplicación de Odoo. Cada aplicación dispone de sus propios niveles de autorización, que deberán seleccionarse según las funciones que vaya a desempeñar la persona usuaria.

Los valores admitidos para cada aplicación son los siguientes:

- **Academia**: seleccionar uno de los valores `Consultor`, `Docente`, `Técnico` o `Responsable`.
- **Titularidad**: seleccionar uno de los valores `Consultor`, `Apoderado` o `Administrador`.
- **Instalaciones**: seleccionar uno de los valores `Consultor`, `Solicitante`, `Monitor` o `Administrador`.
- **Calculadoras**: seleccionar uno de los valores `Consultor` o `Administrador`.

Cada permiso deberá coincidir exactamente con una de las opciones disponibles para su aplicación. No deberán utilizarse denominaciones alternativas ni asumir que un mismo nombre de permiso implica necesariamente las mismas facultades en aplicaciones diferentes.

**Combinaciones habituales**

Como referencia, las siguientes combinaciones corresponden a dos perfiles de utilización frecuentes. No constituyen las únicas combinaciones posibles, ya que los permisos deberán ajustarse a las responsabilidades efectivas de cada persona.

| Perfil   | Academia | Titularidad | Instalaciones | Calculadoras |
| -------- | -------- | ----------- | ------------- | ------------ |
| Docentes | Docente  | Consultor   | Solicitante   | Consultor    |
| Técnicos | Técnico  | Apoderado   | Solicitante   | Consultor    |

#### Modificación de usuarios existentes

Cuando sea necesario modificar una cuenta existente, deberá identificarse mediante su NIF/NIE/ID o dirección de correo electrónico y especificarse qué datos deben actualizarse.

Las modificaciones de acceso a empresas o permisos deberán identificar expresamente las empresas o aplicaciones afectadas y los nuevos valores que deben establecerse.

No será necesario repetir los datos que deban permanecer sin cambios.

### Calculadoras de notas

Las calculadoras de notas permiten determinar la puntuación obtenida en las pruebas de los procesos selectivos a partir de las respuestas de las personas participantes y de los criterios de corrección establecidos para cada ejercicio.

Una calculadora puede estar formada por uno o varios bloques, cada uno con sus propias reglas de puntuación, número de preguntas y condiciones de superación.

Para configurarla correctamente es necesario conocer las características generales de la prueba y las reglas de evaluación de todos sus bloques. Estos valores deberán corresponderse con los criterios oficiales aplicables al proceso selectivo.

#### Datos generales

Los datos generales identifican la calculadora, establecen el período durante el que estará disponible y determinan la información que se mostrará a las personas participantes.

- **Nombre**: denominación completa de la prueba o del proceso selectivo, tal y como aparecerá a las personas participantes.
- **Fecha de publicación**: fecha y hora a partir de las cuales podrá utilizarse la calculadora, expresadas en formato `DD/MM/AAAA HH:MM`, utilizando el sistema de 24 horas.
- **Fecha de cierre**: fecha y hora hasta las cuales podrá utilizarse la calculadora, expresadas en formato `DD/MM/AAAA HH:MM`. Deberá ser posterior a la fecha de publicación.
- **Responsable**: nombre completo o dirección de correo electrónico de la persona responsable de la calculadora. Su nombre y dirección de correo electrónico figurarán en las comunicaciones enviadas a las personas participantes, por lo que deberá ser posible identificarla inequívocamente.
- **Descripción**: texto completo que se mostrará a las personas participantes cuando accedan a la calculadora. Deberá permitir identificar la prueba y comprender las condiciones generales de evaluación que resulten relevantes.

#### Bloques o ejercicios

Cada bloque representa una parte de la prueba con criterios de puntuación propios. Deberán definirse tantos bloques como sean necesarios para reproducir su estructura de evaluación.

Para cada bloque o ejercicio deberán establecerse los siguientes datos:

- **Nombre**: denominación del bloque o ejercicio, tal y como se identificará en la calculadora.
- **Bien**: puntuación directa correspondiente a cada respuesta correcta. Se expresará mediante un número, admitiendo valores decimales.
- **Mal**: puntuación directa correspondiente a cada respuesta incorrecta. Se expresará mediante un número, admitiendo valores negativos cuando las respuestas incorrectas estén penalizadas.
- **Blanco**: puntuación directa correspondiente a cada pregunta no contestada. Se expresará mediante un número, habitualmente `0`.
- **N.º preguntas**: número entero positivo de preguntas que componen el bloque.
- **PD mín.**: puntuación directa mínima necesaria para superar el bloque, expresada mediante un número. La puntuación directa corresponde al resultado de aplicar los valores establecidos en **Bien**, **Mal** y **Blanco** a las respuestas.
- **PT máx.**: puntuación transformada máxima que puede obtenerse en el bloque, expresada mediante un número. Permite establecer la puntuación máxima de la escala transformada correspondiente al ejercicio.
- **Req.**: indicar **Sí** cuando sea imprescindible superar el bloque para aprobar la prueba completa, o **No** cuando su superación individual no constituya un requisito obligatorio.
- **Media**: indicar **Sí** cuando la puntuación del bloque deba tenerse en cuenta en el cálculo de la nota media final de la prueba, o **No** cuando no deba incluirse en dicho cálculo.

Los valores numéricos podrán contener decimales cuando corresponda, utilizando coma como separador decimal.

**Tabla de bloques**

Para facilitar la configuración de una calculadora con varios ejercicios, la información podrá organizarse en una tabla con una fila por cada bloque:

| Nombre | Bien | Mal  | Blanco | N.º preguntas | PD mín. | PT máx. | Req. | Media |
| ------ | ---- | ---- | ------ | ------------- | ------- | ------- | ---- | ----- |
| <br>   | <br> | <br> | <br>   | <br>          | <br>    | <br>    | <br> | <br>  |
| <br>   | <br> | <br> | <br>   | <br>          | <br>    | <br>    | <br> | <br>  |

#### Criterios de configuración

La definición de los bloques deberá reproducir las condiciones de evaluación de la prueba, diferenciando la puntuación obtenida, los requisitos de superación y la participación de cada ejercicio en la calificación final.

Se tendrán en cuenta los siguientes criterios:

- Los valores **Bien**, **Mal** y **Blanco** determinarán la puntuación directa correspondiente a las respuestas de cada bloque.
- La **PD mín.** establecerá el umbral de puntuación directa necesario para considerar superado el bloque.
- La **PT máx.** identificará la puntuación máxima de la escala transformada de dicho bloque.
- Un bloque con **Req. = Sí** deberá superarse obligatoriamente para aprobar la prueba, con independencia de que su puntuación participe o no en la media final.
- Un bloque con **Media = Sí** participará en el cálculo de la nota media final, con independencia de que su superación individual sea obligatoria o no.
- Los valores **Req.** y **Media** son independientes y deberán establecerse expresamente para cada bloque.

Cuando se trate de una prueba con varios ejercicios, deberán quedar definidas las reglas correspondientes a todos ellos antes de publicar la calculadora.

Hay un detalle de las tablas originales que he preferido no interpretar por mi cuenta: los permisos de Odoo solo enumeran los niveles disponibles, pero no indican cómo expresar que una persona no debe tener acceso a una aplicación determinada. En el protocolo he conservado los valores documentados, sin introducir una opción adicional como «Sin acceso» que no aparece en la tabla.

Asimismo, para las calculadoras he respetado las definiciones de PD mín., PT máx., Req. y Media, sin incorporar fórmulas de transformación o de cálculo de la media que no están especificadas en el material original.