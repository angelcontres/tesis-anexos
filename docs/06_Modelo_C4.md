# Modelo Arquitectónico C4 — Banco Experimental RAG-SSE

**Fase:** 2 — Diseño Arquitectónico  
**Metodología:** C4 Model (Contexto, Contenedores, Componentes)  
**Versión:** 1.0  
**Fecha:** 30 de noviembre de 2026  
**Trazabilidad SRS:** [SRS_Testbed_RAG_SSE.md](../01-requerimientos/SRS_Testbed_RAG_SSE.md) y [Matriz_Trazabilidad_RTM.md](../01-requerimientos/Matriz_Trazabilidad_RTM.md)

---

## 1. Nivel 1 — Diagrama de Contexto del Sistema (*System Context*)

Muestra el **Banco Experimental RAG-SSE (`testbed`)** como una caja negra rodeada por sus usuarios humanos y los sistemas externos de infraestructura con los que interactúa.

```mermaid
flowchart TB
    INV["Investigador Principal (Angel Villon - Operador del Testbed)"]
    TUTOR["Tutor y Tribunal de Titulacion (UPSE - Auditores Metodologicos)"]
    TUTORIA["Equipo STEMLab TECED / Proyecto TutorIA (Consumidores de Evidencia)"]

    SYS["Banco Experimental RAG-SSE (Sistema Bajo Evaluacion y Harness Automatizado)"]

    DOCKER["Docker Engine + Linux cgroups v2 (Aislamiento 2 CPU, 2 GB RAM, swap=0 y NetEm)"]
    GIT["Repositorio Git Local/Remoto (Trazabilidad de versiones y commits)"]

    INV -- "Configura escenarios, lanza run_experiments.py y analiza resultados" --> SYS
    SYS -- "Entrega datasets crudos (165 corridas), graficas y Matriz de Decision" --> INV
    INV -- "Presenta evidencia estadistica y artefactos reproducibles" --> TUTOR
    SYS -- "Provee matriz arquitectonica basada en evidencia (SB-PT vs SB-VT vs EXP-EL)" --> TUTORIA
    SYS -- "Orquesta ciclo de vida de contenedores y limites de kernel" --> DOCKER
    SYS -- "Registra hash de commit en metadata.json" --> GIT
```

### Actores y Sistemas Externos (Nivel 1)

| Elemento | Tipo | Descripción de la Interacción |
| :--- | :--- | :--- |
| **Investigador Principal** | Persona | Ejecuta el modo *smoke* y la batería formal de 165 corridas; audita telemetría y ejecuta `M-STAT`. |
| **Tutor y Tribunal UPSE** | Persona | Verifican validez interna, trazabilidad con los objetivos `OE1`–`OE4` y significancia estadística ($\alpha = 0.05$). |
| **Equipo STEMLab TECED (*TutorIA*)** | Persona / Proyecto | Adopta la matriz de recomendaciones para seleccionar y dimensionar el backend de *TutorIA*. |
| **Docker Engine (`cgroups v2`)** | Sistema Externo | Garantiza cuotas físicas idénticas por corrida (2 CPUs, 2 GB RAM, `swap=0`) y aislamiento de red local. |
| **Repositorio Git** | Sistema Externo | Provee el identificador de commit inmutable almacenado en `metadata.json` por cada corrida. |

---

## 2. Nivel 2 — Diagrama de Contenedores (*Container Diagram*)

Descompone el **Banco Experimental RAG-SSE** en sus contenedores de ejecución independientes, tecnologías y protocolos sobre la red aislada `rag-bench-net`.

```mermaid
flowchart TB
    INV["Investigador Principal"]

    subgraph TESTBED ["Banco Experimental RAG-SSE (Docker Host + Red rag-bench-net)"]
        ORCH["Orquestador Maestro [Python 3.11+ / 3.12 local] (run_experiments.py + checkpoint.json)"]
        K6["Inyector de Carga [Grafana k6 + xk6-rag-sse] (Modelo abierto constant/ramping-arrival-rate)"]
        NETEM["NetEm Proxy [Linux iproute2 + Proxy HTTP] (Escenario 3: +30ms jitter, 2% loss)"]

        subgraph SUT_BOX ["Zona Aislada SUT (1 tratamiento por corrida: 2 CPUs, 2 GB RAM, swap=0)"]
            SB["SUT Spring Boot [Java 21 / Spring Boot 3.2] (Perfiles: SB-PT Tomcat | SB-VT Loom)"]
            EXP["SUT Express.js [Node.js 20 LTS / Express] (Perfil: EXP-EL Event Loop libuv)"]
        end

        QDRANT["Qdrant Vector DB [Rust] (1.000 fragmentos HSK1, HNSW Cosine)"]
        STUB["LLM Stub Determinista [Go 1.27] (100 tokens @ 50 ms/token SSE)"]

        subgraph OBS ["Pila de Observabilidad (1 Hz)"]
            CAD["cAdvisor [Container Advisor] (Metricas cgroups v2)"]
            PROM["Prometheus [TSDB 1 Hz] (Scrape k6/SUT/cAdvisor)"]
            GRAF["Grafana [Dashboards] (Monitoreo visual)"]
        end

        STAT["Motor Estadistico M-STAT [Python Pandas / SciPy / Pingouin] (Analisis y Matriz TutorIA)"]
    end

    INV -- "CLI (--mode smoke | formal | --resume)" --> ORCH
    ORCH -- "Controla contenedores via Docker API" --> SUT_BOX
    ORCH -- "Lanza corridas y recolecta JSON/CSV" --> K6
    ORCH -- "Consulta /api/v1/query_range [t_start, t_end]" --> PROM
    ORCH -- "Escribe datasets crudos" --> STAT

    K6 -- "Escenarios 1 y 2: HTTP/1.1 POST /api/chat/stream" --> SUT_BOX
    K6 -- "Escenario 3: HTTP/1.1 POST /api/chat/stream" --> NETEM
    NETEM -- "Proxy SSE sin buffering" --> SUT_BOX

    SB -- "HTTP/1.1 ANN search top_k=5" --> QDRANT
    EXP -- "HTTP/1.1 ANN search top_k=5" --> QDRANT
    SB -- "HTTP/1.1 SSE stream" --> STUB
    EXP -- "HTTP/1.1 SSE stream" --> STUB

    CAD -- "CPU / RSS / Red cgroups v2" --> PROM
    SB -- "GET /actuator/prometheus (1s)" --> PROM
    EXP -- "GET /metrics (1s)" --> PROM
    PROM -- "PromQL" --> GRAF
```

---

## 3. Nivel 3 — Diagramas de Componentes (*Component Diagrams*)

### 3.1 Nivel 3A — Componentes Internos de `M-SB` (Spring Boot 3.2 / Java 21)

```mermaid
flowchart LR
    CLIENT["Grafana k6 / netem-proxy"]
    QDRANT["Qdrant Vector DB"]
    STUB["LLM Stub Go"]
    PROM["Prometheus"]

    subgraph MSB ["Contenedor M-SB (Spring Boot 3.2 + Java 21)"]
        CTRL_CHAT["ChatStreamController (POST /api/chat/stream -> HttpServletResponse sincrono)"]
        CTRL_HLTH["HealthController (GET /health)"]
        CFG_CONC["ConcurrencyProfileConfig (Tomcat maxThreads=200 vs Virtual Threads)"]
        ORCH_SVC["RagOrchestrationService (Flujo secuencial sin estado compartido)"]
        Q_CLI["QdrantRestClient (RestClient + JdkClientHttpRequestFactory)"]
        L_CLI["LlmSseStreamClient (java.net.http.HttpClient streaming)"]
        SSE_FMT["SseEventFormatter (meta, token x100, done + flush)"]
        METRO["MicrometerRegistry (/actuator/prometheus: GC, hilos, heap)"]
    end

    CLIENT -- "HTTP POST JSON" --> CTRL_CHAT
    CLIENT -- "GET /health" --> CTRL_HLTH
    CFG_CONC -. "Configura ejecutor HTTP" .-> CTRL_CHAT
    CTRL_CHAT --> ORCH_SVC
    ORCH_SVC --> Q_CLI
    ORCH_SVC --> L_CLI
    Q_CLI -- "POST /points/search" --> QDRANT
    L_CLI -- "POST /v1/stream" --> STUB
    L_CLI --> SSE_FMT
    SSE_FMT -- "PrintWriter.write() + flush()" --> CTRL_CHAT
    CTRL_HLTH --> Q_CLI
    CTRL_HLTH --> L_CLI
    PROM -- "Scrape 1 Hz" --> METRO
```

### 3.2 Nivel 3B — Componentes Internos de `M-EXP` (Express.js / Node.js 20 LTS)

```mermaid
flowchart LR
    CLIENT["Grafana k6 / netem-proxy"]
    QDRANT["Qdrant Vector DB"]
    STUB["LLM Stub Go"]
    PROM["Prometheus"]

    subgraph MEXP ["Contenedor M-EXP (Express.js + Node.js 20 LTS)"]
        R_CHAT["chatStreamRouter (POST /api/chat/stream + AbortController)"]
        R_HLTH["healthRouter (GET /health)"]
        ORCH_JS["ragOrchestrator (Async/Await + cancelacion cooperativa)"]
        Q_HTTP["qdrantHttpClient (undici.Agent keep-alive, retries=0)"]
        L_HTTP["llmSseClient (undici ReadableStream + AbortSignal)"]
        SSE_WRT["sseStreamWriter (res.write sin buffering + flush)"]
        PROM_JS["metricsRegistry (prom-client /metrics: ELL, handles, V8 RSS)"]
    end

    CLIENT -- "HTTP POST JSON" --> R_CHAT
    CLIENT -- "GET /health" --> R_HLTH
    R_CHAT -- "res.on close (!writableEnded) -> abort()" --> ORCH_JS
    ORCH_JS --> Q_HTTP
    ORCH_JS --> L_HTTP
    Q_HTTP -- "POST /points/search" --> QDRANT
    L_HTTP -- "POST /v1/stream" --> STUB
    L_HTTP --> SSE_WRT
    SSE_WRT -- "res.write()" --> R_CHAT
    R_HLTH --> Q_HTTP
    R_HLTH --> L_HTTP
    PROM -- "Scrape 1 Hz" --> PROM_JS
```

### 3.3 Nivel 3C — Componentes de `M-BENCH` (Orquestador) y `M-STAT` (Análisis)

```mermaid
flowchart TB
    subgraph MBENCH ["Modulo M-BENCH (Orquestador Python)"]
        CLI["RunnerCLI (--mode formal | smoke | --resume)"]
        CKPT["CheckpointStore (Lectura/escritura atomica de checkpoint.json)"]
        DOCK["DockerLifecycleManager (Clean start, cuotas cgroups v2, NetEm, teardown)"]
        K6_RUN["K6Executor (Warm-up 120s + Medicion 300s + export CSV/JSON)"]
        P_EXP["PrometheusRangeExporter (query_range 1 Hz + metadata.json)"]
    end

    subgraph MSTAT ["Modulo M-STAT (Analisis Estadistico Python)"]
        CONS["RunConsolidator (Ingesta 165 corridas + validacion de integridad)"]
        ASSUMP["AssumptionValidator (Shapiro-Wilk + Levene)"]
        INF["InferentialTestSuite (ANOVA/Tukey o Kruskal-Wallis/Dunn-Bonferroni alpha=0.05 + efecto)"]
        REP["PlotAndMatrixBuilder (Graficas CDF/P95/P99/RSS/ELL + Matriz TutorIA)"]
    end

    CLI --> CKPT
    CLI --> DOCK
    DOCK --> K6_RUN
    K6_RUN --> P_EXP
    P_EXP -- "results/{run_id}/" --> CONS
    CONS --> ASSUMP
    ASSUMP --> INF
    INF --> REP
```

---

## 4. Matriz de Paridad Estructural (`M-SB` ↔ `M-EXP`)

Demuestra que ningún tratamiento tiene ventajas o desventajas artificiales por diseño interno diferente:

| Responsabilidad | Componente en `M-SB` (Java 21) | Componente en `M-EXP` (Node.js 20) | Regla de Equivalencia |
| :--- | :--- | :--- | :--- |
| **Recepción HTTP y SSE** | `ChatStreamController` (`HttpServletResponse` síncrono + `flush()`) | `chatStreamRouter` + `sseStreamWriter` (`res.write`) | Mismas cabeceras SSE, sin compresión/buffering y retención fiel del hilo en `SB-PT`/`SB-VT`. |
| **Validación y Salud** | `HealthController` + DTO Bean Validation | `healthRouter` + validador JSON de 384d | Mismos códigos HTTP (`400`, `502`, `503`, `504`). |
| **Orquestación RAG** | `RagOrchestrationService` | `ragOrchestrator` | Mismo orden: Qdrant ANN (`top_k=5`) → LLM Stub SSE. |
| **Cliente Qdrant** | `QdrantRestClient` (`JdkClientHttpRequestFactory`) | `qdrantHttpClient` (`undici.Agent`) | Pool HTTP/1.1 keep-alive, `retries=0`, mismos timeouts. |
| **Cliente Stream LLM** | `LlmSseStreamClient` (`java.net.http.HttpClient`) | `llmSseClient` (`undici` + `AbortController`) | Cancelación inmediata al cerrar socket cliente. |
| **Telemetría Interna** | `MicrometerRegistry` (`/actuator/prometheus`) | `metricsRegistry` (`prom-client` `/metrics`) | Muestreo pasivo a `1 Hz` desde Prometheus externo. |
