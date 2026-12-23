# Autorización y comprobación de gastos de viaje (COMP-VC)

Hilo 12 de Axia Compliance (políticas organizacionales), con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.0.1 (22/12/2026; v1.0, mismo día) · Estado: **vigente; revisión final del usuario del 22/12/2026** (PR 131).

**Cambio de la v1.0.1 (EV2, aprobado por el usuario el 22/12/2026):** quien autoriza y quien revisa aprueban con su usuario. El formato imprime «Aprobado en el sistema el {fecha y hora}» en lugar de la firma de la Empresa; en papel, su firma autógrafa. Ningún otro texto cambia. Reglas: `especificaciones/Política de viáticos y traslados - Especificación para programación.md`, 5.2, 11.1 y 12.3.

**Origen:** corte 4, versión final, del hilo 12, sección VII.2 (`axia-compliance/cortes/Corte - Política de viáticos y traslados.md`, PR 131). Formato del 2.1 y del 7.1 de COMP-VT: la parte A se firma antes de salir y la parte B se completa al regresar.

**Convenciones:** las de COMP-VT. Variables nuevas pedidas a Axia Plataforma (PL-21).

---

[Sin carátula. Folio automático. Los traslados no usan la parte A: se comprueban con la parte B, una vez por semana.]

**AUTORIZACIÓN Y COMPROBACIÓN DE GASTOS DE VIAJE**

{{PATRON_RAZON_SOCIAL}} · Folio: {{COMPLIANCE_VC_FOLIO}}

**A. Autorización (antes de la salida)**

Nombre: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}}

Motivo del viaje: {{COMPLIANCE_VC_MOTIVO}}[SI COMPLIANCE_VC_CLIENTE ≠ vacío] · Cliente u orden de servicio: {{COMPLIANCE_VC_CLIENTE}}[FIN SI]

Destino: {{COMPLIANCE_VC_DESTINO}} · Salida: {{COMPLIANCE_VC_SALIDA}} · Regreso: {{COMPLIANCE_VC_REGRESO}}

Transporte: ☐ Avión ☐ Autobús ☐ Vehículo de la Empresa o rentado ☐ Vehículo propio autorizado ☐ Otro: {{COMPLIANCE_VC_TRANSPORTE_OTRO}}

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

Usaré los recursos que se indican solo para los gastos autorizados de este viaje. A más tardar el {{COMPLIANCE_VC_FECHA_LIMITE}} presentaré la comprobación de todos los gastos[SI COMPLIANCE_VT_TARJETA = Sí], incluidos los que pague con la tarjeta de la Empresa,[FIN SI] y devolveré los importes que no haya gastado, que no compruebe o que no correspondan a gastos autorizados.

Autoriza: {{COMPLIANCE_VC_AUTORIZA}} · {{COMPLIANCE_VC_AUTORIZA_SELLO}}

[SI COMPLIANCE_VC_AUTORIZA_2 ≠ vacío]Autoriza además: {{COMPLIANCE_VC_AUTORIZA_2}} · {{COMPLIANCE_VC_AUTORIZA_2_SELLO}}[FIN SI]

Persona trabajadora: {{FIRMA_SELLO_TRAB}}

**B. Comprobación (después del regreso)**

Regreso efectivo: {{COMPLIANCE_VC_REGRESO_REAL}} · Trabajo realizado: {{COMPLIANCE_VC_RESULTADO}}

| Fecha | Concepto y lugar | Forma de pago | Comprobante | Importe |
|---|---|---|---|---|
| {{COMPLIANCE_VC_GASTO_FECHA}} | {{COMPLIANCE_VC_GASTO_CONCEPTO}} | {{COMPLIANCE_VC_GASTO_PAGO}} | {{COMPLIANCE_VC_GASTO_COMPROBANTE}} | {{COMPLIANCE_VC_GASTO_IMPORTE}} |

Anticipo recibido: {{COMPLIANCE_VC_TOTAL_ANTICIPO}} · Cargos a la tarjeta: {{COMPLIANCE_VC_TOTAL_CARGOS}} · Pagado por la persona: {{COMPLIANCE_VC_TOTAL_PROPIO}} · Gastos aprobados: {{COMPLIANCE_VC_TOTAL_APROBADO}}

[SI COMPLIANCE_VT_TARJETA = Sí]Tarjeta devuelta: ☐ Sí, el {{COMPLIANCE_VC_TARJETA_DEVUELTA}} ☐ No aplica, está a cargo de la persona[FIN SI]

☐ Devuelve la persona: {{COMPLIANCE_VC_DEVOLUCION}} · Fecha: {{COMPLIANCE_VC_DEVOLUCION_FECHA}}

☐ Reembolsa la Empresa: {{COMPLIANCE_VC_REEMBOLSO}} · Fecha: {{COMPLIANCE_VC_REEMBOLSO_FECHA}}

Gastos no aceptados y razón: {{COMPLIANCE_VC_RECHAZOS}}

Explicación de gastos sin comprobante fiscal o por encima del límite: {{COMPLIANCE_VC_EXPLICACION}}

Declaro que hice estos gastos por motivo del viaje y que los comprobantes corresponden a ellos.

Persona trabajadora: {{FIRMA_SELLO_TRAB}}

Revisa: {{COMPLIANCE_VC_REVISA}} · {{COMPLIANCE_VC_REVISA_SELLO}}

[Notas de diseño, no se imprimen: la firma de la parte A reconoce los recursos recibidos y cuándo deben comprobarse; no autoriza descuentos. Las columnas de tarjeta y de anticipo solo se imprimen si la Empresa usa esa forma de pago. De la tarjeta solo se guardan los últimos cuatro dígitos. La fecha límite la calcula el sistema con el regreso previsto y la recalcula si el regreso cambia. La parte B puede firmarse en la Plataforma. La tabla admite las filas que se necesiten.]
