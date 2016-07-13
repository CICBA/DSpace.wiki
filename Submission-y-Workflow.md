El _Submission_ y el _Workflow_ son los mecanismos más importantes que provee para permitir el ingreso de bitstreams al repositorio de parte de los usuarios (E-Person) vinculados al repositorio, a través de una interfaz web, amigable y guiada.

------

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
 
 <!-- Aquí se definen los conjuntos de valores que se utilizan en los campos cuyo tipo "qualdrop_value" en los formularios -->
 <form-value-pairs>
   <value-pairs value-pairs-name="document_types" dc-term="">
	   	   <pair>
	         <displayed-value>Scientific Article</displayed-value>
	         <stored-value>article</stored-value>
	      </pair>
	      <pair>  
			         <displayed-value>Artistic Article</displayed-value>
			         <stored-value>article</stored-value>
		      </pair>
      <pair>
			         <displayed-value>Book</displayed-value>
			         <stored-value>book</stored-value>         
      </pair>
      ... ...
   </value-pairs>
   ... ... ...

 </form-value-pairs>
```
###### &lt;form-map&gt;
Se pueden definir una cantidad arbitraria de formularios, y cada uno mapea con una colección particular. Al igual que en el item-submission.xml, existe un formulario por defecto llamado *traditional* que aplica para cualquier colección que NO tenga definido un formulario.


###### &lt;field&gt;
Los [&lt;field&gt;](https://wiki.duraspace.org/display/DSDOC5x/Submission+User+Interface#SubmissionUserInterface-CompositionofaField) son los elementos que permiten la interacción entre el usuario y DSpace. Definen la correspondencia entre un campo del formulario y un metadato del sistema, además de otras restricciones sobre el campo. Los elementos que componen un campo son:
* **&lt;dc-schema&gt;, &lt;dc-element&gt;, &lt;dc-qualifier&gt;**: Definen el esquema, elemento y calificador de un metadato. P.e.: _dc.date.issued_. El único elemento opcional de estos es el &lt;dc-qualifier&gt;.
* **&lt;repeteable&gt;**: indica si el campo admite múltiples instancias o no.
* **&lt;label&gt;**: indica el texto con el que se visualizará el nombre del campo en el formulario. P.e. para el campo dc.date.issued el label correspondiente podría ser "Fecha de Publicación".
* **&lt;input-type&gt;**: indica el tipo de campo (onebox, twobox, textarea, name, date, series dropdown, qualdrop_value, list). Si el campo es el _qualdrop_value_ (sería un &lt;select&gt; en HTML) hay que especificar el atributo "value_pairs_name" que hace referencia a un elemento &lt;value-pair&gt; específico.
* **&lt;hint&gt;**: indica el mensaje de ayuda que se mostrará al usuario cuando complete el campo.
* **&lt;required&gt;**: si este elemento está presente, indica que el campo en cuestión es obligatorio. Su contenido es un mensaje que se mostrará al usuario si es que no completa este campo obligatorio.
* **&lt;type-bind&gt;**: indica una restricción a nivel de tipología documental (dc.type). Existen 2 tipos de patrones a incluir aquí:
  * _Patrón positivo_: Si el tipo de documento seleccionado por el usuario coincide con el patrón incluido aquí adentro, entonces el campo es mostrado. P.e. si el patrón es ```<type-bind>Artículo,Objeto de conferencia</type-bind>``` entonces el campo se mostrará sólo para las tipologías *Artículo* y *Objeto de conferencia*.
  * _Patrón negativo_: El patrón comienza con un "!". Si el tipo de documento seleccionado por el usuario coincide con el patrón incluido aquí adentro, entonces el campo NO es mostrado. P.e. si el patrón es ```<type-bind>!Artículo,Objeto de conferencia</type-bind>``` entonces el campo se mostrará para cualquier tipología que NO sea *Artículo* y *Objeto de conferencia*.
* **&lt;i18n&gt;**: si está en ```true```, entonces despliega al lado del campo un selector de idioma, de tal forma que el campo pueda aceptar varias instancias del mismo campo en diferentes idiomas. Los idiomas a mostrar son tomados de la propiedad [webui.supported.locales](https://github.com/CICBA/DSpace/blob/master/dspace/config/dspace.cfg#L1414).

Para más información, ir a la página de [Submission User Interface](https://wiki.duraspace.org/display/DSDOC5x/Submission+User+Interface) en el wiki de DSpace.

------

### Workflow

Para gestionar la carga de items en un repositorio, DSpace ofrece un mecanismo de revisión para determinar cuándo un envío de una publicación está apto o no para su archivo en el repositorio. Este mecanimos recibe el nombre de "Workflow" y básicamente define un conjunto de pasos a seguir. Cuando estos pasos son ejecutados sin interrupción hasta el final, entonces el envío es archivado en el repositorio.

Existen 2 variante para la implementación del Workflow en DSpace: "Legacy 3-step Workflow" y el "XMLWorkflow". CICBA-DSpace viene configurado para utilizar el "XMLWorkflow", aunque en el código fuente de DSpace, el "Legacy 3-step Workflow" viene activado por defecto.

#### XMLWorkflow


