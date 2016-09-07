****Los campos en el formulario de carga pueden ser configurados utilizando distintas opciones, tal como se explica en la sección [fields](https://github.com/CICBA/DSpace/wiki/Submission-y-Workflow#field). Acá ejemplificaremos distintas alternativas utilizando el metadato [thesis.degree](https://sites.google.com/a/ndltd.org/ndltd/standards/metadata#thesis.degree), metadatos específicos para las Tesis que indican el nivel de grado que correspondiente al trabajo, y que, según el estandar, contempla 3 altenativas para su valor: _Undergraduate_, _Masters_, _Doctoral_.

### Agregar campo
Para agregar un campo para el metadato 'thesis.degree' de forma sencilla, es necesario configurar el siguiente `<field>`:
```xml
<field>
  <dc-schema>thesis</dc-schema>
  <dc-element>degree</dc-element>
  <label>Nivel de grado de la Tesis</label>
  <input-type>onebox</input-type>
  <hint>Indique el nivel de grado de su trabajo de Tesis según los valores especificados en el estándar de NDLTD.</hint>
</field>
```
### Restringir a una tipología documental en particular

### Configurar obligatoriedad del campo

### Simplificar carga para usuario de Submission

### Configurar vista para usuario de Workflow

### Configurar campo para que sea repetible

### Seleccionar valores de una lista desplegable

### Hacer el campo controlado por autoridad

### Permitir seleccionar lenguaje relativo al metadato
