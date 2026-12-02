# Microclima en salas de colecciones del MACN

Análisis estadístico en R de cómo el clima exterior afecta la temperatura interior de las salas de colecciones del Museo Argentino de Ciencias Naturales (MACN), y de la relación entre la temperatura y las capturas de insectos plaga.

Trabajo práctico final de la materia **Casos de Estudio en Estadística** (Facultad de Ciencias Exactas y Naturales, UBA, 2026), hecho a pedido de una investigadora del MACN.

📄 **Informe completo:** [`informe/Informe.pdf`](informe/Informe.pdf)

## Preguntas

1. ¿En qué medida y con qué retardo llegan las variaciones de la temperatura exterior a las salas?
2. ¿Tienen todas las salas el mismo aislamiento?
3. ¿Se puede pronosticar la temperatura interior del día con la información disponible a la mañana?
4. ¿Aumenta la tasa de capturas de insectos plaga en los períodos cálidos?

## Datos

- **Interior:** 14 series de temperatura registradas con dataloggers HOBO en 9 salas o colecciones, entre 2014 y 2025, con intervalos de muestreo de 15 minutos a 4 horas.
- **Exterior:** datos diarios abiertos del Servicio Meteorológico Nacional (estación Buenos Aires Observatorio, 87585), de 1991 a 2026.
- **Trampas:** capturas de coleópteros y lepidópteros en trampas de feromonas de tres salas, 2019–2020.

Los datos del museo no se incluyen en este repositorio. Ver [Reproducir el análisis](#reproducir-el-análisis).

## Métodos

- **Modelo de rezagos distribuidos con errores AR(1)**, ajustado por mínimos cuadrados generalizados (`nlme::gls`). La máxima (y la mínima) interior diaria se modela con la temperatura exterior del mismo día y de hasta 14 días anteriores, más un ciclo anual (seno y coseno). La cantidad de rezagos se elige por AIC, y se informa el efecto acumulado (la suma de los coeficientes) con su error estándar.
- **Comparación con el modelo habitual** del promedio de los últimos 3 días, mediante un test de razón de verosimilitud (modelos anidados).
- **Pronóstico fuera de la muestra** con validación de origen móvil (bloques de 30 días), con y sin la temperatura exterior del mismo día, y una **banda diaria de temperatura** calibrada con los errores de los días anteriores.
- **Diagnóstico:** comparación de estructuras de error AR(1), AR(2) y ARMA(1,1), residuos en el tiempo, normalidad, varianza constante y efecto del día de la semana.
- **Conteos de insectos:** modelos Poisson y binomial negativo con offset por los días de exposición, por la fuerte sobredispersión.

## Principales resultados

- En **todas** las salas la temperatura exterior influye sobre la interior. Lo que distingue a las salas es sobre todo la **velocidad** con que les llega el efecto.
- En las salas **expuestas**, la máxima interior sube entre 0,55 y 0,63 °C por cada °C de aumento sostenido de la máxima exterior, y casi todo el efecto llega en uno o dos días. En las **aisladas** se reparte a lo largo de una a dos semanas.
- El promedio de los últimos 3 días **subestima** el efecto en las salas aisladas: en una de ellas, casi cuatro veces.
- La máxima interior se pronostica con un error típico de 0,5 a 1,6 °C, y de menos de 0,5 °C en 9 de 11 series si se usa la temperatura interior ya medida. La banda diaria contiene el rango observado entre el 88 y el 94 % de los días.
- La tasa diaria de capturas de insectos aumenta un **23 % por cada °C** de temperatura exterior (IC 95 %: 12 % a 36 %).

<p align="center">
  <img src="resultados/figuras/fig_rezagos_acumulado.png" width="80%" alt="Efecto acumulado de la temperatura exterior según los días de rezago, por sala">
</p>

<p align="center">
  <img src="resultados/figuras/fig_modelo_pv.png" width="80%" alt="Temperatura interior observada y ajustada en los sectores de Paleovertebrados">
</p>

## Estructura

```
R/                    scripts del análisis, numerados en el orden en que se corren
resultados/figuras/   gráficos generados por los scripts
resultados/tablas/    tablas (.csv) generadas por los scripts
informe/              informe final (LaTeX y PDF)
```

| Script | Contenido |
|---|---|
| `01_modelo_temperatura.R` | Lectura de las series y primer modelo (promedio de 3 días, GLS con AR(1)) |
| `02_exploracion_datos.R` | Gráficos exploratorios de una sala |
| `03_modelo_rezagos.R` | Modelo de rezagos distribuidos para la máxima: elección de la ventana y efecto acumulado |
| `modelo_rezagos_minymax.R` | El mismo modelo para la máxima y la mínima |
| `04_analisis_trampas.R` | Modelos de conteo para las capturas de insectos |
| `05_modelo_pronostico.R` | Pronóstico fuera de la muestra con origen móvil |
| `06_diagnostico_residuos.R` | Comparación de estructuras de error |
| `07_dia_semana.R` | Efecto del día de la semana |
| `08_residuos_tiempo.R` | Residuos en el tiempo y ACF |
| `09_supuestos.R` | Normalidad y varianza constante de los residuos |
| `10_exploratorio.R` | Tabla descriptiva de las series |
| `11_banda_min_max.R` | Banda diaria de temperatura y su cobertura |
| `15_esquema_origen_movil.R` | Esquema de la validación con origen móvil |

## Reproducir el análisis

Los scripts se corren desde la raíz del repositorio (por ejemplo, abriendo el proyecto `.Rproj` en RStudio, o con `Rscript R/03_modelo_rezagos.R`). Esperan los datos en esta estructura, que no se publica:

```
datos/
  hobo/        exportaciones .txt de HOBOware (separador ";", coma decimal)
  smn/         smn_datos_meteorologicos_1991_2020.xlsx y smn_datos_meteorologicos_desde_2021.lst
  trampas/     capturas por trampa y fecha (.csv)
  procesados/  caché .rds del SMN, que los scripts generan solos
```

Los datos del SMN se pueden descargar de su [portal de datos abiertos](https://www.smn.gob.ar/descarga-de-datos). Los registros de los dataloggers y de las trampas pertenecen al MACN.

Paquetes: `tidyverse`, `lubridate`, `readxl`, `nlme`, `MASS`, `patchwork`, `scales`.

## Autores

Agustín Calo, Matías Cogno, Iván Agustín Bravo y Delfina Kiss (Grupo 3).
