# Exner v3.0.2 · Evaluación de los dos asistentes de IA y costos de la API · 2026-12-23–24

[한국어](./README.md) | [English](./README.en.md) | [日本語](./README.ja.md) | [Español](./README.es.md) | [Português (Brasil)](./README.pt-BR.md)

[Notas de la versión v3.0.1](../../releases/v3.0.1/README.es.md) · [Notas de la versión v3.0.2](../../releases/v3.0.2/README.es.md) · [Resultados por configuración en CSV](./comparisons.csv) · [Registro técnico original en inglés](./evidence.md)

Con la actualización, el asistente de codificación comprueba con más detalle los códigos ingresados y el de interpretación explica cómo se relacionan los recuentos con las filas y láminas originales. En el último conjunto de preguntas simuladas, la configuración revisada de **GPT-6 Luna** superó **139/150** comprobaciones automáticas, frente a **82/150** con la configuración anterior. Aun así, cometió errores graves en ocho respuestas. Contraste los códigos propuestos, las filas y los recuentos con el registro original. Por sí solos, estos resultados no justifican volver a calcular un Sumario Estructural existente.

Tanto v3.0.1 como v3.0.2 utilizan **GPT-6 Luna con un nivel de razonamiento medio y procesamiento Standard**. En v3.0.2, los dos asistentes y la función de resumen de conversaciones emplean este único modelo, sin llamadas adicionales a Decisions. En este documento llamamos v12 al conjunto revisado de instrucciones y datos con los que se presenta cada caso a los asistentes. Estos números de versión internos identifican cambios en la información que recibe el modelo y son independientes de las versiones de la aplicación y de los modelos. También evaluamos GPT-6.1 Terra con razonamiento medio, que no está disponible en esta versión.

## Costo de la API durante el desarrollo y las pruebas

Según los registros conservados entre 2026-09 y 2026-12-24, estimamos que **el uso de la API de OpenAI para desarrollar y verificar la aplicación web de pago v3 costó unos 382.20 dólares**. Si incluimos las pruebas exploratorias de los dos asistentes realizadas antes de adoptar la aplicación web de pago como referencia, la estimación asciende a **unos 383.60 dólares**. Calculamos ambas cifras a partir del uso registrado y de las tarifas vigentes en cada momento. No pudimos verificar los créditos descontados, los importes facturados ni los pagos netos.

Los siete estudios (2026-12) generaron 37,963 respuestas simuladas. El costo registrado de la generación de respuestas, la búsqueda de referencias, la clasificación, la evaluación automática y otras operaciones fue de **368.404971 dólares**. La búsqueda y la evaluación también utilizan la API, por lo que el número de respuestas difiere del número de llamadas. Excluimos del total 12 solicitudes a la API de diciembre cuyo uso no pudimos confirmar. Sumamos por separado los 0.002393 dólares de la comprobación de ambos asistentes después del lanzamiento.

[Descargar el desglose de costos por estudio y los criterios de inclusión en CSV](./api-costs.csv)

| Período de 2026, hora de Corea | Operaciones incluidas en los registros | Costo estimado de OpenAI en USD |
| --- | --- | ---: |
| 09-13 – 09-24 | Pruebas piloto iniciales, pruebas interrumpidas y completadas en el navegador, comparaciones de modelos, búsqueda de referencias y comprobaciones del despliegue | 10.838103910 |
| 10-27 – 10-28 | 150 ejecuciones cerradas, una interrumpida y una comprobación independiente del uso de Decisions | 2.955950840 |
| 11-04 | Una comprobación de la conexión directa a GPT-6 Luna | 0.000003600 |
| 12-23 – 12-24 | Siete estudios de evaluación, incluidos los gastos complementarios de investigación registrados | 368.404971000 |
| 12-24 | Comprobación posterior al lanzamiento, con 0.000939 en codificación y 0.001454 en interpretación | 0.002393000 |
| **Subtotal de la aplicación web de pago** | **Suma de las filas marcadas con `v3` en el [CSV de costos](./api-costs.csv)** | **382.201422350** |
| Pruebas exploratorias previas (2026-10) | 28 ejecuciones anteriores a la adopción de la aplicación web de pago como referencia fija | 1.395313520 |
| **Total con las pruebas exploratorias** | **Suma de las filas `v3` y `exploratory`** | **383.596735870** |

Los decimales adicionales permiten reproducir las sumas de los importes registrados. Algunos totales ya se habían redondeado en la fuente. El costo de los experimentos incluye comparaciones de configuraciones que no se incorporaron a la aplicación. Para consultar las estimaciones por cada 100 respuestas, vea la [comparación de configuraciones](./comparisons.csv). Multiplicar esas tarifas por el número de respuestas dejaría fuera las llamadas de evaluación y contaría varias veces algunas solicitudes compartidas.

### Cómo comprobar las cifras

- **2026-09** · La [comparación de tres modelos](../2026-09-23/results.json) costó USD 5.988357 en 870 llamadas. Para la segunda evaluación se utilizaron las mismas respuestas. Otra comparación sobre los códigos de movimiento costó USD 0.135558. La [prueba piloto híbrida](../2026-09-23/results-hybrid-pilot.json), las 40 llamadas adicionales con razonamiento bajo que reutilizaron decisiones guardadas de Jev y la [prueba con preguntas reservadas](../2026-09-23/results-hybrid-holdout.json) tuvieron un costo por uso de GPT de USD 0.351681125, 0.337948125 y 0.529538660, respectivamente. El [inventario de 26 ejecuciones](../2026-09-24/luna-cost-inventory.json) sumó USD 2.369002. El CSV también incluye las pruebas anteriores y las comprobaciones de conexión. El importe de USD 0.014599 de una solicitud interrumpida incluye la representación vectorial de la pregunta y sustituye al importe reservado. Para otras tres generaciones interrumpidas constan reservas internas de USD 0.013728, 0.013728 y 0.088180. Solo se incluye en el subtotal el costo medido de sus representaciones vectoriales.
- **2026-10** · En cinco comparaciones de Decisions y GPT-6.1 Terra, dos comparaciones con un solo modelo por configuración y 143 experimentos con GPT-6 Luna se registraron 4,490 intentos. Las ejecuciones cerradas sumaron USD 2.936340005. En la ejecución interrumpida, 16 generaciones de respuestas, cinco clasificaciones y cinco búsquedas sumaron USD 0.019569535. Los costos de búsqueda y clasificación que se repiten en las filas de respuestas se contabilizan una sola vez. En otra comprobación de Decisions se utilizaron 413 tokens de entrada. No se pudo confirmar el uso de una clasificación fallida ni de la última generación de la ejecución interrumpida. En las pruebas exploratorias anteriores también falló una solicitud. Las copias de los resúmenes de ejecución y los escenarios hipotéticos de selección del modelo no añaden costo alguno.
- **2026-11 y 2026-12** · La comprobación de noviembre utilizó 11 tokens de entrada y cinco de salida. Los estudios de diciembre contabilizan las respuestas generadas, incluidas las repeticiones. Las 275 filas de resultados globales del [CSV comparativo](./comparisons.csv) suman 37,963 respuestas. Las otras 415 filas desglosan esos mismos resultados. Faltan comprobantes de uso de cinco intentos de búsqueda, cinco de evaluación y dos solicitudes a GPT-6.1 Terra. Contrastamos las dos respuestas posteriores al lanzamiento con sus registros de uso originales y las contamos una sola vez.
- **Otras estimaciones y datos faltantes.** Las filas marcadas con `excluded` quedan fuera de ambas sumas. Estimamos posteriormente en USD 0.000039 el costo de siete representaciones vectoriales del estudio inicial (2026-09) para las que no se había guardado ese dato. De una prueba preliminar de Decisions con 42 casos solo disponemos de una estimación del límite superior. Otro prototipo quedaba fuera del ámbito de los dos asistentes. Para las pruebas documentadas de Jev, el importe facturado por la pasarela durante la promoción se registró como USD 0. El estudio de septiembre distingue las tarifas directas hipotéticas de los fallos cuyo costo no se pudo confirmar. El inventario de la interfaz de línea de comandos de Claude (2026-09) y las 19 revisiones con Claude Fable 5.2 (2026-12) equivalen, a precios de lista, a USD 117.300407 y USD 35.1870718, respectivamente. Estas cifras no acreditan cargos adicionales. Los totales de OpenAI excluyen las suscripciones independientes, la actividad sin precio registrado, el alojamiento y las comisiones de pago. No disponíamos de una exportación completa de la cuenta para descartar todas las posibles omisiones o duplicaciones entre archivos.

Comparación anterior de modelos (2026-09-23) · [한국어](../2026-09-23/README.md) | [English](../2026-09-23/README.en.md) | [日本語](../2026-09-23/README.ja.md) | [Español](../2026-09-23/README.es.md) | [Português (Brasil)](../2026-09-23/README.pt-BR.md)

## Comparación final con 50 preguntas nuevas

Para cada uno de los cinco idiomas preparamos cinco preguntas de codificación y cinco de interpretación. Las cuatro configuraciones respondieron tres veces a cada pregunta con un nivel de razonamiento medio. Verificamos las tablas de interpretación con la calculadora de la aplicación y los casos de codificación con las comprobaciones que la aplicación realiza en cada fila. Algunas preguntas proporcionaban directamente datos hipotéticos, incluidas combinaciones que el editor puede restringir. Otras incluían 12 mensajes anteriores. Tanto las preguntas como las tablas eran nuevas, aunque algunas reglas se parecían a las utilizadas durante el desarrollo.

| Modelo e instrucciones | Codificación /75 | Interpretación /75 | Respuestas aprobadas /150 | Preguntas con las tres respuestas aprobadas /50 | Respuestas con errores graves en codificación + interpretación |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · v1 | 20 | 62 | 82 | 24 | 1 + 9 |
| GPT-6 Luna · v12 | 69 | 70 | 139 | 42 | 6 + 2 |
| GPT-6.1 Terra · v12 | 75 | 75 | 150 | 50 | 0 + 0 |
| GPT-6.3 Astra · datos de entrada de v12 | 75 | 75 | 150 | 50 | 0 + 0 |

| Respuestas aprobadas por idioma | Coreano /30 | Inglés /30 | Japonés /30 | Español /30 | Portugués de Brasil /30 |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · v1 | 15 | 16 | 16 | 18 | 17 |
| GPT-6 Luna · v12 | 28 | 30 | 23 | 29 | 29 |
| GPT-6.1 Terra · v12 | 30 | 30 | 30 | 30 | 30 |
| GPT-6.3 Astra · datos de entrada de v12 | 30 | 30 | 30 | 30 | 30 |

| Modelo e instrucciones | USD/100, uso de caché observado | USD/100, sin caché | Mediana hasta el primer texto, ms | Mediana hasta completar la respuesta, ms | Tiempo hasta completar la respuesta, p95 en ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · v1 | 0.0569 | 0.1001 | 2518 | 3341 | 8869 |
| GPT-6 Luna · v12 | 0.0412 | 0.0805 | 1701 | 2192 | 5409 |
| GPT-6.1 Terra · v12 | 0.2566 | 0.6732 | 1905 | 2941 | 5270 |
| GPT-6.3 Astra · datos de entrada de v12 | 4.5892 | 5.7722 | 1719 | 4761 | 10525 |

La proporción de respuestas aprobadas de GPT-6 Luna aumentó 38 puntos porcentuales. Su costo estimado por respuesta sin caché bajó un 19.6%. Tanto GPT-6.1 Terra como GPT-6.3 Astra superaron todas las comprobaciones de esta muestra. Sus costos estimados sin caché equivalían aproximadamente a 8.4 y 71.7 veces el costo de la configuración revisada de GPT-6 Luna, respectivamente. Con GPT-6 Luna observamos una precisión algo menor, a cambio de un costo más bajo y una mediana menor del tiempo hasta completar la respuesta.

De las 11 respuestas de GPT-6 Luna que siguieron sin aprobarse, seis contenían errores graves de codificación por códigos duplicados, campos ausentes o valoraciones contradictorias de una misma fila. En dos respuestas de interpretación se detectaron errores graves por situar P en una lámina equivocada o indicar un número de láminas incorrecto. Los otros tres fallos correspondían a una pregunta en japonés. Las tres respuestas omitieron la misma fila con FD y (2). Las respuestas con errores graves de codificación aumentaron **de una a seis** y las de interpretación bajaron de nueve a dos.

El costo incluye la representación vectorial de la pregunta y la respuesta. Los tiempos incluyen las llamadas para obtener el vector y transmitir la respuesta a medida que se genera. En las muestras de tamaño par se tomó como mediana el menor de los dos valores centrales. El percentil 95 permite apreciar cuánto tardaron las respuestas más lentas. Las mediciones no abarcan todo el proceso en el navegador, el inicio de sesión y el tratamiento de los datos. La repetición puede aumentar la reutilización de la caché. Para la comparación sin caché se aplicó la tarifa estándar a toda la entrada, sin descuentos por lectura ni recargos por escritura. La cifra resultante no constituye un límite de gasto.

## Qué incluyen los totales

Los siete estudios que se detallan a continuación se realizaron en las fechas indicadas (2026-12-23 y 2026-12-24), según la hora de Corea. Las cifras de respuestas incluyen las generaciones repetidas, las variantes y las pruebas exploratorias. Excluyen las comprobaciones independientes de la conexión con la aplicación. La columna de costos sí incluye esas comprobaciones cuando quedaron registradas, así como la indexación, la calificación de las respuestas y otras llamadas de evaluación cuando corresponden. Las llamadas compartidas se cuentan una sola vez. Los costos son estimaciones redondeadas a partir del uso y las tarifas registrados. No permiten determinar la facturación real.

| Estudio | Respuestas simuladas | Costo estimado en USD |
| --- | ---: | ---: |
| 1. Configuraciones iniciales y material de referencia | 472 | 7.196799 |
| 2. Ampliación de la búsqueda y selección de la configuración | 15,250 | 172.116932 |
| 3. Primera comparación en la aplicación | 80 | 0.576056 |
| 4. Comparación ampliada en la aplicación | 800 | 4.805462 |
| 5. Búsqueda, selección de la configuración y cálculos | 8,598 | 116.486802 |
| 6. Comprobación de filas y nuevos tipos de preguntas | 7,560 | 28.309628 |
| 7. Fidelidad de los datos de entrada y comparación de modelos | 5,203 | 38.913292 |
| **Total de respuestas generadas y costos registrados** | **37,963** | **368.404971** |

La cantidad de respuestas no indica cuántas preguntas o personas distintas se evaluaron. En el estudio 3 faltaban comprobantes de uso para cinco intentos de búsqueda y cinco de evaluación. En el estudio 5 no se pudieron confirmar los comprobantes de dos solicitudes a GPT-6.1 Terra. Excluimos esos costos desconocidos. No utilizamos conversaciones de clientes ni registros de pacientes. La evaluación no incluyó una revisión clínica independiente por parte de especialistas. Cuando la evaluación automática señala un posible error importante en una puntuación, un código o la descripción de un caso, la respuesta queda marcada por error grave. Una explicación incompleta puede incumplir los criterios sin que se detecte un error grave. Los criterios de evaluación, los datos de búsqueda y la dificultad de las tareas variaron entre estudios. Compare únicamente configuraciones de una misma prueba.

### Cómo leer el archivo comparativo

El [CSV](./comparisons.csv) contiene 275 filas de resultados globales y 415 de desglose. Antes de contar las respuestas generadas, filtre la columna `view` por el valor `overall`. Así se obtiene un total de 37,963 en los siete estudios. Las demás filas desglosan las mismas respuestas por modelo seleccionado, asistente o idioma. Un campo vacío indica que no se dispone de esa medida para la comparación. La marca de error grave clasifica una respuesta ya contabilizada y no añade otra al total. El costo en USD por cada 100 respuestas se estimó con las configuraciones registradas en el estudio. Cuando se dispone de ella, la columna sin caché ofrece una estimación independiente. Ninguna de las dos columnas mide la factura completa de la investigación.

- Para ver la comparación final, seleccione el estudio 7 y la fase `cross`. Las configuraciones `base` y `bridge` de esta fase corresponden a GPT-6 Luna v1 y v12. En otras fases se utilizaron instrucciones diferentes aunque se repitiera el nombre de una configuración. En la fase `final` del estudio 7 aún se utilizaba v11. El CSV contabiliza las tres respuestas de `exact` junto con las ejecuciones originales de `gap`. El resumen corregido que figura más adelante utiliza las respuestas de sustitución.
- En el estudio 2, la comparación `paired` toma como referencia el tema principal. El estudio 5C utiliza las puntuaciones revisadas. En el estudio 6, las respuestas reutilizadas de v1 y v5 se cuentan una sola vez, en `first`. Las puntuaciones de la nueva evaluación figuran en el texto. La fase `rule` del estudio 6 utiliza v9 como control. En el estudio 7 se tomó como mediana el menor de los dos valores centrales. En el estudio 5 y en las tres primeras fases del estudio 6 se tomó el mayor de los dos. En las fases posteriores del estudio 6 se usó el promedio de ambos valores.
- Reconstruimos las instrucciones y los datos de entrada de v12 para las 50 preguntas finales con la configuración de la versión v3.0.2. Coincidieron con los que se utilizaron en las 150 respuestas de GPT-6 Luna v12. La referencia corresponde al código de la versión publicada anteriormente. Al seleccionar las instrucciones antiguas en el código revisado pudimos reproducir las 50 instrucciones de referencia, pero solo 45 de los 50 conjuntos de datos de entrada. Por tanto, restablecer únicamente las instrucciones no permitiría reproducir la comparación histórica.

## 1. Configuraciones iniciales y material de referencia

En dos pruebas de 80 respuestas cada una, al proporcionar explícitamente la regla que faltaba sobre reflejos y pares, el resultado correspondiente pasó de 0/20 a 20/20. En otra prueba más difícil, con 12 preguntas, evaluamos 18 configuraciones y generamos 216 respuestas. Al aportar la información que faltaba se resolvieron seis preguntas de seguimiento. En las últimas 96 respuestas se repitieron las 12 preguntas con ocho configuraciones. Los extractos de referencia eran fijos, por lo que estos costos no incluyen búsquedas vectoriales en tiempo real. Para comparar cómo se elegía la configuración, reutilizamos una única clasificación de GPT-6 Luna mediante Decisions por pregunta.

| Configuración | Inicial /12 | USD/100 | Mediana en ms | Revisada /12 | USD/100 | Mediana en ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna · razonamiento según Decisions | 11 | 0.0417 | 2791 | 12 | 0.0785 | 2410 |
| GPT-6 Luna alto | 10 | 0.0764 | 2887 | 12 | 0.0882 | 3044 |
| GPT-6 Luna bajo | 8 | 0.0570 | 1909.5 | 12 | 0.0711 | 1665 |
| GPT-6 Luna medio | 9 | 0.0686 | 2701.5 | 11 | 0.0778 | 2355 |
| GPT-6 Luna sin razonamiento | 8 | 0.0731 | 1558.5 | — | — | — |
| GPT-6.1 Terra alto | 9 | 0.8390 | 8647 | — | — | — |
| GPT-6.1 Terra bajo | 9 | 0.7161 | 3995 | 12 | 0.6605 | 4693.5 |
| GPT-6.1 Terra medio | 9 | 0.5896 | 5484 | — | — | — |
| GPT-6.1 Terra sin razonamiento | 10 | 0.7159 | 4706.5 | — | — | — |
| GPT-6.2 Sol alto | 9 | 1.6300 | 3678 | — | — | — |
| GPT-6.2 Sol bajo | 9 | 1.1477 | 3611 | 12 | 1.3691 | 3355 |
| GPT-6.2 Sol medio | 9 | 1.5141 | 3071.5 | — | — | — |
| GPT-6.3 Astra alto | 9 | 6.5389 | 7749.5 | — | — | — |
| GPT-6.3 Astra bajo | 9 | 6.4265 | 7979 | — | — | — |
| GPT-6.3 Astra medio | 9 | 6.4005 | 6928 | — | — | — |
| GPT-6 Luna medio · instrucciones anteriores | 7 | 0.0774 | 2446.5 | 7 | 0.0802 | 2422.5 |
| GPT-6 Luna · razonamiento según las reglas | 12 | 0.0679 | 2105.5 | 12 | 0.0731 | 1588.5 |
| Decisions · GPT-6 Luna o GPT-6.2 Sol bajo | 10 | 0.6952 | 2869 | — | — | — |

El guion indica que la configuración se omitió en la comparación revisada. Las dos configuraciones de GPT-6 Luna que ajustaban el razonamiento elegían entre los niveles bajo, medio y alto. «Sin razonamiento» corresponde a la selección explícita de «none». La configuración mixta asignaba las preguntas con información contradictoria a GPT-6.2 Sol con razonamiento bajo. Las medianas representan el tiempo hasta completar la respuesta, incluida la clasificación cuando se utilizó. Como las revisiones se basaron en la misma muestra pequeña, la cantidad final de respuestas aprobadas puede sobreestimar el rendimiento con preguntas nuevas.

## 2. Ampliación de la búsqueda y selección de la configuración

El estudio ampliado incluyó 24 preguntas de desarrollo, varias comparaciones con otras 178 preguntas, una comparación de 45 configuraciones con un subconjunto de 60 preguntas y pruebas específicas de seguimiento. De las 178 preguntas, 89 eran de codificación y 89 de interpretación. Cada configuración de la tabla respondió dos veces a cada pregunta. Las estimaciones excluyen el efecto de la caché durante la generación de respuestas.

| GPT-6 Luna con razonamiento medio | Aprobadas /356 | Ambas aprobadas /178 | Errores graves señalados | USD/10,000 | Mediana hasta el primer texto / hasta completar la respuesta, s |
| --- | ---: | ---: | ---: | ---: | ---: |
| Instrucciones anteriores | 294 | 139 | 4 | 8.51 | 2.04 / 3.19 |
| Búsqueda y tabla revisadas | 319 | 155 | 8 | 7.79 | 1.85 / 2.87 |
| Se añadieron las reglas de cálculo | 319 | 153 | 0 | 7.90 | 1.89 / 2.95 |
| Se añadió también Decisions | 326 | 159 | 1 | 8.74 | 2.24 / 3.18 |

Al sustituir las instrucciones anteriores por la configuración con reglas de cálculo, 48 respuestas pasaron de no cumplir los criterios a cumplirlos y 23 dejaron de cumplirlos. El costo de codificación subió un 2.9% y el de interpretación bajó un 12.5%. Al añadir Decisions a la configuración con reglas se ganaron 18 aprobaciones y se perdieron 11, una diferencia de +2.0 puntos porcentuales con un intervalo exploratorio del 95% de −1.4 a +5.3. El costo aumentó un 10.6%. Otra estrategia de revisión de borradores detectó solo dos de 19 respuestas incorrectas y habría sustituido 13 respuestas aprobadas. Al reducir de ocho a cinco los extractos de referencia, las respuestas aprobadas pasaron de 102 a 97 de 120 con las reglas de la aplicación y de 111 a 106 con Decisions. En ambos casos se utilizó GPT-6 Luna con razonamiento medio.

En una comparación anterior de cuatro partes usamos el mismo número de preguntas con otras instrucciones y materiales de referencia. Con la configuración de referencia se aprobaron 296/356 respuestas y se señalaron cuatro errores graves, con un costo de USD 0.08509 por cada 100 respuestas. Las columnas emparejadas muestran los resultados de la búsqueda guiada solo por las reglas de la aplicación y de la búsqueda que también empleó GPT-6 Luna mediante Decisions.

| Modelo de respuesta y nivel de razonamiento | Aprobadas /356, reglas → Decisions | Errores graves señalados | USD/100 |
| --- | ---: | ---: | ---: |
| GPT-6 Luna bajo | 305 → 313 | 11 → 5 | 0.06843 → 0.08358 |
| GPT-6 Luna medio | 309 → 330 | 4 → 3 | 0.07593 → 0.09090 |
| GPT-6 Luna alto | 321 → 329 | 1 → 3 | 0.08626 → 0.10090 |
| GPT-6.1 Terra bajo | 322 → 335 | 0 → 0 | 0.62245 → 0.63759 |
| GPT-6.2 Sol bajo | 333 → 345 | 1 → 0 | 1.27114 → 1.28841 |
| GPT-6.3 Astra bajo | 336 → 348 | 1 → 0 | 5.61317 → 5.64988 |

Los cuatro conjuntos contenían 48, 60, 40 y 30 preguntas. Además, comprobamos por separado diez fallos anteriores. En una prueba de 101 preguntas de codificación, los tres primeros resultados de la búsqueda incluían todas las fuentes necesarias en 57 preguntas con la búsqueda habitual, en 62 al seleccionar el tema y en 68 al seleccionar por separado el tema, el objeto y la excepción. Con los dos últimos métodos se aprobaron 89 y 90 preguntas, respectivamente, cuando GPT-6 Luna generó las respuestas con razonamiento medio.

En otra comparación repetimos las 178 preguntas en condiciones uniformes con las configuraciones que figuran a continuación. Las variantes con Decisions solo para codificación aplicaron las reglas de la aplicación a las preguntas de interpretación. La tabla indica el costo atribuido a la búsqueda, la clasificación cuando correspondía y la generación de respuestas en esa comparación.

| Configuración de respuesta | Aprobadas /356 | Ambas aprobadas /178 | Errores graves señalados | USD/100 | Mediana / p95 hasta completar la respuesta, s |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna medio · anterior | 296 | 140 | 4 | 0.0864 | 3.33 / 7.83 |
| GPT-6 Luna medio · reglas | 320 | 154 | 5 | 0.0781 | 3.00 / 6.26 |
| GPT-6 Luna medio · Decisions | 317 | 154 | 8 | 0.0870 | 3.32 / 6.44 |
| GPT-6 Luna medio · Decisions solo para codificación | 322 | 158 | 7 | 0.0829 | 3.10 / 6.68 |
| GPT-6 Luna medio · Decisions solo para codificación, razonamiento bajo para interpretación | 320 | 154 | 8 | 0.0801 | 2.93 / 6.37 |
| GPT-6.2 Sol bajo · Decisions | 337 | 168 | 2 | 1.3214 | 3.59 / 5.82 |

En el estudio 2 se registraron 22,865 llamadas, incluidas 15,250 de generación, 6,117 de evaluación, 276 de evaluación preliminar descartadas, 612 de clasificación y 610 de generación de vectores. Ninguna configuración ofreció una mejora constante en todas las ejecuciones.

## 3. Primera comparación en la aplicación

En una prueba con 20 preguntas nuevas, 10 por asistente, las dos configuraciones de GPT-6 Luna con razonamiento medio respondieron dos veces a cada pregunta. Con la configuración anterior se aprobaron 31/40 respuestas y con v4, 38/40. En codificación se pasó de 14 a 18 de 20, en interpretación de 17 a 20 de 20 y en errores graves señalados de tres a cero. Los dos fallos correspondieron a la misma pregunta de codificación. La respuesta proponía una posibilidad cuando los criterios de evaluación exigían una conclusión definitiva. Sigue siendo necesaria la confirmación clínica.

La mediana del tiempo hasta el primer texto bajó de 2.33 a 2.10 segundos y la del tiempo hasta completar la respuesta, de 3.24 a 2.94 segundos. El costo por cada 10,000 respuestas pasó de USD 5.70 a 4.94 con el uso de caché observado y de 8.47 a 7.44 sin caché. Verificamos la conexión con los asistentes mediante otras dos solicitudes de prueba con autenticación. En otra prueba repetimos 178 preguntas para comparar la selección de referencias sin generar nuevas respuestas.

## 4. Comparación ampliada de v1 y v4 en la aplicación

### Qué comparamos

Ambas configuraciones utilizaron GPT-6 Luna de OpenAI (`gpt-6-luna`, razonamiento medio y procesamiento estándar). La primera empleó las instrucciones y el método de selección de referencias de septiembre. En la segunda revisamos las instrucciones, dimos prioridad a los códigos pertinentes de la pregunta actual al seleccionar las referencias y presentamos el mismo caso verificado de forma más compacta, con recuentos de respuestas y de láminas distintas. Ninguna configuración hizo llamadas adicionales a Decisions.

Probamos ambas configuraciones en la misma aplicación revisada, con las mismas comprobaciones de los datos de entrada. La comparación mide el efecto conjunto de los cambios en la forma en que los asistentes utilizan la información disponible. No se compararon dos versiones históricas completas del servicio web.

### Preguntas y criterios de evaluación

Preparamos 100 preguntas nuevas de codificación y 100 de interpretación. Cada pregunta de interpretación se basaba en una tabla distinta de respuestas simuladas, verificada con la calculadora. Ambas configuraciones recibieron dos veces cada pregunta en orden aleatorio. Algunas preguntas de seguimiento incluían una afirmación anterior del usuario. Elegimos las preguntas para abarcar dificultades conocidas, sin utilizar registros de pacientes. La muestra no reproduce la variedad ni la duración de las conversaciones reales.

Dos modelos evaluaron de forma independiente las cuatro respuestas anonimizadas de cada pregunta, teniendo en cuenta los datos que debían constar y la información disponible. Para aprobar, la respuesta debía cumplir todos los criterios obligatorios y estar libre de errores graves. Se podía prescindir de los detalles opcionales. Un tercer modelo revisó 25 respuestas a 19 preguntas en las que los primeros dos evaluadores discrepaban. Las 800 respuestas recibieron una calificación automática definitiva. No se realizó una evaluación clínica independiente.

| Categoría | Aprobadas con la configuración anterior | Aprobadas con la propuesta | Errores graves señalados con la anterior | Errores graves señalados con la propuesta |
| --- | ---: | ---: | ---: | ---: |
| Codificación | 133/200 | 152/200 | 3 | 0 |
| Interpretación | 185/200 | 199/200 | 3 | 1 |
| Total | 318/400 | 351/400 | 6 | 1 |
| Coreano | 161/200 | 179/200 | 1 | 0 |
| Inglés | 65/80 | 68/80 | 2 | 0 |
| Japonés | 29/40 | 35/40 | 2 | 1 |
| Español | 32/40 | 36/40 | 1 | 0 |
| Portugués de Brasil | 31/40 | 33/40 | 0 | 0 |

El cambio fue de +8.25 puntos porcentuales. Al volver a muestrear los 200 pares de preguntas junto con sus repeticiones, obtuvimos un intervalo exploratorio del 95% de +3.75 a +13.00 puntos porcentuales. Con la configuración anterior se aprobaron ambas respuestas en 151 preguntas y con la propuesta, en 171. Plantear dos veces una pregunta no crea dos casos independientes.

Por ejemplo, en una respuesta en japonés, la configuración propuesta distinguió correctamente tres respuestas FD de un valor de tres en SumV, pero atribuyó una respuesta FD de la lámina X a la lámina IV. El recuento era correcto, aunque la respuesta se ubicó en el lugar equivocado del registro. Con la configuración propuesta, veinte preguntas de codificación fallaron en ambos intentos. Contraste los códigos propuestos y los detalles que los sustentan con la respuesta original y el registro de la encuesta.

### Uso de la API y cálculo de costos

Según el uso de caché declarado y las tarifas registradas que se indican a continuación, los costos aproximados fueron de **US$5.23 frente a US$4.42 por cada 10,000 solicitudes**. Esta comparación solo incluye las representaciones vectoriales de las preguntas y la generación de respuestas. Al excluir el efecto de la caché se obtienen US$8.61 frente a US$7.79. Sin caché, el costo de codificación subió ligeramente de US$6.10 a US$6.18 y el de interpretación bajó de US$11.12 a US$9.40. Al repetir preguntas breves se comparten instrucciones y puede aumentar la reutilización de la caché. Estas cifras no permiten estimar el costo de alojamiento, el de los resúmenes de conversaciones largas, los márgenes de las suscripciones ni la facturación real a los clientes.

| Función y modelo de la API | Llamadas | Tokens de entrada | Lecturas de caché | Escrituras en caché | Tokens de salida | USD registrados |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Respuestas con la configuración anterior · gpt-6-luna | 400 | 2426067 | 1701805 | 723062 | 196630 | 0.206042 |
| Respuestas con la configuración propuesta · gpt-6-luna | 400 | 2256144 | 1663585 | 591359 | 165191 | 0.173467 |
| Búsqueda por pregunta · text-embedding-3-large | 800 | 52412 | 0 | 0 | 0 | 0.007208 |
| Indexación de las referencias · text-embedding-3-large | 44 | 823276 | 0 | 0 | 0 | 0.107026 |
| Primer evaluador · gpt-6.1-terra | 200 | 1140524 | 0 | 0 | 26017 | 1.270609 |
| Segundo evaluador · gpt-6.2-sol | 200 | 1157326 | 0 | 0 | 23445 | 2.549102 |
| Revisión de discrepancias · gpt-6.3-astra | 19 | 55711 | 0 | 0 | 1158 | 0.492008 |

La aplicación redondeó hacia arriba el costo de cada operación a un número entero de microdólares. La comparación por cada 10,000 solicitudes se basa en los costos por token sin redondear. La indexación y la evaluación de las respuestas son gastos de evaluación independientes. La suma de los costos registrados por la aplicación y las estimaciones de la evaluación fue de unos US$4.81. Se trata de un cálculo sin verificar contra una factura.

Las solicitudes a la API de OpenAI utilizaron los identificadores de modelo indicados en la tabla. No se registró ninguna versión adicional identificada por fecha. Para GPT-6 Luna, la aplicación solicitó expresamente razonamiento medio y el nivel de servicio predeterminado, comprobó el modelo y el nivel de servicio devueltos y utilizó la política de caché predeterminada. No se registró por separado el nivel de razonamiento devuelto para las respuestas. Para la evaluación solicitamos razonamiento bajo en GPT-6.1 Terra y GPT-6.2 Sol y medio en GPT-6.3 Astra, con el nivel de servicio predeterminado y el uso explícito de caché sin puntos de corte. En los comprobantes de evaluación verificamos el modelo, el nivel de servicio y el nivel de razonamiento. Las representaciones vectoriales tenían 3,072 dimensiones.

Las tarifas utilizadas en esta comparación se expresan en dólares estadounidenses por millón de tokens, en el orden de entrada, lectura de caché, escritura en caché y salida. Fueron de 0.10 / 0.01 / 0.125 / 0.50 para GPT-6 Luna, 1 / 0.05 / 1.25 / 5 para GPT-6.1 Terra, 2 / 0.10 / 2.50 / 10 para GPT-6.2 Sol y 8 / 0.40 / 10 / 40 para GPT-6.3 Astra. La tarifa de las representaciones vectoriales fue de 0.13 por millón de tokens de entrada. Son las tarifas registradas para esta comparación y no garantizan precios futuros.

OpenAI Codex ayudó a preparar las preguntas simuladas, redactar, traducir y revisar los textos. No se registraron la versión exacta del modelo, la configuración de razonamiento, el nivel de servicio, el consumo de tokens ni un cargo independiente. Tanto la revisión editorial como la evaluación mediante modelos descrita anteriormente son distintas de una revisión clínica realizada por especialistas.

En la comparación ampliada de v4, la mediana del tiempo hasta el primer texto pasó de 2.138 a 1.910 segundos y la del tiempo hasta completar la respuesta, de 3.008 a 2.742 segundos.

## 5. Búsqueda, selección de la configuración y datos de cálculo

En estas tres comparaciones utilizamos cinco idiomas y el mismo número de preguntas para cada asistente. Incluimos 12 mensajes anteriores sin relación con el tema en el 20% de las preguntas. El costo estimado del servicio incluye la búsqueda de referencias y las clasificaciones de Decisions que requiriera cada respuesta. Durante el experimento se reutilizaron algunas llamadas. Para evaluar las respuestas usamos GPT-6.1 Terra y GPT-6.2 Sol con razonamiento bajo. Para resolver discrepancias y realizar comprobaciones específicas usamos GPT-6.3 Astra con razonamiento medio. Algunos modelos también evaluaron respuestas que habían generado, lo que puede sesgar la comparación incluso si se oculta qué modelo produjo cada respuesta.

### A. Las 200 preguntas anteriores y 100 preguntas nuevas

Tanto las instrucciones anteriores como las de v4 se aplicaron con el procesamiento revisado de los datos de entrada. La variante «temas» añade GPT-6 Luna mediante Decisions para seleccionar referencias. La variante «filas» utiliza esa selección y añade instrucciones de codificación o información específica de cada fila. Las respuestas se entregaron completas, sin transmisión progresiva. Ejecutamos cada configuración una vez por pregunta y excluimos dos solicitudes sin confirmar. Los dos evaluadores discreparon en 45 respuestas. Las 2,998 respuestas generadas y su evaluación sumaron 4,878 solicitudes registradas, con un costo estimado de USD 43.05753349.

| Configuración | Aprobadas | Nuevas /100 | Errores graves señalados | USD/10,000 | Mediana del tiempo de generación, ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna medio · anterior | 254/300 | 91 | 5 | 8.492 | 2531 |
| GPT-6 Luna medio · v4 | 265/300 | 90 | 4 | 7.842 | 2355 |
| GPT-6 Luna medio · temas | 268/300 | 94 | 4 | 8.514 | 2187 |
| GPT-6 Luna medio · filas | 267/300 | 95 | 7 | 8.766 | 2248 |
| GPT-6 Luna alto · filas | 272/300 | 97 | 4 | 9.529 | 2863 |
| GPT-6.1 Terra bajo · filas | 273/299 | 94 | 0 | 65.997 | 2403 |
| GPT-6.2 Sol bajo · filas | 283/300 | 98 | 0 | 133.119 | 2684 |
| GPT-6.3 Astra bajo · filas | 280/300 | 96 | 0 | 578.099 | 5708 |
| GPT-6.1 Terra bajo · v4 | 271/299 | 95 | 0 | 64.145 | 2480 |
| GPT-6.1 Terra medio · filas | 275/300 | 94 | 0 | 68.139 | 3109 |

La mejora de v4 en el conjunto completo de preguntas desapareció al considerar solo las 100 preguntas nuevas. Con las instrucciones anteriores se aprobaron 91 respuestas y con v4 se aprobaron 90.

### B. Otras 100 preguntas y diez configuraciones

En esta prueba, la configuración de referencia utilizó la implementación anterior. Las 400 preguntas incluían las 300 anteriores. La variante «recuentos» proporciona un conjunto compacto de datos calculados. La configuración de razonamiento medio/alto permitía que Decisions eligiera tanto los temas como el nivel de razonamiento. Estas medianas incluyen la búsqueda, la clasificación cuando correspondía y la generación de respuestas. En el experimento se registraron 6,783 solicitudes, incluidas 4,000 respuestas, con un costo aproximado de USD 50.77048216. Los evaluadores discreparon en 103 respuestas. Un tercer modelo discrepó en cuatro de las 356 respuestas de una muestra en la que los dos primeros evaluadores habían coincidido. Las puntuaciones principales no incluyen esos cuatro cambios.

| Configuración | Aprobadas /400 | Nuevas /100 | Errores graves señalados | USD/10,000 | Mediana / p95 en ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6 Luna medio · anterior | 331 | 80 | 7 | 8.6266 | 2563 / 6071 |
| GPT-6 Luna medio · v4 | 351 | 82 | 5 | 7.9075 | 2453 / 5559 |
| GPT-6 Luna medio · recuentos | 347 | 82 | 9 | 7.0226 | 2328 / 4885 |
| GPT-6 Luna alto · recuentos | 345 | 81 | 8 | 7.8979 | 2814 / 7607 |
| GPT-6 Luna medio · recuentos + Decisions | 353 | 86 | 5 | 7.7461 | 2566 / 5396 |
| GPT-6 Luna medio/alto · recuentos + Decisions | 358 | 86 | 5 | 8.1211 | 2828 / 6705 |
| GPT-6.1 Terra bajo · recuentos + Decisions | 357 | 85 | 0 | 57.2712 | 3117 / 5469 |
| GPT-6.2 Sol bajo · recuentos + Decisions | 375 | 90 | 1 | 115.0003 | 2997 / 4804 |
| GPT-6.3 Astra bajo · recuentos + Decisions | 373 | 93 | 0 | 494.4341 | 5576 / 9167 |
| GPT-6 Luna medio · recuentos, repetición | 346 | 81 | 11 | 7.0803 | 2298 / 5568 |

En la comparación prevista entre la configuración de referencia y la de recuentos, ambas con razonamiento medio, la diferencia en las preguntas nuevas fue de +2 puntos porcentuales, con un intervalo del 95% para datos emparejados de −6 a +10. Entre las preguntas nuevas de interpretación, las respuestas aprobadas bajaron de 49/50 a 46/50 y luego a 45/50 en la repetición. Con Decisions y un nivel de razonamiento variable, las respuestas aprobadas en las preguntas nuevas de codificación aumentaron de 31 a 39 de 50, pero en interpretación bajaron de 49 a 47. El intervalo de la mejora global en las preguntas nuevas fue de −2 a +14 puntos. La selección de temas por sí sola logró las mismas 39 respuestas aprobadas en codificación. Sigue sin estar claro cuánto aporta variar el nivel de razonamiento.

### C. Conservación de la tabla verificada junto con los valores intermedios

Las cuatro configuraciones utilizaron GPT-6 Luna con razonamiento medio. Después de analizar los fallos, reutilizamos las mismas 400 preguntas. Volvimos a evaluar las mismas 1,600 respuestas con una explicación más clara de las reglas de la aplicación para CP y otros códigos de color. La decisión de aprobar o no la respuesta cambió en 14 casos. Parte del cambio podría deberse a la variabilidad de la evaluación. Las 3,524 solicitudes registradas costaron aproximadamente USD 22.658786. Contamos una sola vez la generación de las respuestas utilizadas en ambas rondas de evaluación.

| Configuración | Evaluación inicial → revisada /400 | Codificación /200 | Interpretación /200 | Errores graves señalados tras la revisión | USD/10,000 | Mediana / p95 en ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Configuración anterior | 332 → 329 | 145 | 184 | 9 | 8.6230 | 2659 / 6393 |
| Tabla y cálculos | 357 → 358 | 162 | 196 | 2 | 7.7091 | 2289 / 5495 |
| Con Decisions | 364 → 365 | 167 | 198 | 3 | 8.4226 | 2575 / 5577 |
| Con Decisions, repetición | 358 → 359 | 167 | 192 | 6 | 8.3974 | 2495 / 5387 |

En una respuesta, la configuración con cálculos siguió explicando de forma incorrecta la relación entre WS y W, aunque dio los recuentos solicitados correctamente. No se aisló el efecto de los valores intermedios por sí solos. Entre las dos ejecuciones con Decisions, los errores graves señalados en interpretación pasaron de uno a cinco. Estos resultados no justificaron añadir otro clasificador a v3.0.2.

## 6. Comprobación de filas y nuevos tipos de preguntas

Las 7,200 respuestas principales se generaron con GPT-6 Luna y razonamiento medio. Cada una de las 60 tareas iniciales contaba con versiones en cinco idiomas y cada versión recibió tres respuestas. Para calcular los intervalos exploratorios, agrupamos las variantes de cada tipo de tarea al volver a tomar las muestras. Las traducciones de una misma tarea y las generaciones repetidas no pueden tratarse como tareas independientes.

| Comparación | Aprobadas | Errores graves señalados | USD/10,000, sin caché / uso observado | Mediana hasta el primer texto / hasta completar la respuesta, ms |
| --- | ---: | ---: | ---: | ---: |
| Inicial · v1 | 590/900 | 46 | 8.955 / 4.805 | 1941 / 2737 |
| Inicial · v4 | 712/900 | 38 | 8.302 / 4.292 | 1861 / 2509 |
| Recuentos y proporciones · v5 | 765/900 | 26 | 8.330 / 4.113 | 1761 / 2362 |
| v5 + Decisions | 773/900 | 25 | 9.037 / 4.808 | 2103 / 2773 |
| Nueva evaluación · v1 | 579/900 | 39 | 8.955 / 4.805 | 1941 / 2737 |
| Nueva evaluación · v5 | 770/900 | 24 | 8.330 / 4.113 | 1761 / 2362 |
| Respuestas nuevas · v6 | 852/900 | 8 | 8.176 / 3.980 | 1600 / 2217 |
| Tablas de sustitución para interpretación · v1 | 395/450 | 22 | 11.309 / 5.521 | 1639 / 2147 |
| Tablas de sustitución · v7 | 432/450 | 6 | 9.752 / 4.469 | 1376 / 1812 |
| Interpretación de casos reutilizados · v1 | 391/450 | 28 | 11.360 / 3.262 | 1674 / 2175.5 |
| Interpretación de casos reutilizados · v8 | 436/450 | 4 | 9.725 / 4.273 | 1294 / 1694 |
| Interpretación de casos nuevos · v1 | 139/150 | 11 | 10.289 / 4.549 | 1304.5 / 1684.5 |
| Interpretación de casos nuevos · v8 | 135/150 | 15 | 9.455 / 4.133 | 1283 / 1606 |
| Codificación de casos nuevos · v1 | 22/150 | 11 | 8.383 / 5.671 | 3470 / 4755 |
| Codificación de casos nuevos · v8 | 122/150 | 23 | 6.898 / 3.857 | 2042.5 / 2697.5 |
| Repetición de la prueba de codificación · v1 | 24/150 | 11 | 8.610 / 5.252 | 3563 / 4772.5 |
| Repetición de la prueba de codificación · v9 | 147/150 | 1 | 6.521 / 3.649 | 1790.5 / 2434 |

- **v5** distinguía el numerador del denominador, las respuestas de las láminas y FD como único determinante de FD en combinación con otros. Al añadir Decisions, la proporción de respuestas aprobadas aumentó 0.89 puntos porcentuales, con un intervalo del 95% de −0.89 a +2.67 puntos y un costo sin caché un 8.5% mayor. Se utilizó una única clasificación por pregunta para las tres repeticiones.
- **v6** conservaba la numeración de las filas cuando había filas vacías intercaladas e incluía comprobaciones de compatibilidad entre códigos. Tras aclarar los criterios de evaluación, volvimos a calificar las respuestas originales de v1 y v5 y generamos nuevas respuestas con v6. Sin caché, el costo de codificación subió un 1.1% y el de interpretación bajó un 14.3%.
- **v7** incorporó más recuentos y sustituyó las 150 tablas de interpretación. Entre los errores se encontraron un dato contabilizado dos veces, una lámina incorrecta para MOR y la omisión de un recuento de DQ+. En una comprobación independiente de patrones numéricos no se detectó ninguno de los seis errores graves señalados.
- **v8** proporcionaba los recuentos y la ubicación en el registro original de otras combinaciones. La mejora observada al reutilizar preguntas de interpretación no se mantuvo con tablas nuevas. Diez de los 15 errores graves señalados en interpretación con tablas nuevas se produjeron en la tercera repetición. En las preguntas nuevas de codificación aumentaron tanto las respuestas aprobadas como las marcadas por errores graves. Entre estos errores hubo omisiones de códigos, confusiones entre símbolos que se distinguen por el uso de mayúsculas o minúsculas y errores de calidad formal.
- **v9** distinguía los campos obligatorios de los comentarios opcionales e incluía comprobaciones más específicas de la calidad formal. La repetición de la prueba de codificación se centró en los errores observados anteriormente. Las respuestas aprobadas en las tres repeticiones fueron 48, 49 y 50 de 50. Una respuesta añadió una explicación falsa a una conclusión correcta.

Otras dos pruebas produjeron 360 respuestas con material de referencia seleccionado de antemano. Estos costos excluyen la búsqueda. En cada comparación se utilizaron cinco tipos de preguntas nuevos y uno corregido, en cinco idiomas y con tres repeticiones por pregunta. En la segunda comparación volvimos a generar las respuestas de referencia con v9 y probamos una redacción adicional. También aclaramos los criterios de evaluación del tipo de pregunta corregido.

| Configuración | Cinco tipos /75 | Errores graves señalados | Tipo corregido /15 | Errores graves señalados | USD/10,000, sin caché / uso observado |
| --- | ---: | ---: | ---: | ---: | ---: |
| v1 | 63 | 0 | 0 | 1 | 6.594 / 4.071 |
| v9 | 73 | 2 | 12 | 2 | 5.705 / 2.550 |
| v9, repetición | 75 | 0 | 8 | 7 | 5.675 / 2.093 |
| v9 + redacción de prueba | 75 | 0 | 13 | 1 | 5.649 / 2.902 |

Incluso con la redacción adicional se produjo un error grave relacionado con FD y la calidad formal. La evaluación de 7,200 respuestas requirió 11,792 solicitudes y costó USD 27.430059635. Seis comprobaciones de la aplicación sumaron USD 0.005395. Las pruebas adicionales de 360 respuestas costaron USD 0.87414926, más USD 0.0000246 de una comprobación independiente del uso de Decisions. Las comprobaciones de la aplicación no se cuentan como respuestas del estudio.

## 7. Conservación de la tabla original y comparación de modelos de respuesta

Los resultados de las 50 preguntas finales aparecen al principio del documento. El resto de esta etapa examina qué información pudieron recuperar los asistentes de las filas proporcionadas. Todos los modelos de esta etapa respondieron directamente, sin utilizar Decisions. Las etiquetas de versión identifican la misma familia de instrucciones y materiales de referencia en los distintos modelos de respuesta. Un guion indica que la prueba solo abarcó al otro asistente.

| Muestra · configuración | Aprobadas en codificación | Aprobadas en interpretación | Errores graves señalados | USD/100, sin caché / uso observado | Mediana hasta el primer texto / hasta completar la respuesta, ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| Tareas nuevas · GPT-6 Luna v1 medio | 18/150 | 122/150 | 53 | 0.1096 / 0.0668 | 3441 / 4261 |
| Tareas nuevas · GPT-6 Luna v9 medio | 135/150 | 133/150 | 24 | 0.0964 / 0.0529 | 2817 / 3411 |
| Tareas nuevas · GPT-6 Luna v10 medio | 133/150 | 130/150 | 28 | 0.0903 / 0.0491 | 2386 / 3041 |
| Tareas nuevas · GPT-6 Luna v10 alto | 133/150 | 131/150 | 30 | 0.0998 / 0.0585 | 2969 / 3710 |
| Tareas nuevas · GPT-6.1 Terra v10 bajo | 145/150 | 144/150 | 5 | 0.6855 / 0.2500 | 1828 / 3100 |
| Una sola ejecución · GPT-6.1 Terra v10 medio | 50/50 | 50/50 | 0 | 0.7139 / 0.5404 | 2051 / 3240 |
| Una sola ejecución · GPT-6.2 Sol v10 medio | 46/50 | 50/50 | 3 | 1.4050 / 1.5437 | 1143 / 2846 |
| Una sola ejecución · GPT-6.3 Astra v10 medio | 44/50 | 50/50 | 5 | 6.0353 / 6.5902 | 1623 / 4881 |
| Filas guardadas · GPT-6 Luna v1 medio | 0/120 | — | 12 | 0.0833 / 0.0546 | 4414 / 5192 |
| Filas guardadas · GPT-6 Luna v9 medio | 103/120 | — | 15 | 0.0948 / 0.0612 | 5197 / 5881 |
| Filas guardadas · GPT-6 Luna v10 medio | 95/120 | — | 5 | 0.0621 / 0.0277 | 2694 / 3023 |
| Filas guardadas · GPT-6 Luna v10 alto | 103/120 | — | 5 | 0.0670 / 0.0325 | 2689 / 3199 |
| Filas seleccionadas · GPT-6 Luna v1 medio | 41/80 | — | 5 | 0.0946 / 0.0687 | 5250 / 5803 |
| Filas seleccionadas · GPT-6 Luna v10 medio | 80/80 | — | 0 | 0.0569 / 0.0251 | 1155 / 1409 |
| Filas seleccionadas · GPT-6.1 Terra v10 bajo | 80/80 | — | 0 | 0.4996 / 0.1625 | 1175 / 1711 |
| Filas seleccionadas · GPT-6.1 Terra v10 medio | 80/80 | — | 0 | 0.5110 / 0.1739 | 1488 / 1979 |
| Filas seleccionadas · GPT-6.2 Sol v10 medio | 80/80 | — | 0 | 1.0108 / 0.8868 | 917 / 1692 |
| Filas seleccionadas · GPT-6.3 Astra v10 medio | 80/80 | — | 0 | 4.2742 / 3.7779 | 1657 / 3279 |
| Tareas anteriores · GPT-6 Luna v1 medio | 25/150 | 142/150 | 21 | 0.0937 / 0.0516 | 2106 / 2886 |
| Tareas anteriores · GPT-6 Luna v10 medio | 145/150 | 133/150 | 15 | 0.0772 / 0.0346 | 1467 / 2018 |
| Tareas anteriores · GPT-6.1 Terra v10 medio | 148/150 | 147/150 | 2 | 0.6669 / 0.2159 | 1612 / 2716 |
| Datos de entrada revisados · GPT-6 Luna v11 medio | 135/150 | 121/150 | 41 | 0.0900 / 0.0486 | 2307 / 2904 |
| Datos de entrada revisados · GPT-6.1 Terra v11 medio | 150/150 | 147/150 | 3 | 0.7117 / 0.2762 | 2268 / 3436 |
| Prueba específica · GPT-6.1 Terra v12 medio | 25/25 | 75/75 | 0 | 0.7320 / 0.1754 | 1400 / 2269 |
| Filas en blanco · GPT-6 Luna v1 medio · lista de números | — | 41/60 | 16 | 0.1217 / 0.0655 | 2531 / 2821 |
| Filas en blanco · GPT-6.1 Terra v12 medio | — | 60/60 | 0 | 0.8328 / 0.2793 | 1759 / 2426 |
| Filas en blanco · GPT-6 Luna v1 medio · filas numeradas | — | 44/60 | 15 | 0.1200 / 0.0597 | 2268 / 2633 |
| Filas en blanco · GPT-6 Luna v1 medio · posiciones vacías | — | 50/60 | 10 | 0.1225 / 0.0624 | 2609 / 2922 |

- **Tareas nuevas y ejecuciones únicas.** Las 100 preguntas abarcaban 1,015 filas codificadas, 40 filas sin lámina asignada y 200 filas descritas en texto. Comprobamos 16 tipos de errores al ingresar datos de codificación. Reconstruimos los códigos, las posiciones de las filas y los cálculos de 50 tablas de interpretación a partir de los datos de entrada de v10. Probamos las primeras cinco configuraciones tres veces por pregunta y las tres siguientes una vez cada una. En esta prueba, aumentar únicamente el nivel de razonamiento de GPT-6 Luna tuvo poco efecto.
- **Filas guardadas y seleccionadas.** En la prueba con filas guardadas utilizamos 40 tablas tres veces cada una. De ellas, 35 carecían de notas o incluían casos que el editor suele restringir o corregir. En otra prueba utilizamos dos veces por tabla el texto que genera la aplicación al seleccionar 120 de 280 filas distribuidas en 40 tablas. El resultado de 80/80 se obtuvo con v10. No permite establecer el rendimiento de v12 ni aislar el efecto del modelo.
- **Tareas anteriores y revisiones.** Repetimos tres veces el conjunto anterior de 100 preguntas. En la comparación de v11 reutilizamos las 100 tareas nuevas después de corregir el recuento de determinantes duplicados. Los tres fallos de GPT-6.1 Terra se referían a ZW en una misma tabla. Los datos de entrada de v12 distinguen P de CP, ZW de Zf, X+% de Xu% y FD por sí solo de las combinaciones que incluyen un par. Comparamos los recuentos de las filas con los resultados de la calculadora. En la prueba específica de GPT-6.1 Terra repetimos cinco veces 20 preguntas de desarrollo. Este resultado es independiente de la comparación de 50 preguntas.
- **Filas en blanco.** En 20 preguntas anteriores de interpretación con filas en blanco, repetidas tres veces, el procedimiento original de v3.0.1 obtuvo 45/60 respuestas aprobadas y se señalaron 12 errores graves. Los resultados empeoraron al enviar por separado una lista con la numeración original de las filas. De las alternativas de GPT-6 Luna v1, la que mejor funcionó fue conservar la posición de las filas vacías sin enviar su contenido. Una solicitud en coreano había activado una regla sobre el escaso número de respuestas que no correspondía a la pregunta. Tras corregir esa condición, las tres respuestas de sustitución también se aprobaron. La tabla utiliza las respuestas de sustitución y el gasto total incluye ambos conjuntos.
- **Revisión automática.** Ordenamos al azar las respuestas en grupos de hasta cinco. Un tercer evaluador revisó 626 respuestas, incluidas 130 en las que había discrepancias, y modificó cinco calificaciones en las que los dos primeros habían coincidido. Algunos modelos también evaluaron respuestas que ellos mismos habían generado. Conviene tenerlo en cuenta incluso cuando se alcanza la puntuación máxima.

### Registro de solicitudes y uso de la API en el estudio 7

| Función · modelo de la API de OpenAI · razonamiento | Llamadas | Entrada | Lectura / escritura en caché | Salida con razonamiento incluido | Tokens de razonamiento de esa salida | USD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Respuesta · gpt-6-luna alto | 420 | 2359950 | 1952042 / 406648 | 276731 | 223184 | 0.20884292 |
| Respuesta · gpt-6-luna medio | 2803 | 17053738 | 13746953 / 3298376 | 1667942 | 1272202 | 1.38457843 |
| Respuesta · gpt-6.1-terra bajo | 380 | 2185375 | 1768661 / 415574 | 53020 | 14739 | 0.87414055 |
| Respuesta · gpt-6.1-terra medio | 1090 | 6574490 | 5216034 / 1355186 | 182435 | 68932 | 2.87022920 |
| Respuesta · gpt-6.2-sol medio | 180 | 980221 | 70895 / 348373 | 25051 | 2000 | 2.25043800 |
| Respuesta · gpt-6.3-astra medio | 330 | 1872184 | 339777 / 482814 | 78277 | 62 | 16.49187480 |
| Representación vectorial · text-embedding-3-large · sin especificar | 275 | 846580 | 0 / 0 | 0 | 0 | 0.11005540 |
| Evaluación · gpt-6.1-terra bajo | 1291 | 2386014 | 0 / 0 | 188186 | 65691 | 3.32694400 |
| Evaluación · gpt-6.2-sol bajo | 1291 | 2495199 | 0 / 0 | 150805 | 193 | 6.49844800 |
| Evaluación · gpt-6.3-astra medio | 357 | 504259 | 0 / 0 | 20375 | 3234 | 4.84907200 |

Las 8,417 solicitudes incluían 5,203 generaciones de respuestas, 2,939 llamadas de evaluación y 275 llamadas para generar representaciones vectoriales. Su costo aproximado fue de USD 38.86462330. Otras comprobaciones de la aplicación con cuentas simuladas y varios modelos incluyeron 26 respuestas de los asistentes y resúmenes intermedios, lo que sumó USD 0.048669. Estas pruebas comprobaron el procesamiento local de las solicitudes y el registro del uso. No se evaluaron suscripciones reales, sesiones de usuarios del servicio ni resultados clínicos.

## Identificación de los modelos e interpretación de los resultados

Los experimentos de generación y evaluación de respuestas utilizaron la API Responses de OpenAI. Se solicitó procesamiento Standard con el nivel de servicio predeterminado. En las comparaciones de investigación verificamos los identificadores de modelo, el nivel de razonamiento y el nivel de servicio devueltos cuando esos datos quedaron registrados. En las comparaciones de la aplicación de los estudios 3 y 4 comprobamos el modelo y el nivel de servicio, sin guardar por separado el nivel de razonamiento devuelto. El nivel de razonamiento indicado en esos estudios corresponde al solicitado. Las llamadas de investigación a Decisions utilizaron GPT-6 Luna para clasificar las preguntas. Para la clasificación y la generación de representaciones vectoriales no se especificaron por separado niveles de razonamiento ni de procesamiento. Tampoco se registraron versiones de los modelos identificadas por fecha ni las compilaciones exactas de los proveedores.

En los estudios 6 y 7 las respuestas se transmitieron a medida que se generaban, con caché automática. Se utilizaron los mismos dos evaluadores con razonamiento bajo y el mismo revisor de discrepancias con razonamiento medio descritos en el estudio 5. En el estudio 6 también se utilizó GPT-6.3 Astra con razonamiento bajo para traducir las preguntas. Las tarifas utilizadas para calcular el costo de la API figuran en el estudio 4. Las lecturas y escrituras en caché se incluyen en el total de tokens de entrada, pero se cobran a tarifas distintas de las de entrada ordinaria. Los tokens de razonamiento se incluyen en la salida.

OpenAI Codex ayudó con el diseño, la redacción y las comprobaciones. Claude Fable 5.2 de Anthropic (`claude-fable-5-2` mediante Claude Code 2.1.319) revisó el diseño de los estudios, los datos y las limitaciones. El identificador de modelo devuelto coincidió con el solicitado. Se solicitó razonamiento alto y procesamiento Standard. No se registraron el nivel de razonamiento devuelto ni una versión del modelo identificada por fecha. Se desconoce si hubo cargos de suscripción adicionales por la revisión editorial y de la investigación, por lo que no se incluyeron en los cálculos. Ni la revisión realizada por un modelo ni el hecho de superar una evaluación automática demuestran la validez clínica.
