# Documento de Especificación Técnica: `xRoster v2` — Ola 4 (`Skipper` + Semaphore UI: Releases Controlados, Migraciones y Rollbacks `L1+`)

| Metadato | Detalle |
| :--- | :--- |
| **ID Requerimiento:** | `REQ-2026-017` |
| **RFC de Referencia:** | [`RFC-2026-004`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/RFC-2026-004_XROSTER_V2_ORGANIZACION_FUNCIONARIOS_DIGITALES.md) |
| **Manual de Referencia:** | [`MANUAL_HOJAS_DE_FUNCIONES_XROSTER_V2.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/MANUAL_HOJAS_DE_FUNCIONES_XROSTER_V2.md) |
| **Prerrequisitos:** | [`REQ-2026-014`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/REQ-2026-014_XROSTER_V2_OLA1_NUCLEO_ORGANIZACIONAL.md) (Ola 1) · [`REQ-2026-015`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/REQ-2026-015_XROSTER_V2_OLA2_JARVIS_AXELROD_SENTINEL_CPANEL.md) (Ola 2) · [`REQ-2026-016`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/REQ-2026-016_XROSTER_V2_OLA3_ATLAS_TANK_SHIKAMARU_CERVERUS.md) (Ola 3) |
| **Sistema Destino:** | `xRoster` (`d:\Projects\DEV\xIPTV\xRoster` — `src/tools/semaphoreClient.ts`, `src/tools/deployTools.ts`, `src/agents/skipper.ts`, `src/app.ts`) |
| **Estado:** | `02_Aprobado` |
| **Fecha de Creación:** | 2026-11-30 |
| **Última Actualización:** | 2026-11-30 |
| **Autor(es):** | Lead Architect (`Planning-X`) |

---

## 1. Resumen Ejecutivo y Justificación de Negocio

Implementa la **Ola 4** (cierre del roadmap de 4 olas de `RFC-2026-004`): incorpora a **`Skipper` (Nivel 3 — Especialista de Releases & Despliegues)** integrado directamente con la instancia operativa de **Semaphore UI (`http://100.64.0.14:3000`)**, completando la organización de los **8 Funcionarios Digitales** en producción.

En lugar de reinventar ejecutores SSH o exponer llaves de despliegue en `xRoster`, `Skipper` orquesta los **templates Ansible ya validados en Semaphore** bajo un flujo determinista en 4 etapas:
1. **Preflight (`L0`):** Valida `project_id = 1` y `template_id` contra la whitelist cerrada, consulta en Semaphore que el template exista y no haya una tarea en curso (`running`/`waiting`) para el mismo template, y verifica presencia de `rollback_plan` y ausencia de SQL destructivo en argumentos/archivos declarados.
2. **Doble Control (`Cerverus` + `RiskGate` `HIGH` / `L1+`):** Toda ejecución (`POST /api/project/1/tasks`) exige dictamen automático de seguridad de **`Cerverus`** (con énfasis especial en `Proxmox Iptables` `[12]` y flota completa `[10, 11]`) y aprobación explícita del Humano.
3. **Ejecución en Semaphore + Polling + Smoke Test:** Dispara la tarea en Semaphore (o simula si `SKIPPER_DRY_RUN=true`), hace polling acotado hasta estado final (`success` / `error` / `stopped`), captura salida truncada (`≤4000 chars`) y ejecuta *smoke test* HTTP si aplica.
4. **Contingencia Automática:** Si la tarea en Semaphore o el *smoke test* falla, alerta **`P0`** al WhatsApp War Room vía `Jarvis`, registra la evidencia truncada y crea automáticamente una solicitud `HIGH` (`L1+`) de rollback si hay `rollback_template_id` / `previous_ref` configurado.

---

## 2. Filtro Doctrinal (Británico, Alemán y Ruso)

- **Filtro Británico (*Keep it Plain*):**
  - Reutiliza **Semaphore UI** ya operativo vía `fetch` nativo de Node 22 (**cero tablas nuevas**, **cero dependencias npm nuevas**, cero llaves SSH de deploy en `xRoster`).
  - Proyecto `[2] DEMO` queda excluido por configuración; solo opera sobre Proyecto `[1] Test DB 01`.
- **Filtro Alemán (*Gründlichkeit*):**
  - Contrato tipado `SemaphoreClient` inyectable (`fetch` mockeable) para tests deterministas L1/L2/L3 sin tocar Semaphore real.
  - Whitelist estricta de los 7 templates aprobados del Proyecto `1`: `9, 10, 11, 12, 13, 14, 15`.
- **Filtro Ruso (*Nadezhnost*):**
  - **Fail-safe por defecto:** `SKIPPER_DRY_RUN=true` hasta habilitar explícitamente `SKIPPER_DRY_RUN=false`.
  - **Bloqueo duro `L2` en código:** `SemaphoreClient` **jamás** expone ni permite métodos `POST/PUT/DELETE` sobre `/templates`, `/inventory`, `/keys`, `/repositories`, `/users` ni `/projects`; solo lectura `GET` + disparo controlado `POST /api/project/:id/tasks` sobre `template_id` en whitelist.
  - **Secretos fuera de Git:** `SEMAPHORE_API_TOKEN` vive exclusivamente en `../.env.roster` (recomendado usar usuario dedicado `skipper` con permisos solo sobre Proyecto `1`), jamás en código ni logs.

---

## 3. Inventario Aprobado de Templates en Semaphore (Proyecto `1` — `Test DB 01`)

| Template ID | Nombre en Semaphore | Playbook | Nivel de Riesgo |
| :---: | :--- | :--- | :---: |
| **`9`** | `1: xClientSQL Limited` | `_Functions/Migrations/deploy_xclient_sql.yml` | `HIGH` (`L1+`) |
| **`10`** | `A: xManager All Servers` | `tools/deploy_xmanager.yml` | `HIGH` (`L1+` · Flota completa) |
| **`11`** | `A: xClientSQL All Servers` | `_Functions/Migrations/deploy_xclient_sql.yml` | `HIGH` (`L1+` · Flota completa) |
| **`12`** | `Proxmox Iptables` | `configs/proxmox/deploy_iptables.yml` | `HIGH` (`L1+` · Red/Seguridad `Cerverus`) |
| **`13`** | `1: xManager Limited` | `tools/deploy_xmanager.yml` | `HIGH` (`L1+`) |
| **`14`** | `1: xServerSQL` | `_Functions/Migrations/deploy_xserver_sql.yml` | `HIGH` (`L1+`) |
| **`15`** | `9: :Loon xClientSQL Limited` | `_Functions/Migrations/deploy_xclient_sql.yml` | `HIGH` (`L1+`) |

*Nota:* Todo build/deploy de `cpanel-admin` / `cpanel-client` y cualquier template fuera de `9,10,11,12,13,14,15` o del Proyecto `1` (incluyendo Proyecto `2` DEMO) queda **rechazado automáticamente**.

---

## 4. Alcance y Límites del Requerimiento

### 4.1. En Alcance (In Scope — Ola 4)
- [ ] **Cliente Semaphore REST (`src/tools/semaphoreClient.ts`):**
  - Autenticación por `Authorization: Bearer <SEMAPHORE_API_TOKEN>` (con soporte opcional a fallback `SEMAPHORE_USER`/`SEMAPHORE_PASSWORD` vía `POST /api/auth/login` si no hay token).
  - **Métodos `L0` (solo lectura):**
    - `ping()` → `GET /api/ping`
    - `listTemplates(projectId)` → `GET /api/project/:id/templates`
    - `getTemplate(projectId, templateId)` → `GET /api/project/:id/templates/:templateId`
    - `listTasks(projectId, limit)` → `GET /api/project/:id/tasks/last`
    - `getTask(projectId, taskId)` → `GET /api/project/:id/tasks/:taskId`
    - `getTaskOutput(projectId, taskId)` → `GET /api/project/:id/tasks/:taskId/output` (sanitizado y truncado a `≤4000 chars`, aplicando `neutralize()`).
  - **Método `HIGH` (`L1+`, con guardrail de whitelist):**
    - `runTask(projectId, templateId, { message, git_branch?, limit?, debug? })` → valida `projectId === allowedProjectId` y `allowedTemplates.includes(templateId)` **antes** de hacer `POST /api/project/:id/tasks`; rechaza con `SemaphoreForbiddenTemplateError` si está fuera de lista.
  - **Prohibición `L2`:** Ningún método para crear/editar/eliminar templates, inventarios, llaves, repositorios ni usuarios.
- [ ] **Herramientas de Preflight y Smoke Test (`src/tools/deployTools.ts`):**
  - `runPreflight(payload)`: valida `template_id` en whitelist (`9,10,11,12,13,14,15`), `project_id === 1`, verifica en Semaphore (`L0`) que el template existe y que no hay otra tarea `running`/`waiting` para ese template, exige `rollback_plan` explícito y escanea `sql_preview`/`arguments` bloqueando `DROP TABLE/SCHEMA/DATABASE`, `TRUNCATE` o `DELETE` sin `WHERE`.
  - `pollTaskUntilDone(projectId, taskId, { pollIntervalMs, timeoutMs })`: espera estado terminal (`success`, `error`, `stopped`) dentro del timeout y adjunta salida truncada.
  - `runSmokeTest(url, timeoutMs)`: `GET <healthUrl>` validando `HTTP 200` (si la orden especifica `smoke_test_url`).
- [ ] **Agente `Skipper` (`src/agents/skipper.ts`):**
  - Rutina `release-queue-check` (`every: 30m`, `P2`) registrada en `RoutineScheduler`:
    - Pre-check determinista (`0 tokens`): `workOrders.list({ assignedTo: 'skipper', status: 'open' }).length > 0`.
    - Reclama atómicamente (`claimNext('skipper')`), ejecuta `runPreflight`.
    - Si preflight falla → marca orden `blocked`, comenta evidencia en `work_order_events` (visible para `Atlas`, 0 ruido WhatsApp).
    - Si preflight pasa → crea solicitud **`HIGH` (`L1+`)** en `RiskGate` (`toolId: 'deploy.execute'`, `risk_analysis` de 5 dimensiones con `template_id`, `template_name`, `playbook`, `rollback_plan` y `dryRun`), dispara dictamen automático de **`Cerverus`**, pasa orden a `awaiting_risk_approval` y notifica al Humano vía `Jarvis`.
  - Handler post-aprobación (`deploy.execute`):
    - En `SKIPPER_DRY_RUN !== 'false'`: simula ejecución sin invocar `POST /tasks`, registra evidencia y cierra `done` con `dryRun: true`.
    - En modo real (`SKIPPER_DRY_RUN=false`): dispara `semaphore.runTask(...)`, espera con `pollTaskUntilDone`, captura output truncado y corre `smoke_test` (si está definido).
    - **Éxito:** cierra `work_order` como `done` y guarda resumen en `system_flags['skipper_last_release']`.
    - **Fallo (Semaphore `error`/`stopped`/timeout o `smoke_test` fail):** marca `work_order` como `blocked`, alerta **`P0`** al WhatsApp War Room vía `Jarvis` con extracto de error truncado, y si la orden incluye `rollback_template_id`, crea automáticamente solicitud `HIGH` (`L1+`) de `deploy.rollback`.
- [ ] **Integración en `app.ts` y Digest de `Jarvis`:**
  - Registra `release-queue-check` en `RoutineScheduler` y handlers `deploy.execute` / `deploy.rollback` en `RiskGate`.
  - Si existió un release en las últimas 24h (`skipper_last_release`), `Jarvis` lo incluye en una línea breve del digest diario (`08:30`, respetando ≤15 líneas).

### 4.2. Fuera de Alcance (Out of Scope — YAGNI)
- Ejecutar tareas en Proyecto `2` (`DEMO`) o crear/modificar templates en Semaphore.
- Builds locales o remotos de `cpanel-admin` / `cpanel-client`.

---

## 5. Variables de Entorno Adicionales (`.env.example` / `../.env.roster`)

```env
# --- Skipper + Semaphore UI (Ola 4) ---
SEMAPHORE_URL=http://100.64.0.14:3000
SEMAPHORE_API_TOKEN=
SEMAPHORE_PROJECT_ID=1
SEMAPHORE_ALLOWED_TEMPLATES=9,10,11,12,13,14,15
SKIPPER_DRY_RUN=true
SKIPPER_TASK_TIMEOUT_MS=300000
SKIPPER_SMOKE_TIMEOUT_MS=8000
```
*(El token real se configura únicamente en `../.env.roster` en el servidor, nunca en `.env.example` ni en Git).*

---

## 6. Requerimientos Funcionales (Sintaxis EARS)

- **RF-01 (Whitelist Cerrada de Proyecto y Templates):** Cuando `Skipper` reciba una `work_order` con `project_id !== SEMAPHORE_PROJECT_ID` o `template_id` fuera de `SEMAPHORE_ALLOWED_TEMPLATES` (`9,10,11,12,13,14,15`), `preflight` y `SemaphoreClient.runTask` deberán rechazarla bloqueando la orden sin invocar `POST /api/project/:id/tasks`.
- **RF-02 (Anti-Concurrencia de Template y Anti-SQL Destructivo):** Cuando Semaphore reporte una tarea `running`/`waiting` sobre el mismo `template_id` o el payload incluya SQL destructivo (`DROP TABLE/SCHEMA/DATABASE`, `TRUNCATE`, `DELETE` sin `WHERE`), `preflight` deberá marcar la orden `blocked`.
- **RF-03 (Doble Control `Cerverus` + Humano `L1+`):** Cuando `preflight` pase, `Skipper` deberá crear solicitud `HIGH` en `RiskGate` con `rollback_plan`; ninguna tarea en Semaphore se disparará sin dictamen de `Cerverus` y confirmación humana (con `overrideVeto: true` si `Cerverus` vetó).
- **RF-04 (Polling, Output Truncado y Contingencia `P0`):** Al ejecutarse `deploy.execute` en modo real, `Skipper` deberá esperar el estado terminal de la tarea en Semaphore, truncar su output a `≤4000 chars` con `neutralize()`, correr `smoke_test` si aplica y, ante fallo, alertar `P0` al War Room y crear propuesta `HIGH` de `deploy.rollback` si `rollback_template_id` está definido.
- **RF-05 (Dry-Run por Defecto y `0 tokens` en Reposo):** Sin `SKIPPER_DRY_RUN=false`, `Skipper` jamás invocará `POST /api/project/:id/tasks`; sin `work_orders` abiertas para `skipper`, `release-queue-check` terminará en `skipped_no_work` con `0 tokens`.

---

## 7. Escenario de Pruebas y Verificación (Filtro Ruso L1/L2/L3)

### 7.1. Nivel 1 (L1) — Unitarias y Casos Borde
1. **`SemaphoreClient` Whitelist & Seguridad:** `runTask(2, 3)` (Proyecto DEMO) o `runTask(1, 99)` → `SemaphoreForbiddenTemplateError` (0 llamadas HTTP); `getTaskOutput` >4000 chars → truncado + `neutralize()`; token nunca aparece en logs ni mensajes de error.
2. **Preflight:** Template ya en ejecución (`status: 'running'`) → orden `blocked`; SQL destructivo (`DROP TABLE`) → orden `blocked`; falta `rollback_plan` → orden `blocked`.
3. **Flujo Completo `dryRun=true`:** Preflight OK → `RiskGate` `HIGH` → `Cerverus` dictamen `PASS` → Humano confirma → simula deploy (`0 POST` a Semaphore) → `done` + `skipper_last_release`.
4. **Flujo Real Mockeado OK (`dryRun=false`):** Humano confirma → `POST /api/project/1/tasks` con `template_id: 13` → polling `waiting → running → success` → `smoke_test` 200 → `done`.
5. **Fallo de Tarea o Smoke Test → Contingencia:** Semaphore devuelve `error` (o `smoke_test` 500) → alerta `P0` al War Room + creación automática de solicitud `HIGH` `deploy.rollback`.
6. **Regla No-Astra:** `test/text.test.ts` pasa al 100%.

### 7.2. Nivel 2 (L2) — Integración y Contratos
- [ ] `cd xRoster && npx tsc --noEmit` (0 errores).
- [ ] `cd xRoster && npm test` (100% pass en toda la suite de Olas 1, 2, 3 y 4).

### 7.3. Nivel 3 (L3) — Resiliencia
- Timeout HTTP hacia Semaphore (`100.64.0.14:3000` inalcanzable) o timeout de polling no tumban `xRoster`; marcan la orden `blocked` y notifican error controlado.

---

## 8. Plan de Tareas Atómicas para Claude Code (SDD Fase 5)

- [ ] **T-01 (`src/tools/semaphoreClient.ts` + `config.ts` + `.env.example`):** Implementar cliente REST de Semaphore (`L0` lectura/output truncado + `runTask` con whitelist estricta de proyecto/templates) y variables `SEMAPHORE_*`/`SKIPPER_*`. *Hecho cuando:* tests L1/L3 de whitelist, truncado, timeouts y sanitización de token pasan.
- [ ] **T-02 (`src/tools/deployTools.ts`):** Implementar `runPreflight` (whitelist, no-concurrencia en Semaphore, `rollback_plan`, anti-SQL destructivo), `pollTaskUntilDone` y `runSmokeTest`. *Hecho cuando:* tests L1 pasan al 100%.
- [ ] **T-03 (`src/agents/skipper.ts`):** Implementar `release-queue-check`, integración `RiskGate` `HIGH` + `Cerverus`, handler `deploy.execute` (dryRun y real con Semaphore) y contingencia automática `deploy.rollback` ante fallo. *Hecho cuando:* tests L1/L2/L3 de éxito y fallo pasan al 100%.
- [ ] **T-04 (`src/app.ts` + `src/agents/jarvisRoutines.ts` + `MEMORY.md`):** Conectar `Skipper` al `RoutineScheduler` y `RiskGate`, sumar último release al digest de `Jarvis`, agregar test E2E de Ola 4, verificar `npx tsc --noEmit` + `npm test` 100% pass y actualizar `xRoster/MEMORY.md` (≤150 líneas).

---

## 9. Criterios de Aceptación (Definition of Done - DoD)
- [ ] Implementación ejecutada por **Claude Code** bajo TDD estricto.
- [ ] `npx tsc --noEmit` y `npm test` 100% en verde (0 regresiones).
- [ ] Los **8 Funcionarios Digitales** (`Jarvis`, `Atlas`, `Axelrod`, `Shikamaru`, `Cerverus`, `Sentinel`, `Tank`, `Skipper`) activos, trazados y gobernados bajo `56/24/20`, `RiskGate` y Semaphore UI.
- [ ] Cero secretos en código/Git; regla No-Astra cumplida al 100%.
- [ ] `xRoster/MEMORY.md` y memoria técnica de `Planning-X` actualizadas.
