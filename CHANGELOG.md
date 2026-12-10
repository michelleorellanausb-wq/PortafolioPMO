# Changelog

## [2.0.0] - 2026-12
### Cambiado
- Claves de relación de tareas, proyectos y usuarios migradas de índices a GUID de Dataverse.
- `ExecutableTask` calculada en Power Query (consulta `TasksWBS`).
### Agregado
- Jerarquía WBS aplanada (Nivel 1–4) en `DimTasks`.
- Enlace a Planner (`ProjectURL`, `Task URL`).
- Medidas `TARJETA` para las tarjetas de horas.
- Documentación del proyecto (`README.md`, `docs/`).
### Eliminado
- `FactProjectTeam` del modelo (consulta conservada en el grupo *Not used*).
