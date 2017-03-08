DSpace cuenta con una interfaz completamente internacionalizable. Además de proveer un amplio numero de idiomas en la que su interfaz esta internacionalizada (p.e. inglés, español, italiano, francés, alemán, etc...), provee mecanismos para modificar o crear nuevos mensajes de internacionalización para un idioma nuevo o ya existente.

**Indice**
* [Qué es la i18n](https://github.com/CICBA/DSpace/wiki/Internacionalizaci%C3%B3n-%28i18n%29#que-es-la-internacionalizaci%C3%B3n)
* [i18n en XMLUI](https://github.com/CICBA/DSpace/wiki/Internacionalizaci%C3%B3n-%28i18n%29#i18n-en-xmlui)
* [Customización de mensajes](https://github.com/CICBA/DSpace/wiki/Internacionalizaci%C3%B3n-%28i18n%29/_edit#customizaci%C3%B3n-de-mensajes-i18n)
* [Idioma de metadatos](https://github.com/CICBA/DSpace/wiki/Internacionalizaci%C3%B3n-%28i18n%29#idioma-para-metadatos)
* [Configurar idiomas disponibles](https://github.com/CICBA/DSpace/wiki/Internacionalizaci%C3%B3n-%28i18n%29#configurar-idiomas-disponibles-desde-la-aplicaci%C3%B3n)
* [i18n en input-forms.xml](https://github.com/CICBA/DSpace/wiki/Internacionalizaci%C3%B3n-%28i18n%29/_edit#i18n-en-input-formsxml)

### ¿Que es la internacionalización?
La [internacionalización](https://es.wikipedia.org/wiki/Internacionalización_y_localización) o **i18n** es el proceso de diseñar software de manera tal que pueda adaptarse a diferentes idiomas y regiones sin la necesidad de realizar cambios de ingeniería ni en el código. 

### i18n en XMLUI

En la interfaz de XMLUI, DSpace utiliza el mecanismo de internacionalización del [I18N Transformer](https://cocoon.apache.org/2.1/userdocs/i18nTransformer.html) provisto por Cocoon para internacionalizar la aplicación. A su vez, administra un conjunto de catálogos de Messages en varios idiomas, donde cada uno tiene la siguiente estructura:

```xml
<?xml version="1.0"?>
<catalogue xml:lang="en" xmlns:i18n="http://apache.org/cocoon/i18n/2.1">
   <message key="xmlui.ejemplo">Aquí va el texto en el idioma pertinente</message>
   <!-- miles de mensajes mas... -->
</catalogue>
``` 

Para la internacionalización, DSpace desarrolló el proyecto [dspace-xmlui-lang](https://github.com/DSpace/dspace-xmlui-lang), desde el que se importan todos los archivos de internalización en los distintos idiomas disponibles para XMLUI.

#### Customización de mensajes i18n

Para customizar/modificar mensajes i18n en una aplicación DSpace, hay que:

1. Copiar el archivo en el idioma en el que se quiere customizar desde el proyecto [dspace-xmlui-lang](https://github.com/DSpace/dspace-xmlui-lang).
2. Pegarlo bajo el directorio `[DSpace-SRC]/dspace/modules/xmlui/src/main/webapp/i18n`, por ejemplo: [dspace/modules/xmlui/src/main/webapp/i18n](https://github.com/CICBA/DSpace/blob/dd87571ab345ed011ae527397e0aa3d885fc85d1/dspace/modules/xmlui/src/main/webapp/i18n/messages_es.xml).

#### Configurar idiomas disponibles desde la aplicación

La aplicación puede configurarse en un único idioma o en un determinado conjunto de idiomas. Para esto es necesario configurar la propiedad [webui.supported.locales](https://github.com/CICBA/DSpace/blob/dc16340e6198ab5dc1897697cb84c0cb2390502a/dspace/config/dspace.cfg#L1240-L1244):
```
webui.supported.locales = es, en, pt
``` 

### Idioma para metadatos

#### I18n en input-forms.xml