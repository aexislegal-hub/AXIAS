# Acta de cierre del subcomité (COMP-AC)

Hilo 1 de Axia Compliance (canal de denuncias y protocolo), con autorización del Cerebro de Axia Compliance · 14/12/2026 · Versión 1.4 (23/12/2026) · Estado: **aprobado por el usuario en revisión final el 15/12/2026**; v1.3, aceptada por el usuario el 23/12/2026 (revisión cruzada). La v1.4 es **definitiva**: el usuario terminó su revisión final el 23/12/2026 (tarjeta, «Sí, fusionar; quedan definitivos»).

**Origen:** corte 7 del hilo 1, sección VII.4.2 (`axia-compliance/cortes/Corte - Canal de denuncias y protocolo.md`, PR 2). Se publica en main por el encargo de Axia Plataforma del 14/12/2026 para que la plataforma genere el documento. El análisis, los escenarios y el impacto en el sistema siguen en el corte.

**Nombres de variables:** los del diccionario v1.24 (encargo de Axia Plataforma del 14/12/2026): COMPLIANCE_FOLIO → EXP_FOLIO_CANAL; CC_* → COMPLIANCE_CC_*; ACTA_* → COMPLIANCE_ACTA_*; COMPLIANCE_PLANTILLA_TOTAL → PLANTILLA_NUM. REF_ART_84 se sustituyó por el número fijo del artículo del RIT (84); desde el 18/12/2026 el texto ya no cita números de artículo del RIT. Las referencias internas a P, Q y numerales remiten al corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes en cursiva no se imprimen.

**Nota de Cerebro (27/12/2026):** la regla para el desacuerdo entre dos firmantes pasa a COMP-PR 6 ter.7; aquí queda su aplicación en el sistema. El texto del acta no cambia y conserva la v1.4.

**Cambios de la v1.4 (23/12/2026, Nota de Cerebro; revisión final):** (1) 1, el acta decía siempre que la persona señalada fue escuchada; ahora distingue si compareció, si no asistió (COMP-PR 7.4 d) o si no hubo audiencia. (2) 4, no se propone medida disciplinaria a una persona externa ni a quien ya causó baja (especificación del canal, 2.3). (3) Encabezado, 1 y cierre: textos para el acta sin subcomité (COMP-PR 6 ter.5 y 6 ter.6). (4) 5, se imprime una sola opción. (5) 2 y 3, las instrucciones de llenado pasan a la ayuda de captura. (6) Al final, declaración de imparcialidad (COMP-PR 6 ter.2) y espacio de firmas, uno por persona. (7) Regla para el desacuerdo entre dos firmantes. Variables nuevas: COMPLIANCE_ACTA_AUDIENCIA y COMPLIANCE_ACTA_AUDIENCIA_CAUSA. Las actas ya firmadas no cambian.

**Cambio de la v1.3 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario el mismo día («Aplicar las 25»)):** punto 4, con «Acreditado en parte» también se imprime la posible causa de rescisión. Hallazgo 15.

**Cambios de la v1.2 (18/12/2026, a petición del usuario: sin referencias cruzadas a artículos, capítulos ni anexos del RIT, mismo criterio que COMP-CE):** punto 4, «del Anexo C» → «del catálogo de conductas del Reglamento» (dos veces; Anexo C) y «conforme al artículo 84 del Reglamento» → «conforme al Reglamento» (art. 84). COMPLIANCE_ACTA_CONDUCTAS sigue mostrando el número y el nombre de la conducta: es un dato del caso tomado del catálogo vigente de la Empresa, no una remisión fija. La correspondencia con el RIT se conserva en esta nota y en la especificación, no en el texto que se imprime.

**Cambios de la v1.1 (14/12/2026, aprobados por el usuario):** folio COMP-AC; cierre con padrón insuficiente (COMP-PR 6 ter.6) y Empresa sin el Reglamento de Axia RH (encargos de Axia Plataforma del 14/12/2026).

---

**Por qué.** Es el documento con el que el Comité impone la medida (P20) y el que se ofrecerá en juicio (P22). Por eso debe motivar cada hecho con su prueba y dejar constancia de la audiencia. **Firma:** autógrafa o electrónica de quienes integran el subcomité; la Unidad de Atención la resguarda. A la Empresa llega por el tablero de la persona de enlace, sin el nombre de quien denunció. **Folio:** tipo COMP-AC.

> **ACTA DE CIERRE[SI COMPLIANCE_ACTA_FIRMANTES = vacío] DEL SUBCOMITÉ DE ATENCIÓN Y SEGUIMIENTO[FIN SI]**
>
> | Folio | {{EXP_FOLIO_CANAL}} |
> | Fecha de recepción de la queja | {{COMPLIANCE_FECHA_RECEPCION}} |
> | Fecha límite de notificación | {{COMPLIANCE_FECHA_LIMITE_NOTIFICACION}} |
> | Sesión | {{COMPLIANCE_ACTA_CIERRE_FECHA}}, de {{COMPLIANCE_ACTA_CIERRE_HORA_INICIO}} a {{COMPLIANCE_ACTA_CIERRE_HORA_CIERRE}} horas |
> | Emiten el acta | [SI COMPLIANCE_ACTA_FIRMANTES = vacío]{{COMPLIANCE_SUBCOMITE_INTEGRANTES}}, integrantes del subcomité[FIN SI][SI COMPLIANCE_ACTA_FIRMANTES ≠ vacío]{{COMPLIANCE_ACTA_FIRMANTES}}[FIN SI] |
> | Persona señalada | {{COMPLIANCE_ACTA_PERSONA_SENALADA}}, {{COMPLIANCE_ACTA_PERSONA_PUESTO}} |
>
> 1. **Antecedentes.** La queja se recibió por el canal de denuncias de la Empresa el {{COMPLIANCE_FECHA_RECEPCION}}. La investigó {{COMPLIANCE_ACTA_INVESTIGADOR}}[SI COMPLIANCE_ACTA_AUDIENCIA = Compareció], que entregó a la persona señalada el aviso de hechos el {{EXP_PROTOCOLO_AVISO_FECHA}} y la escuchó en audiencia el {{EXP_PROTOCOLO_AUDIENCIA_FECHA}}[SI COMPLIANCE_ACTA_RECONOCIMIENTO = Sí], en la que reconoció los hechos[FIN SI].[FIN SI][SI COMPLIANCE_ACTA_AUDIENCIA = No asistió], que entregó a la persona señalada el aviso de hechos el {{EXP_PROTOCOLO_AVISO_FECHA}} y la citó a audiencia el {{EXP_PROTOCOLO_AUDIENCIA_FECHA}}. La persona señalada no asistió ni acreditó una causa justificada, y la investigación continuó con lo que obra en el expediente.[FIN SI][SI COMPLIANCE_ACTA_AUDIENCIA = No se celebró]. No hubo audiencia con la persona señalada por la causa siguiente: {{COMPLIANCE_ACTA_AUDIENCIA_CAUSA}}.[FIN SI] El informe de investigación se recibió el {{COMPLIANCE_ACTA_INFORME_FECHA}}.[SI COMPLIANCE_ACTA_AMPLIACION = Sí] Se pidió ampliar la investigación el {{COMPLIANCE_ACTA_AMPLIACION_FECHA}} y la ampliación se recibió el {{COMPLIANCE_ACTA_AMPLIACION_RECEPCION}}.[FIN SI][SI COMPLIANCE_ACTA_FIRMANTES ≠ vacío] No se instaló subcomité [SI PLANTILLA_NUM < 15]porque la Empresa tiene menos de quince personas trabajadoras[FIN SI][SI PLANTILLA_NUM ≥ 15]porque el padrón no alcanzó para integrarlo y no se amplió a tiempo[FIN SI]; emiten esta acta las personas que el protocolo señala para ese caso.[FIN SI]
> 2. **Hechos.** {{COMPLIANCE_ACTA_HECHOS}}
> 3. **Defensa.** {{COMPLIANCE_ACTA_DEFENSA}}
> 4. **Conclusión.** [SI COMPLIANCE_ACTA_RESULTADO = No acreditado]Con las pruebas que pueden mostrarse a la persona señalada, los hechos no se tienen por acreditados. Esto no significa que la queja sea falsa.[FIN SI][SI COMPLIANCE_ACTA_RESULTADO = Acreditado]Los hechos se tienen por acreditados.[FIN SI][SI COMPLIANCE_ACTA_RESULTADO = Acreditado en parte]Se tienen por acreditados solo los hechos que así se señalan en el punto 2.[FIN SI][SI COMPLIANCE_ACTA_CONDUCTAS ≠ vacío] Actualizan la conducta {{COMPLIANCE_ACTA_CONDUCTAS}} del catálogo de conductas del Reglamento Interior de Trabajo, clasificada como falta {{COMPLIANCE_ACTA_NIVEL}}. Se propone al Comité de Integridad y Disciplina la medida {{COMPLIANCE_ACTA_MEDIDA_PROPUESTA}}, dentro del rango del Reglamento.[SI COMPLIANCE_ACTA_POSIBLE_RESCISION = Sí] La conducta puede constituir causa de rescisión; la Empresa lo valorará conforme al Reglamento.[FIN SI][FIN SI][SI COMPLIANCE_ACTA_RESULTADO ≠ No acreditado y COMPLIANCE_SENALADA_EXTERNA = Sí] La persona señalada no es trabajadora de la Empresa, por lo que no procede una medida disciplinaria; la Empresa adopta las del punto 6.[FIN SI][SI COMPLIANCE_ACTA_RESULTADO ≠ No acreditado y BAJA_FECHA ≠ vacío] La persona señalada dejó de trabajar en la Empresa el {{BAJA_FECHA}}, por lo que no se propone una medida disciplinaria; la Empresa adopta las del punto 6.[FIN SI]
> 5. **Medidas de protección.** [SI COMPLIANCE_ACTA_MEDIDAS_PROTECCION = vacío]No se aplicaron.[FIN SI][SI COMPLIANCE_ACTA_MEDIDAS_PROTECCION ≠ vacío]{{COMPLIANCE_ACTA_MEDIDAS_PROTECCION}}. [SI COMPLIANCE_ACTA_MEDIDAS_FIN ≠ vacío]Vigencia: hasta el {{COMPLIANCE_ACTA_MEDIDAS_FIN}}.[FIN SI][SI COMPLIANCE_ACTA_MEDIDAS_FIN = vacío]Vigencia: hasta el cierre del caso.[FIN SI][FIN SI]
> 6. **Otras medidas.** De modificación de conducta, para el área y, en su caso, respecto de personas externas, sin efectos disciplinarios ni salariales: {{COMPLIANCE_ACTA_MEDIDAS_NO_DISCIPLINARIAS}}.
> 7. **Votación.** {{COMPLIANCE_ACTA_VOTACION}}[SI COMPLIANCE_ACTA_VOTO_DISIDENTE ≠ vacío] Voto disidente: {{COMPLIANCE_ACTA_VOTO_DISIDENTE}}.[FIN SI]
>
> Quienes emiten esta acta la firman y declaran que no tienen relación con los hechos ni con las personas involucradas. Levantó el acta la Unidad de Atención del canal de denuncias.
>
> Firmas: ______________________

**Reglas del sistema.**
- **Ayuda de captura** (v1.4; antes se imprimía dentro del acta). _HECHOS: «Para cada hecho: qué se imputa, si se acredita o no, con qué pruebas y por qué. No escriba el nombre de quien denunció ni el de testigos que no lo autorizaron». _DEFENSA: «Qué manifestó la persona señalada, qué pruebas ofreció y por qué se acogen o no. Si no presentó nada, dígalo». Los dos son obligatorios.
- COMPLIANCE_ACTA_AUDIENCIA (v1.4): Compareció · No asistió · No se celebró. Obligatoria. «No asistió» exige el aviso de hechos entregado y ninguna causa justificada registrada. «No se celebró» exige la causa; si la persona señalada sigue trabajando en la Empresa, solo admite el resultado «No acreditado», porque no hay medida disciplinaria sin audiencia.
- COMPLIANCE_ACTA_CONDUCTAS (v1.4) tampoco se ofrece si la persona señalada es externa o causó baja.
- COMPLIANCE_ACTA_MEDIDAS_NO_DISCIPLINARIAS: si no hay, se captura «ninguna».
- **Sin subcomité y sin acuerdo entre las dos personas que emiten el acta** (COMP-PR 6 ter.7; desde el 27/12/2026, antes solo aquí): se aplica ese numeral. La tercera persona se agrega a COMPLIANCE_ACTA_FIRMANTES, y el voto en contra, a COMPLIANCE_ACTA_VOTO_DISIDENTE. Si el desacuerdo es sobre una medida de protección, COMPLIANCE_ACTA_MEDIDAS_FIN no puede ser anterior al seguimiento de los 30 días.
- COMPLIANCE_ACTA_RESULTADO: Acreditado · Acreditado en parte · No acreditado. Con «No acreditado» no se ofrecen COMPLIANCE_ACTA_CONDUCTAS, COMPLIANCE_ACTA_NIVEL ni COMPLIANCE_ACTA_MEDIDA_PROPUESTA.
- COMPLIANCE_ACTA_NIVEL se deriva de la conducta más grave, con la misma regla del RIT, 4.2; COMPLIANCE_ACTA_MEDIDA_PROPUESTA solo ofrece las medidas de ese nivel (RIT, 4.4), y la reincidencia la calcula Axia RH al abrir el expediente.
- COMPLIANCE_ACTA_POSIBLE_RESCISION se marca sola con la tabla 9 del RIT; el subcomité puede desmarcarla.
- Bloqueo: el acta no se firma después de COMPLIANCE_FECHA_LIMITE_NOTIFICACION − 3 días naturales sin confirmación de la Unidad de Atención, que deja constancia de la causa.
- Con la firma, el tablero de la persona de enlace recibe el contenido mínimo de P11 y el botón «Abrir expediente disciplinario» (RIT, cambio 13). Los puntos 2 y 3 viajan como `EXP_HECHOS`; las pruebas, solo las que pueden mostrarse.
- En Empresas con menos de 15 personas trabajadoras firman las dos personas de la Unidad de Atención (COMP-PR 6 ter.5), en COMPLIANCE_ACTA_FIRMANTES; si no coinciden, también la tercera (COMP-PR 6 ter.7).
- Con padrón insuficiente (COMP-PR 6 ter.6), también firman ellas, de distinto sexo; el texto de 1 asienta la causa. PLANTILLA_NUM es la de la fecha de clasificación.
- Si la Empresa no tiene el Reglamento de Axia RH, el acta sigue la variante para clientes que solo tienen Axia NOMs: conducta y medida en texto, sin Anexo C, nivel ni posible rescisión, y la medida se propone a la Empresa.
