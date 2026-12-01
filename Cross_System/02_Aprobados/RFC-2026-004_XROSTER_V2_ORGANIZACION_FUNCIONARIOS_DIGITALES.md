# Request For Comments (RFC): Replanificación `xRoster v2` — Organización de Funcionarios Digitales

| Metadato | Detalle |
| :--- | :--- |
| **RFC ID:** | `RFC-2026-004` |
| **Sistema(s):** | `Cross_System` (`xRoster` [rediseño Core v2], `cpanel-roster`, `xBackend` [forward existente], `xWorker`, `xDevices`, `Planning-X`) |
| **Estado:** | `Aprobado` |
| **Fecha:** | 2026-11-30 |
| **Autor(es):** | Lead Architect (`Planning-X`) |
| **Supera a:** | [`RFC-2026-003`](file:///d:/Projects/DEV/xIPTV/Planning-X/Cross_System/02_Aprobados/RFC-2026-003_ARQUITECTURA_EQUIPO_AGENTES_XROSTER.md) (mantiene infraestructura base; rediseña el Core de agentes de raíz) |

---

## 1. Resumen (Abstract)

Define la replanificación estructural de **`xRoster` (v2)**: el salto desde un esquema de agentes reactivos comandados por chat hacia una **organización de 8 Funcionarios Digitales** estructurada por **niveles de función**, **Hojas de Funciones (`ROLE.md`)**, **Skills efectivas híbridas (`SKILL.md` + herramientas tipadas con RBAC)**, **operación periódica semi-autónoma** y **trabajo colaborativo mediante Órdenes de Trabajo (`work_orders`)**.

La arquitectura introduce cuatro pilares de gobernanza aprobados por Dirección:
1. **Gerencia Operativa consolidada en `Jarvis` (N1):** Único enlace ejecutivo con Dirección (Humano), evitando capas redundantes.
2. **Matriz de Riesgo y Aprobación Humana (`Risk Gate`):** Toda decisión con riesgo operativo, de negocio o de seguridad requiere análisis explícito de riesgo y aprobación exclusiva del operador humano.
3. **Seguridad Continua y Veto Preventivo (`Cerverus` — CISO):** Nuevo funcionario de Nivel 2 dedicado a auditoría de seguridad, detección de intrusiones/malas configuraciones y dictamen de seguridad previo en cambios de alto riesgo.
4. **Gobierno Presupuestario 80/20 con Reserva Intangible (`Axelrod` — Contralor):** `7%` base asignado a cada uno de los 8 funcionarios (`56%`) + `24%` de fondo flexible operativo (= `80%` operativo) + **`20%` de reserva intangible para emergencias**, con alertas tempranas de agotamiento desde el `75%`.

---

## 2. Motivación y Contexto

La Fase 1 de `xRoster` (`RFC-2026-003` / `REQ-2026-012`) validó la conectividad (WhatsApp War Room, `xrosterdb`, `cpanel-roster`, `ProviderRouter`), pero el modelo actual resulta semi-obsoleto para una operación autónoma real:
- **Modelo reactivo centrado en chat:** Salvo el polling de `Sentinel`, los agentes solo actúan cuando el humano escribe un comando manual; no tienen jornada, agenda ni objetivos continuos.
- **Sin estructura organizacional ni trabajo conjunto:** No existe un mecanismo formal para que un agente detecte un problema, abra una orden de trabajo a otro especialista y haga seguimiento hasta el cierre.
- **Prompts monolíticos en código:** Las responsabilidades y procedimientos no están desacoplados en Hojas de Funciones ni Skills reutilizables y auditables.
- **Sin gobierno presupuestario duro ni rol CISO:** `quota_usage_ledger` registra consumo, pero no impone presupuestos por funcionario, no protege una reserva de emergencia contra bucles autónomos ni existe un funcionario dedicado a auditar la seguridad del ecosistema.

---

## 3. Constitución del Proyecto (`xRoster v2` — SDD Fase 1)

1. **Funcionarios con cargo y límites:** Cada uno de los 8 agentes opera bajo una Hoja de Funciones (`ROLE.md`) que define nivel jerárquico, responsabilidades, herramientas permitidas y presupuesto.
2. **Skills híbridas (Declarativo + Código Seguro):** Los procedimientos viven en `SKILL.md` versionados en Git; la ejecución real pasa exclusivamente por herramientas tipadas con whitelist RBAC en TypeScript.
3. **Determinismo antes que LLM (`0 tokens` en reposo):** Toda rutina periódica ejecuta primero un *pre-check* determinista en código; solo invoca al LLM si existe trabajo real o anomalía verificada.
4. **Riesgo aprobado solo por el Humano:** Ningún funcionario ni jefe digital puede auto-aprobar acciones de Riesgo Medio o Alto (`L1`/`L1+`); requieren análisis de riesgo explícito y confirmación humana.
5. **Seguridad independiente (`Cerverus` CISO):** `Cerverus` audita seguridad en modo `L0` y posee veto preventivo (eleva a revisión humana) sobre acciones o hallazgos con riesgo de seguridad, sin poder ejecutar cambios directos en producción.
6. **Prohibiciones duras (`L2`):** Mensajes a grupos de clientes, borrados destructivos de BD/VMs y shell libre permanecen prohibidos en código, sin excepción.
7. **Colaboración estructurada y finita:** Los funcionarios colaboran mediante `work_orders` tipadas en `xrosterdb` con límite duro de traspasos (`max_hops`) y turnos (`max_llm_turns`) para impedir bucles infinitos.
8. **Presupuesto 80/20 intangible:** `56%` base (`7%` × 8 funcionarios) + `24%` fondo flexible operativo (`80%` total operativo); el `20%` restante es reserva de emergencia protegida por código (`BudgetGuard`) y vigilada por `Axelrod` con alertas tempranas.
9. **Dirección sin ruido:** El trabajo diario inter-agentes queda trazado en `xrosterdb`/`cpanel-roster`; a WhatsApp War Room solo llegan el resumen ejecutivo diario de `Jarvis`, aprobaciones de riesgo (`L1`/`L1+`), incidentes críticos `P0` (incluyendo seguridad) y alertas de `Axelrod` ≥ 75%.
10. **Infraestructura portable y motor Claude Code:** Un único servicio Node.js 22 + TS en Docker + PostgreSQL `xrosterdb` + `cpanel-roster` (sin `xProxy` ni frameworks multi-agente externos), programado por **Claude Code** bajo TDD (L1/L2/L3) y regla UI/mensajes neutros (No-Astra).

---

## 4. Propuesta Técnica Detallada

### 4.1. Organigrama y Niveles de Función (8 Funcionarios + Dirección)

```
                ┌──────────────────────────────────────────────────────┐
                │        NIVEL 0 — DIRECCIÓN GENERAL (HUMANO)          │
                │    Estrategia · Gate de Riesgo · Reserva 20%         │
                └──────────────────────────┬───────────────────────────┘
                                           │ WhatsApp War Room / cpanel-roster
                                           ▼
                ┌──────────────────────────────────────────────────────┐
                │       NIVEL 1 — GERENCIA OPERATIVA & ENLACE          │
                │     [Jarvis] Jefe de Gabinete / Gerente Operativo    │
                └─────┬───────────────┬──────────────┬────────────┬────┘
                      │               │              │            │
       ┌──────────────▼──┐  ┌─────────▼──────┐  ┌────▼─────────┐  ┌▼──────────────┐
       │ N2 — OPERACIÓN  │  │ N2 — CONTRALOR │  │ N2 — ARQ.    │  │ N2 — CISO     │
       │ [Atlas]         │  │ [Axelrod]      │  │ [Shikamaru]  │  │ [Cerverus]    │
       │ Jefe Operaciones│  │ Contador de    │  │ Arquitecto   │  │ Oficial de    │
       │ & PM (Backlog)  │  │ Recursos IA    │  │ Jefe & SDD   │  │ Seguridad     │
       └────────┬────────┘  └────────────────┘  └────┬─────────┘  └───────┬───────┘
                │             (Audita cuotas         │            (Audita seguridad
                │              de los 8)             │             y dictamina L1+)
       ┌────────▼────────────────────────────────────▼────────────────────▼───────┐
       │  NIVEL 3 — ESPECIALISTAS OPERATIVOS                                      │
       │  [Sentinel] QoS & Monitoreo 24/7                                         │
       │  [Tank]     Infraestructura, Cabeceras & Hardware ISDB-T                 │
       │  [Skipper]  Releases, Migraciones & Rollbacks                            │
       └──────────────────────────────────────────────────────────────────────────┘
```

| Funcionario | Nivel | Rol Organizacional | Presupuesto Base | Reporta a | Rutinas Periódicas Base |
| :--- | :---: | :--- | :---: | :--- | :--- |
| **Jarvis** | **N1** | Gerente Operativo & Enlace con Dirección | **7%** | Dirección (Humano) | Digest ejecutivo diario, gestión de aprobaciones de riesgo, atención a órdenes directas |
| **Atlas** | **N2** | Jefe de Operaciones & PM | **7%** | Jarvis | Revisión de `incident_tickets`, seguimiento de SLAs, desbloqueo de `work_orders`, cierre integral |
| **Axelrod** | **N2** | Contralor / Contador de Recursos IA | **7%** | Jarvis *(alerta directa si riesgo ≥75%)* | Auditoría horaria de *burn-rate*, proyección de agotamiento, gestión del fondo flexible (24%) y reserva (20%) |
| **Shikamaru** | **N2** | Arquitecto Jefe & Planificación SDD | **7%** | Jarvis | Sincronización `Planning-X`, revisión de borradores, propuestas de mejora en ventanas de capacidad ociosa |
| **Cerverus** | **N2** | **CISO / Oficial de Seguridad** | **7%** | Jarvis *(escalamiento `P0` directo a Dirección)* | Auditoría de accesos fallidos (`401`/`429`), chequeo TLS/Nginx/puertos/credenciales expuestas, revisión de cumplimiento RBAC/L2 y dictamen en cambios `HIGH` (`L1+`) |
| **Sentinel** | **N3** | Especialista de Monitoreo & QoS | **7%** | Atlas | Polling determinista continuo (Redis/InfluxDB/IRD/Proxmox), correlación de degradaciones y apertura de `work_orders` |
| **Tank** | **N3** | Especialista de Infraestructura & Hardware | **7%** | Atlas | Chequeo preventivo de cabeceras/moduladores, diagnóstico profundo de `work_orders` de `Sentinel` y remediaciones de `Cerverus` |
| **Skipper** | **N3** | Especialista de Releases & Despliegues | **7%** | Atlas | Verificación de repos/branches, preparación de checklists de release, migraciones y smoke tests bajo `Risk Gate` |

---

### 4.2. Modelo Híbrido de Hojas de Funciones y Skills Efectivas (`R3: A`)

Cada funcionario se define mediante artefactos declarativos versionados en Git dentro de `xRoster/org/`:

```
xRoster/org/
├── org_chart.yaml                  # Organigrama (8 roles), jerarquía, delegación y presupuesto 56/24/20
├── roles/
│   ├── jarvis/ROLE.md              # Hoja de Funciones (YAML frontmatter + responsabilidades, KPIs)
│   ├── atlas/ROLE.md
│   ├── axelrod/ROLE.md
│   ├── shikamaru/ROLE.md
│   ├── cerverus/ROLE.md            # Hoja de Funciones CISO
│   ├── sentinel/ROLE.md
│   ├── tank/ROLE.md
│   └── skipper/ROLE.md
└── skills/
    ├── qos-triage/SKILL.md
    ├── headend-diagnostics/SKILL.md
    ├── budget-forecast/SKILL.md
    ├── security-audit/SKILL.md     # Skill principal de Cerverus (logs auth, TLS, puertos, RBAC)
    ├── risk-security-review/SKILL.md # Dictamen de seguridad de Cerverus para acciones L1+
    ├── executive-digest/SKILL.md
    ├── incident-coordination/SKILL.md
    ├── sdd-spec-review/SKILL.md
    └── release-preflight/SKILL.md
```

**Contrato de seguridad (RBAC en código):**
- El frontmatter de cada `ROLE.md` declara `skills`, `allowed_tools`, `routines`, `budget_share_pct: 7` y `max_risk_autonomous: "LOW"`.
- El `ToolRegistry` de TypeScript valida **en tiempo de ejecución** que el funcionario tenga permiso explícito para invocar cada herramienta. Ningún prompt ni `SKILL.md` puede escalar privilegios por fuera del `ToolRegistry`.

---

### 4.3. Motor de Trabajo Periódico, Colaboración y Matriz de Riesgo

```
[Scheduler / Cron] ──▶ [Pre-check Determinista (0 tokens)] ──(sin trabajo)──▶ Fin
        │
        │ (hay trabajo / evento / work_order)
        ▼
[BudgetGuard (Axelrod 56/24/20)] ──(sin cupo y no P0)──▶ Pospone + Log
        │
        ▼
[Agent Runtime: ROLE.md + SKILL.md + Contexto WorkOrder]
        │
        ▼
[Acción propuesta] ──▶ [Risk Assessment Engine (+ Dictamen Cerverus en HIGH)]
                           ├── LOW (L0)         ──▶ Ejecuta + Registra en xrosterdb
                           ├── MEDIUM/HIGH (L1) ──▶ Crea Risk Approval + Notifica Humano (Jarvis)
                           └── PROHIBITED (L2)  ──▶ Bloqueo duro + Alerta a Cerverus/Auditoría
```

#### Matriz de Riesgo (`Risk Assessment Gate` — `R2`)
Toda acción con efecto modificador o decisión no trivial evalúa **5 dimensiones**:
1. **Impacto operativo:** ¿Afecta transmisión en vivo, cabeceras, Proxmox o `xBackend`?
2. **Reversibilidad:** ¿Existe rollback inmediato y verificado?
3. **Exposición externa:** ¿Puede impactar clientes/tenants o datos persistentes?
4. **Riesgo de seguridad (revisado por `Cerverus` en `HIGH`):** ¿Toca credenciales, puertos, firewall, permisos o superficie expuesta?
5. **Impacto presupuestario:** ¿Requiere fondo flexible o reserva del 20%?

| Nivel de Riesgo | Autorización | Ejemplos |
| :--- | :--- | :--- |
| **`LOW` (`L0`)** | Autónomo del funcionario (dentro de su `ROLE.md`) | Consultas RO, auditorías de `Cerverus`, correlacionar alertas, crear/actualizar `work_orders`, redactar borradores en rama `docs/`, generar reportes |
| **`MEDIUM` (`L1`)** | **Solo Humano** (confirmación con ficha de riesgo) | Reinicio de servicio/contenedor no crítico, ajuste controlado en cabecera/modulación, reasignación extraordinaria de presupuesto |
| **`HIGH` (`L1+`)** | **Solo Humano** (confirmación con plan de rollback + dictamen de seguridad de `Cerverus`) | Despliegue en producción (`Skipper`), migraciones SQL, cambios de red/Nginx/firewall, reinicio de host Proxmox, desbloqueo manual de reserva |
| **`PROHIBITED` (`L2`)** | **Bloqueado en código** (inaprobable + incidente a `Cerverus`) | Enviar mensajes a WhatsApp de clientes, `DROP/TRUNCATE/DELETE` masivo, shell arbitrario, exfiltración de secretos |

#### Ejemplo de Trabajo Conjunto con `Cerverus`
1. `Cerverus` (pre-check determinista cada 15 min) detecta un pico de intentos `401/429` o un certificado TLS a <10 días de vencer → abre `WO-1055` (`priority: P1`, asignada a `Tank`, copia a `Atlas`).
2. `Tank` diagnostica (`L0`) y prepara la acción de remediación (`MEDIUM`/`HIGH`) → `Cerverus` valida que no queden puertos ni secretos expuestos → `Jarvis` presenta la ficha de riesgo al Humano para aprobación.
3. Si `Cerverus` detecta un evento crítico de intrusión o fuga (`P0`), escala de inmediato a WhatsApp War Room vía `Jarvis`.

---

### 4.4. Gobierno Presupuestario (`56% + 24% + 20%`) y Rol de Contador (`Axelrod` — `R2`, `R6`)

Por cada proveedor (`gemini`, `claude`) y ventana móvil (`5h` y `24h`):

| Tramo | Porcentaje | Regla de Uso |
| :--- | :---: | :--- |
| **Cuota Base Asignada** | **56%** (`7%` × 8 funcionarios) | Cada funcionario tiene garantizado su `7%` inicial para observar consumos reales antes de ajustar pesos en `cpanel-roster`. |
| **Fondo Flexible Operativo** | **24%** | Administrado por `Axelrod` para absorber picos legítimos de funcionarios con mayor demanda temporal (sin tocar jamás la reserva). |
| **Reserva de Emergencia** | **20%** | **Intangible por código (`BudgetGuard`).** Solo utilizable para incidentes `P0` críticos (operación o seguridad) o comando explícito de Dirección (Humano). |

**Alertas Tempranas de `Axelrod` (Contralor):**
- **60% global:** Aviso preventivo en `cpanel-roster` con detalle de *burn-rate* por funcionario.
- **75% global:** **Alerta a WhatsApp War Room (`Jarvis` → Dirección)** avisando riesgo de agotamiento presupuestario, proyección de tiempo restante y top consumidores.
- **80% global (100% del pool operativo):** `BudgetGuard` activa **Modo Contención** (pausa automática de rutinas `P2/P3`, protege el `20%` de reserva) y `Axelrod` notifica formalmente el estado.

---

### 4.5. Política de Canales (Confirmada — `R3`)

- **WhatsApp War Room (solo 4 categorías):**
  1. Resumen ejecutivo diario de `Jarvis`.
  2. Solicitudes del **Gate de Riesgo (`L1`/`L1+`)** que requieren aprobación humana.
  3. Incidentes críticos **`P0`** (operativos de `Sentinel`/`Tank` o de seguridad de `Cerverus`).
  4. Alertas presupuestarias de **`Axelrod`** a partir del **75%** de consumo.
- **`cpanel-roster` (`https://roster.xisrv.xyz:8443/`):**
  - Toda la actividad inter-agentes (`work_orders`, handoffs), ejecuciones de rutinas (`routine_runs`), hallazgos `L0` de `Cerverus`, avisos preventivos de `Axelrod` (<75%), organigrama interactivo y ajuste dinámico de presupuestos por funcionario.

---

### 4.6. Esquema de Datos Base en `xrosterdb` (Evolución Limpia)

- `staff_profiles` — Los 8 funcionarios, nivel, `budget_share_pct` (default `7`), estado (`active`/`paused`/`throttled`) y hash/versión de `ROLE.md`.
- `work_orders` — Órdenes de trabajo inter-agentes (`id`, `code`, `created_by`, `assigned_to`, `priority`, `status`, `hop_count`, `max_hops`, `payload JSONB`, `result JSONB`, índices GIN/B-Tree).
- `work_order_events` — Bitácora inmutable de handoffs, dictámenes de `Cerverus` y transiciones de estado.
- `routine_runs` — Historial de ejecuciones periódicas (`routine_id`, `agent_id`, `precheck_passed`, `llm_invoked`, `tokens_used`, `status`, `duration_ms`).
- `risk_approvals` — Evolución de `action_approvals` con `risk_level`, `risk_analysis JSONB`, `security_review JSONB` (dictamen `Cerverus`), `work_order_id` y TTL.
- `budget_policies` + `quota_usage_ledger` (existente) — Presupuestos `56/24/20`, marca `is_emergency_reserve` y registro de alertas de `Axelrod`.

---

### 4.7. Impacto en Doctrinas Fundamentales

- **Filtro Británico (*Keep it Plain*):** `Jarvis` consolida Nivel 1 (sin agente extra). Un solo servicio Node.js/TS + `xrosterdb` (`FOR UPDATE SKIP LOCKED`), sin Redis Streams/RabbitMQ ni frameworks multi-agente externos. Presupuesto inicial uniforme (`7%` c/u) para medir antes de optimizar.
- **Filtro Alemán (*Gründlichkeit*):** Contratos estrictos en `ROLE.md` validados *fail-fast* al arranque, separación dura entre conocimiento declarativo (`SKILL.md`) y permisos (`ToolRegistry` RBAC), esquema relacional tipado con índices GIN/B-Tree.
- **Filtro Ruso (*Nadezhnost*):** Pre-checks deterministas (`0 tokens`), `max_hops` y `max_llm_turns` anti-bucle, `BudgetGuard` fail-closed protegiendo la reserva del `20%`, vigilancia independiente de `Cerverus` (CISO) y pruebas L1/L2/L3 obligatorias por ola.

---

## 5. Alternativas Consideradas y Rechazadas

- **Alternativa A — 9no agente "Gerente General" separado de `Jarvis`:** Rechazada (`R1`, Filtro Británico). `Jarvis` asume Nivel 1.
- **Alternativa B — Frameworks multi-agente externos (CrewAI / AutoGen / LangGraph):** Rechazada por opacidad, consumo descontrolado de tokens y pérdida de determinismo en cuotas y seguridad.
- **Alternativa C — Parchear el código reactivo de Fase 1:** Rechazada (`R5`). Se reconstruye el Core v2 limpiamente reutilizando Docker, `xrosterdb`, forward en `xBackend` y base de `cpanel-roster`.

---

## 6. Estrategia de Migración y Transición (Implementación Gradual — `R2`)

| Ola | Alcance | Qué entra en operación |
| :--- | :--- | :--- |
| **Ola 1 — Núcleo Organizacional & Presupuesto** | Rediseño Core v2: cargador de `org_chart.yaml` + los 8 `ROLE.md` + `SKILL.md` base, `ToolRegistry` con RBAC, motor de `work_orders`, `Scheduler` con pre-checks deterministas, `Risk Assessment Gate` y **`BudgetGuard` (56/24/20)** + migración `xrosterdb`. | Infraestructura organizacional completa y verificada por tests L1/L2/L3; sin cortar operación actual. |
| **Ola 2 — Gerencia, Contraloría y Guardia (`Jarvis` + `Axelrod` + `Sentinel`)** | `Jarvis` N1 (digest diario + Gate de Riesgo), **`Axelrod`** N2 (contralor 56/24/20 + alertas ≥75%), `Sentinel` N3 en `ROLE.md` + apertura automática de `work_orders`. Vistas nuevas en `cpanel-roster` (Organigrama, Presupuesto 56/24/20, Work Orders). | Operación periódica protegida por presupuesto desde el día 1. |
| **Ola 3 — Operaciones, Infra, Planificación y Seguridad (`Atlas` + `Tank` + `Shikamaru` + `Cerverus`)** | `Atlas` N2 (backlog/SLAs), `Tank` N3 (diagnóstico colaborativo + `Risk Gate`), `Shikamaru` N2 (SDD en capacidad ociosa), **`Cerverus`** N2 (CISO: auditorías periódicas + dictamen de seguridad en `L1+` + alertas `P0`). | Organización colaborativa completa con seguridad continua. |
| **Ola 4 — Releases Controlados (`Skipper`)** | `Skipper` N3 con skills de preflight, migraciones y smoke tests bajo `Risk Gate` `HIGH` (`L1+` con plan de rollback + visto bueno de `Cerverus`). | Los 8 funcionarios operando al 100% en producción. |
