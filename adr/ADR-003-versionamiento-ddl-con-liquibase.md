# ADR-003 - Implementar Liquibase para administrar el versionamiento del DDL

## Estado
Aceptado.

## Contexto
El archivo entregado `modelo_postgresql.sql` concentra toda la estructura en un único script. Esa forma es válida como línea base de análisis, pero no es suficiente para una evolución segura del esquema a lo largo del tiempo.

## Problema
Sin una herramienta de migración, el equipo no tiene control de cambios, orden de ejecución ni historial auditable del DDL. Esto incrementa el riesgo de inconsistencias entre ambientes.

## Decisión
Adoptar Liquibase como mecanismo oficial de versionamiento del esquema, usando:
- `changelog-master.xml` como punto de entrada
- un changelog por dominio funcional
- reutilización de los scripts SQL organizados en `01_tables/` y `06_indexes/`
- seeds fuera del baseline productivo

## Justificación técnica
- permite trazabilidad de cambios por ambiente
- hace reproducible el despliegue de base de datos
- evita mantener un único script monolítico para futuras versiones
- alinea la estructura del repositorio con el criterio del instrumento de evaluación

## Consecuencias e impacto esperado
### Positivas
- despliegues repetibles y auditables
- menor riesgo de divergencia entre desarrollo, QA y producción
- facilidad para revisar cambios por dominio

### Consideraciones
- exige disciplina: todo cambio de DDL debe pasar por changelog
- se deben probar rollback y compatibilidad antes de promover a `main`
