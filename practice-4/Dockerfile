FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt 

copy app.py .

CMD ["python3","app.py"]

