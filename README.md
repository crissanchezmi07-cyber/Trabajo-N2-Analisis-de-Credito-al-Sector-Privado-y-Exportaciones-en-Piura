# Trabajo 2 Análisis de Crédito al Sector Privado y Exportaciones en Piura
Modelado Lineal Supervisado, Validacion y Comparacion de Modelos

**Integrantes**
  * Carlos Fabrizzio Cruz Valencia

 * Nicolas Alexis Rodriguez Farro

 * Cristina Sánchez Miranda

* Angelica Milagros Velasquez Cabrera

**Tema de investigación**

¿En qué medida el crédito directo del sistema financiero al sector privado en Piura impacta en el nivel de exportaciones del departamento?

**Descripción general**

Este proyecto desarrolla un modelo de regresión lineal supervisado para evaluar cómo el crédito otorgado por el sistema financiero al sector privado en Piura influye en el nivel de exportaciones del departamento entre 2005 y 2022.

El análisis se realizó en Python, empleando librerías de análisis de datos, modelado estadístico y evaluación predictiva, con el objetivo de construir modelos explicativos y comparativos bajo un enfoque empírico.

**Variables utilizadas**

El conjunto de datos integra información económica relevante de Piura y del ámbito nacional, junto con indicadores externos.

a. Dependiente

 Nivel mensual de exportaciones del departamento de Piura -> exportaciones_piura
 
 b. Independientes

 Crédito directo total al sector privado en Piura -> credito_total_piura

 Crédito total otorgado a nivel nacional -> credito_total_nacional

 Nivel de exportaciones totales del país -> exportaciones_nacional

 Tipo de cambio promedio mensual (S/ por USD) -> tipo_cambio

 Índice Costero El Niño transformado exponencialmente -> ICEN

 Riesgo País (EMBIG Perú) medido en puntos básicos -> riesgo_pais_embig

 **Estructura del código**

   * **Paso 1: Carga de librerías y datos**

Se importaron librerías de manipulación, modelado y visualización:
pandas, numpy, matplotlib, seaborn, statsmodels y scikit-learn.

Luego se cargó el archivo df_final.csv, que contiene la base consolidada con las series mensuales de 2005 a 2022. 

Se verificó la estructura de los datos con df.head() para confirmar su formato y consistencia.

Con el objetivo de preparar el entorno de trabajo y asegurar que las variables están correctamente cargadas para el análisis posterior.

   * **Paso 2: Separación de datos (Training y Test)**
     
Variable Y: 

Exportaciones_piura 

Variables X: 

Credito_total_piura

Tipo_cambio

ICEN 

riesgo_pais_embig 

credito_total_nacional

exportaciones_nacional

 El conjunto total se dividió en:

* 80 % para entrenamiento (X_train, y_train)

* 20 % para prueba (X_test, y_test)

Esta división permite evaluar la capacidad del modelo para predecir exportaciones en meses no usados durante el entrenamiento.

El objetivo es evitar sobreajuste y disponer de un conjunto independiente para validar el rendimiento final.

  * **Paso 3: Modelo Base (Baseline)**

Se construyó un modelo que predice el promedio de las exportaciones (y_train.mean()).

Se calculó el error cuadrático medio (MSE) para este modelo base:

MSE del baseline = 89,065.93

Este valor sirve como punto de referencia: cualquier modelo de regresión desarrollado debe presentar un error menor para considerarse mejor.

 El objetivo es establecer una línea mínima de comparación.

  * **Paso 4: Modelado lineal (Ruta A)**

Modelo 1: Regresión Lineal Simple

El objetivo es evaluar la relación directa entre crédito y exportaciones considerando el efecto del tipo de cambio.

Se ajustó un modelo OLS con statsmodels, usando como variables explicativas:

credito_total_piura

tipo_cambio

Interpretación

 * Coeficientes: El crédito total en Piura tiene un efecto positivo y significativo sobre las exportaciones (0.0850).
   
 * El tipo de cambio no muestra influencia relevante (p = 0.971).
   
 * P-values: Solo el crédito total en Piura es estadísticamente significativo (p = 0.000).
   
 * R² ajustado: El modelo explica el 53.3% de la variación en las exportaciones de Piura.
   
 * Diagnóstico: Posible multicolinealidad, residuos no normales, sin autocorrelación significativa.

Validación cruzada (CV)

Esto permitió comprobar la estabilidad y el poder predictivo del modelo en diferentes subconjuntos de datos.

Se aplicó cross-validation (k=5) con scikit-learn para estimar el error promedio del modelo simple:

MSE promedio = 45,333.69 ± 31,471.13

Interpretación 

 * MSE promedio: El error cuadrático medio esperado del modelo simple es 45,333.69, lo que muestra la diferencia promedio entre las predicciones y los valores reales de las exportaciones.

 * Desviación estándar: El valor es 31,471.13, indicando que el rendimiento del modelo varía bastante según la partición de los datos, lo que refleja baja estabilidad y alta sensibilidad a la muestra.

Modelo 2: Regresión Lineal Compleja

El objetivo es captar los efectos combinados del crédito, la coyuntura externa (riesgo país) y las condiciones climáticas (ICEN).

Se amplió el modelo anterior incluyendo todas las variables: 'credito_total_piura', 'tipo_cambio', 'ICEN', 'riesgo_pais_embig', 'credito_total_nacional', 'exportaciones_nacional'.

Los resultados mostraron:

R² ajustado = 0.679 (mejora respecto al modelo simple)

Variables significativas: exportaciones_nacional y credito_total_piura.

MSE promedio (CV) = 32,746.44 ± 18,667.88

Interpretación

 * Inferencia: Al agregar más variables, el modelo complejo mejora su capacidad explicativa (R² ajustado pasa de 0.533 a 0.679). La variable exportaciones_nacional se vuelve significativa (coeficiente = 0.0564, p = 0.000), mientras que el resto mantiene p-values mayores a 0.05. Esto indica una mejor representación del comportamiento de las exportaciones de Piura.

 * Predicción: El MSE promedio disminuye de 45,333.69 a 32,746.44, mostrando mayor precisión. La desviación estándar baja de 31,471.13 a 18,667.88, evidenciando más estabilidad y menor sensibilidad a la partición de datos. Sin embargo, el número de condición alto (5.92e+06) sugiere posible multicolinealidad entre variables.


  * **Paso 5: Comparación de modelos**

Se compararon los tres modelos mediante sus errores medios: 

Baseline: 89,065.93

OLS Simple: 45,333.69

OLS Complejo: 32,746.44

Selección mejor modelo: 

 * Modelo con mejor rendimiento: El modelo OLS Complejo presenta el menor MSE promedio (32,746.44), superando al modelo simple y al baseline.
 * Complejidad del modelo: La reducción del MSE es significativa, y junto con una menor desviación estándar, justifica la inclusión de más variables sin violar el principio de parsimonia.
 * Modelo ganador: Se elige el modelo OLS Complejo para la evaluación final, por su menor error promedio y mayor estabilidad predictiva.

  * **Paso 6: Evaluación final (Test Set)**

Finalmente, el modelo complejo se reentrenó con todos los datos de entrenamiento y se evaluó sobre el conjunto de prueba.

Los resultados fueron:

MSE en Test = 20,189.48

R² en Test = 0.70

El modelo explica alrededor del 70 % de la variabilidad real de las exportaciones en los datos no usados para el entrenamiento.

Interpretación 

 * Rendimiento en prueba: El modelo OLS Complejo obtuvo un MSE de 20,189.48 y un R² de 0.7002 en el conjunto de prueba.
   
 * Comparación con validación cruzada: El MSE promedio en CV fue 32,746.44, por lo que ambos resultados son similares y el error en test incluso es menor.

* **La cercanía entre los valores confirma que la validación cruzada fue robusta y que el modelo generaliza bien en datos nuevos.
No se evidencia sobreajuste, y el rendimiento en test representa el desempeño esperado del modelo OLS Complejo ante observaciones futuras**

  * **Conclusiones**

 * Pregunta de investigación: Analizar qué factores explican la variación de las exportaciones de Piura y si el crédito total y otras variables macroeconómicas (tipo de cambio, riesgo país, ICEN y exportaciones nacionales) influyen en su nivel.

 * Modelo ganador: El modelo OLS Complejo tuvo el mejor desempeño, con un MSE promedio de 32,746.44 en validación cruzada y 20,189.48 en prueba, además de un R² de 0.7002, mostrando buena precisión y sin sobreajuste.

 * Hallazgos clave: Solo exportaciones_nacional fue significativa y positiva, indicando que mayores exportaciones nacionales impulsan las de Piura. Las demás variables no fueron significativas, aunque mantuvieron signos coherentes con la teoría.

 * Limitaciones: No se incluyeron variables como inversión extranjera o políticas sectoriales. La muestra temporal es limitada y puede existir multicolinealidad entre las variables.

 * Próximos pasos: Probar modelos más avanzados (polinomiales, ARIMA, Random Forest, XGBoost) para capturar relaciones no lineales y mejorar la precisión predictiva.
