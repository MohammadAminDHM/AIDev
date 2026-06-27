# AI Inference Gateway

## هدف پروژه

یک gateway با Go که مدل‌های text، vision، audio، embedding، image generation و classification را پشت API واحد مدیریت می‌کند.

## خروجی مورد انتظار

یک capability مستقل که بتواند به عنوان سرویس محصولی استفاده شود و API/CLI مشخص، معیارهای کیفیت، observability و مستندات داشته باشد.

## API / CLI پیشنهادی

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

## قابلیت‌ها

```text
API Key, Rate Limit, Quota, Model Routing, Fallback, Streaming, Timeout, Retry, Token Usage, Cost Tracking, Prometheus Metrics, OpenTelemetry Trace
```

## نقش تکنولوژی‌ها

```text
Go: gateway، streaming، router، middleware، metrics.
Python/HF: inference adapters و model clients.
```

## Milestones

1. طراحی contract ورودی و خروجی
2. ساخت نسخه mock یا local-first
3. اتصال به مدل یا سرویس inference
4. اضافه کردن queue، retry و timeout
5. اضافه کردن metrics و tracing
6. تعریف eval dataset و معیارهای کیفیت
7. مستندسازی deployment و backlog نسخه بعدی

## Definition of Done

- flow اصلی end-to-end اجرا شود.
- نمونه request و response مستند باشد.
- خطاها، timeoutها و fallbackها طراحی شده باشند.
- quality، latency و cost قابل اندازه‌گیری باشند.
- README پروژه تصمیم‌های معماری را توضیح دهد.
