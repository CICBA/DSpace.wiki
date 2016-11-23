Si se quiere que SOLR sea accesible desde una **red confiable** (por ejemplo, la red de máquinas que trabajan en el desarrollo y mantenimiento del repositorio), es necesario configurar SOLR adecuadamente.
> Es **[!] importante [!]** tener en cuenta que hay que restringir el acceso a la ruta hacia SOLR (por ejemplo /solr) desde la configuración del proxy reverso (p.e. desde Apache HTTPD).

### Modificar el archivo **web.xml** de la aplicación SOLR

El frontend de SOLR en DSpace es una aplicación Servlet. Los servlets utilizan un archivo llamado [web.xml](https://cloud.google.com/appengine/docs/java/config/webxml) para determinar los mapeos de URL y las restricciones o filtros que se aplican a ellos. Esta aplicación tiene configurado el filtro [LocalHostRestrictionFilter.java](https://github.com/CICBA/DSpace/blob/master/dspace-solr/src/main/java/org/dspace/solr/filters/LocalHostRestrictionFilter.java#L34-L51) en la sección `<filter-mapping>`, que restringue el acceso a la misma desde cualquier IP que no sea local, esto se realiza en el archivo (ver archivo [dspace-solr/src/main/webapp/WEB-INF/web.xml](https://github.com/CICBA/DSpace/blob/master/dspace-solr/src/main/webapp/WEB-INF/web.xml#L86-L89)). 

Para que el acceso externo funcione, hay que comentar este filtro desde la aplicación en el directorio de instalación (o si se quiere hacerlo de forma definitiva hay que modificar el **web.xml** en el proyecto `dspace-solr`):
```xml
<!--
  <filter-mapping>
      <filter-name>LocalHostRestrictionFilter</filter-name>
      <url-pattern>/*</url-pattern>
  </filter-mapping>
-->
```