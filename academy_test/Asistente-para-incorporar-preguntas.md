El asistente para rellenar aleatoriamente un test permite incorporar preguntas desde el banco de forma automatizada. Para ello, se pueden usar líneas de criterios previamente definidas en una plantilla o bien crear criterios de selección directamente en el momento, conocidos como criterios "al vuelo". Esta herramienta es especialmente útil para generar tests personalizados y variados, respetando los filtros y reglas establecidos.

---

## El diálogo

El diálogo de configuración está organizado en varias pestañas que permiten definir qué preguntas se añadirán al test, cómo se comportará, y cómo se vinculará a formaciones o usuarios. En la parte superior se encuentran los parámetros principales del proceso de relleno:

- **Test:**  
  Test que se desea rellenar automáticamente con preguntas seleccionadas desde el banco.

- **Sobrescribir:**  
  Determina si se deben eliminar elementos existentes antes de añadir nuevas preguntas. Las opciones disponibles son:
  - **Preguntas:** elimina únicamente las preguntas actuales del test antes de añadir las nuevas.
  - **Información del test:** reemplaza únicamente los atributos generales del test (tipo, escala, preámbulo...).
  - **Todas:** reemplaza tanto preguntas como propiedades del test.

- **Plantilla:**  
  Permite cargar automáticamente las líneas de criterios de una plantilla existente. Estas líneas definirán qué tipo de preguntas deben seleccionarse.

- **Shuffle:**  
  Si está activado, el orden de las preguntas seleccionadas será aleatorio, lo que proporciona variabilidad adicional al cuestionario generado.

### Criterios

Las líneas de criterios definen las condiciones que deben cumplir las preguntas que se incorporarán al test. Estas condiciones pueden basarse en aspectos como el tema, la versión, la dificultad, el tipo de pregunta, las etiquetas asociadas o incluso su autoría. El funcionamiento es idéntico al que se aplica en las plantillas: cada línea de criterios especifica un conjunto de filtros, y el sistema seleccionará aleatoriamente las preguntas que los cumplan.

![Criterios](images/test-fill-wizard-criteria.png)

Esto ofrece un control preciso y reutilizable sobre la composición del test. Además, se pueden combinar múltiples líneas de criterios para obtener una mayor diversidad de preguntas o cubrir varios subtemas.

Para saber más acerca de los [criterios](las-plantillas#criterios), vea la página correspondiente a [las plantillas](las-plantillas#criterios).

### Configuración del test

Una vez definidos los criterios, la pestaña **Configuración del test** permite establecer los principales parámetros del test que se generará. Estos valores se aplicarán directamente sobre el test destino, a menos que la opción de sobrescritura de información del test esté desactivada.

![Configuración del test](images/test-fill-wizard-test-setup.png)

- **Escala de corrección:**  
  Determina el sistema de puntuación que se utilizará en el test, indicando el valor de los aciertos, errores y preguntas en blanco.

- **Tipo de test:**  
  Indica la finalidad del test (por ejemplo, *común*, *simulacro*, *repaso*, etc.). Este campo es útil para clasificar y filtrar posteriormente los tests generados.

- **Tiempo por:**  
  Define si el tiempo máximo asignado al test se aplicará por test completo o por pregunta individual.

- **Tiempo:**  
  Establece la duración máxima permitida para completar el test, en el formato HH:MM.

- **Bloquear tiempo:**  
  Si está activado, impide que el alumno o alumna continúe respondiendo una vez agotado el tiempo.

- **Preámbulo:**  
  Texto introductorio que aparecerá al inicio del test. Suele incluir instrucciones generales sobre cómo responder.

- **Descripción:**  
  Campo informativo que puede utilizarse para detallar el propósito del test, su nivel o cualquier otra característica relevante.

### Opciones

Esta pestaña permite ajustar aspectos adicionales relacionados con la generación del test, especialmente en lo relativo a su integración con actividades formativas y su comportamiento en usos repetidos.

![Opciones](images/test-fill-wizard-setup.png)

- **Formación:**  
  Permite asociar el test generado a una acción formativa concreta (actividad, curso, módulo, etc.).  
  Esta vinculación puede influir en el nombre del test si se utiliza la variable `{training}` dentro del patrón de nombre. Además, proporciona contexto adicional al test, facilitando su seguimiento y evaluación.

- **Incremental:**  
  Al marcar esta opción, el sistema tendrá en cuenta los tests generados previamente con la misma plantilla o criterios, y evitará reutilizar preguntas que ya hayan sido empleadas.  
  Es especialmente útil cuando se construyen tests en varias fases, o se desea asegurar variedad en ejercicios sucesivos sin repeticiones.

- **Saltar errores:**  
  Si se activa, el asistente ignorará cualquier problema que impida seleccionar el número exacto de preguntas indicadas (por ejemplo, si no hay suficientes preguntas que cumplan los criterios).  
  En lugar de generar un error, completará el test con las preguntas disponibles o lo dejará incompleto si fuera necesario.

---

---

## Utilizar una plantilla existente

El asistente para rellenar aleatoriamente un test permite cargar directamente las **líneas de criterios** definidas previamente en una **plantilla**.  
Para ello, basta con seleccionar la plantilla deseada en el campo **Plantilla** situado en la parte superior del asistente.

Una vez seleccionada, todas las líneas de criterios de dicha plantilla se importarán al asistente, permitiendo generar el test conforme a las condiciones especificadas.  
Aunque estas líneas provengan de una plantilla, **pueden editarse, añadirse o eliminarse libremente en el asistente** sin que eso afecte a la plantilla original.  
Esto permite adaptar sobre la marcha los criterios sin alterar la configuración base que puede seguir siendo utilizada en el futuro.

---

---

## Definir los criterios sobre la marcha

En lugar de cargar una plantilla, también es posible **definir manualmente** los criterios directamente en el asistente.  
Para ello, haz clic en **Agregar línea** en la pestaña **Criterios** e introduce las condiciones deseadas para seleccionar preguntas del banco: temas, versiones, categorías, dificultad, responsables, etc.

Puedes añadir tantas líneas de criterios como necesites.  
Cada línea representa un conjunto de condiciones que se aplicará para seleccionar un grupo de preguntas de forma independiente.

Esta opción es ideal para casos puntuales en los que no se dispone de una plantilla predefinida o se necesita un test con requisitos muy específicos.

> Para saber más acerca de los [criterios](las-plantillas#criterios), consulta la sección correspondiente en la guía de [las plantillas](las-plantillas#criterios).
