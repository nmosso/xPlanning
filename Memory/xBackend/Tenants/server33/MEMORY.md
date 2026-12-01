# MEMORY.md - Tenant `server33` (`San Martin 2`)

> **Bitácora Individual de Tenant (`xBackend`)** — Creación dinámica bajo demanda.
> **Reglas:** Máximo 200 líneas. No inventar datos (usar `Sin relevar` si no se consultó). No guardar contraseñas ni tokens en texto plano. Nomenclatura neutral (prohibido "Astra"/"Astraserver"; usar "Servidor de Transmisión" / "Encoder").
> **Protocolo e Índice:** [`Tenants/README.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/README.md)

---

## 1. Identidad y Topología Base

| Campo | Valor |
| :--- | :--- |
| **Tenant ID** | `server33` |
| **Posición (`position`)** | `33` |
| **Nombre / Ubicación** | `San Martin 2` / `San Martin 2` |
| **Dominio** | `c33.xisrv.xyz` |
| **Estado / Rol** | `enabled` / `distributor` |
| **Última Actualización** | `2026-11-25` |

- **Nodos VPN Estándar (`100.64.33.X`):**
  - Proxmox VE: `100.64.33.2:22` | xManager: `100.64.33.8:22` | Multicast: `100.64.33.2:8522` | Streamer: `100.64.33.2:8222`
  - **Desvíos de red/puertos:** Ninguno detectado en acceso SSH al Streamer (`:8222`).

---

## 2. Moduladores ISDB-T

| # | Marca / Modelo | Firmware | IP / Puerto | MUX / Canales RF | Estado / Notas |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | `Sin relevar` | `Sin relevar` | `https://{ip}:20136` (servicio registrado) | `Sin relevar` | `devices: []` en `tenants.options` |

---

## 3. IRD(s) y Fuentes de Recepción

| # | Marca / Modelo | URL / Acceso (`ird_url`) | Tuners | Satélites / Perfiles | Estado / Notas |
| :---: | :--- | :--- | :---: | :--- | :--- |
| 1 | `Sin relevar` | `http://{ip}:20135` (servicio registrado) | `Sin relevar` | `Sin relevar` | — |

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

- Proxmox VE (`100.64.33.2:22`, hostname `c81`): VMs activas `100 pfSense`, `201 WebStream` (32 GB), `301 multicast`, `401 xManager`, `500 Win11` (las `200/300/400` están `stopped`).
- Streamer (`VM 201`, `100.64.33.2:8222`): 32 GB RAM, disco `/` 97 GB (75% usado). `net0` (`ens18`, MAC `BC:24:11:07:AD:51`, `vmbr0`) tiene `link_down=1` en Proxmox. `ens19` (`192.168.2.4/24`, gw `192.168.2.1`), `ens20` (`192.168.3.4/24`), `ens21` (`172.30.0.2/24`). `tailscale0` presente pero `Logged out`.

---

## 6. Problemas Conocidos y Bitácora de Incidentes

### 6.1. Problemas Activos / Recurrentes

| Fecha | Categoría | Descripción del Problema | Causa Raíz / Workaround | Estado |
| :--- | :--- | :--- | :--- | :--- |
| `2026-11-24` | `Red` | Multicast (`100.64.33.2:8522`) perdió salida a Internet | `/etc/netplan/50-cloud-init.yaml` tenía ruta `default` vía `192.168.2.1` (`ens19`, sin WAN). Corregido en emergencia moviendo `default` a `192.168.100.1` (`ens18`) + DNS `[1.1.1.1, 8.8.8.8]`. Verificado `ping 8.8.8.8` (`28 ms`), Google `200` y heartbeat `200`. | `RESUELTO` |
| `2026-11-24` | `Red` | Streamer sin heartbeat hacia `100.64.0.42:4880` ni `panel-console.xisrv.xyz:8443` | En `server33`, `multicast` y `xmanager` salen a Internet por `ens18` (`192.168.100.1`), mientras que `192.168.2.1` no tiene salida WAN. El Streamer tiene `ens18` en estado `DOWN (NO-CARRIER)` y `gateway4: 192.168.2.1` en `ens19`. Requiere conectar `ens18` en Proxmox (o habilitar WAN en `192.168.2.1`) y ajustar gateway en Netplan. | `ABIERTO` |

### 6.2. Historial de Intervenciones (Bitácora)

- `2026-11-24` | `[Individual]` | **Acción:** Emergencia en Multicast (`100.64.33.2:8522`) sin Internet — corrección de `/etc/netplan/50-cloud-init.yaml` moviendo ruta `default` a `192.168.100.1` (`ens18`). | **Resultado:** OK — salida a Internet restablecida (`8.8.8.8` en 28 ms, HTTPS `200`, heartbeat `200`).
- `2026-11-24` | `[Grupal]` | **Acción:** Diagnóstico de solo lectura en Streamer (`100.64.33.2:8222`), Multicast (`100.64.33.2:8522`) y xManager (`100.64.33.8:22`). | **Resultado:** Causa raíz identificada — `multicast` y `xmanager` salen a Internet por `ens18` (`192.168.100.1`), pero en `streamer` la interfaz `ens18` está `DOWN (NO-CARRIER)` y su ruta por defecto apunta a `192.168.2.1` (sin salida a Internet).
- `2026-11-25` | `[Grupal]` | **Acción:** Ciclo masivo (`remove: true` -> `2s` -> `set-stream`) de canales `1000071` (ESPN HD) y `1000073` (ESPN 3 HD) con `xWorker/src/restart_streaming_channels.ts`. | **Resultado:** OK — HTTP `200->200` en `http://192.168.2.5:8010/control/` para `1000071` y `1000073`.
