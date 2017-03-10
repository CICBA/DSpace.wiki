# Agregar un formato en OAI

Para agregar un nuevo formato en OAI es necesario agregar en en ** [dspace]/config/crosswalks/oai/metadataFormats ** lo siguiente.

```xml
<Format id="[IDENTIFICADOR]">
  <Prefix>[PREFIJO]</Prefix>
  <XSLT>metadataFormats/[XSLT]</XSLT>
  <Namespace>[NAMESPACE]</Namespace>
  <SchemaLocation>[SCHEMA_LOCATION]</SchemaLocation>
</Format>
```

| Parametro  | Descripción |
| ------------- | ------------- |
| IDENTIFICADOR  | El identificador utilizado en el contexto de las configuraciones para referenciar un formato específico |
| PREFIJO  | Prefijo usado en en la interface OAI |
| NAMESPACE  | XML Namespace del schema creado |
| SCHEMA_LOCATION  | URI del XSD del schema  |

** Ejemplo: **

```xml
        <Format id="xoai">
            <Prefix>xoai</Prefix>
            <XSLT>metadataFormats/xoai.xsl</XSLT>
            <Namespace>http://www.lyncode.com/xoai</Namespace>
            <SchemaLocation>http://www.lyncode.com/schemas/xoai.xsd</SchemaLocation>
        </Format>

```