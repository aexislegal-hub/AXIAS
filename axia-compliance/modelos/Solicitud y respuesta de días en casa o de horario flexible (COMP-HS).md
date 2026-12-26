# Solicitud y respuesta de días en casa (COMP-HS)

Hilo 6 de Axia Compliance (trabajo híbrido y jornada flexible), con autorización del Cerebro de Axia Compliance · 16/12/2026 · Versión 1.3 (26/12/2026) · Estado: **aprobado por el usuario en revisión final el 16/12/2026; v1.1, aprobada el 22/12/2026**; v1.2, aceptada por el usuario el 23/12/2026 (revisión cruzada); v1.3, **definitiva** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 211).

**Origen:** corte 3, versión final, del hilo 6, sección VII.2 (`axia-compliance/cortes/Corte - Política de trabajo híbrido y jornada flexible.md`, PR 24). El análisis, los escenarios, el impacto en el sistema y las decisiones H1 a H6 siguen en el corte.

**Cambios de la v1.3 (26/12/2026, Nota de Cerebro; revisión final):** razón social; advertencia junto al motivo; la firma de la parte A va al final de esa parte, y ya no debajo de una negativa; autorización sin efecto si el convenio no se firma en 30 días naturales (COMP-HJ 5.1); revisión por otra persona y denuncia (COMP-HJ 4.4); la declaración final incluye las condiciones y las causas de terminación. Las solicitudes ya presentadas siguen con su versión. Análisis: `axia-compliance/cortes/Corte - Revisión final de la política de trabajo híbrido.md`.

**Cambio de la v1.2 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario el mismo día («Aplicar las 25»)):** la parte A imprime la casilla para que decida la dirección del área (EP1; COMP-HJ 3.1), que la pantalla ya guarda en COMPLIANCE_HIB_DECIDE_DIRECCION. Igual que COMP-TS. Hallazgo 16.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 16/12/2026, PL-12) y pueden cambiar al registrarse.

**Uso:** una solicitud por folio; la parte A la firma la persona al enviarla, la B la emite la Plataforma y la declaración final la firman ambas partes. La negativa se pone a disposición de la persona en su portal. Los días en casa autorizados se formalizan después por convenio (módulo 5 de Axia RH).

**Nota de Cerebro (22/12/2026, versión 1.1, aprobada por el usuario el mismo día):** el horario flexible pasa a la política de trabajo flexible (COMP-TF y COMP-TS). Se retiran la opción de horario flexible y la parte C. Los acuerdos firmados en la parte C de la versión 1.0 valen hasta su fecha de término; su renovación se hace en COMP-TS. El archivo conserva su nombre para no romper las referencias de otras líneas. Detalle: `cortes/Corte - Política de trabajo flexible.md`, VII.3 (PR 136).

---

**SOLICITUD Y RESPUESTA DE DÍAS EN CASA**

{{PATRON_RAZON_SOCIAL}}

Folio {{COMPLIANCE_HIB_FOLIO}}

**A. Solicitud**

Nombre: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}} · Jefatura: {{PERSONA_JEFATURA}}
Fecha de la solicitud: {{COMPLIANCE_HIB_SOLICITUD_FECHA}}

Solicito estos días en casa: {{COMPLIANCE_HIB_SOLICITUD_DIAS}}, a partir del {{COMPLIANCE_HIB_SOLICITUD_INICIO}}. Lugar: {{COMPLIANCE_HIB_SOLICITUD_LUGAR}}.

Motivo (opcional; no escriba datos de salud ni de otras personas): {{COMPLIANCE_HIB_SOLICITUD_MOTIVO}}

☐ Prefiero que decida la dirección del área. No es necesario explicar por qué.

Declaro que el lugar donde trabajaré tiene iluminación, ventilación, instalación eléctrica en buen estado y conexión suficiente para mi trabajo.

Firma de la Persona Trabajadora: {{FIRMA_SELLO_TRAB}}

**B. Respuesta**

Fecha de la respuesta: {{COMPLIANCE_HIB_RESPUESTA_FECHA}} · Decide: {{COMPLIANCE_HIB_RESPUESTA_DECIDE}} · Visto bueno de Recursos Humanos: {{COMPLIANCE_HIB_RESPUESTA_VOBO}}

[SI COMPLIANCE_HIB_RESPUESTA = Autorizada]Se autoriza lo solicitado.[FIN SI]
[SI COMPLIANCE_HIB_RESPUESTA = Autorizada con ajustes]Se autoriza con estos ajustes: {{COMPLIANCE_HIB_RESPUESTA_AJUSTES}}.[FIN SI]
[SI COMPLIANCE_HIB_RESPUESTA = Negada]No se autoriza, porque no se cumple este criterio de la política: {{COMPLIANCE_HIB_RESPUESTA_CRITERIO}}. Explicación: {{COMPLIANCE_HIB_RESPUESTA_MOTIVO}}. Puede solicitarlo de nuevo a partir del {{COMPLIANCE_HIB_NUEVA_SOLICITUD_FECHA}}, o antes si cambian las circunstancias.[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Autorizada]Puede pedir a Recursos Humanos que revise esta respuesta una persona que no participó en ella. Le contestará por escrito dentro de los tres días hábiles siguientes. Si considera que la respuesta es discriminatoria o una represalia, puede denunciarlo[SI CANAL_DENUNCIAS ≠ vacío] por {{CANAL_DENUNCIAS}}[FIN SI].[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Negada]Los días en casa inician cuando se firme el convenio correspondiente y, en su caso, la carta responsiva. Si el convenio no se firma dentro de los 30 días naturales siguientes a esta respuesta, la autorización queda sin efecto y puede pedirlos de nuevo sin esperar.[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Negada]La Persona Trabajadora declara que recibió y conoce la política de trabajo híbrido, versión {{COMPLIANCE_HIB_VERSION}}, incluidas las condiciones de los días en casa y las causas por las que pueden reducirse o terminar.[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Negada]Por la Persona Trabajadora: {{FIRMA_SELLO_TRAB}}
Por la Empresa: {{FIRMA_SELLO_EMPRESA}}[FIN SI]

[Regla, no se imprime: la parte A la firma la persona al enviarla; la parte B la emite la Plataforma con el nombre de quien decide; la declaración de la política requiere firma de ambas partes. La negativa no requiere firma de la persona: se pone a su disposición en el portal. Si la solicitud se presentó en papel, se le entrega una copia de la respuesta.]
