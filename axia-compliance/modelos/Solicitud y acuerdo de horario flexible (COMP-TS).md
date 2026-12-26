# Solicitud y acuerdo de horario flexible (COMP-TS)

Hilo «Separar política de trabajo flexible» de Axia Compliance, con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.1 (26/12/2026) · Estado: **aprobado por el usuario el 22/12/2026** (v1.0; ajustes de la v1.0.1, con la especificación para programación); v1.1, **definitiva** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 209).

**Origen:** corte 2, versión final, sección VII.2 (`axia-compliance/cortes/Corte - Política de trabajo flexible.md`, PR 136). El análisis, los escenarios, el impacto en el sistema y las decisiones TF1 a TF3 siguen en el corte.

**Cambios de la v1.1 (26/12/2026, Nota de Cerebro; revisión final; ajuste a COMP-TF v1.2):** la firma de la solicitud va en la parte A y la del acuerdo, en la C, con su nombre y fecha; en la autorización con ajustes de un horario flexible, la razón; en su negativa, quién revisa, en qué plazo y la denuncia; en la parte C, el tipo de jornada y desde cuándo rige. Sin variables nuevas. Los acuerdos ya firmados siguen vigentes. Análisis: `axia-compliance/cortes/Corte - Revisión final de la política de trabajo flexible.md`.

**Cambios de la v1.0.1 (22/12/2026, PR 150; ET3):** solo para el horario temporal, título, texto de la negativa y segundo párrafo de la parte C. El texto para horario flexible no cambia. Además, se precisa en la regla final quién firma por la Empresa.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Si se omiten apartados condicionados, el sistema renumera los siguientes y ajusta las remisiones. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 22/12/2026, PL-24) y a Axia RH (RH-26) y pueden cambiar al registrarse.

**Uso:** una solicitud por folio. También documenta el horario temporal por emergencia familiar (COMP-TF 3.4) y el de 3.7. En esos casos el formato dice solo «horario temporal»: nunca imprime la causa. La parte C la firman las dos partes. La negativa se pone a disposición de la persona en su portal.

---

**SOLICITUD Y ACUERDO DE HORARIO [SI COMPLIANCE_TS_TIPO = Horario flexible]FLEXIBLE[FIN SI][SI COMPLIANCE_TS_TIPO = Horario temporal]TEMPORAL[FIN SI]**

{{PATRON_RAZON_SOCIAL}} · Folio: {{COMPLIANCE_TS_FOLIO}}

**A. Solicitud**

Nombre: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}} · Jefatura: {{PERSONA_JEFATURA}}

Fecha de la solicitud: {{COMPLIANCE_HIB_SOLICITUD_FECHA}}

[SI COMPLIANCE_TS_TIPO = Horario flexible]
Solicito este horario flexible: {{COMPLIANCE_HIB_SOLICITUD_HORARIO}}, del {{COMPLIANCE_HIB_SOLICITUD_INICIO}} al {{COMPLIANCE_TS_SOLICITUD_FIN}}.

Motivo (opcional; no escriba datos de salud ni de otras personas): {{COMPLIANCE_HIB_SOLICITUD_MOTIVO}}

☐ Prefiero que decida la dirección del área. No es necesario explicar por qué.
[FIN SI]
[SI COMPLIANCE_TS_TIPO = Horario temporal]
Solicito este horario temporal: {{COMPLIANCE_HIB_SOLICITUD_HORARIO}}, del {{COMPLIANCE_HIB_SOLICITUD_INICIO}} al {{COMPLIANCE_TS_SOLICITUD_FIN}}.
[FIN SI]

Firma de quien solicita: {{FIRMA_SELLO_TRAB}}

**B. Respuesta**

Fecha: {{COMPLIANCE_HIB_RESPUESTA_FECHA}} · Decide: {{COMPLIANCE_HIB_RESPUESTA_DECIDE}}[SI COMPLIANCE_TS_TIPO = Horario flexible] · Visto bueno de Recursos Humanos: {{COMPLIANCE_HIB_RESPUESTA_VOBO}}[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA = Autorizada]
Se autoriza lo solicitado.
[FIN SI]
[SI COMPLIANCE_HIB_RESPUESTA = Autorizada con ajustes]
Se autoriza con estos ajustes: {{COMPLIANCE_HIB_RESPUESTA_AJUSTES}}.[SI COMPLIANCE_TS_TIPO = Horario flexible] Razón: {{COMPLIANCE_HIB_RESPUESTA_MOTIVO}}.[FIN SI]
[FIN SI]
[SI COMPLIANCE_HIB_RESPUESTA = Negada y COMPLIANCE_TS_TIPO = Horario flexible]
No se autoriza, porque no se cumple este criterio de la política: {{COMPLIANCE_HIB_RESPUESTA_CRITERIO}}. Razón: {{COMPLIANCE_HIB_RESPUESTA_MOTIVO}}. Puede solicitarlo de nuevo a partir del {{COMPLIANCE_HIB_NUEVA_SOLICITUD_FECHA}}, o antes si cambian las circunstancias. Puede pedir a Recursos Humanos que se revise esta respuesta: la revisa una persona que no participó en ella y contesta por escrito dentro de los tres días hábiles siguientes.[SI CANAL_DENUNCIAS ≠ vacío] Si considera que fue discriminatoria o una represalia, puede denunciarlo por {{CANAL_DENUNCIAS}}.[FIN SI]
[FIN SI]
[SI COMPLIANCE_HIB_RESPUESTA = Negada y COMPLIANCE_TS_TIPO = Horario temporal]
No se autoriza este horario. Razón: {{COMPLIANCE_HIB_RESPUESTA_MOTIVO}}. Se le propone: {{COMPLIANCE_HIB_RESPUESTA_AJUSTES}}. Puede pedir a Recursos Humanos que revise hoy mismo esta respuesta.
[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Negada]
**C. Acuerdo**

Las partes acuerdan que, del {{COMPLIANCE_HIB_FLEX_INICIO}} al {{COMPLIANCE_HIB_FLEX_FIN}}, la Persona Trabajadora laborará en este horario: {{COMPLIANCE_HIB_FLEX_HORARIO}}. No cambian la duración ni el tipo de su jornada, sus pausas, sus días de descanso ni su salario.[SI COMPLIANCE_TS_TIPO = Horario flexible] Si este acuerdo se firma después de la fecha de inicio, el horario empieza al día siguiente de la última firma.[FIN SI][SI COMPLIANCE_TS_TIPO = Horario temporal] El horario rige desde que se autorizó, aunque este acuerdo se firme después.[FIN SI] Al terminar ese plazo vuelve a su horario pactado, salvo que se renueve.

Este acuerdo es temporal y no modifica su contrato. La Persona Trabajadora puede terminarlo cuando lo decida[SI COMPLIANCE_TS_TIPO = Horario flexible]; la Empresa, en los casos y con el aviso que señala la política de trabajo flexible[FIN SI].

La Persona Trabajadora declara que recibió y conoce la política de trabajo flexible, versión {{COMPLIANCE_TF_VERSION}}.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

La Persona Trabajadora: {{FIRMA_SELLO_TRAB}}

Por la Empresa: {{FIRMA_SELLO_EMPRESA}}
[FIN SI]

[Regla, no se imprime: la parte A la firma la persona al enviarla; si Recursos Humanos la registró en su nombre, en lugar de esa firma se imprime «Registrada por Recursos Humanos a petición de la persona»; la B la emite la Plataforma; la C la firman la persona y, por la Empresa, RH designado o el representante legal, que no puede ser quien capturó la respuesta. La negativa no requiere firma de la persona. En el horario temporal decide la jefatura o RH, sin visto bueno, y no procede la negativa en el caso de COMP-TF 3.7.]
