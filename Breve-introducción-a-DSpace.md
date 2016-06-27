[DSpace](http://dspace.org/) es una plataforma de código abierto que habilita a una organización a:
* capturar y describir material digital usando un módulo de submission y workflow, o una variedad de opciones programáticas de ingesta de items.
* distribuir los activos digitales de una organización sobre la web a través de un sistema de búqueda y obtención
* preservar los activos digitales a largo plazo.

DSpace presenta varias capas, dónde se alojan distintas aplicaciones que implementan sus funcionalidades. La *capa de Aplicación* incluye todas las herramientas que permiten al exterior (usuarios u otros sistemas) hacer uso del repositorio; por ejemplo XMLUI, JSPUI, módulo OAI, SWORD Server, entre otros. La *capa intermedia* mantiene la lógica transversal a todas las aplicaciones y que rige el funcionamiento interno del repositorio. Finalmente la *capa de almacenamiento* se encarga de todas las tareas específicas de guardado y recuperación desde almacenamiento secundario, es decir, bases de datos y sistema de archivos.

Entre sus funcionalidades y características básicas se encuentran:
* Estructuración de contenidos en comunidades y colecciones.
* Búsqueda a texto completo.
* Distintos modos de navegación del repositorio a través de potentes motores de búsqueda.
* Distintos formatos de archivos soportados.
* Mecanismo optimizados para una mejor indexación de los contenidos en la web.
* Administración de metadatos.
* Gestión de Autoridades.
* Administración de licencias (p.e. CreativeCommons) sobre contenidos.
* Integración con URLs persistentes (Handle, DOI, etc.).
* Definición de flujos de carga (Submission y Workflow).
* Interoperabilidad mediante varios protocolos (OAI-PMH, SWORD, etc).
* Administración de usuarios, grupos, y permisos sobre la manipulación y acceso a los contenidos.
* Generación de Estadísticas.
* Provee una REST API para manipulación de contenidos.

Para leer más sobre las funcionalidades soportadas por DSpace, leerel capítulo [Functional Overview](https://wiki.duraspace.org/display/DSDOC4x/Functional+Overview) en documentación oficial.