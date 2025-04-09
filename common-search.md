# Cuadro de Búsqueda

El cuadro de búsqueda de Odoo permite filtrar, agrupar y buscar entre los registros de un modelo de manera flexible y eficiente. Está disponible en la mayoría de [vistas](common-views) ([kanban](common-views#kanban), [lista](common-views#lista), [pivot](common-views#pivot), etc.), y su uso adecuado mejora significativamente la experiencia de usuario.

## Búsqueda por texto libre

El campo principal del cuadro de búsqueda permite realizar búsquedas rápidas introduciendo texto. Odoo buscará coincidencias **parciales** en los campos configurados como relevantes para la búsqueda, como nombres, códigos u otros identificadores, según el modelo en uso.

A medida que se escribe en el cuadro de búsqueda, Odoo sugiere automáticamente una lista de campos sobre los que se puede efectuar la misma. Al seleccionar uno de ellos (por ejemplo, haciendo clic), el sistema filtrará los registros comparando el texto introducido con los valores del campo elegido en todos los registros disponibles.

![Búsqueda por texto libre](images/common-search-libre-text.png)

> **NOTA**: Es importante tener en cuenta que este tipo de búsqueda es siempre **parcial**: **no se requiere una coincidencia exacta**. Basta con que el texto introducido coincida con una parte del contenido del campo para que el registro sea incluido en los resultados.


Es decir, se mostrarán únicamente los contactos que estén marcados como individuos **y además** tengan activada la opción "Es estudiante".

### Grupos de filtros (lógica OR)

Los filtros también pueden estar organizados en **grupos**, separados visualmente por líneas en el menú desplegable. Cuando se seleccionan varios filtros dentro de un mismo grupo, se aplica una lógica **OR** (*o lógica*): se mostrarán los registros que cumplan **al menos una** de las condiciones del grupo.

Por ejemplo, si se marcan las opciones "Clientes" y "Proveedores" dentro del grupo de tipos de contacto, se obtendrán todos aquellos registros que sean **Clientes o Proveedores**.

### Combinaciones mixtas

Es posible combinar filtros de distintos grupos. En ese caso, se aplica una lógica combinada: condiciones **AND** entre grupos y **OR** dentro de un mismo grupo.

Esto permite construir búsquedas muy específicas y útiles, incluso sin necesidad de conocimientos técnicos.



## Agrupaciones

La opción de *Agrupar por* permite organizar los registros en categorías desplegables según el valor de un campo. Es especialmente útil en vistas Kanban y Lista. Por ejemplo, se puede agrupar por estado, por responsable o por fecha.

Además de los grupos predeterminados, los usuarios pueden agrupar por cualquier campo disponible.

## Favoritos

El menú de favoritos permite guardar búsquedas personalizadas, incluyendo filtros y agrupaciones. Esto es muy útil para usuarios que trabajan habitualmente con un mismo conjunto de datos. También se pueden configurar como vistas por defecto.

## Búsquedas avanzadas

Odoo permite realizar búsquedas avanzadas mediante operadores y condiciones específicas. Por ejemplo:

- Buscar por campos ocultos en la vista principal.
- Usar operadores como *contiene*, *no contiene*, *es igual a*, *es diferente de*, etc.
- Combinar condiciones con lógica AND/OR.

Estas búsquedas se construyen desde el menú de filtros avanzados o a través del constructor de búsquedas.


