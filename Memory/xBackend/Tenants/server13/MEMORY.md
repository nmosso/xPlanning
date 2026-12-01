# MEMORY.md - Tenant `server13` (`Las Toscas`)

> **Bitácora Individual de Tenant (`xBackend`)** — Creación dinámica bajo demanda.
> **Reglas:** Máximo 200 líneas. No inventar datos (usar `Sin relevar` si no se consultó). No guardar contraseñas ni tokens en texto plano. Nomenclatura neutral (usar "Servidor de Transmisión" / "Encoder").
> **Protocolo e Índice:** [`Tenants/README.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/README.md)

---

## 1. Identidad y Topología Base

| Campo | Valor |
| :--- | :--- |
| **Tenant ID** | `server13` |
| **Posición (`position`)** | `13` |
| **Nombre / Ubicación** | `Las Toscas` / `Las Toscas` |
| **Dominio** | `c13.xisrv.xyz` |
| **Estado / Rol** | `enabled` / `distributor` |
| **Última Actualización** | `2026-11-25` |

- **Nodos VPN Estándar (`100.64.13.X`):**
  - Proxmox VE: `100.64.13.2:22` | xManager: `100.64.13.8:22` | Multicast: `100.64.13.2:8522` | Streamer: `100.64.13.2:8222`
  - **Desvíos de red/puertos:** `Ninguno relevado`

---

## 2. Moduladores ISDB-T

| # | Marca / Modelo | Firmware | IP / Puerto | MUX / Canales RF | Estado / Notas |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | `IPM24C` | `Sin relevar` | `https://192.168.100.136` | 24 ch (según tenants.options) | `verified` |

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
| **Canales Live** | `Sin relevar` | — |
| **Canales 24/7 (FAST)** | `Sin relevar` | — |
| **Canales Locales** | `Sin relevar` | — |
| **Total Canales Activos** | `Sin relevar` | — |

- **Softcam (`ks*`):** `Sin relevar`
- **Syncthing (carpetas / peers):** `Sin relevar`
- **VOD (Movies / TvShows):** `Sin relevar`

---

## 5. Características Individuales y Particularidades

- `Sin particularidades registradas aún.`

---

## 6. Problemas Conocidos y Bitácora de Incidentes

### 6.1. Problemas Activos / Recurrentes

| Fecha | Categoría | Descripción del Problema | Causa Raíz / Workaround | Estado |
| :--- | :--- | :--- | :--- | :--- |
| `2026-11-25` | `Red` | Nodo Ubuntu `100.64.13.8:22` inalcanzable por SSH (timeout 20s) durante ciclo masivo de canales. | Pendiente verificar conectividad VPN/VM xManager. | `ABIERTO` |

### 6.2. Historial de Intervenciones (Bitácora)

- `2026-11-25` | `[Grupal]` | **Acción:** Ciclo masivo (`remove: true` -> `2s` -> `set-stream`) de canales `1000071` (ESPN HD) y `1000073` (ESPN 3 HD) con `xWorker/src/restart_streaming_channels.ts`. | **Resultado:** OFFLINE — SSH_TIMEOUT (20000ms) en `100.64.13.8:22`.
