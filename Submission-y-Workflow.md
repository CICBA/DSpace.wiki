El _Submission_ y el _Workflow_ son los mecanismos más importantes que provee para permitir el ingreso de bitstreams al repositorio de parte de los usuarios (E-Pêrson) vinculados al repositorio, a través de una interfaz web, amigable y guiada.

======

### Submission

El proceso de Submission en DSpace es un conjunto de pasos o _steps_, donde cada step se corresponde con una o más páginas de interfaz. Estos pasos permiten la interacción entre los usuarios y la aplicación a través del envio de formularios de datos. Tambien existen pasos automáticos que no requieren de una vista para ejecutarse, y por lo general, estos son ejecutados automáticamente por DSpace (p.e. un paso para agregar un determinado metadato dinámico). El proceso termina una vez todos los pasos fueron ejecutados, y tras su finalización, el item enviado por el usuario pasa al proceso de _Workflow_ para una revisión por parte de los administradores correspondientes.

##### Modelo básico

El módulo de Submission persiste datos en la base de datos cada vez que un envío es iniciado, generando una tupla en la tabla <code>workspaceitem</code>. La información guardada principalmente es:
* ID del usuario (EPerson) que inició el envío.
* La colección en donde se quiere enviar una publicación.
* El item generado y asociado al envío.
  * A su vez, se guarda en el sistema los bitstreams (archivos) que el usuario quiere depositar.

![workspaceitem_simple_model](http://i570.photobucket.com/albums/ss142/adornofacundo/submission_classes_2_zps49normra.png)

#### Archivos de Configuración

Este módulo se configura principalmente a través de 2 archivos.

##### item-submission.xml

El archivo [item-submission.xml](https://github.com/CICBA/DSpace/blob/master/dspace/config/item-submission.xml) es el principal archivo de configuración, ya que en él se define el flujo de pasos a ejecutar para completar el proceso de Submission. Éste se caracteriza por ser lineal, a diferencia del Workflow que tiene un flujo con múltiples caminos de ejecución.

Este archivo XML consta de la siguiente estructura:

```xml
<item-submission>
    <!-- Where submission processes are mapped to specific Collections -->
    <submission-map>
        <name-map collection-handle="default" submission-name="traditional" /> ...
    </submission-map>
    <!-- Where "steps" which are used across many submission processes can be defined in a
       single place. They can then be referred to by ID later. -->
    <step-definitions>
        <step id="collection">
            <processing-class>org.dspace.submit.step.SelectCollectionStep</process;/processing-class>
            <workflow-editable>false</workflow-editable>
        </step>
        ...
    </step-definitions>
    <!-- Where actual submission processes are defined and given names. Each <submission-process> has
       many <step> nodes which are in the order that the steps should be in.-->
    <submission-definitions> 
        <submission-process name="traditional">
            <!-- Step definitions appear here! -->
            <!-- step A -->
            <!-- step B -->
            ...
        </submission-process>
        ...
    </submission-definitions>
</item-submission>
```
###### &lt;submission-map&gt;
Podemos definir varios &lt;submission-process&gt; y mapearlos con las colecciones que querramos en la sección &lt;submission-map&gt; (como por ejemplo un submission para una [colección de autoarchivo](https://github.com/CICBA/DSpace/blob/b16ffe7af50de7a8d50e9f2226ef2b661666bbef/dspace/config/item-submission.xml#L21)). Existe un mapeo por defecto llamado *traditional*, el cual fue diseñado para mapear con cualquier colección que no tenga definido un &lt;name-map&gt; específico.

###### &lt;step&gt;
Los &lt;steps&gt; pueden definirse tanto en la sección de &lt;step-definitions&gt; como dentro de cada &lt;submission-process&gt;. El orden en el que éstos aparecen en el &lt;submission-process&gt; definen el orden de ejecución que tendrán.

Su estructura consta de los siguientes elementos:
* **&lt;heading&gt;**: aquí se coloca una [clave i18n](https://github.com/CICBA/DSpace/wiki/Internacionalizaci%C3%B3n-(i18n)), y el texto relacionado a esta clave será utilizado para describir el nombre del paso en el trail que se visualiza durante el submission.
* **&lt;xmlui-binding&gt;**: la ruta entera Java (paquete y clase) a la clase que define la *vista* de este &lt;step&gt; en XMLUI. Si no se define esta clase, el paso se considera como automático.
* **&lt;jspui-binding&gt;**: ídem a &lt;xmlui-binding&gt; pero en JSPUI.
* **&lt;processing-class&gt;**: la ruta entera Java (paquete y clase) a la clase que procesa la información contenida en el formulario enviado por el usuario cuando termina de ejecutar este paso. Este elemento es **obligatorio**.
* **&lt;workflow-editable&gt;**: Si está en <code>true</code>, indica que los revisores pueden editar la información recolectada en éste paso durante el proceso de Workflow. Por defecto, siempre es <code>true</code>.
 
DSpace ya ofrece una serie de _pasos por defecto_: SelectCollectionStep, DescribeStep, UploadStep, LicenseStep, etc. P.e. el *DescribeStep* es el encargado de recolectar los metadatos relativos a la publicación que el usuario quiere depositar en el repositorio.

##### input-forms.xml

En el archivo [input-forms.xml](https://github.com/CICBA/DSpace/blob/master/dspace/config/input-forms.xml) se definen los formularios utilizados por el DescribeStep.

```xml
<!-- Aquí se definen los mapeos entre formularios y colecciones. -->
<form-map>
   <name-map collection-handle="default" form-name="traditional" />
   ... ... ...
 </form-map>
 
 <!-- Aquí se definen la estructura que tendrá cada formulario -->
 <form-definitions>
    <form name="traditional">
        <!-- Un formulario puede dividirse en una cantidad ilimitada de páginas,
             cada una con su definición propia de campos -->
        <page number="1">
           <field>  <!-- Primer campo -->
           </field>
           
           <field>  <!-- Segundo campo -->
           </field>
           ... ... ...
        </page>
        <page number="2">
           ...
        </page>
        ... ... ...
        <page number="N">
           ...
        </page>
    </form>
 </form-definitions>
 
 <!-- Aquí se definen los conjuntos de valores que se utilizan en los campos cuyo tipo "select" en los formularios -->
 <form-value-pairs>
   <value-pairs value-pairs-name="boolean_values" dc-term="">
	   	   <pair>
	         <displayed-value>YES</displayed-value>
	         <stored-value>true</stored-value>
	      </pair>
	      <pair>
			         <displayed-value>NO</displayed-value>
			         <stored-value>false</stored-value>
		      </pair>
   </value-pairs>
   ... ... ...

 </form-value-pairs>
```

Se pueden definir una cantidad arbitraria de formularios, y cada uno mapea con una colección particular. Al igual que en el item-submission.xml, existe un formulario por defecto llamado *traditional* que aplica para cualquier colección que NO tenga definido un formulario.

Para más información, ir a la página de [Submission User Interface](https://wiki.duraspace.org/display/DSDOC5x/Submission+User+Interface) en el wiki de DSpace.
