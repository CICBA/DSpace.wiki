Como se vió en la sección [Instalación de CIC-Digital de forma local](https://github.com/CICBA/DSpace/wiki/Instalaci%C3%B3n-de-CIC-Digital-de-forma-local), durante el proceso de instalación, `mvn` y `ant` son dos potentes herramientas utilizadas para compilar código, manejar dependencias hacia librerías, crear directorios de instalación, mover archivos, etc. 

Los pasos básicos para compilar toda la aplicación en nuestro **entorno de desarrollo** son los siguientes:
> **NOTA**: si se utiliza este procedimiento en un _entorno de producción_, previamente debe hacerse un **backup** de la base de datos, y además de cualquier archivo de configuración no versionado.

1- Ejecutar `mvn`.
```
cd [DSpace-SRC]
mvn clean package
```
2- Ejecutar `ant`.
```
cd [DSpace-SRC]/dspace/target/dspace-installer
ant update
```

***

#### Recompilar código mediante `mvn`

Para hacer visible cualquier cambio realizado sobre el proyecto DSpace que vayamos realizando durante el desarrollo, es necesario recompilar la aplicación utilizando la herramiento de linea de comandos llamada `mvn`.
A grandes rasgos, la forma más sencilla de compilar toda la aplicación es:
```properties
#Nos movemos al directorio padre 
cd [DSpace-SRC]
mvn clean package
```
La ejecución de este comando se encarga, entre otras cosas, de lo siguiente:
* Verificar la sintaxis de los archivos de cada proyecto.
* Compilar las clases de cada proyecto en archivos `*.class` bajo el directorio `[proyecto]/target`
* Generar, en cada proyecto, un paquete `.jar` que contiene todo el proyecto empaquetado. Generalmente, estos paquetes pueden ser utilizados por otros proyectos que tengan como dependencia el código del proyecto actual (p.e. el proyecto _dspace-xmlui_ tiene como dependencia el proyecto _dspace-api_).

#### Instalar el código de DSpace mediante `ant`
Luego de compilar el código, se creará el directorio `[DSpace-SRC]/dspace/target/dspace-installer` que contiene los archivos necesarios para instalar DSpace en nuestro sistema. En especial, se encuentra el archivo `build.xml` que contiene la definición de las tareas necesarias para que `ant` instale DSpace. Para ésto, debemos ejecutar lo siguiente:
```properties
# Movernos al directorio del instalador
cd [DSpace-SRC]/dspace/target/dspace-installer
ant update
```
Luego de una exitosa ejecución, tendremos en nuestro directorio [${dspace.dir}](https://github.com/CICBA/DSpace/blob/15f6e06892a14f6647c887e1b4b8676ddb4469f9/dspace/config/local.cfg.EXAMPLE#L31) (generalmente `[DSpace-SRC]/install`) todo el código correctamente instalado.

#### (Opcional) Liberar espacio luego de la instalación
Al ejecutar `ant update`, una de las sub-tareas que realiza durante su ejecución es realizar un `backup` de algunos directorios que estaban en el directorio de instalación (lib.bak-*, etc.bak-*, webapps.bak-*, bin.bak-*). A medida que realizamos varias actualizaciones mediante `ant`, se van generando de forma acumulativa ya que corresponden a distintas fechas, y van ocupando un excesivo espacio.

En un **entorno de producción**, los backups son útiles por si algo sale mal durante el proceso de actualización, ya que podemos reutilizarlos para volver hacia atrás y solventar cualquier inconveniente rápidamente. En cambio, en un **entorno de desarrollo**, los backups lo único que hacen es ocupar espacio útil.

Para eliminar estos directorios de backup ejecutar:
```
cd [dspace-src]/dspace/target/dspace-installer
ant clean_backups
```