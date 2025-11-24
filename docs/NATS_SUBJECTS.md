# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-compliance-reporter.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-compliance-reporter.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-compliance-reporter.state.mcp.create` - Criação de novo MCP
- `mcp-compliance-reporter.state.mcp.update` - Atualização de MCP existente
- `mcp-compliance-reporter.state.mcp.delete` - Exclusão de MCP
- `mcp-compliance-reporter.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-compliance-reporter.state.events.>` - Todos os eventos de estado
- `mcp-compliance-reporter.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-compliance-reporter.state.events.template` - Eventos relacionados a templates
- `mcp-compliance-reporter.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-compliance-reporter.state.cache.invalidate` - Invalidação de cache
- `mcp-compliance-reporter.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-compliance-reporter.mcp.generate` - Geração de projeto MCP
- `mcp-compliance-reporter.mcp.validate` - Validação de projeto MCP
- `mcp-compliance-reporter.mcp.deploy` - Deploy de projeto MCP
- `mcp-compliance-reporter.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-compliance-reporter.mcp.handlers.>` - Todos os handlers MCP
- `mcp-compliance-reporter.mcp.handlers.tools` - Handlers de tools
- `mcp-compliance-reporter.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-compliance-reporter.ai.chat` - Requisições de chat
- `mcp-compliance-reporter.ai.rag` - Operações de RAG
- `mcp-compliance-reporter.ai.memory` - Operações de memória
- `mcp-compliance-reporter.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-compliance-reporter.ai.models.>` - Operações com modelos
- `mcp-compliance-reporter.ai.models.load` - Carregamento de modelo
- `mcp-compliance-reporter.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-compliance-reporter.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-compliance-reporter.infrastructure.storage.>` - Operações de storage
- `mcp-compliance-reporter.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-compliance-reporter.services.orchestration.>` - Operações de orquestração
- `mcp-compliance-reporter.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-compliance-reporter.monitoring.metrics.>` - Publicação de métricas
- `mcp-compliance-reporter.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-compliance-reporter.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-compliance-reporter.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-compliance-reporter.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-compliance-reporter.<componente>.<evento>` ou `mcp-compliance-reporter.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-compliance-reporter-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-compliance-reporter.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-compliance-reporter.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-compliance-reporter.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-compliance-reporter.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

