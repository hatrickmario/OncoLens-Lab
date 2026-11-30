## Índice

**[Estado actual (Demo 6): alcance, video, instalación y Post-MVP](#estado-actual-demo-6-cierre-del-sprint-6)** · **[Arranque desde cero](docs/demo/arranque-desde-cero.md)**

0. [Ficha del proyecto](#0-ficha-del-proyecto)
1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

> 📄 Los requisitos de producto (objetivos, requisitos funcionales, reglas de negocio, requisitos no funcionales, riesgos y trazabilidad) están en el **[PRD v1.3](docs/PRD.md)**. El Product Backlog (Features, historias, ADR y decisiones) está en **[`backlog/`](backlog/features/README.md)** y se refleja en Linear.
>
> **v1.3 (2026-10-07):** el roadmap vigente es el *slicing* v2 de PRD §14; la autorización por equipo tratante (FR-15) pasa a Post-MVP (PRD B-03) y el opt-out se gestiona por CLI en el MVP (PRD B-05). Las secciones de este README que citan sprints o el equipo tratante conservan el diseño objetivo; ante discrepancia, prevalece el PRD.

> **v1.4 (2026-10-11):** alineado con el refinamiento del Pre-S1 (PRD §0, enmiendas E-01…E-10):
> - **Preguntas de seguimiento** ancladas a un análisis, en el MVP (PRD FR-31, S5).
> - **Filtro de antigüedad** de la evidencia.
> - **Registro con aprobación y consola de administración** (S6); el administrador **no lee datos clínicos ni análisis**.
> - **Fuentes del corpus** según [ADR-36](docs/architecture/adr/ADR-36-fuentes-y-licencias.md).
> - **La suite `evaluate`** entra en la DoD en el S2.
>
> El modelo de datos (§3.1) y los contratos (§4.1, §4.2) se actualizan con la historia que congela el contrato (US-033). Ante discrepancia, prevalece el PRD v1.4.
>
> 🔁 **Proceso del oncólogo:** **[AS-IS](docs/AS-IS.md)** (cómo trabaja hoy, según el Discovery de 4 entrevistas) · **[TO-BE](docs/TO-BE.md)** (solución objetivo por fases: MVP, Post-MVP y Futuro).
>
> 🧭 **v1.1 y v1.2 (2026-10-04):** el producto se reconcilió con el Discovery de AI Producto (decisiones D-01 a D-16) y se resolvieron 31 hallazgos de una revisión de coherencia (R-01 a R-31). Las decisiones y su ubicación están en el [PRD §0](docs/PRD.md#0-registro-de-cambios); los criterios de aceptación del MVP, en el [PRD §18](docs/PRD.md#18-criterios-de-aceptación-del-mvp). **README, PRD y C4 forman un conjunto autocontenido**, pensado como entrada para descomponer el backlog: no dependen de otros documentos.

---

## Estado actual (Demo 6, cierre del Sprint 6)

> Resumen de lo que **existe hoy en `main`**. El resto del documento conserva el diseño completo del producto; lo que no se construyó está marcado como **Post-MVP**.

### Video de la demo funcional

Recorrido por los flujos principales del producto (chatbot sobre un paciente sintético, información faltante, evidencia científica con citas):

[![Demo funcional de OncoLens](https://img.youtube.com/vi/cTrYN_V_oaw/maxresdefault.jpg)](https://youtu.be/cTrYN_V_oaw)

▶ https://youtu.be/cTrYN_V_oaw

### Alcance logrado y cambio de alcance

OncoLens es un **MVP académico** que entrega un **análisis de evidencia**, no recomendaciones. Lo que funciona hoy, solo con **datos sintéticos**:

- **Chatbot sobre el paciente** (FEAT-12): el doctor abre la ficha y conversa. El asistente reconstruye el **caso** (diagnóstico, biomarcadores, tratamientos previos, periodos y contradicciones), señala la **información faltante**, explica por qué importa un dato y devuelve **evidencia científica citada**, con fuentes y limitaciones. Se orquesta con LangGraph en `rag-orchestrator` (estado efímero) y se muestra en un panel conversacional (assistant-ui).
- **Recuperación y verificación:** búsqueda *dense* en Milvus, *reranker*, umbral de relevancia y verificación NLI de cada afirmación. Nada se muestra sin cita o sin soporte; sin evidencia, el sistema lo dice. Segundo loop contextual para preguntas genéricas.
- **Aplicabilidad:** estados por criterio (Coincide, Parcial, No coincide, Desconocido) calculados con la población del estudio, extraída en la ingesta del corpus.
- **Seguridad y privacidad:** identidad cifrada, desidentificación antes de la IA, `rag-orchestrator` sin acceso a datos clínicos, modelos locales sin nube, opt-out de análisis de IA y cabeceras de seguridad en `web`.
- **Corpus público con licencia:** textos de NCI, PubMed Central (CC BY) y ClinicalTrials.gov para mama y próstata (`data/raw/s3`, 53 documentos que carga la demo (incluye los 10 de `data/raw/seed`); `EXTRAER_POBLACION=1` ejecuta la ingesta completa con el LLM local).

**Cambios de alcance respecto al diseño original (PRD E-17 y E-18):**

| Antes | Ahora |
|---|---|
| Ficha de análisis como pantalla principal | **Asistente conversacional** (chatbot MVP) sobre el paciente |
| **OCR** y carga de PDFs clínicos | **Fuera del MVP (Post-MVP).** Los datos del paciente entran por el seed sintético y el registro manual; el diseño del OCR se conserva en este documento marcado como Post-MVP |
| Gate de datos reales (G-piloto), auditoría completa, medición de valor | **Post-MVP.** La demo es solo sintética |

### Arquitectura as-built del MVP

```mermaid
flowchart LR
  doc([Doctor]) -- "HTTPS · cookie opaca<br/>127.0.0.1:3000" --> web["web · Next.js BFF<br/>panel conversacional"]
  web -- "/api/*" --> capi["clinical-api · Express 5<br/>identidad cifrada · desidentificación<br/>historial del chat"]
  capi --- pg[("PostgreSQL 17<br/>auth · identity · clinical · audit · research")]
  capi --- cminio[("clinical-minio")]
  capi -- "JWT de servicio asimétrico" --> rag["rag-orchestrator · FastAPI · LangGraph<br/>recuperación · reranker · NLI"]
  rag --- milvus[("Milvus<br/>chunks dense + sparse")]
  rag -- "rol rag_corpus" --- pgc[("PostgreSQL · schema corpus")]
  rag -. "host.docker.internal" .-> llm["LLM local (Ollama)<br/>fuera de Docker"]
```

Un turno de evidencia: `clinical-api` desidentifica y enruta al grafo de `rag-orchestrator` → búsqueda en Milvus (top-K 30) → *reranker* (20 pares) → umbral de relevancia 0,30 → LLM local → validación de citas y NLI (≥ 0,7) sobre la respuesta completa → `clinical-api` persiste el registro **antes** de responder. Detalle completo en 2.1 y 2.5.

### Instalación desde cero

Prerrequisitos: macOS en Apple Silicon (referencia: MacBook Pro M5 de 32 GB), Docker, Node 22 y Python 3.13 (versiones en `.nvmrc` y `.python-version`), y [Ollama](https://ollama.com) instalado nativo (**fuera de Docker**: Docker en macOS no expone la GPU).

> 📘 **Guía completa:** [`docs/demo/arranque-desde-cero.md`](docs/demo/arranque-desde-cero.md). Incluye requisitos, cómo comprobar si ya existen los modelos, el corpus y el seed antes de descargar o regenerar, las claves de acceso y los usuarios, y preguntas de ejemplo por paciente sintético.

```bash
git clone https://github.com/hatrickmario/OncoLens-Lab.git
cd OncoLens-Lab
bash scripts/setup-secrets.sh                # secretos y certificados (idempotente; levantar.sh también lo llama)
# Cierra la app de Ollama (o usa OLLAMA_PUERTO=11435 para no tocarla)
bash scripts/demo/levantar.sh                # añade --descargar-modelos si faltan modelos
bash scripts/demo/apagar.sh                  # --borrar-datos elimina también los volúmenes (no se puede deshacer)
```

`levantar.sh` es idempotente y valida antes de descargar:

1. Comprueba Docker y avisa si quedan restos de una instalación anterior (pide confirmación, o `--continuar`).
2. Comprueba los pesos de _embeddings_, _reranker_ y NLI en `~/adr39-modelos` (`MODEL_HOST_DIR`). Si faltan, los exporta con `scripts/demo/exportar-modelos.py` (~7 GB), que escribe sus SHA-256 en `modelos.env`; `rag-orchestrator` los verifica al arrancar.
3. Comprueba el LLM `gemma4:26b-a4b-it-q4_K_M` en `ollama list` y, si falta, lo descarga (~17 GB). Las dos descargas piden confirmación.
4. Genera los secretos locales (`scripts/setup-secrets.sh`, en `infra/docker/secrets/`, ignorado por git).
5. Construye y levanta Compose, crea la colección de Milvus, aplica las migraciones y siembra 14 pacientes sintéticos.
6. Carga el corpus de 53 documentos públicos (`data/raw/s3/manifest.yaml`), la población verificada y los pesos _sparse_.
7. Verifica los conteos del seed y del corpus.

Al terminar imprime la dirección y los usuarios sintéticos: **http://127.0.0.1:3000/login**, médico `doc1@test.local` y administrador `admin@test.local`. Las contraseñas están en `infra/docker/secrets/seed_doctor_password` y `seed_admin_password`. Los usuarios nuevos se crean con la CLI `oncolens users create` dentro del contenedor de `clinical-api`, con la contraseña por `stdin`. La primera consulta tarda más porque carga el modelo en memoria. Guías de demo en `docs/demo/`.

### Seguridad: sin secretos en el repositorio

- Ningún secreto, clave o dato real está versionado: `infra/docker/secrets/` y los `.env` están en `.gitignore` (solo se versiona `.env.example`) y no hay archivos `.pem`, `.key` ni `.env` rastreados.
- La CI lo comprueba en cada PR: **gitleaks** sobre el árbol y sobre los commits del PR (un secreto añadido y borrado en el mismo PR también falla), un escáner de **PII** sobre todo el repositorio y de la clase de datos de los datasets, **CodeQL** y auditoría de dependencias. Los escáneres nunca imprimen el valor detectado. El repositorio es público, por eso la CI corre sin secretos del repositorio.
- Los datos de `data/` son sintéticos; las contraseñas de la demo se generan en local.

### Calidad y pruebas

- **Pruebas unitarias y de integración:** Vitest, Supertest y Testing Library en Node y `web`; Pytest, `respx` y `TestClient` en `rag-orchestrator`. Los mocks salen de `contracts/examples/` y la base de datos es real en integración.
- **E2E:** Playwright contra el stack de Docker Compose con datos sintéticos y LLM fingido (`apps/web/e2e/`, también en la CI), más un *visual-check* en navegador real para la UI.
- **Contratos:** OpenAPI como fuente única (`contracts:check`, oasdiff para cambios incompatibles).
- **Evaluación de la IA (OL-06):** suite `evaluate` con recall, MRR, fidelidad, precisión de citas y salidas prescriptivas; obligatoria si un PR toca modelo, prompt, umbral, catálogo o corpus.
- **CI:** `ci-ok` agrega todos los jobs (build y tests, cobertura de líneas cambiadas, lint y capas de arquitectura, integración con BD y Milvus de prueba, E2E, escaneos de seguridad). Detalle en `docs/process/ci.md`.
- **Límites conocidos:** el E2E del chat cubre el camino feliz de mama (no hay E2E de próstata); no hay pruebas de mutación; la fidelidad NLI medida es 0,822 frente a la meta de 0,90.

### Arquitectura, seguridad y proceso de la Demo 6 (diagramas)

> Versión completa, con tablas de modelos, parámetros y controles: [`docs/demo/arquitectura-y-seguridad-demo6.md`](docs/demo/arquitectura-y-seguridad-demo6.md) y [`docs/demo/proceso-de-desarrollo-demo6.md`](docs/demo/proceso-de-desarrollo-demo6.md). Los diagramas son Mermaid.

#### Un turno del chat (flujo de datos)

```mermaid
sequenceDiagram
  autonumber
  participant D as Doctor (navegador)
  participant W as web (BFF)
  participant C as clinical-api
  participant R as rag-orchestrator (LangGraph)
  participant M as Milvus
  participant L as LLM local (Ollama)

  D->>W: pregunta (cookie de sesión)
  W->>C: /api/... (mismo origen; valida sesión, CSRF y Origin)
  C->>C: RBAC · opt-out de análisis de IA → 403<br/>desidentifica y enmascara · thread_id aleatorio
  C->>R: JWT de servicio + datos desidentificados (X-Trace-Id)
  R->>R: enrutar: reglas → si no alcanzan, clasificación con el LLM
  alt intención "caso" o "faltantes"
    R->>R: verbalización determinista + NLI de las afirmaciones
  else intención "evidencia"
    R->>M: búsqueda densa (top_k 30, solo chunks vigentes)
    R->>R: reranker (20 pares, ≤ 512 tokens) · umbral 0,30 · top_n 10
    opt sin chunks sobre el umbral y la pregunta es genérica
      R->>M: UN segundo loop con términos del caso (ADR-52)
    end
    alt nada supera el umbral
      R-->>C: "sin evidencia" (sin invocar al LLM de generación)
    else hay evidencia
      R->>L: generar con los fragmentos recuperados
      R->>R: valida citas (solo del corpus) + NLI ≥ 0,7 sobre la respuesta COMPLETA
    end
  end
  R-->>C: respuesta validada (+ avisos, omittedClaims)
  C->>C: persiste ConversationTurn y AIAnalysisRecord ANTES de responder
  C-->>W: respuesta
  W-->>D: tarjetas con citas, enlaces al dato y avisos de IA
```

#### Ingesta del corpus

```mermaid
flowchart LR
  src["data/raw/s3<br/>53 textos públicos con licencia<br/>NCI · PMC CC BY · ClinicalTrials.gov"] --> man["manifest.yaml<br/>licencia por documento<br/>NCCN y ESMO excluidas"]
  man --> load["load_seed_corpus<br/>(o ingest, con LLM)"]
  load --> chunk["troceo<br/>1024 tokens, sin solape"]
  chunk --> emb["embeddings bge-m3<br/>dense 1024 + sparse"]
  emb --> mil[("Milvus<br/>HNSW")]
  load --> cat[("PostgreSQL · schema corpus<br/>catálogo y release")]
  ingest["ingest + LLM local<br/>(opcional EXTRAER_POBLACION=1)"] --> pob["población del estudio por criterio<br/>una tarea por (documento, criterio)<br/>valores ≤ 3 + NLI"]
  pob --> cat
  pv["poblacion-verificada.json<br/>8 documentos"] --> cat
```

#### Ruta de un dato clínico (identidad y desidentificación)

```mermaid
flowchart LR
  ficha["Datos del paciente<br/>(seed sintético)"] --> capi["clinical-api"]
  capi --> id["identidad: schema identity<br/>AES-256-GCM + índice ciego HMAC-SHA256"]
  capi --> clin["clínico: schema clinical<br/>solo UUID del paciente"]
  clin --> des["desidentificación<br/>pseudoPatientId aleatorio POR consulta<br/>fechas relativas · texto libre enmascarado"]
  des --> rag["rag-orchestrator"]
  id -. "nunca sale de clinical-api" .-x rag
```

#### Zonas y fronteras de seguridad

```mermaid
flowchart TB
  subgraph Z1 [Zona 1 · expuesta]
    web2["web · único puerto publicado<br/>127.0.0.1:3000 por defecto"]
  end
  subgraph Z2 [Zona 2 · datos clínicos]
    capi2["clinical-api"]
    pg2[("schemas auth · identity · clinical · audit · research")]
    mn2[("clinical-minio")]
  end
  subgraph Z3 [Zona 3 · IA y corpus]
    rag2["rag-orchestrator"]
    mv2[("Milvus")]
    pc2[("schema corpus")]
  end
  web2 -- "cookie opaca → /api/*" --> capi2
  capi2 -- "JWT de servicio asimétrico" --> rag2
  rag2 -. "REVOKE ALL sobre auth, identity, clinical, audit, research<br/>sin ruta a clinical-minio" .-x pg2
  rag2 -.-x mn2
```

#### Fuentes de verdad del proceso

```mermaid
flowchart LR
  prd["PRD v1.4<br/>FR · RN · AC"] --> adr["ADR<br/>decisiones y alternativas"]
  prd --> bl["Backlog en Markdown<br/>Features e historias"]
  adr --> bl
  bl -- "espejo" --> lin["Linear<br/>proyecto OncoLens-1"]
  bl --> oc["OpenSpec<br/>un change por historia"]
  oc --> cod["Código y tests"]
  api["openapi.yaml<br/>(contract-first)"] --> cod
  cod --> pr["PR [L1D-nn]"]
  pr --> gh["GitHub + CI"]
  gh -- "estado" --> lin
  cod -- "trazabilidad" --> bl
```

#### Interacción de agentes

Humano → orquestador → implementadores (por contexto, cada uno en su *worktree*) y guardianes de solo lectura (Gate 2). Los merges los hace siempre el humano.

```mermaid
flowchart TB
  H(["Humano · sesión principal<br/>decide, entrevista, mergea"])
  H --> O["sprint-orchestrator (Opus)<br/>nivel 1 · 2.º plano"]
  H --> T["traceability-auditor (Opus)<br/>nivel 1 · solo en el cierre"]

  subgraph Impl [Implementadores · worktree propio · nivel 2]
    P["clinical-platform-dev (Sonnet)<br/>clinical-api · BFF · infra"]
    A["ai-services-dev (Sonnet)<br/>rag-orchestrator · corpus"]
    F["frontend-dev (Sonnet)<br/>UI · visual-check"]
  end
  subgraph Gua [Guardianes · Gate 2 · nivel 2]
    PG["privacy-guardian (Opus)"]
    CK["contract-keeper (Sonnet)"]
    CL["clinical-language-auditor (Sonnet)"]
    DP["design-principles-reviewer (Opus)"]
    EV["ai-eval-runner (Sonnet)"]
  end
  O --> Impl
  O --> Gua
```

#### Ciclo de un sprint

```mermaid
flowchart TD
  R["/sprint-refine<br/>Definition of Ready · ADR y DEC · entrevista"] --> RM{{"PR de refinamiento<br/>merge humano"}}
  RM --> S["/sprint-start<br/>changes OpenSpec · Gate 1 · oleadas"]
  S --> SM{{"PR de planificación<br/>aprobación y merge humano"}}
  SM --> U["/sprint-run<br/>orquestador por oleadas"]
  U --> W["Por historia:<br/>test en rojo → feat (TDD, contract-first)<br/>→ Gate 2 → PR [L1D-nn]"]
  W --> CI["CI de calidad (sección 7):<br/>tests · cobertura · contratos · lint · seguridad · evaluate<br/>0 fallos, 0 pendientes, 0 alertas"]
  CI --> MH{{"Merge humano<br/>por oleada"}}
  MH -->|"quedan oleadas"| W
  MH -->|"sprint completo"| C["/sprint-close<br/>verify · archivo · trazabilidad · retro"]
  C --> D(["Demo y cierre"])
```

#### Calidad y QA (pirámide de pruebas)

```mermaid
flowchart TB
  E2E["E2E · Playwright contra Compose<br/>seed sintético y LLM fingido"]
  INT["Integración · nivel principal de los backends<br/>Supertest + PostgreSQL real · TestClient + PostgreSQL y Milvus de test"]
  UNI["Unitarias · lógica pura sin E/S<br/>Vitest · Pytest con adapters falsos"]
  EVAL["Evaluación de IA (OL-06)<br/>suite evaluate: recuperación, citas, fidelidad, PII, prescriptivo"]
  E2E --- INT --- UNI
  EVAL -. "no sustituye a los tests" .- INT
```

#### CI como puerta de calidad (CI/CD)

La CI corre en cada PR; `ci-ok` agrega todos los jobs y no se pide un merge hasta tener 0 fallos, 0 pendientes y 0 alertas. No hay despliegue continuo: es un MVP académico que se levanta en local con `scripts/demo/levantar.sh`.

```mermaid
flowchart LR
  PR["PR [L1D-nn]"] --> CAM["cambios<br/>¿solo documentación?"]
  CAM --> B1["build-test-node<br/>Vitest · build"]
  CAM --> B2["build-test-rag<br/>Pytest + cobertura"]
  CAM --> CON["contracts<br/>spec · generado · oasdiff"]
  CAM --> Q["quality<br/>ESLint · Prettier · Ruff · capas"]
  CAM --> I["integration · integration-rag<br/>BD y Milvus reales de test"]
  CAM --> E["e2e · stack-smoke<br/>Playwright · Compose"]
  CAM --> S["secret-scan · data-scan<br/>gitleaks · PII · CodeQL · audit"]
  CAM --> EV["eval-required<br/>evaluate vs línea base"]
  CAM --> H["higiene-proceso<br/>commits · Test-Removal · tasks"]
  B1 & B2 & CON & Q & I & E & S & EV & H --> OK{{"ci-ok<br/>agregador"}}
  OK --> M(["Merge humano"])
```

#### Estados de una historia en Linear

```mermaid
stateDiagram-v2
  [*] --> Backlog
  Backlog --> InProgress: el orquestador empieza el trabajo
  InProgress --> InReview: pruebas, Gate 2 o PR abierto
  InReview --> InProgress: fallan las pruebas o aparece un bug
  InReview --> Done: PR mergeados, CI de main en verde, tareas con destino
  Done --> InReview: /sprint-close lo revisa a fondo y lo devuelve
  Done --> [*]
```

#### Plan del Sprint 6 por oleadas

```mermaid
flowchart LR
  O1["O1<br/>108 · 266 · 327 · 314"] --> O2["O2<br/>316 chat-turn LangGraph"]
  O2 --> O3["O3<br/>315 · 204 · 317"]
  O3 --> O4["O4<br/>213 · 320 · 322 · 318"]
  O4 --> O5["O5<br/>321 · 323 · 324 · 319<br/>+ 329 · 330"]
  O5 --> O6["O6<br/>325"]
  O6 --> O7["O7<br/>326 (recortado)"]
  O7 --> ABC["A · B · C<br/>331 · 332 · 333"]
  ABC --> F["Corrida final<br/>y cierre"]
```

### Post-MVP: lo que se podría hacer a futuro

- **OCR e ingesta de PDFs clínicos**, con gate de PII y normalización de documentos.
- **Piloto con datos reales:** gate G-piloto, auditoría completa, VPN/HTTPS, copias de seguridad y medición de valor (VM).
- **Equipo tratante** y autorización por paciente, ciclo de vida del paciente, registro de la decisión y de la evolución, y agente de búsqueda complementaria.
- **Retrieval:** búsqueda híbrida activable, `RERANKER_MAX_PAIRS=30` (autorizado, falta medirlo), streaming de progreso y puntaje de evidencia clínica.
- **Corpus y población:** extracción de población para los 53 documentos, más tipos de cáncer, filtros y expansión bilingüe.
- **Calidad:** pruebas de mutación (StrykerJS), E2E de próstata, `chat-local` con modelos locales y mejora de la fidelidad NLI.

---

## 0. Ficha del Proyecto

### **0.1. Mario Julian Bonilla Contreras**

### **0.2. OncoLens**

### **0.3. Descripción breve del proyecto:**

OncoLens es un **MVP académico** de apoyo a la decisión clínica en oncología, diseñado para evolucionar hacia una herramienta de apoyo clínico real. **Reconstruye el caso del paciente** a partir de sus documentos (timeline, tratamientos previos y trayectorias de biomarcadores, normalizados con CIE-10, LOINC, CUPS y ATC), **señala los datos críticos que faltan** y contrasta el caso con la evidencia científica pública (guías, ensayos clínicos y publicaciones de investigación oncológica y genómica) mediante búsqueda semántica híbrida y multilingüe (español e inglés). En minutos, y no en horas de revisión manual, el oncólogo obtiene un **análisis de evidencia**: una síntesis con acuerdos y discrepancias, la **aplicabilidad** de cada fuente a su paciente criterio a criterio, y las **opciones terapéuticas descritas en la evidencia**, ordenadas por aplicabilidad, cada una con **citas verificables**. OncoLens **no prescribe**, **no** estima la probabilidad de éxito de un tratamiento y no reemplaza el juicio del oncólogo tratante.

### **0.4. URL del proyecto:**

No hay URL pública. El proyecto se ejecuta en local: Docker Compose más un servidor de LLM nativo, en una MacBook Pro M5 con 32 GB. El piloto con oncólogos se accede **solo por red privada o VPN, con HTTPS**; no se publica en internet.

### 0.5. URL o archivo comprimido del repositorio
Repo público
https://github.com/hatrickmario/OncoLens-Lab/

> ⚠️ Como el repositorio es público, **nunca** contiene datos reales: ni identificados ni anonimizados. En `data/` solo hay datos sintéticos y definiciones de datasets.

---

## 1. Descripción general del producto

> Describe en detalle los siguientes aspectos del producto:

### **1.1. Objetivo:**

> Propósito del producto. Qué valor aporta, qué soluciona, y para quién.

📄 Requisitos de producto completos: **[`docs/PRD.md`](docs/PRD.md)**. Incluye objetivos y métricas, no-objetivos, recorridos, requisitos funcionales FR-01 a FR-20, reglas de negocio, requisitos no funcionales, riesgos, TBD y trazabilidad.

OncoLens ayuda a los oncólogos a **entender el caso**, **saber qué falta**, **encontrar y entender la evidencia aplicable a su paciente** y **decidir con control total**. El Discovery con oncólogos ([AS-IS](docs/AS-IS.md)) mostró que el mayor desperdicio de tiempo ocurre antes y alrededor del razonamiento clínico: reconstruir el caso desde documentos dispersos, reconciliar resultados, detectar faltantes y juzgar si la evidencia aplica. La petición de los médicos fue: *"Ayúdame a entender mejor el caso y a tomar una mejor decisión; no me digas qué hacer"*.

OncoLens reconstruye el caso, cruza el perfil clínico y molecular con la evidencia pública y presenta un **análisis de evidencia** (síntesis, aplicabilidad y opciones descritas), **con trazabilidad hacia la fuente exacta** de cada afirmación y con la incertidumbre declarada.

- **Usuarios:** oncólogos (rol `doctor`) y administradores (rol `admin`). El piloto inicial es un grupo de **10 oncólogos**.
- **Alcance clínico del piloto:** **cáncer de mama y de próstata**. **Leucemia** se agrega como tercer tipo cuando cumpla su criterio de "listo" (§3.3 #22). La captura de datos de **menores** se mantiene desde el MVP.
- **Posicionamiento:** MVP académico con potencial de apoyo clínico real. Toda salida generada lleva el aviso *"Generado por IA; requiere validación clínica independiente por el oncólogo tratante"* y la etiqueta *"Uso académico/investigación"*. El lenguaje es **no prescriptivo** (PRD RN-23).
- **Solución objetivo:** ver [TO-BE](docs/TO-BE.md) (capacidades CAP-01 a CAP-19 por fase).

**No-objetivos de esta versión:**
- Estimar la probabilidad de éxito o el pronóstico de un tratamiento.
- Prescribir o tomar decisiones clínicas autónomas.
- Reentrenar modelos (*fine-tuning*): "entrenamiento" en este proyecto significa **calibrar y evaluar**.
- Streaming de tokens del LLM al navegador.
- Despliegue en la nube o multi-institución.
- Puntaje de solidez clínica de la evidencia (ADR futuro): el MVP muestra etiquetas factuales (diseño, endpoint, n, fecha).
- Reporte a la Cuenta de Alto Costo (CAC): el MVP solo normaliza con CIE-10, LOINC, CUPS y ATC.
- Integración con la historia clínica electrónica institucional: la historia del paciente se mantiene dentro de OncoLens.
- **Post-MVP:** exploración de cohortes y outcomes históricos (el MVP guarda un snapshot longitudinal al egresar), paquete para comité de tumores, preguntas sugeridas por IA, conversación abierta de varios turnos y job automático de retención. Las preguntas de seguimiento ancladas a un análisis sí están en el MVP (PRD FR-31).
- Datos bioinformáticos crudos (TCGA/GDC, cBioPortal, TCIA): solo entran sus publicaciones y resúmenes.

### **1.2. Características y funcionalidades principales:**

> Enumera y describe las características y funcionalidades específicas que tiene el producto para satisfacer las necesidades identificadas.

1. **Registro y ciclo de vida del paciente:** alta con formulario manual o asistido por OCR (**el OCR es Post-MVP**; en el MVP el alta no usa OCR), con confirmación del doctor; identificación por documento (cédula de ciudadanía, tarjeta de identidad, cédula de extranjería o pasaporte) y nombres, cifrados; episodios de atención con egreso y reactivación; representante legal para menores. **Los consentimientos se firman y custodian en el sistema externo de la entidad médica**: en el MVP se presume el consentimiento para análisis con IA e investigación bajo el convenio, salvo una **marca de opt-out** que registra el administrador (PRD RN-15).
2. **[Post-MVP, PRD E-17] Ingesta de historia clínica y exámenes desde PDF** (uno o varios a la vez), con OCR local. Extrae diagnóstico, biomarcadores, notas, **eventos clínicos fechados** y **tratamientos previos**. Cada dato lleva su **nivel de confianza** (alta, media o baja) y su **estado de revisión** (automático, requiere revisión, verificado, corregido, rechazado). El doctor puede abrir el documento de origen en el lugar exacto del valor.
3. **Reconstrucción del caso (vista de caso):** timeline de eventos, tratamientos previos por línea, series de biomarcadores (PSA siempre como serie) y un **resumen del caso** en el que cada afirmación enlaza a su dato de origen.
4. **Reconciliación y normalización:** el mismo dato repetido en varios documentos se fusiona, los valores en conflicto se marcan para revisión, y los conceptos se normalizan con **CIE-10** (diagnósticos), **LOINC** (laboratorios y biomarcadores), **CUPS** (procedimientos) y **ATC** (medicamentos).
5. **Información faltante:** checklist determinista de datos críticos por tipo de cáncer, visible en el caso y antes de cada análisis. Avisa sin bloquear.
6. **Pipeline de ingesta del corpus científico** con **fuentes públicas de acceso abierto**, licencia registrada por documento y **metadatos estructurados** (diseño, fase, endpoint, n, criterios de población, fecha y versión). Los datos del paciente **nunca se persisten** en la base vectorial ni forman parte del corpus: viajan desidentificados dentro de la consulta.
7. **Búsqueda híbrida multilingüe** (dense + sparse, español e inglés) con expansión bilingüe de la pregunta y reordenamiento (*reranker*).
8. **Análisis de evidencia (orquestador RAG):** contexto clínico desidentificado y etiquetado (con línea de tratamiento, faltantes y memoria de análisis previos rotulada), generación en el idioma de la pregunta de la **síntesis** (acuerdos y discrepancias), la **aplicabilidad** criterio a criterio y las **opciones descritas en la evidencia**, ordenadas por aplicabilidad, más un **agente acotado** que hace hasta 3 búsquedas complementarias cuando un criterio queda sin evidencia (PRD FR-30). Incluye validación de citas, **chequeo de soporte** de cada afirmación, vigencia visible y una **Base del análisis** con supuestos, faltantes, fuentes excluidas y limitaciones. Lo que no tiene soporte se descarta y se muestra aparte, solo para revisión.
9. **Investigación iterativa:** cada análisis, decisión y evolución (respuesta, toxicidad, progresión) queda en la historia del paciente dentro de OncoLens. Los análisis se marcan "desactualizados" cuando cambian sus datos, y se pueden re-ejecutar y comparar.
10. **Interfaz web** para el doctor: listado y búsqueda de pacientes, ficha, vista de caso, panel de análisis de evidencia, revisión de datos extraídos, historial de análisis, registro de la decisión y de la evolución.

### **1.3. Diseño y experiencia de usuario:**

> Proporciona imágenes y/o videotutorial mostrando la experiencia del usuario desde que aterriza en la aplicación, pasando por todas las funcionalidades principales.

**Mockups:** los mockups de baja fidelidad iniciales son anteriores a la v1.1 y no forman parte de esta documentación. El alcance funcional de la UI es el que se describe a continuación.

- **Listado de pacientes:** búsqueda exacta por número de documento y por nombre dentro del equipo tratante; filtros por estado (activo o egresado); distintivo **"SINTÉTICO"** en los pacientes de prueba.
- **Panel del doctor:** ficha del paciente (identificación, diagnóstico con su sistema de estadificación y código CIE-10, estado funcional con su escala), pestañas de resumen clínico y de exámenes y biomarcadores (semáforo normal / alterado / relevante / crítico, con unidad, rango de referencia, **tendencia** y **origen** del dato). Contador de **datos pendientes de revisión** y acceso al documento de origen de cada valor.
- **Vista de caso** *(v1.1)*: timeline de eventos (con una sección "sin fecha confiable"), atributos clínicos (estado menopáusico, histología, grado, sitios metastásicos…), tratamientos previos por línea, series de biomarcadores, **checklist de datos críticos** (presente y verificado / presente sin verificar / faltante / no aplica), botón "Resumen del caso" y registro de la **evolución** (respuesta, toxicidad, progresión).
- **Panel de análisis de evidencia** *(antes "Panel de interacción IA")*: aviso de datos faltantes con "Cargar información" o "Continuar con aviso"; pregunta libre o desde **plantilla**; fuentes y filtros. El resultado tiene cuatro bloques: **Síntesis** (puntos de acuerdo y discrepancias explicadas); **Aplicabilidad** (tabla criterio a criterio por fuente, con conteo y la etiqueta "Población no comparable" cuando aplica); **Opciones descritas en la evidencia** (ordenadas por aplicabilidad, con el criterio visible "Ordenadas por coincidencia con la población estudiada, no por eficacia"; cada opción muestra todas sus fuentes; con citas que muestran fecha y versión, avisos de datos no verificados, en conflicto o faltantes, y la "Relevancia de la evidencia" como metadato secundario); y **Base del análisis** (datos usados, faltantes, supuestos, fuentes y filtros, fuentes no incluidas, corte del corpus, limitaciones, análisis previos usados, búsquedas complementarias y afirmaciones omitidas). Las citas se muestran en su idioma original, con traducción automática opcional y etiquetada. Hay una sección colapsada de **"Descartadas por falta de soporte — solo para revisión"**. El botón es **"Analizar evidencia"**.

📌 Nota: son mockups ilustrativos de alcance funcional, no un diseño final; los mockups iniciales son anteriores a la v1.1 y no muestran la vista de caso ni los bloques nuevos del panel. Se refinarán con Figma más adelante; esta sección se actualizará con esas capturas o el prototipo y, eventualmente, con un videotutorial de la UI real.

### **1.4. Instrucciones de instalación:**
> Documenta de manera precisa las instrucciones para instalar y poner en marcha el proyecto en local (librerías, backend, frontend, servidor, base de datos, migraciones y semillas de datos, etc.)

**Estructura (monorepo `apps/` + `packages/`, npm workspaces):** ver el detalle completo en 2.3.

**Prerrequisitos:**
- macOS en Apple Silicon (entorno de referencia: MacBook Pro M5, 32 GB). FileVault activo si se van a cargar datos reales.
- Docker y Docker Compose.
- Node.js LTS + npm (con soporte de workspaces).
- Python 3.x + pip.
- **Runtime de LLM nativo:** Ollama o vLLM, instalado en macOS **fuera de Docker**, porque Docker en macOS no expone la GPU (Metal) a los contenedores. La elección final se toma en el ADR de evaluación de modelos locales (ver "Decisiones de infraestructura de IA" más abajo).

> **Camino rápido desde cero:** `bash scripts/demo/levantar.sh` hace todos los pasos de abajo (secretos, modelos, Compose, migraciones, seed y corpus). Ver «Estado actual → Instalación desde cero». Los pasos siguientes detallan cada parte para desarrollo.

**Pasos:**

1. Clonar el repositorio: `git clone https://github.com/hatrickmario/OncoLens-Lab.git`
2. Generar secretos y certificados locales con `scripts/setup-secrets.sh` (bash y `openssl`; idempotente, escribe en `infra/docker/secrets/`, que git ignora, y nunca imprime un valor). Reparto por servicio, respaldo y rotación: [`docs/operations/claves.md`](docs/operations/claves.md).
   - par de claves ES256 del JWT de servicio (la privada solo para `clinical-api`, la pública para `rag-orchestrator`);
   - claves de cifrado de identidad y de índice ciego (HMAC), solo para `clinical-api` (§2.5);
   - roles de PostgreSQL: el de `clinical-api`, el de solo inserción de `research`, `rag_corpus` (runtime, solo el schema `corpus`, sin `CREATE`) y `rag_corpus_migrator` (DDL de Alembic, solo `corpus`), más el `pg_hba.conf` que restringe a los dos últimos a `corpus-db-net`;
   - certificados TLS de PostgreSQL (CA propia; los clientes usan `sslmode=require`); el certificado HTTPS de `web` con una CA interna llega con FEAT-T4d (S6);
   - credenciales de los dos MinIO: `clinical-minio` (solo `clinical-api`) y el MinIO de Milvus (solo corpus);
   - con `--profile test` (CI): el rol de los arneses de test y su `pg_hba` con el prefijo `PG_TEST_DB_PREFIX`.
3. Configurar variables de entorno (`.env`) por app: conexiones, `LLM_BASE_URL` y `LLM_MODEL` (API compatible con OpenAI del runtime nativo), `LLM_CLOUD_ENABLED=false`, `ENABLED_CANCER_TYPES=mama,prostata`, `REAL_ANONYMIZED_ENABLED=false`, `REAL_IDENTIFIED_ENABLED=false`, plazos de retención, parámetros de sesión (§2.5), `CLINICAL_CATALOG_VERSION` (versión de `packages/clinical-catalogs`), `ANALYSIS_MEMORY_MAX=3` (análisis previos que entran como memoria), `EVIDENCE_STALE_YEARS=5` (antigüedad para "posiblemente desactualizada"), `AGENT_MAX_ITERATIONS=1` y `AGENT_MAX_SUBQUERIES=3` (agente acotado). Los cuatro últimos son *propuestas, a calibrar*. El catálogo clínico se monta como volumen de solo lectura en ambos backends (`CLINICAL_CATALOG_PATH`).
4. Arrancar el LLM nativo (p. ej., `ollama serve`) y descargar los modelos fijados en el ADR de modelos locales (ver "Decisiones de infraestructura de IA"). Los modelos de *embeddings*, *reranker* y NLI se descargan para `rag-orchestrator`, que los ejecuta en CPU.
5. Levantar la infraestructura y las apps: `docker compose -f infra/docker/docker-compose.yml up -d` (PostgreSQL, `clinical-minio`, Milvus con etcd y su MinIO, `clinical-api`, `rag-orchestrator`, `web`). Solo `web` publica puerto. Para comprobar el stack de punta a punta (ocho servicios `healthy`, aislamiento de red, modo `LLM_PROVIDER=fake` y degradación con el LLM caído) sin tocar tu configuración: `npm run smoke:compose` (genera los secretos con `scripts/setup-secrets.sh` en un directorio temporal y usa un proyecto de Compose propio; requiere Docker).
6. **Backend de plataforma** (`apps/clinical-api/`), para desarrollo fuera de Compose:
   ```
   npm install
   npx prisma migrate dev
   npx prisma db seed        # solo datos sintéticos; se niega a correr en el entorno "piloto"
   npm run dev
   ```
7. **Servicio RAG** (`apps/rag-orchestrator/`):
   ```
   pip install -r requirements.txt
   uvicorn app.main:app --reload   # ajustar el módulo de entrada según se defina
   python -m app.scripts.load_seed_corpus   # corpus semilla (mama y próstata), solo fuentes públicas abiertas, con metadatos estructurados
   ```
8. **Frontend** (`apps/web/`):
   ```
   npm install
   npm run dev
   ```
9. Antes de habilitar datos reales: `oncolens preflight real-data` verifica los prerrequisitos del gate G-piloto (§2.5). `clinical-api` no arranca con una bandera de datos reales en `true` si alguno falla.
10. **Calidad y tests** (raíz; los scripts los crean US-213, US-214 y US-215): `npm run quality` (lint, umbrales, reglas de capas, higiene de tests y cobertura de líneas cambiadas en `reports/quality/latest.json`), `npm run format:check` y los tests de cada app (§2.6). Los E2E corren contra Compose con `LLM_PROVIDER=fake` (respuestas fijas), sin necesitar el LLM nativo.
11. **Desarrollo asistido por agentes (opcional):** Claude Code + OpenSpec 1.14 con el perfil extendido y `gh`; instalación y flujo de sprint en `.claude/README.md`.

**Decisiones de infraestructura de IA:**
- **OCR:** local; los documentos no salen a la nube. Primero se extrae la capa de texto digital del PDF (sin OCR); las páginas escaneadas pasan por OCR (candidatos: Tesseract `spa+eng` o PaddleOCR). La estructuración la hace el mismo LLM local con salida JSON restringida por esquema. Descartado el vision-LLM directo: memoria, latencia sin GPU en Docker y falta de confianza por campo.
- **LLM y *embeddings*:** configurable, **local por defecto**. La nube solo se permite para pruebas con datos **sintéticos**; los datos reales nunca salen a un proveedor externo, regla que aplica el código.
- **Modelos concretos** (LLM, *embeddings* multilingües, *reranker*, NLI, motor de OCR): se eligen en el **ADR de evaluación de modelos locales**, al inicio del Sprint 1, midiendo con el stack completo levantado:
  - **Restricciones duras:** memoria total del stack ≤ ~30 GB, con el LLM ≤ 21 GB (equipo de referencia de 32 GB; antes 24 GB con ≥ 8 GB para macOS, ampliado el 2026-10-20: la holgura real para macOS se mide en el ADR de modelos); `/platform/evidence-analyses` con p95 ≤ 20 s (recalibrado el 2026-11-07, PRD E-19; techo condicionado de 25 s solo con mejora de calidad medida; la CI usa 20 s; antes 15 s); extracción con p95 ≤ 60 s por documento; licencia compatible con uso académico; buen desempeño en español; salida JSON válida ≥ 99%; uso real de la GPU de la M5 (verificar el soporte de vLLM en Apple Silicon).
  - **Candidatos:** runtime Ollama o vLLM; LLM *instruct* de 7–8B multilingüe cuantizado a 4 bits (un modelo de ~14B solo si cumple las restricciones y mejora las métricas de forma medible); *embeddings* BGE-M3 (dense + sparse) o multilingual-e5-large; *reranker* bge-reranker-v2-m3; NLI multilingüe de la familia mDeBERTa-v3 (XNLI); OCR Tesseract o PaddleOCR. Las versiones se fijan en la fecha de ejecución.
  - **Método:** correr la suite de evaluación (OL-06) y el protocolo de latencia y memoria (3 corridas, mediana); descartar los que no cumplen las restricciones; elegir por la métrica principal de cada componente (en empate, el de menor memoria); fijar las versiones en la configuración.

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**
> Usa el formato que consideres más adecuado para representar los componentes principales de la aplicación y las tecnologías utilizadas. Explica si sigue algún patrón predefinido, justifica por qué se ha elegido esta arquitectura, y destaca los beneficios principales que aportan al proyecto y justifican su uso, así como sacrificios o déficits que implica.

**Patrón:** BFF (*Backend for Frontend*, los Route Handlers de `web`) + **servicio de plataforma clínica** (Backend 1, que también actúa de gateway de IA) + **servicio especializado de IA** (Backend 2). Los backends se organizan en capas **Controller → Service → Repository**; en Backend 2, las integraciones con modelos (LLM, *embeddings*, *reranker*, NLI, OCR) se implementan como **Adapters**. Hay **bounded contexts** explícitos y una regla de ownership estricta:

- **Backend 1 (`clinical-api`)** posee el registro clínico: identidad (cifrada), autorización, historia clínica, exámenes, biomarcadores, documentos clínicos, **caso longitudinal** (eventos, tratamientos previos, evolución), historial de análisis, **marcas de opt-out**, retención y auditoría. Es dueño exclusivo de **PostgreSQL** y de **`clinical-minio`** (almacén de documentos clínicos). En v1.1 agrega la **lógica determinista** que toca datos del paciente: timeline, reconciliación, **normalización terminológica final** (también para los datos manuales; §3.3 #33), checklist de faltantes, Base del análisis, detección de análisis desactualizados y memoria de análisis.
- **Backend 2 (`rag-orchestrator`)** posee el análisis asistido por IA: recuperación, generación (síntesis, aplicabilidad, opciones descritas y resumen del caso), **agente acotado de búsqueda complementaria**, validación y extracción de documentos (con **propuesta** de códigos terminológicos). Es dueño de **Milvus**, del **catálogo del corpus** (schema `corpus` de PostgreSQL) y de los buckets del corpus. **No tiene acceso a los datos clínicos:** en PostgreSQL usa un rol limitado al schema `corpus` (red dedicada, `pg_hba` restringido, tests de acceso denegado) y no tiene credenciales ni red hacia `clinical-minio`. Procesa documentos clínicos **de forma transitoria, en memoria**, sin persistirlos, y en `/rag/query` recibe solo un contexto desidentificado.
- **LLM nativo** (Ollama o vLLM, fuera de Docker, con GPU Metal): lo consume solo Backend 2, mediante una API compatible con OpenAI.
- **Catálogos clínicos versionados** (`packages/clinical-catalogs`, v1.1): datos críticos, criterios de aplicabilidad, sinónimos y subconjuntos de CIE-10, LOINC, CUPS y ATC por tipo de cáncer, y plantillas de preguntas. Son **datos, no código**: un artefacto JSON versionado que se monta en ambos contenedores; los dos cargan la misma versión (`CLINICAL_CATALOG_VERSION`), Backend 2 rechaza con `409` una versión distinta y cada análisis la registra (§3.3 #38).

**Por qué esta arquitectura:**
- El navegador **solo habla con `web`**. Los Route Handlers centralizan el acceso a `clinical-api`, que no publica puerto al host.
- Node/Express es la herramienta correcta para CRUD tipado, autenticación y la API de plataforma; Python/FastAPI, para el ecosistema RAG/ML.
- Aislar el servicio de IA de las bases clínicas reduce el radio de impacto de una vulnerabilidad en la capa más expuesta a entradas no confiables (documentos, corpus, salida del LLM).

**Sacrificios / déficits:**
- Mayor complejidad operativa: 2 runtimes, 2 lenguajes, autenticación servicio a servicio, un salto de red adicional en cada consulta RAG y un componente fuera de Docker (el LLM nativo).
- Riesgo de consistencia eventual: Backend 2 calcula el resultado del análisis, pero lo persiste Backend 1. Se mitiga respondiendo solo después de persistir (OL-03).
- Requiere disciplina de *contract testing* entre Node y Python para evitar *drift* entre sus specs OpenAPI.
- Hardware limitado (32 GB compartidos): concurrencia de inferencia acotada (1–2 simultáneas) y modelos de 7–8B elegidos por medición (ADR de modelos locales, 1.4).

📐 Diagramas C4 completos (contexto, contenedores, componentes y código): **[`docs/OncoLens-C4.drawio`](docs/OncoLens-C4.drawio)** (se abre con [draw.io](https://app.diagrams.net)).

```mermaid
flowchart TD
    Doctor(["Doctor · Browser (red privada/VPN)"])

    subgraph FE["web — Next.js · React 19 (BFF)"]
        Next["App Router · RSC<br/>Route Handlers: /api/auth, /api/patients, /api/documents, /api/case, /api/evidence-analyses"]
    end

    subgraph BE1["Backend 1 — clinical-api (Node · Express 5)"]
        C1["Controller<br/>Guard sesión · Authz (equipo tratante, opt-out) · Zod"]
        S1["Service<br/>Plataforma clínica · Identidad cifrada · Revisión OCR · Evidence Gateway<br/>CaseTimeline · Reconciliation · Completeness · AnalysisBasis · AnalysisMemory · StaleDetector"]
        W1["Worker<br/>cola de extracción · job de mayoría de edad"]
        R1["Repository (Prisma)"]
        C1 --> S1 --> R1
        W1 --> R1
    end

    PG[("PostgreSQL<br/>auth · identity · clinical · audit · research<br/>+ corpus (solo Backend 2)")]
    CM[("clinical-minio<br/>clinical-documents")]

    subgraph BE2["Backend 2 — rag-orchestrator (Python · FastAPI)"]
        C2["Controller<br/>/rag/query · /documents/extract · /case/summary (JWT servicio)"]
        S2["Service<br/>RAGOrchestratorService · SynthesisService · ApplicabilityService · CaseSummaryService<br/>TextExtractionService · ClinicalStructuringService · IngestionPipelineService"]
        D2["Domain<br/>umbral · relevance_score · citas · soporte NLI · orden por aplicabilidad<br/>confianza OCR · normalización terminológica · catálogos por tipo de cáncer"]
        R2["Repository<br/>MilvusRepository · CorpusCatalogRepository"]
        A2["Adapters<br/>LLM · Embedding · Reranker · NLI · OCR · PII"]
        C2 --> S2
        S2 --> D2
        S2 --> R2
        S2 --> A2
    end

    Milvus[("Milvus<br/>corpus_chunks: dense + sparse, is_current, language, cancer_type_tags")]
    LLM["LLM nativo macOS<br/>Ollama o vLLM (Metal)"]
    CAT[("packages/clinical-catalogs<br/>datos críticos · aplicabilidad · CIE-10 · LOINC · CUPS · ATC · plantillas")]
    Ext["Fuentes externas públicas de acceso abierto (texto, ADR-36)<br/>NCI PDQ (EN/ES) · PMC OA (CC0, CC BY, CC BY-SA)"]

    Doctor -- "HTTPS (CA interna)" --> Next
    Next -- "HTTP interno · cookie de sesión" --> C1
    R1 --> PG
    S1 --> CM
    S1 -- "JWT servicio · contexto desidentificado / PDF en el body" --> C2
    R2 --> Milvus
    R2 -- "rol rag_corpus: solo schema corpus" --> PG
    A2 -- "host.docker.internal · API OpenAI-compatible" --> LLM
    S2 -. "ingesta batch (licencia registrada)" .-> Ext
    S1 -. "misma versión" .-> CAT
    D2 -. "misma versión" .-> CAT
```

> La solución objetivo completa, con las capacidades Post-MVP y Futuro, está en [TO-BE](docs/TO-BE.md). Este diagrama muestra el diseño del MVP; **en el MVP entregado (S6) no hay OCR ni carga de PDFs clínicos** (Post-MVP, PRD E-17): los nodos y el Flujo 1 con OCR describen el diseño futuro. La arquitectura realmente construida está en «Estado actual».

**Flujo 1 — Carga de documento clínico (OCR) — [Post-MVP, no implementado en el MVP]:**

```mermaid
sequenceDiagram
    participant D as Doctor
    participant FE as web (Route Handler)
    participant BE1 as clinical-api
    participant PG as PostgreSQL
    participant CM as clinical-minio
    participant BE2 as rag-orchestrator

    D->>FE: Sube PDF (historia clínica / examen)
    FE->>BE1: POST /platform/patients/{patientId}/documents (cookie, streaming)
    BE1->>BE1: Guard · Authz · Zod (PDF por magic bytes, tamaño, checksum duplicado → 409)
    BE1->>CM: Guarda el binario (clave generada por el servidor)
    BE1->>PG: Document (ocr_status = pendiente)
    BE1-->>FE: 202 Accepted + Document
    Note over BE1,PG: Worker de BE1 — la tabla Document es la cola (SKIP LOCKED)
    BE1->>PG: Toma el documento (procesando, attempts++)
    BE1->>BE2: POST /documents/extract — PDF en el body + dataClassification (JWT de servicio)
    BE2->>BE2: Capa de texto u OCR → gate de PII según la clase de datos
    BE2->>BE2: Estructuración (LLM local): diagnóstico, biomarcadores, notas,<br/>eventos fechados y tratamientos previos + confianza por campo + sourceSpan
    BE2->>BE2: Propuesta de códigos contra el catálogo: CIE-10 · LOINC · CUPS · ATC (o no_mapeado) + atributos clínicos
    BE2-->>BE1: piiScan · identityFound · campos con confianza y códigos propuestos
    BE1->>BE1: ¿La identidad del documento coincide con el paciente? ¿PII no esperada?
    BE1->>BE1: Normalización final (dueño: BE1, misma versión del catálogo)
    BE1->>BE1: Reconciliación: ¿duplicado de un dato existente? → agrega fuente · ¿conflicto? → requiere_revision
    BE1->>PG: Transacción única: datos, ClinicalEvent (solo tipos sin tabla propia), PriorTreatment, ClinicalAttribute y ClinicalDataSource con entry_method=ocr,<br/>extraction_confidence, review_status → completado (o cuarentena_pii / requiere_revision_identidad / error)
    FE->>BE1: Consulta el estado del documento
    FE-->>D: Datos en la ficha y en la vista de caso con sus etiquetas de confianza, revisión y conflicto
```

**Flujo 2 — Análisis de evidencia (RAG):**

> El análisis de evidencia se implementa con un **Route Handler** de Next.js (`app/api/evidence-analyses/route.ts`), no con una Server Action: es un proxy HTTP explícito hacia `clinical-api`, controla los status codes y deja abierta la opción de streaming de progreso. En v1.1 reemplaza a la "consulta RAG" de la v1.0 (`/platform/rag/query`): la salida pasa de "recomendaciones" a un **análisis de evidencia** con síntesis, aplicabilidad, opciones descritas y Base del análisis (PRD D-01).
>
> **Decisión sobre streaming:** **nunca se transmiten al navegador tokens del LLM sin validar.** Backend 2 valida citas y soporte sobre la respuesta completa, y Backend 1 persiste el `AIAnalysisRecord` antes de responder. En el Sprint 1 la respuesta es un JSON completo (contrato de 4.1). 🚧 **Pendiente — ADR tras medir el p95 del Sprint 1 (KR2):** si la latencia afecta la experiencia, se agrega streaming de **eventos de progreso** vía SSE (recuperando evidencia → generando → validando), nunca de contenido.

```mermaid
sequenceDiagram
    participant D as Doctor
    participant FE as web (Route Handler)
    participant BE1 as clinical-api
    participant BE2 as rag-orchestrator
    participant MV as Milvus
    participant LLM as LLM nativo
    participant PG as PostgreSQL

    D->>FE: Pregunta libre o desde plantilla (fuentes, filtros, "Continuar con aviso" si hay faltantes)
    FE->>BE1: POST /platform/evidence-analyses (cookie, verificación de Origin)
    BE1->>BE1: Guard · equipo tratante · sin opt-out de analisis_ia · paciente activo · tipo de cáncer habilitado · límite por usuario
    BE1->>PG: Lee el caso: diagnóstico, atributos, biomarcadores y tendencias, ClinicalEvent, PriorTreatment, evolución,<br/>últimos N análisis del paciente (sin desactualizados ni resúmenes)
    BE1->>BE1: Checklist de datos críticos (catálogo) → faltantes · memoria rotulada "análisis previo de IA"
    BE1->>BE1: Contexto etiquetado (confianza/revisión/conflicto) + desidentificación (seudónimo por consulta, fechas relativas, enmascarado)
    BE1->>BE2: Pregunta + contexto + faltantes + memoria + dataClassification + deadline (JWT de servicio)
    BE2->>BE2: Detección de idioma + expansión bilingüe de la pregunta
    BE2->>MV: Retrieval dense (+ sparse desde el Sprint 3), filtros is_current · source_type · cancer_type · population
    MV-->>BE2: Chunks candidatos
    BE2->>PG: Metadatos estructurados de las fuentes (rol rag_corpus, schema corpus)
    BE2->>BE2: Fusión RRF + reranker → umbral de relevancia (¿sin evidencia? → fin, sin LLM ni agente)
    BE2->>LLM: Síntesis + aplicabilidad por criterio + opciones descritas (JSON por esquema, solo local si el dato es real)
    LLM-->>BE2: Respuesta
    opt Agente acotado (S4): criterios en Desconocido o síntesis sin evidencia
        BE2->>MV: Hasta 3 sub-consultas dirigidas (1 iteración, dentro del deadline)
        BE2->>LLM: Regenera solo los bloques afectados
    end
    BE2->>BE2: Validación de citas + chequeo de soporte NLI por afirmación (memoria nunca cuenta como soporte)<br/>→ válidas / descartadas · orden determinista por aplicabilidad · limitaciones estructurales
    BE2-->>BE1: synthesis + applicability + evidenceOptions + discardedOptions + limitations + agentSteps + omittedClaims + meta
    BE1->>BE1: Validar (Zod) · Base del análisis · huella del contexto
    BE1->>PG: Persistir AIAnalysisRecord (contexto, modelos, prompt, parámetros, versiones de corpus y catálogo),<br/>aparece en el timeline como evento derivado
    BE1-->>FE: Resultado (contrato EvidenceAnalysis)
    FE-->>D: Síntesis · aplicabilidad · opciones con citas y vigencia · avisos · descartadas · Base del análisis
```

### **2.2. Descripción de componentes principales:**

> Describe los componentes más importantes, incluyendo la tecnología utilizada

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| **web** (Frontend + BFF) | React 19, Next.js (App Router, RSC, Route Handlers, Server Actions), TypeScript, Tailwind CSS v4, shadcn/ui | UI del doctor y **único punto de entrada del navegador**: ficha, **vista de caso**, **panel de análisis de evidencia**, revisión, historial y evolución. Route Handlers como proxy de todos los endpoints de `clinical-api` (cookie `SameSite=Strict` + verificación de `Origin`). Sin streaming de tokens sin validar. |
| **Backend 1 — `clinical-api`** | Node.js LTS, Express 5, TypeScript, Zod, Prisma, OpenAPI/Swagger UI | Autenticación y autorización (RBAC + equipo tratante + marcas de opt-out), identidad cifrada con índice ciego, pacientes, episodios, documentos, revisión de datos extraídos, **caso longitudinal** (timeline, tratamientos previos, evolución), **reconciliación y normalización final** (dueño; Backend 2 solo propone códigos), **checklist de faltantes**, módulo único `evidence-analysis`: gateway del análisis de evidencia e historial (**Base del análisis**, **memoria de análisis**, **detección de desactualizados**), persistencia de análisis, retención (política) y auditoría. *Worker* de extracción y *job* de mayoría de edad. Dueño exclusivo de PostgreSQL y `clinical-minio`. |
| **`packages/clinical-catalogs`** *(v1.1)* | Artefacto JSON versionado, montado en ambos contenedores | Catálogos clínicos por tipo de cáncer: matriz "ítem → campo" (PRD RN-29), datos críticos y reglas condicionales, criterios de aplicabilidad (y cuáles son excluyentes), sinónimos, subconjuntos de CIE-10, LOINC, CUPS y ATC, y plantillas de preguntas. Los valida el oncólogo (PRD RN-20). |
| **PostgreSQL** | PostgreSQL | Único motor relacional. Schemas `auth`, `identity`, `clinical`, `audit` y `research` (Backend 1) y `corpus` (catálogo del corpus, Backend 2, con rol propio y sin acceso a los demás schemas) (§3.1). |
| **clinical-minio** | MinIO | Binarios de los documentos clínicos (bucket `clinical-documents`). Instancia separada del MinIO de Milvus; solo `clinical-api` tiene credenciales y ruta de red. |
| **Backend 2 — `rag-orchestrator`** | Python, FastAPI, Pydantic, OpenAPI | Orquestador RAG (expansión bilingüe, recuperación híbrida, *reranker*, generación de **síntesis**, **aplicabilidad** y **opciones descritas**, orden por aplicabilidad, **agente acotado de búsqueda complementaria**, validación de citas, chequeo NLI); **resumen del caso**; extracción de documentos (capa de texto u OCR, gate de PII, estructuración con confianza por campo, eventos, tratamientos previos, atributos y **propuesta de códigos terminológicos**); ingesta del corpus de fuentes abiertas con licencias y **metadatos estructurados**. *Embeddings*, *reranker* y NLI corren en CPU dentro del contenedor. |
| **Milvus** | Milvus standalone (+ etcd + MinIO propio) | Chunks del corpus con vectores dense y sparse y metadatos de filtrado (`is_current`, `source_type`, `language`, `cancer_type_tags`). |
| **LLM nativo** | Ollama o vLLM en macOS (Metal), API compatible con OpenAI | Generación de respuestas, estructuración de documentos y expansión bilingüe. Modelo fijado por el ADR de modelos locales (1.4). La nube solo se usa con datos sintéticos. |

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

> Representa la estructura del proyecto y explica brevemente el propósito de las carpetas principales, así como si obedece a algún patrón o arquitectura específica.

Monorepo tipo `apps/` + `packages/` (npm workspaces). Dentro de cada app se aplica **Controller → Service → Repository**: agrupado por módulo de dominio en Backend 1, y con nomenclatura Hexagonal/Clean Architecture en Backend 2, que añade una capa **domain** para reglas puras y **Adapters** para las integraciones:

```
OncoLens/
├── apps/
│   ├── web/                              # Frontend + BFF — Next.js, React 19, App Router
│   │   ├── app/
│   │   │   ├── (dashboard)/               # Listado, ficha, vista de caso, panel de análisis de evidencia, revisión, historial
│   │   │   └── api/                       # Route Handlers: auth · patients · documents · case · evidence-analyses (proxy hacia clinical-api)
│   │   └── components/                    # shadcn/ui + componentes propios (Atomic Design)
│   │
│   ├── clinical-api/                      # Backend 1 — Node.js LTS + Express 5
│   │   ├── src/
│   │   │   ├── modules/                   # users · patients · identity · episodes · opt-outs · documents
│   │   │   │   │                          # clinical-data (revisión) · treatments · retention · audit
│   │   │   │   │                          # v1.1: case-timeline · clinical-events · clinical-attributes · reconciliation (normalización final) · completeness
│   │   │   │   │                          #       evidence-analysis (módulo único: gateway, historial, analysis-basis, analysis-memory, stale-detector) · feedback
│   │   │   │   │                          # cada módulo: *.controller.ts · *.service.ts · *.repository.ts · *.schema.ts (Zod)
│   │   │   ├── workers/                   # cola de extracción · job de mayoría de edad (job de retención: Post-MVP)
│   │   │   ├── middleware/                # auth · authorize · origin-check · rate-limit · error-handler
│   │   │   ├── infrastructure/            # prisma client, crypto (cifrado + HMAC), minio client, rag-orchestrator.client.ts
│   │   │   └── routes/
│   │   ├── prisma/                        # schema.prisma, migraciones, seed (solo sintético)
│   │   └── openapi.yaml                   # contrato del proveedor: fuente única (contract-first)
│   │
│   └── rag-orchestrator/                  # Backend 2 — Python + FastAPI
│       ├── app/
│       │   ├── api/                       # routers: /rag/query, /documents/extract, /case/summary
│       │   ├── application/               # RAGOrchestratorService (incluye el agente acotado), SynthesisService, ApplicabilityService,
│       │   │                              # CaseSummaryService, TextExtractionService,
│       │   │                              # ClinicalStructuringService, IngestionPipelineService
│       │   ├── domain/                    # reglas puras: umbral, relevance_score, citas, soporte, orden por aplicabilidad,
│       │   │                              # confianza OCR, normalización terminológica, regla de proveedores
│       │   ├── infrastructure/
│       │   │   ├── milvus/                # MilvusRepository
│       │   │   ├── catalog/               # CorpusCatalogRepository (PostgreSQL, schema corpus) + migraciones Alembic
│       │   │   ├── embeddings/ · reranker/ · nli/ · ocr/ · pii/
│       │   │   └── llm/                   # LLMAdapter (local OpenAI-compatible; nube solo con datos sintéticos)
│       │   │                              # (sin acceso a schemas clínicos ni a clinical-minio)
│       │   └── schemas/                   # Pydantic; generated/ se genera desde openapi.yaml (no editar)
│       ├── openapi.yaml                   # contrato del proveedor: fuente única (contract-first)
│       └── requirements.txt
│
├── packages/
│   ├── api-contracts/                     # generado desde los openapi.yaml (no editar): tipos, clientes
│   │                                      # y schemas Zod compartidos por web y clinical-api (src/zod/)
│   ├── test-support/                      # handlers de MSW construidos desde contracts/examples/ (mocks solo en los bordes)
│   └── clinical-catalogs/                 # v1.1 — artefacto JSON versionado, montado en ambos contenedores (datos, no código):
│                                          # datos críticos · criterios de aplicabilidad · sinónimos ·
│                                          # subconjuntos CIE-10 / LOINC / CUPS / ATC · plantillas de preguntas
│
├── data/                                   # ⚠️ repo PÚBLICO: solo datos sintéticos y corpus público
│   ├── raw/ · normalized/                 # corpus externo público (con licencia registrada)
│   └── evaluation/                        # datasets SINTÉTICOS y definiciones; los datos reales anonimizados
│                                          # viven fuera del repo (volumen local cifrado, .gitignore)
│
├── docs/
│   ├── PRD.md                             # Product Requirements Document v1.3 (requisitos, reglas, NFR, trazabilidad)
│   ├── AS-IS.md                           # proceso actual del oncólogo (Discovery)
│   ├── TO-BE.md                           # solución objetivo por fases (MVP · Post-MVP · Futuro)
│   ├── OncoLens-C4.drawio                 # diagramas C4: contexto, contenedores, componentes y código
│   ├── architecture/adr/                  # ADRs pendientes: modelos locales, fuentes y licencias, evaluación RAG,
│   │                                      # scoring de evidencia clínica, streaming de progreso
│   ├── api/
│   ├── rag/
│   └── ux/                                # flujo E2E y sistema de diseño (Pre-S1) y pantallas por sprint
│
├── backlog/                                # features e historias (fuente de verdad; Linear OncoLens-1 es el espejo),
│                                           # requisitos, ADRs, trazabilidad y auditoría
├── contracts/examples/                      # ejemplos de request/response de los dos OpenAPI (casos borde incluidos)
├── openspec/                               # Spec-Driven Development (OpenSpec)
│   ├── config.yaml                         # contexto, invariantes y reglas por artefacto
│   ├── specs/                              # contrato verificable del comportamiento actual, por capacidad
│   └── changes/                            # un change por historia (l1d-<nn>-<slug>); archive/ al cierre del sprint
├── .claude/                                # Claude Code: agents/, skills/, commands/opsx/, hooks/, settings.json
├── infra/docker/                           # docker-compose.yml, redes clinical-net / ai-net / corpus-db-net, pg_hba.conf, certs/
├── scripts/                                # claves, certificados, buckets, preflight real-data, quality/ (chequeos de la CI)
├── quality-thresholds.json                 # umbrales de tamaño, complejidad y cobertura (única fuente, RN-22)
├── .github/workflows/                      # CI: build, tests, validación OpenAPI, escaneo de secretos/PII
├── CLAUDE.md                               # reglas: Backend 2 solo el schema corpus (nunca datos clínicos) ni clinical-minio, sesión ≠ credencial de servicio,
│                                           # datos reales nunca a la nube ni al repo, identidad nunca fuera de clinical-api
└── package.json                            # workspaces: ["apps/*", "packages/*"] (npm)
```

### **2.4. Infraestructura y despliegue**

> Detalla la infraestructura del proyecto, incluyendo un diagrama en el formato que creas conveniente, y explica el proceso de despliegue que se sigue

Entorno local: **Docker Compose** en una MacBook Pro M5 (32 GB) y **un componente nativo** fuera de Compose, el LLM, para aprovechar la GPU. Milvus *standalone* requiere sus dependencias propias (`etcd` y `MinIO`). Los documentos clínicos viven en un **MinIO separado** (`clinical-minio`).

```mermaid
flowchart TD
    VPN(["Oncólogos · red privada / VPN · HTTPS"])
    subgraph Host["MacBook Pro M5 (FileVault)"]
        LLM["LLM nativo<br/>Ollama o vLLM (Metal)"]
        subgraph Compose["Docker Compose (infra/docker/docker-compose.yml)"]
            subgraph CN["red clinical-net"]
                FE["web<br/>único puerto publicado (HTTPS)"]
                BE1["clinical-api<br/>sin puerto al host"]
                CM[("clinical-minio")]
            end
            PG[("postgres<br/>clinical-net + corpus-db-net")]
            subgraph AN["red ai-net"]
                BE2["rag-orchestrator<br/>sin puerto al host"]
                MV[("milvus-standalone")]
                ETCD["milvus-etcd"]
                MMINIO["milvus-minio"]
            end
        end
    end
    VPN --> FE
    FE --> BE1
    BE1 --> PG
    BE1 --> CM
    BE1 -- "JWT servicio" --> BE2
    BE2 -- "corpus-db-net · rol rag_corpus" --> PG
    BE2 --> MV
    MV --> ETCD
    MV --> MMINIO
    BE2 -- "host.docker.internal" --> LLM
```

- **Puertos:** solo `web` publica un puerto, y solo en la interfaz de la red privada o VPN. `clinical-api` y `rag-orchestrator` no publican puertos al host.
- **Redes:** `clinical-net` (web, `clinical-api`, PostgreSQL, `clinical-minio`), `ai-net` (`clinical-api`, `rag-orchestrator`, Milvus) y `corpus-db-net` (solo `rag-orchestrator` y PostgreSQL). `rag-orchestrator` no tiene ruta hacia `clinical-minio`. En PostgreSQL, `pg_hba.conf` solo acepta al rol `rag_corpus` desde `corpus-db-net` (TLS + SCRAM), y ese rol no tiene permisos fuera del schema `corpus`.
- **Entornos:** `local` (desarrollo, solo datos sintéticos) y `piloto` (10 oncólogos; datos reales solo después del gate G-piloto, §2.5). No hay entorno cloud en esta versión.
- **Operación del piloto:** FileVault activo, *backups* cifrados fuera del equipo (rotación corta, coherente con la retención), prueba de restauración por sprint y apagado y arranque documentados.
- **Despliegue:** arrancar el LLM nativo y luego `docker compose -f infra/docker/docker-compose.yml up -d` (ver 1.4).

### **2.5. Seguridad**

> Enumera y describe las prácticas de seguridad principales que se han implementado en el proyecto, añadiendo ejemplos si procede

**Autenticación — dos mecanismos separados, nunca intercambiables:**

```mermaid
flowchart LR
    B["Browser"] -- "HttpOnly Secure SameSite=Strict Cookie" --> N["web (Route Handlers)"]
    N -- "misma cookie de sesión (red interna)" --> BE1["clinical-api"]
    BE1 -- "JWT de servicio ES256/RS256" --> BE2["rag-orchestrator"]
```

- **Sesión del doctor:** cookie `oncolens_session` `HttpOnly` + `Secure` + `SameSite=Strict` con un **token opaco** (no JWT), guardado solo como `token_hash` en `Session`.
  - Se rota al iniciar sesión.
  - Expira a las **8 h**, con cierre por **30 min** de inactividad.
  - **Bloqueo de 15 min tras 5 intentos fallidos**, por cuenta y por IP.
  - **Logout** con revocación.
  - Contraseñas con **Argon2id**.
  - Todos los valores son configurables.
  - Alta y baja de usuarios por un script de administración (CLI).
- **CSRF:** `SameSite=Strict` más verificación de la cabecera `Origin` en todos los Route Handlers que mutan.
- **Guard** en `clinical-api`: valida la sesión en cada request antes de enrutar.
- **Autorización:** RBAC (`Role`/`Permission`) para las *acciones*. **Equipo tratante** (`CareTeamMember`: varios doctores activos por paciente, uno principal) para decidir *sobre qué pacientes* (Post-MVP, PRD B-03). El rol `admin` gestiona cuentas, altas de pacientes y marcas de opt-out, pero **no lee datos clínicos ni análisis** (mínimo privilegio, PRD v1.4 E-04).
- **Clases de datos:**
  - `sintetico`: identificación aleatoria y distintivo visible.
  - `real_anonimizado`: calibración y pruebas.
  - `real_identificado`: pacientes del piloto con documento y nombres, amparados en el contrato marco.
- **Identidad cifrada:**
  - Documento y nombres viven en el schema `identity`, cifrados en la aplicación con AES-256-GCM.
  - Un **índice ciego HMAC-SHA256** permite buscar el documento de forma exacta.
  - Las claves solo están en `clinical-api`.
  - La identidad **nunca** sale de `clinical-api` hacia el LLM, el histórico, los *logs* ni la auditoría. Solo la ve el doctor autorizado, y cada vista queda auditada.
  - Ver §3.3 #6.
- **Desidentificación hacia la IA:**
  - El contexto que va a Backend 2 lleva un `pseudoPatientId` **aleatorio por consulta** (nunca en el prompt) y fechas relativas.
  - El **texto libre** (pregunta y notas) se enmascara con un detector de PII, cuyos formatos son configurables sin asumir un país.
  - Aplica también al contexto ampliado de v1.1: eventos, tratamientos previos, faltantes y la **memoria de análisis previos** (pregunta enmascarada, sin identidad, fechas relativas).
  - Esto aplica **siempre**, no "cuando sea necesario".
- **Memoria de análisis no citable** (v1.1, PRD RN-24): los últimos N análisis **del paciente** (todo el equipo tratante; sin desactualizados ni resúmenes) entran al contexto rotulados como "análisis previo de IA" y delimitados como datos. Nunca son citables ni cuentan como soporte en el chequeo NLI, para que la IA no se retroalimente con sus propias salidas. Hay un test que lo verifica.
- **Gate de PII en documentos:**
  - En `sintetico` y `real_anonimizado`, cualquier PII lleva a `cuarentena_pii`.
  - En `real_identificado` se esperan la identidad del propio paciente (usada para verificar que el documento corresponde) y cualquier otra PII se enmascara.
- **Regla de proveedores:** Backend 1 envía `dataClassification` y Backend 2 **solo** usa modelos locales para datos reales, sin *fallback* a la nube. Hay un test que lo verifica.
- **Credencial de servicio** (Backend 1 → Backend 2): JWT con **firma asimétrica (ES256 o RS256)**.
  - Solo `clinical-api` tiene la clave privada.
  - Claims `iss = clinical-api`, `aud = rag-orchestrator` y `exp` corto, con el algoritmo fijado.
  - La sesión del doctor **nunca** viaja hasta Backend 2.
- **Aislamiento de Backend 2:** sin credenciales ni red hacia `clinical-minio`. En PostgreSQL solo usa el rol `rag_corpus`:
  - `USAGE` y DML solo sobre el schema `corpus`;
  - `REVOKE ALL` sobre `auth`, `identity`, `clinical`, `audit` y `research`, más `ALTER DEFAULT PRIVILEGES` para las tablas futuras;
  - `pg_hba` restringido a `corpus-db-net` con TLS;
  - `CONNECTION LIMIT` y *timeouts*;
  - tests de CI que verifican *permission denied* sobre todos los schemas clínicos.

  **Riesgo residual aceptado:** Backend 2 comparte servidor con los datos clínicos, así que un escalamiento de privilegios en PostgreSQL podría exponerlos. Se mitiga con los tests, el `preflight` y PostgreSQL actualizado. El PDF viaja en el cuerpo del request y Backend 2 no lo persiste ni lo registra en *logs*.
- **Schemas separados** en PostgreSQL: `auth`, `identity`, `clinical`, `audit`, `research` (rol de solo inserción) y `corpus` (rol `rag_corpus`, sin datos de pacientes).
- **Cifrado:** FileVault y volúmenes cifrados; TLS hacia PostgreSQL (`sslmode=require`); HTTPS con una CA interna hacia el navegador.
- **Validación de entrada** en cada borde: Zod en Backend 1, Pydantic en Backend 2. PDFs validados por *magic bytes* y duplicados por checksum.
- **Consentimientos externos con opt-out** (v1.2, PRD FR-16, RN-15):
  - Los consentimientos (`analisis_ia`, `investigacion`) se **firman y custodian en el sistema externo** de la entidad médica; OncoLens no los almacena.
  - En el MVP se **presume** el consentimiento para los pacientes con referencia de convenio registrada, salvo una **marca de opt-out** (`PatientOptOut`) que solo registra el administrador, con la referencia al documento externo.
  - Opt-out de `analisis_ia` → `403` en toda generación con IA (análisis, resumen del caso, re-ejecución, agente). Opt-out de `investigacion` → se borra el histórico y no se escribe el snapshot al egresar.
  - En menores se registra el **representante legal** (su firma reposa en el sistema externo). Al cumplir la mayoría de edad, el job marca "requiere ratificación" para que se gestione en el sistema externo.
- **Paciente egresado:** no admite ningún registro (análisis, resúmenes, cargas ni evolución) hasta su reactivación (PRD RN-17).
- **Retención:**
  - Hasta 10 años desde la aceptación del contrato o la primera cita, renovación automática hasta 20.
  - Al vencer o con la **baja total** se borran la identidad, los representantes, el histórico y los PDFs, y el resto queda seudonimizado.
  - El **opt-out de investigación** borra solo el histórico.
  - No aplica a los datos anonimizados.
  - **MVP (v1.1, D-15):** la política y los campos `retention_*` se registran desde el alta. Como ningún dato vence durante el piloto, el **job automático** con aviso a 90 días pasa a Post-MVP, sujeto a validación legal (PRD TBD-16). Las bajas sí están en el MVP.
- **Gate G-piloto:** ningún dato real entra a la aplicación antes del Sprint 5. `REAL_ANONYMIZED_ENABLED` y `REAL_IDENTIFIED_ENABLED` exigen:
  - autorización por equipo tratante (**Post-MVP desde v1.3**: la autorización por paciente la gestiona un sistema externo y el `preflight` solo la declara como informativa; PRD B-03);
  - auditoría;
  - gate de PII;
  - regla de proveedores;
  - `clinical-minio` separado;
  - acceso por VPN con HTTPS;
  - *backups* cifrados;
  - convenio registrado y procedimiento documentado de registro de opt-out con la entidad médica (PRD TBD-21);
  - política de retención registrada (campos `retention_*` poblados; el job es Post-MVP);
  - para datos identificados, además: identidad cifrada y reglas para menores.

  `oncolens preflight real-data` lo verifica.
- **Trazabilidad:** cada análisis se persiste con las citas como **snapshot autocontenido**, el contexto enviado, los faltantes, los análisis previos usados, la Base del análisis, los modelos, la versión del prompt, los parámetros y las versiones del corpus y del catálogo (§3.2).
- **Catálogos en el repo público:** `packages/clinical-catalogs` solo contiene los subconjuntos de CIE-10, LOINC, CUPS y ATC que permiten los términos de uso de cada estándar (PRD TBD-17).
- **Rate limiting:** 6 generaciones con IA por minuto y 1 en curso por usuario y paciente en Backend 1, para **análisis, resumen del caso y re-ejecución** (PRD RN-30); semáforo de inferencia compartido en Backend 2 (`429` con `Retry-After`). Todos los valores son configurables.
- **Repositorio público:** nunca contiene datos reales ni secretos; CI escanea secretos y PII.

### **2.6. Tests**

> Describe brevemente algunos de los tests realizados

| Servicio | Herramientas | Enfoque |
|---|---|---|
| Backend 1 (Node) | Vitest, Supertest, PostgreSQL de test (Testcontainers o servicio de CI), MSW; StrykerJS (US-185): Post-MVP | **Integración como nivel principal** (API contra BD real, HTTP saliente con MSW) y unitarios de lógica pura; *mutation testing* sobre auth, autorización y cifrado. Unitarios v1.1: checklist de faltantes (determinismo y reglas condicionales), reconciliación (duplicado, conflicto, nunca fusión incorrecta), timeline (fecha incierta), Base del análisis, detector de desactualizados y selección de la memoria. Unitarios v1.2: matriz ítem → campo, normalización final de datos manuales, dos marcas de desactualizado y cascada. Tests de seguridad: no-fuga de PII (incluida PII sembrada en texto libre, en eventos, atributos y en la memoria de análisis), cifrado e índice ciego, CSRF y `Origin`, gate G-piloto, **`403` por opt-out en toda generación con IA**, **`422` en cualquier registro sobre un paciente egresado**, bajas, clases de datos. |
| Backend 2 (Python) | Pytest, FastAPI TestClient, `respx` | Unitarios de `domain/` (umbral, `relevance_score`, citas, soporte, orden determinista por aplicabilidad, normalización terminológica, confianza OCR, regla de proveedores) e integración de `/rag/query`, `/documents/extract` y `/case/summary`, con el schema `corpus` real y adapters falsos para LLM, Milvus, *embeddings*, *reranker*, NLI y OCR. Test de que un análisis previo nunca cuenta como soporte (RN-24). v1.2: agregación de aplicabilidad por opción, verbalización de datos para el NLI, límites del agente (iteraciones, sub-consultas, deadline) y `409` por versión de catálogo distinta. |
| Frontend | Vitest, Testing Library, MSW | Comportamiento de componentes y hooks contra `/api/*` con handlers desde `contracts/examples/`; textos obligatorios (RN-19, RN-23), avisos no bloqueantes (RN-26) y accesibilidad. |
| E2E | Playwright | Flujos del doctor contra el stack de Compose con datos sintéticos y LLM fingido (`LLM_PROVIDER=fake`): login → listado → ficha → vista de caso → faltantes → análisis → síntesis, aplicabilidad y opción con cita; sin evidencia; carga → estado → datos etiquetados → documento de origen; registro de evolución → análisis desactualizado → re-ejecutar y comparar. |
| Lenguaje | Lista de términos prohibidos | Ninguna salida del set de evaluación ni texto de UI contiene formulaciones prescriptivas (PRD RN-23). |

**Estrategia: TDD proporcional al riesgo** (detalle en `CLAUDE.md`, Política TDD):
- **TDD estricto en doble bucle** en reglas RN de dominio, services con lógica y endpoints: primero el test de aceptación del AC en rojo (commit `test(L1D-nn)`), dentro los unitarios uno a la vez con el mínimo código (`feat`), y refactor en verde. En la UI, el test del AC primero; en migraciones, infraestructura y configuración, test después; prompts, modelos y umbrales se validan con la suite de evaluación (OL-06), no con TDD.
- **Mocks solo en los bordes** (HTTP saliente, LLM, Milvus, OCR, MinIO, nube), nunca módulos propios; reloj y generadores de IDs inyectados y congelados en los tests.
- **Higiene en la CI** (US-213): falla con tests desactivados o enfocados y con mocks fuera del borde; alerta por AC sin test de aceptación y por cobertura baja de las líneas cambiadas, sin umbral global. Un test inestable se arregla o se quita, nunca se reintenta en silencio.

**Contract testing (contract-first, provider-driven):** cada backend es dueño de su `openapi.yaml` (congelado en el Pre-S1, US-033), que cambia antes que el código; desde él se generan los tipos, clientes y schemas Zod (`packages/api-contracts`, compartidos por `web` y `clinical-api`) y los modelos Pydantic. Cada backend valida sus respuestas reales contra su propio spec en los tests de integración (US-214), `oasdiff` detecta cambios incompatibles contra `main` y los mocks de MSW y `respx` se construyen desde `contracts/examples/`, así que un consumidor no puede probar contra una forma que el proveedor no tiene.

**Evaluación de calidad de la IA y del valor clínico (OL-06):** es un entregable desde el Sprint 1 (baseline) y es **obligatoria en cada PR que cambie un modelo, un prompt, un umbral, un catálogo o el corpus**.
- **Datasets:** preguntas en español e inglés por tipo de cáncer, preguntas sin evidencia, documentos de OCR de referencia y PII sembrada. En v1.1 se agregan: casos con eventos y tratamientos previos conocidos, duplicados y conflictos sembrados, términos para mapear, **faltantes sembrados**, **discrepancias sembradas** y fuentes con **aplicabilidad conocida**. En el repo solo hay datos sintéticos; los reales anonimizados se usan fuera del repo desde el Sprint 1–2.
- **Métricas iniciales:** recall@10 ≥ 0,80 (≥ 0,70 de español a inglés), MRR ≥ 0,60, fidelidad ≥ 0,90, precisión de citas ≥ 0,90, exactitud de "sin evidencia" ≥ 0,90, OCR por campo crítico ≥ 0,95 y sensibilidad de PII ≥ 0,95. En v1.1 se agregan: eventos correctos ≥ 0,95, faltantes (sensibilidad ≥ 0,95, especificidad ≥ 0,90), mapeo terminológico ≥ 0,95, discrepancias reportadas ≥ 0,80, salidas prescriptivas = 0. Se ajustan con el baseline.
- **Métricas de valor (PRD §2.2):** baseline manual de VM-1 (tiempo para reconstruir el caso) y VM-2 (tiempo hasta evidencia aplicable) antes de cerrar el S1; VM-3 a VM-6 en la demo y el piloto. El protocolo queda por definir (PRD TBD-11).
- **Validación clínica:** un oncólogo revisa una muestra; los reportes distinguen lo validado clínicamente de lo que no.

### **2.7. Observabilidad**

> Logs, métricas y monitoreo — cómo se diagnostica el sistema en ejecución, distinto de la trazabilidad *de negocio* ya cubierta en 2.5.

- **Logs estructurados (JSON)** en ambos backends, con un `traceId` propagado (`X-Trace-Id`). **Nunca** registran identidad, PHI, secretos ni URLs o contenidos de documentos; los pacientes se referencian por su UUID.
- **Métricas** (`/metrics`, formato Prometheus), desde el Sprint 1 para las de IA:
  - latencia por endpoint y tasa de error;
  - duración de expansión, recuperación, *rerank*, generación (síntesis, aplicabilidad, resumen del caso) y chequeo NLI;
  - afirmaciones descartadas y omitidas por análisis, análisis con faltantes críticos y términos `no_mapeado`;
  - sub-consultas del agente por análisis, criterios resueltos por la búsqueda complementaria (G-16) y análisis en los que el agente se cortó por *deadline*;
  - tokens por consulta y longitud de la cola de inferencia;
  - tiempo de OCR;
  - documentos en cuarentena y pendientes de revisión.
- **Health checks:** `/health` en ambos backends, usado por Docker Compose. `rag-orchestrator` además verifica el LLM nativo y responde `503 LOCAL_LLM_UNAVAILABLE` si no está.
- 🚧 **Pendiente — ADR futuro:** Prometheus + Grafana y *tracing* distribuido (OpenTelemetry).

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

El modelo de datos completo vive en un solo documento: **[`docs/architecture/data-model.md`](docs/architecture/data-model.md)**. Es la **fuente única** del DDL por schema, la colección de Milvus, los diagramas, la matriz de permisos y el aislamiento del rol `rag_corpus`. Este readme no repite el DDL ni los diagramas del modelo, para que no puedan divergir `[Pre-S1 resp. 29]`; las migraciones (US-038 y US-058) implementan ese documento sin decidir nada nuevo.

Hay dos modelos, alineados con la regla de ownership de la sección 2:
- el **relacional** (PostgreSQL + `clinical-minio`, propiedad exclusiva de Backend 1);
- el del **corpus científico** (Milvus + catálogo en el schema `corpus` de PostgreSQL + MinIO de Milvus, propiedad de Backend 2).

El proyecto usa **solo dos motores de base de datos: PostgreSQL y Milvus**. No hay FKs reales entre ambos, solo referencias lógicas.

**Schemas** (detalle de tablas y columnas en el documento enlazado): `auth`, `identity` (cifrado), `clinical`, `audit`, `research` (solo inserción) y `corpus` (propiedad de Backend 2, Prisma lo excluye).

**Vacíos resueltos respecto del DDL y el diagrama que este readme contenía** (cada uno con su origen en la sección 10 del documento enlazado):
- vacío resuelto (US-033): tabla hija `clinical.diagnosis_grading` (Gleason/ISUP y Nottingham) y `Diagnosis.grade` como texto derivado, DEC-05 `[Pre-S1 resp. 1, 2, 18, 29]`;
- vacío resuelto (US-033): `clinical.analysis_follow_up` para las preguntas de seguimiento, sin `pseudoPatientId` ni identidad, con `trace_id` y versiones `[Pre-S1 resp. 14, 19, 23, 29]`;
- vacío resuelto (US-033): `auth.user.account_status` (`pendiente | activo | desactivado | rechazado`) reemplaza a `is_active` `[Pre-S1 resp. 16]`;
- vacío resuelto (US-033): matriz de permisos con códigos concretos y sí/no por rol; `admin` sin lectura clínica; `audit:read_patient` no para todos `[Pre-S1 resp. 17, 24, 27, 29]`;
- vacío resuelto (US-033): `corpus_document.license_class` con cuatro valores y la ingesta del MVP filtrada por `CORPUS_ACCEPTED_LICENSES` `[Pre-S1 resp. 21]`;
- vacío resuelto (US-033): `corpus_chunks.dense_vector` con dimensión `EMBEDDING_DIM`, sin valor fijo (lo fija ADR-39 y lo aplica US-058) `[Pre-S1 resp. 3]`;
- vacío resuelto (US-033): aislamiento del rol `rag_corpus` con `ALTER DEFAULT PRIVILEGES FOR ROLE <rol de migraciones>`, `REVOKE ALL ON SCHEMA public FROM PUBLIC` y `pg_hba` `[Pre-S1 resp. 29]`;
- vacío resuelto (US-033): `ai_analysis_record.patient_data_links` resuelve las referencias opacas `r1…rN` de la respuesta `[Pre-S1 resp. 29]`.

### **3.2. Descripción de entidades principales:**

> Recuerda incluir el máximo detalle de cada entidad, como el nombre y tipo de cada atributo, descripción breve si procede, claves primarias y foráneas, relaciones y tipo de relación, restricciones (unique, not null…), etc.

*(Atributos, tipos, PK/FK y restricciones principales ya detallados en 3.1. Aquí se describen el propósito y las decisiones de cada entidad.)*

**PostgreSQL:**
- **User / Role / Permission / RolePermission:** RBAC completo. `User` guarda el hash Argon2id y el estado de bloqueo por intentos fallidos.
- **Session:** sesión persistida con token opaco (solo `token_hash`), revocable, con expiración absoluta y por inactividad.
- **Patient:** entidad clínica **sin datos personales**. Su `id` (UUID) es lo que usan las FKs, la API y los *logs*. Campos principales:
  - `data_origin`: clase de datos.
  - `source_dataset` y `agreement_reference`: origen y convenio.
  - `retention_*`: plazos.
  - `requires_ratification`: marca la mayoría de edad.
- **PatientIdentity (schema `identity`):** tipo y número de documento más nombres, **cifrados en la aplicación**, con un índice ciego HMAC para la búsqueda exacta. Los pacientes sintéticos usan el tipo `sintetico` y los anonimizados el tipo `seudonimo`, para que nunca colisionen con documentos reales.
- **LegalRepresentative (schema `identity`):** representante legal de un paciente menor, con los mismos datos cifrados. Es obligatorio registrarlo para un paciente con tarjeta de identidad (se mantiene, D-14). Su **firma del consentimiento reposa en el sistema externo** (v1.2); OncoLens guarda `registered_at` y la vigencia.
- **CareEpisode:** episodios de atención. El **egreso** cierra el episodio (lo ejecuta el tratante principal o un administrador) y la **reactivación** abre uno nuevo, conservando la historia.
- **CareTeamMember:** equipo tratante con varios doctores activos y uno principal. Es la base de la autorización por paciente.
- **PatientOptOut** *(v1.2, reemplaza a `PatientConsent`)*: los consentimientos se firman y custodian en el **sistema externo** de la entidad médica. En el MVP se **presume** el consentimiento bajo el convenio (PRD RN-15) y OncoLens solo guarda las **marcas de opt-out** (`analisis_ia`, `investigacion`) que registra el administrador, con la referencia al documento externo. La vigente es la última de cada tipo. Opt-out de `analisis_ia` bloquea toda generación con IA; opt-out de `investigacion` borra el histórico de investigación.
- **IntakeDraft:** borrador del registro asistido por OCR, con sugerencias y su confianza. El OCR nunca crea pacientes: el doctor confirma.
- **Diagnosis:** modelo **genérico por tipo de cáncer**. Desde v1.2 incluye `histology` (con código del catálogo) y `grade`, porque son datos críticos del checklist (RN-29). `staging_system` y `stage_value` cubren TNM (mama y próstata) y grupos de riesgo (leucemia); en próstata, **Gleason/grupo ISUP va en `grade`** (v1.3, PRD B-08); `performance_scale` y `performance_value` cubren ECOG, Karnofsky y Lansky.
  - **Regla de vigencia por fecha:** un diagnóstico extraído con fecha anterior al vigente se guarda como histórico. Uno con fecha posterior, o sin fecha confiable, queda `requiere_revision` en conflicto con el vigente. El oncólogo lo confirma o lo descarta.
  - Un dato de OCR nunca reemplaza en silencio a uno verificado.
- **ClinicalNote / Exam / Biomarker:** datos clínicos con su procedencia.
  - `entry_method`: `ocr`, `manual`, `manual_correction` o `seed`.
  - **Dos etiquetas independientes:** `extraction_confidence` (alta, media o baja; se calcula con señales deterministas, nunca con la confianza que reporta el LLM) y `review_status`.
  - `Biomarker.significance_source` indica si el semáforo viene del documento, de una regla del catálogo o de una inferencia de IA. Una inferencia de IA tiene un tope de confianza `media` y siempre queda para revisión.
  - `source_span` permite abrir el PDF en el valor exacto.
  - Los datos `rechazado` o `reemplazado` no entran al RAG ni a la ficha.
- **Document:** metadatos del archivo. El binario está en `clinical-minio`. La tabla funciona como **cola de extracción** (`SKIP LOCKED`, `attempts`, `processing_started_at`). `checksum` detecta duplicados, y los estados `cuarentena_pii` y `requiere_revision_identidad` bloquean la persistencia de datos clínicos.
- **Treatment:** decisión clínica real, con un vínculo opcional al análisis que la originó (Sprint 4) y fármacos normalizados con ATC. No puede vincularse a una opción descartada. Al registrarse crea un `ClinicalEvent` de tipo `decision_oncolens`.
- **PriorTreatment** *(v1.1)*: línea terapéutica recibida antes o fuera de OncoLens (esquema con ATC, procedimiento con CUPS, entorno, fechas, motivo de fin). Se extrae por OCR o se registra a mano, con la misma confianza, revisión y `source_span` que un biomarcador. Reemplaza el uso de `ClinicalNote.note_type = tratamiento_previo`.
- **ClinicalEvent** *(v1.1; alcance ajustado en v1.2, §3.3 #32)*: guarda **solo** los eventos sin tabla propia: cirugía, procedimiento, respuesta, progresión, toxicidad (con grado), recaída y otra evolución que registra el oncólogo. El timeline **deriva** en la vista los eventos de diagnóstico (`Diagnosis`), examen (`Exam`), inicio y fin de tratamiento previo (`PriorTreatment`), decisión (`Treatment`) y análisis o resumen (`AIAnalysisRecord`), para no tener dos fuentes de verdad. `date_precision = incierta` lo envía a la sección "sin fecha confiable". El registro de evolución exige un paciente activo.
- **ClinicalAttribute** *(v1.2)*: atributos clínicos del catálogo que no tienen tabla propia (estado menopáusico, estado de castración, sitios metastásicos…), con clave del catálogo, valor, fecha y procedencia. Garantiza que todo ítem del checklist y de los criterios de aplicabilidad tenga un campo de destino (PRD RN-29).
- **ClinicalDataSource** *(v1.1)*: permite que un dato fusionado por reconciliación tenga **varias fuentes**; cada una abre su documento en el fragmento correspondiente.
- **Normalización terminológica** *(v1.1; ownership en v1.2, §3.3 #33)*: `Diagnosis.icd10_code` (CIE-10), `Biomarker.loinc_code` (LOINC), `ClinicalEvent.cups_code` / `PriorTreatment.cups_code` (CUPS) y `atc_codes` (ATC), con `mapping_status` en **toda** entidad con códigos. Backend 2 **propone** el código durante la extracción; **Backend 1 decide** la normalización final y la aplica también a los datos manuales. Siempre se conservan el término canónico y el texto original. `no_mapeado` deja el dato pendiente de revisión, sin inventar un código (PRD RN-27). No se genera el reporte CAC.
- **AIAnalysisRecord:** snapshot inmutable de cada análisis, de tipo `analisis_evidencia` o `resumen_caso`.
  - `synthesis`, `applicability` y `evidence_options` forman el análisis de evidencia. Cada opción lleva su resumen de aplicabilidad (conteo por estado), su `relevance_score` como **metadato secundario** (relevancia de la evidencia recuperada; no mide solidez clínica ni probabilidad de éxito), sus citas como snapshot y sus avisos.
  - `discarded_options` conserva lo descartado por falta de soporte, solo para revisión.
  - `analysis_basis`, `missing_critical_data`, `continued_with_warning`, `prior_analyses_used`, `agent_steps` y `omitted_claims` registran la **incertidumbre declarada**, la **memoria** usada, la **búsqueda complementaria** y lo **omitido** por falta de soporte.
  - `top_relevance_score` es `null` cuando no hubo evidencia.
  - `clinical_context_snapshot`, los modelos, la versión del prompt, `retrieval_params`, `corpus_release` y `catalog_version` hacen el análisis **reproducible**; `context_fingerprint` permite marcarlo **desactualizado** cuando cambian los datos que usó.
- **AnalysisFeedback** *(v1.1)*: calificación de utilidad (1–5) y, para VM-5, si el aviso de faltantes fue **correcto** y si fue **útil** (dos campos, v1.2). Sin texto libre, para no capturar PHI.
- **ResearchSubjectMap / EpisodeSnapshot:** histórico **mínimo** del MVP. Al egresar, y solo si no hay opt-out de investigación, se inserta un snapshot JSON versionado con un seudónimo propio, sin identidad, sin texto libre y con fechas relativas. Desde v1.1 el snapshot es **longitudinal** (líneas, respuestas, progresiones y decisiones con códigos normalizados), para preparar la exploración de cohortes Post-MVP. El modelo normalizado, los desenlaces de cohorte y el análisis de grafos son alcance futuro.
- **AuditLog:** accesos y acciones sobre datos clínicos e identidad (lectura de la ficha y de la vista de caso, análisis de evidencia, resumen, re-ejecución, búsqueda complementaria, carga, apertura del documento de origen, revisión, evolución, **marcas de opt-out**, bajas, renovaciones y borrados de retención), siempre sin PHI.

**Corpus:**
- **CorpusDocument (PostgreSQL, schema `corpus`):** catálogo con licencia obligatoria (solo fuentes públicas de acceso abierto en el MVP), idioma, tipo de cáncer, población y versionado. Desde v1.1 incluye **metadatos estructurados** (diseño, fase, endpoint, n, criterios de población, versión de guía y fecha de actualización), que alimentan la síntesis, la aplicabilidad y la vigencia. Se copian de la fuente cuando la publica estructurada (por ejemplo, ClinicalTrials.gov) o se extraen al ingerir como `extraido_verificado`: extracción con el LLM + NLI de cada metadato contra el texto + revisión humana de una muestra (propuesta 10% por lote; PRD TBD-20). Lo ausente o lo que no pasa el NLI queda `no_disponible`. `license_class` registra la clase de licencia aceptada (PRD RN-21).
- **CorpusRelease** *(v1.1)*: fecha de corte y versión del corpus vigente, más las fuentes excluidas (por ejemplo, NCCN y ESMO mientras su licencia no se gestione). Se muestra en cada análisis. El versionado es **reanudable**: se inserta la versión nueva, se verifica y se cambia la vigencia en una transacción; un comando de reconciliación corrige Milvus si el proceso se corta. La relación con los documentos es N:M (`CorpusReleaseDocument`, v1.2): una versión vigente de un documento pertenece a varias releases.
- **CorpusChunk (Milvus):** unidad de recuperación con vectores dense y sparse del mismo modelo multilingüe y metadatos denormalizados para filtrar por vigencia, fuente, idioma, tipo de cáncer y población. La colección se crea con su **esquema final** desde el Sprint 1.

### **3.3. ADRs derivados del modelo de datos**

> Decisiones identificadas durante el diseño, cada una resuelta explícitamente. Se formalizan como ADRs individuales en `docs/architecture/adr/`.

1. **Granularidad de RBAC:** ✅ tablas `Role`, `Permission` y `RolePermission` completas.
2. **Asignación doctor–paciente:** ✅ **equipo tratante** con varios doctores activos y uno principal (`CareTeamMember`).
3. **Multi-tenancy:** ✅ no aplica (una institución).
4. **Retención y borrado:** ✅ **resuelto.**
   - Hasta 10 años desde la aceptación del contrato o la primera cita, renovación automática hasta 20.
   - Al vencer o con la baja total se borran la identidad, los representantes, el histórico y los PDFs, y el resto se seudonimiza.
   - El opt-out de investigación (v1.2) borra solo el histórico.
   - No aplica a los datos anonimizados.
   - Plazos configurables. El job diario auditado pasa a Post-MVP (D-15); en el MVP se registran la política y los campos.
5. **Versionado del corpus:** ✅ se conserva el histórico, y la recuperación usa solo `is_current`. El catálogo vive en el schema `corpus` de PostgreSQL para tener transacciones (ver #17).
6. **Cifrado a nivel de columna:** ✅ como el piloto usa documento y nombres reales, la identidad se cifra **en la aplicación** (AES-256-GCM) en el schema `identity`, con un índice ciego HMAC para la búsqueda exacta. El resto de los datos clínicos se protege con cifrado de volumen y TLS.
   - **Descartados:** columnas en claro; `pgcrypto`, porque la clave viaja en las consultas; y solo cifrado de disco, porque no protege contra *dumps* ni *logs*.
7. **Scoring de evidencia clínica:** 🚧 **pendiente de ADR.** Mientras tanto, `relevance_score` mide la relevancia de la recuperación (ver #8), y un campo `clinical_evidence_score` queda reservado.
8. **Puntaje de relevancia:** ✅ `relevance_score` = puntaje del *reranker* multilingüe normalizado a [0,1] y versionado. Es `null` sin evidencia.
   - **Descartados:** similitud coseno bruta, puntaje RRF y puntaje autorreportado por el LLM.
9. **Origen de los datos semilla:** ✅ `entry_method = seed`, solo fuera del entorno piloto.
10. **Filtro por fuente, tipo de cáncer e idioma en Milvus:** ✅ metadatos denormalizados en `CorpusChunk`.
11. **Mecanismo asíncrono de extracción:** ✅ `Document` como cola.
12. **Diagnóstico extraído frente al vigente:** ✅ nunca se reemplaza automáticamente, con la regla de vigencia por fecha. El conflicto usa `review_status` y `conflicts_with_id`; `is_active` se reserva para distinguir vigente de histórico. Reglas a validar con el oncólogo.
13. **Alcance de `Treatment` y de los datos personales:** ✅ `Treatment` entra en el Sprint 4. No se modelan datos de contacto del paciente: la identidad se limita a documento y nombres.
14. **Clases de datos:** ✅ `sintetico`, `real_anonimizado` y `real_identificado`, con reglas distintas de PII, proveedores y retención.
15. **Confianza y revisión de datos de OCR:** ✅ dos ejes independientes. Todo dato entra al RAG etiquetado; los `rechazado` nunca entran.
16. **Almacén de documentos clínicos:** ✅ `clinical-minio` separado del MinIO de Milvus, con el binario enviado en el cuerpo del request a Backend 2.
    - **Descartados:** buckets compartidos con políticas, porque Milvus tiene credenciales administrativas; y URL prefirmada, porque exige una ruta de red desde Backend 2.
17. **Catálogo del corpus:** ✅ **schema `corpus` del PostgreSQL existente** (solo PostgreSQL y Milvus como motores), con el rol `rag_corpus` limitado a ese schema, red `corpus-db-net`, `pg_hba` restringido y tests de acceso denegado. Backend 2 no tiene acceso a los datos clínicos.
    - **Descartados:** SQLite, porque agrega otro motor; una colección de Milvus sin vectores, porque no tiene transacciones; un contenedor PostgreSQL extra, por su memoria y operación. Una *base de datos* separada en la misma instancia queda como endurecimiento opcional.
18. **Consentimientos:** ✅ *(revisado en v1.2, R-11)* los consentimientos se firman y custodian en el **sistema externo**; en el MVP se **presume** el consentimiento bajo el convenio y OncoLens solo guarda **marcas de opt-out** (`PatientOptOut`) que registra el administrador. El representante legal de un menor se registra; su firma reposa en el sistema externo. La mayoría de edad marca "requiere ratificación" para gestionarla en el sistema externo.
    - **Descartados:** capturar consentimientos firmados en OncoLens (duplica el sistema de la entidad); no gestionar opt-out en el MVP (riesgo legal con datos reales).
19. **Histórico de investigación:** ✅ mínimo en el MVP (`EpisodeSnapshot`); el completo es futuro.
20. **Episodios y egreso:** ✅ `CareEpisode`. El egreso lo ejecutan el tratante principal o un administrador, y la reactivación conserva la historia.
21. **Modelo de diagnóstico genérico:** ✅ `staging_system`, `stage_value`, `performance_scale` y `performance_value`, con catálogos por tipo de cáncer como datos versionados.
22. **Alcance por tipo de cáncer:** ✅ `ENABLED_CANCER_TYPES`: primero mama y próstata, y leucemia como tercer tipo. Criterio de "listo" para habilitar un tipo:
    - catálogo revisado por el oncólogo;
    - corpus con licencia;
    - dataset de evaluación que cumpla las metas;
    - documentos de laboratorio típicos cubiertos por la extracción.

**ADRs agregados en v1.1 (reconciliación con el Discovery):**

23. **Normalización terminológica:** ✅ **CIE-10** (diagnósticos), **LOINC** (laboratorios y biomarcadores), **CUPS** (procedimientos, Colombia) y **ATC** (medicamentos), en `packages/clinical-catalogs` como subconjuntos versionados por tipo de cáncer. Se guardan código, término canónico y texto original; sin mapeo → `no_mapeado` para revisión. **Sin reporte CAC en el MVP.** *(Ownership en #33.)*
    - **Descartados:** catálogo propio sin estándares (no interoperable); CUM de INVIMA para medicamentos (requiere identificar el producto comercial, que los documentos no siempre traen); alinear el modelo a las variables de la CAC (alcance futuro).
24. **Caso longitudinal:** ✅ `ClinicalEvent` (timeline e historia del paciente) y `PriorTreatment` (líneas previas) como entidades propias, creadas en la **migración inicial** (OL-01) para no migrar datos clínicos después. *(Alcance de `ClinicalEvent` ajustado en #32.)*
    - **Descartados:** seguir usando `ClinicalNote` de tipo `tratamiento_previo` (no estructurado, sin fechas ni línea); derivar el timeline al vuelo desde las tablas existentes (pierde los eventos que no son biomarcadores ni diagnósticos).
25. **Duplicados entre documentos:** ✅ un solo dato con varias fuentes (`ClinicalDataSource`). Un conflicto (misma fecha, valor distinto) nunca se fusiona: ambos quedan en `requiere_revision`.
26. **Contrato del análisis de evidencia:** ✅ `EvidenceAnalysis` (síntesis, aplicabilidad, `evidenceOptions`, `discardedOptions`, `analysisBasis`) reemplaza a `recommendations[]` desde el Sprint 1. En los Sprints 1–3 la síntesis y la aplicabilidad pueden venir vacías, pero el contrato ya es el final. Endpoint `POST /platform/evidence-analyses`.
    - **Descartado:** conservar `recommendations[]` y agregar campos después (obliga a migrar `AIAnalysisRecord` y a cambiar UI y tests).
27. **Aplicabilidad sin puntaje:** ✅ estados por criterio (Coincide / Parcial / No coincide / Desconocido), conteo por fuente y orden determinista de las opciones (PRD RN-28). El campo `clinical_evidence_score` sigue reservado para el ADR de #7.
    - **Descartados:** un puntaje numérico de aplicabilidad (parece una probabilidad); ordenar por `relevance_score` (mide relevancia documental, no aplicabilidad).
28. **Memoria de análisis:** ✅ los últimos N análisis de evidencia **del paciente** (propuesta 3) y la evolución registrada entran al contexto; los análisis previos van rotulados y **nunca son citables** (PRD RN-24). *(Alcance detallado en #35.)*
    - **Descartados:** reinyectar los análisis completos (más tokens, más riesgo de autorrefuerzo); no usar memoria (contradice D-11).
29. **Catálogos clínicos como datos versionados compartidos:** ✅ `packages/clinical-catalogs`, cargados por ambos backends con la misma versión, registrada en cada análisis. El checklist de faltantes se ejecuta en Backend 1 (determinista, con datos del paciente). La normalización la **propone** Backend 2 y la **decide** Backend 1 (#33). *(Distribución y verificación de versión en #38.)*
30. **Fuentes del corpus:** ✅ solo **fuentes públicas de acceso abierto** con licencia registrada; NCCN y ESMO **no bloquean** el MVP y se declaran como "no incluidas" (`CorpusRelease.excluded_sources`). El ADR de fuentes se hace en el S1.

**ADRs agregados en v1.2 (revisión de coherencia, hallazgos R-01 a R-31 del PRD §0):**

31. **Aplicabilidad de una opción:** ✅ la opción hereda el resumen de su **fuente más aplicable** (orden de RN-28), muestra **todas** sus fuentes con su resumen (`perSource`) y queda "población no comparable" **solo si todas** sus fuentes lo están. *(R-01)*
    - **Descartados:** peor caso (penaliza opciones con evidencia fuerte por una fuente débil); promedio (crea un puntaje implícito, contradice RN-28).
32. **Fuente de verdad del timeline:** ✅ eventos de entidades con tabla propia (diagnóstico, examen, tratamiento previo, decisión, análisis) **derivados** en la vista; `ClinicalEvent` guarda solo cirugía, procedimiento, respuesta, progresión, toxicidad, recaída y evolución; `ClinicalAttribute` guarda los atributos del catálogo sin tabla propia. *(R-02, R-03)*
    - **Descartados:** duplicar todo como evento (dos fuentes de verdad); derivar todo al vuelo (pierde los eventos sin tabla).
33. **Ownership de la normalización:** ✅ Backend 2 **propone** códigos con confianza durante la extracción; Backend 1 **decide** la normalización final y la aplica a todos los datos, incluidos los manuales, con la misma versión del catálogo. *(R-04)*
    - **Descartados:** normalizar solo en Backend 2 (los datos manuales quedarían sin código); solo en Backend 1 (pierde el contexto del documento que tiene la extracción).
34. **Verificación de afirmaciones sobre datos del paciente:** ✅ (a) afirmaciones fácticas → el dato referenciado se verbaliza con una plantilla determinista y la afirmación se verifica con NLI contra ese texto; (b) valores del paciente en la aplicabilidad → se copian del contexto, nunca se generan; el estado se calcula de forma determinista cuando ambos valores son estructurados; (c) supuestos → se aceptan si **no son contradichos** por el contexto y están **anclados a un faltante**; se rotulan "supuesto". *(R-05)*
    - **Descartado:** NLI estricto para supuestos (descartaría todo supuesto legítimo).
35. **Alcance de la memoria:** ✅ por **paciente** (sobrevive a la reactivación), análisis de **todo el equipo tratante**, **excluye** desactualizados y resúmenes, **cascada** de "desactualizado" a quien lo usó como memoria. *(R-09)*
36. **Licencias del corpus:** ✅ aceptadas: dominio público, CC BY, CC BY-SA; CC BY-NC solo en el MVP académico, marcada; excluidas: ND y "libre lectura" sin licencia. Resúmenes de PubMed sin licencia explícita: **se rechazan**. Fuentes del MVP: NCI PDQ y PMC OA con CC0, CC BY o CC BY-SA, evaluado por documento ([ADR-36](docs/architecture/adr/ADR-36-fuentes-y-licencias.md), PRD v1.4 E-07). *(R-12)*
37. **Agente acotado:** ✅ el MVP incluye un agente mínimo: después del primer borrador, si quedan criterios en "Desconocido: no reportado por la fuente" o puntos de síntesis sin evidencia, planifica hasta **3 sub-consultas** en **1 iteración** (propuestas, TBD-18) usando solo la recuperación sobre el corpus, y regenera solo los bloques afectados. Respeta el *deadline* y la validación; queda registrado en `agent_steps`. *(R-13)*
    - **Descartados:** renombrar sin agente (decisión de los equipos: se quiere validar un comportamiento agéntico); agente abierto con más herramientas (latencia y riesgo).
38. **Distribución de catálogos:** ✅ artefacto JSON versionado (`packages/clinical-catalogs`), montado como volumen de solo lectura en ambos contenedores; Backend 1 envía `catalogVersion` y Backend 2 responde `409 CATALOG_VERSION_MISMATCH` si difiere de la suya. *(R-20)*


---

## 4. Especificación de la API

> Si tu backend se comunica a través de API, describe los endpoints principales (máximo 3) en formato OpenAPI. Opcionalmente puedes añadir un ejemplo de petición y de respuesta para mayor claridad

Hay **dos superficies de API**, coherentes con la regla de ownership de la sección 2:
- la **pública** (`clinical-api`, cookie de sesión), que el navegador consume **siempre a través de los Route Handlers de `web`**;
- la **interna** (`rag-orchestrator`, JWT de servicio), consumida solo por `clinical-api`.

### **4.1. `clinical-api` (Backend 1) — API pública**

La especificación **normativa** es **[`apps/clinical-api/openapi.yaml`](apps/clinical-api/openapi.yaml)** (OpenAPI 3.1, `info.version` `1.0.0`): fuente única del contrato público, *provider-driven*. El spec cambia antes que el código; los tipos, los schemas Zod y los clientes se **generan** de él y nunca se editan a mano. Los ocho schemas que `clinical-api` comparte con Backend 2 (`EvidenceOption`, `DiscardedOption`, `Synthesis`, `SupportedClaim`, `SourceApplicability`, `ApplicabilityCriterion`, `ApplicabilitySummary` y `CitedSource`) se definen una sola vez en [`contracts/schemas/evidence.yaml`](contracts/schemas/evidence.yaml). Los ejemplos JSON están en [`contracts/examples/`](contracts/examples/) y **no son normativos**: el spec manda. `npm run contracts:check` verifica los specs, los ejemplos y este extracto.

Se muestran las 3 operaciones más representativas: **carga de documento (OCR)**, **análisis de evidencia** (v1.1, reemplaza a la consulta RAG) y **ficha del paciente**.

<!-- contracts:readme-extract:start -->
> Extracto generado, no normativo, de `apps/clinical-api/openapi.yaml`: operaciones seleccionadas del spec empaquetado (los `$ref` apuntan a sus `components`). El spec manda.

```yaml
paths:
  /platform/patients/{patientId}/documents:
    post:
      operationId: uploadDocument
      tags:
        - documentos
      summary: Carga un documento clínico (PDF) para extracción
      description: "Valida la sesión, el permiso, el PDF por magic bytes, el tamaño y los duplicados por checksum. Guarda el binario en clinical-minio y encola la extracción. Es asíncrono: retorna el Document con ocrStatus=pendiente. Para varios archivos en una acción se usa POST /platform/patients/{patientId}/documents/batch (207, un resultado por archivo)."
      x-permission: documents:upload
      parameters:
        - $ref: "#/components/parameters/PatientId"
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              additionalProperties: false
              required:
                - file
                - documentType
              properties:
                file:
                  type: string
                  format: binary
                documentType:
                  type: string
                  enum:
                    - historia_clinica
                    - examen
      responses:
        "202":
          description: Documento recibido, extracción en curso.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Document"
        "401":
          $ref: "#/components/responses/NoAutenticado"
        "403":
          $ref: "#/components/responses/PermisoDenegado"
        "404":
          $ref: "#/components/responses/NoEncontrado"
        "409":
          description: El mismo archivo ya fue cargado para este paciente (checksum).
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorDocumentoDuplicado"
        "422":
          description: documentType inválido, archivo que no es PDF (magic bytes), tamaño mayor que MAX_UPLOAD_MB, o paciente egresado (RN-17).
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorDocumentoNoProcesable"
        "503":
          description: Almacén de documentos (clinical-minio) no disponible; sin detalles internos.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorAlmacenNoDisponible"
  /platform/evidence-analyses:
    post:
      operationId: createEvidenceAnalysis
      tags:
        - analisis-evidencia
      summary: Ejecuta un análisis de evidencia sobre un paciente
      description: "Construye el contexto del caso (timeline, línea de tratamiento, trayectorias, faltantes y memoria de análisis previos rotulada), etiquetado y desidentificado, y lo reenvía a Backend 2. Agrega la Base del análisis y persiste el AIAnalysisRecord antes de responder (JSON completo, nunca tokens sin validar). El análisis aparece en el timeline como evento derivado del AIAnalysisRecord: no se escribe ningún ClinicalEvent. Sin evidencia suficiente responde 200 con status sin_evidencia, evidenceOptions vacío, topRelevanceScore null y la Base del análisis. Para un tipo de cáncer no habilitado responde 200 con status tipo_no_habilitado, sin invocar al LLM. Los datos faltantes no bloquean (continueWithWarning). Si la petición no trae filtersApplied.publishedFromYear, clinical-api aplica año actual menos EVIDENCE_DEFAULT_YEARS."
      x-permission: ai_analysis:create
      x-genera-ia: true
      parameters:
        - name: Idempotency-Key
          in: header
          required: false
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/EvidenceAnalysisRequest"
      responses:
        "200":
          description: Resultado del análisis.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/EvidenceAnalysis"
        "401":
          $ref: "#/components/responses/NoAutenticado"
        "403":
          $ref: "#/components/responses/PermisoDenegadoOOptOut"
        "404":
          $ref: "#/components/responses/NoEncontrado"
        "409":
          description: "CATALOG_VERSION_MISMATCH: la versión del catálogo clínico difiere entre los backends (NFR-14). No se persiste análisis ni se reenvía el cuerpo de rag-orchestrator."
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorCatalogVersionMismatch"
        "422":
          description: "Cuerpo inválido; paciente egresado (RN-17); o TIPO_CANCER_NO_REGISTRADO: el caso no tiene tipo de cáncer y el análisis no se realiza (no se llama a la IA ni se persiste análisis)."
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ErrorAnalisisNoProcesable"
        "429":
          $ref: "#/components/responses/LimiteGeneracion"
        "500":
          $ref: "#/components/responses/ErrorInterno"
        "502":
          $ref: "#/components/responses/ErrorServicioIa"
        "503":
          $ref: "#/components/responses/GeneracionNoDisponible"
        "504":
          $ref: "#/components/responses/DeadlineVencido"
  /platform/patients/{patientId}:
    get:
      operationId: getPatient
      tags:
        - pacientes
      summary: Obtiene la ficha resumen del paciente
      description: "Alimenta el Panel del doctor. La forma de la respuesta depende del permiso: con clinical:read es PatientSummary (la identificación se descifra solo para esta respuesta y la lectura queda auditada); sin él, PatientAdminSummary, con la identificación enmascarada y sin datos clínicos (mínimo privilegio del administrador). El descifrado completo de la identidad para registrar un opt-out solo ocurre por la CLI, auditado."
      x-permission:
        - clinical:read
        - patients:lookup
      x-view-by-permission:
        clinical:read: PatientSummary
        default: PatientAdminSummary
      parameters:
        - $ref: "#/components/parameters/PatientId"
      responses:
        "200":
          description: Ficha del paciente.
          content:
            application/json:
              schema:
                oneOf:
                  - $ref: "#/components/schemas/PatientSummary"
                  - $ref: "#/components/schemas/PatientAdminSummary"
                discriminator:
                  propertyName: view
                  mapping:
                    doctor: "#/components/schemas/PatientSummary"
                    admin: "#/components/schemas/PatientAdminSummary"
        "401":
          $ref: "#/components/responses/NoAutenticado"
        "403":
          $ref: "#/components/responses/PermisoDenegado"
        "404":
          $ref: "#/components/responses/NoEncontrado"
        "500":
          $ref: "#/components/responses/ErrorInterno"
```
<!-- contracts:readme-extract:end -->

**Endpoints adicionales.** Cada historia añade su endpoint al spec del proveedor (`apps/clinical-api/openapi.yaml`) antes de implementarlo, como cambio aditivo (ADR-26). Los marcados "en el spec" ya están en la versión `1.0.0`; los demás los agrega su historia:

| Método y ruta | Propósito | Sprint | Spec |
|---|---|---|---|
| `POST /platform/auth/login` · `POST /platform/auth/logout` | Sesión (HU-01): el login responde `204` sin cuerpo y entrega la cookie opaca | 1 | en el spec |
| `GET /platform/patients?status=&dataOrigin=&page=` | Listado paginado, sin identidad en la URL (HU-06) | 1 | en el spec |
| `POST /platform/patients/search` | Búsqueda exacta por documento (índice ciego) y por nombre; la identidad viaja en el **cuerpo**, nunca en la URL ni en las cabeceras (HU-06, RN-10) | 1 | en el spec |
| `POST /platform/patients` | Registro manual o confirmado desde un borrador; `409` si la identificación existe; exige representante legal en menores (HU-07) | 1 / 2 | |
| `POST /platform/intake-drafts` · `GET /platform/intake-drafts/{id}` | Registro asistido por OCR (HU-08) | 2 | |
| `GET /platform/patients/{id}/documents` · `…/documents/{docId}` | Listado paginado y estado de los documentos | 2 | |
| `GET /platform/patients/{id}/documents/{docId}/file` | Visor del documento de origen (*streaming*, auditado) | 2 | |
| `GET /platform/patients/{id}/biomarkers?biomarkerName=` · `…/clinical-notes` | Serie de un biomarcador y notas clínicas | 2 | |
| `POST /platform/patients/{id}/documents/batch` | Carga de varios PDF en una acción; un `Document` por archivo; respuesta `207` con el resultado de cada archivo (FR-05) | 2 | |
| **`GET /platform/patients/{id}/case`** | Vista de caso: timeline, tratamientos previos, series y checklist (`CaseView`, HU-15, HU-18) | 2 / 3 | en el spec |
| **`POST /platform/patients/{id}/case-summary`** | Genera y persiste el resumen del caso verificable (`analysis_type = resumen_caso`, HU-16) | 2 | |
| **`GET /platform/patients/{id}/completeness`** | Checklist de datos críticos (determinista, HU-18) | 3 | |
| **`POST/GET /platform/patients/{id}/clinical-events`** | Registrar y listar eventos sin tabla propia y evolución: respuesta, toxicidad, progresión (HU-23); `422` si el paciente está egresado | 2 / 4 | |
| **`POST/GET /platform/patients/{id}/clinical-attributes`** | Atributos clínicos del catálogo (estado menopáusico, estado de castración, sitios metastásicos…) | 2 | |
| **`POST/GET /platform/patients/{id}/prior-treatments`** | Tratamientos previos registrados a mano (HU-15) | 2 | |
| `PATCH /platform/patients/{id}/clinical-data/{type}/{itemId}/review` | Verificar, corregir o rechazar un dato extraído; resolver conflictos y mapear términos `no_mapeado` (HU-09, HU-17) | 4 | |
| **`POST /platform/patients/{id}/biomarkers`** | Registro manual de un biomarcador desde un faltante: `{ name, value, unit?, resultType, performedAt }` → `201 Biomarker`; crea un `Exam` `manual` (`exam_type = registro_manual`). Normalización final en Backend 1 (§3.3 #33). v1.3, PRD B-09 | 4 | en el spec |
| **`POST /platform/patients/{id}/diagnoses`** | Completar o corregir el diagnóstico: `{ cancerType?, histology?, stagingSystem?, stageValue?, performanceScale?, performanceValue?, diagnosedAt?, grading? }` → `201 Diagnosis`. `grade` **nunca se escribe a mano**: se envía `grading` (`gleason_isup` o `nottingham`) y `grade` se deriva. Con diagnóstico vigente es una corrección explícita (el anterior queda `reemplazado`, nunca en silencio: RN-08); sin vigente crea uno `manual`. v1.3, PRD B-09 | 4 | en el spec |
| **`GET /platform/question-templates?cancerType=`** | Plantillas de preguntas por tipo de cáncer y escenario (HU-19) | 3 | |
| `GET /platform/patients/{id}/analyses` · `…/analyses/{analysisId}` | Historial de análisis, con la marca `stale` (HU-11, HU-24) | 4 | |
| **`POST /platform/evidence-analyses/{id}/rerun`** · **`GET …/{id}/compare?with={otherId}`** | Re-ejecutar con datos actuales y comparar (HU-24) | 4 | |
| **`POST/GET /platform/evidence-analyses/{analysisId}/follow-ups`** | Preguntas de seguimiento sobre un análisis (FR-31): `201 FollowUpTurn`, `409 LIMITE_SEGUIMIENTO`, `403` por RBAC u opt-out | 5 | en el spec |
| **`POST /platform/evidence-analyses/{id}/feedback`** | Calificación de utilidad 1–5 (VM-4) y aviso de faltantes correcto / útil (VM-5), sin texto libre; valida los catálogos (PRD B-04; HU-25) | 5 | |
| `POST/GET /platform/patients/{id}/treatments` | Decisión de tratamiento (HU-12) | 4 | |
| `POST /platform/patients/{id}/episodes/current/close` · `POST …/episodes` | Egreso y reactivación (HU-13) | 4 | |
| **`POST/DELETE /platform/patients/{id}/opt-outs`** · `POST …/withdrawals` | Marcas de opt-out (`analisis_ia`, `investigacion`), solo `admin`, con referencia al sistema externo (v1.2); baja total. En el MVP las marcas se registran por CLI (`oncolens opt-outs register\|revoke\|list`, S6; PRD B-05) | Post-MVP | |
| `POST/DELETE /platform/patients/{id}/care-team` | Equipo tratante (HU-14) | Post-MVP (PRD B-03) | |

**Vacíos resueltos al transcribir §4.1 al spec** (los textos del spec mandan):
- vacío resuelto (US-033): OpenAPI 3.0.3 pasa a 3.1: `nullable: true` es `type: [<t>, "null"]` y, en los enums nullable, `null` se añade explícitamente al `enum` (en 3.0.3 `nullable` sin `null` en el enum no admitía `null`); transcripción 3.1;
- vacío resuelto (US-033): el análisis es un **evento derivado** del timeline y `POST /platform/evidence-analyses` no escribe un evento `analisis_ia` (C-06, AC-11.4);
- vacío resuelto (US-033): `CitedSource` gana `licenseClass` (cuatro valores), `authors` y `sourceUrl`, copiados del catálogo del corpus (UX-1) `[Pre-S1 resp. 11, 21]`;
- vacío resuelto (US-033): gradación estructurada (`Diagnosis.gradings[]`, `grading` en el registro manual; `grade` solo derivado), DEC-05 `[Pre-S1 resp. 18, 29]`;
- vacío resuelto (US-033): registro manual de biomarcadores y diagnósticos `[§15 resp. 4]`;
- vacío resuelto (US-033): preguntas de seguimiento ancladas a un análisis, con `FollowUpTurn` y sus errores completos `[Pre-S1 resp. 14, 19, 23]`;
- vacío resuelto (US-033): `filtersApplied.publishedFromYear` y su registro en `AnalysisBasis` `[Pre-S1 resp. 15]`;
- vacío resuelto (US-033): la búsqueda por identidad es `POST /platform/patients/search`; la identidad nunca va en la URL `[Pre-S1 resp. 22]`;
- vacío resuelto (US-033): vista `PatientAdminSummary` para el `admin`, `x-permission` por operación y los `403` descritos como "RBAC u opt-out" (el equipo tratante es Post-MVP, B-03) `[Pre-S1 resp. 24, 27, 29]`;
- vacío resuelto (US-033): login `204` sin cuerpo y cookie `HttpOnly; Secure; SameSite=Strict` `[Pre-S1 resp. 29]`;
- vacío resuelto (US-033): schemas cerrados, bloques de ADR-26 obligatorios aunque vacíos, `staleness` neutro, referencias opacas `r1…rN` con `patientDataLinks` y errores con código cerrado y sin eco `[Pre-S1 resp. 25, 29]`.

**Ejemplos** (no normativos; cada uno valida contra el schema que `contracts/examples/index.json` declara):
- análisis de evidencia: [S1, una opción](contracts/examples/con-evidencia-s1.json) · [forma del S4](contracts/examples/con-evidencia-s4.json) · [sin evidencia](contracts/examples/sin-evidencia.json) · [tipo no habilitado](contracts/examples/tipo-no-habilitado.json);
- seguimiento: [turno](contracts/examples/follow-up-turn.json) · [fuera de contexto](contracts/examples/follow-up-fuera-de-contexto.json) · [petición](contracts/examples/follow-up-create.json) · [`409`](contracts/examples/error-limite-seguimiento.json);
- registro manual: [Gleason](contracts/examples/diagnosis-manual-gleason.json) · [Gleason completo](contracts/examples/diagnosis-manual-gleason-completo.json) · [Nottingham](contracts/examples/diagnosis-manual-nottingham.json) · [diagnóstico con gradaciones](contracts/examples/diagnosis-con-gradings.json) · [biomarcador](contracts/examples/biomarker-manual.json);
- pacientes: [búsqueda](contracts/examples/patient-search.json) · [ficha del doctor](contracts/examples/patient-summary-doctor.json) · [ficha del administrador](contracts/examples/patient-summary-admin.json).

> Todos los ejemplos son sintéticos (prefijo `SINT-`, "Prueba Sintética") y no usan NCCN ni ESMO más que como exclusión declarada en `sourcesNotIncluded`. Muestran el formato, no contenido clínico validado.

### **4.2. `rag-orchestrator` (Backend 2) — API interna**

La especificación **normativa** es **[`apps/rag-orchestrator/openapi.yaml`](apps/rag-orchestrator/openapi.yaml)** (OpenAPI 3.1, `info.version` `1.0.0`), *provider-driven* igual que el de `clinical-api`: los modelos Pydantic se **generan** de él y nunca se editan a mano. Comparte con `clinical-api` los ocho schemas de [`contracts/schemas/evidence.yaml`](contracts/schemas/evidence.yaml); `Provenance` no se comparte (la de Backend 2 no lleva ids de documento). Los ejemplos JSON están en [`contracts/examples/`](contracts/examples/) y **no son normativos**: el spec manda.

No se expone al navegador ni al host. Autenticación por **JWT de servicio** (`Authorization: Bearer <service-jwt>`). Tiene 4 endpoints (`/rag/query`, `/rag/follow-up`, `/documents/extract` y, desde v1.1, `/case/summary`); la ingesta del corpus reutiliza `TextExtractionService` en proceso y no aparece como endpoint.

Notas de diseño:
- `clinical-api` envía el contexto ya resuelto, filtrado, **etiquetado** (procedencia, confianza, revisión) y **desidentificado**, porque Backend 2 no accede a PostgreSQL. El contrato de Backend 2 no declara identidad ni identificadores enlazables (RN-10): cada dato del contexto lleva una referencia opaca `r1…rN` asignada por petición.
- Para extraer, `clinical-api` envía el **PDF en el cuerpo** del request, porque Backend 2 no tiene credenciales ni red hacia `clinical-minio`.
- `dataClassification` le indica a Backend 2 que los datos reales **solo** se procesan con modelos locales.
- v1.1: el contexto incluye la línea de tratamiento, los tratamientos previos, los eventos relevantes, los **faltantes** (como "desconocido") y la **memoria** de análisis previos, rotulada `source: analisis_previo_ia` y `citable: false`. Backend 2 nunca la usa como soporte (PRD RN-24).
- Las preguntas de seguimiento usan un **endpoint propio**, `POST /rag/follow-up`, **sin estado entre turnos**: Backend 2 no guarda turnos ni memoria; `clinical-api` envía en cada llamada el contexto, la pregunta enmascarada y la memoria rotulada del análisis, con un `pseudoPatientId` y un `traceId` nuevos en cada turno.

**Vacíos resueltos al transcribir §4.2 al spec** (los textos del spec mandan):
- vacío resuelto (US-033): OpenAPI 3.0.3 pasa a 3.1 (`nullable` es `type: [<t>, "null"]`; `null` explícito en los enums nullable); transcripción 3.1;
- vacío resuelto (US-033): `422` de `POST /rag/query` como `oneOf` (`TIPO_NO_HABILITADO` o validación) y el enum de `status` intacto `[§15 resp. 3]`;
- vacío resuelto (US-033): `POST /rag/follow-up` sin estado, con `RagFollowUpRequest` y `RagFollowUpResponse` (`status` incluye `fuera_de_contexto`) `[Pre-S1 resp. 19, 23]`;
- vacío resuelto (US-033): `filtersApplied.publishedFromYear` (valor efectivo, requerido en `RagFiltersApplied`) `[Pre-S1 resp. 15]`;
- vacío resuelto (US-033): el nombre del biomarcador pasa de `name` a `biomarkerName` en `ClinicalContext` y en la extracción, para que ninguna propiedad de este contrato coincida con la lista de identidad;
- vacío resuelto (US-033): `dataRef` `r1…rN` obligatorio por ítem de `ClinicalContext` y `catalogVersion` obligatorio en `RagMeta` `[Pre-S1 resp. 29]`;
- vacío resuelto (US-033): atribución de `CitedSource` (`licenseClass`, `authors`, `sourceUrl`) copiada del catálogo `[Pre-S1 resp. 11, 21]`;
- vacío resuelto (US-033): `Provenance` propia, cerrada y sin ids de documento `[Pre-S1 resp. 25]`;
- vacío resuelto (US-033): `RagQueryInternalResponse` declara `topRelevanceScore` (`number | null`, `null` sin evidencia, RN-02), que el readme no listaba aunque `clinical-api` lo necesita;
- vacío resuelto (US-033): `RagMeta` es un solo bloque cerrado para `/rag/query`, `/rag/follow-up` y `/case/summary`; `retrievalParams` es cerrado y los campos del corpus son `null` donde la operación no consulta el corpus;
- vacío resuelto (US-033): `identityFound` solo existe en la respuesta `200` de `/documents/extract` (RN-10); `piiScan.findingTypes` es un enum cerrado, asumido y refinado por ADR-40.

**Ejemplos** (no normativos):
- `POST /rag/query`: [petición](contracts/examples/rag-query-request.json) · [con evidencia](contracts/examples/rag-query-con-evidencia.json) · [sin evidencia](contracts/examples/rag-query-sin-evidencia.json) · [`422` tipo no habilitado](contracts/examples/rag-query-tipo-no-habilitado-422.json) · [`422` validación](contracts/examples/rag-validacion-422.json);
- `POST /rag/follow-up`: [petición](contracts/examples/rag-follow-up-request.json) · [respuesta](contracts/examples/rag-follow-up-response.json) · [fuera de contexto](contracts/examples/rag-follow-up-fuera-de-contexto.json);
- [`/case/summary`](contracts/examples/case-summary-request.json) · [respuesta](contracts/examples/case-summary-response.json) y [`/documents/extract`](contracts/examples/document-extract-response.json).

---

## 5. Historias de Usuario

> Documenta 3 de las historias de usuario principales utilizadas durante el desarrollo, teniendo en cuenta las buenas prácticas de producto al respecto.

### 5.0. Slicing del alcance por sprints (roadmap de producto)

> **Superado en v1.3 y v1.4.** El roadmap vigente es el *slicing* v2 de **PRD §14**, con los ajustes de la v1.4: la suite `evaluate` pasa al S2; las preguntas de seguimiento y el filtro de antigüedad, al S5; el registro, la consola de administración y las cabeceras de seguridad, al S6 (G-Demo al cierre del S5; G-Piloto, piloto mixto y G-Éxito en el S6; tramo "si hay capacidad"), con el detalle por historia en [`backlog/features/README.md`](backlog/features/README.md). Este apartado se conserva como referencia del diseño original.

El proyecto crece como un *walking skeleton* iterativo e incremental: desde el Sprint 1 existe un recorrido **end-to-end real**, y cada sprint siguiente lo amplía. La v1.1 resecuencia el alcance para incorporar las capacidades del Discovery sin cambiar los 6 sprints ([TO-BE](docs/TO-BE.md), PRD §14).
- **Sprints 1–4:** operan **solo con datos sintéticos**.
- **Datos reales:** la calibración con datos reales anonimizados empieza desde el Sprint 1–2, siempre **fuera** de la aplicación y del repo. Los datos reales entran a la aplicación **solo después del Sprint 5 y del gate G-piloto**.
- **Alcance clínico:** mama y próstata; leucemia es el tercer tipo. La captura de menores se mantiene.
- **Antes del Sprint 1 (decisiones):** contrato `EvidenceAnalysis` (§3.3 #26), esquema con caso longitudinal y metadatos del corpus (§3.3 #24), protocolo de métricas de valor (PRD TBD-11) y ADR de fuentes, no bloqueante (§3.3 #30).

**Sprint 1 — Walking skeleton: demostrar el objetivo central de punta a punta**

*Objetivo (OKR):* demostrar que el sistema puede cruzar el perfil clínico de un paciente con la evidencia científica y presentar un análisis de evidencia citado, de extremo a extremo.
- KR1: 100% de las historias del sprint (HU-01, HU-02, HU-03, HU-06, HU-07) pasan sus criterios de aceptación en demo.
- KR2 *(meta propuesta, a calibrar):* `/platform/evidence-analyses` responde en ≤ 20 s (p95) con el corpus semilla *(antes 15 s; recalibrado el 2026-11-07, PRD E-19)*. El valor medido decide el ADR de streaming de progreso.
- KR3: 100% de las opciones mostradas incluyen al menos una cita de un chunk recuperado **y** superan el chequeo de soporte. Las descartadas nunca se muestran como opción. 0 salidas con términos prescriptivos.
- KR4: baseline de evaluación registrado (OL-06), con métricas de recuperación, generación y "sin evidencia" en español e inglés, **más el baseline manual de VM-1 y VM-2**.

*Alcance incluido:*
- ADR de evaluación de modelos locales al inicio (1.4): runtime y LLM nativo, *embeddings* multilingües, *reranker*, NLI y presupuesto de memoria. ADR de fuentes (no bloqueante).
- Autenticación completa: login, logout, TTL, bloqueo y Argon2id.
- Listado y registro manual de pacientes sintéticos, con identidad cifrada e índice ciego desde el inicio.
- Ficha mínima y análisis de evidencia *dense* multilingüe con *reranker*, chequeo NLI y sección de descartadas, con el **contrato final `EvidenceAnalysis`** (1 opción; síntesis y aplicabilidad aún vacías) y la etiqueta "Opciones descritas en la evidencia".
- Corpus semilla de mama y próstata con fuentes abiertas, licencias registradas y **esquema de metadatos estructurados**.
- Modelo de diagnóstico genérico y `packages/clinical-catalogs` (primera versión).
- BFF con CSRF.
- Migración inicial con el esquema completo de §3.1, **incluidas las entidades v1.1 y v1.2** (`ClinicalEvent`, `PriorTreatment`, `ClinicalAttribute`, `ClinicalDataSource`, `AnalysisFeedback`, `PatientOptOut`, códigos terminológicos con `mapping_status`, `Diagnosis.histology` y `grade`), para evitar migraciones de datos después.

*Fuera de alcance:* carga de documentos (Sprint 2), búsqueda *sparse* (Sprint 3), síntesis, aplicabilidad y hasta 3 opciones (Sprint 4), autorización por equipo tratante (Sprint 5).

**Sprint 2 — Ingesta de documentos (OCR), registro asistido y caso reconstruido**

*Objetivo (OKR):* eliminar la captura manual y pasar de documentos a un caso centrado en el paciente.
- KR1: exactitud por campo crítico ≥ 95% y por campo no crítico ≥ 90% sobre el set de referencia (*metas propuestas*).
- KR2: tiempo de procesamiento de OCR ≤ 60 s por documento (p95).
- KR3: 100% de los documentos con `ocrStatus` consultable y 100% de los datos extraídos con su confianza y estado de revisión visibles.
- KR4: eventos del set de referencia extraídos correctamente ≥ 95% y mapeo terminológico ≥ 95% (*metas propuestas*); 100% de los eventos con origen resoluble.

*Alcance incluido:*
- Carga (HU-04, también múltiple), ficha con datos etiquetados y tendencia, y visor del documento de origen (HU-05), registro asistido por OCR (HU-08).
- **Vista de caso** (HU-15): timeline, tratamientos previos, series; **resumen del caso** (HU-16).
- **Normalización** CIE-10, LOINC, CUPS y ATC, y **duplicados** entre documentos (HU-17, parte 1).
- Gate de PII, `clinical-minio` separado con el binario enviado en el cuerpo del request, checksum de duplicados y verificación de identidad del documento.
- Auditoría de accesos (adelantada) y regla de proveedores solo locales.

**Sprint 3 — Búsqueda híbrida, revisión, faltantes y transparencia**

*Objetivo (OKR):* la búsqueda refleja lo que el doctor pide, los datos se pueden corregir y el sistema declara lo que falta y lo que no sabe.
- KR1: recuperación híbrida multilingüe (dense + sparse + expansión bilingüe) en el 100% de las consultas, sin retroceso en las métricas del baseline.
- KR2: 100% de los filtros del panel conectados a datos reales, según su tabla de verdad.
- KR3: corpus de mama y próstata con ≥ 3 fuentes abiertas y ≥ 20 documentos por tipo, todos con licencia registrada y metadatos estructurados.
- KR4: faltantes sembrados detectados (sensibilidad ≥ 0,95, especificidad ≥ 0,90); 100% de los análisis con Base del análisis y fecha de corte visible.

*Alcance incluido:* revisión de datos extraídos (HU-09), incluidos **conflictos y términos no mapeados** (HU-17, parte 2); **checklist de faltantes** (HU-18); **plantillas de preguntas** (HU-19); **Base del análisis y vigencia** (HU-20); enmascaramiento de las notas enviadas al LLM; ingesta del corpus como entregable.

**Sprint 4 — Síntesis, aplicabilidad, investigación iterativa y ciclo de vida**

*Objetivo (OKR):* el doctor entiende qué dice la evidencia y qué tan aplicable es a su paciente, compara, decide, documenta la evolución y gestiona el ciclo de vida.
- KR1: hasta 3 opciones por análisis, cada una sobre el umbral y con soporte, **ordenadas por aplicabilidad**; síntesis con acuerdos y discrepancias (discrepancias sembradas reportadas ≥ 80%).
- KR2: historial de análisis consultable, con 0 citas no resolubles y 100% de los análisis afectados marcados como desactualizados.
- KR3: egreso, reactivación y bajas funcionando, con el **snapshot longitudinal** de investigación sujeto al opt-out.
- KR4: 0 afirmaciones cuyo único soporte sea un análisis previo (RN-24); búsqueda complementaria medida (G-16) y G-5 recalibrado con el agente.

*Alcance incluido:* HU-10 (hasta 3 opciones), HU-11 (historial), HU-12 (tratamiento), HU-13 (egreso, reactivación y baja total), HU-14 parcial (UI de opt-out para el administrador), **HU-21 (síntesis)**, **HU-22 (aplicabilidad)**, **HU-23 (evolución)**, **HU-24 (iteración y memoria)**, **HU-25 (calificación de utilidad)**, **HU-26 (agente acotado)**.

**Sprint 5 — Autorización real y gate del piloto**

*Objetivo (OKR):* el sistema está listo para 10 oncólogos y datos reales.
- KR1: 100% de los endpoints de paciente validan la pertenencia al equipo tratante (tests de autorización).
- KR2: 0 generaciones con IA sobre pacientes con opt-out de `analisis_ia` registrado.
- KR3: `oncolens preflight real-data` en verde. Recién entonces se habilitan los datos reales.
- KR4: catálogos de datos críticos, criterios de aplicabilidad, mapeos, matriz ítem → campo y plantillas firmados por el oncólogo; procedimiento de opt-out acordado con la entidad médica.

*Alcance incluido:*
- HU-14: equipo tratante.
- Bloqueo por opt-out en todos los endpoints de IA y `422` para cualquier registro sobre pacientes egresados.
- Job de mayoría de edad (se mantiene, D-14). El job de retención pasa a Post-MVP (D-15); la política y los campos ya están desde el S1.
- Acceso por VPN con HTTPS de CA interna, *backups* cifrados y prueba de restauración.

**Sprint 6 — Observabilidad, hardening y medición de valor**

*Objetivo (OKR):* operable y auditable sin revisar el código, y con evidencia de su valor clínico.
- KR1: `/health` y `/metrics` en todos los servicios.
- KR2: 100% de las requests con `traceId` correlacionable.
- KR3: *mutation score* de StrykerJS ≥ 70% sobre auth, autorización y cifrado.
- KR4: VM-1 a VM-6 medidas en el piloto (PRD §2.2).

**Después del piloto inicial:** leucemia se agrega como tercer tipo cuando cumpla su criterio de "listo" (§3.3 #22), con el flujo de menores que ya existe. **Post-MVP:** exploración de cohortes y outcomes de cohorte, paquete para comité de tumores, preguntas sugeridas por IA, conversación abierta de varios turnos (las preguntas de seguimiento ancladas son MVP, PRD FR-31) y job automático de retención. **Futuro:** puntaje de solidez clínica, integración con HCE y reporte CAC.

*Nota:* si el Sprint 6 no llega a ejecutarse, el piloto sigue siendo posible, porque los controles necesarios para datos reales están en los Sprints 2 y 5. Sin el Sprint 5, en cambio, el producto solo es demostrable con datos sintéticos.

*Capacidad:* la v1.1 y la v1.2 agregan alcance a los Sprints 1–4 (incluido el agente acotado) y solo liberan el job de retención y la captura de consentimientos. Ingeniería entrega la estimación antes del S1 (PRD TBD-19); si no alcanza, el orden de recorte acordado es: síntesis (HU-21) a Post-MVP, luego los conflictos de HU-17 (PRD §14).

### 5.1–5.7. Historias de Usuario (el corazón del producto)

> Se documentan 7 historias (no 3) por decisión explícita: el walking skeleton de Sprint 1 (autenticación, ver paciente, análisis de evidencia), el núcleo de Sprint 2 (carga e ingesta OCR) y, desde v1.1, las dos capacidades que el Discovery identificó como más críticas: **reconstrucción del caso** (HU-15) y **aplicabilidad** (HU-22). Las demás historias se resumen en 5.6.

---

#### HU-01: Autenticación del doctor

**1. Declaración de la Historia (User Story)**
* **Como** doctor (usuario con rol `doctor` en el sistema, 3.1)
* **Quiero** iniciar y cerrar sesión con mi correo y contraseña
* **Para** acceder de forma segura al panel de pacientes, sin exponer datos clínicos a personas no autenticadas

**2. Contexto y Alcance (Context & Scope)**
* **Descripción:** primer paso de cualquier interacción con OncoLens. Crea la `Session` persistida (token opaco, 2.5) que el `Middleware`/Guard valida en cada request posterior (C4 Nivel 3, `docs/OncoLens-C4.drawio`).
* **Entidades afectadas:** `User`, `Session`, `Role`.
* **Parámetros (configurables):** sesión de 8 h, cierre por 30 min de inactividad, bloqueo de 15 min tras 5 intentos fallidos, contraseñas con Argon2id, rotación del token al iniciar sesión.
* **Restricciones:** el password nunca se guarda en claro (`password_hash`, Argon2id). El **bloqueo por intentos fallidos entra en esta historia**. El login pasa por el Route Handler de `web` (`/api/auth/login`), nunca directo a `clinical-api`.

**3. Criterios de Aceptación (Gherkin Format)**

*Escenario 1: Login exitoso*
* **Dado que** el doctor tiene una cuenta activa (`User.is_active = true`)
* **Cuando** envía su email y contraseña correctos a `POST /platform/auth/login`
* **Entonces** el sistema crea un registro en `Session` y responde con la cookie `oncolens_session` (`HttpOnly`, `Secure`, `SameSite=Strict`)
* **Y** el frontend redirige al listado de pacientes (HU-06)

*Escenario 2: Credenciales inválidas*
* **Dado que** el doctor ingresa un email registrado con una contraseña incorrecta
* **Cuando** envía el formulario de login
* **Entonces** el sistema responde `401` con un mensaje genérico (sin indicar si el email o el password fue el incorrecto, para no facilitar enumeración de usuarios)
* **Y** no se crea ningún registro en `Session`

*Escenario 3: Bloqueo por intentos fallidos*
* **Dado que** una cuenta acumuló 5 intentos fallidos
* **Cuando** se intenta un nuevo login, aun con la contraseña correcta, dentro de los 15 minutos siguientes
* **Entonces** el sistema responde con el mismo mensaje genérico, sin revelar el bloqueo, y no crea la `Session`

*Escenario 4: Cierre de sesión*
* **Dado que** el doctor tiene una sesión activa
* **Cuando** presiona "Cerrar sesión" (`POST /platform/auth/logout`)
* **Entonces** la `Session` queda `revoked = true` y cualquier request posterior con esa cookie responde `401`

**4. Datos de Entrada y Salida (I/O Schema)**
* **Inputs esperados:** `email` (string, formato email, requerido) · `password` (string, requerido)
* **Outputs esperados:** `200` + `Set-Cookie: oncolens_session` (éxito) · `401` + `{ "error": string, "message": string }` (fallo)

---

#### HU-02: Ver ficha resumen del paciente

**1. Declaración de la Historia (User Story)**
* **Como** doctor autenticado
* **Quiero** ver la ficha resumen de un paciente (datos básicos, diagnóstico vigente, biomarcadores recientes)
* **Para** tener el contexto clínico necesario antes de decidir qué preguntarle al asistente de IA

**2. Contexto y Alcance (Context & Scope)**
* **Descripción:** es el "Panel del doctor" del mockup (1.3), en su versión mínima de Sprint 1. Alimenta con contexto la consulta RAG de HU-03.
* **Entidades afectadas:** `Patient`, `PatientIdentity` (descifrada solo para esta respuesta), `Diagnosis`, `Biomarker`, `Exam`, `AuditLog`.
* **Restricciones:** en este sprint, **cualquier doctor autenticado puede ver cualquier paciente**. Es aceptable solo porque en los Sprints 1–4 hay únicamente datos sintéticos. La restricción por equipo tratante (`CareTeamMember`) se incorpora en el Sprint 5, antes de cualquier dato real. Cada lectura de la ficha queda auditada.

**3. Criterios de Aceptación (Gherkin Format)**

*Escenario 1: Ficha con datos disponibles*
* **Dado que** el doctor está autenticado
* **Y** existe un paciente con `patientId` válido y al menos un `Diagnosis` con `is_active = true`
* **Cuando** el doctor navega a la ficha del paciente
* **Entonces** el sistema muestra el tipo y número de documento y el nombre, el diagnóstico vigente (tipo de cáncer, sistema de estadificación y valor, escala funcional y valor) y los biomarcadores recientes (último valor por biomarcador) con su `clinicalSignificance`, unidad, rango y origen
* **Y** si el paciente es sintético, muestra el distintivo "SINTÉTICO"

*Escenario 2: Paciente inexistente*
* **Dado que** el doctor está autenticado
* **Cuando** solicita un `patientId` que no existe
* **Entonces** el sistema responde `404`
* **Y** el frontend muestra un estado vacío ("Paciente no encontrado") sin romper la navegación

**4. Datos de Entrada y Salida (I/O Schema)**
* **Inputs esperados:** `patientId` (uuid, path param, requerido)
* **Outputs esperados:** `200` + `PatientSummary` (schema de 4.1: `identification`, `dataOrigin`, `diagnosis`, `recentBiomarkers`, `pendingReviewCount`) · `404` + `{ "error": string, "message": string }`

---

#### HU-03: Realizar un análisis de evidencia y recibir opciones descritas con evidencia citada

**1. Declaración de la Historia (User Story)**
* **Como** doctor autenticado, viendo la ficha o la vista de caso de un paciente
* **Quiero** formular una pregunta clínica en lenguaje natural y recibir un análisis de la evidencia publicada, con las opciones terapéuticas que esa evidencia describe y sus fuentes citadas
* **Para** entender qué dice la evidencia sobre mi paciente y decidir yo, sin revisar manualmente guías y ensayos

**2. Contexto y Alcance (Context & Scope)**
* **Descripción:** el corazón del producto (Flujo 2, 2.1). En el Sprint 1 el corpus es un seed manual de mama y próstata con fuentes públicas abiertas, y la recuperación es **dense multilingüe con *reranker*** (sparse llega en el Sprint 3). El contrato ya es el final (`EvidenceAnalysis`, §3.3 #26): en este sprint trae **una sola opción**, y la síntesis y la aplicabilidad llegan en el Sprint 4 (HU-21, HU-22). La respuesta sale en el idioma de la pregunta.
* **Entidades afectadas:** `AIAnalysisRecord` (aparece como evento derivado en el timeline), `CorpusChunk` (Milvus, vía `rag-orchestrator`), `AuditLog`.
* **Restricciones:** el sistema **nunca muestra como opción algo sin fuente citada o sin soporte en la evidencia**. Si no hay evidencia suficiente, lo dice explícitamente. Lo que no supera el chequeo de soporte se muestra solo en la sección de descartadas. El lenguaje es **no prescriptivo** (PRD RN-23): el encabezado es "Opciones descritas en la evidencia" y el botón, "Analizar evidencia".

**3. Criterios de Aceptación (Gherkin Format)**

*Escenario 1: Opción descrita con evidencia*
* **Dado que** el doctor está viendo la ficha de un paciente con al menos un diagnóstico registrado
* **Y** el corpus semilla contiene evidencia relevante para la pregunta
* **Cuando** el doctor escribe su pregunta y presiona "Analizar evidencia"
* **Entonces** el sistema muestra al menos 1 opción bajo el encabezado "Opciones descritas en la evidencia", con al menos 1 fuente citada con nombre e identificador verificables (`sourceName`, `externalId`), en su idioma original
* **Y** la "Relevancia de la evidencia" aparece como metadato secundario, rotulado así (§3.3 #8)
* **Y** la salida lleva el aviso "Generado por IA; requiere validación clínica independiente por el oncólogo tratante"

*Escenario 2: Sin evidencia suficiente*
* **Dado que** el corpus semilla no contiene evidencia relevante para la pregunta formulada
* **Cuando** el doctor ejecuta el análisis
* **Entonces** el sistema responde indicando explícitamente que no encontró evidencia suficiente
* **Y** no genera ninguna opción sin fuente que la respalde

*Escenario 3: Opción descartada por falta de soporte*
* **Dado que** el LLM genera una opción cuya justificación contiene una afirmación clínica no respaldada por los chunks citados
* **Cuando** el doctor ejecuta el análisis
* **Entonces** esa opción no aparece entre las opciones
* **Y** aparece en la sección colapsada "Descartadas por falta de soporte — solo para revisión", con la afirmación sin soporte resaltada

*Escenario 4: Lenguaje no prescriptivo*
* **Dado** el set de preguntas de evaluación del Sprint 1
* **Cuando** se ejecutan todos los análisis
* **Entonces** ninguna salida contiene términos de la lista de formulaciones prescriptivas prohibidas

**4. Datos de Entrada y Salida (I/O Schema)**
* **Inputs esperados:** `patientId` (uuid) · `query` (string, requerido, máx. 2000) · `sourcesSelected` (objeto, schema de 4.1; en el Sprint 1 solo el corpus semilla está disponible) · `questionTemplateId` y `continueWithWarning` (opcionales; se usan desde el Sprint 3)
* **Outputs esperados:** `200` + `EvidenceAnalysis` (schema de 4.1; `evidenceOptions` de longitud ≤ 1 en este sprint; `discardedOptions`; `synthesis` y `applicability` vacíos hasta el Sprint 4) · "sin evidencia": `200` con `status: sin_evidencia`, `evidenceOptions: []` y `topRelevanceScore: null` (sin código de error: es un resultado válido, no una falla)

---

#### HU-04: Cargar documento clínico (PDF) para extracción automática

**1. Declaración de la Historia (User Story)**
* **Como** doctor
* **Quiero** subir el PDF de la historia clínica o de un examen de un paciente
* **Para** que sus datos clínicos y biomarcadores se registren en el sistema sin tener que transcribirlos manualmente

**2. Contexto y Alcance (Context & Scope)**
* **Descripción:** dispara el Flujo 1 (2.1). `clinical-api` almacena el binario en `clinical-minio` (bucket `clinical-documents`) y delega la extracción a `rag-orchestrator` vía `POST /documents/extract`, con JWT interno y **el PDF en el cuerpo** del request (4.2). Proceso **asíncrono**: `Document.ocrStatus` transiciona `pendiente → procesando → completado | error | cuarentena_pii | requiere_revision_identidad`.
* **Entidades afectadas:** `Document`.
* **Restricciones:** solo se aceptan archivos PDF, verificados por contenido (*magic bytes*), no solo por extensión; tamaño máximo *(meta propuesta, a calibrar)* 20 MB. Un archivo idéntico (checksum) ya cargado para el paciente → `409`. En este sprint no hay validación de equipo tratante (ver HU-02; solo datos sintéticos).

**3. Criterios de Aceptación (Gherkin Format)**

*Escenario 1: Carga exitosa*
* **Dado que** el doctor está en la ficha del paciente
* **Cuando** sube un PDF válido con `documentType = examen`
* **Entonces** el sistema responde `202` con el `Document` creado en estado `pendiente`
* **Y** en un tiempo acorde al KR2 de Sprint 2, el estado pasa a `completado` con los datos ya reflejados en la ficha (ver HU-05)

*Escenario 2: Archivo con formato no soportado*
* **Dado que** el doctor intenta subir un archivo que no es PDF (ej. `.docx`)
* **Cuando** lo envía
* **Entonces** el sistema rechaza la carga con `422` antes de invocar a `rag-orchestrator`
* **Y** no se crea ningún registro en `Document`

*Escenario 3: PII inesperada en un documento sintético o anonimizado*
* **Dado que** un documento de un paciente `sintetico` o `real_anonimizado` contiene PII (p. ej., un número de documento)
* **Cuando** termina la extracción
* **Entonces** el documento queda en `cuarentena_pii`, con el tipo de hallazgo y sin el valor
* **Y** no se persiste ningún dato clínico derivado de él

**4. Datos de Entrada y Salida (I/O Schema)**
* **Inputs esperados:** `file` (binary, `multipart/form-data`, solo PDF) · `documentType` (enum: `historia_clinica`\|`examen`)
* **Outputs esperados:** `202` + `Document` (`id`, `ocrStatus: pendiente`, ...) · `409` (duplicado) · `422` + `{ "error": string, "message": string }`

---

#### HU-05: Ver biomarcadores extraídos automáticamente en la ficha del paciente

**1. Declaración de la Historia (User Story)**
* **Como** doctor
* **Quiero** ver los biomarcadores y datos clínicos que el sistema extrajo automáticamente de un documento cargado, reflejados en la ficha del paciente con su semáforo de severidad
* **Para** revisar rápidamente el estado del paciente sin abrir el PDF original

**2. Contexto y Alcance (Context & Scope)**
* **Descripción:** consume el resultado de HU-04 una vez `Document.ocrStatus = completado`. Puebla `Biomarker` (con `resultType`, `clinicalSignificance` y `significanceSource`, 3.2) y `ClinicalNote`/`Exam` con `entry_method = ocr`, cada dato con su **confianza de extracción** y su **estado de revisión**.
* **Entidades afectadas:** `Biomarker`, `Exam`, `ClinicalNote`, `Document`.
* **Restricciones:** todo dato con `entry_method = ocr` se muestra como tal, con su confianza (alta, media o baja) y su estado de revisión. Los datos entran al RAG **etiquetados**. La corrección en UI (HU-09) llega en el **Sprint 3**; en este sprint los datos extraídos son de solo lectura.

**3. Criterios de Aceptación (Gherkin Format)**

*Escenario 1: Extracción completada*
* **Dado que** un documento tipo `examen` terminó de procesarse (`ocrStatus = completado`)
* **Cuando** el doctor abre la ficha del paciente
* **Entonces** ve la tabla de biomarcadores actualizada, cada fila con su `clinicalSignificance` como badge de color (normal/alterado/relevante/crítico)
* **Y** cada fila muestra su confianza de extracción y su estado de revisión
* **Y** desde cada biomarcador puede abrir el PDF de origen en la página del valor, con el fragmento resaltado

*Escenario 3: Dato de baja confianza*
* **Dado que** un valor se extrajo con confianza `baja`, o su semáforo lo infirió la IA
* **Cuando** el doctor abre la ficha
* **Entonces** el dato aparece como "Pendiente de revisión" y suma al contador de pendientes
* **Y** si el doctor ejecuta un análisis de evidencia, la opción o el criterio de aplicabilidad que dependa de ese dato muestra el aviso correspondiente

*Escenario 2: Extracción fallida*
* **Dado que** el procesamiento de un documento falló (`ocrStatus = error`)
* **Cuando** el doctor abre la ficha del paciente
* **Entonces** no se muestra ningún biomarcador nuevo derivado de ese documento
* **Y** el sistema indica claramente que la extracción falló, invitando a reintentar la carga

**4. Datos de Entrada y Salida (I/O Schema)**
* **Inputs esperados:** `patientId` (uuid, path param) — la ficha hace **dos llamadas**: `GET /platform/patients/{patientId}` (mismo endpoint que HU-02) y `GET /platform/patients/{patientId}/documents` (listado paginado, 4.1 — endpoints adicionales)
* **Outputs esperados:** `200` + `PatientSummary` con `recentBiomarkers`, cada uno con `provenance` (`entryMethod`, `extractionConfidence`, `reviewStatus`, `sourceDocumentId`) · `200` + listado de documentos con su `ocrStatus` · visor: `GET …/documents/{docId}/file`

---

#### HU-15: Ver el caso reconstruido del paciente (timeline, tratamientos previos y series)

**1. Declaración de la Historia (User Story)**
* **Como** oncólogo que recibe un caso complejo
* **Quiero** ver una representación cronológica y verificable del paciente, construida a partir de sus documentos
* **Para** entender rápidamente qué está pasando sin reconstruir el caso a mano (Discovery P1 y P10; JTBD 1 y 7)

**2. Contexto y Alcance (Context & Scope)**
* **Descripción:** vista de caso (PRD FR-21, CAP-02). Consume lo que extrae HU-04 (eventos, tratamientos previos, biomarcadores) más lo que el oncólogo registra a mano. La vista es determinista (`CaseTimelineService`, Backend 1); el resumen del caso es una historia aparte (HU-16).
* **Entidades afectadas:** `ClinicalEvent`, `PriorTreatment`, `ClinicalAttribute`, `Biomarker`, `Exam`, `Diagnosis`, `Treatment`, `AIAnalysisRecord`, `ClinicalDataSource`, `AuditLog`. Los eventos de diagnóstico, examen, tratamiento previo, decisión y análisis se **derivan** de sus tablas (§3.3 #32).
* **Restricciones:** los datos `rechazado` o `reemplazado` no aparecen. Cada evento y cada valor muestran su origen, confianza y revisión. En próstata, el PSA siempre se muestra como serie.

**3. Criterios de Aceptación (Gherkin Format)**

*Escenario 1: Timeline del paciente*
* **Dado que** el paciente tiene al menos un documento `completado` o datos manuales
* **Cuando** el oncólogo abre la vista de caso
* **Entonces** ve los eventos ordenados por fecha, cada uno con tipo, fecha, origen, confianza y estado de revisión
* **Y** desde cada evento puede abrir el documento de origen en el fragmento resaltado

*Escenario 2: Fecha incierta*
* **Dado que** un evento extraído tiene `date_precision = incierta`
* **Cuando** se arma el timeline
* **Entonces** el evento aparece en la sección "Sin fecha confiable" y no se ubica en la línea temporal
* **Y** suma al contador de pendientes de revisión

*Escenario 3: Tratamientos previos por línea*
* **Dado que** se extrajeron o registraron tratamientos previos
* **Cuando** el oncólogo abre la vista de caso
* **Entonces** los ve agrupados por línea, con esquema (y sus códigos ATC), fecha de inicio, fecha de fin o "en curso", y motivo de fin si está documentado
* **Y** se distinguen visualmente de las decisiones registradas en OncoLens

*Escenario 4: Serie de PSA*
* **Dado** un paciente de próstata con tres valores de PSA en documentos distintos
* **Cuando** el oncólogo abre la vista de caso
* **Entonces** ve los tres valores en orden cronológico, en gráfico y en tabla, con unidad, origen y estado de revisión de cada uno
* **Y** la ficha muestra el último valor junto con su tendencia respecto del anterior

*Escenario 5: Dato rechazado*
* **Dado que** el oncólogo rechazó un evento extraído
* **Cuando** vuelve a abrir la vista de caso
* **Entonces** el evento ya no aparece ni entra al contexto de los análisis

**4. Datos de Entrada y Salida (I/O Schema)**
* **Inputs esperados:** `patientId` (uuid, path param)
* **Outputs esperados:** `200` + `CaseView` (schema de 4.1: `timeline` con la marca `derived`, `priorTreatments`, `attributes`, `biomarkerSeries`, `completeness`, `catalogVersion`) · `404` si el paciente no existe · `403` sin pertenencia al equipo tratante (Sprint 5)

---

#### HU-22: Ver la aplicabilidad de cada fuente a mi paciente

**1. Declaración de la Historia (User Story)**
* **Como** oncólogo que encontró evidencia para su pregunta
* **Quiero** ver, criterio a criterio, qué tan comparable es la población de cada estudio con mi paciente
* **Para** juzgar si la evidencia realmente aplica antes de considerarla (Discovery P6; JTBD 4)

**2. Contexto y Alcance (Context & Scope)**
* **Descripción:** bloque de aplicabilidad del análisis de evidencia (PRD FR-25, CAP-08). Lo genera `ApplicabilityService` (Backend 2) con los criterios del catálogo del tipo de cáncer y los metadatos estructurados de población del corpus. Las opciones se ordenan por aplicabilidad (PRD RN-28).
* **Entidades afectadas:** `AIAnalysisRecord.applicability`, `AIAnalysisRecord.evidence_options`, `CorpusDocument.population_criteria`.
* **Restricciones:** sin puntaje numérico ni porcentaje clínico; solo estados por criterio y un conteo. Lo que se afirma sobre la población del estudio se cita y pasa el chequeo de soporte, y nunca se infiere.

**3. Criterios de Aceptación (Gherkin Format)**

*Escenario 1: Tabla de aplicabilidad*
* **Dado que** una fuente forma parte del análisis
* **Cuando** el oncólogo abre su detalle
* **Entonces** ve los criterios del tipo de cáncer, con el valor del paciente, el de la población del estudio y el estado Coincide / Parcial / No coincide / Desconocido
* **Y** el resumen de la fuente es un conteo por estado, nunca un número o porcentaje

*Escenario 2: Desconocido con causa*
* **Dado que** al paciente le falta el estado menopáusico
* **Cuando** se evalúa ese criterio
* **Entonces** el estado es "Desconocido: falta en el paciente", con acceso directo al checklist de faltantes (HU-18)

*Escenario 3: Afirmación sobre la población sin soporte*
* **Dado que** el LLM afirma un rango de estadio de la población del estudio que no está en los chunks citados ni en los metadatos
* **Cuando** se ejecuta el chequeo de soporte
* **Entonces** el criterio queda en "Desconocido: no reportado por la fuente"

*Escenario 4: Población no comparable*
* **Dado que** el criterio excluyente "estado HER2" queda en No coincide para una fuente
* **Cuando** el oncólogo ve el análisis
* **Entonces** la fuente y las opciones que se basan en ella muestran la etiqueta "Población no comparable"
* **Y** esas opciones quedan después de las que no tienen criterios excluyentes en No coincide

*Escenario 5: Dato del paciente sin verificar*
* **Dado que** el valor de HER2 del paciente está en `requiere_revision`
* **Cuando** se evalúa el criterio
* **Entonces** el criterio muestra el aviso de dato sin verificar

*Escenario 6: Opción con varias fuentes*
* **Dado que** una opción se sustenta en un ECA con HER2 en Coincide y en una guía con HER2 en No coincide
* **Cuando** el oncólogo ve la opción
* **Entonces** el resumen de la opción es el del ECA (su fuente más aplicable) y la opción muestra ambas fuentes con su propio resumen
* **Y** la opción no queda marcada "Población no comparable", porque no todas sus fuentes lo están (§3.3 #31)

*Escenario 7: Criterio de orden visible*
* **Cuando** el oncólogo ve las opciones
* **Entonces** encima de ellas se lee "Ordenadas por coincidencia con la población estudiada, no por eficacia"

**4. Datos de Entrada y Salida (I/O Schema)**
* **Inputs esperados:** los de HU-03.
* **Outputs esperados:** `EvidenceAnalysis.applicability[]` (`SourceApplicability`: `criteria[]`, `summary`, `populationNotComparable`) y `evidenceOptions[]` ordenadas por aplicabilidad, con `perSource[]` (schema de 4.1).

### 5.6. Historias HU-06 a HU-26 (resumen)

> Los criterios de aceptación de cada capacidad (Gherkin `AC-xx.y` y medibles `M-xx.y`) están en el [PRD §18](docs/PRD.md#18-criterios-de-aceptación-del-mvp). Los criterios completos por historia, con el mismo formato que HU-01 a HU-05, se escriben al iniciar cada sprint a partir de esos AC.
>
> **Mapa HU → capacidad → criterios (entrada para descomponer el backlog):**
>
> | HU | Capacidad | Criterios (PRD §18) | Requisitos (PRD) |
> |---|---|---|---|
> | HU-01, HU-06, HU-07 | Plataforma · T-4 | AC-T4.x | FR-01, FR-02, FR-03 |
> | HU-02 | CAP-02 (ficha) | AC-02.4 | FR-04 |
> | HU-03 | CAP-06 · CAP-10 | AC-06.x, AC-10.x | FR-09, FR-10 |
> | HU-04, HU-05, HU-08 | CAP-01 | AC-01.x | FR-03, FR-05, FR-06, FR-07 |
> | HU-09, HU-17 | CAP-03 | AC-03.x | FR-08, FR-22 |
> | HU-10 | CAP-10 | AC-10.1 | FR-09 |
> | HU-11, HU-12, HU-23, HU-24 | CAP-11 | AC-11.x | FR-12, FR-13, FR-29 |
> | HU-13, HU-14 | T-4 | AC-T4.5, AC-T4.6, AC-P.1 | FR-14, FR-15, FR-16 |
> | HU-15, HU-16 | CAP-02 | AC-02.x | FR-21 |
> | HU-18 | CAP-04 | AC-04.x | FR-23 |
> | HU-19 | CAP-05 | AC-05.x | FR-28 |
> | HU-20 | CAP-09 · T-2 | AC-09.x, AC-T2.x | FR-26, FR-27 |
> | HU-21 | CAP-07 | AC-07.x | FR-24 |
> | HU-22, HU-26 | CAP-08 | AC-08.x | FR-25, FR-30 |
> | HU-25 | T-5 | AC-T5.x | FR-20 |

| HU | Sprint | Historia | Criterios clave | API |
|---|---|---|---|---|
| HU-06 | 1 | Como doctor, quiero **buscar y listar pacientes** para llegar a su ficha. | Búsqueda exacta por tipo y número de documento (índice ciego); búsqueda por nombre dentro del equipo tratante; filtros activo/egresado; distintivo "SINTÉTICO". | `GET /platform/patients` |
| HU-07 | 1 | Como doctor, quiero **registrar un paciente** con un formulario mínimo. | Documento y nombres cifrados; `409` si la identificación existe; **referencia del convenio** obligatoria para pacientes reales (habilita el consentimiento presunto, RN-15); sin captura de consentimientos (reposan en el sistema externo); **representante legal obligatorio** para la tarjeta de identidad. | `POST /platform/patients` |
| HU-08 | 2 | Como doctor, quiero **registrar un paciente a partir de su PDF** con los datos sugeridos por el OCR. | El OCR nunca crea pacientes solo; campos con confianza media o baja resaltados; el doctor confirma. | `POST /platform/intake-drafts`, `POST /platform/patients` |
| HU-09 | 3 | Como doctor, quiero **verificar, corregir o rechazar** los datos extraídos. | La corrección crea una fila `manual_correction` y la original pasa a `reemplazado`; los rechazados no entran al RAG; diagnóstico en conflicto: confirmar o descartar (regla de fechas). | `PATCH …/clinical-data/{type}/{itemId}/review` |
| HU-10 | 4 | Como doctor, quiero **comparar hasta 3 opciones descritas en la evidencia**, ordenadas por aplicabilidad. | Cada una sobre el umbral y con soporte; orden determinista (RN-28); descartadas aparte. | `POST /platform/evidence-analyses` |
| HU-11 | 4 | Como doctor, quiero **ver el historial de análisis** del paciente. | Citas desde el snapshot, con su versión; contexto, faltantes, modelos y versiones de corpus y catálogo visibles. | `GET …/analyses` |
| HU-12 | 4 | Como doctor, quiero **registrar el tratamiento decidido**. | Vínculo opcional a un análisis (nunca a una opción descartada); fármacos con ATC; crea el evento `decision_oncolens` en el timeline. | `POST/GET …/treatments` |
| HU-13 | 4 | Como tratante principal, quiero **egresar o reactivar** a un paciente y registrar su **baja total**. | El egreso escribe el snapshot **longitudinal** si no hay opt-out de investigación; mientras está egresado no admite registros; la reactivación conserva la historia; baja total con confirmación explícita. | `…/episodes/current/close`, `…/episodes`, `…/withdrawals` |
| HU-14 | 4–5 | Como administrador, quiero **gestionar el equipo tratante y las marcas de opt-out** de cada paciente. | Varios doctores activos y uno principal; la autorización se valida en todos los endpoints de paciente. Opt-out (`analisis_ia`, `investigacion`) con referencia al sistema externo; opt-out de IA → `403` en toda generación con IA; opt-out de investigación → borra el histórico. | `POST/DELETE …/care-team`, `POST/DELETE …/opt-outs` |
| HU-15 | 2 | Como oncólogo, quiero **ver el caso reconstruido** (timeline, tratamientos previos, series). | Ver 5.1–5.7 (Gherkin completo). | `GET …/case` |
| HU-16 | 2 | Como oncólogo, quiero **un resumen del caso verificable**. | Cada afirmación enlaza a un dato, evento o documento y pasa el soporte; lo que no, no se muestra; rotulado "Generado por IA"; se persiste como `resumen_caso`. | `POST …/case-summary` |
| HU-17 | 2–3 | Como oncólogo, quiero que **los datos repetidos se fusionen, los conflictos se marquen y los términos se normalicen**. | Duplicado → un dato con varias fuentes; conflicto → ambos en revisión con aviso; CIE-10, LOINC, CUPS y ATC; `no_mapeado` para revisión; 0 fusiones incorrectas. | `PATCH …/review` |
| HU-18 | 3 | Como oncólogo, quiero **saber qué datos críticos faltan** antes de analizar. | Checklist determinista por tipo de cáncer (4 estados); aviso antes del análisis con "Cargar información" o "Continuar con aviso", sin bloquear; los faltantes viajan como "desconocido". | `GET …/completeness` |
| HU-19 | 3 | Como oncólogo, quiero **partir de plantillas de preguntas** por escenario. | Prellenadas con el caso, editables, validadas por el oncólogo (≥ 5 por tipo, propuesta). | `GET /platform/question-templates` |
| HU-20 | 3 | Como oncólogo, quiero **ver la Base del análisis y la vigencia de cada fuente**. | Base del análisis siempre presente (PRD FR-27); cada cita con fecha, versión y tipo; fecha de corte del corpus; "posiblemente desactualizada" > N años; fuentes no incluidas declaradas. | `POST /platform/evidence-analyses` |
| HU-21 | 4 | Como oncólogo, quiero **una síntesis que muestre acuerdos y discrepancias** entre fuentes. | Cada afirmación citada y con soporte; discrepancia explicada por población, endpoint, fecha o diseño (o "no identificada"); etiquetas factuales copiadas del catálogo; sin puntaje de solidez. | `POST /platform/evidence-analyses` |
| HU-22 | 4 | Como oncólogo, quiero **ver la aplicabilidad de cada fuente a mi paciente**. | Ver 5.1–5.7 (Gherkin completo). | `POST /platform/evidence-analyses` |
| HU-23 | 4 | Como oncólogo, quiero **registrar la evolución del paciente** (respuesta, toxicidad, progresión). | Cada registro es un `ClinicalEvent` vinculado al tratamiento y, si aplica, al análisis; aparece en el timeline y en el contexto de los análisis siguientes; marca como desactualizados los análisis afectados; `422` si el paciente está egresado. | `POST/GET …/clinical-events` |
| HU-24 | 4 | Como oncólogo, quiero **investigar de forma iterativa**: ver análisis desactualizados, re-ejecutarlos, compararlos y que la IA tenga en cuenta lo ya analizado. | Dos marcas: "Desactualizado: datos del paciente" (con la lista de cambios y en cascada) y "Evidencia o catálogo más reciente"; memoria por paciente, de todo el equipo, sin desactualizados ni resúmenes; re-ejecución crea un análisis nuevo; comparación de opciones y criterios; memoria de los últimos N análisis rotulada y **no citable** (RN-24), declarada en la Base del análisis. | `…/rerun`, `…/compare`, `POST /platform/evidence-analyses` |
| HU-25 | 4 | Como oncólogo, quiero **calificar la utilidad de un análisis** en un clic. | Escala 1–5; si el aviso de faltantes fue correcto y si fue útil (dos campos); opcional; sin texto libre (VM-4, VM-5). | `POST …/feedback` |
| HU-26 | 4 | Como oncólogo, quiero que, si un criterio de aplicabilidad queda sin evidencia, **el sistema haga una búsqueda complementaria acotada** antes de mostrarme el análisis. | Máximo 1 iteración y 3 sub-consultas (propuestas), solo sobre el corpus, dentro del *deadline*; lo nuevo pasa por la validación; las sub-consultas aparecen en la Base del análisis; nunca se ejecuta si no hubo evidencia (FR-30). | `POST /platform/evidence-analyses` |

---

## 6. Tickets de Trabajo

> Documenta 3 de los tickets de trabajo principales del desarrollo, uno de backend, uno de frontend, y uno de bases de datos. Da todo el detalle requerido para desarrollar la tarea de inicio a fin teniendo en cuenta las buenas prácticas al respecto. 

> Se documentan 6 tickets (no 3) por decisión explícita: el **top 6 de mayor impacto de los Sprints 1 y 2** (5.0), cubriendo los tres tipos pedidos (base de datos: OL-01; backend: OL-02, OL-03, OL-05 y OL-06; frontend: OL-04).

### 6.0. Selección y criterio de impacto

Un ticket tiene más impacto cuanto más (1) desbloquea el flujo central de 5.0 (login → ver paciente → caso → preguntar → recibir un análisis de evidencia citado), (2) materializa una regla arquitectónica no negociable de 2.1/2.5 que sería costoso corregir después, y (3) concentra riesgo técnico que conviene descubrir temprano.

| ID | Ticket | Tipo | Sprint | HU | Por qué está en el top 5 |
|---|---|---|---|---|---|
| OL-01 | Esquema PostgreSQL completo (incluidas las entidades v1.1 del caso longitudinal y los códigos terminológicos) + migración + seed sintético | BD | 1 | HU-01…25 | Todo lo demás lee/escribe aquí; un error de modelado se paga después con migraciones sobre datos clínicos. |
| OL-02 | `rag-orchestrator`: `POST /rag/query` con contrato `EvidenceAnalysis` (dense multilingüe + *reranker* + LLM local + guard "sin evidencia" + chequeo NLI) + corpus semilla abierto con metadatos | Backend | 1 | HU-03 | Núcleo del producto y mayor riesgo técnico (calidad y latencia del RAG — KR2 y KR3 de Sprint 1). |
| OL-03 | `clinical-api`: Evidence Gateway `POST /platform/evidence-analyses` (contexto etiquetado y desidentificado, JWT de servicio, persistencia de `AIAnalysisRecord`) | Backend | 1 | HU-03 | Hace cumplir en código las reglas más críticas: ownership de datos, *Doctor session ≠ Service credential*, minimización/anonimización. |
| OL-04 | `web`: Panel de análisis de evidencia + Route Handler `app/api/evidence-analyses/route.ts` | Frontend | 1 | HU-03 | Es lo que el doctor ve y usa desde el Sprint 1 — sin esto el walking skeleton no es demostrable. |
| OL-05 | Carga de PDF + extracción asíncrona (OCR) end-to-end, con confianza por campo, gate de PII, eventos, tratamientos previos y normalización | Backend | 2 | HU-04, HU-05, HU-15, HU-17 | Entregable central del Sprint 2: elimina la captura manual de datos clínicos (OKR del Sprint 2). |
| OL-06 | Baseline de evaluación de calidad de la IA y de valor clínico + suite de regresión | Backend / datos | 1 | HU-03 | Sin medición no se puede afirmar que el producto cumple su objetivo, ni proteger los cambios de modelo que decide el ADR de modelos locales. |

*Backlog v1.1 no detallado aquí (Sprints 2–4):* vista de caso y resumen (HU-15, HU-16) · reconciliación y revisión de mapeos (HU-17) · checklist de faltantes (HU-18) · plantillas (HU-19) · Base del análisis y vigencia (HU-20) · síntesis y aplicabilidad (HU-21, HU-22) · evolución, iteración y memoria (HU-23, HU-24) · feedback (HU-25) · primera versión de `packages/clinical-catalogs` (S1) y su validación por el oncólogo (S3–S5).

*Backlog de Sprint 1–2 no detallado aquí* (necesario, pero de solución estándar o de menor impacto diferencial): autenticación completa + Guard (HU-01), prerrequisito de OL-03, OL-04 y OL-05 · listado y registro manual de pacientes con identidad cifrada (HU-06, HU-07) · `GET /platform/patients/{patientId}` + Panel del doctor mínimo (HU-02) · Route Handlers de `web` para todos los endpoints + CSRF · registro asistido por OCR (HU-08) · ADR de modelos locales · `docker-compose.yml` base con healthchecks (2.4, 2.7) · generación de `packages/api-contracts` desde los dos OpenAPI (2.6) · UI de carga de documentos y de biomarcadores extraídos con semáforo (HU-04/HU-05, frontend).

**Definition of Done común** (aplica a los 6 tickets, además de sus criterios propios):
- PR revisado y mergeado a `main` con CI en verde: build, tests y validación de specs OpenAPI (`.github/workflows/`, 2.3).
- Si cambia un contrato: spec OpenAPI del servicio actualizado y `packages/api-contracts` regenerado (2.6).
- Ninguna regla de `CLAUDE.md` violada, en especial: `rag-orchestrator` sin acceso a los schemas clínicos de PostgreSQL (solo `corpus`) ni a `clinical-minio`; sesión del doctor ≠ credencial de servicio; la identidad nunca sale de `clinical-api`; los datos reales nunca van a la nube ni al repo.
- Si el PR cambia un modelo, un prompt, un umbral, un catálogo o el corpus: suite de evaluación (OL-06) ejecutada y resultados en el PR.
- Ningún texto de UI ni salida generada usa formulaciones prescriptivas (PRD RN-23).
- Logs sin PHI, PII, identidad ni secretos (tokens, passwords, claves, contenido de documentos).
- Todo valor marcado *"propuesta, a calibrar"* vive en configuración (variables de entorno o constantes de `domain/`), no incrustado en la lógica.

### 6.1. Decisiones de diseño de los tickets

Decisiones tomadas al detallar los tickets, cada una con sus alternativas descartadas. Las de alta incertidumbre quedan como ADR. Todas están incorporadas en las secciones indicadas.

| # | Tema (ticket) | Decisión | Descartado | Estado | Reflejado en |
|---|---|---|---|---|---|
| 1 | `top_relevance_score` sin evidencia (OL-01) | Nullable (`null` = sin evidencia) | `0.0` (ambiguo); no persistir (pierde trazabilidad) | ✅ | 3.1, 3.3 #8, 4.1 |
| 2 | `entry_method` de los datos semilla (OL-01) | Valor `seed`, solo fuera del entorno piloto | `manual_correction` (contamina la auditoría); nulo; seed vía OCR | ✅ | 3.1, 3.2, 3.3 #9 |
| 3 | Alcance de `Treatment` y datos personales (OL-01) | `Treatment` en el Sprint 4; identidad limitada a documento y nombres, sin datos de contacto | Tratamiento fuera del MVP (sin cierre de trazabilidad); datos de contacto (PII sin valor para el objetivo) | ✅ | 3.2, 3.3 #13, 5.0 |
| 4 | Cálculo de `relevanceScore` (OL-02) | Puntaje del *reranker* normalizado a [0,1], rotulado "Relevancia de la evidencia" | Autorreportado por el LLM (no calibrado); similitud coseno bruta; puntaje RRF | ✅ + 🚧 **ADR** scoring de evidencia clínica | 1.3, 3.2, 3.3 #7 y #8, 4.1 |
| 5 | Filtros de recuperación en Milvus (OL-02) | Metadatos denormalizados en `CorpusChunk` (`source_type`, `cancer_type_tags`, `language`, `population`, `is_current`); colección con esquema final desde el Sprint 1 | Colección por fuente; búsqueda en dos pasos; particiones (prematuro) | ✅ | 3.1, 3.2, 3.3 #10 |
| 6 | Generación de `pseudoPatientId` (OL-03) | Aleatorio por consulta; nunca en el prompt del LLM | HMAC estable (vinculable); prefijo del UUID (filtra el id) | ✅ | 2.5, 4.2 |
| 7 | Algoritmo del JWT de servicio (OL-03) | Asimétrico (ES256/RS256), algoritmo fijado en el validador | HS256 compartido; mTLS (pesado en local); API key estática | ✅ | 2.5 |
| 8 | Streaming frente al contrato de 4.1 (OL-04) | JSON completo; **nunca tokens sin validar** | Streaming de tokens (muestra contenido que luego se descarta); polling | ✅ + 🚧 **ADR** streaming de progreso tras medir KR2 | 2.1, 2.2, 4.1, 5.0 |
| 9 | Mecanismo asíncrono de extracción (OL-05) | `Document` como cola (`SKIP LOCKED`, `attempts`, `processing_started_at`) | Tarea en memoria (se pierde al reiniciar); broker dedicado; síncrono | ✅ | 2.1 Flujo 1, 3.1, 3.2, 3.3 #11 |
| 10 | Diagnóstico extraído frente al vigente (OL-05) | Nunca se reemplaza automáticamente; la fecha decide si es histórico o pendiente de revisión (`review_status`, `conflicts_with_id`); el oncólogo confirma o descarta | Reemplazo automático; varios diagnósticos activos; marcarlo como inactivo (se confunde con histórico) | ✅ ⚠️ validar con el oncólogo | 3.2, 3.3 #12, HU-09 |
| 11 | Visibilidad de los datos extraídos en la ficha (OL-05) | `provenance` y `sourceDocumentId` por biomarcador + `GET …/documents` paginado | `documents[]` dentro de `PatientSummary` (crece sin límite) | ✅ | 4.1, 5.0, HU-05 |
| 12 | Contrato de la salida (OL-02, OL-03, OL-04) | `EvidenceAnalysis` (síntesis, aplicabilidad, `evidenceOptions`, `discardedOptions`, `analysisBasis`) desde el Sprint 1; endpoint `/platform/evidence-analyses` | Conservar `recommendations[]` y migrar después | ✅ v1.1 (D-01) | 3.3 #26, 4.1 |
| 13 | Caso longitudinal (OL-01, OL-05) | `ClinicalEvent` + `PriorTreatment` en la migración inicial | `ClinicalNote` de tipo `tratamiento_previo`; timeline derivado al vuelo | ✅ v1.1 (D-02) | 3.1, 3.3 #24 |
| 14 | Normalización (OL-05) | CIE-10, LOINC, CUPS, ATC en catálogo versionado; `no_mapeado` para revisión; sin reporte CAC | Catálogo propio; CUM; variables CAC | ✅ v1.1 (D-10) | 3.3 #23 |
| 15 | Orden de las opciones (OL-02) | Por aplicabilidad, determinista; relevancia como desempate y metadato secundario | Orden por `relevanceScore`; puntaje de aplicabilidad | ✅ v1.1 (D-03) | 3.3 #27 |
| 16 | Memoria de análisis (OL-03) | Últimos N análisis rotulados, no citables; evolución como dato clínico | Análisis completos; sin memoria | ✅ v1.1 (D-11) | 3.3 #28, 2.5 |
| 17 | Fuentes del corpus (OL-02) | Solo públicas abiertas con licencia registrada; NCCN/ESMO no bloquean | Bloquear el MVP hasta tener NCCN/ESMO | ✅ v1.1 (D-09) | 3.3 #30 |
| 18 | Aplicabilidad de una opción (OL-02) | Hereda la de su fuente más aplicable; `perSource` | Peor caso; promedio | ✅ v1.2 (R-01) | 3.3 #31 |
| 19 | Timeline (OL-01, OL-05) | Eventos derivados de tablas propias; `ClinicalEvent` solo sin tabla; `ClinicalAttribute` | Duplicar todo; derivar todo | ✅ v1.2 (R-02, R-03) | 3.3 #32 |
| 20 | Normalización (OL-05) | B2 propone, B1 decide (también datos manuales) | Solo B2; solo B1 | ✅ v1.2 (R-04) | 3.3 #33 |
| 21 | Verificación sobre datos estructurados (OL-02) | Verbalización determinista + NLI; supuestos por consistencia y anclaje | NLI estricto para supuestos | ✅ v1.2 (R-05) | 3.3 #34 |
| 22 | Consentimientos (OL-01, OL-03) | Externos; opt-out presunto; marcas registradas por el admin | Capturar consentimientos en OncoLens | ✅ v1.2 (R-11) | 3.3 #18 |
| 23 | Agente acotado (OL-02, S4) | 1 iteración, 3 sub-consultas, solo recuperación | Sin agente; agente abierto | ✅ v1.2 (R-13) | 3.3 #37 |
| 24 | Catálogos (OL-02, OL-03) | Artefacto montado; `409` por versión distinta | Paquete npm consumido por Python | ✅ v1.2 (R-20) | 3.3 #38 |
| 25 | Módulo de IA en Node (OL-03) | Un solo módulo `evidence-analysis` (gateway + historial) | `ai-analysis` + `evidence-analysis` | ✅ v1.2 (R-08) | 2.3 |
| — | Modelos locales (bloqueo de OL-02) | ADR de modelos locales al inicio del Sprint 1 (runtime, LLM, *embeddings* multilingües, *reranker*, NLI, OCR), priorizando los *embeddings* (cambiarlos obliga a reindexar) | — | 🚧 **ADR** (1.4) | 1.4, 5.0 |

---

#### OL-01 · [BD] Esquema PostgreSQL completo (Prisma, schemas `auth`/`identity`/`clinical`/`audit`/`research`) + migración inicial + seed sintético

- **Tipo:** Base de datos · **Sprint:** 1 · **Servicio:** `clinical-api` (`apps/clinical-api/prisma/`) · **HU:** HU-01 a HU-14 · **Prioridad:** Crítica: bloquea OL-03, OL-05 y todo el backlog.

**Objetivo.** Materializar en PostgreSQL, vía Prisma, **el esquema completo de 3.1** con separación física de schemas (2.5), más datos semilla **sintéticos**, para que el *walking skeleton* sea demostrable sin OCR. Crear todo el esquema desde el inicio, aunque algunas tablas se usen en sprints posteriores, evita migraciones sobre datos clínicos más adelante. Es la misma lógica que el esquema final de la colección de Milvus.

**Alcance — incluye:**

| Schema | Tablas | Usada desde |
|---|---|---|
| `auth` | `User`, `Role`, `Permission`, `RolePermission`, `Session` | Sprint 1 |
| `identity` | `PatientIdentity`, `LegalRepresentative` | Sprint 1 (cifrado desde el inicio) |
| `clinical` | `Patient`, `CareEpisode`, `CareTeamMember`, `IntakeDraft`, `Diagnosis`, `ClinicalNote`, `Exam`, `Biomarker`, `Document`, `Treatment`, `AIAnalysisRecord`, `ResearchSubjectMap` | Sprints 1–5 |
| `clinical` (v1.1 y v1.2) | `ClinicalEvent` (solo tipos sin tabla propia), `PriorTreatment`, `ClinicalAttribute`, `ClinicalDataSource`, `AnalysisFeedback`, `PatientOptOut`; columnas de códigos (`icd10_code`, `loinc_code`, `cups_code`, `atc_codes`) con `mapping_status` en toda entidad con códigos; `Diagnosis.histology`, `histology_code` y `grade` | Sprints 1–4 |
| `audit` | `AuditLog` | Sprint 2 |
| `research` | `EpisodeSnapshot` | Sprint 4 |

**Alcance — no incluye:** datos de contacto del paciente (§3.3 #13), ni las tablas del schema `corpus`, que migra Backend 2 (OL-02); este ticket sí crea el schema vacío, el rol `rag_corpus`, sus `REVOKE` y `ALTER DEFAULT PRIVILEGES`, y la regla de `pg_hba.conf`.

**Tareas técnicas:**
1. `schema.prisma`: datasource PostgreSQL con `schemas = ["auth", "identity", "clinical", "audit", "research"]` y `@@schema(...)` por modelo. Confirmar si la versión de Prisma requiere `previewFeatures` para el multi-schema.
2. Nomenclatura: `snake_case` en la BD (`@@map`/`@map`) y `camelCase` en el cliente.
3. Enums nativos para todos los enums de 3.1. Los valores con tilde se mapean (`critico @map("crítico")`). `entry_method` incluye `seed` y `manual`; `ocr_status` incluye `cuarentena_pii` y `requiere_revision_identidad`; `review_status` y `extraction_confidence` según §3.2.
4. Restricciones e índices de 3.1: índice ciego único en `identity.patient_identity`, índices parciales del equipo tratante y de episodios, `document (patient_id, checksum)` y demás. FKs del schema `clinical` con `onDelete: Restrict`.
5. `AIAnalysisRecord`: `analysis_type`; `synthesis`, `applicability`, `evidence_options`, `discarded_options`, `case_summary`, `analysis_basis`, `missing_critical_data`, `clinical_context_snapshot`, `retrieval_params`, `sources_selected` y `filters_applied` como `jsonb`; `prior_analyses_used` (uuid[]); `context_fingerprint`, `corpus_release` y `catalog_version`; `top_relevance_score` **nullable**; tabla inmutable (sin `updated_at`).
5b. Entidades v1.1 y v1.2 (§3.1): `ClinicalEvent` (con `date_precision`; enum solo con tipos sin tabla propia), `PriorTreatment`, `ClinicalAttribute`, `ClinicalDataSource`, `AnalysisFeedback` (dos campos de VM-5), `PatientOptOut` (reemplaza a `PatientConsent`), y las columnas de códigos terminológicos con `mapping_status`. `AIAnalysisRecord` agrega `agent_steps` y `omitted_claims`. `EpisodeSnapshot.snapshot_schema_version = 2` (longitudinal).
6. Roles de base de datos: el rol de `clinical-api` para los schemas operativos y un rol de **solo inserción** para `research`.
7. Migración inicial `npx prisma migrate dev --name init_full_schema`; `DATABASE_URL` con `sslmode=require` y certificados generados por el script de §1.4.
8. `prisma/seed.ts` idempotente, que se niega a correr en el entorno `piloto`:
   - todos los pacientes con `data_origin = sintetico`, `id_type = sintetico` y número aleatorio, con la identidad **cifrada con la misma librería de la aplicación**;
   - datos clínicos con `entry_method = seed` y `review_status = verificado`;
   - rol `doctor` y un usuario doctor, cuyo password se toma de una variable de entorno.
   - **Pacientes sintéticos:**
     - (a) mama HER2+ estadio IIA (`TNM_8`), ECOG 1, HER2 3+ y receptor de estrógeno positivo;
     - (b) próstata, grupo de grado ISUP 3, con **tres valores de PSA** fechados (serie), un tratamiento previo (ADT) y un evento de progresión;
     - (c) paciente con un diagnóstico inactivo y uno activo (valida `is_active`);
     - (d) paciente con **opt-out de `analisis_ia`** registrado (para el `403` del Sprint 5);
     - (e) mama sin `ClinicalAttribute` de estado menopáusico ni Ki-67 (valida el checklist de faltantes y "Desconocido: falta en el paciente"); el paciente (a) sí tiene estado menopáusico, histología y grado.
   - Códigos terminológicos poblados desde `packages/clinical-catalogs` (CIE-10, LOINC, ATC).
   - Todos con referencia de convenio (consentimiento presunto, RN-15) y un episodio abierto.

**Criterios de aceptación:**
- Dado un PostgreSQL vacío, al ejecutar `migrate` y `db seed` existen los 5 schemas con todas las tablas de 3.1, y el seed puede ejecutarse dos veces sin duplicar registros.
- Insertar una identidad con el mismo `id_type` + número falla por el índice ciego único. Borrar un `Patient` con `Diagnosis` asociado falla (`Restrict`).
- Ninguna columna de `identity` contiene el documento ni el nombre en claro (test que lee la tabla con SQL crudo).
- Un `AIAnalysisRecord` con `evidence_options = []` se guarda con `top_relevance_score = null`.
- Existen `clinical_event`, `prior_treatment`, `clinical_attribute`, `clinical_data_source`, `analysis_feedback` y `patient_opt_out`; no existe `patient_consent`, y el paciente semilla (b) tiene su serie de PSA, su tratamiento previo y su evento de progresión.
- Ejecutar el seed en el entorno `piloto` aborta sin escribir datos.
- El rol de `research` no puede leer ni actualizar, solo insertar.
- Las credenciales de `clinical-api` no existen en la definición de servicio de `rag-orchestrator`, que solo tiene las de `rag_corpus` (regla 1 de `CLAUDE.md`). Con `rag_corpus`, `SELECT` sobre `auth`, `identity`, `clinical`, `audit` y `research` → *permission denied*.

**Dependencias:** servicio `postgres` en `infra/docker/docker-compose.yml` y los scripts de claves y certificados (1.4).
**Riesgos:** `sslmode=require` obliga a configurar certificados en el contenedor desde este ticket. La gestión de las claves de cifrado de identidad (generación y respaldo) debe quedar documentada: si se pierde la clave, se pierde la identidad.

**Decisiones aplicadas:** 6.1 #1–#3, #9, #13, #14, #19 y #22; además, identidad cifrada, equipo tratante, histórico mínimo, consentimiento presunto con opt-out, diagnóstico genérico, trazabilidad del análisis y `relevance_score` (§3.3).

---

#### OL-02 · [Backend · rag-orchestrator] `POST /rag/query` (contrato `EvidenceAnalysis`): retrieval dense multilingüe + *reranker*, LLM local, guard "sin evidencia" y chequeo de soporte + carga del corpus semilla

- **Tipo:** Backend (Python/FastAPI) · **Sprint:** 1 · **Servicio:** `apps/rag-orchestrator` · **HU:** HU-03 · **Prioridad:** Crítica — núcleo del producto y mayor riesgo técnico.

**Objetivo.** Implementar el endpoint interno de 4.2 que, dado un contexto clínico ya anonimizado y una pregunta, recupera evidencia del corpus vigente y devuelve un `EvidenceAnalysis` cuyas opciones descritas tienen **cada** cita correspondiente a un chunk realmente recuperado, o una respuesta vacía explícita si no hay evidencia (HU-03; KR3 de Sprint 1: 0 opciones sin evidencia). El contrato es el final desde este ticket (§3.3 #26): `synthesis` y `applicability` se devuelven vacíos hasta el Sprint 4 (HU-21, HU-22).

**Alcance — incluye:** router, servicio, adapters y repositorio del flujo `/rag/query`; validación del JWT de servicio; colección Milvus `corpus_chunks` y tablas del schema `corpus` (`CorpusDocument` con el **esquema final de metadatos estructurados**, `CorpusRelease`); script de carga manual del corpus semilla (~10 documentos de mama y próstata de **fuentes públicas abiertas**, 5.0), con metadatos de población, diseño y fecha cuando la fuente los publica.
**No incluye:** poblar `sparse_vector`, retrieval híbrido y aplicar el filtro por `sourcesSelected` (Sprint 3 — aunque la colección ya se crea preparada para ambos); síntesis, aplicabilidad, agente acotado y hasta 3 opciones ordenadas por aplicabilidad (Sprint 4 — en Sprint 1, máximo 1); `IngestionPipelineService` automatizado (Sprint 3); la suite de evaluación (OL-06); scoring de solidez clínica de la evidencia (ADR, 3.3 #7).

**Bloqueos (decisiones previas, no se asumen aquí):** el ADR de modelos locales al inicio del sprint (6.1, última fila; 1.4), que elige **primero el modelo de *embeddings***, porque cambiarlo después cambia la dimensión de `dense_vector` y obliga a reindexar todo el corpus. El LLM es local y queda detrás de `LLMAdapter`, así que cambiarlo es barato.

**Tareas técnicas (por capa, 2.3):**
1. `api/` — `RagQueryRouter`: `POST /rag/query` con `RagQueryInternalRequest`/`RagQueryInternalResponse` (Pydantic, `schemas/`) exactamente como en 4.2. Dependencia de FastAPI que valida el JWT de servicio con la **clave pública** de `clinical-api` y el algoritmo fijado (ES256/RS256 — 6.1 #7): firma, `exp`, `iss = clinical-api`, `aud = rag-orchestrator` → `401` si falla; ignora cualquier cookie (2.5). El `traceId` del body se agrega a cada log (2.7).
2. `infrastructure/milvus/` — `MilvusRepository` (SDK oficial `pymilvus`): creación de colecciones con el **esquema final** de 3.1 — incluidos `sparse_vector` y `source_type` aunque se usen desde el Sprint 3 (6.1 #5), para no recrear la colección ni reingestar; búsqueda dense top-k con filtro escalar obligatorio `is_current == true` (ADR #5 de 3.3); lectura de `CorpusDocument` (schema `corpus`) por `document_id` para completar la cita, ya que Milvus no hace joins.
3. `infrastructure/embeddings/` — `EmbeddingAdapter` e `infrastructure/llm/` — `LLMAdapter`: interfaz + implementación del proveedor elegido; timeouts y errores del proveedor se traducen a excepciones propias, nunca se propagan crudos al cliente.
4. `application/` — `RAGOrchestratorService`: embed (pregunta + resumen del contexto clínico) → retrieve → descartar chunks bajo el umbral de relevancia → si no queda ninguno, devolver `evidenceOptions: []` **sin invocar al LLM** → ensamblar contexto (los análisis previos, si llegan, delimitados y rotulados como no citables) → inferencia pidiendo salida JSON estructurada → validar.
5. `domain/` — reglas puras y testeables: umbral mínimo de relevancia *(propuesta, a calibrar con el corpus semilla)*; cálculo de `relevanceScore` (puntaje del *reranker* normalizado a [0,1], §3.3 #8) como **relevancia de la evidencia recuperada**, determinista a partir del *reranker* sobre los chunks citados (6.1 #4 — no mide solidez clínica; eso es el ADR 3.3 #7, y el cálculo queda aislado en `domain/` para poder reemplazarlo sin tocar el resto); validación de citas: todo `chunkId` citado por el LLM debe pertenecer al conjunto recuperado **en esta consulta** — si no, la cita se descarta, y una opción que se queda sin citas se descarta (un análisis previo nunca es citable, RN-24). `chunkTextSnapshot`, `title`, `sourceName` y `externalId` se copian del chunk/documento recuperado, **nunca** del texto generado por el LLM.
6. Prompt del LLM: instrucciones de sistema separadas del contenido; los chunks, la pregunta del doctor y la memoria de análisis van delimitados y se tratan como datos, no como instrucciones (mitigación de *prompt injection* desde el corpus o desde la consulta). El prompt pide redactar opciones **descritas en la evidencia**, nunca indicaciones para el paciente (RN-23).
7. Carga del corpus semilla (`scripts/` o comando del servicio) desde `data/raw`: normalización mínima, chunking, embedding dense e inserción con `is_current = true`, `status = embebido` y `source_type` copiado del documento en cada chunk. Solo documentos públicos cuya licencia permita su uso — nunca PHI en `data/` (2.3).
8. Tests (Pytest + FastAPI TestClient, 2.6), con `LLMAdapter`/`EmbeddingAdapter` falsos: (a) con evidencia; (b) sin evidencia → `evidenceOptions: []` y el LLM no se invoca; (c) el LLM cita un `chunkId` no recuperado → cita descartada; (d) JWT ausente, expirado, con `aud` incorrecto, firmado con un algoritmo distinto al fijado o con `alg: none` → `401`. Unitarios de `domain/` para umbral, cálculo de `relevanceScore` (mismo input → mismo score) y validación de citas.

**Criterios de aceptación:**
- Dado el corpus semilla cargado y una pregunta con evidencia relevante, cuando `clinical-api` invoca `POST /rag/query` con un JWT válido, entonces responde `200` con exactamente 1 elemento en `evidenceOptions` con ≥ 1 elemento en `citedSources`, y todo `chunkId` citado existe en `corpus_chunks` con `is_current = true`.
- Dada una pregunta sin evidencia sobre el umbral, responde `200` con `evidenceOptions: []` y no se registra ninguna llamada al LLM.
- La respuesta valida contra el esquema final `RagQueryInternalResponse` (incluye `synthesis`, `applicability`, `limitations`, `agentSteps`, `omittedClaims` y `meta.corpusCutoffDate`, aunque vengan vacíos).
- Un request con `catalogVersion` distinto del cargado responde `409 CATALOG_VERSION_MISMATCH`.
- Ninguna salida del set de evaluación contiene términos prescriptivos prohibidos.
- Un request sin JWT, con JWT expirado, o que envía la cookie `oncolens_session` en lugar del JWT, responde `401`.
- `rag-orchestrator` solo tiene las credenciales del rol `rag_corpus`, y con ellas cualquier `SELECT` sobre los schemas clínicos devuelve *permission denied* (regla 1 de `CLAUDE.md`).
- La latencia p95 sobre el corpus semilla queda registrada en el PR frente a la meta KR2 de Sprint 1 (≤ 15 s end-to-end en el S1; desde el 2026-11-07 el tope vigente es ≤ 20 s, PRD E-19).

**Alcance complementario:**
- **Modelos:** los fija el ADR de evaluación de modelos locales (1.4). El LLM corre nativo (Ollama o vLLM) y se consume vía `LLMAdapter` contra la API compatible con OpenAI. *Embeddings*, *reranker* y NLI corren en CPU dentro del contenedor.
- **Pipeline:** detección de idioma → *embedding* multilingüe de la pregunta y los términos clínicos verificados → búsqueda dense con filtros `is_current`, `cancer_type_tags` y `population` → *reranker* → umbral → generación en el idioma de la pregunta → validación de citas → **chequeo de soporte NLI**. Las opciones sin soporte van a `discardedOptions`.
- **Regla de proveedores:** si `dataClassification` es real, solo se usan modelos locales; si el local no está disponible, `503`. Hay un test que verifica que no hay llamada a la nube.
- **Semáforo de inferencia** (`429`), *deadline* (`X-Request-Deadline`) y bloque `meta` en la respuesta.
- **Catálogo** `CorpusDocument` en el schema `corpus` de PostgreSQL (rol `rag_corpus`, migraciones con Alembic), con licencia obligatoria y metadatos estructurados. Corpus semilla de **mama y próstata** solo con fuentes públicas abiertas; NCCN y ESMO no bloquean y se registran en `CorpusRelease.excluded_sources`.
- **Tests adicionales:** chequeo NLI (afirmación sin soporte → descartada); regla de proveedores; tipo de cáncer no habilitado.

**Riesgos:** confirmar con la versión de Milvus usada que una colección admite declarar `sparse_vector` y dejarlo sin poblar hasta el Sprint 3; si no lo admite, se puebla desde este ticket (la decisión de esquema final no cambia).

**Decisiones aplicadas** (detalle y alternativas descartadas en 6.1): #4 `relevanceScore` = relevancia de la recuperación, metadato secundario (🚧 ADR de scoring de evidencia clínica) · #5 `source_type` denormalizado y colección con esquema final · #12 contrato `EvidenceAnalysis` · #15 orden por aplicabilidad (activo desde el S4) · #17 fuentes abiertas · modelos definidos por el ADR de modelos locales, priorizando los *embeddings*.

---

#### OL-03 · [Backend · clinical-api] Evidence Gateway `POST /platform/evidence-analyses`: contexto clínico anonimizado, JWT de servicio y persistencia de `AIAnalysisRecord`

- **Tipo:** Backend (Node/Express) · **Sprint:** 1 · **Servicio:** `apps/clinical-api` (módulo único `evidence-analysis`) · **HU:** HU-03 · **Prioridad:** Crítica.

**Objetivo.** Implementar el endpoint público de 4.1 que convierte la pregunta del doctor en una llamada segura a `rag-orchestrator` y persiste el resultado antes de responder — el punto donde el ownership de datos y la regla *Doctor session ≠ Service credential* se hacen cumplir en código.

**Alcance — incluye:** `evidence-analysis.controller.ts` / `.service.ts` / `.repository.ts` / `.schema.ts`; `infrastructure/rag-orchestrator.client.ts`; emisión del JWT de servicio; generación de `traceId`; Base del análisis con los incisos del S1: (a) datos usados, (d) fuentes consultadas, (e) fuentes no incluidas, (f) fecha de corte y afirmaciones omitidas (PRD FR-27). El análisis aparece en el timeline como evento derivado (no se escribe un `ClinicalEvent`).
**No incluye:** validación de equipo tratante y del opt-out de `analisis_ia` (Sprint 5; el `403` de 4.1 todavía no se emite, lo que es aceptable porque solo hay datos sintéticos); faltantes y supuestos en la Base del análisis (Sprint 3, HU-18/HU-20); memoria de análisis, desactualizado y re-ejecución (Sprint 4, HU-24); aplicación real de `filtersApplied` (Sprint 3 — se valida y se persiste, pero aún no filtra); rate limiting (ADR pendiente, 2.5); streaming (descartado para tokens; el de progreso queda como ADR — 6.1 #8).

**Dependencias:** OL-01 (tablas), OL-02 (endpoint interno), autenticación + Guard de HU-01 (backlog — sin sesión válida el Guard responde `401` antes de llegar a este controller).

**Tareas técnicas:**
1. `evidence-analysis.schema.ts` (Zod): body de 4.1 — `patientId` uuid, `query` no vacío con longitud máxima *(propuesta, a calibrar)*, `sourcesSelected` requerido, `filtersApplied`, `questionTemplateId` y `continueWithWarning` opcionales → `422` si no valida.
2. `evidence-analysis.service.ts`:
   1. Genera el `traceId` y lo propaga como header `X-Trace-Id` y en el body interno (2.7).
   2. Resuelve el contexto desde PostgreSQL (vía repositorio): `Diagnosis` activo + biomarcadores recientes con su tendencia + `PriorTreatment` y eventos relevantes (`ClinicalEvent`) cuando existan; `clinicalNotes: []` por defecto — minimización, 2.5: "nunca la historia clínica completa por defecto". `404` si el paciente no existe.
   3. Construye `ClinicalContext` (4.2) con una **allowlist explícita** de campos. Nunca serializa `Patient` ni `PatientIdentity`: sin documento, nombre, `birth_year` ni `patientId`. Agrega `provenance` (confianza y revisión) a cada dato, convierte las fechas a relativas y excluye los datos `rechazado` o `reemplazado`. `pseudoPatientId` **aleatorio por consulta** generado con un generador criptográfico (6.1 #6) — nunca derivado del `patientId` ni del `mrn`, y no se guarda (la correlación paciente↔análisis ya vive en `AIAnalysisRecord.patient_id`).
   4. Llama a `rag-orchestrator` con el cliente tipado de `packages/api-contracts` (2.6) y un timeout *(propuesta: 30 s, a calibrar contra KR2)*.
   5. Valida la respuesta con Zod (defensa en el borde, 2.5), toma `topRelevanceScore` de Backend 2 (máximo de los chunks sobre el umbral, `null` si no hay), construye la Base del análisis y persiste `AIAnalysisRecord` (`analysis_type = analisis_evidencia`, `patient_id`, `requested_by` = usuario de la sesión, `trace_id`, `query_text`, `sources_selected`, `filters_applied`, `evidence_options`, `analysis_basis`, `context_fingerprint`, `corpus_release`, `catalog_version`) en una sola transacción.
   6. **Responde solo después de persistir**: si la escritura falla, responde `500` y registra el `traceId` — el doctor nunca ve un análisis que no quedó trazado (mitiga el riesgo de consistencia declarado en 2.1).
3. `infrastructure/`: firma del JWT de servicio con **clave privada asimétrica (ES256/RS256 — 6.1 #7)**, `iss = clinical-api`, `aud = rag-orchestrator` y `exp` corto *(propuesta: ≤ 60 s)*. La clave privada solo existe en `clinical-api` (variable de entorno o archivo montado, nunca en el repositorio); `rag-orchestrator` recibe únicamente la clave pública. La cookie de sesión **nunca** se reenvía a `rag-orchestrator`.
4. Mapeo de errores de `rag-orchestrator` hacia el cliente, sin exponer detalles internos: `401` interno → `502` (es un error de configuración entre servicios, no del doctor); timeout → `504`; `5xx` → `502`. Documentar `422`, `502` y `504` en el spec OpenAPI de 4.1.
5. Tests (Vitest + Supertest, 2.6) con `rag-orchestrator` simulado: persistencia correcta del `AIAnalysisRecord`; **test de no-fuga de PII** — el payload enviado no contiene el número de documento, el nombre, `birthYear` ni el `patientId` del paciente semilla, y dos consultas seguidas sobre el mismo paciente envían `pseudoPatientId` distintos; `evidenceOptions: []` → `200` con `topRelevanceScore: null` y Base del análisis presente; fallo de persistencia → `500` sin opciones en la respuesta; timeout → `504`.

**Criterios de aceptación:**
- Dado un doctor con sesión válida y el paciente semilla (a) de OL-01, cuando envía el ejemplo de petición de 4.1, entonces recibe `200` con un `EvidenceAnalysis` cuyo `id` existe en `clinical.ai_analysis_record` con el mismo `trace_id`, con `analysisBasis` poblado en los incisos del S1, y el análisis aparece como evento derivado en el timeline del paciente.
- El request capturado hacia `rag-orchestrator` coincide en forma con el ejemplo interno de 4.2: lleva `Authorization: Bearer <jwt>`, no lleva cookie, y no contiene ningún campo PII ni el `patientId`.
- Si `rag-orchestrator` no responde dentro del timeout, el doctor recibe `504` y no se persiste ningún registro.
- `rag-orchestrator` se invoca por el hostname interno de Docker Compose, nunca por un puerto publicado al host (2.4).

**Alcance complementario:**
- Ruta pública `/platform/evidence-analyses`, accedida vía el Route Handler de `web`.
- Enmascaramiento de PII en `query` antes de enviarla.
- `dataClassification` en el request interno.
- Tipo de cáncer no habilitado → `status: tipo_no_habilitado`, sin llamar a Backend 2.
- Límite de 6 consultas por minuto y 1 en curso por usuario y paciente (`429`).
- `Idempotency-Key` opcional.
- Persistencia de `discarded_options`, `clinical_context_snapshot`, modelos, `prompt_version` y `retrieval_params`, y mapeo de `503` y `429` desde Backend 2.
- **Test de no-fuga ampliado:** ni el documento ni el nombre, **ni siquiera si el doctor los escribe en la pregunta**, aparecen en el payload interno.

**Decisiones aplicadas** (detalle y alternativas descartadas en 6.1): #6 `pseudoPatientId` aleatorio por consulta · #7 JWT de servicio asimétrico con algoritmo fijado · #8 respuesta JSON completa, sin streaming de tokens · #12 contrato `EvidenceAnalysis` · #16 memoria de análisis (se implementa en el S4 sobre este gateway).

---

#### OL-04 · [Frontend · web] Panel de análisis de evidencia (Atomic Design) + Route Handler `app/api/evidence-analyses/route.ts`

- **Tipo:** Frontend (Next.js · React 19) · **Sprint:** 1 · **Servicio:** `apps/web` · **HU:** HU-03 · **Prioridad:** Alta — es lo que el doctor ve y usa desde el Sprint 1.

**Objetivo.** Entregar la versión mínima del "Panel de análisis de evidencia" de 1.3 (1 pregunta → 1 análisis, 5.0), conectada al backend real mediante un Route Handler, con todos los estados resueltos, incluido "sin evidencia", y con lenguaje no prescriptivo desde el primer sprint.

**Alcance — incluye:** página del panel, Route Handler, componentes organizados con Atomic Design, estados de carga / éxito / sin evidencia / error, bloque mínimo de Base del análisis.
**No incluye:** selectores de fuentes y filtros de paciente del mockup (Sprint 3 — mostrarlos antes de que el backend los aplique haría creer al doctor que filtran; mientras tanto se envía `sourcesSelected` con todas las fuentes en `true`); bloques de síntesis y aplicabilidad y varias opciones (Sprint 4, aunque el componente ya itera `evidenceOptions[]` y reserva los bloques); aviso de faltantes y plantillas (Sprint 3); historial, re-ejecución y comparación (Sprint 4); cualquier streaming (de tokens: descartado; de progreso: ADR tras medir KR2 — 6.1 #8).

**Dependencias:** OL-03; login y ficha del paciente (HU-01/HU-02, backlog) para llegar al panel con sesión y `patientId`.

**Tareas técnicas:**
1. **Route Handler** `app/api/evidence-analyses/route.ts` (2.1 — no Server Action): recibe el body del navegador, reenvía la cookie `oncolens_session` a `clinical-api` `POST /platform/evidence-analyses` usando la URL interna del servicio (variable de entorno solo de servidor, nunca expuesta al cliente) y devuelve status y body sin reinterpretarlos (JSON completo — nunca tokens del LLM sin validar, 6.1 #8). Nunca llama a `rag-orchestrator` (2.4).
2. **Componentes (Atomic Design, 1.3) sobre shadcn/ui (2.2):**

   | Nivel | Componentes |
   |---|---|
   | Átomos | `Button`, `Textarea`, `Badge`, `Skeleton` (shadcn/ui) |
   | Moléculas | `CitationChip` (`sourceName` + `externalId` + fecha/versión), `RelevanceMeta` (`relevanceScore` como metadato secundario, rotulado **"Relevancia de la evidencia"** — 6.1 #4 y #15), `ApplicabilityCount` (conteo por estado; reservado para el S4) |
   | Organismos | `PatientContextCard` (diagnóstico y biomarcadores de `PatientSummary`), `EvidenceQueryForm`, `EvidenceOptionCard` (opción, `rationale`, citas, avisos), `AnalysisBasisPanel` (Base del análisis), `AnalysisResult` (gestiona los estados) |
   | Template | `EvidencePanelTemplate` — layout de dos columnas del mockup (parámetros a la izquierda, resultado a la derecha) |
   | Página | `app/(dashboard)/patients/[patientId]/evidence/page.tsx` *(ruta propuesta — 2.3 solo fija `(dashboard)/`)* |

3. Tipos de request/response importados de `packages/api-contracts`, nunca redefinidos a mano en `web`.
4. Estados de `AnalysisResult`:
   - *Cargando:* skeleton + botón deshabilitado (evita doble envío y un `AIAnalysisRecord` duplicado).
   - *Éxito:* encabezado "Opciones descritas en la evidencia", el criterio de orden visible ("Ordenadas por coincidencia con la población estudiada, no por eficacia", RN-28) y una `EvidenceOptionCard` por cada elemento de `evidenceOptions`, más el `AnalysisBasisPanel`.
   - *Sin evidencia* (`evidenceOptions: []`): mensaje explícito "No se encontró evidencia suficiente en las fuentes consultadas", sin tarjeta vacía ni texto que parezca una opción (HU-03, escenario 2), y la Base del análisis con lo que se buscó.
   - *Error:* `401` → redirección a login; `422` → mensaje junto al campo; `502`/`504`/fallo de red → mensaje genérico con opción de reintentar, sin detalles internos.
5. Aviso fijo: *"Generado por IA; requiere validación clínica independiente por el oncólogo tratante."* Ningún texto de UI usa formulaciones prescriptivas (RN-23); el botón es **"Analizar evidencia"**.
6. Accesibilidad: `label` asociado al textarea, resultado dentro de una región `aria-live="polite"`, navegación completa por teclado.
7. Tests E2E (Playwright, 2.6) contra el stack de Compose con el seed: flujo feliz (login → paciente semilla (a) → pregunta → tarjeta con ≥ 1 cita) y flujo sin evidencia.

**Criterios de aceptación:**
- Dado un doctor autenticado en el panel del paciente semilla (a), cuando escribe la pregunta del ejemplo de 4.1 y presiona "Analizar evidencia", entonces ve, bajo "Opciones descritas en la evidencia", una `EvidenceOptionCard` con la opción, la relevancia de la evidencia como metadato secundario (nunca rotulada como "Evidencia" a secas) y al menos 1 `CitationChip` con `sourceName`/`externalId`, más la Base del análisis.
- Dada una pregunta sin evidencia en el corpus semilla, se muestra el mensaje de "sin evidencia", ninguna tarjeta de opción y la Base del análisis.
- En las herramientas de red del navegador solo aparecen requests a `web` (`/api/evidence-analyses`) — ninguno directo a `clinical-api` ni a `rag-orchestrator`.
- Ningún texto de la página contiene términos de la lista de formulaciones prescriptivas.
- Con la sesión expirada, la consulta redirige a login sin mostrar datos del paciente.

**Alcance complementario:**
- Organismo `DiscardedOptions`: sección colapsada "Descartadas por falta de soporte — solo para revisión".
- Avisos por tarjeta según `warnings` (datos sin verificar, en conflicto, faltantes, población no comparable).
- Citas con idioma y traducción automática opcional etiquetada.
- Etiqueta permanente "Uso académico/investigación".
- Estados `tipo_no_habilitado` y `429`.
- `sourcesSelected` con las fuentes `guias`, `ensayos` y `publicaciones`.

**Decisiones aplicadas** (detalle y alternativas descartadas en 6.1): #4 rótulo "Relevancia de la evidencia" · #12 contrato `EvidenceAnalysis` · #15 relevancia como metadato secundario · #8 JSON completo, nunca tokens del LLM sin validar; el estado *Cargando* cubre la espera (≤ 20 s p95; antes 15 s, PRD E-19) y, si la medición del KR2 lo justifica, el ADR de streaming de progreso lo reemplazará por pasos visibles (recuperando evidencia → generando → validando).

---

#### OL-05 · [Backend · clinical-api + rag-orchestrator] Carga de PDF clínico + extracción asíncrona (OCR) con confianza por campo, gate de PII, eventos, tratamientos previos, normalización y persistencia de los datos extraídos

- **Tipo:** Backend (ambos servicios — es un solo corte vertical, el Flujo 1 de 2.1) · **Sprint:** 2 · **HU:** HU-04, HU-05 (parte backend), HU-15 y HU-17 (parte de extracción) · **Prioridad:** Crítica para el OKR de Sprint 2.

**Objetivo.** Que el doctor suba el PDF que ya tiene y sus datos clínicos queden en PostgreSQL, trazados al documento de origen y sin captura manual — con un `ocrStatus` siempre consultable (KR3 de Sprint 2: 0 cargas silenciosas).

**Alcance — incluye:** `POST /platform/patients/{patientId}/documents` (4.1); worker asíncrono con `Document` como cola; consulta del estado de un documento y listado paginado de documentos (4.1, endpoints adicionales); `provenance` y `sourceDocumentId` en los biomarcadores de `PatientSummary`; `clinical-minio` (bucket `clinical-documents`); `POST /documents/extract` (4.2) con `TextExtractionService` y `ClinicalStructuringService`; mapeo y persistencia con `entry_method = ocr`; **v1.1 y v1.2:** extracción de `ClinicalEvent` (solo tipos sin tabla propia), `PriorTreatment` y `ClinicalAttribute`; Backend 2 **propone** los códigos CIE-10/LOINC/CUPS/ATC y `clinical-api` **decide** la normalización final (§3.3 #33); fusión de duplicados entre documentos (`ClinicalDataSource`).
**No incluye:** resolución de conflictos y de términos `no_mapeado` en UI (HU-17, Sprint 3); vista de caso en `web` (HU-15, ticket de frontend); corrección manual en UI (HU-09, Sprint 3); validación de equipo tratante (Sprint 5); UI de carga y de biomarcadores extraídos (ticket de frontend de HU-04/HU-05, backlog); reutilización de `TextExtractionService` desde la ingesta del corpus (Sprint 3; el servicio ya se diseña reutilizable, 2.2).

**Bloqueo:** la técnica ya está decidida: capa de texto + OCR local en las páginas escaneadas + estructuración con el LLM local (1.4). El motor concreto lo fija el ADR de modelos locales (1.4), que debe estar resuelto para cerrar el ticket. El trabajo puede arrancar antes detrás de las interfaces `OcrAdapter` y `LLMAdapter`: la elección del motor cambia los adapters, no la ubicación del componente.

**Tareas técnicas — `clinical-api`:**
1. Endpoint multipart: sesión validada por el Guard; `documentType` validado contra el enum; archivo validado como PDF por *magic bytes* (`%PDF`), no solo por extensión o `Content-Type` declarado; tamaño máximo *(propuesta: 20 MB, HU-04)* → `422` antes de tocar MinIO o `rag-orchestrator` (HU-04, escenario 2). `404` si el paciente no existe.
2. Checksum SHA-256: si el mismo archivo ya existe para el paciente, `409`. Subida del binario a `clinical-minio` (bucket `clinical-documents`), con una clave generada por el servidor y credenciales exclusivas de `clinical-api` (3.1).
3. Creación de `Document` con `ocr_status = pendiente` y respuesta `202` + `Document` (4.1).
4. **Worker de extracción con `Document` como cola** (6.1 #9): un proceso de sondeo dentro de `clinical-api` toma el siguiente documento `pendiente` con `SELECT … FOR UPDATE SKIP LOCKED` (vía `$queryRaw` de Prisma), lo marca `procesando` con `processing_started_at = now()` e incrementa `attempts` en la misma transacción — dos instancias del worker nunca toman el mismo documento. Al arrancar, los documentos en `procesando` con `processing_started_at` más viejo que un umbral *(propuesta, a calibrar)* vuelven a `pendiente` si `attempts` < máximo *(propuesta: 3)*, o pasan a `error` si lo alcanzaron.
5. Por cada documento tomado: se lee el binario de `clinical-minio` y se envía **en el cuerpo** de `POST /documents/extract` (`multipart/form-data`), con JWT de servicio, `traceId` y `dataClassification`. Se descarta la URL prefirmada, porque exigiría una ruta de red de Backend 2 hacia el almacén clínico.
6. Validación de `DocumentExtractResponse` con Zod. Si `piiScan.clean = false` en `sintetico` o `real_anonimizado` → `cuarentena_pii`, sin persistir datos. Si la identidad del documento no coincide con la del paciente → `requiere_revision_identidad`. Si no, persistencia **en una sola transacción**: `Exam` + `Biomarker[]`, `Diagnosis`, `ClinicalNote[]`, `ClinicalEvent[]` y `PriorTreatment[]` (con sus códigos y `mapping_status`), aplicando la reconciliación (§3.3 #25: duplicado → nueva fila en `ClinicalDataSource`; misma fecha y valor distinto → ambos en `requiere_revision` con `conflicts_with_id`), con `source_document_id`, `entry_method = ocr`, `extraction_score`, `extraction_confidence`, `review_status` (`auto_aceptado` solo con confianza alta, sin conflicto y sin significancia inferida por IA; si no, `requiere_revision`), `significance_source` y `source_span`; luego `ocr_status = completado` + `extracted_at`. Un `422` de extracción (documento ilegible) → `error` directo, sin reintento; un timeout o `5xx` → vuelve a `pendiente` hasta agotar `attempts`. En ningún caso se persiste un dato parcial (HU-05, escenario 2).
7. **Regla de diagnóstico extraído** (§3.2 → `Diagnosis`): igual al vigente (`cancer_type` + `staging_system` + `stage_value`) → no se inserta; fecha **anterior** al vigente → se guarda como histórico; fecha **posterior**, sin vigente o sin fecha confiable → `requiere_revision` con `conflicts_with_id`, para que el oncólogo lo confirme o lo descarte (HU-09, Sprint 3).
8. Idempotencia: reprocesar un documento nunca duplica datos — si ya existen registros con ese `source_document_id`, no se vuelven a insertar.
9. Endpoints de lectura (6.1 #11; se agregan al spec OpenAPI, ver 4.1 → endpoints adicionales): `GET /platform/patients/{patientId}/documents/{documentId}` (estado de un documento) y `GET /platform/patients/{patientId}/documents` (listado **paginado**, ordenado por `uploaded_at` descendente, con `ocrStatus`). `PatientSummary` expone `sourceDocumentId` en cada biomarcador (vía `Exam.source_document_id`).

**Tareas técnicas — `rag-orchestrator`:**
10. `DocumentExtractionRouter`: `POST /documents/extract` con los schemas de 4.2 y la misma validación de JWT de OL-02.
11. `TextExtractionService` + `ClinicalStructuringService`: reciben el PDF en el cuerpo del request; extraen la capa de texto (OCR solo en las páginas escaneadas); pasan el **gate de PII** según `dataClassification`; estructuran con el LLM local (JSON por esquema); calculan la confianza por campo (anclaje textual, dominio, consistencia) y **proponen** la normalización contra el catálogo del tipo de cáncer (término canónico + código CIE-10, LOINC, CUPS o ATC, o `no_mapeado`, nunca un código inventado); extraen los atributos del catálogo; extraen eventos con `date_precision` y tratamientos previos; devuelven `identityFound`, `sourceSpan` y `catalogVersion`. `422` si el documento es ilegible. El PDF no se guarda en disco y su contenido no se registra en *logs*.
12. `OcrAdapter`, `PiiAdapter` y `LLMAdapter` (interfaces) + implementación de los motores elegidos en el ADR de modelos locales (1.4).

**Tests:** Vitest + Supertest (`clinical-api`): archivo no-PDF renombrado a `.pdf` → `422`; transacción revertida si falla la inserción de un biomarcador; reproceso sin duplicados; dos workers concurrentes no toman el mismo documento; un documento "colgado" en `procesando` se recupera al reiniciar; paginación del listado de documentos. Pytest (`rag-orchestrator`): extracción con `OcrAdapter` y `LLMAdapter` falsos; documento ilegible → `422`. Exactitud por campo medida sobre el set de referencia: sintético en `data/evaluation` y real anonimizado **fuera del repo**. KR1 del Sprint 2: ≥ 95% en campos críticos y ≥ 90% en no críticos (*metas propuestas*), con el resultado en el PR. Tests adicionales: cuarentena por PII, identidad que no coincide, duplicado → `409`, las tres ramas de la regla de fechas; v1.1: mismo biomarcador en dos documentos → un dato con dos fuentes; misma fecha y valor distinto → conflicto; término desconocido → `no_mapeado`; evento sin fecha → `incierta`; exactitud de eventos y de mapeo sobre el set de referencia (≥ 95%, *propuesta*).

**Criterios de aceptación:**
- Dado un PDF sintético de examen de mama con HER2 y receptores hormonales, cuando el doctor lo sube, recibe `202` con `ocrStatus: pendiente`; al consultar el estado, este pasa a `completado`, y `GET /platform/patients/{patientId}` devuelve esos biomarcadores con su `clinicalSignificance` su `sourceDocumentId` apuntando al documento subido y su confianza y estado de revisión.
- Si `clinical-api` se reinicia mientras un documento está en `procesando`, al volver a arrancar el documento se reprocesa o termina en `error` — nunca queda indefinidamente en `procesando` (KR3 de Sprint 2).
- Dado un paciente con un diagnóstico activo, subir una historia clínica con un diagnóstico distinto no cambia el diagnóstico activo ni el contexto que recibe el RAG.
- Un `.docx` (o un archivo no-PDF con extensión `.pdf`) recibe `422` y no se crea `Document` ni objeto en MinIO.
- Si la extracción falla, `ocrStatus` queda en `error` y no aparece ningún biomarcador nuevo derivado de ese documento.
- Las credenciales de MinIO de `rag-orchestrator` no pueden listar ni leer `clinical-documents` (test explícito de acceso denegado).
- El tiempo de procesamiento p95 queda registrado en el PR frente a KR2 de Sprint 2 (≤ 60 s, *propuesta*).
- Dado el PDF sintético de próstata con un tratamiento previo (ADT) y una progresión, al completarse quedan un `PriorTreatment` con código ATC y un `ClinicalEvent` de tipo `progresion`, ambos con `source_span`.
- Subir dos documentos con el mismo PSA (fecha y valor) deja un solo `Biomarker` con dos filas en `ClinicalDataSource`.

**Decisiones aplicadas** (detalle y alternativas descartadas en 6.1): #9 `Document` como cola de extracción · #13 caso longitudinal · #14 normalización terminológica · #10 el diagnóstico extraído nunca reemplaza al activo automáticamente (⚠️ validar con un oncólogo) · #11 `sourceDocumentId` en `Biomarker` + listado paginado de documentos. El diagrama del Flujo 1 (2.1) ya refleja la ruta con `patientId`, el `202` y el worker asíncrono.

---

#### OL-06 · [Backend / datos] Baseline de evaluación de calidad de la IA + suite de regresión

- **Tipo:** Backend (Python) y datos · **Sprint:** 1 (baseline) y continuo · **HU:** HU-03 (y HU-04/HU-05 para OCR) · **Prioridad:** Crítica: es el mecanismo de aceptación del producto.

**Objetivo.** Medir si las respuestas están **respaldadas por la evidencia**, si la extracción y el caso reconstruido son **exactos** y si el producto **aporta valor clínico** (métricas VM, PRD §2.2), con una suite reproducible que proteja los cambios de modelo, prompt, umbral, catálogo y corpus.

**Alcance — incluye:**
- **Datasets** (`data/evaluation/`, solo sintéticos en el repo): preguntas en español e inglés por tipo de cáncer (mama y próstata), con los documentos esperados y los puntos clave de la respuesta; preguntas sin evidencia; documentos OCR de referencia; PII sembrada. **v1.1:** casos con eventos y tratamientos previos conocidos; duplicados y conflictos sembrados; términos para mapear; faltantes sembrados; discrepancias sembradas; fuentes con aplicabilidad conocida; lista de términos prescriptivos prohibidos.
- **Baseline manual de valor:** protocolo de VM-1 y VM-2 (PRD TBD-11) con casos sintéticos estandarizados (*propuesta: ≥ 6, 3 de mama y 3 de próstata*), medido con los oncólogos asesores antes de cerrar el S1.
- **Datos reales anonimizados:** fuera del repo, en un volumen local cifrado, desde el Sprint 1–2.
- **Métricas:** recall@10, MRR, recall de español a inglés, fidelidad, precisión de citas, exactitud de "sin evidencia", exactitud de OCR por campo, calibración de `auto_aceptado`, sensibilidad de PII y p95. **v1.1:** exactitud de eventos, exactitud de mapeo terminológico, duplicados fusionados y conflictos detectados, sensibilidad y especificidad de faltantes, discrepancias reportadas, concordancia de aplicabilidad (cuando hay revisión del oncólogo) y salidas prescriptivas. **v1.2:** criterios resueltos por la búsqueda complementaria (G-16), latencia con el agente y exactitud de los metadatos del corpus sobre la muestra revisada.
- Un comando `evaluate` que guarda los resultados versionados con su configuración (métricas agregadas en el repo; nunca datos reales).

**No incluye:** *fine-tuning* ni el ADR de scoring de evidencia clínica.

**Tareas técnicas:**
1. Esquemas de los datasets y generador de datos sintéticos.
2. *Runner* de evaluación que invoca `RAGOrchestratorService` y los servicios de extracción en proceso, con los adapters reales configurados.
3. Métricas de recuperación y generación. Para la fidelidad, un LLM juez local fuera de línea más NLI. El framework (p. ej., `ragas`) se decide en el ADR de evaluación.
4. Reporte que marca qué métricas se basan en datos revisados por el oncólogo.
5. Integración con la Definition of Done: los PRs que cambian un modelo, un prompt, un umbral o el corpus adjuntan el reporte.

**Criterios de aceptación:**
- El baseline del Sprint 1 queda registrado para mama y próstata, en español e inglés, junto con el baseline manual de VM-1 y VM-2.
- El oncólogo revisa una muestra del dataset (15–20 preguntas) y el diccionario de significancia de biomarcadores.
- Ejecutar `evaluate` dos veces con la misma configuración produce las mismas métricas deterministas.
- Ningún archivo de datos reales queda versionado (chequeo de CI).

**Decisiones aplicadas:** evaluación como entregable desde el Sprint 1, validación clínica parcial, chequeo de soporte estricto, "entrenamiento" = calibrar y evaluar, y calibración con datos reales anonimizados fuera del repo.

---

## 7. Pull Requests

> Documenta 3 de las Pull Requests realizadas durante la ejecución del proyecto

**Pull Request 1**

**Pull Request 2**

**Pull Request 3**

