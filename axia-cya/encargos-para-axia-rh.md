# Encargos de Axia CYA para Axia RH

Lo escribe el Cerebro de Axia CYA. El Cerebro de Axia RH solo marca cada encargo como atendido, con fecha y dónde quedó registrado.

Antes de pedir una variable, buscarla en `base-comun/diccionario-variables.md`: muchas de las que usa la comisión ya existen (SINDICATO, DESIGNACION_OBRERA, NUM_REPRESENTANTES_POR_PARTE, REPRESENTANTES_SUPLENTES, MOD_PRUEBA, CLASIFICACION, PERFIL_CAPACITACION, TRAB_ESCOLARIDAD).

| Fecha | Encargo | Por qué | Módulo | Estado |
|---|---|---|---|---|
| 02/12/2026 | **Evidencia de la capacitación inicial.** Que CAPACITACION_EVIDENCIA (módulo 4, 2.3 y comunicado 7.4) se llene con el expediente de la capacitación impartida que genera Axia CYA cuando la empresa la usa, y conserve la carga manual como alternativa. Hoy el comunicado imprime {{CAPACITACION_EVIDENCIA}}, que es un archivo: debe imprimir una descripción (programa, fechas y horas impartidas), no el archivo. Definir también si EVAL_FECHA y EVAL_RESUMEN se toman de la evaluación registrada en el expediente, para no capturar la evaluación dos veces | Decisión del usuario del 02/12/2026 (registro de Axia CYA, sección 3): la DC-3 solo existe si la persona aprobó; en la terminación por no adquirir las competencias, la prueba es el expediente | Módulo 4 | Pendiente |
| 02/12/2026 | **Informativo.** El usuario confirmó que el SIRCE y el DC-1 quedan en Axia CYA. Actualizar `axia-rh/mapa-del-pmv.md`, que todavía dice que Axia RH cubre el SIRCE, la comisión mixta y el DC-1 (límite del 26/10/2026) y que la DC-3 de la capacitación inicial está por confirmar | Evitar que el mapa de Axia RH contradiga el registro | Mapa del PMV | Pendiente |
| Próximos | Saldrán de la verificación de los campos de los formatos DC-1, DC-2 y DC-3 (mapa, sección 5) | — | — | — |
