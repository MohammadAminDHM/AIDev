# AI Data Engine / Dataset Factory

## Project Goal

A dataset factory for ingestion, cleaning, deduplication, labeling, synthetic data, versioning, and eval dataset creation.

## Expected Output

An independent capability that can be used as a product service and has a clear API/CLI, quality metrics, observability, and documentation.

## Suggested API / CLI

```text
POST /v1/datasets
POST /v1/datasets/{id}/versions
POST /v1/datasets/{id}/clean
POST /v1/datasets/{id}/export
```

## Capabilities

```text
Raw Data Ingestion, Cleaning, Deduplication, PII Redaction, Labeling Workflow, Synthetic Data Generation, Dataset Versioning, Train/Val/Test Split, Push to HF Hub, Eval Dataset Creation
```

## Technology Roles

```text
Go: dataset API, workflow, metadata, audit.
Python/HF: cleaning, transforms, dataset cards, Hub publishing, evaluation splits.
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
