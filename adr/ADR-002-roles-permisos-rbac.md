# ADR-002 - Definir manejo de roles y permisos diferenciados con RBAC

## Estado
Aceptado.

## Contexto
El modelo base ya posee estructuras para `security_role`, `security_permission`, `user_role` y `role_permission`. Esto demuestra intención de aplicar control de acceso, pero no existe una definición operativa explícita de qué perfiles necesita el sistema ni cómo se asignan sus permisos mínimos.

## Problema
Sin una matriz RBAC documentada, los permisos pueden crecer sin control, mezclando responsabilidades y debilitando trazabilidad y segregación de funciones.

## Decisión
Adoptar RBAC como estrategia oficial de autorización con los siguientes lineamientos:
- roles base por función: `DB_ADMIN`, `OPS_AGENT`, `CHECKIN_AGENT`, `BILLING_ANALYST`, `AUDITOR`
- permisos atómicos por dominio (`ddl.manage`, `flight.manage`, `boarding.manage`, etc.)
- asignaciones a usuarios exclusivamente a través de `user_role`
- trazabilidad de asignación usando `assigned_by_user_id`
- prohibición de permisos directos por usuario fuera del modelo RBAC

## Justificación técnica
- aprovecha estructuras ya presentes en el diseño
- mejora segregación de funciones
- facilita auditoría y revisiones periódicas
- reduce riesgo de privilegios excesivos
- permite crecimiento ordenado cuando aparezcan nuevos dominios

## Consecuencias e impacto esperado
### Positivas
- mayor seguridad y control de acceso
- trazabilidad sobre quién asignó roles
- menor acoplamiento entre lógica de aplicación y seguridad

### Consideraciones
- requiere gobernanza para revisar permisos en el tiempo
- en una fase futura conviene complementar con auditoría adicional o integración con IAM externo
