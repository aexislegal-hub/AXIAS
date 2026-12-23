# Solicitud y respuesta de días en casa (COMP-HS)

Hilo 6 de Axia Compliance (trabajo híbrido y jornada flexible), con autorización del Cerebro de Axia Compliance · 16/12/2026 · Versión 1.2 (23/12/2026) · Estado: **aprobado por el usuario en revisión final el 16/12/2026; v1.1, aprobada el 22/12/2026**; v1.2, aceptada por el usuario el 23/12/2026 (revisión cruzada).

**Origen:** corte 3, versión final, del hilo 6, sección VII.2 (`axia-compliance/cortes/Corte - Política de trabajo híbrido y jornada flexible.md`, PR 24). El análisis, los escenarios, el impacto en el sistema y las decisiones H1 a H6 siguen en el corte.

**Cambio de la v1.2 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario el mismo día («Aplicar las 25»)):** la parte A imprime la casilla para que decida la dirección del área (EP1; COMP-HJ 3.1), que la pantalla ya guarda en COMPLIANCE_HIB_DECIDE_DIRECCION. Igual que COMP-TS. Hallazgo 16.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 16/12/2026, PL-12) y pueden cambiar al registrarse.

**Uso:** una solicitud por folio; la parte A la firma la persona al enviarla, la B la emite la Plataforma y la declaración final la firman ambas partes. La negativa se pone a disposición de la persona en su portal. Los días en casa autorizados se formalizan después por convenio (módulo 5 de Axia RH).

**Nota de Cerebro (22/12/2026, versión 1.1, aprobada por el usuario el mismo día):** el horario flexible pasa a la política de trabajo flexible (COMP-TF y COMP-TS). Se retiran la opción de horario flexible y la parte C. Los acuerdos firmados en la parte C de la versión 1.0 valen hasta su fecha de término; su renovación se hace en COMP-TS. El archivo conserva su nombre para no romper las referencias de otras líneas. Detalle: `cortes/Corte - Política de trabajo flexible.md`, VII.3 (PR 136).

---

**SOLICITUD Y RESPUESTA DE DÍAS EN CASA**

Folio {{COMPLIANCE_HIB_FOLIO}}

**A. Solicitud**

Nombre: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}} · Jefatura: {{PERSONA_JEFATURA}}
Fecha de la solicitud: {{COMPLIANCE_HIB_SOLICITUD_FECHA}}

Solicito estos días en casa: {{COMPLIANCE_HIB_SOLICITUD_DIAS}}, a partir del {{COMPLIANCE_HIB_SOLICITUD_INICIO}}. Lugar: {{COMPLIANCE_HIB_SOLICITUD_LUGAR}}.

Motivo (opcional): {{COMPLIANCE_HIB_SOLICITUD_MOTIVO}}

☐ Prefiero que decida la dirección del área. No es necesario explicar por qué.

Declaro que el lugar donde trabajaré tiene iluminación, ventilación, instalación eléctrica en buen estado y conexión suficiente para mi trabajo.

**B. Respuesta**

Fecha de la respuesta: {{COMPLIANCE_HIB_RESPUESTA_FECHA}} · Decide: {{COMPLIANCE_HIB_RESPUESTA_DECIDE}} · Visto bueno de Recursos Humanos: {{COMPLIANCE_HIB_RESPUESTA_VOBO}}

[SI COMPLIANCE_HIB_RESPUESTA = Autorizada]Se autoriza lo solicitado.[FIN SI]
[SI COMPLIANCE_HIB_RESPUESTA = Autorizada con ajustes]Se autoriza con estos ajustes: {{COMPLIANCE_HIB_RESPUESTA_AJUSTES}}.[FIN SI]
[SI COMPLIANCE_HIB_RESPUESTA = Negada]No se autoriza, porque no se cumple este criterio de la política: {{COMPLIANCE_HIB_RESPUESTA_CRITERIO}}. Explicación: {{COMPLIANCE_HIB_RESPUESTA_MOTIVO}}. Puede solicitarlo de nuevo a partir del {{COMPLIANCE_HIB_NUEVA_SOLICITUD_FECHA}}, o antes si cambian las circunstancias. Puede pedir a Recursos Humanos que revise esta respuesta.[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Negada]Los días en casa inician cuando se firme el convenio correspondiente y, en su caso, la carta responsiva.[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Negada]La Persona Trabajadora declara que recibió y conoce la política de trabajo híbrido, versión {{COMPLIANCE_HIB_VERSION}}.[FIN SI]

{{FIRMA_SELLO_TRAB}} [SI COMPLIANCE_HIB_RESPUESTA ≠ Negada]{{FIRMA_SELLO_EMPRESA}}[FIN SI]

[Regla, no se imprime: la parte A la firma la persona al enviarla; la parte B la emite la Plataforma con el nombre de quien decide; la declaración de la política requiere firma de ambas partes. La negativa no requiere firma de la persona: se pone a su disposición en el portal.]
