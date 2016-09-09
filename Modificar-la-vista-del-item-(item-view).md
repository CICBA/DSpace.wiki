La página de vista de un item (p.e. http://digital.cic.gba.gob.ar/handle/11746/2176) puede ser modificada mediante la modificación del archivo `dspace/modules/xmlui/src/main/webapp/themes/cicba/lib/xsl/aspect/artifactbrowser/item-view.xsl`.

### Visualizar nuevo metadato
Para visualizar un nuevo metadato (imaginemos [dcterms.isFormatOf](http://purl.org/dc/terms/isFormatOf)), primero hay que localizar en qué parte de la página HTML queremos ponerlo. Por ejemplo bajo la sección *Mas información* (como se ve en la imagen).

![item-view-cic-digital](http://i570.photobucket.com/albums/ss142/adornofacundo/cic-digital-item-view_zpsfhea4dlg.png)

Una vez localizada esta parte dentro del `item-view.xsl`, agregar el siguiente fragmento de código:
```xml
<xsl:call-template name="render-metadata">
    <xsl:with-param name="field" select="'dcterms.isFormatOf'"/>
    <xsl:with-param name="container" select="'li'"/>
</xsl:call-template>
```
Y luego configurar el `messages_es.xml` y `messages.xml` para que se visualice el label del metadato en español e inglés respectivamente:
*messages_es.xml*
```xml
<message key="xmlui.dri2xhtml.METS-1.0.item-dcterms_isFormatOf">Es formato de</message>
```
*messages.xml*
```xml
<message key="xmlui.dri2xhtml.METS-1.0.item-dcterms_isFormatOf">Is format of</message>
```