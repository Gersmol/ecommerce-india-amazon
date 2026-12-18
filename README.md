# eCommerce de indumentaria en India: desafíos y oportunidades

Análisis de más de 115.000 órdenes de Amazon India (indumentaria, 2022) para evaluar si conviene que una marca global entre a ese mercado a través del eCommerce: qué compra el consumidor, cuándo y dónde.

Proyecto final de la carrera de Data Science de Coderhouse (2023–2024).

**Stack:** Python · pandas · NumPy · scikit-learn · statsmodels · seaborn · Matplotlib · Plotly

---

## Preguntas de negocio

1. ¿Qué tipo de indumentaria compra en línea el consumidor indio?
2. ¿La demanda se concentra en pocas categorías y productos?
3. ¿Hay estacionalidad? ¿Cuál es el mes de mayores ventas?
4. ¿Cómo se distribuyen las ventas por región y ciudad?
5. ¿El nivel de servicio es viable? ¿Qué proporción de pedidos se cancela?

## Datos

Reporte de ventas de Amazon India, categoría indumentaria, 2022: 116.000 registros y 23 variables (fecha, estado del pedido, categoría, talle, cantidad, monto, ciudad y estado de envío, entre otras). Después de la limpieza quedan 113.600 registros.

## Proceso

1. **Limpieza:** tratamiento de nulos por variable (etiqueta "No especificado", imputación o eliminación según el caso) y conversión de fechas a `datetime`.
2. **Análisis exploratorio:** distribución de la variable objetivo y su transformación logarítmica, estacionalidad, categorías, talles, ciudades y estado de los pedidos.
3. **Modelado:** comparación de regresión lineal, árbol de decisión y Random Forest, con validación cruzada y ajuste de hiperparámetros con `GridSearchCV`.

## Hallazgos principales

- **Estacionalidad marcada:** las ventas de abril a junio llegan a ser hasta 6 veces las del resto del año; abril es el mes pico.
- **Concentración geográfica:** Bengaluru, Hyderabad y Mumbai concentran la demanda.
- **Categorías líderes:** Set, Kurta y Western Dress, con demanda sostenida en el período.
- **Oportunidad en la cola larga:** las categorías de menor volumen suman ventas similares a las de mayor volumen.
- **Talles:** M y L son los más vendidos; los talles grandes (1XL a 3XL) forman un nicho relevante.
- **Nivel de servicio:** el 95 % de los pedidos se envía y el 5 % se cancela.

## Aprendizajes y próximos pasos

El modelo usa como objetivo un total de ventas calculado como `Qty × Amount` e incluye `Amount` entre las variables de entrada. Eso genera fuga de datos (*data leakage*) y explica un R² cercano a 1, que no refleja capacidad predictiva real. Para una próxima versión:

- excluir `Amount` de las variables de entrada,
- predecir la demanda por categoría y mes con variables de calendario,
- separar entrenamiento y prueba por fecha en lugar de forma aleatoria.

## Estructura

```
├── notebooks/
│   └── analisis_ecommerce_india.ipynb   # análisis completo
├── data/                                # el dataset va acá (no incluido)
├── requirements.txt
└── README.md
```

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
```

Colocá `Amazon_Sales_Report.xlsx` en la carpeta `data/` y abrí el notebook.

---

**Gerson Molina** · [LinkedIn](https://www.linkedin.com/in/gerson-molina-vaca) · [gersonmolina.com](https://www.gersonmolina.com) · gersonmolinavaca@gmail.com
