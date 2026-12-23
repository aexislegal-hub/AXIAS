# Entrega y devolución de vehículo asignado (COMP-VR)

Hilo 11 de Axia Compliance (políticas organizacionales), con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.1 · Estado: **aprobado por el usuario el 22/12/2026** (v1.0, en revisión final; ajustes de la v1.1, con la especificación para programación).

**Origen:** corte 6, versión final, del hilo 11, sección VII.2 (`axia-compliance/cortes/Corte - Política de vehículos.md`, PR 129). Formato del 3.2 de COMP-VH: una sola entrega por vehículo asignado.

**Cambios de la v1.1 (22/12/2026, decisión EV2 de la especificación, PR 143):** el párrafo de localización se imprime solo si ese vehículo lleva equipo; la frase sobre multas, solo mientras la Empresa conserve el texto base del numeral 8.3 de COMP-VH. El texto impreso no cambia en lo demás.

**Convenciones:** las de COMP-VH. Sin carátula. Variables nuevas pedidas a Axia Plataforma (PL-20 y PL-27).

---

**ENTREGA Y DEVOLUCIÓN DE VEHÍCULO ASIGNADO**

{{PATRON_RAZON_SOCIAL}}

**Persona que recibe**
Nombre: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}}
Licencia: tipo {{COMPLIANCE_VH_LICENCIA_TIPO}} · número {{COMPLIANCE_VH_LICENCIA_NUMERO}} · vence el {{COMPLIANCE_VH_LICENCIA_VENCE}}

**Vehículo**
Tipo, marca, modelo y año: {{COMPLIANCE_VH_DESCRIPCION}}
Placas: {{COMPLIANCE_VH_PLACAS}} · Número de identificación vehicular: {{COMPLIANCE_VH_NIV}}
Aseguradora: {{COMPLIANCE_VH_ASEGURADORA}} · Póliza: {{COMPLIANCE_VH_POLIZA}} · vence el {{COMPLIANCE_VH_POLIZA_VENCE}}

**Entrega**
Fecha y hora: {{COMPLIANCE_VR_ENTREGA_FECHA}} · Kilometraje: {{COMPLIANCE_VR_ENTREGA_KM}} · Combustible: {{COMPLIANCE_VR_ENTREGA_COMBUSTIBLE}}
Documentos y accesorios: ☐ Tarjeta de circulación ☐ Póliza ☐ Verificación ☐ Guía en caso de accidente o robo ☐ Llaves ☐ Llanta de refacción y herramienta ☐ Señales de emergencia ☐ Extintor ☐ Medio de pago de combustible ☐ Casco
Daños visibles al entregar: {{COMPLIANCE_VR_ENTREGA_DANOS}}
Fotografías: {{COMPLIANCE_VR_ENTREGA_FOTOS}}

**Guarda al terminar la jornada**
☐ En el lugar que indica la Empresa: {{COMPLIANCE_VR_GUARDA_LUGAR}}
☐ En el domicilio de la persona, autorizado por {{COMPLIANCE_VR_GUARDA_AUTORIZA}}[SI COMPLIANCE_VR_GUARDA_HASTA ≠ vacío], hasta el {{COMPLIANCE_VR_GUARDA_HASTA}}[FIN SI]

[SI COMPLIANCE_VH_GPS_VEHICULO = Sí]
Este vehículo lleva un equipo de localización, que se usa en los términos de la política de vehículos y del aviso de privacidad.
[FIN SI]

Recibo el vehículo en el estado que se indica y soy responsable de su cuidado y custodia mientras lo tenga asignado. Notificaré el mismo día cualquier falla, desperfecto o faltante; de lo contrario, seré responsable en los términos de la política de vehículos.[SI el numeral VH-8.3 conserva su texto base] Pagaré las multas que se deban a mi forma de conducir y reintegraré a la Empresa las que ella pague.[FIN SI]

Entrega por la Empresa: {{COMPLIANCE_VR_ENTREGA_POR}} · {{FIRMA_SELLO_EMPRESA}}
Recibe la persona trabajadora: {{FIRMA_SELLO_TRAB}}

**Devolución**
Fecha y hora: {{COMPLIANCE_VR_DEVOLUCION_FECHA}} · Kilometraje: {{COMPLIANCE_VR_DEVOLUCION_KM}}
Faltantes: {{COMPLIANCE_VR_DEVOLUCION_FALTANTES}}
Daños que no constaban al entregar: {{COMPLIANCE_VR_DEVOLUCION_DANOS}}
Fotografías: {{COMPLIANCE_VR_DEVOLUCION_FOTOS}}
Comentarios de la persona trabajadora: {{COMPLIANCE_VR_DEVOLUCION_COMENTARIOS}}

Recibe por la Empresa: {{COMPLIANCE_VR_DEVOLUCION_POR}} · {{FIRMA_SELLO_EMPRESA}}
Devuelve la persona trabajadora: {{FIRMA_SELLO_TRAB}}

[Notas de diseño, no se imprimen: COMPLIANCE_VH_GPS_VEHICULO solo admite Sí con COMPLIANCE_VH_GPS = Sí. No lleva autorización de descuento: la de daños está en la carta responsiva y la de multas se firma cuando ya hay importe (corte, II.4). Al firmarse la entrega se propone la fila del inventario (descripción, placas y NIV como identificador, estado y valor de reposición). La devolución se firma en el mismo registro; la firma acredita el estado del vehículo, no un adeudo (9.2). Si hay daños nuevos, el sistema ofrece abrir FD-5 y muestra el plazo de un mes. En una entrega sin persona (incapacidad o abandono), la firma se sustituye por constancia de dos testigos.]
