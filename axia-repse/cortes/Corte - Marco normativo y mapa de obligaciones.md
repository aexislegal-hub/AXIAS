# Corte - Marco normativo y mapa de obligaciones

Fecha: 16/12/2026 · Hilo 1 de Axia REPSE: «Marco normativo y mapa de obligaciones» · Encargo: mapa, sección 4.1 · Estado: **entregado para integración del Cerebro; sin aprobación del usuario.** Las propuestas son provisionales (instrucciones, sección 12) y no crean variables: se proponen al Cerebro.

**Convenciones de este corte.**

- Carácter de cada afirmación: **[H]** hallazgo jurídico · **[R]** recomendación · **[E]** decisión estratégica para el usuario.
- Estado de verificación: **✔** verificado en la fuente oficial (DOF por medio del SIDOF, IMSS o el propio Protocolo) · **◐** verificado solo en parte o en fuente secundaria (despachos, prensa especializada) · **✘** por verificar. Ningún artículo, plazo ni multa marcado ◐ o ✘ debe trasladarse a una regla del sistema sin cerrarse antes en la sección VII.
- Niveles de materialidad (instrucciones, sección 5): **(a)** ley laboral, de seguridad social o del registro · **(b)** requisito fiscal para deducir o acreditar · **(c)** evidencia de que el servicio existió y tiene razón de negocios.
- Las cifras de multas y los plazos de autoridad aparecen solo en la tabla semilla VI.6, con fecha de vigencia, para que el sistema los lleve a una tabla; ninguna regla debe fijarlos en el texto.

---

## 0. Lo que aplica del registro y del mapa

- **D1:** la matriz se construye desde la posición de la Empresa prestadora; la contratante aparece solo como «lo que la prestadora debe entregar».
- **D2:** el módulo R, sus documentos y las variables REPSE_ existentes son de Axia RH, que también conserva las alertas de REPSE_VIGENCIA y el bloqueo del módulo R. Esta línea lleva el trámite del registro, los contratos de servicios, los informes ante el IMSS y el INFONAVIT y el expediente de materialidad.
- **D3:** el cliente de la prestadora no entra a la plataforma; recibe por correo un paquete por cliente y periodo, con acuse en bitácora.
- **D4:** validación manual con bitácora; automática solo donde el programador confirme factibilidad.
- **D5:** bloqueo del contrato de servicios y del oficio de asignación con registro vencido o cancelado o con actividad no registrada; alerta en lo demás.
- **D6:** el autodiagnóstico público se construye sobre esta matriz y sobre el Protocolo (sección VI.3).
- **D7:** el catálogo único de proveedores es de la segunda etapa (F3); aquí solo se señala dónde la prestadora es, a su vez, contratante.

---

## I. Diagnóstico ejecutivo

1. **[H] El marco tiene cinco capas, y la que más cambió en 2026 es la del trámite.** La LFT (arts. 12 a 15, sin reformas en esta materia desde 2021) fija la prohibición, el registro y el contrato; las disposiciones generales de la STPS (DOF 24/05/2021, modificadas el 03/02/2023 y el 21/02/2024) fijan los requisitos, la vigencia, la cancelación y la ventana de renovación; el acuerdo de simplificación (DOF 09/06/2026) fusionó inscripción, renovación y cancelación en un solo trámite (STPS-086-002), quitó requisitos a quien tiene hasta diez personas trabajadoras y acortó los plazos de resolución. La LSS y la Ley del INFONAVIT fijan los informes cuatrimestrales (ICSOE y SISUB); la LISR, la LIVA y el CFF fijan la documentación que la prestadora debe entregar a su cliente en cada pago.
2. **[H] El registro se pierde por más causas que el vencimiento.** La cancelación procede en cualquier tiempo por prestar servicios no registrados, por prestar servicios que forman parte del objeto social o de la actividad preponderante del cliente, por créditos fiscales o de seguridad social firmes, por dejar de cumplir requisitos, por no atender requerimientos o por no renovar en plazo, con solo cinco días hábiles para manifestar lo que convenga. Esto exige vigilancia continua, no una alerta de vencimiento.
3. **[H] La prestadora tiene cuatro calendarios distintos:** renovación trienal (ventana de tres meses previos); ICSOE y SISUB cuatrimestrales (día 17 de enero, mayo y septiembre); documentación del IVA para cada cliente, a más tardar el último día del mes siguiente a aquel en que el cliente pagó; y documentación del ISR, que la ley no sujeta a plazo expreso pero que el cliente necesita para deducir.
4. **[H] El Protocolo de Inspección (STPS, septiembre de 2025) es la mejor guía de lo que se exhibe.** Distingue tres acciones (visita de constatación REPSE, inspección en materia de subcontratación e inspección de CGT, SH y CyA con enfoque transversal) y, para la prestadora, revisa siempre lo mismo: aviso de registro y actividades, contratos de servicios con contenido específico, últimos tres acuses del ICSOE y del SISUB, cédula del SUA, número de personas por sexo, recibos de nómina por mes, constancias de capacitación acordes con la actividad, contratos individuales, que no subcontrate personal, que el personal corresponda al número aproximado del contrato y al objeto del servicio, y que esté identificado en las instalaciones del cliente. A eso se suman entrevistas a una muestra de entre el 40 % y el 100 % del personal.
5. **[H] La STPS cruza información con el IMSS, el SAT y el INFONAVIT** (art. Quinto de las disposiciones; Protocolo, sección I, inciso i). Las incongruencias entre el contrato (número aproximado de personas), el ICSOE, el SISUB, el SUA y los CFDI de nómina son, en sí mismas, un factor de riesgo que dispara visitas. **[R]** El sistema debe detectarlas antes que la autoridad (propuesta P4).
6. **[H] Hay un hueco de datos que afecta a casi todas las obligaciones periódicas.** Para presentar el ICSOE y el SISUB, armar el paquete de cada cliente y acreditar que el personal corresponde al contrato, el sistema debe saber qué personas atendieron qué contrato en qué periodo. Hoy solo lo sabe cuando REPSE_LUGAR_TIPO = Cliente (oficio de asignación e historial de lugar de prestación). Con REPSE_LUGAR_TIPO = Empresa (servicios desde la Empresa por órdenes de servicio) no hay registro de asignación (propuesta P2).
7. **[H] Los identificadores del registro están mal nombrados en el sistema.** El aviso de registro tiene un **número de registro** y un **folio por cada actividad**; el trámite tiene un **folio de ingreso**. REPSE_FOLIO no dice cuál de los tres es, y REPSE_ACT_NUMERO llama «número» a lo que la STPS llama «folio» (sección II.9 y propuesta P1).
8. **[E] Falta una decisión del usuario:** qué hace el bloqueo de D5 cuando el registro llega a su fecha de vencimiento con la renovación presentada en plazo y sin resolver (sección VI.4, escenario E2, y pendiente VII.3).
9. **[H] Materialidad.** Ninguna norma da una lista cerrada del nivel (c), pero la reforma al CFF publicada el 07/11/2025 refuerza que el CFDI debe amparar operaciones reales y permite a la autoridad desconocer sus efectos (◐). Para la prestadora, el expediente por contrato y periodo protege dos cosas: su propio registro (que el servicio registrado es el que se presta) y la deducción de su cliente.

---

## II. Análisis jurídico

### II.1 Fuentes revisadas

| Fuente | Publicación y última modificación relevante | Qué regula para esta línea | Estado |
|---|---|---|---|
| LFT, arts. 12, 13, 14, 15, 41, 127 fr. VIII, 1004-A y 1004-C | Decreto DOF 23/04/2021 (transitorios reformados el 31/07/2021). Las reformas posteriores a la LFT (la última, 14/05/2026) no tocan estos artículos según el índice de reformas de la Cámara de Diputados | Prohibición de la subcontratación de personal; servicios u obras especializados que no formen parte del objeto social ni de la actividad preponderante del beneficiario; grupo empresarial; contrato por escrito con objeto y número aproximado de personas; responsabilidad solidaria; registro, renovación trienal, resolución en 20 días con afirmativa ficta previo requerimiento; negativa y cancelación; multas | ✔ en contenido (texto del decreto en el SIDOF y en el portal del IMSS); ◐ en literalidad de 1004-C |
| Acuerdo de disposiciones generales del registro (art. 15 LFT) | DOF 24/05/2021, firmado el 18/05/2021 | Definiciones; requisitos (art. Octavo); folio de ingreso (Noveno); resolución en 20 días hábiles (Décimo); información adicional (Décimo Primero); aviso de registro con número de registro y folio por actividad (Décimo Segundo); vigencia de tres años (Décimo Tercero); negativa (Décimo Cuarto); cancelación y audiencia de cinco días hábiles (Décimo Quinto); renovación (Décimo Sexto); identificación del personal (Décimo Séptimo); registro y folio en los contratos (Décimo Octavo); consulta pública (Décimo Noveno); intercambio de información (Quinto) | ✔ |
| Acuerdo modificatorio | DOF 03/02/2023 (vigente desde el 04/02/2023) | Información a beneficiarias (Décimo Tercero-A); documentación que los inspectores piden a ambas partes (Décimo Tercero-B y C, que el Protocolo cita para contratos, nómina, número de personas, objeto e identificación); nuevos supuestos de negativa y cancelación; modificación o actualización del aviso con resolución en 20 días hábiles | ◐ (texto oficial no leído; contenido por el Protocolo y por notas de despachos) |
| Acuerdo modificatorio | Firmado el 06/02/2024; DOF 21/02/2024 según el Protocolo | Renovación en ventana de tres meses previos al vencimiento, con tabla por mes de otorgamiento; cancelación por no renovar (Décimo Quinto, inciso g); requisitos de objeto social o constancia de situación fiscal; **obligación de informar a los beneficiarios la renovación** (Décimo Octavo, segundo párrafo); Décimo Quinto-A | ✔ en el SIDOF, salvo el texto de Décimo Quinto y Décimo Quinto-A (✘) |
| Acuerdo por el que se establecen acciones de simplificación para trámites ante la STPS | Firmado el 29/05/2026; DOF 09/06/2026; vigente desde el día hábil siguiente; un año para adecuaciones normativas y de sistemas | Trámite único «Registro de Prestadoras de Servicios Especializados u Obras Especializadas», homoclave STPS-086-002; requisitos para hasta diez y para más de diez personas trabajadoras; plazo de resolución de 5 días hábiles para hasta diez personas; se elimina el comprobante de domicilio; la STPS no pide documentos que ella emite ni copias simples | ✔ en el SIDOF; ◐ en dos puntos: modalidades (el art. Segundo dice inscripción, renovación y cancelación; los arts. Tercero y Cuarto dicen alta, actualización y cancelación) y plazo para más de diez personas (15 días hábiles, sin claridad) |
| Protocolo de Inspección en Materia de Subcontratación | STPS, septiembre de 2025 (`axia-repse/referencias/`) | Visitas e inspecciones, indicadores, formas de acreditar (anexos 1 a 4), cuestionario (anexo 5), muestra de entrevistas, actuaciones posteriores | ✔ (leído completo por reconocimiento de texto). El anexo 6 (intercambio de información) que cita la sección I no viene en el archivo |
| LSS, art. 15-A; 304-A fr. XXII; 304-B fr. V | Decreto DOF 23/04/2021 | Responsabilidad solidaria de la beneficiaria; informe cuatrimestral de los contratos a más tardar el día 17 de enero, mayo y septiembre; multa por no presentarlo o presentarlo fuera de plazo | ✔ en contenido; ◐ en el detalle de las fracciones (las fuentes difieren sobre si la fracción II incluye datos por trabajador; el portal del IMSS sí los pide: NSS, CURP y salario base de cotización) |
| ICSOE (portal y guía del IMSS) | Vigente al 15/12/2026 | Tipos de informativa «Normal» y «Sin información»; los contratos de una informativa deben haber iniciado en el periodo; si el último día es inhábil se recorre al siguiente hábil | ✔ |
| Ley del INFONAVIT, art. 29 Bis, y Reglas de carácter general del art. 29 Bis (SISUB) | Decreto DOF 23/04/2021; reglas difundidas en el portal del INFONAVIT en 2021 | Informe cuatrimestral con datos generales, contratos (en PDF), aportaciones y amortizaciones, trabajadores, salario base de aportación y aviso de registro; misma periodicidad | ✔ en la ley; ◐ en las reglas; sanción ✘ |
| CFF, arts. 15-D, 26 fr. XVI, 81 fr. XLV, 82 fr. XLI, 108 | Decreto DOF 23/04/2021; reforma DOF 07/11/2025 (CFDI de operaciones inexistentes o simuladas) | Sin efectos fiscales la subcontratación de personal; responsabilidad solidaria; **infracción de la prestadora que no entrega a su cliente la información de LISR y LIVA**, multa por cada obligación; defraudación calificada por simulación | ✔ en 81 y 82 (contenido); ◐ en la reforma de 2025 (números de artículo no confirmados) |
| LISR, art. 27 fr. V, tercer párrafo, y art. 28 fr. XXXIII | Decreto DOF 23/04/2021 | El cliente verifica el registro y obtiene copia de los CFDI de nómina del personal que le prestó el servicio, del recibo bancario del entero de las retenciones, y del pago de cuotas al IMSS y aportaciones al INFONAVIT; la prestadora está obligada a entregarlos | ✔ |
| LIVA, art. 5o. fr. II, segundo párrafo | Decreto DOF 23/04/2021 | El cliente verifica el registro y obtiene copia de la declaración del IVA y del acuse de pago; la prestadora entrega a más tardar el último día del mes siguiente a aquel en que el cliente pagó; si el cliente no la obtiene, presenta complementaria disminuyendo el acreditamiento | ✔ |
| Resolución Miscelánea Fiscal 2026 | DOF 28/12/2025 y modificaciones | Posibles facilidades para cumplir la entrega de información | ✘ (no se revisó regla por regla; ver VII.5) |
| LFPDPPP | DOF 20/03/2025 (ley nueva) | Transferencia a la contratante de datos de personas trabajadoras de la prestadora; minimización; aviso de privacidad | ✔ en vigencia; reglamento no localizado (✘) |

### II.2 El registro

- **[H] Quién y cuándo.** Toda persona que preste servicios u obras especializados con personal propio debe estar inscrita en el padrón antes de prestarlos; el registro es indispensable para prestar (LFT 13 y 15; disposiciones, Décimo Tercero). ✔
- **[H] Requisitos de fondo.** Estar al corriente de obligaciones fiscales y de seguridad social a la fecha de la solicitud; acreditar el carácter especializado (capacitación, certificaciones, permisos, equipamiento, tecnología, activos, maquinaria, nivel de riesgo, rango salarial, experiencia); que el servicio esté en el objeto social o, en persona física, en la constancia de situación fiscal (disposiciones, Octavo, con la modificación de 2024). ✔
- **[H] Requisitos documentales desde el 10/06/2026.** Hasta diez personas trabajadoras: formulario en línea y constancia del RFC (persona física) o acta constitutiva con objeto social vigente (persona moral). Más de diez: además, identificación oficial, poder notarial, comprobante de nómina, registros patronales, cédula de determinación de cuotas del SUA. El comprobante de domicilio se elimina para todos (acuerdo de 09/06/2026, arts. Primero, Tercero y Cuarto). ✔ **[R]** No queda claro si «personas trabajadoras» es el total de la Empresa o el personal que presta el servicio (VII.11); mientras se aclara, el sistema debe usar el total con relación vigente (PLANTILLA_NUM, criterio del diccionario).
- **[H] Identificadores.** El trámite asigna un **folio de ingreso** (Noveno); el aviso de registro contiene el **número de registro**, un **folio por cada servicio u obra especializada**, el nombre de cada uno y los datos del titular (Décimo Segundo). El Protocolo verifica la autenticidad del aviso escaneando su código QR o consultando el padrón público. ✔
- **[H] Plazos de resolución.** LFT: 20 días; si no hay respuesta, requerimiento y tres días; si persiste, el registro «se tendrá por efectuado» (afirmativa ficta). El acuerdo de 2026 reduce a 5 días hábiles para hasta diez personas; para más de diez el texto indica 15 días hábiles sin claridad (◐). La modificación o actualización del aviso se resuelve en 20 días hábiles con la misma afirmativa ficta (acuerdo de 2023, ◐).
- **[H] Vigencia y renovación.** Tres años desde la inscripción, sin importar actualizaciones posteriores (Décimo Tercero). La renovación se tramita en la plataforma de la STPS dentro de los tres meses anteriores al vencimiento, en la ventana que da la tabla por mes de otorgamiento (por ejemplo, otorgado en junio, renovación de marzo a mayo); los registros otorgados desde 2024 usan los meses asignados para 2022 y 2023; quien no renueva en plazo es cancelado y, si vuelve a inscribirse, inicia un nuevo periodo (Décimo Sexto, 2024). ✔ El acuerdo de 2026 no cambia la vigencia ni la ventana (◐: el texto no las menciona).
- **[H] Aviso a los clientes.** Renovado el registro, la prestadora «deberá de informar a sus beneficiarios» la renovación (Décimo Octavo, segundo párrafo, 2024). ✔ Es obligación de la prestadora y encaja con D3.
- **[H] Negativa y cancelación.** Se niega por no acreditar el carácter especializado, incumplimiento fiscal o de seguridad social, requisitos incompletos, información falsa, documentos ilegibles, requerimientos no atendidos o datos inconsistentes (Décimo Cuarto; el inciso a fue derogado en 2024). Se cancela en cualquier momento por las causas del punto I.2, previa notificación y cinco días hábiles para manifestar lo que convenga (Décimo Quinto). ✔ La modificación de 2023 añadió supuestos que no se pudieron leer (✘).
- **[H] Cancelación tras una visita.** Si la minuta de constatación revela incumplimientos, la DGIFT inicia el procedimiento de cancelación del Décimo Quinto; si concluye en cancelación, pide la baja inmediata del padrón (Protocolo, sección IV, a). Tras una inspección, puede iniciarse el procedimiento administrativo sancionador y, además, el de cancelación (sección IV, b). ✔

### II.3 El contrato de servicios

- **[H] Contenido mínimo legal (nivel a).** Por escrito; objeto de los servicios u obras; número aproximado de personas trabajadoras que participarán (LFT 14). Registro y folio vigentes (disposiciones, Décimo Octavo). ✔
- **[H] Contenido que revisa la inspección (nivel a, por práctica de autoridad documentada).** Nombre o razón social del cliente; domicilio o domicilios donde el personal presta el servicio; número de personas que lo prestan; vigencia con inicio y término; todos los objetos del contrato; firma de ambas partes; registro y folio de la actividad (Protocolo, indicadores para contratistas y anexos 1, 2 y 4). ✔
- **[H] Límite de fondo.** El servicio no debe formar parte del objeto social ni de la actividad económica preponderante del cliente (LFT 13). Es causa de cancelación del registro de la prestadora, no solo un riesgo del cliente (Décimo Quinto). ✔ **[R]** La prestadora debe dejar constancia de que lo verificó (objeto social del cliente y su actividad preponderante) al celebrar cada contrato: es un dato de F2.
- **[H] Grupo empresarial.** Los servicios complementarios o compartidos entre empresas del mismo grupo son especializados si no forman parte del objeto social ni de la actividad preponderante de quien los recibe (LFT 13, segundo párrafo). ✔

### II.4 Informes cuatrimestrales

- **[H] ICSOE (IMSS).** Lo presenta quien está en el padrón; datos de las partes, de cada contrato (objeto, servicio u obra contratado, inicio y, si se conoce, fin) y de cada persona trabajadora (NSS, CURP, salario base de cotización). Periodos enero-abril, mayo-agosto y septiembre-diciembre, con vencimiento el día 17 de mayo, septiembre y enero; si es inhábil, el siguiente hábil. Hay informativa «Sin información» para el periodo sin contratos nuevos. La guía del IMSS indica que los contratos de una informativa deben haber iniciado en el periodo. ✔
- **[H] SISUB (INFONAVIT).** Misma periodicidad; datos generales, contratos (en PDF, con número, tipo, objeto, monto, vigencia, registro patronal, número estimado de personas y datos del beneficiario), aportaciones y amortizaciones, trabajadores, salario base de aportación y aviso de registro en PDF; se presenta en el Portal Empresarial con archivos PDF y CSV. ◐
- **[H] Lo que mira la STPS.** En toda acción de vigilancia pide los **últimos tres acuses** de cada sistema y anota de ellos el número de contratos vigentes y el total de personas (Protocolo). ✔ **[R]** Hay una tensión entre «contratos iniciados en el periodo» (guía del IMSS) y «contratos vigentes» (Protocolo): el sistema debe guardar, por periodo, qué contratos se informaron y por qué no se informaron los demás (VII.8).

### II.5 Documentación para la deducción y el acreditamiento del cliente

- **[H] ISR (nivel b).** Por cada pago, el cliente debe obtener copia de: CFDI de nómina del personal que le prestó el servicio; recibo bancario de la declaración de entero de las retenciones de ese personal; pago de cuotas al IMSS; pago de aportaciones al INFONAVIT. La prestadora «estará obligada a entregar» esos comprobantes (LISR 27 fr. V, tercer párrafo). La ley no fija plazo de entrega. ✔
- **[H] IVA (nivel b).** El cliente debe obtener copia de la declaración del IVA de la prestadora y del acuse de recibo del pago; la prestadora los entrega a más tardar el último día del mes siguiente a aquel en que el cliente pagó la contraprestación y el IVA (LIVA 5o. fr. II). ✔
- **[H] Consecuencia para la prestadora.** No entregar esa información es infracción propia de la prestadora, con multa por cada obligación incumplida (CFF 81 fr. XLV y 82 fr. XLI). ✔ Para el cliente, sin la documentación no hay deducción ni acreditamiento.
- **[H] Lo que no es obligación legal de entrega.** Opiniones de cumplimiento, acuses del ICSOE y del SISUB, constancia de situación fiscal o listas de personal no los exige la ley a la prestadora frente a su cliente; los clientes suelen pedirlos para administrar su responsabilidad solidaria (LSS 15-A, Ley del INFONAVIT 29 Bis, CFF 26 fr. XVI). **[R]** El paquete debe distinguirlos (sección VI.2) para que la prestadora no entregue datos personales que nada la obliga a entregar.

### II.6 Responsabilidad solidaria y riesgo penal

- **[H]** El cliente responde solidariamente por las obligaciones laborales (LFT 14), de seguridad social (LSS 15-A, previo requerimiento a la prestadora) y de vivienda (Ley del INFONAVIT 29 Bis) del personal que le prestó el servicio, y fiscalmente si contrató en contravención al art. 15-D (CFF 26 fr. XVI). ✔ Para la prestadora esto es riesgo comercial: el cliente retiene pagos o rescinde si no recibe la documentación.
- **[H]** La utilización de esquemas simulados de prestación de servicios especializados es supuesto de defraudación fiscal calificada (CFF 108). ◐

### II.7 Materialidad

- **[H]** Nivel (a): registro, actividades, contrato, ICSOE, SISUB, SUA, contratos individuales, nómina, capacitación, identificación. Nivel (b): CFDI que ampare la operación real, documentación de LISR y LIVA, pago. Nivel (c): entregables, órdenes de servicio, bitácoras, reportes, comunicaciones, listas de asistencia del personal asignado, acreditación de qué actividad registrada ejecutó cada persona en cada contrato.
- **[H]** El Protocolo convierte parte del nivel (c) en objeto de inspección laboral: que el personal realice el objeto del contrato, en número aproximado al pactado, sin realizar actividades del objeto social o de la actividad preponderante del cliente, debidamente identificado. Se acredita con documentos, interrogatorios y recorridos. ✔
- **[R]** El expediente de F5 debe ser proporcional: por contrato y periodo, con un mínimo para todos (asignación de personal, entregable u orden de servicio, CFDI y pago) y un nivel reforzado por monto o riesgo que fijará F5. La plataforma registra lo que ocurrió; nunca genera la evidencia.

### II.8 Datos personales

- **[H]** El paquete de LISR contiene CFDI de nómina con RFC, CURP y salario de personas trabajadoras de la prestadora. La entrega está exigida por ley, lo que la hace lícita; el artículo de la LFPDPPP 2025 que exime del consentimiento por cumplimiento de obligación legal está por confirmar (✘).
- **[R]** Minimización: solo el personal que atendió ese contrato en ese periodo (depende de P2); nada que la ley no exija (opiniones, listas con datos de contacto, expedientes completos); envío por la función de D3 con acuse y conservación en bitácora; el aviso de privacidad del paquete de contratación de Axia RH debe prever esta transferencia (VII.9).

### II.9 Denominación y numeración de las actividades (pendiente de Axia RH sobre REPSE_ACT_NUMERO)

- **[H]** La STPS no «numera» actividades: el aviso de registro asigna un **folio** a cada servicio u obra especializada, junto con su nombre (disposiciones, Décimo Segundo). El Protocolo define los servicios u obras especializados como las actividades «asentadas en el aviso de registro y el padrón público […] que cuentan con un número de folio específico», y exige en el contrato «el registro y folio de la actividad». ✔
- **[H]** Al solicitar, la prestadora captura la actividad especializada conforme al catálogo de actividades del IMSS, las actividades a registrar y su actividad económica preponderante (Octavo, numeral 1). ✔
- **[H]** El formato del número de registro y del folio de actividad no se pudo confirmar en una fuente oficial (✘). **[R]** Mientras no se confirme, ambos se capturan como texto, tal como aparecen en el aviso, sin máscara de formato, y la validación es la consulta manual al padrón público con bitácora (D4).
- **[R]** Consecuencia para Axia RH: REPSE_FOLIO debe describirse como «número de registro del aviso de registro» y REPSE_ACT_NUMERO como «folio de la actividad en el aviso de registro»; la declaración del contrato individual debe decir «folio» y no «número» (propuesta P1, encargo).

---

## III. Depuración

| Lo que no aporta | Por qué | Consecuencia de quitarlo |
|---|---|---|
| Comprobante de domicilio en el expediente del trámite | Eliminado por el acuerdo de 09/06/2026; la STPS ya no lo pide | Ninguna; el Protocolo lo menciona como documento para recabar datos generales en la visita, pero cualquier documento que acredite el domicilio sirve |
| Pedir para el trámite, a quien tiene hasta diez personas, identificación, poder, nómina, registros patronales o SUA | Eliminados para ese tamaño (acuerdo de 2026, art. Primero) | Ninguna para el trámite; esos documentos siguen existiendo en Axia RH para otras finalidades |
| Opinión de cumplimiento como documento obligatorio del paquete al cliente | Ninguna ley obliga a la prestadora a entregarla | Si el cliente la pide por contrato, se agrega como entrega contractual, no legal (VI.2) |
| Acuses del ICSOE y del SISUB como entrega obligatoria al cliente | Ídem; además contienen datos de personas que atendieron a otros clientes | Igual que la anterior; si se entregan, solo la parte del contrato de ese cliente |
| Una alerta propia de vencimiento del registro en esta línea | Ya la tiene Axia RH (D2) | Ninguna; esta línea lleva el trámite, no la alerta de vigencia |
| Un «certificado de especialización» genérico como requisito | No existe en la ley; el carácter especializado se acredita con elementos concretos ante la STPS (Octavo, 3) | Ninguna; se conserva la evidencia real que se usó en el trámite |
| Constancias de capacitación sin relación con la actividad registrada | El Protocolo pide capacitación «acorde a la actividad que realizan» | Ninguna; las demás siguen en Axia CYA |

---

## IV. Matriz de propuestas

| # | Problema | Por qué importa y riesgo | Cambio | Beneficio | Carácter |
|---|---|---|---|---|---|
| P1 | Los identificadores del registro no están bien definidos (REPSE_FOLIO, REPSE_ACT_NUMERO) y falta la fecha de otorgamiento | El contrato de servicios debe indicar registro y folio vigentes; un contrato con el folio de ingreso en lugar del número de registro no acredita nada. Sin fecha de otorgamiento no se calcula la ventana de renovación | Encargo a Axia RH: precisar las descripciones (II.9) y agregar la fecha de otorgamiento como dato de empresa, o confirmar que REPSE_VIGENCIA se captura como fecha de vencimiento y derivar de ella la ventana | Contratos y declaraciones correctos; ventana calculable | Obligatorio |
| P2 | El sistema no sabe qué personas atendieron qué contrato y periodo cuando REPSE_LUGAR_TIPO = Empresa | Sin ese dato no se arma el ICSOE por trabajador, ni el SISUB, ni el paquete de LISR (CFDI de nómina del personal que prestó el servicio), ni se acredita el número aproximado del contrato | Registro de asignación persona-contrato-periodo para todo trabajador REPSE: con Cliente, lo alimenta el oficio de asignación y el historial; con Empresa, una asignación sin oficio, por contrato, con fecha de inicio y fin | Habilita F4 y F5 sin recaptura; reduce el paquete a lo necesario (datos personales) | Obligatorio |
| P3 | El plazo del IVA corre desde el pago del cliente, dato que hoy no existe | Entregar tarde es infracción de la prestadora y el cliente pierde el acreditamiento | F4 captura, por CFDI de ingreso emitido al cliente, la fecha de cobro (manual o, si el programador lo confirma, por el complemento de pago) y calcula el vencimiento por mes calendario | Calendario exacto por cliente | Obligatorio |
| P4 | La autoridad cruza número de personas entre contrato, ICSOE, SISUB, SUA y nómina | Una incongruencia dispara visitas y es causa de inconsistencia en el trámite (Décimo Cuarto) | Validación de congruencia por contrato y periodo: personas asignadas frente al número aproximado del contrato y frente a lo informado; alerta con semáforo, sin bloqueo (D5) | La prestadora corrige antes de informar | Estratégico |
| P5 | La cancelación procede por créditos firmes o por dejar de cumplir requisitos, en cualquier tiempo | Una opinión negativa no detectada puede terminar en cancelación y, por D5, en bloqueo de contratos | Revisión periódica de la opinión de cumplimiento ante el SAT, el IMSS y el INFONAVIT, con resultado y responsable en bitácora (manual por D4); periodicidad mensual recomendada | Detección temprana | Recomendable |
| P6 | La renovación es un trámite con estados y plazos, no una fecha | Presentarla fuera de la ventana cancela el registro; la afirmativa ficta exige un requerimiento expreso | F1 lleva el trámite: ventana, presentación (fecha y folio de ingreso), plazo de resolución según tamaño, requerimiento de afirmativa ficta, resolución y aviso a los clientes (Décimo Octavo) | Ningún registro se pierde por omisión | Obligatorio |
| P7 | La notificación de inicio de cancelación da cinco días hábiles | Sin un plan, el plazo se pierde | Evento «notificación de la STPS» con vencimiento en días hábiles, responsable y expediente de respuesta que se arma desde F5 y F6 | Respuesta oportuna con prueba | Obligatorio |
| P8 | En una visita se piden los últimos tres acuses, el SUA, nómina, contratos y constancias, y en constatación pueden recibirse por vía electrónica | La prestadora que no tiene todo a la mano queda en la minuta como incumplida | F6: expediente exportable por visita con los documentos de la sección VI.3, generado desde lo ya registrado | Respuesta inmediata | Recomendable |
| P9 | El modelo de contrato debe contener los campos que revisa la inspección | Un contrato sin domicilios, sin vigencia de término o sin firmas de ambas partes es observado | F2 incorpora como contenido mínimo los campos de II.3 y valida que exista firma de ambas partes antes de tenerlo por vigente | Contrato que resiste la inspección | Obligatorio |
| P10 | El paquete al cliente mezcla entregas legales y prácticas de mercado | Riesgo de entregar datos personales sin base | El paquete distingue «legal» y «contractual»; lo contractual solo se activa si el contrato lo pacta | Cumplimiento y minimización | Obligatorio |
| P11 | El personal debe estar identificado en las instalaciones del cliente | Es indicador de inspección y obligación del acuerdo (Décimo Séptimo) | Evidencia de identificación (credencial o gafete con imagen, nombre o código) por persona asignada; quién la emite lo decide Axia RH | Prueba de diferenciación del personal | Recomendable |
| P12 | La prestadora no puede subcontratar personal para prestar su servicio | Es indicador de la visita de constatación y causa de cancelación | Pregunta de control en F1 y F2: si para un contrato interviene un tercero, la prestadora es contratante de ese tercero y debe pasar por F3 (segunda etapa) | Detecta el riesgo antes de la visita | Obligatorio |
| P13 | Requisitos y plazos del trámite dependen de tener hasta diez o más personas | Presentar documentos de más no daña; presentar de menos causa negativa | F1 calcula el umbral con PLANTILLA_NUM y muestra la lista de requisitos que aplica | Simplicidad | Recomendable |

---

## V. Integración con las líneas

| Línea | Qué decide esta línea | Qué toma o pide | Ajuste propuesto |
|---|---|---|---|
| **Axia RH (módulo R)** | El trámite del registro, los contratos de servicios, la asignación por contrato (P2) y el expediente | Toma REPSE_FOLIO, REPSE_VIGENCIA, REPSE_ACTIVIDADES (REPSE_ACT_NUMERO, REPSE_ACT_DESCRIPCION), REPSE_LUGAR_TIPO, REPSE_APLICA, catálogo de clientes, PERSONA_CENTRO_HISTORIAL, PLANTILLA_NUM | Encargo (por el Cerebro): P1 (descripciones y fecha de otorgamiento); P2 (asignación con lugar Empresa); P11 (identificación del personal). **Observación, no contradicción:** el contrato individual no identifica la actividad especializada de cada persona; el Protocolo revisa «puesto y/o actividad», lo que el puesto satisface, pero la acreditación de la actividad por persona debe quedar en el expediente de F5 (D2 ya lo prevé) |
| **Axia CYA** | Nada | Constancias de capacitación del personal REPSE, relacionadas con la actividad registrada | Encargo informativo: el Protocolo pide constancias «acordes a la actividad»; conviene que la DC-3 o el registro de cursos permita filtrar por actividad REPSE |
| **Axia NOMs** | Nada | LUGAR_TIPO «Instalación de cliente» | Informativo: en la inspección de la beneficiaria se revisan proceso productivo, recipientes a presión y sustancias químicas del centro inspeccionado; no son obligaciones de la prestadora, salvo las de su propio personal |
| **Axia Compliance** | Nada | Cláusula de seguridad para contratistas (NOM-017) | *Nota de Cerebro (17/12/2026), por el corte F2 (V): la cláusula de contratistas de Axia Compliance la impone una contratante; en F2 la Empresa es la contratista y acepta las reglas de seguridad del cliente (R7 del corte F2). La cláusula se usa en F3, cuando la Empresa contrata a un proveedor; no se duplica.* |
| **Axia Plataforma** | Nada | Calendario común (mes calendario, días hábiles y recorrido al siguiente hábil), plan anual, notificaciones, bitácora, conservación, envío con acuse (D3), tabla de consecuencias con vigencia, expedientes PDF o ZIP | Encargo (por el Cerebro): calendario de días inhábiles federales para ICSOE, SISUB y plazos de la STPS; tabla semilla VI.6 |
| **Autodiagnóstico (D6)** | Contenido | Indicadores y cuestionario del Protocolo (VI.3) | Base de preguntas sin datos personales |

**Contradicciones con otras líneas:** ninguna nueva. La ambigüedad de REPSE_FOLIO se trata como precisión (P1), no como contradicción, porque no cambia ningún documento ya aprobado más allá de su descripción.

---

## VI. Documento propuesto: matriz de obligaciones de la prestadora

### VI.1 Obligaciones de la Empresa prestadora

Columnas «D4 / D5»: validación posible (manual con bitácora, o automática solo si el programador lo confirma) y si la plataforma bloquea o alerta. «Consec.» remite a la tabla VI.6.

| # | Obligación y fuente | Qué se hace o entrega | Periodicidad y vencimiento | Autoridad | Evidencia que la acredita | Nivel | Consec. | D4 / D5 | Función |
|---|---|---|---|---|---|---|---|---|---|
| O1 | Registro vigente antes de prestar (LFT 13 y 15; disp. Décimo Tercero) ✔ | Obtener y conservar el aviso de registro | Única, con vigencia de tres años | STPS (UTD y DGIFT) | Aviso de registro con QR; consulta al padrón | a | T1, T6 | Manual (padrón; automática si es factible) / **Bloqueo** de contrato y oficio sin registro vigente (D5) | F1 |
| O2 | Prestar solo actividades registradas (disp. Octavo 1 ñ y Décimo Quinto) ✔ | Que cada contrato tenga una o más actividades con folio en el aviso | Permanente; en cada contrato | STPS | Aviso de registro; contrato con folio | a | T6 | Manual / **Bloqueo** si la actividad del contrato no está registrada (D5) | F1, F2 |
| O3 | Servicio dentro del objeto social o de la constancia de situación fiscal (disp. Octavo 3, mod. 2024) ✔ | Revisar que cada actividad registrada esté en el objeto social vigente | Al registrar, al actualizar y al reformar estatutos | STPS | Acta y reformas; constancia | a | T6 | Manual / alerta | F1 |
| O4 | Mantenerse al corriente fiscal y de seguridad social (LFT 15; disp. Octavo 2 y Décimo Quinto) ✔ | Pagar y vigilar la situación ante el SAT, el IMSS y el INFONAVIT | Permanente; revisión mensual recomendada (P5) | STPS, SAT, IMSS, INFONAVIT | Opiniones de cumplimiento con fecha | a | T6 | Manual con bitácora (automática si es factible) / alerta | F1 |
| O5 | Renovar cada tres años (LFT 15; disp. Décimo Sexto, mod. 2024; acuerdo 2026) ✔ | Presentar la renovación (trámite STPS-086-002) | Ventana de tres meses previos al vencimiento, por mes de otorgamiento | STPS | Folio de ingreso; aviso renovado | a | T6, T1 | Manual / alerta (la de vigencia es de Axia RH); al vencer, bloqueo D5 (ver E2) | F1 |
| O6 | Informar la renovación a los clientes (disp. Décimo Octavo, segundo párrafo, mod. 2024) ✔ | Enviar el aviso renovado a cada cliente con contrato vigente | Al obtener la renovación (sin plazo expreso; **[R]** dentro de los cinco días hábiles siguientes) | STPS | Envío con acuse (D3) | a | T6 | Automática (envío y acuse) / alerta | F1, F4 |
| O7 | Actualizar o modificar el registro (acuerdo 2023; acuerdo 2026) ◐ | Solicitar la modificación al agregar o quitar actividades o cambiar datos | Por evento, antes de prestar la actividad nueva | STPS | Folio de ingreso; aviso modificado | a | T6 | Manual / **bloqueo** del contrato con la actividad nueva hasta que esté en el aviso (D5) | F1 |
| O8 | Atender requerimientos y la audiencia de cancelación (disp. Décimo Primero y Décimo Quinto) ✔ | Responder con documentos | Cinco días hábiles para la audiencia de cancelación; el que fije cada requerimiento | STPS | Escrito y acuse | a | T6 | Manual / alerta con vencimiento en días hábiles (P7) | F1, F6 |
| O9 | Contrato por escrito con objeto y número aproximado de personas (LFT 14), registro y folio (disp. Décimo Octavo) y campos de inspección (Protocolo) ✔ | Celebrar y firmar el contrato con cada cliente | Antes de iniciar el servicio; por cada contrato y cada modificación | STPS (inspección) | Contrato firmado por ambas partes | a | T1, T6 | Manual / **bloqueo** de generación sin registro o actividad (D5); alerta sin firma | F2 |
| O10 | Que el servicio no forme parte del objeto social ni de la actividad preponderante del cliente (LFT 13; disp. Décimo Quinto) ✔ | Verificar objeto social y actividad del cliente y dejar constancia | Al contratar y al cambiar el objeto | STPS | Constancia de verificación con fuente | a | T1, T6 | Manual / alerta | F2 |
| O11 | No subcontratar personal para prestar el servicio (LFT 12; Protocolo) ✔ | Prestar con personal propio | Permanente | STPS | Asignación de personal propio (P2); SUA | a | T1, T6 | Manual / alerta (P12) | F2, F5 |
| O12 | Personal en número aproximado al contrato y realizando su objeto, no actividades del cliente (LFT 13 y 14; disp. Décimo Tercero-B y C; Protocolo) ◐ | Asignar personal congruente con el contrato | Permanente; por periodo | STPS | Asignación por contrato y periodo; órdenes de servicio; entregables | a, c | T1, T6 | Automática (congruencia, P4) / alerta | F5 |
| O13 | Identificar al personal en las instalaciones del cliente (disp. Décimo Séptimo) ✔ | Credencial o gafete con imagen, nombre o código | Permanente | STPS | Registro de credenciales entregadas | a | T6 | Manual / alerta | F5 (Axia RH emite, P11) |
| O14 | ICSOE (LSS 15-A) ✔ | Informar contratos y personal, o informativa «Sin información» | Cuatrimestral: 17 de mayo, septiembre y enero (siguiente hábil si es inhábil) | IMSS | Acuse por periodo | a | T3 | Manual con bitácora (acuse cargado) / alerta | F4 |
| O15 | SISUB (Ley del INFONAVIT 29 Bis; reglas) ✔ | Informar contratos, personal, aportaciones y aviso | Cuatrimestral, mismas fechas | INFONAVIT | Acuse por periodo | a | T4 | Manual / alerta | F4 |
| O16 | Entregar al cliente la documentación del ISR (LISR 27 fr. V; CFF 81 fr. XLV) ✔ | CFDI de nómina del personal asignado, recibo del entero de retenciones, pago de cuotas IMSS, pago de aportaciones INFONAVIT | Por cada pago del cliente; sin plazo legal (**[R]** mismo plazo que O17) | SAT (y el cliente) | Paquete enviado con acuse (D3) | b | T5 | Automática (envío y acuse) / alerta | F4 |
| O17 | Entregar al cliente la documentación del IVA (LIVA 5o. fr. II; CFF 81 fr. XLV) ✔ | Declaración del IVA y acuse de pago del periodo | A más tardar el último día del mes siguiente al pago del cliente (P3) | SAT (y el cliente) | Paquete enviado con acuse | b | T5 | Automática (envío y acuse) / alerta | F4 |
| O18 | Inscribir al personal en el IMSS y pagar cuotas (LSS; Protocolo) ✔ | Altas y pagos | Mensual y bimestral, según la LSS | IMSS; STPS lo revisa | Altas, cédula del SUA y comprobante de pago | a | T6 | Manual / alerta | Axia RH; F4 toma la evidencia |
| O19 | Contratos individuales con nombre, vigencia, salario, puesto o actividad y firmas (LFT 24 y 25; Protocolo) ✔ | Generar y firmar | Al ingreso y en cada modificación | STPS | Contrato firmado | a | Inspección general | — | Axia RH |
| O20 | Recibos de nómina (CFDI) por cada periodo de pago (Protocolo pregunta cuántos recibos se reciben al mes) ✔ | Timbrar y entregar | Cada periodo de pago | STPS, SAT | CFDI de nómina | a, b | Inspección general | — | Axia RH; F4 toma el CFDI |
| O21 | Capacitación acorde con la actividad (LFT 132 y 153-A; Protocolo) ✔ | Capacitar y documentar | Según el plan de capacitación | STPS | Constancias relacionadas con la actividad | a | Inspección general | — | Axia CYA |
| O22 | CFDI de ingreso que ampare la operación real (CFF; reforma DOF 07/11/2025) ◐ | Facturar el servicio prestado conforme al contrato | Por cada operación | SAT | CFDI ligado a contrato, periodo y entregables | b, c | T7 | Manual / alerta si el CFDI no tiene contrato vigente | F4, F5 |
| O23 | Datos personales en las entregas (LFPDPPP 2025) ◐ | Entregar solo lo necesario, con aviso y conservación | Por envío | Autoridad de protección de datos | Bitácora del envío y contenido | a | ✘ | Automática (filtrado por asignación, P2) | F4 |
| O24 | Conservar la documentación (CFF 30; LSS 15; LFT 804) ◐ | Conservar contratos, acuses, paquetes y evidencia | Plazos por tipo de documento (✘ confirmar) | SAT, IMSS, STPS | Conservación de la plataforma | a, b | Variable | Automática | Plataforma |
| O25 | Permitir la vigilancia y exhibir documentos (LFT 1004-A; Protocolo) ✔ | Atender la visita, exhibir y, en constatación, enviar por vía electrónica lo que esté en otro domicilio | Por evento (ordinaria con citatorio de 24 horas; extraordinaria sin aviso) | STPS | Minuta o acta; expediente exportado | a | T2 | — / expediente F6 | F6 |

### VI.2 Lo que la contratante exigirá a la prestadora (lo que la prestadora entrega, D3)

| Entrega | Base | Carácter | Cuándo | Datos personales |
|---|---|---|---|---|
| Aviso de registro vigente con las actividades del contrato | LISR 27 fr. V y LIVA 5o. fr. II (el cliente verifica el registro); disp. Décimo Octavo | Legal | Al contratar | No |
| Aviso de la renovación | Disp. Décimo Octavo, segundo párrafo | Legal | Al renovar | No |
| Contrato con registro y folio vigentes | LFT 14; disp. Décimo Octavo | Legal | Al contratar | Firmantes |
| CFDI de nómina del personal que prestó el servicio; recibo del entero de retenciones; pago de cuotas IMSS; pago de aportaciones INFONAVIT | LISR 27 fr. V | Legal | Por pago | **Sí:** solo el personal asignado al contrato en el periodo |
| Declaración del IVA y acuse de pago | LIVA 5o. fr. II | Legal | A más tardar el último día del mes siguiente al pago | No |
| CFDI de ingreso | CFF | Legal | Por operación | No |
| Opiniones de cumplimiento | Práctica de mercado; administración de la responsabilidad solidaria del cliente | Contractual | Si el contrato lo pacta | No |
| Acuses del ICSOE y del SISUB, limitados al contrato del cliente | Ídem | Contractual | Si el contrato lo pacta | Sí: filtrar |
| Lista del personal asignado e identificación | NOM-017 para acceso; disp. Décimo Séptimo | Contractual o de seguridad | Al iniciar y al cambiar | Sí: mínimo indispensable |
| Entregables y órdenes de servicio | Materialidad del cliente | Contractual | Según el contrato | Según el contenido |

### VI.3 Qué revisa la STPS en cada acción de vigilancia (base de F6 y del autodiagnóstico)

| | Visita de constatación REPSE | Inspección en materia de subcontratación | Inspección de CGT, SH o CyA con enfoque transversal |
|---|---|---|---|
| A quién | A quien solicita la inscripción o está inscrito | A contratistas, beneficiarias y cualquier centro donde se pongan personas a disposición de otra | Cualquier centro inspeccionado; los indicadores de subcontratación se agregan «invariablemente» |
| Cómo inicia | Oficio de constatación | Orden de inspección; ordinaria con citatorio de 24 horas, extraordinaria sin aviso | Ídem |
| Documento que resulta | Minuta de constatación (se entrega sin anexos) | Acta de inspección | Acta de inspección |
| Lo que se revisa a la prestadora | Datos generales y folio de ingreso; actividades registradas o solicitadas; contratos de servicios (cliente, domicilios, número de personas, vigencia, objetos, firmas); últimos 3 acuses del ICSOE y 3 del SISUB (contratos vigentes y personas); cédula del SUA (mes y personas); personas por sexo; recibos de nómina por mes; si subcontrata personal; capacitación acorde con la actividad; contratos individuales (nombre, vigencia, salario, puesto o actividad, firmas) | Datos generales amplios (RFC, registro patronal, clase y prima de riesgo, acta y objeto social, actividad real y SCIAN, instalaciones, plantilla por tipo y sexo); proceso productivo; inscripción al IMSS; aviso de registro y su vigencia (QR o padrón); actividades registradas; contratos con registro y folio; personas por sexo; nómina; capacitación; contratos individuales; número aproximado del contrato; que el personal no realice actividades del objeto o de la actividad preponderante del cliente | Contratos (si es prestadora: cliente, domicilios, número, vigencia, objetos, firmas, registro y folio); que el personal realice el objeto del contrato; número aproximado; que no realice actividades del cliente; identificación del personal |
| Formas de acreditar | Anexo 1: acta, constancia de situación fiscal, aviso de registro o solicitud; contratos; acuses; cédulas del SUA; listas de nómina; recibos; constancias; contratos individuales. Si no se anexa algo, se asienta la razón bajo protesta | Anexo 2: acta, constancia, tarjeta patronal, altas, comprobantes de pago del SUA, CFDI de cuotas, contratos individuales, CFDI de nómina, aviso de registro | Anexo 4: contratos y manifestaciones bajo protesta, corroboradas con interrogatorios y recorridos |
| Entrevistas | Solo al personal que presta el servicio; si no está en el centro, por videollamada con identificación o al día hábil siguiente | Al personal puesto a disposición; muestra: 1 a 50 personas, 100 %; 51 a 100, 50 %; más de 100, 40 % | Las de CGT, SH o CyA; si se advierten incumplimientos de subcontratación, las más posibles |
| Qué sigue | Revisión por la DGIFT; si hay incumplimientos, procedimiento de cancelación (Décimo Quinto) y baja del padrón | Archivo o procedimiento administrativo sancionador (LFPA y RGITAS) y, en su caso, cancelación | Ídem |

**Cuestionario de entrevistas (Protocolo, sección III y anexo 5) y el riesgo que revela cada pregunta.** Nombre, puesto y actividades (actividad registrada y objeto del contrato); salario, forma y periodicidad de pago y cuántos recibos recibe (pagos fuera de nómina o esquemas mixtos); qué empresa le paga y si ha firmado con otras razones sociales (rotación entre empresas del grupo o simulación); cada cuánto firma contrato (contratos sucesivos); de quién recibe instrucciones (subordinación al cliente); capacitación en los últimos 12 meses, de quién y dónde (capacitación acorde y propia); utilidades en los últimos tres años (PTU); accidentes y si se envía al IMSS; equipo que usa (equipo de la prestadora o del cliente); en qué empresa y domicilio presta el servicio y si cubre la jornada completa ahí (congruencia con el contrato y con la asignación). **[R]** Estas preguntas son la base del autodiagnóstico (D6), reformuladas para la Empresa y sin datos personales.

**Lo que la prestadora debe tener listo para cualquier visita (expediente F6):** aviso de registro vigente y, si lo hay, el trámite de renovación o modificación en curso; contratos de servicios vigentes firmados; últimos tres acuses del ICSOE y del SISUB; última cédula del SUA y su pago; plantilla por sexo; recibos de nómina del último mes; constancias de capacitación del personal REPSE; contratos individuales; asignación del personal por contrato; registro de identificación del personal.

### VI.4 Escenarios

| # | Escenario | Qué pasa jurídicamente | Qué hace el sistema |
|---|---|---|---|
| E1 | Registro vencido a media prestación, sin renovación presentada | Cancelación por no renovar (Décimo Quinto g); prestar sin registro es subcontratación prohibida (T1); el cliente pierde deducción y acreditamiento (LISR 27 fr. V, LIVA 5o. fr. II) | Bloqueo D5 de contratos y oficios nuevos; alerta roja en todos los contratos vigentes; tarea de nueva inscripción y de aviso a clientes |
| E2 | Vence el registro con la renovación presentada en la ventana y sin resolver | La ley da afirmativa ficta solo tras requerimiento y tres días; no hay norma expresa sobre la vigencia mientras se resuelve (✘) | **[E]** Decisión pendiente (VII.3). Recomendación: no aplicar el bloqueo D5 si hay folio de ingreso presentado en la ventana, con alerta roja y tarea de requerimiento de afirmativa ficta al vencer el plazo de resolución |
| E3 | Actividad del contrato no registrada | Prestar servicios no registrados es causa de cancelación (Décimo Quinto) | Bloqueo D5; ruta a F1 para modificar el registro antes de contratar |
| E4 | Opinión de cumplimiento negativa de la prestadora | Riesgo de negativa de renovación y, con créditos firmes, de cancelación; el cliente puede retener pagos | Alerta; tarea de regularización; si la renovación está en ventana, alerta reforzada |
| E5 | Cuotas IMSS o aportaciones INFONAVIT impagas | Créditos; responsabilidad solidaria del cliente previo requerimiento; el paquete de LISR queda incompleto | Alerta; el paquete del periodo no se envía como completo y se registra qué falta |
| E6 | ICSOE o SISUB no presentado en plazo | Multa (T3, T4); dato que la STPS revisa (últimos tres acuses) | Alerta desde el inicio del mes de vencimiento; registro del acuse |
| E7 | Paquete del IVA no entregado al cliente en plazo | Infracción de la prestadora (T5); el cliente presenta complementaria y pierde acreditamiento | Alerta por cliente y pago; envío con acuse |
| E8 | Persona trabajadora que reclama al cliente | Responsabilidad solidaria del cliente (LFT 14); el cliente pedirá prueba de la relación y de los pagos | Expediente por persona y contrato exportable (F5, F6) |
| E9 | Personal que rota entre clientes o atiende varios contratos | Debe ser congruente con cada contrato y con lo informado | Asignación con fechas (P2); validación de congruencia (P4) |
| E10 | Notificación de inicio de cancelación | Cinco días hábiles para manifestar (Décimo Quinto) | Evento con vencimiento en días hábiles y expediente de respuesta (P7) |
| E11 | Visita de constatación o inspección sin aviso | Se exhiben documentos y se entrevista a una muestra | Expediente F6 exportable en el momento |
| E12 | Revisión del SAT a la prestadora o a su cliente | Materialidad del servicio y CFDI de operaciones reales | Expediente por contrato y periodo (F5), sin generar evidencia |

### VI.5 Datos que exige la matriz (propuestos al Cerebro; no se crean)

Los nombres son descriptivos y provisionales; el hilo de cada función fija los definitivos y el Cerebro pide su registro al Cerebro de Axia Plataforma, verificando que no repitan uno existente.

| Dato propuesto | Nivel | Tipo | Validación | Qué activa | Función |
|---|---|---|---|---|---|
| Fecha de otorgamiento del registro (o confirmación de que REPSE_VIGENCIA es la fecha de vencimiento) | Empresa (Axia RH) | Fecha | Obligatoria con REPSE_FOLIO | Ventana de renovación (O5) | F1 |
| Trámite ante la STPS: tipo (inscripción, renovación, modificación, cancelación), fecha de presentación, folio de ingreso, plazo de resolución, requerimiento de afirmativa ficta, resolución | Evento | Registro con estados | Folio de ingreso obligatorio al presentar | O5, O7, E2 | F1 |
| Notificación de la STPS (requerimiento o audiencia de cancelación) con vencimiento en días hábiles | Evento | Registro con vencimiento | Fecha de notificación obligatoria | O8, P7 | F1, F6 |
| Revisión de opinión de cumplimiento: autoridad, fecha, resultado, quién la hizo | Evento | Registro | Resultado obligatorio | O4, P5 | F1 |
| Verificación del objeto social y actividad del cliente por contrato | Evento (contrato) | Registro con fuente | Obligatoria para tener el contrato por vigente | O10 | F2 |
| Asignación persona-contrato-periodo (también con REPSE_LUGAR_TIPO = Empresa) | Evento | Registro con fechas | Persona REPSE_APLICA = Sí; contrato vigente | O12, O14, O15, O16, P2, P4 | F5 (con Axia RH) |
| Fecha de cobro de cada CFDI de ingreso al cliente | Evento | Fecha | Igual o posterior a la emisión | O17, P3 | F4 |
| Informe cuatrimestral ICSOE y SISUB: periodo, tipo (normal o sin información), contratos incluidos, fecha y acuse | Evento | Registro | Acuse obligatorio para marcarlo cumplido | O14, O15 | F4 |
| Credencial de identificación entregada por persona asignada | Evento | Registro | Persona asignada | O13 | F5 (Axia RH) |
| Tabla de consecuencias con vigencia | Configuración propia de Axia REPSE (administrada por AEXIS) | Tabla | Fecha de inicio de vigencia obligatoria | Textos de alerta | F4, F6 |
| Tabla de plazos de la autoridad con vigencia (resolución por tamaño, ventana de renovación, audiencia) | Configuración propia de Axia REPSE | Tabla | Ídem | O5, O7, O8 | F1 |

### VI.6 Tabla semilla de consecuencias (para la tabla con vigencia; no va en ningún texto)

| Clave | Conducta | Fuente | Consecuencia | Vigente desde | Estado |
|---|---|---|---|---|---|
| T1 | Subcontratación de personal en contravención a la ley o sin el registro | LFT 1004-C | Multa de 2,000 a 50,000 UMA (el texto alcanza también a quien se beneficia: confirmar literal) | 24/04/2021 | ◐ |
| T2 | No permitir la inspección | LFT 1004-A | Multa de 250 a 5,000 UMA y presunción de no tener la información | 24/04/2021 | ✔ |
| T3 | No presentar o presentar fuera de plazo el ICSOE | LSS 304-A fr. XXII y 304-B fr. V | Multa de 500 a 2,000 UMA | 24/04/2021 | ◐ |
| T4 | No presentar el SISUB | Ley del INFONAVIT y reglas | Por confirmar | — | ✘ |
| T5 | No entregar al cliente la información de LISR y LIVA | CFF 81 fr. XLV y 82 fr. XLI | Multa de $150,000 a $300,000 por obligación; monto actualizable (confirmar el vigente) | 01/08/2021 | ✔ (monto vigente ✘) |
| T6 | Causas de negativa o cancelación del registro | Disp. Décimo Cuarto y Décimo Quinto | Negativa o cancelación; baja del padrón | 25/05/2021 y modificaciones | ✔ |
| T7 | CFDI que no ampara una operación real; simulación | CFF (reforma DOF 07/11/2025) y art. 108 | Desconocimiento de efectos del CFDI; responsabilidad penal | 2026 | ◐ |
| T8 | Para el cliente: falta de documentación | LISR 27 fr. V; LIVA 5o. fr. II | No deducible; IVA no acreditable | 01/08/2021 | ✔ |
| T9 | CFDI que no ampara una operación real (emisor) | CFF 29-A fr. IX y 49 Bis (DOF 07/11/2025) | Suspensión de la emisión de CFDI desde la notificación; resolución en un máximo de veinticuatro días hábiles; publicación con efectos generales; vista penal (113 Bis). *Nota de Cerebro (18/12/2026), por el corte F5 (VI.8); sustituye a T7 en lo que se refiere al emisor; texto literal por transcribir (corte F5, VII.2)* | 01/01/2026 | ✔ |

---

## VII. Pendientes de validación

1. **Acuerdo de 09/06/2026:** confirmar en la versión del DOF y en la ficha del trámite STPS-086-002 del Portal Ciudadano Único las modalidades (renovación frente a actualización), el plazo para más de diez personas y si subsiste la ventana de renovación.
2. **Acuerdos modificatorios:** leer el texto oficial de Décimo Tercero-A, B y C (DOF 03/02/2023) y de Décimo Quinto y Décimo Quinto-A (DOF 21/02/2024), en particular las causas de cancelación añadidas y el plazo para modificar actividades.
3. **[E] Registro con renovación en trámite al vencer (E2):** decisión del usuario sobre el bloqueo de D5; criterio jurídico por confirmar con la STPS o con práctica documentada.
4. **Formato del número de registro y del folio de actividad:** confirmar con un aviso de registro real (bastaría una copia sin datos de la Empresa) o con el padrón público.
5. **RMF 2026:** identificar las reglas sobre servicios especializados (facilidades para la entrega de información al cliente o su cumplimiento por medio del ICSOE y del SISUB).
6. **SISUB:** sanción aplicable y si la reforma de 2025 a la Ley del INFONAVIT tocó el art. 29 Bis.
7. **LSS 15-A:** texto literal de sus fracciones (las fuentes secundarias difieren).
8. **ICSOE:** confirmar si se informan los contratos iniciados en el periodo o todos los vigentes, y cuándo procede la informativa «Sin información».
9. **LFPDPPP 2025:** artículo de la excepción al consentimiento por obligación legal; reglamento, si ya se publicó; ajuste al aviso de privacidad de Axia RH.
10. **Protocolo:** el anexo 6 (intercambio de información) no viene en el archivo cargado.
11. **Umbral de diez personas:** si se cuenta toda la plantilla o solo el personal que presta servicios especializados.
12. **Conservación:** plazos por documento (CFF 30, LSS 15, LFT 804) para la tabla de conservación de la plataforma.
13. **Reforma al CFF de 07/11/2025:** artículos exactos sobre CFDI de operaciones inexistentes o simuladas.
