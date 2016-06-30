El entorno de desarrollo es una de las cuestiones más importantes a considerar cuando se trabaja, ya que puede facilitarnos mucho las tareas de desarrollo, testing y colaboración. Un *entorno de desarrollo integrado* ([IDE](https://en.wikipedia.org/wiki/Integrated_development_environment))
es la herramienta que nos provee todas estas facilidades que requerimos, consistiendo básicamente en un editor de código fuente, compilación automática y debugger. Los IDEs mas avanzados tienen intérpretes integrados, herramientas para [VCS](https://en.wikipedia.org/wiki/Version_control_system), exploradores de clases, objetos, jerarquía de clases, de invocaciones en el código, herramientas de refactoring, entre otras cosas. 

### Eclipse IDE

[Eclipse](https://www.eclipse.org/) es un IDE mayormente usado por programadores JAVA. Contiene un workspace base y un extensible sistema de plug-in para la personalización del entorno. Eclipse está escrito maoritariamente en Java y su principal uso es el desarrollo de aplicaciones JAVA, pero puede ser usado para desarrollar aplicaciones en otros lenguajes de programación (Perl, PHP, Prolog, Python, Ruby, etc.) a través del uso de plugins.

Eclipse posee algunas variantes para el desarrollo en JAVA:
* _Eclipse IDE for Java EE Developers_: entorno orientado mas que nada para el desarrollo de aplicaciones web.
* _Eclipse IDE for Java Developers_: entorno básico para aplicaciones mas simples.

Podremos utilizar cualquiera de los dos entorno, sin embargo, el primero viene con ciertos paquetes instalados por defecto que nos será útiles, por ejemplo, herramientas para el desarrollo en JavaScript, entre varias mas.

##### Instalación

Para instalar Eclipse disponemos de distintas opciones, entre ellas:

* **Instalar desde consola**: Instalar (o desinstalar) desde consola usando el gestor de paquetes es una de las formas más fáciles de instalarlo, pero tenemos la contra de que la aplicación se distribuye en varios lugares del sistema.
```bash
~$ sudo apt-get install eclipse
```
* **Instalar descargando el paquete**: también se puede descargar o el instalador o el paquete completo de la última versión de eclipse en su [página de descargas](https://www.eclipse.org/downloads/eclipse-packages/). Si obtenemos el paquete completo, tendremos que descomprimir el archivo descargado y ya estaría listo para usarse. Con esta opcion localizamos todo el código en el directorio de nuestra preferencia.
```bash
~$ wget <url_to_eclipse_package>
~$ tar -xvf <eclipse_package>
~$ ./eclipse/eclipse
```

##### Plugin de Tomcat

Eclipse puede integrarse con un servidor web local, de tal forma de levantar aplicaciones que residen en éste, pudiéndo iniciarlo, reiniciarlo y pararlo desde el IDE, además de visualizar cualquier mensaje de log relativo a la actividad en el servidor. Cualquiera de los GUI existentes en DSpace (XMLUI y JSPUI) son aplicaciones web Java y, por lo tanto, deben levantarse en un web container como [Apache Tomcat](https://tomcat.apache.org/) que soporte código Java.

Para levantar Tomcat desde Eclipse, existen 2 maneras: la primera es [configurar un server runtime para Tomcat](http://help.eclipse.org/kepler/index.jsp?topic=%2Forg.eclipse.jst.server.ui.doc.user%2Ftopics%2Ftwtomprf.html), y la segunda aún mas simple es instalar el _Eclipse Tomcat Plugin_.

El **Eclipse Tomcat Plugin** es un controlador simple que permite iniciar, reiniciar y parar una instancia de Tomcat. Para poder instalarlo, habría que:

1. Agregar el repositorio <code>http://tomcatplugin.sf.net/update</code> como un nuevo respositorio en la sección de _Help->Install New Software_ en Eclipse (Para agregar un nuevo "Software Site" en eclipse, leer ésta [guía]( http://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-128.htm.))
2. Luego, en el input de búsqueda, escribir _Eclipse Tomcat Plugin_.
3. Seleccionar el resultado de la búsqueda, y seguir los pasos de instalación.

Una vez instalado, es necesario referenciar la instancia dónde tenemos instalados Tomcat. Para realizar ésto, ir al menu _Window > Preferences_, ir al panel _Tomcat_. En este panel configurar lo siguiente:
* Seleccionar la versión de Tomcat que estamos utilizando (p.e. _Version 8.x_).
* Indicar dónde se encuentra el *Tomcat home* (si tomcat se instaló usando apt-get, entonces el home es /usr/share/tomcatX).
* Seleccionar el _Context Declaration Mode_: cómo XMLUI se instaló como contexto de Catalina, entonces seleccionar _Context files_.

![tomcat_plugin_panel](http://i570.photobucket.com/albums/ss142/adornofacundo/tomcat_plugin_zpsykqnf3lt.png)

##### Configurando Eclipse

Al iniciar por primera vez eclipse, se nos preguntará dónde queremos crear nuestro workspace. En éste se guardarán información relativa a eclipse, como configuraciones y demás. No es necesario que sea el directorio donde se encuentra el repositorio git de CICBA-DSpace, sino que puede ser cualquier directorio en nuestro filesystem.

![seleccionar_eclipse_workspace](http://i570.photobucket.com/albums/ss142/adornofacundo/eclipse_select_workspace_zpskyrhk0so.png)

Luego, tendremos que importar los [proyectos de DSpace](https://github.com/CICBA/DSpace/wiki/Estructura-de-Proyecto-DSpace) sobre los que nos interese trabajar. Para esto usamos la opción *Import* en el tab de _Package Explorer_. Seleccionamos sólo aquellos proyectos sobre los que queremos desarrollar, por ejemplo: dspace-xmlui, dspace-api, etc.

1. Sobre el panel _Package Explorer_, abrir el menú contextual y seleccionar **Import**.
2. Seleccionar _Maven > Existing Maven Projects_.
3. En el input _Root Directory_ localizar el directorio base sobre el que se encuentra el fuente de DSpace. Luego dejar seleccionado todos los proyectos reconocidos, o importar sólo aquellos sobre los que vamos a desarrollar.
4. El siguiente paso es esperar a que Eclipse termine de configurar los proyectos y baje cualquier dependencia restante.


![Import_Menu_eclipse](http://i570.photobucket.com/albums/ss142/adornofacundo/Import_menu_eclipse_zpsj2oq5sj9.png)

Luego, podremos visualizar en nuestro _Package Explorer_ todos los proyectos Maven importados.

##### Atajos Eclipse

Eclipse cuenta con varias combinaciones de teclas que permiten un desarrollo más rápido. Para ver una lista completa de todos los atajos, ver esta página en [eclipse shortcuts](https://www.shortcutworld.com/shortcuts.php?l=en&p=win&application=Eclipse). 

### Otras opciones de IDEs

Una amplia [lista de IDEs](https://en.wikibooks.org/wiki/Java_Programming/Java_IDEs) pueden elegirse a la hora de desarrollar en JAVA, entre ellas:
* [NetBeans](https://netbeans.org/)
* [IntelliJ IDEA](https://www.jetbrains.com/idea/)
* [BlueJ](http://www.bluej.org/about.html)