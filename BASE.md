# Marketing Mix Model - Informe Ejecutivo

## Executive Summary

Este proyecto construye un Marketing Mix Model semanal para estimar la contribución incremental de los principales bloques de marketing sobre ventas, controlar efectos de base y traducir el resultado en métricas accionables de negocio: contribución, ROI, curvas de respuesta y redistribución presupuestaria.

El modelo final trabaja con canales agrupados para reducir multicolinealidad: Digital Perf., Digital Awareness, Offline, CRM / Email. La lectura ejecutiva principal es que el modelo debe usarse como herramienta de dirección y priorización, no como medición causal perfecta canal a canal.

- Periodo analizado: 2020-01-13 a 2024-12-30
- Observaciones semanales: 260
- Ventas reales acumuladas: 766.017.197 €
- Contribución modelada de marketing: 374.623.796 €
- Contribución modelada de base y controles: 391.393.401 €
- Canal con mayor ROI estimado: CRM / Email (24,27)
- Canal con mayor venta atribuida: Digital Awareness (114.871.091 €)

### Interpretación de la serie de ventas semanales

La forma escalonada de la serie de ventas no responde a una demanda orgánica y continua, sino a una **demanda inducida y controlada por la empresa**.

En el sector moda, especialmente en modelos tipo Inditex, la compañía no se limita a responder al consumidor, sino que **marca el ritmo del mercado** mediante:

- Lanzamientos de colecciones y nuevos productos  
- Estrategias de escasez (ediciones limitadas)  
- Calendario comercial (rebajas, Black Friday, Navidad)  
- Control del stock y la distribución  
- Activación de marketing en momentos concretos  

Como consecuencia, las ventas no crecen de forma progresiva, sino que presentan **saltos de nivel (step changes)** seguidos de periodos de estabilidad.

En resumen, la gráfica refleja una **demanda gestionada estratégicamente**, donde la empresa decide cuándo generar picos de ventas, en lugar de depender únicamente del comportamiento natural del consumidor.

## Model Specification

El modelo principal es un ElasticNetCV con coeficientes positivos. La especificación combina:

- Variables de marketing agrupadas y transformadas para representar acumulación temporal y saturación.
- Variables de control de demanda base: tendencia, calendario, estacionalidad, clima, eventos y actividad web.
- Regularización ElasticNet para estabilizar coeficientes ante correlaciones entre variables.
- Curvas de respuesta para interpretar rendimientos decrecientes y alimentar escenarios de optimización.

Parámetros finales del modelo:

| Parámetro | Valor |
|---|---:|
| Modelo | ElasticNetCV |
| alpha seleccionado | 0,7017 |
| l1_ratio seleccionado | 0,10 |
| Intercepto | 2.946.220 € |
| Nº variables finales | 22 |

## Model KPIs

Estas métricas se calculan sobre los objetos finales ya ajustados del notebook. No se reentrena el modelo.

| KPI | Valor | Lectura |
|---|---:|---|
| R² in-sample | 0,885 | Capacidad explicativa sobre el histórico usado para el ajuste final. |
| MAPE in-sample | 7,53% | Error porcentual medio absoluto sobre ventas semanales. |
| Ventas reales | 766.017.197 € | Total observado en el periodo. |
| Ventas predichas | 766.017.197 € | Total estimado por el modelo ajustado. |

## Channel Contribution & ROI

La tabla combina inversión, ventas atribuidas y ROI por grupo de marketing. El ROI debe interpretarse como ventas atribuidas por euro invertido dentro de la especificación del modelo, no como beneficio neto financiero.

| Canal / grupo | Canales incluidos | Inversión | Ventas atribuidas | % ventas | % inversión | ROI |
| --- | --- | --- | --- | --- | --- | --- |
| CRM / Email | Email CRM | 2.933.929 € | 71.211.477 € | 9,3% | 4,9% | 24,27 |
| Digital Awareness | Display, Video Online | 13.857.063 € | 114.871.091 € | 15,0% | 23,2% | 8,29 |
| Offline | Radio Local, Exterior, Prensa | 19.230.564 € | 85.659.456 € | 11,2% | 32,1% | 4,45 |
| Digital Perf. | Paid Search, Social Paid | 23.820.560 € | 102.881.773 € | 13,4% | 39,8% | 4,32 |

### Descomposición Base vs Marketing

| Bloque | Contribución | % del total modelado |
| --- | --- | --- |
| Base y controles | 391.393.401 € | 51,1% |
| Digital Awareness | 114.871.091 € | 15,0% |
| Digital Perf. | 102.881.773 € | 13,4% |
| Offline | 85.659.456 € | 11,2% |
| CRM / Email | 71.211.477 € | 9,3% |

## Model Coefficients

Los coeficientes beta están en escala estandarizada porque el modelo se entrena con variables escaladas. Por tanto, sirven para comparar dirección e intensidad relativa dentro del modelo, pero no deben leerse como euros directos por euro invertido.

| Variable | Tipo | Coeficiente beta | Interpretación |
| --- | --- | --- | --- |
| log_trend | Tendencia / calendario | 152.915,22 | Relación incremental positiva en escala estandarizada |
| year_2024 | Tendencia / calendario | 143.977,94 | Relación incremental positiva en escala estandarizada |
| digital_awareness | Marketing | 110.891,15 | Relación incremental positiva en escala estandarizada |
| digital_perf | Marketing | 91.301,26 | Relación incremental positiva en escala estandarizada |
| offline | Marketing | 80.270,44 | Relación incremental positiva en escala estandarizada |
| crm | Marketing | 70.183,04 | Relación incremental positiva en escala estandarizada |
| year_2023 | Tendencia / calendario | 68.463,67 | Relación incremental positiva en escala estandarizada |
| fourier_sin1 | Estacionalidad / eventos | 50.782,10 | Relación incremental positiva en escala estandarizada |
| year_2022 | Tendencia / calendario | 42.202,04 | Relación incremental positiva en escala estandarizada |
| fourier_sin2 | Estacionalidad / eventos | 30.649,29 | Relación incremental positiva en escala estandarizada |
| temperatura_media_c | Contexto externo | 27.623,57 | Relación incremental positiva en escala estandarizada |
| sesiones_web_lag1 | Control digital | 20.252,42 | Relación incremental positiva en escala estandarizada |
| festivo_local_flag | Control | 11.111,18 | Relación incremental positiva en escala estandarizada |
| lluvia_indice | Contexto externo | 9.130,39 | Relación incremental positiva en escala estandarizada |
| semana_santa_flag | Estacionalidad / eventos | 6.800,09 | Relación incremental positiva en escala estandarizada |
| payday_flag | Control | 0,00 | Sin señal incremental tras regularización |
| black_friday_flag | Estacionalidad / eventos | 0,00 | Sin señal incremental tras regularización |
| rebajas_flag | Control | 0,00 | Sin señal incremental tras regularización |
| fourier_cos1 | Estacionalidad / eventos | 0,00 | Sin señal incremental tras regularización |
| year_2021 | Tendencia / calendario | 0,00 | Sin señal incremental tras regularización |
| fourier_cos2 | Estacionalidad / eventos | 0,00 | Sin señal incremental tras regularización |
| navidad_flag | Estacionalidad / eventos | 0,00 | Sin señal incremental tras regularización |

Interpretación:

- Un beta positivo indica que, manteniendo el resto constante, la variable aporta señal incremental positiva.
- Un beta igual a cero significa que la regularización no encuentra señal incremental suficiente en esa variable frente al resto del set.
- En MMM con canales correlacionados, el coeficiente individual puede ser inestable; por eso se contrasta con contribuciones, ROI, curvas de respuesta y validaciones auxiliares.

## Response Curves

Las curvas de respuesta se usan para representar rendimientos decrecientes: a medida que aumenta la inversión, el incremento marginal de ventas tiende a reducirse. Esta lógica evita asumir una relación lineal pura entre inversión y ventas.

| Canal / grupo | Parametro k | Inversión anual base | Budget actual optimización | Budget óptimo |
| --- | --- | --- | --- | --- |
| Digital Perf. | 144.377 € | 4.764.112 € | 4.764.112 € | 3.194.809 € |
| Digital Awareness | 214.460 € | 2.771.413 € | 2.771.413 € | 3.770.113 € |
| Offline | 164.940 € | 3.846.113 € | 3.846.113 € | 4.382.995 € |
| CRM / Email | 14.848 € | 586.786 € | 586.786 € | 652.082 € |

Lectura de negocio:

- Un canal puede tener ROI histórico alto y, aun así, mostrar menor ROI marginal si ya está cerca de saturación.
- La optimización no debe mover todo el presupuesto al canal con mayor ROI histórico; debe considerar el retorno marginal esperado.
- Los parámetros de saturación dependen del histórico observado, por lo que extrapolar muy lejos del rango de inversión es arriesgado.

## Budget Optimization Results

La optimización se basa en SLSQP y redistribuye presupuesto entre grupos bajo las restricciones definidas en el notebook. El resultado debe leerse como una recomendación de mix, no como garantía causal de ventas.

### Current vs Optimal Budget

| Canal / grupo | Inversión actual | Inversión óptima | Cambio | Cambio % | Multiplicador |
| --- | --- | --- | --- | --- | --- |
| Digital Perf. | 4.764.112 € | 3.194.809 € | -1.569.303 € | -32,9% | 0,67 |
| Digital Awareness | 2.771.413 € | 3.770.113 € | 998.701 € | 36,0% | 1,36 |
| Offline | 3.846.113 € | 4.382.995 € | 536.883 € | 14,0% | 1,14 |
| CRM / Email | 586.786 € | 652.082 € | 65.297 € | 11,1% | 1,11 |
| Total | 11.968.423 € | 12.000.000 € | 31.577 € | 0,3% | 1,00 |

### Scenario Comparison

| Escenario | Presupuesto | Ventas estimadas | Delta vs actual | ROI escenario |
| --- | --- | --- | --- | --- |
| Conservador (-10%) | 10.800.000 € | 150.507.454 € | -2.695.985 € | 13,94 |
| Base (=) | 12.000.000 € | 156.207.159 € | 3.003.720 € | 13,02 |
| Agresivo (+15%) | 13.800.000 € | 164.241.966 € | 11.038.527 € | 11,90 |

### Direct Validation

Esta validación comprueba que el simulador reproduce correctamente el baseline y que el mix óptimo se calcula con `predict` directo sobre el modelo, no por interpolación.

| Test | Resultado | Lectura |
| --- | ---: | --- |
| Baseline, m = 1 | +0,00 €/año | El escenario actual queda correctamente calibrado como punto de referencia. |
| Mix óptimo | +3,00 M€/año | La reasignación óptima estima una ganancia anual manteniendo prácticamente el mismo presupuesto. |

| Canal / grupo | Multiplicador óptimo | Delta aislado |
| --- | ---: | ---: |
| Digital Performance | 0,67x | -5,37 M€/año |
| Digital Awareness | 1,36x | +5,58 M€/año |
| Offline | 1,14x | +1,68 M€/año |
| CRM / Email | 1,11x | +1,12 M€/año |

Lectura: los deltas aislados muestran el efecto de mover cada canal por separado al multiplicador óptimo, dejando el resto en baseline. No deben sumarse directamente para explicar la ganancia final, porque el resultado principal se calcula con todos los cambios aplicados simultáneamente y bajo restricción de presupuesto total.

## Consistency Checks

| Chequeo | Resultado | Lectura |
| --- | --- | --- |
| Peso de marketing en la descomposición | 48,9% | El marketing explica una parte relevante, pero no sustituye a la base estructural. |
| Peso de base y controles | 51,1% | La demanda base sigue siendo el principal bloque de ventas modeladas. |
| Máxima correlación entre grupos de marketing | 0,96 | Sirve como control de multicolinealidad residual tras agrupar canales. |
| Coeficientes anulados por regularización | 7 | Variables sin señal incremental suficiente frente al resto del set. |
| Diferencia presupuesto actual vs óptimo | 31.577 € | La optimización redistribuye inversión manteniendo prácticamente el presupuesto total. |

## Model Limitations

- El modelo usa datos agregados semanales, por lo que la identificación causal canal a canal es limitada.
- La multicolinealidad entre canales puede desplazar atribución entre variables, especialmente cuando las campañas se activan en los mismos periodos.
- El ROI es una métrica de ventas atribuidas, no de margen ni beneficio. Para decisión financiera debería conectarse con margen bruto, costes variables y restricciones comerciales.
- Los canales con poca variación temporal o inversión muy sincronizada con otros canales son más difíciles de identificar.
- Las curvas de respuesta son más fiables dentro del rango histórico de inversión observado que en extrapolaciones agresivas.
- Las métricas reportadas son del ajuste final sobre histórico completo; sirven para lectura del modelo, no como prueba independiente de performance futura.

## Final Business Recommendations

1. Usar el modelo como brújula de asignación presupuestaria entre grandes bloques, no como verdad exacta a nivel de canal individual.
2. Priorizar decisiones combinando tres señales: ROI histórico, contribución atribuida y ROI marginal de las curvas de respuesta.
3. Mantener lectura prudente de CRM / Email: puede aparecer muy eficiente por bajo coste relativo, pero no debe compararse de forma directa con medios de awareness u offline sin considerar objetivos y costes fijos.
4. Evaluar Digital Awareness y Offline por contribución incremental y papel de construcción de demanda, no solo por ROI inmediato.
5. Usar la optimización SLSQP como escenario recomendado de mix y contrastarlo con restricciones reales de negocio, capacidad operativa, mínimos de campaña y estrategia de marca.
6. Para evolucionar el MMM, incorporar validaciones externas: experimentos geográficos, holdouts, tests incrementales o información de margen.
