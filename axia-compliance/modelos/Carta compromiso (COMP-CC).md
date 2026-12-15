# Carta compromiso (COMP-CC)

Hilo 1 de Axia Compliance (canal de denuncias y protocolo), con autorización del Cerebro de Axia Compliance · 14/12/2026 · Versión 1.3 (15/12/2026) · Estado: **provisional** (las aprobaciones del usuario son provisionales hasta su revisión final).

**Origen:** corte 7 del hilo 1, sección VII.4.1 (`axia-compliance/cortes/Corte - Canal de denuncias y protocolo.md`, PR 2). Se publica en main por el encargo de Axia Plataforma del 14/12/2026 para que la plataforma genere el documento. El análisis, los escenarios y el impacto en el sistema siguen en el corte.

**Nombres de variables:** los del diccionario v1.24 (encargo de Axia Plataforma del 14/12/2026): COMPLIANCE_FOLIO → EXP_FOLIO_CANAL; CC_* → COMPLIANCE_CC_*; ACTA_* → COMPLIANCE_ACTA_*; COMPLIANCE_PLANTILLA_TOTAL → PLANTILLA_NUM. REF_ART_84 se sustituyó por el número fijo del artículo del RIT (84). Las referencias internas a P, Q y numerales remiten al corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes en cursiva no se imprimen.

**Cambios de la v1.3 (15/12/2026, Nota de Cerebro; política de tecnologías de la información, hilo 3, corte 3, VII.4.4, aprobada por el usuario):** cuarto carácter, «Revisión de herramientas digitales», para las personas que autorizan o ejecutan preservaciones y revisiones conforme a COMP-TI (apartados 2 y 10; formato COMP-TR): quienes designa COMP-TI 2.2, quien ejecuta (COMPLIANCE_TIC_RESPONSABLE o el personal de TI que intervenga) y el tercero que se contrate para un caso. Cambian el objeto y los puntos 2, 3, 4 y 7 para ese carácter; lo demás es común. Mismo folio COMP-CC y misma regla de firma. Se firma antes de autorizar o ejecutar la primera revisión.

**Cambios de la v1.2 (15/12/2026, Nota de Cerebro; decisión K6 del usuario en el hilo 2):** tercer carácter, «Integrante del Comité», para quienes integran el Comité de Integridad y Disciplina (lineamientos COMP-CI 3.2 c) y 10). Cambian el objeto, los puntos 3, 4 y 7 para ese carácter; lo demás es común. Mismo folio COMP-CC y misma regla de firma.

**Cambios de la v1.1 (14/12/2026, aprobados por el usuario):** formas de firma (electrónica de la plataforma con código, autógrafa o e.firma), folio COMP-CC y conservación (encargos de Axia Plataforma del 14/12/2026).

---

**Por qué.** El modelo de la STPS (3.6.1 y Anexo 1) la pide a la persona consejera y a quienes integran el comité. La del modelo solo enumera principios. Esta añade lo que hace exigible el compromiso: confidencialidad que sobrevive al cargo, deber de excusa, prohibición de copias y consecuencia por incumplir. **Firma:** electrónica de la plataforma con código de un solo uso, o autógrafa; la e.firma solo si la persona la tiene y quiere usarla (firma electrónica de Axia Plataforma, Nota de Cerebro del 14/12/2026); una vez por persona y de nuevo con cada versión del texto. Sin ella, la persona no puede actuar (VIII: fechas en COMPLIANCE_PERSONAS_CONSEJERAS y COMPLIANCE_PADRON_SUBCOMITE).

**Folio:** tipo COMP-CC. **Conservación:** mientras la persona tenga la función y COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS años más (bitácora y conservación v1.4, 4.3).

> **CARTA COMPROMISO**
>
> {{COMPLIANCE_CC_NOMBRE}}, [SI COMPLIANCE_CC_CARACTER = Persona consejera]designada persona consejera[FIN SI][SI COMPLIANCE_CC_CARACTER = Padrón del subcomité]incorporada al padrón para integrar los subcomités de atención y seguimiento[FIN SI][SI COMPLIANCE_CC_CARACTER = Integrante del Comité]designada integrante del Comité de Integridad y Disciplina[FIN SI][SI COMPLIANCE_CC_CARACTER = Revisión de herramientas digitales]designada para autorizar o ejecutar preservaciones y revisiones de herramientas digitales conforme a la política de uso de tecnologías de la información y protección de datos[FIN SI][SI COMPLIANCE_CC_CARACTER = Persona consejera o Padrón del subcomité] del protocolo para prevenir la discriminación y atender la violencia laboral, el acoso y el hostigamiento sexual[FIN SI][SI COMPLIANCE_CC_CARACTER = Integrante del Comité], conforme a sus lineamientos y al Reglamento Interior de Trabajo,[FIN SI] de {{PATRON_RAZON_SOCIAL}} (la «Empresa»), me comprometo a:
>
> 1. Actuar con dignidad, respeto, imparcialidad, confidencialidad, debida diligencia y perspectiva de género, y sin revictimizar a nadie.
> 2. Guardar absoluta reserva sobre las personas y los hechos que conozca con motivo de esta función, incluida la identidad de quien presente una queja[SI COMPLIANCE_CC_CARACTER = Revisión de herramientas digitales], la existencia misma de cada revisión, su motivo y su resultado, y el contenido personal que aparezca en ella, que apartaré sin leerlo más allá de lo necesario[FIN SI]. Solo comunicaré esa información a quien el protocolo autorice. Esta obligación continúa después de concluir el caso y de dejar la función o la Empresa.
> 3. No hacer copias, fotografías ni anotaciones fuera de la plataforma [SI COMPLIANCE_CC_CARACTER = Persona consejera o Padrón del subcomité]del canal de denuncias[FIN SI][SI COMPLIANCE_CC_CARACTER = Integrante del Comité o Revisión de herramientas digitales]de la Empresa[FIN SI][SI COMPLIANCE_CC_CARACTER = Revisión de herramientas digitales], ni conservar copia de lo que entregue,[FIN SI] ni comentar los casos con nadie, ni siquiera de forma anónima.
> 4. Excusarme de inmediato, en cuanto lo advierta, si tengo relación de parentesco, amistad, enemistad, interés o jerarquía con alguna de las personas involucradas, o si conocí los hechos de otra forma[SI COMPLIANCE_CC_CARACTER = Integrante del Comité], y en los demás casos del numeral 4.1 de los lineamientos del Comité[FIN SI][SI COMPLIANCE_CC_CARACTER = Revisión de herramientas digitales], y no autorizar ni ejecutar una revisión sobre mi jefatura, sobre mí o sobre personas con quienes tenga esa relación[FIN SI].
> 5. No tomar ni permitir represalias contra quien presente una queja o colabore en una investigación.
> 6. Asistir a la capacitación que me corresponda y mantenerla actualizada.
> 7. Avisar a [SI COMPLIANCE_CC_CARACTER = Persona consejera o Padrón del subcomité]la Unidad de Atención del canal de denuncias[FIN SI][SI COMPLIANCE_CC_CARACTER = Integrante del Comité]Recursos Humanos[FIN SI][SI COMPLIANCE_CC_CARACTER = Revisión de herramientas digitales]la persona que autoriza las revisiones o, si se trata de una revisión pedida desde el canal de denuncias, a la Unidad de Atención[FIN SI] de cualquier acceso o uso indebido de la información.
>
> Sé que incumplir este compromiso puede constituir una falta conforme al Anexo C del Reglamento Interior de Trabajo y dar lugar a la responsabilidad que establezca la ley en materia de protección de datos personales. También sé que dejaré de ejercer esta función.
>
> {{COMPLIANCE_CC_LUGAR}}, a {{COMPLIANCE_CC_FECHA}}. Versión del texto: {{COMPLIANCE_CC_VERSION}}.
>
> Firma: ______________________

*[Nota, no se imprime: el punto final no crea una sanción. Remite a las conductas que ya existen: 58 (revelar información confidencial), 55 (represalias) y 21 (incumplir una política con acuse). La carta no se exige a la persona investigadora de AEXIS, que tiene su obligación en el contrato AEXIS–cliente. A la persona investigadora que designe la Empresa la cubre la aceptación de confidencialidad de la plataforma (usuarios 7.2 (6)).]*
