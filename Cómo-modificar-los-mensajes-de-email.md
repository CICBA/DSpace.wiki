DSpace envía emails a los usuarios pertinentes, ante determinados eventos (archivo de una publicación en el repositorio, rechazo de un envío, etc.), a través una [cuenta de correo institucional](https://github.com/CICBA/DSpace/blob/dspace-cic-6.0-rc2.2/dspace/config/dspace.cfg#L130-L150) configurada desde la aplicación. Los mensajes enviados desde la aplicación son *internacionalizables* y reciben *parámetros* dependiendo del contexto de ejecución.

Los archivos de configuración de los emails se encuentran bajo el directorio `dspace/config/emails`. Para cada mensaje de email existente (originalmente están en inglés), hay varios derivados en otros idiomas (p.e. en español):
* change_password --> change_password_es
* feedback --> feedback_es

Los *parámetros* se escriben entre llaves:
```properties
# Item Archived email message
#
# {0}  Title of submission
# {1}  Name of collection
# {2}  handle 
#
Subject: CIC-Digital: Envío aprobado y archivado 

Usted ha enviado: {0}

A la Colección: {1}

Tu envío ha sido aceptado y archivado en CIC-Digital,
y éste se le ha asignado el siguiente identificador:
{2}

Por favor, utilice este identificador cuando realiza una cita del material enviado.

Muchas Gracias.

CIC-Digital
```

### Personalizar `change_password_es`
1. Abrir en editor el archivo `dspace/config/emails/change_password_es`
2. Cambiar el mensaje por el siguiente texto:
```properties
# Email sent to DSpace users when they forget their password.
#
# Parameters: {0} is expanded to a special URL
#
# See org.dspace.core.Email for information on the format of this file.
#
Subject: Solicitud de cambio de contraseña
Para cambiar la contraseña de tu cuenta en CIC-Digital, por favor haz click en el link inferior:

  {0}

Si necesita asistencia con su cuenta, por favor comuniquese con el repositorio.

Si usted no ha solicitado un cambio de contraseña, ignore este mensaje. Disculpe las molestias.

CIC-Digital
```
3. Recompilar la aplicación.