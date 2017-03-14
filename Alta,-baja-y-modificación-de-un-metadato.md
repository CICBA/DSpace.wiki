- [Agregar metadato](https://github.com/CICBA/DSpace/wiki/Alta%2C-baja-y-modificaci%C3%B3n-de-un-metadato#pasos-para-agregar-un-metadato)
- [Eliminar metadato](https://github.com/CICBA/DSpace/wiki/Alta%2C-baja-y-modificaci%C3%B3n-de-un-metadato#pasos-para-eliminar-un-metadato)

# Pasos para agregar un metadato.

> **ADVERTENCIA IMPORTANTE**: antes de realizar cualquier acción es importante hacer un _BACKUP_ de la base de datos!!!!!!

Existen situaciones donde será necesario agregar un nuevo metadato al repositorio, y que no se encuentre en la base de datos. Generalmente, un metadato tiene la siguiente forma: `<schema>.<element>.<qualifier>`. El tercer elemento `<qualifier>` puede ser opcional.

### 1. Agregar el metadato a registries. 

 1. Abrir el documento `config/registries/cic-types.xml`. En este documento se pueden agregar todos los metadatos propios de la instancia de DSpace actual, y se pueden agregar metadatos pertenecientes a cualquier schema (estándararizados o específicos no estandarizados). 

 2. Si se trata de un schema nuevo, agregar los datos del mismo en una etiqueta `<dc-schema>` similar al siguiente fragmento de XML:
    ```xml
    <dc-schema>
        <name>{nombre_schema}</name>
        <namespace>{url_namespace}</namespace>
    </dc-schema>
    ```
 3. Agregar el metadato en cuestión utilizando una etiqueta `<dc-type>` similar al siguiente fragmento XML:
    
```xml
    <dc-type>
        <schema>{nombre_schema}</schema>
        <element>{nombre_element}</element>
        [<qualifier>{nombre_qualifier}</qualifier>]
        <scope_note>{texto descriptivo del metadato}</scope_note>
    </dc-type>
```
En éste caso, la presencia de corchetes en el elemento `<qualifier>` indica que, durante el agregado de un metadato, este elemento es optativo.

### 2. Agregar metadato en el formulario de Submission
 1. Abrir el archivo `config/input-forms.xml`.
 2. Ubicar la página (etiqueta `<page>`) en la que el campo debe mostrarse.
 3. Agregar el siguiente fragmento de código, completando u omitiendo según corresponda:

    ```xml
    <field>
        <dc-schema>{schema}</dc-schema>
        <dc-element>{element}</dc-element>
        [<dc-qualifier>{qualifier}</dc-qualifier>]
        <label>{Label para mostrar en el formulario}</label>
        <input-type [value-pairs-name="nombre_del_value_pair"]>{tipo de campo en el formulario}</input-type>
        [<hint>{Texto de ayuda al usuario, para que sepa qué debe cargar en este campo}</hint>]
        [<required>{Texto de error a mostrar si no se completa este campo}</required>]
        [<visibility>{workflow|submit}</visibility>]
        [<vocabulary>{nombre_del_xml_sin_la_extension}</vocabulary>]
        [<type-bind>{valor de dc.type al cual este campo se restringe}</type-bind>]
    </field>
    ```

 4. Si el metadato utiliza un `<value-pairs>`, agregar el atributo `<input-type value-pairs-name="{value-pairs-name}">`. Los `<value-pairs>` se definen en la sección `<form-value-pairs>` al final del archivo, usando la siguiente estructura:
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
Para utilizar estos elementos es necesario que el metadato en cuestión este configurado como `<dc-type value-pairs-name="...">dropdown</dc-type>` o `<dc-type value-pairs-name="...">qualdrop-value</dc-type>`.

### 3. Verificar el uso de vocabularios controlados

#### Uso del plugin de DSpace

Si se utiliza un vocabulario controlado usando el plugin de DSpace (elemento <vocabulary>), asegurarse de que exista el xml en el directorio config/controlled-vocabularies, con la estructura correspondiente.

#### Uso de Plungins personalizados

Si el metadato será controlado usando otros plugins (Autores, jerarquias, tesauros, etc), hay que configurarlo en el archivo `config/dspace.cfg`, en la sección Authority Control Settings

### 4. Editar la visualización del ítem
 1. Abrir el archivo `dspace/modules/xmlui/src/main/webapp/themes/cicba/lib/xsl/aspect/artifactbrowser/item-view.xsl`
 2. Ubicar el template con nombre itemSummaryView-DIM
 3. Si no se requiere ninguna visualización especial para el metadato, entonces agregar el siguiente fragmento de código en el lugar correspondiente. Ojo de no romper el XSL

    ```xml
    <xsl:call-template name="render-normal-field">
        <xsl:with-param name="name" select="'{class-name}'"/>
        <xsl:with-param name="elements"    select="dim:field[@schema='{schema}' and @element='{element}' and @qualifier='{qualifier}'] "/>
    </xsl:call-template>
    ```
    NOTA: si no aplica, puede omitirse el `@qualifier`.
 4. Agregar las traducciones necesarias (por lo menos el label del campo) en el archivo `dspace/modules/xmlui/src/main/webapp/i18n/messages[_XX].xml` correspondiente. El 'XX' indica el lenguaje en el que se encuentran los traducciones de un archivo en particular, p.e. 'messages_es.xml' contiene las traducciones en español.

### 5. Editar los mapeos o crosswalks de metadatos
 Si corresponde, editar los archivos de mapeos ubicados en config/crosswalks para incluir el nuevo metadato en la lista de mapeos (OAI, Google Scholar, Sword, RSS/Atom/OpenSearch).

#### XOAI
 1. Si es necesario realizar las siguientes acciones:
  1. Actualizar filtros en `config/crosswalks/oai/xoai.xml`
  2. Aplicar transformaciones necesarias en archivos localizados en `config/crosswalks/oai/transformers/`
  3. Agregar visualización en `config/crosswalks/oai/metadataFormats/oai_dc.xsl`. Por ejemplo, imaginemos que debemos mapear el metadato 'dcterms.title.subtitle' a 'dc.title':
```xml
<xsl:for-each select="doc:metadata/doc:element[@name='dcterms']/doc:element[@name='title']/doc:element[@name='subtitle']/doc:element/doc:field[@name='value']">
   <dc:title><xsl:value-of select="." /></dc:title>
</xsl:for-each>
```

#### Mapeos de feeds RSS/Atom/OpenSearch

Dspace construye los feeds mapeando campos de la siguiente forma

|Campo del feed | Property en `dspace.cfg`       | default values         |
|---------------|------------------------------|------------------------|
|title  	|webui.feed.item.title         | dc.title               |
|publishedDate	|webui.feed.item.date	       |dc.date.issued          |
|UpdatedDate    |                              |item.modificationDate() |
|Description	|webui.feed.item.description|dc.description.abstract, dc.description, dc.title.alternative, dc.title|
|Authors	|webui.feed.item.author	       |dc.contributor.author   |
|DC-date	|webui.feed.item.dc.date       |                        |
|DC-creator	|webui.feed.item.dc.creator    |                        |
|DC-description	|webui.feed.item.dc.description|                        |	

Atencion: Luego de cambiar el mapeo de feeds, es necesario vaciar la cache de Cocoon desde la admin, no alcanza con reiniciar el servidor.

####Google Scholar
https://wiki.duraspace.org/display/DSDOC6x/Google+Scholar+Metadata+Mappings

###6. Agregar metadato a la base de datos de la instalación en funcionamiento

#### 1. Mediante línea de comandos
  Utilizando esta opción es necesario especificar la ruta al archivo XML con el/los nuevos metadatos:
    
```bash
[dspace_install_dir]/bin/dspace registry-loader -metadata ../config/registries/cic-types.xml
```

#### 2. Mediante la interfaz web (UI)
  1. Loguearse en DSpace como un administrador del sitio.
  2. Acceder a la opción *Registros > Metadatos* del menú de administración (URL admin/metadata-registry).
  3. Si el schema a utilizar no existe, crearlo en esta pantalla.
  4. Seleccionar el schema a utilizar (haciendo click en su nombre).
  5. Verificar que el metadato a ingresar no exista previamente en el listado de metadatos de este schema.
  6. Ingresar el nombre del _element_ y _qualifier_, y en lo posible un nota descriptiva del metadato (su motivación y dominio). Apretar el botón para agregar.
  7. Verificar que el nuevo metadato se encuentre cargado en el listado.

Este método permite agregar un metadato sin agregarlo a ningún archivo XML dentro de `dspace/resgitries/`.

**ADVERTENCIA:** *Si se agrega el metadato únicamente desde la interfaz web, el metadato sólo existirá en la base de datos de la instancia. Si se instala una nueva instancia de DSpace desde cero o se pierde la base de datos actual, los metadatos agregados mediante esta interfaz se perderán ya que no están configurados en ningún archivo XML.*

###7. Verificar que todo funcione correctamente 
  1. Recompilar, actualizar el directorio de instalación, reiniciar el servidor, y probar:
  2. Que la visualizacion sea correcta
  3. Que el formulario se renderice sin problemas y se comporte como se espera
    * Configuracion de los crosswalks:
    * Si se incluye entre los metadatos de Google Scholar, ver que se muestre bien
    * Si se incluye como tag meta en el header de las paginas, ver que se muestre bien
    * Si se exporta por OAI-PMH, ver que se mapee bien
    * Si se considera en la ingesta por SWORD, ver que se maneje correctamente

# Pasos para eliminar un metadato

> **ADVERTENCIA IMPORTANTE**: antes de realizar cualquier acción es importante hacer un _BACKUP_ de la base de datos!!!!!!

Eliminar un metadato implica básicamente 2 acciones a nivel de base de datos:
* Eliminar cualquier metadato correspondiente en la tabla `metadatavalue`.
* Eliminar el metadato de la tabla `metadatafieldregistry`.

Según la forma de eliminación que se utilice, estas acciones se pueden realizar automáticamente o manualmente. 

## Eliminación manual
 1 - Primero se debe saber cuál es el `metadata_field_id` del metadato a eliminar (supongamos 'XY') y luego ejecutar la siguiente eliminación SQL:
```sql
DELETE FROM metadatavalue WHERE metadata_field_id  = 'XY';
```
 2 - Luego eliminar el metadato de la tabla `metadatafieldregistry`:
```sql
DELETE FROM metadatafieldregistry WHERE metadata_field_id  = 'XY';
```
 3 - Luego eliminar cada referencia al metadato en los archivos del sistema correspondientes a: registries, crosswalks, input-forms, y vista de XMLUI.

## Eliminación automática mediante interfaz web (UI)
1. Loguearse en DSpace como un administrador del sitio.
2. Acceder a la opción *Registros > Metadatos* del menú de administración (URL admin/metadata-registry).
3. Seguir el enlace sobre el schema correspondiente al metadato a eliminar.
4. Seleccionar el checkbox correspondiente al metadato a eliminar en la tabla inferior y apretar el botón de borrado.
5. Confirmar la eliminación.

La desventaja de este método es que no realiza las eliminaciones en los archivos del sistema como se realiza en el _paso 3_ de la eliminación manual. 