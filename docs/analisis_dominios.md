# Análisis de dominios del modelo PostgreSQL

## 1. Objetivo

Interpretar el archivo `modelo_postgresql.sql` como una solución ya madura, identificar sus dominios funcionales y definir la base técnica para estabilización, versionamiento, despliegue y evolución controlada.

## 2. Hallazgos globales del modelo base

- El modelo original está compuesto por **76 tablas** distribuidas en 12 dominios funcionales.
- Se identifican **59 índices** de apoyo enfocados principalmente en claves foráneas, búsquedas por documentos, códigos operativos y trazabilidad transaccional.
- Todas las entidades usan `uuid` como clave primaria con `gen_random_uuid()`.
- Existe una práctica consistente de `created_at` y `updated_at` para trazabilidad temporal.
- Se observan restricciones `UNIQUE`, `CHECK` y relaciones foráneas alineadas con integridad referencial.
- La línea base no incluye vistas, funciones, procedimientos, triggers, materialized views ni types personalizados; por eso se propone una estructura de repositorio preparada para crecer sin mezclar tipos de objeto.

## 3. Dominios funcionales identificados

### 3.1 Geografía y datos de referencia
**Propósito:** centralizar catálogos geográficos y monetarios reutilizables por el resto del sistema.

**Tablas:** `time_zone`, `continent`, `country`, `state_province`, `city`, `district`, `address`, `currency`.

**Relaciones relevantes:**
- `country` depende de `continent`.
- `city` depende de `state_province` y `time_zone`.
- `address` depende de `district`.
- `currency` sirve como catálogo transversal para fidelización, tarifas, pagos y facturación.

**Conclusión:** es un dominio fundacional; debe cargarse primero y versionarse antes que cualquier otro dominio.

### 3.2 Aerolínea
**Propósito:** representar la entidad aérea propietaria del ecosistema operacional.

**Tablas:** `airline`.

**Relaciones relevantes:**
- `airline.home_country_id` enlaza con `country`.
- Es dominio padre para fidelización, aeronaves, vuelos y tarifas.

**Conclusión:** aunque tenga una sola tabla, es una entidad núcleo del modelo.

### 3.3 Identidad
**Propósito:** modelar personas, documentos y canales de contacto.

**Tablas:** `person_type`, `document_type`, `contact_type`, `person`, `person_document`, `person_contact`.

**Relaciones relevantes:**
- `person` usa `person_type` y puede asociarse a `country` por nacionalidad.
- `person_document` y `person_contact` cuelgan de `person`.

**Conclusión:** soporta clientes, usuarios internos y pasajeros; es un dominio transversal y debe mantenerse desacoplado del dominio de seguridad.

### 3.4 Seguridad
**Propósito:** administrar cuentas, roles, permisos y asignaciones.

**Tablas:** `user_status`, `security_role`, `security_permission`, `user_account`, `user_role`, `role_permission`.

**Relaciones relevantes:**
- `user_account` depende de `person`.
- `user_role` y `role_permission` materializan RBAC.
- `assigned_by_user_id` agrega trazabilidad de asignación.

**Conclusión:** la estructura base existe, pero requiere una estrategia operativa explícita de roles y permisos diferenciados (ADR-002).

### 3.5 Clientes y fidelización
**Propósito:** gestionar al cliente como sujeto comercial y su relación con programas de beneficios.

**Tablas:** `customer_category`, `benefit_type`, `loyalty_program`, `loyalty_tier`, `customer`, `loyalty_account`, `loyalty_account_tier`, `miles_transaction`, `customer_benefit`.

**Relaciones relevantes:**
- `customer` conecta persona + aerolínea.
- `loyalty_program` depende de `airline` y `currency`.
- `loyalty_account_tier` y `miles_transaction` preservan historial y movimientos.

**Conclusión:** es un dominio comercial maduro; separa catálogos, cuenta y movimientos evitando dependencia transitiva.

### 3.6 Aeropuerto
**Propósito:** modelar infraestructura aeroportuaria y reglas locales de operación.

**Tablas:** `airport`, `terminal`, `boarding_gate`, `runway`, `airport_regulation`.

**Relaciones relevantes:**
- `airport` depende de `address`.
- `terminal`, `boarding_gate` y `runway` dependen de `airport`.
- `airport_regulation` permite trazabilidad normativa.

**Conclusión:** concentra infraestructura física reutilizada por vuelos, abordaje y futuras incidencias.

### 3.7 Aeronaves
**Propósito:** representar flota, configuraciones de cabina y mantenimiento.

**Tablas:** `aircraft_manufacturer`, `aircraft_model`, `cabin_class`, `aircraft`, `aircraft_cabin`, `aircraft_seat`, `maintenance_provider`, `maintenance_type`, `maintenance_event`.

**Relaciones relevantes:**
- `aircraft` depende de `airline` y `aircraft_model`.
- `aircraft_cabin` y `aircraft_seat` modelan capacidad y asignación física.
- `maintenance_event` enlaza aeronave, tipo de mantenimiento y proveedor.

**Conclusión:** es un dominio operacional con alta dependencia de catálogos y trazabilidad temporal.

### 3.8 Operaciones de vuelo
**Propósito:** administrar vuelos, segmentos y demoras.

**Tablas:** `flight_status`, `delay_reason_type`, `flight`, `flight_segment`, `flight_delay`.

**Relaciones relevantes:**
- `flight` depende de `airline`, `aircraft` y `flight_status`.
- `flight_segment` enlaza origen/destino con aeropuertos y define la secuencia operativa.
- `flight_delay` documenta eventos de demora por segmento.

**Conclusión:** el corazón operativo del sistema; condiciona ventas, check-in y equipaje.

### 3.9 Ventas, reservas y tiquetería
**Propósito:** gestionar el flujo comercial de booking y emisión.

**Tablas:** `reservation_status`, `sale_channel`, `fare_class`, `fare`, `ticket_status`, `reservation`, `reservation_passenger`, `sale`, `ticket`, `ticket_segment`, `seat_assignment`, `baggage`.

**Relaciones relevantes:**
- `reservation` es la raíz comercial.
- `ticket_segment` soporta itinerarios y `seat_assignment` controla unicidad por segmento y asiento.
- `baggage` queda ligado a un tramo ticketizado.

**Conclusión:** es el dominio con mayor densidad relacional y el más sensible a versionamiento controlado.

### 3.10 Abordaje
**Propósito:** gestionar check-in, boarding pass y validación final de embarque.

**Tablas:** `boarding_group`, `check_in_status`, `check_in`, `boarding_pass`, `boarding_validation`.

**Relaciones relevantes:**
- `check_in` depende de `ticket_segment`, `check_in_status`, `boarding_group` y `user_account`.
- `boarding_validation` agrega control por puerta y usuario validador.

**Conclusión:** provee trazabilidad de la operación en terminal y es un consumidor directo del dominio de seguridad.

### 3.11 Pagos
**Propósito:** registrar estado, medio y transacciones asociadas al cobro.

**Tablas:** `payment_status`, `payment_method`, `payment`, `payment_transaction`, `refund`.

**Relaciones relevantes:**
- `payment` depende de `sale`, `payment_status`, `payment_method` y `currency`.
- `payment_transaction` detalla eventos del gateway.
- `refund` habilita reversión financiera.

**Conclusión:** debe mantenerse desacoplado del dominio de facturación para soportar conciliación y reintentos.

### 3.12 Facturación
**Propósito:** formalizar el documento fiscal y sus líneas.

**Tablas:** `tax`, `exchange_rate`, `invoice_status`, `invoice`, `invoice_line`.

**Relaciones relevantes:**
- `invoice` depende de `sale`, `invoice_status` y `currency`.
- `invoice_line` permite desagregación de conceptos e impuestos.
- `exchange_rate` evita acoplar la facturación a una sola moneda.

**Conclusión:** cierra el flujo comercial y exige consistencia con pagos y tarifas.

## 4. Dependencias principales entre dominios

1. **Geografía y referencia** alimenta aerolínea, identidad, aeropuertos, proveedores, tarifas y moneda.
2. **Aerolínea** alimenta fidelización, aeronaves, vuelos y tarifas.
3. **Identidad** alimenta seguridad, clientes y pasajeros de una reserva.
4. **Seguridad** alimenta check-in, validación de abordaje y el nuevo dominio de incidencias.
5. **Clientes y fidelización** conecta el sujeto comercial con reservas y beneficios.
6. **Aeropuertos** + **aeronaves** habilitan **operaciones de vuelo**.
7. **Operaciones de vuelo** habilita **ventas/reservas/tiquetería**.
8. **Ventas** habilita **abordaje**, **pagos** y **facturación**.

## 5. Riesgos técnicos identificados

- El DDL está en un solo archivo; sin Liquibase, cada cambio futuro aumentaría el riesgo de regresión.
- Aunque existe estructura RBAC, no hay una matriz operativa documentada de permisos mínimos por perfil.
- No se entrega una estrategia oficial de seeds, lo que dificulta reproducir escenarios de prueba.
- El modelo contempla equipaje, pero no su trazabilidad posterior a un incidente operacional.

## 6. Oportunidad de ampliación

Se propone incorporar el dominio **Incidencias de equipaje** para cubrir pérdidas, daños o demoras de maletas. Este dominio reutiliza `baggage`, `airport`, `customer` y `user_account`, por lo que encaja de forma natural con el ecosistema actual y fortalece la trazabilidad operacional.

## 7. Conclusión

La base entregada presenta una madurez técnica importante y está bien separada por dominios. La estrategia recomendada no es rehacerla, sino **versionarla, contenerizarla, documentarla y complementarla con seeds y decisiones arquitectónicas controladas**.
