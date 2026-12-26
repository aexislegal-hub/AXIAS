# Checklist de entrega y revisión de vehículo (COMP-VL)

Hilo 11 de Axia Compliance (políticas organizacionales), con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.2 (26/12/2026) · Estado: v1.0 y v1.1, **aprobadas por el usuario el 22/12/2026**; v1.2, **definitiva** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 212).

**Origen:** corte 6, versión final, del hilo 11, sección VII.4 (`axia-compliance/cortes/Corte - Política de vehículos.md`, PR 129). Formato del 3.1 y el 3.2 de COMP-VH: cada entrega de un vehículo sin asignación fija y las revisiones periódicas de los asignados.

**Cambios de la v1.2 (26/12/2026, Nota de Cerebro; revisión final):** licencia sin vencimiento; las observaciones de quien recibe; la frase sobre multas remite a la política, porque antes comprendía también las que paga la Empresa; devolución sin quien reciba (COMP-VH 3.1) y sin firma (3.6). Análisis: `axia-compliance/cortes/Corte - Revisión final de la política de vehículos.md`.

**Cambios de la v1.1 (22/12/2026, decisión EV2 de la especificación, PR 143):** se agrega el párrafo de localización, solo si ese vehículo lleva equipo; la frase sobre multas se imprime mientras la Empresa conserve el texto base del numeral 8.3 de COMP-VH. El texto impreso no cambia en lo demás.

**Convenciones:** las de COMP-VH. Sin carátula. Variables nuevas pedidas a Axia Plataforma (PL-20, PL-27 y PL-54).

---

**CHECKLIST DE ENTREGA Y REVISIÓN DE VEHÍCULO**

{{PATRON_RAZON_SOCIAL}}

Motivo: ☐ Entrega al iniciar los trabajos ☐ Revisión periódica de vehículo asignado
Vehículo: {{COMPLIANCE_VH_DESCRIPCION}} · Placas: {{COMPLIANCE_VH_PLACAS}}
Quien conduce: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Licencia: [SI COMPLIANCE_VH_LICENCIA_PERMANENTE = No]vigente hasta el {{COMPLIANCE_VH_LICENCIA_VENCE}}[FIN SI][SI COMPLIANCE_VH_LICENCIA_PERMANENTE = Sí]sin vencimiento[FIN SI]
Trabajo o destino: {{COMPLIANCE_VL_TRABAJO}}

| Qué se verifica | Entrega o revisión | Devolución |
|---|---|---|
| Fecha y hora | {{COMPLIANCE_VL_FECHA}} | {{COMPLIANCE_VL_DEVOLUCION_FECHA}} |
| Kilometraje | {{COMPLIANCE_VL_KM}} | {{COMPLIANCE_VL_DEVOLUCION_KM}} |
| Nivel de combustible | {{COMPLIANCE_VL_COMBUSTIBLE}} | {{COMPLIANCE_VL_DEVOLUCION_COMBUSTIBLE}} |
| Seguro vigente y póliza a bordo | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Tarjeta de circulación, placas y verificación | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Llanta de refacción, gato y llave de cruz | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Señales de emergencia y extintor | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Guía en caso de accidente o robo | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Llantas en buen estado | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Frenos y dirección responden bien | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Luces, limpiaparabrisas y claxon | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Espejos, cristales y cinturones | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Sin fugas ni testigos encendidos en el tablero | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Limpio y sin objetos personales | ☐ Sí ☐ No | ☐ Sí ☐ No |

Golpes, rayones, fallas o faltantes al entregar o revisar, incluidos los que señala quien recibe: {{COMPLIANCE_VL_ESTADO}}
Golpes, rayones, fallas o faltantes al devolver: {{COMPLIANCE_VL_DEVOLUCION_ESTADO}}
Fotografías: {{COMPLIANCE_VL_FOTOS}}
Resultado: ☐ Puede circular ☐ No circula hasta que se corrija: {{COMPLIANCE_VL_PENDIENTE}}

[SI COMPLIANCE_VH_GPS_VEHICULO = Sí]
Este vehículo lleva un equipo de localización, que se usa en los términos de la política de vehículos y del aviso de privacidad.
[FIN SI]

Revisé el vehículo y su estado es el que se indica. Notificaré el mismo día cualquier falla, desperfecto o faltante; de lo contrario, seré responsable en los términos de la política de vehículos.[SI el numeral VH-8.3 conserva su texto base] Pagaré las multas que me correspondan conforme a esa política y, si la Empresa paga alguna de ellas, le reintegraré su importe.[FIN SI]

**Entrega o revisión** · Por la Empresa: {{COMPLIANCE_VL_ENTREGA_POR}} · {{FIRMA_SELLO_EMPRESA}} · Quien conduce: {{FIRMA_SELLO_TRAB}}
**Devolución** · Por la Empresa: {{COMPLIANCE_VL_DEVOLUCION_POR}} · {{FIRMA_SELLO_EMPRESA}}[SI COMPLIANCE_VL_DEVOLUCION_SIN_FIRMA = vacío] · Quien conduce: {{FIRMA_SELLO_TRAB}}[FIN SI]

[SI COMPLIANCE_VL_DEVOLUCION_REVISADA ≠ vacío]
Al devolver el vehículo no había quien lo recibiera. Quien conduce dejó fotografías de su estado y la Empresa lo revisó el {{COMPLIANCE_VL_DEVOLUCION_REVISADA}}.
[FIN SI]

[SI COMPLIANCE_VL_DEVOLUCION_SIN_FIRMA ≠ vacío]
**Constancia de devolución sin firma**
Quien conduce {{COMPLIANCE_VL_DEVOLUCION_SIN_FIRMA}}. Los testigos vimos el vehículo en el estado que se indica.
Testigo: {{COMPLIANCE_VL_TESTIGO_1}} · Puesto: {{COMPLIANCE_VL_TESTIGO_1_PUESTO}} · Firma: ____________________
Testigo: {{COMPLIANCE_VL_TESTIGO_2}} · Puesto: {{COMPLIANCE_VL_TESTIGO_2_PUESTO}} · Firma: ____________________
[FIN SI]

[Notas de diseño, no se imprimen: se llena en el celular o impreso. En una revisión periódica no se usa la columna de devolución. «No» en seguro, llantas, frenos, dirección, luces o cinturones marca «No circula». El estado al devolver se propone como estado inicial de la siguiente entrega, y quien recibe lo confirma o lo corrige. En motocicleta se sustituyen refacción, cristales y cinturones por casco y cadena. No lleva autorización de descuento: sin reconocimiento y acuerdo firmados no se descuenta el daño de un vehículo sin asignación fija (especificación, 15.3). (v1.2) Sin la firma de entrega no hay entrega (COMP-VH 3.6). Si nadie recibió el vehículo, quien conduce firma la devolución cuando la Empresa lo revisa; si no está o no quiere, se imprime la constancia de dos testigos. Un vehículo rentado para un viaje no usa este checklist (COMP-VH 3.7).]
