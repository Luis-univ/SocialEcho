# Clasificador de moderación: Flask + transformers + PyTorch (solo CPU)
FROM python:3.11-slim-bookworm
WORKDIR /app
ENV PYTHONUNBUFFERED=1 HF_HOME=/models

# PyTorch CPU primero (evita bajar la versión con CUDA, varios GB)
RUN pip install --no-cache-dir torch --index-url https://download.pytorch.org/whl/cpu \
 && pip install --no-cache-dir flask transformers

COPY classifier_api.py .
EXPOSE 5000
# Sin debug (el reloader cargaría el modelo dos veces). El modelo (~1,6 GB) se
# descarga al primer arranque y queda en el volumen /models.
CMD ["python", "-c", "import classifier_api as c; c.initialize_classifier(); c.app.run(host='0.0.0.0', port=5000)"]
