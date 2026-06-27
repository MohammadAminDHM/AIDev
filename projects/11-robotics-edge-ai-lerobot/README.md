# Robotics / Edge AI with LeRobot

## هدف پروژه

شاخه high-tech برای real-world robotics، imitation learning، reinforcement learning و تحلیل دیتاست‌های رباتیک.

## خروجی مورد انتظار

یک capability مستقل که بتواند به عنوان سرویس محصولی استفاده شود و API/CLI مشخص، معیارهای کیفیت، observability و مستندات داشته باشد.

## API / CLI پیشنهادی

```text
GET  /v1/robot-datasets
GET  /v1/robot-datasets/{id}/episodes
POST /v1/policies/evaluate
GET  /v1/simulations/logs
```

## قابلیت‌ها

```text
Robot Dataset Viewer, Action Sequence Analysis, Imitation Learning Demo, Policy Evaluation, Simulation Log Viewer
```

## نقش تکنولوژی‌ها

```text
Go: API و visualization backend، metadata service، logs.
Python/HF: LeRobot، imitation learning، policy evaluation، simulation notebooks.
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
