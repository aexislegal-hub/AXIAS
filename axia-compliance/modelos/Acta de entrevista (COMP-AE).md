# Acta de entrevista (COMP-AE)

Hilo «Unificar procedimiento de investigación» de Axia Compliance, con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.2 (23/12/2026) · Estado: v1.0 **aprobada por el usuario en revisión final el 22/12/2026**; v1.1, **aprobada por el usuario en revisión final el 23/12/2026**; v1.2, **definitiva**: el usuario terminó su revisión final el 23/12/2026 («aprobados»; PR 169).

**Cambios de la v1.2 (23/12/2026, Nota de Cerebro; revisión final):** 1, excepción a la reserva (COMP-IN 4.2) y texto propio para la persona externa y para la persona señalada externa, que no tiene audiencia; 2, pregunta neutra; 5, no se pregunta a la persona señalada; aviso, medio de contacto; cierre, declaración libre y lectura en voz alta; encabezado. Análisis: `axia-compliance/cortes/Corte - Revisión final de los formatos de la investigación.md`.

**Cambios de la v1.1 (22/12/2026, Nota de Cerebro; encargo de Axia RH del mismo día):** aviso de privacidad y puntos 6 y 7, solo cuando la persona entrevistada no trabaja en la Empresa (cliente, proveedor, visitante), porque el aviso para personas trabajadoras no la cubre. El aviso integral es `Aviso de privacidad para entrevistas a personas externas.md`. Con personas trabajadoras el acta se imprime igual que en la v1.0.

**Origen:** corte 4, versión final, sección VII.2.1 (`axia-compliance/cortes/Corte - Procedimiento de investigación y resolución de faltas.md`, PR 137). Formato del 7.2 de COMP-IN. También sirve para testigos en los casos del protocolo; no se usa con la persona afectada en esos casos.

**Convenciones:** las de COMP-IN. Variables nuevas pedidas a Axia Plataforma (PL-25).

---

[Sin carátula. Folio automático.]

**ACTA DE ENTREVISTA**

{{PATRON_RAZON_SOCIAL}} · Folio: {{COMPLIANCE_AE_FOLIO}} · Caso: {{COMPLIANCE_AE_CASO}}

Lugar o medio, fecha y horario: {{COMPLIANCE_AE_LUGAR}}, {{COMPLIANCE_AE_FECHA}}, de {{COMPLIANCE_AE_INICIO}} a {{COMPLIANCE_AE_FIN}} horas

Persona entrevistada, y puesto o relación con la Empresa: {{COMPLIANCE_AE_PERSONA}} · Participa como: ☐ Testigo ☐ Quien reportó ☐ Persona señalada

Entrevistó: {{COMPLIANCE_AE_ENTREVISTADOR}}[SI COMPLIANCE_AE_ACOMPANANTE ≠ vacío] · La acompaña: {{COMPLIANCE_AE_ACOMPANANTE}}[FIN SI]

[SI COMPLIANCE_AE_EXTERNA = Sí]
**Aviso de privacidad.** {{PATRON_RAZON_SOCIAL}}, con domicilio en {{PATRON_DOMICILIO}}, es responsable de los datos de esta entrevista: su nombre, un medio de contacto, su puesto o su relación con la Empresa, lo que declare, las pruebas que entregue y su firma. Los usa solo para aclarar los hechos, resolver el caso y, si hace falta, defenderse ante una autoridad. Participar es voluntario; al aceptar la entrevista, usted consiente estos usos. No se le piden datos sensibles, como los de su salud. Para limitar el uso de sus datos o ejercer sus derechos, acuda a {{CANAL_DENUNCIAS}} con el folio de esta acta. El aviso de privacidad integral se le entregó antes de empezar y puede consultarlo en ese mismo sitio.
[FIN SI]

**1. Lo que se le explicó.** Que la entrevista sirve para aclarar hechos; que nadie puede tomar represalias por lo que diga, y que debe guardar reserva, sin que eso le impida defenderse, asesorarse, denunciar o declarar ante una autoridad.[SI COMPLIANCE_AE_CARACTER ≠ Persona señalada y COMPLIANCE_AE_EXTERNA = No] También se le explicó que lo que declare puede darse a conocer a la persona señalada para que se defienda.[FIN SI][SI COMPLIANCE_AE_CARACTER ≠ Persona señalada y COMPLIANCE_AE_EXTERNA = Sí] También se le explicó que lo que declare solo se da a conocer a la persona señalada si lo acepta en el punto 6.[FIN SI][SI COMPLIANCE_AE_CARACTER = Persona señalada y COMPLIANCE_AE_EXTERNA = No] También se le explicó de qué hechos se trata, que no está obligada a reconocerlos, que puede acompañarla una persona trabajadora de su confianza y que esta entrevista no sustituye su audiencia.[FIN SI][SI COMPLIANCE_AE_CARACTER = Persona señalada y COMPLIANCE_AE_EXTERNA = Sí] También se le explicó de qué hechos se trata, que no está obligada a reconocerlos y que puede acompañarla una persona de su confianza.[FIN SI]

**2. Cómo sabe lo que declara** (lo vio, lo escuchó, se lo contaron o no le consta): {{COMPLIANCE_AE_CONOCIMIENTO}}

**3. Lo que declaró, con sus palabras:** {{COMPLIANCE_AE_DECLARACION}}

**4. Pruebas que entrega o señala:** {{COMPLIANCE_AE_PRUEBAS}}

[SI COMPLIANCE_AE_CARACTER ≠ Persona señalada]
**5. ¿Confirmaría esta acta ante una autoridad?** ☐ Sí ☐ No ☐ Prefiere no decirlo ahora
[FIN SI]

[SI COMPLIANCE_AE_EXTERNA = Sí y COMPLIANCE_AE_CARACTER ≠ Persona señalada]
**6. Lo necesario de mi declaración puede darse a conocer a la persona señalada, para que se defienda:** ☐ Acepto ☐ No acepto
[FIN SI]

[SI COMPLIANCE_AE_EXTERNA = Sí]
**7. Solo si lo que declaré incluye datos sensibles míos:** ☐ Consiento que se traten para los fines del aviso de privacidad ☐ No consiento y pido que se quiten de esta acta
[FIN SI]

Leí esta acta o me la leyeron, pedí las correcciones que quise y recoge lo que dije. Declaré con libertad, sin presiones ni promesas.

Firma de la persona entrevistada: {{COMPLIANCE_AE_FIRMA}} · Firma de quien entrevistó: {{COMPLIANCE_AE_FIRMA_ENTREVISTADOR}}

[SI COMPLIANCE_AE_LEIDA = Sí]La persona no pudo leer el acta. Se le leyó completa ante los testigos {{TESTIGO_1_NOMBRE}} y {{TESTIGO_2_NOMBRE}}, que firman. Si no sabe o no puede firmar, pone su huella digital.[FIN SI]

[SI COMPLIANCE_AE_NEGATIVA = Sí]La persona no quiso firmar. Lo hacen constar los testigos {{TESTIGO_1_NOMBRE}} y {{TESTIGO_2_NOMBRE}}, que firman.[FIN SI]

*[Notas, no se imprimen: (1) El aviso se muestra o se entrega antes de la primera pregunta: impreso, si la entrevista es en persona; con el enlace, si es por videollamada. (2) Las solicitudes van siempre al canal, no al correo de datos personales, y el texto es igual en todos los casos: si cambiara según quién investiga, revelaría que hubo una denuncia. (3) Si marca «No consiento», los datos sensibles se quitan antes de firmar. (4) Si marca «No acepto» en el 6, el acta solo orienta la investigación: no va al expediente disciplinario ni a las pruebas que se muestran. Lo mismo si no quiso firmar: sin firma no hay aceptación. (5) Los puntos se numeran corridos al imprimir, cuando alguno no aplica. (6) El medio de contacto se captura en el sistema y no se imprime, porque el acta puede mostrarse a la persona señalada. (7) Los testigos de una negativa solo hacen constar que no quiso firmar; no leen el acta. (8) Huella digital: LFT, art. 802.]*
