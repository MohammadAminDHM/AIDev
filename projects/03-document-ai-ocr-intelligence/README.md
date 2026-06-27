# Document AI / OCR Intelligence

## هدف پروژه

سیستم پردازش هوشمند سند برای OCR، layout، table extraction، key-value extraction و JSON خروجی.

## خروجی مورد انتظار

یک capability مستقل که بتواند به عنوان سرویس محصولی استفاده شود و API/CLI مشخص، معیارهای کیفیت، observability و مستندات داشته باشد.

## API / CLI پیشنهادی

```text
POST /v1/documents/jobs
GET  /v1/documents/jobs/{id}
POST /v1/documents/extract
GET  /v1/documents/review
```

## قابلیت‌ها

```text
OCR, Layout Detection, Table Extraction, Key-Value Extraction, Document Classification, Signature / Stamp Detection, Field Validation, Fraud Signal Detection, JSON Output
```

## نقش تکنولوژی‌ها

```text
Go: ingestion API، queue، storage، validation service، review workflow، audit log، CRM/ERP integration.
Python/HF: document QA، image-to-text، visual document retrieval، layout-aware models، VLM.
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
