# PruebaTecnica-Docs

Repositorio documental de la prueba técnica. Aquí se concentra la evidencia escrita que sustenta el análisis del modelo, las decisiones arquitectónicas y la planeación del trabajo.

## Contenido

- `docs/analisis_dominios.md`
- `docs/backlog_tecnico.md`
- `docs/plan_datos_prueba.md`
- `docs/seguimientos.md`
- `adr/ADR-001-nuevo-dominio-incidencias-equipaje.md`
- `adr/ADR-002-roles-permisos-rbac.md`
- `adr/ADR-003-versionamiento-ddl-con-liquibase.md`
- `adr/ADR-004-estrategia-ramas-develop-qa-main.md`
- `adr/ADR-005-datos-prueba-y-validaciones.md`

## Relación con el repositorio DB

- `PruebaTecnica-DB` contiene scripts, Docker, Liquibase, seeds y rollbacks.
- `PruebaTecnica-Docs` contiene análisis, decisiones, backlog, plan de trabajo y seguimiento.

La separación permite mantener evidencia documental limpia sin mezclarla con artefactos ejecutables de base de datos.
