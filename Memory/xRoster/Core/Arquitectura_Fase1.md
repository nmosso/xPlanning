# Nota de Memoria Técnica: `xRoster` — Equipo de Agentes Operativos (Fase 1)

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto:** | `xRoster` (`Cross_System` con `xBackend`) |
| **Componente:** | `Core / Agents / Providers / PostgreSQL (xrosterdb)` |
| **Funcionalidad:** | War Room WhatsApp (`Jarvis`), QoS (`Sentinel`), Infra/Hardware (`Tank`), Planificación (`Shikamaru`) y `quota_usage_ledger` |
| **Fecha:** | 2026-11-24 |
| **Autor/Agente:** | Lead Architect (`Planning-X`) + Claude Code |
| **Estado:** | Fase 1 + `cpanel-roster` en producción (`https://roster.xisrv.xyz:8443/`); pendiente despliegue `T-01` en `xBackend` para War Room WhatsApp |

---

## 1. Resumen y Contexto
Microservicio independiente en Docker (Node.js + TypeScript + PostgreSQL dedicado `xrosterdb`) que opera un equipo de agentes especializados desde un grupo privado de WhatsApp ("War Room") reutilizando la instancia Docker existente de **Evolution API v2** mediante un forward aislado en `xBackend`.

- **RFC Aprobado:** `Planning-X/Cross_System/02_Aprobados/RFC-2026-003_ARQUITECTURA_EQUIPO_AGENTES_XROSTER.md`
- **Specs Implementadas:**
  - `Planning-X/Cross_System/02_Aprobados/REQ-2026-012_XROSTER_FASE1_JARVIS_SENTINEL_TANK_SHIKAMARU.md`
  - `Planning-X/Cross_System/02_Aprobados/REQ-2026-013_CPANEL_ROSTER_Y_API_WEB.md` (`cpanel-roster` en `https://roster.xisrv.xyz`)

---

## 2. Decisiones Técnicas y Arquitectura
- **Despliegue Fase 1 (Camino A):** Contenedor Docker aislado en el servidor de `xBackend` (`cpus: "1.0"`, `mem_limit: "1536m"`), 100% portable vía `.env` a una VM dedicada.
- **Base de Datos Dedicada (`xrosterdb`):** Base PostgreSQL separada dentro de la instancia existente (rol dedicado `xroster_user`), elegida en lugar de SQLite para dar soporte concurrente y `JSONB`/GIN al futuro panel web **`cpanel-roster`** (Fase 2).
- **Aislamiento WhatsApp (`xBackend` `T-01`):** `WHATSAPP_COMMAND_GROUP_ID` se intercepta antes de `sessions.ingest`, `supportGroup` y `emergency` y se reenvía en modo *fire-and-forget* (timeout 3 s, `X-Internal-Secret`) a `XROSTER_WEBHOOK_URL`. `xRoster` aplica guardrail duro de salida (`ForbiddenTargetError` si `target !== WHATSAPP_COMMAND_GROUP_ID`).
- **Seguridad `R4: A` (`L0`/`L1`/`L2`):** Lectura autónoma (`L0`), escritura/reinicios/ramas Git solo con `CONFIRMAR <código>` (TTL 5 min, whitelist E.164 `OWNER_WHATSAPP_PHONES`), acciones destructivas y shell libre prohibidos en código (`L2`).
- **Telemetría de Cuotas (`Axelrod` base):** `ProviderRouter` (híbrido Gemini + Claude Code) registra toda invocación en `quota_usage_ledger` (tokens, latencia, `rate_limited`, ventanas 5h/24h).

---

## 3. Verificación y Estado de Pruebas (2026-11-24)
- **`xBackend` (`REQ-2026-012` `T-01`):** `npx tsc --noEmit` + `tsc -p tsconfig.test.json` OK; suite WhatsApp **262 pass, 0 fail, 1 skipped** (incluye 20 tests nuevos en `test/whatsapp/commandGroup.test.ts`).
- **`xRoster` (`REQ-2026-012` + `REQ-2026-013` `cpanel-roster`):**
  - Backend: `npx tsc --noEmit` OK; `npm run build` OK; `npm test` **200 pass, 0 fail** (incluye Auth `HttpOnly` fail-closed + rate-limit, API REST `/api/*`, aprobaciones `L1` web, filtros/tiempos de gracia de Sentinel y regla No-Astra sobre `src/`, `sql/`, `web/src/` y `web/index.html`).
  - **Política de notificaciones Sentinel (defaults):** monitorea y persiste los 5 componentes en `xrosterdb` (`cpanel-roster` + consultas *on request*), pero solo envía push a WhatsApp para `SENTINEL_NOTIFY_COMPONENTS=proxmox`, sin reminders (`SENTINEL_NOTIFY_REMINDERS=false`), con gracia de 2 min para VMs/Proxmox (`SENTINEL_VM_GRACE_MS=120000`) y 10 min para IRD (`SENTINEL_IRD_GRACE_MS=600000`).
  - Frontend (`web/`, Vite + React 18 + TS): `npx tsc --noEmit` OK; `npm run build` OK en 1.2 s (56 kB gzip). Empaquetado en `Dockerfile` multi-stage (`web-builder` → `/app/dist/web`).
  - Nginx listo en `deploy/nginx-roster.xisrv.xyz.conf` (bloquea `/internal/` con `403` desde internet).
- **Notas de despliegue en producción (2026-11-24):**
  - Contenedor `xroster` en host `xBackend` usando `network_mode: host` (acceso directo a `127.0.0.1` para PostgreSQL `xrosterdb`, Redis y Evolution API, y a VPN `100.64.x.x` para Tank).
  - Nginx escuchando en `:8443` con **`proxy_set_header Host $http_host;`** (obligatorio en puertos no-443 para que coincida con el header `Origin` en el chequeo CSRF de `apiRouter.ts`).
  - Pendiente: autenticar `claude auth login` dentro del contenedor (si aún no se hizo) y desplegar `T-01` en `xBackend` con las 3 variables `WHATSAPP_COMMAND_GROUP_ID`, `XROSTER_WEBHOOK_URL` y `XROSTER_WEBHOOK_SECRET`.
