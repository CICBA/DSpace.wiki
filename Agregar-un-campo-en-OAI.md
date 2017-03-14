# Agregar un campo en OAI

Los campos en OAI se agregan para un metadataFormat en particular. Los metadataFormat se encuentran en **[dspace]/config/crosswalks/oai/metadataFormats** 

Ejemplo donde se mape un campo `` dc.type ``(formateado para driver) con `` dc:type `` en `` cic_oai_dc.xsl ``:

```xml
<xsl:stylesheet 
	xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
	xmlns:doc="http://www.lyncode.com/xoai"
	version="1.0">
	<xsl:output omit-xml-declaration="yes" method="xml" indent="yes" />
	
	<xsl:template match="/">
		<oai_dc:dc xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/" 
			
			...
			
			<!-- dc.type driver -->
			<xsl:for-each select="doc:metadata/doc:element[@name='dc']/doc:element[@name='type']/doc:element[@name='driver']/doc:field[@name='value']">
				<dc:type><xsl:value-of select="concat('info:eu-repo/semantics/',.)" /></dc:type>
			</xsl:for-each>

			...


		</oai_dc:dc>
	</xsl:template>
</xsl:stylesheet>
```

