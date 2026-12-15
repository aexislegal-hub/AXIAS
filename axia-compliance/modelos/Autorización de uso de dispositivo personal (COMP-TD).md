# Autorización de uso de dispositivo personal (COMP-TD)

Hilo 3 de Axia Compliance (tecnologías de la información), con autorización del Cerebro de Axia Compliance · 15/12/2026 · Versión 1.0 · Estado: **aprobado por el usuario en revisión final el 15/12/2026**.

**Origen:** corte 3, versión final, del hilo 3, sección VII.3 (`axia-compliance/cortes/Corte - Política de tecnologías de la información.md`, PR 13). El análisis, los escenarios, el impacto en el sistema y las decisiones T1 a T5 siguen en el corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 15/12/2026, PL-5) y pueden cambiar al registrarse.

**Folio:** tipo COMP-TD (pedido a Axia Plataforma). **Solo se genera** con COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES distinto de «No se permiten» (decisión T2: por omisión «No se permiten» hasta que la Empresa confirme la herramienta de gestión; entonces, «Con perfil de trabajo»). Es voluntaria; la persona la revoca en su portal.

---

[Regla de generación: solo con COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES ≠ No se permiten. La solicita la persona en su portal; folio COMP-TD; firma la persona y {{COMPLIANCE_TIC_RESPONSABLE}}. Se revoca por la persona en el portal, con fecha.]

**AUTORIZACIÓN DE USO DE DISPOSITIVO PERSONAL**

Folio {{DOC_FOLIO}}

| Concepto | Dato |
|---|---|
| Persona trabajadora | {{TRAB_NOMBRE}} · {{PUESTO}} |
| Dispositivo | {{COMPLIANCE_TD_DISPOSITIVO}} |
| Herramientas a las que accede | {{COMPLIANCE_TD_HERRAMIENTAS}} |
| Forma de acceso | [SI COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES = Con perfil de trabajo]Perfil de trabajo[FIN SI][SI COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES = Solo navegador]Solo navegador[FIN SI] |

1. Solicito usar mi dispositivo personal para acceder a las herramientas señaladas. Lo hago de forma voluntaria; sé que no estoy obligada u obligado a hacerlo y que puedo retirar esta autorización en cualquier momento desde mi portal, sin consecuencia alguna.
2. La Empresa me autoriza en los términos del apartado 7 de la política de uso de tecnologías de la información y protección de datos[SI COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES = Con perfil de trabajo]: la información de la Empresa queda solo en el perfil de trabajo; la Empresa solo ve el estado de seguridad de ese perfil y nunca mi información personal ni la ubicación del dispositivo; y en caso de pérdida, robo, retiro de esta autorización o terminación de la relación, la Empresa borra solo el perfil de trabajo[FIN SI][SI COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES = Solo navegador]: accedo solo por el navegador, sin descargar información de la Empresa, y la Empresa puede cerrar a distancia las sesiones abiertas sin acceder al dispositivo[FIN SI].
3. Reportaré de inmediato la pérdida o el robo del dispositivo por {{COMPLIANCE_TIC_INCIDENTES_MEDIO}}.

{{LUGAR_FIRMA}}, {{FECHA_FIRMA}}
La persona trabajadora: {{FIRMA_SELLO_TRAB}} · Por la Empresa: {{FIRMA_SELLO_EMPRESA}}
