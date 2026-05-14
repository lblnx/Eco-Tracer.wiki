# Integración y Despliegue Continuo (CI/CD)

El ciclo de vida del software en EcoTracker está completamente automatizado utilizando **GitHub Actions**, cumpliendo con los más altos estándares de la industria.

## Flujo de Trabajo (Pipeline)

Nuestro pipeline se divide en dos entornos principales gestionados a través de estrategias de ramas:

### 1. Entorno de Desarrollo (`develop`)
Al realizar un *Push* o autorizar un *Pull Request* hacia la rama `develop`, ocurre lo siguiente:
1.  **Build & Test:** Se empaqueta el código usando **Docker** y se ejecutan las pruebas unitarias (`pytest`) en un entorno aislado.
2.  **Artefacto:** La imagen validada se sube a **Docker Hub**.
3.  **Despliegue:** Se utiliza Wrangler CLI para publicar el código en URLs temporales de Cloudflare (*Preview Environment*).

### 2. Entorno de Producción (`main`)
Para llevar los cambios a los usuarios finales, se requiere un *Pull Request* hacia la rama `main`.
* Ejecuta los mismos pasos de validación y pruebas.
* **Aprobación Manual:** El pipeline se pausa en una compuerta de entorno (*Environment Protection Rule* en GitHub). Un administrador debe autorizar explícitamente el pase a Producción.
* Una vez aprobado, el despliegue se realiza a las URLs definitivas públicas.