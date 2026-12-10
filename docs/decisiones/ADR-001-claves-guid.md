# ADR-001: Claves GUID en lugar de índices

- **Estado:** Aceptada

## Contexto
Tras algunas actualizaciones aparecían tareas de otro proyecto bajo el filtro.

## Decisión
Relacionar hechos y dimensiones con los GUID nativos de Dataverse (mayúsculas). Se eliminan los índices `ID_`.

## Motivo
Power Query no garantiza el orden de filas entre evaluaciones; los índices podían cambiar. El GUID es único e inmutable.

## Consecuencias
Impacto de rendimiento despreciable para el volumen actual; menos combinaciones en la carga.
