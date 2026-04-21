# Seguimiento técnico

## Registro inicial de trabajo

| Actividad | Evidencia |
|---|---|
Revisión del instrumento de evaluación y del archivo `modelo_postgresql.sql` | análisis base y dominios identificados |
Separación del DDL por dominios y tipos de objeto | repositorio `PruebaTecnica-DB` organizado |
Diseño de estrategia de versionamiento con Liquibase | `liquibase/changelog-master.xml` y changelogs por dominio |
Diseño de despliegue local con contenedores | `docker/docker-compose.yml` |
Redacción de ADR y backlog técnico | carpeta `adr/` y `docs/backlog_tecnico.md` |
Construcción de seeds y validaciones | carpeta `09_inserts/` |

## Decisiones relevantes tomadas

1. Mantener el archivo original completo y, en paralelo, separarlo por dominios para su mantenimiento futuro.
2. Utilizar dos repositorios: uno técnico para la base y otro documental para ADR + análisis.
3. Implementar Liquibase consumiendo los scripts SQL ya organizados, evitando duplicar la fuente de verdad.
4. Proponer el dominio adicional de incidencias de equipaje por su valor operacional y por reutilizar entidades ya existentes.
5. Mantener los datos de prueba fuera del baseline productivo y versionarlos como scripts independientes.
