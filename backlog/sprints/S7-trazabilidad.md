# S7 · Auditoría de trazabilidad

> `traceability-auditor` · `/sprint-close S7` · 2026-11-29 · rama `sprint/S7-close` sobre `main` 3bdea483 (#447 mergeado). Incluye los 2 changes archivados el 2026-11-29 (`openspec/changes/archive/2026-11-29-l1d-316-langgraph-upgrade`, sin deltas, y `2026-11-29-l1d-329-segundo-loop-ac9-reporte`, con su delta de `ai-evaluation` fusionado en `openspec/specs/`), sin commit todavía.
>
> - `openspec validate --specs --strict`: 32/32.
> - `openspec validate --changes --strict`: 14/14 (los 13 `movido-S8` y el aparcado `l1d-205`).
> - Capabilities nuevas: ninguna.
>
> Insumos: [`S7-plan.md`](S7-plan.md), `S7-status.md` (ignorado por git), [`S7-refinamiento.md`](S7-refinamiento.md), [`S7-deuda.md`](S7-deuda.md) (D7-01…D7-32), los reportes de la corrida base B ([`ANALISIS.md`](../../reports/eval/s7-corrida-base-b/ANALISIS.md) y [`DECISIONES.md`](../../reports/eval/s7-corrida-base-b/DECISIONES.md), DB-1…DB-12), `docs/process/definition-of-done.md` («Historia cerrada»), `backlog/features/*.md`, `docs/PRD.md` v1.4 §17–§18, los PR #422…#436 y #441…#447, _code scanning_, Dependabot y Linear (OncoLens-1, hito «Sprint 7»).
>
> La matriz completa se regeneró en [`../03-trazabilidad.md`](../03-trazabilidad.md) con el método del S4 al S6, reimplementado en un script. Sobre la base del S6 (`bb704311`) el script reproduce la presencia de spec y de test de **todos** los IDs y el número de escenarios (1822 y 86); los conteos por ID difieren en un ±1 % típico.
>
> Las decisiones ya tomadas no cuentan como huecos nuevos: los traslados con destino (D7-xx, H-n, «entrega 2/3»), la opción A de D5 para L1D-331 (usuario, 2026-11-26), la opción B de adopción del contexto de L1D-337 (usuario, 2026-11-26), el corpus por familia `[S7 resp. 10]`, los umbrales calibrados como brazo de F `[S7 resp. 11]`, el `422` de `/case/summary` a D7-01 `[S7 resp. 12]` y el aparcado de `l1d-205` `[S7 resp. 16]`.
>
> **Evaluación real del S7:** solo la corrida base B (2026-11-24…26, `main` 33ae47db, `no_validada`), con sus reportes versionados en `reports/eval/s7-corrida-base-b/` (#441). **La corrida final F no se ejecutó**: la lanza el humano. Casi todo lo que queda abierto en el sprint depende de ella.

## 1. Resumen del sprint

**Criterio de Done.** Se aplica la «Historia cerrada» de la DoD: AC verificados, CI en verde (0 fallos, 0 pendientes y 0 alertas), PR mergeado, `tasks.md` conciliado (cada tarea en `[x]` con evidencia o con su ID destino) y change archivado.

**CI y alertas:**

- La CI de `main` está en verde en 3bdea483 (`CI`, `E2E`, `Push on main` y `Scheduled`).
- _Code scanning_: 0 alertas abiertas.
- **Dependabot: 0 alertas abiertas.** La #9 (`langgraph`) quedó `fixed` el 2026-11-23 a las 04:14 con #422 (L1D-316), y la #8 (`minimatch`) sigue `fixed`. Esto cierra el hueco B2 del S6. Quedan abiertos 4 PR de Dependabot (#437…#440), que son actualizaciones, no alertas.

**Cierre:** **2 de las 17 historias comprometidas están cerradas (11,8 %, meta ≥ 80 %)**: L1D-316 y L1D-329, con 3 de los ≈ 40 puntos de trabajo real del plan.

La meta no se alcanza por una causa principal: el plan pone la **corrida final F** y las **decisiones humanas H-x** al final de 11 de las 13 historias que siguen abiertas, y F no se ejecutó. El código de todas ellas está mergeado con Gate 2 y CI en verde; lo que falta es medición, conciliación o decisión. Las otras dos (L1D-234, DEC-07, y L1D-125, DEC-11) no tienen change: DEC-07 se decide con el reporte de F y DEC-11 espera la firma de un oncólogo.

Todas las historias abiertas quedan `movido-S8`: L1D-113, 116, 119, 126, 246, 299, 326, 331, 333, 334, 335, 336 y 337.

### Cadena por historia

Formato de la columna AC: «AC con escenario (en `openspec/specs/` o, si el change sigue abierto, en su delta) · AC con test con su tag (n.º de tests)». El total de tareas cuenta las `[x]` sobre el total; todas las que siguen abiertas tienen destino (H-n, D-nn o «entrega 2/3»).

| L1D     | US                | Change (tareas)                                                                              | AC (esc. · test)                                                                                                                                                                                                        | FR · RN · AC/M del PRD                                        | PR del S7                                       | Linear (antes → después)               |
| ------- | ----------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- | ----------------------------------------------- | -------------------------------------- |
| L1D-316 | US-259 (residual) | `2026-11-29-l1d-316-langgraph-upgrade` (11/11; sin deltas)                                   | 8/8 en `patient-chat` (del S6) · 8/8 (12); suite de `rag-orchestrator` con 1.2.14: 5109 _passed_                                                                                                                        | RN-04, 11, 22, 24 · SEG-13                                    | #422 (Gate 2: privacy PASS)                     | In Review → **Done**                   |
| L1D-329 | US-271 (residual) | `2026-11-29-l1d-329-segundo-loop-ac9-reporte` (13/13; 2.2, 2.3, H-1 y H-2 conciliadas con B) | 10/10 · 10/10 (42); **AC-9 con 6 escenarios y 10 tests** (`test_contextual_aceptacion.py`, 60 _passed_ en local el 2026-11-29) y reporte en `reports/eval/s7-corrida-base-b/l1d-329-segundo-loop-ac9-reporte.{json,md}` | FR-09 · RN-02, 11, 22, 27                                     | #428 (Gate 2: privacy PASS, design PASS)        | In Review → **Done**                   |
| L1D-334 | US-276            | `l1d-334-diagnostico-etapas-recuperacion` **abierto** (13/17)                                | 4/4 en el delta · 4/4 (5)                                                                                                                                                                                               | FR-09, 20 · AC-T5.3                                           | #423                                            | In Review → In Review                  |
| L1D-126 | US-121            | `l1d-126-criterios-aplicabilidad-catalogo` **abierto** (47/52)                               | 5/5 en el delta · 5/5 (60)                                                                                                                                                                                              | FR-25 · RN-28, 29 · AC-04.5, 08.1                             | #424 (parte A), #443 (parte B, catálogo 1.11.0) | In Review → In Review                  |
| L1D-119 | US-120            | `l1d-119-corpus-ampliado-calibracion` **abierto** (22/49)                                    | 7/7 en el delta · 7/7 (16); **AC-7 medido en B: 0 extracciones de población en español** (D7-30)                                                                                                                        | FR-19 · RN-21 · AC-06.1 · M-08.3                              | #425                                            | In Progress → In Progress              |
| L1D-326 | US-269 (residual) | `l1d-326-evaluate-chat-local` **abierto** (23/30)                                            | 8/8 (en `specs` y en el delta) · 8/8 (51); **AC-4 sigue sin implementar** (D6-51: faltantes como `null`)                                                                                                                | FR-20 · RN-01, 10, 11, 23 · AC-T5.1 · M-02.1…02.3, 04.1, 04.2 | #426                                            | In Review → In Review                  |
| L1D-246 | US-140            | `l1d-246-suite-hasta-3-opciones` **abierto** (19/31)                                         | 6/6 en el delta · 6/6 (33)                                                                                                                                                                                              | FR-20 · AC-T5.1, T5.3 · M-07.2, 10.1, 10.2                    | #427, #445                                      | In Review → In Review                  |
| L1D-331 | US-273 (residual) | `l1d-331-cobertura-prostata-segundo-loop` **abierto** (9/16)                                 | 5/5 (AC-2 solo en el delta) · 5/5 (21); **AC-3 ya tiene test** (hueco A2 del S6 cerrado); **AC-2 medido en B: 9/22 y 13/22**, meta ≥ 18/22                                                                              | FR-09 · RN-02, 11, 22, 27, 29                                 | #433, #446 (docs de la opción A)                | In Review → In Review                  |
| L1D-299 | US-233b           | `l1d-299-poblacion-dorado-suite` **abierto** (25/40)                                         | 8/8 en el delta · 8/8 (24); tag `[US-233b AC-9]` sin AC (M3 del S6, sigue)                                                                                                                                              | FR-20, 25 · AC-T5.4 · M-08.3, 08.4                            | #432, #446                                      | In Review → In Review                  |
| L1D-113 | US-116            | `l1d-113-faltantes-desconocido-prompt` **abierto** (18/28)                                   | 5/5 en el delta · 5/5 (16)                                                                                                                                                                                              | FR-09, 23 · RN-02, 11 · AC-04.3                               | #430                                            | In Review → In Review                  |
| L1D-116 | US-117a           | `l1d-116-ingesta-reanudable-licencia` **abierto** (14/18)                                    | 4/4 en el delta · 4/4 (8)                                                                                                                                                                                               | FR-19 · RN-21 · AC-06.1                                       | #429                                            | In Progress → **In Review**            |
| L1D-333 | US-275 (residual) | `l1d-333-reporte-h3` **abierto** (0/8; sin deltas)                                           | 3/7 (AC-1, 4, 6) · 3/7 (5); AC-3, AC-5 y AC-7 son documentales; **AC-2 y AC-4: el reporte existe** (`s7-corrida-base-b/l1d-333-reporte-h3.*`) **pero sus tareas no están conciliadas** y el p95 es provisional          | FR-09 · RN-02, 22                                             | sin PR propio (reportes en #441)                | In Review → In Review                  |
| L1D-336 | US-278            | `l1d-336-reranker-ventanas-chunk` **abierto** (22/28)                                        | 6/6 en el delta · 6/6 (24); el test con el modelo real (1.11) está escrito con la marca `models` y no se ha ejecutado                                                                                                   | FR-09, 20 · M-06.1                                            | #435                                            | In Review → In Review                  |
| L1D-335 | US-277            | `l1d-335-sinonimos-procedimientos-relacion` **abierto** (23/27)                              | 6/6 en el delta · 6/6 (43)                                                                                                                                                                                              | FR-09 · IA-02 · M-06.1                                        | #436, #442                                      | In Review → In Review                  |
| L1D-337 | US-279            | `l1d-337-contexto-documento-chunk` **abierto** (22/29)                                       | 6/6 en el delta · 6/6 (30)                                                                                                                                                                                              | FR-09, 20 · IA-02 · M-06.1                                    | #444, #447                                      | In Review → In Review                  |
| L1D-234 | US-017 · DEC-07   | sin change                                                                                   | 0/4 · 0/4 (decisión, con el reporte de F)                                                                                                                                                                               | TBD-02                                                        | —                                               | Backlog → Backlog                      |
| L1D-125 | US-021 · DEC-11   | sin change                                                                                   | 1/6 (AC-1, en el delta de `l1d-126`) · 0/6 (decisión, firma de oncólogo)                                                                                                                                                | FR-25 · RN-28, 29 · TBD-13                                    | —                                               | Backlog → Backlog                      |
| L1D-205 | US-013 · ADR-40   | `l1d-205-adr40-deteccion-pii` **aparcado** (13/15)                                           | 0/6 (sin tags en el delta) · 2/6 (6)                                                                                                                                                                                    | FR-20 · RN-10, 11                                             | —                                               | In Review (hito Post-MVP) → sin cambio |

**PR sin change (válidos):** #431 y #434 (deuda D7-02…D7-18 de los Gate 2) y #441 (reportes y decisiones de la corrida base B). #437…#440 son de Dependabot y siguen abiertos.

**Changes sin PR en el S7:** `l1d-333-reporte-h3` no tiene PR propio. Su medición se hizo en B y llegó con #441, pero sus 8 tareas siguen en `[ ]`. No hay ningún change archivado sin PR, ni ningún PR de historia sin change.

**Escenarios y tests sin AC de origen:**

- `l1d-326-evaluate-chat-local` tiene 3 escenarios sin tag de AC: dos «se niega a correr» `[RN-13] (asumido)` y «una URL de nube aborta» `[RN-12]`. Son guardas de RN y están bien como invariantes, pero hay que atarlas a un AC de US-269 (o a uno nuevo) antes de archivar.
- Siguen sin AC en el Markdown, como en el S5 y el S6: `[US-242 AC-9]` (1 escenario y 1 test) y `[US-233b AC-9]` (1 test).
- El S7 no introduce ningún tag nuevo sin AC.

**RN citadas por las historias del S7:** todas tienen ≥ 1 test con el tag de un AC de la historia que la cita, con estas excepciones:

- **RN-22** en US-233b y US-117a, y **SEG-06** en US-117a. Las citan el contexto técnico, no un AC; la configuración que nombran sí tiene test por otras historias. Es menor.
- DEC-07 y DEC-11 (RN-22, RN-28 y RN-29) son decisiones: no aplica.

**Regresiones activas:**

- `🔗 Regresión [RN-15] → US-148 (activa desde S6)`: sigue verificada (`cobertura-de-rutas`, `[US-148 AC-1]`, 5 tests). El S7 no tocó rutas de `clinical-api` ni de `web`.
- Las que cita US-116 (`[RN-11] → US-049` y `[RN-02] → US-055`) tienen tests de sus historias dueñas.
- `[FR-18] → US-102`: no aplica (Post-MVP).

## 2. Cobertura por familia (cierre del S6 → cierre del S7)

| Familia | Universo | Con spec S6 → S7 | Solo en changes sin archivar S6 → S7 | Con test S6 → S7 |
| ------- | -------- | ---------------- | ------------------------------------ | ---------------- |
| FR      | 31       | 22 → 22          | 0 → 0                                | 21 → 21          |
| RN      | 30       | 29 → 29          | 0 → 0                                | 28 → 28          |
| NFR     | 14       | 9 → 9            | 0 → 0                                | 9 → 9            |
| SEG     | 13       | 11 → 11          | 0 → 0                                | 11 → 11          |
| IA      | 11       | 7 → 7            | 0 → 0                                | 7 → 7            |
| CAP     | 11       | 7 → 7            | 0 → 0                                | 7 → 7            |
| T       | 5        | 0 → 0            | 0 → 0                                | 0 → 0            |
| AC      | 54       | 35 → 35          | 0 → 0                                | 34 → 34          |
| ACT     | 23       | 22 → 22          | 0 → 0                                | 22 → 22          |
| ACP     | 2        | 0 → 0            | 0 → 0                                | 0 → 0            |
| M       | 36       | 20 → 20          | 0 → 0                                | 18 → 18          |
| HU      | 26       | 14 → 14          | 0 → 0                                | 14 → 14          |
| OL      | 6        | 6 → 6            | 0 → 0                                | 6 → 6            |
| TBD     | 21       | 7 → 7            | 1 → 1                                | 7 → 7            |
| VM      | 6        | 5 → 5            | 0 → 0                                | 5 → 5            |
| G       | 16       | 9 → 9            | 0 → 0                                | 9 → 9            |

Todas las familias tienen historia para cada ID (TBD-05 es una exclusión). **Ningún ID gana ni pierde spec o test en el S7.** Es lo esperable en un sprint de calidad del RAG que trabaja sobre requisitos ya cubiertos: el S7 profundiza la medición (FR-09, FR-19, FR-20, FR-25, RN-02, RN-22, RN-27, M-06.1, M-08.3, OL-06) sin abrir requisitos nuevos.

Volumen de la matriz (mismo script en las dos bases):

- **Escenarios en la spec principal:** 1822 → 1830 (+8, del delta de `l1d-329`).
- **Escenarios en deltas abiertos:** 86 → 267. Los 13 changes `movido-S8` acumulan sus escenarios sin archivar.
- **Unidades de test:** 7412 → 8185 (+773).

**Historias nuevas en la matriz:** US-276…US-279 (FEAT-T5e). Citan FR-09, FR-20, RN-01…RN-05, RN-12…RN-14, RN-21, RN-22, RN-25, RN-27, RN-28, IA-02, AC-T5.3, M-06.1 y OL-06.

**Siguen sin test:** RN-16 y RN-18 (Post-MVP), y FR-03, 06, 12, 13, 14, 24, 26, 28, 29 y 30 (todos Post-MVP o «si hay capacidad»).

## 3. Huecos priorizados

**Bloqueantes.** Son propuestas de historia para el S8; no se crea ningún issue.

| #   | Hueco                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Dueño                           | Propuesta para el S8                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| B1  | **La corrida final F no se ejecutó**, y 11 de las 13 historias abiertas la esperan: L1D-119 S7.13 y S7.15; 126 S7.15; 246 S7.12…S7.14; 299 S7.13; 326 4.4; 331 2.3 y H-2; 333 AC-2; 335 4.4, H-1 y H-2; 336 1.11, 2.7 y H-2; 337 3.1…3.3 y H-3. Con F también se decide DEC-07 (L1D-234). Sin F no se puede cerrar el S7 ni medir si las mejoras de O4…O6 funcionan.                                                                                                           | humano + `ai-eval-runner`       | **Historia técnica «Corrida final del S7 con reportes versionados y decisiones de cierre»** (≈ 3 pts, FEAT-T5e). AC: (1) F mide `main` con los brazos de 336, 335 y 337, «umbrales calibrados» (119) y las familias de B, con el mismo corpus por familia que B; (2) los reportes quedan en `reports/eval/s7-corrida-final-f/` con ANALISIS y DECISIONES, como B; (3) el p95 de punta a punta se mide tras reiniciar (DB-6 y DB-10); (4) quedan registradas las decisiones H-x de 331, 335, 336, 337 y 119 S7.15, y DEC-07. Es la condición para cerrar las 11 historias. |
| B2  | **Opciones con soporte 0,692 y fidelidad NLI 0,842, frente a la meta de 0,90** (ANALISIS §1 y §2.2). Es el cuello de botella del sistema. Ninguna historia del S7 ni del backlog lo ataca: el barrido de `NLI_ENTAILMENT_THRESHOLD` muestra que el umbral no es la palanca (bajarlo infla la métrica de forma circular, DB-5). Entre 0,5 y 0,7 se pierden 12 puntos, porque la generación parafrasea más de lo que el NLI acepta. Es el mismo patrón que la M2 del S6 (0,822). | `ai-services-dev` + humano (PO) | **Historia «Cada afirmación de una opción se genera atómica y anclada al fragmento citado, y el NLI la soporta»** (≈ 5 pts, FEAT-T1a o FEAT-07): cambio de prompt o de formato de las afirmaciones, sin tocar el umbral ni RN-01, con OL-06 y protocolo de ADR-45 frente a B y F. Meta: opciones con soporte y fidelidad ≥ 0,90, o que DEC-07 recalibre las metas con el reporte de F.                                                                                                                                                                                    |
| B3  | **El p95 de punta a punta por el BFF es de 25,87 s, frente al tope de 20 s** (provisional, DB-10). El exceso está en el NLI (≈ 10 veces más lento) y el _reranker_ (≈ 2 veces) dentro del contenedor, no en el LLM. US-275 AC-3 obliga a parar y preguntar si se confirma. La deuda D7-28 lo registra, sin dueño ni historia.                                                                                                                                                  | `ai-services-dev` + `platform`  | **Condicionada a F.** Si el p95 tras reiniciar sigue > 20 s: **historia «El NLI y el _reranker_ rinden en Compose como en proceso»** (≈ 3 pts, FEAT-PL5): `MODEL_INTRA_OP_THREADS` y CPU de la VM en configuración (RN-22), medidos con el p95 de punta a punta ≤ 20 s en máquina limpia y sin regresión de calidad.                                                                                                                                                                                                                                                      |

**Altos:**

| #   | Hueco                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Dueño                          | Propuesta                                                                                                                                                                                                                                                                 |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A1  | **Las tareas de la corrida base B no están conciliadas** en los `tasks.md` de los changes abiertos, aunque los reportes existen: 113 (H-3, S7.5, 4.3), 246 (S7.1, S7.10), 299 (S7.4), 326 (4.1…4.3, H-1), 331 (2.2, H-1), 333 (2.1…2.4, H-1), 334 (2.2, H-1) y 119 (S7.7, S7.8, S7.11). Las de «CI del PR» (334 3.2, 326 5.2, 331 3.2, 299 S7.3) tampoco, aunque esos PR se mergearon con CI 0/0/0. Ninguna de esas historias puede cumplir «tareas completas» aunque F salga bien. | orquestador / sesión principal | Un commit de conciliación en el S8, como el de 316 y 329 en este cierre: marcar `[x]` con la ruta del reporte de B o con el PR y su CI. Las que B no midió quedan con su destino: 119 8.5 (D7-25), 8.6 (D7-27) y el humo _sparse_ de 116 S7.1, que no figura en ANALISIS. |
| A2  | **US-120 AC-7 medido y no cumplido:** 0 extracciones de población (HER2, receptores, BRCA, extensión) en los documentos en español (D7-30). Una opción con fuente en español queda con aplicabilidad Desconocido.                                                                                                                                                                                                                                                                   | `ai-services-dev`              | **Historia «La extracción de población lee los documentos en español»** (≈ 3 pts, FEAT-06c), con OL-06 sobre la familia de población y el dorado de 299. Sin ella, L1D-119 no cierra.                                                                                     |
| A3  | **US-273 AC-2 medido en B y no cumplido** (próstata 9/22 y 13/22, meta ≥ 18/22). Rige la opción A del usuario (medir en F con 335 y el catálogo 1.11.0; si F < 18/22, probar B antes que C).                                                                                                                                                                                                                                                                                        | humano (PO)                    | Sin historia nueva hasta F. Si F no llega a 18/22: aplicar la opción B de D5 en L1D-331, o reescribir el AC-2 con la mejora medida.                                                                                                                                       |
| A4  | **US-269 AC-4 sigue sin implementar** (faltantes en la evaluación del chat, D6-51). El requisito se archivó en `openspec/specs/` en el S6 y el reporte publica esas métricas como `null`. La decisión B3 del S6 (reescribir US-269 o abrir una historia) sigue pendiente; lo recuerda el §5 del plan.                                                                                                                                                                               | humano (PO) + `backlog-writer` | Decidirlo en el refinamiento del S8: (a) historia «El evaluate del chat mide los faltantes» (≈ 2 pts) o (b) retirar el AC-4 de US-269 con aprobación, primero en el Markdown y después en Linear.                                                                         |
| A5  | **CI inestable en #447** (D7-24): el _teardown_ de `base_migrada` usa `DROP DATABASE … WITH (FORCE)` con un rol sin `pg_signal_backend`. La primera corrida falló y se resolvió con `gh run rerun --failed`. Según CLAUDE.md, un test inestable es un bug del sprint, sin reintentos silenciosos.                                                                                                                                                                                   | `ai-services-dev`              | Tarea de hora 0 del S8: arreglar el _teardown_ (terminar las conexiones con el rol dueño o sin `FORCE`), con un test que lo reproduzca.                                                                                                                                   |

**Medios:**

- M1 · **Deuda de configuración que deja B sin medir dos brazos:** `s4-hibrida.yaml` sin `tolerancia_retroceso` (D7-25, D4-21) y la reescritura sin _runner_ en `evaluate` (D7-27, D4-30). Hay que arreglarlo antes de F si se quieren esos brazos; si no, se trasladan explícitamente al S8. `contextual-local-apagado.yaml` sin `genericas_con_evidencia_minimo` (D7-26).
- M2 · **Memoria:** RSS de `llama-server` hasta 26,6 GB (`top`) o 20,8 GB (`ps`) frente al tope de 21 GB, y pico del NLI de 11,4 GB frente a 4,5 GB (ANALISIS §7, D7-29). Hace falta un criterio de medida único antes de F (restricción dura de ADR-39 y PRD E-12).
- M3 · **El juez LLM tiene un kappa de 0,043** frente a la etiqueta: es informativo y no sirve para decidir. Las métricas de B son `no_validada`, sin revisión de oncólogo (H-2 de 246 y 299, y DEC-11 sin firma).
- M4 · **US-233b AC-9 y US-242 AC-9 siguen sin AC** en el Markdown (M3 del S6, M6 del S5). Añadirlos a FEAT-T5a y FEAT-06c.
- M5 · **Los 3 escenarios de `l1d-326` sin AC de origen** (guardas RN-12 y RN-13) se atan a un AC de US-269 antes de archivar.
- M6 · **L1D-205 (US-013 · ADR-40)**: su delta sigue sin escenarios con tag de AC (0/6), igual que en el S6. Está aparcado y es Post-MVP.

**Menores:**

- m1 · **Linear frente a `V2-Post-MVP.md`:** L1D-205, L1D-213, L1D-285, L1D-92 y L1D-286, más las Features FEAT-02a, 02b, 02c, 04, PL1 y T4a, siguen en Linear con el hito «Post-MVP» (2026-11-21), pero no figuran en `V2-Post-MVP.md`, que dice que lo Post-MVP ya no está en Linear. Hay que alinear el archivo o la nota.
- m2 · **Ruta de los reportes:** los `tasks.md` (329 2.2, 333 2.3, 336 H-2) nombran `reports/eval/<change>.{json,md}`, pero B los dejó en `reports/eval/s7-corrida-base-b/`. Hay que fijar la ruta de F antes de lanzarla.
- m3 · **US-120 AC-5 y AC-6** dicen que los umbrales «quedan fijados», pero con `[S7 resp. 11]` dependen de la adopción en el cierre. Es el pendiente del §5 del plan, sin tocar sin aprobación.
- m4 · **US-117a y US-233b** citan RN-22 (y US-117a, SEG-06) solo en el contexto técnico, sin AC que lo pruebe.
- m5 · Con B ya hecha, L1D-334 solo espera la decisión H-2 de su `design.md` y la conciliación de A1: es la candidata más cercana a cerrar en el S8.

## 4. Incoherencias entre el plan, `openspec` y Linear

1. **Ninguna historia del S7 estaba en Done** en Linear: la automatización no cerró ninguna. No hubo que devolver ninguna.
2. **L1D-116 estaba en In Progress**, aunque su código está mergeado (#429) y solo le falta verificar (el humo _sparse_ con pesos reales). Pasa a In Review.
3. **Reportes de B frente a `tasks.md`:** la evidencia existe, pero las tareas siguen abiertas (A1).
4. **`l1d-333-reporte-h3`:** es un change sin PR cuyo trabajo se hizo en #441.
5. **Post-MVP en Linear** frente a `V2-Post-MVP.md` (m1).

## 5. Cambios en Linear (2026-11-29)

Antes de cada cambio comprobé el estado actual. Solo cambié estados y añadí comentarios: no creé ni borré ningún issue, ni cambié estimaciones ni hitos. Los comentarios no contienen datos personales ni secretos.

| Issue   | Antes       | Después       | Motivo                                                                                                                                                      |
| ------- | ----------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| L1D-316 | In Review   | **Done**      | Cadena completa: AC 8/8 con test en verde, Gate 2 PASS, #422 mergeado con CI 22/22, Dependabot #9 `fixed`, change archivado con 11/11 tareas.               |
| L1D-329 | In Review   | **Done**      | Cadena completa: AC 10/10 con test en verde (AC-9 con 10 tests y reporte de B), Gate 2 PASS, #428 mergeado con CI 22/22, change archivado con 13/13 tareas. |
| L1D-116 | In Progress | **In Review** | Código mergeado (#429); solo falta el humo _sparse_ con pesos reales (1.10, S7.1…S7.3).                                                                     |

**Comentario «sigue abierta, movido-S8», sin cambio de estado:** L1D-113, 119, 126, 246, 299, 326, 331, 333, 334, 335, 336 y 337, cada uno con sus tareas abiertas y su destino.

**DEC:** comentario en L1D-234 (DEC-07: se decide con el reporte de F). L1D-125 (DEC-11) sigue en Backlog sin comentario nuevo: no hay novedad desde el S6.

**Features:**

- FEAT-12 (L1D-312) sigue **In Progress**, con comentario: de sus historias del S7 cierran L1D-316 y L1D-329, y le quedan L1D-326, 331 y 333.
- Las demás Features padre de historias del S7 no pasan a Done, porque les quedan historias abiertas: FEAT-06b (L1D-17, por L1D-113), FEAT-06c (L1D-18, por L1D-116 y 119), FEAT-08b (L1D-20, por L1D-126 y 125), FEAT-T5a (L1D-46, por L1D-299 y 234) y FEAT-T5b (L1D-47, por L1D-246). US-276…US-279 no tienen Feature padre en Linear.
- El hito «Sprint 7» no se cierra.
