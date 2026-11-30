# Instrucciones del repositorio LAB - G

Este repositorio contiene actividades escolares de estadística, regresión, clasificación y aprendizaje automático realizadas en Jupyter Notebook. El objetivo es ayudar a continuar las actividades y los exámenes con el mismo nivel, estructura y herramientas que ya se utilizaron en clase.

## Regla principal

- Usa únicamente estructuras, librerías, clases, métodos, parámetros y funciones que aparezcan en `.github/instructions/python-clase.instructions.md`, que reúne todo lo visto en los notebooks de `PRIMER PARCIAL`, `SEGUNDO PARCIAL` y `TERCER PARCIAL`, o que aparezcan en el enunciado o en el código inicial del archivo actual.
- No propongas atajos ni versiones más sofisticadas de lo visto aunque den el mismo resultado: sin funciones que oculten un ciclo visto en clase, sin librerías nuevas, sin clases ni funciones propias donde en clase se escribió el paso a paso.
- El enunciado y el código inicial del archivo actual tienen prioridad. Después, utiliza como referencia los notebooks anteriores del tema correspondiente.
- Cuando existan un procedimiento manual y otro automatizado que ya se hayan visto, utiliza la versión automatizada más reciente. Conserva el procedimiento manual cuando la actividad lo pida o cuando todavía no se haya visto una función que lo automatice.
- Si no existe un antecedente de clase para resolver lo solicitado, no inventes una técnica distinta. Explica brevemente que no hay una estructura vista en clase.
- No agregues análisis, gráficas, transformaciones, validaciones ni explicaciones que no se hayan solicitado.

## Completar a partir de un comentario

Este es el uso principal durante los exámenes. Cuando una celda tenga un comentario que describe un paso, como `# cargar los datos`, `# ajustar la regresión logística`, `# calcular el AUC con K-Fold` o `# matriz de confusión`:

- Completa únicamente ese paso, con la estructura del notebook de referencia del tema.
- Adapta nombres de variables y columnas al dataset actual, sin copiar valores ni resultados de otro ejercicio.
- No adelantes pasos posteriores ni generes la solución completa si el comentario pide una sola parte.

## Forma de escribir el código

- Mantén el trabajo a nivel estudiante y divide el proceso en celdas con un propósito claro.
- Usa nombres breves y naturales, como `df`, `X`, `y`, `modelo`, `y_pred`, `prob`, `residuos`, `mse`, `auc`, `num` y `cat`.
- Escribe comentarios cortos en español que expliquen lo que se hará, sin describir cada línea de forma innecesaria.
- Conserva los nombres reales de las columnas y adapta los ejemplos al dataset actual. No copies valores, resultados ni nombres de archivos de otro ejercicio.
- Presenta tablas con `display()`, `print()` o un `pd.DataFrame` al final de la celda, y gráficas sencillas con Matplotlib, siguiendo la apariencia de los notebooks existentes.
- En las interpretaciones, explica primero el resultado, después lo que significa en el contexto del ejercicio y, cuando corresponda, su limitación. Usa lenguaje claro, natural y concreto.

## Fuentes de referencia por tema

### Primer parcial: regresión

- Regresión lineal simple y solución analítica: `Lab - R1.ipynb` y `A01-REGRESIÓNLINEAL.ipynb`.
- Regresión polinomial: `1. Regresión.ipynb` y `A01-REGRESIÓNLINEAL.ipynb`.
- Regresión múltiple e inferencia: `Lab - R2.ipynb` y `2.Regresiónmúltiple.ipynb`. Si difieren, prefiere la estructura más reciente de `Lab - R2.ipynb`.
- Escalamiento: `A02 - Escalamiento.ipynb`.
- Variables categóricas: `A03 - Codificacion de variables categoricas.ipynb`.
- Residuos y seis problemas de la regresión: `A04 - Análisis de residuos.ipynb` y `6 problemas de la regresion lineal.ipynb`.
- Limpieza y análisis exploratorio: `Lab - R3.ipynb` (con `unique()`, `.str` y filtros), `Corrección_examen_1.ipynb` (relleno con mediana y moda) y `proyecto_bank_marketing.ipynb` (EDA para clasificación con `corr()` y `boxplot` por clase).
- Separación de datos, Ridge y Lasso: `Lab - R4.ipynb` y `Regresión sin penalización y Ridge.ipynb`.
- Preprocesamiento combinado y Pipeline: `Pipeline.ipynb`.
- LOOCV y K-Fold: `Lab - R5.ipynb`.

### Segundo parcial: clasificación

- Regresión logística, parámetro `C`, probabilidades y métricas por umbral: `Regresión_logística.ipynb`.
- Regresión logística simple y múltiple, errores estándar, estadístico z y p-value: `Lab - C1.ipynb`.
- SVM con kernels, AUC y K-Fold con `Pipeline`: `Lab - C2.ipynb`.
- SVM con PCA, búsqueda de parámetros, reporte de clasificación y matriz de confusión: `04_Ingenieria_inversa.ipynb`.
- Perceptrón multicapa (`MLPClassifier`) con train-test 70/30, métricas y comparación de hiperparámetros: `Lab - C3.ipynb`.
- Búsqueda de neuronas con `GridSearchCV`, `make_pipeline` y AUC de test: `MLP con hiperparámetros(neuronas).ipynb`.
- Comparación de `GridSearchCV`, `RandomizedSearchCV` y Optuna con K-Fold de 10: `Laboratorio de métodos de búsqueda.ipynb`.
- Proyecto completo de clasificación (EDA, limpieza, 70/30, regresión logística, SVC y MLP optimizados con proceso gaussiano y evaluación por umbral): `proyecto-bank-marketing/proyecto_bank_marketing.ipynb`.
- Optimización bayesiana con `GaussianProcessRegressor` y selección del siguiente punto, incluida la búsqueda de `C` y `gamma` de un SVC con `objetivo(H)` y `cross_val_score`: `Optimización Bayesiana.ipynb`.
- `SEGUNDO PARCIAL/EXAMEN2.ipynb` es un examen del alumno y no sirve como referencia. No copies de ahí comprensiones de listas, `np.vstack`, `size=(n, 3)` en `np.random.uniform`, `replace(..., regex=True)` ni `fillna(..., inplace=True)`; para la optimización bayesiana usa la estructura de `Optimización Bayesiana.ipynb` y para la limpieza la de `Lab - R3.ipynb`.

- `SEGUNDO PARCIAL/CORRECCIONES_E2.ipynb` es la corrección de ese examen. Aplica la estructura de `Optimización Bayesiana.ipynb` a una función de tres variables (tres ciclos anidados para los candidatos) y la limpieza de `Lab - R3.ipynb`, y no agrega herramientas nuevas.

### Tercer parcial: árboles y ensambles

- Varianza por grupo, umbral que minimiza la varianza, `DecisionTreeRegressor` y `plot_tree`: `arboles_de_decision.ipynb`.
- Bootstrap con `resample` y distribución de los coeficientes de una regresión: `Bootstrap.ipynb`.
- Bagging manual con árboles y características al azar, y `RandomForestRegressor`: `Bagging.ipynb`.
- `RandomForestRegressor` y `GradientBoostingRegressor` con y sin restricciones, y profundidad de sus árboles: `Boosting.ipynb`.
- `DecisionTreeClassifier`, poda por costo-complejidad con `ccp_alpha` y K-Fold, bagging y random forest con 500 árboles, `permutation_importance`, `PartialDependenceDisplay`, boosting con 5,000 árboles y BART con `pymc_bart`: `Lab 8.3 - Árboles de decisión.ipynb`.

## Herramientas que todavía no se han visto

No uses `XGBClassifier` ni el ajuste de `XGBRegressor` (solo se importó), salvo que el enunciado los pida. No uses `PolynomialFeatures`, `cross_validate`, clases personalizadas ni otras herramientas que no aparezcan en la lista autorizada. Esta lista cambia conforme se ven temas nuevos en clase: lo que aparezca en un notebook nuevo de la carpeta pasa a estar autorizado.

- No uses Statsmodels salvo que la actividad pida inferencia, significancia, intervalos, influencia, leverage, VIF o un resumen estadístico de una regresión lineal, y exista un ejemplo equivalente en los notebooks.
- `cross_val_score` solo se ha visto con `scoring="roc_auc"` y un `KFold`; para el MSE y LOOCV conserva los ciclos explícitos vistos en clase.
- No cambies una estructura que ya funciona únicamente para hacerla más avanzada, corta o elegante.
- Antes de terminar una respuesta de chat o una edición, comprueba que cada función propuesta aparezca en la lista autorizada y que la solución responda solamente a lo solicitado.
