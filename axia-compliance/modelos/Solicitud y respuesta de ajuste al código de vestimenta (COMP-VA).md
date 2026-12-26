# Solicitud y respuesta de ajuste al código de vestimenta (COMP-VA)

Hilo 9 de Axia Compliance (políticas organizacionales), con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.1 (26/12/2026) · Estado: v1.0, aprobada por el usuario el 22/12/2026; v1.1, **definitiva** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 207).

**Cambios de la v1.1 (26/12/2026, Nota de Cerebro; revisión final):** folio; consentimiento expreso para los datos sensibles; uso del ajuste mientras se responde; causas de la negativa y alternativas revisadas (COMP-VS 8.4); recibir no es estar de acuerdo, y dónde presentar una queja. Las solicitudes ya presentadas siguen vigentes. Análisis: `axia-compliance/cortes/Corte - Revisión final del código de vestimenta.md`.

**Origen:** corte 3, versión final, del hilo 9, sección VII.2 (`axia-compliance/cortes/Corte - Código de vestimenta.md`, PR 124). Formato del apartado 8 de COMP-VS.

**Convenciones:** las de COMP-VS. Variables nuevas pedidas a Axia Plataforma (PL-17).

---

**SOLICITUD DE AJUSTE AL CÓDIGO DE VESTIMENTA**

{{PATRON_RAZON_SOCIAL}} · Folio: {{DOC_FOLIO}}

**Datos de la persona trabajadora**
Nombre: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}}

**Solicitud**
Motivo (marque uno): ☐ Religión ☐ Salud ☐ Embarazo o lactancia ☐ Discapacidad ☐ Identidad o expresión de género ☐ Origen étnico o cultural
Ajuste que solicito (describa la prenda o el detalle, no su condición): {{COMPLIANCE_VA_AJUSTE}}
Duración: ☐ Temporal, hasta el {{COMPLIANCE_VA_HASTA}} ☐ Permanente
[SI COMPLIANCE_VA_MOTIVO = Salud]Adjunto constancia médica que indica la necesidad y su duración, sin diagnóstico.[FIN SI]

Mientras recibo la respuesta puedo usar el ajuste, salvo que choque con una regla de seguridad o higiene. Si cambian mis tareas, un ajuste permanente puede revisarse.

Los datos se tratan conforme al aviso de privacidad para personas trabajadoras. Con mi firma acepto de forma expresa que Recursos Humanos use el motivo y, en su caso, la constancia médica, que son datos sensibles, solo para atender esta solicitud.

Fecha de solicitud: {{COMPLIANCE_VA_FECHA_SOLICITUD}} · Firma: {{FIRMA_SELLO_TRAB}}

**Respuesta de Recursos Humanos**
☐ Autorizado como se solicitó
☐ Autorizado con esta alternativa: {{COMPLIANCE_VA_ALTERNATIVA}}
☐ No autorizado, porque no hay alternativa y el ajuste: ☐ choca con una regla de seguridad o higiene ☐ afecta derechos de otras personas ☐ impone una carga desproporcionada
[SI COMPLIANCE_VA_ESTADO = No autorizado]Explicación: {{COMPLIANCE_VA_MOTIVO_NEGATIVA}}
Alternativas que se revisaron: {{COMPLIANCE_VA_ALTERNATIVAS_REVISADAS}}[FIN SI]

Fecha de respuesta: {{COMPLIANCE_VA_FECHA_RESPUESTA}} · Por Recursos Humanos: {{COMPLIANCE_VA_RESPONDE}} · {{FIRMA_SELLO_EMPRESA}}
Recibí la respuesta: {{FIRMA_SELLO_TRAB}}

El motivo de esta solicitud es confidencial. La jefatura solo conoce el ajuste. Firmar de recibido no significa estar de acuerdo con la respuesta. Quien no esté de acuerdo puede presentar una queja[SI CANAL_DENUNCIAS ≠ vacío] por {{CANAL_DENUNCIAS}}[FIN SI], sin represalias.

[Notas de diseño, no se imprimen: la Plataforma valida la respuesta dentro de COMPLIANCE_VS_DIAS_RESPUESTA_AJUSTE días hábiles y avisa a RH un día antes del vencimiento; «No autorizado» exige la causa (COMPLIANCE_VA_CAUSA_NEGATIVA), la explicación y las alternativas revisadas (v1.1); la firma de la solicitud, o la aceptación en pantalla, es el consentimiento (LFPDPPP, art. 8); si la persona no firma de recibido, la respuesta vale igual y queda la constancia de notificación; el motivo y la constancia médica solo los ven RH y la persona; la jefatura ve el ajuste y su vigencia; el ajuste temporal vence solo y avisa a la persona 5 días antes. TRAB_NOMBRE, PUESTO, AREA, FIRMA_SELLO_TRAB y FIRMA_SELLO_EMPRESA son los que usa COMP-HS.]
