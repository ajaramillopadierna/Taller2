# Casos de Prueba - Consulta Bureau de Crédito
## Sistema: Préstamos Bancarios | Oficial de Crédito

---

## TABLA DE CASOS DE PRUEBA

| ID | Escenario | Pre-condiciones | Pasos | Resultado Esperado | Prioridad | Datos de Prueba |
|:--:|-----------|-----------------|-------|-------------------|-----------|-----------------|
| **CP-001** | Path feliz: Cliente con buen historial crediticio | <ul><li>Usuario oficial de crédito autenticado</li><li>Cliente existe en Bureau</li><li>Sin deudas activas</li></ul> | <ol><li>Acceder a módulo de consulta Bureau</li><li>Ingresar documento de identidad: 1234567890</li><li>Hacer clic en "Consultar Bureau"</li><li>Validar respuesta</li></ol> | <ul><li>HTTP 200 OK</li><li>Score crediticio entre 700-850</li><li>Estado: "APROBADO"</li><li>Historial: 5+ años sin incidencias</li><li>Deudas activas: 0</li><li>Información cargada en ≤2 segundos</li></ul> | 🔴 **CRÍTICA** | Cédula: 1234567890 |
| **CP-002** | Cliente con deudas activas registradas | <ul><li>Usuario oficial de crédito autenticado</li><li>Cliente con deudas vigentes en Bureau</li></ul> | <ol><li>Acceder a módulo de consulta Bureau</li><li>Ingresar documento: 9876543210</li><li>Hacer clic en "Consultar Bureau"</li><li>Validar sección de deudas</li></ol> | <ul><li>HTTP 200 OK</li><li>Score crediticio: 400-600</li><li>Estado: "REVISIÓN REQUERIDA"</li><li>Deudas activas: cantidad visualizada</li><li>Detalles: saldo adeudado, institución, fechas</li><li>Indicador rojo visible</li></ul> | 🔴 **CRÍTICA** | Cédula: 9876543210 |
| **CP-003** | Cliente en lista de riesgo CIFIN | <ul><li>Usuario oficial de crédito autenticado</li><li>Cliente registrado en CIFIN como alto riesgo</li></ul> | <ol><li>Acceder a módulo de consulta Bureau</li><li>Ingresar documento: 5555555555</li><li>Hacer clic en "Consultar Bureau"</li><li>Validar alertas de riesgo</li></ol> | <ul><li>HTTP 200 OK</li><li>Score crediticio: <300</li><li>Estado: "RECHAZADO"</li><li>Alerta CIFIN: Visible y destacada</li><li>Motivo: "Cliente en lista negra de riesgo"</li><li>Recomendación: "Rechazar préstamo"</li></ul> | 🔴 **CRÍTICA** | Cédula: 5555555555 |
| **CP-004** | Validación: Documento de identidad válido | <ul><li>Usuario oficial de crédito autenticado</li><li>Sistema debe validar formato</li></ul> | <ol><li>Acceder a módulo de consulta</li><li>Ingresar cédula válida: 1111111111</li><li>Validar formato en tiempo real</li><li>Hacer clic en "Consultar"</li></ol> | <ul><li>Validación: APROBADA</li><li>Botón "Consultar" HABILITADO</li><li>Sin mensajes de error</li><li>Consulta procesa correctamente</li></ul> | 🟡 **ALTA** | Cédula: 1111111111 |
| **CP-005** | Validación: Documento de identidad inválido (caracteres especiales) | <ul><li>Usuario oficial de crédito autenticado</li></ul> | <ol><li>Acceder a módulo de consulta</li><li>Ingresar: ABC@#$%</li><li>Validar validación en tiempo real</li><li>Intentar clic en "Consultar"</li></ol> | <ul><li>Validación: RECHAZADA</li><li>Mensaje: "Formato de documento inválido"</li><li>Botón "Consultar" DESHABILITADO</li><li>Campo resaltado en rojo</li><li>Sin envío a API</li></ul> | 🟡 **ALTA** | Entrada: ABC@#$% |
| **CP-006** | Validación: Documento vacío o en blanco | <ul><li>Usuario oficial de crédito autenticado</li></ul> | <ol><li>Acceder a módulo de consulta</li><li>Dejar campo de documento vacío</li><li>Hacer clic en "Consultar"</li></ol> | <ul><li>Validación: RECHAZADA</li><li>Mensaje: "Documento requerido"</li><li>Botón "Consultar" DESHABILITADO</li><li>No se envía petición a API</li></ul> | 🟡 **ALTA** | Entrada: (vacío) |
| **CP-007** | Validación: Documento con longitud incorrecta | <ul><li>Usuario oficial de crédito autenticado</li></ul> | <ol><li>Acceder a módulo de consulta</li><li>Ingresar: 123 (menos de 10 dígitos)</li><li>Validar validación</li><li>Intentar consultar</li></ol> | <ul><li>Validación: RECHAZADA</li><li>Mensaje: "Documento debe tener 10 dígitos"</li><li>Botón "Consultar" DESHABILITADO</li><li>Sin envío a API</li></ul> | 🟡 **ALTA** | Entrada: 123 |
| **CP-008** | Manejo de error: Servicio de Bureau caído (HTTP 503) | <ul><li>Usuario oficial de crédito autenticado</li><li>Servicio Bureau indisponible</li><li>Mock: Respuesta 503</li></ul> | <ol><li>Acceder a módulo de consulta</li><li>Ingresar documento válido: 2222222222</li><li>Hacer clic en "Consultar"</li><li>Validar manejo de error</li></ol> | <ul><li>HTTP 503 recibido</li><li>Mensaje amigable: "Servicio no disponible, intente más tarde"</li><li>Botón reintentar visible</li><li>Log de error registrado</li><li>SIN exponer stack trace</li><li>Usuario puede intentar nuevamente</li></ul> | 🔴 **CRÍTICA** | Cédula: 2222222222 |
| **CP-009** | Manejo de error: Timeout (>5 segundos) | <ul><li>Usuario oficial de crédito autenticado</li><li>Servicio Bureau responde lentamente</li><li>Mock: Delay >5000ms</li></ul> | <ol><li>Acceder a módulo de consulta</li><li>Ingresar documento: 3333333333</li><li>Hacer clic en "Consultar"</li><li>Esperar respuesta</li></ol> | <ul><li>Después de 5 segundos: Timeout capturado</li><li>Mensaje: "La consulta tardó demasiado. Intente nuevamente"</li><li>Spinner desaparece</li><li>Estado: NO PROCESADA</li><li>Opción de reintentar disponible</li></ul> | 🔴 **CRÍTICA** | Cédula: 3333333333 |
| **CP-010** | Manejo de error: Respuesta JSON inválida del Bureau | <ul><li>Usuario oficial de crédito autenticado</li><li>Bureau devuelve JSON malformado</li><li>Mock: Respuesta corrupta</li></ul> | <ol><li>Acceder a módulo de consulta</li><li>Ingresar documento: 4444444444</li><li>Hacer clic en "Consultar"</li><li>Validar manejo de respuesta</li></ol> | <ul><li>HTTP 200 pero JSON inválido recibido</li><li>Mensaje: "Error procesando respuesta del Bureau"</li><li>Estado: ERROR PROCESAMIENTO</li><li>Log técnico registrado</li><li>Usuario informado sin detalles técnicos</li><li>Opción de contactar soporte visible</li></ul> | 🔴 **CRÍTICA** | Cédula: 4444444444 |
| **CP-011** | Manejo de error: Documento no encontrado en Bureau | <ul><li>Usuario oficial de crédito autenticado</li><li>Cliente sin registros en Bureau</li></ul> | <ol><li>Acceder a módulo de consulta</li><li>Ingresar documento nuevo: 6666666666</li><li>Hacer clic en "Consultar"</li></ol> | <ul><li>HTTP 404 o 200 con dato_no_encontrado</li><li>Mensaje: "Cliente no registrado en Bureau"</li><li>Score: N/A o 0</li><li>Estado: "SIN HISTORIAL"</li><li>Recomendación: "Verificar identidad y consultar después"</li></ul> | 🟡 **ALTA** | Cédula: 6666666666 |
| **CP-012** | Edge case: Documento duplicado (mismo cliente, múltiples consultas) | <ul><li>Usuario oficial de crédito autenticado</li><li>Primer consulta realizada hace 1 minuto</li></ul> | <ol><li>Acceder a módulo de consulta</li><li>Ingresar documento: 7777777777</li><li>Hacer clic en "Consultar"</li><li>Esperar respuesta</li><li>Realizar segunda consulta con mismo documento</li><li>Validar resultado</li></ol> | <ul><li>Primera consulta: Datos correctos cargados</li><li>Segunda consulta: Datos consistentes</li><li>Sin duplicación de registros en BD</li><li>Timestamp de cada consulta registrado</li><li>Ambas consultas retornan información idéntica</li></ul> | 🟡 **ALTA** | Cédula: 7777777777 |
| **CP-013** | Edge case: Cliente extranjero (Pasaporte) | <ul><li>Usuario oficial de crédito autenticado</li><li>Sistema soporta documentos extranjeros</li></ul> | <ol><li>Acceder a módulo de consulta</li><li>Ingresar pasaporte: PE987654321</li><li>Hacer clic en "Consultar"</li><li>Validar búsqueda en Bureau</li></ol> | <ul><li>Búsqueda procesada correctamente</li><li>Si existe: Datos cargados</li><li>Si no existe: Mensaje "No registrado"</li><li>Tipo documento identificado como PASAPORTE</li><li>Sin error de formato</li></ul> | 🟢 **MEDIA** | Pasaporte: PE987654321 |
| **CP-014** | Edge case: Cliente sin historial crediticio | <ul><li>Usuario oficial de crédito autenticado</li><li>Cliente registrado pero sin movimientos</li></ul> | <ol><li>Acceder a módulo de consulta</li><li>Ingresar documento: 8888888888</li><li>Hacer clic en "Consultar"</li></ol> | <ul><li>HTTP 200 OK</li><li>Estado: "SIN HISTORIAL"</li><li>Score: N/A o valor por defecto (500)</li><li>Deudas: 0</li><li>Recomendación: "Información limitada - verificar con cliente"</li><li>Permitir préstamo con análisis adicional</li></ul> | 🟡 **ALTA** | Cédula: 8888888888 |
| **CP-015** | Seguridad: Validar que solo usuarios autenticados consulten Bureau | <ul><li>Usuario NO autenticado</li><li>Intenta acceder directamente a endpoint</li></ul> | <ol><li>SIN login, intentar acceder a /api/bureau/consultar</li><li>Enviar GET con documento en parámetro</li><li>Validar respuesta de seguridad</li></ol> | <ul><li>HTTP 401 UNAUTHORIZED</li><li>Mensaje: "Usuario no autenticado"</li><li>Redirección a login requerida</li><li>Sin datos del cliente expuestos</li><li>Evento de acceso no autorizado registrado en auditoria</li></ul> | 🔴 **CRÍTICA** | N/A |

---

## LEYENDA DE PRIORIDAD

| Símbolo | Nivel | Descripción |
|---------|-------|-------------|
| 🔴 | CRÍTICA | Funcionalidad esencial, impacto alto en decisión crediticia |
| 🟡 | ALTA | Funcionalidad importante, afecta flujo principal |
| 🟢 | MEDIA | Mejora o funcionalidad complementaria |

---

## CRITERIOS DE ACEPTACIÓN GLOBALES

✅ **Todos los casos deben validar:**
- Cumplimiento normativo financiero (regulación CIFIN, CRÉDITO)
- Auditoría: Registro de todas las consultas con timestamp y usuario
- Encriptación: Datos del cliente en tránsito (HTTPS/TLS 1.2+)
- Privacidad: GDPR/HABEAS DATA - No guardar en logs datos sensibles
- Performance: Consulta completada en ≤5 segundos
- Consistencia: Misma respuesta en múltiples intentos

---

## NOTAS TÉCNICAS

- **API Endpoint**: `POST /api/bureau/consultar`
- **Autenticación**: Bearer Token JWT
- **Rate Limiting**: Máx 100 consultas/hora/usuario
- **Timeout**: 5 segundos configurables
- **Reintentos**: 3 reintentos automáticos en caso de fallo
- **Logging**: Todos los eventos registrados en BD auditoria con encriptación

---

## MATRIZ DE COBERTURA

```
✓ Path Feliz (CP-001)
✓ Casos Negativos (CP-002, CP-003, CP-011)
✓ Validaciones (CP-004, CP-005, CP-006, CP-007)
✓ Manejo Errores (CP-008, CP-009, CP-010)
✓ Edge Cases (CP-012, CP-013, CP-014)
✓ Seguridad (CP-015)
```

**Cobertura Total: 15 casos → 100% de escenarios identificados**
