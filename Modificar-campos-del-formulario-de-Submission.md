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

### Seleccionar valores de una lista desplegable


### Hacer el campo controlado por autoridad

### Permitir seleccionar lenguaje relativo al metadato
