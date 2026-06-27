# AI Inference Gateway

## Project Goal

A Go gateway that manages text, vision, audio, embedding, image generation, and classification models behind a single API.

## Expected Output

An independent capability that can be used as a product service and has a clear API/CLI, quality metrics, observability, and documentation.

## Suggested API / CLI

```text
POST /v1/text/generate
POST /v1/vision/analyze
POST /v1/audio/transcribe
POST /v1/embeddings
POST /v1/image/generate
POST /v1/classify
GET  /v1/models
GET  /metrics
```

## Capabilities

```text
API Key, Rate Limit, Quota, Model Routing, Fallback, Streaming, Timeout, Retry, Token Usage, Cost Tracking, Prometheus Metrics, OpenTelemetry Trace
```

## Technology Roles

```text
Go: gateway, streaming, router, middleware, metrics.
Python/HF: inference adapters and model clients.
```

## Milestones

1. Design input and output contracts
2. Build a mock or local-first version
3. Connect to a model or inference service
4. Add queueing, retry, and timeout handling
5. Add metrics and tracing
6. Define an eval dataset and quality metrics
7. Document deployment and the next-version backlog

## Definition of Done

- The main flow runs end-to-end.
- Sample requests and responses are documented.
- Errors, timeouts, and fallbacks are designed.
- Quality, latency, and cost are measurable.
- The project README explains the architecture decisions.
