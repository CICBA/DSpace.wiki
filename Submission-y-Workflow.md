El _Submission_ y el _Workflow_ son los mecanismos más importantes que provee para permitir el ingreso de bitstreams al repositorio de parte de los usuarios (E-Pêrson) vinculados al repositorio, a través de una interfaz web, amigable y guiada.

### Submission

El proceso de Submission en DSpace es un conjunto de pasos o _steps_, donde cada step se corresponde con una o más páginas de interfaz. Estos pasos permiten la interacción entre los usuarios y la aplicación a través del envio de formularios de datos. Tambien existen pasos automáticos que no requieren de una vista para ejecutarse, y por lo general, estos son ejecutados automáticamente por DSpace (p.e. un paso para agregar un determinado metadato dinámico). El proceso termina una vez todos los pasos fueron ejecutados, y tras su finalización, el item enviado por el usuario pasa al proceso de _Workflow_ para una revisión por parte de los administradores correspondientes.

##### Modelo básico

El módulo de Submission persiste datos en la base de datos cada vez que un envío es iniciado, generando una tupla en la tabla <code>workspaceitem</code>. La información guardada principalmente es:
* ID del usuario (EPerson) que inició el envío.
* La colección en donde se quiere enviar una publicación.
* El item generado y asociado al envío.
  * A su vez, se guarda en el sistema los bitstreams (archivos) que el usuario quiere depositar.

![workspaceitem_simple_model](http://i570.photobucket.com/albums/ss142/adornofacundo/submission_classes_2_zps49normra.png)