Proyecto: Loan Prediction — Mini EDA y Pipeline (guia para todo publico)

Resumen atractivo
- Exploramos el dataset de prestamos de Kaggle y lo dejamos listo para modelar con un pipeline simple y efectivo.
- El trabajo principal esta en un cuaderno interactivo, pensado para que cualquier persona entienda cada paso.

Empieza aqui (Notebook principal)
- Abre y ejecuta: `Loan_Prediction_EDA.ipynb`.
- En cada seccion veras: QUE hacemos, POR QUE lo hacemos y QUE RESULTADO esperamos, con interpretacion clara de los hallazgos.

Requisitos rapidos
- Python 3.9+.
- Si lo necesitas, instala dependencias dentro del cuaderno con la celda de `%pip install`.

Estructura
- `Loan_Prediction_EDA.ipynb` -> cuaderno principal con EDA, pipeline e interpretacion.
- `EDA_pipeline.py` -> version por script (opcional) que genera reportes en `reports/`.
- `data/loan/` -> coloca `train.csv` (y `test.csv` si lo deseas).
- `reports/` -> se crea al ejecutar para guardar resumentes.

Que hace el pipeline (en palabras simples)
- Imputa faltantes: mediana en numericas y categoria mas frecuente en categoricas.
- Escala numericas con RobustScaler (menos sensible a valores extremos).
- Convierte categoricas a columnas 0/1 con One-Hot (sin imponer orden artificial).
- Trata `Dependents` como ordinal (0 < 1 < 2 < 3) y descarta `Loan_ID` por ser identificador.

Resultados y conclusiones
- El cuaderno calcula tasas de aprobacion por categorias, correlaciones de variables numericas y resume hallazgos en lenguaje natural.
- Concluimos que el pipeline propuesto es adecuado para este dataset y deja todo listo para modelar (si se desea, como siguiente paso).

Ayuda rapida (VS Code / Jupyter)
- Instala las extensiones "Python" y "Jupyter" de Microsoft.
- Confia el workspace y selecciona el kernel (tu entorno). Si una celda no avanza, reinicia el kernel o la ventana.

Nota
- No subas los datos al repo: `data/` ya esta en `.gitignore`.
