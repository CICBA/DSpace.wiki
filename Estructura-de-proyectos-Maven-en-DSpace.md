DSpace es una plataforma escrita en JAVA y dividido en una jerarquía de proyectos Maven.

## Directorios importantes en DSpace

Básicamente se tienen 3 directorios principales:
* **directorio de código fuente**
* **directorio de instalación**
* **directorio de aplicaciones o webapps**

Se puede encontrar una descripción detallada de éstos en la sección [Directory and Files](https://wiki.duraspace.org/display/DSDOC6x/Directories+and+Files) en la documentación oficial.

## Proyectos Maven

DSpace es un proyecto maven compuesto de otros subproyectos maven.
![Estructura de proyectos Maven](https://cloud.githubusercontent.com/assets/6214284/23761795/c5b83dfc-04d2-11e7-952b-701059367324.png)

Cada proyecto maven tiene un archivo [pom.xml](https://maven.apache.org/guides/introduction/introduction-to-the-pom.html) asociado, que define la configuración del proyecto: nombre, propiedades, dependencias a librerias, dependencias a otros subproyectos, etc...

#### Overlays

Los [overlays](https://maven.apache.org/plugins/maven-war-plugin/overlays.html) permiten reutilizar y sobreescribir con cambios propios el código de otro proyecto maven. Esto sucede, por ejemplo, entre los proyectos **dspace-xmlui** y **dspace/modules/xmlui** en DSpace.

* Permiten "extender" una aplicación web (war), agregando nuevos elementos o redefiniendo los existentes.
* En maven, se hace overlay siempre que una aplicación web depende de otra aplicación web.
* Maven permite configurar explícitamente el orden en el que se realizará el overlay y qué recursos deben considerarse en el proceso


A modo ilustrativo, se muestra un overlay entre dos proyectos maven:

![maven_overlay_pequena](https://cloud.githubusercontent.com/assets/6214284/23913375/92ba5686-08c1-11e7-8699-a75dea44215b.png)
