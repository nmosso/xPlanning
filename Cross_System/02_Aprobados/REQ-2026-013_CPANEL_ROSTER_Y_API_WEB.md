# Documento de Especificación Técnica: `cpanel-roster` y API Web de `xRoster` (`https://roster.xisrv.xyz`)

| Metadato | Detalle |
| :--- | :--- |
| **ID Requerimiento:** | `REQ-2026-013` |
| **RFC de Referencia:** | [`RFC-2026-003`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/RFC-2026-003_ARQUITECTURA_EQUIPO_AGENTES_XROSTER.md) |
| **Sistema Destino:** | `xRoster` (`d:\Projects\DEV\xIPTV\xRoster`: API `/api/*` + frontend `web/` + `Dockerfile` + `deploy/nginx-roster.xisrv.xyz.conf`) |
| **Estado:** | `02_Aprobado` |
| **Fecha de Creación:** | 2026-11-24 |
| **Última Actualización:** | 2026-11-24 |
| **Autor(es):** | Lead Architect (`Planning-X`) |

---

## 1. Resumen Ejecutivo y Justificación de Negocio

Construye **`cpanel-roster`**, el panel web de gestión general y reportes de **`xRoster`** accesible desde PC en **`https://roster.xisrv.xyz`**, autocontenido dentro del mismo repositorio y contenedor Docker de `xRoster`.

Permite al operador visualizar en tiempo real el estado de los agentes, analizar el consumo de cuotas de **Gemini** y **Claude Code** (base visual de **Axelrod**), supervisar y silenciar alertas QoS de **Sentinel**, auditar `agent_audit_log` y **aprobar o cancelar solicitudes `L1`** (`TK-XXX`, `SH-XXX`) desde el navegador con autenticación segura independiente de `xBackend`.

---

## 2. Filtro Doctrinal (Británico, Alemán y Ruso)

- **Filtro Británico (*Keep it Plain*):**
  - Frontend **Vite + React + TypeScript** minimalista en `xRoster/web/` (compila en <10 s dentro del `Dockerfile` multi-stage).
  - Un solo servicio (`xroster:3900`) sirve la API `/api/*` y los estáticos del SPA; Nginx en el server solo hace `proxy_pass http://127.0.0.1:3900`.
  - Cero dependencias de `cpanel-admin`, `xProxy` o builds pesados en la PC local.
  - Cero tablas nuevas: consume directamente las 5 tablas ya creadas en `xrosterdb` (`REQ-2026-012`).
- **Filtro Alemán (*Gründlichkeit*):**
  - Contratos REST tipados en JSON bajo `/api/*` con validación estricta de entradas y paginación acotada (`limit` 1..200).
  - Sesión autenticada por cookie `HttpOnly; SameSite=Lax; Path=/` (`Secure` en producción) firmada con HMAC-SHA256 (`ROSTER_SESSION_SECRET`), sin exponer tokens en `localStorage`.
  - Todas las queries de lectura/agregación en `RosterStore` tienen implementación tanto en `PgRosterStore` como en `MemoryRosterStore`.
- **Filtro Ruso (*Nadezhnost*):**
  - Rate-limit en memoria sobre `POST /api/auth/login` (máx. 5 intentos fallidos por IP cada 15 min → `429 Too Many Requests`).
  - Comparación en tiempo constante (`crypto.timingSafeEqual`) para credenciales y firma de sesión.
  - Aprobar/Cancelar desde la web pasa exactamente por el mismo `ApprovalManager` idempotente y con TTL de 5 min que WhatsApp (`CONFIRMAR`/`CANCELAR`), evitando doble ejecución si se aprueba desde ambos lados.
  - Si `ROSTER_WEB_PASSWORD` no está configurado en `../.env.roster`, las rutas `/api/*` (salvo `/health` y `/internal/whatsapp/webhook`) responden `503` (fail-closed, jamás abierto sin clave).

---

## 3. Alcance y Límites

### 3.1. En Alcance (In Scope)
- [ ] **Autenticación Web (`R2: A`):**
  - Variables en `../.env.roster`: `ROSTER_WEB_USER` (default `admin`), `ROSTER_WEB_PASSWORD`, `ROSTER_SESSION_SECRET`, `ROSTER_COOKIE_SECURE` (default `true` en prod).
  - Endpoints: `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`.
- [ ] **API REST de Gestión y Reportes en `xRoster` (todas protegidas por sesión):**
  - `GET /api/overview` — Estado de salud (`xrosterdb`, `Redis`, `Evolution`, `paused`, `sentinel_silenced_all_until`), lista de agentes (activos F1 + próximos F2/F3), conteo de alertas activas, approvals pendientes y resumen rápido de cuotas 5h/24h.
  - `PUT /api/control/pause` — Pausar / reanudar sistema (`{ paused: boolean }`).
  - `GET /api/quotas?range=5h|24h|7d|30d` — Métricas detalladas de `quota_usage_ledger`: totales por proveedor (`gemini` vs `claude`), desglose por agente y modelo, serie temporal agrupada por hora/día (`date_trunc`), latencia promedio y conteo de `rate_limited`.
  - `GET /api/alerts?state=all|down|degraded|ok&search=` — Lista de `sentinel_alert_state`.
  - `POST /api/alerts/silence` — Silenciar por tenant o global (`{ target: 'all' | '<position>', minutes: number }`, `0` para quitar silencio).
  - `GET /api/approvals?status=pending|all&limit=50` — Lista de `action_approvals`.
  - `POST /api/approvals/:code/confirm` y `POST /api/approvals/:code/cancel` — Ejecuta o cancela `L1` vía `ApprovalManager` y notifica al War Room de WhatsApp que la acción fue resuelta desde `cpanel-roster`.
  - `GET /api/audit?agent=&status=&search=&limit=50&offset=0` — Historial paginado de `agent_audit_log`.
- [ ] **Frontend SPA `xRoster/web/` (`cpanel-roster`):**
  - Tema oscuro moderno y limpio (legible, responsive en PC/tablet), sin términos prohibidos (**regla No-Astra** verificada por test).
  - Pantalla de **Login** limpia.
  - 4 vistas principales con navegación lateral:
    1. **Overview:** Tarjetas de estado, roster de agentes, kill-switch Pausar/Reanudar y alertas/approvals pendientes con acceso rápido.
    2. **Cuotas IA (Gemini & Claude):** KPIs de ventanas 5h / 24h / 7d / 30d, gráfico SVG liviano de uso por hora/día, tabla por agente/modelo e indicador de eventos `429`.
    3. **Alertas QoS (Sentinel):** Tabla filtrable por estado/tenant con acción de silenciar (15m / 30m / 60m / quitar silencio).
    4. **Aprobaciones `L1` & Auditoría:** Panel destacado de solicitudes `pending` con contador de expiración y botones **Confirmar** / **Cancelar** (con diálogo de confirmación), más tabla paginada y buscable de `agent_audit_log`.
- [ ] **Empaquetado Docker y Nginx:**
  - `Dockerfile` multi-stage actualizado: stage `web-builder` compila `web/` → `dist/web/` y el servidor HTTP de `xRoster` sirve estáticos + fallback `index.html` para rutas SPA.
  - Archivo de referencia `deploy/nginx-roster.xisrv.xyz.conf` listo para copiar a `/etc/nginx/sites-available/roster.xisrv.xyz`.

### 3.2. Fuera de Alcance (Out of Scope — YAGNI)
- Chat interactivo desde la web con Jarvis/Tank/Shikamaru (queda para iteración posterior; hoy el chat vive en WhatsApp).
- Agentes conversacionales **Axelrod**, **Atlas** y **Skipper** (solo aparecen en el roster visual como `Próximamente (F2/F3)`).
- Modificaciones en `xBackend` o `cpanel-admin`.

---

## 4. Requerimientos Funcionales (Sintaxis EARS)

- **RF-01 (Fail-Closed Auth):** Cuando `ROSTER_WEB_PASSWORD` o `ROSTER_SESSION_SECRET` no estén configurados, toda petición a `/api/*` deberá responder `503 Service Unavailable`, sin afectar `GET /health` ni `POST /internal/whatsapp/webhook`.
- **RF-02 (Login y Cookie Segura):** Cuando el operador envíe credenciales válidas a `POST /api/auth/login`, el servidor deberá emitir una cookie `xroster_session` (`HttpOnly`, `SameSite=Lax`, `Path=/`, `Max-Age=43200`, `Secure` cuando `ROSTER_COOKIE_SECURE !== 'false'`). Ante 5 fallos consecutivos desde la misma IP en 15 minutos, deberá responder `429 Too Many Requests`.
- **RF-03 (Aislamiento de Rutas):** Toda ruta bajo `/api/*` (excepto `/api/auth/login`) deberá exigir sesión válida (`401 Unauthorized` si falta o expiró). `POST /internal/whatsapp/webhook` mantendrá intacta su autenticación exclusiva por `X-Internal-Secret`.
- **RF-04 (Aprobaciones `L1` desde Web):** Cuando el operador invoque `POST /api/approvals/:code/confirm` o `/cancel`, el servidor deberá delegar en `ApprovalManager.confirm(code)` / `cancel(code)` garantizando idempotencia y TTL de 5 min, y enviar un aviso breve al War Room de WhatsApp indicando la decisión tomada desde `cpanel-roster`.
- **RF-05 (Consultas de Cuotas y Reportes):** Cuando el operador consulte `GET /api/quotas?range=...`, el servidor deberá devolver agregados por proveedor (`gemini`, `claude`), por agente/modelo y serie temporal para el rango solicitado (`5h`, `24h`, `7d`, `30d`), rechazando rangos inválidos con `400 Bad Request`.
- **RF-06 (Control de Alertas y Pausa):** Cuando el operador envíe `PUT /api/control/pause` o `POST /api/alerts/silence`, el servidor deberá persistir el estado en `xrosterdb` (`system_flags` / `sentinel_alert_state`) reflejándose inmediatamente tanto en `Sentinel` como en el comando `STATUS` de WhatsApp.
- **RF-07 (Serving SPA y No-Astra):** El servidor HTTP de `xRoster` deberá servir los estáticos compilados de `web/dist` en `/` con fallback a `index.html` solo para rutas no-API y no-internal. Cero menciones de términos prohibidos en todo `web/src/`.

---

## 5. Contratos de Datos y Seguridad

### 5.1. Nuevas Variables de Entorno (`../.env.roster` y `.env.example`)
```env
# --- cpanel-roster (Web UI — https://roster.xisrv.xyz) ---
ROSTER_WEB_USER=admin
ROSTER_WEB_PASSWORD=change-me-strong-password
ROSTER_SESSION_SECRET=change-me-64-char-random-hex
ROSTER_COOKIE_SECURE=true
```

### 5.2. Configuración Nginx (`deploy/nginx-roster.xisrv.xyz.conf`)
- `server_name roster.xisrv.xyz;`
- Bloqueo explícito de `/internal/` desde internet público (`location ^~ /internal/ { return 403; }`) — **defensa en profundidad**: el webhook interno de `xBackend` nunca queda expuesto a internet!
- `location / { proxy_pass http://127.0.0.1:3900; ... }` con headers `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`.

---

## 6. Escenario de Pruebas y Verificación (Filtro Ruso)

### 6.1. Nivel 1 (L1) — Unitarias y Casos Borde
1. **Fail-Closed:** Sin `ROSTER_WEB_PASSWORD`, `GET /api/overview` → `503`; `GET /health` → `200`.
2. **Auth & Rate-Limit:** Login con clave inválida 5 veces → 6to intento devuelve `429`; login válido devuelve `Set-Cookie: xroster_session=...; HttpOnly; SameSite=Lax`; cookie adulterada → `401`.
3. **Aprobación `L1` Web + Concurrencia:** Confirmar `TK-XXX` desde API ejecuta handler una sola vez y notifica a WhatsApp; confirmar expirado o ya ejecutado devuelve estado limpio sin re-ejecutar.
4. **Validación de parámetros:** `range=invalid` → `400`; `minutes=-5` o `minutes=99999` → `400`; `limit=5000` se acota a `200`.
5. **Regla No-Astra:** Test automático extendido a `web/src/` exige 0 apariciones del término prohibido.

### 6.2. Nivel 2 (L2) — Integración y Contratos
- [ ] `cd xRoster && npx tsc --noEmit` (backend).
- [ ] `cd xRoster/web && npx tsc --noEmit` (frontend — sin correr build pesado si no hace falta, aunque Vite build toma ~3s).
- [ ] `cd xRoster && npm test` (toda la suite previa 143 + nuevos tests de auth/API web/store).

### 6.3. Nivel 3 (L3) — Resiliencia
1. `POST /api/approvals/:code/confirm` si Evolution API falla al enviar la notificación al War Room → la aprobación ejecutada **no** devuelve 500; loguea warning y devuelve el resultado real de la acción.
2. `GET /api/overview` si Redis de monitoreo está caído → responde `200` indicando `redis: "down"` sin romper el dashboard.

---

## 7. Desglose de Tareas Atómicas para Claude Code (SDD Fase 5)

- [ ] **T-01 (Store Analytics & Queries):** Extender `RosterStore`, `PgRosterStore` y `MemoryRosterStore` con consultas de lectura/agregación para `/api/overview`, `/api/quotas`, `/api/alerts`, `/api/approvals` y `/api/audit`.  
  *Hecho cuando:* Tests del contrato `storeContract.ts` pasan en `MemoryRosterStore` y compilan en `PgRosterStore`.
- [ ] **T-02 (Auth & Session Middleware):** Implementar `src/web/auth.ts` (HMAC-SHA256 cookie `HttpOnly`, `timingSafeEqual`, rate-limit 5 intentos / 15 min, fail-closed si faltan credenciales).  
  *Hecho cuando:* Tests L1 cubren login OK, fail-closed `503`, cookie inválida `401`, logout y rate-limit `429`.
- [ ] **T-03 (API REST `/api/*` + Serving Estático):** Implementar `src/web/apiRouter.ts` con todos los endpoints de la sección 3.1 (incluyendo confirmar/cancelar `L1` con aviso al War Room) y soporte de estáticos SPA en `src/server.ts`.  
  *Hecho cuando:* Tests L2 HTTP cubren todos los endpoints, validaciones `400`/`401`/`404` y confirmación `L1` idempotente.
- [ ] **T-04 (Frontend `xRoster/web/` — `cpanel-roster`):** Crear SPA Vite + React + TypeScript con tema oscuro limpio y las 4 vistas (**Overview**, **Cuotas IA**, **Alertas QoS**, **Aprobaciones `L1` & Auditoría**) + Login, usando `fetch` nativo con `credentials: 'same-origin'` y gráficos SVG livianos (sin librerías pesadas).  
  *Hecho cuando:* `web/` compila limpio con `tsc --noEmit` y pasa el test de regla No-Astra.
- [ ] **T-05 (Docker Multi-Stage + Nginx + Docs):** Actualizar `Dockerfile` para compilar `web/` y copiar `web/dist` al runtime, crear `deploy/nginx-roster.xisrv.xyz.conf` (bloqueando `/internal/` desde internet), actualizar `.env.example` y `MEMORY.md`.  
  *Hecho cuando:* `npx tsc --noEmit` (backend + web) y `npm test` pasan al 100% en verde.
