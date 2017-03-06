### Qué es Discovery

Se llama **Discovery** al módulo de búsqueda de contenido en el repositorio. Este módulo habilita la búsqueda facetada y el browsing o exploración del repositorio.

##### Browse o Exploración del repositorio
![Exploración en el DSpace](https://cloud.githubusercontent.com/assets/6214284/23617879/4b33bde8-026d-11e7-93c1-d04efaeb247c.png))

##### Búsqueda en Discovery
![Modulo de busqueda en DSpace](https://cloud.githubusercontent.com/assets/6214284/23612271/920e165a-0259-11e7-9469-b9800ccc0dc8.png)

### Archivos de configuración

La configuración de Discovery se encuentra separada en 2 archivos:
 * **Configuración General:** [dspace-install-dir/config/modules/discovery.cfg](https://wiki.duraspace.org/display/DSDOC6x/Discovery#Discovery-GeneralDiscoverysettings(config/modules/discovery.cfg))
 * **Configuración de la interfaz:** [dspace-install-dir/config/spring/api/discovery.xml](https://wiki.duraspace.org/display/DSDOC6x/Discovery#Discovery-ModifyingtheDiscoveryUserInterface(config/spring/api/discovery.xml))

### GUI de Discovery (Default Configuration)

Discovery se inicializa mediante una serie de beans definidos en el archivo **discovery.xml**; este archivo tiene una sección ([aquí](https://github.com/CICBA/DSpace/wiki/Gestionar-facets-de-b%C3%BAsqueda/_edit#archivos-de-configuraci%C3%B3n)) donde se *referencian* los beans que componen el módulo de busqueda:
* [Search Filters](https://github.com/CICBA/DSpace/wiki/Discovery#search-filters)
* Facets simples y Jerárquicos
* Sorts
* Otras configuraciones

Posteriormente, la vista será renderizada por la interfaz web seleccionada (XMLUI o JSPUI) a partir de estos componentes.

#### Search Filters
Uno puede refinar el conjunto de búsqueda mediante la aplicación de filtros. Un filtro permite seleccionar contenidos a partir de un metadato específico; en el ejemplo se filtra por título.
![Filtro de búsqueda en DSpace](https://cloud.githubusercontent.com/assets/6214284/23619155/7f554e1c-0271-11e7-9e9a-66ba04b8c674.png)