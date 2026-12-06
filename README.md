# ConnectaTel | Análisis exploratorio y segmentación de clientes

## Objetivo del proyecto

Analizar el comportamiento de los clientes de una empresa de telecomunicaciones en Latinoamérica, con información registrada hasta 2024, para identificar patrones de consumo, detectar valores atípicos, construir perfiles de clientes y proponer estrategias de fidelización y mejora de los planes comerciales.

## Datasets utilizados

| Archivo | Registros | Columnas | Contenido |
|---|---:|---:|---|
| `plans.csv` | 2 | 8 | Planes, tarifas, minutos, mensajes y GB incluidos; costos adicionales. |
| `users_latam.csv` | 4,000 | 8 | Identificador, edad, ciudad, fechas de registro y baja, plan contratado. |
| `usage.csv` | 40,000 | 6 | Eventos de llamadas y mensajes, fecha, duración y longitud. |

La unión se realiza mediante `user_id`. El archivo de planes se explora como contexto comercial; el perfil de clientes se construye uniendo usuarios y consumo agregado.

## Herramientas

Python 3, Pandas, NumPy, Matplotlib, Seaborn y Jupyter Notebook / Google Colab.

## Metodología

1. **Carga y exploración:** dimensiones, tipos de datos y primeras observaciones.
2. **Calidad de datos:** identificación de nulos, valores centinela, categorías y fechas fuera del periodo.
3. **Limpieza:** imputación de edades, normalización de ciudades y fechas, evaluación de nulos por tipo de evento.
4. **Perfil de consumo:** agregación por usuario de mensajes, llamadas y minutos; unión izquierda con la tabla de clientes y relleno con cero de métricas sin registros asociados.
5. **Análisis exploratorio:** estadísticas descriptivas, histogramas por plan y diagramas de caja; detección de valores extremos mediante IQR.
6. **Segmentación:** clasificación por edad y nivel de uso mediante `np.select()` y visualización de frecuencias.
7. **Interpretación comercial:** identificación de segmentos prioritarios y propuestas de retención y crecimiento.

## Calidad de datos

| Hallazgo | Registros | Tratamiento o interpretación |
|---|---:|---|
| Edad `-999` | 55 | Sustitución por la mediana válida (48 años). |
| Ciudad `?` | 96 | Conversión a nulo. |
| Ciudad originalmente nula | 469 | Se conserva como dato desconocido; total posterior: 565. |
| Fecha de registro de 2026 | 40 | Conversión a `NaT` por estar fuera del periodo. |
| Fecha de consumo nula | 50 | Se conserva el evento en la agregación, sin atribuirle una fecha. |
| Duración nula | 22,076 | Se conserva; asociada principalmente a mensajes. |
| Longitud nula | 17,896 | Se conserva; asociada principalmente a llamadas. |
| Fecha de baja nula | 3,534 | Se conserva; puede representar clientes sin baja registrada. |

Los nulos de duración corresponden al 99.93% de los mensajes y al 0% de las llamadas; los de longitud, al 99.93% de las llamadas y al 0% de los mensajes. El patrón depende del tipo de evento y es principalmente estructural. Existen excepciones con valores presentes en campos no habituales que merecen revisión. Los 50 eventos sin fecha impiden confirmar que todo el consumo agregado pertenezca estrictamente a 2024.

## Resultados principales

### Estadísticas por cliente

| Variable | Media | Mediana | Mínimo | Máximo |
|---|---:|---:|---:|---:|
| Edad (años) | 48.14 | 48 | 18 | 79 |
| Mensajes | 5.52 | 5 | 0 | 17 |
| Llamadas | 4.48 | 4 | 0 | 15 |
| Minutos de llamadas | 23.31 | 19.78 | 0 | 155.69 |

El plan Básico representa el 64.875% de los clientes (2,595) y Premium el 35.125% (1,405). No hay menores de edad en el perfil analizado.

### Segmentación por edad

| Segmento | Edad | Clientes | Porcentaje |
|---|---|---:|---:|
| Joven | 18–29 | 760 | 19.00% |
| Adulto | 30–59 | 2,018 | 50.45% |
| Adulto Mayor | 60–79 | 1,222 | 30.55% |

### Segmentación por uso

| Segmento | Criterio | Clientes | Porcentaje |
|---|---|---:|---:|
| Bajo uso | Llamadas y mensajes menores de 5 | 779 | 19.475% |
| Uso medio | Ambas métricas menores de 10, excluyendo Bajo uso | 2,943 | 73.575% |
| Alto uso | Al menos una métrica igual o superior a 10 | 278 | 6.950% |

### Valores atípicos

Se utiliza el límite superior `Q3 + 1.5 × IQR` para las variables de consumo.

| Variable | Límite superior | Outliers |
|---|---:|---:|
| Mensajes | 11.50 | 46 |
| Llamadas | 10.50 | 30 |
| Minutos de llamadas | 61.87 | 109 |

No se identifican outliers de edad. Se conservan los valores extremos de consumo porque no existe evidencia suficiente para eliminarlos como errores; pueden reflejar clientes intensivos. Los conteos corresponden a cada variable y no deben sumarse como clientes únicos.

## Conclusiones y recomendaciones comerciales

- **Adultos:** priorizar estrategias de fidelización por ser el segmento etario más numeroso.
- **Uso medio:** ofrecer promociones y paquetes adicionales; concentra el 73.575% de la cartera.
- **Alto uso:** evaluar ofertas preferenciales y opciones de mayor capacidad para favorecer la permanencia.
- **Jóvenes:** explorar paquetes accesibles y atractivos para ampliar su participación.
- **Bajo uso:** estudiar las causas de menor actividad y probar incentivos de consumo.
- **Valores extremos:** revisar su consistencia y aprovecharlos para entender necesidades de usuarios intensivos.

El segmento de uso medio ofrece alcance comercial por su tamaño; el de alto uso presenta potencial de monetización. La rentabilidad no se ha calculado y requeriría información adicional de ingresos y costos. Como análisis futuro se propone cruzar edad, uso y plan contratado, así como estudiar la retención.

## Cómo ejecutar el notebook

### Google Colab

1. Descarga o clona el repositorio: [connectatel-analysis](https://github.com/VioletaCortesHernandez/connectatel-analysis).
2. Abre [Google Colab](https://colab.research.google.com/) y selecciona **Archivo → Subir notebook**. Selecciona `S7 Version-Estudiante-Project-ConnectaTel (3).ipynb` (o el nombre con el que se haya publicado).
3. Consigue los tres CSV originales y súbelos al entorno de Colab. El notebook utiliza rutas absolutas `/datasets/`. Puedes crear esa carpeta con `!mkdir -p /datasets` y copiar los archivos desde `/content/` con `!cp /content/plans.csv /content/users_latam.csv /content/usage.csv /datasets/`. Alternativamente, modifica las tres rutas de carga para apuntar a la ubicación real de los archivos.
4. Selecciona **Entorno de ejecución → Reiniciar sesión y ejecutar todo** (o ejecuta las celdas en orden).
5. Revisa las tablas, gráficos y conclusiones.

### Ejecución local

```bash
git clone https://github.com/VioletaCortesHernandez/connectatel-analysis.git
cd connectatel-analysis
python -m pip install pandas numpy matplotlib seaborn notebook
jupyter notebook
```

Coloca los CSV en una carpeta local `datasets/` y modifica las rutas del notebook a `datasets/plans.csv`, `datasets/users_latam.csv` y `datasets/usage.csv` si no existe `/datasets/` en tu equipo.

## Guía de reproducción

- Utilizar los mismos archivos originales y mantener sus nombres y columnas.
- Ejecutar desde un entorno limpio, comenzando por la carga de datos para evitar aplicar las transformaciones sobre tablas ya modificadas.
- Mantener el corte temporal de 2024, las reglas de imputación, los umbrales de segmentación y el factor IQR de 1.5.
- Verificar que el perfil final contenga 4,000 clientes y que cada distribución de segmentos sume 100%.
- Comparar las estadísticas y los conteos de outliers con las tablas de este documento.

Los resultados documentados proceden de las salidas guardadas en el notebook. Para reproducirlos de forma independiente se necesitan los CSV originales; su disponibilidad en el repositorio debe comprobarse. No se fijaron versiones exactas de las bibliotecas en el notebook.
