FROM python:3.14-slim-bookworm@sha256:38a63a75cf8328fa3f631c5e7c26831739e52eee8ecb3fb960d56943ca1e15ec

WORKDIR /app

# Install runtime dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    libsndfile1 \
    ffmpeg \
    curl \
    && apt-get clean && \
    rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

COPY main.py .

EXPOSE 50800

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "50800"]
