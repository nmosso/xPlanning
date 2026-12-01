# Documento de Especificación Técnica: Piloto de Diagnóstico de Fuentes Caídas y Reinicio Seguro de Canales (`xManager` + `xBackend` + `xRoster`)

| Metadato | Detalle |
| :--- | :--- |
| **ID Requerimiento:** | `REQ-2026-021` |
| **Sistema Destino:** | `Cross_System` (`xManager` + `xBackend` + `xRoster`) |
| **Estado:** | `02_Aprobado` |
| **Fecha de Creación:** | 2026-12-01 |
| **Última Actualización:** | 2026-12-01 |
| **Autor(es):** | Lead Architect (`Planning-X`) |
| **Motor de Implementación:** | `Claude Code` (TDD estricto) |

---

## 1. Resumen Ejecutivo y Justificación de Negocio

Cuando un cliente reporta en un grupo de soporte de WhatsApp que un canal está caído o congelado, el equipo técnico debe conectarse manualmente a la cabecera (`100.64.N.8`), buscar el canal en `xClientSQL`, revisar el estado del Servidor de Transmisión, verificar si la falla viene del receptor satelital (IRD) o del canal 24/7 (`xFast`), y eventualmente reiniciar el stream.

Este requerimiento define un **Piloto acotado y seguro** que conecta el ecosistema existente (**`xBackend` WhatsApp Soporte $\xrightarrow{\text{Webhook}}$ `xRoster v2` $\xrightarrow{\text{REST}}$ `xManager`**) para:
1. **Diagnosticar autónomamente (`L0`)** fuentes caídas en segundos al recibirse un ticket de soporte o consulta en el War Room.
2. **Proponer y ejecutar el reinicio atómico de 1 solo canal (`L1` Piloto)** mediante aprobación humana **`CONFIRMAR <código>`** en el War Room de `xRoster`, con protección anti-loop (*cooldown* de 15 min) y verificación automática post-reinicio a los 20 s.

---

## 2. Filtro Doctrinal y Cuestionamiento Inicial (Filtro Británico)

- **¿Cuál es la necesidad real identificada?**
  Reducir el tiempo medio de diagnóstico y resolución (MTTR) en los dos incidentes cotidianos más frecuentes: **fuentes caídas** y **canales que requieren reinicio**, operados por los agentes autónomos de `xRoster` que evalúan los reclamos de soporte.
- **¿Qué supuestos iniciales fueron descartados durante la discusión?**
  1. **Descartado montar un servidor MCP dentro de cada `xManager`:** Los consumidores son agentes autónomos propios (`xRoster v2`), que ya cuentan con `ToolRegistry`, RBAC, `RiskGate` y `Cerverus`. Embeber MCP (JSON-RPC/SSE) en las N instancias de `xManager` agrega complejidad de despliegue y protocolo sin beneficio frente a endpoints REST HTTP estándar. *(Un MCP Bridge central delgado podrá envolver estos mismos endpoints REST en el futuro si se requiere acceso desde IDE).*
  2. **Descartada la remediación 100% sin confirmación en esta fase:** El piloto opera en modo `L1` con **`CONFIRMAR <código>`** en el War Room (mecanismo ya productivo en `xRoster`).
  3. **Descartado incluir "canales que desaparecen" (ISDB-T / moduladores / LCN):** Eliminado deliberadamente del piloto por complejidad y riesgo sobre hardware físico.
  4. **Descartado polling desde `xRoster` sobre `incident_tickets`:** Se eligió **webhook inmediato *fire-and-forget*** desde `xBackend` (reutilizando el patrón `X-Internal-Secret` de `REQ-2026-012`) por menor latencia y cero carga periódica en BD.
- **¿Por qué esta solución es la más directa?**
  Agrega únicamente **2 endpoints REST delgados (`/v3/ops/*`) en `xManager`**, **1 webhook *fire-and-forget* en `xBackend`** y **1 receptor `/internal/support-ticket` + 2 tools en `xRoster`**, con **0 tablas nuevas en `xClientSQL` ni `xServerSQL`**.

---

## 3. Alcance y Límites del Requerimiento

### 3.1. En Alcance (In Scope)
- [ ] **En `xManager`:**
  - `GET /v3/ops/channels/diagnose` — Diagnóstico consolidado de solo lectura (`L0`) por `channelid` o búsqueda por nombre (`q`), devolviendo estado de DB, Servidor de Transmisión, `xFast` (si aplica) y resumen de IRD.
  - `POST /v3/ops/channels/:channelid/restart` — Reinicio atómico de **1 solo canal** (Live en Servidor de Transmisión o Canal Local en `xFast`), bloqueando canales inexistentes o deshabilitados.
- [ ] **En `xBackend`:**
  - Webhook *fire-and-forget* (timeout 3 s, header `X-Internal-Secret`) hacia `XROSTER_SUPPORT_WEBHOOK_URL` (opcional por env; si no está configurado, no hace nada) disparado al crearse un `incident_ticket` no duplicado desde el asistente de WhatsApp de soporte (incluyendo `ticket_id`, `tenant_id`/`tenant_tag`, `summary`, `category`, `group_name`).
- [ ] **En `xRoster`:**
  - Endpoint interno `POST /internal/support-ticket` protegido por `X-Internal-Secret` (bloqueado por Nginx desde internet bajo `/internal/`), idempotente por `ticket_id`.
  - Cliente HTTP `xManagerClient` (con `apikey`, timeout estricto 8 s, resolución de nodo vía `TenantsRepo` $\to$ `100.64.<position>.8`).
  - Nuevas tools registradas en `ToolRegistry` con RBAC:
    - `xmanager_diagnose_channel` (`L0`, asignada a `Sentinel` y `Tank`).
    - `xmanager_restart_channel` (`L1`, asignada a `Tank`, requiere `CONFIRMAR <código>` + cooldown 15 min).
  - Flujo reactivo (`Sentinel` $\to$ `CONFIRMAR <código>` en War Room $\to$ `Tank` reinicia y verifica a los 20 s).

### 3.2. Fuera de Alcance (Out of Scope - *YAGNI*)
- **Canales que desaparecen** (desincronización ISDB-T, `scanned_channels`, `dvbencoder_channel_numbers`, colas `isdbtupdatechannels`, re-despliegue Playwright a moduladores físicos).
- **Servidor MCP** dentro de `xManager`.
- **Respuestas automáticas en grupos públicos de WhatsApp de clientes** (prohibición absoluta vigente).
- **Reinicio masivo** de múltiples canales, del servicio completo del Servidor de Transmisión, del IRD o de VMs Proxmox en este flujo.
- **Cambios en `cpanel-client` o `cpanel-admin`** (ningún build ni deploy de frontend).

---

## 4. Requerimientos Funcionales (Sintaxis EARS)

- **RF-01 (Webhook inmediato desde `xBackend`):** Cuando el asistente de WhatsApp en `xBackend` cree un nuevo `incident_ticket` (no duplicado) y `XROSTER_SUPPORT_WEBHOOK_URL` esté configurado, `xBackend` deberá enviar un `POST` *fire-and-forget* (timeout 3 s, header `X-Internal-Secret`) con los datos del ticket hacia `xRoster`, sin bloquear ni fallar el flujo principal de WhatsApp si `xRoster` no responde.
- **RF-02 (Diagnóstico L0 por nombre o ID):** Cuando `xRoster` solicite `GET /v3/ops/channels/diagnose` con `channelid` o `q` (nombre parcial), `xManager` deberá localizar los canales coincidentes (máximo 5 resultados), consultar su estado en `xClientSQL`, el estado de stream en el Servidor de Transmisión (o `xFast` si es canal local) y el estado resumido de los tuners IRD, devolviendo un diagnóstico estructurado sin exponer credenciales.
- **RF-03 (Clasificación de causa raíz):** Cuando el diagnóstico `L0` muestre que el canal tiene bitrate `0` o estado `offline` pero el IRD reporta señal degradada/sin Lock en el transponder asociado (o falla general del IRD), `Sentinel` deberá clasificar el incidente como **`SOURCE_OR_IRD_DOWN`** y **no** proponer reinicio de canal.
- **RF-04 (Propuesta L1 Piloto con `CONFIRMAR`):** Cuando el diagnóstico `L0` identifique un único canal caído (`STREAM_DOWN`) con infraestructura/IRD sano, `Sentinel` deberá publicar el diagnóstico resumido en el War Room junto con una solicitud `L1` de aprobación (`CONFIRMAR <código>`, TTL 5 min) para que `Tank` ejecute el reinicio.
- **RF-05 (Reinicio atómico de 1 canal):** Cuando un operador autorizado confirme el código `L1` en el War Room, `Tank` deberá invocar `POST /v3/ops/channels/:channelid/restart` en el `xManager` del tenant correspondiente; `xManager` ejecutará el reinicio exclusivamente sobre ese canal y nunca sobre otros canales ni servicios globales.
- **RF-06 (Protección Anti-Loop / Cooldown):** Si ya se ejecutó un reinicio para el mismo `(tenant_position, channelid)` en los últimos **15 minutos**, `xRoster` deberá rechazar la nueva ejecución indicando el tiempo restante de cooldown, salvo override explícito de Dirección (`N0`).
- **RF-07 (Verificación Post-Reinicio):** Tras recibir HTTP `200` del reinicio, `Tank` deberá esperar **20 segundos**, ejecutar nuevamente `xmanager_diagnose_channel` (`L0`) e informar al War Room si el canal se recuperó (`RECOVERED`, con bitrate/estado) o si persiste caído (`STILL_DOWN`, escalando a intervención humana sin reintentar).
- **RF-08 (Desambiguación de nombres):** Si `GET /v3/ops/channels/diagnose?q=<texto>` devuelve más de 1 canal candidato, `Sentinel` deberá listar las coincidencias (`channelid`, `chnumber`, `name`, estado) en el War Room y **no** generar orden `L1` hasta que se especifique el `channelid` exacto.

---

## 5. Arquitectura y Componentes Afectados

```mermaid
flowchart LR
    WA["Grupo Soporte WhatsApp<br/>(xBackend pasivo)"] -->|"POST /internal/support-ticket<br/>[X-Internal-Secret, 3s]"| SEN["xRoster: Sentinel<br/>(Diagnóstico L0)"]
    SEN -->|"GET /v3/ops/channels/diagnose<br/>[apikey, 8s]"| XM["xManager (100.64.N.8)<br/>src/controllers/ops.ts"]
    XM -->|"xClientSQL + Streamer + IRD + xFast"| SEN
    SEN -->|"Diagnóstico + CONFIRMAR <código>"| WR["War Room WhatsApp<br/>(Operador N0)"]
    WR -->|"CONFIRMAR <código>"| TANK["xRoster: Tank<br/>(Cooldown 15m + L1)"]
    TANK -->|"POST /v3/ops/channels/:id/restart"| XM
    TANK -->|"Espera 20s + Re-diagnóstico L0"| XM
    TANK -->|"Resultado: RECOVERED / STILL_DOWN"| WR
```

### Componentes y Archivos Previstos
- **`xManager`:**
  - `src/services/opsDiagnostics.ts` — lógica pura testeable (clasificación determinista, sanitización, validación de query/params).
  - `src/controllers/ops.ts` — controlador delgado (`diagnoseChannels`, `restartChannel`).
  - `src/server/routercpanel.ts` — registro de rutas `/v3/ops/*` con `[siteApikey()]`.
- **`xBackend`:**
  - `services/whatsapp/rosterNotifier.ts` (o extensión del forward existente de `REQ-2026-012`) — envío *fire-and-forget* con timeout 3 s y `X-Internal-Secret` tras crear ticket en `incident_tickets`.
- **`xRoster`:**
  - `src/tools/xmanagerClient.ts` — cliente HTTP M2M hacia `100.64.<position>.8` con `XMANAGER_APIKEY` y timeout 8 s.
  - `src/core/webhook.ts` / `src/server.ts` — receptor `POST /internal/support-ticket` con `X-Internal-Secret` e idempotencia por `ticket_id`.
  - `src/org/toolCatalog.ts` y `src/org/toolRegistry.ts` — `xmanager_diagnose_channel` (`L0`) y `xmanager_restart_channel` (`L1`).
  - `src/agents/sentinel.ts` y `src/agents/tank.ts` — diagnóstico automático ante webhook, generación de `CONFIRMAR <código>`, cooldown 15 min y post-check a los 20 s.

---

## 6. Contratos de Datos y Endpoints REST (Filtro Alemán)

> **Sin cambios DDL en `xClientSQL` ni `xServerSQL`.**

### 6.1. Webhook `POST /internal/support-ticket` (`xBackend` $\to$ `xRoster`)
- **Auth:** Header `X-Internal-Secret` igual a `XROSTER_WEBHOOK_SECRET` (fail-closed `401` si no coincide).
- **Payload:**
```json
{
  "ticket_id": "uuid-o-id-del-ticket",
  "case_id": "uuid-del-caso",
  "tenant_id": "server43",
  "tenant_tag": "43",
  "tenant_name": "Frentones",
  "group_name": "Frentones [43]",
  "category": "TICKET_SOPORTE",
  "summary": "Cliente reporta ESPN HD congelado / sin señal",
  "created_at": "2026-12-01T15:29:50.000Z"
}
```
- **Respuesta `202 Accepted`:** `{ "accepted": true, "duplicate": false }` (si `ticket_id` ya fue procesado: `200 OK` con `{ "accepted": true, "duplicate": true }`).

### 6.2. `GET /v3/ops/channels/diagnose` (`xManager`)
- **Guard:** `[siteApikey()]`
- **Query params (al menos uno obligatorio):**
  - `channelid` (entero positivo) **o** `q` (string, 2..60 chars, búsqueda case-insensitive escapando `%`, `_`, `\`).
- **Respuesta `200 OK` (máx. 5 canales, sin credenciales):**
```json
{
  "success": true,
  "timestamp": "2026-12-01T15:30:00.000Z",
  "tenant_client_id": "43",
  "ird_summary": {
    "available": true,
    "tuners_total": 6,
    "tuners_locked": 6,
    "degraded_tuners": []
  },
  "matches": [
    {
      "channelid": 124,
      "chnumber": "12.1",
      "name": "ESPN HD",
      "kind": "live",
      "active": true,
      "multicast_enabled": true,
      "stream_status": {
        "reachable": true,
        "online": false,
        "bitrate_kbps": 0,
        "source_error": "no_signal_or_zero_bitrate"
      },
      "diagnosis": "STREAM_DOWN",
      "restartable": true
    }
  ]
}
```
- **Valores posibles de `diagnosis`:** `OK`, `CHANNEL_DISABLED`, `STREAM_DOWN`, `SOURCE_OR_IRD_DOWN`, `STREAMER_UNREACHABLE`.
- **Códigos HTTP:** `200 OK`, `400 Bad Request`, `401/403`, `500 Internal Server Error`.

### 6.3. `POST /v3/ops/channels/:channelid/restart` (`xManager`)
- **Guard:** `[siteApikey()]`
- **Body JSON (opcional, trazabilidad):**
```json
{
  "reason": "Ticket soporte WhatsApp #812 - bitrate 0",
  "requested_by": "xroster:tank",
  "work_order_id": "wo-uuid"
}
```
- **Respuesta `200 OK`:**
```json
{
  "success": true,
  "channelid": 124,
  "name": "ESPN HD",
  "kind": "live",
  "action": "restart_dispatched",
  "timestamp": "2026-12-01T15:31:05.000Z"
}
```
- **Códigos HTTP:** `200 OK`, `400 Bad Request` (`channelid` inválido), `404 Not Found` (canal inexistente), `409 Conflict` (canal deshabilitado o no reiniciable), `502/504` (Servidor de Transmisión / `xFast` caído o timeout de 10 s).

---

## 7. Directivas de Seguridad y Nomenclatura

- **Regla No-Astra (100%):** Ninguna ruta nueva (`/v3/ops/*`, `/internal/support-ticket`), campo JSON, mensaje de error ni texto enviado al War Room puede contener las palabras "Astra" o "Astraserver". Usar **"Servidor de Transmisión"** o **"Streamer"**.
- **Higiene de secretos:** Ningún endpoint devolverá headers `Authorization`, contraseñas del Servidor de Transmisión, `FASTAPIKEY` ni valores de `params` sensibles.
- **Guardrail WhatsApp:** Cero mensajes salientes hacia grupos de clientes; 100% de la interacción humana ocurre en el War Room (`WHATSAPP_COMMAND_GROUP_ID`).

---

## 8. Escenario de Pruebas y Protocolo de Verificación (Filtro Ruso)

### 8.1. Nivel 1 (L1) — Unitarias y Edge Cases
1. `GET /v3/ops/channels/diagnose` sin `channelid` ni `q` (o `q` < 2 chars / solo espacios) $\to$ `400 Bad Request`.
2. `q` con `%`, `_`, `'`, `\`, emojis $\to$ búsqueda literal segura, sin error SQL.
3. `channelid` no numérico (`abc`, `-5`, `0`, `99999999`) $\to$ `400` o `404` limpio.
4. Canal deshabilitado (`active = false`) $\to$ `diagnose` retorna `CHANNEL_DISABLED` (`restartable: false`); `restart` retorna `409 Conflict`.
5. `q` ambiguo (>1 canal) $\to$ `Sentinel` lista candidatos y **no** genera solicitud `CONFIRMAR`.
6. Cooldown activo (<15 min desde el último reinicio del mismo `(position, channelid)`) $\to$ `Tank` bloquea e informa minutos restantes.
7. Webhook `/internal/support-ticket` con `X-Internal-Secret` inválido/ausente $\to$ `401`; mismo `ticket_id` repetido $\to$ `duplicate: true` sin duplicar diagnóstico ni mensaje.
8. Test automatizado de ausencia de secretos y de términos prohibidos (No-Astra) en respuestas JSON y textos del War Room.

### 8.2. Nivel 2 (L2) — Integración y Contratos
- [ ] `cd xManager && npx tsc --noEmit && npm test` (0 errores).
- [ ] `cd xBackend && npx tsc --noEmit && npm test` (0 errores).
- [ ] `cd xRoster && npx tsc --noEmit && npm test` (0 errores).

### 8.3. Nivel 3 (L3) — Resiliencia y Fallos
- [ ] **IRD caído / timeout (5 s):** `diagnose` responde `200` con `ird_summary.available: false` dentro del timeout global (8 s).
- [ ] **Servidor de Transmisión inalcanzable:** `diagnose` devuelve `STREAMER_UNREACHABLE` (`restartable: false`); `restart` devuelve `502`/`504`.
- [ ] **Cabecera `100.64.N.8` offline:** `xRoster` corta a los 8 s y reporta nodo inalcanzable en War Room sin bloquear otras órdenes.
- [ ] **`xRoster` caído cuando `xBackend` crea ticket:** el webhook corta a los 3 s sin afectar la creación del ticket ni el worker de WhatsApp.
- [ ] **Re-confirmación duplicada:** Dos mensajes simultáneos `CONFIRMAR <código>` ejecutan exactamente **1** reinicio.

---

## 9. Plan de Tareas Atómicas (Para Claude Code)

- [x] **T-01 (`xManager` — Lógica pura de diagnóstico):** `src/services/opsDiagnostics.ts` + `test/ops/opsDiagnostics.test.ts` (clasificación determinista, escape LIKE, sanitización No-Astra).
- [x] **T-02 (`xManager` — Controlador y rutas `/v3/ops/*`):** `src/controllers/ops.ts`, rutas en `src/server/routercpanel.ts` (`[siteApikey()]`), `test/ops/opsRoutes.test.ts` (`npx tsc --noEmit` = 0 err, `npm test` = **169/169**).
- [x] **T-03 (`xBackend` — Webhook *fire-and-forget* de tickets):** `services/whatsapp/rosterNotifier.ts`, `config/config.ts` (`XROSTER_SUPPORT_WEBHOOK_URL`), integración en `supportCaseWorker.ts`/`manualTicketCommand.ts`/`whatsappAgent.ts` (`npx tsc --noEmit` = 0 err, `test/whatsapp/rosterNotifier.test.ts` = **22/22**).
- [x] **T-04 (`xRoster` — `xManagerClient`, Webhook y Tools RBAC):** `src/tools/xmanagerClient.ts` (8 s diagnose / 12 s restart), `POST /internal/support-ticket` (idempotente), `src/core/restartCooldown.ts` (15 min + `OVERRIDE`), tools RBAC `xmanager_diagnose_channel` (`L0`) y `xmanager_restart_channel` (`L1`).
- [x] **T-05 (`xRoster` — Flujo `Sentinel` $\to$ `CONFIRMAR` $\to$ `Tank` + Post-check 20 s):** `src/agents/channelTriage.ts`, comando `@Sentinel diagnosticar`, integración Risk Gate v2 (`CONFIRMAR RK-`) y post-check 20 s (`npx tsc --noEmit` raíz/build/`web/` = 0 err, `npm test` = **712/712**).
- [x] **T-06 (Cierre y Memoria):** `MEMORY.md` de `xManager`, `xBackend`, `xRoster` y `Planning-X/Memory/INDEX.md` actualizados.

---

## 10. Criterios de Aceptación (Definition of Done - DoD)
- [x] Especificación aprobada explícitamente por el usuario y promovida a `Cross_System/02_Aprobados/`.
- [x] Implementación ejecutada por **Claude Code** con TDD estricto en `xManager`, `xBackend` y `xRoster`.
- [x] `npx tsc --noEmit` y `npm test` en verde en los 3 repositorios (nota Windows: 1 fallo preexistente de symlink `EPERM` en `xBackend/catalogStaging` ajeno a T-03; 22/22 en `rosterNotifier.test.ts`).
- [x] Pruebas L1, L2 y L3 verificadas.
- [x] Regla No-Astra verificada al 100% (`0` apariciones en endpoints, respuestas y mensajes).
- [x] `MEMORY.md` de los 3 proyectos e `INDEX.md` actualizados al cerrar.
