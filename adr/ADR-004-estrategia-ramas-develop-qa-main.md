# ADR-004 - Adoptar estrategia de versionamiento con ramas develop, qa y main

## Estado
Aceptado.

## Contexto
La prueba exige definir un flujo de versionamiento que soporte construcción, validación y salida estable. Además, la entrega se divide en dos repositorios complementarios: uno técnico y uno documental.

## Problema
Sin una convención de ramas, los cambios de DDL, documentación y despliegue pueden mezclarse de forma desordenada, dificultando la validación y la trazabilidad.

## Decisión
Adoptar el siguiente flujo:
- `develop`: integración de trabajo diario
- `qa`: validación de cambios listos para prueba
- `main`: versión estable y liberable

Adicionalmente, se usarán ramas `HU/*` por historia de usuario o ajuste técnico y, cuando aplique.

## Justificación técnica
- separa construcción, validación y liberación
- reduce riesgo de promover cambios sin verificar
- aplica tanto para el repositorio DB como para el repositorio Docs
- facilita revisiones por Pull Request y evidencia de proceso

## Consecuencias e impacto esperado
### Positivas
- mayor orden de trabajo entre desarrollo y validación
- mejor visibilidad del estado de cada historia
- releases más controlados

### Consideraciones
- el equipo debe respetar la política de no trabajar directamente en `main`
- se requiere validar changelogs y seeds en `qa` antes de liberar
