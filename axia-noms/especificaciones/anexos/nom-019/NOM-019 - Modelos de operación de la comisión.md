# NOM-019 — Modelos de operación de la comisión de seguridad e higiene

Conversación NOM-019 · 02/12/2026 · Ajustado el 18/12/2026 para la especificación v1.2 · Estado: **aprobación final del usuario el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas). Antes: CSH-4 a CSH-9 y EXP-019 **aprobados por el usuario (02/12/2026, provisional)**; CSH-11 es nuevo y fue aprobado por el usuario el 18/12/2026 (provisional).

**Ajustes del 18/12/2026 (especificación v1.2):** CSH-11 nuevo (acta de sesión, con los acuerdos que piden otras NOMs, con ordinal); CSH-5 toma la plantilla de CSH_PLANTILLA_CENTRO; CSH-6 imprime el lugar de los accidentes en teletrabajo o en instalaciones de clientes sin domicilio particular; EXP-019 con los puntos 11 y 12. El texto de CSH-4 a CSH-9 no cambia.

| Modelo | Documento | Numerales | Sustituye |
|---|---|---|---|
| CSH-4 | Programa anual de recorridos de verificación | 5.5, 8.2 d), 9.3, 9.4, 9.5 | Programa anual de recorridos del usuario |
| CSH-5 | Acta de recorrido de verificación | 5.6, 8.2 e), g) y h), 8.3 d) y f) a h), 9.5, 9.9, 9.10, 9.12 | Acta de recorrido del usuario |
| CSH-6 | Investigación de accidente, enfermedad o incidente de trabajo | 5.9, 8.2 f), 9.5 b); Guía de referencia I (no obligatoria) | Nuevo |
| CSH-7 | Programa anual de capacitación de la comisión | 5.13, 8.2 m), 8.3 k), 8.4 h), 10.1 a 10.3 | Programa de capacitación del usuario |
| CSH-8 | Avisos de difusión (integrantes; resultados de investigaciones; medidas de los recorridos) | 5.12 | Nuevo |
| CSH-9 | Respuesta de la Empresa a las medidas propuestas | 5.11, 9.11 | Nuevo |
| CSH-11 | Acta de sesión de la comisión (18/12/2026) | LFT 509; acuerdos que piden otras NOMs (primero: NOM-037, 4.17, 5.4 y 5.5.1) | Nuevo |
| EXP-019 | Índice del expediente de inspección | 5.14, 12.3, 12.4 | Constancia de recorridos del usuario (eliminada) |

Reglas comunes:
- **Los documentos salen de lo que la comisión captura en la plataforma.** El programa, el recorrido guiado, la investigación guiada y la respuesta de la Empresa se capturan ahí, y el modelo imprime lo capturado («NOM-019 - Comisión en la plataforma»). Sin plataforma, los mismos modelos se llenan y se suben firmados.
- **Fundamento impreso:** solo la NOM-019 y, donde hace falta, la LFT 509. Ni la Constitución ni el art. 343-D (depuración, G1 y G2).
- **Lenguaje:** la comisión «propone», «identifica» y «recomienda»; la Empresa «atiende», «aprueba» y «responde». Nunca «dictamina» (depuración, G3).
- **Sin cifras en los textos.** Las periodicidades se imprimen como fechas o trimestres calculados con la tabla de plazos; el texto remite a «la periodicidad que señala la norma aplicable».
- **Tablas dinámicas,** sin filas fijas numeradas.
- **En centros de menos de 15,** donde el modelo dice «coordinador» o «secretario», firma la persona de la representación que tiene esa función (acuerdo TERCERO de CSH-3).
- **Formato:** sin marca AEXIS ni Axia; Arial; PDF generado en el servidor. CSH-8 y EXP-019 no se firman; los demás, con FES, e.firma o en papel.

---

## CSH-4. Programa anual de recorridos de verificación

**PROGRAMA ANUAL DE RECORRIDOS DE VERIFICACIÓN DE LA COMISIÓN DE SEGURIDAD E HIGIENE**

| Dato | |
|---|---|
| Empresa | {{PATRON_RAZON_SOCIAL}} |
| Centro de trabajo | {{CENTRO_NOMBRE}} |
| Domicilio | {{CENTRO_DOMICILIO}}, {{CENTRO_MUNICIPIO_ESTADO}} |
| Periodo del programa | Del {{CSH_PROG_INICIO}} al {{CSH_PROG_FIN}} |
| Fecha de integración del programa | {{CSH_PROG_FECHA}} |
| Acta de [SI CSH_PROG_PRIMERO = Sí]constitución[FIN SI][SI CSH_PROG_PRIMERO = No]integración vigente[FIN SI] de la comisión | {{CSH_ACTA_FECHA}} |

La comisión de seguridad e higiene del centro de trabajo integra el siguiente programa anual de recorridos de verificación, conforme a la Norma Oficial Mexicana NOM-019-STPS-2011.

**1. Prioridades.** Las prioridades se determinaron con base en las áreas con mayor presencia de agentes y condiciones peligrosas o inseguras y en los incidentes, accidentes y enfermedades de trabajo ocurridos. Para ello se consultaron[SI CSH_PROG_FUENTE_DX] el diagnóstico de seguridad y salud en el trabajo del {{NOM030_DIAG_FECHA}},[FIN SI][SI CSH_PROG_FUENTE_ACTAS] las actas de recorridos anteriores,[FIN SI] y el registro de incidentes, accidentes y enfermedades de trabajo del centro.

| Área | Prioridad | Motivo |
|---|---|---|
| {{CSH_PROG_AREA}} | {{CSH_PROG_PRIORIDAD}} | {{CSH_PROG_MOTIVO}} |

**2. Calendario.** Los recorridos ordinarios se realizarán con la periodicidad que señala la norma aplicable, en las fechas siguientes:

| Recorrido | Trimestre | Fecha programada | Áreas | Turno |
|---|---|---|---|---|
| {{CSH_PROG_NUM}} | {{CSH_PROG_TRIMESTRE}} | {{CSH_PROG_FECHA_REC}} | {{CSH_PROG_AREAS_REC}} | {{CSH_PROG_TURNO}} |

**3. Recorridos extraordinarios.** Además de los programados, la comisión realizará un recorrido extraordinario, dentro del plazo que señala la norma, cuando:
a) Ocurra un accidente o enfermedad de trabajo que cause una defunción o una incapacidad permanente.
b) Haya modificaciones significativas en las instalaciones o cambios en los procesos de trabajo, según la información de la Empresa o a solicitud de las personas trabajadoras.
c) Las personas trabajadoras reporten agentes o condiciones peligrosas o inseguras que, a juicio de la comisión, lo ameriten.

**4. Cambios al calendario.** Si un recorrido no puede realizarse en la fecha programada, se reprograma sin exceder la periodicidad que señala la norma aplicable, y el cambio queda registrado.

______________________________          ______________________________
{{CSH_COORDINADOR_NOMBRE}}                    {{CSH_SECRETARIO_NOMBRE}}
Coordinador                                    Secretario

**Presentación a la Empresa.** El coordinador presentó este programa a la Empresa el {{CSH_PROG_ACUSE_FECHA}}.

______________________________
{{CSH_PROG_RECIBE_NOMBRE}}
Recibe por {{PATRON_RAZON_SOCIAL}}

---

## CSH-5. Acta de recorrido de verificación

**ACTA DE RECORRIDO DE VERIFICACIÓN DE LA COMISIÓN DE SEGURIDAD E HIGIENE**

Folio: {{CSH_REC_FOLIO}}

| Dato | |
|---|---|
| Nombre, denominación o razón social | {{PATRON_RAZON_SOCIAL}} |
| Centro de trabajo | {{CENTRO_NOMBRE}} |
| Domicilio | {{CENTRO_DOMICILIO}}, {{CENTRO_MUNICIPIO_ESTADO}} |
| Número de personas trabajadoras | {{CSH_REC_PLANTILLA}} |
| Tipo de recorrido | [SI CSH_REC_TIPO = Ordinario]Ordinario, conforme al programa anual del {{CSH_PROG_FECHA}}[FIN SI][SI CSH_REC_TIPO = Extraordinario]Extraordinario, por {{CSH_REC_MOTIVO}}[FIN SI] |
| Inicio | {{CSH_REC_INICIO}} (fecha y hora) |
| Término | {{CSH_REC_TERMINO}} (fecha y hora) |
| Áreas verificadas | {{CSH_REC_AREAS}} |

**1. Participantes.**

| Persona | Cargo | Representación |
|---|---|---|
| {{CSH_REC_PART_NOMBRE}} | {{CSH_REC_PART_CARGO}} | {{CSH_REC_PART_REPRESENTACION}} |

[SI CSH_REC_ASESOR = Sí]Asistió como asesor, sin voto, {{CSH_ASESOR_PERSONA}}, de {{CSH_ASESOR_RAZON_SOCIAL}}.[FIN SI]

**2. Agentes, condiciones peligrosas o inseguras y actos inseguros identificados.**

| N.º | Área | Tipo | Descripción | Fotografía |
|---|---|---|---|---|
| {{CSH_HAL_NUM}} | {{CSH_HAL_AREA}} | {{CSH_HAL_TIPO}} | {{CSH_HAL_DESCRIPCION}} | {{CSH_HAL_FOTO_REF}} |

[SI no hay hallazgos]No se identificaron agentes, condiciones peligrosas o inseguras ni actos inseguros en las áreas verificadas.[FIN SI]

**3. Causas de los accidentes y enfermedades de trabajo.**

[SI hay investigaciones en el periodo]
| Investigación | Fecha del evento | Área | Causas identificadas |
|---|---|---|---|
| {{CSH_INV_FOLIO}} | {{CSH_INV_FECHA_EVENTO}} | {{CSH_INV_AREA}} | {{CSH_INV_CAUSAS_RESUMEN}} |

El detalle de cada caso consta en su investigación.
[FIN SI]
[SI no hay investigaciones en el periodo]Desde el recorrido anterior no ocurrieron accidentes ni enfermedades de trabajo en el centro.[FIN SI]

**4. Medidas para prevenir los riesgos de trabajo detectados.**

| Hallazgo | Medida | Fundamento |
|---|---|---|
| {{CSH_HAL_NUM}} | {{CSH_MED_DESCRIPCION}} | {{CSH_MED_FUNDAMENTO}} |

**5. Recomendaciones de la comisión.** La comisión acordó por consenso las siguientes recomendaciones para prevenir, reducir o eliminar las condiciones peligrosas o inseguras, con la prioridad que se indica:

| N.º | Recomendación | Prioridad |
|---|---|---|
| {{CSH_MED_NUM}} | {{CSH_MED_RECOMENDACION}} | {{CSH_MED_PRIORIDAD}} |

[SI CSH_REC_OBSERVACIONES]Observaciones de integrantes: {{CSH_REC_OBSERVACIONES}}[FIN SI]

**6. Seguimiento de las recomendaciones anteriores.**

| Acta | Recomendación | Respuesta de la Empresa | Estado | Avance o causa del retraso |
|---|---|---|---|---|
| {{CSH_SEG_ACTA}} | {{CSH_SEG_RECOMENDACION}} | {{CSH_SEG_RESPUESTA}} | {{CSH_SEG_ESTADO}} | {{CSH_SEG_AVANCE}} |

[SI no hay recomendaciones anteriores]No hay recomendaciones anteriores pendientes de seguimiento.[FIN SI]

**7. Orientación.** [SI CSH_REC_ORIENTACION = Sí]Durante el recorrido, la comisión orientó a las personas trabajadoras de {{CSH_REC_ORIENTACION_AREAS}} sobre las medidas de seguridad que deben observar.[FIN SI][SI CSH_REC_ORIENTACION = No]Durante el recorrido no hubo personas trabajadoras a quienes orientar en las áreas verificadas.[FIN SI]

**8. Próximo recorrido ordinario:** {{CSH_REC_PROXIMO}}.

Anexo. Evidencia fotográfica.

{{CSH_REC_LUGAR_CIERRE}}, a {{CSH_REC_FECHA_CIERRE}}.

Firman quienes participaron en el recorrido:

______________________________
{{CSH_REC_PART_NOMBRE}}
{{CSH_REC_PART_CARGO}}

**Entrega a la Empresa.** El coordinador y el secretario entregaron esta acta a la Empresa el {{CSH_REC_ACUSE_FECHA}}.

______________________________
{{CSH_REC_RECIBE_NOMBRE}}
Recibe por {{PATRON_RAZON_SOCIAL}}

---

## CSH-6. Investigación de accidente, enfermedad o incidente de trabajo

**INVESTIGACIÓN DE [SI CSH_INV_TIPO = Accidente]ACCIDENTE[FIN SI][SI CSH_INV_TIPO = Enfermedad]ENFERMEDAD[FIN SI][SI CSH_INV_TIPO = Incidente]INCIDENTE[FIN SI] DE TRABAJO**

Folio: {{CSH_INV_FOLIO}}

| Dato | |
|---|---|
| Empresa | {{PATRON_RAZON_SOCIAL}} |
| Centro de trabajo | {{CENTRO_NOMBRE}} |
| Origen | [SI CSH_INV_ORIGEN = INC-1]Aviso de accidente del {{INC1_FECHA}}[FIN SI][SI CSH_INV_ORIGEN = Comisión]Acuerdo de la comisión del {{CSH_INV_APERTURA}}[FIN SI][SI CSH_INV_ORIGEN = Reporte]Reporte de una persona trabajadora del {{CSH_REP_FECHA}}[FIN SI] |
| Investigan | {{CSH_INV_INTEGRANTES}} |

**1. Persona afectada.** [SI CSH_INV_TIPO = Incidente]Sin persona lesionada.[FIN SI][SI NO CSH_INV_TIPO = Incidente]{{CSH_INV_PERSONA}}, {{CSH_INV_PUESTO}}, área {{CSH_INV_AREA_PERSONA}}, turno {{CSH_INV_TURNO}}. Antigüedad en el puesto: {{CSH_INV_ANTIGUEDAD_PUESTO}}.[FIN SI]

**2. Lugar y momento.** Ocurrió en {{CSH_INV_LUGAR}}, el {{CSH_INV_FECHA_EVENTO}} a las {{CSH_INV_HORA_EVENTO}}, durante la jornada {{CSH_INV_JORNADA}}, mientras se realizaba la actividad siguiente: {{CSH_INV_ACTIVIDAD}}.

**3. Cómo ocurrió.** {{CSH_INV_DESCRIPCION}}

**4. Consecuencia.** [SI CSH_INV_CONSECUENCIA = Sin lesión]Sin lesiones.[FIN SI][SI CSH_INV_CONSECUENCIA = Sin incapacidad]Lesión sin incapacidad.[FIN SI][SI CSH_INV_CONSECUENCIA = Incapacidad temporal]Incapacidad temporal[SI CSH_INV_DIAS_INCAPACIDAD] de {{CSH_INV_DIAS_INCAPACIDAD}} días[FIN SI].[FIN SI][SI CSH_INV_CONSECUENCIA = Incapacidad permanente]Incapacidad permanente.[FIN SI][SI CSH_INV_CONSECUENCIA = Defunción]Defunción.[FIN SI] Daños materiales: {{CSH_INV_DANOS}}.

**5. Información proporcionada por la Empresa.**

| Información | Fecha de entrega |
|---|---|
| Incidentes, accidentes y enfermedades de trabajo previos en el área | {{CSH_INV_INFO_INCIDENTES_FECHA}} |
| Proceso de trabajo involucrado | {{CSH_INV_INFO_PROCESO_FECHA}} |
| Hojas de datos de seguridad de las sustancias químicas involucradas | [SI CSH_INV_HDS = No aplica]No aplica[FIN SI][SI NO CSH_INV_HDS = No aplica]{{CSH_INV_INFO_HDS_FECHA}}[FIN SI] |
| Seguimiento a las causas de riesgos de trabajo anteriores | {{CSH_INV_INFO_SEGUIMIENTO_FECHA}} |

**6. Testimonios.** La comisión entrevistó a {{CSH_INV_ENTREVISTADOS}}. [SI NO CSH_INV_TIPO = Incidente][SI CSH_INV_ENTREVISTA_AFECTADA = Sí]La persona afectada dio su versión de manera voluntaria.[FIN SI][SI CSH_INV_ENTREVISTA_AFECTADA = No]La persona afectada no fue entrevistada: {{CSH_INV_ENTREVISTA_MOTIVO}}.[FIN SI][FIN SI] Resumen: {{CSH_INV_TESTIMONIOS_RESUMEN}}

**7. Agente, condición o acto involucrado.**

| Clasificación | Descripción |
|---|---|
| {{CSH_INV_CLASIF_CATEGORIA}} | {{CSH_INV_CLASIF_DESCRIPCION}} |

**8. Análisis de causas.**

| ¿Por qué ocurrió? | Respuesta |
|---|---|
| {{CSH_INV_PORQUE_NUM}} | {{CSH_INV_PORQUE_RESPUESTA}} |

Causas inmediatas: {{CSH_INV_CAUSAS_INMEDIATAS}}
Causas de fondo (organización, procedimiento, equipo, capacitación o supervisión): {{CSH_INV_CAUSAS_FONDO}}

**9. Medidas propuestas.**

| N.º | Medida | Fundamento | Prioridad |
|---|---|---|---|
| {{CSH_MED_NUM}} | {{CSH_MED_RECOMENDACION}} | {{CSH_MED_FUNDAMENTO}} | {{CSH_MED_PRIORIDAD}} |

**10. Conclusión.** {{CSH_INV_CONCLUSION}}

{{CSH_INV_LUGAR_CIERRE}}, a {{CSH_INV_FECHA_CIERRE}}.

______________________________
{{CSH_INV_INTEGRANTES}}
Integrantes de la comisión que investigaron

**Entrega a la Empresa.** Recibida el {{CSH_INV_ACUSE_FECHA}} por {{CSH_INV_RECIBE_NOMBRE}}, por {{PATRON_RAZON_SOCIAL}}.

**Acuse de la comisión.** La comisión recibió de la Empresa la información del punto 5 en las fechas indicadas.

______________________________
{{CSH_COORDINADOR_NOMBRE}}
Coordinador

---

## CSH-7. Programa anual de capacitación de la comisión

**PROGRAMA ANUAL DE CAPACITACIÓN DE LOS INTEGRANTES DE LA COMISIÓN DE SEGURIDAD E HIGIENE**

| Dato | |
|---|---|
| Empresa | {{PATRON_RAZON_SOCIAL}} |
| Centro de trabajo | {{CENTRO_NOMBRE}} |
| Periodo | Del {{CSH_CAP_INICIO}} al {{CSH_CAP_FIN}} |
| Responsable del programa | {{CSH_CAP_RESPONSABLE_NOMBRE}}, {{CSH_CAP_RESPONSABLE_PUESTO}} |

**1. Integrantes que se capacitan.**

| Persona | Representación | Cargo | Inducción |
|---|---|---|---|
| {{CSH_INT_NOMBRE}} | {{CSH_INT_REPRESENTACION}} | {{CSH_INT_CARGO}} | {{CSH_INT_INDUCCION_FECHA}} |

**2. Temas, duración y periodo.**

| Tema | Duración | Modalidad | Periodo | Imparte |
|---|---|---|---|---|
| Obligaciones de la Empresa y de las personas trabajadoras respecto del funcionamiento de la comisión | {{CSH_CAP_DUR_A}} | {{CSH_CAP_MOD_A}} | {{CSH_CAP_PER_A}} | {{CSH_CAP_IMP_A}} |
| Forma de constituir e integrar la comisión | {{CSH_CAP_DUR_B}} | {{CSH_CAP_MOD_B}} | {{CSH_CAP_PER_B}} | {{CSH_CAP_IMP_B}} |
| Responsabilidades del coordinador, el secretario y los vocales | {{CSH_CAP_DUR_C}} | {{CSH_CAP_MOD_C}} | {{CSH_CAP_PER_C}} | {{CSH_CAP_IMP_C}} |
| Funciones de la comisión | {{CSH_CAP_DUR_D}} | {{CSH_CAP_MOD_D}} | {{CSH_CAP_PER_D}} | {{CSH_CAP_IMP_D}} |
| Temas de seguridad y salud en el trabajo aplicables al centro: {{CSH_CAP_NOMS_CENTRO}} | {{CSH_CAP_DUR_E}} | {{CSH_CAP_MOD_E}} | {{CSH_CAP_PER_E}} | {{CSH_CAP_IMP_E}} |
| Medidas de seguridad y salud que deben observarse en el centro, conforme al Reglamento y a las normas aplicables | {{CSH_CAP_DUR_F}} | {{CSH_CAP_MOD_F}} | {{CSH_CAP_PER_F}} | {{CSH_CAP_IMP_F}} |
| Metodología para identificar condiciones peligrosas o inseguras y actos inseguros | {{CSH_CAP_DUR_G}} | {{CSH_CAP_MOD_G}} | {{CSH_CAP_PER_G}} | {{CSH_CAP_IMP_G}} |
| Procedimiento para investigar las causas de los accidentes y enfermedades de trabajo | {{CSH_CAP_DUR_H}} | {{CSH_CAP_MOD_H}} | {{CSH_CAP_PER_H}} | {{CSH_CAP_IMP_H}} |

**3. Inducción.** Toda persona que se incorpore a la comisión recibe de inmediato un curso de inducción sobre los cuatro primeros temas de la tabla anterior.

**4. Evidencia.** Cada curso concluido genera una constancia por persona, que se conserva en el expediente de la comisión.

______________________________          ______________________________
{{CSH_SECRETARIO_NOMBRE}}                    {{CSH_COORDINADOR_NOMBRE}}
Integra: Secretario                          Propone: Coordinador

______________________________
{{REP_NOMBRE}}
Aprueba por {{PATRON_RAZON_SOCIAL}}

---

## CSH-8. Avisos de difusión

Se publican en la plataforma y en {{LUGARES_PUBLICACION}}. No se firman. Cada publicación queda registrada con fecha, lugares y fotografía opcional.

### CSH-8 a. Relación de integrantes

**COMISIÓN DE SEGURIDAD E HIGIENE**
{{CENTRO_NOMBRE}} · Actualizada al {{CSH_DIF_FECHA}}

| Nombre | Cargo | Representación | Puesto | Turno | Área |
|---|---|---|---|---|---|
| {{CSH_INT_NOMBRE}} | {{CSH_INT_CARGO}} | {{CSH_INT_REPRESENTACION}} | {{CSH_INT_PUESTO}} | {{CSH_INT_TURNO}} | {{CSH_INT_AREA}} |

La comisión recorre el centro con la periodicidad que señala la norma, investiga los accidentes y propone medidas para prevenirlos. Si ves una condición insegura o tienes una propuesta, avisa a cualquier integrante o usa este código.

{{CSH_QR_REPORTE}}

### CSH-8 b. Resultados de una investigación

**LO QUE APRENDIMOS DE UN [SI CSH_INV_TIPO = Accidente]ACCIDENTE[FIN SI][SI CSH_INV_TIPO = Enfermedad]CASO DE ENFERMEDAD DE TRABAJO[FIN SI][SI CSH_INV_TIPO = Incidente]INCIDENTE[FIN SI]**
{{CENTRO_NOMBRE}} · {{CSH_DIF_FECHA}}

**Qué pasó.** {{CSH_DIF_RESUMEN}} Área: {{CSH_INV_AREA}}. Fecha: {{CSH_DIF_MES_EVENTO}}.

**Consecuencias.** {{CSH_DIF_CONSECUENCIA}}

**Por qué pasó.** {{CSH_INV_CAUSAS_FONDO}}

**Qué se hará para que no vuelva a ocurrir.**

| Medida | Estado |
|---|---|
| {{CSH_MED_RECOMENDACION}} | {{CSH_MED_ESTADO}} |

**Qué te pedimos.** {{CSH_DIF_INDICACION}}

### CSH-8 c. Medidas propuestas en el recorrido

**MEDIDAS PROPUESTAS POR LA COMISIÓN DE SEGURIDAD E HIGIENE**
{{CENTRO_NOMBRE}} · Recorrido del {{CSH_REC_FECHA_CIERRE}}

| Área | Medida | Estado |
|---|---|---|
| {{CSH_HAL_AREA}} | {{CSH_MED_RECOMENDACION}} | {{CSH_MED_ESTADO}} |

Si ves una condición insegura, avisa a cualquier integrante de la comisión o usa este código.

{{CSH_QR_REPORTE}}

---

## CSH-9. Respuesta de la Empresa a las medidas propuestas

**RESPUESTA DE LA EMPRESA A LAS MEDIDAS PROPUESTAS POR LA COMISIÓN DE SEGURIDAD E HIGIENE**

| Dato | |
|---|---|
| Empresa | {{PATRON_RAZON_SOCIAL}} |
| Centro de trabajo | {{CENTRO_NOMBRE}} |
| Documento de origen | [SI CSH_RESP_ORIGEN = Recorrido]Acta de recorrido {{CSH_REC_FOLIO}}[FIN SI][SI CSH_RESP_ORIGEN = Investigación]Investigación {{CSH_INV_FOLIO}}[FIN SI][SI CSH_RESP_ORIGEN = Reporte]Reporte de una persona trabajadora del {{CSH_REP_FECHA}}, transmitido por la comisión[FIN SI]. Fecha de recepción: {{CSH_RESP_RECEPCION}} |

La Empresa atiende las medidas propuestas por la comisión de seguridad e higiene como sigue:

| N.º | Medida propuesta | Prioridad | Respuesta | Acción, responsable y fecha de término | Motivo |
|---|---|---|---|---|---|
| {{CSH_MED_NUM}} | {{CSH_MED_RECOMENDACION}} | {{CSH_MED_PRIORIDAD}} | {{CSH_MED_RESPUESTA}} | {{CSH_MED_ACCION}} | {{CSH_MED_MOTIVO}} |

Las medidas aceptadas y las alternativas se incorporan al programa de seguridad y salud en el trabajo del centro. Su avance se informa a la comisión, que lo revisa en cada recorrido.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

______________________________
{{CSH_RESP_FIRMA_NOMBRE}}
Por {{PATRON_RAZON_SOCIAL}}

**Recibe la comisión** el {{CSH_RESP_ACUSE_FECHA}}.

______________________________
{{CSH_COORDINADOR_NOMBRE}}
Coordinador

---

## CSH-11. Acta de sesión de la comisión

(Nuevo, 18/12/2026; aprobado por el usuario el mismo día, provisional.) Acta para los acuerdos que otras NOMs piden a la comisión y para los que la comisión quiera tomar fuera de un recorrido (especificación v1.2, 3.16). La sesión no se programa ni genera alertas.

**ACTA DE SESIÓN DE LA COMISIÓN DE SEGURIDAD E HIGIENE**

Folio: {{CSH_SES_FOLIO}}

| Dato | |
|---|---|
| Nombre, denominación o razón social | {{PATRON_RAZON_SOCIAL}} |
| Centro de trabajo | {{CENTRO_NOMBRE}} |
| Domicilio | {{CENTRO_DOMICILIO}}, {{CENTRO_MUNICIPIO_ESTADO}} |
| Fecha y hora | {{CSH_SES_FECHA}}, de las {{CSH_SES_INICIO}} a las {{CSH_SES_TERMINO}} horas |
| Lugar | [SI CSH_SES_MODALIDAD = Presencial]{{CSH_SES_LUGAR}}[FIN SI][SI CSH_SES_MODALIDAD = Por videollamada]Por videollamada[FIN SI][SI CSH_SES_MODALIDAD = Mixta]{{CSH_SES_LUGAR}} y por videollamada[FIN SI] |

**1. Participantes.**

| Persona | Cargo | Representación | Participó |
|---|---|---|---|
| {{CSH_SES_PART_NOMBRE}} | {{CSH_SES_PART_CARGO}} | {{CSH_SES_PART_REPRESENTACION}} | {{CSH_SES_PART_FORMA}} |

[SI CSH_SES_ASESOR = Sí]Asistió como asesor, sin voto, {{CSH_ASESOR_PERSONA}}, de {{CSH_ASESOR_RAZON_SOCIAL}}.[FIN SI]

**2. Acuerdos.** La comisión acordó por consenso lo siguiente:

**{{CSH_ACU_ORDINAL}}.** [SI CSH_ACU_RESULTADO = Se aprueba]{{CSH_ACU_TEXTO}}[FIN SI][SI CSH_ACU_RESULTADO = Se pospone]La comisión pospone para una sesión posterior el asunto «{{CSH_ACU_ASUNTO}}». Motivo: {{CSH_ACU_NOTA}}.[FIN SI]

(Un párrafo por acuerdo, en el orden de la especificación v1.2, 3.16: primero los que piden otras NOMs, en el orden en que llegaron; después los propios de la comisión.)

[SI CSH_SES_ANEXOS]Anexos: {{CSH_SES_ANEXOS}}.[FIN SI]

{{CSH_SES_LUGAR_CIERRE}}, a {{CSH_SES_FECHA}}.

Firman quienes participaron en la sesión:

______________________________
{{CSH_SES_PART_NOMBRE}}
{{CSH_SES_PART_CARGO}}

---

## EXP-019. Índice del expediente de inspección

Lo genera la plataforma al pedir el expediente. Lleva el índice, seguido de los documentos en este orden. No se firma.

**EXPEDIENTE DE LA COMISIÓN DE SEGURIDAD E HIGIENE**
{{PATRON_RAZON_SOCIAL}} · {{CENTRO_NOMBRE}} · Generado el {{EXP_FECHA}}

| N.º | Documento | Fecha | Numeral |
|---|---|---|---|
| 1 | Acta de constitución y actas de actualización o renovación | {{EXP_ACTAS_FECHAS}} | 5.1, 5.4, 7 |
| 2 | Solicitud de designación y su acuse o constancia de publicación; designación de las personas trabajadoras | {{EXP_SOLICITUD_FECHAS}} | 5.3, 6.2 |
| 3 | Programa anual de recorridos vigente y su presentación a la Empresa | {{EXP_PROGRAMA_FECHA}} | 5.5, 9.3 a 9.5 |
| 4 | Relación de recorridos (tabla siguiente) y sus actas | — | 5.6, 9.5, 9.9, 9.12 |
| 5 | Entrega del diagnóstico de seguridad y salud en el trabajo a la comisión | {{EXP_DIAGNOSTICO_ACUSE}} | 5.8 |
| 6 | Investigaciones y entrega de información por la Empresa | {{EXP_INVESTIGACIONES}} | 5.9 |
| 7 | Respuestas de la Empresa a las medidas y su seguimiento | {{EXP_RESPUESTAS}} | 5.11, 9.11 |
| 8 | Avisos de difusión publicados | {{EXP_DIFUSIONES}} | 5.12 |
| 9 | Programa anual de capacitación, constancias e inducciones | {{EXP_CAPACITACION}} | 5.13, 10 |
| 10 | Facilidades a la comisión (acta de constitución, acuerdo SÉPTIMO) | {{CSH_ACTA_FECHA}} | 5.7, 5.10 |
| 11 | Actas de sesión de la comisión | {{EXP_SESIONES}} | LFT 509 |
| 12 | Actas de hechos sobre la representación de las personas trabajadoras, si las hay | {{EXP_HECHOS}} | 5.3, 7.2 |

**Relación de recorridos del periodo**

| N.º | Tipo | Fecha | Áreas | Acta | Entregada a la Empresa |
|---|---|---|---|---|---|
| {{EXP_REC_NUM}} | {{EXP_REC_TIPO}} | {{EXP_REC_FECHA}} | {{EXP_REC_AREAS}} | {{EXP_REC_FOLIO}} | {{EXP_REC_ACUSE}} |

---

## Notas de redacción

1. **CSH-5 conserva la estructura del acta del usuario,** que era la mejor del juego: datos del recorrido, hallazgos, medidas con fundamento, recomendaciones con prioridad, seguimiento, fotografías y próximo recorrido. Se agregan las cuatro cosas que le faltaban:
   - el lugar de cierre (9.12 l);
   - la firma de todas las personas que participaron (9.12 m);
   - el consenso (9.12 j);
   - la entrega a la Empresa (8.2 h).

   El cuadro mensual de causas se sustituye por la referencia a las investigaciones del periodo.
2. **Prioridades de CSH-5:** Inmediata / Alta / Media / Baja, las mismas del acta del usuario. CSH-6 y CSH-9 usan la misma escala.
3. **El punto 3 de CSH-5 cubre el inciso h) del 9.12** aunque no haya habido accidentes: dejar constancia de que no ocurrieron evita que el inciso parezca omitido.
4. **CSH-6 toma de la Guía de referencia I** solo lo necesario para encontrar causas: lugar, momento, actividad, antigüedad en el puesto, clasificación del agente o condición y causa. Omite salario, NSS, CURP, domicilio, teléfono, beneficiarios, edad y sexo (P8). La consecuencia se registra por tipo y días, sin diagnóstico médico.
5. **Las causas de fondo de CSH-6** obligan a ir más allá del acto de la persona. La plataforma rechaza como única causa «negligencia», «descuido» o «falta de atención» y pide la condición organizacional detrás.
6. **La versión de difusión** (CSH-8 b) no lleva nombre, puesto ni turno de la persona, y la fecha se publica solo por mes. En centros pequeños, donde aun así se podría identificar a la persona, CSH_DIF_RESUMEN debe redactarse en términos generales; la plataforma lo advierte cuando TRAMO019 = <15.
7. **CSH-9 y la regla de P6.** La respuesta «No procedente» no se ofrece para una medida cuyo CSH_MED_FUNDAMENTO cite una obligación del RFSST, de una NOM, de la LFT o de las disposiciones de bipedestación. El motivo es obligatorio para «Alternativa equivalente» y «No procedente». CSH-9 la firma el representante o la persona que la Empresa designe para responder (CSH_RESP_FIRMA_NOMBRE).
8. **CSH-7 imprime los ocho temas del 10.2 siempre,** aunque la duración, la modalidad y quién imparte varíen. El tema e) lleva la lista de NOMs activas del centro, que sale del motor de aplicabilidad (CSH_CAP_NOMS_CENTRO). Lo aprueba la Empresa, porque la obligación de capacitar es suya (5.13).
9. **EXP-019 sustituye a la constancia de recorridos** que el usuario eliminó: la relación de recorridos se genera del registro, con el folio y el acuse de entrega de cada acta, en el orden de revisión del 12.3.
10. **CSH-11 (18/12/2026).** La NOM-019-STPS-2011 no establece sesiones periódicas: la comisión opera con recorridos y sus actas. Pero otras NOMs le piden acuerdos (la NOM-037, que adopte la lista de verificación) que no deben esperar al siguiente recorrido. CSH-11 da un lugar fijo a esos acuerdos, con ordinal, sin crear una obligación de sesionar: no hay calendario ni alertas. El fundamento impreso se limita a lo que trae cada acuerdo.

---

## Impacto en el sistema

| Variable | Nivel | Tipo y validación | Usa |
|---|---|---|---|
| CSH_PROG_INICIO, CSH_PROG_FIN, CSH_PROG_FECHA, CSH_PROG_PRIMERO | Evento (CSH_PROGRAMA) | Fechas; el primer programa va de la constitución al fin del año; los siguientes, por año calendario. CSH_PROG_FECHA dentro del plazo de la tabla (N019-10) | CSH-4 |
| CSH_PROG_FUENTE_DX, CSH_PROG_FUENTE_ACTAS | Sistema | Sí/No, según existan diagnóstico de la NOM-030 o actas anteriores | CSH-4 |
| CSH_PROG_AREA, CSH_PROG_PRIORIDAD, CSH_PROG_MOTIVO | Evento (filas) | Áreas del centro; Alta / Media / Baja; texto sugerido por el sistema y editable | CSH-4 |
| CSH_PROG_NUM, CSH_PROG_TRIMESTRE, CSH_PROG_FECHA_REC, CSH_PROG_AREAS_REC, CSH_PROG_TURNO | Evento (filas) | Regla de periodicidad (C16): entre un recorrido ordinario y el siguiente no pasan más de tres meses calendario; el primero, a más tardar tres meses calendario después del mes de constitución. El sistema no deja presentar el programa si un intervalo la excede. CSH_PROG_TRIMESTRE es solo informativo | CSH-4 |
| CSH_PROG_ACUSE_FECHA, CSH_PROG_RECIBE_NOMBRE | Evento | Acuse de la Empresa | CSH-4 (8.2 d) |
| CSH_REC_FOLIO, CSH_REC_TIPO, CSH_REC_MOTIVO, CSH_REC_INICIO, CSH_REC_TERMINO, CSH_REC_AREAS, CSH_REC_PLANTILLA | Evento (CSH_RECORRIDO) | Folio consecutivo; Ordinario / Extraordinario; el motivo sale del disparador (P7); plantilla = CSH_PLANTILLA_CENTRO a la fecha (18/12/2026; antes CENTRO_PLANTILLA_NUM) | CSH-5 |
| CSH_REC_PART_* | Evento (filas) | Integrantes presentes; al menos uno de cada representación | CSH-5 |
| CSH_REC_ASESOR, CSH_ASESOR_PERSONA | Evento | Sí/No; persona física del asesor | CSH-5 |
| CSH_HAL_* (NUM, AREA, TIPO, DESCRIPCION, FOTO_REF) | Evento (filas) | Tipo: agente / condición peligrosa / condición insegura / acto inseguro | CSH-5, CSH-8 c |
| CSH_MED_* (NUM, DESCRIPCION, RECOMENDACION, FUNDAMENTO, PRIORIDAD, RESPUESTA, ACCION, MOTIVO, ESTADO) | Evento (CSH_MEDIDA) | Prioridad: Inmediata / Alta / Media / Baja; respuesta según P6; estado: Sin respuesta / Aceptada / Alternativa / No procedente / En curso / Concluida con evidencia | CSH-5, CSH-6, CSH-8, CSH-9 |
| CSH_REC_OBSERVACIONES | Evento | Texto opcional (opinión distinta de un integrante) | CSH-5 |
| CSH_SEG_* (ACTA, RECOMENDACION, RESPUESTA, ESTADO, AVANCE) | Derivadas | Del registro CSH_MEDIDA, para todas las medidas no concluidas | CSH-5 (9.12 k) |
| CSH_REC_ORIENTACION, CSH_REC_ORIENTACION_AREAS | Evento | Sí/No; áreas | CSH-5 (9.10) |
| CSH_REC_PROXIMO, CSH_REC_LUGAR_CIERRE, CSH_REC_FECHA_CIERRE, CSH_REC_ACUSE_FECHA, CSH_REC_RECIBE_NOMBRE | Evento / derivada | El próximo recorrido sale de CSH_PROGRAMA | CSH-5 |
| CSH_INV_* (FOLIO, TIPO, ORIGEN, APERTURA, INTEGRANTES, PERSONA, PUESTO, AREA_PERSONA, TURNO, ANTIGUEDAD_PUESTO, LUGAR, FECHA_EVENTO, HORA_EVENTO, JORNADA, ACTIVIDAD, DESCRIPCION, CONSECUENCIA, DIAS_INCAPACIDAD, DANOS, AREA) | Evento (CSH_INVESTIGACION) | Tipo: Accidente / Enfermedad / Incidente; consecuencia: Sin lesión / Sin incapacidad / Incapacidad temporal / Incapacidad permanente / Defunción; datos de la persona derivados del alta e INC-1, sin datos sensibles. CSH_INV_LUGAR (18/12/2026): con RT_LUGAR_TIPO = «Lugar de teletrabajo» imprime «Lugar de teletrabajo», nunca el domicilio; en una instalación de cliente, el nombre de la instalación | CSH-6 |
| CSH_INV_INFO_*_FECHA, CSH_INV_HDS | Evento | Fechas de entrega de la Empresa; HDS: Aplica / No aplica | CSH-6 (5.9) |
| CSH_INV_ENTREVISTADOS, CSH_INV_ENTREVISTA_AFECTADA, CSH_INV_ENTREVISTA_MOTIVO, CSH_INV_TESTIMONIOS_RESUMEN | Evento | Texto; Sí/No | CSH-6 |
| CSH_INV_CLASIF_CATEGORIA, CSH_INV_CLASIF_DESCRIPCION | Evento | Catálogo de plataforma basado en las categorías de la Guía de referencia I (4.2 y 4.4) | CSH-6 |
| CSH_INV_PORQUE_*, CSH_INV_CAUSAS_INMEDIATAS, CSH_INV_CAUSAS_FONDO, CSH_INV_CONCLUSION | Evento | Al menos una causa de fondo distinta de las de culpa individual (nota 5) | CSH-6, CSH-8 b |
| CSH_INV_LUGAR_CIERRE, CSH_INV_FECHA_CIERRE, CSH_INV_ACUSE_FECHA, CSH_INV_RECIBE_NOMBRE | Evento | Fechas y texto | CSH-6 |
| INC1_FECHA, CSH_REP_FECHA | Derivadas | De INC-1 (Axia RH) y de CSH_REPORTE | CSH-6; CSH-9 con origen «Reporte» |
| CSH_CAP_INICIO, CSH_CAP_FIN, CSH_CAP_RESPONSABLE_NOMBRE, CSH_CAP_RESPONSABLE_PUESTO | Evento (CSH_CAPACITACION) / derivadas de CSH_CAP_RESPONSABLE | Fechas; persona del alta | CSH-7 |
| CSH_CAP_DUR_*, CSH_CAP_MOD_*, CSH_CAP_PER_*, CSH_CAP_IMP_* | Evento (filas por tema) | Duración por omisión de CSH_CAP_DURACION; modalidad: En línea / Presencial / Remota; periodo: mes o meses; imparte: Axia CYA, AEXIS u otro | CSH-7 |
| CSH_CAP_NOMS_CENTRO | Derivada | NOMs activas del centro según el motor de aplicabilidad | CSH-7 (tema e) |
| CSH_INT_REPRESENTACION, CSH_INT_INDUCCION_FECHA | Derivadas de CSH_INTEGRANTES | — | CSH-7, CSH-8 a |
| CSH_DIF_FECHA, CSH_DIF_RESUMEN, CSH_DIF_MES_EVENTO, CSH_DIF_CONSECUENCIA, CSH_DIF_INDICACION | Evento (CSH_DIFUSION) | Texto; el resumen y la consecuencia sin datos que identifiquen a la persona; aviso cuando TRAMO019 = <15 | CSH-8 |
| CSH_QR_REPORTE | Sistema | Código QR al formulario de reportes del centro | CSH-8 a y c |
| CSH_RESP_ORIGEN, CSH_RESP_RECEPCION, CSH_RESP_FIRMA_NOMBRE, CSH_RESP_ACUSE_FECHA | Evento | Recorrido / Investigación / Reporte (falla de asiento o de área de descanso; v1.1 de la especificación, 04/12/2026); plazo de respuesta CSH_DIAS_RESPUESTA_MEDIDAS desde la recepción | CSH-9 |
| EXP_* | Sistema | Fechas y folios tomados de los eventos del centro dentro del periodo de conservación | EXP-019 |
| CSH_SES_FOLIO, CSH_SES_FECHA, CSH_SES_INICIO, CSH_SES_TERMINO, CSH_SES_LUGAR, CSH_SES_LUGAR_CIERRE (18/12/2026) | Evento (CSH_SESION) | Folio consecutivo por comisión; fecha y horas; texto | CSH-11 |
| CSH_SES_MODALIDAD (18/12/2026) | Evento | Presencial / Por videollamada / Mixta | CSH-11 |
| CSH_SES_PART_* (NOMBRE, CARGO, REPRESENTACION, FORMA) (18/12/2026) | Evento (filas) | Integrantes presentes; al menos uno de cada representación; forma: Presencial / Videollamada | CSH-11 |
| CSH_SES_ASESOR (18/12/2026) | Evento | Sí/No | CSH-11 |
| CSH_ACUERDOS_PENDIENTES (18/12/2026) | Por comisión (tabla) | Una fila por acuerdo que deposita otra NOM: NOM de origen, clave, asunto, texto de su modelo con las variables resueltas (sin el encabezado «ACUERDO [ORDINAL].», que pone CSH-11), versión, anexo y registro que se hace al firmarse. Carga inicial: adopción de la lista de verificación de la NOM-037 (modelo LV, apartado 2; registra NOM037_LV_ADOPCION) | CSH-11; pendiente «Celebra una sesión» |
| CSH_ACU_* (ORDINAL, ORIGEN, ASUNTO, TEXTO, RESULTADO, NOTA) (18/12/2026) | Evento (filas) | Ordinal calculado por el orden (PRIMERO, SEGUNDO…); origen: la NOM o «Comisión»; resultado: Se aprueba / Se pospone (solo los de otras NOMs se posponen); nota obligatoria al posponer; los de otras NOMs no se editan | CSH-11 |
| CSH_SES_ANEXOS (18/12/2026) | Derivada | Anexos de los acuerdos aprobados (por ejemplo, la lista de verificación, versión X) | CSH-11 |

Variables existentes que se usan sin cambios: PATRON_RAZON_SOCIAL, CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_MUNICIPIO_ESTADO, LUGARES_PUBLICACION, REP_NOMBRE, NOM030_DIAG_FECHA, CSH_ACTA_FECHA, CSH_COORDINADOR_NOMBRE, CSH_SECRETARIO_NOMBRE, CSH_ASESOR_RAZON_SOCIAL, CSH_INT_*, TRAMO019, LUGAR_FIRMA y FECHA_FIRMA.

Reglas que activan la matriz:
- **N019-10.** Programa con acuse de la Empresa dentro del plazo.
- **N019-11.** Un CSH-5 ordinario dentro de cada intervalo de tres meses calendario, con aviso el día exacto (C16).
- **N019-12.** CSH-5 extraordinario dentro del plazo desde el disparador.
- **N019-13.** CSH-5 con todos los incisos, todas las firmas y el acuse de la Empresa.
- **N019-14.** CSH-6 con las fechas del punto 5 y su acuse.
- **N019-15.** Una respuesta por medida (CSH-9) dentro de CSH_DIAS_RESPUESTA_MEDIDAS y un seguimiento cada tres meses calendario como máximo (C16).
- **N019-16.** CSH-8 publicado tras cada cambio de integración, investigación concluida y acta de recorrido.
- **N019-17 y N019-18.** CSH-7 aprobado y constancias de cada integrante.

- **N037-05 de la NOM-037** (18/12/2026). CSH-11 firmada con el acuerdo de adopción aprobado registra NOM037_LV_ADOPCION (versión y fecha) y la fila pasa a «Cumple».

Encargo a firma electrónica: tipos CSH-4, CSH-5, CSH-6, CSH-7 y CSH-9, con varios firmantes y acuse de recepción (Empresa o comisión); CSH-11 (18/12/2026), con varios firmantes y sin acuse.
