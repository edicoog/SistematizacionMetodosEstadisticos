# Sistematización de Métodos Estadísticos (Grupo 5)

![R](https://img.shields.io/badge/Lenguaje-R-276DC3?style=flat&logo=r&logoColor=white)
![Quarto](https://img.shields.io/badge/Documentos-Quarto-75AADB?style=flat&logo=quarto&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen?style=flat)

**Universidad:** Universidad Privada San Juan Bautista (UPSJB)  
**Facultad / Escuela:** Medicina Humana  
**Curso:** Métodos Estadísticos  
**Docente:** SEGUNDO VICENTE CASTRO LOPEZ


  
**Grupo:** Grupo 5  

---

## Integrantes
* Oscco Gonzales, Edith
* Ugarte Magallanes, Clarivel
* Ormeño Mendoza, kiara

---

## Descripción del proyecto
Repositorio destinado a la documentación y sistematización del proceso de análisis estadístico aplicado a datos clínicos, utilizando flujos de trabajo reproducibles en R, RStudio y Quarto. El análisis central se desarrolla sobre la base de datos **`complicaciones_pie_diab.csv`** ($n = 262$ pacientes con pie diabético), abarcando desde la limpieza inicial hasta modelos multivariados, aprendizaje automático e imputación múltiple.

## Objetivo general
Sistematizar los procedimientos de análisis estadístico descriptivo, inferencial y multivariado para facilitar la interpretación clínica, organización y reproducción de los resultados.

## Objetivos específicos
* Organizar, depurar y preparar bases de datos clínicas.
* Aplicar métodos estadísticos descriptivos, inferenciales y de supervivencia.
* Elaborar tablas con formato de publicación científica y gráficos estadísticos exportables.
* Implementar técnicas de aprendizaje no supervisado e imputación múltiple de datos faltantes.
* Documentar de forma reproducible cada paso del análisis en código abierto.

---

## Estructura del repositorio

```text
SistematizacionMetodosEstadisticos_grupo_5/
├── data/                    # Bases de datos originales utilizadas en las sesiones y prácticas
├── documentos/              # Diccionario de variables y documentación metodológica
├── prácticas calificadas/   # Archivos fuente (.qmd) y reportes renderizados (.html) por práctica
├── resultados-graficos/     # Gráficos estadísticos exportados en alta calidad
├── resultados-tablas/       # Tablas de resultados exportadas a formato Word (.docx)
├── scripts/                 # Códigos y ejercicios de clase semanales
└── README.md                # Documentación principal del proyecto
```

Puedes consultar el detalle técnico y clínico de cada variable en el **[Diccionario de Variables](documentos/diccionario.md)**.

---

## Índice de Prácticas Calificadas

| Práctica | Enfoque estadístico aplicado | Archivo principal |
| :--- | :--- | :--- |
| **PC 1-1** | Importación de datos, exploración inicial y recodificación de IMC | `grupo_5_pc_1_1.qmd` |
| **PC 1-2** | Limpieza de datos, tratamiento de `NA` y transformaciones logarítmicas | `grupo_5_pc_1_2.qmd` |
| **PC 1-3** | Análisis descriptivo, matriz de correlación y Tabla 1 (formato JAMA) | `grupo_5_pc_1_3.qmd` |
| **PC 2-1** | Cálculo de tamaño de muestra (prevalencia, casos y controles, cohortes) y poder estadístico (`epiR`) | `grupo_05_pc_2_1.qmd` |
| **PC 2-2** | Pruebas de Chi-cuadrado, normalidad (Shapiro-Wilk) y regresión lineal simple | `grupo_05_pc_2_2.qmd` |
| **PC 2-3** | Prueba *t*, ANOVA, regresión lineal, regresión logística (OR) y Poisson (IRR) | `grupo_05-pc_2_3.qmd` |
| **PC 3-1** | Análisis de supervivencia: curvas de Kaplan-Meier, Log-Rank y regresión de Cox (HR) | `grupo_05_pc_3_1.qmd` |
| **PC 3-2** | Modelos logísticos univariados vs. multivariados, colinealidad (VIF) y selección *Stepwise* | `grupo_05_pc_3_2.qmd` |
| **PC 4-1** | Machine Learning no supervisado: agrupamiento jerárquico, K-Means y PCA | `grupo_05_pc_4_1.qmd` |
| **PC 4-2** | Diagnóstico de datos faltantes (MCAR/MAR) e imputación múltiple con MICE | `grupo_05_pc_4_2.qmd` |

---

## Metodología y reproducibilidad
1. **Recolección y depuración:** Importación desde `data/` y estandarización de variables clínicas.
2. **Análisis descriptivo e inferencial:** Resumen estratificado y contraste de hipótesis.
3. **Modelamiento avanzado:** Regresiones, análisis de supervivencia, clústeres e imputación múltiple.
4. **Visualización y reporte:** Exportación automatizada de tablas (`flextable` / `gtsummary`) y reportes reproducibles en Quarto.

### Herramientas y paquetes principales
* **Entorno:** R, RStudio y Quarto.
* **Paquetes clave:** `tidyverse`, `here`, `rio`, `gtsummary`, `flextable`, `finalfit`, `survival`, `survminer`, `performance`, `factoextra`, `cluster`, `mice`, `naniar` y `VIM`.

### Cómo reproducir este proyecto
1. Clona o descarga este repositorio en tu equipo.
2. Abre el proyecto en RStudio y verifica que los paquetes indicados estén instalados.
3. Abre cualquier archivo `.qmd` dentro de `prácticas calificadas/` y presiona **Render** para generar el reporte completo.

---

## Estado del proyecto
**Completado.** Todos los análisis, tablas, gráficos y documentación correspondiente al curso han sido sistematizados y verificados.

