# Asistente para Importar un conjunto de preguntas

El asistente de importación está diseñado para facilitar la carga de conjuntos de preguntas que comparten características comunes, como tipo, dificultad, clasificación temática o autoría. Es especialmente útil cuando se trabaja con bloques homogéneos de contenido, preparados previamente en formato estructurado.

Este asistente se compone de **dos pasos** consecutivos:

---

## Paso 1

En el primer paso se definen los atributos generales que se aplicarán al conjunto de preguntas que van a importarse. También se ofrece la opción de subir archivos que serán utilizados como adjuntos en las preguntas.

![Paso 1](images/academy-tests-wizard-import-questions-step-1.png)

### Atributos

- **Tipo:** define la naturaleza de las preguntas (teóricas, prácticas...).
- **Dificultad:** establece el nivel (bajo, medio, alto).
- **Tema:** asigna el tema principal al que pertenecerán las preguntas.
- **Versiones:** vincula las preguntas a una versión normativa o documental concreta.
- **Categorías:** permite indicar una o varias categorías específicas dentro del tema.
- **Autocategorizar:** si está activado, intentará aplicar categorías automáticamente a partir del contenido de las preguntas.
- **Verificación posterior:** marca las preguntas como pendientes de revisión después de su importación.
- **Etiquetas:** permite aplicar palabras clave para facilitar búsquedas posteriores.
- **Interdependientes:** señala que las preguntas guardan relación entre sí y no deben separarse al generar cuestionarios.
- **Test:** permite vincular directamente las preguntas a un test existente.
- **Titular:** persona que asume la responsabilidad sobre las preguntas importadas.
- **Autoría:** casilla para indicar si las preguntas han sido creadas por el titular.
- **Adjuntos importados:** zona desde la que se pueden añadir ficheros que serán utilizados como recursos asociados.

> **NOTA:** Algunos atributos (como el cambio de titular o la publicación directa) pueden requerir permisos especiales.

---

## Paso 2

En esta segunda etapa se introduce el **contenido de las preguntas** en un campo de texto estructurado. Este contenido debe seguir un formato específico para que el sistema pueda interpretarlo correctamente.

![Paso 2](images/academy-tests-wizard-import-questions-step-2.png)

El formato admitido es similar al utilizado en la opción "Editar como texto". Se permite incluir:

- Comentarios (líneas que comienzan con `>`)
- Preámbulos (líneas antes del enunciado)
- Imágenes con la sintaxis `![Título](ID o nombre del archivo)`
- Enunciados numerados
- Alternativas (`a)`, `b)`, `c)`, etc.)
- Respuestas correctas marcadas con `x)`

### Ejemplo válido:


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

---

## Finalizar

Una vez completado este paso, debe pulsarse el botón **Proceso** en la parte superior izquierda del asistente para que genere automáticamente las preguntas aplicando los atributos definidos en el paso anterior.

![Proceso](images/academy-tests-wizard-import-questions-procced.png)
