# 📊 Proyecto - TelecomX Challenge: Análisis de Churn de Clientes

## 🚀 Propósito del Proyecto

Este proyecto tiene como objetivo analizar los datos de clientes de Telecom X para identificar los factores clave que contribuyen a la evasión de clientes (churn). Comprender por qué los clientes se van es fundamental para desarrollar estrategias de retención efectivas y mejorar la satisfacción del cliente.

## 📁 Estructura del Proyecto

El análisis se llevó a cabo en un cuaderno Jupyter y sigue la siguiente estructura:

1.  **Importación de Librerías y Carga de Datos**: Carga inicial de los datos desde una API.
2.  **Limpieza y Tratamiento de Datos**:
    *   Renombrado y normalización de columnas anidadas.
    *   Manejo de valores faltantes e inconsistencias.
    *   Creación de nuevas características (`Cuentas_Diarias`).
    *   Codificación de variables categóricas.
3.  **Análisis Exploratorio de Datos (EDA)**:
    *   Análisis descriptivo de variables numéricas.
    *   Visualización de la distribución de variables.
    *   Análisis de churn por variables categóricas y numéricas.
4.  **Informe Final y Conclusiones**: Resumen de los hallazgos clave y recomendaciones.


## 🛠️ Cómo Ejecutar el Cuaderno

Para replicar el análisis, sigue estos pasos:

1.  Asegúrate de tener Python instalado.
2.  Instala las librerías necesarias:
    ```bash
    pip install pandas numpy matplotlib seaborn requests
    ```
3.  Ejecuta el cuaderno Jupyter (`TelecomX_1Parte.ipynb`)
