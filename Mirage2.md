Pequeña guía sobre la instalacion de dependencias y compilacion del proyecto ```dspace-xmlui-mirage2```. La documentacion completa se encuentra en https://github.com/DSpace/DSpace/tree/master/dspace-xmlui-mirage2#introduction.

### Dependencias
**Mirage 2** hace uso de dos importantes dependencias: [Node.js](https://nodejs.org/) y [Ruby](https://www.ruby-lang.org/). Esto se debe a que utiliza un conjunto de librerías que dependen de ellas para el desarrollo de este nuevo tema:
```
NodeJS
  |
   --> Bower
  |
   --> Grunt
  |
   --> HandleBars, Modernizr, etc
Ruby
  |
   --> Sass
  |
   --> Compass
```

#### [!] Leer antes de continuar [!]
* **El usuario utilizado durante la instalación tiene que pertenecer al grupo `sudoer`**. Este es un requerimiento para poder instalar `rvm`.

#### Instalación de dependencias
*  ```curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.7/install.sh | bash```
* Cerrar y abrir nuevamente la terminal
* ```nvm install 6.7.0 && nvm alias default 6.7.0```

> Si aparece el siguiente error:
```nvm is not compatible with the npm config "prefix" option: currently set to "~/.nvm/versions/node/v6.7.0"```
ejecutar: ```nvm use --delete-prefix v6.7.0```

* ```npm install -g bower && npm install -g grunt && npm install -g grunt-cli```
* ```curl -sSL https://get.rvm.io | bash -s stable --ruby``` 

> Si aparece el siguiente error: 
  ```gpg: Can't check signature: No public key```
  ejecutar:  ```gpg2 --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3```
 y luego volver a ejecutar el comando anterior. *Si el comando gpg2 anterior falla*, ejecutar:
```curl -sSL https://rvm.io/mpapis.asc | sudo gpg2 --import```, y luego volver a ejecutar el comando de instalación de rvm.

**NOTA**: *es necesario ejecutar este comando con un usuario que pertenezca a `sudoers` debido a que durante la instalación necesita instalar algunas dependencias en el sistema para que `rvm` se instale correctamente. (P.e. aparecerá un mensaje como el siguiente :`Installing required packages: gawk, g++, gcc, make, libc6-dev, libreadline6-dev, zlib1g-dev, libssl-dev, libyaml-dev, libsqlite3-dev, sqlite3, autoconf, libgmp-dev, libgdbm-dev, libncurses5-dev, automake, libtool, bison, pkg-config, libffi-dev`).*

* Cerrar la termina actual, volver a abrila y ejecutar ```rvm list```. Fijarse que versión de ruby aparece en el output (p.e. imagenemos que diga **ext-ruby-2.2.5-p319**).
*  Ejecutar el comando ```rvm --default use $ruby_version``` (donde dice ```$ruby_version``` habria que poner la version de ruby que en el paso anterior nos salió en el output).

> Si aparece el siguiente eror:
```RVM is not a function, selecting rubies with 'rvm use ...' will not work.```, configurar la terminal previamente como una "Login Shell" (fijarse en https://rvm.io/integration/gnome-terminal). Luego ejecutar el paso anterior nuevamente.

* ```gem install sass -v 3.3.14 && gem install compass -v 1.0.1```

#### Instalación de Mirage2
Para habilitar e instalar el tema de Mirage2 hay que configurar el archivo `dspace/config/xmlui.xconf`:

1. Deshabilitar el tema actual mediante su comentado.
2. Habilitar Mirage2 **agregando** la siguiente línea en la sección `<theme` de este archivo
```xml
<!-- Mirage2 Theme-->
<theme name="Mirage 2" regex=".*" path="Mirage2/" />
```
> **ATENCIÓN**: No subir este archivo modificado a Gihthub!

#### Compilación del tema
Tanto como para la primera compilacion como para posteriores compilaciones debido a cambios en el código, es necesario ejecutar el siguiente comando:
```xml
mvn clean package -Dmirage2.on=true -Dmirage2.deps.included=false -P mirage2_dev
```
El profile **mirage2_dev** sólo es utilizado para nuestro entorno de desarrollo y **NO debe ejecutarse** este profile en un entorno de producción (es decir, hay que *quitarle* el -P).


### Algunos errores no comunes
* ```nvm is not compatible with the npm config "prefix" option: currently set to "~/.nvm/v6.7.0"```

> Si surge este problema, la causa puede ser que se esté seteando mal la variable ```NVM_DIR``` en al archivo ```~/.bashrc```

* Los archivos **\*.json** de los dependencias instaladas por *npm* están **vacíos**, provocando un error durante la compilación de DSpace.

> Si surge este problema es porque algo salió mal durante la instalación de *Nodejs* mediante `nvm`, o durante la instalación del mismo `nvm`. Una posible solución sería (1) desinstalar node mediante `nvm` (2) desinstalar `nvm` eliminando el directorio `~/.nvm`, y (3) reinstalando `nvm` y node mediante `nvm`.