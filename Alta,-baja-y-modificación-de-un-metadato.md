#Pasos para agregar un metadato.

##Descripción de los pasos

###1. Agregar el metadato a registries. 

 1. Abrir el documento config/registries/cic-types.xml. Si se trata de un schema nuevo, agregar los datos del mismo en la sección del archivo denominada Schemas, usando el siguiente fragmento de xml.

    
    ```xml
    <dc-schema>
        <name>{nombre_schema}</name>
        <namespace>{url_namespace}</namespace>
    </dc-schema>
    ```

 2. Si se trata de un schema nuevo, agregar los datos del mismo en la seccion del archivo denominada Schemas, usando el siguiente fragmento de xml.

 3. Agregar el metadato en la sección Metadatos usando el siguiente esquema xml.

    ```xml
    <dc-type>
        <schema>{nombre_schema}</schema>
        <element>{element}</element>
        [<qualifier>{qualifier}</qualifier>]
        <scope_note>{texto descriptivo del metadato}</scope_note>
    </dc-type>
    ```

###2. Agregar el metadato al documento compartido de metadatos
Agregar el metadato al documento compartido de metadatos https://docs.google.com/spreadsheet/ccc?key=0AlYOeGyoJD5PdFAycjZrYnB6TlJOUFVzdC1RTWtzX2c#gid=0
Actualizar las paginas: #

###3. Editar el formulario de submit
 1. Abrir el archivo config/input-forms.xml
 2. Ubicar la página en la que el campo debe mostrarse
 3. Agregar el siguiente fragmento de código, completando u omitiendo según corresponda:

    ```xml
    <field>
        <dc-schema>{schema}</dc-schema>
        <dc-element>{element}</dc-element>
        [<dc-qualifier>{qualifier}</dc-qualifier>]
        <label>{Label para mostrar en el formulario}</label>
        <input-type>{tipo de control}</input-type>
        [<hint>{Texto de ayuda al usuario, para que sepa que debe cargar en este campo}</hint>]
        [<required>{Texto de error a mostrar si no se completa este campo}</required>]
        [<visibility>{workflow|submit}</visibility>]
        [<vocabulary>{nombre_del_xml_sin_la_extension}</vocabulary>]
        [<type-bind>{valor de dc.type al cual este campo se restringe}</type-bind>]
    </field>
    ```

 4. Si el metadato utiliza un value-pairs, agregar el atributo value-pairs-name="{value-pairs-name}" al elemento <input-type>, el cual debe definirse al final del archivo, en la sección <form-value-pairs>, usando la siguiente estructura. Verificar que el {tipo de control} sea dropdown o qualdrop_value.


    ```xml
        <value-pairs value-pairs-name="value-pairs-name">
        <pair>
            <displayed-value>{label a mostrar en el formulario}</displayed-value>
            <stored-value>{valor que se almacenará en el metadato}</stored-value>
        </pair>
        ...
        ...
    </value-pairs>
    ```

###4. Verificar el uso de vocabularios controlados

####Uso del plugin de DSpace

Si se utiliza un vocabulario controlado usando el plugin de DSpace (elemento <vocabulary>), asegurarse de que exista el xml en el directorio config/controlled-vocabularies, con la estructura correspondiente.

####Uso de Plungins personalizados

Si el metadato será controlado usando otros plugins (Autores, jerarquias, tesauros, etc), hay que configurarlo en el archivo config/dspace.cfg, en la sección Authority Control Settings

###5. Editar la visualización del ítem
 1. Abrir el archivo /xmlui/src/main/webapp/themes/cicba/lib/xsl/aspect/artifactbrowser/item-view.xsl
 2. Ubicar el template con nombre itemSummaryView-DIM-fields
 3. Si no se requiere ninguna visualización especial para el metadato, entonces agregar el siguiente fragmento de código en el lugar correspondiente. Ojo de no romper el XSL

    ```xml
    <xsl:call-template name="render-normal-field">
        <xsl:with-param name="name" select="'{class-name}'"/>
        <xsl:with-param name="elements"    select="dim:field[@schema='{schema}' and @element='{element}' and @qualifier='qualifier'] "/>
    </xsl:call-template>
    ```
    NOTA: si no aplica, puede omitirse el qualifier
 4. Agregar las traducciones necesarias (por lo menos el label del campo)

###6. Editar los crosswalks
 Si corresponde, editar los archivos de mapeos ubicados en config/crosswalks para incluir el nuevo metadato en la lista de mapeos.
//TODO Si alguno quiere agregar algo al respecto. Yo nunca he tocado los crosswalks, por lo cual no tengo nada mas para agregar

 En https://docs.google.com/spreadsheet/ccc?key=0AlYOeGyoJD5PdFAycjZrYnB6TlJOUFVzdC1RTWtzX2c#gid=8 estan los mapeos

 OAI, Google Scholar, Sword, RSS/Atom/OpenSearch,

###XOAI
 1. Si es necesario por directrices SNRD:
  1. Actualizar filtros: config/modules/xoai/xoai.xml. Ejemplo 

      ```xml
      <Filter id="formatExistsFilter">
          <Class>org.dspace.xoai.filter.DSpaceMetadataExistsFilter</Class>
          <Parameter key="field">
              <Value>dc.format</Value>
          </Parameter>
      </Filter>
      ```
  2. Actualizar referencias al campo desde los transormers en modules/xoai/transformers/*.xsl
 2.Actualizar referencias al campo desde los metadataFormats en modules/xoai/metadataFormats/*.xsl

### Mapeos de feeds RSS/Atom/OpenSearch

Dspace construye los feeds mapeando campos de la siguiente forma

|Campo del feed | Property en dspace.cfg       | default values         |
|---------------|------------------------------|------------------------|
|title  	|webui.feed.item.title         | dc.title               |
|publishedDate	|webui.feed.item.date	       |dc.date.issued          |
|UpdatedDate    |                              |item.modificationDate() |
|Description	|webui.feed.item.description|dc.description.abstract, dc.description, dc.title.alternative, dc.title|
|Authors	|webui.feed.item.author	       |dc.contributor.author   |
|DC-date	|webui.feed.item.dc.date       |                        |
|DC-creator	|webui.feed.item.dc.creator    |                        |
|DC-description	|webui.feed.item.dc.description|                        |	

Probar en http://sedici.unlp.edu.ar/feed/atom_1.0/site
Atencion: Luego de cambiar el mapeo de feeds, es necesario vaciar la cache de Cocoon desde la admin, no alcanza con reiniciar el servidor.

###Google Scholar
https://wiki.duraspace.org/display/DSDOC18/Google+Scholar+Metadata+Mappings

 7. Agregar metadato a la base de datos de la instalación en funcionamiento
  1. Loguearse en DSpace como un administrador del sitio
  2. Acceder a la opción Formato de Metadatos del menú de administración
  3. Si el schema a utilizar no existe, crearlo en esta pantalla
  4. Seleccionar el schema a utilizar (haciendo click en su nombre)
  5. Verificar que el metadato a ingresar no exista previamente en la base de datos
  6. En el primer formulario que aparece (Añadir nuevos campos de metadatos) ingresar el nombre del elemento y el calificador, y en lo posible un nota descriptiva del metadato (su motivación y dominio)
  7. Click sobre el boton Añadir un nuevo campo de metadato
  8. Verificar que el nuevo metadato se encuentre cargado en el listado

 8. Verificar que todo funcione correctamente 
  1. Recompilar, actualizar el directorio de instalación, reiniciar el servidor, y probar:
  2. Que la visualizacion sea correcta
  3. Que el formulario se renderice sin problemas y se comporte como se espera
    * Configuracion de los crosswalks:
    * Si se incluye entre los metadatos de Google Scholar, ver que se muestre bien
    * Si se incluye como tag meta en el header de las paginas, ver que se muestre bien
    * Si se exporta por OAI-PMH, ver que se mapee bien
    * Si se considera en la ingesta por SWORD, ver que se maneje correctamente