Cuando un usuario registra una cuenta DSpace crea una registro en la base de datos correspondiente a la tabla eperson. Los usuario administradores pueden manipular el contenido generado por aquellos que no lo son.
Cuando un usuario genera contenido, su registro en la tabla EPerson en la base de datos no puede ser borrado porque existen referencias a este. Si fuese necesario evitar el uso de dicha cuenta la misma puede ser marcada para que prevenir su logueo


Crear una cuenta de administrador DSpace inicial.
~$ [dspace]/bin/dspace create-administrator

