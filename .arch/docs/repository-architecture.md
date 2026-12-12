# Architecture — Digital-Twin-Pix

Generated automatically by Joinlet from repository manifests, imports and documents. Semantic coverage is partial; review inferred behavior.

## Project context

MVP academico de gêmeo digital para monitoramento e mitigacao de degradacao operacional em sistema transacional inspirado no ecossistema do Pix.

Demonstrar, em ambiente experimental reproduzivel, como um gêmeo digital pode observar o estado operacional de um sistema sob pico de carga, detectar risco e recomendar ou aplicar mitigacao.

Source: `README.md`

## Modules

- directory — `services/directory`
- digital-twin — `services/digital-twin`
- processing-core — `services/processing-core`
- scripts — `scripts`
- api-gateway — `services/api-gateway`
- tools — `tools`

## Detected technologies

Identified from module manifests, imports and file types. The icon highlights the primary technology; data dependencies do not prove that a deployed service exists.

### scripts — `scripts`

- **Python** (icon): `scripts/analyze_results.py:1`, `scripts/compare_runs.py:1`, `scripts/run_experiment.py:1`

### api-gateway — `services/api-gateway`

- **Java** (icon): `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/ApiGatewayApplication.java:1`, `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/HealthController.java:1`, `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:1`, `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionRequest.java:1`, `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionResponse.java:1`
- **Docker**: `services/api-gateway/Dockerfile:1`

### digital-twin — `services/digital-twin`

- **FastAPI** (icon): `services/digital-twin/main.py:6`
- **Python**: `services/digital-twin/alert_store.py:1`, `services/digital-twin/health_engine.py:1`, `services/digital-twin/main.py:1`, `services/digital-twin/metrics_collector.py:1`, `services/digital-twin/mitigation.py:1`
- **Docker**: `services/digital-twin/Dockerfile:1`

### directory — `services/directory`

- **Java** (icon): `services/directory/src/main/java/br/ufrj/cos/twin/directory/DirectoryApplication.java:1`, `services/directory/src/main/java/br/ufrj/cos/twin/directory/DirectoryExperimentSettings.java:1`, `services/directory/src/main/java/br/ufrj/cos/twin/directory/HealthController.java:1`, `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyController.java:1`, `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyLookupResponse.java:1`
- **Docker**: `services/directory/Dockerfile:1`

### processing-core — `services/processing-core`

- **Java** (icon): `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/HealthController.java:1`, `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessingCoreApplication.java:1`, `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessingExperimentSettings.java:1`, `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessRequest.java:1`, `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessResponse.java:1`
- **Docker**: `services/processing-core/Dockerfile:1`

### tools — `tools`

- **JavaScript** (icon): `tools/load-generator/script.js:1`

## Dependencies by module

Static code import relationships. A library alone does not establish an architectural service. Type-only, test, fixture and build imports are outside the main map and listed separately below.

### scripts

`scripts`

#### Production (static imports)

- argparse — `scripts/analyze_results.py:2`
- csv — `scripts/analyze_results.py:3`
- datetime — `scripts/analyze_results.py:7`
- hashlib — `scripts/run_experiment.py:3`
- socket — `scripts/run_experiment.py:6`
- subprocess — `scripts/run_experiment.py:7`
- tempfile — `scripts/run_experiment.py:9`
- time — `scripts/run_experiment.py:10`
- urllib — `scripts/run_experiment.py:11`
- uuid — `scripts/run_experiment.py:13`

### api-gateway

`services/api-gateway`

No recognized imports outside the module.

#### Unresolved references

- org.springframework.boot.SpringApplication — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/ApiGatewayApplication.java:3`
- org.springframework.boot.autoconfigure.SpringBootApplication — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/ApiGatewayApplication.java:4`
- org.springframework.web.bind.annotation.GetMapping — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/HealthController.java:3`
- org.springframework.web.bind.annotation.RestController — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/HealthController.java:4`
- java.util.Map — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/HealthController.java:5`
- io.micrometer.core.instrument.Counter — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:3`
- io.micrometer.core.instrument.MeterRegistry — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:4`
- io.micrometer.core.instrument.Timer — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:5`
- org.slf4j.Logger — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:6`
- org.slf4j.LoggerFactory — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:7`
- org.springframework.beans.factory.annotation.Value — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:8`
- org.springframework.http.ResponseEntity — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:9`
- org.springframework.web.bind.annotation.PostMapping — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:10`
- org.springframework.web.bind.annotation.RequestBody — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:11`
- org.springframework.web.bind.annotation.RestController — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:12`
- org.springframework.web.client.RestClient — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:13`
- org.springframework.web.client.RestClientResponseException — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:14`
- java.util.Map — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java:16`
- java.math.BigDecimal — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionRequest.java:3`
- java.math.BigDecimal — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionResponse.java:3`
- java.time.Instant — `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionResponse.java:4`

### digital-twin

`services/digital-twin`

#### Production (static imports)

- contextlib — `services/digital-twin/main.py:4`
- datetime — `services/digital-twin/health_engine.py:3`
- enum — `services/digital-twin/mitigation.py:5`
- fastapi — `services/digital-twin/main.py:6`
- httpx — `services/digital-twin/metrics_collector.py:5`
- logging — `services/digital-twin/health_engine.py:1`
- prometheus_client — `services/digital-twin/main.py:7`
- starlette — `services/digital-twin/main.py:8`

### directory

`services/directory`

No recognized imports outside the module.

#### Unresolved references

- org.springframework.boot.SpringApplication — `services/directory/src/main/java/br/ufrj/cos/twin/directory/DirectoryApplication.java:3`
- org.springframework.boot.autoconfigure.SpringBootApplication — `services/directory/src/main/java/br/ufrj/cos/twin/directory/DirectoryApplication.java:4`
- org.springframework.beans.factory.annotation.Value — `services/directory/src/main/java/br/ufrj/cos/twin/directory/DirectoryExperimentSettings.java:3`
- org.springframework.stereotype.Component — `services/directory/src/main/java/br/ufrj/cos/twin/directory/DirectoryExperimentSettings.java:4`
- org.springframework.web.bind.annotation.GetMapping — `services/directory/src/main/java/br/ufrj/cos/twin/directory/HealthController.java:3`
- org.springframework.web.bind.annotation.RestController — `services/directory/src/main/java/br/ufrj/cos/twin/directory/HealthController.java:4`
- java.util.Map — `services/directory/src/main/java/br/ufrj/cos/twin/directory/HealthController.java:5`
- io.micrometer.core.instrument.Counter — `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyController.java:3`
- io.micrometer.core.instrument.MeterRegistry — `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyController.java:4`
- io.micrometer.core.instrument.Timer — `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyController.java:5`
- org.slf4j.Logger — `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyController.java:6`
- org.slf4j.LoggerFactory — `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyController.java:7`
- org.springframework.http.ResponseEntity — `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyController.java:8`
- org.springframework.web.bind.annotation.GetMapping — `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyController.java:9`
- org.springframework.web.bind.annotation.PathVariable — `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyController.java:10`
- org.springframework.web.bind.annotation.RestController — `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyController.java:11`
- java.util.Map — `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyController.java:13`
- java.util.concurrent.ThreadLocalRandom — `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyController.java:14`

### processing-core

`services/processing-core`

No recognized imports outside the module.

#### Unresolved references

- org.springframework.web.bind.annotation.GetMapping — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/HealthController.java:3`
- org.springframework.web.bind.annotation.RestController — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/HealthController.java:4`
- java.util.Map — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/HealthController.java:5`
- org.springframework.boot.SpringApplication — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessingCoreApplication.java:3`
- org.springframework.boot.autoconfigure.SpringBootApplication — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessingCoreApplication.java:4`
- org.springframework.beans.factory.annotation.Value — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessingExperimentSettings.java:3`
- org.springframework.stereotype.Component — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessingExperimentSettings.java:4`
- java.math.BigDecimal — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessRequest.java:3`
- java.math.BigDecimal — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessResponse.java:3`
- java.time.Instant — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessResponse.java:4`
- jakarta.persistence — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/Transaction.java:3`
- java.math.BigDecimal — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/Transaction.java:4`
- java.time.Instant — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/Transaction.java:5`
- io.micrometer.core.instrument.Counter — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:3`
- io.micrometer.core.instrument.Gauge — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:4`
- io.micrometer.core.instrument.MeterRegistry — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:5`
- io.micrometer.core.instrument.Timer — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:6`
- org.slf4j.Logger — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:7`
- org.slf4j.LoggerFactory — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:8`
- org.springframework.http.ResponseEntity — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:9`
- org.springframework.web.bind.annotation.PostMapping — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:10`
- org.springframework.web.bind.annotation.RequestBody — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:11`
- org.springframework.web.bind.annotation.RestController — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:12`
- java.util.Map — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:14`
- java.util.concurrent.Semaphore — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:15`
- java.util.concurrent.ThreadLocalRandom — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:16`
- java.util.concurrent.TimeUnit — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:17`
- java.util.concurrent.atomic.AtomicInteger — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java:18`
- org.springframework.data.jpa.repository.JpaRepository — `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionRepository.java:3`

### tools

`tools`

#### Production (static imports)

- k6 — `tools/load-generator/script.js:1`

## Source documentation

- docs/arquitetura.md
- docs/cenarios-experimentais.md
- docs/componentes.md
- docs/contexto-negocio.md
- docs/contratos-http-task-02.md
- docs/execucao-experimentos.md
- docs/metricas.md
- docs/processos.md
- docs/resultados.md
- prompts/checagem-conformidade.md
- prompts/executar-experimentos.md
- prompts/gerar-arquitetura.md
- prompts/implementar-componente.md
- prompts/prompt-mestre.md
- prompts/revisar-codigo.md
- README.md
- results/analysis/20260406T014554Z/report.md
- results/analysis/20260406T014554Z/scenarios/cenario-01-operacao-normal/report.md
- results/analysis/20260406T014623Z/report.md
- results/analysis/20260406T014623Z/scenarios/cenario-01-operacao-normal/report.md
- results/analysis/validation-check-abs/report.md
- results/analysis/validation-check-abs/scenarios/cenario-01-operacao-normal/report.md
- results/analysis/validation-check/report.md
- results/analysis/validation-check/scenarios/cenario-01-operacao-normal/report.md
- tasks/00-regras-gerais.md
- tasks/01-bootstrap-repositorio.md
- tasks/02-fluxo-transacional-minimo.md
- tasks/03-observabilidade.md
- tasks/04-twin-core.md
- tasks/05-mitigacao.md
- tasks/06-cenarios-experimentais.md
- tasks/07-analise-de-resultados.md
