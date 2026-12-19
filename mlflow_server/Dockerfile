FROM python:3.11-slim

# Eğitim ortamıyla aynı MLflow sürümü
RUN pip install --no-cache-dir mlflow==3.18.0

# MLflow verilerinin tutulacağı klasör
WORKDIR /mlflow

ENV PYTHONUNBUFFERED=1

EXPOSE 5000

CMD ["mlflow", "server", "--backend-store-uri", "sqlite:///mlflow.db", \
     "--host", "0.0.0.0", "--port", "5000", \
     "--allowed-hosts", "localhost:*,127.0.0.1,*,mlflow:*", \
     "--workers", "1"]
