# 📖 Diccionario de Funciones en R — Sistematización y Métodos Estadísticos (Grupo 5)

Compendio de funciones estadísticas, de limpieza, visualización, modelamiento, Machine Learning e imputación múltiple aplicadas sobre la cohorte clínica de complicaciones de pie diabético (`complicaciones_pie_diab.csv`).

---

## 1. Entorno, Importación y Exploración Inicial

| Función | Paquete | Propósito en el proyecto |
| :--- | :--- | :--- |
| `library()` | `base` | Activa los paquetes previamente instalados en la sesión actual de R. |
| `here()` | `here` | Construye rutas relativas reproducibles para ubicar archivos dentro del proyecto. |
| `import()` | `rio` | Importa bases de datos en múltiples formatos (como `.csv` o `.xlsx`) de forma directa. |
| `as_tibble()` | `tibble` | Convierte un *data frame* tradicional a formato moderno *tibble* optimizado para `tidyverse`. |
| `dim()` / `str()` / `glimpse()` | `base` / `dplyr` | Inspeccionan dimensiones (filas/columnas), estructura técnica y tipos de variables. |
| `head()` / `names()` | `base` | Muestran los primeros registros y los nombres exactos de las columnas. |
| `class()` / `levels()` | `base` | Verifican la clase de un objeto y los niveles de una variable categórica (`factor`). |

---

## 2. Limpieza, Depuración y Transformación de Variables

| Función | Paquete | Propósito en el proyecto |
| :--- | :--- | :--- |
| `clean_names()` | `janitor` | Estandariza nombres de columnas (elimina espacios, tildes y mayúsculas). |
| `rename()` | `dplyr` | Renombra manualmente columnas específicas para acortar o clarificar nombres. |
| `select()` | `dplyr` | Extrae únicamente las columnas de interés analítico. |
| `filter()` | `dplyr` | Filtra filas según condiciones lógicas (ej. excluir `NA` o aislar subgrupos). |
| `mutate()` / `mutate_if()` | `dplyr` | Crea nuevas variables o transforma columnas existentes bajo una condición. |
| `case_when()` / `ifelse()` | `dplyr` / `base` | Recodifica variables con reglas condicionales (ej. clasificación de IMC según OMS). |
| `na_if()` / `remove_empty()` | `dplyr` / `janitor` | Convierte celdas vacías en `NA` y elimina filas o columnas completamente vacías. |
| `drop_na()` / `droplevels()` | `tidyr` / `base` | Elimina observaciones con `NA` y descarta niveles categóricos sin registros. |
| `factor()` / `as.factor()` | `base` | Convierte variables de texto en factores categóricos para gráficos y modelos. |
| `relevel()` / `fct_relevel()` | `stats` / `forcats` | Define la categoría basal o de referencia en modelos de regresión. |
| `fct_infreq()` | `forcats` | Ordena automáticamente las categorías de un factor de mayor a menor frecuencia. |
| `str_trim()` | `stringr` | Elimina espacios en blanco innecesarios al inicio o final de cadenas de texto. |
| `log()` | `base` | Aplica transformación logarítmica para corregir asimetría (ej. niveles de urea). |
| `scale()` | `base` | Estandariza variables numéricas (media = 0, DE = 1) antes de algoritmos de distancia. |
| `column_to_rownames()` | `tibble` | Convierte una columna identificadora en los nombres de fila de la matriz. |
| `across()` | `dplyr` | Aplica una misma función simultáneamente a múltiples columnas (ej. `where(is.numeric)`). |

---

## 3. Estadística Descriptiva y Tablas Científicas

| Función | Paquete | Propósito en el proyecto |
| :--- | :--- | :--- |
| `table()` / `prop.table()` | `base` | Generan tablas de frecuencias absolutas y proporciones relativas. |
| `addmargins()` | `stats` | Agrega totales marginales (filas y columnas) a tablas de contingencia. |
| `count()` | `dplyr` | Cuenta frecuencias por categoría y las ordena con `sort = TRUE`. |
| `group_by()` / `summarise()` | `dplyr` | Agrupan datos por categoría y calculan estadísticos de resumen por subgrupo. |
| `mean()` / `sd()` / `var()` | `base` / `stats` | Calculan media aritmética, desviación estándar y varianza. |
| `median()` / `IQR()` / `quantile()` | `stats` | Calculan mediana, rango intercuartílico y percentiles (p25, p50, p75). |
| `min()` / `max()` / `summary()` | `base` | Muestran valores extremos y resumen integral (cuartiles, media, mediana y `NA`). |
| `cor()` | `stats` | Calcula la matriz de correlación de Pearson entre variables continuas. |
| `ff_label()` | `finalfit` | Asigna etiquetas clínicas formales (con unidades) a las variables para reportes. |
| `tbl_summary()` | `gtsummary` | Construye la "Tabla 1" epidemiológica con calidad de publicación científica. |
| `add_p()` / `add_overall()` | `gtsummary` | Añaden p-valores de comparación entre grupos y columna de totales generales. |
| `theme_gtsummary_journal()` | `gtsummary` | Aplica el formato editorial de revistas científicas (ej. `"jama"`). |
| `theme_gtsummary_language()` | `gtsummary` | Traduce encabezados y notas al pie de las tablas al español (`"es"`). |
| `kable()` | `knitr` | Formatea *data frames* como tablas limpias en documentos Quarto/HTML. |
| `as_flex_table()` / `save_as_docx()` | `gtsummary` / `flextable` | Convierten y exportan tablas estadísticas directamente a Microsoft Word (`.docx`). |

---

## 4. Visualización de Datos

| Función | Paquete | Propósito en el proyecto |
| :--- | :--- | :--- |
| `ggplot()` | `ggplot2` | Inicializa el lienzo gráfico mapeando variables a ejes y atributos estéticos (`aes()`). |
| `geom_bar()` | `ggplot2` | Dibuja gráficos de barras para frecuencias absolutas o proporciones. |
| `geom_histogram()` | `ggplot2` | Grafica histogramas de frecuencia o densidad para variables continuas. |
| `geom_boxplot()` | `ggplot2` | Muestra dispersión, medianas, cuartiles y valores atípicos (*outliers*). |
| `geom_point()` / `geom_jitter()` | `ggplot2` | Crean gráficos de dispersión (*scatter plots*) y puntos con ligera separación horizontal. |
| `geom_smooth()` | `ggplot2` | Superpone líneas de tendencia (ej. regresión lineal con `method = "lm"`). |
| `geom_errorbar()` / `geom_errorbarh()` | `ggplot2` | Añaden barras de error (desviación estándar o intervalos de confianza). |
| `geom_vline()` | `ggplot2` | Traza líneas verticales de referencia (ej. media poblacional o efecto nulo = 1). |
| `facet_wrap()` | `ggplot2` | Divide un gráfico en múltiples paneles según una variable categórica. |
| `grid.arrange()` | `gridExtra` | Combina múltiples gráficos de `ggplot2` en una sola figura en paralelo. |
| `ggpairs()` | `GGally` | Genera una matriz multivariada de dispersión, densidades y correlaciones de Pearson. |
| `ggsave()` | `ggplot2` | Exporta gráficos en alta resolución (`dpi = 300`) a formatos como `.png`. |

---

## 5. Tamaño Muestral y Pruebas de Hipótesis

| Función | Paquete | Propósito en el proyecto |
| :--- | :--- | :--- |
| `epi.sssimpleestb()` | `epiR` | Calcula el tamaño muestral mínimo para estudios transversales de prevalencia. |
| `epi.sscc()` | `epiR` | Calcula el tamaño muestral para estudios analíticos de casos y controles (basado en OR). |
| `chisq.test()` | `stats` | Ejecuta la prueba Chi-cuadrado ($\chi^2$) de bondad de ajuste e independencia. |
| `shapiro.test()` | `stats` | Evalúa el supuesto de normalidad de Shapiro-Wilk en variables continuas. |
| `var.test()` / `leveneTest()` | `stats` / `car` | Evalúan homogeneidad de varianzas (homoscedasticidad) entre grupos. |
| `t.test()` | `stats` | Ejecuta la prueba *t* de Student (o Welch) para comparar medias de dos grupos. |
| `aov()` / `TukeyHSD()` | `stats` | Ejecutan ANOVA de una vía y comparaciones múltiples *post-hoc* de Tukey. |

---

## 6. Regresión Lineal, Logística, Poisson y Selección de Modelos

| Función | Paquete | Propósito en el proyecto |
| :--- | :--- | :--- |
| `lm()` | `stats` | Ajusta modelos de regresión lineal simple y múltiple. |
| `glm()` | `stats` | Ajusta modelos lineales generalizados: logística (`binomial`) y conteo (`poisson`). |
| `tbl_uvregression()` | `gtsummary` | Genera tablas automatizadas de modelos univariados (OR o IRR crudos). |
| `tbl_regression()` | `gtsummary` | Formatea resultados de modelos multivariados exponenciando coeficientes (`exponentiate = TRUE`). |
| `tbl_merge()` | `gtsummary` | Fusiona tablas lado a lado (ej. análisis crudo vs. ajustado, o Casos Completos vs. MICE). |
| `step()` | `stats` | Ejecuta selección automática de variables (*backward*, *forward*, *stepwise*) según AIC. |
| `check_collinearity()` | `performance` | Calcula el Factor de Inflación de la Varianza (VIF) para detectar multicolinealidad. |
| `exp()` / `coef()` / `confint()` | `base` / `stats` | Extraen coeficientes y calculan OR/IRR junto con sus intervalos de confianza al 95%. |
| `tidy()` | `broom` | Convierte resultados de modelos estadísticos en un *data frame* ordenado para graficar. |

---

## 7. Análisis de Supervivencia

| Función | Paquete | Propósito en el proyecto |
| :--- | :--- | :--- |
| `Surv()` | `survival` | Combina la variable de tiempo de seguimiento y el estado del evento (1 = evento, 0 = censura). |
| `survfit()` / `survfit2()` | `survival` / `ggsurvfit` | Estiman curvas de supervivencia mediante el método no paramétrico de Kaplan-Meier. |
| `ggsurvfit()` | `ggsurvfit` | Grafica curvas de Kaplan-Meier con marcas de censura, IC 95% y tabla de riesgo. |
| `tbl_survfit()` | `gtsummary` | Reporta probabilidades de supervivencia estimadas en tiempos específicos (ej. a 10 años). |
| `survdiff()` | `survival` | Ejecuta la prueba de Log-Rank para comparar curvas de supervivencia entre grupos. |
| `coxph()` | `survival` | Ajusta modelos de riesgos proporcionales de Cox para estimar *Hazard Ratios* (HR). |
| `ggforest()` | `survminer` | Genera gráficos de bosque (*Forest Plots*) para visualizar HR ajustados e IC 95%. |
| `cox.zph()` / `ggcoxzph()` | `survival` / `survminer` | Evalúan y grafican los residuos de Schoenfeld para validar el supuesto de riesgos proporcionales. |

---

## 8. Machine Learning No Supervisado (Clustering y PCA)

| Función | Paquete | Propósito en el proyecto |
| :--- | :--- | :--- |
| `dist()` / `fviz_dist()` | `stats` / `factoextra` | Calculan la matriz de distancias euclidianas y la visualizan como mapa de calor. |
| `hclust()` / `fviz_dend()` | `stats` / `factoextra` | Ejecutan agrupamiento jerárquico (enlace de Ward) y grafican el dendrograma. |
| `fviz_nbclust()` | `factoextra` | Determina el número óptimo de clústeres ($k$) mediante el Método del Codo (WSS). |
| `kmeans()` / `fviz_cluster()` | `stats` / `factoextra` | Ejecutan el algoritmo K-Means y grafican los clústeres resultantes en 2D. |
| `silhouette()` / `fviz_silhouette()` | `cluster` / `factoextra` | Validan la consistencia interna y calidad de clasificación mediante el Análisis de Silueta. |
| `prcomp()` / `fviz_pca_biplot()` | `stats` / `factoextra` | Ejecutan el Análisis de Componentes Principales (PCA) y generan el Biplot. |
| `fviz_contrib()` / `fviz_eig()` | `factoextra` | Evalúan la importancia de variables (*Feature Importance*) y la varianza retenida (*Scree Plot*). |

---

## 9. Imputación Múltiple con MICE

| Función | Paquete | Propósito en el proyecto |
| :--- | :--- | :--- |
| `colSums(is.na())` | `base` | Cuantifica el número exacto de valores perdidos (`NA`) por cada columna. |
| `plot_pattern()` | `ggmice` | Visualiza el mapa de patrones de ausencia simultánea en la matriz de datos. |
| `vis_miss()` / `gg_miss_upset()` | `naniar` | Muestran el porcentaje exacto de pérdida por variable e intersecciones de `NA`. |
| `mcar_test()` | `naniar` | Ejecuta la prueba formal de Little para evaluar el mecanismo MCAR. |
| `marginplot()` | `VIM` | Evalúa visualmente la dependencia entre variables para diagnosticar mecanismo MAR. |
| `plot_pred()` | `ggmice` | Grafica la matriz de predictores utilizada por el algoritmo MICE. |
| `mice()` | `mice` | Ejecuta la imputación múltiple por ecuaciones encadenadas (`pmm`, `logreg`, `m = 20`). |
| `ggmice()` / `densityplot()` | `ggmice` / `mice` | Validan la plausibilidad biológica y similitud de curvas entre datos observados e imputados. |
| `plot()` | `mice` | Genera *traceplots* de convergencia (media y DE) a lo largo de las iteraciones. |
| `complete()` | `mice` | Extrae las bases imputadas en formato largo (`"long"`) para verificación de proporciones. |
| `with()` / `pool()` | `mice` | Ajustan modelos en cada base imputada y combinan resultados bajo las Reglas de Rubin (incluyendo `fmi` y `riv`). |