Dentro de las tareas de línea de comandos, existen un conjunto de ellas que necesitan ejecutarse frecuentemente a través del uso de [cronjobs](https://en.wikipedia.org/wiki/Cron#Overview). En sistemas basados en Debian, existen [configuraciones de cronjobs](https://debian-administration.org/article/56/Command_scheduling_with_cron) a distintos niveles, pero en particular, nuestras configuraciones de cronjobs las tendremos *centralizadas* en archivos bajo el directorio `/etc/cron.d/`.

#### ARCHIVO DE CRONJOBS
El sistema ejecutará las cronjobs configuradas bajo el direcotrio `/etc/cron.d/`. Existen 2 archivos de cronjbos cuyo contenido se encuentran en los siguientes archivos:
* [cron.d-backups](https://github.com/CICBA/DSpace/blob/dspace-cic-6.0-rc2.2/dspace/config/cron.d-backups)
* [cron.d-dspace](https://github.com/CICBA/DSpace/blob/dspace-cic-6.0-rc2.2/dspace/config/cron.d-dspace)

#### Tareas de DSpace
Algunas de las tareas ejecutadas desde las cronjobs son las siguientes
* `./bin/dspace packager -d -a -t AIP -e alira@sedici.unlp.edu.ar -u -i 11746/0 $DSPACE_BACKUP_DIR/backups/aip/aip-site.zip`: a través de este comando se generan AIPs una vez por semana de todos los DSpaceObjects del sitio (11746/0).
* `./bin/dspace generate-sitemaps`: a través de este comando actualizamos el arbol de páginas o [sitemap](https://wiki.duraspace.org/display/DSDOC6x/Installing+DSpace#InstallingDSpace-GoogleandHTMLsitemaps) de nuestro sitio para favorecer una mejor indexación del sitio por parte de los motores de búsqueda como Google, Bing, DuckDuckGo, etc.
* `./bin/dspace index-discovery`: a través de este comando se actualiza el índice de búsqueda ('search') con los últimos cambios sobre los DSpaceObjects en el repositorio.
* `./bin/dspace index-discovery -o`: a través de este comando se optimiza el índice de búsqueda.
* `./bin/dspace sub-daily`: a través de este comando se realiza el envío de emails a los usuarios suscriptos a una colección o comunidad.
* `./bin/dspace filter-media -m100 -q`: a través de este comando se ejecutan "silenciosamente" todos los [filters media](https://wiki.duraspace.org/display/DSDOC6x/Mediafilters+for+Transforming+DSpace+Content) configurados en [dspace.cfg](https://github.com/CICBA/DSpace/blob/dspace-cic-6.0-rc2.2/dspace/config/dspace.cfg#L334) sobre los primeros 100 bitstreams pendientes de procesar.
* `./bin/dspace oai import`: a través de este comando se actualiza el índice SOLR utilzado por la aplicación OAI 2.1 ('oai') con los últimos cambios sobre los DSpaceObjects en el repositorio.

Para más información dirigirse a la página sobre las [CLI operations](https://wiki.duraspace.org/display/DSDOC6x/Command+Line+Operations) en la documentación de DSpace.
