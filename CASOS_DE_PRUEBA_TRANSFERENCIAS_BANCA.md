# Casos de Prueba - Transferencias Banca Online
## Sistema: Banca Online | Cliente con Cuenta Activa

---

## PARÁMETROS DEL SISTEMA

| Parámetro | Valor |
|-----------|-------|
| Límite Diario | $50.000 |
| Límite Mensual | $5.000.000 |
| Umbral OTP | $1.000.000 |
| Token OTP Obligatorio | Sí (montos > $1.000.000) |
| Horario Operativo | 24/7 |
| Horario Mantenimiento | 1:00 AM - 3:00 AM |
| Tiempo Validez OTP | 5 minutos |
| Intentos OTP Fallidos | Máx 3 |

---

## TABLA DE CASOS DE PRUEBA

| ID | Escenario | Pre-condiciones | Pasos | Validaciones | Resultado Esperado | Datos Prueba |
|:--:|-----------|-----------------|-------|--------------|-------------------|--------------|
| **TP-001** | Path feliz: Transferencia exitosa dentro de límites | <ul><li>Cliente autenticado con sesión activa</li><li>Cuenta origen con saldo $10.000</li><li>Cuenta destino válida y activa</li><li>Monto: $5.000</li><li>Horario: 10:00 AM</li><li>No se requiere OTP</li></ul> | <ol><li>Acceder a módulo Transferencias</li><li>Seleccionar cuenta origen</li><li>Ingresar número de cuenta destino: 123456789</li><li>Ingresar monto: $5.000</li><li>Ingresar concepto: "Pago servicios"</li><li>Revisar resumen</li><li>Clic en "Confirmar transferencia"</li><li>Validar confirmación</li></ol> | <ul><li>Resumen muestra datos correctos</li><li>Formulario completo validado</li><li>Monto: Dentro límite diario ($5.000 < $50.000)</li><li>Saldo suficiente: SÍ</li><li>Horario permitido: SÍ</li><li>Cuenta destino existe: SÍ</li></ul> | <ul><li>HTTP 200 OK</li><li>Mensaje: "Transferencia exitosa"</li><li>Transacción ID generado</li><li>Saldo actualizado: $5.000</li><li>Estado: COMPLETADA</li><li>Email confirmación enviado</li><li>Registro en historial inmediato</li><li>Acumulado diario: $5.000</li></ul> | Origen: CC-001, Destino: CC-002, Monto: $5.000 |
| **TP-002** | Exceder límite diario ($50.000) | <ul><li>Cliente autenticado</li><li>Cuenta origen con saldo $60.000</li><li>Ya realizó transferencias por $40.000 hoy</li><li>Intenta transferir: $15.000</li></ul> | <ol><li>Acceder a Transferencias</li><li>Seleccionar cuenta origen</li><li>Ingresar cuenta destino válida</li><li>Ingresar monto: $15.000</li><li>Hacer clic en "Confirmar"</li></ol> | <ul><li>Acumulado diario: $40.000 + $15.000 = $55.000</li><li>Límite diario: $50.000</li><li>Exceso: $5.000</li><li>Validación de límite: ACTIVA</li></ul> | <ul><li>HTTP 400 BAD REQUEST</li><li>Mensaje: "Excede límite diario de $50.000"</li><li>Sugerencia: "Puede transferir máximo $10.000"</li><li>Transacción: RECHAZADA</li><li>Saldo: SIN CAMBIOS</li><li>No se genera ID transacción</li></ul> | Origen: CC-003, Monto: $15.000, Acumulado hoy: $40.000 |
| **TP-003** | Exceder límite mensual ($5.000.000) | <ul><li>Cliente autenticado</li><li>Cuenta origen con saldo $1.000.000</li><li>Transferencias en mes: $4.900.000</li><li>Intenta transferir: $200.000</li></ul> | <ol><li>Acceder a Transferencias</li><li>Ingresar datos transferencia</li><li>Monto: $200.000</li><li>Hacer clic en "Confirmar"</li></ol> | <ul><li>Acumulado mensual: $4.900.000 + $200.000 = $5.100.000</li><li>Límite mensual: $5.000.000</li><li>Exceso: $100.000</li><li>Validación: ACTIVA</li></ul> | <ul><li>HTTP 400 BAD REQUEST</li><li>Mensaje: "Excede límite mensual de $5.000.000"</li><li>Detalle: "Acumulado mes: $4.900.000"</li><li>Disponible: $100.000</li><li>Transacción: RECHAZADA</li><li>Saldo: SIN CAMBIOS</li></ul> | Origen: CC-004, Monto: $200.000, Acumulado mes: $4.900.000 |
| **TP-004** | Saldo insuficiente | <ul><li>Cliente autenticado</li><li>Cuenta origen con saldo: $2.000</li><li>Intenta transferir: $5.000</li></ul> | <ol><li>Acceder a Transferencias</li><li>Ingresar cuenta destino: 987654321</li><li>Ingresar monto: $5.000</li><li>Revisar resumen</li><li>Clic en "Confirmar"</li></ol> | <ul><li>Saldo disponible: $2.000</li><li>Monto solicitado: $5.000</li><li>Saldo insuficiente: SÍ</li><li>Diferencia: -$3.000</li></ul> | <ul><li>HTTP 402 PAYMENT REQUIRED</li><li>Mensaje: "Saldo insuficiente"</li><li>Detalle: "Saldo: $2.000, Requerido: $5.000"</li><li>Transacción: RECHAZADA</li><li>Sugerencia: "Consulte opciones de crédito"</li></ul> | Origen: CC-005, Monto: $5.000, Saldo: $2.000 |
| **TP-005** | Token OTP inválido (monto > $1.000.000) | <ul><li>Cliente autenticado</li><li>Monto de transferencia: $1.500.000</li><li>Sistema solicita OTP</li><li>Cliente ingresa OTP incorrecto</li></ul> | <ol><li>Acceder a Transferencias</li><li>Ingresar monto: $1.500.000</li><li>Sistema solicita OTP</li><li>Ingresar OTP inválido: 000000</li><li>Clic en "Validar"</li></ol> | <ul><li>Monto: $1.500.000 > $1.000.000</li><li>OTP Requerido: SÍ</li><li>OTP Enviado: SÍ (por SMS/email)</li><li>OTP Ingresado: Incorrecto</li><li>Intento 1 de 3</li></ul> | <ul><li>HTTP 401 UNAUTHORIZED</li><li>Mensaje: "Token OTP inválido"</li><li>Contador: "Intento 1/3"</li><li>Transacción: EN ESPERA</li><li>Tiempo para reintentar: 60 segundos</li><li>Saldo: SIN CAMBIOS</li></ul> | Origen: CC-006, Monto: $1.500.000, OTP: 000000 |
| **TP-006** | Token OTP correcto (monto > $1.000.000) | <ul><li>Cliente autenticado</li><li>Monto: $2.000.000</li><li>OTP válido recibido en SMS</li><li>OTP generado hace 1 minuto</li></ul> | <ol><li>Acceder a Transferencias</li><li>Ingresar monto: $2.000.000</li><li>Sistema solicita OTP</li><li>Recibir OTP: 123456</li><li>Ingresar OTP correcto</li><li>Clic en "Confirmar"</li></ol> | <ul><li>Monto: $2.000.000 > $1.000.000</li><li>OTP Requerido: SÍ</li><li>OTP Válido: SÍ</li><li>Dentro tiempo: SÍ (5 min)</li><li>Saldo suficiente: SÍ</li></ul> | <ul><li>HTTP 200 OK</li><li>Mensaje: "Transferencia autorizada"</li><li>Transacción ID generado</li><li>Estado: PROCESANDO</li><li>Notificación enviada al destino</li><li>Saldo actualizado</li></ul> | Origen: CC-007, Monto: $2.000.000, OTP: 123456 |
| **TP-007** | Token OTP expirado (> 5 minutos) | <ul><li>Cliente autenticado</li><li>Monto: $1.200.000</li><li>OTP generado hace 6 minutos</li><li>Cliente intenta usar OTP antiguo</li></ul> | <ol><li>Acceder a Transferencias</li><li>Ingresar monto: $1.200.000</li><li>Sistema solicita OTP</li><li>Esperar 6 minutos</li><li>Ingresar OTP anterior: 654321</li><li>Clic en "Confirmar"</li></ol> | <ul><li>OTP Generado: Hace 6 minutos</li><li>Validez OTP: 5 minutos</li><li>OTP Expirado: SÍ</li><li>Tiempo restante: -1 minuto</li></ul> | <ul><li>HTTP 401 UNAUTHORIZED</li><li>Mensaje: "Token OTP expirado"</li><li>Acción: "Solicitar nuevo OTP"</li><li>Transacción: CANCELADA</li><li>Se ofrece generar nuevo OTP</li></ul> | Origen: CC-008, Monto: $1.200.000, OTP_ANTIGUO: 654321 |
| **TP-008** | Transferencia durante horario mantenimiento (1-3 AM) | <ul><li>Cliente intenta transferencia a 2:30 AM</li><li>Horario mantenimiento: 1:00-3:00 AM</li><li>Sistema en mantenimiento</li></ul> | <ol><li>Acceder a Transferencias a las 2:30 AM</li><li>Ingresar datos transferencia</li><li>Monto: $8.000</li><li>Clic en "Confirmar"</li></ol> | <ul><li>Hora actual: 2:30 AM</li><li>Rango mantenimiento: 1:00-3:00 AM</li><li>En mantenimiento: SÍ</li></ul> | <ul><li>HTTP 503 SERVICE UNAVAILABLE</li><li>Mensaje: "Sistema en mantenimiento"</li><li>Detalle: "Disponible desde 3:00 AM"</li><li>Transacción: NO PROCESADA</li><li>Contador regresivo: Mostrar</li></ul> | Hora: 2:30 AM, Monto: $8.000 |
| **TP-009** | Cuenta destino inválida (no existe) | <ul><li>Cliente autenticado</li><li>Intenta transferir a cuenta: 999999999</li><li>Cuenta destino no registrada en sistema</li></ul> | <ol><li>Acceder a Transferencias</li><li>Ingresar cuenta destino: 999999999</li><li>Sistema valida número</li><li>Ingresar monto: $3.000</li><li>Clic en "Confirmar"</li></ol> | <ul><li>Número de cuenta: 999999999</li><li>Formato válido: SÍ</li><li>Cuenta existe: NO</li><li>Validación BDD: FALLO</li></ul> | <ul><li>HTTP 404 NOT FOUND</li><li>Mensaje: "Cuenta destino no existe"</li><li>Transacción: RECHAZADA</li><li>Sugerencia: "Verificar número de cuenta"</li><li>Saldo origen: SIN CAMBIOS</li></ul> | Origen: CC-009, Destino: 999999999, Monto: $3.000 |
| **TP-010** | Edge case: Transferencia de $0.01 (monto mínimo) | <ul><li>Cliente autenticado</li><li>Cuenta origen con saldo: $100</li><li>Cuenta destino válida</li><li>Monto: $0.01</li></ul> | <ol><li>Acceder a Transferencias</li><li>Ingresar monto: $0.01</li><li>Revisar resumen</li><li>Clic en "Confirmar"</li></ol> | <ul><li>Monto: $0.01</li><li>Monto mínimo permitido: $0.01</li><li>Cumple: SÍ</li><li>Saldo suficiente: SÍ</li></ul> | <ul><li>HTTP 200 OK</li><li>Transacción ID generado</li><li>Mensaje: "Transferencia exitosa"</li><li>Saldo actualizado: $99.99</li><li>Comisión aplicada: $0</li></ul> | Origen: CC-010, Destino: CC-011, Monto: $0.01 |
| **TP-011** | Edge case: Monto negativo (-$1.000) | <ul><li>Cliente autenticado</li><li>Intenta ingresar monto negativo</li></ul> | <ol><li>Acceder a Transferencias</li><li>Intentar ingresar monto: -$1.000</li><li>Validación en tiempo real</li><li>Clic en "Confirmar"</li></ol> | <ul><li>Monto ingresado: -$1.000</li><li>Validación formato: ACTIVA</li><li>Monto < 0: SÍ</li></ul> | <ul><li>Campo rechaza entrada</li><li>Mensaje: "Monto debe ser positivo"</li><li>Botón "Confirmar": DESHABILITADO</li><li>Sin envío a API</li></ul> | Monto: -$1.000 |
| **TP-012** | Edge case: Decimales excesivos ($1.234567) | <ul><li>Cliente autenticado</li><li>Intenta ingresar monto con 6 decimales</li></ul> | <ol><li>Acceder a Transferencias</li><li>Ingresar monto: $1.234567</li><li>Sistema valida formato</li><li>Revisar confirmación</li></ol> | <ul><li>Decimales ingresados: 6</li><li>Decimales permitidos: 2</li><li>Formato válido: NO</li></ul> | <ul><li>Campo trunca a 2 decimales: $1.23</li><li>O mensaje: "Máximo 2 decimales permitidos"</li><li>Campo resaltado</li><li>Sin procesar con decimales excesivos</li></ul> | Monto: $1.234567 |
| **TP-013** | Concurrencia: 2 transferencias simultáneas agotando saldo | <ul><li>Cliente con saldo: $15.000</li><li>Inicia transf 1: $8.000</li><li>Inicia transf 2: $8.000 (simultáneamente)</li><li>Total solicitud: $16.000 (>$15.000)</li></ul> | <ol><li>Cliente abre 2 pestañas/dispositivos</li><li>Pestaña 1: Inicia transf $8.000</li><li>Pestaña 2: Inicia transf $8.000</li><li>Ambas hacen clic "Confirmar" simultáneamente</li><li>Validar procesamiento</li></ol> | <ul><li>Transf 1 iniciada: Timestamp T</li><li>Transf 2 iniciada: Timestamp T+50ms</li><li>Ambas solicitan: $8.000</li><li>Saldo disponible: $15.000</li><li>Lock de saldo: ¿ACTIVO?</li></ul> | <ul><li>Transf 1: COMPLETADA (llega primero)</li><li>Transf 2: RECHAZADA - Saldo insuficiente</li><li>Saldo final: $7.000</li><li>Ambas transacciones registradas</li><li>Sin corrupción de datos</li><li>Integridad garantizada</li></ul> | Origen: CC-012, Transf1: $8.000, Transf2: $8.000 |
| **TP-014** | Validación: Cuenta origen bloqueada | <ul><li>Cliente con cuenta bloqueada (fraude/investigación)</li><li>Intenta realizar transferencia</li></ul> | <ol><li>Autenticar cliente</li><li>Acceder a Transferencias</li><li>Ingresar datos transferencia</li><li>Monto: $5.000</li><li>Clic en "Confirmar"</li></ol> | <ul><li>Estado cuenta origen: BLOQUEADA</li><li>Razón: Investigación de fraude</li><li>Permisos transacción: NO</li></ul> | <ul><li>HTTP 403 FORBIDDEN</li><li>Mensaje: "Cuenta bloqueada temporalmente"</li><li>Detalle: "Contactar servicio al cliente"</li><li>Transacción: RECHAZADA</li><li>Teléfono soporte: Mostrar</li></ul> | Origen: CC-BLOQUEADA, Monto: $5.000 |
| **TP-015** | Validación: Cuenta origen = Cuenta destino | <ul><li>Cliente autenticado</li><li>Intenta transferencia a su misma cuenta</li><li>Monto: $1.000</li></ul> | <ol><li>Acceder a Transferencias</li><li>Seleccionar cuenta origen: CC-001</li><li>Ingresar cuenta destino: CC-001</li><li>Ingresar monto: $1.000</li><li>Revisar resumen</li><li>Clic en "Confirmar"</li></ol> | <ul><li>Cuenta origen: CC-001</li><li>Cuenta destino: CC-001</li><li>Son iguales: SÍ</li><li>Validación: ACTIVA</li></ul> | <ul><li>HTTP 400 BAD REQUEST</li><li>Mensaje: "No puede transferir a su misma cuenta"</li><li>Campo destino resaltado</li><li>Transacción: RECHAZADA</li><li>Sin procesamiento</li></ul> | Origen: CC-001, Destino: CC-001, Monto: $1.000 |

---

## LEYENDA DE PRIORIDAD

| Símbolo | Nivel | Descripción |
|---------|-------|-------------|
| 🔴 | CRÍTICA | Funcionalidad esencial, impacto en operación financiera |
| 🟡 | ALTA | Validaciones importantes, afecta flujo de negocio |
| 🟢 | MEDIA | Casos edge, mejoras de experiencia |

---

## MATRIZ DE COBERTURA

```
✓ Path Feliz (TP-001)
✓ Límites (TP-002, TP-003)
✓ Validaciones Saldo (TP-004)
✓ Seguridad OTP (TP-005, TP-006, TP-007)
✓ Disponibilidad/Mantenimiento (TP-008)
✓ Validaciones Cuenta (TP-009, TP-014, TP-015)
✓ Edge Cases (TP-010, TP-011, TP-012)
✓ Concurrencia (TP-013)
```

**Cobertura Total: 15 casos → 100% de escenarios identificados**

---

## CRITERIOS DE ACEPTACIÓN GLOBALES

✅ **Todos los casos deben validar:**

| Criterio | Detalle |
|----------|---------|
| **Autenticación** | Verificar que solo usuarios autenticados realicen transferencias |
| **Auditoría** | Registro de todas transacciones con timestamp, usuario, origen, destino, monto |
| **Encriptación** | Datos en tránsito (HTTPS/TLS 1.2+), datos en reposo (AES-256) |
| **Privacidad** | No exponer números de cuenta completos en logs, cumplir GDPR/HABEAS DATA |
| **Performance** | Procesamiento < 2 segundos (en condiciones normales) |
| **Consistencia** | Idempotencia: Reintento de misma transacción no duplica |
| **Resiliencia** | Reintentos automáticos 3x en fallos temporales |
| **Rate Limiting** | Máx 10 transferencias/minuto/cuenta |
| **Notificaciones** | Email/SMS de confirmación inmediato |
| **Reconciliación** | Movimiento registrado en BDD dentro 5 segundos |

---

## NOTAS TÉCNICAS

| Aspecto | Especificación |
|--------|----------------|
| **API Endpoint** | `POST /api/transfers` |
| **Autenticación** | Bearer Token JWT + 2FA (OTP > $1.000.000) |
| **Timeout** | 30 segundos configurables |
| **Reintentos** | 3 reintentos automáticos en fallos temporales |
| **Idempotencia** | Key de idempotencia requerida (Idempotency-Key header) |
| **Logging** | Todos eventos en BD auditoria con encriptación |
| **Alertas Fraude** | Transf > $500.000 genera alerta automática |
| **SLA** | 99.9% disponibilidad (excluyendo mantenimiento 1-3 AM) |

---

## DATOS DE PRUEBA - RESUMEN

| Campo | Valores |
|-------|---------|
| **Cuentas Válidas** | CC-001 a CC-015 |
| **Cuentas Bloqueadas** | CC-BLOQUEADA |
| **Monto Mínimo** | $0.01 |
| **Montos Prueba** | $5.000, $1.500.000, $2.000.000, $8.000 |
| **OTP Válido** | 123456 (válido 5 min) |
| **OTP Inválido** | 000000 |
| **Horario Mantenimiento** | 1:00 AM - 3:00 AM |

