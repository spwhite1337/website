FROM python:3.15-slim
WORKDIR /backend
ADD . /backend
RUN pip install --no-cache-dir -e . 
CMD ["uwsgi", "app.ini"]
