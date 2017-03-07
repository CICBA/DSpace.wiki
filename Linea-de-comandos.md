> Todas las acciones por línea de comandos deben ejecutarse en el directorio de instalación de DSpace, y no en el directorio del código fuente.

## Agregar un nuevo usuario
- Nuevo **Administrador** del sistema
```bash
./bin/dspace create-administrator
```
- Nuevo usuario común
```bash
./bin/dspace user --add -l es -g Nombre -s Apellido -m email@dominio.com -p <password>
```
## Testear configuración de email
```bash
./bin/dspace test-email
```
## Re-indexar cores discovery y oai
#### Discovery
Ante cambios en la configuración de Discovery, es necesario reconstruir todo el índice...
```bash
./bin/dspace index-discovery -bos
```
Sino simplemente basta con actualizarlo (sin parámetros `-bos`)
```bash
./bin/dspace index-discovery
```
#### OAI
Ante cambios en el código de la aplicación OAI, es necesario reconstruir todo el índice...
```bash
./bin/dspace oai import -co
```
Sino simplemente basta con actualizarlo (sin los parámetros `-co`)
```bash
./bin/dspace oai import
```
## Cargar nuevos metadatos al sistema
Para modificar la [registry de metadatos](https://wiki.duraspace.org/display/DSDOC6x/Metadata+and+Bitstream+Format+Registries) en DSpace
```bash
./bin/dspace registry-loader -metadata /path/to/new-metadata.xml
```

***
Para una guía completa de todas las operaciones posibles a ejecutar desde línea de comandos, leer la [documentación oficial](https://wiki.duraspace.org/display/DSDOC6x/Command+Line+Operations) en DSpace.
