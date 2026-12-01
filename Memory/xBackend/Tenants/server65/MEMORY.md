# MEMORY.md - Tenant `server65` (`Villafañe`)

> **Bitácora Individual de Tenant (`xBackend`)** — Creación dinámica bajo demanda.
> **Reglas:** Máximo 200 líneas. No inventar datos (usar `Sin relevar` si no se consultó). No guardar contraseñas ni tokens en texto plano. Nomenclatura neutral (usar "Servidor de Transmisión" / "Encoder").
> **Protocolo e Índice:** [`Tenants/README.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/README.md)

---

## 1. Identidad y Topología Base

| Campo | Valor |
| :--- | :--- |
| **Tenant ID** | `server65` |
| **Posición (`position`)** | `65` |
| **Nombre / Ubicación** | `Villafañe` / `Villafañe` |
| **Dominio** | `c65.xisrv.xyz` |
| **Estado / Rol** | `enabled` / `distributor` |
| **Última Actualización** | `2026-11-25` |

- **Nodos VPN Estándar (`100.64.65.X`):**
  - Proxmox VE: `100.64.65.2:22` | xManager: `100.64.65.8:22` | Multicast: `100.64.65.2:8522` | Streamer: `100.64.65.2:8222`
  - **Desvíos de red/puertos:** `Ninguno relevado`

---

## 2. Moduladores ISDB-T

| # | Marca / Modelo | Firmware | IP / Puerto | MUX / Canales RF | Estado / Notas |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | `NDS3536S` | `Sin relevar` | `http://192.168.100.138/` | `Sin relevar` | `enabled` |
| 2 | `NDS3536S` | `Sin relevar` | `http://192.168.100.135` | `Sin relevar` | `enabled` |
| 3 | `ISDBT-16-ENC (01.03.10)` | `Sin relevar` | `https://192.168.100.136/` | 16 ch (según tenants.options) | `verified` |
| 4 | `NDS3306I` | `Sin relevar` | `http://192.168.100.137/` | 16 ch (según tenants.options) | `failed` |

---

## 3. IRD(s) y Fuentes de Recepción

| # | Marca / Modelo | URL / Acceso (`ird_url`) | Tuners | Satélites / Perfiles | Estado / Notas |
| :---: | :--- | :--- | :---: | :--- | :--- |
| 1 | `Sin relevar` | `Sin relevar` | `Sin relevar` | `Sin relevar` | — |

---

## 4. Inventario de Canales y Servicios

*Último relevamiento: `2026-11-25` (parcial — ciclo de canales `1000071` / `1000073`)*

| Categoría | Cantidad | Detalle / Notas |
| :--- | :---: | :--- |
| **Canales Live** | `Sin relevar` | Endpoint de streaming: `http://192.168.2.5:8010/control/` |
| **Canales 24/7 (FAST)** | `Sin relevar` | — |
| **Canales Locales** | `Sin relevar` | — |
| **Total Canales Activos** | `Sin relevar` | — |

- **Softcam (`ks*`):** `ks3.x1234.xyz` (`KS3`)
- **Syncthing (carpetas / peers):** `Sin relevar`
- **VOD (Movies / TvShows):** `Sin relevar`

---

## 5. Características Individuales y Particularidades

- `Sin particularidades registradas aún.`

---

## 6. Problemas Conocidos y Bitácora de Incidentes

### 6.1. Problemas Activos / Recurrentes

*Sin problemas abiertos registrados.*

### 6.2. Historial de Intervenciones (Bitácora)

- `2026-11-25` | `[Grupal]` | **Acción:** Ciclo masivo (`remove: true` -> `2s` -> `set-stream`) de canales `1000071` (ESPN HD) y `1000073` (ESPN 3 HD) con `xWorker/src/restart_streaming_channels.ts`. | **Resultado:** OK — HTTP `200->200` en `http://192.168.2.5:8010/control/` para `1000071` (ESPN HD) y `1000073` (ESPN 3 HD).
