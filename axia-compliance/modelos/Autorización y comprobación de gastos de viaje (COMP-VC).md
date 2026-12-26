# Autorización y comprobación de gastos de viaje (COMP-VC)

Hilo 12 de Axia Compliance (políticas organizacionales), con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.1 (26/12/2026) · Estado: **definitivo** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 210). Aprobadas antes: v1.0 y v1.0.1, el 22/12/2026 (PR 131 y PR 142).

**Cambios de la v1.1 (26/12/2026, Nota de Cerebro; revisión final):** los datos de la persona salen siempre, también en traslados y días en casa; parte C, nueva, para la revisión de la Empresa, que ya no queda antes de la firma de la persona; el compromiso de devolver solo se imprime si se entregan recursos; urgencia, kilómetros, efectivo retirado con la tarjeta, periodo, quién ordenó cada traslado, quién confirma el trabajo y quién aprueba un exceso; el vehículo propio, solo donde se permite. Análisis: `cortes/Corte - Revisión final de viáticos y traslados.md`.

**Cambio de la v1.0.1 (EV2, aprobado por el usuario el 22/12/2026):** quien autoriza y quien revisa aprueban con su usuario. El formato imprime «Aprobado en el sistema el {fecha y hora}» en lugar de la firma de la Empresa; en papel, su firma autógrafa. Ningún otro texto cambia. Reglas: `especificaciones/Política de viáticos y traslados - Especificación para programación.md`, 5.2, 11.1 y 12.3.

**Origen:** corte 4, versión final, del hilo 12, sección VII.2 (`axia-compliance/cortes/Corte - Política de viáticos y traslados.md`, PR 131). Formato del 2.1 y del 7.1 de COMP-VT: la parte A se firma antes de salir; la parte B, al regresar; la parte C la llena la Empresa al revisar.

**Convenciones:** las de COMP-VT. Variables pedidas a Axia Plataforma (PL-21, PL-28 y PL-55).

---

[Sin carátula ni anexos. Folio automático. Los traslados y los días en casa no usan la parte A: se comprueban con las partes B y C, que entonces se imprimen sin letra.]

[SI COMPLIANCE_VC_TIPO = Viaje]**AUTORIZACIÓN Y COMPROBACIÓN DE GASTOS DE VIAJE**[FIN SI]

[SI COMPLIANCE_VC_TIPO ≠ Viaje]**COMPROBACIÓN DE GASTOS**[FIN SI]

{{PATRON_RAZON_SOCIAL}} · Folio: {{COMPLIANCE_VC_FOLIO}}

Nombre: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}}

[SI COMPLIANCE_VC_TIPO ≠ Viaje]Gastos de: {{COMPLIANCE_VC_TIPO}} · Periodo: {{COMPLIANCE_VC_PERIODO}}[FIN SI]

[SI COMPLIANCE_VC_TIPO = Viaje]
**A. Autorización (antes de la salida)**

Motivo del viaje: {{COMPLIANCE_VC_MOTIVO}}[SI COMPLIANCE_VC_CLIENTE ≠ vacío] · Cliente u orden de servicio: {{COMPLIANCE_VC_CLIENTE}}[FIN SI]

Destino: {{COMPLIANCE_VC_DESTINO}} · Salida: {{COMPLIANCE_VC_SALIDA}} · Regreso: {{COMPLIANCE_VC_REGRESO}}

[SI COMPLIANCE_VC_URGENCIA = Sí]Viaje urgente: se autorizó por mensaje y se registra después, conforme a la política.[FIN SI]

Transporte: ☐ Avión ☐ Autobús ☐ Vehículo de la Empresa o rentado[SI COMPLIANCE_VH_PROPIO = Con autorización] ☐ Vehículo propio autorizado, kilómetros de la ruta: {{COMPLIANCE_VC_KM}}[FIN SI] ☐ Otro: {{COMPLIANCE_VC_TRANSPORTE_OTRO}}

Hospedaje: ☐ No requiere ☐ Individual ☐ Compartido, aceptado por ambas personas · Lugar: {{COMPLIANCE_VC_HOSPEDAJE}}

Conducción o trabajo fuera de la jornada: ☐ No ☐ Sí, con orden de horas extra: {{COMPLIANCE_VC_TIEMPO_ORDEN}}

| Concepto | Lo paga la Empresa | Con tarjeta de la Empresa | Anticipo |
|---|---|---|---|
| Transporte | {{COMPLIANCE_VC_TRANSPORTE_DIRECTO}} | {{COMPLIANCE_VC_TRANSPORTE_TARJETA}} | {{COMPLIANCE_VC_TRANSPORTE_ANTICIPO}} |
| Hospedaje | {{COMPLIANCE_VC_HOSPEDAJE_DIRECTO}} | {{COMPLIANCE_VC_HOSPEDAJE_TARJETA}} | {{COMPLIANCE_VC_HOSPEDAJE_ANTICIPO}} |
| Alimentos | {{COMPLIANCE_VC_ALIMENTOS_DIRECTO}} | {{COMPLIANCE_VC_ALIMENTOS_TARJETA}} | {{COMPLIANCE_VC_ALIMENTOS_ANTICIPO}} |
| Otros autorizados | {{COMPLIANCE_VC_OTROS_DIRECTO}} | {{COMPLIANCE_VC_OTROS_TARJETA}} | {{COMPLIANCE_VC_OTROS_ANTICIPO}} |
| **Total** | {{COMPLIANCE_VC_TOTAL_DIRECTO}} | {{COMPLIANCE_VC_TOTAL_TARJETA}} | {{COMPLIANCE_VC_TOTAL_ANTICIPO}} |

[SI COMPLIANCE_VT_TARJETA = Sí]Tarjeta para viáticos con terminación {{COMPLIANCE_VC_TARJETA_TERMINACION}} · Límite para este viaje: {{COMPLIANCE_VC_TARJETA_LIMITE}} · ☐ Ya la tengo a mi cargo ☐ La recibo para este viaje y la devuelvo al terminar · Teléfono de bloqueo: {{COMPLIANCE_VT_TARJETA_TELEFONO}}[FIN SI]

[SI COMPLIANCE_VC_RECURSOS = Sí]Usaré los recursos que se indican solo para los gastos autorizados de este viaje. A más tardar el {{COMPLIANCE_VC_FECHA_LIMITE}} presentaré la comprobación de todos los gastos[SI COMPLIANCE_VT_TARJETA = Sí], incluidos los que pague con la tarjeta de la Empresa,[FIN SI] y devolveré, de esos recursos, los importes que no haya gastado, que no compruebe o que no correspondan a gastos autorizados.[FIN SI]

[SI COMPLIANCE_VC_RECURSOS = No]A más tardar el {{COMPLIANCE_VC_FECHA_LIMITE}} presentaré la comprobación de los gastos que pague con mis propios recursos, para que la Empresa me los reembolse.[FIN SI]

Autoriza: {{COMPLIANCE_VC_AUTORIZA}} · {{COMPLIANCE_VC_AUTORIZA_SELLO}}

[SI COMPLIANCE_VC_AUTORIZA_2 ≠ vacío]Autoriza además: {{COMPLIANCE_VC_AUTORIZA_2}} · {{COMPLIANCE_VC_AUTORIZA_2_SELLO}}[FIN SI]

Persona trabajadora: {{FIRMA_SELLO_TRAB}}

[FIN SI]

[SI COMPLIANCE_VC_TIPO = Viaje]**B. Comprobación (después del regreso)**[FIN SI]

[SI COMPLIANCE_VC_TIPO ≠ Viaje]**Comprobación**[FIN SI]

[SI COMPLIANCE_VC_TIPO = Viaje]Regreso efectivo: {{COMPLIANCE_VC_REGRESO_REAL}} · Trabajo realizado: {{COMPLIANCE_VC_RESULTADO}}[FIN SI]

| Fecha | Concepto y lugar | Forma de pago | Comprobante | Importe |
|---|---|---|---|---|
| {{COMPLIANCE_VC_GASTO_FECHA}} | {{COMPLIANCE_VC_GASTO_CONCEPTO}}[SI COMPLIANCE_VC_TIPO = Traslados] · Ordenó: {{COMPLIANCE_VC_GASTO_ORDEN}}[FIN SI] | {{COMPLIANCE_VC_GASTO_PAGO}} | {{COMPLIANCE_VC_GASTO_COMPROBANTE}} | {{COMPLIANCE_VC_GASTO_IMPORTE}} |

[SI COMPLIANCE_VT_ANTICIPO = Sí]Anticipo recibido: {{COMPLIANCE_VC_TOTAL_ANTICIPO}} · [FIN SI][SI COMPLIANCE_VT_TARJETA = Sí]Efectivo retirado con la tarjeta: {{COMPLIANCE_VC_TOTAL_RETIROS}} · Cargos a la tarjeta: {{COMPLIANCE_VC_TOTAL_CARGOS}} · [FIN SI]Pagado por la persona: {{COMPLIANCE_VC_TOTAL_PROPIO}}

Explicación de gastos sin comprobante fiscal o por encima del límite: {{COMPLIANCE_VC_EXPLICACION}}

Declaro que hice estos gastos por motivo del trabajo y que los comprobantes corresponden a ellos.

Persona trabajadora: {{FIRMA_SELLO_TRAB}}

[SI COMPLIANCE_VC_TIPO = Viaje]**C. Revisión (la llena la Empresa)**[FIN SI]

[SI COMPLIANCE_VC_TIPO ≠ Viaje]**Revisión (la llena la Empresa)**[FIN SI]

[SI COMPLIANCE_VC_TIPO ≠ Días en casa]Confirma que el trabajo se realizó: {{COMPLIANCE_VC_CONFIRMA}} · {{COMPLIANCE_VC_CONFIRMA_SELLO}}[FIN SI]

Gastos aprobados, sin contar los que la Empresa pagó directamente: {{COMPLIANCE_VC_TOTAL_APROBADO}}

Gastos no aceptados y razón: {{COMPLIANCE_VC_RECHAZOS}}

[SI COMPLIANCE_VC_EXCESO ≠ vacío]Aprueba los gastos por encima del límite o sin comprobante fiscal: {{COMPLIANCE_VC_EXCESO}} · {{COMPLIANCE_VC_EXCESO_SELLO}}[FIN SI]

[SI COMPLIANCE_VT_TARJETA = Sí]Tarjeta devuelta: ☐ Sí, el {{COMPLIANCE_VC_TARJETA_DEVUELTA}} ☐ No aplica, está a cargo de la persona o no se entregó[FIN SI]

☐ Devuelve la persona: {{COMPLIANCE_VC_DEVOLUCION}} · Fecha: {{COMPLIANCE_VC_DEVOLUCION_FECHA}}

☐ Reembolsa la Empresa: {{COMPLIANCE_VC_REEMBOLSO}} · Fecha: {{COMPLIANCE_VC_REEMBOLSO_FECHA}}

Revisa: {{COMPLIANCE_VC_REVISA}} · {{COMPLIANCE_VC_REVISA_SELLO}}

[Notas de diseño, no se imprimen: la firma de la parte A reconoce los recursos que se entregan y cuándo deben comprobarse; no autoriza descuentos. Si la persona no la firma, no se entregan recursos y la Empresa paga directamente (COMP-VT 6.4); no se levanta constancia de negativa ni es una falta. Las columnas de tarjeta y de anticipo solo se imprimen si la Empresa usa esa forma de pago. De la tarjeta solo se guardan los últimos cuatro dígitos. La fecha límite la calcula el sistema con el regreso previsto y la recalcula si el regreso cambia. La parte B puede firmarse en la Plataforma. La parte C se agrega después de esa firma y no la modifica: la persona recibe la hoja completa y puede pedir a Recursos Humanos que revise la decisión (COMP-VT 7.5). La tabla admite las filas que se necesiten.]
