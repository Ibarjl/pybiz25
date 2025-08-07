<!-- markdownlint-disable -->

# Curso hispano de conceptos de Reflex

# " https://github.com/mouredev/python-web "

---
# Curso para procesos ETL con Polars

# " https://www.youtube.com/watch?v=1PWqiHm9j5Y "

<!-- markdownlint-disable -->
---
# PyBiz25

**PyBiz25** es un proyecto de ejemplo que combina un **backend** de procesamiento de datos, un **pipeline ETL** con Polars y un **frontend** interactivo basado en Reflex.

Este repositorio sirve como punto de partida para que el equipo:

* Comprenda la arquitectura inicial.
* Ejecute y explore los primeros scripts de ingesta y limpieza de datos.
* Visualice datos procesados en un entorno web ligero.

---

## 📁 Estructura del proyecto

```
pybiz25
┣ backend
┣ data
┃ ┣ data_preprocessing
┃ ┃ ┗ data_clean.py           # Limpieza y normalización de datos crudos
┃ ┣ data_processed
┃ ┃ ┗ data_show.py            # Generación de tablas/resúmenes desde datos limpios
┃ ┗ data_raw
┃ ┃ ┗ read_data.py            # Lectura e ingesta de datos originales
┣ frontend
┃ ┗ reflex
┃ ┃ ┗ config.py               # Configuración y componentes de la UI en Reflex
┗ README.md
```

---

## 🚀 Tecnologías clave

* **Python** como lenguaje principal.
* **Polars** para operaciones ETL ultrarrápidas.
* **Reflex** para construir una interfaz web declarativa en Python. He de decir que Reflex viene asosiado con mucho
    maquetes predefinidos en su instalación mediante `pip install`

---

## 🛠️ Primeros pasos

1. **Clona el repositorio**

    ```bash
    git clone https://github.com/Ibarjl/pybiz25.git
    cd pybiz25
    ```

2. **Crea un entorno virtual e instala dependencias**

    ```bash
    python -m venv myvenv <--- Nombre personal de cada venv
    source myvenv/bin/activate #Linux
    source myvenv/Scripts/activate #En windows
    pip install -r requirements.txt
    ```

3. **Ejecuta el pipeline de datos**

   * Limpieza de datos crudos:

    ```bash
    python data/data_preprocessing/data_clean.py
    ```
   * Generación de datos procesados para visualización:

    ```bash
    python data/data_processed/data_show.py
    ```

4. **Levanta el frontend con Reflex**

    ```bash
    reflex run
    ```

    Abre tu navegador en `http://127.0.0.1:3000` para ver la UI.

---

## 🔭 Roadmap y siguientes pasos

1. **Validación y pruebas**

   * Añadir tests unitarios y de integración.
2. **Optimización ETL**

   * Modularizar y parametrizar rutas de datos.
   * Documentar transformaciones Polars.
3. **Mejoras UI**

   * Componentes dinámicos para filtros y gráficos.
   * Soporte para dashboards personalizados.
4. **Despliegue y CI/CD**

   * Configurar GitHub Actions para pruebas y deploy automático.

---

## 🤝 Cómo contribuir

1. Abre un issue describiendo tu propuesta o bug.
2. Crea una rama (`git checkout -b feature/nombre-propuesta`).
3. Haz tus cambios con pruebas correspondientes.
4. Envía un Pull Request y solicita feedback.

---

> **Nota:** Este README se irá actualizando a medida que el proyecto evolucione.
