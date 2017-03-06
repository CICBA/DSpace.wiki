El módulo de Embargo es utilizado para asignar embargos sobre los ítems del repositorio. Un **embargo** es una restricción sobre el acceso a un determinado ítem luego de su publicación durante un determinado *período de tiempo*, ya sea a sus metadatos y bitstreams, o únicamente a sus bitstreams. Durante este período de tiempo, sólo el submitter de una publicación (o algun usuario con permiso de ADMIN sobre la misma) puede acceder al contenido embargado y la publicación se mantiene restringida al resto del público.

#### Funcionamiento del módulo de embargo actual
El módulo de embargo actual se basa en la existencia de "Resource Policies" restrictivas sobre el acceso a un determinado ítem. Una [ResourcePolicy](https://wiki.duraspace.org/display/DSDOC6x/Embargo#Embargo-ResourcePolicy) es un elemento del modelo de DSpace que determina permisos sobre los DSpaceObjects que habitan el repositorio, p.e. permiso de LECTURA, MODIFICACIÓN, etc.

A través del uso del módulo de Embargo durante el Submission, estas ResourcePolicy son creadas automáticamente cada vez que asignamos un embargo, y son guardadas en la base de datos un elemento como el que sigue:


policy_id | resource_type_id | resource_id | action_id | start_date | end_date |  rpname  | rptype | rpdescription | eperson_id | epersongroup_id  | dspace_object
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
37266 |  2 | 736 | 0 | 2017-06-29 |  |  | TYPE_CUSTOM | Licencia Elsevier |  | 1a93579f-b8dc-XXXX-YYYY-b7fe91083763 | 47140beb-2650-AAAA-BBBB-28d0b1ee3b98

Esta Resource Policy dice lo siguiente:
> El grupo **Anonymous** (1a93579f-b8dc-XXXX-YYYY-b7fe91083763) tendrá permiso de [LECTURA](https://github.com/CICBA/DSpace/blob/dspace-cic-6.0-rc2.2/dspace-api/src/main/java/org/dspace/core/Constants.java#L75) sobre el DSpaceObject con id '47140beb-2650-AAAA-BBBB-28d0b1ee3b98' a partir del día **2017-06-29**.

Previa a la fecha indicada, el acceso está restringido a cualquier Anonymous que entre a DSpace.

