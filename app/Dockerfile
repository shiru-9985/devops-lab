FROM python:3.10-slim

WORKDIR /app

COPY . .

RUN pip install flask redis

CMD ["python3", "app.py"]
