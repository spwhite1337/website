FROM python:3.15-slim
WORKDIR /backend
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    build-essential \
    && rm -rf /var/lib/apt/lists/*
ADD . /backend
RUN pip install --no-cache-dir -e . 
CMD ["uwsgi", "app.ini"]
