DSpace cuenta con una interfaz completamente internacionalizable. Además de proveer un amplio numero de idiomas en la que su interfaz esta internacionalizada (p.e. inglés, español, italiano, francés, alemán, etc...), provee mecanismos para modificar o crear nuevos mensajes de internacionalización para un idioma nuevo o ya existente.

**Indice**
* [Configurar los idiomas disponibles](https://github.com/CICBA/DSpace/wiki/Internacionalizaci%C3%B3n-%28i18n%29#configurar-idiomas-disponibles-para-el-usuario)
* [Configurar idioma por defecto](https://github.com/CICBA/DSpace/wiki/Internacionalizaci%C3%B3n-%28i18n%29#configurar-idioma-por-defecto-en-dspace)
* [i18n en XMLUI](https://github.com/CICBA/DSpace/wiki/Internacionalizaci%C3%B3n-%28i18n%29#i18n-en-xmlui)
* [Customización de mensajes](https://github.com/CICBA/DSpace/wiki/Internacionalizaci%C3%B3n-%28i18n%29#customizaci%C3%B3n-de-mensajes-i18n)
* [Idioma de metadatos](https://github.com/CICBA/DSpace/wiki/Internacionalizaci%C3%B3n-%28i18n%29#idioma-para-metadatos)
* [i18n en input-forms.xml](https://github.com/CICBA/DSpace/wiki/Internacionalizaci%C3%B3n-%28i18n%29/_edit#i18n-en-input-formsxml)

## Configuración de idioma

Desde el archivo `dspace/config/dspace.cfg` pueden configurarse algunas *propiedades* relativas a los idiomas disponibles para la i18n.

##### Configurar idiomas disponibles para el usuario

La aplicación puede configurarse para que solo se visualice en único idioma o un determinado conjunto de idiomas. Ésto es configurable desde la propiedad [webui.supported.locales](https://github.com/CICBA/DSpace/blob/dc16340e6198ab5dc1897697cb84c0cb2390502a/dspace/config/dspace.cfg#L1240-L1244):
```
webui.supported.locales = es, en, pt
``` 

##### Configurar idioma por defecto en DSpace

El idioma por defecto en el que se mostrará la aplicación se puede configurar en la propiedad [default.locale](https://github.com/CICBA/DSpace/blob/dc16340e6198ab5dc1897697cb84c0cb2390502a/dspace/config/dspace.cfg#L1238), por ejemplo:
```bash
# A Locale in the form country or country_language or country_language_variant
# if no default locale is defined the server default locale will be used.
default.locale = es
```

## i18n en XMLUI

> ¿Que es la internacionalización?
>
> La [internacionalización](https://es.wikipedia.org/wiki/Internacionalización_y_localización) o **i18n** es el proceso de diseñar software de manera tal que pueda adaptarse a diferentes idiomas y regiones sin la necesidad de realizar cambios de ingeniería ni en el código.

La interfaz XMLUI soporta i18n gracias al mecanismo de internacionalización del [I18N Transformer](https://cocoon.apache.org/2.1/userdocs/i18nTransformer.html) provisto por Cocoon. A su vez, administra un conjunto de catálogos de Messages en varios idiomas, donde cada uno tiene la siguiente estructura:

```xml
<?xml version="1.0"?>
<catalogue xml:lang="en" xmlns:i18n="http://apache.org/cocoon/i18n/2.1">
   <message key="xmlui.ejemplo">Aquí va el texto en el idioma pertinente</message>
   <!-- miles de mensajes mas... -->
</catalogue>
``` 

DSpace desarrolló el proyecto [dspace-xmlui-lang](https://github.com/DSpace/dspace-xmlui-lang) para traducir comunitariamente los archivos de i18n. Desde este proyeto se importan todos los archivos de i18n utilizados por XMLUI.

#### Customización de mensajes i18n

Para customizar/modificar mensajes i18n en una aplicación DSpace, hay que:

1. Copiar el archivo correspondiente al idioma que se quiere customizar: desde **(A)** el directorio de instalación `[DSpace_install_dir]/webapps/xmlui/i18n`, ó **(B)** desde el proyecto [dspace-xmlui-lang](https://github.com/DSpace/dspace-xmlui-lang).

2. Pegarlo bajo el directorio `[DSpace-SRC]/dspace/modules/xmlui/src/main/webapp/i18n`, por ejemplo: [dspace/modules/xmlui/src/main/webapp/i18n/messages_es.xml](https://github.com/CICBA/DSpace/blob/dd87571ab345ed011ae527397e0aa3d885fc85d1/dspace/modules/xmlui/src/main/webapp/i18n/messages_es.xml).

3. Traducir/Modificar los `<messages>` requeridos desde el archivo correspondiente al idioma pertinente.

## Idioma para metadatos

Durante la carga de metadatos durante el proceso de Submission, los metadatos se guardarán en el idioma por defecto configurado en `locale.default`. Por ejemplo:

metadato|valor|autoridad|idioma
---|---|---|---
dc.title|'Web Semantica: el estado del arte'|null|es
dcterms.alternative|'Semantic Web: state of art'|null|es

Sin embargo, hay veces que el valor del metadato cargado no corresponde con el idioma por defecto. Para estos casos, existe un mecanismo que permite seleccionar el idioma del metadato a cargar.
 

#### I18n en input-forms.xml

Imaginemos que queremos que el metadato `dc.title` permita seleccionar su idioma durante su carga. Para esto simplemente tenemos que agregar el tag `<language>` al &lt;field&gt; correspondiente en el input-forms:

```xml
<field>
   <dc-schema>dc</dc-schema>
   <dc-element>title</dc-element>
   <language value-pairs-name="${value-pair-name}">true</language>
   <repeatable>false</repeatable>
   <label>Título</label>
   <input-type>onebox</input-type>
   <hint>Título principal del documento tal y como aparece en la obra.</hint>
   <required>Debe indicar el título del documento</required>
</field>
```

Los idiomas posibles a seleccionar serán cargados desde el [<value-pairs>](https://github.com/CICBA/DSpace/blob/dc16340e6198ab5dc1897697cb84c0cb2390502a/dspace/config/input-forms.xml#L691-L716) con el nombre **${value-pair-name}**.

Para que ésto funcione, además hay que "hardcodear" el nombre del `value-pairs` en la variable estática [DCInput#LanguageName](https://github.com/CICBA/DSpace/blob/0a25cfc9c4755315faf846d4a7999e92cb8cdccf/dspace-api/src/main/java/org/dspace/app/util/DCInput.java#L41). En el futuro se mejorará este aspecto.

***

Para mayor información ir a la [documentación oficial](https://wiki.duraspace.org/pages/viewpage.action?pageId=19006307) en DSpace.