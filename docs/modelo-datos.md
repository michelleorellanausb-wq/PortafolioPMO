# Modelo de datos

![Diagrama del modelo](img/modelo.png)

Esquema en estrella con dos tablas de hechos (**FactTasks**, **FactAssignees**) que comparten tres dimensiones conformadas (**DimTasks**, **DimProject**, **DimCalendar**).

---

## Tablas de hechos

### FactTasks
**Grano:** 1 fila por tarea · **Origen:** `msdyn_projecttask` + `Project baseline task`

| Columna | Origen en Dataverse | Descripción |
|---|---|---|
| `Project task ID` | `msdyn_projecttaskid` | Clave hacia DimTasks |
| `msdyn_project` | `msdyn_project` | Clave hacia DimProject |
| `ID_TaskStatus` | Calculada (combinación con DimTaskStatus) | Clave hacia DimTaskStatus |
| `Priority` | `msdyn_priority` | Clave hacia DimTaskPriority |
| `Start Date` | `msdyn_scheduledstart` | Inicio programado. Clave hacia DimCalendar |
| `Due Date` | `msdyn_scheduledend` | Fin programado |
| `Duration` | `msdyn_duration` | Duración en días |
| `Effort` | `msdyn_effort` | Esfuerzo planificado (h) |
| `Effort Completed (Hours)` | `msdyn_effortcompleted` | Esfuerzo completado (h) |
| `Effort Remaining (Hours)` | `msdyn_effortremaining` | Esfuerzo restante (h) |
| `% Complete` | `msdyn_progress` | Avance (0 a 1) |
| `Project Bucket` | `msdyn_projectbucketname` | Bucket de Planner |
| `Overdue?` | Calculada en M | "Yes" si no está completada y su fin programado es anterior a la fecha de actualización |
| `Task URL` | Calculada en M | Enlace a la tarea en Planner |
| `Project baseline task.msdyn_taskstartdate` | Línea base | Inicio de la línea base |
| `Project baseline task.msdyn_taskfinishdate` | Línea base | Fin de la línea base |
| `Project baseline task.msdyn_taskduration` | Línea base | Duración de la línea base |
| `Project baseline task.msdyn_taskeffort` | Línea base | Esfuerzo de la línea base (h) |

### FactAssignees
**Grano:** 1 fila por tarea × recurso · **Origen:** `msdyn_resourceassignment`

| Columna | Origen en Dataverse | Descripción |
|---|---|---|
| `msdyn_taskid` | `msdyn_taskid` | Clave hacia DimTasks |
| `msdyn_projectid` | `msdyn_projectid` | Clave hacia DimProject |
| `bookableresource.userid` | `bookableresource.userid` | Clave hacia DimUsers |
| `Start` | `msdyn_start` | Inicio de la asignación. Clave hacia DimCalendar |
| `Finish` | `msdyn_finish` | Fin de la asignación |
| `Total Effort (Hours)` | `msdyn_effort` | Horas asignadas al recurso |
| `Effort Completed (Hours)` | `msdyn_effortcompleted` | Horas completadas por el recurso |
| `Effort Remaining (Hours)` | `msdyn_effortremaining` | Horas restantes del recurso |

---

## Dimensiones

### DimTasks (conformada)
**Grano:** 1 fila por tarea · **Origen:** `msdyn_projecttask` + `TasksWBS`

| Columna | Descripción |
|---|---|
| `Project task ID` | Clave (GUID de la tarea) |
| `Project Task Name` | Nombre de la tarea |
| `msdyn_parenttask` / `Parent Task` | GUID y nombre de la tarea padre |
| `WBS` | Número de esquema (ej. `2.3.1`). Ordenada por `WBS_Sort` |
| `Nivel 1` … `Nivel 4` | Etiqueta del ancestro en cada nivel (ej. `2.3  Diseño`). Ordenadas por su `_Sort` |
| `Profundidad` | Nivel de la tarea dentro de la jerarquía |
| `ExecutableTask` | TRUE si la tarea no tiene subtareas |

### DimProject (conformada)
**Grano:** 1 fila por proyecto · **Origen:** `msdyn_project` + `Roadmap`

| Columna | Descripción |
|---|---|
| `Project` | Clave (GUID del proyecto) |
| `Ticket`, `Customer`, `Project Name` | Partes del nombre del plan separadas por "-" (formato `TICKET - CLIENTE - NOMBRE`), en mayúsculas |
| `Owner` | Designación del equipo propietario del plan (asignada por GUID del equipo) |
| `Project manager` | Project manager del plan |
| `Start Date`, `Finish Date` | Inicio programado y fin del proyecto |
| `Roadmap_name` | Cartera a la que pertenece el proyecto |
| `Roadmap_planstatus` | Estado del plan en la cartera: No iniciado, En progreso, En riesgo, On Hold, Culminado, Sin estado |
| `Roadmap.msdyn_name`, `Roadmap.msdyn_type` | Datos técnicos de la fila de la cartera |
| `ProjectURL` | Enlace al plan en Planner |

### DimCalendar (conformada)
Tabla calculada en DAX. Cubre los años entre la fecha de inicio más antigua y la fecha de fin más tardía de FactTasks.

| Columna | Descripción |
|---|---|
| `Fecha` | Clave |
| `Año`, `Trimestre`, `Mes`, `MesCorto`, `Dia` | Atributos para filtrar y agrupar. `Mes` se ordena por `MesNro` |
| `MesNro`, `NroDia`, `NroTrimestre`, `IdFecha` | Columnas técnicas de orden |
| `Mes Actual`, `Trimestre Actual` | Mes y trimestre de la fecha de actualización |

### DimUsers
**Origen:** `systemuser` (filtrado a una lista de correos) + `Designaciones`

| Columna | Descripción |
|---|---|
| `User` | Clave (GUID del usuario) |
| `Mailbox` | Nombre del usuario |
| `Primary Email` | Correo |
| `Designacion` | Área del especialista |

### DimTaskStatus
| Columna | Descripción |
|---|---|
| `ID_TaskStatus` | Clave (índice generado en Power Query) |
| `Task status` | No iniciado (avance = 0), En progreso (0 < avance < 1), Completado (avance = 1) |

### DimTaskPriority
| Columna | Descripción |
|---|---|
| `Priority` | Clave (código nativo de Planner: 1, 3, 5, 9) |
| `Priority (text)` | Urgente, Importante, Medio, Baja |

---

## Relaciones

| Hecho (*) | Columna del hecho | Dimensión (1) | Columna |
|---|---|---|---|
| FactTasks | `Project task ID` | DimTasks | `Project task ID` |
| FactTasks | `msdyn_project` | DimProject | `Project` |
| FactTasks | `Start Date` | DimCalendar | `Fecha` |
| FactTasks | `ID_TaskStatus` | DimTaskStatus | `ID_TaskStatus` |
| FactTasks | `Priority` | DimTaskPriority | `Priority` |
| FactAssignees | `msdyn_taskid` | DimTasks | `Project task ID` |
| FactAssignees | `msdyn_projectid` | DimProject | `Project` |
| FactAssignees | `Start` | DimCalendar | `Fecha` |
| FactAssignees | `bookableresource.userid` | DimUsers | `User` |

Todas son de dirección única. El archivo `relationships.tmdl` también contiene relaciones con tablas `LocalDateTable_*`, generadas por la opción *Fecha/hora automática*; no forman parte del diseño.
