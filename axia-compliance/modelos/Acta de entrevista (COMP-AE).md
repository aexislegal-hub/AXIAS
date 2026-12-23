# Acta de entrevista (COMP-AE)

Hilo «Unificar procedimiento de investigación» de Axia Compliance, con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.1 · Estado: v1.0 **aprobada por el usuario en revisión final el 22/12/2026**; v1.1, **aprobada por el usuario en revisión final el 23/12/2026**.

**Cambios de la v1.1 (22/12/2026, Nota de Cerebro; encargo de Axia RH del mismo día):** aviso de privacidad y puntos 6 y 7, solo cuando la persona entrevistada no trabaja en la Empresa (cliente, proveedor, visitante), porque el aviso para personas trabajadoras no la cubre. El aviso integral es `Aviso de privacidad para entrevistas a personas externas.md`. Con personas trabajadoras el acta se imprime igual que en la v1.0.

**Origen:** corte 4, versión final, sección VII.2.1 (`axia-compliance/cortes/Corte - Procedimiento de investigación y resolución de faltas.md`, PR 137). Formato del 7.2 de COMP-IN. También sirve para testigos en los casos del protocolo; no se usa con la persona afectada en esos casos.

**Convenciones:** las de COMP-IN. Variables nuevas pedidas a Axia Plataforma (PL-25).

---

[Sin carátula. Folio automático.]

**ACTA DE ENTREVISTA**

{{PATRON_RAZON_SOCIAL}} · Folio: {{COMPLIANCE_AE_FOLIO}} · Caso: {{COMPLIANCE_AE_CASO}}

Lugar o medio, fecha y horario: {{COMPLIANCE_AE_LUGAR}}, {{COMPLIANCE_AE_FECHA}}, de {{COMPLIANCE_AE_INICIO}} a {{COMPLIANCE_AE_FIN}} horas

Persona entrevistada y puesto: {{COMPLIANCE_AE_PERSONA}} · Participa como: ☐ Testigo ☐ Quien reportó ☐ Persona señalada

Entrevistó: {{COMPLIANCE_AE_ENTREVISTADOR}} · La acompaña: {{COMPLIANCE_AE_ACOMPANANTE}}

[SI COMPLIANCE_AE_EXTERNA = Sí]
**Aviso de privacidad.** {{PATRON_RAZON_SOCIAL}}, con domicilio en {{PATRON_DOMICILIO}}, es responsable de los datos de esta entrevista: su nombre, su puesto o su relación con la Empresa, lo que declare, las pruebas que entregue y su firma. Los usa solo para aclarar los hechos, resolver el caso y, si hace falta, defenderse ante una autoridad. Participar es voluntario; al aceptar la entrevista, usted consiente estos usos. No se le piden datos sensibles, como los de su salud. Para limitar el uso de sus datos o ejercer sus derechos, acuda a {{CANAL_DENUNCIAS}} con el folio de esta acta. El aviso de privacidad integral se le entregó antes de empezar y puede consultarlo en ese mismo sitio.
[FIN SI]

**1. Lo que se le explicó.** Que la entrevista sirve para aclarar hechos; que nadie puede tomar represalias por lo que diga; que debe guardar reserva, y que lo que declare puede darse a conocer a la persona señalada para que se defienda.[SI COMPLIANCE_AE_CARACTER = Persona señalada] También se le explicó de qué hechos se trata, que no está obligada a reconocerlos, que puede acompañarla una persona trabajadora de su confianza y que esta entrevista no sustituye su audiencia.[FIN SI]

**2. Cómo conoció los hechos** (los vio, los escuchó o se los contaron): {{COMPLIANCE_AE_CONOCIMIENTO}}

**3. Lo que declaró, con sus palabras:** {{COMPLIANCE_AE_DECLARACION}}

**4. Pruebas que entrega o señala:** {{COMPLIANCE_AE_PRUEBAS}}

**5. ¿Confirmaría esta acta ante una autoridad?** ☐ Sí ☐ No ☐ Prefiere no decirlo ahora

[SI COMPLIANCE_AE_EXTERNA = Sí y COMPLIANCE_AE_CARACTER ≠ Persona señalada]
**6. Lo necesario de mi declaración puede darse a conocer a la persona señalada, para que se defienda:** ☐ Acepto ☐ No acepto
[FIN SI]

[SI COMPLIANCE_AE_EXTERNA = Sí]
**7. Solo si lo que declaré incluye datos sensibles míos:** ☐ Consiento que se traten para los fines del aviso de privacidad ☐ No consiento y pido que se quiten de esta acta
[FIN SI]

Leí esta acta, pedí las correcciones que quise y recoge lo que dije.

Firma de la persona entrevistada: {{COMPLIANCE_AE_FIRMA}} · Firma de quien entrevistó: {{COMPLIANCE_AE_FIRMA_ENTREVISTADOR}}

[SI COMPLIANCE_AE_NEGATIVA = Sí]La persona no quiso firmar. Lo hacen constar los testigos {{TESTIGO_1_NOMBRE}} y {{TESTIGO_2_NOMBRE}}, que firman.[FIN SI]

*[Notas, no se imprimen: (1) El aviso se muestra o se entrega antes de la primera pregunta: impreso, si la entrevista es en persona; con el enlace, si es por videollamada. (2) Las solicitudes van siempre al canal, no al correo de datos personales, y el texto es igual en todos los casos: si cambiara según quién investiga, revelaría que hubo una denuncia. (3) Si marca «No consiento», los datos sensibles se quitan antes de firmar. (4) Si marca «No acepto» en el 6, el acta solo orienta la investigación: no va al expediente disciplinario ni a las pruebas que se muestran.]*
