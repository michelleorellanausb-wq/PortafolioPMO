# Consultas de Power Query

Todas las consultas se conectan al entorno `org873b56e2.crm.dynamics.com` con `CommonDataService.Database`.

---

## Consultas auxiliares (grupo Aux, sin carga)
Código en `…SemanticModel/definition/expressions.tmdl`.

### TasksWBS
Reconstruye el número de esquema (EDT/WBS), que Dataverse no expone, a partir de la jerarquía padre-hijo de `msdyn_projecttask` ([ADR-002](decisiones/ADR-002-wbs-power-query.md)).

| Paso | Qué hace |
|---|---|
| 1. Origen | Lee `msdyn_projecttask` |
| 2. Columnas | `msdyn_projecttaskid`, `msdyn_project`, `msdyn_parenttask`, `msdyn_displaysequence`, `msdyn_subject` |
| 3. Normalizar | Convierte los GUID a texto en mayúsculas |
| 4. Posición | Agrupa por proyecto y padre, ordena por `msdyn_displaysequence` y numera 1, 2, 3… (`IndexInParent`) |
| 5. Diccionarios | Registros en memoria tarea → padre, tarea → posición y tarea → nombre (búsqueda rápida, sin combinaciones) |
| 6. Funciones | `GetPath` (recursiva) devuelve la ruta desde la raíz hasta la tarea; `NumOf` la convierte en `1.2.3`; `SortOf` en `0001.0002.0003` |
| 7. Columnas base | `WBS`, `WBS_Sort` y `Profundidad` |
| 8. Niveles | `Nivel 1` a `Nivel 4` con su `_Sort`. Para más niveles, cambiar `MaxNiveles` |
| 9. Ejecutables | `ExecutableTask` = TRUE si la tarea no es padre de ninguna otra |
| 10. Resultado | Devuelve el ID de la tarea y las columnas anteriores |

Se combina con **DimTasks** por `msdyn_projecttaskid` (externa izquierda).

### Designaciones
Tabla escrita manualmente (`#table`) con el GUID de cada usuario (`ID_Resources`) y su designación. Se combina con **DimUsers** por `systemuserid`.

> Al incorporar un especialista, agregar una fila con su GUID y designación.

### Roadmap
Lee `msdyn_roadmap` (carteras de Planner), expande el ID del proyecto vinculado (`msdyn_roadmaprowlink.msdyn_externalprojectid`) y lo pasa a mayúsculas. Se combina con **DimProject**.

### Project baseline task
Lee `msdyn_projectbaselinetaskdata` (línea base por tarea) y conserva el ID de la tarea, duración, esfuerzo, inicio y fin. Se combina con **FactTasks**.

---

## Dimensiones (grupo Dims)
Código en `…SemanticModel/definition/tables/<Tabla>.tmdl`.

### DimProject
1. Lee `msdyn_project`: ID, propietario, nombre, fechas y project manager.
2. Asigna la designación del equipo propietario según su GUID (paso `CUSTOM COL DESIGNACION`).
3. Construye la URL del plan en Planner.
4. Pasa el nombre a mayúsculas y lo separa por "-" en `Ticket`, `Customer` y `Project Name`.
5. Combina con `Roadmap` y conserva solo las filas de proyectos en carteras (`msdyn_type = 3`).
6. Traduce el estado del plan (`msdyn_portfolioplanstatus`) a texto en `Roadmap_planstatus`.

### DimTasks
1. Lee `msdyn_projecttask`: ID, nombre, padre y nombre del padre.
2. Combina con `TasksWBS` y expande WBS, niveles, profundidad y `ExecutableTask`.

### DimUsers
1. Lee `systemuser` y filtra los usuarios por una lista de correos de Consein.
2. Combina con `Designaciones` por GUID.

### DimTaskStatus
Obtiene los valores distintos del estado (calculado desde `msdyn_progress`) y les asigna un índice (`ID_TaskStatus`).

### DimTaskPriority
Obtiene los valores distintos de `msdyn_priority` y los traduce a texto.

---

## Hechos (grupo Facts)

### FactTasks
1. Lee `msdyn_projecttask` con las columnas de esfuerzo, fechas, avance, bucket y prioridad.
2. Construye la URL de la tarea en Planner.
3. Calcula el estado desde `msdyn_progress` y obtiene `ID_TaskStatus` combinando con DimTaskStatus.
4. Combina con `Project baseline task` para traer la línea base.
5. Calcula `Overdue?`: "Yes" si el avance es menor a 1 y el fin programado es anterior a la fecha de la actualización.
6. Elimina los nombres de tarea y padre (están en DimTasks).

### FactAssignees
1. Lee `msdyn_resourceassignment`: proyecto, tarea, recurso, horas e inicio y fin.
2. Expande el usuario del recurso (`bookableresource.userid`).

---

## Consultas sin uso (grupo Not used)
`FactProjectTeam`, `Project baseline`, `Labels`, `Task to label` y `Roadmap items` se conservan en `expressions.tmdl` pero no alimentan ninguna tabla del modelo.
