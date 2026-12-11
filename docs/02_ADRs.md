# Registro de Decisiones de Arquitectura (ADRs)

**Fase:** 2 — Diseño Arquitectónico  
**Versión:** 1.0  
**Fecha:** 30 de noviembre de 2026  
**Propósito:** Documentar formalmente las decisiones técnicas críticas que blindan la validez interna, la paridad experimental y la portabilidad del banco de pruebas RAG-SSE.

---

## ADR-001: Implementación del Emulador Determinista de LLM en Go (`net/http`)

- **Estado:** Aceptada
- **Requerimientos relacionados:** `RF-RAG-03`, `RNF-AIS-02`, `RNF-OBS-02`
- **Contexto:** El protocolo experimental exige simular un servicio de inferencia que responda vía SSE con **100 tokens a razón exacta de 50 ms por token** (5.000 ms totales) incluso cuando 400+ conexiones (y hasta ~1.000 peticiones activas en ráfagas 2.5×) están abiertas simultáneamente, sin introducir latencia propia ni cuellos de botella en el emulador.
- **Decisión:** Implementar `llm-stub` en **Go (1.27)** usando la librería estándar `net/http` y `http.Flusher`, ejecutando una *goroutine* liviana (~2 KB de pila inicial) por conexión SSE con `time.NewTicker(50 * time.Millisecond)` y cancelación inmediata vía `r.Context().Done()`.
- **Alternativas descartadas:**
  - *Stub en Python (FastAPI/aiohttp):* Mayor consumo de CPU por corrutina y riesgo de jitter del GIL bajo > 500 streams concurrentes.
  - *WireMock / Mountebank:* Orientados a respuestas en bloque o retrasos fijos globales; imprecisos para emisión granular token por token a 50 ms con cancelación cooperativa.
- **Consecuencias:** Consumo despreciable de CPU/RAM en el contenedor auxiliar y alta precisión temporal de los 50 ms por token sin interferir con el SUT.

---

## ADR-002: Compilación de Grafana k6 con Extensión Propia `xk6-rag-sse` para Medición Real de TTFT

- **Estado:** Aceptada
- **Requerimientos relacionados:** `RF-BENCH-01`, `RF-BENCH-02`, `RNF-REP-01`
- **Contexto:** El módulo estándar `k6/http` almacena el cuerpo completo de la respuesta HTTP antes de retornar a JavaScript; en un stream SSE de 5 segundos, `http_req_waiting` mide únicamente el envío de cabeceras HTTP (`HTTP 200 OK`) y `http_req_duration` mide los 5 segundos completos, haciendo imposible medir el **TTFT real** (primer `event: token`) o la **ITL** (latencia entre tokens). Por otro lado, las extensiones comunitarias genéricas de SSE para k6 están orientadas principalmente a `GET` y no garantizan soporte completo de `POST` con cuerpo JSON (vector 384d) junto con métricas de ITL por token.
- **Decisión:** Compilar una imagen Docker reproducible de Grafana k6 mediante **`xk6`** incorporando una **extensión Go propia y auditable (`xk6-rag-sse`)** (~100 líneas en Go sobre `net/http` + `bufio.Scanner`), manteniendo compatibilidad total con los ejecutores nativos **`constant-arrival-rate`** y **`ramping-arrival-rate`** de k6. La extensión ejecuta `POST /api/chat/stream` y registra con precisión de microsegundos `ttft_ms` (arribo del primer `event: token`), `itl_ms` (delta entre tokens consecutivos), `sse_tokens_received` y códigos de error HTTP.
- **Alternativas descartadas:**
  - *`k6/http` estándar:* Solo captura TTFB de cabeceras HTTP, lo cual invalidaría la métrica TTFT ante el tribunal (un backend podría enviar headers en 2 ms y tardar 2.000 ms en emitir el primer token).
  - *Extensiones comunitarias de `xk6-sse` de terceros:* Orientadas a `GET` y sin garantía de métricas nativas de `ITL` o control fino de `POST` JSON.
  - *Locust (Python) + `sseclient`:* Generador de bucle cerrado sujeto a *Coordinated Omission* y alto consumo de CPU en el inyector a 400+ conexiones concurrentes.
- **Consecuencias:** Cero dependencias opacas de terceros para la medición crítica; emite métricas exactas (`ttft_ms`, `itl_ms`, `http_req_duration`, `tps`, errores HTTP) bajo modelo de llegada abierta.

---

## ADR-003: Cliente HTTP y Streaming Síncrono en Spring Boot 3.2 para Cero *Thread Pinning* y Fidelidad de Pool

- **Estado:** Aceptada
- **Requerimientos relacionados:** `RF-SB-01`, `RF-SB-02`, `RF-SB-03`, `RNF-AIS-03`
- **Contexto:** En Java 21 (JEP 444), los hilos virtuales (`SB-VT`) se desmontan del *carrier thread* ante operaciones bloqueantes de E/S; sin embargo, el uso de clientes HTTP heredados o bloques `synchronized` fija (*pins*) el hilo virtual al hilo del SO. Adicionalmente, en Spring MVC el uso de `SseEmitter` activa *Servlet Async*, lo que **libera de inmediato el hilo de Tomcat** y delega el streaming a un `AsyncTaskExecutor` aparte; si se usara `SseEmitter` asíncrono en `SB-PT`, no se evaluaría realmente la saturación de los **200 hilos de plataforma** de Tomcat (`maxThreads=200`), invalidando la hipótesis experimental frente a `SB-VT`.
- **Decisión:**
  1. Usar **`RestClient`** configurado explícitamente con **`JdkClientHttpRequestFactory`** (respaldado por `java.net.http.HttpClient`, libre de *pinning* en Java 21) para consultar Qdrant y leer el `InputStream` SSE del `llm-stub`.
  2. Emitir los eventos SSE al cliente de forma **síncrona directa en el hilo de la petición** mediante `HttpServletResponse` (`PrintWriter` / `ServletOutputStream` + `flush()` inmediato por cada evento SSE), sin `SseEmitter` ni ejecutores asíncronos secundarios.
  3. Ejecutar una auditoría obligatoria en Fase 3 con `-Djdk.tracePinnedThreads=full` bajo carga de prueba antes de aceptar `SB-VT` como válido.
- **Alternativas descartadas:**
  - *`SseEmitter` / `ResponseBodyEmitter` (Servlet Async):* Libera el hilo del contenedor Tomcat tras iniciar el endpoint, ocultando el agotamiento real del modelo *Thread-per-Request* (`1:1`) en `SB-PT` y rompiendo la simetría de hilos entre `SB-PT` y `SB-VT`.
  - *`RestTemplate` con Apache HttpClient 4.x:* Contiene bloques `synchronized` en gestión de conexiones que causan *pinning*.
  - *Spring WebFlux (`WebClient`/Netty):* Queda fuera del alcance del anteproyecto (cambia el paradigma de programación de imperativo a reactivo y usa Netty en lugar de Tomcat).
- **Consecuencias:** En `SB-PT`, cada conexión SSE de 5 segundos retiene genuinamente un hilo nativo de Tomcat hasta alcanzar `maxThreads=200` + `acceptCount=100`; en `SB-VT`, exactamente el mismo código se ejecuta sobre Virtual Threads desmontables sin *pinning*.

---

## ADR-004: Streaming SSE Cooperativo y Telemetría `libuv` en Express.js (Node.js 20 LTS)

- **Estado:** Aceptada
- **Requerimientos relacionados:** `RF-EXP-01`, `RF-EXP-02`, `RF-EXP-03`, `RNF-PAR-01`, `RNF-PAR-03`
- **Contexto:** En Node.js, todas las peticiones comparten un único hilo de ejecución (*Event Loop*). Si Express.js no propaga la cancelación cuando un cliente k6 cierra el socket o expira por timeout, las lecturas al `llm-stub` siguen consumiendo memoria V8 y emitiendo eventos muertos; además, la serialización JSON repetitiva puede generar *Event Loop Lag* (ELL).
- **Decisión:**
  1. Utilizar la API nativa `fetch` de Node.js 20 LTS (respaldada por **Undici** con *connection pooling* HTTP/1.1 keep-alive configurado explícitamente) o `undici.request` con `Agent` compartido para consultar Qdrant y leer el `ReadableStream` del `llm-stub`.
  2. Conectar un `AbortController` al evento `res.on('close')` (cuando `!res.writableEnded`) para abortar inmediatamente la conexión saliente hacia Qdrant o `llm-stub`.
  3. Escribir cada evento SSE con `res.write(...)` deshabilitando `X-Accel-Buffering` y `compression`, e instrumentar **`prom-client`** (paquete oficial de npm, referido tipográficamente como `@prom-client` en el anteproyecto) con `collectDefaultMetrics()` para exportar `nodejs_eventloop_lag_seconds` y `nodejs_eventloop_lag_p99_seconds`.
- **Alternativas descartadas:**
  - *Middleware `compression` activo:* Almacena chunks en buffer para gzip, destruyendo la semántica en tiempo real del TTFT/SSE.
  - *`axios` con adaptadores antiguos:* Menor control granular de cancelación de streams frente a `undici`/`fetch` nativo de Node 20.
- **Consecuencias:** Paridad exacta de flujo SSE con Spring Boot, prevención de fugas de sockets ante saturación y medición precisa de ELL.

---

## ADR-005: Contenedor Proxy `tc netem` Dedicado para Escenario 3 (Portabilidad Windows/Linux)

- **Estado:** Aceptada
- **Requerimientos relacionados:** `RF-BENCH-03`, `RNF-REP-02`
- **Contexto:** El Escenario 3 exige inyectar **jitter de red (+30 ms con distribución normal)** y **2% de pérdida de paquetes** mediante Linux `tc netem` en los niveles de 100, 200 y 400 usuarios. Ejecutar `tc` directamente sobre el host Windows no es viable, y aplicarlo dentro del contenedor SUT requeriría otorgarle privilegios `--cap-add=NET_ADMIN` y modificar su entorno de red.
- **Decisión:** Introducir un contenedor ligero Linux (`netem-proxy`, basado en Alpine/Debian + `iproute2` + proxy HTTP inverso sin buffering en Go o HAProxy/Nginx sin buffering) con `--cap-add=NET_ADMIN`, aplicando la disciplina de cola únicamente en su interfaz virtual:
  ```bash
  tc qdisc add dev eth0 root netem delay 30ms 10ms distribution normal loss 2%
  ```
  El tráfico de k6 en el Escenario 3 atraviesa `netem-proxy` hacia el SUT, sin tocar el tráfico de scraping de Prometheus ni el contenedor SUT.
- **Alternativas descartadas:**
  - *Ejecutar `tc netem` dentro del contenedor SUT:* Mezcla herramientas administrativas en la imagen evaluada y afecta también el scraping de `/metrics` o `/actuator/prometheus`.
  - *Simular latencia dentro de k6:* No reproduce retransmisiones TCP reales ni retención pasiva de sockets en el kernel del servidor.
- **Consecuencias:** Funciona de manera idéntica en Windows + Docker Desktop (WSL2) y en el servidor Ubuntu de la UPSE, preservando la integridad de la telemetría.

---

## ADR-006: Vector de Consulta de 384 Dimensiones en Payload + Seed Determinista

- **Estado:** Aceptada
- **Requerimientos relacionados:** `RF-RAG-02`, `RNF-PAR-01`, `RNF-REP-01`
- **Contexto:** El anteproyecto señala explícitamente como posibles causas de degradación la consulta vectorial en Qdrant y el *parsing*/serialización de JSON y *arrays* densos de *embeddings* en el hilo principal (`§ 1.2.3` y Anexo 1). Si se agregara un servicio externo de cálculo de embeddings en Python/ONNX en tiempo de corrida, ese modelo introduciría su propio cuello de botella y ocultaría las diferencias entre `SB-PT`, `SB-VT` y `EXP-EL`.
- **Decisión:**
  1. Precalcular un corpus determinista (`seed = 2026`) de **1.000 fragmentos HSK1** con vectores normalizados de **384 dimensiones** (estándar `all-MiniLM-L6-v2`) cargados en Qdrant.
  2. Incluir el campo `query_vector` (array de 384 flotantes) en el JSON de entrada de `POST /api/chat/stream` desde un catálogo pregenerado de 50 consultas HSK1 en k6.
- **Alternativas descartadas:**
  - *Microservicio de embeddings en vivo:* Desplazaría el cuello de botella hacia la inferencia del *bi-encoder* en CPU, reduciendo la sensibilidad del experimento sobre el modelo de concurrencia del backend.
  - *Solo enviar texto sin vector:* Eliminaría la carga real de deserialización JSON de arreglos densos que estresa tanto a Jackson (JVM) como a V8 (`JSON.parse` en Node.js).
- **Consecuencias:** Mantiene el tiempo de Qdrant estable en sub-milisegundos/pocos milisegundos mientras somete a ambos backends a un *parsing* JSON realista de vectores de 384 dimensiones.
