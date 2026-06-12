FROM python:3.11-slim

WORKDIR /app

COPY 05-scaling-reliability/production/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY 05-scaling-reliability/production/app.py .
RUN mkdir -p utils
COPY 05-scaling-reliability/production/utils/mock_llm.py utils/mock_llm.py

EXPOSE 8000

CMD ["python", "app.py"]
