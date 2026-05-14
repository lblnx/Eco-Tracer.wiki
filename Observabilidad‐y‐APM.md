# Observabilidad y APM (Application Performance Monitoring)

Debido a que EcoTracker opera en un entorno *Edge Computing* basado en V8 Isolate (Pyodide), las librerías tradicionales de monitoreo que dependen de hilos (threads) no son compatibles. Por ello, la plataforma implementa una estrategia de **Telemetría Nativa**.

## Monitoreo en Tiempo Real

A través del panel de control de Cloudflare, contamos con las siguientes métricas y registros:

* **Trazas de Solicitud (Logs):**
    * Cada petición HTTP que llega al backend es registrada con su método y ruta (`APM [INFO]: Request recibida...`).
* **Captura de Errores Críticos:**
    * Las excepciones y fallos en el código (ej. pérdidas de conexión a la base de datos) son capturadas mediante bloques `try/except` y emitidas hacia los *Real-time Logs* etiquetadas como `APM [ERROR CRÍTICO]`, evitando exponer información sensible al usuario final (devolviendo un HTTP 500 controlado).
* **Métricas de Rendimiento:**
    * Visualización del uso de tiempo de CPU (CPU Time), uso de memoria y volumen de tráfico para detectar cuellos de botella en la ejecución del código Python.