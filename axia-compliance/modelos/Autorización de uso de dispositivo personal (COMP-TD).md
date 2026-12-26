# Autorización de uso de dispositivo personal (COMP-TD)

Hilo 3 de Axia Compliance (tecnologías de la información), con autorización del Cerebro de Axia Compliance · 15/12/2026 · Versión 1.1 (25/12/2026) · Estado: **aprobado por el usuario en revisión final el 15/12/2026** (v1.0); v1.1, **definitiva** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 202).

**Cambios de la v1.1 (25/12/2026, Nota de Cerebro; revisión final):** puntos 4 a 6, nuevos: el acceso no obliga a trabajar fuera de la jornada; vigencia y retiro, también por la Empresa; datos técnicos conforme al aviso de privacidad. Sin variables nuevas. Las autorizaciones firmadas siguen vigentes. Análisis: `axia-compliance/cortes/Corte - Revisión final de la política de tecnologías de la información.md`.

**Origen:** corte 3, versión final, del hilo 3, sección VII.3 (`axia-compliance/cortes/Corte - Política de tecnologías de la información.md`, PR 13). El análisis, los escenarios, el impacto en el sistema y las decisiones T1 a T5 siguen en el corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 15/12/2026, PL-5) y pueden cambiar al registrarse.

**Folio:** tipo COMP-TD (pedido a Axia Plataforma). **Solo se genera** con COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES distinto de «No se permiten» (decisión T2: por omisión «No se permiten» hasta que la Empresa confirme la herramienta de gestión; entonces, «Con perfil de trabajo»). Es voluntaria; la persona la revoca en su portal. **Negativa a firmar:** no lleva constancia con testigos; sin las dos firmas no hay autorización ni acceso, y negarse no tiene consecuencias (COMP-TI 7.1).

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
4. Tener este acceso no me obliga a atender asuntos de trabajo fuera de mi jornada.
5. Esta autorización vale hasta que la Empresa o yo la retiremos, o hasta que termine la relación de trabajo. Si la retira la Empresa, me avisa. Mientras siga trabajando en ella, la Empresa me da la herramienta que necesite o deja de pedirme ese acceso.
6. Los datos técnicos que la Empresa conoce del dispositivo se tratan conforme al aviso de privacidad para personas trabajadoras.

{{LUGAR_FIRMA}}, {{FECHA_FIRMA}}
La persona trabajadora: {{FIRMA_SELLO_TRAB}} · Por la Empresa: {{FIRMA_SELLO_EMPRESA}}
