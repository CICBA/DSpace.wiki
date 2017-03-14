# Acceder al log

* DSpace log: 
  * **[dspace]/log/dspace.log** (generalmente)
* Solr log: 
  * **[dspace]/log/solr.log** (generalmente)
* Tomcat log directory: **[tomcat]/logs** (generalmente)
  *  **[tomcat]** instalación de tomcat.
* (Sólo para XMLUI) Cocoon log: 
  * **[dspace]/log/cocoon.log**


Para ver el log de dspace en tiempo real, se puede ejecutar el siguiente comando en linux

```
tail -F /var/logs/dspace.log
```

que dará una salida similar a 

```

 
2009-05-18 12:52:45,935 WARN  org.dspace.app.webui.servlet.DSpaceServlet @ name\
@place:session_id=F32DD4066DD475B8841A2A2204961B9A:ip_addr=1.2\
.3.4:database_error:org.postgresql.util.PSQLException: ERROR: duplicate key \
violates unique constraint "metadatafieldregistry_pkey"
org.postgresql.util.PSQLException: ERROR: duplicate key violates unique constra\
int "metadatafieldregistry_pkey"
        at org.postgresql.core.v3.QueryExecutorImpl.receiveErrorResponse(QueryE\
xecutorImpl.java:1525)
```

