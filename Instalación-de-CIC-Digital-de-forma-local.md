En ésta pagina se describe cómo instalar CICBA-DSpace en su entorno de desarrollo local.

### Requisitos del software

Los siguientes son los requisitos comúnes de DSpace en su [v5.5](https://wiki.duraspace.org/display/DSDOC5x/Installing+DSpace#InstallingDSpace-PrerequisiteSoftware) y en su [v6.0](https://wiki.duraspace.org/display/DSDOC6x/Installing+DSpace#InstallingDSpace-PrerequisiteSoftware). Antes de instalar CICBA-DSpace, verificar cuál es la última sincronización con DSpace/DSpace para instalar las dependencias correctas, p.e. el release [CICBA-DSpace v5.5.0](https://github.com/CICBA/DSpace/releases/tag/dspace-cic-5.5.0) está basado en DSpace v5.5, y el release de CICBA-DSpace v6.0 está basado en DSpace v6.0. 

* Sistema Operativo Unix-like
* Oracle Java JDK 8 (ó OpenJDK 8)
  * Configurarlo desde Eclipse.
  * IMPORTANTE: si se instala la _OpenJDK_, instalar el paquete openjdk-8-jdk (_no_ instalar openjdk-8-jre, ya que necesitamos el paquete para desarrollo).
* Apache Maven 3.0.5+
  * JDK 1.6 o superior
  * Internet Connection
* Apache Ant 1.8+
* PostgreSQL 9.4 o superior
  * A partir de DSpace 6.x se necesita esta versión de PostgreSQL para poder instalar [pgcrypto](https://www.postgresql.org/docs/9.4/static/pgcrypto.html) en la base de datos.
* Tomcat 8.x
  * Tener en cuenta que algunas versiones de Tomcat ocasionan algunos [problemas](https://wiki.duraspace.org/display/DSDOC6x/Installing+DSpace#InstallingDSpace-ServletEngine(ApacheTomcat7orlater,Jetty,CauchoResinorequivalent)) en DSpace.

### Instalación de CICBA-DSpace

La mayoría de estos pasos de instalación son comunes a versiones previas y posteriores a CICBA-DSpace v6.0, sin embargo existen algunas diferencias.

> Constantes:
* _[dspace-source]_ → Directorio donde se descomprimió/clonó el código fuente de Dspace; por ej: /home/user/dspace/cicba_DSpace_master
* _[dspace]_ → Directorio donde se intalará la versión de desarrollo de CICBA-Dspace a partir del paquete de instalación creado.
* _[tomcat]_ → Directorio de instalación de Tomcat 8.

#### Para versiones CICBA-DSpace v6.0 o mayor

##### (1) Instalación de dependencias
```bash
sudo apt-get update; sudo apt-get install git maven ant openjdk-8-jdk git postgresql-9.4 tomcat8 postgresql-contrib postgresql-contrib-9.4
```

Tener en cuenta que el nombre de algunos paquetes puede variar en distintas distribuciones Linux, además de que pueden cambiar las versiones explícitas en el nombre del paquete.

##### (2) Obtener el código fuente

Para poder obtener el código fuente hay 2 alternativas.

a) Descargar y descomprimir el .zip con los archivos del repositorio de CICBA en Github, en el directorio [dspace-source]. Tener en cuenta que esta forma de conseguir el código fuente no nos sirve para el desarrollo a través de GIT.    

b) Crear el directorio [dspace-source] y hacer un clone del repositorio [CICBA/DSpace](https://github.com/CICBA/DSpace.git) en Github
```bash
~$ mkdir [dspace-source]
~$ cd [dspace-source]
~$ git clone https://github.com/CICBA/DSpace.git
```
Mediante esta forma, podemos mantener sincronizado el código con el repositorio remoto https://github.com/CICBA/DSpace.git a través de GIT.

##### (3) Preparación de la BBDD

Se crea un usuario en PostgreSQL que accederá a la base de datos de DSpace. En este caso de ejemplo, el usuario se llama _"dspace_user"_
```bash
~$ sudo su -c "createuser -d -P -R -S dspace_user" postgres
#Enter password for new role:
#Enter it again:
```

##### (4) Crear la BBDD

Se crea la base de datos en PostgreSQL que usará DSpace. El dueño de la misma es _"dspace_user"_.
```bash
~$ sudo su -c "createdb -U dspace_user -O dspace_user -E UNICODE dspace_cic -h localhost" postgres
#password (de dspace_user)
```
Luego instalamos *pgcrypto* (sólo necesario para DSpace v6.0 o +)
```bash
# Login to the database as a superuser, and enable the pgcrypto extension on this database
psql -U postgres -h localhost dspace_cic -c "CREATE EXTENSION pgcrypto;"
```

*NOTA*: notar que las relaciones/tablas en la BBDD se crean (automáticamente) cuando se inicia por primera vez la aplicación de DSpace.

##### (5) Crear el directorio de instalación de Dspace

El directorio de instalación de DSpace contendrá todo el código de DSpace ya montado, con las dependencias resueltas y configurado, luego de ejecutar maven.
```bash
~$ cd [dspace-source]
~$ mkdir install
```

##### (6) Crear y configurar el archivo **local.cfg**

En este archivo se colocan todas las configuraciones propias de la instancia actual de DSpace, por ejemplo: los datos de conexión a la base de datos, la dirección donde levantaremos DSpace, la configuración del servidor de correo para enviar correos desde la aplicación, etc. Este archivo no se encuentra versionado, por lo que para crearlo debemos hacer los siguiente:
```bash
cd [dspace-source]
cp local.cfg.EXAMPLE local.cfg
### Luego debemos editar este archivo con nuestras configuraciones particulares
```
Para más información ir a la [documentación de DSpace](https://wiki.duraspace.org/display/DSDOC6x/Configuration+Reference#ConfigurationReference-Thelocal.cfgConfigurationPropertiesFile).

##### (7) Construir el paquete de instalación

Ahora se prosigue construir el instalador de DSpace. Simplemente se ejecutan los siguientes parámetros.

```bash
~$ cd [dspace-source]
~$ mvn package
```

> Si hay problemas en ésta etapa (puede ser que salte [esta excepción maven](https://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException)), puede llegar a ser que maven NO está usando la JDK correcta (aunque cuando se ejecute <code>java -version</code> si se indique la versión correcta). En Dspace v6 se necesita instalar la *Java JDK 7* cómo requerimiento mínimo.
Si se tiene un problema similar al de éste [enlace](http://stackoverflow.com/questions/13752519/how-to-change-maven-java-home), ejecutar la siguiente linea:
```bash
~$ JAVA_HOME=path_to_jdk_8 mvn package
```

Ésto permitirá que durante el tiempo de ejecución de <code>mvn</code> se utilice la JDK indicada en la variable de entorno *JAVA_HOME* (p.e. _/usr/lib/jvm/java-1.8.0-openjdk-i386/_).

**NOTA**: el directorio al que apunta *JAVA_HOME* debe ser el del entorno del desarrollo de java (es decir, debe contener todas las herramientas disponibles en JRE, como _tools.jar_).

##### (8) Instalar el fuente de CICBA-DSpace

Ahora se procede a instalar CICBA-DSpace a partir del instalador, que se encuentra en el directorio _[dspace-source]/dspace/target/dspace-installer_. 
```bash
~$ cd [dspace-source]/dspace/target/dspace-installer
~$ ant fresh_install
```
En éste paso se ejecuta la orden <code>ant fresh_install</code> definida en el archivo **build.xml** en _[dspace-source]/dspace/target/dspace-installer_.

##### (9) Importar metadatos a la registry

Como CIC-Digital define algunos metadatos que no vienen con los instalados por defecto por DSpace, es necesario importarlos luego de la instalación de la aplicación, y así evitar futuros errores en la aplicación. Para importarlos, hay que ejecutar lo siguiente:
``` bash
~$ cd [dspace]/bin
~$ ./dspace registry-loader -metadata ../config/registries/cic-types.xml
```

##### (10) Configurar Tomcat

Al instalar DSpace, hay que configurar Tomcat para que levante las aplicaciones (DSpace, xoai, Solr, sword, lni, etc). Añadir dichas configuraciones en _[tomcat]/conf/Catalina/localhost_; cada configuración debe ser un archivo XML independiente. Leer la [documentación relacionada](https://tomcat.apache.org/tomcat-8.0-doc/config/context.html#Defining_a_context) en Apache Tomcat para mas información.

P.e.: para levantar DSpace crear el siguente XML (llamado p.e. _dspace.xml_):
```xml
    <?xml version='1.0'?>
    <Context path="/${context_name}" docBase="[dspace]/webapps/xmlui"/>
```

P.e: para levantar SOLR
```xml
<?xml version='1.0'?>
<Context
    path="/${context_name}" /* Cualquiera que querramos para acceder a SOLR*/
    docBase="[dspace]/webapps/solr"/>
```

El **_context_name_** corresponde a la ruta luego de la dirección del servidor. P.e. si el nombre de contexto es _xmlui_cic_, entonces la ruta completa a la aplicación XMLUI sería _http://localhost:8080/xmlui_cic_.

##### (11) Crear una cuenta de administrador DSpace inicial
```bash
~$ [dspace]/bin/dspace create-administrator
```

#### Para versiones **anteriores** a CICBA-DSpace v6.0

En versiones previas a CICBA-DSpace v6.0 algunas cuestiones varían durante la instalación.

##### (6) Configurar el archivo build.properties

Configurar todas las variables de éste archivo, que se encuentra en _[dspace-source]/build.properties_.
Para una mejor referencia ir a la [Wiki de DSpace](https://wiki.duraspace.org/display/DSDOC5x/Configuration+Reference#ConfigurationReference-Thebuild.propertiesConfigurationPropertiesFile).

---------------------
### Configuraciones especiales en Tomcat

Cuando instalamos Tomcat como un paquete del sistema, es necesario realizar un par de configuraciones previas a utilizar DSpace. Para mśa información leer [Configuración por defecto en Tomcat](https://github.com/CICBA/DSpace/wiki/Configuraci%C3%B3n-por-defecto-en-Tomcat).

---------------------

### Algunas Configuraciones GIT
Las siguientes son algunas configuraciones de nuestro repositorio git que pueden servirnos para tener un mejor esquema de trabajo.

##### user.name y user.email
Configura el nombre de usuario y tu email para que git asocie automáticamente los commits realizados con el  usuario configurado.
```bash
~$ cd [dspace-source]
~$ git config --local user.name <your_name>
~$ git config --local user.email <your_email>
```

##### push.default
Configurar git para asegurarnos que cada vez que se realice un <code>git push</code> se envíen los cambios relativos a la rama actual, y no a todas las ramas del repositorio (comportamiento implícito en las primeras versiones de git).
```bash
~$ cd [dspace-source]
~$ git config --local push.default simple
```

##### core.editor
Con esta configuración podremos decirle a git que cada vez que vaya a escribir el mensaje de un <code>git commit</code>, nos habra un editor de consola de nuestra preferencia. Por defecto usa _vi_. Si queremos cambiar el editor a _nano_, ejecutamos lo siguiente:
```bash
~$ cd [dspace-source]
~$ git config --local core.editor nano
``` 
##### branch.master.rebase
Para favorecer un ambiente de trabajo ordenado, vamos a configurar nuestro repositorio local para que siempre que hagamos un <code>git pull</code> se realice un <code>git rebase</code> automáticamente. De esta manera, git tratará de hacer un _rebase_ de nuestros commits locales sobre los commits recientemente traídos por el _pull_. ([Fuente](http://viget.com/extend/only-you-can-prevent-git-merge-commits)).

```bash
~$ cd [dspace-source]
~$ git config --local branch.master.rebase true
```
Ejecutando este comando git modificamos la configuración local en [dspace-source]/git/config.