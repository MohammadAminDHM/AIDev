# Session 01 — AI Systems Foundation

هدف این سشن ساخت پایه‌های production برای AI است: gateway، routing، observability و data pipeline.

## هفته‌ها

| هفته | پروژه | خروجی |
| ---: | --- | --- |
| 1 | Go AI Gateway | API واحد برای مدل‌های text/vision/audio |
| 2 | Model Router | انتخاب مدل بر اساس task، latency و cost |
| 3 | Observability | Prometheus، tracing و usage tracking |
| 4 | Dataset Factory v1 | پاک‌سازی، versioning و push دیتاست |

## پروژه‌های مرتبط

- `projects/01-ai-inference-gateway`
- `projects/08-ai-data-engine`

## تمرین‌های کلیدی

- طراحی endpointهای inference
- تعریف model registry
- اضافه کردن rate limit، timeout و retry
- طراحی metrics برای latency، error rate، usage و cost
- ساخت pipeline ساده برای dataset versioning
