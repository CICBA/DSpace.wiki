Configuración

Para habilitar el uso de licencias CC basta con descomentar el step _CCLicenseStep_ del archivo item-submission.xml del directorio de configuración

`      <!--Step 6 will be to select a Creative Commons License-->`
      `<!-- Uncomment this step to allow the user to select a Creative Commons license -->`
      `<step>`
        `<heading>submit.progressbar.CClicense</heading>`
        `<processing-class>org.dspace.submit.step.CCLicenseStep</processing-class>`
        `<jspui-binding>org.dspace.app.webui.submit.step.JSPCCLicenseStep</jspui-binding>`
                `<xmlui-binding>org.dspace.app.xmlui.aspect.submission.submit.CCLicenseStep</xmlui-binding>`
                `<workflow-editable>false</workflow-editable>`
      `</step>`
