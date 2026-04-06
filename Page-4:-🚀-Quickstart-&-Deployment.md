We have optimized the setup process so any developer (or judge) can run the full stack in under 15 minutes.

Prerequisites

Docker & Docker Compose

API Keys (Anthropic, Azure AD)

5-Command Quickstart 

Bash
# 1. Clone and configure
git clone https://github.com/3sc-solutions/financeai-hackathon.git
cp .env.example .env  # Add your API keys here

# 2. Start all services (Django, Postgres/Timescale, Redis, Celery)
docker compose up -d --build

# 3. Run migrations and populate the database with hackathon demo data
docker compose exec django python manage.py migrate
docker compose exec django python manage.py seed_data

# 4. Train the ML models locally (Isolation Forest, Classifier)
docker compose exec django python scripts/train_category_classifier.py
docker compose exec django python scripts/train_anomaly_model.py
docker compose exec django python scripts/train_cashflow_forecast.py

# 5. Generate the initial forecast
docker compose exec django python -c "from apps.forecast.services import train_and_save_forecast; train_and_save_forecast(90)"
Access Points 

Frontend Dashboard: http://localhost:3000/

Swagger API Docs: http://localhost:8000/api/docs/

Django Admin: http://localhost:8000/admin/ (dev credentials: admin / admin)