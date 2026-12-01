# Documento de Especificación Técnica: `xRoster v2` — Ola 3 (`Atlas`, `Tank`, `Shikamaru` y `Cerverus` CISO)

| Metadato | Detalle |
| :--- | :--- |
| **ID Requerimiento:** | `REQ-2026-016` |
| **RFC de Referencia:** | [`RFC-2026-004`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/RFC-2026-004_XROSTER_V2_ORGANIZACION_FUNCIONARIOS_DIGITALES.md) |
| **Manual de Referencia:** | [`MANUAL_HOJAS_DE_FUNCIONES_XROSTER_V2.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/MANUAL_HOJAS_DE_FUNCIONES_XROSTER_V2.md) |
| **Prerrequisitos:** | [`REQ-2026-014`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/REQ-2026-014_XROSTER_V2_OLA1_NUCLEO_ORGANIZACIONAL.md) (Ola 1 — OK) · [`REQ-2026-015`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/REQ-2026-015_XROSTER_V2_OLA2_JARVIS_AXELROD_SENTINEL_CPANEL.md) (Ola 2 — Backend OK, UI `T-07` pendiente de reset 5h) |
| **Sistema Destino:** | `xRoster` (`d:\Projects\DEV\xIPTV\xRoster` — `src/agents/*`, `src/tools/securityProbes.ts`, `src/app.ts`) |
| **Estado:** | `02_Aprobado` |
| **Fecha de Creación:** | 2026-11-30 |
| **Última Actualización:** | 2026-11-30 |
| **Autor(es):** | Lead Architect (`Planning-X`) |

---

## 1. Resumen Ejecutivo y Justificación de Negocio

Implementa la **Ola 3** de **`xRoster v2`**: activa el trabajo colaborativo completo de los **4 funcionarios clave de Operación, Infraestructura, Planificación y Seguridad**:
1. **`Atlas` (N2 — Jefe de Operaciones & PM):** Triaje periódico de `work_orders`, seguimiento de SLAs/`incident_tickets`, desbloqueo de tareas huérfanas y corte operativo para el digest de `Jarvis`.
2. **`Tank` (N3 — Infraestructura & Hardware):** Toma automática de `work_orders` abiertas por `Sentinel`/`Atlas`/`Cerverus`, diagnóstico `L0` seguro (SSH RO truncado + PostgreSQL RO), generación de propuestas con **Ficha de Riesgo** en `RiskGate` y chequeo preventivo diario.
3. **`Shikamaru` (N2 — Arquitecto Jefe & SDD):** Sincronización periódica de `Planning-X` (`git pull --ff-only`), atención de `work_orders` estructurales y análisis en ventanas de capacidad ociosa aprobadas por `Axelrod`.
4. **`Cerverus` (N2 — CISO / Oficial de Seguridad):** Vigilancia continua cada 15 min de eventos `L2` y fuerza bruta (`401`/`429`), auditoría diaria de superficie expuesta (TLS <15 días, `/internal/` 403, permisos `.env`, rol PG RO), reporte semanal de postura y **dictamen automático de seguridad (`PASS` / `PASS_WITH_NOTES` / `VETO_REQUIRES_HUMAN_OVERRIDE`) sobre toda solicitud `HIGH` (`L1+`) en el `RiskGate`**.

---

## 2. Filtro Doctrinal (Británico, Alemán y Ruso)

- **Filtro Británico (*Keep it Plain*):**
  - **Cero tablas nuevas** (reutiliza al 100% `work_orders`, `work_order_events`, `routine_runs`, `risk_approvals`, `agent_audit_log` y `system_flags`).
  - **Cero dependencias npm nuevas** (los probes de TLS/HTTP/FS de `Cerverus` usan módulos nativos `node:tls`, `node:fs`, `fetch`).
  - Todas las rutinas arrancan con **pre-check determinista (`0 tokens`)**; el LLM solo se invoca cuando existe trabajo real o síntesis necesaria y siempre pasando por `BudgetGuard`.
- **Filtro Alemán (*Gründlichkeit*):**
  - Alineación exacta con los IDs de rutinas y herramientas ya validados en `org/roles/{atlas,tank,shikamaru,cerverus}/ROLE.md`.
  - Todos los probes externos (`tls`, `http`, `envPerms`, `dbRole`, `ssh`, `git`) son interfaces inyectables para pruebas deterministas L1/L2 sin red ni PG real.
- **Filtro Ruso (*Nadezhnost*):**
  - `Cerverus` es estrictamente `L0` (auditoría, veto preventivo y apertura de `work_orders`; jamás modifica infraestructura, firewall ni BD).
  - Deduplicación estricta en creación de `work_orders` por `Cerverus` y `Tank` (evita tormentas de tickets).
  - Límite duro `max_hops = 4` y aislamiento de errores: si falla un probe o una rutina, queda trazado en `routine_runs` (`status: 'error'`) sin afectar al resto de funcionarios.

---

## 3. Alcance y Límites del Requerimiento

### 3.1. En Alcance (In Scope — Ola 3)
- [ ] **`Atlas` (`src/agents/atlas.ts`):**
  - Rutina `work-orders-triage` (`every: 30m`, `P2`):
    - Pre-check `0 tokens`: detecta `work_orders` en `open` sin reclamar o estancadas (`updated_at` > 2h) o en `blocked`.
    - Comenta alertas de estancamiento, reasigna si corresponde según `ROLE.md` o eleva resumen de bloqueo a `jarvis` (sin ruido en WhatsApp; queda en `work_order_events` y `cpanel-roster`).
  - Rutina `sla-and-backlog-audit` (`at: ["08:00", "18:00"]`, `P3`):
    - Pre-check `0 tokens`: verifica existencia de `work_orders` activas o tickets abiertos (`incident_tickets` RO si disponible, degradando limpio si no existe).
    - Persiste corte operativo en `system_flags['atlas_last_audit']` (consumido por el digest `08:30` de `Jarvis`).
- [ ] **`Tank` Colaborativo (`src/agents/tankRoutines.ts`):**
  - Rutina `work-order-pickup` (`every: 10m`, `P2`):
    - Pre-check `0 tokens`: `workOrders.list({ assignedTo: 'tank', status: 'open' }).length > 0`.
    - Reclama atómicamente (`claimNext('tank')`) la orden de mayor prioridad (`P0`..`P3`).
    - Ejecuta diagnóstico `L0` reutilizando `TankAgent` / `ssh` RO truncado (≤4000 chars) + `tenantsRepo` RO y registra el diagnóstico en `work_order_events`.
    - Si el diagnóstico sugiere una acción correctiva `MEDIUM`/`HIGH` (ej. reinicio de unidad systemd whitelisted), solicita aprobación formal en `RiskGate` con ficha de 5 dimensiones + plan de rollback, pasa la `work_order` a `awaiting_risk_approval` y notifica al Humano vía `Jarvis`.
    - Si detecta falla estructural repetitiva (≥3 incidentes similares en 7 días), crea/deriva una `work_order` de análisis a `shikamaru` (respetando `max_hops`).
  - Rutina `preventive-headend-check` (`at: "07:00"`, `P3`):
    - Pre-check `0 tokens`: evalúa telemetría/estado disponible de nodos (disco >85%, memoria >90% o degradación sostenida); solo abre/comenta si hay umbral superado.
- [ ] **`Shikamaru` Autónomo (`src/agents/shikamaruRoutines.ts`):**
  - Rutina `planning-sync-check` (`every: 6h`, `P3`):
    - Pre-check `0 tokens`: verifica si `Planning-X` tiene cambios nuevos (`git pull --ff-only`) o si hay `work_orders` abiertas asignadas a `shikamaru`.
    - Reclama `work_orders` asignadas, analiza causa raíz bajo las 3 doctrinas y registra propuesta en `work_order_events`. Cualquier publicación en rama `draft/shikamaru-*` pasa por `RiskGate` (`MEDIUM`); `main` permanece prohibido (`L2`).
  - Rutina `headroom-architecture-review` (`trigger: on_demand`, `P3`):
    - Solo ejecuta si `BudgetGuard.snapshot()` confirma margen ocioso seguro (`globalUsage < 40%` en `claude`) y existen `work_orders` `P2/P3` asignadas a `shikamaru`.
- [ ] **`Cerverus` CISO (`src/agents/cerverus.ts` + `src/tools/securityProbes.ts`):**
  - **Contador de fallos auth (`WebAuth` hook):** expone conteo ligero en memoria/audit de eventos `401`/`429` en los últimos 15 min para que `Cerverus` los audite en `0 tokens`.
  - **Rutina `auth-and-l2-sentinel` (`every: 15m`, `P1`):**
    - Pre-check `0 tokens`: inspecciona `agent_audit_log` (últimos 15 min) por intentos bloqueados `L2` / rechazos RBAC y picos de `401`/`429` (umbral configurable, default ≥10 `401` o ≥3 `429` o ≥1 evento `L2`).
    - Abre `work_order` deduplicada (`P1` → `tank` o `atlas`).
    - Si detecta evento **`P0` de seguridad** (violación `L2` o fuerza bruta sostenida ≥20 fallos), escala de inmediato al WhatsApp War Room vía `whatsapp.escalate_p0_security`.
  - **Rutina `tls-and-exposure-audit` (`at: "07:30"`, `P2`):**
    - Pre-check `0 tokens` usando `SecurityProbes` inyectables:
      1. Certificado TLS de `CERVERUS_TLS_HOST` (default `roster.xisrv.xyz:8443` si configurado) con días restantes `< 15`.
      2. Chequeo HTTP a `/internal/whatsapp/webhook` externo (si configurado) verificando respuesta `403`.
      3. Permisos de archivo `.env` (`mode & 0o077 !== 0` en POSIX; omitido limpiamente en Windows).
      4. Verificación read-only de `PG_XSERVER_RO_URL` (comprobar que no tiene privilegios de escritura sobre `public.tenants`).
    - Abre `work_order` deduplicada por hallazgo hacia `tank` y guarda resumen en `system_flags['cerverus_last_audit']`.
  - **Rutina `weekly-security-posture` (`at: "08:00"`, `days: [mon]`, `P3`):**
    - Consolida métricas de seguridad de 7 días en `system_flags['cerverus_weekly_posture']` (eventos `L2`, `401`/`429`, estado TLS, dictámenes `RiskGate`).
  - **Dictamen Automático en `RiskGate` (`HIGH` / `L1+`):**
    - Hook conectado a `RiskGate`: cuando se crea una solicitud `risk_level === 'HIGH'`, `Cerverus` evalúa determinísticamente el `action_payload` y `risk_analysis`:
      - Si detecta patrones de secreto/credencial en payload, ausencia de `rollback_plan`, o herramientas fuera de norma → adjunta `VETO_REQUIRES_HUMAN_OVERRIDE` con lista de `findings`.
      - Si detecta advertencias menores → `PASS_WITH_NOTES`.
      - Si todo está limpio → `PASS`.
- [ ] **Enriquecimiento del Digest de `Jarvis` (`src/agents/jarvisRoutines.ts`):**
  - Incorpora al resumen ejecutivo de las `08:30` (manteniendo el tope de ≤15 líneas) el estado resumido de `atlas_last_audit` y `cerverus_last_audit`.

### 3.2. Fuera de Alcance (Out of Scope — YAGNI para Ola 3)
- `Skipper` (despliegues controlados y rollbacks — queda para **Ola 4**).
- Cambios en `xBackend`, `xManager`, `xWorker` o `web/` (las vistas de `cpanel-roster` v2 se completan en `REQ-2026-015` `T-07`).

---

## 4. Requerimientos Funcionales (Sintaxis EARS)

- **RF-01 (Triaje y Corte Operativo de `Atlas`):** Cuando `work-orders-triage` detecte órdenes abiertas/estancadas (>2h) o bloqueadas, `Atlas` deberá registrar seguimiento en `work_order_events` y actualizar `system_flags['atlas_last_audit']` en los cortes de `08:00` y `18:00`, sin enviar ruido a WhatsApp.
- **RF-02 (Diagnóstico `L0` y Propuesta `RiskGate` de `Tank`):** Cuando `work-order-pickup` reclame una `work_order` asignada a `tank`, `Tank` deberá ejecutar diagnóstico `L0` (salidas truncadas ≤4000 chars) y, si se requiere acción modificadora, crear una solicitud en `RiskGate` pasando la orden a `awaiting_risk_approval` sin ejecutar cambios directos.
- **RF-03 (Planificación en Capacidad Ociosa de `Shikamaru`):** Cuando `planning-sync-check` o `headroom-architecture-review` se disparen, `Shikamaru` deberá verificar `BudgetGuard` (en `headroom-architecture-review` exigir consumo global `<40%`), analizar `work_orders` asignadas y nunca realizar push a `main`.
- **RF-04 (Vigilancia `L2`/Auth y Escalamiento `P0` de `Cerverus`):** Cuando `auth-and-l2-sentinel` detecte un intento `L2` bloqueado o un pico de `401`/`429` sobre umbral, `Cerverus` deberá abrir una `work_order` deduplicada y, si es `P0`, enviar alerta inmediata al WhatsApp War Room respetando No-Astra.
- **RF-05 (Auditoría de Superficie Expuesta de `Cerverus`):** Cuando `tls-and-exposure-audit` detecte TLS con `<15` días de vigencia, `/internal/` respondiendo distinto de `403`, permisos inseguros de `.env` o privilegios excesivos en BD RO, deberá abrir una `work_order` deduplicada hacia `tank` y persistir el estado en `system_flags['cerverus_last_audit']`.
- **RF-06 (Dictamen Automático CISO en `HIGH`):** Cuando `RiskGate` registre una solicitud `risk_level === 'HIGH'`, `Cerverus` deberá adjuntar automáticamente su `security_review` (`PASS` / `PASS_WITH_NOTES` / `VETO_REQUIRES_HUMAN_OVERRIDE`) con hallazgos explícitos; si emite veto, `RiskGate` exigirá `overrideVeto: true` del Humano para confirmar.
- **RF-07 (Aislamiento y `0 tokens` en Reposo):** Ninguna rutina de `Atlas`, `Tank`, `Shikamaru` o `Cerverus` deberá invocar al LLM cuando su pre-check determinista devuelva `hasWork: false`.

---

## 5. Contratos de Configuración Adicional (`.env.example` / `config.ts`)

```env
# --- Cerverus CISO (Auditoría de superficie — Ola 3, opcionales) ---
CERVERUS_TLS_HOST=
CERVERUS_TLS_MIN_DAYS=15
CERVERUS_INTERNAL_CHECK_URL=
CERVERUS_AUTH_FAIL_THRESHOLD=10
CERVERUS_AUTH_P0_THRESHOLD=20
```
*Nota:* Si `CERVERUS_TLS_HOST` o `CERVERUS_INTERNAL_CHECK_URL` están vacíos, esos probes específicos se omiten limpiamente sin error.

---

## 6. Escenario de Pruebas y Verificación (Filtro Ruso L1/L2/L3)

### 6.1. Nivel 1 (L1) — Unitarias y Casos Borde
1. **`Atlas`:** `0` órdenes estancadas → `skipped_no_work` (`0 tokens`); orden `open` >3h → comentario de seguimiento; orden `blocked` → reflejada en `atlas_last_audit`.
2. **`Tank`:** Sin órdenes abiertas → `0 tokens`; orden de `Sentinel` reclamada atómicamente → diagnóstico `L0` registrado + solicitud `RiskGate` creada y orden en `awaiting_risk_approval`; salida SSH >4000 chars truncada.
3. **`Shikamaru`:** `headroom-architecture-review` con consumo al `55%` → omitida (`0 tokens`); con consumo al `25%` y orden pendiente → ejecutada; nunca hace push a `main`.
4. **`Cerverus` Auth/L2:** 0 anomalías → `0 tokens`; 1 evento `L2` → abre `work_order` deduplicada + escalamiento `P0` a War Room; 2do tick con el mismo evento no duplica `work_order`.
5. **`Cerverus` TLS/Exposición:** Certificado con 10 días restantes → abre `work_order` a `tank`; `/internal/` respondiendo `200` (en lugar de `403`) → hallazgo crítico + `work_order`; `.env` con `0644` en POSIX → hallazgo + `work_order`.
6. **`Cerverus` Dictamen `RiskGate` (`HIGH`):** Solicitud `HIGH` sin `rollback_plan` o con patrón de token/password en payload → `VETO_REQUIRES_HUMAN_OVERRIDE` (confirmar sin `overrideVeto: true` falla con error de veto); solicitud `HIGH` limpia con rollback → `PASS`.
7. **Regla No-Astra:** `test/text.test.ts` pasa al 100% escaneando todos los archivos nuevos.

### 6.2. Nivel 2 (L2) — Integración y Contratos
- [ ] `cd xRoster && npx tsc --noEmit` (0 errores).
- [ ] `cd xRoster && npm test` (suite previa + toda la suite nueva de Ola 3 100% pass).
- [ ] **Flujo E2E Colaborativo (en memoria):** `Sentinel` detecta caída → abre `WO` a `Tank` → `Tank` reclama, diagnostica `L0` y crea `RiskGate` `HIGH` → `Cerverus` adjunta dictamen `PASS` → Humano confirma → `Atlas` registra auditoría → `Jarvis` incluye todo en el digest diario.

### 6.3. Nivel 3 (L3) — Resiliencia
- Timeout en probe TLS/HTTP de `Cerverus` o error SSH en `Tank` no tumban el `RoutineScheduler`; registran `status: 'error'` en `routine_runs` y continúan en el siguiente tick.

---

## 7. Plan de Tareas Atómicas para Claude Code (SDD Fase 5)

- [ ] **T-01 (`src/tools/securityProbes.ts` + `config.ts` + `.env.example`):** Implementar probes nativos inyectables (TLS, `/internal/` 403, permisos `.env`, verificación RO de BD) y variables `CERVERUS_*`. *Hecho cuando:* tests L1 de cada probe (OK, falla, timeout) pasan al 100%.
- [ ] **T-02 (`src/agents/cerverus.ts` + hook `WebAuth` + hook `RiskGate`):** Implementar `Cerverus` CISO (`auth-and-l2-sentinel`, `tls-and-exposure-audit`, `weekly-security-posture`, dictamen automático `HIGH` y escalamiento `P0`). *Hecho cuando:* tests L1/L3 de `Cerverus` y veto en `RiskGate` pasan al 100%.
- [ ] **T-03 (`src/agents/atlas.ts`):** Implementar `Atlas` N2 (`work-orders-triage` y `sla-and-backlog-audit` + snapshot `atlas_last_audit`). *Hecho cuando:* tests L1 de triaje, estancamiento y corte pasan al 100%.
- [ ] **T-04 (`src/agents/tankRoutines.ts`):** Implementar rutinas colaborativas de `Tank` N3 (`work-order-pickup` con diagnóstico `L0` + propuesta `RiskGate` y `preventive-headend-check`). *Hecho cuando:* tests L1 de pickup, truncado y escalamiento a `RiskGate`/`Shikamaru` pasan al 100%.
- [ ] **T-05 (`src/agents/shikamaruRoutines.ts`):** Implementar rutinas de `Shikamaru` N2 (`planning-sync-check` y `headroom-architecture-review` condicionado a headroom <40%). *Hecho cuando:* tests L1 de headroom y sync pasan al 100%.
- [ ] **T-06 (`src/app.ts` + `src/agents/jarvisRoutines.ts`):** Conectar las rutinas de los 4 funcionarios al `RoutineScheduler`, conectar `Cerverus` al `RiskGate`, sumar líneas de `Atlas` y `Cerverus` al digest diario de `Jarvis` y agregar el test E2E colaborativo completo (`Sentinel` → `Tank` → `Cerverus` → `RiskGate` → `Atlas` → `Jarvis`). *Hecho cuando:* `npx tsc --noEmit` da 0 errores y `npm test` pasa 100%.
- [ ] **T-07 (Memoria):** Actualizar `xRoster/MEMORY.md` (≤150 líneas) con Ola 3 completada.

---

## 8. Criterios de Aceptación (Definition of Done - DoD)
- [ ] Implementación ejecutada por **Claude Code** bajo TDD estricto (una vez completada Ola 2 `T-07`/`T-08`).
- [ ] `npx tsc --noEmit` y `npm test` 100% en verde (0 regresiones), incluyendo flujo E2E colaborativo.
- [ ] Regla No-Astra cumplida al 100%.
- [ ] `xRoster/MEMORY.md` y memoria técnica de `Planning-X` actualizadas.
