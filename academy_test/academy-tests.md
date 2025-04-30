# Tests

Esta guía está pensada para ayudarte a comprender y gestionar todos los 
aspectos relacionados con el módulo de creación y administración de tests 
dentro de Odoo. Desde el manejo básico de preguntas hasta la gestión en masa 
mediante asistentes, aquí encontrarás explicaciones claras y 
procedimientos paso a paso para optimizar tu trabajo diario con evaluaciones.

--- 

## El uso diario 

En esta sección se abordan las acciones más habituales que realizarás al 
trabajar con preguntas, tests y plantillas. Aprenderás cómo localizar, crear y 
modificar ítems, así como utilizar los asistentes diseñados para facilitar 
tareas repetitivas, como la importación de preguntas o la generación de nuevos 
exámenes. El objetivo es ayudarte a manejar con fluidez las herramientas del 
día a día.

- [**Las preguntas**](las-preguntas)
    - [Localizar](las-preguntas#localizar)
    - [Crear](las-preguntas#crear)
    - [Modificar](las-preguntas#modificar)
    - [Editar como texto](las-preguntas#editar-como-texto)
    - [Estados](las-preguntas#estados)
    - [Eliminar](las-preguntas#eliminar)
- [**Asistente de importación**](asistente-de-importación)
    - [Paso 1](asistente-de-importación#paso-1)
    - [Paso 2](asistente-de-importación#paso-2)
- [**Categorización**](categorización)
    - [Categorización manual](categorización#categorización-manual)
    - [Categorización masiva](categorización#categorización-masiva)
    - [La estructura de la información](categorización#la-estructura-de-la-información)
- [**Los test**](Los-Test)
    - [Localizar](Los-Test#localizar)
    - [Crear](Los-Test#crear)
    - [Modificar](Los-Test#modificar)
    - [Importar un conjunto de preguntas](los-test#importar-un-conjunto-de-preguntas)
    - [Rellenar aleatoriamente](los-test#rellenar-aleatoriamente)
    - [Archivar y desarchivar](Los-Test#Archivar-y-desarchivar)
    - [Eliminar](Los-Test#eliminar)
- [**Las plantillas**](las-plantillas)
    - [Localizar](#localizar)
        - [Vistas](#vistas)
        - [Filtros](#filtros)
    - [Crear](#crear)
        - [Criterios](#criterios)
        - [Configuración del test](#configuración-del-test)
        - [Opciones](#opciones)
    - [Crear desde programa formativo](#crear-desde-programa-formativo)
    - [Modificar](#modificar)
    - [Editar las líneas](#editar-las-líneas)
    - [Archivar y desarchivar](#archivar-y-desarchivar)
    - [Eliminar](#eliminar)
    - [Crear un test](#crear-un-test)
- [**Asistente incorporar preguntas**](asistente-para-incorporar-preguntas)
    - [El diálogo](el-diálogo)
    - [Usar una plantilla existente](usar-una-plantilla-existente)
    - [Indicar los criterios sobre la marcha](indicar-los-criterios-sobre-la-marcha)

---

## Impugnaciones

En esta sección se describe el funcionamiento del sistema de impugnaciones, 
una herramienta clave para garantizar la atencuión al alumnado y la mejora 
continua en la elaboración de preguntas para test.

- [**Las impugnaciones**](las-impugnaciones)
    - [Cómo se generan](las-impugnaciones#cómo-se-generan)
    - [Sus estados](las-impugnaciones#sus-estados)
    - [Localizar](las-impugnaciones#localizar)
        - [Vistas](las-impugnaciones#vistas)
        - [Filtros](las-impugnaciones#filtros)
    - [Contestar](las-impugnaciones#contestar)
        - [Paso 1 · Réplica](las-impugnaciones#paso-1--réplica)
        - [Paso 2 · Opciones](las-impugnaciones#paso-2--réplica)
    - [Cerrar](las-impugnaciones#cerrar)
    - [Archivar y desarchivar](las-impugnaciones#archivar-y-desarchivar)
    - [Eliminar](las-impugnaciones#eliminar)
- [**Directrices para responder impugnaciones**](las-impugnaciones#directrices-para-responder-impugnaciones)

--- 

## Consideraciones

Además de las tareas operativas, existen elementos estructurales y de gestión 
que es importante tener en cuenta para un uso eficiente de la plataforma. Esta 
sección cubre la organización de la información (temas, versiones, niveles de 
dificultad, etc.), la gestión de permisos entre usuarios y el sistema de 
mensajería y recordatorios que facilita el trabajo colaborativo y el 
seguimiento de tareas pendientes.

- [**La estructura de la información**](la-estructura-de-la-información)
    - [Elementos de clasificación](la-estructura-de-la-información#elementos-de-clasificación)
        - [Temas y categorías](la-estructura-de-la-información#temas-y-categorías)
        - [Versiones](la-estructura-de-la-información#nueva-versión)
        - [Tipología](la-estructura-de-la-información#tipología)
        - [Dificultad](la-estructura-de-la-información#eificultad)
        - [Etiquetas](la-estructura-de-la-información#etiquetas)
    - [Ampliación de la estructura de clasificación](la-estructura-de-la-información#ampliación-de-la-estructura-de-clasificación)
        - [Nuevos tema](la-estructura-de-la-información#nuevo-tema)
        - [Nueva versión](la-estructura-de-la-información#solicitud-de-nuevos-temas)
            - [Procedimiento de incorporación](la-estructura-de-la-información#procedimiento-de-incorporación-de-una-nueva-versión)
- [**Propiedad intelectual**](propiedad-intelectual)
    - [Titular](propiedad-intelectual#titular)
    - [Delegar](propiedad-intelectual#delegar)
    - [Autoría](propiedad-intelectual#autoría)
- [**Mensajería**](Mensajería)
    - [El chatter](mensajería#el-chatter)
        - [Elementos](mensajería#elementos)
            - [Mensajes](mensajería#mensajes)
            - [Notas internas](mensajería#notas-internas)
            - [Actividades](mensajería#actividades)
    - [Seguimiento](mensajería#seguimiento)
        - [Seguidores](mensajería#seguidores)
        - [Canales](mensajería#canales)
    - [Historial de actividad](mensajería#historial-de-actividad)
    - [Buenas prácticas de uso](mensajería#buenas-prácticas-de-uso)
