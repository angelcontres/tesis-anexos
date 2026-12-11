# Diseño Detallado de Software (SDD — IEEE 1016): Diagramas UML

**Fase:** 2 — Diseño Detallado  
**Estándar de Referencia:** IEEE Std 1016-2009 (*Software Design Descriptions*)  
**Versión:** 1.0  
**Fecha:** 1 de diciembre de 2026  
**Trazabilidad:** [SRS_Testbed_RAG_SSE.md](../01-requerimientos/SRS_Testbed_RAG_SSE.md) | [03_Contrato_OpenAPI_SSE.yaml](./03_Contrato_OpenAPI_SSE.yaml) | [06_Modelo_C4.md](./06_Modelo_C4.md)

---

## 1. Diagrama UML de Clases (`M-SB`, `M-EXP` y `M-BENCH`)

Modela la estructura orientada a objetos de `M-SB` (Java 21 / Spring Boot 3.2), su equivalencia estructural en `M-EXP` (Node.js 20 / Express.js) y las clases de control del orquestador `M-BENCH` (`run_experiments.py`).

```mermaid
classDiagram
    class ChatStreamRequest {
        +String queryId
        +String queryText
        +float[] queryVector
        +int topK
        +validate() void
    }

    class QdrantSearchHit {
        +int id
        +float score
        +String docId
        +String content
    }

    class HealthResponse {
        +String status
        +String treatment
        +String qdrant
        +String llmStub
    }

    class ErrorResponse {
        +String error
        +String message
        +int status
    }

    class ChatStreamController {
        -RagOrchestrationService orchestrationService
        +streamRagChat(ChatStreamRequest req, HttpServletResponse res) void
    }

    class HealthController {
        -QdrantRestClient qdrantClient
        -LlmSseStreamClient llmClient
        +getHealth() ResponseEntity
    }

    class RagOrchestrationService {
        -QdrantRestClient qdrantClient
        -LlmSseStreamClient llmClient
        -SseEventFormatter formatter
        +executePipeline(ChatStreamRequest req, PrintWriter out) void
    }

    class QdrantRestClient {
        -RestClient restClient
        -String collectionName
        -int hnswEf
        +search(float[] vector, int topK) QdrantSearchHit[]
        +isHealthy() boolean
    }

    class LlmSseStreamClient {
        -HttpClient httpClient
        -String llmStubUrl
        -int readTimeoutMs
        +streamTokens(String queryId, Consumer onToken, Runnable onDone) void
        +isHealthy() boolean
    }

    class SseEventFormatter {
        +writeMeta(PrintWriter out, String queryId, int[] retrievedIds) void
        +writeToken(PrintWriter out, int index, String text) void
        +writeDone(PrintWriter out, int totalTokens) void
    }

    class ExpressRagFacade {
        -Agent undiciAgent
        -Registry promClientRegistry
        +handleChatStream(req, res) Promise
        +handleHealth(req, res) Promise
        +handleMetrics(req, res) Promise
    }

    class ExperimentOrchestrator {
        -CheckpointStore checkpointStore
        -DockerLifecycleManager dockerManager
        -PrometheusRangeExporter promExporter
        +runMatrix(String mode, boolean resume) void
        +executeSingleRun(RunSpec spec) void
    }

    class CheckpointStore {
        -Path checkpointFile
        +load() CheckpointState
        +markCompleted(String key, String runId) void
        +isCompleted(String key) boolean
    }

    class RunMetadata {
        +String runId
        +String treatment
        +String scenario
        +int targetConcurrency
        +float arrivalRateRps
        +int replica
        +String tMeasureStartUtc
        +String tMeasureEndUtc
        +String gitCommit
    }

    ChatStreamController --> RagOrchestrationService : delega
    ChatStreamController ..> ChatStreamRequest : recibe
    ChatStreamController ..> ErrorResponse : retorna en 4xx/5xx
    HealthController --> QdrantRestClient : verifica
    HealthController --> LlmSseStreamClient : verifica
    HealthController ..> HealthResponse : retorna
    RagOrchestrationService --> QdrantRestClient : consulta ANN
    RagOrchestrationService --> LlmSseStreamClient : consume SSE
    RagOrchestrationService --> SseEventFormatter : formatea wire SSE
    QdrantRestClient ..> QdrantSearchHit : mapea
    ExpressRagFacade ..> ChatStreamRequest : paridad OpenAPI 3.1
    ExperimentOrchestrator --> CheckpointStore : persiste estado
    ExperimentOrchestrator ..> RunMetadata : genera
```

---

## 2. Diagramas UML de Secuencia

### 2.1 Secuencia de Transacción `POST /api/chat/stream` (Camino Nominal, Cancelación y Fallos)

Incluye el flujo nominal con captura de **TTFT** e **ITL**, la propagación cooperativa de cancelación (`res.on('close')` en Express / `IOException` en Spring) y el manejo determinista de saturación o timeout (`503` / `504`).

```mermaid
sequenceDiagram
    autonumber
    participant K6 as "Grafana k6 (xk6-rag-sse)"
    participant SUT as "Backend SUT (M-SB o M-EXP)"
    participant QD as "Qdrant (tutoria_hsk1_corpus)"
    participant LLM as "LLM Stub Go (:8090)"

    K6->>SUT: "POST /api/chat/stream (query_id, query_vector[384], top_k=5)"
    Note over K6: "Marca t0 = inicio de solicitud HTTP"

    alt "Payload invalido (dim != 384)"
        SUT-->>K6: "HTTP 400 Bad Request (ErrorResponse)"
    else "Pool saturado en SB-PT (maxThreads=200 + acceptCount=100 lleno)"
        SUT-->>K6: "HTTP 503 Service Unavailable o Connection Refused"
    else "Flujo valido"
        SUT->>QD: "POST /collections/tutoria_hsk1_corpus/points/search (hnsw_ef=64)"
        alt "Timeout Qdrant (> 3000 ms)"
            QD--xSUT: "ReadTimeout"
            SUT-->>K6: "HTTP 504 Gateway Timeout"
        else "Recuperacion exitosa"
            QD-->>SUT: "200 OK (Top-5 QdrantSearchHit)"
            SUT->>LLM: "POST /v1/stream (query_id, tokens=100, interval_ms=50)"
            SUT-->>K6: "HTTP 200 OK (text/event-stream, X-Accel-Buffering: no)"
            SUT-->>K6: "event: meta + retrieved_ids + flush()"

            LLM-->>SUT: "event: token (index=1) a ~50 ms"
            SUT-->>K6: "event: token (index=1) + flush()"
            Note over K6: "Marca t1 -> TTFT = t1 - t0"

            loop "Tokens 2..100 (cada 50 ms)"
                alt "Cliente k6 aborta o vence timeout"
                    K6--xSUT: "FIN/RST TCP"
                    SUT--xLLM: "AbortController.abort() / HttpClient cancel"
                else "Conexion activa"
                    LLM-->>SUT: "event: token (index=i)"
                    SUT-->>K6: "event: token (index=i) + flush()"
                    Note over K6: "ITL_i = t_i - t_{i-1}"
                end
            end

            LLM-->>SUT: "event: done (total_tokens=100)"
            SUT-->>K6: "event: done (total_tokens=100) + cierre limpio"
        end
    end
```

### 2.2 Secuencia de Ciclo de Corrida en el Orquestador (`M-BENCH`)

```mermaid
sequenceDiagram
    autonumber
    participant ORCH as "run_experiments.py"
    participant DOCK as "Docker Engine (cgroups v2)"
    participant SUT as "Contenedor SUT (2 CPU, 2 GB)"
    participant K6 as "Contenedor k6 (xk6-rag-sse)"
    participant PROM as "Prometheus (:9090)"

    ORCH->>DOCK: "Iniciar SUT limpio (+ netem-proxy si Escenario 3)"
    DOCK-->>ORCH: "Contenedor activo con limites aplicados"

    loop "Polling /health (max 60 s)"
        ORCH->>SUT: "GET /health"
        SUT-->>ORCH: "200 OK {status: UP}"
    end

    ORCH->>K6: "Ejecutar Warm-up (120 s @ lambda=2.0 req/s)"
    K6-->>ORCH: "Warm-up finalizado"

    Note over ORCH: "Registra t_measure_start UTC"
    ORCH->>K6: "Ejecutar Medicion (300 s, Escenario 1/2/3)"
    K6-->>ORCH: "Exporta k6_summary.json y k6_raw.csv"
    Note over ORCH: "Registra t_measure_end UTC"

    ORCH->>PROM: "GET /api/v1/query_range [t_measure_start, t_measure_end] step=1s"
    PROM-->>ORCH: "Series temporales CPU, RSS, GC, ELL (1 Hz)"

    ORCH->>ORCH: "Escribir metadata.json y prometheus_metrics.csv"
    ORCH->>DOCK: "docker rm -f contenedor SUT"
    ORCH->>ORCH: "Actualizar checkpoint.json (completed)"
```

---

## 3. Diagrama UML de Componentes (Interfaces Provistas y Requeridas)

Muestra los cinco módulos del sistema y sus interfaces contractuales formales:

```mermaid
flowchart LR
    subgraph M_BENCH ["Componente M-BENCH (Harness y Observabilidad)"]
        K6_COMP["Grafana k6 (xk6-rag-sse)"]
        NETEM_COMP["netem-proxy (tc netem)"]
        ORCH_COMP["run_experiments.py"]
        PROM_COMP["Prometheus + cAdvisor"]
    end

    subgraph M_SB ["Componente M-SB (Spring Boot 3.2)"]
        SB_COMP["SUT Java 21 (SB-PT | SB-VT)"]
    end

    subgraph M_EXP ["Componente M-EXP (Express.js)"]
        EXP_COMP["SUT Node 20 LTS (EXP-EL)"]
    end

    subgraph M_RAG ["Componente M-RAG (Infraestructura RAG)"]
        QD_COMP["Qdrant HNSW (1.000 frags)"]
        LLM_COMP["LLM Stub Go (100 tok @ 50 ms)"]
    end

    subgraph M_STAT ["Componente M-STAT (Analisis Estadistico)"]
        STAT_COMP["Python SciPy / Pingouin / Pandas"]
    end

    K6_COMP -- "I_ChatStreamAPI (HTTP/SSE)" --> SB_COMP
    K6_COMP -- "I_ChatStreamAPI (HTTP/SSE)" --> EXP_COMP
    K6_COMP -- "Escenario 3" --> NETEM_COMP
    NETEM_COMP -- "I_ChatStreamAPI (HTTP/SSE)" --> SB_COMP
    NETEM_COMP -- "I_ChatStreamAPI (HTTP/SSE)" --> EXP_COMP

    SB_COMP -- "I_QdrantSearchAPI (REST)" --> QD_COMP
    EXP_COMP -- "I_QdrantSearchAPI (REST)" --> QD_COMP
    SB_COMP -- "I_LlmStreamAPI (SSE)" --> LLM_COMP
    EXP_COMP -- "I_LlmStreamAPI (SSE)" --> LLM_COMP

    PROM_COMP -- "I_PrometheusMetrics (/actuator/prometheus)" --> SB_COMP
    PROM_COMP -- "I_PrometheusMetrics (/metrics)" --> EXP_COMP
    ORCH_COMP -- "I_HealthAPI (/health)" --> SB_COMP
    ORCH_COMP -- "I_HealthAPI (/health)" --> EXP_COMP
    ORCH_COMP -- "I_DatasetStore (CSV/JSON)" --> STAT_COMP
```

---

## 4. Diagrama UML de Despliegue (*Deployment Diagram*)

Representa la topología física y lógica en el nodo servidor (Linux Ubuntu UPSE o estación Windows + Docker Desktop WSL2):

```mermaid
flowchart TB
    subgraph HOST ["Nodo Host (Ubuntu Server UPSE / Windows 11 + Docker Desktop WSL2)"]
        subgraph CLI_NODE ["Entorno de Ejecucion Host (Python 3.11+ / 3.12)"]
            ORCH_ART["<<artifact>> run_experiments.py + checkpoint.json"]
            STAT_ART["<<artifact>> consolidate.py + analyze.py"]
            FS_STORE[("<<datastore>> testbed/results/ (165 corridas CSV/JSON)")]
        end

        subgraph DOCKER_NODE ["<<executionEnvironment>> Docker Engine (cgroups v2) + Red rag-bench-net"]
            subgraph SUT_RES ["<<cgroup>> 2 CPUs dedicados, 2 GB RAM, swap=0 (1 activo por vez)"]
                NODE_SB["<<container>> rag-sut-spring [eclipse-temurin:21] :8080"]
                NODE_EXP["<<container>> rag-sut-express [node:20-alpine] :8080"]
            end

            subgraph AUX_RES ["<<cgroup>> Nucleos auxiliares separados"]
                NODE_QD["<<container>> rag-qdrant [qdrant/qdrant] :6333"]
                NODE_LLM["<<container>> rag-llm-stub [alpine:3.20 + Go binary] :8090"]
                NODE_NETEM["<<container>> rag-netem-proxy [NET_ADMIN tc netem] :8080"]
                NODE_K6["<<container>> rag-k6 [xk6-rag-sse]"]
                NODE_CAD["<<container>> rag-cadvisor :8080"]
                NODE_PROM["<<container>> rag-prometheus :9090"]
                NODE_GRAF["<<container>> rag-grafana :3000"]
            end
        end
    end

    ORCH_ART -- "Docker CLI / Engine API" --> DOCKER_NODE
    ORCH_ART -- "Escribe resultados" --> FS_STORE
    FS_STORE -- "Lee 165 corridas" --> STAT_ART
    NODE_K6 -- "HTTP/SSE" --> NODE_NETEM
    NODE_K6 -- "HTTP/SSE" --> SUT_RES
    NODE_NETEM -- "HTTP/SSE" --> SUT_RES
    SUT_RES -- "HTTP REST" --> NODE_QD
    SUT_RES -- "HTTP SSE" --> NODE_LLM
    NODE_CAD -- "1 Hz" --> NODE_PROM
    NODE_PROM -- "PromQL" --> NODE_GRAF
```
