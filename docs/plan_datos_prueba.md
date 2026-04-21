# Plan para poblar datos de prueba

## 1. Objetivo

Generar un conjunto mínimo de datos reproducible, ordenado y coherente con las dependencias del modelo para validar el flujo completo del sistema: cliente -> reserva -> ticket -> check-in -> pago -> factura -> incidente de equipaje.

## 2. Principios del plan

- Cargar primero catálogos y maestros.
- Mantener separación entre datos de referencia, seguridad, operación y flujo comercial.
- Usar claves naturales (`code`, `name`, `reference`) para mantener legibilidad e idempotencia.
- Validar después de cada etapa con consultas simples.
- Mantener rollback manual para limpieza de ambiente.

## 3. Orden recomendado de inserción

| Orden | Script | Cobertura |
|---|---|---|
| 1 | `09_inserts/00_reference_seed.sql` | geografía, catálogos, aerolínea y maestros transversales |
| 2 | `09_inserts/01_security_seed.sql` | roles, permisos, usuario interno y asignaciones RBAC |
| 3 | `09_inserts/02_operational_seed.sql` | cliente, fidelización, aeropuertos, aeronave, mantenimiento, vuelo y tarifa |
| 4 | `09_inserts/03_commercial_seed.sql` | reserva, venta, ticket, asiento, equipaje, check-in, pago e invoice |
| 5 | `09_inserts/04_baggage_incident_seed.sql` | incidente de equipaje y bitácora de seguimiento |
| 6 | `09_inserts/99_validation_queries.sql` | validaciones funcionales posteriores |

## 4. Dependencias lógicas principales

1. **Geografía** antes de aerolínea, personas, aeropuertos y proveedores.
2. **Aerolínea** antes de fidelización, aeronaves, vuelos y tarifas.
3. **Identidad** antes de usuarios internos, clientes y pasajeros.
4. **Seguridad** antes de check-in y seguimiento de incidentes.
5. **Aeropuertos + aeronaves** antes de vuelos.
6. **Vuelos + tarifas** antes de reserva, ticket, equipaje y asiento.
7. **Reserva y ticket** antes de check-in, pago y factura.
8. **Equipaje** antes de incidencias de equipaje.

## 5. Escenario funcional cubierto

La carga de prueba incluida en esta entrega cubre un caso base:

- una aerolínea (`SENAIR`)
- un cliente (`Carlos Ramirez`)
- un usuario interno (`Laura Gonzalez`)
- dos aeropuertos (`MDE`, `BOG`)
- una aeronave (`HK-0001`)
- un vuelo (`SN1001`)
- una reserva y su venta
- un ticket con asiento, equipaje y check-in
- un pago, su transacción y una factura
- un incidente de equipaje perdido con dos eventos de seguimiento

## 6. Validaciones propuestas

### Validaciones estructurales
- conteo mínimo por tabla crítica (`airline`, `customer`, `flight`, `reservation`, `payment`, `invoice`, `baggage_incident`)
- verificación de existencia de `ticket_segment` y `seat_assignment`
- verificación de unicidad operativa por `ticket_number`, `reservation_code` y `report_code`

### Validaciones funcionales
- la reserva debe enlazar con venta, ticket, pago e invoice
- el ticket debe enlazar con un segmento de vuelo
- el equipaje debe enlazar con el ticket segmentado
- el incidente de equipaje debe enlazar con equipaje, cliente y usuario registrador

### Validaciones de coherencia
- comparar monto base del fare con monto del pago y líneas de factura
- confirmar que el asiento asignado pertenece a la cabina de la aeronave del vuelo
- verificar que el aeropuerto del incidente corresponde al aeropuerto de destino del flujo operativo de ejemplo

## 7. Rollback y limpieza

Se incluye el archivo `11_rollbacks/01_seed_data_rollback.sql` para revertir la carga controlada de prueba y `11_rollbacks/99_drop_schema_reverse_order.sql` para limpieza total del esquema en un ambiente desechable.

## 8. Recomendaciones de ejecución

- Ejecutar los seeds en una sesión controlada posterior a `liquibase update`.
- No mezclar seeds de prueba con migraciones productivas.
- Mantener este plan versionado; cualquier nuevo caso de prueba debe agregarse en un archivo incremental o en un nuevo script numerado.
