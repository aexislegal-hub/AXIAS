# Solicitud y acuerdo de horario flexible (COMP-TS)

Hilo «Separar política de trabajo flexible» de Axia Compliance, con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.0 · Estado: **aprobado por el usuario el 22/12/2026**.

**Origen:** corte 2, versión final, sección VII.2 (`axia-compliance/cortes/Corte - Política de trabajo flexible.md`, PR 136). El análisis, los escenarios, el impacto en el sistema y las decisiones TF1 a TF3 siguen en el corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Si se omiten apartados condicionados, el sistema renumera los siguientes y ajusta las remisiones. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 22/12/2026, PL-24) y a Axia RH (RH-26) y pueden cambiar al registrarse.

**Uso:** una solicitud por folio. También documenta el horario temporal por emergencia familiar (COMP-TF 3.4) y el de 3.7. En esos casos el formato dice solo «horario temporal»: nunca imprime la causa. La parte C la firman las dos partes. La negativa se pone a disposición de la persona en su portal.

---

**SOLICITUD Y ACUERDO DE HORARIO FLEXIBLE**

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

**B. Respuesta**

Fecha: {{COMPLIANCE_HIB_RESPUESTA_FECHA}} · Decide: {{COMPLIANCE_HIB_RESPUESTA_DECIDE}}[SI COMPLIANCE_TS_TIPO = Horario flexible] · Visto bueno de Recursos Humanos: {{COMPLIANCE_HIB_RESPUESTA_VOBO}}[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA = Autorizada]
Se autoriza lo solicitado.
[FIN SI]
[SI COMPLIANCE_HIB_RESPUESTA = Autorizada con ajustes]
Se autoriza con estos ajustes: {{COMPLIANCE_HIB_RESPUESTA_AJUSTES}}.
[FIN SI]
[SI COMPLIANCE_HIB_RESPUESTA = Negada]
No se autoriza, porque no se cumple este criterio de la política: {{COMPLIANCE_HIB_RESPUESTA_CRITERIO}}. Razón: {{COMPLIANCE_HIB_RESPUESTA_MOTIVO}}. Puede solicitarlo de nuevo a partir del {{COMPLIANCE_HIB_NUEVA_SOLICITUD_FECHA}}, o antes si cambian las circunstancias. Puede pedir a Recursos Humanos que revise esta respuesta.
[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Negada]
**C. Acuerdo**

Las partes acuerdan que, del {{COMPLIANCE_HIB_FLEX_INICIO}} al {{COMPLIANCE_HIB_FLEX_FIN}}, la Persona Trabajadora laborará en este horario: {{COMPLIANCE_HIB_FLEX_HORARIO}}. No cambian la duración de su jornada, sus pausas, sus días de descanso ni su salario. Al terminar ese plazo vuelve a su horario pactado, salvo que se renueve.

Este acuerdo es temporal y no modifica su contrato. La Persona Trabajadora puede terminarlo cuando lo decida; la Empresa, en los casos y con el aviso que señala la política de trabajo flexible.

La Persona Trabajadora declara que recibió y conoce la política de trabajo flexible, versión {{COMPLIANCE_TF_VERSION}}.
[FIN SI]

{{FIRMA_SELLO_TRAB}} [SI COMPLIANCE_HIB_RESPUESTA ≠ Negada]{{FIRMA_SELLO_EMPRESA}}[FIN SI]

[Regla, no se imprime: la parte A la firma la persona al enviarla; la B la emite la Plataforma; la C la firman las dos partes. La negativa no requiere firma de la persona. En el horario temporal decide la jefatura o RH, sin visto bueno, y no procede la negativa en el caso de COMP-TF 3.7.]
