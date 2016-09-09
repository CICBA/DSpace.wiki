Una *página estática* es un recurso que siempre se muestra de la misma manera, independientemente del contexto actual de la aplicación. Son archivos XHTML que contienen código invariable. 

Las páginas estáticas se encuentran bajo el directorio `dspace/modules/xmlui/src/main/webapp/themes/cicba/page/`. En el final del nombre del archivo se agrega un sufijo indicando el idioma, por ejemplo *_es* (español), *_en* (inglés).

#### Agregar una página estática
1. Crear un archivo XHTML bajo el directorio `dspace/modules/xmlui/src/main/webapp/themes/cicba/page/`. Por ej., agregamos la página 'hello_world_es.xhtml'
```xml
<?xml version="1.0" encoding="UTF-8" ?>

<div>
    <h4>¡Hola Mundo!</h4>
</div>
```
Y también en inglés en la página 'hello_world_en.xhtml'
```xml
<?xml version="1.0" encoding="UTF-8" ?>

<div>
    <h4>¡Hello world!</h4>
</div>
```