# Backlog técnico para estabilización de la base de datos

## 1. Objetivo

Organizar la estabilización del proyecto con historias de usuario técnicas, prioridades, dependencias y criterio de avance medible. El tablero puede implementarse en GitHub Projects, Jira o Trello con las columnas: **Pendiente**, **En curso**, **Bloqueado**, **En validación**, **Terminado**.

## 2. Historias de usuario esenciales

| ID | Historia de usuario | Prioridad | Dependencias | Estado sugerido | Entregable asociado |
|---|---|---|---|---|---|
| HU-001 | Como equipo técnico, quiero identificar y documentar los dominios funcionales del modelo existente para comprender el alcance y las dependencias del sistema. | Alta | Ninguna | Terminado | `docs/analisis_dominios.md` |
| HU-002 | Como equipo de desarrollo, quiero organizar la estructura base del repositorio y definir ramas `develop`, `qa` y `main` para controlar cambios y despliegues. | Alta | HU-001 | Terminado | ambos repos + `docs/flujo_versionamiento.md` |
| HU-003 | Como equipo técnico, quiero contenerizar PostgreSQL para levantar la base en entorno local de forma reproducible. | Alta | HU-002 | Terminado | `PruebaTecnica-DB/docker/` |
| HU-004 | Como equipo técnico, quiero contenerizar Liquibase e integrarlo al proyecto para versionar el DDL de manera controlada. | Alta | HU-002, HU-003 | Terminado | `PruebaTecnica-DB/liquibase/` |
| HU-005 | Como equipo técnico, quiero separar el DDL en changelogs organizados por dominio funcional para facilitar mantenimiento y auditoría de cambios. | Alta | HU-001, HU-004 | Terminado | `01_tables/`, `06_indexes/`, `liquibase/changelogs/` |
| HU-006 | Como responsable de seguridad, quiero diseñar e implementar roles y permisos diferenciados para fortalecer seguridad y trazabilidad operativa. | Alta | HU-001 | En validación | ADR-002 + `09_inserts/01_security_seed.sql` |
| HU-007 | Como equipo de QA, quiero construir un plan de datos de prueba con orden de carga y validaciones para reproducir escenarios funcionales. | Alta | HU-005 | En validación | `docs/plan_datos_prueba.md` + `09_inserts/` |
| HU-008 | Como equipo técnico, quiero documentar decisiones arquitectónicas y seguimiento para mantener trazabilidad del proceso. | Alta | Transversal | Terminado | carpeta `adr/` + `docs/seguimientos.md` |

## 3. Criterios de aceptación resumidos

### HU-001
- Se identifican los dominios exigidos por el instrumento.
- Se documentan relaciones relevantes entre entidades.
- Se explica el orden lógico de dependencias.

### HU-002
- Existe una propuesta clara de uso para `develop`, `qa` y `main`.
- La estructura de los dos repositorios está alineada con el propósito técnico y documental.

### HU-003
- PostgreSQL puede levantarse con Docker.
- Las variables mínimas del entorno quedan parametrizadas.

### HU-004
- Existe un changelog master.
- Cada dominio se migra en orden controlado.
- La ejecución puede hacerse desde contenedor.

### HU-005
- El DDL no queda en un archivo monolítico para su mantenimiento futuro.
- Cada changelog agrupa entidades del mismo dominio.

### HU-006
- Se define una matriz RBAC mínima.
- Se evita asignación manual de permisos fuera del modelo.
- Se conserva trazabilidad de quién asigna roles.

### HU-007
- Hay orden de carga por dependencias.
- Se incluyen scripts de inserción y consultas de validación.
- Existe script de rollback manual.

### HU-008
- Se documentan ADR, seguimiento y plan de trabajo inicial.
- La documentación es coherente entre sí.

## 4. Priorización por fases

### Fase 1 - Base de estabilización
- HU-001
- HU-002
- HU-003
- HU-004
- HU-005

### Fase 2 - Seguridad y datos
- HU-006
- HU-007

### Fase 3 - Continuidad técnica
- HU-008
- Implementación del nuevo dominio de incidencias de equipaje
- Validaciones adicionales y preparación para QA
