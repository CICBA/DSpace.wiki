DSpace es un proyecto Maven escrito mayoritariamente en el lenguaje de programación JAVA. Se divide en varios subproyectos, y generalmente cada uno se corresponde con una aplicación en DSpace.

DSpace se divide en varias capas donde se alojan distintas aplicaciones que implementan sus funcionalidades. La *capa de Aplicación* incluye todas las herramientas que permiten al exterior (usuarios u otros sistemas) hacer uso del repositorio; por ejemplo XMLUI, JSPUI, módulo OAI, SWORD Server, entre otros. La *capa intermedia* mantiene la lógica transversal a todas las aplicaciones y que rige el funcionamiento interno del repositorio. Finalmente la *capa de almacenamiento* se encarga de todas las tareas específicas de guardado y recuperación desde almacenamiento secundario, es decir, bases de datos y sistema de archivos.

Actualmente, DSpace posee dos alternativas para la implementación de la GUI: XMLUI y JSPUI. [XMLUI](https://wiki.duraspace.org/display/DSDOC5x/XMLUI+Configuration+and+Customization) está basado en el framework de aplicaciones web llamado [Apache Cocoon](https://en.wikipedia.org/wiki/Apache_Cocoon), y se divide en capas (estilos, temas y aspectos) que permiten su extensión y modularización mediante el uso de distintos archivos XML. [JSPUI](https://wiki.duraspace.org/display/DSDOC5x/JSPUI+Configuration+and+Customization) está basado en [JavaServer Pages](https://en.wikipedia.org/wiki/JavaServer_Pages), y utiliza JavaServlets para manejar la lógica de negocio y distintas páginas JSP que producen la vista en HTML para el usuario final.
A comienzos del 2016 se comenzó a desarrollar la [nueva interfaz de DSpace](http://www.slideshare.net/tdonohue/introducing-the-new-dspace-user-interface), basada en Angular2.

Para almacenar los datos que día a día se van generando mediante el uso de la aplicación, se utiliza algún DBMS soportado ([PostgreSQL](https://en.wikipedia.org/wiki/PostgreSQL), [Oracle MySQL](https://en.wikipedia.org/wiki/MySQL)) para gestionar una base de datos relacionales. En la base de datos creada por DSpace se guardan todos los datos correspondientes al modelo de DSpace: Colecciones, Comunidades, Ítems, Usuarios, Grupos de Usuarios, Bitstreams, Bundles, Permisos, Envíos, etc.

Asimismo, DSpace ofrece la posibilidad de usar un motor de indexación para realizar búsquedas sobre el repositorio ([Apache Solr](https://en.wikipedia.org/wiki/Apache_Solr) o [ElasticSearch](https://en.wikipedia.org/wiki/Elasticsearch)[deprecated en DSpace 6.X]). Cualquiera de estos motores ofrece características como búsquedas a texto completo (full-text search), resaltado de búsquedas (hit highlighting), búsquedas facetadas (faceted search), indexación en tiempo real, caché, así como una interfaz para su administración y una API REST.

Para compilar los distintos proyectos que componen a DSpace, es necesario disponer de [Apache Maven](https://en.wikipedia.org/wiki/Apache_Maven), el cual se encarga de resolver las dependencias de librerías y módulos, de ordenar los proyectos a compilar y de armar los paquetes finales, como WAR o JAR.

Luego, se usan estos paquetes creados por maven para efectuar los procedimientos sobre la instalación final usando [Apache Ant](https://en.wikipedia.org/wiki/Apache_Ant). Ant se ocupa de tareas como migración de base de datos, test, instalación, actualización, entre otras tareas.

### Tecnologías utilizadas en CIC-Digital

En CIC-Digital se decidió utilizar la siguiente combinación de tecnologías para trabajar con DSpace:
* **XMLUI** para la interfaz gráfica.
* **PostgreSQL** como DBMS.
* **Apache Solr** como motor de indexación.

***

Para saber más acerca de las distintos componentes en DSpace leer el capítulo [Architechture](https://wiki.duraspace.org/display/DSDOC5x/Architecture) en la wiki de DSpace.



