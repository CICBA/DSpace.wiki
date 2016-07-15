La vista de una pagina se crea a partir de un DRI generado. Se utiliza XSL para transformar la informacion del DRI que esta en formato XML al html que sera interpretado por el navegador.

Para modificar la vista se debe identificar el archivo xsl encargado de procesar el elemento en cuestion. Los archivos encargados de crear la vista de CIC estan ubicados en [DSpace]/[Install]/webapps/xmlui/themes, en esa carpeta deberia haber una carpeta para el tema especifico de CIC, donde deberían agregarse todos los cambios a la vista

*Tutorial de xsl*
http://www.w3schools.com/xsl/

*Tutorial xpath*
http://www.w3schools.com/xsl/xpath_intro.asp


**i18n**

En la carpeta [DSpace]/[Install]/webapps/xmlui/i18n se encuentran los archivos de internacionalizacion, estos archivos definen los terminos que puedan llegar a ser internacionalizables en el idioma que corresponde. Cuando se da forma a la vista desde el XSL, estos terminos son referenciados de una misma forma, y, de acuerdo al idioma en el que este la pagina, se carga el termino desde el archivo de idiomas que corresponda


