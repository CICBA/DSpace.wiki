!https://camo.githubusercontent.com/7a93ebd7b99edb2bb9ae0d774b74fd03fce7dcdb/68747470733a2f2f646f63732e676f6f676c652e636f6d2f75633f69643d304239516a46415a50344a76785530704451325253567a4e3356484d266578706f72743d646f776e6c6f6164!:https://digital.cic.gba.gob.ar/

*¡Bienvenidos a CIC-Digital!*

CIC-Digital es el repositorio institucional de código abierto de la Comisión de Investigaciones Científicas de la provincia de Buenos Aires. Está basado en el software de repositorios "más utilizado":http://www.opendoar.org/onechart.php?cID=&ctID=&rtID=&clID=&lID=&potID=&rSoftWareName=&search=&groupby=r.rSoftWareName&orderby=Tally%20DESC&charttype=pie&width=600&height=300&caption=Usage%20of%20Open%20Access%20Repository%20Software%20-%20Worldwide en el mundo: "DSpace":http://dspace.org/. 

h2. Introducción
* "¿Qué es CIC-Digital?":https://github.com/CICBA/DSpace/wiki/¿Qué-es-CIC-Digital%3F
* "¿Qué es un repositorio institucional?":https://github.com/CICBA/DSpace/wiki/¿Qué-es-un-repositorio-institucional%3F

h2. DSpace
** "Breve introducción a DSpace":https://github.com/CICBA/DSpace/wiki/Breve-introducción-a-DSpace
** "Tecnologías vinculadas a DSpace":https://github.com/CICBA/DSpace/wiki/Tecnologías-vinculadas-a-DSpace
** "Estructura de Proyecto DSpace":https://github.com/CICBA/DSpace/wiki/Estructura-de-Proyecto-DSpace

** Instalación de CIC-Digital en el servidor
*** "Configuración por defecto en Tomcat":https://github.com/CICBA/DSpace/wiki/Configuración-por-defecto-en-Tomcat
*** "Configurar Apache HTTPD como proxy reverso":https://github.com/CICBA/DSpace/wiki/Configurar-Apache-HTTPD-como-proxy-reverso
*** "Configurar SOLR para que sea accesible desde el proxy reverso":https://github.com/CICBA/DSpace/wiki/Configurar-SOLR-para-que-sea-accesible-desde-el-proxy-reverso
*** Módulo de autoridades
*** Políticas de backup
*** Cronjobs
*** Servidor Handle

** "Instalación de CIC-Digital de forma local":https://github.com/CICBA/DSpace/wiki/Instalación-de-CIC-Digital-de-forma-local
** "Instalación del entorno de desarrollo [IDE]":https://github.com/CICBA/DSpace/wiki/Instalación-del-entorno-de-desarrollo-(IDE)

** Módulos principales
*** "XMLUI":https://github.com/CICBA/DSpace/wiki/XMLUI
*** "Mirage2":https://github.com/CICBA/DSpace/wiki/Mirage2
*** OAI 2.1
*** "Google Analytics":https://github.com/CICBA/DSpace/wiki/Estadísticas#google-analytics
*** "Estadísticas":https://github.com/CICBA/DSpace/wiki/Estad%C3%ADsticas
**** "Solr Statistics":https://github.com/CICBA/DSpace/wiki/Estadísticas#estadisticas-de-solr
*** Discovery
*** "Embargo":https://github.com/CICBA/DSpace/wiki/Embargo
*** "Authority Management":https://github.com/CICBA/DSpace/wiki/Authority-Management
*** "i18n":https://github.com/CICBA/DSpace/wiki/Internacionalización-(i18n)
*** "Permisos: grupos y usuarios":https://github.com/CICBA/DSpace/wiki/Grupos-en-DSpace

** Ingesta
*** "Submission y Workflow":https://github.com/CICBA/DSpace/wiki/Submission-y-Workflow
*** Workflow en CIC-Digital

** Operaciones comunes
*** "Actualizar aplicación":https://github.com/CICBA/DSpace/wiki/Actualización-de-la-aplicación
**** "Recompilación [maven]":https://github.com/CICBA/DSpace/wiki/Actualización-de-la-aplicación#recompilar-c%C3%B3digo-mediante-mvn
**** "Instalación [ant]":https://github.com/CICBA/DSpace/wiki/Actualización-de-la-aplicación#instalar-el-c%C3%B3digo-de-dspace-mediante-ant
**** "Liberar espacio":https://github.com/CICBA/DSpace/wiki/Actualización-de-la-aplicación#opcional-liberar-espacio-luego-de-la-instalaci%C3%B3n
*** "Alta, baja y modificación de un metadato":https://github.com/CICBA/DSpace/wiki/Alta,-baja-y-modificaci%C3%B3n-de-un-metadato
*** XMLUI
**** "Modificar la vista del item (item-view)":https://github.com/CICBA/DSpace/wiki/Modificar-la-vista-del-item-(item-view)
**** "Modificar la vista de resultados de discovery":https://github.com/CICBA/DSpace/wiki/Modificar-la-vista-de-resultados-de-discovery
**** "Modificar el home":https://github.com/CICBA/DSpace/wiki/Modificar-el-home
**** "Cambiar contenido de páginas estáticas":https://github.com/CICBA/DSpace/wiki/Cambiar-contenido-de-páginas-estáticas
**** "Cómo visualizar el contenido del DRI":https://github.com/CICBA/DSpace/wiki/Cómo-visualizar-el-contenido-del-DRI
**** Agregar un nuevo aspecto
*** "Gestionar flujo de pasos en el Workflow y Submission":https://github.com/CICBA/DSpace/wiki/Gestionar-flujo-de-pasos-en-el-Workflow-y-Submission
**** "Activar/Desactivar Embargo Simple/Avanzado":https://github.com/CICBA/DSpace/wiki/Embargo-simple-y-avanzado
**** "Activar/Desactivar uso de Licencias CC":https://github.com/CICBA/DSpace/wiki/Activar-Desactivar-uso-de-Licencias-CC
*** "Modificar campos del formulario de Submission":https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission
**** "Agregar un nuevo campo":https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#agregar-campo
**** "Restringir por tipología documental":https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#restringir-a-una-tipolog%C3%ADa-documental-en-particular
**** "Hacer un campo obligatorio":https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#configurar-obligatoriedad-del-campo
**** "Configurar visibilidad durante el Submission y Workflow":https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#configurar-carga-para-usuario-de-submission-y-workflow
**** "Hacer un campo repetible":https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#configurar-campo-para-que-sea-repetible
**** "Agregar selector de lenguaje":https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#permitir-seleccionar-el-lenguaje-relativo-al-metadato
**** "Configurar campo como &lt;select&gt;":https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#seleccionar-valores-de-una-lista-desplegable
**** "Configurar authority":https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#hacer-el-campo-controlado-por-autoridad
*** "Gestionar facets de búsqueda":https://github.com/CICBA/DSpace/wiki/Gestionar-facets-de-b%C3%BAsqueda
*** Línea de comandos
**** Agregar un nuevo usuario
**** Testear configuración de email
**** "Cronjobs [backup AIP, backup BBDD, media-filters, indexación Discovery-OAI, sub-daily, checker, checksum-checker]":https://github.com/CICBA/DSpace/wiki/Cronjobs-(backup-AIP,-backup-BBDD,-media-filters,-indexación-Discovery-OAI,-sub-daily,-checker,-checksum-checker)
*** Cómo agregar un nuevo contexto de interoperabilidad OAI
*** "Cómo modificar los mensajes de email":https://github.com/CICBA/DSpace/wiki/Cómo-modificar-los-mensajes-de-email