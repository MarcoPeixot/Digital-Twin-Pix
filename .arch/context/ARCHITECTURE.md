# Arquitetura — Digital-Twin-Pix

> Gerado pelo Joinlet a partir de `.arch/`. Não edite à mão: mude os diagramas e os documentos no Joinlet e este arquivo se atualiza.

Cada diagrama traz o código JSON do Joinlet, que é a fonte da verdade, seguido das tabelas de componentes e conexões e de trechos dos documentos ligados aos componentes.

## Diagramas

- [Overview — Digital-Twin-Pix](diagrams/repository.md) — 24 componentes, 19 conexões

## Overview — Digital-Twin-Pix

`.arch/diagrams/repository.strukt.json` · 24 componentes, 19 conexões

```json
{
  "$schema": "./strukt.schema.json",
  "version": 1,
  "style": {
    "direction": "down",
    "styleMode": "plain"
  },
  "nodes": [
    {
      "id": "repo_8d811517fc4d9f",
      "label": "argparse",
      "presentation": "card",
      "icon": "plug",
      "description": "argparse"
    },
    {
      "id": "repo_4e86cdef31d045",
      "label": "contextlib",
      "presentation": "card",
      "icon": "plug",
      "description": "contextlib"
    },
    {
      "id": "repo_04b34059d20f4c",
      "label": "csv",
      "presentation": "card",
      "icon": "plug",
      "description": "csv"
    },
    {
      "id": "repo_80558938f1d193",
      "label": "datetime",
      "presentation": "card",
      "icon": "plug",
      "description": "datetime"
    },
    {
      "id": "repo_f258b2ff05e6ce",
      "label": "enum",
      "presentation": "card",
      "icon": "plug",
      "description": "enum"
    },
    {
      "id": "repo_3b6b3187aafe2d",
      "label": "fastapi",
      "presentation": "card",
      "icon": "si:fastapi",
      "tech": "FastAPI",
      "description": "fastapi · FastAPI"
    },
    {
      "id": "repo_228b92be80cca4",
      "label": "hashlib",
      "presentation": "card",
      "icon": "plug",
      "description": "hashlib"
    },
    {
      "id": "repo_6b4f96c2fb39e9",
      "label": "httpx",
      "presentation": "card",
      "icon": "plug",
      "description": "httpx"
    },
    {
      "id": "repo_ac1f18a5b5f4a6",
      "label": "k6",
      "presentation": "card",
      "icon": "plug",
      "description": "k6"
    },
    {
      "id": "repo_912efec0cf0391",
      "label": "logging",
      "presentation": "card",
      "icon": "plug",
      "description": "logging"
    },
    {
      "id": "repo_325094c193669b",
      "label": "prometheus_client",
      "presentation": "card",
      "icon": "plug",
      "description": "prometheus_client"
    },
    {
      "id": "repo_8c5967fd8486f3",
      "label": "scripts",
      "presentation": "card",
      "icon": "si:python",
      "tech": "Python",
      "description": "scripts · scripts · Python"
    },
    {
      "id": "repo_d08e1ef517564f",
      "label": "api-gateway",
      "presentation": "card",
      "icon": "si:openjdk",
      "tech": "Java · Docker",
      "description": "api-gateway · services/api-gateway · Java · Docker"
    },
    {
      "id": "repo_5ea8d3832eb84c",
      "label": "digital-twin",
      "presentation": "card",
      "icon": "si:fastapi",
      "tech": "FastAPI · Python",
      "description": "digital-twin · services/digital-twin · FastAPI · Python · Docker"
    },
    {
      "id": "repo_2fcd34cef6857e",
      "label": "directory",
      "presentation": "card",
      "icon": "si:openjdk",
      "tech": "Java · Docker",
      "description": "directory · services/directory · Java · Docker"
    },
    {
      "id": "repo_81b842e84ca987",
      "label": "processing-core",
      "presentation": "card",
      "icon": "si:openjdk",
      "tech": "Java · Docker",
      "description": "processing-core · services/processing-core · Java · Docker"
    },
    {
      "id": "repo_020e343a635897",
      "label": "socket",
      "presentation": "card",
      "icon": "plug",
      "description": "socket"
    },
    {
      "id": "repo_85405a409970fd",
      "label": "starlette",
      "presentation": "card",
      "icon": "plug",
      "description": "starlette"
    },
    {
      "id": "repo_72f088cd3e751b",
      "label": "subprocess",
      "presentation": "card",
      "icon": "plug",
      "description": "subprocess"
    },
    {
      "id": "repo_b6e874a3c0512e",
      "label": "tempfile",
      "presentation": "card",
      "icon": "plug",
      "description": "tempfile"
    },
    {
      "id": "repo_842edb2cdf4821",
      "label": "time",
      "presentation": "card",
      "icon": "plug",
      "description": "time"
    },
    {
      "id": "repo_f9d35d43770d39",
      "label": "tools",
      "presentation": "card",
      "icon": "si:javascript",
      "tech": "JavaScript",
      "description": "tools · tools · JavaScript"
    },
    {
      "id": "repo_face2e61d73540",
      "label": "urllib",
      "presentation": "card",
      "icon": "plug",
      "description": "urllib"
    },
    {
      "id": "repo_9c10246fbced5f",
      "label": "uuid",
      "presentation": "card",
      "icon": "plug",
      "description": "uuid"
    }
  ],
  "connections": [
    {
      "from": "repo_8c5967fd8486f3",
      "to": "repo_020e343a635897",
      "label": "imports"
    },
    {
      "from": "repo_8c5967fd8486f3",
      "to": "repo_04b34059d20f4c",
      "label": "imports"
    },
    {
      "from": "repo_8c5967fd8486f3",
      "to": "repo_228b92be80cca4",
      "label": "imports"
    },
    {
      "from": "repo_8c5967fd8486f3",
      "to": "repo_72f088cd3e751b",
      "label": "imports"
    },
    {
      "from": "repo_8c5967fd8486f3",
      "to": "repo_80558938f1d193",
      "label": "imports"
    },
    {
      "from": "repo_8c5967fd8486f3",
      "to": "repo_842edb2cdf4821",
      "label": "imports"
    },
    {
      "from": "repo_8c5967fd8486f3",
      "to": "repo_8d811517fc4d9f",
      "label": "imports"
    },
    {
      "from": "repo_8c5967fd8486f3",
      "to": "repo_9c10246fbced5f",
      "label": "imports"
    },
    {
      "from": "repo_8c5967fd8486f3",
      "to": "repo_b6e874a3c0512e",
      "label": "imports"
    },
    {
      "from": "repo_8c5967fd8486f3",
      "to": "repo_face2e61d73540",
      "label": "imports"
    },
    {
      "from": "repo_5ea8d3832eb84c",
      "to": "repo_325094c193669b",
      "label": "imports"
    },
    {
      "from": "repo_5ea8d3832eb84c",
      "to": "repo_3b6b3187aafe2d",
      "label": "imports"
    },
    {
      "from": "repo_5ea8d3832eb84c",
      "to": "repo_4e86cdef31d045",
      "label": "imports"
    },
    {
      "from": "repo_5ea8d3832eb84c",
      "to": "repo_6b4f96c2fb39e9",
      "label": "imports"
    },
    {
      "from": "repo_5ea8d3832eb84c",
      "to": "repo_80558938f1d193",
      "label": "imports"
    },
    {
      "from": "repo_5ea8d3832eb84c",
      "to": "repo_85405a409970fd",
      "label": "imports"
    },
    {
      "from": "repo_5ea8d3832eb84c",
      "to": "repo_912efec0cf0391",
      "label": "imports"
    },
    {
      "from": "repo_5ea8d3832eb84c",
      "to": "repo_f258b2ff05e6ce",
      "label": "imports"
    },
    {
      "from": "repo_f9d35d43770d39",
      "to": "repo_ac1f18a5b5f4a6",
      "label": "imports"
    }
  ]
}
```

### Componentes

| Componente | Tipo | Tecnologia | Descrição | Grupo |
| --- | --- | --- | --- | --- |
| argparse (`repo_8d811517fc4d9f`) | nó | — | argparse | — |
| contextlib (`repo_4e86cdef31d045`) | nó | — | contextlib | — |
| csv (`repo_04b34059d20f4c`) | nó | — | csv | — |
| datetime (`repo_80558938f1d193`) | nó | — | datetime | — |
| enum (`repo_f258b2ff05e6ce`) | nó | — | enum | — |
| fastapi (`repo_3b6b3187aafe2d`) | nó | FastAPI | fastapi · FastAPI | — |
| hashlib (`repo_228b92be80cca4`) | nó | — | hashlib | — |
| httpx (`repo_6b4f96c2fb39e9`) | nó | — | httpx | — |
| k6 (`repo_ac1f18a5b5f4a6`) | nó | — | k6 | — |
| logging (`repo_912efec0cf0391`) | nó | — | logging | — |
| prometheus\_client (`repo_325094c193669b`) | nó | — | prometheus\_client | — |
| scripts (`repo_8c5967fd8486f3`) | nó | Python | scripts · scripts · Python | — |
| api-gateway (`repo_d08e1ef517564f`) | nó | Java · Docker | api-gateway · services/api-gateway · Java · Docker | — |
| digital-twin (`repo_5ea8d3832eb84c`) | nó | FastAPI · Python | digital-twin · services/digital-twin · FastAPI · Python · Docker | — |
| directory (`repo_2fcd34cef6857e`) | nó | Java · Docker | directory · services/directory · Java · Docker | — |
| processing-core (`repo_81b842e84ca987`) | nó | Java · Docker | processing-core · services/processing-core · Java · Docker | — |
| socket (`repo_020e343a635897`) | nó | — | socket | — |
| starlette (`repo_85405a409970fd`) | nó | — | starlette | — |
| subprocess (`repo_72f088cd3e751b`) | nó | — | subprocess | — |
| tempfile (`repo_b6e874a3c0512e`) | nó | — | tempfile | — |
| time (`repo_842edb2cdf4821`) | nó | — | time | — |
| tools (`repo_f9d35d43770d39`) | nó | JavaScript | tools · tools · JavaScript | — |
| urllib (`repo_face2e61d73540`) | nó | — | urllib | — |
| uuid (`repo_9c10246fbced5f`) | nó | — | uuid | — |

### Evidências no código

- `edge:repo_5ea8d3832eb84c→repo_325094c193669b`: `services/digital-twin/main.py#L7` — trecho esperado: `prometheus_client`
- `edge:repo_5ea8d3832eb84c→repo_3b6b3187aafe2d`: `services/digital-twin/main.py#L6` — trecho esperado: `fastapi`
- `edge:repo_5ea8d3832eb84c→repo_4e86cdef31d045`: `services/digital-twin/main.py#L4` — trecho esperado: `contextlib`
- `edge:repo_5ea8d3832eb84c→repo_6b4f96c2fb39e9`: `services/digital-twin/metrics_collector.py#L5` — trecho esperado: `httpx`
- `edge:repo_5ea8d3832eb84c→repo_80558938f1d193`: `services/digital-twin/health_engine.py#L3` — trecho esperado: `datetime`
- `edge:repo_5ea8d3832eb84c→repo_85405a409970fd`: `services/digital-twin/main.py#L8` — trecho esperado: `starlette.responses`
- `edge:repo_5ea8d3832eb84c→repo_912efec0cf0391`: `services/digital-twin/health_engine.py#L1` — trecho esperado: `logging`
- `edge:repo_5ea8d3832eb84c→repo_f258b2ff05e6ce`: `services/digital-twin/mitigation.py#L5` — trecho esperado: `enum`
- `edge:repo_8c5967fd8486f3→repo_020e343a635897`: `scripts/run_experiment.py#L6` — trecho esperado: `socket`
- `edge:repo_8c5967fd8486f3→repo_04b34059d20f4c`: `scripts/analyze_results.py#L3` — trecho esperado: `csv`
- `edge:repo_8c5967fd8486f3→repo_228b92be80cca4`: `scripts/run_experiment.py#L3` — trecho esperado: `hashlib`
- `edge:repo_8c5967fd8486f3→repo_72f088cd3e751b`: `scripts/run_experiment.py#L7` — trecho esperado: `subprocess`
- `edge:repo_8c5967fd8486f3→repo_80558938f1d193`: `scripts/analyze_results.py#L7` — trecho esperado: `datetime`
- `edge:repo_8c5967fd8486f3→repo_842edb2cdf4821`: `scripts/run_experiment.py#L10` — trecho esperado: `time`
- `edge:repo_8c5967fd8486f3→repo_8d811517fc4d9f`: `scripts/analyze_results.py#L2` — trecho esperado: `argparse`
- `edge:repo_8c5967fd8486f3→repo_9c10246fbced5f`: `scripts/run_experiment.py#L13` — trecho esperado: `uuid`
- `edge:repo_8c5967fd8486f3→repo_b6e874a3c0512e`: `scripts/run_experiment.py#L9` — trecho esperado: `tempfile`
- `edge:repo_8c5967fd8486f3→repo_face2e61d73540`: `scripts/run_experiment.py#L11` — trecho esperado: `urllib.parse`
- `edge:repo_f9d35d43770d39→repo_ac1f18a5b5f4a6`: `tools/load-generator/script.js#L1` — trecho esperado: `'k6/http'`
- `repo_020e343a635897`: `scripts/run_experiment.py#L6` — trecho esperado: `socket`
- `repo_04b34059d20f4c`: `scripts/analyze_results.py#L3` — trecho esperado: `csv`
- `repo_228b92be80cca4`: `scripts/run_experiment.py#L3` — trecho esperado: `hashlib`
- `repo_2fcd34cef6857e`: `services/directory/Dockerfile#L1` — trecho esperado: `FROM eclipse-temurin:21-jdk-alpine AS build`
- `repo_2fcd34cef6857e`: `services/directory/src/main/java/br/ufrj/cos/twin/directory/DirectoryApplication.java#L1` — trecho esperado: `package br.ufrj.cos.twin.directory;`
- `repo_2fcd34cef6857e`: `services/directory/src/main/java/br/ufrj/cos/twin/directory/DirectoryExperimentSettings.java#L1` — trecho esperado: `package br.ufrj.cos.twin.directory;`
- `repo_2fcd34cef6857e`: `services/directory/src/main/java/br/ufrj/cos/twin/directory/HealthController.java#L1` — trecho esperado: `package br.ufrj.cos.twin.directory;`
- `repo_2fcd34cef6857e`: `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyController.java#L1` — trecho esperado: `package br.ufrj.cos.twin.directory;`
- `repo_2fcd34cef6857e`: `services/directory/src/main/java/br/ufrj/cos/twin/directory/KeyLookupResponse.java#L1` — trecho esperado: `package br.ufrj.cos.twin.directory;`
- `repo_325094c193669b`: `services/digital-twin/main.py#L7` — trecho esperado: `prometheus_client`
- `repo_3b6b3187aafe2d`: `services/digital-twin/main.py#L6` — trecho esperado: `fastapi`
- `repo_4e86cdef31d045`: `services/digital-twin/main.py#L4` — trecho esperado: `contextlib`
- `repo_5ea8d3832eb84c`: `services/digital-twin/alert_store.py#L1` — trecho esperado: `from collections import deque`
- `repo_5ea8d3832eb84c`: `services/digital-twin/Dockerfile#L1` — trecho esperado: `FROM python:3.12-slim`
- `repo_5ea8d3832eb84c`: `services/digital-twin/health_engine.py#L1` — trecho esperado: `import logging`
- `repo_5ea8d3832eb84c`: `services/digital-twin/main.py#L1` — trecho esperado: `import asyncio`
- `repo_5ea8d3832eb84c`: `services/digital-twin/main.py#L6` — trecho esperado: `fastapi`
- `repo_5ea8d3832eb84c`: `services/digital-twin/metrics_collector.py#L1` — trecho esperado: `import logging`
- `repo_5ea8d3832eb84c`: `services/digital-twin/mitigation.py#L1` — trecho esperado: `import logging`
- `repo_5ea8d3832eb84c`: `services/digital-twin/models.py#L1` — trecho esperado: `from dataclasses import dataclass, field`
- `repo_6b4f96c2fb39e9`: `services/digital-twin/metrics_collector.py#L5` — trecho esperado: `httpx`
- `repo_72f088cd3e751b`: `scripts/run_experiment.py#L7` — trecho esperado: `subprocess`
- `repo_80558938f1d193`: `scripts/analyze_results.py#L7` — trecho esperado: `datetime`
- `repo_80558938f1d193`: `scripts/run_experiment.py#L14` — trecho esperado: `datetime`
- `repo_80558938f1d193`: `services/digital-twin/health_engine.py#L3` — trecho esperado: `datetime`
- `repo_80558938f1d193`: `services/digital-twin/metrics_collector.py#L2` — trecho esperado: `datetime`
- `repo_80558938f1d193`: `services/digital-twin/mitigation.py#L3` — trecho esperado: `datetime`
- `repo_80558938f1d193`: `services/digital-twin/models.py#L2` — trecho esperado: `datetime`
- `repo_81b842e84ca987`: `services/processing-core/Dockerfile#L1` — trecho esperado: `FROM eclipse-temurin:21-jdk-alpine AS build`
- `repo_81b842e84ca987`: `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/HealthController.java#L1` — trecho esperado: `package br.ufrj.cos.twin.processingcore;`
- `repo_81b842e84ca987`: `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessingCoreApplication.java#L1` — trecho esperado: `package br.ufrj.cos.twin.processingcore;`
- `repo_81b842e84ca987`: `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessingExperimentSettings.java#L1` — trecho esperado: `package br.ufrj.cos.twin.processingcore;`
- `repo_81b842e84ca987`: `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessRequest.java#L1` — trecho esperado: `package br.ufrj.cos.twin.processingcore;`
- `repo_81b842e84ca987`: `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/ProcessResponse.java#L1` — trecho esperado: `package br.ufrj.cos.twin.processingcore;`
- `repo_81b842e84ca987`: `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/Transaction.java#L1` — trecho esperado: `package br.ufrj.cos.twin.processingcore;`
- `repo_81b842e84ca987`: `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionController.java#L1` — trecho esperado: `package br.ufrj.cos.twin.processingcore;`
- `repo_81b842e84ca987`: `services/processing-core/src/main/java/br/ufrj/cos/twin/processingcore/TransactionRepository.java#L1` — trecho esperado: `package br.ufrj.cos.twin.processingcore;`
- `repo_842edb2cdf4821`: `scripts/run_experiment.py#L10` — trecho esperado: `time`
- `repo_85405a409970fd`: `services/digital-twin/main.py#L8` — trecho esperado: `starlette.responses`
- `repo_8c5967fd8486f3`: `scripts/analyze_results.py#L1` — trecho esperado: `#!/usr/bin/env python3`
- `repo_8c5967fd8486f3`: `scripts/compare_runs.py#L1` — trecho esperado: `#!/usr/bin/env python3`
- `repo_8c5967fd8486f3`: `scripts/run_experiment.py#L1` — trecho esperado: `#!/usr/bin/env python3`
- `repo_8d811517fc4d9f`: `scripts/analyze_results.py#L2` — trecho esperado: `argparse`
- `repo_8d811517fc4d9f`: `scripts/compare_runs.py#L2` — trecho esperado: `argparse`
- `repo_8d811517fc4d9f`: `scripts/run_experiment.py#L2` — trecho esperado: `argparse`
- `repo_912efec0cf0391`: `services/digital-twin/health_engine.py#L1` — trecho esperado: `logging`
- `repo_912efec0cf0391`: `services/digital-twin/main.py#L2` — trecho esperado: `logging`
- `repo_912efec0cf0391`: `services/digital-twin/metrics_collector.py#L1` — trecho esperado: `logging`
- `repo_912efec0cf0391`: `services/digital-twin/mitigation.py#L1` — trecho esperado: `logging`
- `repo_9c10246fbced5f`: `scripts/run_experiment.py#L13` — trecho esperado: `uuid`
- `repo_ac1f18a5b5f4a6`: `tools/load-generator/script.js#L1` — trecho esperado: `'k6/http'`
- `repo_ac1f18a5b5f4a6`: `tools/load-generator/script.js#L2` — trecho esperado: `'k6'`
- `repo_b6e874a3c0512e`: `scripts/run_experiment.py#L9` — trecho esperado: `tempfile`
- `repo_d08e1ef517564f`: `services/api-gateway/Dockerfile#L1` — trecho esperado: `FROM eclipse-temurin:21-jdk-alpine AS build`
- `repo_d08e1ef517564f`: `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/ApiGatewayApplication.java#L1` — trecho esperado: `package br.ufrj.cos.twin.apigateway;`
- `repo_d08e1ef517564f`: `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/HealthController.java#L1` — trecho esperado: `package br.ufrj.cos.twin.apigateway;`
- `repo_d08e1ef517564f`: `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionController.java#L1` — trecho esperado: `package br.ufrj.cos.twin.apigateway;`
- `repo_d08e1ef517564f`: `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionRequest.java#L1` — trecho esperado: `package br.ufrj.cos.twin.apigateway;`
- `repo_d08e1ef517564f`: `services/api-gateway/src/main/java/br/ufrj/cos/twin/apigateway/TransactionResponse.java#L1` — trecho esperado: `package br.ufrj.cos.twin.apigateway;`
- `repo_f258b2ff05e6ce`: `services/digital-twin/mitigation.py#L5` — trecho esperado: `enum`
- `repo_f258b2ff05e6ce`: `services/digital-twin/models.py#L3` — trecho esperado: `enum`
- `repo_f9d35d43770d39`: `tools/load-generator/script.js#L1` — trecho esperado: `import http from 'k6/http';`
- `repo_face2e61d73540`: `scripts/run_experiment.py#L11` — trecho esperado: `urllib.parse`
- `repo_face2e61d73540`: `scripts/run_experiment.py#L12` — trecho esperado: `urllib.request`

### Conexões

| De | Para | Tipo | Rótulo |
| --- | --- | --- | --- |
| `repo_8c5967fd8486f3` | `repo_020e343a635897` | `>` seta | imports |
| `repo_8c5967fd8486f3` | `repo_04b34059d20f4c` | `>` seta | imports |
| `repo_8c5967fd8486f3` | `repo_228b92be80cca4` | `>` seta | imports |
| `repo_8c5967fd8486f3` | `repo_72f088cd3e751b` | `>` seta | imports |
| `repo_8c5967fd8486f3` | `repo_80558938f1d193` | `>` seta | imports |
| `repo_8c5967fd8486f3` | `repo_842edb2cdf4821` | `>` seta | imports |
| `repo_8c5967fd8486f3` | `repo_8d811517fc4d9f` | `>` seta | imports |
| `repo_8c5967fd8486f3` | `repo_9c10246fbced5f` | `>` seta | imports |
| `repo_8c5967fd8486f3` | `repo_b6e874a3c0512e` | `>` seta | imports |
| `repo_8c5967fd8486f3` | `repo_face2e61d73540` | `>` seta | imports |
| `repo_5ea8d3832eb84c` | `repo_325094c193669b` | `>` seta | imports |
| `repo_5ea8d3832eb84c` | `repo_3b6b3187aafe2d` | `>` seta | imports |
| `repo_5ea8d3832eb84c` | `repo_4e86cdef31d045` | `>` seta | imports |
| `repo_5ea8d3832eb84c` | `repo_6b4f96c2fb39e9` | `>` seta | imports |
| `repo_5ea8d3832eb84c` | `repo_80558938f1d193` | `>` seta | imports |
| `repo_5ea8d3832eb84c` | `repo_85405a409970fd` | `>` seta | imports |
| `repo_5ea8d3832eb84c` | `repo_912efec0cf0391` | `>` seta | imports |
| `repo_5ea8d3832eb84c` | `repo_f258b2ff05e6ce` | `>` seta | imports |
| `repo_f9d35d43770d39` | `repo_ac1f18a5b5f4a6` | `>` seta | imports |

## Documentos

- Projeto — `.arch/docs/projeto.md`
- Arquitetura — `.arch/docs/arquitetura.md`
- Cenarios Experimentais — `.arch/docs/cenarios-experimentais.md`
- Componentes — `.arch/docs/componentes.md`
- Contexto de Negocio — `.arch/docs/contexto-de-negocio.md`
- Contratos HTTP Minimos - Task 02 — `.arch/docs/contratos-http-minimos-task-02.md`
- Execucao de Experimentos — `.arch/docs/execucao-de-experimentos.md`
- Metricas — `.arch/docs/metricas.md`
- Processos — `.arch/docs/processos.md`
- Resultados — `.arch/docs/resultados.md`
- Checagem de Conformidade — `.arch/docs/checagem-de-conformidade.md`
- Executar Experimentos — `.arch/docs/executar-experimentos.md`
- Gerar Arquitetura — `.arch/docs/gerar-arquitetura.md`
- Implementar Componente — `.arch/docs/implementar-componente.md`
- Prompt Mestre — `.arch/docs/prompt-mestre.md`
- Revisar Codigo — `.arch/docs/revisar-codigo.md`
- Analise Final dos Resultados Experimentais — `.arch/docs/analise-final-dos-resultados-experimentais.md`
- Cenario 1 - Operacao normal — `.arch/docs/cenario-1-operacao-normal.md`
- Analise Final dos Resultados Experimentais — `.arch/docs/analise-final-dos-resultados-experimentais-2.md`
- Cenario 1 - Operacao normal — `.arch/docs/cenario-1-operacao-normal-2.md`
- Analise Final dos Resultados Experimentais — `.arch/docs/analise-final-dos-resultados-experimentais-3.md`
- Cenario 1 - Operacao normal — `.arch/docs/cenario-1-operacao-normal-3.md`
- Analise Final dos Resultados Experimentais — `.arch/docs/analise-final-dos-resultados-experimentais-4.md`
- Cenario 1 - Operacao normal — `.arch/docs/cenario-1-operacao-normal-4.md`
- Task 00 - Regras Gerais — `.arch/docs/task-00-regras-gerais.md`
- Task 01 - Bootstrap Repositorio — `.arch/docs/task-01-bootstrap-repositorio.md`
- Task 02 - Fluxo Transacional Minimo — `.arch/docs/task-02-fluxo-transacional-minimo.md`
- Task 03 - Observabilidade — `.arch/docs/task-03-observabilidade.md`
- Task 04 - Twin Core — `.arch/docs/task-04-twin-core.md`
- Task 05 - Mitigacao — `.arch/docs/task-05-mitigacao.md`
- Task 06 - Cenarios Experimentais — `.arch/docs/task-06-cenarios-experimentais.md`
- Task 07 - Analise de Resultados — `.arch/docs/task-07-analise-de-resultados.md`
- Architecture — Digital-Twin-Pix — `.arch/docs/repository-architecture.md`
