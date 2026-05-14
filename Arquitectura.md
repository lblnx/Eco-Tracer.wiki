# Arquitectura del Sistema

EcoTracker está construido bajo un modelo **100% Serverless y Edge Computing**, utilizando la infraestructura global de Cloudflare. Esto significa que el código se ejecuta lo más cerca posible del usuario final, garantizando latencias ultrabajas.

## Componentes Principales

* **Frontend (Cloudflare Pages):** * Construido con HTML5, CSS3 y Vanilla JavaScript.
    * Sirve los archivos estáticos de forma global a través de la CDN de Cloudflare.
* **Backend (Cloudflare Workers):**
    * API RESTful desarrollada en **Python 3.11** utilizando el entorno *Pyodide*.
    * Se encarga de procesar las peticiones, manejar el CORS y comunicarse con la base de datos.
* **Base de Datos (Cloudflare D1):**
    * Base de datos relacional (SQL) construida sobre SQLite y distribuida en el Edge.
* **Infraestructura como Código (IaC):**
    * Utilizamos **Terraform** para aprovisionar y gestionar los recursos de Cloudflare (como la creación de la base de datos D1) de manera versionada y reproducible.