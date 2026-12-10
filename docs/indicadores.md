# Glosario de indicadores

Qué significa cada indicador del informe, en lenguaje de negocio.
Las fórmulas están en `…SemanticModel/definition/tables/_Measures.tmdl`.

---

## Reglas comunes

- **Solo tareas ejecutables.** Los conteos y las horas excluyen las tareas resumen (tareas que contienen subtareas). Su esfuerzo ya es la suma de sus hijas; incluirlas duplicaría los valores.
- **Solo proyectos en carteras.** El informe incluye los planes que pertenecen a una cartera de Planner.
- **Datos a la fecha de actualización.** Los valores corresponden al último refresco programado, no al estado en tiempo real de Planner.

---

## Proyectos
El estado es el **estado del plan dentro de la cartera** de Planner.

| Indicador (medida) | Qué significa |
|---|---|
| **Proyectos** (`Projects`) | Cantidad de proyectos dentro de los filtros seleccionados |
| **En progreso** (`In Progress Projects`) | Proyectos con estado *En progreso* |
| **No iniciados** (`Not Started Projects`) | Proyectos con estado *No iniciado* |
| **En riesgo** (`In risk projects`) | Proyectos con estado *En riesgo* |
| **En espera** (`On hold projects`) | Proyectos con estado *On Hold* |
| **Culminados** (`Finished Projects`) | Proyectos con estado *Culminado* |

## Tareas
El estado de una tarea se deriva de su avance: **No iniciado** (0 %), **En progreso** (entre 0 % y 100 %) y **Completado** (100 %).

| Indicador (medida) | Qué significa |
|---|---|
| **Tareas** (`Count Tasks`) | Cantidad de tareas ejecutables |
| **Tareas completadas** (`Count Completed Tasks`) | Tareas ejecutables con avance del 100 % |
| **Tareas pendientes** (`Tasks Remaining`) | Tareas − Tareas completadas |
| **% de tareas completadas** (`% Completed tasks`) | Tareas completadas ÷ Tareas. Mide avance por **cantidad** de tareas |
| **Tareas retrasadas** (`Count Overdue Tasks`) | Tareas ejecutables sin completar cuyo fin programado es anterior a la fecha de actualización |
| **% de tareas retrasadas** (`% Overdue Tasks`) | Tareas retrasadas ÷ Tareas |
| **Fecha de fin** (`Max Due Date`) | Fin programado más tardío entre las tareas del contexto |

## Esfuerzo (horas)

| Indicador (medida) | Qué significa |
|---|---|
| **Horas de esfuerzo** (`Effort Hours`) | Horas planificadas de las tareas ejecutables |
| **Horas completadas** (`Effort Hours Completed`) | Horas ejecutadas según el avance registrado |
| **Horas restantes** (`Effort Hours Remaining`) | Horas de esfuerzo − Horas completadas |
| **% de esfuerzo completado** (`% Completed Effort`) | Horas completadas ÷ Horas de esfuerzo. Mide avance por **trabajo** |
| **Horas de línea base** (`BASELINE Effort Hours`) | Horas planificadas en la línea base. Se comparan con las horas de esfuerzo para ver si el plan creció o se redujo |

> **% de tareas vs. % de esfuerzo.** Pueden diferir: si se completaron muchas tareas pequeñas y quedan pocas grandes, el % de tareas será alto y el de esfuerzo, bajo. El % de esfuerzo refleja mejor el avance real del trabajo.

## Equipo

| Indicador (medida) | Qué significa |
|---|---|
| **Equipo** (`Assignees per task`) | Especialistas con asignaciones en el proyecto, separados por coma. Se muestra cuando la fila corresponde a un solo proyecto; en la fila de total queda vacío |

## Indicadores de presentación
`TARJETA Effort Hours`, `TARJETA Effort Hours completed` y `TARJETA Effort Hours Remaining` muestran las mismas horas como texto (`#,##0 h`), sin decimales ni abreviaturas, para las tarjetas del informe.
