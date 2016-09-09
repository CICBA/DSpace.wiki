El [DRI](https://github.com/CICBA/DSpace/wiki/XMLUI#dri) es el documento XML resultante de la aplicación de los Transformers al solicitar una página a DSpace. Estos son utilizados por las páginas XSL para producir el código HTML resultante.

Para obtener el DRI de una página hay que anexar el parámetro **XML** a la URL requerida:
```
http://digital.cic.gba.gob.ar/handle/11746/2176?XML
http://digital.cic.gba.gob.ar/browse?type=subject&XML
http://digital.cic.gba.gob.ar/password-login?XML
```