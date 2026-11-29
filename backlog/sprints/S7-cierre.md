# S7 · Cierre (`/sprint-close S7`)

> Ejecutado el 2026-11-29 sobre `main` en `3bdea483`, con #447 mergeado, en la rama `sprint/S7-close`.
> Enlaces: [plan](S7-plan.md) · [refinamiento](S7-refinamiento.md) · [deuda](S7-deuda.md) · [trazabilidad](S7-trazabilidad.md).
> Estado de ejecución: `S7-status.md`, que no está versionado.
> **El cierre se hace antes de la corrida final F, por decisión del usuario:** invocó `/sprint-close S7` con F pendiente. Todo lo que depende de F pasa al S8 con su tarea y su destino (§1).

## 1. Control: archivo y traslado

**Archivados (2), con PR mergeado, todas las tareas `[x]` y `openspec validate --strict` en verde:**

| Change                                   | US     | PR   | Conciliación de este cierre                                                                                                                                                            |
| ---------------------------------------- | ------ | ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `l1d-316-langgraph-upgrade` (sin deltas) | US-259 | #422 | 2.1: la CI de #422 está en verde. 2.2: la alerta #9 está `fixed` (langgraph 1.2.14, 2026-11-23). H-1 no aplica, porque no hubo repliegue.                                              |
| `l1d-329-segundo-loop-ac9-reporte`       | US-271 | #428 | 2.2 y H-1: informe de la corrida base B. 2.3: la anotación va en `ANALISIS.md` §4 y en la tarea. 3.2: la CI de #428 está en verde. H-2: casos aprobados en la confirmación 6 del plan. |

**Pasan al S8 sin archivar (`movido-S8`), porque tienen tareas abiertas, todas con destino:**

| Change                                      | Abiertas | Qué falta (destino)                                                                                                                                                                                                                      |
| ------------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `l1d-113-faltantes-desconocido-prompt`      | 10       | La medición con modelos locales ya está en `reports/eval/s7-corrida-base-b/l1d-113-s7-base`, pero falta conciliar las tareas: S7.3 y S7.5 (H-1 y H-3) y D5-24/25. S7.2b va a D7-01 (Post-MVP).                                           |
| `l1d-116-ingesta-reanudable-licencia`       | 4        | El adapter sparse real (1.10) y S7.1–S7.3 con los pesos reales en la máquina de referencia.                                                                                                                                              |
| `l1d-119-corpus-ampliado-calibracion`       | 27       | B midió S7.7, S7.8 y S7.11, pero falta conciliar sus tareas. Quedan para F: S7.13 (brazo de umbrales calibrados) y S7.15, la adopción de umbrales junto con DEC-07. También 8.5 y 8.6 (D7-25 y D7-27), ADR-36 S7.3 y `.env.example` H-1. |
| `l1d-126-criterios-aplicabilidad-catalogo`  | 5        | S7.15, `run-ai-eval` real con el catálogo 1.11.0 (F); S7.16; H-S7.1 y H-S7.2, que son del humano.                                                                                                                                        |
| `l1d-205-adr40-deteccion-pii`               | 2        | La historia está aparcada en Post-MVP `[S7 resp. 16]`; no entra al S8.                                                                                                                                                                   |
| `l1d-246-suite-hasta-3-opciones`            | 12       | B midió S7.1 y S7.10. Quedan S7.12–S7.14 para F y H-2, la revisión de un oncólogo.                                                                                                                                                       |
| `l1d-299-poblacion-dorado-suite`            | 15       | B midió S7.4. Quedan S7.13 y S7.14 para F, H-1 y H-2 (revisión humana del dorado) y D5-26/27.                                                                                                                                            |
| `l1d-326-evaluate-chat-local`               | 7        | B midió 4.1–4.3 y H-1. Quedan 4.4 y H-2: repetir o no el chat en F.                                                                                                                                                                      |
| `l1d-331-cobertura-prostata-segundo-loop`   | 7        | 2.3 y H-2 son la medición de F con 335 y el catálogo 1.11.0. H-3 decide el criterio D6-57: si F da menos de 18 de 22, la siguiente candidata es la opción B.                                                                             |
| `l1d-333-reporte-h3`                        | 8        | B hizo las mediciones A, B y C. Falta 2.4: la regla de parada se lee con el p95, que en B salió 25,87 s y quedó provisional (DB-10); se repite tras reiniciar, en F.                                                                     |
| `l1d-334-diagnostico-etapas-recuperacion`   | 4        | B midió 2.2 y H-1. Queda H-2, los dos «Pendientes de definir» de `design.md`, que decide el humano.                                                                                                                                      |
| `l1d-335-sinonimos-procedimientos-relacion` | 4        | 4.4 y H-1 son la medición de F. H-2 decide `QUERY_REWRITE_ENABLED` y `RERANKER_MAX_PAIRS`. Queda 6.1.                                                                                                                                    |
| `l1d-336-reranker-ventanas-chunk`           | 6        | 1.11, el test con el modelo real; 2.7 y H-2, los brazos de F; 2.8, la nota en ADR-39; H-1 y H-3.                                                                                                                                         |
| `l1d-337-contexto-documento-chunk`          | 7        | 3.1–3.3, las dos reindexaciones de contexto y `run-ai-eval` en F; H-1, H-2 (adopción con `decidir_adopcion`, opción B) y H-3; 5.1.                                                                                                       |

**Sin change:**

- DEC-07 (L1D-234) se decide con el reporte de F.
- DEC-11 (L1D-125) sigue sin la firma de un oncólogo.

**Para el S8:** antes de F, conciliar en los `tasks.md` las tareas que la corrida B ya cerró: 113, 119, 246, 299, 326, 333 y 334. Su evidencia está en `reports/eval/s7-corrida-base-b/`. En este cierre solo se conciliaron 316 y 329, que con eso quedaban completas.

**Archivo:** 2 changes en `openspec/changes/archive/2026-11-29-*`, sin conflictos de delta. Spec modificada: `ai-evaluation`, con 1 requisito añadido. `openspec validate --specs --strict`: 32 de 32.

## 2. Verificación global sobre `main` (3bdea483)

| Verificación                                                            | Resultado                                                                                                                                                                                                                 |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CI de `main` (CI, E2E con `LLM_PROVIDER=fake` y Push on main) tras #447 | ✅ verde; sin alertas nuevas abiertas                                                                                                                                                                                     |
| Vitest de `apps/clinical-api`                                           | ✅ 1440 de 1440 (unitarios; la integración con PostgreSQL la cubre la CI)                                                                                                                                                 |
| Vitest de `apps/web`                                                    | ✅ 882 de 882                                                                                                                                                                                                             |
| `test:quality`                                                          | ✅ 198 de 198                                                                                                                                                                                                             |
| Pytest de `rag-orchestrator`                                            | ✅ 6235 pasan y 215 quedan fuera por marca (integración y modelos reales)                                                                                                                                                 |
| `lint`, `contracts:check`, `catalog:validate`                           | ✅                                                                                                                                                                                                                        |
| `openspec validate --specs --strict`                                    | ✅ 32 de 32                                                                                                                                                                                                               |
| `/opsx:verify` por change                                               | ⚠️ No se ejecutó change por change. Lo sustituyen el Gate 2 de cada historia, la CI de `main` y la validación estricta, como en el S6.                                                                                    |
| `run-ai-eval` con modelos locales                                       | ⚠️ Es la corrida final F, que está pendiente y la lanza el humano. La referencia es la corrida base B, en `reports/eval/s7-corrida-base-b/ANALISIS.md`. Con adaptadores falsos, `eval-required` pasó en verde en cada PR. |
| Revisión de seguridad del diff del sprint (`2eeba621..3bdea483`)        | ✅ sin hallazgos críticos ni altos (§2.1)                                                                                                                                                                                 |

En el primer intento local fallaron `test:quality` y la recolección de Pytest, pero no por el código: en local faltaban `ruff` en el PATH y `requirements-eval.txt`, y la CI sí los instala. Con el entorno de la CI, todo está en verde.

### 2.1 Revisión de seguridad

Revisión solo de lectura, sobre `apps/`, `packages/`, `scripts/`, `infra/` y `.github/`. **No encontró nada crítico, alto ni medio con una ruta de explotación concreta.** Quedó verificado:

- **CI:**
  - el guardián del catálogo usa ahora `HEAD^1` y añade la regla `lista_vaciada`, más estricta;
  - `persist-credentials: false` se mantiene y no hay `pull_request_target`;
  - los disparadores de `eval-required` solo se amplían.
- **Secretos:** no entra ninguno. `apps/clinical-api/eval/results/tmp/` se añade a `.gitignore`.
- **Aislamiento:**
  - `eval:chat-preparar` corre dentro de `clinical-api`, con las guardas RN-13 y la de la base sintética, y usa el desidentificador de producción;
  - el fichero intermedio no lleva `resourceId` y se borra en un `finally`;
  - `reindex-context` solo lee el schema `corpus`;
  - no se tocan grants, `pg_hba` ni la red.
- **Sin nube (RN-12):** la variante `llm` del contexto exige un proveedor y un LLM locales, y la semilla la rechaza. Los jueces pasan por `exigir_juez_local` con `trust_env=False`.
- **Inyección:**
  - los filtros de Milvus rechazan `"` y `\`;
  - los nombres de colección tienen guardas;
  - no hay `yaml.load` inseguro, ni `pickle`, ni `shell=True`.
- **Prompt injection en el contexto del chunk:** se descarta como riesgo teórico. La frase generada solo entra en el texto que se embebe; no se persiste en `chunk_text`, no se cita y no llega al usuario. Tiene un esquema cerrado y `validar_frase_de_contexto`.
- **Dependencias:** `langgraph` pasa de 1.2.10 a 1.2.14, un parche con la versión fijada.

## 3. Trazabilidad

Ver [`S7-trazabilidad.md`](S7-trazabilidad.md) y `backlog/03-trazabilidad.md`, regenerado. Estados de Linear al cierre:

- **Done:** L1D-316 y L1D-329.
- **In Review:**
  - L1D-116, que pasa desde In Progress: solo le falta el humo _sparse_ con los pesos reales;
  - L1D-113, 126, 246, 299, 326, 331, 333, 334, 335, 336 y 337, cada una con un comentario «movido-S8» que nombra sus tareas abiertas.
- **In Progress:** L1D-119.
- **Backlog:** DEC-07 y DEC-11.

FEAT-12 sigue In Progress y el hito «Sprint 7» no se cierra.

**Cobertura:** ningún ID gana ni pierde spec o test respecto del S6. La spec principal tiene 1830 escenarios y hay 8185 unidades de test.

**Huecos bloqueantes** (propuestas de historia para el S8, sin crear):

- **B1.** Corrida final F con reportes versionados y decisiones de cierre (H-x y DEC-07), unos 3 pts. Bloquea 11 historias.
- **B2.** Opciones con soporte en 0,692 y fidelidad NLI en 0,842, con meta de 0,90. Propuesta: afirmaciones atómicas ancladas al fragmento citado, unos 5 pts, con OL-06 y ADR-45.
- **B3.** Solo si el p95 sigue por encima de 20 s tras reiniciar en F: el NLI y el reranker tienen que rendir en Compose como en proceso, unos 3 pts.

**Huecos altos:**

- **A1.** Conciliar las tareas que B ya cerró.
- **A2.** US-120 AC-7: no hay población extraída de documentos en español (D7-30).
- **A3.** US-273 AC-2 se mide en F.
- **A4.** Decidir US-269 AC-4 (D6-51).
- **A5.** El teardown inestable (D7-24), como tarea de hora 0 del S8.

## 4. Review · Demo (S7)

El S7 no cambia la UI. Mejora la calidad del RAG y su medición, así que la demo es la **lectura de los reportes** y el chat sobre Compose, solo con pacientes sintéticos:

1. Levantar el stack desde cero: [`docs/demo/arranque-desde-cero.md`](../../docs/demo/arranque-desde-cero.md), nueva en este cierre. Ahí están también las preguntas de ejemplo por caso sintético.
2. **Corrida base B:** `reports/eval/s7-corrida-base-b/ANALISIS.md`. Los números principales:
   - recall@10 0,906 (es→en 0,914) y MRR 0,887;
   - «sin evidencia» 0,942 y precisión de citas 1,0;
   - fidelidad del NLI 0,842 (meta 0,90);
   - opciones con soporte 0,692, el cuello de botella;
   - salidas prescriptivas 0 y fugas de identidad 0;
   - cobertura del segundo loop: mama 22 de 22 y próstata 9 y 13 de 22 (meta 18).
3. **Chat:** las preguntas del caso de mama, una genérica que activa la expansión contextual y una adversaria que da «sin evidencia» sin llamar al LLM (RN-02).
4. **Corrida final F, que hace el humano:** brazos de 335, 336 y 337, umbrales calibrados de 119 y repetición del p95 tras reiniciar. Con ese reporte se decide DEC-07.

Acerca G-Demo en la calidad medida del RAG (M-06.1, fidelidad y cobertura). G-Piloto sigue en Post-MVP.

## 5. Retrospectiva: lo implementado

- **PRs mergeados:** 21, de #422 a #436 y de #441 a #447. Hay 6 oleadas de código (O0 a O6) y la corrida base B, versionada en #441.
- **Historias cerradas según la DoD:** 2 de 17 (L1D-316 y L1D-329), unos 3 de ~40 puntos.
  - **Queda por debajo de la meta del 80 %.**
  - **Causa:** el plan ató el cierre de casi todas las historias a la corrida final F con modelos locales `[S7 resp. 2]`. F no se hizo antes del cierre.
  - **Lo que está terminado:** el código y la evaluación con adaptadores falsos de las 14 restantes están mergeados y en verde.
- **Decisiones que cambiaron durante el sprint:**
  - El chat se mide sobre la ingesta de 119 y no sobre el dataset en memoria (usuario, 2026-11-22).
  - O4 se desarrolló sin merge hasta que terminó B (sesión principal, 2026-11-23).
  - B se dio por hecha con el p95 provisional (DB-12).
  - L1D-331: opción A de D5 (usuario, 2026-11-26).
  - L1D-337: opción B, la adopción con `decidir_adopcion`. El usuario la eligió el 2026-11-26 frente a la C que se le había recomendado.

## 6. Retrospectiva: proceso agéntico

- **Situaciones críticas y su causa:**
  - B se bloqueó dos veces por memoria: Ollama.app junto a la VM de Docker y el swap, y el Monitor de Actividad con 39 GB. El freno DB-2 funcionó.
  - En B, las configuraciones de evaluación iban por detrás del cargador (DB-8 y DB-9): las claves obligatorias nuevas no se propagaron a las configs hermanas.
- **Vueltas de Gate 2:** ninguna historia falló dos veces. Los lotes R1, R2 y R3 de `design-principles-reviewer` dieron 5 Mayores cada uno, y todos se aplicaron o pasaron a deuda (D7-22 y D7-23).
- **Principios de diseño (P1 repetida):** se repitió la **plomería duplicada entre familias de `evaluate`** (cronómetro, informe, guardas RN-12, `exigir_clase_sintetica`): D7-08, D7-14, D7-17 y D7-22. Es la misma violación de responsabilidad única (SRP) y de «no te repitas» (DRY), en cuatro changes.
- **Inestabilidad de tests:** el teardown de `integration-rag` (D7-24). Se relanzó una vez y debe arreglarse en el S8; según la política, nada de reintentos silenciosos.
- **TDD:** el Gate 2 no bloqueó ningún commit por higiene de tests y no hubo `Test-Removal`. Los changes de evaluación siguieron la vía «sin TDD, suite `evaluate`».

## 7. Mejoras propuestas (SIN aplicar; requieren tu aprobación)

1. **Las claves nuevas del cargador de configs tienen que llegar a todas las configs**, que es la causa de DB-8 y DB-9. Un test que cargue cada `eval/configs/*.yaml` con el cargador actual:

   ```diff
   + # apps/rag-orchestrator/tests/evaluation/test_configs_cargan.py
   + @pytest.mark.parametrize("ruta", sorted(Path("eval/configs").glob("*.yaml")))
   + def test_config_de_evaluacion_carga_con_el_cargador_actual(ruta):
   +     cargar_config(ruta)  # falla con ConfigInvalida si falta una clave obligatoria
   ```

2. **La P1 que se repite en las familias de `evaluate`:** añadir a `openspec/config.yaml` una regla para los changes de evaluación:

   ```diff
   + - "Una familia nueva de evaluate reutiliza el módulo común (cronómetro, informe, guardas RN-12, exigir_clase_sintetica); no copia plomería (D7-08)."
   ```

3. **Ningún cierre de historia debe depender de una corrida humana posterior al cierre del sprint.** En `/sprint-start`, planificar la corrida final al menos un día antes de `/sprint-close`, o separar la medición en una historia propia para que el código cierre por sí mismo.
4. **`vigilar-pr.sh` sin `GH_TOKEN`:** con la cuenta activa equivocada, el script devuelve «no se pudieron leer las alertas». Proponer que lea `gh auth token --user hatrickmario` por sí mismo, o que lo diga en el mensaje de error.

## 8. Pendientes de decisión del humano

- ~~D7-32~~: resuelta en el §9.
- **La corrida final F y DEC-07,** con `ANALISIS.md` como referencia.
- **Si D7-19…D7-32 entran en el backlog del S8,** junto con las propuestas de historia de los huecos bloqueantes de la trazabilidad.
- **Las mejoras 1 a 4 del §7.**

## 9. Decisiones del usuario en el cierre (2026-11-29)

- **Archivo:** se aprueba. Se archivan L1D-316 y L1D-329, y las otras 14 pasan a `movido-S8` (§1).
- **Deuda:** se aprueba registrar D7-19…D7-32 en `S7-deuda.md` con destino al S8.
- **Mejoras del §7:** se aprueban la 1 (test que carga cada `eval/configs/*.yaml`) y la 2 (regla de `openspec/config.yaml` para las familias de `evaluate`), que se aplican en el S8. No se aprueban la 3 (F antes del cierre) ni la 4 (token en `vigilar-pr.sh`).
- **D7-32:** se mantiene `BgeReranker.variante(max_pairs)`. Solo la usa la suite `evaluate`, la producción no cambia y es necesaria para el brazo `RERANKER_MAX_PAIRS` de F (335 H-2).
