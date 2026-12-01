# Documento de Especificación Técnica: `xRoster v2` — Ola 1 (Núcleo Organizacional, `work_orders`, `Risk Gate` y `BudgetGuard 56/24/20`)

| Metadato | Detalle |
| :--- | :--- |
| **ID Requerimiento:** | `REQ-2026-014` |
| **RFC de Referencia:** | [`RFC-2026-004`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/RFC-2026-004_XROSTER_V2_ORGANIZACION_FUNCIONARIOS_DIGITALES.md) |
| **Manual de Referencia:** | [`MANUAL_HOJAS_DE_FUNCIONES_XROSTER_V2.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/MANUAL_HOJAS_DE_FUNCIONES_XROSTER_V2.md) |
| **Sistema Destino:** | `xRoster` (`d:\Projects\DEV\xIPTV\xRoster` — Core v2 + migración `xrosterdb` + carpeta `org/`) |
| **Estado:** | `02_Aprobado` |
| **Fecha de Creación:** | 2026-11-30 |
| **Última Actualización:** | 2026-11-30 |
| **Autor(es):** | Lead Architect (`Planning-X`) |

---

## 1. Resumen Ejecutivo y Justificación de Negocio

Implementa la **Ola 1** de la replanificación estructural de **`xRoster v2`**: reconstruye de raíz el núcleo organizacional del servicio sobre la infraestructura ya operativa (Docker, PostgreSQL `xrosterdb`, forward en `xBackend` y base de `cpanel-roster`), sin interrumpir la vigilancia actual de `Sentinel`.

Al finalizar esta Ola, `xRoster` contará con los **6 bloques fundacionales** verificados bajo TDD (L1/L2/L3):
1. **Cargador Organizacional (`OrgLoader`):** Lee y valida *fail-fast* `org/org_chart.yaml`, los **8 `ROLE.md`** (`jarvis`, `atlas`, `axelrod`, `shikamaru`, `cerverus`, `sentinel`, `tank`, `skipper`) y los **`SKILL.md`** base.
2. **Registro de Herramientas con RBAC (`ToolRegistry`):** Enforces en tiempo de ejecución la whitelist `allowed_tools` de cada funcionario y bloquea acciones `PROHIBITED` (`L2`) con registro de auditoría.
3. **Motor de Órdenes de Trabajo (`WorkOrderService`):** Cola colaborativa persistida en `xrosterdb` (`FOR UPDATE SKIP LOCKED`) con trazabilidad de handoffs (`work_order_events`) y límite anti-bucle (`max_hops = 4`).
4. **Planificador de Rutinas (`RoutineScheduler`):** Ejecuta rutinas periódicas con *pre-check* determinista (`0 tokens` si no hay trabajo) y registro en `routine_runs`.
5. **Motor de Evaluación de Riesgo (`RiskGate`):** Evolución de `ApprovalManager` con ficha de riesgo (`LOW` / `MEDIUM` / `HIGH` / `PROHIBITED`), soporte para dictamen de seguridad de `Cerverus` en `HIGH` (`L1+`), TTL de 5 min e idempotencia.
6. **Gobierno Presupuestario (`BudgetGuard 56/24/20`):** Enforces `7%` base por funcionario (`56%`) + `24%` fondo flexible operativo (`80%` total) + **`20%` reserva intangible de emergencias**, con detección de umbrales `60%` / `75%` / `80%` y Modo Contención automático.

---

## 2. Filtro Doctrinal y Cuestionamiento Inicial (Filtro Británico)

- **¿Cuál es la necesidad real identificada?** Reemplazar el enrutador reactivo de chat por una arquitectura de funcionarios digitales con agenda, colaboración estructurada, control de riesgo humano y protección dura de cuotas.
- **¿Qué supuestos iniciales fueron descartados?**
  - Crear un 9no agente gerencial separado de `Jarvis` (descartado: `Jarvis` consolida Nivel 1).
  - Usar colas externas (Redis Streams/RabbitMQ) o frameworks multi-agente (CrewAI/LangGraph): descartado; PostgreSQL `xrosterdb` (`SKIP LOCKED`) + Node.js/TS cubre el 100% con cero infraestructura extra.
  - Pesos complejos de cuota desde el día 1: descartado; se arranca con `7%` uniforme para los 8 funcionarios (`56%`) + `24%` flexible + `20%` reserva.
- **¿Por qué esta solución es la más directa?** Separa estrictamente la definición declarativa de puestos/skills (`org/*.md`) del motor determinista de permisos, presupuestos y riesgo en TypeScript.

---

## 3. Alcance y Límites del Requerimiento

### 3.1. En Alcance (In Scope — Ola 1)
- [ ] **Migración SQL idempotente en `xrosterdb` (`sql/002_org_v2_core.sql`):** Tablas `staff_profiles`, `work_orders`, `work_order_events`, `routine_runs`, `risk_approvals` y `budget_policies` + índices B-Tree/GIN.
- [ ] **Estructura declarativa `xRoster/org/`:** `org_chart.yaml`, los 8 `roles/<id>/ROLE.md` (con frontmatter YAML tipado) y el catálogo de `skills/<skill>/SKILL.md` según el Manual Maestro.
- [ ] **`OrgLoader` (fail-fast):** Parsea YAML + Markdown, valida consistencia referencial (jerarquía acíclica, suma de `budget_share_pct` ≤ 80%, `skills` existentes, `allowed_tools` registrados) y sincroniza `staff_profiles` en `xrosterdb`.
- [ ] **`ToolRegistry` con RBAC y Nivel de Riesgo:** Registro central de herramientas tipadas con `minRiskLevel` (`LOW` | `MEDIUM` | `HIGH` | `PROHIBITED`), validación por `agentId` y rechazo auditado (`ToolPermissionError` / `ProhibitedActionError`).
- [ ] **`WorkOrderStore` (`PgWorkOrderStore` + `MemoryWorkOrderStore`) y `WorkOrderService`:** CRUD, claim atómico (`FOR UPDATE SKIP LOCKED`), traspaso/handoff con validación de `hop_count < max_hops`, comentarios y cierre formal (`done` / `cancelled`).
- [ ] **`RoutineScheduler`:** Registro de rutinas declaradas en `ROLE.md`, ejecución de `precheck()` determinista (`0 tokens`), integración con `BudgetGuard` y persistencia en `routine_runs`.
- [ ] **`RiskGate`:** Evaluación de riesgo (5 dimensiones), creación de `risk_approvals` con `risk_analysis JSONB`, ranura `security_review JSONB` (para `Cerverus` en `HIGH`), confirmación/cancelación idempotente con TTL de 5 min.
- [ ] **`BudgetGuard` (`56/24/20`):** Cálculo de consumo por ventana (`5h` y `24h`) desde `quota_usage_ledger`, verificación de cuota individual (`7%`) + fondo flexible (`24%`), bloqueo duro del pool operativo al `80%` (Modo Contención), autorización exclusiva de la reserva `20%` para `priority === 'P0'` o `overrideBy === 'human'`, y emisión de eventos de umbral (`60%`, `75%`, `80%`).
- [ ] **Endpoints REST de lectura básica en `/api/v2/*`** (protegidos por sesión existente de `cpanel-roster`) para inspeccionar `org`, `work-orders`, `routines` y `budget` (la UI completa entra en Ola 2).

### 3.2. Fuera de Alcance (Out of Scope — YAGNI para Ola 1)
- Conversaciones/ejecución LLM activa de `Axelrod`, `Atlas`, `Shikamaru`, `Cerverus`, `Tank` y `Skipper` (entran en Olas 2, 3 y 4).
- Rediseño visual de vistas nuevas en `cpanel-roster/web/` (entra en Ola 2).
- Modificaciones en `xBackend`, `xManager` o `xWorker`.

---

## 4. Requerimientos Funcionales (Sintaxis EARS)

- **RF-01 (Carga Fail-Fast de Organización):** Al iniciar `xRoster`, `OrgLoader` deberá cargar y validar `org/org_chart.yaml`, los 8 `ROLE.md` y sus `SKILL.md` referenciados; si falta un archivo, existe ciclo jerárquico, una skill no existe o la suma de presupuestos base excede `80%`, el arranque deberá abortar con error descriptivo.
- **RF-02 (Enforce RBAC y Bloqueo L2):** Cuando un funcionario solicite ejecutar una herramienta a través de `ToolRegistry`, el sistema deberá verificar que el `toolId` esté en `ROLE.md.allowed_tools`; si no está permitido o su nivel es `PROHIBITED` (`L2`), deberá bloquear la ejecución, registrar un evento de auditoría y lanzar error tipado sin invocar el handler.
- **RF-03 (Colaboración Finita vía `work_orders`):** Cuando un funcionario cree o transfiera una `work_order`, el sistema deberá validar `hop_count < max_hops` (default `4`), registrar el evento en `work_order_events` y garantizar mediante `FOR UPDATE SKIP LOCKED` que dos workers concurrentes no reclamen la misma orden simultáneamente.
- **RF-04 (Despertar Determinista `0 tokens`):** Cuando `RoutineScheduler` dispare una rutina periódica, deberá ejecutar primero su `precheck()` en código; si retorna `{ hasWork: false }`, deberá registrar la corrida en `routine_runs` con `llm_invoked = false, tokens_used = 0` y terminar sin consultar al LLM.
- **RF-05 (Presupuesto 56/24/20 y Reserva Intangible):** Antes de cada invocación LLM, `BudgetGuard.check(agentId, provider, priority)` deberá evaluar el consumo de ventana (`5h` y `24h`):
  - Si `agentUsage < agentBasePct (7%)` y `globalUsage < 80%`: permite (`source: 'base'`).
  - Si `agentUsage >= 7%` pero `globalUsage < 80%` y hay saldo en el fondo flexible (`24%`): permite (`source: 'flexible'`).
  - Si `globalUsage >= 80%` y `priority !== 'P0'` (sin override humano): **deniega** (`reason: 'CONTENTION_MODE_RESERVE_PROTECTED'`).
  - Si `globalUsage >= 80%` y (`priority === 'P0'` o `overrideBy === 'human'`): permite con `is_emergency_reserve = true` hasta el `100%`.
- **RF-06 (Alertas Tempranas de Presupuesto):** Cuando el consumo global cruce `60%`, `75%` o `80%` en una ventana, `BudgetGuard` deberá emitir exactamente un evento deduplicado por ventana y umbral (`WARNING_60`, `RISK_ALERT_75`, `CONTENTION_80`) para que `Axelrod`/`Jarvis` notifiquen según la política de canales.
- **RF-07 (Gate de Riesgo Humano):** Cuando una herramienta o decisión tenga riesgo `MEDIUM` (`L1`) o `HIGH` (`L1+`), `RiskGate` deberá impedir la ejecución directa, persistir una fila en `risk_approvals` con `risk_analysis JSONB` (impacto, reversibilidad, exposición, seguridad, presupuesto) y TTL de 5 min, y ejecutar el handler exactamente una vez únicamente cuando el Humano confirme. Para `HIGH` (`L1+`), deberá soportar adjuntar `security_review JSONB` (`Cerverus`) antes o junto a la presentación al Humano.
- **RF-08 (Compatibilidad sin Corte):** La migración y activación de Ola 1 no deberá romper los 200 tests existentes de `xRoster` ni interrumpir `/health`, `/internal/whatsapp/webhook` ni `cpanel-roster`.

---

## 5. Contratos de Datos y Esquema DDL (Filtro Alemán)

### 5.1. Migración PostgreSQL (`xRoster/sql/002_org_v2_core.sql`)

```sql
-- 1. Perfiles de Funcionarios Digitales (sincronizados desde org/roles/*/ROLE.md)
CREATE TABLE IF NOT EXISTS staff_profiles (
    agent_id          TEXT PRIMARY KEY,
    display_name      TEXT NOT NULL,
    org_level         SMALLINT NOT NULL CHECK (org_level BETWEEN 1 AND 3),
    role_title        TEXT NOT NULL,
    reports_to        TEXT NOT NULL,
    budget_share_pct  NUMERIC(5,2) NOT NULL DEFAULT 7.00 CHECK (budget_share_pct >= 0 AND budget_share_pct <= 80),
    status            TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'paused', 'throttled')),
    role_hash         TEXT NOT NULL,
    metadata          JSONB NOT NULL DEFAULT '{}'::jsonb,
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Órdenes de Trabajo Inter-Agentes
CREATE TABLE IF NOT EXISTS work_orders (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code              TEXT NOT NULL UNIQUE,
    title             TEXT NOT NULL,
    created_by        TEXT NOT NULL REFERENCES staff_profiles(agent_id),
    assigned_to       TEXT NOT NULL REFERENCES staff_profiles(agent_id),
    priority          TEXT NOT NULL DEFAULT 'P2' CHECK (priority IN ('P0', 'P1', 'P2', 'P3')),
    status            TEXT NOT NULL DEFAULT 'open' CHECK (status IN ('open', 'in_progress', 'awaiting_risk_approval', 'blocked', 'done', 'cancelled')),
    hop_count         SMALLINT NOT NULL DEFAULT 0 CHECK (hop_count >= 0),
    max_hops          SMALLINT NOT NULL DEFAULT 4 CHECK (max_hops BETWEEN 1 AND 10),
    payload           JSONB NOT NULL DEFAULT '{}'::jsonb,
    result            JSONB,
    claimed_at        TIMESTAMPTZ,
    closed_at         TIMESTAMPTZ,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_work_orders_assigned_status ON work_orders(assigned_to, status, priority, created_at);
CREATE INDEX IF NOT EXISTS idx_work_orders_payload_gin ON work_orders USING GIN (payload);

-- 3. Bitácora Inmutable de Handoffs y Eventos de Órdenes
CREATE TABLE IF NOT EXISTS work_order_events (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    work_order_id     UUID NOT NULL REFERENCES work_orders(id) ON DELETE CASCADE,
    actor_id          TEXT NOT NULL,
    event_type        TEXT NOT NULL CHECK (event_type IN ('created', 'claimed', 'handoff', 'comment', 'security_review', 'risk_requested', 'status_changed', 'closed')),
    from_agent        TEXT,
    to_agent          TEXT,
    details           JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_wo_events_wo_created ON work_order_events(work_order_id, created_at);

-- 4. Historial de Ejecuciones de Rutinas Periódicas
CREATE TABLE IF NOT EXISTS routine_runs (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    routine_id        TEXT NOT NULL,
    agent_id          TEXT NOT NULL REFERENCES staff_profiles(agent_id),
    precheck_passed   BOOLEAN NOT NULL,
    llm_invoked       BOOLEAN NOT NULL DEFAULT FALSE,
    tokens_used       INTEGER NOT NULL DEFAULT 0,
    status            TEXT NOT NULL CHECK (status IN ('skipped_no_work', 'skipped_budget', 'ok', 'error')),
    summary           TEXT,
    duration_ms       INTEGER NOT NULL DEFAULT 0,
    started_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_routine_runs_agent_started ON routine_runs(agent_id, started_at DESC);

-- 5. Aprobaciones con Análisis de Riesgo y Dictamen de Seguridad (Cerverus)
CREATE TABLE IF NOT EXISTS risk_approvals (
    code              TEXT PRIMARY KEY,
    agent_id          TEXT NOT NULL REFERENCES staff_profiles(agent_id),
    work_order_id     UUID REFERENCES work_orders(id) ON DELETE SET NULL,
    tool_id           TEXT NOT NULL,
    risk_level        TEXT NOT NULL CHECK (risk_level IN ('MEDIUM', 'HIGH')),
    summary           TEXT NOT NULL,
    risk_analysis     JSONB NOT NULL,
    security_review   JSONB,
    action_payload    JSONB NOT NULL DEFAULT '{}'::jsonb,
    status            TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'confirmed', 'cancelled', 'expired', 'failed')),
    decided_by        TEXT,
    decided_channel   TEXT,
    expires_at        TIMESTAMPTZ NOT NULL,
    decided_at        TIMESTAMPTZ,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_risk_approvals_status_exp ON risk_approvals(status, expires_at);

-- 6. Políticas y Alertas de Presupuesto (56/24/20)
CREATE TABLE IF NOT EXISTS budget_policies (
    provider                TEXT PRIMARY KEY CHECK (provider IN ('gemini', 'claude')),
    window_5h_token_limit   BIGINT NOT NULL,
    window_24h_token_limit  BIGINT NOT NULL,
    emergency_reserve_pct   NUMERIC(5,2) NOT NULL DEFAULT 20.00 CHECK (emergency_reserve_pct BETWEEN 10 AND 50),
    warn_pct                NUMERIC(5,2) NOT NULL DEFAULT 60.00,
    alert_pct               NUMERIC(5,2) NOT NULL DEFAULT 75.00,
    contention_pct          NUMERIC(5,2) NOT NULL DEFAULT 80.00,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS budget_alerts_sent (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider          TEXT NOT NULL,
    window_key        TEXT NOT NULL,
    threshold_code    TEXT NOT NULL CHECK (threshold_code IN ('WARNING_60', 'RISK_ALERT_75', 'CONTENTION_80')),
    usage_pct         NUMERIC(6,2) NOT NULL,
    details           JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (provider, window_key, threshold_code)
);

-- Extensión no destructiva a quota_usage_ledger existente
ALTER TABLE quota_usage_ledger
    ADD COLUMN IF NOT EXISTS is_emergency_reserve BOOLEAN NOT NULL DEFAULT FALSE,
    ADD COLUMN IF NOT EXISTS budget_source TEXT NOT NULL DEFAULT 'base';
```

### 5.2. Esquema Frontmatter de `ROLE.md` (TypeScript Contract)

```ts
export interface RoleDefinition {
  id: 'jarvis' | 'atlas' | 'axelrod' | 'shikamaru' | 'cerverus' | 'sentinel' | 'tank' | 'skipper';
  displayName: string;
  level: 1 | 2 | 3;
  title: string;
  reportsTo: 'human' | string;
  canDelegateTo: string[];
  budgetSharePct: number;        // default 7
  preferredProvider: 'gemini' | 'claude';
  maxRiskAutonomous: 'LOW';      // fijo LOW por Constitución v2
  maxLlmTurns: number;           // default 5
  skills: string[];              // IDs en org/skills/<id>/SKILL.md
  allowedTools: string[];        // IDs registrados en ToolRegistry
  routines: RoutineSpec[];
  instructionsMarkdown: string;  // cuerpo del ROLE.md
  hash: string;                  // SHA-256 para trazabilidad
}
```

---

## 6. Especificación de Endpoints REST v2 (Lectura Inicial — `Thin Controllers`)

Protegidos por la cookie `HttpOnly` existente de `cpanel-roster` (`fail-closed`):
- `GET /api/v2/org` — Devuelve organigrama cargado (`org_chart` + 8 `staff_profiles` + skills asignadas).
- `GET /api/v2/work-orders?assignedTo=&status=&priority=&limit=50` — Lista paginada de `work_orders` con conteo de eventos.
- `GET /api/v2/work-orders/:code` — Detalle de orden + timeline `work_order_events`.
- `GET /api/v2/routines?agentId=&limit=50` — Historial de `routine_runs` (evidenciando `precheck_passed` y `0 tokens`).
- `GET /api/v2/budget` — Estado en vivo del esquema `56% / 24% / 20%` por proveedor y ventana (`5h`/`24h`), consumo por funcionario vs su `7%` y estado de Modo Contención.

---

## 7. Escenario de Pruebas y Verificación (Filtro Ruso L1/L2/L3)

### 7.1. Nivel 1 (L1) — Unitarias y Casos Borde
1. **OrgLoader Fail-Fast:** Falta un `ROLE.md`, skill inexistente, suma de presupuestos = `81%` (>80%), o ciclo en `reportsTo` → falla explícitamente al cargar.
2. **ToolRegistry RBAC + L2:** `sentinel` intenta invocar `ssh.xworker_action` → `ToolPermissionError` + log de auditoría; cualquier agente intenta herramienta `PROHIBITED` → `ProhibitedActionError`.
3. **WorkOrder Anti-Bucle:** Intentar 5to handoff cuando `max_hops = 4` → rechazado con `MaxHopsExceededError` y orden marcada `blocked`.
4. **RoutineScheduler `0 tokens`:** Pre-check retorna `hasWork: false` → `llm_invoked = false`, `tokens_used = 0`, 0 llamadas al `ProviderRouter`.
5. **BudgetGuard 56/24/20:**
   - Funcionario en `6.5%` (global `40%`) → permitido (`base`).
   - Funcionario en `8.5%` (global `65%`) → permitido (`flexible`, consume del 24%).
   - Global en `80.1%` con tarea `P2` → **denegado** (`CONTENTION_MODE_RESERVE_PROTECTED`).
   - Global en `85%` con incidente `P0` → **permitido** (`is_emergency_reserve = true`).
   - Deduplicación de alertas: cruzar `75%` tres veces en la misma ventana emite solo 1 `RISK_ALERT_75`.
6. **RiskGate Idempotencia y TTL:** Confirmar `risk_approvals` expirada (>5 min) → no ejecuta; confirmar dos veces simultáneamente → ejecuta handler exactamente 1 vez; adjuntar `security_review` de `Cerverus` en `HIGH` persiste correctamente.
7. **Regla No-Astra:** Test automático extendido a `org/` y nuevos módulos en `src/` exige 0 apariciones del término prohibido.

### 7.2. Nivel 2 (L2) — Integración y Contratos
- [ ] `cd xRoster && npx tsc --noEmit` (cero errores de tipos).
- [ ] `cd xRoster && npm test` (los 200 tests previos + nueva suite completa de Ola 1 en verde).
- [ ] Ejecución de `sql/002_org_v2_core.sql` sobre PostgreSQL real (`xrosterdb`) verificando idempotencia (ejecutar 2 veces sin error).

### 7.3. Nivel 3 (L3) — Concurrencia y Resiliencia
- **Claim Concurrente (`SKIP LOCKED`):** 5 workers intentando reclamar simultáneamente 1 `work_order` abierta → exactamente 1 obtiene el claim y los otros 4 reciben `null`.
- **Fail-Closed Presupuestario:** Si `budget_policies` no tiene configuración para un proveedor, `BudgetGuard` niega invocaciones no-P0 en lugar de permitir consumo ilimitado.

---

## 8. Plan de Tareas Atómicas para Claude Code (SDD Fase 5)

- [ ] **T-01 (`sql/002_org_v2_core.sql`):** Crear migración DDL idempotente para las 6 tablas nuevas y columnas en `quota_usage_ledger`. *Hecho cuando:* la migración corre limpia 2 veces seguidas sin error.
- [ ] **T-02 (`org/`):** Crear `org/org_chart.yaml`, los 8 `org/roles/*/ROLE.md` (con `budgetSharePct: 7`) y los `org/skills/*/SKILL.md` base. *Hecho cuando:* `OrgLoader` los carga y pasa validación estricta + test No-Astra.
- [ ] **T-03 (`src/org/orgLoader.ts`):** Implementar parser + validador *fail-fast* de YAML/Markdown + sincronización con `staff_profiles`. *Hecho cuando:* tests L1 de carga válida e inválida pasan al 100%.
- [ ] **T-04 (`src/org/toolRegistry.ts`):** Implementar registro de herramientas tipadas con RBAC por `ROLE.md` y bloqueo duro `L2`. *Hecho cuando:* tests L1 de permisos y auditoría pasan al 100%.
- [ ] **T-05 (`src/org/workOrderStore.ts` + `workOrderService.ts`):** Implementar `PgWorkOrderStore` (`SKIP LOCKED`) y `MemoryWorkOrderStore` + servicio de handoffs con `max_hops`. *Hecho cuando:* tests L1 + test L3 de concurrencia pasan al 100%.
- [ ] **T-06 (`src/org/budgetGuard.ts`):** Implementar motor `56/24/20`, cálculo por ventana `5h`/`24h`, Modo Contención al 80%, reserva 20% para `P0`/humano y deduplicación de alertas `60/75/80%`. *Hecho cuando:* todos los escenarios L1/L3 de presupuesto pasan.
- [ ] **T-07 (`src/org/riskGate.ts`):** Implementar evaluación de riesgo, persistencia en `risk_approvals` con `security_review` (`Cerverus`), idempotencia y TTL de 5 min. *Hecho cuando:* tests L1 de `MEDIUM`/`HIGH`/TTL/doble confirmación pasan.
- [ ] **T-08 (`src/org/routineScheduler.ts`):** Implementar scheduler con pre-checks deterministas (`0 tokens`), integración con `BudgetGuard` y persistencia en `routine_runs`. *Hecho cuando:* tests L1 de skip sin trabajo y skip por presupuesto pasan.
- [ ] **T-09 (`src/web/apiV2Router.ts`):** Exponer los 5 endpoints REST de lectura `/api/v2/*` protegidos por sesión existente y verificar regresión total (`npx tsc --noEmit` + `npm test`). *Hecho cuando:* toda la suite previa + Ola 1 pasa 100% en verde.

---

## 9. Criterios de Aceptación (Definition of Done - DoD)
- [ ] Implementación ejecutada por **Claude Code** bajo TDD estricto.
- [ ] `npx tsc --noEmit` y `npm test` 100% en verde (0 regresiones sobre los 200 tests previos).
- [ ] Regla No-Astra verificada automáticamente sobre `org/`, `src/`, `sql/` y `web/src/`.
- [ ] `MEMORY.md` de `xRoster` y memoria técnica de `Planning-X` actualizadas al cierre.
