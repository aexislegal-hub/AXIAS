# AXIA REPSE — F4. Obligaciones periódicas de la prestadora

Especificación para programación · versión 1.7 · 22/12/2026 · Hilo «Redactar especificaciones para programación» de Axia REPSE. **Aprobaciones del usuario provisionales hasta su revisión final.**

**Fuentes:** corte F4 (`axia-repse/cortes/Corte - F4 Obligaciones periódicas.md`, VI, con la nota de Cerebro del 18/12/2026); registro, D3, D4, D5, F4-1 a F4-6, F4-R (R1 a R8), C-1; corte F5, R5 y VI.5 (congruencia). **Lee primero** `00-base-comun-axia-repse.md` (lector de XML, envíos, tablas) y `F2-contratos.md`.

**Nota de Cerebro (23/12/2026, C-18), versión 1.7:** respuestas de Axia RH y Axia Plataforma a los encargos de C-16: codificación de los archivos (3.4) y origen del administrador y del registro patronal del Cliente (3.4.2).

**Nota de Cerebro (22/12/2026, C-16), versión 1.6:** sección 3.4 nueva, con los archivos de carga del ICSOE y del SISUB campo por campo, según los layouts oficiales que entregó el usuario. No cambian F4-1 a F4-6.

**Nota de Cerebro (21/12/2026, C-7), versión 1.3:** atiende dos encargos de Axia RH. La asignación de personas a contratos se lee de ASIGNACION_CONTRATOS y se retira la captura provisional (sección 7); la entrega de datos personales al Cliente cumple las condiciones del aviso de privacidad (4.5). No cambian F4-1 a F4-6.

**Nota de Cerebro (21/12/2026, C-10), versión 1.4:** el usuario decidió que la cédula del SUA limitada sí se ofrezca como entrega adicional; reglas en 4.5.

**Nota de Cerebro (21/12/2026, C-12), versión 1.5:** Axia RH entregó los datos del aviso de privacidad y, por decisión del usuario, la lista del personal y la cédula limitada solo incluyen a quien lo autorizó (AVISO_CLIENTES_CONSENT). Lo que exige la ley no depende de esa autorización. Cambian 4.1, 4.4, 4.5, 8, 9.1, 10 y los casos de prueba.

**Alcance:** posición Prestadora: carga mensual única, informes cuatrimestrales ICSOE y SISUB (hoja de preparación y acuses), paquete fiscal por Cliente y mes de cobro, fecha de cobro y uso de la asignación de personas a contratos que registra Axia RH. **Sin bloqueos** (D5, R8): todo es alerta. Con REPSE_ESTADO Vencido o Cancelado, los informes y paquetes se siguen debiendo. La plataforma no presenta los informes ante el IMSS ni el INFONAVIT.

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
  - Persona con REPSE_APLICA = Sí con XML de nómina y sin renglón en ASIGNACION_CONTRATOS en el mes → amarillo, botón «Asigna a su contrato» (7.3).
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

| Hoja | Contratos que entran | Por contrato | Por persona asignada (sección 7) | Tipo propuesto sin contratos |
|---|---|---|---|---|
| ICSOE | REPSE_CONTRATO_FECHA dentro del periodo | Objeto, actividades, inicio, fin | NSS, CURP, salario base de cotización (del XML) | «Sin información» |
| SISUB | Celebrados en el periodo y vigentes de periodos anteriores, marcados por separado (V-3 ✔) | Número de contrato: consecutivo numérico que la hoja asigna y conserva por contrato, igual en el archivo de contratos y en el de personas (V-2). Número del aviso sin el año (ejemplo oficial: AR65000). PDF del contrato, escritura y aviso de registro **solo la primera vez, si cambian o si el contrato es nuevo** (V-3). Monto: el del contrato al terminar el cuatrimestre; sin monto fijo, la hoja propone el total facturado del contrato en el cuatrimestre y el responsable lo confirma (V-4) | Salario base de aportación; aportaciones y amortizaciones del periodo | «Sin actividad» |
| Aviso de actualización | Convenios CS-3 y CS-6 del cuatrimestre anterior que cambian objeto, servicio o fechas (lista automática, R2) | Contrato, convenio, qué cambió | — | No hay obligación |

- **Persona en dos o más contratos del periodo:** en el ICSOE aparece en cada contrato con sus datos completos, sin repetirse dentro del mismo; en el SISUB, **un solo renglón por persona** con los números de contrato separados por puntos («1.2.3») (7.4). El total de personas de la hoja la cuenta una sola vez. *Nota de Cerebro (21/12/2026, C-15; corte de verificación de fuentes, V-1.)*
- **ICSOE, campo «Servicio»:** folio y descripción de la actividad registrada (F1, 1.1). *Nota de Cerebro (21/12/2026, C-15; corte de verificación de fuentes, V-5.)*
- **Descarga:** PDF y hoja de cálculo; además, los **archivos de carga en el formato oficial** del ICSOE y del SISUB (3.4).
- **Cruce previo (R7, reglas de F5):** antes de descargar, alerta amarilla si las personas por contrato se apartan del Anexo B más de REPSE_MARGEN_PERSONAS, si una persona asignada del periodo no está en la hoja de su contrato, o si el total de personas asignadas no coincide con la cédula del SUA del último mes del periodo (si se cargó).

### 3.3 Registro del informe presentado

| Campo | Validación |
|---|---|
| Sistema | ICSOE · SISUB |
| Periodo | — |
| Tipo | Normal · Sin información · Sin actividad · Datos continuos · Complementaria de corrección · Complementaria sin efectos · Aviso de actualización |
| Contratos incluidos | Seleccionados de la hoja |
| Fecha de presentación | Obligatoria |
| Folio de envío (SISUB) | Opcional; el acuse llega dentro de 48 horas |
| PDF cargados (SISUB) | Lista: contratos con su versión, escritura o constancia y aviso de registro; decide cuáles tocan en el siguiente periodo (3.4.2) |
| Acuse | Obligatorio para verde |
| Asignación leída | S: copia de los renglones de ASIGNACION_CONTRATOS con que se preparó la hoja, con fecha y hora (7.5) |
| Quién | B |

- **Complementarias:** contador por periodo; amarillo en la tercera; no se registra una quinta (COMPLEMENTARIAS_MAX) sin nota del responsable.
- **Requerimiento de corrección del IMSS o del INFONAVIT:** se registra en REPSE_NOTIFICACIONES (tipo «Requerimiento de corrección de informe», plazo CORRECCION_IMSS) ligado al informe.
- **Semáforo:** gris durante el cuatrimestre; amarillo desde el día 1 del mes de vencimiento; rojo desde INFORME_ROJO días hábiles antes sin acuse; «Vencido» después. El aviso de actualización tiene recordatorio el día INFORME_DIA (plazo interno) y vence el último día del mes.
- «Sin información» y «Sin actividad» se tratan como cualquier informe: tarea, acuse y semáforo (R1).

### 3.4 Archivos para la carga en el formato oficial

*Nota de Cerebro (22/12/2026, C-16): sección nueva con los layouts, el instructivo y las guías oficiales que entregó el usuario (`axia-repse/referencias/sisub-icsoe/`). Sustituye la marca [DEPENDE PLATAFORMA F-5] de 3.2: generar un CSV es texto plano y no requiere factibilidad.*

Junto con la hoja de preparación (3.2), el botón **«Descargar archivos de carga»** genera los archivos listos para subir a cada portal. El responsable los revisa en la vista previa y los sube él mismo: la plataforma no presenta informes (F4-6).

**Formato común** (reglas de pantallas y documentos v1.9, 1.14): ANSI (Windows-1252), sin BOM; los encabezados oficiales se copian tal cual, y el que lleva una coma va entre comillas. Se confirma con la primera carga real ◐. Al descargar se avisa: «Suba el archivo tal como se descargó. Si lo abre y lo guarda en Excel, se pierden los ceros a la izquierda». La descarga queda en la bitácora con la huella del archivo.

#### 3.4.1 ICSOE (IMSS): carga masiva de personas trabajadoras

Un archivo por contrato del periodo, con las personas asignadas a ese contrato en el cuatrimestre (7.2). Los datos del contrato se capturan en la pantalla del ICSOE con lo que muestra la hoja (3.2).

| Columna | Dato | Origen | Formato |
|---|---|---|---|
| 1 | NSS | TRAB_NSS (Axia RH) o, si falta, el NSS del XML de nómina | 11 dígitos, como texto, con sus ceros a la izquierda |
| 2 | CURP | TRAB_CURP o la del XML de nómina | 18 caracteres alfanuméricos |
| 3 | Salario base de cotización | El del último XML de nómina de la persona en el cuatrimestre | Número con dos decimales, sin separador de miles ni signo |

- **CSV** separado por comas, en el orden de la plantilla oficial del IMSS, sin fórmulas. Por omisión, sin renglón de encabezado: es lo que deja el botón «Exportar a CSV» de la plantilla. Se confirma con la primera carga real ◐.
- **Hasta 3,000 personas y 15 MB por archivo.** Si un contrato tiene más, se generan archivos numerados («-1», «-2»…).
- **Validación previa:** NSS de 11 dígitos, CURP de 18 caracteres y salario numérico con dos decimales. El renglón que no cumpla se marca en rojo y el archivo no se descarga hasta corregirlo. Es solo una revisión de formato: el IMSS coteja NSS y CURP al recibir el archivo.

#### 3.4.2 SISUB (INFONAVIT): tres archivos por RFC

Se presenta **por RFC**, con todos los registros patronales de la Empresa en los mismos archivos. Cada archivo conserva **los tres renglones de encabezado del layout oficial, sin cambios**, y debajo un renglón por registro.

**Reglas de texto, para los tres archivos (instructivo, 4):**

- CSV separado por comas, sin fórmulas, sin celdas vacías y sin salto de línea al final del archivo.
- En textos y números no se usan comas, puntos, guiones, diagonales, comillas ni acentos; la Ñ se escribe N. El sistema los quita al generar el archivo. Solo el correo electrónico conserva sus caracteres especiales.
- Las fechas van como DD/MM/AAAA, y 31/12/9999 si no hay fecha. Los números de contrato del archivo de personas se separan con puntos («1.2.3»).
- Los montos se escriben sin formato de moneda ni de miles, con punto decimal.
- Un dato de texto sin valor se escribe NA.
- NSS, registro patronal y código postal van como texto, con sus ceros a la izquierda.
- Municipio y entidad federativa se escriben completos, sin abreviar.

**A. Información del sujeto obligado** (un renglón)

| # | Campo del layout | Origen | Regla |
|---|---|---|---|
| 1 y 2 | Cuatrimestre y año | Periodo de la hoja | Un dígito (1 enero-abril · 2 mayo-agosto · 3 septiembre-diciembre); año de cuatro dígitos |
| 3 | RFC | PATRON_RFC | 12 posiciones (moral) o 13 (física) |
| 4 | Razón social | PATRON_RAZON_SOCIAL | Con el tipo de sociedad, como en la constancia de situación fiscal; hasta 300 caracteres |
| 5 | Correo | PATRON_CORREO | El instructivo dice «hasta 20 caracteres» ◐ (parece errata): si el correo es más largo, aviso amarillo sin bloqueo |
| 6 | Teléfono | PATRON_TELEFONO | 10 dígitos |
| 7 | Registro patronal | CENTRO_REGISTRO_PATRONAL del centro cuyo domicilio es el fiscal; si ese registro no tiene personal REPSE, el que elija el responsable | 11 posiciones |
| 8 a 16 | Domicilio fiscal | PATRON_DOMICILIO, por campos | Entre calles: NA si no se capturaron |
| 17 | Representante legal | REP_NOMBRE del representante con poder de administración | Persona física: su nombre |
| 18 | Administrador único | PATRON_ACTA_DATOS, administrador único o presidente del consejo (campo aceptado por Axia RH el 22/12/2026) | Si es el mismo que el representante, se repite. Persona física: NA |
| 19 a 23 | Escritura, notario (nombre y número), fecha y folio mercantil | PATRON_ACTA_DATOS, por campos | Persona física: 0 · NA · 0000 · 31/12/9999 · 0000 |
| 24 | Aportaciones sin crédito | Suma de los dos bimestres, solo de las personas de los contratos (C3) | Propuesta del sistema si se cargó el SUA de los bimestres; si no, la captura el responsable |
| 25 | Aportaciones con crédito | Igual, de las personas con INFONAVIT_CREDITO = Sí | Igual |
| 26 | Amortizaciones | Suma de las deducciones por crédito de vivienda (tipo 010) de los XML de nómina de esas personas en los dos bimestres | Propuesta del sistema; el responsable la confirma |
| 27 | Registro en la STPS | REPSE_AVISO_NUMERO del aviso vigente, **sin el año** y sin caracteres especiales (`ARR-12345/2026` → `ARR12345`) | Ejemplo oficial: AR65000. No es el folio de la actividad |

**B. Detalle del contrato** (un renglón por contrato del periodo: celebrados en el cuatrimestre y vigentes de periodos anteriores, 3.2)

| # | Campo del layout | Origen | Regla |
|---|---|---|---|
| 1 a 3 | Cuatrimestre, año y RFC | Como en A | Igual en los tres archivos |
| 4 | Número de contrato | REPSE_CONTRATO_NUM_SISUB | Consecutivo numérico que se asigna la primera vez que el contrato entra al SISUB y no cambia (V-2); hasta 20 caracteres |
| 5 | Tipo de contrato | «Por tiempo» | Los contratos de esta línea siempre tienen término (F2-6). El layout ofrece tipos propios de contratos laborales ◐ |
| 6 | Objeto | REPSE_CONTRATO_OBJETO | Hasta 300 caracteres |
| 7 | Monto | REPSE_CONTRATO_MONTO con Iguala o Mixto; con Por evento, el total facturado del contrato en el cuatrimestre como propuesta que confirma el responsable (V-4) | Monto al terminar el cuatrimestre; hasta 20 caracteres |
| 8 | Vigencia | REPSE_CONTRATO_FIN | DD/MM/AAAA ◐ (el instructivo la define como la fecha que fija la duración) |
| 9 y 10 | Inicio y término | REPSE_CONTRATO_INICIO y REPSE_CONTRATO_FIN | DD/MM/AAAA |
| 11 | Personas estimadas al mes | REPSE_CONTRATO_PERSONAS | Entero |
| 12 y 13 | RFC y razón social del Cliente | CLIENTE_RFC y CLIENTE_RAZON_SOCIAL | Cliente extranjero: RFC genérico |
| 14 | Registro patronal del Cliente | CLIENTE_REGISTRO_PATRONAL (opcional; Axia RH) | Vacía: el archivo pone 12345678912, como indica el instructivo; ese número no se captura como dato |
| 15 a 23 | Domicilio fiscal del Cliente | CLIENTE_DOMICILIO_FISCAL, por campos | Código postal de 5 dígitos |
| 24 y 25 | Correo y teléfono del Cliente | CLIENTE_CORREO_ENTREGAS y CLIENTE_TELEFONO | NA si falta el teléfono |

**C. Detalle de trabajadores** (un renglón por persona y bimestre del cuatrimestre)

| # | Campo del layout | Origen | Regla |
|---|---|---|---|
| 1 a 2 | Cuatrimestre y año | Como en A | — |
| 3 | Bimestre | Bimestre del año (1 a 6) | Dos por cuatrimestre: 1 y 2, 3 y 4, o 5 y 6 |
| 4 | RFC | PATRON_RFC | — |
| 5 | Número de contrato | REPSE_CONTRATO_NUM_SISUB de cada contrato de la persona en el bimestre | Un solo renglón por persona y bimestre, con los contratos separados por puntos (V-1); hasta 30 caracteres |
| 6 | Registro patronal | CENTRO_REGISTRO_PATRONAL del centro de adscripción de la persona | Debe ser uno de los registros del archivo A o del alta de la persona; si el NSS no corresponde a ese registro, el INFONAVIT rechaza el renglón |
| 7 | NSS | TRAB_NSS | 11 dígitos, como texto |
| 8 a 14 | Domicilio del centro de trabajo | Domicilio del lugar del contrato donde la persona prestó el servicio la mayor parte del bimestre (ASIGNACION_CONTRATOS y REPSE_CONTRATO_LUGARES); con varios, el último del bimestre | Se repite en cada renglón; NA en número interior si no hay |
| 15 | Percepciones variables | Las del bimestre inmediato anterior que sirvieron para el salario base de aportación | Se capturan o se importan (abajo) |
| 16 | Percepciones fijas | Las efectivamente pagadas en el bimestre | Igual |
| 17 | Días de incapacidad | Suma de los días de incapacidad de los XML de nómina de la persona en el bimestre | Propuesta del sistema; 0 si no hay |
| 18 | Percepciones no integrables al salario base de aportación | Pagadas en el bimestre | Se capturan o se importan |
| 19 | Salario no excedente | Salario base de cotización del último XML de nómina del bimestre, topado en 25 UMA con la tabla de UMA vigente | Propuesta del sistema |

- **Montos por persona (15, 16 y 18):** el sistema no los deduce de los XML, porque clasificarlos como fijos, variables o no integrables depende de cómo la Empresa integra el salario en el SUA. La pantalla ofrece una plantilla con NSS y bimestres precargados para llenarla con el sistema de nómina e importarla, o la captura directa. El archivo no se descarga con campos vacíos.
- **PDF que se suben al SISUB** (contratos con sus convenios, escritura constitutiva y sus modificaciones o, si es persona física, constancia de situación fiscal de no más de tres días, y aviso de registro de la STPS): **solo la primera vez, si cambian o si el contrato es nuevo** (V-3). La hoja lista cuáles tocan en el periodo, según lo que guarda REPSE_INFORMES de los periodos anteriores.
- **Sin actividad:** si no hay contratos ni personas en el cuatrimestre, no se generan los archivos B y C y la hoja propone el tipo «Sin actividad» (3.2).
- **Validación previa:** sin celdas vacías; RFC y cuatrimestre iguales en los tres archivos; cada número de contrato del archivo C existe en el archivo B; NSS y registros patronales de 11 posiciones; códigos postales de 5 dígitos. Lo que falle se marca en rojo con el campo y el renglón, y no se descarga hasta corregirlo.
- **Después de subirlo:** el INFONAVIT da un folio al recibir el envío y el acuse dentro de 48 horas. El responsable registra el folio y, cuando llegue, el acuse (3.3); sin acuse, el informe sigue en amarillo.

---

## 4. Paquete por Cliente y mes de cobro (REPSE_PAQUETES, F4-2 a F4-5)

### 4.1 Nacimiento y contenido

- **Nace** al registrarse el primer cobro de un CFDI de ingreso de ese Cliente en el mes (sección 5). Un paquete por Cliente y mes de cobro, aunque el Cliente tenga varios contratos.
- **Contenido legal (siempre):**

| Renglón | Periodo | Fuente |
|---|---|---|
| Declaración del IVA del mes de cobro y su acuse de pago | Mes de cobro | Carga mensual, renglón 5 |
| CFDI de nómina de las personas asignadas a los contratos del Cliente | Periodo de servicio de cada CFDI cobrado | Carga mensual, renglón 1, solo de las personas con renglón de ASIGNACION_CONTRATOS en ese contrato y periodo (sección 7) y con AVISO_CLIENTES_FECHA (4.5). No depende de AVISO_CLIENTES_CONSENT |
| Recibo del entero de retenciones del ISR | Ídem | Renglón 2 |
| Comprobante del pago de cuotas IMSS | Ídem | Renglón 3 |
| Comprobante del pago de aportaciones INFONAVIT del bimestre | Bimestre que contiene el periodo | Renglón 4 |

- **Contenido contractual (solo lo marcado en REPSE_CONTRATO_ENTREGAS):** opiniones de cumplimiento (de REPSE_REVISIONES, sin recaptura, R5); acuses del ICSOE y del SISUB del último periodo **[DEPENDE corte F4, VII.6: si el acuse muestra otros clientes, no se envía hasta definirlo]**; lista del personal asignado, solo con nombre, puesto y actividad registrada, y cédula del SUA limitada, las dos solo con quien autorizó su entrega (4.5).
- **Una persona que atendió a dos Clientes** en el periodo: su CFDI va completo a ambos paquetes; no se divide (7.4).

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
> [SI el envío incluye el aviso de privacidad (4.5)]En el mismo enlace encontrará el aviso de privacidad con el que informamos a nuestras personas trabajadoras de esta entrega. Sus datos se le comunican únicamente para que acredite la deducción y el acreditamiento de sus pagos y el cumplimiento de las obligaciones laborales y de seguridad social relacionadas con el contrato, y para que atienda requerimientos de autoridad.[FIN SI]
>
> [SI el envío lleva la lista del personal o la cédula limitada]La relación del personal y la de cuotas incluyen a las personas que autorizaron su entrega.[FIN SI]
>
> [SI faltantes]Queda pendiente la siguiente documentación, que le enviaremos en cuanto se genere, previsiblemente el {{fecha estimada}}: [lista].[FIN SI]
>
> La documentación contiene datos personales de nuestras personas trabajadoras; le pedimos tratarlos conforme a la cláusula de datos personales de nuestro contrato.
>
> {{PATRON_RAZON_SOCIAL}}

Con REPSE_ESTADO = Vencido con renovación en trámite, la línea del registro dice: «Nuestro registro: Folio REPSE {{REPSE_FOLIO}}; renovación presentada el {{REPSE_RENOVACION_FECHA}}, folio de ingreso {{REPSE_RENOVACION_FOLIO}}, en trámite.»

La frase sobre la autorización se imprime siempre que vaya la lista o la cédula, aunque todas las personas hayan autorizado: así no revela que alguien se negó.

El motivo del faltante no se escribe en el correo: si falta el CFDI de una persona por 4.5, la lista dice solo «Comprobantes de nómina de {{n}} personas».

### 4.5 Datos personales y aviso de privacidad (condiciones de Axia RH)

La entrega de los CFDI de nómina al Cliente la prevé la ley y no requiere consentimiento (LISR 27 fr. V; LFPDPPP 36 fr. I), pero la Empresa debe informarla a la Persona Trabajadora y comunicar al Cliente el aviso de privacidad y las finalidades (LFPDPPP 35).

| Condición | Regla | Si no se cumple |
|---|---|---|
| **Solo personas del contrato** | CFDI de nómina de quien tiene renglón de ASIGNACION_CONTRATOS en ese contrato y periodo | El CFDI no entra al paquete |
| **Lista del personal, solo si se pactó** | Con «Lista del personal» en REPSE_CONTRATO_ENTREGAS: nombre, puesto y actividad registrada, solo de quien tiene AVISO_CLIENTES_CONSENT = Sí. Nunca CURP, NSS, salario, domicilio, teléfono ni fotografía. El NSS solo va en la cédula limitada, si también se pactó | No se genera |
| **La persona ya fue informada** | AVISO_CLIENTES_FECHA tiene fecha, igual o anterior al envío. Vacía = falta publicarle la versión vigente. Basta la publicación; no se exige que lo haya leído. Es suficiente para los CFDI de nómina, pero no para la lista ni la cédula | Al nacer el paquete, tarea a RH «Publica el aviso de privacidad a {{n}} personas». Si no se publica, su CFDI cuenta como **faltante**: el resto se envía en plazo (F4-4) y ese CFDI va en el complemento. El IVA, que tiene plazo de ley, nunca se detiene por esta causa |
| **La persona autorizó la entrega** (C-12) | Solo para las entregas que ninguna ley exige y llevan datos de personas: lista del personal, cédula limitada y «otra» con esos datos. Entra quien tiene AVISO_CLIENTES_CONSENT = Sí al confirmar el envío; No y sin respuesta se tratan igual | La persona no aparece. **No es faltante ni genera complemento** |
| **El Cliente recibe el aviso** | El primer envío a cada Cliente con datos personales, y el primero después de cada versión nueva, incluye AVISO_CLIENTES_ARCHIVO (el PDF del aviso, sin datos ni firma de ninguna persona) y el párrafo de finalidades del correo (4.4) | «Listo con faltantes» hasta que exista el archivo; el IVA se envía en plazo. Una versión es nueva si AVISO_CLIENTES_VERSION cambió desde el último envío a ese Cliente |

- **Con Axia RH,** los cuatro datos (AVISO_CLIENTES_FECHA, AVISO_CLIENTES_VERSION, AVISO_CLIENTES_ARCHIVO y AVISO_CLIENTES_CONSENT) se leen; F4 no los captura ni los corrige.
- **Empresa sin Axia RH:** REPSE_RESPONSABLE_PAQUETES carga el archivo una vez por versión y registra por persona la fecha en que se le dio a conocer y, si se pactó la lista o la cédula, su respuesta con el documento que la prueba. Sin respuesta registrada, No. Queda en bitácora.
- **Reglas de la autorización (C-12):**
  - **No dependen de ella** los CFDI de nómina, los comprobantes de pago ni lo que se entrega por una inspección o un requerimiento informado por el Cliente (F6, 6).
  - **Aviso antes de confirmar,** solo para el responsable: «{{n}} personas no autorizaron su entrega y no van en la lista ni en la cédula. Revisa que el archivo de la cédula no las incluya.» Con los nombres a la vista de REPSE_RESPONSABLE_PAQUETES y RH, de nadie más.
  - **Al Cliente nunca se le informa** quién se negó, cuántas personas son ni que alguien se negó. Si pregunta, la respuesta es la frase del correo (4.4).
  - **Cambios de respuesta:** cuentan desde el siguiente envío. Quien autoriza después no genera complemento de lo ya enviado; quien revoca deja de aparecer.
  - **Si nadie autorizó,** la lista o la cédula no se genera, el correo no la menciona y el paquete puede quedar «Completo». El responsable ve «Nadie autorizó esta entrega».
  - Nadie presiona ni sanciona a quien se niega: la plataforma no manda recordatorios para que cambie un No.
- **Cédula del SUA limitada (C-10, decisión del usuario, 21/12/2026).** Se ofrece siempre como entrega adicional y se envía solo si el contrato la pacta («Cédula» en REPSE_CONTRATO_ENTREGAS). No sustituye al comprobante de pago de las cuotas, que es legal y se entrega siempre.
  - **Contenido:** solo las personas con renglón en ese contrato y periodo que autorizaron la entrega, con nombre, NSS y días cotizados. **Sin salario ni importes por persona:** son datos patrimoniales, ninguna ley fiscal obliga a entregar la cédula y su entrega pediría consentimiento expreso (LFPDPPP 7 y 36). Confirmado por el usuario el 21/12/2026.
  - **Carga:** el responsable sube la versión limitada y confirma con casilla «Solo contiene a las personas de este contrato que autorizaron su entrega, sin salario ni importes por persona». Sin la casilla no se envía. La cédula completa de la carga mensual nunca entra a un paquete.
  - **Si no se ha cargado,** es un faltante contractual: no detiene lo legal ni el resto del paquete.

---

## 5. Fecha de cobro (F4-3) y CFDI de ingreso (REPSE_CFDI_INGRESOS)

| Caso | Fecha de cobro |
|---|---|
| CFDI con método PUE | Fecha del CFDI, salvo que el responsable capture otra (bitácora) |
| CFDI con método PPD | Fecha de cada complemento de pago; cada uno alimenta el paquete de su mes |
| Sin XML de pago | Captura manual del responsable con su fuente (aviso del Cliente conforme a la cláusula 6.4 de CS-1, estado de cuenta), en bitácora |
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

## 7. Asignación de personas a contratos (ASIGNACION_CONTRATOS)

### 7.1 Qué se lee

ASIGNACION_CONTRATOS es de Axia RH: una lista por persona con REPSE_APLICA = Sí. **F4 la lee; no la captura ni la corrige.**

| Dato del renglón | Para qué |
|---|---|
| Persona y contrato (REPSE_CONTRATOS) | Informes, paquetes, F2 (margen), F5 y F6 |
| ASIGNACION_ACTIVIDAD (una de REPSE_CONTRATO_ACTIVIDADES) | Actividad registrada que ejecuta |
| Lugar de prestación | Personas por lugar del Anexo B |
| ASIGNACION_INICIO y ASIGNACION_FIN (vacía si sigue vigente) | Periodo |
| Origen (Oficio, con su folio · Sin oficio) | Prueba de la asignación |

Con lugar Cliente, cada persona tiene un renglón vigente a la vez (el oficio nuevo cierra el anterior). Con lugar Empresa puede tener varios.

**Empresa sin Axia RH contratada:** «Asignar personas» se abre desde el contrato (F2, 8) y llena la misma lista, con origen «Sin oficio» (diccionario, regla de empresas sin Axia RH).

### 7.2 Quién cuenta en un periodo

- **Mes, cuatrimestre o periodo de servicio:** toda persona con un renglón de ese contrato vigente al menos un día del periodo.
- **Controles continuos** (margen del Anexo B): los renglones vigentes hoy.

### 7.3 Persona con nómina y sin renglón

- Amarillo en la carga del mes, con el botón «Asigna a su contrato», que abre la pantalla de asignación. Si el responsable no tiene ese permiso, el botón manda la tarea a RH.
- Mientras no tenga renglón, no entra a informes ni a paquetes. Antes de descargar la hoja o confirmar un paquete, el sistema lo avisa: «{{n}} personas con nómina en {{mes}} no están asignadas a ningún contrato.» Sin bloqueo (R8).

### 7.4 Persona en dos o más contratos del mismo periodo

Axia RH no registra horas ni porcentaje por contrato. Reglas de esta línea:

| Dónde | Regla |
|---|---|
| Paquete al Cliente | El CFDI de nómina va completo a cada Cliente. Con varios contratos del mismo Cliente, una sola vez |
| ICSOE | La persona aparece en cada contrato, con salario completo, sin repetirse dentro del mismo; no se prorratea. La hoja marca «También en el contrato {{REPSE_CONTRATO_NUMERO}}» ✔ |
| SISUB | Un solo renglón por persona, con sus aportaciones y amortizaciones completas y los números de contrato separados por puntos («1.2.3»). Con contratos de Clientes distintos es lectura del instructivo ◐. *Nota de Cerebro (21/12/2026, C-15; corte de verificación de fuentes, V-1.)* |
| Costo de nómina por contrato (F5, 6) | El costo del mes se reparte por días: cada día, por partes iguales entre los contratos con renglón vigente. Es una estimación interna: no se imprime, no se exporta y no se entrega a nadie |

### 7.5 Versión leída

- La hoja descargada, el informe presentado, el paquete enviado y el mes cerrado en F5 guardan copia de los renglones que leyeron, con fecha y hora. Una corrección posterior en Axia RH no los cambia.
- Si la corrección toca un periodo ya informado, enviado o cerrado: amarillo «La asignación cambió después de este informe» (o paquete, o cierre), con la diferencia por persona. El responsable registra qué hizo: complementaria (3.3), complemento del paquete, o «Sin efecto», con nota.
- Si ya se envió a un Cliente el CFDI de una persona que no le correspondía, la nota es obligatoria y el sistema prepara un correo que le pide eliminarlo; el responsable lo confirma.

---

## 8. Datos personales y accesos

- El paquete solo incluye CFDI de nómina de personas con renglón de ASIGNACION_CONTRATOS en el contrato del Cliente y el periodo de servicio, con las condiciones de 4.5.
- Los XML de nómina los ven solo los perfiles que ya ven nómina en Axia RH y REPSE_RESPONSABLE_PAQUETES (base común, 9).
- La bitácora guarda qué archivos se enviaron, a qué correo y cuándo, y cada descarga del enlace.
- Un documento que el Cliente pida y no esté pactado (por ejemplo, la cédula completa del SUA) no se envía hasta pactarse como contractual por convenio. Si no contiene datos de personas trabajadoras, el responsable puede enviarlo antes con nota en bitácora; si los contiene, no se envía mientras no esté pactado, y solo con quien lo autorizó (4.5).

---

## 9. Variables

### 9.1 Reutilizadas

REPSE_APLICA, ASIGNACION_CONTRATOS, ASIGNACION_ACTIVIDAD, ASIGNACION_INICIO, ASIGNACION_FIN, AVISO_CLIENTES_FECHA, AVISO_CLIENTES_VERSION, AVISO_CLIENTES_ARCHIVO, AVISO_CLIENTES_CONSENT (Axia RH) · CLIENTE_RAZON_SOCIAL, CLIENTE_RFC, CLIENTE_CORREO_ENTREGAS · REPSE_CONTRATOS y sus campos, REPSE_CONTRATO_ENTREGAS, REPSE_CONTRATO_DOCUMENTOS (F2) · REPSE_FOLIO, REPSE_VIGENCIA, REPSE_AVISO_NUMERO, REPSE_ESTADO, REPSE_RENOVACION_FECHA, REPSE_RENOVACION_FOLIO (F1) · REPSE_REVISIONES, REPSE_NOTIFICACIONES, REPSE_RESPONSABLE_INFORMES, REPSE_RESPONSABLE_PAQUETES, REPSE_MARGEN_PERSONAS, REPSE_TABLA_PLAZOS, REPSE_TABLA_CONSECUENCIAS (base común).

### 9.2 De F4

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_CARGAS | V mensual | Mes, documentos (tipo, archivo, UUID si es XML), quién y cuándo | Una por mes; XML válido | Informes, paquetes, congruencia |
| REPSE_CFDI_INGRESOS | P (entidad) | UUID, Cliente, contrato, periodo de servicio, fecha, total, método de pago, cobros (fecha, monto, fuente: XML o captura) | UUID único; Cliente del catálogo; contrato Vigente en el periodo (alerta si no) | Paquetes; F5 |
| REPSE_CONTRATO_NUM_SISUB | S (del contrato) | Entero consecutivo por Empresa | Se asigna la primera vez que el contrato entra a una hoja del SISUB; no cambia ni se reutiliza | Archivos B y C del SISUB (3.4.2) |
| REPSE_INFORMES | V | Sección 3.3, con la asignación leída (7.5) | Acuse para verde; COMPLEMENTARIAS_MAX | Semáforo; plan anual; F6 (últimos tres acuses) |
| REPSE_PAQUETES | V | Cliente, mes de cobro, CFDI cubiertos, contenido por renglón (legal o contractual), faltantes, estado, envío y acuse, complemento, asignación leída (7.5), versión del aviso de privacidad enviada (4.5) | Contenido legal completo o faltantes confirmados para enviar | Semáforo; plan anual; F5; F6 |

---

## 10. Pendientes que no bloquean la programación

| Pendiente (corte F4, VII) | Qué se programa mientras tanto |
|---|---|
| VII.1 RMF 2026 y 2027: facilidad que sustituya la documentación | Se entrega lo que exigen la LISR y la LIVA |
| VII.2 Guía del SISUB | *Cerrado (C-15): vigentes de periodos anteriores ✔; PDF solo si es nuevo o cambia ✔; monto al terminar el cuatrimestre ✔, con el total facturado como propuesta que confirma el responsable ◐ (3.2).* |
| VII.3 LSS 15-A literal | Sin efecto en las reglas |
| VII.6 Contenido de los acuses y de la cédula del SUA | Acuses y cédula como entrega contractual se habilitan cuando se confirme que no muestran otros clientes; mientras tanto, los acuses aparecen con la marca «Revisa que no contenga datos de otros clientes» y exigen confirmación; la cédula se carga ya limitada a quien autorizó, con su propia casilla (4.5) |
| VII.2 Persona en dos contratos | *Cerrado (C-15): 7.4.* |
| VII.7 Multa del CFF 82 fr. XLI | *Cerrado (C-15): T5 ✔ con cifra (base común, 6.3).* |
| VII.8 Layouts del ICSOE y del SISUB | *Cerrado (C-16): sección 3.4.* |
| Montos por persona del SISUB (3.4.2, C, 15, 16 y 18) | Plantilla de importación o captura; sin deducción automática de los XML |
| Encabezado del CSV del ICSOE | Sin encabezado, como la plantilla del IMSS; se confirma con la primera carga real ◐ |
| VII.8 Factibilidad técnica (XML, estatus) | Lectura de XML si F-4 la confirma; sin ella, captura manual de UUID, fechas y personas |

---

## 11. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Carga de noviembre incompleta el 21/12 | Rojo con la lista de lo que falta |
| 2 | CFDI PUE de 15/10 al Cliente A, contrato Vigente | Cobro 15/10; nace el paquete A-octubre; vence 30/11 |
| 3 | CFDI PPD con dos complementos (octubre y noviembre) | Dos paquetes: A-octubre y A-noviembre, cada uno con su IVA |
| 4 | CFDI sin cobro a los 31 días | Amarillo «¿Ya te pagaron?» |
| 5 | Persona con nómina en el mes, REPSE_APLICA = Sí y sin renglón en ASIGNACION_CONTRATOS | Amarillo con botón a la pantalla de asignación; no entra a informes ni paquetes; F4 no captura nada |
| 6 | Persona asignada a los contratos de A y B en el periodo | Su CFDI en ambos paquetes |
| 7 | Paquete al 25 del mes siguiente sin pago INFONAVIT | «Listo con faltantes»; confirmación individual; correo con faltantes; «Enviado parcial» |
| 8 | Confirmación en lote de 6 paquetes Listos | 6 correos con enlace; acuses en NOTIF_ENVIO_EXTERNO |
| 9 | Rebote del correo | «Rebotado» en rojo; tarea de corregir el correo; el plazo se cumple solo con el reenvío entregado |
| 10 | Cuatrimestre sin contratos nuevos | Hoja del ICSOE con tipo «Sin información»; acuse obligatorio para verde |
| 11 | Convenio de prórroga firmado en marzo | Entra a la lista del aviso de actualización con vencimiento el último día de mayo |
| 12 | Tercera complementaria del ICSOE en el periodo | Amarillo |
| 13 | REPSE_ESTADO = Cancelado | Informes y paquetes siguen en el semáforo; sin bloqueo |
| 14 | CFDI de ingreso cuyo periodo no tiene contrato Vigente | Rojo «CFDI sin contrato vigente en el periodo» |
| 15 | Reasignada del Cliente A al Cliente B el 15/10 (MOD-4) | Renglón de A hasta el 14/10 y de B desde el 15/10; el CFDI de nómina de octubre va a los dos paquetes |
| 16 | Lugar Empresa, dos contratos a la vez todo el cuatrimestre | Aparece en los dos contratos de la hoja con salario completo; el total de personas la cuenta una vez |
| 17 | RH corrige en noviembre la asignación de septiembre, con el informe ya presentado | El informe conserva lo que leyó; amarillo «La asignación cambió después de este informe» |
| 18 | Primer paquete a un Cliente; 3 de 20 personas sin el aviso publicado | Tarea a RH; «Listo con faltantes» por 3 CFDI; el resto y el IVA salen en plazo, con el aviso y el párrafo de finalidades; complemento al publicarse |
| 19 | Segundo paquete al mismo Cliente, sin versión nueva del aviso | Sin aviso ni párrafo de finalidades |
| 20 | Contrato con 3,200 personas en el cuatrimestre | Dos archivos del ICSOE: 3,000 y 200 personas |
| 21 | NSS que empieza con cero | Se conserva con 11 dígitos en el ICSOE y en el SISUB |
| 22 | Persona en los contratos 1 y 3 en el bimestre 5 | Un renglón en el archivo C con «1.3» |
| 23 | Razón social del Cliente con acentos, comas y puntos | El CSV la lleva sin esos caracteres; el correo conserva los suyos |
| 24 | Contrato que ya entró al SISUB el cuatrimestre anterior, sin convenios | Mismo número consecutivo; su PDF no se vuelve a listar |
| 25 | Persona sin montos de percepciones capturados | El archivo C no se descarga; se marca el renglón |
| 26 | Aviso `ARR-12345/2026` | Campo 27 del archivo A: `ARR12345` |
| 20 | El Cliente pide la cédula del SUA sin haberla pactado | No se envía; se propone pactarla por convenio |
| 21 | Cédula pactada y sin cargar | Faltante contractual; lo legal y el resto salen en plazo |
| 22 | Cédula pactada, cargada y sin marcar la casilla de contenido | No se envía hasta marcarla |
| 23 | Lista y cédula pactadas; de 20 personas, 2 dijeron No y 1 no respondió | Los 20 CFDI van; la lista lleva 17; aviso interno por 3 antes de confirmar; el correo lleva la frase de 4.4; sin faltantes ni complemento |
| 24 | Las 20 personas autorizaron | El correo lleva la misma frase |
| 25 | Una persona revoca después del envío de octubre | Octubre no cambia; no aparece desde el siguiente envío |
| 26 | Nadie autorizó | No se genera la lista ni la cédula; el resto del paquete sale completo |

---

## Impacto en el sistema

- **Versión 1.6 (C-16):** variable nueva **REPSE_CONTRATO_NUM_SISUB** (sistema, del contrato); se leen CENTRO_REGISTRO_PATRONAL, PATRON_ACTA_DATOS, INFONAVIT_CREDITO, TRAB_NSS y TRAB_CURP de Axia RH; Axia RH aceptó CLIENTE_REGISTRO_PATRONAL (opcional) y el administrador en PATRON_ACTA_DATOS (diccionario v1.31). El lector de XML de nómina suma días de incapacidad y deducción por crédito de vivienda (base común, 5). REPSE_INFORMES suma el folio de envío y los PDF cargados.
- **Sin variables nuevas** respecto del corte F4 y del diccionario v1.27 (sección 14), hasta la versión 1.5.
- **Se retira** la asignación provisional (versión 1.3, C-7): la asignación se lee de ASIGNACION_CONTRATOS, de Axia RH.
- **Se amplían** REPSE_INFORMES y REPSE_PAQUETES con la asignación leída y, el segundo, con la versión del aviso de privacidad enviada. No son variables nuevas.
- **Se leen** AVISO_CLIENTES_FECHA, AVISO_CLIENTES_VERSION, AVISO_CLIENTES_ARCHIVO y AVISO_CLIENTES_CONSENT, de Axia RH (versión 1.5, C-12), que las pidió a Axia Plataforma para el diccionario. Se retira la carga manual del aviso en Empresas con Axia RH.
- **Tablas:** renglones de F4 en REPSE_TABLA_PLAZOS (CARGA_MENSUAL, INFORME_DIA, AVISO_ACTUALIZACION, INFORME_ROJO, COMPLEMENTARIAS_MAX, CORRECCION_IMSS, DOC_IVA, DOC_ISR, PAQUETE_PROPUESTA, PAQUETE_ROJO, SIN_COBRO).
