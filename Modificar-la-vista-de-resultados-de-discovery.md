Los resultados de Discovery se visualizan al realizar una búsqueda en **/discovery?query=<término de búsqueda>**.

#### Modificar vista de los resultados
Los visualización de los resultados de Discovery es realizada por el archivo [dspace/modules/xmlui/src/main/webapp/themes/cicba/lib/xsl/aspect/artifactbrowser/discovery.xsl](https://github.com/CICBA/DSpace/blob/dspace-cic-6.0-rc2.2/dspace/modules/xmlui/src/main/webapp/themes/cicba/lib/xsl/aspect/artifactbrowser/discovery.xsl).

![Firebug resultados discovery](http://i570.photobucket.com/albums/ss142/adornofacundo/resultados_discovery_fuente_zpsjphtlz7g.png)

Actualmente, como se ve en la imagen superior, la estructura que posee cada resultado es la siguiente:

```xml
<li class="row artifact-info">
   <!-- Fecha -->
   <div class="col-md-1" style="text-align:center">
      <span class="dcterms-issued">1971</span>
   </div>
   
   <!-- Resumen -->
   <div class="col-md-9">
      <div class="row">
         <div class="col-md-12 artifact-title">
            <span class="dc-title">
               <a href="/handle/11746/583">Simposio RILEM sobre prácticas corrientes de control de calidad del hormigón en los países de Latinoamérica: Informe argentino</a>
            </span>
         </div>
      </div>
      <div class="row">
         <div class="col-md-12">
            <span class="dcterms-creators">Fava, Alberto S. C.;</span>
         </div>
      </div>
      <div class="row">
         <div class="col-md-12">
            SIMPOSIO RILEM SOBRE PRACTICAS CORRIENTES DE CONTROL DE CALIDAD DEL HORMIGON EN LOS PAISES DE LATINOAMERICA <span class="highlight">INFORME</span>  ARGENTINO Ing. Alberto S. C. Fava Serie II, nº 182 TEMARIO GENERAL a) En general, en obras privadas de...
            <br />
         </div>
      </div>
   </div>
   
   <!-- Tipología documental-->
   <div class="col-md-2">
      <div class="row discovery-metadata-dc_type">
         <span class="metadata-dc_type">Artículo</span>
      </div>
   </div>
</li>
```
Si quisiéramos agregar un nuevo metadato al resultado de búsqueda para que sea más descriptivo, habría que modificar esta estructura. La misma está construida utilizando clases de Bootstrap que implementan el [grid-system](http://getbootstrap.com/css/#grid) de Bootstrap. Cualquier cambio que se realice tendrá que tener en cuenta esta estructura.

En el DRI resultante se muestran todos los metadatos de los items que coinciden con el término de búsqueda solicita, aunque los mismos son devueltos por Discovery de forma paginada. El camino hacia los [resultados](http://digital.cic.gba.gob.ar/discover?query=informe&XML) en el DRI se muestra en la imagen de mas abajo. Teniendo esta fuente de metadatos a disposición podremos imprimir cualquier campo que nos interese mostrar.

![DRI - resultados Discovery](http://i570.photobucket.com/albums/ss142/adornofacundo/discovery_resultados_DRI_zpswovkywrx.png) 


