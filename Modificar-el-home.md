Para modificar la página de inicio o *home* de la aplicación, es necesario:

1. Localizar el `<xsl:template name="buildHome">` en el archivo `dspace/modules/xmlui/src/main/webapp/themes/cicba/lib/xsl/core/html-body-content.xsl`.
2. Aplicar los cambios necesarios.
3. Recompilar todo el proyecto.

Por ejemplo, imaginemos que queremos agregar un Carousel de redes sociales utilizando Bootstrap, entonces agregamos el siguiente fragmento de código en el template:

**html-body-content.xsl**
```xml
<xsl:template name="buildHome">
   <!-- ... -->
   <div data-ride="carousel" class="carousel slide" id="myCarousel">
      <ol class="carousel-indicators">
        <li class="active" data-slide-to="0" data-target="#myCarousel"></li>
        <li data-slide-to="1" data-target="#myCarousel" class=""></li>
        <li data-slide-to="2" data-target="#myCarousel" class=""></li>
      </ol>
      <div role="listbox" class="carousel-inner">
        <div class="item active">
          <img alt="First slide" src="https://www.plagiarismtoday.com/wp-content/uploads/2011/10/facebook-logo-250x250.png" class="first-slide center-block"/>
          <div class="container">
            <div class="carousel-caption center-block">
              <h1>FACEBOOK</h1>
              <p>Visita la página de Facebook de nuestro sitio...</p>
           </div>
          </div>
        </div>
        <div class="item">
          <img alt="Second slide" src="http://res.gsminfo.nl/images/wp979dwtcjuerwc6pk3xv5s5jb/250x250/youtube.png" class="second-slide center-block"/>
          <div class="container">
            <div class="carousel-caption center-block">
              <h1>Youtube</h1>
              <p>Visita el canal de YouTube de nuestro sitio...</p>
            </div>
          </div>
        </div>
        <div class="item">
          <img alt="Third slide" src="http://www.philosopher.eu/wp-content/uploads/2013/10/twitter-logo-250x250.jpg" class="third-slide center-block"/>
          <div class="container">
            <div class="carousel-caption center-block">
              <h1>Twitter</h1>
              <p>Visita la cuenta de Twitter de nustro sitio...</p>
            </div>
          </div>
        </div>
      </div>
      <a data-slide="prev" role="button" href="#myCarousel" class="left carousel-control">
        <span aria-hidden="true" class="glyphicon glyphicon-chevron-left"></span>
        <span class="sr-only">Previous</span>
      </a>
      <a data-slide="next" role="button" href="#myCarousel" class="right carousel-control">
        <span aria-hidden="true" class="glyphicon glyphicon-chevron-right"></span>
        <span class="sr-only">Next</span>
      </a>
    </div>
   <!-- ... -->
</xsl:template>
```
El resultado de agregar este código se visualiza más abajo.

![Carousel_home_ejemplo](http://i570.photobucket.com/albums/ss142/adornofacundo/carousel_cic_digital_zpsnemrvod6.png)