FROM python:3.8-slim AS build

WORKDIR /app

COPY requirements.txt .

RUN python -m pip install --no-cache-dir -r requirements.txt

EXPOSE 2501

COPY . .

CMD ["python", "count.py"]
