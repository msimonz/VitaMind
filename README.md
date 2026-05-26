# VitaMind — Modelo de datos, transformaciones y dashboard de bienestar digital

![Estado del proyecto](https://img.shields.io/badge/estado-finalizado-brightgreen)
![Herramienta](https://img.shields.io/badge/Power%20BI-dashboard-yellow)
![Modelo](https://img.shields.io/badge/modelo-dimensional-blue)
![Tema](https://img.shields.io/badge/tema-bienestar%20digital-purple)

## 1. Descripción general

**VitaMind** es un proyecto analítico orientado a estudiar patrones de bienestar digital, uso de redes sociales y sentimiento en publicaciones de redes. El proyecto integra tres fuentes de datos curadas para construir un modelo en **Power BI** que permita analizar:

- el uso promedio diario de redes sociales;
- señales de adicción o uso problemático;
- indicadores de bienestar como sueño, salud mental, estrés y felicidad;
- comportamiento digital en Instagram;
- sentimiento negativo por plataforma;
- diferencias por edad, género, país y plataforma.

El dashboard no tiene como propósito emitir diagnósticos clínicos. Su objetivo es identificar **tendencias analíticas**, posibles focos de atención y segmentos que podrían requerir estrategias preventivas de bienestar digital.

---

## 2. Objetivo del proyecto

Construir un modelo analítico en Power BI que permita integrar información de estudiantes, comportamiento digital y sentimiento en redes sociales para generar visualizaciones útiles sobre el impacto del uso de redes en jóvenes de **16 a 25 años**.

El modelo busca responder a necesidades como:

1. analizar el tiempo promedio de uso de redes sociales por edad, género y plataforma;
2. observar la relación entre uso intensivo y puntaje de adicción;
3. evaluar señales de bienestar digital como estrés, felicidad, sueño y salud mental;
4. identificar plataformas con mayor proporción de sentimiento negativo;
5. entregar indicadores claros para apoyar decisiones preventivas en instituciones educativas.

---

## 3. Archivos principales del proyecto

| Archivo | Descripción |
|---|---|
| `VITAMIND.pbix` | Archivo principal del dashboard construido en Power BI. |
| `Untitled12.ipynb` | Notebook usado para cargar, revisar, limpiar y exportar los datasets curados. |
| `students_clean.csv` | Dataset curado de estudiantes, uso de redes, bienestar y adicción. |
| `instagram_clean.csv` | Dataset curado de usuarios de Instagram, comportamiento digital y bienestar. |
| `sentiment_clean.csv` | Dataset curado de publicaciones, sentimiento, plataforma, país y métricas de interacción. |
| `Documento_Modelo_Datos_VitaMind.docx` | Documento metodológico del modelo de datos y transformaciones. |
| `Hallazgos_Dashboard_VitaMind.docx` | Documento de hallazgos e interpretación del dashboard. |
| `assets/` | Carpeta sugerida para almacenar las imágenes del dashboard usadas en este README. |

---

## 4. Fuentes de datos utilizadas

El modelo se construyó a partir de tres datasets curados:

| Fuente | Archivo curado | Rol dentro del modelo |
|---|---|---|
| Dataset de estudiantes | `students_clean.csv` | Base principal para medir uso de redes, sueño, salud mental, afectación académica, conflictos por redes y puntaje de adicción. |
| Dataset de Instagram | `instagram_clean.csv` | Base principal para medir comportamiento digital, sesiones, tiempo en feed/reels, engagement, estrés, felicidad y sueño. |
| Dataset de sentimiento | `sentiment_clean.csv` | Base para analizar sentimiento, plataforma, país, fecha y métricas de interacción como likes y retweets. |

---

## 5. Preparación inicial de datos en Python / Google Colab

Antes de construir el modelo en Power BI, se realizó una fase de curación en un notebook de Python. El proceso general fue:

1. importar librerías principales: `pandas` y `numpy`;
2. cargar los archivos originales:
   - `instagram_usage_lifestyle.csv`;
   - `sentimentdataset.csv`;
   - `Students Social Media Addiction.csv`;
3. revisar las primeras filas de cada dataset con `head()`;
4. inspeccionar estructura, tipos de datos y valores nulos con `info()` e `isnull().sum()`;
5. revisar duplicados con `duplicated().sum()`;
6. normalizar nombres de columnas usando:
   ```python
   df.columns = df.columns.str.strip().str.lower().str.replace(" ", "_")
   ```
7. revisar tipos de datos y valores únicos relevantes;
8. exportar los datasets curados:
   ```python
   df_instagram.to_csv("instagram_clean.csv", index=False)
   df_sentiment.to_csv("sentiment_clean.csv", index=False)
   df_students.to_csv("students_clean.csv", index=False)
   ```

Esta fase permitió dejar las fuentes listas para su carga en Power BI.

---

## 6. Tipo de modelo construido

El modelo de VitaMind fue diseñado como un **modelo dimensional orientado al análisis**, no como un modelo entidad-relación transaccional.

La decisión se tomó porque las fuentes no representan una misma base de usuarios. Es decir, el `student_id` del dataset de estudiantes y el `user_id` del dataset de Instagram **no identifican a la misma persona**. Por esa razón, no se relacionaron usuarios individuales entre fuentes.

En lugar de eso, se integraron las tablas a través de dimensiones comunes:

- segmento;
- país;
- plataforma;
- fecha.

Esto permite comparar grupos y tendencias sin asumir relaciones individuales inexistentes.

---

## 7. Modelo de datos en Power BI

El modelo final está compuesto por tablas de hechos y dimensiones.

### 7.1 Tablas de hechos

| Tabla | Tipo | Propósito |
|---|---|---|
| `FACT_ESTUDIANTES` | Hechos | Medir bienestar y riesgo: horas de uso, sueño, salud mental, conflictos por redes, afectación académica y `addicted_score`. |
| `FACT_INSTAGRAM` | Hechos | Medir comportamiento digital: minutos activos, sesiones por día, feed, reels, likes, comentarios, publicaciones y engagement. |
| `FACT_SENTIMIENTO` | Hechos | Medir clima emocional: texto, sentimiento, fecha, país, plataforma, likes y retweets. |

### 7.2 Dimensiones

| Tabla | Tipo | Propósito |
|---|---|---|
| `DIM_SEGMENTO` | Dimensión | Relacionar estudiantes e Instagram por grupos comparables usando edad, género, país y plataforma. |
| `DIM_PAIS` | Dimensión | Permitir análisis y filtros comunes por país. |
| `DIM_PLATAFORMA` | Dimensión | Permitir análisis comparativo por plataforma. |
| `DIM_FECHA` | Dimensión | Permitir análisis temporal del sentimiento. |

### 7.3 Diagrama lógico simplificado

```mermaid
erDiagram
    DIM_SEGMENTO ||--o{ FACT_ESTUDIANTES : segment_key
    DIM_SEGMENTO ||--o{ FACT_INSTAGRAM : segment_key

    DIM_PAIS ||--o{ FACT_ESTUDIANTES : country_clean
    DIM_PAIS ||--o{ FACT_INSTAGRAM : country_clean
    DIM_PAIS ||--o{ FACT_SENTIMIENTO : country_clean

    DIM_PLATAFORMA ||--o{ FACT_ESTUDIANTES : platform_clean
    DIM_PLATAFORMA ||--o{ FACT_INSTAGRAM : platform_clean
    DIM_PLATAFORMA ||--o{ FACT_SENTIMIENTO : platform_clean

    DIM_FECHA ||--o{ FACT_SENTIMIENTO : date

    FACT_ESTUDIANTES {
        string student_id
        int age
        string gender_clean
        string country_clean
        string platform_clean
        string age_group
        string segment_key
        decimal avg_daily_usage_hours
        decimal sleep_hours_per_night
        decimal mental_health_score
        decimal addicted_score
    }

    FACT_INSTAGRAM {
        string user_id
        int age
        string gender_clean
        string country_clean
        string platform_clean
        string age_group
        string segment_key
        decimal sessions_per_day
        decimal perceived_stress_score
        decimal self_reported_happiness
        decimal user_engagement_score
    }

    FACT_SENTIMIENTO {
        string text
        string sentiment
        string sentiment_group
        string country_clean
        string platform_clean
        date date
        int likes
        int retweets
    }

    DIM_SEGMENTO {
        int segment_id
        string age_group
        string gender_clean
        string country_clean
        string platform_clean
        string segment_key
    }

    DIM_PAIS {
        string country_clean
    }

    DIM_PLATAFORMA {
        string platform_clean
    }

    DIM_FECHA {
        date date
        int anio
        int mes
        string nombre_mes
    }
```

---

## 8. Lógica de integración entre fuentes

El punto metodológico más importante del proyecto fue evitar una relación incorrecta entre usuarios de distintos datasets.

### Problema encontrado

Las fuentes no comparten un identificador único común:

- `student_id` pertenece al dataset de estudiantes;
- `user_id` pertenece al dataset de Instagram;
- el dataset de sentimiento contiene publicaciones, no estudiantes identificables.

Por tanto, unir los datasets por ID habría generado una relación falsa.

### Solución aplicada

Se construyó una dimensión llamada `DIM_SEGMENTO`, basada en una llave compuesta:

```text
segment_key = age_group | gender_clean | country_clean | platform_clean
```

Ejemplo:

```text
19-21|Female|India|Instagram
```

Con esta llave se comparan grupos similares, no personas exactas. Esto permite analizar, por ejemplo, estudiantes mujeres de 19 a 21 años de un país determinado que usan Instagram frente a usuarios de Instagram del mismo segmento.

### Alcance de la interpretación

La comparación es válida a nivel agregado, pero no debe interpretarse como seguimiento individual.

---

## 9. Transformaciones realizadas en Power Query

### 9.1 Carga y renombrado de tablas

En Power BI se cargaron los tres archivos CSV curados y se renombraron como:

- `FACT_ESTUDIANTES`;
- `FACT_INSTAGRAM`;
- `FACT_SENTIMIENTO`.

### 9.2 Selección de variables

Se conservaron las variables relevantes para el objetivo del proyecto y se excluyeron columnas que no aportaban directamente al análisis.

#### `FACT_ESTUDIANTES`

Variables relevantes:

- `student_id`;
- `age`;
- `gender`;
- `academic_level`;
- `country`;
- `avg_daily_usage_hours`;
- `most_used_platform`;
- `affects_academic_performance`;
- `sleep_hours_per_night`;
- `mental_health_score`;
- `relationship_status`;
- `conflicts_over_social_media`;
- `addicted_score`.

#### `FACT_INSTAGRAM`

Variables relevantes:

- `user_id`;
- `app_name`;
- `age`;
- `gender`;
- `country`;
- `education_level`;
- `relationship_status`;
- `sleep_hours_per_night`;
- `perceived_stress_score`;
- `self_reported_happiness`;
- `daily_active_minutes_instagram`;
- `sessions_per_day`;
- `posts_created_per_week`;
- `reels_watched_per_day`;
- `stories_viewed_per_day`;
- `likes_given_per_day`;
- `comments_written_per_day`;
- `time_on_feed_per_day`;
- `time_on_reels_per_day`;
- `followers_count`;
- `average_session_length_minutes`;
- `content_type_preference`;
- `preferred_content_theme`;
- `user_engagement_score`.

Se excluyeron variables no centrales para el análisis de bienestar digital, como campos de salud física, monetización, seguridad de cuenta, configuración técnica y hábitos fuera del alcance.

#### `FACT_SENTIMIENTO`

Variables relevantes:

- `text`;
- `sentiment`;
- `timestamp`;
- `platform`;
- `retweets`;
- `likes`;
- `country`;
- `year`;
- `month`;
- `hour`;
- `date`.

Se eliminaron columnas sin valor analítico como:

- `unnamed:_0`;
- `unnamed:_0.1`;
- `user`;
- `hashtags`.

La columna `day` fue excluida porque el día puede obtenerse desde `timestamp` o `date`.

---

## 10. Normalización de texto

Se crearon columnas limpias para evitar errores de relación causados por diferencias de mayúsculas, minúsculas o espacios.

| Tabla | Columna limpia | Fórmula aplicada en Power Query |
|---|---|---|
| `FACT_ESTUDIANTES` | `country_clean` | `Text.Proper(Text.Trim([country]))` |
| `FACT_ESTUDIANTES` | `gender_clean` | `Text.Proper(Text.Trim([gender]))` |
| `FACT_ESTUDIANTES` | `platform_clean` | `Text.Proper(Text.Trim([most_used_platform]))` |
| `FACT_INSTAGRAM` | `country_clean` | `Text.Proper(Text.Trim([country]))` |
| `FACT_INSTAGRAM` | `gender_clean` | `Text.Proper(Text.Trim([gender]))` |
| `FACT_INSTAGRAM` | `platform_clean` | `Text.Proper(Text.Trim([app_name]))` |
| `FACT_SENTIMIENTO` | `country_clean` | `Text.Proper(Text.Trim([country]))` |
| `FACT_SENTIMIENTO` | `platform_clean` | `Text.Proper(Text.Trim([platform]))` |

---

## 11. Creación de grupos de edad

Se creó la columna `age_group` en `FACT_ESTUDIANTES` y `FACT_INSTAGRAM`.

| Condición | Resultado |
|---|---|
| Edad entre 16 y 18 | `16-18` |
| Edad entre 19 y 21 | `19-21` |
| Edad entre 22 y 25 | `22-25` |
| Fuera del rango definido | `Otro` |

Los registros clasificados como `Otro` se filtraron cuando aparecieron, ya que VitaMind se enfoca en jóvenes de 16 a 25 años.

---

## 12. Creación de `segment_key`

En `FACT_ESTUDIANTES` y `FACT_INSTAGRAM` se creó la llave compuesta `segment_key`:

```text
[age_group] & "|" & [gender_clean] & "|" & [country_clean] & "|" & [platform_clean]
```

Esta llave permite conectar ambas tablas con `DIM_SEGMENTO`.

---

## 13. Construcción de dimensiones

### 13.1 `DIM_SEGMENTO`

Se construyó a partir de referencias de `FACT_ESTUDIANTES` y `FACT_INSTAGRAM`.

Proceso:

1. conservar únicamente:
   - `age_group`;
   - `gender_clean`;
   - `country_clean`;
   - `platform_clean`;
   - `segment_key`;
2. anexar ambas referencias;
3. eliminar duplicados por `segment_key`;
4. agregar índice desde 1 como `segment_id`.

### 13.2 `DIM_PAIS`

Se construyó a partir de las tres tablas de hechos:

- `FACT_ESTUDIANTES`;
- `FACT_INSTAGRAM`;
- `FACT_SENTIMIENTO`.

Proceso:

1. conservar `country_clean`;
2. anexar las tres consultas;
3. eliminar duplicados.

### 13.3 `DIM_PLATAFORMA`

Se construyó a partir de las tres tablas de hechos:

- `FACT_ESTUDIANTES`;
- `FACT_INSTAGRAM`;
- `FACT_SENTIMIENTO`.

Proceso:

1. conservar `platform_clean`;
2. anexar las tres consultas;
3. eliminar duplicados.

### 13.4 `DIM_FECHA`

En `FACT_SENTIMIENTO` se creó la columna `date` a partir de `timestamp`:

```powerquery
Date.From([timestamp])
```

Luego se creó la tabla de fechas en DAX:

```DAX
DIM_FECHA =
CALENDAR(
    MIN(FACT_SENTIMIENTO[date]),
    MAX(FACT_SENTIMIENTO[date])
)
```

Columnas adicionales:

- `Año`;
- `Mes`;
- `Nombre Mes`.

---

## 14. Relaciones del modelo

Las relaciones se configuraron desde las dimensiones hacia las tablas de hechos con cardinalidad **uno a varios** y dirección de filtro **única**.

| Dimensión | Tabla relacionada | Campo | Justificación |
|---|---|---|---|
| `DIM_SEGMENTO` | `FACT_ESTUDIANTES` | `segment_key` | Analizar bienestar y adicción por segmento. |
| `DIM_SEGMENTO` | `FACT_INSTAGRAM` | `segment_key` | Analizar uso y engagement por el mismo tipo de segmento. |
| `DIM_PAIS` | `FACT_ESTUDIANTES` | `country_clean` | Comparar resultados por país. |
| `DIM_PAIS` | `FACT_INSTAGRAM` | `country_clean` | Comparar comportamiento digital por país. |
| `DIM_PAIS` | `FACT_SENTIMIENTO` | `country_clean` | Analizar clima emocional por país. |
| `DIM_PLATAFORMA` | `FACT_ESTUDIANTES` | `platform_clean` | Comparar uso y adicción por plataforma. |
| `DIM_PLATAFORMA` | `FACT_INSTAGRAM` | `platform_clean` | Comparar comportamiento digital por plataforma. |
| `DIM_PLATAFORMA` | `FACT_SENTIMIENTO` | `platform_clean` | Comparar sentimiento por plataforma. |
| `DIM_FECHA` | `FACT_SENTIMIENTO` | `date` | Analizar evolución temporal del sentimiento. |

No se crearon relaciones directas entre tablas de hechos.

---

## 15. Medidas principales del dashboard

Las medidas permiten convertir el modelo en indicadores de análisis.

### 15.1 Promedio de adicción

```DAX
Promedio Adicción =
AVERAGE(FACT_ESTUDIANTES[addicted_score])
```

Uso: medir nivel promedio de adicción por edad, género, país, plataforma o segmento.

### 15.2 Promedio de horas de uso

```DAX
Promedio Horas Uso =
AVERAGE(FACT_ESTUDIANTES[avg_daily_usage_hours])
```

En el dashboard se aplicó un ajuste de escala dividiendo entre 10, ya que el valor original aparecía en escala decimal sin separador visible. Esto permitió interpretar valores como `49,19` como aproximadamente `4,9` horas.

Versión ajustada sugerida:

```DAX
Promedio Horas Uso Ajustado =
DIVIDE(AVERAGE(FACT_ESTUDIANTES[avg_daily_usage_hours]), 10)
```

### 15.3 Promedio de sesiones

```DAX
Promedio Sesiones =
AVERAGE(FACT_INSTAGRAM[sessions_per_day])
```

Uso: analizar frecuencia de ingreso a la plataforma.

### 15.4 Promedio de estrés

```DAX
Promedio Estrés =
AVERAGE(FACT_INSTAGRAM[perceived_stress_score])
```

Uso: relacionar comportamiento digital con estrés percibido.

### 15.5 Promedio de felicidad

```DAX
Promedio Felicidad =
AVERAGE(FACT_INSTAGRAM[self_reported_happiness])
```

Uso: analizar bienestar subjetivo por grupo de edad o segmento.

### 15.6 Porcentaje de sentimiento negativo

Medida conceptual:

```DAX
% Sentimiento Negativo =
DIVIDE(
    CALCULATE(
        COUNTROWS(FACT_SENTIMIENTO),
        FACT_SENTIMIENTO[sentiment_group] = "Negativo"
    ),
    COUNTROWS(FACT_SENTIMIENTO)
)
```

Uso: medir la proporción de publicaciones con sentimiento negativo por plataforma, país o periodo.

---

## 16. Agrupación de sentimiento

La fuente de sentimiento no contenía únicamente categorías generales como `Positive`, `Neutral` y `Negative`, sino múltiples emociones específicas. Por esta razón se creó la variable `sentiment_group`.

La agrupación final permitió clasificar los registros en:

- `Positivo`;
- `Neutral`;
- `Negativo`.

Esta transformación simplificó la lectura del dashboard y permitió construir la visualización de sentimiento negativo por plataforma.

---

## 17. Dashboard construido en Power BI

El dashboard fue diseñado para pasar de una lectura general a una lectura específica:

1. indicadores KPI generales;
2. análisis de adicción por edad y género;
3. uso diario promedio por plataforma;
4. relación entre tiempo de uso y adicción;
5. sentimiento negativo por plataforma;
6. estrés y felicidad por grupo de edad.

---

## 18. Visualizaciones del dashboard

### 18.1 KPI principales

![KPIs del dashboard](assets/06_kpis_dashboard.png)

Los KPI resumen el estado general del fenómeno analizado:

| Indicador | Valor observado | Interpretación |
|---|---:|---|
| Adicción promedio | `6,44` | Nivel medio-alto de dependencia o uso problemático. |
| Horas diarias promedio | `4,92` | Exposición digital importante en la población analizada. |
| Salud mental promedio | `6,23` | Condición intermedia que debe interpretarse con otras variables. |
| Sentimiento negativo | `10,4 %` | Proporción agregada de publicaciones con tono negativo. |
| Estrés promedio | `20,00` | Señal relevante para analizar balance emocional por segmento. |

Estos indicadores ofrecen una lectura rápida del estado general del proyecto.

---

### 18.2 Adicción promedio por edad y género

![Adicción promedio por grupo de edad y género](assets/01_adiccion_promedio_edad_genero.png)

Esta visualización compara el puntaje promedio de adicción por grupo de edad y género.

| Grupo de edad | Femenino | Masculino | Lectura |
|---|---:|---:|---|
| `16-18` | `8,8` | `7,2` | Es el grupo con mayor puntaje promedio de adicción. |
| `19-21` | `6,5` | `6,7` | El nivel baja y se vuelve más equilibrado entre géneros. |
| `22-25` | `6,1` | `6,0` | Es el grupo con menor puntaje promedio dentro del análisis. |

**Hallazgo principal:** los estudiantes de 16 a 18 años concentran el mayor nivel promedio de adicción, especialmente en mujeres. A medida que aumenta el grupo de edad, el puntaje promedio disminuye.

---

### 18.3 Uso diario promedio por plataforma

![Uso diario promedio por plataforma](assets/02_uso_diario_plataforma.png)

Esta gráfica muestra las plataformas con mayor permanencia diaria promedio.

| Plataforma | Horas promedio |
|---|---:|
| WhatsApp | `6,5` |
| TikTok | `5,3` |
| Snapchat | `5,1` |
| WeChat | `5,0` |
| Instagram | `4,9` |
| Twitter | `4,9` |
| KakaoTalk | `4,7` |
| Facebook | `4,5` |
| VKontakte | `4,3` |
| YouTube | `4,1` |
| Line | `3,3` |
| LinkedIn | `2,5` |

**Hallazgo principal:** WhatsApp presenta el mayor uso diario promedio, seguido por TikTok y Snapchat. Esto sugiere que las estrategias de bienestar digital deberían priorizar las plataformas donde se concentra mayor tiempo de permanencia.

---

### 18.4 Relación entre tiempo diario de uso y nivel promedio de adicción

![Relación entre uso diario y adicción](assets/03_relacion_uso_adiccion.png)

El gráfico de dispersión analiza la relación entre:

- eje X: horas promedio de uso diario;
- eje Y: puntaje promedio de adicción;
- tamaño de burbuja: concentración relativa de registros o segmentos;
- color: plataforma.

**Lectura del gráfico:**

- Las plataformas ubicadas hacia la derecha tienen mayor tiempo promedio de uso.
- Las plataformas ubicadas hacia arriba tienen mayor puntaje promedio de adicción.
- Las burbujas grandes ayudan a identificar segmentos con mayor peso dentro del análisis.

**Hallazgo principal:** existe una relación positiva entre el tiempo diario de uso y el nivel promedio de adicción. Las plataformas ubicadas en la zona superior derecha representan escenarios prioritarios para prevención y acompañamiento digital.

---

### 18.5 Plataformas con mayor proporción de sentimiento negativo

![Sentimiento negativo por plataforma](assets/04_sentimiento_negativo_plataforma.png)

Esta visualización muestra las plataformas con mayor proporción de publicaciones clasificadas como negativas.

| Plataforma | % sentimiento negativo |
|---|---:|
| Facebook | `10,8 %` |
| Twitter | `10,3 %` |
| Instagram | `10,1 %` |

**Hallazgo principal:** Facebook, Twitter e Instagram son las plataformas con mayor proporción de sentimiento negativo dentro del análisis. Esto no debe interpretarse como diagnóstico de salud mental individual, sino como una señal agregada del clima emocional en las publicaciones analizadas.

---

### 18.6 Estrés y felicidad promedio por grupo de edad

![Estrés y felicidad por grupo de edad](assets/05_estres_felicidad_edad.png)

Esta gráfica compara el estrés promedio y la felicidad promedio por grupo de edad.

**Lectura del gráfico:**

- Las barras representan el promedio de estrés.
- La línea representa el promedio de felicidad.
- El grupo `16-18` presenta una señal relevante porque combina alto estrés con menor felicidad relativa frente a otros grupos.
- El grupo `22-25` muestra una felicidad promedio ligeramente superior.

**Hallazgo principal:** la visualización permite observar el balance emocional por edad. Los grupos donde el estrés se mantiene alto y la felicidad relativa baja deben priorizarse dentro de las estrategias de bienestar digital.

---

## 19. Hallazgos principales

### 19.1 Jóvenes de 16 a 18 años como grupo prioritario

El grupo de 16 a 18 años presenta los mayores puntajes promedio de adicción, especialmente en mujeres. Esto lo convierte en un segmento prioritario para acciones preventivas y de acompañamiento.

### 19.2 Mayor uso no implica diagnóstico, pero sí señal de riesgo

El gráfico de dispersión muestra una relación positiva entre horas de uso y puntaje promedio de adicción. Esta relación debe interpretarse como señal de riesgo agregada, no como diagnóstico individual.

### 19.3 WhatsApp, TikTok y Snapchat concentran mayor permanencia

WhatsApp, TikTok y Snapchat son las plataformas con mayor tiempo promedio diario. Esto permite orientar campañas de autocontrol de tiempo, pausas digitales y hábitos saludables.

### 19.4 Facebook, Twitter e Instagram concentran mayor sentimiento negativo

La proporción de sentimiento negativo es mayor en Facebook, Twitter e Instagram. Esta información sirve como insumo para monitorear posibles climas emocionales desfavorables.

### 19.5 Los KPI resumen una exposición digital importante

Los indicadores generales muestran:

- adicción promedio de `6,44`;
- uso promedio de `4,92` horas diarias;
- salud mental promedio de `6,23`;
- sentimiento negativo de `10,4 %`;
- estrés promedio de `20,00`.

En conjunto, los KPI indican que la población analizada tiene una exposición digital significativa y señales que justifican monitoreo preventivo.

---

## 20. Relación con los objetivos de analítica

| Objetivo | Visualizaciones relacionadas | Resultado obtenido |
|---|---|---|
| Analizar uso de redes por edad, género y plataforma | Uso diario por plataforma; adicción por edad y género | Se identificaron plataformas y grupos con mayor exposición. |
| Determinar relación entre uso y bienestar digital | Relación uso-adicción; estrés y felicidad por edad | Se observó una relación positiva entre tiempo de uso y adicción. |
| Evaluar señales académicas, sociales y emocionales | KPI, salud mental, sentimiento negativo, adicción | Se identificaron señales agregadas de riesgo digital. |
| Identificar perfiles de mayor exposición | `DIM_SEGMENTO`, filtros por edad, género, país y plataforma | Se priorizó el grupo de 16 a 18 años. |
| Proponer insumos preventivos | Hallazgos por plataforma y edad | Se generaron recomendaciones institucionales accionables. |

---

## 21. Principios de diseño aplicados en el dashboard

| Principio | Aplicación |
|---|---|
| Expresividad | Cada visualización representa una variable directamente relacionada con los objetivos: uso, adicción, bienestar o sentimiento. |
| Eficacia | Se usaron gráficos adecuados: barras para comparación, dispersión para relación entre variables y tarjetas para resumen. |
| Utilidad | Las visualizaciones ayudan a priorizar grupos, plataformas y señales de riesgo. |
| Integridad | Se evitaron indicadores no sustentados clínicamente y se documentó el ajuste de escala. |
| Perceptibilidad | Se usaron títulos claros, etiquetas visibles y reducción de ruido visual. |
| Veracidad | Los ejes muestran unidades e indicadores interpretables. |
| Intuitividad | El dashboard fluye de indicadores generales hacia análisis específicos. |
| Estética | Se mantuvo una paleta visual coherente con VitaMind. |
| Gestalt | Se aplicaron principios de agrupación, proximidad y figura-fondo para facilitar lectura. |

---

## 22. Recomendaciones derivadas del análisis

1. Priorizar estrategias preventivas en el grupo de 16 a 18 años.
2. Diseñar campañas de autocontrol del tiempo en plataformas de alta permanencia como WhatsApp, TikTok y Snapchat.
3. Usar la relación entre horas de uso y adicción como indicador de monitoreo preventivo.
4. Monitorear sentimiento negativo por plataforma para detectar posibles climas emocionales desfavorables.
5. Complementar el dashboard con orientación humana, encuestas periódicas y acompañamiento institucional.
6. Mantener separada la interpretación analítica de cualquier diagnóstico clínico.
7. Actualizar periódicamente los datasets para evaluar cambios en los patrones de uso y bienestar.

---

## 23. Limitaciones del análisis

- Los datasets no comparten identificadores únicos, por lo que la integración se realizó por segmentos y no por personas reales.
- Las métricas de bienestar y sentimiento son aproximaciones analíticas.
- El dashboard no reemplaza evaluaciones psicológicas, médicas o clínicas.
- Algunas variables requirieron ajustes de escala para ser interpretables.
- El dataset de Instagram ofrece mayor detalle de comportamiento digital que otras plataformas.
- El análisis de sentimiento depende de la clasificación disponible en la fuente original.
- Los resultados deben interpretarse como tendencias agregadas, no como conclusiones absolutas sobre individuos.

---

## 24. Cómo reproducir el proyecto

### 24.1 Requisitos

- Python 3.x o Google Colab;
- librerías:
  - `pandas`;
  - `numpy`;
- Power BI Desktop;
- archivos CSV originales;
- archivo `.pbix` del dashboard.

### 24.2 Paso 1: Curar datasets

Ejecutar el notebook `Untitled12.ipynb` para:

1. cargar los datasets originales;
2. revisar estructura, nulos y duplicados;
3. normalizar nombres de columnas;
4. exportar:
   - `students_clean.csv`;
   - `instagram_clean.csv`;
   - `sentiment_clean.csv`.

### 24.3 Paso 2: Cargar datos en Power BI

Importar los CSV curados en Power BI y renombrar las consultas como:

- `FACT_ESTUDIANTES`;
- `FACT_INSTAGRAM`;
- `FACT_SENTIMIENTO`.

### 24.4 Paso 3: Aplicar transformaciones en Power Query

Aplicar:

- normalización de texto;
- creación de `age_group`;
- creación de `segment_key`;
- creación de dimensiones;
- eliminación de columnas no relevantes;
- creación de `date` desde `timestamp`.

### 24.5 Paso 4: Crear relaciones

Configurar relaciones:

- de dimensiones a hechos;
- cardinalidad uno a varios;
- dirección de filtro única;
- sin relaciones directas entre tablas de hechos.

### 24.6 Paso 5: Crear medidas DAX

Crear medidas principales:

- `Promedio Adicción`;
- `Promedio Horas Uso`;
- `Promedio Horas Uso Ajustado`;
- `Promedio Sesiones`;
- `Promedio Estrés`;
- `Promedio Felicidad`;
- `% Sentimiento Negativo`.

### 24.7 Paso 6: Diseñar dashboard

Construir visualizaciones:

- tarjetas KPI;
- barras por edad y género;
- barras por plataforma;
- gráfico de dispersión;
- sentimiento negativo por plataforma;
- estrés y felicidad por edad.

---

## 25. Buenas prácticas aplicadas

- Uso de modelo dimensional para análisis.
- Separación entre hechos y dimensiones.
- Evitar relaciones directas incorrectas entre datasets distintos.
- Normalización de campos de texto para mejorar relaciones.
- Creación de una llave de segmento para integración agregada.
- Documentación de transformaciones y medidas.
- Uso de visualizaciones simples y explicables.
- Inclusión de limitaciones metodológicas.
- Interpretación responsable de métricas de bienestar y sentimiento.

---

## 26. Conclusión

VitaMind transforma tres fuentes independientes en un modelo analítico integrado sobre bienestar digital. La decisión más importante fue relacionar los datos mediante dimensiones compartidas, especialmente `DIM_SEGMENTO`, evitando asumir que los usuarios de las fuentes son las mismas personas.

El dashboard permite identificar segmentos con mayor exposición a riesgo digital, plataformas con mayor permanencia, posibles señales de clima emocional negativo y relaciones entre uso intensivo y puntaje promedio de adicción.

En conjunto, el proyecto ofrece una base clara para que instituciones educativas puedan tomar decisiones preventivas basadas en datos, siempre entendiendo que los resultados representan tendencias agregadas y no diagnósticos individuales.

---

## 27. Créditos y fuentes

Proyecto desarrollado como ejercicio de analítica y visualización de datos para el análisis de bienestar digital en jóvenes.

Fuentes utilizadas:

- `students_clean.csv`;
- `instagram_clean.csv`;
- `sentiment_clean.csv`;
- notebook de curación de datos en Google Colab;
- dashboard construido en Power BI;
- documento metodológico del modelo de datos;
- documento de hallazgos del dashboard.
