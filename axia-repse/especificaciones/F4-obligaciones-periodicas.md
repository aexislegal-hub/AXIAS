# AXIA REPSE — F4. Obligaciones periódicas de la prestadora

Especificación para programación · versión 1.1 · 21/12/2026 · Hilo «Redactar especificaciones para programación» de Axia REPSE. **Aprobaciones del usuario provisionales hasta su revisión final.**

**Fuentes:** corte F4 (`axia-repse/cortes/Corte - F4 Obligaciones periódicas.md`, VI, con la nota de Cerebro del 18/12/2026); registro, D3, D4, D5, F4-1 a F4-6, F4-R (R1 a R8), C-1; corte F5, R5 y VI.5 (congruencia). **Lee primero** `00-base-comun-axia-repse.md` (lector de XML, envíos, tablas) y `F2-contratos.md`.

**Alcance:** posición Prestadora: carga mensual única, informes cuatrimestrales ICSOE y SISUB (hoja de preparación y acuses), paquete fiscal por Cliente y mes de cobro, fecha de cobro y asignación provisional mientras Axia RH no atienda P2. **Sin bloqueos** (D5, R8): todo es alerta. Con REPSE_ESTADO Vencido o Cancelado, los informes y paquetes se siguen debiendo. La plataforma no presenta los informes ante el IMSS ni el INFONAVIT.

---

## 1. Pantalla «Obligaciones periódicas»

Tres bloques con lo que hay que hacer arriba de cada uno:

| Bloque | Ejemplos de texto (cerrados, con datos) |
|---|---|
| Carga del mes | «Sube los documentos de {{mes}}.» · «Faltan {{n}} documentos de {{mes}}.» |
| Informes del cuatrimestre | «Presenta el ICSOE antes del {{fecha}}.» · «Carga el acuse del SISUB de {{periodo}}.» · «Presenta el aviso de actualización: {{n}} convenios.» |
| Paquetes a clientes | «Confirma el envío de {{n}} paquetes.» · «Envía el complemento a {{CLIENTE_RAZON_SOCIAL}}: falta {{documento}}.» · «¿Ya te pagaron? {{n}} CFDI sin cobro.» |

La pantalla se muestra con la regla de la base común, 1.4.

---

## 2. Carga mensual (REPSE_CARGAS, F4-1)

- **Tarea:** una por mes; se abre el día 1 del mes siguiente; vence el día CARGA_MENSUAL (interno). Destinatario: REPSE_RESPONSABLE_INFORMES.
- **Zona para soltar archivos:** la plataforma reconoce el tipo de cada archivo (XML por su esquema; PDF por selección del usuario si no puede inferirlo) y lo coloca en su renglón.

| # | Documento | Obligatorio | Cómo se lee |
|---|---|---|---|
| 1 | XML de nómina del mes (lote o ZIP) | Sí | Lector de XML (base común, 5) |
| 2 | Recibo bancario del entero de retenciones del ISR | Sí | Archivo |
| 3 | Comprobante de pago de cuotas IMSS | Sí | Archivo |
| 4 | Comprobante de pago de aportaciones y amortizaciones INFONAVIT | Solo en meses de cierre de bimestre (febrero, abril, junio, agosto, octubre, diciembre) | Archivo |
| 5 | Declaración del IVA y acuse de pago | Sí | Archivo |
| 6 | XML de los CFDI de ingreso emitidos a Clientes y de los complementos de pago recibidos | Sí, si hubo | Lector de XML; alimenta REPSE_CFDI_INGRESOS |
| 7 | Cédula de determinación del SUA | No (sí si se usa para la congruencia o se pactó como entrega) | Archivo |

- **Asociación del CFDI de ingreso:** al Cliente por RFC receptor; al contrato Vigente de ese Cliente en el periodo (si hay varios, el responsable elige); se propone el periodo de servicio usado la última vez en ese contrato, editable.
- **Validaciones (alertas):**
  - Persona con REPSE_APLICA = Sí con XML de nómina y sin asignación en el mes → amarillo y asignación provisional (sección 7).
  - RFC receptor que no está en el catálogo de clientes REPSE → amarillo, botón «Dar de alta».
  - CFDI de ingreso sin contrato Vigente en el periodo de servicio → **rojo** «CFDI sin contrato vigente en el periodo».
  - Periodo de servicio que empieza después de la fecha del CFDI → factor 5 de Reforzado (F5).
- **Semáforo:** gris antes del día 1; amarillo del 1 al día CARGA_MENSUAL; rojo después, con la lista de lo que falta.
- **Corrección:** un documento cargado no se borra; se sustituye con nota y ambos quedan en bitácora.

---

## 3. Informes cuatrimestrales (REPSE_INFORMES, F4-6)

### 3.1 Periodos y obligaciones

| Periodo | Vencimiento ICSOE y SISUB | Aviso de actualización (ICSOE) |
|---|---|---|
| Enero a abril | INFORME_DIA de mayo | Último día de mayo |
| Mayo a agosto | INFORME_DIA de septiembre | Último día de septiembre |
| Septiembre a diciembre | INFORME_DIA de enero | Último día de enero |

El día se recorre al siguiente hábil con la capa de la autoridad (IMSS para el ICSOE, INFONAVIT para el SISUB). Por periodo hay cuatro obligaciones: ICSOE · SISUB · aviso de actualización (solo si hay convenios del cuatrimestre anterior que cambien objeto, servicio o fechas) · complementarias (por evento).

### 3.2 Hoja de preparación

| Hoja | Contratos que entran | Por contrato | Por persona asignada | Tipo propuesto sin contratos |
|---|---|---|---|---|
| ICSOE | REPSE_CONTRATO_FECHA dentro del periodo | Objeto, actividades, inicio, fin | NSS, CURP, salario base de cotización (del XML) | «Sin información» |
| SISUB | Celebrados en el periodo y vigentes de periodos anteriores, marcados por separado **[DEPENDE corte F4, VII.2]** | Además, PDF del contrato vigente y del aviso de registro | Salario base de aportación; aportaciones y amortizaciones del periodo | «Sin actividad» |
| Aviso de actualización | Convenios CS-3 del cuatrimestre anterior que cambian objeto, servicio o fechas (lista automática, R2) | Contrato, convenio, qué cambió | — | No hay obligación |

- **Descarga:** PDF y hoja de cálculo. **Archivos en el formato oficial** del SISUB solo si el programador confirma factibilidad. **[DEPENDE PLATAFORMA F-5]**
- **Cruce previo (R7, reglas de F5):** antes de descargar, alerta amarilla si las personas por contrato se apartan del Anexo B más de REPSE_MARGEN_PERSONAS, si una persona asignada del periodo no está en la hoja de su contrato, o si el total de personas asignadas no coincide con la cédula del SUA del último mes del periodo (si se cargó).

### 3.3 Registro del informe presentado

| Campo | Validación |
|---|---|
| Sistema | ICSOE · SISUB |
| Periodo | — |
| Tipo | Normal · Sin información · Sin actividad · Datos continuos · Complementaria de corrección · Complementaria sin efectos · Aviso de actualización |
| Contratos incluidos | Seleccionados de la hoja |
| Fecha de presentación | Obligatoria |
| Acuse | Obligatorio para verde |
| Quién | B |

- **Complementarias:** contador por periodo; amarillo en la tercera; no se registra una quinta (COMPLEMENTARIAS_MAX) sin nota del responsable.
- **Requerimiento de corrección del IMSS o del INFONAVIT:** se registra en REPSE_NOTIFICACIONES (tipo «Requerimiento de corrección de informe», plazo CORRECCION_IMSS) ligado al informe.
- **Semáforo:** gris durante el cuatrimestre; amarillo desde el día 1 del mes de vencimiento; rojo desde INFORME_ROJO días hábiles antes sin acuse; «Vencido» después. El aviso de actualización tiene recordatorio el día INFORME_DIA (plazo interno) y vence el último día del mes.
- «Sin información» y «Sin actividad» se tratan como cualquier informe: tarea, acuse y semáforo (R1).

---

## 4. Paquete por Cliente y mes de cobro (REPSE_PAQUETES, F4-2 a F4-5)

### 4.1 Nacimiento y contenido

- **Nace** al registrarse el primer cobro de un CFDI de ingreso de ese Cliente en el mes (sección 5). Un paquete por Cliente y mes de cobro, aunque el Cliente tenga varios contratos.
- **Contenido legal (siempre):**

| Renglón | Periodo | Fuente |
|---|---|---|
| Declaración del IVA del mes de cobro y su acuse de pago | Mes de cobro | Carga mensual, renglón 5 |
| CFDI de nómina de las personas asignadas a los contratos del Cliente | Periodo de servicio de cada CFDI cobrado | Carga mensual, renglón 1, filtrado por asignación |
| Recibo del entero de retenciones del ISR | Ídem | Renglón 2 |
| Comprobante del pago de cuotas IMSS | Ídem | Renglón 3 |
| Comprobante del pago de aportaciones INFONAVIT del bimestre | Bimestre que contiene el periodo | Renglón 4 |

- **Contenido contractual (solo lo marcado en REPSE_CONTRATO_ENTREGAS):** opiniones de cumplimiento (de REPSE_REVISIONES, sin recaptura, R5); acuses del ICSOE y del SISUB del último periodo **[DEPENDE corte F4, VII.6: si el acuse muestra otros clientes, no se envía hasta definirlo]**; lista del personal asignado (nombre, puesto, actividad); cédula del SUA limitada, si el formato lo permite.
- **Una persona que atendió a dos Clientes** en el periodo: su CFDI va a ambos paquetes.

### 4.2 Estados

```
En armado → Listo (legal completo) | Listo con faltantes → Enviado | Enviado parcial → Completo · Rebotado
```

### 4.3 Envío (F4-4, F4-5)

- Desde el día PAQUETE_PROPUESTA del mes siguiente al cobro, la plataforma propone todos los paquetes Listos. El responsable revisa la lista, abre el que quiera, quita o corrige y **confirma en lote**. Nunca envío automático.
- **Paquete con faltantes:** se confirma uno por uno; el correo lleva la lista de faltantes y la fecha estimada del complemento. Queda «Enviado parcial» hasta enviar el complemento («Completo»).
- **Medio:** correo a CLIENTE_CORREO_ENTREGAS con **enlace de descarga** (base común, 7).
- **Vencimiento:** DOC_IVA (normativo) y DOC_ISR (interno, igual): último día del mes siguiente al cobro.
- **Semáforo:** gris hasta el día PAQUETE_PROPUESTA; amarillo mientras no se envíe; rojo desde PAQUETE_ROJO días hábiles antes del vencimiento; «Vencido» después; «Enviado parcial» en ámbar hasta el complemento; «Rebotado» en rojo.

### 4.4 Texto del correo (sin marca)

> Asunto: Documentación de los servicios especializados — pagos de {{mes de cobro}}
>
> {{CLIENTE_RAZON_SOCIAL}}:
>
> En cumplimiento de las disposiciones fiscales y de nuestro contrato [lista de REPSE_CONTRATO_NUMERO], ponemos a su disposición la documentación correspondiente a los pagos que recibimos en {{mes de cobro}}, relativos a los comprobantes [lista de UUID con su periodo de servicio]. Puede descargarla en el enlace siguiente, vigente hasta el {{fecha de vencimiento del enlace}}: {{enlace}}.
>
> Nuestro registro: Folio REPSE {{REPSE_FOLIO}}, aviso {{REPSE_AVISO_NUMERO}}, vigente hasta el {{REPSE_VIGENCIA}}.
>
> [SI faltantes]Queda pendiente la siguiente documentación, que le enviaremos en cuanto se genere, previsiblemente el {{fecha estimada}}: [lista].[FIN SI]
>
> La documentación contiene datos personales de nuestras personas trabajadoras; le pedimos tratarlos conforme a la cláusula de datos personales de nuestro contrato.
>
> {{PATRON_RAZON_SOCIAL}}

Con REPSE_ESTADO = Vencido con renovación en trámite, la línea del registro dice: «Nuestro registro: Folio REPSE {{REPSE_FOLIO}}; renovación presentada el {{REPSE_RENOVACION_FECHA}}, folio de ingreso {{REPSE_RENOVACION_FOLIO}}, en trámite.»

---

## 5. Fecha de cobro (F4-3) y CFDI de ingreso (REPSE_CFDI_INGRESOS)

| Caso | Fecha de cobro |
|---|---|
| CFDI con método PUE | Fecha del CFDI, salvo que el responsable capture otra (bitácora) |
| CFDI con método PPD | Fecha de cada complemento de pago; cada uno alimenta el paquete de su mes |
| Sin XML de pago | Captura manual del responsable con su fuente (aviso del Cliente conforme a la cláusula 6.4 de CS-1 o la 5.2 del Anexo REPSE, estado de cuenta), en bitácora |
| Sin cobro a SIN_COBRO días naturales de la emisión | Amarillo «¿Ya te pagaron?» |

Un pago parcial genera su propio plazo y su propio paquete del mes en que se cobró.

---

## 6. Plan anual, calendario y tareas

| PAC_ID | Calendario | Plan anual | Referencia | Destinatario |
|---|---|---|---|---|
| REPSE-CARGA-aaaa-mm | Día CARGA_MENSUAL | No | — | REPSE_RESPONSABLE_INFORMES |
| REPSE-ICSOE-aaaa-n | INFORME_DIA recorrido | Sí | Plazo normativo | REPSE_RESPONSABLE_INFORMES |
| REPSE-SISUB-aaaa-n | Ídem | Sí | Plazo normativo | REPSE_RESPONSABLE_INFORMES |
| REPSE-ICSOEACT-aaaa-n | Último día del mes; recordatorio el día INFORME_DIA | Sí | Plazo normativo | REPSE_RESPONSABLE_INFORMES |
| Corrección a requerimiento | Fecha de la notificación | Sí (REPSE-NOTIF-n) | Plazo normativo | REPSE_RESPONSABLE_INFORMES |
| REPSE-PAQ-cliente-aaaa-mm | Último día del mes siguiente al cobro | Sí | Plazo normativo (IVA); plazo interno (ISR) | REPSE_RESPONSABLE_PAQUETES |

Los ámbar o rojo entran al plan anual como regularizables.

---

## 7. Asignación provisional (mientras Axia RH no atienda P2)

- Si una persona con REPSE_APLICA = Sí tiene XML de nómina en el mes y no tiene asignación a ningún contrato, el sistema pide al responsable, **una vez por persona y mes**, a qué contrato o contratos se asignó y, si el contrato tiene más de una actividad, **qué actividad registrada ejecutó** (con una sola, se toma sola). El mes siguiente se propone la misma asignación para confirmar.
- Queda en bitácora y alimenta informes, paquetes, F5 y F6.
- Cuando Axia RH atienda P2, la asignación llega sola de Axia RH y esta captura deja de mostrarse; lo capturado aquí se conserva como historial. **[DEPENDE AXIA RH, P2]**

---

## 8. Datos personales y accesos

- El paquete solo incluye CFDI de nómina de personas asignadas al contrato del Cliente en el periodo de servicio.
- Los XML de nómina los ven solo los perfiles que ya ven nómina en Axia RH y REPSE_RESPONSABLE_PAQUETES (base común, 9).
- La bitácora guarda qué archivos se enviaron, a qué correo y cuándo, y cada descarga del enlace.
- Un documento que el Cliente pida y no esté pactado (por ejemplo, la cédula completa del SUA) no se envía hasta pactarse como contractual por convenio; mientras tanto, si el responsable decide enviarlo, lo registra con nota.

---

## 9. Variables

### 9.1 Reutilizadas

REPSE_APLICA (Axia RH) · CLIENTE_RAZON_SOCIAL, CLIENTE_RFC, CLIENTE_CORREO_ENTREGAS · REPSE_CONTRATOS y sus campos, REPSE_CONTRATO_ENTREGAS, REPSE_CONTRATO_DOCUMENTOS (F2) · REPSE_FOLIO, REPSE_VIGENCIA, REPSE_AVISO_NUMERO, REPSE_ESTADO, REPSE_RENOVACION_FECHA, REPSE_RENOVACION_FOLIO (F1) · REPSE_REVISIONES, REPSE_NOTIFICACIONES, REPSE_RESPONSABLE_INFORMES, REPSE_RESPONSABLE_PAQUETES, REPSE_MARGEN_PERSONAS, REPSE_TABLA_PLAZOS, REPSE_TABLA_CONSECUENCIAS (base común).

### 9.2 De F4

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_CARGAS | V mensual | Mes, documentos (tipo, archivo, UUID si es XML), quién y cuándo | Una por mes; XML válido | Informes, paquetes, congruencia |
| REPSE_CFDI_INGRESOS | P (entidad) | UUID, Cliente, contrato, periodo de servicio, fecha, total, método de pago, cobros (fecha, monto, fuente: XML o captura) | UUID único; Cliente del catálogo; contrato Vigente en el periodo (alerta si no) | Paquetes; F5 |
| REPSE_INFORMES | V | Sección 3.3 | Acuse para verde; COMPLEMENTARIAS_MAX | Semáforo; plan anual; F6 (últimos tres acuses) |
| REPSE_PAQUETES | V | Cliente, mes de cobro, CFDI cubiertos, contenido por renglón (legal o contractual), faltantes, estado, envío y acuse, complemento | Contenido legal completo o faltantes confirmados para enviar | Semáforo; plan anual; F5; F6 |

---

## 10. Pendientes que no bloquean la programación

| Pendiente (corte F4, VII) | Qué se programa mientras tanto |
|---|---|
| VII.1 RMF 2026 y 2027: facilidad que sustituya la documentación | Se entrega lo que exigen la LISR y la LIVA |
| VII.2 Guía del SISUB (datos continuos, sin actividad, monto) | La hoja incluye los contratos vigentes de periodos anteriores, marcados; el monto se muestra. Con REPSE_CONTRATO_MODALIDAD_PAGO = Por evento no hay monto en el contrato (C-4, 21/12/2026): la hoja dice «Por evento» y muestra los precios del Anexo B |
| VII.3 LSS 15-A literal | Sin efecto en las reglas |
| VII.6 Contenido de los acuses y de la cédula del SUA | Acuses y cédula como entrega contractual se habilitan cuando se confirme que no muestran otros clientes; mientras tanto, el renglón aparece con la marca «Revisa que no contenga datos de otros clientes» y exige confirmación |
| VII.7 Multa del CFF 82 fr. XLI | T5 sin cifra |
| VII.8 Factibilidad técnica (XML, layouts, estatus) | Lectura de XML si F-4 la confirma; sin ella, captura manual de UUID, fechas y personas |

---

## 11. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Carga de noviembre incompleta el 21/12 | Rojo con la lista de lo que falta |
| 2 | CFDI PUE de 15/10 al Cliente A, contrato Vigente | Cobro 15/10; nace el paquete A-octubre; vence 30/11 |
| 3 | CFDI PPD con dos complementos (octubre y noviembre) | Dos paquetes: A-octubre y A-noviembre, cada uno con su IVA |
| 4 | CFDI sin cobro a los 31 días | Amarillo «¿Ya te pagaron?» |
| 5 | Persona con nómina en el mes, REPSE_APLICA = Sí y sin asignación | Captura provisional con contrato y actividad; alimenta el paquete |
| 6 | Persona asignada a los contratos de A y B en el periodo | Su CFDI en ambos paquetes |
| 7 | Paquete al 25 del mes siguiente sin pago INFONAVIT | «Listo con faltantes»; confirmación individual; correo con faltantes; «Enviado parcial» |
| 8 | Confirmación en lote de 6 paquetes Listos | 6 correos con enlace; acuses en NOTIF_ENVIO_EXTERNO |
| 9 | Rebote del correo | «Rebotado» en rojo; tarea de corregir el correo; el plazo se cumple solo con el reenvío entregado |
| 10 | Cuatrimestre sin contratos nuevos | Hoja del ICSOE con tipo «Sin información»; acuse obligatorio para verde |
| 11 | Convenio de prórroga firmado en marzo | Entra a la lista del aviso de actualización con vencimiento el último día de mayo |
| 12 | Tercera complementaria del ICSOE en el periodo | Amarillo |
| 13 | REPSE_ESTADO = Cancelado | Informes y paquetes siguen en el semáforo; sin bloqueo |
| 14 | CFDI de ingreso cuyo periodo no tiene contrato Vigente | Rojo «CFDI sin contrato vigente en el periodo» |

---

## Impacto en el sistema

- **Sin variables nuevas** respecto del corte F4 y del diccionario v1.27 (sección 14).
- **Se precisa** la asignación provisional: por persona y mes, con contrato y actividad registrada (nota de Cerebro del 18/12/2026), hasta P2 de Axia RH.
- **Tablas:** renglones de F4 en REPSE_TABLA_PLAZOS (CARGA_MENSUAL, INFORME_DIA, AVISO_ACTUALIZACION, INFORME_ROJO, COMPLEMENTARIAS_MAX, CORRECCION_IMSS, DOC_IVA, DOC_ISR, PAQUETE_PROPUESTA, PAQUETE_ROJO, SIN_COBRO).
