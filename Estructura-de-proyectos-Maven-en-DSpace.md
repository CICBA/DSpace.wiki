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