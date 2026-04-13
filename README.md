# 📊 Portafolio Balanceado con Activos Reales

### Construcción progresiva y análisis riesgo-retorno

---

## 📌 Introducción

En la gestión de inversiones, el rendimiento de un portafolio no depende únicamente de seleccionar activos con alto retorno esperado, sino de cómo estos se combinan para optimizar la relación entre riesgo y retorno.

Este proyecto desarrolla un portafolio balanceado utilizando activos reales del mercado, con un enfoque en diversificación, asignación de capital y evaluación del desempeño histórico.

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

👉 Prioriza estabilidad y menor volatilidad

---

### 🚀 2. Portafolio de Crecimiento

* SPY (40%)
* TLT (30%)
* AAPL (15%)
* MSFT (15%)

👉 Mayor retorno con mayor exposición al riesgo

---

### ⚖️ 3. Portafolio Balanceado

* SPY (30%)
* TLT (25%)
* AAPL (15%)
* MSFT (15%)
* QQQ (15%)

👉 Equilibrio entre crecimiento y estabilidad

---



## 📌 Resultados

![Portfolio Comparison](reports/figures/portfolio_comparison.png)


Se observó que:

* 📉 El portafolio conservador presenta menor volatilidad, pero menor retorno (~9.8%)
* 📈 El portafolio de crecimiento incrementa el retorno (~17%), con mayor riesgo
* ⚖️ El portafolio balanceado logra el mejor desempeño (~18.9%) y mayor eficiencia

---

## 🔍 Análisis de correlación

![Correlation Heatmap](reports/figures/correlation_heatmap.png)

## 📉 Métricas utilizadas

* 📊 Retorno anualizado
* 📉 Volatilidad
* ⚖️ Sharpe Ratio
* 🔻 Máximo Drawdown

---

## 🧠 Conclusiones

La construcción de portafolios no depende únicamente de seleccionar activos con alto rendimiento, sino de cómo estos se combinan.

La diversificación y la asignación estratégica del capital permiten mejorar la relación riesgo-retorno, logrando un desempeño más eficiente.

👉 El portafolio balanceado se posiciona como la mejor alternativa al combinar crecimiento y estabilidad de manera consistente.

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

```
balanced-real-assets-portfolio/
│
├── data/
│   ├── raw/asset_prices.csv
│   └── processed/
│
├── notebooks/
|   |__data_collection.jpnb
|   |__exploratory_analysis.ipynb
|   |__portfolio_construction.ipynb
|
├── reports/
│   ├── figures/
|       |__correlation_heatmap.png
|       |__portfolio_comparison.png  
|
|── src/
├── README.md
└── requirements.txt
```

---
## ⚙️ Instalación

- python -m venv .venv
- source .venv/bin/activate 
- En Windows: .venv\Scripts\activate
- pip install -r requirements.txt

## 🚀 Autor

Proyecto desarrollado como parte de transición profesional hacia **Data Science aplicada a inversión, riesgo y análisis financiero**.

## 💡 Insight clave

“No se trata de elegir el mejor activo, sino de construir el mejor portafolio.”