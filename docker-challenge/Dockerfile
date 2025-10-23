FROM python:3.8-slim

WORKDIR /app

COPY . .

RUN python -m pip install --no-cache-dir flask redis

EXPOSE 2501

CMD ["python", "count.py"]
