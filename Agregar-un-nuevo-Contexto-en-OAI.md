# Agregar un nuevo Contexto en OAI

Para agregar un nuevo contexto en OAI es necesario agregar en el archivo [dspace]/config/crosswalks/oai/xoai.xml
lo siguiente

    	<Context baseurl="snrd" name="srnd context">
    	    <Transformer ref="snrdTransformer"/>
    		<Filter ref="snrdFilter"/>
    		<Set ref="snrdSet"/>
    		<Format ref="oaidc"/>
    		<Format ref="xoai"/>
    		
    		<Description>
    			This context complies with SNRD rules.
    		</Description>
    	</Context>
    


