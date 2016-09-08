Como se vió en la sección [Submission y Workflow](https://github.com/CICBA/DSpace/wiki/Submission-y-Workflow), los archivos que definen la configuración son archivos XML, pudiendo definir un proceso de Workflow o Submission para una colección en particular o de forma genérica para cualquier colección que no tenga un proceso específicado.

Ejemplificaremos con una colección ficticia llamada "Videos Institucionales", cuyo handle es "123456789/99".


### Definir proceso para una colección específica
Tanto para el Submission como para el Workflow, en cada uno de los procesos para la colección "123456789/99" reutilizaremos la mayoría de los pasos, pero realizaremos algunas modificaciones.

#### Submission específico
**item-submission.xml**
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
**workflow.xml**
```xml
<workflow-map>
   <name-map collection="123456789/99" workflow="videos"/>
</workflow-map>

<workflow start="VIDEO-ADMIN_review" id="videos">
  <roles>
    <role id="Administrador_Videos_Institucionales" name="VIDEO-ADMIN" scope="repository" description="Rol asigando para las personas encargadas de gestionar los videos institucionales, principalmente a partir de la carga."/>
  </roles>
  <step id="VIDEO-ADMIN_review" role="Administrador_Videos_Institucionales" userSelectionMethod="rejectrole">
    <actions>
      <action id="editaction"/>
    </actions>
  </step>
</workflow>
```