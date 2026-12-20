# AXIA REPSE — F3. Verificación de proveedores (posición de contratante)

Especificación para programación · versión 1.0 · 20/12/2026 · Hilo «Redactar especificaciones para programación» de Axia REPSE. **Aprobaciones del usuario provisionales hasta su revisión final. Segunda etapa del producto (D1):** se programa después de F1, F2, F4, F5 y F6, salvo el catálogo único de proveedores (sección 2), que se programa con F2 porque lo leen F2-4 y la NOM-017.

**Fuentes:** corte F3 (`axia-repse/cortes/Corte - F3 Contratante.md`, VI); registro, D3, D4, D5, D7, D8, F3-1 a F3-7 y F3-R (R1 a R11). **Lee primero** `00-base-comun-axia-repse.md`, `F2-contratos.md` (entidad de contratos) y `F5-materialidad.md` (expediente de las dos posiciones).

**Alcance:** «la Empresa» es la contratante (beneficiaria) y **«el Proveedor»** la prestadora que la Empresa contrata. Catálogo único de proveedores, clasificación del contrato, verificación previa con bloqueo, contrato en posición Contratante y su Anexo REPSE, CFDI recibidos y visto bueno de pago, documentación de cada pago, estado del riesgo, reclamaciones. **El Proveedor no entra a la plataforma ni sube nada (D3):** la Empresa carga lo que recibe. **La plataforma no paga:** el pago se ejecuta fuera.

---

## 1. Pantalla «Proveedores»

- Una fila por Proveedor con contrato en posición Contratante: estado del registro verificado, nivel, documentación del último mes de pago, visto bueno de los CFDI pendientes y estado del riesgo.
- Arriba, lo que hay que hacer: «Verifica el registro de {{n}} proveedores este mes.» · «Confirma el envío de {{n}} solicitudes de documentación.» · «Retenido: {{REPSE_PROVEEDOR_RAZON_SOCIAL}} no ha entregado el IVA de {{mes}}.» · «Presenta la complementaria del IVA de {{mes}}.»
- Al abrir un Proveedor: lo que el sistema ya tiene (en gris) y lo que falta.
- La pantalla se muestra si existe al menos un contrato en posición Contratante o un proveedor en el catálogo.

---

## 2. Catálogo único de proveedores (REPSE_PROVEEDORES, D7)

### 2.1 Datos

| Variable | Tipo | Validación | Notas |
|---|---|---|---|
| REPSE_PROVEEDOR_RAZON_SOCIAL | Texto | Obligatoria | La lee la NOM-017 (sustituye CT_CONTRATISTA_RAZON_SOCIAL) |
| REPSE_PROVEEDOR_RFC | Texto | Obligatoria; formato de RFC; **único** | Asocia CFDI recibidos; detecta Proveedor que también es Cliente |
| REPSE_PROVEEDOR_TIPO_PERSONA | Moral · Física | Obligatoria | Texto del Anexo |
| REPSE_PROVEEDOR_CORREO | Correo | Obligatoria con contrato en posición Contratante | Solicitudes y avisos |
| REPSE_PROVEEDOR_DOMICILIO | Texto por campos | Obligatoria para generar el modelo o el Anexo | **Nueva** (sección 12) |
| REPSE_PROVEEDOR_REP_NOMBRE, REPSE_PROVEEDOR_REP_CARACTER | Texto | Obligatorias con persona moral para generar el modelo o el Anexo | **Nuevas** (sección 12) |
| REPSE_PROVEEDOR_FOLIO | Texto (Folio REPSE, como en el padrón) | Obligatoria si algún contrato del Proveedor es especializado (F3-1) | La lee la NOM-017 (sustituye CT_REPSE_FOLIO) |
| REPSE_PROVEEDOR_AVISO_NUMERO, REPSE_PROVEEDOR_AVISO_FECHA, REPSE_PROVEEDOR_VIGENCIA | S, de la última verificación | — | Anexo; estado |
| REPSE_PROVEEDOR_ACTIVIDADES | S, de la última verificación | Lista: descripción y folio si existe | Actividad amparada |
| REPSE_PROVEEDOR_VERIFICACIONES | V | Sección 3.1 | — |
| REPSE_PROVEEDOR_ESTADO | S | Sección 3.2 | — |
| REPSE_PROVEEDOR_RIESGO | S | Sección 7 | — |
| REPSE_PROVEEDOR_RECLAMACIONES | V | Sección 7.3 | — |

### 2.2 Puertas de entrada (siempre la misma tabla)

- Alta en F3.
- Tercero de «Sí, servicio distinto» en F2-4: se da de alta y se crea su contrato en posición Contratante en «En preparación».
- Contratista de tipo «Servicios u obras especializadas» de la NOM-017 (Axia NOMs).
- **Sin Axia REPSE contratada**, la NOM-017 captura en esta tabla REPSE_PROVEEDOR_RAZON_SOCIAL, REPSE_PROVEEDOR_RFC y REPSE_PROVEEDOR_FOLIO, sin verificación. Al contratar la línea, se completan sin recaptura.
- **RFC repetido:** no se crea otro proveedor; se ofrece abrir el existente.
- **RFC igual al de un Cliente** del catálogo de clientes REPSE: alerta amarilla y factor de Reforzado (base común, 1.3).

---

## 3. Verificación y estado del Proveedor (F3-2)

### 3.1 Verificación (REPSE_PROVEEDOR_VERIFICACIONES)

| Campo | Validación |
|---|---|
| Fecha | Obligatoria |
| Resultado | Vigente · Vencido con renovación en trámite · Vencido · Cancelado · No localizado |
| Datos del padrón | Folio REPSE, número y fecha del aviso, vigencia y actividades tal como aparecen |
| Folio de ingreso de la renovación | Obligatorio con «Vencido con renovación en trámite» (lo da el Proveedor; se carga su acuse) |
| Archivo de la consulta | Captura o PDF; obligatorio |
| Quién y origen | B; manual · automática (solo si se confirma F-2) **[DEPENDE PLATAFORMA F-2]** |

Se crea desde la ficha del Proveedor o desde el renglón del Proveedor en la revisión mensual (base común, 4), sin recaptura.

### 3.2 Estado (REPSE_PROVEEDOR_ESTADO)

| Estado | Cuándo | Efecto |
|---|---|---|
| Verificado | Verificación del mes en curso con resultado Vigente | Permite Vigente y visto bueno, si cada actividad del contrato está amparada |
| Verificación pendiente | Sin verificación en el mes en curso y la última fue Vigente | Amarillo; **visto bueno Retenido** hasta verificar. No cambia el estado de los contratos ya Vigentes |
| Vencido con renovación en trámite | Resultado así, con folio de ingreso cargado | Rojo, **sin bloqueo** (criterio de D8) |
| Sin registro vigente | Vencido sin folio de ingreso, Cancelado o No localizado | **Bloqueo:** el contrato no pasa a Vigente o queda «Suspendido por registro»; visto bueno Retenido; tarea de terminación; aviso al área usuaria y a la NOM-017 |

### 3.3 Actividad amparada

Cada actividad del contrato (REPSE_CONTRATO_ACTIVIDADES) se liga a una actividad de REPSE_PROVEEDOR_ACTIVIDADES; la liga la hace el responsable y queda en bitácora. Actividad sin liga: bloqueo, como «Sin registro vigente», para ese contrato.

### 3.4 Verificación de la propia Empresa (REPSE_CONTRATO_VERIFICACION en posición Contratante)

| Campo | Fuente |
|---|---|
| Objeto social y actividad de la Empresa | PATRON_OBJETO_SOCIAL **[DEPENDE AXIA RH, encargo del 20/12/2026; mientras tanto, el acta de la entrevista inicial (ACTA) con su fecha]** y PATRON_ACTIVIDAD |
| Cruce automático (R4) | Si la Empresa también es prestadora: ¿la actividad contratada coincide con una de REPSE_ACTIVIDADES de la Empresa? |
| Coincidencia | Sí · No; con «Sí» del cruce, el análisis es obligatorio |
| Análisis | Texto del responsable |
| Conclusión | No forma parte · Forma parte |

- «Forma parte»: bloqueo (el contrato no pasa a Vigente, no se genera el Anexo, no hay visto bueno).
- Si el contrato con el Proveedor se liga a un contrato con un Cliente en posición Prestadora (R4) y la actividad coincide, aplica también la alerta de tercero de F2-4 en ese contrato.
- Se repite en cada prórroga y cuando cambien el objeto social o las actividades de la Empresa.

---

## 4. Contrato en posición Contratante

Usa la entidad REPSE_CONTRATOS de F2 con REPSE_CONTRATO_POSICION = Contratante y estos campos propios:

| Variable | Tipo | Validación | Qué activa |
|---|---|---|---|
| REPSE_CONTRATO_PROVEEDOR | Proveedor del catálogo | Obligatoria | Verificación, visto bueno, documentación |
| REPSE_CONTRATO_PERSONAL_PROVEEDOR | Sí · No · No sé | Obligatoria, sin valor por omisión | Alcance de F3 (4.1) |
| REPSE_CONTRATO_AREA_USUARIA | Usuario de la plataforma | Obligatoria | Recepción del servicio (F5, 5.2); guía (4.4) |

### 4.1 Clasificación (F3-1)

Pregunta: «¿Personas trabajadoras del Proveedor ejecutarán el servicio en beneficio de la Empresa, en sus instalaciones o fuera de ellas?»

| Respuesta | Efecto |
|---|---|
| Sí | Servicio especializado: F3 completo |
| No (bienes, arrendamiento sin operador, licencias) | El Proveedor queda en el catálogo; el contrato sale de F3 (no se exige verificación, Anexo, visto bueno ni documentación) |
| No sé | Se trata como «Sí» hasta que el responsable registre un análisis con su fuente |

Cambiar a «No» exige análisis con fuente en bitácora. Si después el Proveedor incorpora personal (la NOM-017 o el área usuaria lo hacen visible), el responsable cambia la respuesta y empieza la verificación.

### 4.2 Estados

Los de F2 (sección 2). **Vigente** = ejemplar firmado por ambas partes; Proveedor Verificado (o Vencido con renovación en trámite) **al momento de pasar a Vigente**, con todas las actividades amparadas; verificación de la Empresa «No forma parte»; inicio llegado; término no vencido. Después, una verificación pendiente del mes solo retiene el visto bueno (3.2). «Suspendido por registro» cuando el Proveedor queda «Sin registro vigente» o pierde una actividad del contrato.

### 4.3 Vías y bloqueo de generación

- **(a) Modelo de la Empresa** (CC-1, sección 10.1), con las cláusulas del Anexo integradas.
- **(b) Contrato del Proveedor cargado,** con la lista de revisión de F2 (sección 5) y el **Anexo REPSE del contratante** (CC-2, sección 10.2) para cubrir lo que falte. Con «Con faltante de contenido mínimo», visto bueno solo por excepción.
- **Bloqueo** de CC-1 y CC-2: Proveedor «Sin registro vigente», actividad no amparada o conclusión «Forma parte».

### 4.4 Guía al área usuaria (R7)

Al asignar el área usuaria se le muestra, con casilla de lectura: «El personal del Proveedor recibe instrucciones solo de su coordinador. Comunica tus necesidades por escrito al coordinador del Proveedor. No des instrucciones directas a su personal ni lo trates como personal de la Empresa.» En Reforzado, cada tres meses se le pregunta si se cumple (F5, 2.2).

---

## 5. CFDI recibidos, pagos y visto bueno (F3-3)

### 5.1 CFDI recibidos (REPSE_CFDI_RECIBIDOS)

- **Carga:** XML del CFDI del Proveedor (lote o uno por uno) con el lector de la base común (5). Se asocia al Proveedor por RFC emisor y al contrato (si hay varios, el responsable elige); se captura el periodo de servicio que ampara. Un anticipo se marca como tal.
- **Pago:** fecha y monto (captura del área de pagos, en bitácora, o lectura del complemento de pago que emita el Proveedor). El pago abre la documentación del mes (sección 6).

### 5.2 Visto bueno (REPSE_PAGO_VISTO_BUENO)

Se calcula por CFDI al pedirlo y el día de pago programado, si se captura.

| Requisito | Fuente | Si falta |
|---|---|---|
| Contrato Vigente (o Con faltante de contenido mínimo, solo por excepción) | 4.2 | Retenido: «Contrato no vigente» |
| Proveedor verificado en el mes (Verificado, o Vencido con renovación en trámite con folio de ingreso: criterio de D8) y actividad amparada | 3.2, 3.3 | Retenido: «Verifica el registro del Proveedor este mes» |
| Documentación de pagos anteriores sin vencidos | Sección 6 | Retenido: «Documentación vencida de {{mes}}» |
| Recepción del servicio del periodo (tácita o expresa según el nivel) | F5, 5.2 | Retenido: «Falta la recepción del servicio de {{mes}}». No aplica a un anticipo; el pago siguiente exige la recepción |

- **Resultado:** Liberado · Retenido (con causas) · Liberado por excepción.
- **Liberado por excepción:** solo REPSE_AUTORIZADOR_EXCEPCIONES (por omisión, el Administrador), **que no puede ser quien la pidió**; motivo obligatorio; bitácora; factor de Reforzado durante EXCEPCION_FACTOR_MESES meses.
- **Aviso al área de pagos** (REPSE_DESTINO_PAGOS): lista de CFDI con su estado, por notificación de la plataforma, cada vez que cambia un estado y el día de pago programado.

---

## 6. Documentación de cada pago (REPSE_DOC_PROVEEDOR, F3-4)

### 6.1 Contenido

Nace con el primer pago al Proveedor en el mes. Por Proveedor y mes de pago:

| Renglón | Periodo | Plazo | Si falta al vencer |
|---|---|---|---|
| Declaración del IVA del Proveedor del mes del pago y su acuse de pago | Mes del pago | DOC_IVA (normativo) | «Vencida»: tarea al área fiscal de complementaria |
| CFDI de nómina del personal que prestó el servicio | Periodo de servicio de cada CFDI pagado | DOC_ISR (interno) | Marca «Deducción en riesgo» |
| Recibo bancario del entero de retenciones de ese personal | Ídem | Ídem | Ídem |
| Comprobante del pago de cuotas al IMSS | Ídem | Ídem | Ídem |
| Comprobante del pago de aportaciones al INFONAVIT | Bimestre que contiene el periodo | Ídem | Ídem |

### 6.2 Solicitud al Proveedor

En los días CONFIRMACION_SOLICITUD del mes siguiente al pago, la plataforma prepara una solicitud por Proveedor con la lista de lo que falta y el plazo; el responsable las confirma en lote. Recordatorio preparado DOCPROV_RECORDATORIO días naturales antes del vencimiento. Nunca envío automático. El correo no lleva datos de personas.

> Asunto: Documentación de los pagos de {{mes de pago}} — {{PATRON_RAZON_SOCIAL}}
>
> {{REPSE_PROVEEDOR_RAZON_SOCIAL}}:
>
> Conforme a nuestro contrato {{REPSE_CONTRATO_NUMERO}} y a las disposiciones fiscales, le pedimos enviarnos, a más tardar el {{vencimiento}}, la siguiente documentación de los pagos que le hicimos en {{mes de pago}}: [lista de faltantes por CFDI y periodo]. Puede responder a este correo con los archivos. Mientras haya documentación vencida, los pagos siguientes pueden retenerse en los términos del contrato.
>
> {{PATRON_RAZON_SOCIAL}}

### 6.3 Carga, lectura y cruce

La Empresa carga lo que recibe. La plataforma lee los XML de nómina (CURP, NSS, periodo, RFC del patrón emisor) y los cruza con la lista del personal del Proveedor (NOM017_CONTRATISTA_PERSONAL o la lista mensual de Reforzado) y con el número aproximado del contrato. Amarillo por renglón si no coinciden personas, periodo o emisor, con botón «Pide la corrección» que prepara otra solicitud.

### 6.4 Estados y semáforo

`En espera → Completa | Incompleta (con faltantes) → Vencida (IVA) · Deducción en riesgo (ISR)`

- Gris hasta el día 1 del mes siguiente al pago; amarillo mientras falte algo; rojo desde DOCPROV_ROJO días hábiles antes del vencimiento; «Vencida» después.
- **Al vencer sin el IVA:** tarea a REPSE_DESTINO_FISCAL «Presenta complementaria disminuyendo el acreditamiento de {{mes}}» (REPSE-COMPIVA-aaaa-mm). **[DEPENDE corte F3, VII.3: plazo de la complementaria]** mientras tanto, plazo interno de diez días hábiles.
- **Sin el ISR:** marca «Deducción en riesgo» por pago, visible a REPSE_DESTINO_FISCAL, hasta completarlo. **[DEPENDE corte F3, VII.6: momento en que se requiere para deducir]** el texto de la marca dice «Sin esta documentación, el pago no es deducible» sin afirmar desde cuándo.
- Documentación vencida retiene el visto bueno de los pagos siguientes y sube a Reforzado.

---

## 7. Estado del riesgo (REPSE_PROVEEDOR_RIESGO, F3-7)

### 7.1 Causas

| Color | Causas |
|---|---|
| Amarillo | Documentación incompleta no vencida · verificación pendiente · recepción con observaciones |
| Rojo | Documentación vencida de cuotas o aportaciones · opinión negativa (Reforzado) · requerimiento a la Empresa como responsable solidaria (REPSE_NOTIFICACIONES) · reclamación de una persona del Proveedor · Proveedor sin registro vigente · respuesta «A veces» o «Sí» en la revisión trimestral de instrucciones |
| Verde | Ninguna de las anteriores |

### 7.2 Al entrar en rojo

- Tarea «Requiere al Proveedor» con correo preparado (confirmación del responsable).
- Retención de los pagos conforme al Anexo (visto bueno Retenido por la causa).
- Nivel Reforzado en sus contratos.
- Alerta REPSE-PG-06 en el panel general.

### 7.3 Reclamaciones (REPSE_PROVEEDOR_RECLAMACIONES)

Fecha, persona (nombre), materia (laboral · seguridad social · vivienda · otra), autoridad o tribunal, archivo, estado (Abierta · Concluida). Fecha y materia obligatorias. Sin otros datos sensibles. La carpeta del contrato y de la persona (CFDI recibidos, comprobantes, documentación) se exporta como variante 4 de F6.

---

## 8. Plan anual, calendario y conservación

| PAC_ID | Calendario | Plan anual | Referencia | Destinatario |
|---|---|---|---|---|
| REPSE-DOCPROV-proveedor-aaaa-mm | Último día del mes siguiente al pago | Sí | Plazo normativo (IVA); plazo interno (ISR) | REPSE_RESPONSABLE_PROVEEDORES |
| REPSE-COMPIVA-aaaa-mm | Al vencer la documentación | Sí | Plazo interno mientras no se cierre el plazo legal | REPSE_DESTINO_FISCAL |
| Revisión mensual (renglones de proveedores) | La de la base común | La de la base común | Plazo interno | REPSE_RESPONSABLE_PROVEEDORES |
| Recepción del servicio | Fecha de la aceptación tácita | No | Plazo interno | REPSE_CONTRATO_AREA_USUARIA |

Conservación: C2 (contratos), C5 (expediente), C9 (verificaciones), C10 (CFDI recibidos, pagos, visto bueno, documentación y solicitudes), C11 (carpetas del beneficiario) de la base común, 11.

---

## 9. Datos personales y accesos

- Los XML de nómina del Proveedor son datos de personas de un tercero: los ven solo REPSE_RESPONSABLE_PROVEEDORES, REPSE_DESTINO_FISCAL y los perfiles con acceso a nómina. El área usuaria y el área de pagos ven estados, no archivos.
- Se pide solo lo que exige la ley (6.1) y, en Reforzado, la lista del personal en los centros de la Empresa.
- El NSS del personal del Proveedor solo entra a la carpeta del beneficiario si hay diligencia o requerimiento (F6, 7).

---

## 10. Textos

Arial; sin marca AEXIS ni AXIA; genéricos. Los plazos contractuales quedan fijos en el texto.

### 10.1 CC-1 Contrato de prestación de servicios especializados (modelo de la Empresa, posición Contratante)

> CONTRATO DE PRESTACIÓN DE SERVICIOS ESPECIALIZADOS que celebran, por una parte, {{PATRON_RAZON_SOCIAL}}, representada por {{REP_NOMBRE}} en su carácter de {{REP_CARACTER}}, a quien en lo sucesivo se denominará «la Empresa», y por la otra, {{REPSE_PROVEEDOR_RAZON_SOCIAL}}[SI REPSE_PROVEEDOR_TIPO_PERSONA = Moral], representada por {{REPSE_PROVEEDOR_REP_NOMBRE}} en su carácter de {{REPSE_PROVEEDOR_REP_CARACTER}}[FIN SI], a quien en lo sucesivo se denominará «el Proveedor», al tenor de las siguientes declaraciones y cláusulas.

Se integra con: las cláusulas A1 a A13 del Anexo (10.2) como cláusulas 1 a 13, y estas:

> **14. Contraprestación y pago.** La Empresa pagará al Proveedor {{REPSE_CONTRATO_MONTO}}, más el impuesto al valor agregado. El Proveedor emitirá un comprobante fiscal digital por cada periodo de servicio, que identificará este contrato y el periodo que ampara. La Empresa pagará cada comprobante dentro de los treinta días naturales siguientes a su recepción, salvo lo previsto en la cláusula 6.
>
> **15. Confidencialidad.** Cada parte guardará confidencialidad sobre la información de la otra que conozca con motivo de este contrato y solo la usará para cumplirlo. Esta obligación subsistirá después de su terminación, salvo respecto de la información que sea pública o que deba entregarse a una autoridad competente.
>
> **16. Terminación.** Este contrato termina: a) al llegar su término sin convenio de prórroga; b) por acuerdo de las partes, que conste por escrito; c) respecto de los servicios afectados, en el supuesto de la cláusula 7; d) si la Empresa concluye que los servicios forman parte de su objeto social o de su actividad económica preponderante, mediante aviso por escrito al Proveedor, sin pena convencional ni indemnización, y e) por incumplimiento grave de cualquiera de las partes, mediante aviso por escrito a la otra con quince días naturales de anticipación, si en ese plazo el incumplimiento no se subsana. En todos los casos, la Empresa pagará los servicios recibidos hasta la fecha de terminación, sin perjuicio de la cláusula 6.
>
> **17. Comunicaciones.** Las comunicaciones se harán por escrito a los domicilios de las declaraciones o por correo electrónico: la Empresa, {{PATRON_CORREO}}; el Proveedor, {{REPSE_PROVEEDOR_CORREO}}. Cualquier cambio surtirá efectos desde que se comunique por escrito.
>
> **18. Firma.** Este contrato se firma por duplicado [SI firma autógrafa]en forma autógrafa[FIN SI][SI firma electrónica]mediante firma electrónica avanzada, que las partes reconocen con los mismos efectos que la autógrafa[FIN SI], en la fecha de la última firma. Forman parte de él los Anexos A y B.

Anexos A (servicios y actividad del aviso del Proveedor que los ampara) y B (lugares y personal estimado), con el formato de F2.

### 10.2 CC-2 Anexo REPSE del contratante (vía del contrato del Proveedor)

> **ANEXO REPSE al contrato {{referencia del contrato del Proveedor}}, de fecha {{fecha}}, celebrado entre {{PATRON_RAZON_SOCIAL}} («la Empresa») y {{REPSE_PROVEEDOR_RAZON_SOCIAL}} («el Proveedor»).** Las partes agregan este anexo al contrato citado para cumplir las disposiciones sobre servicios especializados. En las materias que regula, este anexo prevalece sobre lo que disponga el contrato.

> **A1. Declaraciones del Proveedor.** El Proveedor declara que [SI REPSE_PROVEEDOR_TIPO_PERSONA = Moral]es una sociedad constituida conforme a las leyes mexicanas, cuyo objeto social comprende los servicios materia de este contrato, y que su representante cuenta con facultades suficientes para obligarla[FIN SI][SI REPSE_PROVEEDOR_TIPO_PERSONA = Física]es una persona física con actividad empresarial cuyas actividades económicas comprenden los servicios materia de este contrato[FIN SI]; que su Registro Federal de Contribuyentes es {{REPSE_PROVEEDOR_RFC}} y su domicilio es {{REPSE_PROVEEDOR_DOMICILIO}}; que está inscrito en el Registro de Prestadoras de Servicios Especializados u Obras Especializadas con el Folio REPSE {{REPSE_PROVEEDOR_FOLIO}}, conforme al aviso de registro número {{REPSE_PROVEEDOR_AVISO_NUMERO}} de fecha {{REPSE_PROVEEDOR_AVISO_FECHA}}[SI REPSE_PROVEEDOR_ESTADO = Verificado], vigente hasta el {{REPSE_PROVEEDOR_VIGENCIA}}[FIN SI][SI REPSE_PROVEEDOR_ESTADO = Vencido con renovación en trámite], cuya vigencia concluyó el {{REPSE_PROVEEDOR_VIGENCIA}}, y que presentó en tiempo la solicitud de renovación con folio de ingreso {{folio de ingreso de la última verificación}}, que se encuentra en trámite[FIN SI]; que los servicios corresponden a las actividades registradas que se identifican en el Anexo A, y que las personas trabajadoras que los presten son suyas, están inscritas en el Instituto Mexicano del Seguro Social y reciben su salario y sus prestaciones de él.
>
> **A2. Declaración de la Empresa.** La Empresa declara que los servicios contratados no forman parte de su objeto social ni de su actividad económica preponderante.
>
> **A3. Objeto y lugares.** El Proveedor prestará a la Empresa los servicios especializados del Anexo A, con personal propio y bajo su exclusiva responsabilidad, en los lugares del Anexo B, con el número aproximado de personas trabajadoras que ahí se indica. Cuando la estimación cambie de forma relevante, las partes firmarán un Anexo B actualizado.
>
> **A4. Personal del Proveedor.** El personal del Proveedor es contratado, dirigido, supervisado y pagado exclusivamente por él. La Empresa comunicará sus requerimientos por escrito al coordinador que el Proveedor designe y no dará instrucciones directas a ese personal. El Proveedor identificará a su personal en las instalaciones de la Empresa mediante gafete o credencial con su imagen, su nombre y el nombre del Proveedor.
>
> **A5. Documentación de cada pago.** El Proveedor entregará a la Empresa, por cada pago que reciba, a más tardar el último día del mes siguiente a aquel en que lo reciba: copia de los comprobantes fiscales por concepto de pago de salarios de las personas trabajadoras que le hayan proporcionado el servicio; el recibo de pago de la declaración de entero de las retenciones de impuestos de esas personas; el pago de las cuotas obrero-patronales al Instituto Mexicano del Seguro Social y de las aportaciones al Instituto del Fondo Nacional de la Vivienda para los Trabajadores, y copia de la declaración del impuesto al valor agregado del periodo en que recibió el pago y del acuse de su pago. La entrega se hará por correo electrónico a {{PATRON_CORREO}} o a la dirección que la Empresa designe por escrito.
>
> **A6. Retención de pagos.** Mientras el Proveedor no entregue la documentación de la cláusula anterior dentro de su plazo, la Empresa podrá retener los pagos pendientes, sin que la retención cause intereses, penas ni otra responsabilidad a su cargo. La Empresa pagará lo retenido dentro de los diez días hábiles siguientes a que reciba la documentación completa.
>
> **A7. Cancelación o negativa del registro.** Si la Secretaría del Trabajo y Previsión Social cancela el registro del Proveedor, niega su renovación o elimina una actividad del Anexo A, el Proveedor lo comunicará a la Empresa dentro de los cinco días hábiles siguientes a aquel en que le sea notificado. Desde la fecha de notificación quedará suspendida la prestación de los servicios afectados, sin responsabilidad para la Empresa, que pagará los servicios recibidos hasta esa fecha. Si dentro de los treinta días naturales siguientes el Proveedor no acredita un registro vigente que ampare esos servicios, la Empresa podrá dar por terminado el contrato respecto de ellos, sin pena convencional ni indemnización.
>
> **A8. Información para una inspección.** Si una autoridad inspecciona a la Empresa o le requiere información sobre estos servicios, el Proveedor le entregará, dentro de los dos días hábiles siguientes a su solicitud, la lista de las personas trabajadoras que prestan los servicios en el lugar de que se trate, con su número de seguridad social, el contrato vigente y la constancia de su inscripción en el Instituto Mexicano del Seguro Social, y le dará la colaboración que la diligencia requiera.
>
> **A9. Recepción del servicio.** La Empresa, por conducto del área que designe, manifestará cada mes su conformidad con los servicios o sus observaciones dentro de los diez días hábiles siguientes al cierre del mes; si no lo hace, se tendrán por recibidos para efectos de pago. El Proveedor documentará los servicios con los entregables, reportes u órdenes que las partes acuerden.
>
> **A10. Indemnidad.** El Proveedor es el único patrón de las personas trabajadoras que presten los servicios y responde por las obligaciones laborales, de seguridad social, de vivienda y fiscales derivadas de esas relaciones. Si alguna de esas personas o una autoridad reclama a la Empresa el cumplimiento de esas obligaciones, el Proveedor lo atenderá a su costa y reembolsará a la Empresa lo que esta pague por ese concepto, incluidos los gastos razonables de su defensa, sin perjuicio de lo dispuesto en el artículo 14 de la Ley Federal del Trabajo.
>
> **A11. Datos personales.** La documentación que el Proveedor entregue contiene datos personales de sus personas trabajadoras. La Empresa los tratará únicamente para verificar el cumplimiento de las obligaciones fiscales, laborales y de seguridad social relacionadas con este contrato y para atender requerimientos de autoridad; los conservará solo durante el plazo que exijan las disposiciones aplicables, y no los transferirá salvo a autoridades competentes.
>
> **A12. Seguridad para contratistas.** [SI existe la cláusula de seguridad para contratistas de Axia Compliance]{{texto de la cláusula de Axia Compliance}}[FIN SI][SI no existe]El personal del Proveedor cumplirá las reglas de seguridad y salud que la Empresa le entregue por escrito para sus instalaciones, que se agregan como anexo de este contrato.[FIN SI] **[DEPENDE AXIA COMPLIANCE]**
>
> **A13. Vigencia y prórroga.** Los servicios se prestarán del {{REPSE_CONTRATO_INICIO}} al {{REPSE_CONTRATO_FIN}}. Solo podrán prorrogarse mediante convenio por escrito firmado por ambas partes antes de su término.
>
> Este anexo se firma en la fecha de la última firma. Firmas de ambas partes.

Convenios de prórroga, Anexo B actualizado y terminación: los de F2 (CS-3 a CS-5), con «el Proveedor» en lugar de «el Cliente».

---

## 11. Pendientes que no bloquean la programación

| Pendiente (corte F3, VII) | Qué se programa mientras tanto |
|---|---|
| VII.1 Transitorios de la reforma a la LISR (DOF 13/11/2026) | Los requisitos de 6.1; revisar al cerrarse |
| VII.2 RMF 2027 | Sin facilidad; se pide lo legal |
| VII.3 Plazo de la complementaria del IVA | Plazo interno de diez días hábiles |
| VII.4 CFF 69-B y consulta de la lista | No se programa la consulta ni la alerta (E13 fuera de las reglas) |
| VII.5 Criterio oficial sobre servicios que requieren registro | Pregunta F3-1 con «No sé» como especializado |
| VII.6 Momento de la documentación para deducir | Marca «Deducción en riesgo» sin afirmar el momento |
| VII.7 LSS 15-A y Ley del INFONAVIT 29 Bis literales | Sin efecto en las reglas |
| VII.8 Cláusula de seguridad para contratistas | A12 en su forma alternativa |

---

## 12. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Alta de proveedor con RFC ya existente | Se ofrece abrir el existente; no se duplica |
| 2 | Contrato con «No sé» en F3-1 | Se trata como especializado; exige verificación |
| 3 | Cambiar «No sé» a «No» sin análisis | No se permite |
| 4 | Proveedor no localizado en el padrón | «Sin registro vigente»; contrato no pasa a Vigente; CC-1 y CC-2 bloqueados |
| 5 | Proveedor vencido con folio de ingreso cargado | Rojo sin bloqueo; A1 con la declaración condicional |
| 6 | Actividad del contrato sin liga a una actividad del aviso del Proveedor | Bloqueo de ese contrato |
| 7 | Actividad contratada coincide con REPSE_ACTIVIDADES de la Empresa | Análisis obligatorio; si el contrato se liga a uno con Cliente, alerta F2-4 en ese contrato |
| 8 | Día 1 del mes con contrato Vigente y sin verificación del mes | Contrato sigue Vigente; visto bueno Retenido hasta verificar |
| 9 | Visto bueno con documentación de agosto vencida | Retenido con causa; excepción solo por el autorizador distinto del solicitante |
| 10 | Excepción autorizada | Liberado por excepción; Reforzado seis meses |
| 11 | Pago del 10/10; al 30/11 falta el IVA | «Vencida»; tarea de complementaria al área fiscal; Reforzado; riesgo rojo si falta también cuotas |
| 12 | XML de nómina del Proveedor con personas que no están en su lista | Amarillo por renglón; solicitud de corrección preparada |
| 13 | Requerimiento del IMSS a la Empresa como solidaria | Riesgo rojo; tarea de requerir al Proveedor; retención; REPSE-PG-06 |
| 14 | Anticipo marcado | Visto bueno sin requisito de recepción; el pago siguiente lo exige |
| 15 | Empresa sin Axia REPSE con contratista en la NOM-017 | Proveedor en REPSE_PROVEEDORES con razón social, RFC y folio, sin verificación |

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_PROVEEDOR_DOMICILIO (**nueva**) | Del proveedor | Texto por campos | Obligatoria para generar CC-1 o CC-2 | Declaración A1 |
| REPSE_PROVEEDOR_REP_NOMBRE, REPSE_PROVEEDOR_REP_CARACTER (**nuevas**) | Del proveedor | Texto | Obligatorias con persona moral para generar CC-1 o CC-2 | Carátula y firma |

- **Por qué:** el corte F3 fijó la estructura del Anexo y del contrato, pero no los datos que necesita su carátula y su firma; sin ellos no se pueden generar. **Pedirlas al diccionario por encargo a Axia Plataforma** (las registra el Cerebro); verificadas contra el diccionario v1.27 y los cortes: no existen.
- **Las demás variables** son las del corte F3, VI.9, ya propuestas en el encargo a Axia Plataforma del 20/12/2026.
- **Se precisa:** «Vigente» en posición Contratante exige el Proveedor Verificado al pasar a Vigente; después, la verificación pendiente del mes solo retiene el visto bueno (3.2, 4.2).
- **Documentos nuevos para el catálogo de la plataforma:** CC-1 Contrato (Contratante) y CC-2 Anexo REPSE del contratante.
- **Texto nuevo de esta especificación** (para la revisión final del usuario): CC-1 y CC-2 completos; plazos contractuales de diez días hábiles para pagar lo retenido (A6), dos días hábiles para la información de inspección (A8), diez días hábiles de recepción (A9), treinta días naturales de pago (14) y quince días naturales de aviso por incumplimiento (16 e).
