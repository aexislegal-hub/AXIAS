# Corte - F4 Obligaciones periódicas

Fecha: 18/12/2026 · Hilo de F4 de Axia REPSE: «Obligaciones periódicas» · Estado: **función decidida: el usuario aprobó F4-1 a F4-6 el 18/12/2026, todas como se recomendaron («todas»), provisionales hasta la revisión final (instrucciones, sección 12).** La sección VI contiene las reglas decididas: base de la especificación para programación, que se redacta cuando el Cerebro integre este corte y el usuario la pida. Los nombres de datos son propuestas al Cerebro; no se crean variables.

**Decisiones del usuario (18/12/2026).** F4-1 carga mensual única de los documentos del mes · F4-2 un paquete por cliente y mes de cobro, con vencimiento el último día del mes siguiente para el IVA y el ISR · F4-3 fecha de cobro desde el XML (CFDI de una exhibición o complemento de pago), manual con bitácora si no hay XML · F4-4 paquete incompleto: se envía a tiempo lo que existe, con la lista de faltantes, y se completa después · F4-5 la plataforma prepara los paquetes y el responsable los confirma en lote; nunca envío automático · F4-6 hoja de preparación del ICSOE y del SISUB por periodo; archivos en formato oficial solo si el programador confirma factibilidad. Las recomendaciones R1 a R8 se integran a las reglas.

**Convenciones de este corte** (las mismas de los cortes del hilo 1, F1 y F2).

- Carácter: **[H]** hallazgo jurídico · **[R]** recomendación · **[E]** decisión estratégica para el usuario.
- Verificación: **✔** fuente oficial (SIDOF, texto de la ley publicado por la Cámara de Diputados, IMSS) · **◐** solo en parte, en fuente secundaria o por interpretación · **✘** por verificar. Nada marcado ◐ o ✘ pasa a una regla sin cerrarse (VII).
- Niveles de materialidad: **(a)** ley laboral, de seguridad social o del registro · **(b)** requisito fiscal para deducir o acreditar · **(c)** evidencia de que el servicio existió.
- «La Empresa» es la prestadora; «el Cliente», la beneficiaria (convenciones de `base-comun/`).

---

## 0. Lo que aplica del registro, del mapa y de los cortes anteriores

- **D1:** F4 se diseña desde la posición de la prestadora. La parte de la contratante (recabar documentación de sus proveedores) es de la segunda etapa, con F3.
- **D3:** el Cliente no entra a la plataforma; la Empresa le entrega por correo un paquete por cliente y periodo, con acuse en bitácora. **D4:** validación manual con bitácora; automática solo donde el programador confirme factibilidad. **D5:** en F4 no hay bloqueos, solo alertas con semáforo, porque la plataforma no presenta los trámites.
- **F1:** REPSE_RESPONSABLE, REPSE_REVISIONES (revisión mensual de opiniones de cumplimiento, F1-4), REPSE_NOTIFICACIONES, REPSE_TABLA_PLAZOS, REPSE_ESTADO; aviso de la renovación a los clientes (F1-5).
- **F2:** REPSE_CONTRATOS y sus datos (fecha, inicio, fin, actividades, lugares, personas, monto, estado); **F2-8:** entregas legales siempre y contractuales solo marcadas (REPSE_CONTRATO_ENTREGAS), el correo con acuse es entrega válida y el Cliente informa la fecha de cada pago (cláusula 10); cláusula 11 de datos personales; CLIENTE_CORREO_ENTREGAS.
- **Hilo 1:** obligaciones O14 a O18, O20, O22 y O23; propuestas P2 (asignación persona-contrato-periodo, encargada a Axia RH), P3 (fecha de cobro), P4 (congruencia, de F5) y P10 (legal frente a contractual); escenarios E5 a E7; tabla semilla T3 a T5 y T8.
- **Pendientes que cierra F4** (mapa, 4.2): hilo 1, VII.5 a VII.9 y VII.13; corte F2, VII.1 a VII.3.

---

## I. Diagnóstico ejecutivo

1. **[H] F4 lleva tres calendarios de la prestadora, no uno.** (i) **Informes cuatrimestrales** ante el IMSS (ICSOE) y el INFONAVIT (SISUB), a más tardar el día 17 de enero, mayo y septiembre ✔. (ii) **Aviso de actualización del ICSOE,** nuevo: los cambios de contratos ya informados se avisan en enero, mayo y septiembre (acuerdo del Consejo Técnico del IMSS ACDO.AS2.HCT.241126/352.P.DIR; vigente desde el 21/12/2026 ◐ en la fecha) ✔ en el contenido. (iii) **Paquete fiscal para cada cliente,** que corre por cada pago: la documentación del IVA a más tardar el último día del mes siguiente a aquel en que el Cliente pagó (LIVA 5o. fr. II) ✔ y la del ISR sin plazo legal (LISR 27 fr. V) ✔.
2. **[H] El ICSOE y el SISUB no informan lo mismo.** El ICSOE informa los contratos **celebrados en el periodo**; si no se celebró ninguno, se presenta «Sin información» (lineamientos del IMSS modificados, numeral 5.6 y glosario) ✔. El SISUB, según la guía de junio de 2026 citada por fuente secundaria, informa también los contratos de periodos anteriores que **siguen vigentes** («datos continuos») ◐. El sistema debe calcular por separado qué entra a cada informe.
3. **[H] Un convenio de prórroga o modificación no es un contrato nuevo ante el IMSS.** Los cambios en el objeto, el servicio u obra especializado y las fechas de inicio y fin de un contrato ya informado se reportan con el **aviso de actualización** (numeral 5.7) ✔; los errores se corrigen con complementaria de corrección, y una informativa presentada sin obligación se deja sin efectos (máximo cuatro complementarias por periodo) ✔. Esto cierra el pendiente VII.3 del corte F2.
4. **[H] Casi todo lo que F4 necesita ya existe en documentos que la Empresa genera cada mes.** El XML del CFDI de nómina trae CURP, número de seguridad social y salario base de cotización de cada persona; la cédula del SUA trae cuotas y aportaciones; los CFDI de ingreso y sus complementos de pago traen la fecha de cobro. **[R]** Una sola carga mensual de esos documentos alimenta los informes, los paquetes de todos los clientes y el expediente (F4-1); ninguna pantalla vuelve a pedirlos.
5. **[H] La transferencia al Cliente de los CFDI de nómina no requiere consentimiento de las personas trabajadoras,** porque la prevé una ley (LISR 27 fr. V): LFPDPPP de 20/03/2025, arts. 9 fr. I (tratamiento) y 36 fr. I (transferencia) ✔. Sigue siendo obligatorio informarla en el aviso de privacidad y limitarla a lo necesario: los CFDI de las personas que atendieron ese contrato en ese periodo, nada más (P2).
6. **[H] El plazo del IVA depende de un dato que la Empresa no controla:** la fecha en que el Cliente paga (P3). Sin ella no hay vencimiento calculable. **[E]** Se toma del XML (CFDI de pago en una exhibición o complemento de pago) y, si no existe, de la captura del responsable o del aviso del Cliente (cláusula 10 del contrato) (F4-3).
7. **[H] El paquete fiscal se arma con documentos que no existen al mismo tiempo.** La declaración del IVA y el entero de retenciones del mes vencen el día 17 del mes siguiente; las aportaciones al INFONAVIT son bimestrales. **[E]** Hay que decidir la unidad del paquete (F4-2) y qué pasa con lo que aún no existe (F4-4).
8. **[H] La STPS pide en toda visita los últimos tres acuses del ICSOE y del SISUB** (Protocolo, hilo 1, VI.3) ✔. Un periodo sin acuse no solo genera multa ante el IMSS (T3): deja un hueco visible en la inspección. Por eso la informativa «Sin información» también se registra.
9. **[H] Dependencia crítica:** sin la asignación persona-contrato-periodo (P2, encargada a Axia RH el 16/12/2026 y pendiente) el sistema no sabe qué personas atendieron cada contrato cuando REPSE_LUGAR_TIPO = Empresa. F4 funciona sin ella solo con una selección manual del responsable por contrato y periodo, en bitácora (VI.8).

---

## II. Análisis jurídico

### II.1 Fuentes revisadas en este hilo

| Fuente | Qué aporta a F4 | Estado |
|---|---|---|
| LSS, art. 15-A, tercer párrafo; 304-A fr. XXII y 304-B fr. V | Informe cuatrimestral de contratos (ICSOE); multa | ✔ en contenido (hilo 1); ◐ en la literalidad de las fracciones (VII.3) |
| Acuerdo ACDO.AS2.HCT.241126/352.P.DIR del H. Consejo Técnico del IMSS, que modifica los Lineamientos generales para el cumplimiento de la obligación del art. 15-A, tercer párrafo, de la LSS (SIDOF, docFuente 5807551) | Tipos de informativa (Normal, Sin información, Complementaria de corrección, Complementaria sin efectos; máximo cuatro por periodo); **aviso de actualización** de contratos informados (objeto, servicio u obra, inicio y fin; datos de contacto) en enero, mayo y septiembre; acuse electrónico como prueba de fecha y hora; corrección de datos a requerimiento del IMSS por correo institucional en diez días hábiles; vigencia al quinto día hábil siguiente a su publicación | ✔ en contenido (SIDOF). Fecha de publicación 14/12/2026 y vigencia 21/12/2026 según IDC y KPMG ◐ |
| Ley del INFONAVIT, art. 29 Bis | Informe cuatrimestral con la misma periodicidad | ✔ (hilo 1). La reforma de DOF 21/02/2025 no tocó el 29 Bis ✔ (texto del decreto) |
| Guía del SISUB (junio de 2026) | Informe normal, sin actividad, complementario y de **datos continuos** (contratos de periodos anteriores que siguen vigentes); layouts CSV (sujeto obligado, contratos, detalle de trabajadores) y PDF (contratos, aviso de registro, acta o constancia) | ◐ (ContadorMx, 17/07/2026; la guía oficial no se pudo abrir) |
| LISR, art. 27 fr. V, tercer párrafo | Documentación del ISR por cada pago: CFDI de nómina del personal que prestó el servicio, recibo del entero de retenciones, pago de cuotas IMSS y aportaciones INFONAVIT; la prestadora está obligada a entregarla; sin plazo legal | ✔ (hilo 1) |
| LIVA, art. 5o. fr. II, segundo párrafo | Declaración del IVA y acuse de pago; a más tardar el último día del mes siguiente a aquel en que el Cliente pagó; si no los obtiene, el Cliente presenta complementaria | ✔ (hilo 1) |
| CFF, arts. 81 fr. XLV y 82 fr. XLI | Infracción de la prestadora que no entrega la información; multa por obligación | ✔ (hilo 1); monto vigente ✘ |
| LFPDPPP (DOF 20/03/2025), arts. 9 fr. I y 36 fr. I | Sin consentimiento cuando una disposición jurídica lo prevé (tratamiento) y cuando la transferencia está prevista en una ley | ✔ (texto vigente de la Cámara de Diputados) |
| Reglamento de la LFPDPPP 2025 | — | No localizado al 18/12/2026 ✘ |
| Resolución Miscelánea Fiscal 2026 | Posibles reglas que faciliten la entrega de la documentación (por ejemplo, cumplir con los acuses del ICSOE y del SISUB) | ✘: ninguna regla localizada en las fuentes consultadas; no se diseña ninguna facilidad (VII.1) |

### II.2 ICSOE

- **[H] Qué se informa.** Por contrato celebrado en el cuatrimestre: datos de las partes, objeto, servicio u obra especializado, inicio y, si se conoce, fin; por persona trabajadora: NSS, CURP y salario base de cotización (hilo 1, II.4) ✔. Sin contratos celebrados en el periodo, informativa «Sin información» (numeral 5.6) ✔.
- **[H] Cambios.** Desde la vigencia del acuerdo, la modificación del objeto, del servicio, de la fecha de inicio o de la fecha de fin de un contrato ya informado se presenta como **aviso de actualización** en enero, mayo o septiembre, con los cambios del cuatrimestre anterior; sustituye a la antigua complementaria de actualización (numeral 5.7; IDC y KPMG) ✔. El acuerdo no fija día de vencimiento dentro del mes ✔; **[R]** el sistema usa el último día del mes como vencimiento y el día 17 como plazo interno, para presentarlo junto con la informativa.
- **[H] Lo que no es cambio.** El número aproximado de personas (Anexo B de F2-7) no está entre los campos actualizables ✔; su cambio no genera aviso ante el IMSS, aunque sí convenio con el Cliente (F2-7).
- **[H] Corrección a requerimiento.** El IMSS pide por correo institucional la corrección de datos de trabajadores u otra información; se atiende en diez días hábiles desde el día siguiente a su recepción (numeral 8.1) ✔. Hay que vigilar también el Buzón IMSS.
- **[H] Vencimiento.** Día 17 de enero, mayo y septiembre; si es inhábil, el siguiente hábil (hilo 1) ✔.

### II.3 SISUB

- **[H]** Misma periodicidad y vencimiento (Ley del INFONAVIT 29 Bis) ✔. Se informan datos generales, contratos (con PDF), detalle de trabajadores con salario base de aportación, aportaciones y amortizaciones, aviso de registro en PDF y acta constitutiva o constancia de situación fiscal ◐.
- **[H] Diferencia con el ICSOE:** el SISUB incluye los contratos vigentes de periodos anteriores («datos continuos») y prevé informe «sin actividad» bajo protesta solo cuando no hubo contratos celebrados ni vigentes ni personal ◐. Las cifras deben coincidir con el SUA o el SIPARE ◐.
- **[H] Sanción por no presentarlo:** no localizada en la ley ni en las fuentes consultadas ✘ (T4 sigue por confirmar).
- **[R]** Hasta confirmar la guía oficial (VII.2), el sistema incluye en la hoja del SISUB los contratos celebrados en el periodo y los vigentes de periodos anteriores, marcados por separado, y el responsable confirma.

### II.4 Paquete fiscal para el Cliente (O16, O17)

- **[H] IVA.** La declaración que se entrega es la del mes en que la Empresa cobró, porque el IVA se causa al cobro y se entera en la declaración de ese mes, que vence el día 17 del mes siguiente; el plazo de entrega vence el último día de ese mes siguiente (LIVA 5o. fr. II ✔; momento de causación al cobro en la prestación de servicios, LIVA 17 y 1o.-B, no releídos en este hilo ◐; que la declaración que se entrega es la del mes de cobro es interpretación del encadenamiento ◐).
- **[H] ISR.** Por cada pago: CFDI de nómina del personal que prestó el servicio, recibo bancario del entero de las retenciones, comprobante del pago de cuotas IMSS y del pago de aportaciones INFONAVIT ✔. Los documentos corresponden al periodo en que se prestó el servicio que se paga, no al mes del pago ◐ (interpretación; la ley dice «del personal que le haya proporcionado el servicio»).
- **[H] Sin plazo legal para el ISR,** pero el Cliente no puede deducir sin esos documentos (T8) ✔. **[R]** Mismo plazo que el IVA (hilo 1, O16).
- **[H] La documentación no tiene datos de otros clientes, salvo dos piezas.** El recibo del entero y la declaración del IVA son globales y sin datos personales. La cédula de determinación del SUA lista a toda la plantilla del registro patronal. La ley pide «comprobante del pago», no la cédula ✔. **[R]** El paquete entrega el comprobante de pago; la cédula, solo si el contrato la pacta como entrega contractual, y limitada a las personas asignadas al contrato si el formato lo permite (VII.6).
- **[H] El CFDI de nómina es indivisible.** Si una persona atendió a dos clientes en el mismo periodo, cada uno recibe el mismo CFDI completo: lo exige la ley y no puede recortarse ✔.

### II.5 Datos personales (O23; cierra el pendiente VII.9 del hilo 1 y VII.1 del corte F2)

- **[H]** La transferencia está prevista en una ley (LISR 27 fr. V): no requiere consentimiento (LFPDPPP arts. 9 fr. I y 36 fr. I) ✔. La cláusula 11 del contrato de F2 queda sustentada.
- **[H]** Las entregas contractuales con datos personales (lista del personal asignado, cédula del SUA, acuses filtrados) no están previstas en una ley: se sostienen en la relación jurídica y deben informarse en el aviso de privacidad ◐ (art. 36, fracciones aplicables por confirmar con el reglamento, VII.4). *Nota de Cerebro (21/12/2026, C-11): por decisión del usuario, la lista y la cédula limitada solo incluyen a quien las autorizó en el aviso de privacidad (especificación de F4, 4.5).*
- **[R]** Minimización por diseño: el paquete solo toma los CFDI de nómina de las personas asignadas al contrato en el periodo de servicio (P2); no incluye NSS, domicilios ni otros datos que la ley no pide; el aviso de privacidad del paquete de contratación de Axia RH debe prever la transferencia a clientes (encargo a Axia RH, V).

### II.6 Lo que la Empresa ya entrega por otras funciones

- Aviso de registro y su renovación (F1-5) y contrato con registro y folio (F2): **no** se repiten en el paquete mensual. **[R]** El correo de cada paquete indica en el cuerpo el Folio REPSE, el número del aviso vigente y su vigencia, para que el Cliente verifique el registro al pagar (LISR 27 fr. V y LIVA 5o. fr. II exigen esa verificación al Cliente), sin adjuntar el aviso cada mes.
- Opiniones de cumplimiento: ya se descargan en la revisión mensual de F1-4 (REPSE_REVISIONES). Si el contrato las pacta, el paquete toma esos archivos; no se piden de nuevo.

---

## III. Depuración

| Lo que no aporta | Por qué | Consecuencia de quitarlo |
|---|---|---|
| Adjuntar el aviso de registro en cada paquete | Ya se entregó con el contrato y con cada renovación (F1-5, F2) | Ninguna; el correo cita los datos del aviso vigente |
| La cédula completa del SUA como entrega legal | La ley pide el comprobante de pago; la cédula expone a personas de otros clientes | Si el Cliente la exige, se pacta como contractual y se limita (II.4) |
| Acuses del ICSOE y del SISUB como entrega legal | Ninguna ley obliga a entregarlos al Cliente (hilo 1, III) | Siguen como contractuales si se marcan (F2-8) |
| Capturar NSS, CURP y salario base de cotización para los informes | Vienen en el XML de nómina y en el alta de Axia RH | Ninguna; se leen |
| Capturar el periodo de servicio de cada CFDI de ingreso desde cero | Casi siempre se repite el patrón de facturación del contrato | Se propone el último usado en ese contrato y el responsable solo lo confirma |
| Una tarea por cada documento mensual | Satura al responsable | Una sola tarea mensual de carga (F4-1) |
| Repetir aquí la revisión de opiniones de cumplimiento | Ya la hace F1-4 cada mes | Ninguna |

---

## IV. Matriz de propuestas y escenarios

### IV.1 Decisiones del usuario (aprobadas el 18/12/2026, todas como se recomendaron)

| # | Problema | Riesgo | Cambio propuesto | Carácter | Recomendación |
|---|---|---|---|---|---|
| **F4-1** [E] | Los mismos documentos sirven a informes, paquetes y expediente | Recaptura, documentos distintos en cada lugar, paquetes incompletos | **Carga mensual única:** una tarea al mes en que la Empresa sube XML de nómina del mes, recibo del entero de retenciones, comprobantes de pago de cuotas IMSS (mensual) y aportaciones INFONAVIT (bimestral), declaración del IVA y su acuse de pago, y XML de los CFDI de ingreso emitidos a clientes con sus complementos de pago. La plataforma lee los XML y reparte cada documento a donde corresponde | Obligatorio (operación) | Sí |
| **F4-2** [E] | Unidad del paquete fiscal | Paquetes por cada CFDI saturan al Cliente; paquetes trimestrales llegan tarde para el IVA | **Un paquete por cliente y mes de cobro,** con el IVA de ese mes y la documentación del ISR del periodo de servicio que se pagó; vence el último día del mes siguiente al cobro, para todo (ISR con plazo interno igual al del IVA) | Obligatorio | Sí |
| **F4-3** [E] | El plazo del IVA corre desde el pago del Cliente (P3) | Vencimiento desconocido; entrega tardía (T5) | **Fecha de cobro desde el XML:** el CFDI en una sola exhibición o el complemento de pago fijan la fecha; sin XML, la captura el responsable (con el aviso del Cliente de la cláusula 10, si llegó) y queda en bitácora. CFDI sin cobro registrado a los 30 días naturales de su emisión: amarillo «¿Ya te pagaron?» | Obligatorio | Sí |
| **F4-4** [E] | Al vencer el paquete falta un documento (cuotas impagas, bimestre del INFONAVIT aún sin pagar) | Retener todo: infracción por lo que sí existía. Enviar sin avisar: el Cliente cree que está completo | **Enviar a tiempo lo que existe,** con la lista de faltantes en el correo, y enviar el complemento en cuanto exista; el responsable confirma el envío parcial (bitácora) | Recomendable | Sí |
| **F4-5** [E] | Quién dispara el envío | Envío automático: un error se manda a todos los clientes con datos personales y no se puede retirar. Envío uno por uno: carga operativa | **La plataforma prepara todos los paquetes del mes y el responsable los confirma en lote** (revisa la lista, quita o corrige, confirma); nunca envío automático | Recomendable | Sí, confirmación en lote |
| **F4-6** [E] | El ICSOE y el SISUB se presentan fuera de la plataforma (D5) | Datos distintos a los del contrato, la asignación y la nómina: la incongruencia dispara visitas (P4) | **Hoja de preparación por periodo** para cada informe, con los contratos que deben entrar (celebrados y, en el SISUB, vigentes) y las personas por contrato con NSS, CURP y salario, más la lista del aviso de actualización; la Empresa presenta y carga el acuse. **Archivos de carga en el formato oficial** (layouts del SISUB) solo si el programador confirma que es factible (criterio de D4) | Estratégico | Sí, hoja; archivos solo si es factible |

### IV.2 Recomendaciones que no requieren decisión

| # | Recomendación | Por qué |
|---|---|---|
| R1 | La informativa «Sin información» del ICSOE y el informe «sin actividad» del SISUB se tratan como cualquier informe: tarea, acuse y semáforo | La STPS pide los últimos tres acuses; sin ellos hay hueco en la visita |
| R2 | Aviso de actualización: la plataforma lista sola los convenios de prórroga y modificación del cuatrimestre (REPSE_CONTRATO_DOCUMENTOS de F2) que cambian objeto, servicio o fechas | Cierra el pendiente VII.3 de F2 sin tarea manual de detección |
| R3 | Responsables por tipo: REPSE_RESPONSABLE_INFORMES (seguridad social) y REPSE_RESPONSABLE_PAQUETES (fiscal), opcionales; por omisión, REPSE_RESPONSABLE | El ICSOE lo lleva nómina y el paquete el contador; un solo destinatario se vuelve cuello de botella |
| R4 | El correo de cada paquete cita Folio REPSE, número y vigencia del aviso vigente (II.6) | El Cliente verifica el registro al pagar sin pedir el aviso cada mes |
| R5 | Las opiniones de cumplimiento pactadas salen de REPSE_REVISIONES (F1-4) | Sin recaptura |
| R6 | Requerimientos de corrección del IMSS y del INFONAVIT se registran en REPSE_NOTIFICACIONES de F1, con autoridad y plazo en días hábiles | Un solo lugar para todas las notificaciones de autoridad (encargo al Cerebro, V) |
| R7 | Cruce de congruencia en dos momentos: al preparar cada informe y al armar cada paquete (personas asignadas frente a número aproximado del contrato, frente a personas en el informe y frente al SUA); la regla y los márgenes los fija F5 (P4) | La incongruencia se corrige antes de presentarla |
| R8 | Sin bloqueos en F4 (D5): todo es alerta. Con REPSE_ESTADO Vencido o Cancelado, los informes y los paquetes siguen debiéndose y siguen en el semáforo | Las obligaciones periódicas no se extinguen con el registro |

### IV.3 Escenarios

| # | Escenario | Qué pasa jurídicamente | Qué hace el sistema |
|---|---|---|---|
| E1 | Cuatrimestre sin contratos nuevos | ICSOE «Sin información» ✔; SISUB con datos continuos si hay contratos vigentes ◐ | Tarea de ambos informes con el tipo propuesto; acuse obligatorio para verde |
| E2 | Se prorroga un contrato a mitad del cuatrimestre | Aviso de actualización del ICSOE en el siguiente enero, mayo o septiembre ✔; el SISUB lo sigue informando como vigente ◐ | El convenio de F2 entra a la lista del aviso de actualización (R2) |
| E3 | Error detectado en un ICSOE ya presentado | Complementaria de corrección, con datos cambiados y no cambiados; máximo cuatro por periodo ✔ | Registro de la complementaria con acuse; contador de complementarias por periodo; amarillo en la tercera |
| E4 | El IMSS pide corregir datos de trabajadores por correo | Diez días hábiles ✔ | Notificación en REPSE_NOTIFICACIONES con vencimiento en días hábiles (R6) |
| E5 | ICSOE o SISUB no presentado al día 17 | Multa (T3; T4 ✘); hueco en la visita | Rojo; entra al plan anual como regularizable con referencia «Plazo normativo» |
| E6 | El Cliente no informa la fecha de pago y la Empresa no recibe complemento | Plazo del IVA desconocido; la Empresa sigue obligada | Amarillo a los 30 días de la emisión (F4-3); el responsable captura la fecha con el estado de cuenta |
| E7 | Pago parcial del Cliente | Cada pago genera su propio plazo ✔ | Cada complemento de pago abre o alimenta el paquete de su mes de cobro |
| E8 | Cuotas IMSS impagas del mes del servicio | Paquete incompleto; responsabilidad solidaria del Cliente previo requerimiento (LSS 15-A) | Envío parcial con faltantes (F4-4); rojo en el paquete hasta enviar el complemento |
| E9 | Persona que atendió a dos clientes en el mes | Cada Cliente debe recibir su CFDI ✔ | El mismo CFDI va a ambos paquetes (II.4) |
| E10 | Sin asignación con lugar Empresa (P2 no atendido) | No se sabe qué CFDI corresponden al Cliente | El responsable selecciona a las personas por contrato y periodo; queda en bitácora y alimenta F5 (VI.8) |
| E11 | Rebote del correo del Cliente | No hay entrega | Rojo; tarea de corregir CLIENTE_CORREO_ENTREGAS y reenviar; el acuse cuenta desde el reenvío |
| E12 | Registro cancelado a mitad del cuatrimestre | Las obligaciones de informes y paquetes subsisten por lo prestado | Siguen las tareas (R8); F2 suspende el contrato (F2-5) |
| E13 | Visita de la STPS | Pide los últimos tres acuses de cada sistema | F6 los toma de REPSE_INFORMES |
| E14 | Revisión del SAT al Cliente | El Cliente prueba que obtuvo la documentación | Acuse del envío y contenido exacto de cada paquete en bitácora (D3) |
| E15 | El Cliente pide documentos no pactados (por ejemplo, la cédula completa del SUA) | Sin base legal para datos de otras personas | Se envía solo si se pacta como contractual (convenio de F2); mientras tanto, el responsable decide en bitácora *Nota de Cerebro (21/12/2026, C-7): si contienen datos de personas trabajadoras, no se envían mientras no estén pactados y previstos en el aviso de privacidad (especificación de F4, 4.5 y 8).* |

---

## V. Integración con las líneas

| Línea o función | Qué decide F4 | Qué toma o pide | Ajuste propuesto |
|---|---|---|---|
| **Axia RH** | Nada de sus documentos | Asignación persona-contrato-periodo (P2, encargo del 16/12/2026, pendiente); REPSE_APLICA; alta (CURP); aviso de privacidad del paquete de contratación | **Encargo:** (1) prioridad de P2, porque F4 no arma informes ni paquetes por persona sin ella; (2) aviso de privacidad: prever la transferencia a clientes de los CFDI de nómina por obligación legal (LISR 27 fr. V; LFPDPPP 36 fr. I) y, si se pactan, de la lista del personal asignado. **Observación:** el módulo 6 coteja XML de nómina para aguinaldo, PTU y finiquito; la carga mensual de F4-1 lee el mismo tipo de XML. Si Axia RH llega a recibir el XML de la nómina ordinaria, F4 lo lee de ahí y no lo pide; decide Axia RH |
| **Axia Plataforma** | Nada | Envío con acuse (D3), plan anual, calendario común con días inhábiles, bitácora, conservación, tablas con vigencia | **Encargo:** nombres para el diccionario (VI.9); tipos de evento del calendario (VI.7); filas del plan anual con PAC_ID (VI.7); envío en lote con confirmación (F4-5); lectura de XML de CFDI (nómina, ingreso y pago) sin consulta al SAT; factibilidad de generar los layouts del SISUB (F4-6) |
| **Axia NOMs, CYA, Compliance** | Nada | — | Sin ajuste |
| **F1** | — | REPSE_RESPONSABLE, REPSE_REVISIONES, REPSE_NOTIFICACIONES, REPSE_ESTADO, REPSE_TABLA_PLAZOS | **Para el Cerebro:** REPSE_NOTIFICACIONES pasa a recibir también notificaciones del IMSS, del INFONAVIT y del SAT, con un campo de autoridad (R6). Cambia un dato de F1: no se modifica sin decisión del Cerebro |
| **F2** | — | REPSE_CONTRATOS (fecha, inicio, fin, actividades, monto, personas, estado, documentos), REPSE_CONTRATO_ENTREGAS, CLIENTE_CORREO_ENTREGAS | Ninguno: F4 no cambia F2. El periodo de servicio se propone al cargar cada CFDI de ingreso, sin dato nuevo en el contrato |
| **F5** | — | Regla de congruencia y márgenes (P4) | F4 ejecuta el cruce en dos momentos (R7); los paquetes enviados y los CFDI de ingreso por contrato y periodo son evidencia de nivel (b) del expediente de materialidad |
| **F6** | — | — | Últimos tres acuses de cada sistema y paquetes enviados, exportables |

**Contradicciones con otras líneas:** ninguna.

---

## VI. Reglas decididas (base de la especificación)

### VI.1 Pantalla de obligaciones periódicas

Un tablero con tres bloques: **Carga del mes**, **Informes del cuatrimestre** y **Paquetes a clientes**. Cada renglón dice qué hacer: «Sube los documentos de noviembre», «Presenta el ICSOE antes del 18 de enero», «Confirma el envío de 6 paquetes», «Envía el complemento a [Cliente]: falta el pago del INFONAVIT».

### VI.2 Carga mensual (F4-1)

- **Tarea:** una por mes, que se abre el día 1 del mes siguiente; vencimiento interno: día 20 (después del día 17 en que vencen enteros y declaraciones).
- **Documentos:** (1) XML de nómina del mes (lote o ZIP); (2) recibo bancario del entero de retenciones del ISR; (3) comprobante de pago de cuotas IMSS; (4) en meses de cierre de bimestre, comprobante de pago de aportaciones y amortizaciones INFONAVIT; (5) declaración del IVA y acuse de pago; (6) XML de los CFDI de ingreso emitidos a clientes y de los complementos de pago recibidos. La cédula del SUA se carga si se usa para la congruencia o se pactó como entrega.
- **Lectura del XML (sin consulta al SAT):** de nómina, CURP, NSS, salario base de cotización, periodo de pago y UUID; de ingreso, RFC del receptor, método de pago, fecha, total y UUID; del complemento, fecha de pago y UUID relacionado. Se asocia cada CFDI de ingreso a un cliente por RFC y a un contrato vigente de ese cliente (si hay varios, el responsable elige); se propone el periodo de servicio usado la última vez en ese contrato.
- **Validaciones:** XML de nómina de una persona con REPSE_APLICA = Sí sin asignación en el periodo (amarillo, VI.8); CFDI de ingreso cuyo RFC no está en el catálogo de clientes (amarillo); CFDI de ingreso sin contrato vigente en el periodo de servicio (rojo, O22); estatus del CFDI ante el SAT solo si el programador lo confirma (D4).
- **Semáforo:** gris antes del día 1; amarillo del 1 al 20; rojo después, con la lista de lo que falta.

### VI.3 Informes cuatrimestrales (F4-6)

- **Periodos:** enero-abril, mayo-agosto, septiembre-diciembre. **Vencimiento:** día 17 del mes siguiente al cuatrimestre, recorrido al siguiente hábil (calendario común).
- **Por cada periodo, cuatro obligaciones:** ICSOE · SISUB · aviso de actualización del ICSOE (solo si hay cambios) · complementarias (por evento).
- **Hoja de preparación del ICSOE:** contratos con REPSE_CONTRATO_FECHA dentro del periodo; por contrato, objeto, actividades, inicio y fin; por persona asignada, NSS, CURP y salario base de cotización (del XML). Sin contratos: tipo «Sin información».
- **Hoja de preparación del SISUB:** contratos celebrados en el periodo y vigentes de periodos anteriores, marcados por separado (◐, VII.2); PDF del contrato vigente y del aviso de registro; personas por contrato con salario base de aportación; aportaciones y amortizaciones del periodo (del comprobante INFONAVIT o la cédula). Sin contratos ni personal: tipo «sin actividad».
- **Aviso de actualización:** lista automática de los convenios del cuatrimestre anterior que cambiaron objeto, servicio o fechas (R2); vencimiento: último día de enero, mayo o septiembre; plazo interno: el día 17, junto con la informativa.
- **Para pasar a verde:** tipo presentado, fecha, contratos incluidos (seleccionados de la hoja) y acuse cargado. Quién lo cargó queda en bitácora.
- **Semáforo:** gris durante el cuatrimestre; amarillo desde el día 1 del mes de vencimiento; rojo desde tres días hábiles antes del vencimiento sin acuse; «Vencido» después.
- **Cruce previo (R7):** antes de descargar la hoja, alerta si las personas por contrato se apartan del Anexo B más allá de REPSE_MARGEN_PERSONAS o si el total no coincide con el SUA del último mes del periodo.

### VI.4 Paquete por cliente y mes de cobro (F4-2 a F4-5)

- **Nace** cuando se registra el primer cobro de un CFDI de ingreso de ese cliente en el mes (F4-3).
- **Contenido legal (siempre):** declaración del IVA del mes de cobro y su acuse de pago; por cada CFDI cobrado, del periodo de servicio que ampara: CFDI de nómina de las personas asignadas a los contratos del Cliente en ese periodo, recibo del entero de retenciones del ISR, comprobante del pago de cuotas IMSS y comprobante del pago de aportaciones INFONAVIT del bimestre.
- **Contenido contractual (solo si REPSE_CONTRATO_ENTREGAS lo marca):** opiniones de cumplimiento de REPSE_REVISIONES; acuses del ICSOE y del SISUB del último periodo; lista del personal asignado; cédula del SUA limitada, si el formato lo permite.
- **Vencimiento:** último día del mes siguiente al cobro, para todo el contenido legal (F4-2).
- **Estados:** En armado → Listo (contenido legal completo) o Listo con faltantes → Enviado (acuse) o Enviado parcial (acuse y faltantes) → Completo (complemento enviado) · Rebotado.
- **Envío (F4-5):** desde el día 18 del mes siguiente al cobro, la plataforma propone todos los paquetes listos; el responsable revisa la lista, abre el que quiera, quita o corrige y confirma en lote. Un paquete con faltantes se confirma uno por uno, con la lista de faltantes en el correo (F4-4).
- **Correo:** a CLIENTE_CORREO_ENTREGAS; en el cuerpo, el contrato o los contratos, el mes de cobro, los CFDI de ingreso cubiertos, el Folio REPSE con el número y la vigencia del aviso vigente (R4) y, si aplica, los faltantes con la fecha estimada del complemento. Sin marca AEXIS ni AXIA.
- **Semáforo:** gris hasta el día 18 del mes siguiente al cobro; amarillo mientras no se envíe; rojo desde cinco días hábiles antes del vencimiento; «Vencido» después; «Enviado parcial» en ámbar hasta el complemento.

### VI.5 Fecha de cobro (F4-3)

- CFDI con método «pago en una sola exhibición»: fecha del CFDI, salvo que el responsable capture otra (bitácora).
- CFDI con método «pago en parcialidades o diferido»: fecha de cada complemento de pago; cada uno alimenta el paquete de su mes.
- Sin XML de pago: captura manual del responsable con la fuente (aviso del Cliente conforme a la cláusula 10, estado de cuenta), en bitácora.
- CFDI sin cobro a los 30 días naturales de su emisión: amarillo «¿Ya te pagaron?».

### VI.6 Datos personales

- El paquete solo incluye CFDI de nómina de personas asignadas al contrato del Cliente en el periodo de servicio.
- Acceso a los XML de nómina: los perfiles de la plataforma que ya ven nómina en Axia RH y el responsable de paquetes; nadie más.
- La bitácora guarda qué archivos se enviaron, a qué correo y cuándo; la conservación la fija F6 con la plataforma.

### VI.7 Plan anual y calendario

| Obligación (PAC_ID propuesto) | Calendario | Plan anual (si queda en ámbar o rojo) | Referencia para advertir |
|---|---|---|---|
| Carga mensual (REPSE-CARGA-aaaa-mm) | Fecha límite interna, día 20 | No: periodicidad a tiempo | — |
| ICSOE (REPSE-ICSOE-aaaa-n) | Fecha límite, día 17 recorrido | Sí | Plazo normativo |
| SISUB (REPSE-SISUB-aaaa-n) | Ídem | Sí | Plazo normativo |
| Aviso de actualización (REPSE-ICSOEACT-aaaa-n) | Último día del mes; recordatorio el día 17 | Sí | Plazo normativo |
| Corrección pedida por el IMSS o el INFONAVIT | Fecha límite en días hábiles | Sí | Plazo normativo |
| Paquete (REPSE-PAQ-cliente-aaaa-mm) | Último día del mes siguiente al cobro | Sí | Plazo normativo (IVA); plazo interno (ISR) |

Responsables: R3. Tipos de evento nuevos del calendario: «Informe cuatrimestral», «Aviso de actualización», «Paquete a cliente», «Carga mensual REPSE»; todos de fecha límite, no se crean ni se mueven en el calendario.

### VI.8 Sin asignación (mientras Axia RH no atienda P2)

Si una persona con REPSE_APLICA = Sí tiene XML de nómina en el mes y no tiene asignación a ningún contrato, el sistema pide al responsable, una vez por persona y periodo, a qué contrato o contratos se asignó; queda en bitácora y alimenta informes, paquetes y F5. Cuando Axia RH atienda P2, la asignación llega sola y esta pantalla desaparece. *Nota de Cerebro (18/12/2026), por el corte F5 (R5): si el contrato tiene más de una actividad, la asignación provisional pide también qué actividad registrada ejecutó la persona; con una sola, se toma sola.* *Nota de Cerebro (21/12/2026, C-7): Axia RH atendió P2. La asignación se lee de ASIGNACION_CONTRATOS y esta captura provisional no se programa (`axia-repse/especificaciones/F4-obligaciones-periodicas.md`, 7).*

### VI.9 Impacto en el sistema (nombres propuestos al Cerebro; verificados contra el diccionario v1.25: ninguno existe)

**Variables nuevas de Axia REPSE**

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_CARGAS | Evento mensual | Registro: mes, documentos (tipo, archivo, UUID cuando es XML), quién y cuándo | Un registro por mes; XML válido | Informes, paquetes, cruce de congruencia (F4-1) |
| REPSE_CFDI_INGRESOS | Configuración propia de Axia REPSE (entidad) | Lista: UUID, cliente, contrato, periodo de servicio, fecha, total, método de pago, cobros (fecha y fuente: XML o captura) | UUID único; cliente del catálogo; contrato vigente en el periodo (alerta si no) | Paquetes (F4-2, F4-3); F5 |
| REPSE_INFORMES | Evento | Registro: sistema (ICSOE · SISUB), periodo, tipo (Normal · Sin información · Sin actividad · Datos continuos · Complementaria de corrección · Complementaria sin efectos · Aviso de actualización), contratos incluidos, personas, fecha, acuse, quién | Acuse obligatorio para verde; máximo de complementarias de REPSE_TABLA_PLAZOS | Semáforo; plan anual; F6 (últimos tres acuses) |
| REPSE_PAQUETES | Evento | Registro: cliente, mes de cobro, CFDI cubiertos, contenido por renglón (legal o contractual), faltantes, estado (VI.4), envío y acuse, complemento | Contenido legal completo o faltantes confirmados para enviar | Semáforo; plan anual; F5; F6 |
| REPSE_RESPONSABLE_INFORMES, REPSE_RESPONSABLE_PAQUETES | Configuración propia (por Empresa) | Usuario de la plataforma | Opcionales; por omisión REPSE_RESPONSABLE | Destinatarios de tareas y avisos (R3) |
| REPSE_TABLA_CONSECUENCIAS | Configuración propia (AEXIS) | Tabla con vigencia (semilla T1 a T8 del hilo 1) | Fecha de inicio de vigencia obligatoria | Textos de alerta de F4 y F6 (nombre que el encargo del 16/12/2026 dejó pendiente) |
| REPSE_TABLA_PLAZOS (de F1; se agregan renglones) | Configuración propia (AEXIS) | Tabla con vigencia | — | Día 17 de enero, mayo y septiembre (ICSOE y SISUB); meses del aviso de actualización; diez días hábiles para corregir a requerimiento del IMSS; cuatro complementarias por periodo; último día del mes siguiente al cobro (IVA); internos: día 20 de la carga, tres días hábiles (informes), cinco días hábiles (paquetes), 30 días naturales sin cobro |

**Cambio a un dato de F1 (decide el Cerebro):** REPSE_NOTIFICACIONES suma el campo «autoridad» (STPS · IMSS · INFONAVIT · SAT) y el tipo «Requerimiento de corrección de informe».

**Sin cambios a variables de Axia RH ni de F2.**

---

## VII. Pendientes de validación

1. **RMF 2026** (hilo 1, VII.5): no se localizó ninguna regla que permita cumplir la entrega de documentación con los acuses del ICSOE y del SISUB u otra facilidad. Mientras no aparezca, F4 entrega lo que exigen la LISR y la LIVA. Si aparece, se agrega como opción del contrato, sin quitar lo legal. Revisar la RMF 2027 cuando se publique.
2. **SISUB** (hilo 1, VII.6; corte F2, VII.2): guía oficial vigente (datos continuos, sin actividad, contenido del layout de contratos y si el monto es obligatorio) y sanción por no presentarlo. Mientras tanto, la hoja incluye los contratos vigentes de periodos anteriores, marcados.
3. **LSS 15-A** (hilo 1, VII.7): texto literal de las fracciones.
4. **Reglamento de la LFPDPPP 2025:** no localizado; revisar si cambia algo de las transferencias pactadas por contrato (II.5).
5. **Fecha de publicación del acuerdo del IMSS** (ACDO.AS2.HCT.241126/352.P.DIR): 14/12/2026 según IDC; confirmar en el DOF. No cambia las reglas.
6. **Contenido de los acuses y de la cédula del SUA:** si el acuse del ICSOE o del SISUB muestra contratos de otros clientes y si la cédula del SUA puede emitirse limitada a ciertas personas. Define cómo se entregan como contractuales (con un acuse real sin datos de la Empresa).
7. **Monto vigente de la multa del CFF 82 fr. XLI** (T5) y **reforma al CFF de 07/11/2025** (hilo 1, VII.13): artículos exactos; solo afectan la tabla de consecuencias.
8. **Factibilidad técnica** (programador): lectura de XML de CFDI de nómina, ingreso y pago; generación de los layouts del SISUB; consulta del estatus del CFDI (D4).

**Pendientes que F4 cierra:** hilo 1, VII.8 (ICSOE: contratos celebrados en el periodo; «Sin información» sin contratos nuevos ✔) y VII.9 (LFPDPPP: arts. 9 fr. I y 36 fr. I ✔; queda el reglamento, VII.4); corte F2, VII.1 (base de la cláusula 11 ✔) y VII.3 (convenios: aviso de actualización ✔). Quedan abiertos, con nuevo alcance: hilo 1, VII.5, VII.6, VII.7 y VII.13 (aquí VII.1, VII.2, VII.3 y VII.7).

**Fuentes de este hilo:** [SIDOF, acuerdo del IMSS (docFuente 5807551)](https://sidof.segob.gob.mx/notas/docFuente/5807551) · [IDC, 14/12/2026](https://idconline.mx/seguridad-social/2026/12/14/icsoe-nuevas-reglas-para-informar-actualizacion-de-contratos) · [KPMG, flash IMSS, diciembre de 2026](https://kpmg.com/mx/es/tendencias/2026/12/flash-imss-aviso-de-actualizacion-de-contratos-en-el-icsoe.html) · [ContadorMx, SISUB, 17/07/2026](https://contadormx.com/sisub-infonavit-guia-art-29-bis-informe-continuo/) · [LFPDPPP vigente, Cámara de Diputados](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf) · [Decreto de reforma a la Ley del INFONAVIT, DOF 21/02/2025](https://gaceta.diputados.gob.mx/PDF/66/2025/feb/DOF21FEB2025-VariosLeyInfonavitLeyFedTrabajoViviendaOrientaSocial.pdf).
