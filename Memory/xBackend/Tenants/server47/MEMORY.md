# MEMORY.md - Tenant `server47` (`Junin`)

> **Bitácora Individual de Tenant (`xBackend`)** — Creación dinámica bajo demanda.
> **Reglas:** Máximo 200 líneas. No inventar datos (usar `Sin relevar` si no se consultó). No guardar contraseñas ni tokens en texto plano. Nomenclatura neutral (prohibido "Astra"/"Astraserver"; usar "Servidor de Transmisión" / "Encoder").
> **Protocolo e Índice:** [`Tenants/README.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/README.md)

---

## 1. Identidad y Topología Base

| Campo | Valor |
| :--- | :--- |
| **Tenant ID** | `server47` |
| **Posición (`position`)** | `47` |
| **Nombre / Ubicación** | `Junin` / `Junin` |
| **Dominio** | `c47.xisrv.xyz` |
| **Estado / Rol** | `enabled` / `distributor` |
| **Última Actualización** | `2026-11-25` |

- **Nodos VPN Estándar (`100.64.47.X`):**
  - Proxmox VE: `100.64.47.2:22` | xManager: `100.64.47.8:22` | Multicast: `100.64.47.2:8522` | Streamer: `100.64.47.2:8222`
  - **Desvíos de red/puertos:** Ninguno detectado en acceso SSH al Streamer (`:8222`).

---

## 2. Moduladores ISDB-T

| # | Marca / Modelo | Firmware | IP / Puerto | MUX / Canales RF | Estado / Notas |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | `ISDBT-16-ENC` (`ISDBT-ENC-16`) | `01.00.33` | `http://192.168.100.138/` | 16 MUX (`totalchannels: 16`) | `verified` en `tenants.options` |
| 2 | `ISDBT-16` | `Sin relevar` | `http://181.209.124.98:9091` | 16 MUX (`totalchannels: 16`) | `failed` en `tenants.options` |

---

## 3. IRD(s) y Fuentes de Recepción

| # | Marca / Modelo | URL / Acceso (`ird_url`) | Tuners | Satélites / Perfiles | Estado / Notas |
| :---: | :--- | :--- | :---: | :--- | :--- |
| 1 | `Sin relevar` | `http://100.64.47.2:20135` | `1, 2, 3, 4, 5` | `Sin relevar` | Registrado en `tenants.options` |

---

## 4. Inventario de Canales y Servicios

*Último relevamiento: `Sin relevar`*

| Categoría | Cantidad | Detalle / Notas |
| :--- | :---: | :--- |
| **Canales Live** | `Sin relevar` | — |
| **Canales 24/7 (FAST)** | `Sin relevar` | — |
| **Canales Locales** | `Sin relevar` | — |
| **Total Canales Activos** | `Sin relevar` | — |

- **Softcam (`ks*`):** `ksc.x1234.xyz` (`KSC`, actualizado `2026-11-09` en `tenants.options`)
- **Syncthing (carpetas / peers):** API key configurada en `tenants.options` (peers `Sin relevar`)
- **VOD (Movies / TvShows):** `Sin relevar`

---

## 5. Características Individuales y Particularidades

- Streamer (`100.64.47.2:8222`): 16 GB RAM, disco `/` 97 GB (15% usado). `ens19` (`192.168.2.4/24`, `gateway4: 192.168.2.1`, DNS `1.1.1.1`/`8.8.8.8`) normalizado el `2026-11-24`. `ens18` (`192.168.100.34/24`), `ens20` (`172.30.0.2/24`) y `ens21` (`192.168.3.4/24`, `NO-CARRIER`). `tailscale0` en estado `Logged out`.

---

## 6. Problemas Conocidos y Bitácora de Incidentes

### 6.1. Problemas Activos / Recurrentes

| Fecha | Categoría | Descripción del Problema | Causa Raíz / Workaround | Estado |
| :--- | :--- | :--- | :--- | :--- |
| `2026-11-24` | `Red` | Streamer sin heartbeat ni salida a Internet | `/etc/netplan/00-installer-config.yaml` tenía `gateway4: 192.168.100.1` en `ens18` (inalcanzable) en lugar de `192.168.2.1` en `ens19`. Corregido con backup previo y `netplan apply`; verificado `ping 8.8.8.8` (`16.2 ms`) y POST HTTP `200` a `/v3/monitoring/heartbeat`. | `RESUELTO` |

### 6.2. Historial de Intervenciones (Bitácora)

- `2026-11-24` | `[Individual]` | **Acción:** Corrección de `/etc/netplan/00-installer-config.yaml` en Streamer (`100.64.47.2:8222`) moviendo `gateway4` y `nameservers` a `ens19` (`192.168.2.1`). | **Resultado:** OK — `default via 192.168.2.1 dev ens19`, salida a Internet operativa (`16.2 ms`) y heartbeat HTTP `200` (`clientid: 47, node: "streamer"`).
- `2026-11-24` | `[Grupal]` | **Acción:** Diagnóstico de solo lectura en Streamer (`100.64.47.2:8222`). | **Resultado:** Causa raíz identificada — `gateway4` mal configurado en Netplan (`ens18` -> `192.168.100.1` sin respuesta en vez de `ens19` -> `192.168.2.1`).
- `2026-11-25` | `[Grupal]` | **Acción:** Ciclo masivo (`remove: true` -> `2s` -> `set-stream`) de canales `1000071` (ESPN HD) y `1000073` (ESPN 3 HD) con `xWorker/src/restart_streaming_channels.ts`. | **Resultado:** OK — HTTP `200->200` en `http://192.168.2.5:8010/control/` para `1000071` y `1000073`.
