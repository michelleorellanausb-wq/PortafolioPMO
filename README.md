# Portafolio de Proyectos PMO

Informe de Power BI para el seguimiento del portafolio de proyectos de Consein gestionados en **Planner Premium**. Los datos se leen desde **Microsoft Dataverse**, se transforman en **Power Query** y se modelan en un **esquema en estrella con dos tablas de hechos**.

> **Responsable:** Michelle Orellana · PMO / Operaciones
> **Historial de cambios:** [CHANGELOG.md](CHANGELOG.md)

---

## Índice
1. [Arquitectura](#1-arquitectura)
2. [Estructura del repositorio](#2-estructura-del-repositorio)
3. [Dónde encontrar cada elemento](#3-dónde-encontrar-cada-elemento)
4. [Fuentes de datos](#4-fuentes-de-datos)
5. [Consultas de Power Query](#5-consultas-de-power-query)
6. [Modelo de datos](#6-modelo-de-datos)
7. [Relaciones](#7-relaciones)
8. [Reglas del modelo](#8-reglas-del-modelo)
9. [Seguridad](#9-seguridad)
10. [Cómo trabajar con el proyecto](#10-cómo-trabajar-con-el-proyecto)
11. [Publicación](#11-publicación)
12. [Documentación adicional](#12-documentación-adicional)

---

## 1. Arquitectura

```
Planner Premium ──► Dataverse ──► Power Query ──► Modelo semántico ──► Informe ──► App del área "Operaciones"
   (planes y        (tablas msdyn_*   (consultas M)   (estrella + DAX)    (Power BI Service)
    carteras)        y systemuser)
```

- Planner Premium guarda planes, tareas, asignaciones, líneas base y carteras en Dataverse.
- Power BI se conecta con el conector **Dataverse** (`CommonDataService.Database`) en modo **Importación**.
- Entorno: `org873b56e2.crm.dynamics.com`.
- El informe se publica en el área de trabajo **Operaciones** y se distribuye mediante su aplicación.

## 2. Estructura del repositorio

```
├── Portafolio de Proyectos PMO.pbip            ← abrir este archivo en Power BI Desktop
├── Portafolio de Proyectos PMO.Report/         ← informe (páginas y visuales)
├── Portafolio de Proyectos PMO.SemanticModel/  ← modelo semántico en formato TMDL
│   └── definition/
│       ├── model.tmdl            ← configuración del modelo y grupos de consultas
│       ├── expressions.tmdl      ← consultas sin carga (Aux y Not used)
│       ├── relationships.tmdl    ← relaciones
│       └── tables/               ← un archivo .tmdl por tabla cargada
├── docs/                         ← documentación funcional y técnica
├── README.md
├── CHANGELOG.md
└── .gitignore                    ← generado por Power BI Desktop
```

> Los archivos `.tmdl` son texto. Se pueden leer en GitHub o VS Code sin abrir Power BI.

## 3. Dónde encontrar cada elemento

| Busco… | Archivo |
|---|---|
| Columnas de una tabla del modelo | `…SemanticModel/definition/tables/<Tabla>.tmdl` |
| Consulta M de una tabla cargada | Mismo archivo, sección `partition <Tabla> = m` |
| Consultas auxiliares (sin carga) | `…SemanticModel/definition/expressions.tmdl` (buscar `expression <Nombre>`) |
| Tabla calendario (DAX) | `tables/DimCalendar.tmdl`, sección `partition DimCalendar = calculated` |
| Medidas DAX | `tables/_Measures.tmdl` |
| Relaciones | `…SemanticModel/definition/relationships.tmdl` |
| Grupos de consultas | `…SemanticModel/definition/model.tmdl` (`queryGroup`) |
| Significado de cada indicador | [docs/indicadores.md](docs/indicadores.md) |

## 4. Fuentes de datos

| Tabla de Dataverse | Contenido | Se usa en |
|---|---|---|
| `msdyn_project` | Proyectos (planes premium) | DimProject |
| `msdyn_roadmap` | Carteras de Planner y su estado | `Roadmap` → DimProject |
| `msdyn_projecttask` | Tareas, jerarquía, fechas, esfuerzo, avance, prioridad | DimTasks, FactTasks, DimTaskStatus, DimTaskPriority, `TasksWBS` |
| `msdyn_projectbaselinetaskdata` | Línea base por tarea | `Project baseline task` → FactTasks |
| `msdyn_resourceassignment` | Asignaciones y horas por recurso y tarea | FactAssignees |
| `systemuser` | Usuarios | DimUsers |

Autenticación: cuenta organizacional (OAuth2). Las credenciales **no** se guardan en el repositorio.

## 5. Consultas de Power Query

| Grupo | Consulta | ¿Se carga? | Dónde está | Función |
|---|---|---|---|---|
| **Facts** | `FactTasks` | Sí | `tables/FactTasks.tmdl` | Métricas por tarea |
| | `FactAssignees` | Sí | `tables/FactAssignees.tmdl` | Horas por tarea y recurso |
| **Dims** | `DimProject` | Sí | `tables/DimProject.tmdl` | Atributos del proyecto y su cartera |
| | `DimTasks` | Sí | `tables/DimTasks.tmdl` | Atributos de la tarea y jerarquía WBS |
| | `DimTaskStatus` | Sí | `tables/DimTaskStatus.tmdl` | Estado de la tarea |
| | `DimTaskPriority` | Sí | `tables/DimTaskPriority.tmdl` | Prioridad de la tarea |
| | `DimUsers` | Sí | `tables/DimUsers.tmdl` | Especialistas y su designación |
| **Aux** | `TasksWBS` | No | `expressions.tmdl` | Reconstruye la EDT/WBS y `ExecutableTask` |
| | `Designaciones` | No | `expressions.tmdl` | Tabla manual: designación de cada usuario |
| | `Roadmap` | No | `expressions.tmdl` | Carteras y su estado |
| | `Project baseline task` | No | `expressions.tmdl` | Línea base por tarea |
| | `_Measures` | Sí (solo medidas) | `tables/_Measures.tmdl` | Medidas del informe |
| **Not used** | `FactProjectTeam`, `Project baseline`, `Labels`, `Task to label`, `Roadmap items` | No | `expressions.tmdl` | Consultas de versiones anteriores, sin uso |

`DimCalendar` no es una consulta de Power Query: es una **tabla calculada en DAX**.

Explicación detallada de cada consulta: [docs/power-query.md](docs/power-query.md).

## 6. Modelo de datos

![Diagrama del modelo](docs/img/modelo.png)

| Tabla | Tipo | Grano | Clave | Contenido principal |
|---|---|---|---|---|
| **FactTasks** | Hecho | 1 fila por tarea | `Project task ID` | Duración, esfuerzo, esfuerzo completado y restante, % completado, fechas, prioridad, bucket, línea base, `Overdue?`, URL de la tarea |
| **FactAssignees** | Hecho | 1 fila por tarea × recurso | `msdyn_taskid` + `bookableresource.userid` | Horas asignadas, completadas y restantes por especialista; inicio y fin de la asignación |
| **DimTasks** | Dimensión conformada | 1 fila por tarea | `Project task ID` | Nombre, tarea padre, WBS, Nivel 1–4, Profundidad, `ExecutableTask` |
| **DimProject** | Dimensión conformada | 1 fila por proyecto | `Project` (GUID) | Ticket, cliente, nombre, owner, project manager, cartera, estado del plan, fechas, URL a Planner |
| **DimCalendar** | Dimensión conformada | 1 fila por día | `Fecha` | Año, trimestre, mes (ordenado por número), mes corto |
| **DimUsers** | Dimensión | 1 fila por usuario | `User` (GUID) | Nombre, correo, designación |
| **DimTaskStatus** | Dimensión | 1 fila por estado | `ID_TaskStatus` | No iniciado, En progreso, Completado |
| **DimTaskPriority** | Dimensión | 1 fila por prioridad | `Priority` | Urgente, Importante, Medio, Baja |
| **_Measures** | Tabla de medidas | — | — | Medidas explícitas |

**Por qué hay dos hechos:** FactTasks responde preguntas del proyecto (avance, fechas, línea base) y FactAssignees responde preguntas de los recursos (horas por especialista o designación). Tienen distinto grano y solo se conectan a través de las dimensiones compartidas ([ADR-003](docs/decisiones/ADR-003-dimtasks-conformada.md)).

## 7. Relaciones

Todas son **varios a uno** (`*:1`) con **dirección de filtro única**, desde la dimensión hacia el hecho. No hay relaciones bidireccionales ni relaciones entre hechos.

| Hecho (*) | Columna del hecho | Dimensión (1) | Columna de la dimensión |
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

Definición exacta: `…SemanticModel/definition/relationships.tmdl`.

## 8. Reglas del modelo

1. **Claves:** se usan los GUID nativos de Dataverse ([ADR-001](docs/decisiones/ADR-001-claves-guid.md)).
2. **Origen de las horas:** por proyecto o tarea → `FactTasks`; por especialista o designación → `FactAssignees`. No se suman ambas en una misma medida.
3. **Tareas ejecutables:** las medidas de conteo y esfuerzo filtran `DimTasks[ExecutableTask] = TRUE` para no contar dos veces el esfuerzo de las tareas resumen. Además, existe un filtro de todas las páginas con la misma condición.
4. **Visuales con solo columnas de DimTasks:** deben incluir una medida de FactTasks (por ejemplo, *Count Tasks*). Las dimensiones no se filtran entre sí.
5. **Fechas:** las fechas que se muestran fila por fila vienen de los hechos; `DimCalendar` se usa para filtrar y agrupar por la fecha de inicio.
6. **Proyectos en carteras:** DimProject solo incluye los proyectos asociados a una cartera de Planner (filtro `Roadmap.msdyn_type = 3`). Un plan que no esté en ninguna cartera no aparece en el informe.
7. **Medidas:** son explícitas y están en `_Measures`.

## 9. Seguridad

El modelo actual **no tiene roles de seguridad a nivel de fila (RLS)** definidos en el TMDL. El acceso se controla con los permisos del área de trabajo y las audiencias de la aplicación. Ver [docs/seguridad-y-publicacion.md](docs/seguridad-y-publicacion.md).

## 10. Cómo trabajar con el proyecto

**Primera vez**
1. Clonar el repositorio en una carpeta local **fuera de OneDrive** (por ejemplo `C:\Repos`).
2. Abrir `Portafolio de Proyectos PMO.pbip` con Power BI Desktop.
3. Actualizar e iniciar sesión en Dataverse con una cuenta con acceso al entorno.

**Para cada cambio**
1. Crear una rama: `feature/<descripcion>` o `fix/<descripcion>`.
2. Hacer los cambios en Power BI Desktop y guardar.
3. Revisar qué cambió (`git status`, `git diff`).
4. Confirmar, subir la rama y abrir un **Pull Request** hacia `main`.
5. Si el cambio afecta el diseño del modelo, agregar un ADR en `docs/decisiones/`.
6. Registrar el cambio en `CHANGELOG.md`.

**Mantenimiento recurrente**
- **Nuevo especialista:** agregarlo al filtro de correos de `DimUsers` y a la tabla `Designaciones`.
- **Nueva designación de equipo propietario:** agregar el GUID del equipo en el paso `CUSTOM COL DESIGNACION` de `DimProject`.

## 11. Publicación

1. Publicar desde Power BI Desktop en el área de trabajo **Operaciones** y elegir **Reemplazar**.
2. Revisar el informe en el área de trabajo.
3. Hacer clic en **Actualizar aplicación** para que los cambios lleguen a los usuarios.

No eliminar el informe para volver a subirlo: se pierden enlaces, suscripciones y la configuración de la aplicación.

## 12. Documentación adicional

| Documento | Contenido |
|---|---|
| [docs/modelo-datos.md](docs/modelo-datos.md) | Columnas de cada tabla y relaciones |
| [docs/power-query.md](docs/power-query.md) | Explicación de cada consulta de Power Query |
| [docs/indicadores.md](docs/indicadores.md) | Glosario de indicadores en lenguaje de negocio |
| [docs/seguridad-y-publicacion.md](docs/seguridad-y-publicacion.md) | Acceso, publicación y actualización |
| [docs/decisiones/](docs/decisiones/) | Registro de decisiones de diseño (ADR) |
