# Cuadro de Búsqueda

El cuadro de búsqueda de Odoo permite filtrar, agrupar y buscar entre los registros de un modelo de manera flexible y eficiente. Está disponible en la mayoría de [vistas](common-views) ([kanban](common-views#kanban), [lista](common-views#lista), [pivot](common-views#pivot), etc.), y su uso adecuado mejora significativamente la experiencia de usuario.

## Búsqueda por texto libre

El campo principal del cuadro de búsqueda permite realizar búsquedas rápidas introduciendo texto. Odoo buscará coincidencias **parciales** en los campos configurados como relevantes para la búsqueda, como nombres, códigos u otros identificadores, según el modelo en uso.

A medida que se escribe en el cuadro de búsqueda, Odoo sugiere automáticamente una lista de campos sobre los que se puede efectuar la misma. Al seleccionar uno de ellos (por ejemplo, haciendo clic), el sistema filtrará los registros comparando el texto introducido con los valores del campo elegido en todos los registros disponibles.

![Búsqueda por texto libre](images/common-search-libre-text.png)

> **NOTA**: Es importante tener en cuenta que este tipo de búsqueda es siempre **parcial**: **no se requiere una coincidencia exacta**. Basta con que el texto introducido coincida con una parte del contenido del campo para que el registro sea incluido en los resultados.

## Filtros prestablecidos

Los filtros permiten restringir la visualización a los registros que cumplen ciertas condiciones. Una vista de Odoo puede incluir filtros predeterminados y siempre permite crear filtros personalizados.

![Búsqueda empleando filtros](images/common-search-filters.png)

Los filtros pueden combinarse entre sí, lo que permite afinar la búsqueda para adaptarla a necesidades específicas. Estas combinaciones también pueden guardarse como favoritas para un acceso rápido.

### Combinación de filtros (lógica AND)

Cuando se seleccionan varios filtros en el cuadro de búsqueda, Odoo aplica por defecto una lógica **AND** (*y lógica*): los registros que se mostrarán deben cumplir **todas** las condiciones seleccionadas.

![Lógica AND](images/common-search-and-combined-filters.png)

Por ejemplo, en la imagen anterior se han activado los filtros **"Individuos"** y **"Es estudiante"**. Esto significa que Odoo mostrará únicamente los registros que cumplan ambas condiciones simultáneamente:

### Grupos de filtros (lógica OR)

Los filtros también pueden estar organizados en **grupos**, separados visualmente por líneas en el menú desplegable. Cuando se selecciona más de un filtro dentro de un mismo grupo, se aplica una lógica **OR** (*o lógica*): se mostrarán los registros que cumplan **al menos una** de las condiciones del grupo.

Por ejemplo, si dentro del grupo "Estado" se seleccionan "Abierto" y "En Progreso", el resultado incluirá todos los registros que estén en estado **Abierto o En Progreso**.

![Lógica OR](images/common-search-or-combined-filters.png)

Por ejemplo, en la imagen anterior se han activado los filtros **"Clientes"** y **"Proveedores"** y ambos pertenecen al mismo grupo, es decir, están situados entre las mismas líneas transversales del menú. Esto significa que Odoo mostrará tanto los registros que cumplan una condición como los que cumplan la otra.


### Combinaciones mixtas

Es posible combinar filtros de distintos grupos. En ese caso, se aplica una lógica combinada: condiciones **AND** entre grupos y **OR** dentro de un mismo grupo.

Por ejemplo:
- Grupo A: "Estado = Abierto **o** En Progreso"
- Grupo B: "Responsable = Yo"

La condición aplicada será:

```(Estado = Abierto o Estado = En Progreso) y Responsable = Yo```

Esto permite búsquedas muy precisas sin necesidad de conocimientos técnicos por parte del usuario.


## Búsquedas avanzadas

Odoo permite realizar búsquedas avanzadas mediante operadores y condiciones específicas. Esta funcionalidad resulta especialmente útil cuando es necesario localizar registros que no pueden obtenerse mediante filtros simples o predefinidos.

Entre las opciones disponibles, se incluyen:

- Buscar por campos que no están visibles en la vista principal.
- Utilizar operadores como *contiene*, *no contiene*, *es igual a*, *es diferente de*, *está vacío*, *no está vacío*, entre otros.
- Combinar condiciones con lógica **AND** o **OR**, según sea necesario.

Estas búsquedas se construyen desde el menú de filtros avanzados, accediendo a la opción **Añadir filtro personalizado**, o bien a través del constructor de filtros interactivo.

![Filtro personalizado](images/common-search-custom-filter.png)

En el ejemplo anterior, se está creando un filtro personalizado para localizar registros cuya **Ciudad** sea igual a **Vigo** o igual a **Pontevedra**. Se han definido dos condiciones utilizando el mismo campo y operador, y se ha activado la lógica **OR** (mostrada mediante el selector circular a la izquierda).

Una vez definidas las condiciones, es posible aplicar el filtro directamente o seguir añadiendo más criterios mediante el botón **Agregar condición**. Esta flexibilidad permite construir búsquedas complejas sin necesidad de escribir código o utilizar expresiones avanzadas.


## Agrupaciones

La opción de *Agrupar por* permite organizar los registros en categorías desplegables según el valor de un campo. Es especialmente útil en vistas Kanban y Lista. Por ejemplo, se puede agrupar por estado, por responsable o por fecha.

![Agrupar por](images/common-search-group-by.png)

Además de los grupos predeterminados, es posible agrupar por cualquier campo disponible.

## Favoritos

El menú de favoritos permite guardar búsquedas personalizadas, incluyendo filtros y agrupaciones. Esto es muy útil para usuarios que trabajan habitualmente con un mismo conjunto de datos. También se pueden configurar como vistas por defecto.

![Guardar búsqueda en favoritos](images/common-search-add-favourite.png)

En el ejemplo anterior, se ha creado una búsqueda combinando un grupo de ciudades gallegas mediante condiciones **OR** (como Ferrol, Lugo, A Coruña, Ourense, Pontevedra y Vigo) junto con el filtro "Es estudiante". Esta combinación permite visualizar únicamente a estudiantes procedentes de ciudades gallegas.

Para guardar la búsqueda actual, se ha accedido al menú **Favoritos** y se ha introducido el nombre **"Estudiantes ciudades gallegas"**. Al guardar, es posible:

- Marcar la opción **Usar por defecto**, para que se aplique automáticamente cada vez que se acceda a esa vista.
- Marcar la opción **Compartir con todos los usuarios**, lo que la hace visible y accesible a toda la organización.

Las búsquedas guardadas quedan disponibles en el mismo menú para ser reutilizadas con un solo clic.

![Usar filtro guardado en favoritos](images/common-search-apply-favourite.png)

