FROM python:3.12-slim

WORKDIR /app

RUN addgroup --system app && \
    adduser --system --disabled-password --ingroup app app

COPY app.py .

USER app

EXPOSE 8080

CMD ["python", "app.py"]
