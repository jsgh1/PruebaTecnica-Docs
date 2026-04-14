# ADR-005 - Versionar datos de prueba y consultas de validación como artefactos controlados

## Estado
Aceptado.

## Contexto
La evaluación exige un plan de poblamiento de datos de prueba con orden por dependencias, scripts documentados y validaciones asociadas. La línea base no trae estos artefactos.

## Problema
Sin datos de prueba versionados, el equipo no puede reproducir escenarios funcionales ni validar correctamente el despliegue del esquema en ambientes nuevos.

## Decisión
Mantener los datos de prueba en scripts SQL separados del baseline productivo y organizados por etapas:
1. referencia
2. seguridad
3. operación
4. flujo comercial
5. dominio adicional de incidencias
6. consultas de validación

Además, incluir scripts de rollback manual para limpieza del ambiente.

## Justificación técnica
- permite reproducibilidad y pruebas integrales
- reduce tiempo de preparación de ambientes
- facilita detectar roturas después de una migración
- desacopla datos de prueba de cambios estructurales permanentes

## Consecuencias e impacto esperado
### Positivas
- mejor soporte para QA y sustentación técnica
- mayor confianza en la evolución del modelo
- ambiente local listo para demostraciones y pruebas controladas

### Consideraciones
- los seeds deben revisarse cada vez que el modelo cambie
- no deben confundirse con datos de referencia productiva definitiva
