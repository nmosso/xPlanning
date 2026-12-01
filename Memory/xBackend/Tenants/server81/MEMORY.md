# MEMORY.md - Tenant `server81` (`Cordoba`)

> **Bitácora Individual de Tenant (`xBackend`)** — Creación dinámica bajo demanda.
> **Reglas:** Máximo 200 líneas. No inventar datos (usar `Sin relevar` si no se consultó). No guardar contraseñas ni tokens en texto plano. Nomenclatura neutral (usar "Servidor de Transmisión" / "Encoder").
> **Protocolo e Índice:** [`Tenants/README.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/README.md)

---

## 1. Identidad y Topología Base

| Campo | Valor |
| :--- | :--- |
| **Tenant ID** | `server81` |
| **Posición (`position`)** | `81` |
| **Nombre / Ubicación** | `Cordoba` / `Cordoba` |
| **Dominio** | `c81.xisrv.xyz` |
| **Estado / Rol** | `enabled` / `distributor` |
| **Última Actualización** | `2026-11-25` |

- **Nodos VPN Estándar (`100.64.81.X`):**
  - Proxmox VE: `100.64.81.2:22` | xManager: `100.64.81.8:22` | Multicast: `100.64.81.2:8522` | Streamer: `100.64.81.2:8222`
  - **Desvíos de red/puertos:** `Ninguno relevado`

---

## 2. Moduladores ISDB-T

| # | Marca / Modelo | Firmware | IP / Puerto | MUX / Canales RF | Estado / Notas |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | `NDS3306I` (ISDBT NDS3306I) | `Sin relevar` | `http://192.168.80.199/` (NAT `:20136`) | 16 canales (según `tenants.options`) | `verified` (actualizado `2026-08-28`) |

---

## 3. IRD(s) y Fuentes de Recepción

| # | Marca / Modelo | URL / Acceso (`ird_url`) | Tuners | Satélites / Perfiles | Estado / Notas |
| :---: | :--- | :--- | :---: | :--- | :--- |
| 1 | `Sin relevar` | `http://192.168.100.135` (NAT `:20135`) | `1, 2, 3` | `Sin relevar` | Según `tenants.options` |

---

## 4. Inventario de Canales y Servicios

*Último relevamiento: `2026-11-25` (parcial — solo canales ESPN consultados)*

| Categoría | Cantidad | Detalle / Notas |
| :--- | :---: | :--- |
| **Canales Live** | `Sin relevar` | Confirmados activos en `encoder10` (`http://192.168.2.5:8010/control/`): `1000071` ESPN HD (`17.3`), `1000073` ESPN 3 HD (`17.5`) |
| **Canales 24/7 (FAST)** | `Sin relevar` | — |
| **Canales Locales** | `Sin relevar` | — |
| **Total Canales Activos** | `Sin relevar` | — |

- **Softcam (`ks*`):** `ks3.x1234.xyz` (`KS3`, actualizado `2026-10-19`)
- **Syncthing (carpetas / peers):** API key configurada en `tenants.options`
- **VOD (Movies / TvShows):** `Sin relevar`

---

## 5. Características Individuales y Particularidades

- `Sin particularidades registradas aún.`

---

## 6. Problemas Conocidos y Bitácora de Incidentes

### 6.1. Problemas Activos / Recurrentes

*Sin problemas abiertos registrados.*

### 6.2. Historial de Intervenciones (Bitácora)

- `2026-11-25` | `[Individual]` | **Acción:** Prueba piloto de reinicio/actualización (`set-stream` vía `astrasetchannel02`) de canales `1000071` (ESPN HD) y `1000073` (ESPN 3 HD) con `xWorker/src/restart_streaming_channels.ts` | **Resultado:** OK — HTTP `200` (`{"set-stream": "ok"}`) en `http://192.168.2.5:8010/control/` para ambos canales.
