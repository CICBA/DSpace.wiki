Los **grupos** (Group) en DSpace son entidades que agrupan usuarios (EPerson) y a las que pueden adjudicarseles determinados permisos.

### Anonymous y Administrator

En DSpace existen 2 grupos especiales que siempre vienen configurados por defecto en cualquier instalación. Estos grupo son *Anonymous* y *Administrator*.

* **Anonymous**: este grupo fue [creado especialmente](https://github.com/CICBA/DSpace/blob/dspace-cic-6.0-rc2.2/dspace-api/src/main/java/org/dspace/eperson/Group.java#L37) para contener a todos los usuarios que ingresan a DSpace (que inician sesión o no). Cualquier usuario tiene pertencencia a este grupo, independientemente si pertenece a otros grupos o no. Muchas veces, este grupo sirve para determinar ciertas cuestiones de la aplicación, p.e.: "si (User in Anonymous) entonces --> Hacer Submit a Colección de Autoarchivo".

* **Administrator**: este grupo fue [creado especialmente](https://github.com/CICBA/DSpace/blob/dspace-cic-6.0-rc2.2/dspace-api/src/main/java/org/dspace/eperson/Group.java#L40) para contener a todos los usuarios que son Administradores del Sistema en DSpace. El usuario que pertenezca a este grupo tiene casi dominio total de la aplicación a través de la backend web.

### CIC-ADMIN
El grupo **CIC-ADMIN** es un grupo creado especialmente para CIC-Digital, y sirve para contener a todos los bibliotecarios que desempeñan sus actividades en [digital.cic.gba.gob.ar](http://digital.cic.gba.gob.ar). Estos usuarios tienen permiso de *Administrador* sobre todas las colecciones en el sitio, y pueden eliminar/crear/modificar cualquier Item de cualquer colección. 
> **NOTA**: tener en cuenta que este grupo no está relacionado de ningún modo al grupo *Administrator* en DSpace.