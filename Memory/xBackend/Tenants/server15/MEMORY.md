# MEMORY.md - Tenant `server15` (`Server 15`)

> **Bitácora Individual de Tenant (`xBackend`)** — Creación dinámica bajo demanda.
> **Reglas:** Máximo 200 líneas. No inventar datos (usar `Sin relevar` si no se consultó). No guardar contraseñas ni tokens en texto plano. Nomenclatura neutral (usar "Servidor de Transmisión" / "Encoder").
> **Protocolo e Índice:** [`Tenants/README.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/README.md)

---

## 1. Identidad y Topología Base

| Campo | Valor |
| :--- | :--- |
| **Tenant ID** | `server15` |
| **Posición (`position`)** | `15` |
| **Nombre / Ubicación** | `Server 15` / `PJC` |
| **Dominio** | `c15.xisrv.xyz` |
| **Estado / Rol** | `enabled` / `distributor` |
| **Última Actualización** | `2026-11-25` |

- **Nodos VPN Estándar (`100.64.15.X`):**
  - Proxmox VE: `100.64.15.2:22` | xManager: `100.64.15.8:22` | Multicast: `100.64.15.2:8522` | Streamer: `100.64.15.2:8222`
  - **Desvíos de red/puertos:** `Ninguno relevado`

---

## 2. Moduladores ISDB-T

| # | Marca / Modelo | Firmware | IP / Puerto | MUX / Canales RF | Estado / Notas |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | `Sin relevar` | `Sin relevar` | `Sin relevar` | `Sin relevar` | — |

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

- Base de datos `xclientdb` en versión legacy (sin columna `chnumber` ni función `astrasetchannel02`).

---

## 6. Problemas Conocidos y Bitácora de Incidentes

### 6.1. Problemas Activos / Recurrentes

| Fecha | Categoría | Descripción del Problema | Causa Raíz / Workaround | Estado |
| :--- | :--- | :--- | :--- | :--- |
| `2026-11-25` | `Canales` | Fallo en ciclo masivo de canales `1000071` / `1000073`. | Esquema xclientdb legacy sin columna chnumber ni funcion astrasetchannel02(jsonb,jsonb,jsonb) | `ABIERTO` |

### 6.2. Historial de Intervenciones (Bitácora)

- `2026-11-25` | `[Grupal]` | **Acción:** Ciclo masivo (`remove: true` -> `2s` -> `set-stream`) de canales `1000071` (ESPN HD) y `1000073` (ESPN 3 HD) con `xWorker/src/restart_streaming_channels.ts`. | **Resultado:** Fallo — Esquema xclientdb legacy sin columna chnumber ni funcion astrasetchannel02(jsonb,jsonb,jsonb)
