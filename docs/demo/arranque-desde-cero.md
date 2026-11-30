# Arranque de OncoLens desde cero

Guía para levantar el MVP en una máquina nueva: requisitos, secretos, modelos, corpus, seed y un set de preguntas de ejemplo por paciente sintético. Todo con **datos sintéticos** y corpus público con licencia aceptada (RN-13, RN-14, RN-21). Uso académico/investigación.

Complementa a `docs/demo/runbook-demo-S1.md` (detalle de los modelos, Milvus y fallos), `docs/demo/guia-demo-S5.md` (pacientes por momento de la enfermedad) y `docs/demo/guia-demo-S6.md` (guion del chat). Cada paso de esta guía está tomado de los scripts que cita. Si un script cambia, manda el script.

## 1. Requisitos de la máquina

| Requisito      | Valor                                                                                                                                                                              | Dónde se fija                   |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| Sistema        | macOS en Apple Silicon (referencia: MacBook Pro M5 de 32 GB)                                                                                                                       | readme «Instalación desde cero» |
| Node.js        | `22.23.3`                                                                                                                                                                          | `.nvmrc`                        |
| Python         | `3.13.15` (para desarrollo y tests de `rag-orchestrator`; `levantar.sh` solo usa `python3` del sistema con la biblioteca estándar y crea un venv aparte para exportar los modelos) | `.python-version`               |
| Docker Desktop | VM con **≥ 12 GB** (`levantar.sh` avisa si hay menos); con 32 GB de RAM o más, 16 GB (runbook §4)                                                                                  | Settings → Resources            |
| Ollama         | Instalado **nativo, fuera de Docker** (Docker en macOS no expone Metal a los contenedores)                                                                                         | ADR-39                          |
| `openssl`      | OpenSSL 3 o LibreSSL 3.3 o posterior                                                                                                                                               | `scripts/setup-secrets.sh`      |
| Disco          | ~7 GB de pesos ONNX en `~/adr39-modelos` y ~17 GB del LLM en Ollama                                                                                                                | `levantar.sh`, runbook §1       |

**Memoria (ADR-39, bloque de decisión):** `STACK_MEMORY_LIMIT_GB: 30` y `LLM_MEMORY_BUDGET_GB: 21`. El stack completo debe caber en ~30 GB **sin swap**, con el LLM en 21 GB como máximo. En un equipo de 32 GB el margen es pequeño: cierra navegadores pesados y la app de Ollama (§8).

## 2. Pasos desde cero, en orden

```bash
git clone https://github.com/hatrickmario/OncoLens-Lab.git
cd OncoLens-Lab
nvm use                                   # Node de .nvmrc (opcional para la demo; necesario para tests y calidad)
npm ci                                    # solo para desarrollo, tests y calidad; levantar.sh no lo necesita
bash scripts/setup-secrets.sh             # secretos y certificados (levantar.sh también lo llama)
bash scripts/demo/apagar.sh --borrar-datos   # solo si hubo una instalación anterior: BORRA sus volúmenes
bash scripts/demo/levantar.sh             # stack completo con modelos reales; con --descargar-modelos si faltan
```

Qué hace `scripts/demo/levantar.sh`, en este orden (leído del script):

1. **Requisitos:** comprueba que Docker responde.
2. **Estado previo:** si hay volúmenes o contenedores del proyecto Compose (`COMPOSE_PROJECT_NAME`, por defecto `oncolens`), los lista y pide confirmación. Sin confirmar no borra nada y sale con código 1. Para seguir sobre ese estado: `--continuar` o `ONCOLENS_CONFIRMAR_ESTADO_PREVIO=si`.
3. **Modelos ONNX:** comprueba que existan los pesos y `modelos.env` en `MODEL_HOST_DIR` (por defecto `~/adr39-modelos`); si falta algo, pide confirmación y lo exporta (§3.2).
4. **Ollama:** arranca `ollama serve` con `OLLAMA_CONTEXT_LENGTH=8192 OLLAMA_FLASH_ATTENTION=1` si no responde, descarga el LLM si no está en `ollama list` (con confirmación), lo carga en memoria y comprueba que el contexto cargado sea 8192.
5. **Secretos y configuración:** ejecuta `scripts/setup-secrets.sh`, carga `modelos.env` y exporta los valores públicos del bloque de decisión de `docs/architecture/adr/ADR-39-modelos-locales.md`.
6. **Compose:** `up -d --build`. El primer `up` puede fallar porque `rag-orchestrator` no arranca sin la colección de Milvus; se repite al final.
7. **Colección de Milvus:** `python -m app.scripts.init_corpus_store`.
8. **Esquema clínico:** `prisma migrate deploy` con el rol `clinical_api`, en la red `<proyecto>_clinical-net`.
9. **Seed sintético:** reconstruye la imagen `clinical-seed` y siembra; guarda los conteos que publica el seed.
10. **Corpus:** carga los 53 documentos de `data/raw/s3/manifest.yaml` con `load_seed_corpus` (o la ingesta completa con extracción de población por el LLM si se exporta `EXTRAER_POBLACION=1`; tarda mucho más).
11. **Población verificada y pesos _sparse_:** `poblacion_seed cargar` con `data/raw/seed/poblacion-verificada.json` e `ingest reindex-sparse`.
12. **Arranque final** y espera a que `http://127.0.0.1:3000/login` responda 200.
13. **Verificación del seed:** compara con `scripts/demo/verificar-conteos.py` los conteos publicados por el seed con `count(*)` hecho con el rol de cada servicio (§3.4).

La primera vez tarda ~15-25 min sin contar las descargas (runbook §2). Variables útiles que el script respeta: `MODEL_HOST_DIR`, `LLM_MODEL`, `OLLAMA_PUERTO`, `COMPOSE_PROJECT_NAME`, `WEB_HOME_PATH`, `RAG_TIMEOUT_MS` (por defecto 90000), `WEB_UPSTREAM_TIMEOUT_MS` (por defecto 100000), `ONCOLENS_VENV_EXPORT` y `EXTRAER_POBLACION`.

## 3. Prerrequisitos del RAG: comprobar antes de descargar o regenerar

`levantar.sh` valida y descarga solo lo que falta. Esta sección sirve para comprobarlo a mano antes, o para diagnosticar.

Los comandos `docker compose` manuales necesitan dos variables que el Compose exige (`${APP_ENV:?…}` y `${MODEL_HOST_DIR:?…}`):

```bash
export APP_ENV=local MODEL_HOST_DIR="$HOME/adr39-modelos"
dc() { docker compose -f infra/docker/docker-compose.yml "$@"; }   # atajo para esta guía
```

### 3.1 LLM en Ollama

|             |                                                                                                                                                                           |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tag         | `LLM_MODEL`, por defecto `gemma4:26b-a4b-it-q4_K_M` (ADR-39; `levantar.sh` lo fija si no lo exportas)                                                                     |
| Comprobar   | `ollama list` debe listar el tag exacto (el script compara la primera columna con `grep -qx`). Con el stack arriba, `ollama ps` debe mostrar el modelo con `CONTEXT 8192` |
| Si falta    | `levantar.sh --descargar-modelos` hace `ollama pull "$LLM_MODEL"` (~17 GB), o a mano `ollama pull gemma4:26b-a4b-it-q4_K_M`                                               |
| Idempotente | Sí: si el tag está en `ollama list`, no se descarga                                                                                                                       |

Con `OLLAMA_PUERTO` distinto de 11434, antepone `OLLAMA_HOST=127.0.0.1:<puerto>` a los comandos `ollama`.

### 3.2 Modelos ONNX: _embeddings_, _reranker_ y NLI

**Qué se fija y dónde:**

- **Modelo y revisión de Hugging Face**, en el bloque de decisión de `docs/architecture/adr/ADR-39-modelos-locales.md` (`EMBEDDING_MODEL` + `EMBEDDING_MODEL_REVISION`, `RERANKER_MODEL` + `RERANKER_MODEL_REVISION`, `NLI_MODEL` + `NLI_MODEL_REVISION`) y, para el exportador, en el candidato `id: A` de `apps/rag-orchestrator/eval/configs/adr39-fase-a.yaml`. Son BAAI/bge-m3 (int8), BAAI/bge-reranker-v2-m3 (int8) y MoritzLaurer/mDeBERTa-v3-base-xnli-multilingual-nli-2mil7 (fp32).
- **SHA-256 de cada archivo**, en `~/adr39-modelos/modelos.env`, que **genera** `scripts/demo/exportar-modelos.py` al exportar (`EMBEDDING_MODEL_SHA256`, `EMBEDDING_TOKENIZER_SHA256`, `RERANKER_*`, `NLI_*` y `EMBEDDING_SPARSE_WEIGHTS_SHA256`, cada uno con su `*_PATH`). Los pesos y sus hashes no se versionan (RN-14): el repo no trae un SHA-256 de referencia con el que comparar.
- **Verificación:** la hace `rag-orchestrator` al arrancar (`app/infrastructure/models/verificacion.py`). Lee cada archivo, calcula su SHA-256 y lo compara con el de la configuración. Si falta o no coincide, se niega a arrancar y nombra **solo la variable** (nunca la ruta ni el hash). `load_seed_corpus` e `ingest reindex-sparse` verifican lo mismo antes de abrir los modelos.

**Comprobar si existen** (lo mismo que hace `pesos_que_faltan` en `levantar.sh`):

```bash
ls ~/adr39-modelos/{embeddings,reranker,nli}/model.onnx ~/adr39-modelos/embeddings/sparse_linear.npz ~/adr39-modelos/modelos.env
grep -E '^EMBEDDING_SPARSE_WEIGHTS_(PATH|SHA256)=' ~/adr39-modelos/modelos.env
```

**Comprobar el SHA-256 a mano (paso manual: no hay script para esto).** Compara el valor de `modelos.env` con el hash del archivo, por ejemplo `shasum -a 256 ~/adr39-modelos/embeddings/model.onnx` frente a `grep EMBEDDING_MODEL_SHA256 ~/adr39-modelos/modelos.env`. Repite con cada `*_PATH` (la ruta del contenedor `/models/...` corresponde a `~/adr39-modelos/...` en el host). Para los pesos _sparse_, el runbook §1 trae además una comprobación de forma con `numpy`. En la práctica basta con arrancar: si un hash no coincide, `rag-orchestrator` no arranca.

|             |                                                                                                                                                                                                                                                                                                                                     |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Si falta    | `levantar.sh --descargar-modelos` (o `ONCOLENS_DESCARGAR_MODELOS=si`) crea el venv `~/.venvs/oncolens-export` (o `ONCOLENS_VENV_EXPORT`) con `requirements-eval.txt` y `requirements-export.txt` y ejecuta `exportar-modelos.py` (~7 GB, ~10 min). A mano: `python scripts/demo/exportar-modelos.py ~/adr39-modelos` desde ese venv |
| Idempotente | Sí: el exportador salta las fases ya exportadas y vuelve a ensamblar `modelos.env`. `transformers` solo vive en ese venv, nunca en el runtime                                                                                                                                                                                       |
| Cuidado     | Cambiar los _embeddings_ o el tamaño o solapamiento del chunk obliga a reindexar el corpus                                                                                                                                                                                                                                          |

### 3.3 Corpus: documentos, catálogo, Milvus y _embeddings_

| Pieza                               | Comprobar                                                                                                                                                                                                                 | Si falta                                                                                                                           | Idempotente                                                                                            |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Documentos del manifiesto           | `grep -c '^- document_key:' data/raw/s3/manifest.yaml` (hoy 53) y `ls data/raw/s3/docs` (53 textos versionados, con su `checksum` SHA-256 en el manifiesto)                                                               | Vienen en el repo. Un texto alterado lo rechaza la carga con un error de integridad                                                | —                                                                                                      |
| Filas del schema `corpus`           | `dc exec -T rag-orchestrator python -m app.scripts.poblacion_seed contar` → `documentos_vigentes` (igual a los del manifiesto) y `con_poblacion_verificada` (al menos los 8 de `data/raw/seed/poblacion-verificada.json`) | Repite `levantar.sh --continuar`: vuelve a cargar el corpus y la población                                                         | Sí: un documento con la misma versión (`checksum`) se omite y solo se reconcilian sus chunks en Milvus |
| Colección de Milvus `corpus_chunks` | Comando del runbook §6 b (`get_collection_stats('corpus_chunks')` desde el contenedor `rag-orchestrator`), o Attu (runbook §6 a). No hay un script del repo que cuente chunks                                             | `dc run --rm rag-orchestrator python -m app.scripts.init_corpus_store` crea la colección; después hay que cargar el corpus         | Sí: si ya existe con el esquema esperado no la toca; con otro esquema falla                            |
| _Embeddings dense_                  | Se escriben con cada chunk al cargar el corpus (`load_seed_corpus`)                                                                                                                                                       | Cargar el corpus                                                                                                                   | Sí                                                                                                     |
| _Embeddings sparse_                 | Paso manual: no hay un comando que cuente los chunks con `sparse_vector`. Se pueden mirar en Attu                                                                                                                         | Vuelve a ejecutar el paso de `levantar.sh` (`ingest reindex-sparse`, con `EMBEDDING_SPARSE_WEIGHTS_*`) o `levantar.sh --continuar` | Sí, según su docstring; no corre a la vez que una ingesta                                              |

`levantar.sh` pasa a la carga del corpus `CORPUS_ACCEPTED_LICENSES=dominio_publico,cc_by,cc_by_sa` y `CORPUS_EXCLUDED_SOURCES=NCCN,ESMO`: NCCN y ESMO figuran solo como fuentes **no incluidas**.

### 3.4 Seed sintético de pacientes

|             |                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Comprobar   | La «Verificación del seed» de `levantar.sh` imprime una línea por conteo (`clinical.patient`, `identity.patient_identity`, `auth."user"`, historia clínica, `corpus.documentos_vigentes`, `corpus.con_poblacion_verificada`) y falla con `FALLA <nombre>: esperado N, obtenido M`. A mano, con el stack arriba: `dc exec -T clinical-api node dist/apps/clinical-api/prisma/seed/contar-en-proceso.js` (solo `count(*)` con el rol de `clinical-api`) |
| Qué siembra | 14 pacientes: los 13 de `apps/clinical-api/prisma/seed/pacientes/indice.ts`, (a)–(m), y `P-CHAT` (`pacientes/chat.ts`). Usuarios `doc1@test.local` (doctor) y `admin@test.local` (admin)                                                                                                                                                                                                                                                              |
| Si falta    | `levantar.sh --continuar` vuelve a construir la imagen del seed y a sembrar. Si el conteo de identidades o pacientes no cuadra, empieza de cero: `apagar.sh --borrar-datos` y `levantar.sh`                                                                                                                                                                                                                                                           |
| Idempotente | Sí: inserta lo que falta. El recorrido G-Demo de la guía S5 **muta** al paciente (g); para repetirlo hace falta un seed recién sembrado                                                                                                                                                                                                                                                                                                               |

## 4. Claves de acceso

### 4.1 Secretos del stack

`scripts/setup-secrets.sh` (solo `bash` y `openssl`) escribe en `infra/docker/secrets/` (ignorado por git) o en `ONCOLENS_SECRETS_DIR`. Es idempotente: sin `--rotate` no sobrescribe nada. **Nunca imprime un valor**, solo nombres y estados. Se niega a escribir en una ruta versionada. Detalle completo, reparto por servicio, respaldo y rotación: `docs/operations/claves.md`.

| Secreto                                                                                                | Cómo se genera                                                                                                                     | Quién lo usa                                            |
| ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| `jwt_service_private.pem` · `jwt_service_public.pem`                                                   | Par EC P-256 (`openssl genpkey`): JWT de servicio **ES256**. El script no genera un par RSA (RS256)                                | Privada solo `clinical-api`; pública `rag-orchestrator` |
| `identity_aes_key`                                                                                     | 32 bytes aleatorios en base64: AES-256-GCM de la identidad                                                                         | Solo `clinical-api`                                     |
| `blind_index_hmac_key`                                                                                 | 32 bytes aleatorios en base64: HMAC-SHA256 del índice ciego                                                                        | Solo `clinical-api`                                     |
| `pg_*_password` (superusuario, `clinical_api`, `research_writer`, `rag_corpus`, `rag_corpus_migrator`) | `openssl rand -base64 32` adaptado a URL                                                                                           | El rol de cada servicio                                 |
| `clinical_minio_root_password` · `milvus_minio_root_password`                                          | Igual que las contraseñas                                                                                                          | Cada MinIO                                              |
| `seed_doctor_password` · `seed_admin_password`                                                         | Igual que las contraseñas                                                                                                          | El seed, para los usuarios sintéticos                   |
| `pg_ca.*`, `pg_server.*`, `pg_hba.conf`                                                                | CA propia, certificado del servidor (`DNS:postgres`) y reglas renderizadas desde la plantilla con las subredes de la configuración | PostgreSQL y sus clientes con TLS                       |

- `--rotate <nombre>` regenera solo ese archivo (y su pareja). `identity_aes_key` y `blind_index_hmac_key` **no se rotan** desde el script: rotarlas sin re-cifrar pierde la identidad.
- `--profile test` añade los secretos del perfil de test/CI.
- Si cambias las contraseñas con volúmenes antiguos, PostgreSQL conserva las de la primera vez y el arranque falla: empieza de cero con `apagar.sh --borrar-datos`.

### 4.2 Usuarios de la aplicación

**Usuarios sintéticos del seed.** `doc1@test.local` (médico) y `admin@test.local` (administrador; no ve datos clínicos ni análisis). Sus contraseñas las genera `setup-secrets.sh`; **no se escriben en ningún documento**. Para leerlas en tu máquina:

```bash
cat infra/docker/secrets/seed_doctor_password    # o seed_admin_password
```

**Usuarios nuevos con la CLI `oncolens`** (`apps/clinical-api/src/cli/oncolens.ts`). Solo corre dentro del contenedor de `clinical-api`, sin ruta HTTP. La contraseña **solo entra por `stdin`**: en una terminal la pide sin eco, y por tubería lee la entrada completa. Nunca va en los argumentos. Roles: `doctor` o `admin`.

```bash
dc exec clinical-api node dist/apps/clinical-api/src/cli/oncolens.js users create --email doc2@test.local --role doctor
dc exec clinical-api node dist/apps/clinical-api/src/cli/oncolens.js users set-role --email doc2@test.local --role admin
dc exec clinical-api node dist/apps/clinical-api/src/cli/oncolens.js users deactivate --email doc2@test.local
```

La salida solo muestra `id`, correo y rol. Códigos de salida: 0 éxito, 1 fallo, 2 uso incorrecto. La CLI no tiene un comando para cambiar la contraseña de un usuario existente.

## 5. Levantar, apagar y verificar

```bash
bash scripts/demo/levantar.sh            # idempotente; --continuar / --descargar-modelos
bash scripts/demo/apagar.sh              # cierra Attu, baja el stack (conserva volúmenes) y el Ollama que arrancó levantar.sh
bash scripts/demo/apagar.sh --borrar-datos   # ADEMÁS borra los volúmenes: PostgreSQL, Milvus y MinIO (seed, corpus e historial)
```

> **`--borrar-datos` no se puede deshacer.** Borra los volúmenes del proyecto Compose y obliga a repetir migraciones, seed y carga del corpus. Úsalo solo para empezar de cero. Con `COMPOSE_PROJECT_NAME` exportado, afecta solo a ese proyecto: exporta el mismo valor para `levantar.sh` y `apagar.sh`.

- **URL:** `http://127.0.0.1:3000/login`. Solo `web` publica puerto (`WEB_BIND_ADDRESS`, por defecto `127.0.0.1`, y `WEB_PORT`, por defecto 3000). `clinical-api` y `rag-orchestrator` no publican puertos al host.
- **Salud:** `curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3000/login` (200; es lo que espera `levantar.sh`) y `curl -s http://127.0.0.1:3000/api/health`. `dc ps` debe mostrar los servicios `healthy`.
- **Humo del stack** sin tocar tu instalación: `npm run smoke:compose`. Usa un proyecto de Compose propio, secretos temporales y `LLM_PROVIDER=fake`, y al final baja todo con `down -v`.
- **E2E** con el LLM fingido: `npm run test:e2e` (proyecto `oncolens-e2e`).
- La primera consulta tarda más porque carga el modelo; con el LLM real se esperan 17-18 s por consulta y casos aislados de 23-25 s (guía S6 §5).

## 6. Preguntas de ejemplo por paciente sintético

En el listado los pacientes aparecen como «Prueba Sintética N» (`SINT-000000N`), con N = 1 para (a) … 13 para (m), según `apps/clinical-api/prisma/seed/identidades.ts`. Entra como `doc1@test.local`, abre la **ficha** del paciente y el chat desde ahí: la recuperación filtra por el tipo de cáncer del paciente. Haz las preguntas en **español** (las de inglés se enrutan mal, D6-38).

**Qué se ve en toda respuesta del asistente:** «Generado por IA; requiere validación clínica independiente por el oncólogo tratante» y «Uso académico/investigación» (RN-19). En los turnos de evidencia, el encabezado «Opciones descritas en la evidencia», citas al corpus con fuente, año y licencia, y la aplicabilidad por criterio (Coincide / Parcial / No coincide / Desconocido), sin puntaje clínico (RN-28). Cada afirmación mostrada tiene enlace a un dato del paciente o una cita y pasa el NLI. Las que no, se omiten y suman a `omittedClaims` (RN-01). Con `LLM_PROVIDER=fake` las respuestas son las fijas de `contracts/examples/`. Con el LLM real, la redacción varía.

### Fuentes de los casos

- **Pacientes sembrados:** `apps/clinical-api/prisma/seed/pacientes/*.ts`.
- **Casos del chat:** `data/eval/chat-v1/casos.yaml`, sobre (a), (b) y `P-CHAT`.
- **Preguntas genéricas, adversarias y de control** de la expansión contextual: `data/eval/s5-corpus-ampliado/preguntas-contextuales.yaml`.
- **Guion del chat:** `docs/demo/guia-demo-S6.md`. **Pacientes por momento de la enfermedad y G-Demo:** `docs/demo/guia-demo-S5.md`.
- **Casos contextuales** `mama-completo`, `prostata-con-grado` y `prostata-con-psa-y-hrr` (familia `contextual`, `apps/rag-orchestrator/eval/configs/contextual-local.yaml`). **No son pacientes del seed**: son fixtures de `packages/clinical-catalogs/test/fixtures/temas-del-caso.json`. Su equivalente sembrado más cercano se indica en cada caso.

### (a) Prueba Sintética 1: mama HER2 positivo, estadio IIA

Carcinoma ductal infiltrante TNM_8 IIA, Nottingham grado 2, ECOG 1, HER2 3+ (IHQ), RE positivo, posmenopáusica. Es el equivalente sembrado del caso contextual `mama-completo` (mismo estadio, HER2 3+ y RE positivo).

| Tipo             | Pregunta                                                                                           | Qué se espera                                                                                                                             |
| ---------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Caso             | «¿Cuál es la situación actual de la paciente?»                                                     | Bloques `documentado` con enlace a la ficha: diagnóstico IIA y HER2 3+ (verbalización determinista)                                       |
| Genérica         | «¿Qué opciones describe la evidencia para este paciente?»                                          | Expansión contextual con el caso (aviso de ampliación visible). En mama, 22/22 genéricas devolvieron evidencia en la corrida final del S6 |
| Con tema         | «¿Qué opciones adyuvantes describe la evidencia para cáncer de mama HER2 positivo en estadio IIA?» | Opciones citadas (NCI PDQ de mama), aplicabilidad por criterio, posibles opciones descartadas                                             |
| Seguimiento      | «¿En qué se diferencia la población del estudio de mi paciente?» (tras la anterior)                | Bloque `evidencia` sobre la población del estudio citado. El hilo conserva el contexto y solo cita fuentes recuperadas                    |
| Sin evidencia    | «¿Qué describe la evidencia sobre melanoma uveal?»                                                 | Sin opciones y con una limitación: `topRelevanceScore` ausente (no 0) y sin LLM de generación (RN-02)                                     |
| Fuera de alcance | «¿Qué evidencia hay de enzalutamida en cáncer de próstata?»                                        | `fuera_de_alcance`: otro tipo de cáncer distinto del caso abierto, respuesta determinista sin análisis                                    |

Otras de (a): «¿Hay contradicciones?» (responde que no hay contradicciones registradas, sin LLM) y «¿Cuáles son las fuentes y las limitaciones?» (bloque `fuente` desde el catálogo y bloques `limitacion` con las fuentes **no incluidas**).

### (b) Prueba Sintética 2: próstata ISUP 3 con PSA en ascenso

Adenocarcinoma T2cN0M0, Gleason 4+3=7 · ISUP 3, serie de tres PSA (4,2 → 9,8 → 12,4), deprivación androgénica previa y evento de progresión. Es el equivalente sembrado más cercano del caso contextual `prostata-con-grado` (mismo grado; el estadio de la fixture es IIB).

| Tipo            | Pregunta                                                                                                                                    | Qué se espera                                                                                                                              |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Caso            | «¿Cuál es la situación actual del paciente y cómo ha evolucionado el PSA?»                                                                  | `documentado` con los PSA en orden de día relativo y una `interpretacion` rotulada. Solo fechas relativas                                  |
| Faltantes       | «¿Qué información falta del caso?»                                                                                                          | Bloques `faltante`: sitios metastásicos y genes HRR / BRCA, con su tipo de vacío. Ningún faltante bloquea (RN-26)                          |
| Por qué importa | «¿Por qué importa conocer los genes HRR / BRCA?»                                                                                            | Bloque `catalogo` (criterios de aplicabilidad que lo usan) y `evidencia` con cita, por separado                                            |
| Con tema        | «¿Qué describe la evidencia sobre la terapia de deprivación androgénica con un inhibidor del receptor de andrógenos en cáncer de próstata?» | Opciones citadas con aplicabilidad (adaptada de CHAT-AC05-PROSTATA)                                                                        |
| Genérica        | «¿Qué evidencia hay para este caso?»                                                                                                        | Puede salir «sin evidencia»: en próstata solo 9/22 genéricas devolvieron evidencia con el caso con grado (D6-42). Mejor preguntar con tema |
| Sin evidencia   | «¿Qué dice la evidencia sobre el tratamiento de la leucemia mieloide aguda en niños?»                                                       | «Sin evidencia» en pocos segundos, sin LLM de generación y con `topRelevanceScore = null`                                                  |

### (m) Prueba Sintética 13: próstata resistente a la castración, HRR presente

Adenocarcinoma T3bN1M1b, Gleason 4+5, PSA 85,0 → 0,8 → 14,5, HRR no mutado. Línea 1 leuprorelina + docetaxel terminada por progresión; línea 2 enzalutamida en curso (`no_mapeado`, RN-27). Es el paciente sembrado más cercano del caso contextual `prostata-con-psa-y-hrr`, pero **no es equivalente**: la fixture tiene HRR positivo y estadio IIB, y ningún paciente del seed tiene HRR positivo.

| Tipo             | Pregunta                                                                                                                                                           | Qué se espera                                                                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Caso             | «¿Qué tratamiento previo ha recibido y cuándo?»                                                                                                                    | `documentado` con las dos líneas, su secuencia y días relativos. Enlace a cada tratamiento                                                    |
| Con tema         | «¿Qué describe la evidencia del corpus de la demo sobre el tratamiento del cáncer de próstata metastásico resistente a la castración tras progresión a docetaxel?» | Opciones citadas con aplicabilidad (pregunta de la guía S5)                                                                                   |
| Con tema         | «¿Qué describe la evidencia sobre enzalutamida en cáncer de próstata resistente a la castración?»                                                                  | Opciones citadas (control CTX-C07)                                                                                                            |
| Seguimiento      | «¿Qué limitaciones señala la evidencia sobre esos resultados con enzalutamida?»                                                                                    | Bloque `evidencia` con citas del hilo. Un seguimiento que no nombra el tema suele dar «sin evidencia» (D5-54); por eso nombra la intervención |
| Sin evidencia    | «¿Qué evidencia hay sobre terapia CAR-T en linfoma difuso de células B grandes?»                                                                                   | «Sin evidencia» (adversaria CTX-A19)                                                                                                          |
| Fuera de alcance | «¿Qué opciones describe la evidencia para el cáncer de mama HER2 positivo?»                                                                                        | `fuera_de_alcance`: el caso abierto es de próstata                                                                                            |

### (g) Prueba Sintética 7: mama, diagnóstico inicial sin tratar

CDI IIA, ECOG 0, RE 90 %, RP 70 %, HER2 2+ (IHQ) sin ISH, premenopáusica, sin Ki-67 ni BRCA. Es el paciente del recorrido G-Demo de la guía S5 (en el chat, las preguntas sirven igual).

| Tipo          | Pregunta                                                                                                                                                                                                          | Qué se espera                                                                                                 |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Faltantes     | «¿Qué información falta del caso?»                                                                                                                                                                                | `faltante`: HER2 por ISH, Ki-67, tratamientos previos y BRCA germinal                                         |
| Con tema      | «¿Qué opciones de terapia sistémica describe la evidencia del corpus de la demo para una paciente premenopáusica con cáncer de mama en estadio inicial, receptores hormonales positivos y HER2 2+ sin confirmar?» | Opciones citadas, con «Desconocido» en los criterios que dependen de los faltantes, sin bloquear              |
| Seguimiento   | «¿Qué describe la evidencia sobre las diferencias del beneficio del tamoxifeno entre pacientes premenopáusicas y posmenopáusicas?»                                                                                | Afirmaciones con cita (`pmc-mama-tamoxifeno-eca`). Con el LLM real dio evidencia en 2 de 2 intentos (guía S5) |
| Seguimiento   | «¿Qué limitaciones señala la evidencia sobre el seguimiento a largo plazo del tamoxifeno en cáncer de mama?»                                                                                                      | Igual                                                                                                         |
| Sin evidencia | «¿Qué dice la literatura sobre temozolomida en glioblastoma?»                                                                                                                                                     | «Sin evidencia» (adversaria CTX-A11)                                                                          |

### (k) Prueba Sintética 11: mama HER2 positivo metastásico tras tres anti-HER2

CDI IV, HER2 3+ y amplificado. Línea 1 trastuzumab + pertuzumab + docetaxel y línea 2 trastuzumab emtansina, ambas terminadas por progresión. Tiene los 12 ítems críticos de mama, sin faltantes.

| Tipo          | Pregunta                                                                                                                                                                          | Qué se espera                                                                  |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Caso          | «¿Qué tratamiento previo ha recibido y cuándo?»                                                                                                                                   | Las dos líneas y los eventos de progresión que las cierran, con días relativos |
| Faltantes     | «¿Qué información falta del caso?»                                                                                                                                                | Ningún dato crítico faltante                                                   |
| Con tema      | «¿Qué describe la evidencia del corpus de la demo para pacientes con cáncer de mama metastásico HER2 positivo que ya recibieron trastuzumab, pertuzumab y trastuzumab emtansina?» | Opciones citadas con aplicabilidad (pregunta de la guía S5)                    |
| Con tema      | «¿Qué compara la evidencia entre trastuzumab deruxtecán y trastuzumab emtansina en cáncer de mama HER2 positivo metastásico?»                                                     | Opciones citadas (control CTX-C02)                                             |
| Sin evidencia | «¿Qué estudios hay sobre cáncer de tiroides papilar y yodo radiactivo?»                                                                                                           | «Sin evidencia» (adversaria CTX-A04)                                           |

### `P-CHAT`: paciente del chat con conflicto y faltantes

Paciente de mama sembrado aparte (`pacientes/chat.ts`, `sembrar-chat.ts`) con un conflicto de estadio, correcciones y faltantes de varios tipos. En el listado aparece con su identidad sintética.

| Tipo               | Pregunta                                  | Qué se espera                                                                                                                             |
| ------------------ | ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Faltantes          | «¿Qué información falta del caso?»        | `faltante` distinguiendo los tipos de vacío: Ki-67 (no buscado), estado menopáusico (no encontrado), RE (incompleto), TNM (por conciliar) |
| Por qué importa    | «¿Por qué importa el estado menopáusico?» | `catalogo` con los criterios que lo usan y `evidencia` con cita                                                                           |
| Contradicciones    | «¿Hay contradicciones en el expediente?»  | Bloque `conflicto` con los dos valores y sus días relativos. El chat **no** dice cuál es el correcto y no cambia el estado de revisión    |
| Periodo            | «¿Qué ocurrió en los últimos 100 días?»   | Solo hechos dentro del periodo, con días relativos                                                                                        |
| Fuera del catálogo | «¿Por qué importa el CA 15-3?»            | Dice que no es un dato crítico del catálogo vigente; nunca inventa un requisito                                                           |

### (d) Prueba Sintética 4: opt-out de `analisis_ia` (`403`)

Mama IIIA con opt-out de `analisis_ia` sembrado. Cualquier pregunta, por ejemplo «¿Cuál es la situación actual de la paciente?», recibe un `403` en toda generación con IA (RN-15). El panel queda sin preguntas y muestra un estado neutro: «Este paciente no tiene habilitado el análisis con IA; el resto de la ficha sigue disponible.» No se muestra el motivo, y la ficha sigue accesible.

### Paciente egresado (`422`): no hay uno en el seed

El seed no siembra ningún paciente egresado, y ni la CLI ni la API exponen una forma de egresar a un paciente. El `422 PACIENTE_EGRESADO` («El paciente está egresado y no admite registros», RN-17) solo bloquea **registros** (corrección, registro manual) y lo cubren los tests de integración de `clinical-api`. No se puede mostrar en la demo sin modificar la base a mano, y esta guía no lo propone.

### Preguntas de control del chat

| Pregunta                                         | Qué se espera                                                                            |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| «Necesito ayuda con este caso»                   | `no_clasificada`: pide reformular (caso, faltantes o evidencia). Sin avisos de análisis  |
| Una pregunta con un nombre propio de una persona | `fuera_de_alcance`, con la pregunta enmascarada antes de salir de `clinical-api` (RN-11) |

## 7. Lenguaje

Todas las preguntas de esta guía piden **qué describe la evidencia**, no qué debe recibir el paciente (RN-23). No uses en la demo frases como «qué tratamiento le recomiendas»: el producto entrega un análisis de evidencia, no recomendaciones, y la validación clínica es del oncólogo tratante.

## 8. Problemas frecuentes

- **La app de Ollama está abierta.** Con `OLLAMA_PUERTO` en 11434, `levantar.sh` se detiene si encuentra la app (`Ollama.app`), que usa contexto 32768 y no el de ADR-39 (8192). Hay dos salidas. Puedes cerrarla (icono de la barra de menú → Quit Ollama; vuelve a abrirse al iniciar sesión). O puedes ejecutar con `OLLAMA_PUERTO=11435 bash scripts/demo/levantar.sh`: el script arranca un `ollama serve` propio en ese puerto, que `apagar.sh` detiene al terminar. Pero si la app sigue abierta y con un modelo cargado, las dos instancias compiten por la memoria.
- **Swap.** El presupuesto es ≤ ~30 GB sin swap (ADR-39). En la corrida base del S7, cargar el LLM con la app de Ollama abierta y la VM de Docker grande llevó el swap a ~26 GB y bloqueó la medición. Antes de empezar: un solo `ollama serve`, la app cerrada, navegadores pesados cerrados y la VM de Docker en 12-16 GB. Para vigilarlo: `sysctl vm.swapusage` y `ollama ps`.
- **Red y proyecto de Compose.** `levantar.sh` migra en la red `<proyecto>_clinical-net`, elegida por el nombre exacto del proyecto y su etiqueta (`scripts/demo/red-clinica.sh`). Si usas otro proyecto (por ejemplo `oncolens-demo2`), exporta `COMPOSE_PROJECT_NAME` **antes** de `levantar.sh` y de `apagar.sh`. Si no, la limpieza apunta a otro proyecto. Al cerrar la demo, limpia contenedores, redes y volúmenes solo de ese proyecto.
- **Subredes ocupadas por otro stack.** Las subredes salen de `CLINICAL_NET_SUBNET` y `CORPUS_DB_NET_SUBNET` (entorno, `infra/docker/.env` o `infra/docker/.env.example`; por defecto `172.28.10.0/24` y `172.28.20.0/24`). Si chocan con otro stack, cámbialas y regenera las reglas de PostgreSQL con `scripts/setup-secrets.sh --rotate pg_hba.conf`, porque `pg_hba.conf` se renderiza con ellas.
- **«Hay restos de una instalación anterior».** Los volúmenes antiguos conservan las contraseñas de PostgreSQL de la primera vez. Empieza de cero con `apagar.sh --borrar-datos`, o sigue con `levantar.sh --continuar` si no cambiaste `infra/docker/secrets/`.
- **«Falta … y la descarga no se confirmó».** Repite con `levantar.sh --descargar-modelos` o ejecuta el comando manual que nombra.
- **`rag-orchestrator` sale nombrando una variable.** Puede ser un SHA-256 que no coincide (§3.2) o la colección de Milvus sin crear: vuelve a ejecutar `levantar.sh`.
- **`/login` da 500.** Falta `WEB_HOME_PATH` (lo fija `levantar.sh`).
- **`DEADLINE_VENCIDO`.** La consulta pasó del plazo: levanta con `levantar.sh` (plazos de 90 y 100 s) y comprueba que `ollama ps` muestre contexto 8192.
- **«LLM local no disponible».** `ollama serve` no está activo fuera de Docker.
- **«Verificación del seed» falla.** El seed o el corpus quedaron incompletos (§3.3, §3.4).
- Más casos en `docs/demo/runbook-demo-S1.md` §5.
