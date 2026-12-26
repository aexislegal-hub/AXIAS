# Registro de sospecha razonable y orden de prueba (COMP-ES)

Hilo 4 de Axia Compliance (exámenes médicos y alcohol y drogas), con autorización del Cerebro de Axia Compliance · 15/12/2026 · Versión 1.1 (25/12/2026) · Estado: **definitivo** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 203). Aprobadas antes: v1.0, el 15/12/2026; la 1.0.1, aceptada por el usuario el 23/12/2026 (revisión cruzada), solo cambia la regla de generación.

**Cambios de la v1.1 (25/12/2026, Nota de Cerebro; revisión final):** segunda hoja nueva, constancia de negativa, que sirve para todo examen o prueba y sustituye al punto 5 anterior; salud primero (punto 2); consumo o introducción (punto 3); firma opcional de la persona (5); recepción de Recursos Humanos (7). Análisis: `cortes/Corte - Revisión final de exámenes médicos y alcohol y drogas.md`.

**Origen:** corte 3, versión final, del hilo 4, sección VII.2 (`axia-compliance/cortes/Corte - Política de exámenes médicos y alcohol y drogas.md`, PR 18). El análisis, los escenarios, el impacto en el sistema y las decisiones M1 a M6 siguen en el corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 15/12/2026, PL-7) y pueden cambiar al registrarse.

**Uso:** formato de COMP-EM, 7.2 (primera hoja) y 10.2 y 10.4 (segunda hoja, que también se usa sola). Folio por registro. Evidencia del reporte del RIT, art. 81.1, y de la negativa (conducta 33).

---

**REGISTRO DE SOSPECHA RAZONABLE Y ORDEN DE PRUEBA**

Folio: {{COMPLIANCE_ES_FOLIO}}

| Dato | Contenido |
|---|---|
| Fecha y hora de la observación | {{COMPLIANCE_ES_FECHA_HORA}} |
| Lugar | {{COMPLIANCE_ES_LUGAR}} |
| Persona trabajadora | {{COMPLIANCE_ES_PERSONA}}, {{COMPLIANCE_ES_PUESTO}} |
| ¿Estaba trabajando o por iniciar su jornada? | {{COMPLIANCE_ES_EN_JORNADA}} |

**1. Signos observados en este momento** (marcar y describir lo que se vio u oyó; no anotar conclusiones ni diagnósticos):

☐ Aliento alcohólico ☐ Dificultad para hablar ☐ Dificultad para caminar o mantener el equilibrio ☐ Falta de coordinación ☐ Somnolencia anormal ☐ Ojos enrojecidos o pupilas alteradas ☐ Conducta inusual que pone en riesgo la seguridad ☐ Otro

Descripción: {{COMPLIANCE_ES_DESCRIPCION}}

**2. Primero la salud.** ☐ No se observaron signos de urgencia ☐ Se pidió atención médica de urgencia; hora: {{COMPLIANCE_ES_URGENCIA_HORA}}. Si hay duda, se atiende como urgencia y la prueba espera.

**3. Bebidas alcohólicas o drogas.** ☐ No se observaron ☐ Se vio a la persona introducirlas, consumirlas, tenerlas consigo o distribuirlas (describir en el punto 1). Este registro no autoriza a revisar sus pertenencias.

**4. Personas que documentan.** Declaramos que observamos personalmente lo anterior y que no tenemos un conflicto con la persona trabajadora ni una relación con los hechos que pueda restarnos imparcialidad.

| Nombre | Puesto | Firma |
|---|---|---|
| {{COMPLIANCE_ES_DOCUMENTA_1}} | {{COMPLIANCE_ES_DOCUMENTA_1_PUESTO}} | |
| {{COMPLIANCE_ES_DOCUMENTA_2}} | {{COMPLIANCE_ES_DOCUMENTA_2_PUESTO}} | |

**5. Orden de prueba.** Con base en lo anterior, se pide al servicio médico o al laboratorio practicar a la persona trabajadora la prueba de detección de alcohol y drogas que prevé la política de exámenes médicos y de prevención del consumo de alcohol y drogas.

Hora en que se le informó a la persona trabajadora: {{COMPLIANCE_ES_HORA_AVISO}} · Hora en que se presentó a la prueba: {{COMPLIANCE_ES_HORA_PRUEBA}}

Si la persona se niega, se llena la constancia de negativa (hoja siguiente).

**6. Manifestación de la persona trabajadora (opcional).** Puede escribir lo que quiera decir o pedir que se anote. No hacerlo, o no firmar, no es una falta.

{{COMPLIANCE_ES_MANIFESTACION}}

Firma, si desea hacerlo: ______________________________

**7. Retiro por seguridad.** ☐ No aplica ☐ Se retiró a la persona del trabajo por seguridad; hora y forma en que se retiró (sin conducir; acompañada o con aviso a quien designó): {{COMPLIANCE_ES_RETIRO}}

El pago de ese día se resuelve conforme a la política; este registro no lo decide.

**8. Recepción.** Recibió: {{COMPLIANCE_ES_RECIBIO}} · Fecha y hora: {{COMPLIANCE_ES_RECIBIO_FECHA_HORA}}

#### CONSTANCIA DE NEGATIVA A UN EXAMEN O A UNA PRUEBA

Folio: {{COMPLIANCE_ES_FOLIO}}

| Dato | Contenido |
|---|---|
| Persona trabajadora | {{COMPLIANCE_ES_PERSONA}}, {{COMPLIANCE_ES_PUESTO}} |
| Fecha, hora y lugar | {{COMPLIANCE_ES_NEGATIVA_FECHA_HORA}}, {{COMPLIANCE_ES_NEGATIVA_LUGAR}} |
| Qué se le pidió | {{COMPLIANCE_ES_NEGATIVA_TIPO}} (Examen médico periódico, de retorno o específico · Prueba de alcohol y drogas: aleatoria, por sospecha razonable, después de un accidente o antes de iniciar el servicio) |
| Qué no aceptó | ☐ El examen o la prueba ☐ Firmar la autorización |
| Quién le explicó | {{COMPLIANCE_ES_NEGATIVA_EXPLICO}} |

**1. Lo que se le explicó.** Qué examen o prueba es, para qué sirve y quién conocerá el resultado; que nadie puede practicárselo por la fuerza, y que negarse sin causa justificada es una falta conforme al Reglamento Interior de Trabajo. Si solo no quiso firmar, también que la firma acredita que fue informada y que acepta el examen o la prueba, no que esté de acuerdo con el resultado, y que sin ella no se practica.

**2. Motivo.** La persona puede escribirlo o pedir que se anote con sus palabras. No tiene que revelar un padecimiento ni un medicamento: puede hablarlo con el servicio médico.

{{COMPLIANCE_ES_MOTIVO_NEGATIVA}}

**3. Qué se hizo ese día.** ☐ Siguió trabajando ☐ Realizó funciones que no son críticas ☐ Quedó separada con goce de salario ☐ Se le retiró por seguridad, porque había signos (registro de sospecha razonable adjunto)

**4. Testigos.** Estuvimos presentes cuando se le explicó lo anterior y cuando se negó.

| Testigo | Puesto | Firma |
|---|---|---|
| {{COMPLIANCE_ES_TESTIGO_1}} | {{COMPLIANCE_ES_TESTIGO_1_PUESTO}} | |
| {{COMPLIANCE_ES_TESTIGO_2}} | {{COMPLIANCE_ES_TESTIGO_2_PUESTO}} | |

Levantó esta constancia: {{COMPLIANCE_ES_NEGATIVA_LEVANTO}} · Firma: ____________________

Firma de la persona trabajadora, si desea hacerlo: ______________________________

Esta constancia no es una sanción ni decide si hubo una falta. La persona puede pedir una copia. Sus datos se tratan conforme al aviso de privacidad para personas trabajadoras.

[Regla de generación: ninguna de las dos hojas contiene resultados de prueba. La primera solo se emite por sospecha razonable; la segunda, con cualquier negativa, con el mismo folio si acompaña a la primera o con uno propio si va sola. Se envían a Recursos Humanos el mismo día. (v1.1) Si la persona es de Recursos Humanos, de la Dirección o del Comité, o es el enlace con el canal, el reporte se registra en el canal de denuncias ese mismo día y esta hoja la recibe la Unidad de Atención, no Recursos Humanos (RIT, art. 81.1; COMP-IN 5.3). Si los hechos pueden constituir una falta grave o muy grave, el Comité recibe ese día solo el nombre de la persona, la posible falta y las fechas, y conoce este registro con el expediente (RIT, art. 81.1; COMP-IN 5.1). Solo lo ven Recursos Humanos con DATOS_SENSIBLES_ACCESO, el Comité en el procedimiento y la persona trabajadora.]
