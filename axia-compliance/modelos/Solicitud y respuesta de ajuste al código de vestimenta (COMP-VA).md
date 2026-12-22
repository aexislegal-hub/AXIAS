# Solicitud y respuesta de ajuste al código de vestimenta (COMP-VA)

Hilo 9 de Axia Compliance (políticas organizacionales), con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.0 · Estado: **aprobado por el usuario en revisión final el 22/12/2026**.

**Origen:** corte 3, versión final, del hilo 9, sección VII.2 (`axia-compliance/cortes/Corte - Código de vestimenta.md`, PR 124). Formato del apartado 8 de COMP-VS.

**Convenciones:** las de COMP-VS. Variables nuevas pedidas a Axia Plataforma (PL-17).

---

**SOLICITUD DE AJUSTE AL CÓDIGO DE VESTIMENTA**

{{PATRON_RAZON_SOCIAL}}

**Datos de la persona trabajadora**
Nombre: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}}

**Solicitud**
Motivo (marque uno): ☐ Religión ☐ Salud ☐ Embarazo o lactancia ☐ Discapacidad ☐ Identidad o expresión de género ☐ Origen étnico o cultural
Ajuste que solicito: {{COMPLIANCE_VA_AJUSTE}}
Duración: ☐ Temporal, hasta el {{COMPLIANCE_VA_HASTA}} ☐ Permanente
[SI COMPLIANCE_VA_MOTIVO = Salud]Adjunto constancia médica que indica la necesidad y su duración, sin diagnóstico.[FIN SI]

Fecha de solicitud: {{COMPLIANCE_VA_FECHA_SOLICITUD}} · Firma: {{FIRMA_SELLO_TRAB}}

**Respuesta de Recursos Humanos**
☐ Autorizado como se solicitó
☐ Autorizado con esta alternativa: {{COMPLIANCE_VA_ALTERNATIVA}}
☐ No autorizado, porque choca con esta regla de seguridad o higiene y no existe una alternativa segura: {{COMPLIANCE_VA_MOTIVO_NEGATIVA}}

Fecha de respuesta: {{COMPLIANCE_VA_FECHA_RESPUESTA}} · Por Recursos Humanos: {{COMPLIANCE_VA_RESPONDE}} · {{FIRMA_SELLO_EMPRESA}}
Recibí la respuesta: {{FIRMA_SELLO_TRAB}}

El motivo de esta solicitud es confidencial. La jefatura solo conoce el ajuste autorizado.

[Notas de diseño, no se imprimen: la Plataforma valida la respuesta dentro de COMPLIANCE_VS_DIAS_RESPUESTA_AJUSTE días hábiles y avisa a RH un día antes del vencimiento; «No autorizado» exige el campo de motivo; el motivo y la constancia médica solo los ven RH y la persona; la jefatura ve el ajuste y su vigencia; el ajuste temporal vence solo y avisa a la persona 5 días antes. TRAB_NOMBRE, PUESTO, AREA, FIRMA_SELLO_TRAB y FIRMA_SELLO_EMPRESA son los que usa COMP-HS.]
