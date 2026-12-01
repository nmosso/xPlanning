# Bitácoras Individuales de Tenants (`xBackend`)

Este directorio almacena de forma **dinámica** el archivo `MEMORY.md` individual de cada tenant operado en el ecosistema **xIPTV** (`xBackend`, `xWorker`, `Planning-X`).

Su objetivo es mantener una bitácora viva y técnica por cabecera/cliente con su hardware (**moduladores ISDB-T**, **IRD**), **cantidad de canales**, **características individuales** (desvíos respecto al estándar) y **problemas conocidos / historial de incidentes**.

---

## 1. Regla Fundamental: Creación Dinámica (NO Pre-crear)

- **PROHIBIDO** pre-generar archivos `MEMORY.md` para todos los tenants de `public.tenants` de forma preventiva.
- Cada archivo se crea **únicamente cuando se opera sobre ese tenant** — ya sea en una **operación individual** o dentro de una **operación grupal / por lote**.
- **Ruta canónica:**
  ```text
  Planning-X/Memory/xBackend/Tenants/<tenantid>/MEMORY.md
  ```
  - `<tenantid>` debe coincidir en minúsculas con `public.tenants.tenantid` en `postgres-xserver` (ej. `server83/MEMORY.md`).
  - Si el operador indica un número de posición (`server 83`, `pos 83`), normalizar a `server83` verificando contra `public.tenants`.
- **Plantilla obligatoria:** [`TEMPLATE_TENANT_MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/TEMPLATE_TENANT_MEMORY.md)

---

## 2. Protocolo de Operación (Individual y Grupal)

### 2.1. Antes de Operar (Lectura Obligatoria)
1. Verificar si existe `Tenants/<tenantid>/MEMORY.md` para cada tenant objetivo.
2. Si existe, **leerlo antes de intervenir** para tener presentes sus moduladores, IRD, particularidades de red/hardware y problemas recurrentes previos.

### 2.2. Durante / Al Finalizar una Operación Individual (1 tenant)
1. Si `Tenants/<tenantid>/MEMORY.md` **no existe**, crearlo dinámicamente usando [`TEMPLATE_TENANT_MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/TEMPLATE_TENANT_MEMORY.md) con los datos efectivamente relevados durante la sesión.
2. Si **ya existe**, actualizar las secciones que hayan cambiado (modulador, IRD, cantidad de canales, particularidades o problemas) y agregar una entrada en **6.2. Historial de Intervenciones** marcada como `[Individual]`.
3. Actualizar la **Tabla Índice Dinámica** al final de este archivo.

### 2.3. Durante / Al Finalizar una Operación Grupal / Por Lote (N tenants)
1. Por **cada tenant efectivamente intervenido** en el lote:
   - Crear dinámicamente su `Tenants/<tenantid>/MEMORY.md` si no existía, o actualizar el existente.
   - Registrar en **6.2. Historial de Intervenciones** la acción ejecutada marcada como `[Grupal]`, junto con el resultado específico de ese tenant (OK, desvío detectado, versión, error o timeout).
   - Si se relevaron datos de hardware (modulador, IRD), canales o particularidades durante el lote, actualizar las secciones correspondientes.
   - Si un tenant falló o estuvo inalcanzable, registrar el problema en **6.1** o **6.2** (no omitirlo).
2. Actualizar la **Tabla Índice Dinámica** al final de este archivo con todos los tenants creados o actualizados.

---

## 3. Reglas de Calidad y Seguridad

1. **Cero Datos Inventados:** Si una operación no relevó algún dato (ej. firmware del modulador o cantidad de canales), dejar explícitamente `Sin relevar`.
2. **Sin Secretos en Texto Plano:** Prohibido guardar contraseñas, claves SSH, API keys o tokens (`tsdb_token`, `syncthing_apikey`, credenciales de IRD/modulador). Indicar únicamente estado o referencia (ej. `configurado en tenants.options`).
3. **Límite de Longitud:** Máximo **200 líneas** por archivo `MEMORY.md` de tenant. Consolidar hallazgos permanentes en las secciones 2–5 y podar historial antiguo. Los logs crudos de consola pertenecen a `xWorker/logs/`.
4. **Nomenclatura Neutral (No-Astra):** Prohibido usar "Astra" o "Astraserver"; emplear "Servidor de Transmisión", "Encoder" o "Servidor de Streaming".
5. **Estados de Problemas (Política de Completitud):** Todo problema registrado en la sección 6.1 debe mantener un estado claro (`ABIERTO`, `EN SEGUIMIENTO`, `RESUELTO`, `SUSTITUIDO` o `ABANDONADO`).

---

## 4. Índice Dinámico de Tenants con Bitácora

*Esta tabla inicia vacía y se poblará automáticamente a medida que se operen tenants de forma individual o grupal.*

| Tenant ID | Posición | Nombre | Modulador(es) | IRD | Canales | Problemas Abiertos | Última Act. | Bitácora |
| :--- | :---: | :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| `server8` | `8` | Virtual Headend 01 | Sin relevar | Sin relevar | `Sin relevar` | 1 | `2026-11-25` | [`server8/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server8/MEMORY.md) |
| `server13` | `13` | Las Toscas | `IPM24C` (24 ch) | Sin relevar | `Sin relevar` | 1 | `2026-11-25` | [`server13/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server13/MEMORY.md) |
| `server15` | `15` | Server 15 | Sin relevar | Sin relevar | `Sin relevar` | 1 | `2026-11-25` | [`server15/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server15/MEMORY.md) |
| `server19` | `19` | Ibicuy | Sin relevar | Sin relevar | `Sin relevar` | 1 | `2026-11-25` | [`server19/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server19/MEMORY.md) |
| `server23` | `23` | Fraile Pintado | Sin relevar | `http://192.168.0.150:80` (tuners 1, 2, 3) | `Sin relevar` | 0 | `2026-11-25` | [`server23/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server23/MEMORY.md) |
| `server29` | `29` | Puerto Esperanza | `PM24T` (24 ch) | `http://192.168.100.135` (tuners 1, 2, 3) | `Sin relevar` | 0 | `2026-11-25` | [`server29/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server29/MEMORY.md) |
| `server31` | `31` | Caa Cati | `IPM24C` (24 ch) | `http://192.168.100.21:80` (tuners 1, 2, 3, 4, 5, 7) | `Sin relevar` | 0 | `2026-11-25` | [`server31/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server31/MEMORY.md) |
| `server33` | `33` | San Martin 2 | `Sin relevar` | `Sin relevar` | `Sin relevar` | 1 | `2026-11-25` | [`server33/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server33/MEMORY.md) |
| `server35` | `35` | Avia Terai | Sin relevar | `http://100.64.35.2:20135` (tuners 6, 2, 3) | `Sin relevar` | 0 | `2026-11-25` | [`server35/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server35/MEMORY.md) |
| `server37` | `37` | Guemes | Sin relevar | Sin relevar | `Sin relevar` | 0 | `2026-11-25` | [`server37/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server37/MEMORY.md) |
| `server41` | `41` | Paso de la Patria | Sin relevar | Sin relevar | `Sin relevar` | 1 | `2026-11-25` | [`server41/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server41/MEMORY.md) |
| `server43` | `43` | Frentones | Sin relevar | Sin relevar | `Sin relevar` | 0 | `2026-11-25` | [`server43/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server43/MEMORY.md) |
| `server47` | `47` | Junin | `ISDBT-16-ENC` (16 MUX), `ISDBT-16` | `http://100.64.47.2:20135` (5 tuners) | `Sin relevar` | 0 | `2026-11-25` | [`server47/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server47/MEMORY.md) |
| `server49` | `49` | Machagai | `IPM24C` (24 ch) | `http://192.168.100.135` (tuners 1, 2, 3, 6) | `Sin relevar` | 0 | `2026-11-25` | [`server49/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server49/MEMORY.md) |
| `server51` | `51` | Embarcacion | Sin relevar | Sin relevar | `Sin relevar` | 0 | `2026-11-25` | [`server51/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server51/MEMORY.md) |
| `server55` | `55` | Ituzaingo | `Encoder-08`, `NDS3536S` | `http://ping 192.168.30.135:80` (tuners 1, 2, 3, 4, 5, 6, 7) | `Sin relevar` | 0 | `2026-11-25` | [`server55/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server55/MEMORY.md) |
| `server57` | `57` | Salvador Mazza - Aguaray | Sin relevar | Sin relevar | `Sin relevar` | 0 | `2026-11-25` | [`server57/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server57/MEMORY.md) |
| `server59` | `59` | Corzuela | Sin relevar | `http://192.168.100.135:80` (tuners [0,1,2]) | `Sin relevar` | 0 | `2026-11-25` | [`server59/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server59/MEMORY.md) |
| `server61` | `61` | Apostoles | Sin relevar | `http://192.168.100.135:80` (tuners 1, 2, 3, 4, 5) | `Sin relevar` | 0 | `2026-11-25` | [`server61/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server61/MEMORY.md) |
| `server63` | `63` | 3 Isletas | `PM24T` (24 ch) | `http://192.168.100.135` (tuners 1, 2, 3, 4, 5) | `Sin relevar` | 0 | `2026-11-25` | [`server63/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server63/MEMORY.md) |
| `server65` | `65` | Villafañe | `NDS3536S`, `NDS3536S`, `ISDBT-16-ENC (01.03.10)` (16 ch), `NDS3306I` (16 ch) | Sin relevar | `Sin relevar` | 0 | `2026-11-25` | [`server65/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server65/MEMORY.md) |
| `server67` | `67` | San Bernardo | Sin relevar | Sin relevar | `Sin relevar` | 0 | `2026-11-25` | [`server67/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server67/MEMORY.md) |
| `server69` | `69` | Rincon de los Sauces | Sin relevar | `http://192.168.100.135` (tuners 1, 2, 3,  6) | `Sin relevar` | 0 | `2026-11-25` | [`server69/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server69/MEMORY.md) |
| `server71` | `71` | Santa Victoria - Salta | Sin relevar | Sin relevar | `Sin relevar` | 0 | `2026-11-25` | [`server71/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server71/MEMORY.md) |
| `server73` | `73` | Villa Angela | `IPM24C` (24 ch), `NDS3306I` (16 ch) | `http://192.168.100.135` (tuners 1, 2, 3, 4,  6) | `Sin relevar` | 0 | `2026-11-25` | [`server73/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server73/MEMORY.md) |
| `server75` | `75` | Las Lomitas | `IRD-16`, `ECD2416` (16 ch) | Sin relevar | `Sin relevar` | 0 | `2026-11-25` | [`server75/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server75/MEMORY.md) |
| `server77` | `77` | Espinillo | `IPM24C` (24 ch), `NDS3536S`, `NDS3536S (01.03.10)` (16 ch) | Sin relevar | `Sin relevar` | 0 | `2026-11-25` | [`server77/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server77/MEMORY.md) |
| `server79` | `79` | 25 de Mayo | `NDS3536S` (16 ch) | Sin relevar | `Sin relevar` | 0 | `2026-11-25` | [`server79/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server79/MEMORY.md) |
| `server81` | `81` | Cordoba | `NDS3306I` (16 ch) | `http://192.168.100.135` (tuners 1, 2, 3) | `Sin relevar` | 0 | `2026-11-25` | [`server81/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server81/MEMORY.md) |
| `server83` | `83` | Fontana | `IRD-16`, `ISDBT-16-ENC (51.00.16)` (16 ch) | `http://192.168.100.135` (tuners 1, 2, 3, 4) | `Sin relevar` | 0 | `2026-11-25` | [`server83/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server83/MEMORY.md) |
| `server85` | `85` | San Martin Chaco | `SDC2416`, `NDS3536S`, `IPM24C` (24 ch) | `http://192.168.100.135` (tuners 1, 2, 3) | `Sin relevar` | 0 | `2026-11-25` | [`server85/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server85/MEMORY.md) |
| `server89` | `89` | Pampa del Infierno | `IRD-16`, `IPM24C` (24 ch) | Sin relevar | `Sin relevar` | 0 | `2026-11-25` | [`server89/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server89/MEMORY.md) |
| `server91` | `91` | Ituzaingo (Obercom) | `IRD-16`, `NDS3306I` (24 ch) | `http://10.50.61.11:80` (tuners 1, 2, 3, 4, 5) | `Sin relevar` | 0 | `2026-11-25` | [`server91/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server91/MEMORY.md) |
| `server93` | `93` | Pampa de los Guanacos | Sin relevar | `http://192.168.100.135` (tuners 1, 2, 3) | `Sin relevar` | 0 | `2026-11-25` | [`server93/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server93/MEMORY.md) |
| `server97` | `97` | Villa Ocampo | `IRD-16`, `SFT3306I-20 (14.64.14)` (20 ch) | `http://192.168.100.135` (tuners 1, 2, 3, 4, 5) | `Sin relevar` | 0 | `2026-11-25` | [`server97/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server97/MEMORY.md) |
| `server99` | `99` | Arenales | `IRD-16`, `NDS3306I` (16 ch) | `http://192.168.100.135` (tuners 1, 2, 3, 4, 5) | `Sin relevar` | 0 | `2026-11-25` | [`server99/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server99/MEMORY.md) |
| `server101` | `101` | San Estanislao | `IRD-16`, `ISDBT-16-ENC (01.00.33)` (16 ch), `ISDBT-16-ENC (01.00.33)` (8 ch) | `http://192.168.100.135` (tuners 1, 2, 3, 4, 5) | `Sin relevar` | 0 | `2026-11-25` | [`server101/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server101/MEMORY.md) |
| `server103` | `103` | Du Gratti | `IRD-16`, `SFT3306I-20 (14.64.14)` (20 ch) | `http://192.168.100.135:80` (tuners [0,1,2]) | `Sin relevar` | 0 | `2026-11-25` | [`server103/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server103/MEMORY.md) |
| `server105` | `105` | Pila Bs. As. | `IRD-16`, `SFT3306I-20 (14.64.14)` (20 ch) | `http://192.168.100.135` (tuners 1, 2, 3) | `Sin relevar` | 0 | `2026-11-25` | [`server105/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server105/MEMORY.md) |
| `server109` | `109` | Bolivar | `IPM24C` (16 MUX) | `ECD2416` | `Sin relevar` | 0 | `2026-11-24` | [`server109/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server109/MEMORY.md) |
| `server111` | `111` | Lujan de Cuyo | `IMP24C-VIRTUAL` (20 MUX) | `IRD-16` | `Sin relevar` | 0 | `2026-11-25` | [`server111/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server111/MEMORY.md) |
| `server113` | `113` | Aguaray II | Sin relevar | Sin relevar | `Sin relevar` | 0 | `2026-11-25` | [`server113/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server113/MEMORY.md) |
| `server115` | `115` | Santiago Barrio | Sin relevar | Sin relevar | `Sin relevar` | 1 | `2026-11-25` | [`server115/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server115/MEMORY.md) |
| `server117` | `117` | newclient | Sin relevar | Sin relevar | `Sin relevar` | 1 | `2026-11-25` | [`server117/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server117/MEMORY.md) |
| `server119` | `119` | newclient119 | Sin relevar | Sin relevar | `Sin relevar` | 1 | `2026-11-25` | [`server119/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server119/MEMORY.md) |
| `server121` | `121` | newclient121 | Sin relevar | Sin relevar | `Sin relevar` | 1 | `2026-11-25` | [`server121/MEMORY.md`](file:///d:/Projects/DEV/xIPTV/Planning-X/Memory/xBackend/Tenants/server121/MEMORY.md) |
