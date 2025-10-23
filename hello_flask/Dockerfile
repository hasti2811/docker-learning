# stage 1, build stage

FROM python:3.11-alpine AS build

WORKDIR /app

COPY requirements.txt .

RUN apk add --no-cache \
    gcc \
    musl-dev \
    python3-dev \
    mariadb-dev \
    pkgconfig

COPY . .


RUN python -m pip install --upgrade pip --no-cache-dir -r requirements.txt

#stage 2, production stage

FROM python:3.11-alpine

WORKDIR /app

COPY --from=build /app /app/

EXPOSE 5000

CMD ["gunicorn", "-b", "0.0.0.0:5000", "app:app"]
