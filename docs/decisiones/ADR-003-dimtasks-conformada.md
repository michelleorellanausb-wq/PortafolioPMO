# ADR-003: DimTasks como dimensión conformada

- **Estado:** Aceptada

## Decisión
Mantener DimTasks aunque comparta grano con FactTasks (relación efectiva 1:1, declarada *:1 de dirección única).

## Motivo
FactAssignees requiere los atributos de la tarea; unirla a FactTasks obligaría a una relación hecho-hecho. En Power BI, 1:1 filtra en ambas direcciones.

## Regla
DimTasks solo contiene atributos descriptivos.
