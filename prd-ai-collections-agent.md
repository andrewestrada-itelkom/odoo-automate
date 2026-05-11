# PRD - AI Collections Agent
## Odoo + MiniMax

---

## 1. Resumen Ejecutivo

**Agent:** Collections Agent (Agente de Cobranzas)

**Problema que resuelve:** Automatización de gestión de cartera vencida, seguimiento de cobros, y comunicación proactiva con clientes deudores mediante IA.

**User story principal:**
> "Como responsable de cobranzas, quiero que un agente IA detecte automáticamente clientes con facturas vencidas, genere mensajes personalizados y los envíe por WhatsApp, registrándolo todo en el CRM."

---

## 2. Scope - Funcionalidades Core

### 2.1 Detección de Cartera Vencida
- Consultar facturas con estado `in_payment` o `overdue`
- Filtrar por antigüedad: 30, 60, 90+ días
- Unificar deuda por cliente (múltiples facturas → suma total)
- Clasificar por nivel de riesgo

### 2.2 Generación de Mensajes
- Templates de mensaje según días vencido:
  - 30 días: recordatorio amigable
  - 60 días: advertencia formal
  - 90+ días: negociación de pago
- Personalización con: nombre cliente, monto total, número de facturas
- IA genera mensaje contextual baseado en historial

### 2.3 Envío por Canal
- WhatsApp (principal)
- Email (fallback)
- Registro en chatter del cliente en Odoo

### 2.4 Scheduling Automático
- Configurar días y horarios de envío
- Evitar horas inapropiadas
- Retry automático si falla envío

### 2.5 Tracking y Reporting
- Mensajes enviados vs respuestas
- Tasa de cobro efectivo
- Distribución por antigüedad
- Dashboard de resultados

---

## 3. User Stories

### US-01: Detectar cartera vencida
**Como** agente de cobranzas
**Quiero** que el sistema identifique automáticamente clientes con facturas vencidas
**Para** no tener que hacer esta consulta manualmente cada día

**Criterios de aceptación:**
- [ ] Se ejecutan queries sobre `account.move` con estado `overdue`
- [ ] Se calcula días de vencimiento desde `invoice_date_due`
- [ ] Se agrupan por `partner_id` sumando `amount_residual`
- [ ] Output: lista de clientes con monto total y detalle de facturas

### US-02: Generar mensaje personalizado
**Como** agente de cobranzas
**Quiero** que el sistema genere mensajes adaptados a cada cliente
**Para** mejorar la tasa de respuesta y cobro

**Criterios de aceptación:**
- [ ] Mensaje incluye nombre del cliente
- [ ] Mensaje incluye monto total adeudado formateado
- [ ] Mensaje incluye número de facturas pendientes
- [ ] Mensaje incluye fecha límite de pago
- [ ] Tono varía según antigüedad (amigable → formal → negociar)

### US-03: Enviar por WhatsApp
**Como** agente de cobranzas
**Quiero** que los mensajes se envíen automáticamente por WhatsApp
**Para** llegar al cliente por el canal más efectivo

**Criterios de aceptación:**
- [ ] Se usa API de WhatsApp Business
- [ ] Se valida formato de teléfono internacional
- [ ] Se registra `mail.message` en el chatter del partner
- [ ] Se marca factura con estado `awaiting_response`

### US-04: Scheduling automático
**Como** agente de cobranzas
**Quiero** configurar horarios de envío automáticos
**Para** que el proceso corra sin intervención manual

**Criterios de aceptación:**
- [ ] Se puede setear día de la semana (ej: lunes y jueves)
- [ ] Se puede setear hora (ej: 9:00 AM)
- [ ] El workflow no envía fuera del horario configurado
- [ ] Se puede hacer trigger manual en cualquier momento

### US-05: Tracking de respuestas
**Como** agente de cobranzas
**Quiero** ver el estado de cada mensaje enviado
**Para** hacer seguimiento efectivo

**Criterios de aceptación:**
- [ ] Se registra si el mensaje fue entregado
- [ ] Se registra si hubo respuesta del cliente
- [ ] Se puede marcar como "pagado", "en negociación", "sin respuesta"
- [ ] Se genera reporte semanal de efectividad

### US-06: Approval humano
**Como** responsable de cobranzas
**Quiero** aprobar mensajes antes de ser enviados
**Para** evitar errores costosos

**Criterios de aceptación:**
- [ ] Para facturas > $1000, el mensaje va a cola de aprobación
- [ ] Se muestra preview del mensaje en Odoo
- [ ] El usuario puede editar o rechazar antes de envío
- [ ] Solo se envía después de approval explícito

---

## 4. Flujo de Workflow

```
[Timer / Trigger Manual]
         ↓
[Consultar facturas vencidas]
         ↓
[Agrupar por cliente]
         ↓
[Clasificar por antigüedad]
         ↓
[Generar mensaje con IA]
         ↓
[¿Monto > $1000?] → SÍ → [Cola de approval]
         ↓ NO
[Enviar WhatsApp]
         ↓
[Registrar en Odoo]
         ↓
[Programar seguimiento]
```

---

## 5. Integraciones

| Integración | Uso |
|------------|-----|
| Odoo ORM | Consultar facturas, partner, registrar mensajes |
| WhatsApp API | Envío de mensajes |
| MiniMax 2.7 | Generación de mensajes personalizados |
| n8n | Workflow orchestration, scheduling |
| Redis | Cache de estado, rate limiting |

---

## 6. Metrics y KPIs

| KPI | Descripción | Target |
|-----|-------------|--------|
| Tasa de envío exitoso | Mensajes entregados / mensajes intentados | > 95% |
| Tasa de respuesta | Clientes que responden / mensajes enviados | > 30% |
| Tasa de cobro | Facturas pagadas después de mensaje / total mensajeadas | > 15% |
| Tiempo promedio de respuesta | Horas desde envío hasta respuesta del cliente | < 48h |
| Costo por cobro | Tokens + WhatsApp API / cobros efectivos | Medir baseline |

---

## 7. Out of Scope (v1.0)

- Generación de acuerdos de pago automáticos
- Integración con sistemas de cobro (Sinacofi, transbank)
- Chatbot conversacional de cobranzas
- Predictive scoring de incobrabilidad
- Multi-moneda complex handling

---

## 8. Stack Tecnológico

| Capa | Tecnología |
|------|------------|
| LLM | MiniMax 2.7 (fallback: Claude) |
| Orchestration | LangGraph + n8n |
| Backend | Python/FastAPI |
| ERP | Odoo Service Layer (no ORM directo) |
| Messaging | WhatsApp Business API |
| Queue | RabbitMQ |
| Cache | Redis |

---

## 9. Riesgos y Mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|-------------|---------|------------|
| WhatsApp ban por spam | Media | Alto | Rate limiting, templates aprobados |
| Modelo genera mensaje inapropiado | Baja | Alto | Human-in-the-loop para montos altos |
| Odoo API rate limits | Media | Medio | Redis cache, request batching |
| Cliente sin WhatsApp | Baja | Bajo | Fallback a email automático |

---

## 10. Roadmap Tentativo

### Semana 1-2: Core
- Odoo service layer (facturas, partners)
- Detección de cartera vencida
- Templates de mensaje hardcodeados

### Semana 3-4: IA + WhatsApp
- Integración MiniMax
- Generación de mensajes dinámicos
- WhatsApp API integration

### Semana 5: Scheduling + Approval
- n8n workflow de scheduling
- Cola de approval humano
- Dashboard básico

### Semana 6: Tracking + Reporting
- Registro de respuestas
- KPIs y reportes
- Iteración basada en data