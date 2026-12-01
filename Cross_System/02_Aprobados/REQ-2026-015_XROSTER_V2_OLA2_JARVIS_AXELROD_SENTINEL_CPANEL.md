# Documento de Especificación Técnica: `xRoster v2` — Ola 2 (`Jarvis` N1, `Axelrod` N2 Contralor, `Sentinel` Colaborativo y Vistas v2 en `cpanel-roster`)

| Metadato | Detalle |
| :--- | :--- |
| **ID Requerimiento:** | `REQ-2026-015` |
| **RFC de Referencia:** | [`RFC-2026-004`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/RFC-2026-004_XROSTER_V2_ORGANIZACION_FUNCIONARIOS_DIGITALES.md) |
| **Manual de Referencia:** | [`MANUAL_HOJAS_DE_FUNCIONES_XROSTER_V2.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/MANUAL_HOJAS_DE_FUNCIONES_XROSTER_V2.md) |
| **Prerrequisito:** | [`REQ-2026-014`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/REQ-2026-014_XROSTER_V2_OLA1_NUCLEO_ORGANIZACIONAL.md) (Ola 1 — Implementada, 327/327 tests) |
| **Sistema Destino:** | `xRoster` (`d:\Projects\DEV\xIPTV\xRoster` — Backend v2 + `web/src/` `cpanel-roster`) |
| **Estado:** | `02_Aprobado` |
| **Fecha de Creación:** | 2026-11-30 |
| **Última Actualización:** | 2026-11-30 |
| **Autor(es):** | Lead Architect (`Planning-X`) |

---

## 1. Resumen Ejecutivo y Justificación de Negocio

Implementa la **Ola 2** de **`xRoster v2`**: pone en operación real el núcleo organizacional construido en Ola 1 activando a los 3 primeros funcionarios bajo el nuevo modelo (**`Jarvis` N1**, **`Axelrod` N2** y **`Sentinel` N3 colaborativo**), conecta `BudgetGuard (56/24/20)` al `ProviderRouter` para gobernar el consumo real de Gemini y Claude Code, y habilita las **3 nuevas vistas de gestión v2 en `cpanel-roster`** (`Organización`, `Presupuesto 56/24/20` y `Work Orders & Risk Gate`).

---

## 2. Filtro Doctrinal y Cuestionamiento Inicial (Filtro Británico)

- **¿Cuál es la necesidad real identificada?** En Ola 1 el núcleo v2 quedó armado pero sin rutinas conectadas ni `budget_policies` cargadas. Ola 2 activa la operación periódica segura (`0 tokens` en reposo), la vigilancia financiera del Contralor (`Axelrod`) y la visibilidad completa en `cpanel-roster` antes de liberar la colaboración autónoma de `Atlas`, `Tank`, `Shikamaru` y `Cerverus` en Ola 3.
- **¿Qué se simplifica deliberadamente?**
  - **Cero tablas nuevas:** se reutilizan al 100% las tablas creadas en `sql/002_org_v2_core.sql`.
  - **Cero librerías externas de UI/gráficos:** `cpanel-roster` sigue usando React 18 + TS + barras/SVG nativos.
  - **Sin build de frontend local:** siguiendo la directiva del workspace, el frontend se valida con `npx tsc --noEmit` en `web/` (el empaquetado ocurre únicamente en el `Dockerfile` al desplegar en servidor).

---

## 3. Alcance y Límites del Requerimiento

### 3.1. En Alcance (In Scope — Ola 2)
- [ ] **Semilla y Gestión de `budget_policies` (`56/24/20`):**
  - Nuevas variables opcionales en `.env.example` / `config.ts`:
    - `BUDGET_GEMINI_5H_TOKENS`, `BUDGET_GEMINI_24H_TOKENS`
    - `BUDGET_CLAUDE_5H_TOKENS`, `BUDGET_CLAUDE_24H_TOKENS`
  - Al iniciar (`app.start()`), si `budget_policies` no tiene fila para un proveedor y su variable de entorno está definida (>0), la inserta con `emergency_reserve_pct=20`, `warn_pct=60`, `alert_pct=75`, `contention_pct=80` (sin pisar cambios hechos desde `cpanel-roster`).
  - Endpoints mutables en `apiV2Router.ts` (protegidos por sesión + CSRF `Origin==Host` + `application/json`):
    - `PUT /api/v2/budget/policies` — Crea/actualiza límites `5h`/`24h` por proveedor (`gemini`/`claude`).
    - `PUT /api/v2/org/staff/:agentId/budget` — Actualiza `budget_share_pct` y/o `status` (`active`/`paused`) validando que la suma total de los 8 funcionarios sea `<= 80%`.
- [ ] **Integración `BudgetGuard` ↔ `ProviderRouter`:**
  - `ProviderRouter.invoke()` acepta `priority` (`P0`..`P3`, default `P2`) y `overrideBy` (`'human'`).
  - Antes de llamar a Gemini o Claude, consulta `BudgetGuard.check(agentId, provider, priority, overrideBy)`. Si deniega, lanza `BudgetDeniedError` (sin consumir tokens). Si permite, registra en `quota_usage_ledger` los campos reales `budget_source` (`base`/`flexible`/`emergency`) e `is_emergency_reserve`.
- [ ] **`Axelrod` (Nivel 2 — Contralor / Contador de Recursos IA):**
  - Conecta `onBudgetAlert` del `OrgCore`:
    - `WARNING_60` → solo registro en `budget_alerts_sent` (visible en `cpanel-roster`, **0 ruido en WhatsApp**).
    - `RISK_ALERT_75` → envía alerta formateada al WhatsApp War Room (`Jarvis` → Dirección) indicando proveedor, ventana, % usado, *burn-rate*, horas estimadas hasta el 80% y top 3 consumidores.
    - `CONTENTION_80` → notifica activación de Modo Contención y protección de la reserva `20%` al WhatsApp War Room.
  - Rutinas registradas en `RoutineScheduler`:
    - `hourly-budget-audit` (pre-check determinista `0 tokens`: evalúa `budget.snapshot()`, detecta anomalías o cruces `60/75/80%` y calcula proyección de agotamiento).
    - `daily-quota-report` (`08:15` UTC-3): calcula y persiste el corte diario de consumo por funcionario vs `7%` base, uso del `24%` flexible y estado de la reserva `20%` (consumido por el digest de `Jarvis`).
- [ ] **`Jarvis` (Nivel 1 — Gerente Operativo & Enlace con Dirección):**
  - Rutina `daily-executive-digest` (`08:30` UTC-3): consolida en ≤15 líneas (100% determinista; sin desperdiciar cuota innecesaria):
    1. Salud QoS (`Sentinel`: alertas activas down/degraded).
    2. Órdenes de trabajo (`work_orders`: abiertas, en progreso, bloqueadas, cerradas en las últimas 24h).
    3. Presupuesto `56/24/20` (`Axelrod`: % usado Gemini/Claude, top consumidor, estado Modo Contención/Reserva).
    4. Aprobaciones `Risk Gate` pendientes.
    Envía al WhatsApp War Room respetando `neutralize()` (No-Astra).
  - Rutina `pending-approvals-check` (cada 15 min, pre-check determinista `0 tokens`: solo actúa si hay `risk_approvals` pendientes próximas a vencer o `work_orders` `P0` abiertas sin reclamar >10 min).
  - Endpoints REST de `RiskGate` en `apiV2Router.ts`:
    - `GET /api/v2/risk-approvals?status=pending|all&limit=50`
    - `POST /api/v2/risk-approvals/:code/confirm` (soporta `{ overrideVeto?: boolean }` para casos `HIGH` con veto de `Cerverus`; notifica al War Room).
    - `POST /api/v2/risk-approvals/:code/cancel` (notifica al War Room).
- [ ] **`Sentinel` (Nivel 3 — Colaboración vía `work_orders`):**
  - Mantiene intactas sus reglas actuales de gracia (`2 min` VMs, `10 min` IRD) y filtro de push WhatsApp (`SENTINEL_NOTIFY_COMPONENTS=proxmox`, sin reminders).
  - Cuando un componente confirmado entra en `down` o `degraded` (post-gracia), `Sentinel` abre automáticamente una `work_order` dirigida a `tank` (`priority: 'P1'` si `down` en `proxmox`/nodo, `'P2'` en otros casos) **deduplicada** (si ya existe una `work_order` activa `open`/`in_progress`/`awaiting_risk_approval` para el mismo `tenant_position + component`, agrega un comentario de actualización en lugar de crear un duplicado).
  - Cuando ese componente vuelve a `ok`, `Sentinel` registra un comentario automático de recuperación en la `work_order` abierta.
- [ ] **Nuevas Vistas en `cpanel-roster` (`web/src/`):**
  - Navegación ampliada con 3 vistas v2 (manteniendo intactas las 4 vistas actuales):
    1. **`Organización` (`OrgView.tsx`):** Tarjetas agrupadas por nivel (N1 / N2 / N3) con los 8 funcionarios (`Cerverus` incluido), estado, skills, rutinas y control inline para ajustar `budget_share_pct` (validando suma `<= 80%`).
    2. **`Presupuesto 56/24/20` (`BudgetView.tsx`):** Visualización de los 3 tramos (`56%` base / `24%` flexible / `20%` reserva) por proveedor y ventana (`5h`/`24h`), tabla de consumo por funcionario vs su cuota base, badge de Modo Contención, alertas recientes de `Axelrod` y editor de `budget_policies`.
    3. **`Work Orders & Risk Gate` (`WorkOrdersView.tsx`):** Tabla filtrable de `work_orders`, panel de detalle con timeline de `work_order_events`, y panel de `risk_approvals` pendientes mostrando las 5 dimensiones de riesgo, dictamen de `Cerverus` (si existe) y botones **Confirmar / Cancelar**.

### 3.2. Fuera de Alcance (Out of Scope — YAGNI para Ola 2)
- Rutinas activas de `Atlas`, `Tank`, `Shikamaru` y `Cerverus` (entran en Ola 3).
- `Skipper` y despliegues controlados (entran en Ola 4).
- Ejecutar `npm run build` sobre `web/` en máquina local (prohibido por directiva del proyecto; solo `cd web && npx tsc --noEmit`).

---

## 4. Requerimientos Funcionales (Sintaxis EARS)

- **RF-01 (Gobierno de Cuota en Vivo):** Cuando `ProviderRouter.invoke()` ejecute una llamada con `budgetGuard` conectado, deberá validar el cupo antes de invocar al proveedor; si `BudgetGuard` deniega, deberá lanzar `BudgetDeniedError` sin llamar al SDK/CLI y registrar el rechazo. Si permite, deberá persistir `budget_source` e `is_emergency_reserve` en `quota_usage_ledger`.
- **RF-02 (Alertas Tempranas de `Axelrod`):** Cuando el consumo global alcance `60%`, `75%` o `80%`, `Axelrod` deberá respetar estrictamente la política de canales: `60%` solo en `xrosterdb`/`cpanel-roster`; `75%` y `80%` envían aviso deduplicado al WhatsApp War Room incluyendo *burn-rate* y top consumidores.
- **RF-03 (Digest Ejecutivo Diario de `Jarvis`):** Cuando `RoutineScheduler` dispare `daily-executive-digest` (`08:30` UTC-3), `Jarvis` deberá compilar el resumen de 24h (QoS, `work_orders`, presupuesto `56/24/20` y aprobaciones pendientes) y enviarlo al WhatsApp War Room en ≤15 líneas, con `0` menciones prohibidas (No-Astra).
- **RF-04 (Deduplicación de `work_orders` por `Sentinel`):** Cuando `Sentinel` confirme una anomalía post-gracia, deberá crear una `work_order` asignada a `tank` solo si no existe ya una orden activa para el mismo `(tenant_position, component)`; si ya existe, deberá adjuntar un evento `comment`. Al recuperarse el componente, deberá registrar evento de recuperación.
- **RF-05 (Gestión de Presupuesto y `RiskGate` vía API v2):** Cuando el operador invoque `PUT /api/v2/budget/policies`, `PUT /api/v2/org/staff/:agentId/budget` o `POST /api/v2/risk-approvals/:code/(confirm|cancel)`, el servidor deberá exigir sesión válida, `Content-Type: application/json` y verificación CSRF (`Origin == Host`), rechazando cualquier reparto de presupuesto cuya suma supere `80%` con `400 Bad Request`.
- **RF-06 (UI `cpanel-roster` v2 y Regla No-Astra):** Las vistas `OrgView`, `BudgetView` y `WorkOrdersView` deberán compilar sin errores con `cd web && npx tsc --noEmit`, manejar estados vacíos/carga/error limpiamente y contener `0` apariciones de términos prohibidos (verificado por `test/text.test.ts`).

---

## 5. Contratos de Datos y Endpoints Mutables v2

### 5.1. Nuevas Variables de Entorno (`.env.example` / `../.env.roster`)
```env
# --- Presupuesto IA 56/24/20 (BudgetGuard / Axelrod — Ola 2) ---
BUDGET_GEMINI_5H_TOKENS=2000000
BUDGET_GEMINI_24H_TOKENS=8000000
BUDGET_CLAUDE_5H_TOKENS=500000
BUDGET_CLAUDE_24H_TOKENS=2000000
```

### 5.2. Payloads REST Mutables v2
- **`PUT /api/v2/budget/policies`**
  ```json
  {
    "provider": "gemini",
    "window_5h_token_limit": 2000000,
    "window_24h_token_limit": 8000000,
    "emergency_reserve_pct": 20
  }
  ```
- **`PUT /api/v2/org/staff/:agentId/budget`**
  ```json
  {
    "budget_share_pct": 10,
    "status": "active"
  }
  ```
  *Validación:* `0 <= budget_share_pct <= 80` y `SUM(staff_profiles.budget_share_pct) <= (100 - emergency_reserve_pct)` (`80%`).
- **`POST /api/v2/risk-approvals/:code/confirm`**
  ```json
  {
    "overrideVeto": false
  }
  ```

---

## 6. Escenario de Pruebas y Verificación (Filtro Ruso L1/L2/L3)

### 6.1. Nivel 1 (L1) — Unitarias y Casos Borde
1. **ProviderRouter + BudgetGuard:** Llamada `P2` con consumo al `81%` → `BudgetDeniedError` (el adapter Gemini/Claude no se invoca); llamada `P0` al `85%` → se ejecuta y persiste `is_emergency_reserve = true`.
2. **Axelrod Canales:** Cruce `60%` → 0 mensajes a Evolution; cruce `75%` → 1 mensaje a Evolution con top consumidores y proyección; repetir tick al `76%` → 0 mensajes duplicados; cruce `80%` → 1 mensaje de Modo Contención.
3. **Jarvis Digest:** Genera resumen ≤15 líneas con métricas reales de `Sentinel`, `WorkOrderService`, `BudgetGuard` y `RiskGate`; tolera ausencia de `budget_policies` sin lanzar excepción.
4. **Sentinel → `work_orders`:** Caída confirmada crea `WO-XXXX` para `tank`; 2do tick en caída no crea segunda orden; recuperación agrega comentario en la orden abierta.
5. **API v2 Mutaciones & Seguridad:** `PUT /api/v2/org/staff/tank/budget` que lleve la suma a `81%` → `400`; mutación sin `Origin` coincidente → `403`; sin sesión → `401`; `POST /api/v2/risk-approvals/:code/confirm` con veto de `Cerverus` sin `overrideVeto: true` → `409`.
6. **Regla No-Astra:** `test/text.test.ts` pasa al 100% escaneando `src/`, `sql/`, `org/`, `test/` y `web/src/`.

### 6.2. Nivel 2 (L2) — Integración y Contratos
- [ ] `cd xRoster && npx tsc --noEmit` (0 errores).
- [ ] `cd xRoster/web && npx tsc --noEmit` (0 errores — **sin correr `npm run build` local**).
- [ ] `cd xRoster && npm test` (327 tests previos + toda la suite nueva de Ola 2 en verde).

### 6.3. Nivel 3 (L3) — Resiliencia
- Fallo de Evolution API al enviar alerta `RISK_ALERT_75` o digest de `Jarvis` no rompe el `RoutineScheduler` ni tumba `xRoster`; queda logueado en `routine_runs` con `status: 'error'`.

---

## 7. Plan de Tareas Atómicas para Claude Code (SDD Fase 5)

- [ ] **T-01 (`config.ts`, `.env.example`, `org/core.ts`):** Agregar variables `BUDGET_*_TOKENS` y sembrado idempotente de `budget_policies` al arrancar (sin pisar ediciones existentes). *Hecho cuando:* tests de seed + fail-closed pasan.
- [ ] **T-02 (`providers/providerRouter.ts`):** Integrar `BudgetGuard` opcional/inyectable en `ProviderRouter` registrando `budget_source` e `is_emergency_reserve` y lanzando `BudgetDeniedError` al denegar. *Hecho cuando:* tests L1 de bloqueo 80% y reserva P0 pasan.
- [ ] **T-03 (`agents/axelrod.ts`):** Implementar Contralor `Axelrod`: handler de `onBudgetAlert` (política 60/75/80% + proyección *burn-rate*) y rutinas `hourly-budget-audit` + `daily-quota-report` registradas en `RoutineScheduler`. *Hecho cuando:* tests L1 de canales y deduplicación pasan.
- [ ] **T-04 (`agents/jarvisRoutines.ts`):** Implementar rutinas de `Jarvis` N1 (`daily-executive-digest` ≤15 líneas y `pending-approvals-check`) registradas en `RoutineScheduler`. *Hecho cuando:* tests L1 de digest y pre-check `0 tokens` pasan.
- [ ] **T-05 (`agents/sentinel.ts`):** Integrar apertura deduplicada de `work_orders` hacia `tank` en fallos confirmados post-gracia y comentario automático al recuperar. *Hecho cuando:* tests L1 de dedup + recuperación pasan sin romper ningún test previo de Sentinel.
- [ ] **T-06 (`web/apiV2Router.ts`):** Agregar endpoints `PUT /api/v2/budget/policies`, `PUT /api/v2/org/staff/:agentId/budget`, `GET /api/v2/risk-approvals` y `POST /api/v2/risk-approvals/:code/(confirm|cancel)` con CSRF + validación estricta. *Hecho cuando:* tests L1 de validación, CSRF y `overrideVeto` pasan.
- [ ] **T-07 (`web/src/`):** Implementar vistas `OrgView.tsx`, `BudgetView.tsx` y `WorkOrdersView.tsx` + cliente `web/src/api.ts` y navegación en `App.tsx`, cumpliendo No-Astra. *Hecho cuando:* `cd web && npx tsc --noEmit` da 0 errores y `test/text.test.ts` pasa al 100%.
- [ ] **T-08 (Verificación & Memoria):** Ejecutar `npx tsc --noEmit`, `cd web && npx tsc --noEmit` y `npm test` (100% verde) y actualizar `xRoster/MEMORY.md` (≤150 líneas).

---

## 8. Criterios de Aceptación (Definition of Done - DoD)
- [ ] Implementación ejecutada por **Claude Code** bajo TDD estricto.
- [ ] `npx tsc --noEmit` (backend + `web/`), `npm test` 100% en verde (0 regresiones sobre los 327 tests previos).
- [ ] **NO** ejecutar `npm run build` del frontend en local.
- [ ] Regla No-Astra cumplida al 100% en `src/`, `sql/`, `org/`, `test/` y `web/src/`.
- [ ] `xRoster/MEMORY.md` y memoria técnica de `Planning-X` actualizadas.
