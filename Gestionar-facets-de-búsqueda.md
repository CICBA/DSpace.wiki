### Índice
* [Qué es un facet de búsqueda](https://github.com/CICBA/DSpace/wiki/Gestionar-facets-de-b%C3%BAsqueda#que-es-un-facet-de-b%C3%BAsqueda)
* [Archivos de configuración en Discovery](https://github.com/CICBA/DSpace/wiki/Gestionar-facets-de-b%C3%BAsqueda/_edit#archivos-de-configuraci%C3%B3n)
* [No indexar ciertos metadatos](https://github.com/CICBA/DSpace/wiki/Gestionar-facets-de-b%C3%BAsqueda#no-indexar-ciertos-metadatos)
* [Personalizar filtros y facets](https://github.com/CICBA/DSpace/wiki/Gestionar-facets-de-b%C3%BAsqueda#personalizar-filtros-y-facets)
* [Facets jerárquicos](https://github.com/CICBA/DSpace/wiki/Gestionar-facets-de-b%C3%BAsqueda#facets-jer%C3%A1rquicos-basados-en-taxonom%C3%ADas)
* [Opciones de ordenamiento](https://github.com/CICBA/DSpace/wiki/Gestionar-facets-de-b%C3%BAsqueda#personalizar-orden-de-los-resultados-de-la-b%C3%BAsqueda)

### ¿Que es un facet de búsqueda?

 Desde la perspectiva del usuario, un facet de búsqueda divide el resultado de una búsqueda en múltiples categorías, generalmente mostrando la cantidad de resultados para cada uno, y permite al usuario desglosar o restringir el resultado de la búsqueda basado en esos facets.

 Cuando uno habilita Discovery en Dspace, se visualizaran los facets en una sección por defecto, a la derecha de de las opciones de búsqueda. 

![Facet](https://wiki.duraspace.org/download/thumbnails/45548185/Screen%20shot%202011-08-23%20at%2016.58.00.png?version=1&modificationDate=1314129630119&api=v2)

### Archivos de configuración

La configuración de Discovery se encuentra separada en 2 archivos:
 * **Configuración General:** [dspace-install-dir/config/modules/discovery.cfg](https://wiki.duraspace.org/display/DSDOC6x/Discovery#Discovery-GeneralDiscoverysettings(config/modules/discovery.cfg))
 * **Configuración de la interfaz:** [dspace-install-dir/config/spring/api/discovery.xml](https://wiki.duraspace.org/display/DSDOC6x/Discovery#Discovery-ModifyingtheDiscoveryUserInterface(config/spring/api/discovery.xml))

#### Default Configuration

El archivo **discovery.xml** tiene una sección ([aquí](https://github.com/CICBA/DSpace/wiki/Gestionar-facets-de-b%C3%BAsqueda/_edit#archivos-de-configuraci%C3%B3n)) donde se *referencian* los beans que componen el módulo de busqueda:
* Filters
* Facets simples y Jerárquicos
* Sorts
* Otras configuraciones

### Ejemplos de configuraciones en discovery.xml.

#### No indexar ciertos metadatos.

Como excluir los metadatos dc.description.provenance para items y dc.rights para comunidades/colecciones:

```xml
<property name="toIgnoreMetadataFields">
    <map>
        <entry>
            <key><util:constant static-field="org.dspace.core.Constants.COMMUNITY"/></key>
            <list>
                <value>dc.rights</value>
            </list>
        </entry>
        <entry>
            <key><util:constant static-field="org.dspace.core.Constants.COLLECTION"/></key>
            <list>
                <value>dc.rights</value>
            </list>
        </entry>
        <entry>
            <key><util:constant static-field="org.dspace.core.Constants.ITEM"/></key>
            <list>
                <value>dc.description.provenance</value>
            </list>
        </entry>
    </map>
</property>
```

#### Personalizar filtros y facets.

Configurar un filtro de búsqueda que no está incluido como facet:

```xml
<bean id="searchFilterTitle" class="org.dspace.discovery.configuration.DiscoverySearchFilter">
    <property name="indexFieldName" value="title"/>
    <property name="metadataFields">
        <list>
            <value>dc.title</value>
        </list>
    </property>
</bean>
```

Las siguiente propiedades tienen como objetivo: 

 * ***indexFieldName:*** Nombre del filtro de búsqueda con el que solr indexara el metadato.
 * ***metadataFields:*** Lista de los metadatos que deben ser incluidos en el facet.

Los facets extienden de los filtros de búsqueda agregando algunas propiedades como se muestra a continuación:

```xml
<bean id="searchFilterAuthor" class="org.dspace.discovery.configuration.DiscoverySearchFilterFacet">
    <property name="indexFieldName" value="author"/>
    <property name="metadataFields">
        <list>
            <value>dcterms.creator.author</value>
            <value>dcterms.creator.compilator</value>
            <value>dcterms.creator.corporate</value>
            <value>dcterms.creator.editor</value>
        </list>
    </property>
    <property name="facetLimit" value="10"/>
    <property name="sortOrderSidebar" value="COUNT"/>
    <property name="sortOrderFilterPage" value="COUNT"/>
</bean>
```


#### Facets jerárquicos (basados en taxonomías)

Para implementar esta funcionalidad el valor del metadato debe estar compuesto por los términos divididos por un divisor. Por ejemplo "CARTOGRAPHY::PHOTOGRAMMETRY", donde Cartography y Photogrammetry son términos, dividos por "::". 

El facet mostrará el nivel superior, y al cliquear en él el resto de los facets serán visualizados. 

```xml
<bean id="searchFilterSubject" class="org.dspace.discovery.configuration.HierarchicalSidebarFacetConfiguration">
    <property name="indexFieldName" value="subject"/>
    <property name="metadataFields">
        <list>
            <value>dc.subject</value>
        </list>
    </property>
    <property name="sortOrder" value="COUNT"/>
    <property name="splitter" value="::"/>
    <property name="skipFirstNodeLevel" value="false"/>
</bean>
```

Notar que la clase SidebarFacetConfiguration cambió a HierarchicalSidebarFacetConfiguration.

**Propiedades**:

 * ***splitter***: el divisor utilizado para separar nodos.
 * ***skipFirstNodeLevel*** (opcional): Toma como valores "true" o "false" para no visualizar el nodo de nivel superior. Por defecto se selecciona "true".

#### Personalizar orden de los resultados de búsqueda

 **Agregar opción de ordenamiento basada en el metadato dc.title**

```xml
<bean id="sortTitle" class="org.dspace.discovery.configuration.DiscoverySortFieldConfiguration">
        <property name="metadataField" value="dc.title"/>
        <property name="type" value="text"/>
</bean>
```

Para más información, ir a la página de [Discovery](https://wiki.duraspace.org/display/DSDOC6x/Discovery) en el wiki de DSpace.