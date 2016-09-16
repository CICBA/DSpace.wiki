#Configuración

###Simple/Avanzado

Para establecer el tipo de embargo (simple o avanzado) es necesario setear la propiedad _webui.submission.restrictstep.enableAdvancedForm_ del archivo dspace.cfg. Por defecto el valor de la propiedad es _false_, lo que implica que se utiliza el modo de embargo simple, para utilizar el modo avanzado se debe asignar el valor _true_ a la propiedad

###Submission

Para habilitar el embargo es necesario adaptar el archivo item-submission.xml ubicado en el directorio de configuración, este archivo especifica que pasos se llevan a cabo durante el proceso de submission de un ítem, el embargo es uno de estos pasos.

El embargo se puede aplicar tanto a nivel de ítem (_AccessStep_) como de bitstream (_UploadWithEmbargoStep_) (Si se habilita este _step_ es necesario deshabilitar el _UploadStep_ que esta habilitado por defecto).

Estas son las secciónes del archivo que son necesarias modificar, descomentando los _step_ que se deseen integrar al workflow

 `<!--Step 3 will be to Manage Item access.`
        `<step>`
            `<heading>submit.progressbar.access</heading>`
            `<processing-class>org.dspace.submit.step.AccessStep</processing-class>`
            `<jspui-binding>org.dspace.app.webui.submit.step.JSPAccessStep</jspui-binding>`
            `<xmlui-binding>org.dspace.app.xmlui.aspect.submission.submit.AccessStep</xmlui-binding>`
            `<workflow-editable>true</workflow-editable>`
        `</step>`
 `-->`
  
 `<!-- Step 4 Upload Item with Embargo Features (not supported in JSPUI)`
             `to enable this step, please make sure to comment-out the previous step "UploadStep"`
        `<step>`
            `<heading>submit.progressbar.upload</heading>`
            `<processing-class>org.dspace.submit.step.UploadWithEmbargoStep</processing-class>`
            `<jspui-binding>org.dspace.app.webui.submit.step.JSPUploadWithEmbargoStep</jspui-binding>`
            `<xmlui-binding>org.dspace.app.xmlui.aspect.submission.submit.UploadWithEmbargoStep</xmlui-binding>`
            `<workflow-editable>true</workflow-editable>`
        `</step>`
 `-->`


#Embargo simple

Mediante el embargo simple se puede definir un embargo ligado a una fecha específica, que se aplica a los permisos de lectura de todos los usuarios anónimos. El embargo simple asume que la fecha de embargo inicia al momento de realizar el submission, por lo que solo se configura la fecha de fin de embargo.

#Embargo avanzado

El embargo avanzado está orientado a usuarios con conocimiento de los grupos de DSpace y como funcionan las Resource Policies. Este embargo le da la posibilidad al usuario de manejar las Policies de forma manual estableciendo politicas de embargo mas refinadas

https://wiki.duraspace.org/display/DSDOC6x/Embargo#Embargo-SimpleEmbargoSettings