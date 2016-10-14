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

#### Instalación de dependencias
1. ```curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.7/install.sh | bash```
2. Cerrar y abrir nuevamente la terminal
3. ```nvm install 6.7.0 && nvm alias default 6.7.0```
4. ```npm install -g bower && npm install -g grunt && npm install -g grunt-cli```
5. ```curl -sSL https://get.rvm.io | bash -s stable --ruby``` 
  de aparecer el siguiente error: 
  ```gpg: Can't check signature: No public key```
  ejecutar:  ```gpg2 --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3```

6. ```gem install sass -v 3.3.14 && gem install compass -v 1.0.1```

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