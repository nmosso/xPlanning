# Nota de Memoria Técnica: `xRoster v2` — Organización de Funcionarios Digitales

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto:** | `xRoster` (`Cross_System`) |
| **Componente:** | `Core v2 / Org / BudgetGuard / RiskGate / WorkOrders / 8 Funcionarios / cpanel-roster v2 / Semaphore` |
| **Funcionalidad:** | Organización de 8 Funcionarios Digitales (`ROLE.md` + `SKILL.md` + RBAC), `Cerverus` (CISO), Presupuesto `56/24/20` y `Skipper` + Semaphore UI |
| **Fecha:** | 2026-11-30 |
| **Autor/Agente:** | Lead Architect (`Planning-X`) + Claude Code |
| **Estado:** | **4 Olas Implementadas y Verificadas** (`npx tsc --noEmit` root + `web/` = 0 err; `npm test` **553/553 pass**) |

---

## 1. Decisiones Arquitectónicas Vigentes (`RFC-2026-004`)
- **8 Funcionarios Digitales en 4 Niveles:**
  - **N0:** Dirección General (Humano — estrategia, Gate de Riesgo, reserva 20%).
  - **N1:** `Jarvis` (Gerente Operativo & Enlace único con Dirección; digest diario `08:30` ≤15 líneas).
  - **N2:** `Atlas` (Operaciones/PM), `Axelrod` (Contralor/Contador IA), `Shikamaru` (Arquitecto SDD en headroom <40%), **`Cerverus`** (CISO — auditoría `L0`, dictamen/veto automático en `HIGH` y escalamiento `P0`).
  - **N3:** `Sentinel` (QoS 24/7 + `work_orders` deduplicadas), `Tank` (Infra/Hardware + `RiskGate`), `Skipper` (Releases vía Semaphore UI Proyecto `1`, templates `9..15`, `SKIPPER_DRY_RUN=true`).
- **Skills Híbridas (`R3: A`):** `org/org_chart.yaml`, 8 `ROLE.md` y 23 `SKILL.md` versionados en Git + `ToolRegistry` (48 tools con RBAC duro en TS; cero deps npm nuevas).
- **Colaboración Inter-Agentes:** `work_orders` (`FOR UPDATE SKIP LOCKED`), `work_order_events`, `max_hops = 4`, pre-checks deterministas (`0 tokens` en reposo).
- **Presupuesto `56% / 24% / 20%` (`Axelrod`):** `7%` inicial × 8 (`56%`) + `24%` fondo flexible operativo + **`20%` reserva intangible** (`P0`/humano). Alertas deduplicadas: `60%` panel, `75%` y `80%` (Modo Contención) a WhatsApp War Room.
- **UI `cpanel-roster` v2 (`web/src/`):** 3 vistas nuevas (`OrgView`, `BudgetView`, `WorkOrdersView`) sobre `/api/v2/*` con sesión `HttpOnly` fail-closed + CSRF `Origin==Host`.

---

## 2. Documentos Aprobados e Implementados
- **RFC:** [`RFC-2026-004`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/RFC-2026-004_XROSTER_V2_ORGANIZACION_FUNCIONARIOS_DIGITALES.md)
- **Manual Maestro:** [`MANUAL_HOJAS_DE_FUNCIONES_XROSTER_V2.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/MANUAL_HOJAS_DE_FUNCIONES_XROSTER_V2.md)
- **Ola 1:** [`REQ-2026-014`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/REQ-2026-014_XROSTER_V2_OLA1_NUCLEO_ORGANIZACIONAL.md) (Núcleo v2 + `sql/002_org_v2_core.sql` + `org/` + `/api/v2/*` lectura)
- **Ola 2:** [`REQ-2026-015`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/REQ-2026-015_XROSTER_V2_OLA2_JARVIS_AXELROD_SENTINEL_CPANEL.md) (`Jarvis`, `Axelrod`, `Sentinel` colaborativo, `/api/v2/*` mutaciones + 3 vistas `cpanel-roster`)
- **Ola 3:** [`REQ-2026-016`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/REQ-2026-016_XROSTER_V2_OLA3_ATLAS_TANK_SHIKAMARU_CERVERUS.md) (`Atlas`, `Tank`, `Shikamaru`, `Cerverus` CISO + E2E colaborativo)
- **Ola 4:** [`REQ-2026-017`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/REQ-2026-017_XROSTER_V2_OLA4_SKIPPER_RELEASES_Y_ROLLBACKS.md) (`Skipper` + Semaphore UI `100.64.0.14:3000`, Proyecto `1`, templates `9..15`)

---

## 3. Verificación Final y Pendientes de Despliegue (2026-11-30)
- **Compilación & Tests:** `npx tsc --noEmit` (raíz + `web/`) = **0 errores**; `npm test` = **553/553 pass, 0 fail** (No-Astra `0` apariciones en `src/`, `sql/`, `org/`, `test/` y `web/src/`).
- **Pendiente para puesta en producción (en servidor):**
  1. Configurar en `../.env.roster`: `BUDGET_GEMINI_*`, `BUDGET_CLAUDE_*`, `CERVERUS_TLS_HOST`, `CERVERUS_INTERNAL_CHECK_URL`, `SEMAPHORE_API_TOKEN` (usuario dedicado `skipper`) y probar con `SKIPPER_DRY_RUN=true` antes de activar `false`.
  2. Subir `proxy_read_timeout` en Nginx (`deploy/nginx-roster.xisrv.xyz.conf`) si se confirman deploys largos vía `cpanel-roster`.
  3. Ejecutar `npm run test:sql` contra PostgreSQL efímero, `docker build` y commit en `xRoster`.
