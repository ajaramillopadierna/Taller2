# Taller 2 - Casos de Prueba Banca Digital

## 📋 Tabla de Contenidos

- [English](#english)
- [Español](#español)

---

## English

### Overview

This project contains comprehensive QA test cases for digital banking systems, specifically focused on:

1. **Credit Bureau Consultation** - Validating client creditworthiness
2. **Online Transfers** - Banking transactions with security and compliance

### Project Structure

```
Taller2/
├── CASOS_DE_PRUEBA_BUREAU_CREDITO.md         # 15 test cases for credit bureau queries
├── CASOS_DE_PRUEBA_TRANSFERENCIAS_BANCA.md   # 15 test cases for banking transfers
├── README.md                                   # This file
└── .git/                                       # Git repository
```

### Test Cases - Credit Bureau (15 cases)

**File**: `CASOS_DE_PRUEBA_BUREAU_CREDITO.md`

Test coverage includes:
- ✅ Happy path: Client with good credit history
- ✅ Negative scenarios: Active debts, CIFIN risk list
- ✅ Validations: Valid ID, correct format, empty/invalid documents
- ✅ Error handling: Service unavailable (503), timeout (>5s), invalid JSON responses
- ✅ Edge cases: Duplicate documents, foreign clients, no credit history
- ✅ Security: Authentication validation

**Key Metrics**:
- Total Cases: 15
- Coverage: 100% of identified scenarios
- Criticality: High (credit approval decisions)
- Regulatory: CIFIN compliance, HABEAS DATA privacy

### Test Cases - Online Transfers (15 cases)

**File**: `CASOS_DE_PRUEBA_TRANSFERENCIAS_BANCA.md`

Test coverage includes:
- ✅ Happy path: Successful transfer within limits
- ✅ Limit validations: Daily ($50.000), Monthly ($5.000.000)
- ✅ Insufficient balance scenarios
- ✅ Security: OTP token validation (>$1.000.000)
- ✅ Maintenance window: 1:00 AM - 3:00 AM
- ✅ Account validations: Invalid destination, blocked accounts, same account
- ✅ Edge cases: Minimum amount ($0.01), negative amounts, excessive decimals
- ✅ Concurrency: 2 simultaneous transfers exhausting balance
- ✅ Security: Authentication, authorization

**Key Metrics**:
- Total Cases: 15
- Coverage: 100% of identified scenarios
- Criticality: High (financial operations)
- Regulatory: Financial compliance, 24/7 availability (with maintenance window)

### System Parameters

#### Credit Bureau Integration
- API: External Bureau service
- Criticality: High (credit decision)
- Regulation: CIFIN compliance, HABEAS DATA
- Response Time: ≤2 seconds

#### Online Banking Transfers
- Daily Limit: $50.000
- Monthly Limit: $5.000.000
- OTP Threshold: >$1.000.000
- Operating Hours: 24/7 (maintenance 1 AM - 3 AM)
- Response Time: ≤2 seconds

### Security Standards

All test cases validate:
- **Authentication**: Only authorized users can perform operations
- **Encryption**: HTTPS/TLS 1.2+ for data in transit, AES-256 at rest
- **Audit Trail**: All transactions logged with timestamp, user, amounts
- **Privacy**: GDPR/HABEAS DATA compliance, no sensitive data in logs
- **Rate Limiting**: Configurable request throttling
- **Resilience**: Automatic retry mechanisms (3x retries on failure)

### API Endpoints Tested

#### Credit Bureau
- `POST /api/bureau/consultar` - Query credit history
- Authentication: Bearer Token JWT
- Rate Limit: 100 queries/hour/user
- Timeout: 5 seconds (configurable)

#### Banking Transfers
- `POST /api/transfers` - Execute transfer
- Authentication: Bearer Token JWT + 2FA (OTP for amounts >$1.000.000)
- Rate Limit: 10 transfers/minute/account
- Timeout: 30 seconds (configurable)
- Idempotency: Requires Idempotency-Key header

### Running the Tests

#### Prerequisites
- API running on `localhost:8000`
- API documentation available at `localhost:8000/docs`
- Test execution tool (Postman, Newman, REST Client, etc.)

#### Test Execution
1. Review the corresponding markdown file for the module
2. Extract test case data (pre-conditions, test data)
3. Execute each test case following the specified steps
4. Validate against expected results
5. Record results (PASS/FAIL) with evidence

### Test Data

#### Credit Bureau Test Accounts
- Valid CC: `1234567890` (good history)
- Active Debts: `9876543210`
- CIFIN Risk: `5555555555`
- No History: `6666666666`
- Duplicate Test: `7777777777`
- Foreign Passport: `PE987654321`

#### Transfer Test Accounts
- Valid Accounts: `CC-001` to `CC-015`
- Blocked Account: `CC-BLOQUEADA`
- Test Amounts: $5.000, $1.500.000, $2.000.000, $8.000

### Compliance & Regulations

- ✅ **CIFIN**: Credit information bureau compliance
- ✅ **HABEAS DATA**: Data privacy rights
- ✅ **GDPR**: General Data Protection Regulation
- ✅ **Financial Regulations**: Risk management, transaction monitoring
- ✅ **Audit**: Complete transaction audit trail
- ✅ **SLA**: 99.9% availability (excluding maintenance window)

### Contact & Support

For questions or issues related to these test cases:
- Repository: `ajaramillopadierna/Taller2`
- Branch: `main`
- Date: December 2025

---

## Español

### Descripción General

Este proyecto contiene casos de prueba completos de QA para sistemas de banca digital, enfocado específicamente en:

1. **Consulta de Bureau de Crédito** - Validación de solvencia crediticia del cliente
2. **Transferencias Online** - Transacciones bancarias con seguridad y cumplimiento normativo

### Estructura del Proyecto

```
Taller2/
├── CASOS_DE_PRUEBA_BUREAU_CREDITO.md         # 15 casos de prueba para consulta de Bureau
├── CASOS_DE_PRUEBA_TRANSFERENCIAS_BANCA.md   # 15 casos de prueba para transferencias
├── README.md                                   # Este archivo
└── .git/                                       # Repositorio Git
```

### Casos de Prueba - Bureau de Crédito (15 casos)

**Archivo**: `CASOS_DE_PRUEBA_BUREAU_CREDITO.md`

Cobertura de pruebas:
- ✅ Path feliz: Cliente con buen historial crediticio
- ✅ Escenarios negativos: Deudas activas, lista de riesgo CIFIN
- ✅ Validaciones: Cédula válida, formato correcto, documentos vacíos/inválidos
- ✅ Manejo de errores: Servicio no disponible (503), timeout (>5s), respuestas JSON inválidas
- ✅ Casos extremos: Documentos duplicados, clientes extranjeros, sin historial
- ✅ Seguridad: Validación de autenticación

**Métricas Clave**:
- Casos Totales: 15
- Cobertura: 100% de escenarios identificados
- Criticidad: Alta (decisiones de aprobación de crédito)
- Normativa: Cumplimiento CIFIN, privacidad HABEAS DATA

### Casos de Prueba - Transferencias Online (15 casos)

**Archivo**: `CASOS_DE_PRUEBA_TRANSFERENCIAS_BANCA.md`

Cobertura de pruebas:
- ✅ Path feliz: Transferencia exitosa dentro de límites
- ✅ Validación de límites: Diario ($50.000), Mensual ($5.000.000)
- ✅ Escenarios de saldo insuficiente
- ✅ Seguridad: Validación token OTP (>$1.000.000)
- ✅ Ventana de mantenimiento: 1:00 AM - 3:00 AM
- ✅ Validaciones de cuenta: Destino inválido, cuentas bloqueadas, misma cuenta
- ✅ Casos extremos: Monto mínimo ($0.01), montos negativos, decimales excesivos
- ✅ Concurrencia: 2 transferencias simultáneas agotando saldo
- ✅ Seguridad: Autenticación, autorización

**Métricas Clave**:
- Casos Totales: 15
- Cobertura: 100% de escenarios identificados
- Criticidad: Alta (operaciones financieras)
- Normativa: Cumplimiento financiero, disponibilidad 24/7 (con ventana de mantenimiento)

### Parámetros del Sistema

#### Integración Bureau de Crédito
- API: Servicio Bureau externo
- Criticidad: Alta (decisión de crédito)
- Normativa: Cumplimiento CIFIN, HABEAS DATA
- Tiempo de Respuesta: ≤2 segundos

#### Transferencias Banca Online
- Límite Diario: $50.000
- Límite Mensual: $5.000.000
- Umbral OTP: >$1.000.000
- Horario de Operación: 24/7 (mantenimiento 1 AM - 3 AM)
- Tiempo de Respuesta: ≤2 segundos

### Estándares de Seguridad

Todos los casos de prueba validan:
- **Autenticación**: Solo usuarios autorizados pueden realizar operaciones
- **Encriptación**: HTTPS/TLS 1.2+ para datos en tránsito, AES-256 en reposo
- **Registro de Auditoría**: Todas las transacciones registradas con timestamp, usuario, montos
- **Privacidad**: Cumplimiento GDPR/HABEAS DATA, sin datos sensibles en logs
- **Rate Limiting**: Limitación de requests configurable
- **Resiliencia**: Mecanismos de reintento automático (3x reintentos en fallo)

### Endpoints de API Probados

#### Bureau de Crédito
- `POST /api/bureau/consultar` - Consultar historial crediticio
- Autenticación: Bearer Token JWT
- Rate Limit: 100 consultas/hora/usuario
- Timeout: 5 segundos (configurable)

#### Transferencias Bancarias
- `POST /api/transfers` - Ejecutar transferencia
- Autenticación: Bearer Token JWT + 2FA (OTP para montos >$1.000.000)
- Rate Limit: 10 transferencias/minuto/cuenta
- Timeout: 30 segundos (configurable)
- Idempotencia: Requiere header Idempotency-Key

### Ejecución de Pruebas

#### Prerrequisitos
- API corriendo en `localhost:8000`
- Documentación disponible en `localhost:8000/docs`
- Herramienta de ejecución de pruebas (Postman, Newman, REST Client, etc.)

#### Proceso de Ejecución
1. Revisar el archivo markdown correspondiente al módulo
2. Extraer datos de casos de prueba (pre-condiciones, datos de prueba)
3. Ejecutar cada caso de prueba siguiendo los pasos especificados
4. Validar contra los resultados esperados
5. Registrar resultados (APROBADO/RECHAZADO) con evidencia

### Datos de Prueba

#### Cuentas de Prueba Bureau de Crédito
- Cédula Válida: `1234567890` (buen historial)
- Deudas Activas: `9876543210`
- Riesgo CIFIN: `5555555555`
- Sin Historial: `6666666666`
- Prueba Duplicado: `7777777777`
- Pasaporte Extranjero: `PE987654321`

#### Cuentas de Prueba Transferencias
- Cuentas Válidas: `CC-001` a `CC-015`
- Cuenta Bloqueada: `CC-BLOQUEADA`
- Montos de Prueba: $5.000, $1.500.000, $2.000.000, $8.000

### Cumplimiento Normativo

- ✅ **CIFIN**: Cumplimiento bureau de información crediticia
- ✅ **HABEAS DATA**: Derechos de privacidad de datos
- ✅ **GDPR**: Reglamento General de Protección de Datos
- ✅ **Normativa Financiera**: Gestión de riesgo, monitoreo de transacciones
- ✅ **Auditoría**: Registro completo de auditoría de transacciones
- ✅ **SLA**: 99.9% disponibilidad (excluyendo ventana de mantenimiento)

### Contacto y Soporte

Para preguntas o problemas relacionados con estos casos de prueba:
- Repositorio: `ajaramillopadierna/Taller2`
- Rama: `main`
- Fecha: Diciembre 2025

---

**Last Updated**: December 2, 2025  
**Version**: 1.0  
**Status**: ✅ Active
