# ConnectaTel | Análisis exploratorio y segmentación de clientes

## Objetivo
Evaluar el comportamiento de los clientes de ConnectaTel, empresa de telecomunicaciones en Latinoamérica, con información registrada hasta 2024. El proyecto busca identificar patrones de consumo, problemas de calidad, valores atípicos y segmentos de clientes para orientar estrategias comerciales, de retención y mejora de planes.

## Datasets

| Archivo | Filas | Columnas | Contenido |
|---|---:|---:|---|
| `plans.csv` | 2 | 8 | Planes Básico y Premium, precios, minutos, mensajes, GB incluidos y tarifas adicionales. |
| `users_latam.csv` | 4,000 | 8 | Identificador, nombre, edad, ciudad, fecha de registro, plan y fecha de baja. |
| `usage.csv` | 40,000 | 6 | Eventos de llamadas y mensajes, usuario, fecha, duración y longitud del mensaje. |

## Metodología

1. **Carga y exploración:** lectura de CSV con pandas, revisión de estructura, tipos y estadísticas descriptivas.
2. **Calidad de datos:** identificación de nulos, sentinels y fechas fuera del periodo de estudio.
3. **Limpieza:** sustitución de edad -999 por la mediana (47 años), conversión de `?` en ciudad a valores nulos y fechas de registro posteriores a 2024 a `NaT`.
4. **Perfil de usuario:** agregación de llamadas, mensajes y duración por `user_id`, seguida de una unión izquierda con la tabla de usuarios para construir `user_profile`.
5. **Análisis exploratorio:** estadísticas descriptivas, histogramas, boxplots y detección de outliers mediante IQR.
6. **Segmentación:** clasificación por edad y nivel de uso mediante `np.select()` y visualización con gráficos de barras.

## Calidad de los datos

| Variable | Nulos originales | Porcentaje |
|---|---:|---:|
| `city` | 469 | 11.725% |
| `churn_date` | 3,534 | 88.35% |
| `date` | 50 | 0.125% |
| `duration` | 22,076 | 55.19% |
| `length` | 17,896 | 44.74% |

El archivo de planes no presenta nulos. Se detectaron edades inválidas (-999), ciudades representadas mediante signos de interrogación y fechas de registro de 2026, fuera del periodo analizado. También se observaron abreviaturas de ciudades.

Los nulos de duración y longitud podrían ser estructurales según el tipo de evento (llamada o mensaje). Falta comprobarlo mediante una tabla cruzada con `type`; los conteos de nulos por sí solos no demuestran un mecanismo MAR. Se propuso eliminar los 50 eventos sin fecha, pero no se acredita su eliminación en el código compartido. Aunque inicialmente se propuso eliminar `churn_date`, esta columna permanece en `user_profile`; conviene conservarla y verificar si los nulos representan clientes sin baja registrada.

## Resultados principales

| Variable | Media | Mediana | Mínimo | Máximo |
|---|---:|---:|---:|---:|
| Edad (años) | 48.12 | 47 | 18 | 79 |
| Mensajes | 5.52 | 5 | 0 | 17 |
| Llamadas | 4.48 | 4 | 0 | 15 |
| Minutos de llamada | 23.32 | 19.78 | 0 | 155.69 |

El perfil contiene 4,000 usuarios, de los cuales 3,999 tienen métricas de uso disponibles. El plan Básico representa el 64.875% y el Premium el 35.125%.

Los histogramas muestran una distribución de edades relativamente extendida, mensajes concentrados entre 3 y 8, llamadas entre 2 y 7 y minutos de llamada principalmente entre 5 y 35. Las variables de consumo presentan asimetría positiva, especialmente los minutos. No se ha confirmado un modelo probabilístico mediante pruebas de ajuste.

### Valores atípicos

Se utilizó el límite superior Q3 + 1.5 × IQR.

| Variable | Límite superior | Outliers | Decisión recomendada |
|---|---:|---:|---|
| Edad | — | 0 | Conservar |
| Mensajes | 11.50 | 46 | Conservar si son válidos |
| Llamadas | 10.50 | 30 | Conservar si son válidos |
| Minutos de llamada | 61.86 | 109 | Revisar y conservar si son válidos |

Los valores extremos no constituyen necesariamente errores: pueden representar clientes con mayor consumo. Los conteos corresponden a cada variable y no deben sumarse como si fueran clientes distintos.

## Segmentación de clientes

### Por edad (`grupo_edad`)

| Segmento | Criterio |
|---|---|
| Joven | Menor de 30 años |
| Adulto | Desde 30 hasta menos de 60 años |
| Adulto Mayor | 60 años o más |

### Por uso (`grupo_uso`)

| Segmento | Criterio |
|---|---|
| Bajo uso | Llamadas < 5 y mensajes < 5 |
| Uso medio | Llamadas < 10 y mensajes < 10, excluyendo Bajo uso |
| Alto uso | Llamadas ≥ 10 o mensajes ≥ 10 |

Según la interpretación de los gráficos de segmentación, predominan los adultos de 30 a 59 años y los usuarios de uso medio. El segmento joven tiene menor representación. No se identifican niños en el rango de edades limpio (18–79 años). Los gráficos independientes no demuestran que los adultos concentren la mayoría de las llamadas ni que sean quienes presentan uso medio. No se dispone de frecuencias exactas por segmento en el material compartido.

## Recomendaciones comerciales

- **Adultos:** priorizar estrategias comerciales y de fidelización por su representación en la cartera.
- **Uso medio:** ofrecer promociones, paquetes adicionales y programas de fidelización que incentiven el consumo.
- **Jóvenes:** diseñar paquetes atractivos y accesibles para ampliar la participación de este segmento.
- **Alto uso:** ofrecer planes preferenciales ajustados a sus necesidades y favorecer su permanencia.
- **Bajo uso:** evaluar promociones que estimulen la utilización de los servicios.

### Próximos pasos estadísticos

Realizar un análisis cruzado entre edad y uso, comparar porcentajes dentro de cada grupo y evaluar una posible asociación mediante una prueba chi-cuadrado, si se cumplen sus supuestos. Comparar también consumo por plan y estudiar la retención utilizando `churn_date` una vez validado su significado.

```python
pd.crosstab(user_profile['grupo_edad'], user_profile['grupo_uso'],
            normalize='index') * 100
```

## Cómo reproducir el análisis

### Requisitos
Python 3, pandas, NumPy, Matplotlib, Seaborn y Jupyter Notebook o Google Colab.

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Ejecución en Google Colab

1. Descargar el notebook del repositorio y abrirlo en [Google Colab](https://colab.research.google.com/) mediante Archivo → Subir notebook.
2. Obtener los tres CSV originales del entorno del curso o de una fuente autorizada.
3. Cargar los archivos en Colab y ajustar las rutas de lectura. El notebook original utiliza `/datasets/`; si se cargan en `/content/`, sustituir las rutas correspondientes.
4. Ejecutar las celdas en orden, desde la importación hasta la segmentación.
5. Revisar las tablas, histogramas, boxplots y gráficos de barras.

### Estructura sugerida

```text
connectatel-analysis/
├── README.md
├── notebooks/
│   └── ConnectaTel_EDA.ipynb
└── data/  (solo archivos autorizados)
```

## Limitaciones y verificaciones pendientes

- El notebook original utiliza `cant_minutos_llamada`; mantener ese nombre de forma consistente.
- Un usuario no tiene métricas de uso tras la unión izquierda. La clasificación original con `np.select()` lo asignaría por defecto a Alto uso; verificar si corresponde a ausencia de actividad o de información antes de clasificarlo.
- Confirmar el tratamiento de fechas faltantes y la relación entre nulos y tipo de evento; completar la comparación de histogramas por plan y las etiquetas de los gráficos cuando corresponda.
- El análisis es descriptivo y no demuestra causalidad ni efectividad de las recomendaciones comerciales.
- No publicar nombres de clientes ni otros datos personales sin autorización. Revisar también las salidas guardadas del notebook antes de publicar.
- La documentación se basa en el código y las salidas compartidas; la ejecución integral con los CSV originales y la ruta definitiva del notebook no se han verificado.

## Conclusión

ConnectaTel presenta una cartera predominantemente adulta y de uso medio, con una mayor participación del plan Básico. La segmentación permite plantear estrategias diferenciadas de adquisición, consumo y retención. Se recomienda validar la calidad de los registros pendientes y cruzar los segmentos antes de adoptar decisiones comerciales definitivas.
