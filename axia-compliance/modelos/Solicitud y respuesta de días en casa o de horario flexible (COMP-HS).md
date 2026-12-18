# Solicitud y respuesta de días en casa o de horario flexible (COMP-HS)

Hilo 6 de Axia Compliance (trabajo híbrido y jornada flexible), con autorización del Cerebro de Axia Compliance · 16/12/2026 · Versión 1.0 · Estado: **aprobado por el usuario en revisión final el 16/12/2026**.

**Origen:** corte 3, versión final, del hilo 6, sección VII.2 (`axia-compliance/cortes/Corte - Política de trabajo híbrido y jornada flexible.md`, PR 24). El análisis, los escenarios, el impacto en el sistema y las decisiones H1 a H6 siguen en el corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 16/12/2026, PL-12) y pueden cambiar al registrarse.

**Uso:** una solicitud por folio; la parte A la firma la persona al enviarla, la B la emite la Plataforma y la C (acuerdo de horario flexible) la firman ambas partes. La negativa se pone a disposición de la persona en su portal. Los días en casa autorizados se formalizan después por convenio (módulo 5 de Axia RH).

---

**SOLICITUD Y RESPUESTA DE DÍAS EN CASA O DE HORARIO FLEXIBLE**

Folio {{COMPLIANCE_HIB_FOLIO}}

**A. Solicitud**

Nombre: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}} · Jefatura: {{PERSONA_JEFATURA}}
Fecha de la solicitud: {{COMPLIANCE_HIB_SOLICITUD_FECHA}}

Solicito:
[SI COMPLIANCE_HIB_SOLICITUD_TIPO contiene Días en casa]- Días en casa: {{COMPLIANCE_HIB_SOLICITUD_DIAS}}, a partir del {{COMPLIANCE_HIB_SOLICITUD_INICIO}}. Lugar: {{COMPLIANCE_HIB_SOLICITUD_LUGAR}}.[FIN SI]
[SI COMPLIANCE_HIB_SOLICITUD_TIPO contiene Horario flexible]- Horario flexible: {{COMPLIANCE_HIB_SOLICITUD_HORARIO}}, a partir del {{COMPLIANCE_HIB_SOLICITUD_INICIO}}.[FIN SI]

Motivo (opcional): {{COMPLIANCE_HIB_SOLICITUD_MOTIVO}}

[SI COMPLIANCE_HIB_SOLICITUD_TIPO contiene Días en casa]Declaro que el lugar donde trabajaré tiene iluminación, ventilación, instalación eléctrica en buen estado y conexión suficiente para mi trabajo.[FIN SI]

**B. Respuesta**

Fecha de la respuesta: {{COMPLIANCE_HIB_RESPUESTA_FECHA}} · Decide: {{COMPLIANCE_HIB_RESPUESTA_DECIDE}} · Visto bueno de Recursos Humanos: {{COMPLIANCE_HIB_RESPUESTA_VOBO}}

[SI COMPLIANCE_HIB_RESPUESTA = Autorizada]Se autoriza lo solicitado.[FIN SI]
[SI COMPLIANCE_HIB_RESPUESTA = Autorizada con ajustes]Se autoriza con estos ajustes: {{COMPLIANCE_HIB_RESPUESTA_AJUSTES}}.[FIN SI]
[SI COMPLIANCE_HIB_RESPUESTA = Negada]No se autoriza, porque no se cumple este criterio de la política: {{COMPLIANCE_HIB_RESPUESTA_CRITERIO}}. Explicación: {{COMPLIANCE_HIB_RESPUESTA_MOTIVO}}. Puede solicitarlo de nuevo a partir del {{COMPLIANCE_HIB_NUEVA_SOLICITUD_FECHA}}, o antes si cambian las circunstancias. Puede pedir a Recursos Humanos que revise esta respuesta.[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Negada Y COMPLIANCE_HIB_SOLICITUD_TIPO contiene Días en casa]Los días en casa inician cuando se firme el convenio correspondiente y, en su caso, la carta responsiva.[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Negada Y COMPLIANCE_HIB_SOLICITUD_TIPO contiene Horario flexible]
**C. Acuerdo de horario flexible**

Las partes acuerdan que, del {{COMPLIANCE_HIB_FLEX_INICIO}} al {{COMPLIANCE_HIB_FLEX_FIN}}, la Persona Trabajadora laborará en este horario: {{COMPLIANCE_HIB_FLEX_HORARIO}}. Su jornada, sus pausas, su tipo de jornada y sus días de descanso no cambian. Al terminar ese plazo vuelve a su horario pactado, salvo que se renueve. Este acuerdo es temporal y no modifica su contrato. Cualquiera de las partes puede darlo por terminado antes conforme a la política de trabajo híbrido y jornada flexible.
[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Negada]La Persona Trabajadora declara que recibió y conoce la política de trabajo híbrido y jornada flexible, versión {{COMPLIANCE_HIB_VERSION}}.[FIN SI]

{{FIRMA_SELLO_TRAB}} [SI COMPLIANCE_HIB_RESPUESTA ≠ Negada]{{FIRMA_SELLO_EMPRESA}}[FIN SI]

[Regla, no se imprime: la parte A la firma la persona al enviarla; la parte B la emite la Plataforma con el nombre de quien decide; la parte C y la declaración de la política requieren firma de ambas partes. La negativa no requiere firma de la persona: se pone a su disposición en el portal.]
