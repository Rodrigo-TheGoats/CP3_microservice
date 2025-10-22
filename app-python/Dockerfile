FROM python:3.11-slim

WORKDIR /app

COPY . ./
RUN pip install --no-cache-dir -r requirements.txt

LABEL maintainer="seu-email@exemplo.com" version="1.0" description="Aplicação Python Flask"

EXPOSE 5000
USER appuser

CMD ["python", "app.py"]
