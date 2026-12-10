# ADR-002: Jerarquía WBS aplanada en Power Query

- **Estado:** Aceptada

## Contexto
Dataverse no expone la EDT; la matriz solo mostraba el padre inmediato.

## Decisión
Aplanar la jerarquía padre-hijo (Nivel 1–4) en Power Query e integrarla en DimTasks.

## Motivo
Las columnas personalizadas en M comprimen mejor que las calculadas en DAX; tolera padres faltantes (PATH falla).
