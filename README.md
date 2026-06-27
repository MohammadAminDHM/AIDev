# High-Tech AI Dev Roadmap for Software Engineers

> English version: [`README.en.md`](README.en.md)

این ریپو یک مسیر آموزشی **پروژه‌محور و فولدر بیس** برای تبدیل شدن از Software Engineer به **AI Backend / AI Systems Engineer** است؛ با محوریت:

- **Hugging Face** برای مدل‌ها، دیتاست‌ها، inference، evaluation و ابزارهای AI
- **Golang** برای production backend، gateway، queue، routing، observability و integration
- **Python** برای inference، fine-tuning، evaluation، dataset pipeline و experimentation
- محصول‌های **غیرچت‌باتی** مثل Vision، Audio، Document AI، Search، Evaluation و Generative Media

> هدف این مسیر ساختن «چت‌بات» نیست؛ هدف این است که مدل‌های AI را به capabilityهای نرم‌افزاری قابل deploy، قابل ارزیابی و قابل مانیتور تبدیل کنیم.

## تعریف نقش

```text
AI Dev = کسی که مدل را تبدیل به قابلیت نرم‌افزاری می‌کند

نه فقط:
Chatbot / RAG

بلکه:
Vision
Audio
Document AI
Search
Recommendation
Automation
Generative Media
Model Serving
Evaluation
Agentic Backend
Robotics / Edge AI
```

## ساختار ریپو

```text
.
├── README.md                     # نسخه فارسی
├── README.en.md                  # English version
├── docs/                         # مفاهیم پایه، نقش ابزارها و منابع
├── sessions/                     # مسیر ۱۲ هفته‌ای آموزشی
│   ├── 01-ai-systems-foundation/
│   ├── 02-product-capabilities/
│   └── 03-advanced-ai-engineering/
└── projects/                     # پروژه‌های مستقل و قابل توسعه
    ├── 01-ai-inference-gateway/
    ├── 02-computer-vision-engine/
    ├── 03-document-ai-ocr-intelligence/
    ├── 04-audio-intelligence-platform/
    ├── 05-semantic-search-recommendation/
    ├── 06-generative-media-pipeline/
    ├── 07-multimodal-understanding-system/
    ├── 08-ai-data-engine/
    ├── 09-evaluation-benchmark-platform/
    ├── 10-agentic-automation/
    ├── 11-robotics-edge-ai-lerobot/
    └── 12-enterprise-ai-capability-platform/
```

## مسیر ۱۲ هفته‌ای

| هفته | سشن | پروژه محوری | خروجی |
| ---: | --- | --- | --- |
| 1 | AI Systems Foundation | Go AI Gateway | API واحد برای مدل‌های text/vision/audio |
| 2 | AI Systems Foundation | Model Router | انتخاب مدل بر اساس task، latency و cost |
| 3 | AI Systems Foundation | Observability | Prometheus، tracing و usage tracking |
| 4 | AI Systems Foundation | Dataset Factory v1 | پاک‌سازی، versioning و push دیتاست |
| 5 | Product Capabilities | Vision Engine | object detection، segmentation و VLM analysis |
| 6 | Product Capabilities | Document AI | OCR، field extraction و JSON output |
| 7 | Product Capabilities | Audio Intelligence | transcription، intent و summary |
| 8 | Product Capabilities | Semantic Search | embedding، hybrid search و reranking |
| 9 | Advanced AI Engineering | Generative Media Pipeline | text-to-image و image-to-image backend |
| 10 | Advanced AI Engineering | Evaluation Lab | benchmark مدل‌ها، promptها و taskها |
| 11 | Advanced AI Engineering | Fine-tuning Factory | LoRA/adapter pipeline به همراه eval |
| 12 | Advanced AI Engineering | Capstone | AI Platform چندقابلیتی قابل deploy |

## مسیر نقش‌ها

```text
Software Engineer
    ↓
AI Backend Engineer
    ↓
AI Systems Engineer
    ↓
AI Product Infrastructure Engineer
```

## شروع پیشنهادی

1. اول `docs/01-roadmap-overview.md` را بخوانید.
2. سپس از `sessions/01-ai-systems-foundation/README.md` شروع کنید.
3. برای هر هفته، پروژه متناظر را از پوشه `projects/` باز کنید.
4. هر پروژه را مثل یک capability محصولی مستقل طراحی و پیاده‌سازی کنید.

## منابع اصلی Hugging Face

- [Hugging Face Tasks](https://huggingface.co/tasks)
- [Hugging Face Documentation](https://huggingface.co/docs)
- [Transformers](https://huggingface.co/docs/transformers)
- [Diffusers](https://huggingface.co/docs/diffusers/index)
- [Text Embeddings Inference](https://huggingface.co/docs/text-embeddings-inference)
- [LeRobot](https://huggingface.co/docs/lerobot)
