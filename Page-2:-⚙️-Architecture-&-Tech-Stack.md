FinanceAI is designed as a decoupled, microservices-ready monolith. We strictly follow a "fat service layer, thin views" Django architecture.
+1

💻 Core Stack

Backend: Django 5.x, Django REST Framework 3.15 
+3

Database: PostgreSQL 16 (with TimescaleDB extension for time-series cash flows) 
+1

Async Workers: Celery 5.x + Redis (for heavy ML and OCR jobs) 
+1

Frontend: React 18 + shadcn/ui + Chart.js 
+2

Integrations: D365 Business Central (OData v4), Microsoft Graph API (Teams Webhooks) 
+2

🤖 AI & Machine Learning Ecosystem

Instead of reinventing the wheel, we use industry-standard open-source repositories to power our intelligence layer:

LLM Engine: Claude API (Anthropic claude-sonnet & claude-haiku) 
+1

Agent Framework: LangGraph / Vanna.ai (for orchestrating NL Query tool-use and self-correction).

Data Masking: Microsoft Presidio (replaces basic spaCy for robust PII & financial figure tokenization).

Document Extraction: Unstructured.io (feeding structured receipt text into Claude Vision).

Forecasting: NeuralProphet (PyTorch-based upgrade over standard Prophet for SaaS renewal spike detection).

Anomaly Detection: PyOD (handling Isolation Forests and complex multi-signal fraud detection).