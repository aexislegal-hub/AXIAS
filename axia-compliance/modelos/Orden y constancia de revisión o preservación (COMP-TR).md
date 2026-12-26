# Orden y constancia de revisión o preservación de herramientas digitales (COMP-TR)

Hilo 3 de Axia Compliance (tecnologías de la información), con autorización del Cerebro de Axia Compliance · 15/12/2026 · Versión 1.1 (25/12/2026) · Estado: **aprobado por el usuario en revisión final el 15/12/2026**; la 1.0.1, aceptada por el usuario el 23/12/2026 (revisión cruzada), solo cambia la regla de generación; v1.1, **definitiva** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 202).

**Cambios de la v1.1 (25/12/2026, Nota de Cerebro; revisión final; ajuste a COMP-TI v1.2):** tipo «Consulta de registros de actividad» (9.5); orden de origen, acuse de la política y fecha límite; quién ejecuta, en la orden; declaración propia en el caso e), porque quien autoriza no conoce los hechos; la preservación dice dónde queda la copia, en lugar de «no conserva copia»; las líneas que no aplican no se imprimen; el aviso, conforme al 10.10. Variables nuevas: COMPLIANCE_TR_ACUSE, COMPLIANCE_TR_FECHA_LIMITE y COMPLIANCE_TR_RESGUARDO. Análisis: `axia-compliance/cortes/Corte - Revisión final de la política de tecnologías de la información.md`.

**Origen:** corte 3, versión final, del hilo 3, sección VII.2 (`axia-compliance/cortes/Corte - Política de tecnologías de la información.md`, PR 13). El análisis, los escenarios, el impacto en el sistema y las decisiones T1 a T5 siguen en el corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 15/12/2026, PL-5) y pueden cambiar al registrarse.

**Folio:** tipo COMP-TR (pedido a Axia Plataforma). **Firmas:** parte B, una de las personas del apartado 2.2 de COMP-TI o, si ambas tienen conflicto, el representante legal o el tercero que se contrate (COMP-TI 10.2); parte C, quien ejecuta. La persona trabajadora no lo firma. **Ruta de denuncias (decisión T3):** la parte A la llena la persona investigadora en el expediente de AEXIS; quien autoriza ve solo folio, persona, herramientas, periodo y criterios; el resultado va solo al expediente de AEXIS.

---

[Regla de generación: formulario de la plataforma; folio COMP-TR. La parte A la llena quien solicita; la B, quien autoriza; la C, quien ejecuta. En el caso e) la parte A la llena la persona investigadora en el expediente de AEXIS y la plataforma muestra a quien autoriza solo el folio, la persona cuyas herramientas se revisan, su acuse, las herramientas, el periodo, los criterios y la fecha límite. El aviso de otros hechos (COMP-TI 10.11) se registra en la plataforma y no se imprime: la persona puede consultar esta constancia.]

**ORDEN Y CONSTANCIA DE REVISIÓN O PRESERVACIÓN DE HERRAMIENTAS DIGITALES**

Folio {{DOC_FOLIO}}[SI COMPLIANCE_TR_ORDEN_ORIGEN ≠ vacío] · Deriva de la orden {{COMPLIANCE_TR_ORDEN_ORIGEN}}[FIN SI]

**A. Solicitud**
- Tipo: ☐ Preservación ☐ Revisión ☐ Consulta de registros de actividad (política, 9.5)
- Caso (política, 10.1): ☐ a) Incidente ☐ b) Continuidad ☐ c) Requerimiento de autoridad ☐ d) Indicios de incumplimiento ☐ e) Denuncia[SI COMPLIANCE_TR_CASO = e], folio {{COMPLIANCE_TR_FOLIO_CANAL}}[FIN SI]
[SI COMPLIANCE_TR_CASO ≠ e]
- Motivo concreto: {{COMPLIANCE_TR_MOTIVO}}
[FIN SI]
- Persona cuyas herramientas se revisan o preservan: {{COMPLIANCE_TR_PERSONA}}
- Su acuse de la política: {{COMPLIANCE_TR_ACUSE}}
- Herramientas: {{COMPLIANCE_TR_HERRAMIENTAS}}
- Periodo: del {{COMPLIANCE_TR_PERIODO_INICIO}} al {{COMPLIANCE_TR_PERIODO_FIN}}
[SI COMPLIANCE_TR_TIPO ≠ Preservación]
- Criterios de búsqueda: {{COMPLIANCE_TR_CRITERIOS}}
- Entrega del resultado a: {{COMPLIANCE_TR_ENTREGA_A}}
[FIN SI]
[SI COMPLIANCE_TR_FECHA_LIMITE ≠ vacío]
- Se necesita a más tardar el: {{COMPLIANCE_TR_FECHA_LIMITE}}
[FIN SI]
- Solicita: {{COMPLIANCE_TR_SOLICITA}} · Fecha: {{COMPLIANCE_TR_SOLICITUD_FECHA}}
[SI COMPLIANCE_TR_CASO = e]
Quien solicita declara que lo pedido es lo necesario para la investigación.
[FIN SI]

**B. Orden**
[SI COMPLIANCE_TR_CASO ≠ e]
Declaro que no soy jefatura inmediata de la persona señalada, que no tengo relación con los hechos y que el alcance solicitado es proporcional a su motivo.
[FIN SI]
[SI COMPLIANCE_TR_CASO = e]
Declaro que no soy jefatura inmediata de la persona señalada ni tengo con ella una relación que afecte mi imparcialidad, que no conozco los hechos de la denuncia y que la solicitud está completa.
[FIN SI]
☐ Autorizo ☐ Autorizo con este alcance reducido: {{COMPLIANCE_TR_ALCANCE_AJUSTADO}} ☐ No autorizo, por: {{COMPLIANCE_TR_NEGATIVA_MOTIVO}}
Ejecuta: {{COMPLIANCE_TR_EJECUTA}}
Ordena: {{COMPLIANCE_TR_AUTORIZA}} · Fecha y hora: {{COMPLIANCE_TR_ORDEN_FECHA}} · {{FIRMA_SELLO_EMPRESA}}

**C. Constancia de ejecución**
- Ejecutó: {{COMPLIANCE_TR_EJECUTA}} · Inicio: {{COMPLIANCE_TR_EJECUCION_INICIO}} · Fin: {{COMPLIANCE_TR_EJECUCION_FIN}}
- Medio de acceso: facultades de administración de la Empresa, sin usar la contraseña de la persona.
- Qué se revisó o preservó: {{COMPLIANCE_TR_DESCRIPCION}}
[SI COMPLIANCE_TR_TIPO = Preservación]
- La información se guardó sin leerla. Queda en resguardo en: {{COMPLIANCE_TR_RESGUARDO}} · Valor de integridad: {{COMPLIANCE_TR_HASH}}
[FIN SI]
[SI COMPLIANCE_TR_TIPO ≠ Preservación]
- Resultado: {{COMPLIANCE_TR_RESULTADO}} · Valor de integridad: {{COMPLIANCE_TR_HASH}}
- Se apartaron sin leer {{COMPLIANCE_TR_EXCLUIDOS_PROTEGIDOS}} comunicaciones de las previstas en el apartado 10.6 y {{COMPLIANCE_TR_EXCLUIDOS_PERSONALES}} de contenido personal (10.7).
- Entregado a: {{COMPLIANCE_TR_ENTREGA_A}} · Fecha y hora: {{COMPLIANCE_TR_ENTREGA_FECHA}}. Quien ejecuta no conserva copia del resultado[SI COMPLIANCE_TR_CASO = e] ni informa a la Empresa de él[FIN SI].
[FIN SI]
[SI COMPLIANCE_TR_TIPO ≠ Preservación y COMPLIANCE_TR_CASO ≠ e]
- Aviso a la persona (10.10): {{COMPLIANCE_TR_AVISO_FECHA}} ☐ Diferido por: {{COMPLIANCE_TR_AVISO_DIFERIDO}}
[FIN SI]
[SI COMPLIANCE_TR_TIPO ≠ Preservación y COMPLIANCE_TR_CASO = e]
- El aviso a la persona lo decide quien investiga la denuncia (10.10).
[FIN SI]
Firma de quien ejecuta: {{FIRMA_SELLO_EJECUTA}}
