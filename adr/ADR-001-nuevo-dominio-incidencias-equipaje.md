# ADR-001 - Incorporar el dominio de incidencias de equipaje

## Estado
Aceptado para la propuesta técnica de estabilización.

## Contexto
El modelo actual contempla `baggage` dentro del dominio comercial, permitiendo registrar equipaje por tramo ticketizado. Sin embargo, no existe un mecanismo específico para gestionar eventos posteriores al check-in como pérdida, daño o demora, lo que limita la trazabilidad operacional y la atención al cliente.

## Problema
Sin un dominio especializado, cualquier incidente de equipaje tendría que resolverse fuera del modelo o mediante sobrecarga del estado de `baggage`, perdiendo historial, responsables y tiempos de atención.

## Decisión
Agregar un nuevo dominio funcional compuesto por las tablas:
- `baggage_incident_status`
- `baggage_incident_type`
- `baggage_incident`
- `baggage_incident_event`

El nuevo dominio reutiliza entidades existentes: `baggage`, `airport`, `customer` y `user_account`.

## Justificación técnica
- separa el registro comercial del equipaje de la gestión operativa del incidente
- permite trazabilidad cronológica mediante eventos
- mantiene integridad referencial con activos ya modelados
- evita cambios invasivos en el flujo de ticketing existente
- habilita reportes futuros sobre SLA, causa raíz y reincidencias

## Consecuencias e impacto esperado
### Positivas
- mejor trazabilidad del ciclo de vida del incidente
- soporte a atención al cliente y operaciones
- base para analítica de equipaje perdido/demorado/averiado

### Consideraciones
- se incrementa el número de migraciones y seeds a mantener
- debe definirse en QA qué perfiles pueden crear o cerrar incidentes
