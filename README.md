# 📊 Análisis Predictivo de la Tasa de Desempleo en Ecuador

**Proyecto de Tesis Capstone**
**Autores:** María Carrión · Carlos Carrión

---

## Descripción

Este proyecto implementa un flujo completo de ciencia de datos para predecir la **Tasa de Desempleo en Ecuador** utilizando modelos de series de tiempo. Se trabaja con datos oficiales del Instituto Nacional de Estadística y Censos (INEC) correspondientes al periodo enero 2021 – 2025.

Se entrenan y comparan cuatro familias de modelos:

| Modelo | Descripción |
|:-------|:------------|
| **ARIMA(2,1,1)** | Modelo base autorregresivo integrado de media móvil |
| **SARIMA(2,0,1)(1,1,1,12)** | ARIMA con componente estacional (periodo 12 meses) |
| **SARIMA(1,1,1)(1,1,1,12)** | Variante parsimoniosa del modelo estacional |
| **SARIMAX(1,1,1)(1,0,1,12)** | SARIMA + variable exógena (Tasa de Empleo Adecuado) |
| **ARIMAX(1,0,1)** | ARIMA + variable exógena (Tasa de Subempleo) |

---

## Requisitos

### Python 3.8+

Instalar las dependencias con:

```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn
```

### Datos

El archivo de entrada es `data_transformado.csv` con las siguientes características:
- **Separador:** `;` (punto y coma)
- **Codificación:** `ISO-8859-1`
- **18 columnas:** Año, Mes, variables absolutas del mercado laboral y tasas porcentuales
- **Frecuencia:** mensual

---

## Estructura del Notebook

El notebook `Proyecto_Capstone_Desempleo_Limpio.ipynb` está organizado en 14 secciones ejecutables secuencialmente:

```
1.  Carga de datos
2.  Limpieza y transformación
3.  Análisis exploratorio (EDA)
     3.1 Estadísticos descriptivos
     3.2 Detección de outliers
     3.3 Visualización del problema
     3.4 Series temporales de variables absolutas
4.  Análisis de correlación
5.  Pruebas de estacionariedad (ADF)
6.  Análisis de autocorrelación (ACF / PACF)
7.  Descomposición de la serie
8.  Modelado ARIMA
     8.1 Ajuste in-sample
     8.2 Tabla de ajuste histórico
9.  Modelado SARIMA (2 configuraciones)
10. Modelado SARIMAX (con variable exógena)
11. Modelado ARIMAX (con variable exógena)
12. Comparación de modelos
13. Pronóstico a 12 meses
14. Conclusiones
```

---

## Cómo usar

### Opción A: Google Colab

1. Subir el archivo `data_transformado.csv` a Google Drive en la ruta:
   ```
   /content/drive/MyDrive/Proyecto_Capstone/data_transformado.csv
   ```
2. Abrir el notebook en Colab.
3. En la **Sección 1**, descomentar las líneas de `drive.mount` y comentar la línea de ejecución local.
4. Ejecutar todas las celdas en orden (`Runtime > Run all`).

### Opción B: Ejecución local (Jupyter / VS Code)

1. Colocar `data_transformado.csv` en el mismo directorio que el notebook.
2. Abrir el notebook con Jupyter Notebook, JupyterLab o VS Code.
3. Ejecutar las celdas en orden secuencial.

### Opción C: Script Python

Si se prefiere ejecutar como script, se puede exportar el notebook:

```bash
jupyter nbconvert --to script Proyecto_Capstone_Desempleo_Limpio.ipynb
python Proyecto_Capstone_Desempleo_Limpio.py
```

---

## Métricas de Evaluación

Los modelos se evalúan con tres métricas:

| Métrica | Interpretación |
|:--------|:---------------|
| **MAE** (Error Absoluto Medio) | Promedio de los errores absolutos. Menor es mejor. |
| **RMSE** (Raíz del Error Cuadrático Medio) | Penaliza errores grandes. Menor es mejor. |
| **R²** (Coeficiente de Determinación) | Proporción de varianza explicada. Más cercano a 1 es mejor. |

---

## Variables del Dataset

| Variable | Tipo | Descripción |
|:---------|:-----|:------------|
| `Anio` | Cualitativa | Año de la observación |
| `Mes` | Cualitativa | Mes de la observación |
| `Poblacion_Edad_Trabajar` | Cuantitativa | Población en edad de trabajar |
| `PEA` | Cuantitativa | Población Económicamente Activa |
| `PEI` | Cuantitativa | Población Económicamente Inactiva |
| `Desempleo` | Cuantitativa | Número de desempleados |
| `Empleo` | Cuantitativa | Número de empleados |
| `Empleo_Adecuado` | Cuantitativa | Personas con empleo adecuado |
| `Subempleo` | Cuantitativa | Personas en condición de subempleo |
| `Empleo_No_Remunerado` | Cuantitativa | Empleo no remunerado |
| `Otro_Empleo_No_Pleno` | Cuantitativa | Otro empleo no pleno |
| `Poblacion_Menor_15` | Cuantitativa | Población menor de 15 años |
| `Poblacion_Total` | Cuantitativa | Población total |
| **`Tasa_Desempleo`** | **Tasa (Y)** | **Variable objetivo del modelo** |
| `Tasa_Empleo_Adecuado` | Tasa (X) | Variable exógena candidata |
| `Tasa_Subempleo` | Tasa (X) | Variable exógena candidata |
| `Tasa_Empleo` | Tasa | Tasa general de empleo |
| `Sector_Informal` | Tasa | Porcentaje de informalidad laboral |

---

## Resultados Esperados

Al ejecutar el notebook completo se obtiene:
- Visualizaciones de la evolución del mercado laboral ecuatoriano
- Confirmación estadística de estacionariedad (Test ADF)
- Cinco modelos entrenados y evaluados
- Una tabla comparativa con métricas MAE, RMSE y R²
- Un pronóstico a 12 meses con intervalos de confianza al 95%

---

## Licencia

Proyecto académico. Datos fuente: INEC Ecuador (dominio público).

---

*María Carrión · Carlos Carrión — Proyecto Capstone*
