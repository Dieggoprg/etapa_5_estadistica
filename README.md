# Guía de Desarrollo - Etapa 5: Regresión Lineal y Correlación

Este documento detalla en exclusiva el desarrollo de la **Quinta Etapa** del trabajo integrador. El objetivo es analizar, modelar y representar gráficamente la relación entre el consumo de redes sociales y el rendimiento académico de los estudiantes utilizando `scikit-learn` en Python.

---

## 📋 Descripción del Problema

Para esta etapa, trabajaremos con las siguientes variables:
* **Variable Independiente ($X$):** Cantidad de horas de redes sociales por día.
* **Variable Dependiente ($Y$):** Rendimiento académico.

A partir de estas variables, se debe desarrollar el análisis de correlación y regresión lineal resolviendo los puntos **a)** al **f)** de la consigna.

---

## 🚀 Requisitos y Configuración del Entorno

Este proyecto está diseñado para ejecutarse en un entorno interactivo de **Jupyter Notebook (`.ipynb`)**. 

### 🪟 Para usuarios de Windows
1. Abre la consola de comandos (**CMD** o **PowerShell**).
2. Instala las librerías necesarias ejecutando:
   ```cmd
   pip install jupyter pandas numpy matplotlib seaborn scikit-learn openpyxl
   ```
3. Navega hasta la carpeta del proyecto y arranca el entorno:
   ```cmd
   jupyter notebook
   ```

### 🐧 Para usuarios de Linux (Debian/Ubuntu)
1. Abre tu terminal.
2. Si usas un entorno virtual, actívalo:
   ```bash
   source mi_entorno/bin/activate
   ```
3. Instala o actualiza las dependencias:
   ```bash
   pip install jupyter pandas numpy matplotlib seaborn scikit-learn openpyxl
   ```
4. Inicia Jupyter Notebook ejecutando:
   ```bash
   jupyter notebook
   ```

---

## 🛠️ Implementación en Código

Copia y pega el siguiente bloque de código en una celda de tu Jupyter Notebook. Asegúrate de que el nombre del archivo Excel y las columnas coincidan con los tuyos.

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score

# 1. Cargar datos (Asegúrate de que los nombres coincidan con tu Excel)
# df = pd.read_excel("tu_archivo.xlsx")
X_serie = df["Cantidad de horas de redes sociales por día"]
Y = df["Rendimiento académico"]

# scikit-learn requiere que X sea un arreglo bidimensional (2D)
X = X_serie.values.reshape(-1, 1)

# 2. Inicializar y entrenar el modelo de Regresión Lineal
modelo = LinearRegression()
modelo.fit(X, Y)

# 3. Obtener los parámetros matemáticos
intercepto = modelo.intercept_
pendiente = modelo.coef_[0]

# 4. Calcular métricas de evaluación
Y_pred = modelo.predict(X)
r_cuadrado = r2_score(Y, Y_pred) # Coeficiente de determinación (R²)

# En regresión simple, r es la raíz cuadrada de R², conservando el signo de la pendiente
r_value = np.sign(pendiente) * np.sqrt(r_cuadrado) 

# --- IMPRESIÓN DE RESULTADOS ANALÍTICOS ---
print("--- RESULTADOS DE LA REGRESIÓN LINEAL ---")
print(f"c) Ecuación de la recta: Y = {intercepto:.4f} + ({pendiente:.4f}) * X")
print(f"d) Pendiente (b): {pendiente:.4f}")
print(f"e) Coeficiente de correlación lineal (r): {r_value:.4f}")
print(f"f) Coeficiente de determinación (R²): {r_cuadrado:.4f}\n")

# --- GRÁFICO (Puntos a y b) ---
plt.figure(figsize=(9, 5))

# a) Diagrama de dispersión original
plt.scatter(X, Y, color='#1f77b4', alpha=0.7, edgecolors='k', label='Datos reales (Estudiantes)')

# c) Recta de regresión calculada
plt.plot(X, Y_pred, color='#d62728', linewidth=2.5, label='Recta de regresión')

# Configuración estética
plt.title("Relación entre Horas de Redes Sociales y Rendimiento Académico", fontsize=13, pad=15)
plt.xlabel("Horas de Redes Sociales al Día", fontsize=11)
plt.ylabel("Rendimiento Académico", fontsize=11)
plt.legend(loc='upper right')
plt.grid(True, linestyle="--", alpha=0.6)

# Mostrar gráfico
plt.show()
```

---

## 🧠 Guía para la Interpretación de Resultados

Una vez que ejecutes el código, utiliza los resultados de la consola para redactar las respuestas en tu trabajo integrador:

* **a) Construir el diagrama de dispersión:** El código generará automáticamente el gráfico mostrando la distribución de los estudiantes (puntos azules).
* **b) Analizar el tipo de correlación observada:** Observa la inclinación de la línea roja. Si va hacia abajo (de izquierda a derecha), indica una **correlación negativa o inversa**. Si va hacia arriba, es **positiva o directa**.
* **c) Hallar la recta de regresión:** Se expresa con la fórmula general $Y = a + bX$. En tu trabajo, simplemente copia la ecuación exacta que imprime la consola (ej. $Y = 9.85 - 0.45X$).
* **d) Interpretar el significado de la pendiente:** Utiliza el valor de la pendiente ($b$) impreso en consola. Se redacta así: *"Por cada hora adicional de consumo de redes sociales al día, el rendimiento académico del estudiante cambia en **[valor de b]** puntos en promedio"*.
* **e) Calcular el coeficiente de correlación lineal e interpretar:** Este es el valor de $r$. Un valor entre $-1$ y $-0.7$ (o $0.7$ y $1$) indica una relación fuerte. Un valor cercano a $0$ indica una relación débil o nula. Esto valida numéricamente lo que observaste en el gráfico.
* **f) Calcular el coeficiente de determinación e interpretar:** Multiplica el valor de $R^2$ por 100 para convertirlo a porcentaje. La redacción formal es: *"El **[R² * 100]%** de la variación en el rendimiento académico de los estudiantes es explicado por la cantidad de horas diarias de consumo de redes sociales"*.
