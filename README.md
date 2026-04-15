# 📊 Portafolio Balanceado con Activos Reales

### Análisis de asignación de capital y eficiencia riesgo-retorno

---

## 📌 Introducción

En la gestión de inversiones, el rendimiento de un portafolio no depende únicamente de seleccionar activos con alto retorno esperado, sino de cómo estos se combinan para optimizar la relación entre riesgo y retorno.

Este proyecto desarrolla un portafolio balanceado con activos reales del mercado, enfocado en diversificación, asignación de capital y evaluación del desempeño histórico.

---

## 🎯 Objetivo

Analizar cómo la asignación progresiva de capital entre activos defensivos y de crecimiento impacta la relación riesgo-retorno de un portafolio.

---

## 🧠 Enfoque del proyecto

Este proyecto **no busca predecir precios**, sino evaluar cómo la combinación de activos influye en el desempeño del portafolio.

Se centra en:

* 📊 Asignación estratégica de capital
* 🔄 Diversificación
* 📉 Evaluación del riesgo
* 📈 Retorno ajustado por riesgo

---

## 📈 Activos utilizados

* **SPY** → Mercado accionario amplio
* **TLT** → Bonos del Tesoro (activo defensivo)
* **AAPL** → Crecimiento individual
* **MSFT** → Crecimiento estructural
* **QQQ** → Tecnología y crecimiento

---

## ⚙️ Construcción del portafolio

Se desarrollaron tres configuraciones:

### 🛡️ 1. Portafolio Conservador

* SPY (60%)
* TLT (40%)

👉 Prioriza estabilidad y control del riesgo

---

### 🚀 2. Portafolio de Crecimiento

* SPY (40%)
* TLT (30%)
* AAPL (15%)
* MSFT (15%)

👉 Busca mayor retorno con mayor exposición al riesgo

---

### ⚖️ 3. Portafolio Balanceado

* SPY (30%)
* TLT (25%)
* AAPL (15%)
* MSFT (15%)
* QQQ (15%)

👉 Combina crecimiento y estabilidad de forma eficiente

---

## 📉 Métricas utilizadas

Para evaluar el desempeño de cada configuración se utilizaron métricas de rentabilidad, riesgo y eficiencia:

* 📊 Retorno anualizado
* 📉 Volatilidad
* ⚖️ Sharpe Ratio
* 🔻 Máximo Drawdown

---

## 📊 Resultados

La comparación acumulada de los tres portafolios muestra cómo cambia el desempeño al incorporar progresivamente activos de crecimiento:

![Portfolio Comparison](reports/figures/portfolio_comparison.png)

Se observa que:

* El portafolio conservador presenta menor volatilidad, pero un crecimiento más limitado.
* El portafolio de crecimiento ofrece mayor retorno, acompañado de fluctuaciones más pronunciadas.
* El portafolio balanceado alcanza el mejor desempeño acumulado, combinando crecimiento con una volatilidad relativamente controlada.

En conjunto, estos resultados muestran que una asignación estratégica del capital puede mejorar la eficiencia del portafolio sin depender únicamente de activos individuales de alto rendimiento.

---

## 🔍 Correlación entre activos

![Correlation Heatmap](reports/figures/correlation_heatmap.png)

El análisis de correlación muestra que los activos de renta variable presentan alta correlación entre sí, lo que implica que tienden a moverse en la misma dirección.

En contraste, TLT presenta correlación negativa frente a los activos accionarios, reforzando su rol como componente defensivo dentro del portafolio.

Esto respalda su inclusión como mecanismo de diversificación y ayuda a explicar por qué la combinación de activos mejora el perfil riesgo-retorno.

---

## 🧠 Conclusiones

La construcción de portafolios no depende únicamente de seleccionar activos con alto rendimiento, sino de cómo estos se combinan dentro de una estrategia de asignación de capital.

El análisis mostró que la diversificación y la combinación de activos defensivos y de crecimiento permiten mejorar la relación riesgo-retorno del portafolio.

El portafolio balanceado se posiciona como la alternativa más eficiente, al alcanzar el mejor desempeño acumulado y la mejor relación riesgo-retorno frente a las otras configuraciones.

En síntesis, el principal hallazgo es que una buena construcción de portafolio puede ser más relevante que la selección individual de activos.

---

## 🛠️ Tecnologías utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* yfinance

---

## 📂 Estructura del proyecto

```bash
balanced-real-assets-portfolio/
│
├── data/
│   ├── raw/asset_prices.csv
│   
│
├── notebooks/
│   ├── data_collection.ipynb
│   ├── exploratory_analysis.ipynb
│   └── portfolio_construction.ipynb
│
├── reports/
│   └── figures/
│       ├── correlation_heatmap.png
│       └── portfolio_comparison.png
│
├
├── README.md
└── requirements.txt
```

---

## ⚙️ Instalación

```bash
python -m venv .venv
source .venv/bin/activate
# En Windows:
.venv\Scripts\activate

pip install -r requirements.txt
```

---

## 🚀 Autor

Proyecto desarrollado como parte de transición profesional hacia **Data Science aplicada a inversión, riesgo y análisis financiero**.

---

## 💡 Insight clave

 La diversificación no elimina el riesgo, pero permite gestionarlo de forma más eficiente.


