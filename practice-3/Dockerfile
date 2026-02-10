FROM python:3.10 AS builder

WORKDIR /app

COPY . . 

RUN pip install requirement.txt




FROM python:3.10-slim AS runtime 

copy . .

cmd ["python3", "app.py"]
