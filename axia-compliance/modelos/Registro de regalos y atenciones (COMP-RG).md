# Registro de regalos y atenciones (COMP-RG)

Hilo 8 de Axia Compliance (código de ética y anticorrupción), con autorización del Cerebro de Axia Compliance · 18/12/2026 · Versión 1.1 (25/12/2026) · Estado: **aprobado por el usuario en revisión final el 18/12/2026**; v1.1, **definitiva** por decisión del usuario (25/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 186).

**Cambios de la v1.1 (25/12/2026, Nota de Cerebro; revisión final; ajuste a COMP-AN v1.3):** cuatro trámites, con las dos solicitudes previas; qué es; qué hay en curso; si lo pidió y si fue a cambio de algo; «No sé» en el valor (EI2); decisión según el caso y según quien registra; atención que ya ocurrió; carta completa y su variante para la donación. Análisis: `axia-compliance/cortes/Corte - Revisión final de los formatos de integridad.md`.

**Origen:** corte 3, versión final, del hilo 8, sección X (`axia-compliance/cortes/Corte - Código de ética y política de integridad y anticorrupción.md`, PR 33). El análisis, los escenarios, el impacto en el sistema y las decisiones B1 a B7 siguen en el corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes en cursiva no se imprimen. Los nombres de variables nuevas se piden a Axia Plataforma (PL-15, 18/12/2026) y pueden cambiar al registrarse.

**Folio:** tipo COMP-RG (pedido a Axia Plataforma, PL-15). **Cuándo:** dentro de los tres días hábiles siguientes a recibir o dar un regalo o atención por encima del umbral, o cualquiera del numeral 5.2 de COMP-AN (B4); y antes, si es una solicitud para dar por encima del umbral o para aceptar un viaje u hospedaje. **Decide:** según COMP-AN 5.4 b).

---

**REGISTRO DE REGALOS Y ATENCIONES**

Folio {{DOC_FOLIO}} · Fecha del registro: {{COMPLIANCE_RG_FECHA}}

| Campo | Dato |
|---|---|
| Persona que registra | {{TRAB_NOMBRE}}, {{PUESTO}} |
| Trámite | ☐ Recibido ☐ Dado ☐ Solicitud para dar algo que pasa del umbral ☐ Solicitud para aceptar un viaje u hospedaje |
| Qué es | ☐ Objeto ☐ Comida de trabajo ☐ Otra atención o evento ☐ Viaje u hospedaje ☐ Efectivo, vale, tarjeta de regalo o transferencia |
| Fecha en que se recibió o se dio, o fecha propuesta | |
| De quién o para quién (persona y organización) | |
| ¿Es servidor público? | ☐ Sí ☐ No |
| Relación con la Empresa | ☐ Cliente ☐ Proveedor ☐ Otro: ____ |
| ¿Hay algo en curso con esa persona u organización en lo que usted interviene? | ☐ No ☐ Negociación ☐ Concurso ☐ Auditoría ☐ Inspección ☐ Otra decisión: ____ |
| [SI COMPLIANCE_RG_TRAMITE = Recibido]¿Usted lo pidió? | ☐ Sí ☐ No[FIN SI] |
| ¿Se dio u ofreció a cambio de una decisión o de un trato preferente? | ☐ Sí ☐ No |
| Descripción y ocasión o motivo de trabajo | |
| Valor estimado (por persona, si es una atención) | $ ____ ☐ No sé · Umbral vigente: {{COMPLIANCE_REGALOS_UMBRAL_PESOS}} · Suma de doce meses con la misma fuente: {{COMPLIANCE_RG_ACUMULADO}} |
| [SI COMPLIANCE_RG_TRAMITE = Recibido]¿Dónde está ahora? | ☐ Entregado a Recursos Humanos ☐ Lo resguardo yo ☐ Ya se devolvió ☐ No es posible devolverlo ☐ Fue una atención que ya ocurrió[FIN SI] |

Si viene de un servidor público o se dio a cambio de algo, repórtelo también por {{CANAL_DENUNCIAS}}. Los datos se tratan conforme al aviso de privacidad para personas trabajadoras.

**Decisión**

[SI COMPLIANCE_RG_CLASIFICACION = Bajo umbral]No pasa del umbral: no requiere trámite.[FIN SI]

[SI COMPLIANCE_RG_CLASIFICACION = Prohibido y COMPLIANCE_RG_TRAMITE = Recibido]La política no permite aceptarlo: ☐ Se devuelve ☐ No es posible devolverlo; se entrega a Recursos Humanos para donarlo.[FIN SI]

[SI COMPLIANCE_RG_CLASIFICACION = Sobre umbral y COMPLIANCE_RG_TRAMITE = Recibido]☐ Devolver ☐ Compartir en el área ☐ Donar a ____ ☐ Conservar (motivo: ____) ☐ Se toma nota de la atención que ya ocurrió (motivo: ____).[FIN SI]

[SI COMPLIANCE_RG_CLASIFICACION = Sobre umbral y COMPLIANCE_RG_TRAMITE = Dado]Autorización previa: ☐ Sí, folio ____ ☐ No. Si no la hubo, lo revisa {{COMPLIANCE_RG_RESUELVE}}.[FIN SI]

[SI COMPLIANCE_RG_CLASIFICACION = Prohibido y COMPLIANCE_RG_TRAMITE = Dado]La política no permite darlo. Lo revisa {{COMPLIANCE_RG_RESUELVE}}.[FIN SI]

[SI COMPLIANCE_RG_CLASIFICACION = Sobre umbral y COMPLIANCE_RG_TRAMITE = Solicitud para dar o Solicitud de viaje]☐ Se autoriza ☐ No se autoriza (motivo: ____).[FIN SI]

[SI COMPLIANCE_RG_CLASIFICACION = Sobre umbral y COMPLIANCE_RG_TRAMITE ≠ Dado]
Decidió: {{COMPLIANCE_RG_RESUELVE}} · Fecha: ____ · Constancia: ____
[FIN SI]

[SI COMPLIANCE_RG_DECISION = Devolver o Entregado para donar]
#### Carta para quien envió el regalo

Fecha: ____ · Para: {{COMPLIANCE_RG_FUENTE}}

[SI COMPLIANCE_RG_DECISION = Devolver]«Agradecemos su atención. Conforme a nuestra política de integridad y anticorrupción, no podemos aceptar este regalo y se lo devolvemos con aprecio. Esto no afecta en nada nuestra relación.»[FIN SI][SI COMPLIANCE_RG_DECISION = Entregado para donar]«Agradecemos su atención. Conforme a nuestra política de integridad y anticorrupción, no podemos aceptar este regalo. Como no es posible devolverlo, lo donaremos. Le pedimos no enviarnos otros. Esto no afecta en nada nuestra relación.»[FIN SI]

Por {{PATRON_RAZON_SOCIAL}}: ______________________
[FIN SI]

*[Notas de redacción, no se imprimen: (1) Con COMPLIANCE_RG_CLASIFICACION = Prohibido, la plataforma no ofrece «Conservar» ni «Compartir» y muestra la regla del numeral 5.2 de COMP-AN. (2) Una solicitud Prohibida no se puede enviar. (3) «¿Usted lo pidió?» sirve para la última regla de COMP-AN 5.6: no hay falta si no se pidió, se registró a tiempo y se devolvió o se entregó. (4) Una comida o un evento que ya ocurrió no se puede devolver ni donar; tomar nota, con motivo, es la forma de «conservar» del numeral 5.4 b). (5) Quién decide (COMPLIANCE_RG_RESUELVE) lo asigna el sistema: Recursos Humanos; el Comité, si pasa del doble del umbral o si quien registra es de Recursos Humanos; quien indica COMP-AN 6.5, si es la Dirección. (6) La carta la firma quien recibió el regalo o Recursos Humanos. (7) Las opciones de la decisión son las que deje la configuración de la Empresa; «Devolver» siempre queda.]*
