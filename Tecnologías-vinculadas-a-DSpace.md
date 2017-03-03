DSpace es un proyecto Maven escrito mayoritariamente en el lenguaje de programación JAVA. Se divide en varios subproyectos, y generalmente cada uno se corresponde con una aplicación en DSpace.

## Capas en DSpace
DSpace se divide en varias capas donde se alojan distintas aplicaciones que implementan sus funcionalidades. La *capa de Aplicación* incluye todas las herramientas que permiten al exterior (usuarios u otros sistemas) hacer uso del repositorio; por ejemplo XMLUI, JSPUI, módulo OAI, SWORD Server, entre otros. La *capa de lógica de negocios* mantiene la lógica transversal a todas las aplicaciones y que rige el funcionamiento interno del repositorio, estando representada por la API de DSpace. Finalmente la *capa de almacenamiento* se encarga de todas las tareas específicas de guardado y recuperación desde almacenamiento secundario, es decir, bases de datos y sistema de archivos.

A partir de DSpace 6.X se realizó un refactoring de toda su API de tal forma de integrar [Hibernate](http://hibernate.org/) y mejorar la estructura del código, separando aún mejor las responsabilidades en cada capa; p.e. existían muchos casos dónde estaba mezclado código SQL en los elementos pertenecientes a la 'capa de lógica de negocios'. Debido a cuestiones como éstas, se transformó la API de DSpace en una [API basada en Servicios](https://wiki.duraspace.org/display/DSPACE/DSpace+Service+based+api#DSpaceServicebasedapi-Servicebasedapi), dividiéndola en las siguientes partes:
* **Capa de Servicios**: esta capa es totalmente pública y puede ser utilizada por la Capa de Aplicación. Se divide en 2 _subcapas_:
 * _Servicios basados en la base de datos_: servicios que darán acceso a operaciones CRUD sobre los objetos en base de datos y a operaciones propias de la lógica de cada objeto. Las operaciones CRUD son delegadas a objetos DAO que implemente estas operaciones, evitando concentrar código de base de datos en esta capa.
 * _Servicios de la capa de negocios_: servicios que se corresponden a los antiguos *Managers* en DSpace (p.e. AuthorizationManager).
* **Capa de acceso a la base de datos**: esta capa sólo puede ser accedida únicamente desde alguna de los servicios anteriores, y está habitada por objetos que implementan [interfaces DAO](https://en.wikipedia.org/wiki/Data_access_object) para acceder a la base de datos. Gracias al uso de esta capa se puede configurar la aplicación con distintos ORMs (no sólo Hibernate) y distintos motores de base de datos (responsabilidad del ORM utilizado). 
* **Objetos de base de datos**: estos son objetos que se corresponden unívocamente con las tablas en la base de datos, y sólo tienen métodos getters y setters sobre las columnas de las tablas.

## Tecnologias
**- Intefaz gráfica**: actualmente, DSpace posee dos alternativas para la implementación de la GUI: XMLUI y JSPUI. [XMLUI](https://wiki.duraspace.org/display/DSDOC5x/XMLUI+Configuration+and+Customization) está basado en el framework de aplicaciones web llamado [Apache Cocoon](https://en.wikipedia.org/wiki/Apache_Cocoon), y se divide en capas (estilos, temas y aspectos) que permiten su extensión y modularización mediante el uso de distintos archivos XML. [JSPUI](https://wiki.duraspace.org/display/DSDOC5x/JSPUI+Configuration+and+Customization) está basado en [JavaServer Pages](https://en.wikipedia.org/wiki/JavaServer_Pages), y utiliza JavaServlets para manejar la lógica de negocio y distintas páginas JSP que producen la vista en HTML para el usuario final.
A comienzos del 2016 se comenzó a desarrollar la [nueva interfaz de DSpace](http://www.slideshare.net/tdonohue/introducing-the-new-dspace-user-interface), basada en Angular2.

**- Base de datos**: para almacenar los datos que día a día se van generando mediante el uso de la aplicación, se utiliza algún DBMS soportado ([PostgreSQL](https://en.wikipedia.org/wiki/PostgreSQL), [Oracle MySQL](https://en.wikipedia.org/wiki/MySQL)) para gestionar una base de datos relacional. En la base de datos creada por DSpace se guardan todos los datos correspondientes al modelo de DSpace: Colecciones, Comunidades, Ítems, Usuarios, Grupos de Usuarios, Bitstreams, Bundles, Permisos, Envíos, etc.

**- Indexación**: asimismo, DSpace ofrece la posibilidad de usar un motor de indexación para realizar búsquedas sobre el repositorio ([Apache Solr](https://en.wikipedia.org/wiki/Apache_Solr) o [ElasticSearch](https://en.wikipedia.org/wiki/Elasticsearch)[deprecated en DSpace 6.X]). Cualquiera de estos motores ofrece características como búsquedas a texto completo (full-text search), resaltado de búsquedas (hit highlighting), búsquedas facetadas (faceted search), indexación en tiempo real, caché, así como una interfaz para su administración y una API REST.

**- Compilación e instalación**: Para compilar los distintos proyectos que componen a DSpace, es necesario disponer de [Apache Maven](https://en.wikipedia.org/wiki/Apache_Maven), el cual se encarga de resolver las dependencias de librerías y módulos, de ordenar los proyectos a compilar y de armar los paquetes finales, como WAR o JAR.

Luego, se usan estos paquetes creados por maven para efectuar los procedimientos sobre la instalación final usando [Apache Ant](https://en.wikipedia.org/wiki/Apache_Ant). Ant se ocupa de tareas como migración de base de datos, test, instalación, actualización, entre otras tareas.

### Tecnologías utilizadas en CIC-Digital

En CIC-Digital se decidió utilizar la siguiente combinación de tecnologías para trabajar con DSpace:
* **XMLUI** para la interfaz gráfica.
* **PostgreSQL** como DBMS.
* **Apache Solr** como motor de indexación.

***

Para saber más acerca de las distintos componentes en DSpace leer el capítulo [Architechture](https://wiki.duraspace.org/display/DSDOC6x/Architecture) en la wiki de DSpace.

