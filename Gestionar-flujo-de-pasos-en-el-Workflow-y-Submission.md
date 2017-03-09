**Índice**
* [Definir submission y workflow para una colección específica](https://github.com/CICBA/DSpace/wiki/Gestionar-flujo-de-pasos-en-el-Workflow-y-Submission#definir-submission-y-workflow-para-una-colecci%C3%B3n-espec%C3%ADfica).
* [Agregar nuevos pasos y alterar el flujo de ejecución](https://github.com/CICBA/DSpace/wiki/Gestionar-flujo-de-pasos-en-el-Workflow-y-Submission#agregar-nuevos-pasos-y-alterar-el-flujo-de-ejecuci%C3%B3n)

***

Definiremos un [Workflow y Submission](https://github.com/CICBA/DSpace/wiki/Submission-y-Workflow) específicos para una colección en particular, ejemplificando con una colección ficticia llamada "Videos Institucionales", cuyo handle es "123456789/99".

Se realizarán:
* **cambios en el Submission**: agregar paso que permita subir los subtítulos correspondientes al video que está subiendo.
* **cambios en el Workflow**: agregar paso que permita revisar y añadir/editar subtítulos de los videos subidos. 


### Definir submission y workflow para una colección específica
Tanto para el Submission como para el Workflow, en cada uno de los procesos para la colección "123456789/99" reutilizaremos la mayoría de los pasos que vienen por defecto, pero realizaremos algunas modificaciones.

#### Submission específico
*item-submission.xml*
```xml
<submission-map>
  <name-map collection-handle="123456789/99" submission-name="videos" />
  <!-- ... -->
</submission-map>

<submission-process name="videos">
  <step>
    <processing-class>org.dspace.submit.step.SkipInitialQuestionsStep</processing-class>
  </step>
    
  <!--This Step will be to Describe the item.-->
  <step>
    <heading>submit.progressbar.describe</heading>
    <processing-class>org.dspace.submit.step.DescribeStep</processing-class>
    <jspui-binding>org.dspace.app.webui.submit.step.JSPDescribeStep</jspui-binding>
    <xmlui-binding>org.dspace.app.xmlui.aspect.submission.submit.DescribeStep</xmlui-binding>
    <workflow-editable>true</workflow-editable>
  </step>

  <!--This Step will be to Upload the item -->
  <step>
    <heading>submit.progressbar.upload</heading>
    <processing-class>org.dspace.submit.step.UploadStep</processing-class>
    <jspui-binding>org.dspace.app.webui.submit.step.JSPUploadStep</jspui-binding>
    <xmlui-binding>org.dspace.app.xmlui.aspect.submission.submit.UploadStep</xmlui-binding>
    <workflow-editable>true</workflow-editable>
  </step>
      
  <!--This Step will be to select a Creative Commons License-->
  <step>
    <heading>submit.progressbar.CClicense</heading>
    <processing-class>org.dspace.submit.step.CCLicenseStep</processing-class>
    <jspui-binding>org.dspace.app.webui.submit.step.JSPCCLicenseStep</jspui-binding>
    <xmlui-binding>org.dspace.app.xmlui.aspect.submission.submit.CCLicenseStep</xmlui-binding>
    <workflow-editable>false</workflow-editable>
  </step>
  
  <!--This Step will be to Verify/Review everything -->
  <step>
    <heading>submit.progressbar.verify</heading>
    <processing-class>org.dspace.submit.step.VerifyStep</processing-class>
    <jspui-binding>org.dspace.app.webui.submit.step.JSPVerifyStep</jspui-binding>
    <xmlui-binding>org.dspace.app.xmlui.aspect.submission.submit.ReviewStep</xmlui-binding>
    <workflow-editable>true</workflow-editable>
  </step>
</submission-process>
```
El **orden de ejecución** de los pasos en el Submission es estrictamente igual al orden en que son declarados en este archivo.

#### Workflow específico
*workflow.xml*
```xml
<workflow-map>
   <name-map collection="123456789/99" workflow="videos"/>
</workflow-map>

<workflow start="VIDEO-ADMIN_review" id="videos">
  <roles>
    <role id="Administrador_Videos_Institucionales" name="VIDEO-ADMIN" scope="repository" description="Rol asigando para las personas encargadas de gestionar los videos institucionales, principalmente a partir de la carga en la colección de 'Videos Institucionales'."/>
  </roles>
  <step id="VIDEO-ADMIN_review" role="Administrador_Videos_Institucionales" userSelectionMethod="claimaction">
    <actions>
      <action id="editaction"/>
    </actions>
  </step>
</workflow>
```
Esta configuración de workflow para la colección "123456789/99" sólo consta de un único paso encargado de editar los metadatos y aprobar el item enviado para su publicación. Además, debe crearse un *grupo del sistema* llamado "VIDEO-ADMIN" para que el workflow asigne al conjunto de personas vinculadas a ese grupo la ejecución del mismo. Mediante el uso del `userSelectionMethod="claimaction"` se indica que se asigne las acciones de este paso a cualquier persona perteneciente al grupo "VIDEO-ADMIN".

### Agregar nuevos pasos y alterar el flujo de ejecución
Supongamos que partimos de un flujo convencional de DSpace como el anterior, y que a éste queremos agregarle `<step>` adicionales que se encarguen de acciones específicas sobre los videos subidos, como la posibilidad de anexarle un archivo de subtítulos, verificación de contenido del video, etc.

Para agregar nuevos pasos y modificar el flujo de ejecución hay que tener en cuenta distintas consideraciones en cada situación.

#### Submission
En este caso modificaremos el flujo normal para permitir que el usuario pueda subir conjuntamente un video y sus respectivos subtítulos (éstos podrían ser optativos). Si sólo utilizamos XMLUI, será necesario crear un _step XMLUI_ especial que reemplace al `org.dspace.app.xmlui.aspect.submission.submit.UploadStep` declarado más arriba. Para esto habría que crear , p.e., una nueva clase JAVA `org.dspace.app.xmlui.aspect.submission.submit.VideoUploadStep` que permita para los archivos de tipo video la posibilidad de anexarle un archivo de texto [WebVVT](https://en.wikipedia.org/wiki/WebVTT) en distintos idiomas. Además debemos crear otra clase JAVA `org.dspace.app.xmlui.aspect.submission.submit.VideoUploadStep` que procese los datos enviados por el usuario, genere los metadatos correspondientes y retorne algún código de estado (código que informa si la ejecución fue exitosa o no). En este paso, todos estos archivos que están relacionados podrían ser conjuntamente identificados nombrándolos de la siguiente forma:
* *el_video_original.mp4*
* *el_video_original_es.mp4* (subtítulos en idioma Español) [se agrega un flag indicando que es el idioma original del video]
* *el_video_original_en.mp4* (subtítulos en idioma Inglés)
* etc...
```xml
<submission-process name="videos">
  <!-- ... -->  

  <!--This Step will be to Upload the item -->
  <!-- <step>
    <heading>submit.progressbar.upload</heading>
    <processing-class>org.dspace.submit.step.UploadStep</processing-class>
    <jspui-binding>org.dspace.app.webui.submit.step.JSPUploadStep</jspui-binding>
    <xmlui-binding>org.dspace.app.xmlui.aspect.submission.submit.UploadStep</xmlui-binding>
    <workflow-editable>true</workflow-editable>
  </step>
  -->  

  <step>
    <heading>submit.progressbar.upload</heading>
    <processing-class>org.dspace.submit.step.VideoUploadStep</processing-class>
    <xmlui-binding>org.dspace.app.xmlui.aspect.submission.submit.VideoUploadStep</xmlui-binding>
    <workflow-editable>true</workflow-editable>
  </step>

  <!-- ... -->
</submission-process>
```
En este ejemplo no se específico ninguna clase JSPUI ya que no es necesario si utilizamos la interfaz web XMLUI. Además orden de ejecución de los pasos quedó exactamente igual, ya que simplemente realizamos un reemplazo del paso original poniendo el nuevo paso inmediatamente abajo.

#### Workflow
Se agregará pasos con acciones que permitan:
* Verificar si el contenido de los videos son aptos para ser subidos al sitio (caso contrario rechazarlos) 
* Crear/corregir archivos WebVTT para los archivos de video subidos.

Para hacer ésto se definirá un flujo específico de ejecución.

*workflow.xml*
```xml
<workflow start="VIDEO-ADMIN_review" id="videos">
  <roles>
    <role id="Administrador_Videos_Institucionales" name="VIDEO-ADMIN" scope="repository" description="Rol asigando para las personas encargadas de gestionar los videos institucionales, principalmente a partir de la carga en la colección de 'Videos Institucionales'."/>
  </roles>
  <step id="VIDEO-ADMIN_review" role="Administrador_Videos_Institucionales" userSelectionMethod="claimaction">
    <alternativeOutcome>
        <step status="1234">reject_videos</step>
    </alternativeOutcome>
    <actions>
      <action id="videoreview"/>
      <action id="addvideosubtitles"/>
      <action id="editaction"/>
    </actions>
  </step>

  <step id="reject_videos" role="Administrador_Videos_Institucionales" userSelectionMethod="claimaction">
    <actions>
       <action id="videomarkandreject"/>
    </actions>
  </step>
</workflow>
```

##### Primer acción `videoreview`
Como *primer acción* definiremos una evaluación del contenido de los videos, de tal forma de que se rechace el envío si es que no cumple con las políticas de contenido del repositorio. Habrá que agregar una clase JAVA `org.dspace.app.xmlui.aspect.xmlworkflow.actions.processingaction.VideoReviewAction` que implemente la vista, y tendrá que permitir: 
* visualizar los distintos videos, 
* añadir botones que permitan "Aceptar contenido/Rechazar contenido/Cancelar revisión".

Agregar la siguiente configuración en el archivo de beans `dspace/config/spring/xmlui/workflow-actions-xmlui.xml`
```xml
  <bean id="videoreview_xmlui" class="org.dspace.app.xmlui.aspect.xmlworkflow.actions.processingaction.VideoReviewAction"/>
```
Además se tendrá que crear otra clase JAVA `org.dspace.xmlworkflow.state.actions.processingaction.VideoReviewAction` que procese los datos enviados por el revisor. Se añadirá la siguiente configuración en el archivo de beans `dspace/config/spring/api/workflow-actions.xml`
```xml
    <!-- Decalaramos la clase que implementa la acción de revisión de videos -->
    <bean id="videoreviewAPI" class="org.dspace.xmlworkflow.state.actions.processingaction.VideoReviewAction" scope="prototype"/>
  
    <!-- Instanciamos un WorkflowActionConfig para que "levante" nuestra acción cada vez que es invocada... -->
    <bean id="videoreview" class="org.dspace.xmlworkflow.state.actions.WorkflowActionConfig" scope="prototype">
         <constructor-arg type="java.lang.String" value="videoreview"/>
         <property name="processingAction" ref="videoreviewAPI"/>
         <property name="requiresUI" value="true"/>
    </bean>
```
Esta acción retornará distintos códigos de estado según la ejecución: "0" si se aprobaron todos los videos, "1234" si se verifica que algunos de los videos no es apto y se debe rechazar.

##### Segunda acción `addvideosubtitles`
Como *segunda acción* se definirá una página que brinde la posibilidad de: reproducir los videos subidos, crear o corregir subtítulos en distintos idiomas, verificar que los subtítulos estén correctamente alineados en el tiempo. Para realizar ésto podríamos usar la librería JavaScript [video.js](http://docs.videojs.com/) para manipular fácilmente video y subtítulos en una página HTML (como se ve en este [ejemplo](http://docs.videojs.com/docs/examples/simple-embed/index.html)).

Para ésto se realizarán las configuraciones necesarias en los archivos correspondientes:

*workflow-actions-xmlui.xml*
```xml
  <bean id="addvideosubtitles_xmlui" class="org.dspace.app.xmlui.aspect.xmlworkflow.actions.processingaction.AddVideoSubtitles"/>
```
*workflow-actions.xml*
```xml
    <!-- Decalaramos la clase que implementa la acción de revisión de videos -->
    <bean id="addvideosubtitlesAPI" class="org.dspace.xmlworkflow.state.actions.processingaction.AddVideoSubtitles" scope="prototype"/>
  
    <!-- Instanciamos un WorkflowActionConfig para que "levante" nuestra acción cada vez que es invocada... -->
    <bean id="addvideosubtitles" class="org.dspace.xmlworkflow.state.actions.WorkflowActionConfig" scope="prototype">
         <constructor-arg type="java.lang.String" value="addvideosubtitles"/>
         <property name="processingAction" ref="addvideosubtitlesAPI"/>
         <property name="requiresUI" value="true"/>
    </bean>
```

##### Tercer acción `editaction`

Si los dos pasos anteriores se ejecutaron sin problemas, sigue el paso de editar el item. Esta es una acción nativa en DSpace y permite:
* *editar* los metadatos del item,
* *aprobar* el item para continuar con el workflow,
* ó *rechazar* el item por algún motivo.

Luego de la exitosa ejecución de este paso, el item se archivará en el repositorio y quedará accesible al público.