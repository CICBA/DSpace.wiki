### Índice
* [Qué es Discovery](https://github.com/CICBA/DSpace/wiki/Discovery#qu%C3%A9-es-discovery)
* [Archivos de configuración](https://github.com/CICBA/DSpace/wiki/Discovery#archivos-de-configuraci%C3%B3n)
* [GUI en Discovery](https://github.com/CICBA/DSpace/wiki/Discovery#gui-de-discovery-default-configuration)
* [GUI > Search Filters](https://github.com/CICBA/DSpace/wiki/Discovery#search-filters)
* [GUI > Facets](https://github.com/CICBA/DSpace/wiki/Discovery#facets)
* [GUI > Sorts](https://github.com/CICBA/DSpace/wiki/Discovery#sorts)

***

>[Documentación oficial en DSpace](https://wiki.duraspace.org/display/DSDOC6x/Discovery)

### Qué es Discovery

Se llama **Discovery** al módulo de búsqueda de contenido en el repositorio. Este módulo habilita la búsqueda facetada y el browsing o exploración del repositorio.

##### Browse o Exploración del repositorio
![Exploración en el DSpace](https://cloud.githubusercontent.com/assets/6214284/23617879/4b33bde8-026d-11e7-93c1-d04efaeb247c.png)

##### Búsqueda facetada en Discovery
![Modulo de busqueda en DSpace](https://cloud.githubusercontent.com/assets/6214284/23612271/920e165a-0259-11e7-9469-b9800ccc0dc8.png)

### Archivos de configuración

La configuración de Discovery se encuentra separada en 2 archivos:
 * **Configuración General:** [dspace-install-dir/config/modules/discovery.cfg](https://wiki.duraspace.org/display/DSDOC6x/Discovery#Discovery-GeneralDiscoverysettings(config/modules/discovery.cfg))
 * **Configuración de la interfaz:** [dspace-install-dir/config/spring/api/discovery.xml](https://wiki.duraspace.org/display/DSDOC6x/Discovery#Discovery-ModifyingtheDiscoveryUserInterface(config/spring/api/discovery.xml))

### GUI de Discovery (Default Configuration)

Discovery se inicializa mediante una serie de beans definidos en el archivo **discovery.xml**; este archivo tiene una sección ([aquí](https://github.com/CICBA/DSpace/blob/15f6e06892a14f6647c887e1b4b8676ddb4469f9/dspace/config/spring/api/discovery.xml#L93-L218)) donde se *referencian* los beans que componen el módulo de busqueda:
* [Search Filters](https://github.com/CICBA/DSpace/wiki/Discovery#search-filters)
* [Facets](https://github.com/CICBA/DSpace/wiki/Discovery#facets)
* [Sorts](https://github.com/CICBA/DSpace/wiki/Discovery#sorts)
* Otras configuraciones

Posteriormente, la vista será renderizada por la interfaz web seleccionada (XMLUI o JSPUI) a partir de estos componentes.

Para una mayor referencia, leer la [documentación oficial](https://wiki.duraspace.org/display/DSDOC6x/Discovery#Discovery-Defaultsettings) sobre la configuración de Discovery.

#### Search Filters

Se puede refinar el conjunto sobre el que se realizará una búsqueda mediante la aplicación de filtros. Un filtro permite seleccionar contenidos a partir de un metadato específico; en el ejemplo se filtra por título.
![Filtro de búsqueda en DSpace](https://cloud.githubusercontent.com/assets/6214284/23619155/7f554e1c-0271-11e7-9e9a-66ba04b8c674.png)

#### Facets

Desde la perspectiva del usuario, un facet de búsqueda divide el resultado de una búsqueda en múltiples categorías, generalmente mostrando la cantidad de resultados para cada uno, y permite al usuario desglosar o restringir el resultado de la búsqueda basado en esos facets.

![Facet](https://cloud.githubusercontent.com/assets/6214284/23619850/c0eda3ea-0273-11e7-9aeb-a24b2c65a842.png)

#### Sorts

Los resultados pueden ordenarse mediante algún criterio específico. Además de las opciones de ordenamiento, se pueden específicar la cantidad de resultados a mostrar por página de resultado.
![Opciones de ordenamiento DSpace](https://cloud.githubusercontent.com/assets/6214284/23620500/df3affe4-0275-11e7-9770-be5f65cde0ac.png)