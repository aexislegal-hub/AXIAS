# NOM-035 – Alerta de nueva evaluación (7.9) y registros (5.8)

Nov 30, 2026 · @Aexis

## 1. Alerta de nueva evaluación (7.9)

El 7.9 pide repetir la identificación y análisis «al menos, cada dos años». El sistema lo cuenta por mes calendario, no por días (decisión del 30/11): si una evaluación cerró en enero de 2026, la siguiente vence en enero de 2028. Aplica a centros de 16 personas o más; los de hasta 15 no tienen esta obligación porque no les aplica el capítulo 7.

- **Mes ancla.** El mes en que cerró la ventana de la última evaluación completa del centro (NOM035\_ULTIMA\_EVALUACION\_MES). Es cuando terminó la aplicación de los cuestionarios.
- **Mes de vencimiento.** Mes ancla más NOM035\_PERIODO\_MESES (24): NOM035\_PROXIMA\_EVALUACION\_MES. La siguiente evaluación debe cerrar a más tardar ese mes. El día exacto de vencimiento es el mismo día del mes en que cerró la anterior (NOM035\_ULTIMA\_EVALUACION\_FECHA) y tiene su propio aviso, «vence hoy» (agregado por el usuario el 30/11).
- **Evaluación anticipada.** Si se evalúa antes, el mes de cierre nuevo pasa a ser el ancla.

| Estado (NOM035\_ESTADO\_PERIODICIDAD) | Cuándo | Aviso |
| --- | --- | --- |
| Al corriente | Faltan más de tres meses | Ninguno |
| Por vencer | Tres meses antes del mes de vencimiento | A AEXIS y a Recursos Humanos: hay que programar la evaluación |
| Por vencer | Un mes antes | Segundo aviso, con la fecha sugerida para abrir la ventana |
| Vence hoy | El día exacto de vencimiento | A AEXIS, Recursos Humanos y la Dirección: hoy se cumplen dos años del cierre anterior. Si no hay evaluación cerrada, se advierte que contado por días el plazo se excede a partir de mañana |
| Vence este mes | El primer día del mes de vencimiento | Aviso; si no hay evento abierto, también a la Dirección |
| Vencida | Al terminar el mes de vencimiento sin evaluación cerrada | Aviso mensual hasta que se cierre una evaluación |
| Sin evaluación | Centro de 16 o más sin ninguna evaluación registrada | Aviso inmediato (apartado 2) |

Los meses de anticipación viven en NOM035\_ALERTA\_MESES (por omisión, 3 y 1), no en los textos.

**Conteo por mes** (riesgo aceptado el 30/11, con el aviso «vence hoy» como mitigante). El 7.9 no dice cómo contar. Un inspector que cuente por días vería más de dos años entre una evaluación cerrada el 5 de enero de 2026 y otra cerrada el 28 de enero de 2028, y podría anotarlo. Para que no llegue a ese punto, los avisos empiezan tres meses antes y el aviso del mes previo sugiere abrir la ventana con tiempo para cerrar antes del día del aniversario. Si se cierra en ese mes pero después del día, el sistema lo deja como «al corriente», según tu regla.

## 2. Otros avisos que piden una evaluación

Además del plazo de dos años, hay hechos que piden evaluar antes. El sistema los detecta con CENTRO\_PLANTILLA\_NUM y PERSONA\_CENTRO\_HISTORIAL, que ya recalculan el tramo de cada centro.

| Hecho | Qué exige | Aviso |
| --- | --- | --- |
| Centro nuevo con 16 o más personas | La evaluación de su tramo (5.2 o 5.3); la NOM no fija plazo | Inmediato a AEXIS y Recursos Humanos, estado «sin evaluación» |
| Centro que pasa de 15 a 16 o más | Lo mismo: entra al capítulo 7 sin evaluación previa | Inmediato, estado «sin evaluación» |
| Centro que pasa de 50 a más de 50 | La NOM no dice si se adelanta; la siguiente evaluación ya va con la Guía III | Estado «requiere evaluación por cambio de tramo» y aviso mensual hasta cerrar una evaluación con la Guía III (aprobado 30/11; criterio de AEXIS, más estricto que la NOM) |
| Centro que baja a 15 o menos | Deja de aplicarle el capítulo 7 | Aviso; el plazo de dos años se detiene mientras siga en ese tramo |
| Evaluación posterior del programa (8.4 e) | La fija AEXIS al validar el programa | Aviso propio en su fecha; no mueve el plazo de dos años si no evalúa a todo el centro |

El cambio de tramo tiene su propio plazo interno, NOM035\_DIAS\_AJUSTE\_TRAMO: 30 días naturales desde la fecha del cambio hasta el cierre de la ventana de la nueva evaluación (aprobado 02/12/2026). Si en ese plazo el centro vuelve a su tramo anterior, el requerimiento se cancela solo; así una alta o baja de un día no deja un pendiente.

## 3. Registros del 5.8

El 5.8 pide llevar tres registros. El sistema ya genera su contenido en las piezas anteriores; aquí se juntan en una vista por centro, con el historial de todas sus evaluaciones y conservación de cinco años (criterio de AEXIS; la NOM no fija plazo).

| Inciso | Qué pide | De dónde sale | Quién lo ve | En inspección |
| --- | --- | --- | --- | --- |
| a) | Resultados de la identificación y análisis y, en más de 50, de la evaluación del entorno | Informe 7.7 con su anexo, por evento | AEXIS, Recursos Humanos, Dirección | Va en el expediente de inspección |
| b) | Medidas de control adoptadas cuando el resultado lo señala | Programa adoptado, avance de cada acción y evidencias | AEXIS, Recursos Humanos, Dirección | Va en el expediente de inspección |
| c) | Nombres de quienes recibieron exámenes o evaluaciones clínicas y en quienes se comprobó la exposición a factores de riesgo, violencia laboral o acontecimientos traumáticos severos | NOM035\_VALORACION con exposición comprobada | AEXIS y contacto de canalización | Se muestra al inspector en consulta; no va en el expediente |

**Inciso c): se amplía NOM035\_VALORACION.** Hasta ahora solo nacía de una Guía I positiva. El 5.8 c) también incluye exposición a violencia laboral y a factores de riesgo, que vienen de los exámenes del 5.6. Por eso el registro admite tres orígenes: Guía I, violencia laboral (queja o signos) y factores de riesgo (resultado de la evaluación con signos o síntomas). Cada fila lleva persona, origen, fecha, quién practicó el examen o evaluación y si se comprobó la exposición. El registro del 5.8 c) muestra solo a quienes la tienen comprobada. Desde el 27/12/2026, una fila puede tener el resultado «No autorizó», con su constancia; no aparece en el registro del 5.8 c) (especificación v1.5, 3.8 bis).

**Por qué el inciso c) no va en el expediente.** Son nombres ligados a datos de salud. El expediente puede circular dentro de la Empresa y salir hacia la autoridad. Basta con que el inspector vea que el registro existe y lo consulte en el sistema o en una impresión que AEXIS o el contacto de canalización le muestren. Así se cumple sin entregar copias de datos sensibles.

## 4. Escenarios

| Escenario | Qué hace el sistema |
| --- | --- |
| Evaluación cerrada en enero de 2026 | Vence en enero de 2028; avisos en octubre y diciembre de 2027 y en enero de 2028 |
| Evaluación anticipada en septiembre de 2027 | El ancla pasa a septiembre de 2027; la siguiente vence en septiembre de 2029 |
| Ventana que abre en diciembre y cierra en enero | Ancla: enero, mes de cierre |
| Evento cancelado | No cuenta; el ancla sigue siendo la última evaluación cerrada |
| Empresa con varios centros | Cada centro tiene su propio plazo y sus propios avisos |
| La Empresa deja de contratar el servicio | Los avisos a la Empresa terminan con el servicio; lo demás, según el contrato |
| Inspección | Vista de registros del 5.8 por centro: a) y b) en el expediente; c) en consulta |

## 5. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Qué activa |
| --- | --- | --- | --- |
| NOM035\_ULTIMA\_EVALUACION\_MES | Sistema, por centro | Mes y año de cierre de la última evaluación completa; se guarda también la fecha exacta (NOM035\_ULTIMA\_EVALUACION\_FECHA) para el aviso «vence hoy» | Mes de vencimiento |
| NOM035\_PROXIMA\_EVALUACION\_MES | Sistema, por centro | Ancla + NOM035\_PERIODO\_MESES | Avisos |
| NOM035\_ESTADO\_PERIODICIDAD | Sistema, por centro | Al corriente / Por vencer / Vence este mes / Vence hoy / Vencida / Sin evaluación / Requiere evaluación por cambio de tramo / No aplica (15 o menos) | Avisos y tablero de AEXIS |
| NOM035\_ALERTA\_MESES | Configuración NOMs | Lista de meses de anticipación; por omisión 3 y 1 | Calendario de avisos |
| NOM035\_VALORACION (ampliada) | Evento, por persona | Origen (Guía I / violencia laboral / factores de riesgo), fecha, quién la practicó, exposición comprobada Sí/No, o «No autorizó» con su constancia (27/12/2026); dato sensible | Registro del 5.8 c) |
| NOM035\_REGISTROS\_58 | Sistema, por centro | Vista de los tres registros con historial | Inspección |

Se usan sin cambios: NOM035\_PERIODO\_MESES, CENTRO\_PLANTILLA\_NUM, PERSONA\_CENTRO\_HISTORIAL, NOM035\_EVALUACION\_POSTERIOR\_FECHA y NOM035\_EXPEDIENTE\_INSPECCION.

## 6. Preguntas para decidir

1. **Mes ancla.** Aprobado 30/11: el mes en que cierra la ventana de aplicación.
2. **Calendario de avisos.** Aprobado 30/11: tres meses antes, un mes antes, al iniciar el mes de vencimiento, el día exacto de vencimiento (agregado por el usuario) y cada mes si se vence.
3. **Centro que pasa de 50 a más de 50.** Aprobado 30/11: el sistema exige una evaluación con la Guía III.
4. **Inciso c) en inspección.** Aprobado 30/11: en consulta, fuera del expediente.
