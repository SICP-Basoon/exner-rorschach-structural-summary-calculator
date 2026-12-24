# [2026-12-24] v3.0.2 corrección de errores — Concordancia entre los resultados y los datos ingresados, y separación de las conversaciones por caso

[한국어](./README.md) | [English](./README.en.md) | [日本語](./README.ja.md) | [Español](./README.es.md) | [Português (Brasil)](./README.pt-BR.md)

**Estado de la actualización** · Este documento describe las correcciones que preparamos el 2026-12-24. Aún no se han aplicado a la [aplicación web](https://exner.app).

## Qué revisar en los registros anteriores

Si modificaba o borraba el contenido de la tabla durante el cálculo del Sumario Estructural, los resultados de la tabla anterior podían aparecer más tarde. Si en esas circunstancias anotó los resultados por separado, compare la tabla con el registro original de respuestas. Una vez que termine de ingresar los datos, vuelva a calcular el Sumario Estructural. En la versión corregida, si modifica los datos o cancela el cálculo, la aplicación no muestra los resultados anteriores. Podrá seguir deshaciendo el borrado de la tabla.

Si una respuesta guardada con un solo determinante se contó como mezcla por haber otra casilla vacía, vuelva a calcular el protocolo en la versión corregida. Si el único determinante es `F`, la respuesta cuenta como forma pura.

La versión corregida también comprueba si hay códigos incompatibles al abrir una tabla guardada. Por ejemplo, una misma respuesta puede incluir un determinante de reflejo (`Fr` o `rF`) junto con el código de par `(2)`. Otro ejemplo es el uso de `ZW`, reservado para respuestas globales, con una localización distinta de `W` o `WS`. Revise las filas afectadas a la luz de la respuesta original y del registro de la fase de encuesta. Corrija solo lo necesario y vuelva a calcular el Sumario Estructural. Las fórmulas no han cambiado. Si ninguna de estas situaciones se aplica a sus registros, no necesita volver a calcularlos todos.

## Cambios en los dos asistentes de IA

- Si hace una pregunta general después de crear una tabla o eliminar la última respuesta, el asistente de codificación no vincula automáticamente la tabla del caso anterior a la consulta. Si cambia de tema, el asistente busca primero las referencias relacionadas con los códigos de la pregunta actual.
- Cuando hay varias respuestas a una misma lámina, el asistente de interpretación distingue el número de respuestas del número de láminas. Si se desconoce la edad de la persona evaluada o si es menor de 15 años, los datos enviados al asistente solo incluyen el número de criterios de `S-CON` que se cumplen, sin clasificar el resultado.
- Si la respuesta está vacía o el modelo se niega a responder, no se descuenta nada del saldo de uso.

Ambos asistentes siguen usando **GPT-6 Luna**. No hace falta elegir un modelo. Al explicar por qué ciertos códigos son incompatibles, el asistente de codificación revisa los datos de la fila correspondiente. Si el recuento de criterios cumplidos de `S-CON` que figura en la pregunta difiere del recuento de la aplicación, el asistente de interpretación debe explicar de dónde procede cada cifra.

En la comparación final, usamos un total de 50 preguntas simuladas en cinco idiomas y planteamos cada una 3 veces por configuración. De las 150 respuestas por configuración, 82 cumplieron los criterios de evaluación automática antes de los cambios y 139 después.

El número total de respuestas con errores graves bajó de 10 a 8. En interpretación bajó de 9 a 2, pero en codificación subió de 1 a 6. Incluso después de los cambios hubo respuestas que admitían códigos incompatibles o indicaban un número incorrecto de láminas en las que aparecía un código determinado.

En las mismas condiciones, GPT-6.1 Terra y GPT-6.3 Astra cumplieron los criterios en las 150 respuestas de cada modelo. Ninguno de los dos está disponible en esta versión.

La comparación se centró en errores específicos. Incluimos preguntas similares a las que usamos al revisar los asistentes. Utilizamos algunos modelos tanto para generar respuestas como para evaluarlas. La exactitud de estas respuestas no ha sido verificada por especialistas en psicología clínica. Corresponde al examinador contrastar los códigos y las explicaciones con el material original y tomar la decisión final.

[Registro del modelo y de la evaluación](../../benchmarks/2026-12-24/evidence.md) · [Historial completo de versiones](../../../CHANGELOG.es.md)
