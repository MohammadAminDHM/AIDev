# AI Data Engine / Dataset Factory

## هدف پروژه

کارخانه دیتاست برای ingestion، cleaning، deduplication، labeling، synthetic data، versioning و eval dataset creation.

## خروجی مورد انتظار

یک capability مستقل که بتواند به عنوان سرویس محصولی استفاده شود و API/CLI مشخص، معیارهای کیفیت، observability و مستندات داشته باشد.

## API / CLI پیشنهادی

```text
POST /v1/datasets
POST /v1/datasets/{id}/versions
POST /v1/datasets/{id}/clean
POST /v1/datasets/{id}/export
```

## قابلیت‌ها

```text
Raw Data Ingestion, Cleaning, Deduplication, PII Redaction, Labeling Workflow, Synthetic Data Generation, Dataset Versioning, Train/Val/Test Split, Push to HF Hub, Eval Dataset Creation
```

## نقش تکنولوژی‌ها

```text
Go: dataset API، workflow، metadata، audit.
Python/HF: cleaning، transforms، dataset cards، push to hub، evaluation splits.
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
