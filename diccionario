# Diccionario de Variables por Práctica Calificada

Base de datos principal: `complicaciones_pie_diab.csv` (262 pacientes con complicaciones de pie diabético).

---

## Práctica Calificada 1-1: Introducción, Importación y Recodificación
**Archivo:** `grupo_5_pc_1_1.qmd`

| Variable | Origen | Tipo | Descripción / Valores |
| :--- | :--- | :--- | :--- |
| `edad` | Original | Numérica discreta | Edad del paciente en años. |
| `imc` | Original | Numérica continua | Índice de Masa Corporal (kg/m²). |
| `gangrena` | Original | Categórica | Presencia de gangrena en extremidad. |
| `categoria_imc` | Creada | Categórica dicotómica | Recodificación del IMC: "Sobrepeso u Obesidad" ($\ge 25$) vs. "Peso Normal o Bajo" ($< 25$). |

---

## Práctica Calificada 1-2: Limpieza y Transformación de Datos
**Archivo:** `grupo_5_pc_1_2.qmd`

| Variable | Origen | Tipo | Descripción / Valores |
| :--- | :--- | :--- | :--- |
| `presion_sistolica` | Renombrada | Numérica continua | Presión arterial sistólica en mmHg (renombrada desde `presion_arterial_sistolica`). |
| `sexo` | Limpiada | Factor (2 niveles) | Sexo biológico estandarizado ("Femenino", "Masculino") tras corregir errores de tipeo. |
| `sexo_orig` | Creada | Carácter | Copia de respaldo de la variable `sexo` antes de la limpieza. |
| `edad_grupos` | Creada | Categórica ordinal | Estratos de riesgo: Adultos jóvenes ($<40$), Riesgo intermedio ($40-54$), Población vulnerable ($\ge 55$). |
| `tiempo_de_enfermedad` | Limpiada | Numérica discreta | Años de evolución de la diabetes (valores $<0$ o $>60$ convertidos a `NA`). |
| `log_urea` | Creada | Numérica continua | Transformación logarítmica neperiana de la urea sérica (`log(urea)`). |
| `riesgo_presion` | Creada | Categórica dicotómica | Clasificación de PAS: "Normotenso" ($<140$ mmHg) vs. "Hipertensión Sistólica" ($\ge 140$ mmHg). |
| `estado_nutricional` | Creada | Categórica ordinal | Clasificación OMS según IMC: Bajo peso, Normal, Sobrepeso, Obesidad. |

---

## Práctica Calificada 1-3: Análisis Descriptivo y Tabla 1 (JAMA)
**Archivo:** `grupo_5_pc_1_3.qmd`

| Variable | Origen | Tipo | Descripción / Valores |
| :--- | :--- | :--- | :--- |
| `grupo` | Original | Factor (2 niveles) | Grupo epidemiológico de estudio: "caso" (con complicaciones) vs. "control". |
| `hipertensión` | Original | Categórica dicotómica | Antecedente de hipertensión arterial ("Sí" / "No"). |
| `obesidad` | Original | Categórica dicotómica | Diagnóstico clínico de obesidad ("Sí" / "No"). |
| `edad`, `sexo`, `imc`, `tiempo_de_enfermedad`, `urea`, `presión_arterial_sistólica` | Originales | Mixtas | Variables clínicas etiquetadas formalmente con `ff_label()` para la Tabla 1 y matriz de correlación. |

---

## Práctica Calificada 2-2: Chi-Cuadrado, Normalidad y Regresión Lineal
**Archivo:** `grupo_05_pc_2_2.qmd`

| Variable | Origen | Tipo | Descripción / Valores |
| :--- | :--- | :--- | :--- |
| `estado_nutricional` | Creada | Factor (3 niveles) | Categorización del IMC para bondad de ajuste: `Bajo_peso` ($<18.5$), `Normal` ($18.5-24.9$), `Sobrepeso` ($\ge 25$). |
| `amputación` | Original | Factor (2 niveles) | Desenlace clínico de amputación ("Sí" / "No"). |
| `obesidad` | Original | Factor (2 niveles) | Presencia de obesidad ("Sí" / "No") evaluada en tabla 2x2 de independencia. |
| `imc` / `edad` | Originales | Numéricas | Evaluadas en prueba de normalidad (Shapiro-Wilk) y regresión lineal simple (`imc ~ edad`). |

---

## Práctica Calificada 2-3: Regresión Lineal, Prueba t, ANOVA, Logística y Poisson
**Archivo:** `grupo_05-pc_2_3.qmd`

| Variable | Origen | Tipo | Descripción / Valores |
| :--- | :--- | :--- | :--- |
| `presión_arterial_sistólica` | Original | Numérica continua | Variable dependiente en la regresión lineal simple (mmHg). |
| `urea` | Original | Numérica continua | Concentración de urea en sangre (mg/dL), evaluada en ANOVA según estado nutricional. |
| `hipert` | Creada | Factor (ref: "No") | Recodificación de `hipertensión` para estimar Odds Ratios (OR). |
| `amputacion` | Creada | Factor (ref: "No") | Desenlace dicotómico en la regresión logística binaria. |
| `num_comorbilidades` | Original | Numérica de conteo | Número total de comorbilidades asociadas; variable dependiente en regresión de Poisson (IRR). |

---

## Práctica Calificada 3-1: Análisis de Supervivencia (Kaplan-Meier y Cox)
**Archivo:** `grupo_05_pc_3_1.qmd`

| Variable | Origen | Tipo | Descripción / Valores |
| :--- | :--- | :--- | :--- |
| `tiempo` | Creada | Numérica discreta | Años de evolución con diabetes (`tiempo_de_enfermedad`) hasta el evento o censura. |
| `estado` | Creada | Numérica binaria | Indicador de evento para supervivencia: `1` = Amputación (evento), `0` = No amputado (censura). |
| `sexo`, `obesidad`, `hipertensión` | Originales | Factores | Covariables clínicas evaluadas en la prueba Log-Rank y en el modelo multivariado de Cox (HR). |

---

## Práctica Calificada 3-2: Modelos Univariados vs. Multivariados (Logística)
**Archivo:** `grupo_05_pc_3_2.qmd`

| Variable | Origen | Tipo | Descripción / Valores |
| :--- | :--- | :--- | :--- |
| `amputacion_estado` | Creada | Factor (ref: "No") | Variable dependiente binaria para regresión logística cruda y ajustada. |
| `presión_arterial_diastólica` | Original | Numérica continua | Presión arterial diastólica (mmHg), evaluada junto a la sistólica para diagnóstico de colinealidad (VIF). |
| `edad`, `sexo`, `hipertensión`, `obesidad`, `imc`, `presión_arterial_sistólica` | Originales | Mixtas | Predictores clínicos sometidos a selección automática (Backward, Forward y Stepwise). |

---

## Práctica Calificada 4-1: Machine Learning (Clustering y PCA)
**Archivo:** `grupo_05_pc_4_1.qmd`

| Variable | Origen | Tipo | Descripción / Valores |
| :--- | :--- | :--- | :--- |
| `edad`, `presión_arterial_sistólica`, `presión_arterial_diastólica`, `imc`, `urea`, `num_comorbilidades` | Originales | Numéricas escaladas | Biomarcadores continuos estandarizados (`scale()`) para cálculo de distancias euclidianas, Ward, K-Means y PCA. |
| `id_nuevo` | Creada | Identificador | Número secuencial asignado como nombre de fila tras eliminar casos con `NA`. |
| `Fenotipo_Clinico` | Creada | Factor (3 niveles) | Clúster asignado por el algoritmo K-Means (`1`, `2`, `3`) para el perfilamiento clínico. |

---

## Práctica Calificada 4-2: Imputación Múltiple con MICE
**Archivo:** `grupo_05_pc_4_2.qmd`

| Variable | Origen | Tipo | Descripción / Valores |
| :--- | :--- | :--- | :--- |
| `edad`, `tiempo_de_enfermedad`, `presión_arterial_sistólica`, `presión_arterial_diastólica`, `imc`, `urea`, `num_comorbilidades`, `amputación` | Originales | Mixtas | Conjunto de variables clínicas seleccionadas (`input_data`) para diagnóstico de `NA` (MCAR/MAR) e imputación múltiple (`m = 20`). |
| `missing` | Creada | Factor (2 niveles) | Indicador temporal ("Completos" vs. "Con NA") para comparar perfiles clínicos en urea e IMC. |
| `imputed` | Creada | Factor (2 niveles) | Etiqueta para validar distribuciones entre datos originales ("Observado") y generados ("Imputado"). |
