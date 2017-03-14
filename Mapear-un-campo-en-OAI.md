# Mapear un campo en OAI

Los campos en OAI se mapean a un determinado metadataFormat. Los metadataFormat se encuentran en **[dspace]/config/crosswalks/oai/metadataFormats** 

Previamente los campos pueden ser formateados para un conetexto en particular en los transformers. Los transformers se encuentran en **[dspace]/config/crosswalks/oai/metadataFormats** 

Ejemplo donde el metadato dc.type se formatea para driver y para snrd:

```xml
	<!-- Formatting dc.type-->  
	<xsl:template match="/doc:metadata/doc:element[@name='dc']/doc:element[@name='type']">
		<xsl:variable name="type" select="./doc:element/doc:field[@name='value']/text()"/>
		<xsl:call-template name="type-driver">
			<xsl:with-param name="theValue" select="$type"/>				
		</xsl:call-template>
		<xsl:call-template name="type-snrd">
			<xsl:with-param name="theValue" select="$type"/>
		</xsl:call-template>
	</xsl:template>

	<xsl:template name="type-driver">
		<xsl:param name="theValue" />
		
		<xsl:variable name="finalValue">
			<xsl:choose>

				...

				<xsl:when test="$theValue ='Artículo'">
					article
				</xsl:when>
				<xsl:when test="$theValue ='Comunicación'">
					article
				</xsl:when>

				...

			</xsl:choose>
		</xsl:variable>
		<doc:element name="type">
			<doc:element name='driver'>
				<doc:field name="value"><xsl:value-of select="normalize-space($finalValue)"/></doc:field>							
			</doc:element>
		</doc:element>
	</xsl:template>

```
Una vez transformado los metadatos necesarios, se mapean los campos. 

Ejemplo donde se mapea un campo `` dc.type ``(formateado para driver) con `` dc:type `` en `` cic_oai_dc.xsl ``:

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

