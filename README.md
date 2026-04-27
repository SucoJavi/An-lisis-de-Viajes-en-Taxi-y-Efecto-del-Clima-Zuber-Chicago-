## 🚖 Análisis de Viajes en Taxi y Efecto del Clima – Zuber (Chicago)

Este proyecto analiza datos históricos de viajes en taxi en la ciudad de Chicago para identificar patrones de comportamiento de los pasajeros y evaluar el impacto de factores externos, como el clima, en la duración de los viajes. El estudio se realiza como apoyo analítico para **Zuber**, una nueva empresa de viajes compartidos que busca ingresar al mercado.

---

## 🎯 Objetivo

- Analizar el comportamiento de los viajes en taxi en Chicago.
- Identificar las empresas y barrios con mayor volumen de viajes.
- Evaluar si las condiciones climáticas influyen significativamente en la duración de los viajes.
- Validar hipótesis mediante métodos estadísticos.

---

## ❓ Problema a Resolver

Zuber necesita comprender cómo se comporta el mercado de taxis antes de su lanzamiento, especialmente:
- Qué compañías concentran mayor número de viajes.
- En qué barrios se registran más finalizaciones.
- Si el clima afecta de forma significativa la experiencia del viaje.

El desafío principal consiste en integrar múltiples fuentes de datos y aplicar análisis estadístico para obtener conclusiones confiables.

---

## 🧰 Herramientas y Tecnologías Utilizadas

- **Lenguaje:** Python  
- **Entorno:** Jupyter Notebook  
- **Librerías:**
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scipy.stats

---

## 🔍 Metodología y Enfoque

1. Exploración inicial de los datos provenientes de consultas SQL.
2. Limpieza y validación de tipos de datos.
3. Análisis exploratorio (EDA):
   - Comparación de compañías de taxi según número de viajes.
   - Identificación de los 10 barrios con mayor número de viajes finalizados.
4. Visualización de datos para facilitar la interpretación.
5. Prueba de hipótesis estadística para evaluar el impacto del clima.

---

## ⚙️ Desarrollo de la Solución

Se realizó un análisis exploratorio apoyado en gráficos para identificar patrones clave en los datos.  
Posteriormente, se formuló una hipótesis sobre la diferencia en la duración de los viajes bajo condiciones climáticas lluviosas versus buen clima.

Para validar esta hipótesis:
- Se evaluó la igualdad de varianzas utilizando la prueba de **Levene**.
- Se aplicó una prueba estadística para determinar si las diferencias observadas eran significativas.

---

## 📈 Resultados y Conclusiones

- Se identificaron compañías y barrios con mayor volumen de viajes.
- El análisis estadístico mostró que **existen diferencias significativas en la duración de los viajes cuando el clima es lluvioso en comparación con cuando el clima es favorable**.
- El clima es un factor externo relevante que debe considerarse en la planificación operativa y estratégica.

---

## 🚀 Posibles Mejoras Futuras

- Incorporar modelos predictivos para estimar la duración de viajes.
- Analizar datos en diferentes estaciones del año.
- Integrar variables adicionales como tráfico o eventos urbanos.
- Crear dashboards interactivos para monitoreo en tiempo real.

---

## 📁 Estructura del Proyecto

```bash
├── notebooks/
│   └── Proyecto_Predictions_Sweet_Lift_Taxi.ipynb
├── data/
└── README.md
