### Índice
- [Pasos para agregar un metadato](https://github.com/CICBA/DSpace/wiki/Alta%2C-baja-y-modificaci%C3%B3n-de-un-metadato#pasos-para-agregar-un-metadato)
- [Restringir metadato a tipología](https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#restringir-a-una-tipolog%C3%ADa-documental-en-particular)
- [Configurar obligatoriedad de campo](https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#configurar-obligatoriedad-del-campo)
- [Configurar carga de campo para Workflow/Submission](https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#configurar-carga-para-usuario-de-submission-y-workflow)
- [Configurar campo para que sea repetible](https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#configurar-campo-para-que-sea-repetible)
- [Seleccionar lenguage del metadato](https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#permitir-seleccionar-el-lenguaje-relativo-al-metadato)
- [Campo con lista desplegable de valores](https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#seleccionar-valores-de-una-lista-desplegable)
- [Campo controlado por autoridad](
https://github.com/CICBA/DSpace/wiki/Modificar-campos-del-formulario-de-Submission#hacer-el-campo-controlado-por-autoridad)

***
Los campos en el formulario de carga pueden ser configurados utilizando distintas opciones, tal como se explica en la sección [fields](https://github.com/CICBA/DSpace/wiki/Submission-y-Workflow#field). Acá ejemplificaremos distintas alternativas utilizando el metadato [thesis.degree.level](https://sites.google.com/a/ndltd.org/ndltd/standards/metadata#thesis.degree), metadatos específicos para las Tesis que indican el nivel de grado correspondiente al trabajo de Tesis, y que, según el estandar, contempla 3 altenativas para su valor: _Undergraduate_, _Masters_, _Doctoral_.

### Agregar campo
Para agregar un campo para el metadato 'thesis.degree' de forma sencilla, es necesario configurar el siguiente `<field>`:
```xml
<field>
  <dc-schema>thesis</dc-schema>
  <dc-element>degree</dc-element>
  <dc-qualifier>level</dc-qualifier>
  <label>Nivel de grado de la Tesis</label>
  <input-type>onebox</input-type>
  <hint>Indique el nivel de grado de su trabajo de Tesis según los valores especificados en el estándar de NDLTD.</hint>
</field>
```
Tener en cuenta que esta forma no tiene básicamente ninguna restricción sobre su visualización.

### Restringir a una tipología documental en particular
Hasta ahora este metadato está visible para cualquier tipología documental, pero podríamos considerar que sólo esté disponible para los trabajos de tipo Tesis. Para aplicar esta restricción es necesario utilizar el tag `<type-bind>`.
```xml
<field>
  <dc-schema>thesis</dc-schema>
  <dc-element>degree</dc-element>
  <dc-qualifier>level</dc-qualifier>
  <label>Nivel de grado de la Tesis</label>
  <input-type>onebox</input-type>
  <hint>Indique el nivel de grado de su trabajo de Tesis según los valores especificados en el estándar de NDLTD.</hint>
  <type-bind>Tesis</type-bind>
</field>
```
En el caso de CIC-Digital, las tipologías que se corresponderán con este `<type-bind>` serán:
* _cic:types/tesis/tesisDeDoctorado_
* _cic:types/tesis/tesisDeMaestria_
* _cic:types/tesis/trabajoDeEspecializacion_
* _cic:types/tesis/tesisDeGrado_
* _cic:types/tesis/trabajoFinalDeGrado_

### Configurar obligatoriedad del campo
Según la configuración actual, el campo es _opcional_. Como sería pertinente saber cuál fue el grado correspondiente a una Tesis (y siempre tiene algún tipo de grado relacionado), entonces vamos a restringir este campo para que sea obligatorio.
Utilizando el campo `<required>` configuramos el campo como _obligatorio_ y además podemos indicar qué mensaje mostrarle al usuario cuando no completa este campo.
```xml
<field>
  <dc-schema>thesis</dc-schema>
  <dc-element>degree</dc-element>
  <dc-qualifier>level</dc-qualifier>
  <label>Nivel de grado de la Tesis</label>
  <input-type>onebox</input-type>
  <hint>Indique el nivel de grado de su trabajo de Tesis según los valores especificados en el estándar de NDLTD.</hint>
  <type-bind>Tesis</type-bind>
  <required>¡Este campo no puede estar vacío! Debe indicar el grado correspondiente a la Tesis.</required>
</field>
```

### Configurar carga para usuario de Submission y Workflow
Los formularios del `input-forms.xml` son utilizados tanto en el proceso de [Submission](https://github.com/CICBA/DSpace/wiki/Submission-y-Workflow#submission) como en el de [Workflow](https://github.com/CICBA/DSpace/wiki/Submission-y-Workflow#workflow). Muchas veces, puede ser que existan campos muy complejos y avanzados para que el usuario común de 'autoarchivo' pueda completar, y deberán ser ocultos. Otras veces, son campos que el usuario común puede completar pero quizás la información decriptiva del campo es muy técnica y debe simplificarse.

Si quisiéramos ocultar el campo para el Submission configuramos para que sólo aparezca en el Workflow:
```xml
<field>
  <dc-schema>thesis</dc-schema>
  <dc-element>degree</dc-element>
  <dc-qualifier>level</dc-qualifier>
  <label>Nivel de grado de la Tesis</label>
  <input-type>onebox</input-type>
  <hint>Indique el nivel de grado de su trabajo de Tesis según los valores especificados en el estándar de NDLTD.</hint>
  <type-bind>Tesis</type-bind>
  <required>¡Este campo no puede estar vacío! Debe indicar el grado correspondiente a la Tesis.</required>
  <visibility>workflow</visibility>
</field>
```

Si quisiéramos que este campo sea visible para el usuario común pero utilizando un `<hint>` más sencillo, debemos agregar un campo adicional:
```xml
<!-- Sólo visible durante Submission-->
<field>
  <dc-schema>thesis</dc-schema>
  <dc-element>degree</dc-element>
  <dc-qualifier>level</dc-qualifier>
  <!-- ... -->
  <hint>Indique el nivel de grado de su trabajo de Tesis.</hint>
  <!-- ... -->
  <visibility>submit</visibility>
</field>

<!-- Sólo visible durante Workflow-->
<field>
  <dc-schema>thesis</dc-schema>
  <dc-element>degree</dc-element>
  <dc-qualifier>level</dc-qualifier>
  <!-- ... -->
  <hint>Indique el nivel de grado de su trabajo de Tesis. Utilice alguno de los valores especificados en el estándar de NDLTD para definir los niveles de educación relacionado a una Tesis.</hint>
  <!-- ... -->
  <visibility>workflow</visibility>
</field>
```

### Configurar campo para que sea repetible
Si es necesario que un campo sea repetible, hay que utilizar el tag `<repeatable>`. Esta configuración acepta los valores `true` o `false`.
```xml
<field>
  <dc-schema>thesis</dc-schema>
  <dc-element>degree</dc-element>
  <dc-qualifier>level</dc-qualifier>
  <label>Nivel de grado de la Tesis</label>
  <input-type>onebox</input-type>
  <hint>Indique el nivel de grado de su trabajo de Tesis según los valores especificados en el estándar de NDLTD.</hint>
  <type-bind>Tesis</type-bind>
  <repeatable>true</repeatable>
  <required>¡Este campo no puede estar vacío! Debe indicar el grado correspondiente a la Tesis.</required>
  <visibility>workflow</visibility>
</field>
```

### Permitir seleccionar el lenguaje relativo al metadato
Es común que a veces un metadato almacene texto en un lenguaje distinto al propio, por ejemplo en Portugués. DSpace permite indicar para cada metadato almacenado en la base de datos el lenguaje correspondiente al mismo. Para permitir la selección del lenguaje desde el formulario, es necesario agregar el tag `<language>` indicando en el mismo el value-pair que tendrá los lenguajes.
```xml
<field>
  <dc-schema>thesis</dc-schema>
  <dc-element>degree</dc-element>
  <dc-qualifier>level</dc-qualifier>
  <label>Nivel de grado de la Tesis</label>
  <input-type>onebox</input-type>
  <hint>Indique el nivel de grado de su trabajo de Tesis según los valores especificados en el estándar de NDLTD.</hint>
  <type-bind>Tesis</type-bind>
  <repeatable>true</repeatable>
  <required>¡Este campo no puede estar vacío! Debe indicar el grado correspondiente a la Tesis.</required>
  <visibility>workflow</visibility>
  <language value-pairs-name="language_values">true</language>
</field>
<!-- ... -->
<form-value-pairs>
  <value-pairs value-pairs-name="language_values" dc-term="{cualquier_valor}">
    <pair>
      <displayed-value>Español</displayed-value>
      <stored-value>es</stored-value>
    </pair>  
    <pair>
      <displayed-value>Inglés</displayed-value>
      <stored-value>en</stored-value>
    </pair>
    <pair>
      <displayed-value>Portugués</displayed-value>
      <stored-value>pt</stored-value>
    </pair>
  </value-pairs>
</form-value-pairs>
```

### Seleccionar valores de una lista desplegable
El estándar NDLTD define 3 valores para este metadato. Con la intención de evitar errores de tipeo o errores por ignorancia, a veces es necesario ofrecer al usuario los valores esperados para este campo, y restringirlo a seleccionar alguno de éstos segun el caso. Podemos configurar el campo para que se visualice como un &lt;select&gt; HTML utilizando un tipo de campo **dropdown** y levante los valores necesarios de un `<value-pairs>`:
```xml
<field>
  <dc-schema>thesis</dc-schema>
  <dc-element>degree</dc-element>
  <dc-qualifier>level</dc-qualifier>
  <label>Nivel de grado de la Tesis</label>
  <input-type value-pairs-name="thesis_degree_levels">dropdown</input-type>
  <hint>Indique el nivel de grado de su trabajo de Tesis según los valores especificados en el estándar de NDLTD.</hint>
  <type-bind>Tesis</type-bind>
  <required>¡Este campo no puede estar vacío! Debe indicar el grado correspondiente a la Tesis.</required>
  <visibility>workflow</visibility>
</field>
<!-- ... -->
<form-value-pairs>
  <value-pairs value-pairs-name="thesis_degree_levels" dc-term="{cualquier_valor}">
    <pair>
      <displayed-value>Undergraduate (pre-masters)</displayed-value>
      <stored-value>0</stored-value>
    </pair>  
    <pair>
      <displayed-value>Masters (pre-doctoral)</displayed-value>
      <stored-value>1</stored-value>
    </pair>
    <pair>
      <displayed-value>Doctoral (includes post-doctoral)</displayed-value>
      <stored-value>2</stored-value>
    </pair>
  </value-pairs>
</form-value-pairs>
```

### Hacer el campo controlado por autoridad
--> TODO <-- !!!!