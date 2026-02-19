# TelecomX LATAM - Predicción de Abandono (Churn) - Parte 2

Este proyecto tiene como objetivo analizar y predecir la cancelación de clientes (Churn) para una empresa de telecomunicaciones en Latinoamérica, utilizando técnicas avanzadas de ciencia de datos y aprendizaje automático.

## 🎯 Propósito del Análisis
El objetivo principal es identificar patrones de comportamiento que lleven a un cliente a cancelar su servicio. Mediante el uso de modelos predictivos, buscamos anticiparnos a estas bajas y proponer estrategias de retención basadas en datos reales.

## 📂 Estructura del Proyecto
- `TelecomX_LATAM_p2.ipynb`: Cuaderno principal con todo el flujo de limpieza, análisis y modelado.
- `README.md`: Documentación completa del proyecto.
- **Próximamente**: Exportación de datos tratados en formato `.csv` y carpeta de reportes visuales.

## ⚙️ Preparación de los Datos

### Clasificación de Variables
- **Categóricas**: Contrato, Servicio de Internet, Método de Pago, Seguridad en línea, etc.
- **Numéricas**: Permanencia (en meses), Cargos Mensuales y Cargos Totales.

### Etapas de Procesamiento
1. **Limpieza**: Eliminación de identificadores irrelevantes (`ID`) y tratamiento de valores nulos derivado de conversiones numéricas.
2. **Codificación**: Se utilizó **One-Hot Encoding** para transformar variables categóricas en numéricas (binarias), evitando la trampa de variables ficticias.
3. **Escalado**: Aplicación de **StandardScaler** a las variables numéricas continuas (`Permanencia`, `Cargos mensuales`, `Cargos totales`) para equilibrar su peso en modelos de distancia.
4. **División del Dataset**: Separación de datos en 80% entrenamiento y 20% prueba con **estratificación**, asegurando que ambos sets mantengan la proporción original de abandono (73/27).

## Insights y Visualizaciones (EDA)
Durante el Análisis Exploratorio de Datos (EDA), se obtuvieron hallazgos críticos:
- **Impacto del Contrato**: Los clientes con contrato "Mes a mes" presentan una tasa de abandono cercana al 50%.
- **Factor Fibra Óptica**: Existe una correlación positiva alta entre el uso de internet de fibra óptica y la cancelación.
- **Relación Permanencia vs Gasto**: El riesgo de Churn es máximo en los primeros 10 meses de vida del cliente.

## Modelización y Justificación
Se evaluaron dos arquitecturas de modelos:
1. **Regresión Logística (Ganador)**: Proporcionó un excelente equilibrio (F1-score: 0.62) y la mejor capacidad de detección de bajas (Recall: 0.58).
2. **Random Forest**: Inicialmente presentó un overfitting severo (99% Train vs 74% Test), el cual fue corregido limitando la profundidad (`max_depth=5`), logrando un modelo robusto y generalizable.

## Instrucciones de Ejecución
Para ejecutar este proyecto localmente, asegúrate de tener instaladas las siguientes librerías:

```bash
pip install pandas numpy seaborn matplotlib scikit-learn
```

1. Clonar o descargar el cuaderno `.ipynb`.
2. Asegurar la conexión a la fuente de datos JSON (la URL se encuentra definida en la primera celda).
3. Ejecutar las celdas secuencialmente para observar el proceso de transformación y entrenamiento.

---
