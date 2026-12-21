# Corte - F2 Contratos

Fecha: 17/12/2026 · Hilo de F2 de Axia REPSE: «Contratos de servicios especializados» · Estado: **función decidida: el usuario aprobó F2-1 a F2-10 el 17/12/2026, F2-4 con cambio (provisionales hasta la revisión final, instrucciones, sección 12).** La sección VI contiene las reglas y los textos decididos: base de la especificación para programación y del modelo completo del contrato, que se redactan cuando el Cerebro integre este corte y el usuario los pida. Los nombres de datos son propuestas al Cerebro; no se crean variables.

*Nota de Cerebro (21/12/2026, C-5): el usuario eliminó el Anexo REPSE de la prestadora. De F2-1 queda: modelo de la Empresa, o contrato del cliente cargado con lista de revisión, sin anexo. Donde este corte menciona ese anexo, no se programa; lo que le falte al contrato del cliente queda «Con faltante de contenido mínimo» (`axia-repse/especificaciones/F2-contratos.md`, 5).*

**Decisiones del usuario (17/12/2026).** F2-1 dos vías: modelo de la Empresa o contrato del cliente con Anexo REPSE y lista de revisión · F2-2 «Vigente» = firmado por ambas partes, cliente verificado y dentro de sus fechas; sin Vigente no hay oficio de asignación; «Con faltante de contenido mínimo» sí permite oficios, con rojo y decisión del responsable · F2-3 verificación del objeto y la actividad preponderante del cliente con fuente, declaración y análisis del responsable en bitácora · **F2-4 con cambio del usuario: si un tercero ejecutaría el mismo servicio, no se bloquea el contrato; solo sale una alerta en el tablero general de compliance** · F2-5 aviso pactado de cancelación, negativa o baja de actividad en cinco días hábiles, con suspensión y terminación sin pena · F2-6 término obligatorio y prórroga solo por convenio, alerta 60 días antes · F2-7 número aproximado por lugar, margen de 20 % y Anexo B actualizado firmado · F2-8 entregas legales siempre y contractuales solo marcadas; correo con acuse como entrega; el cliente informa la fecha de pago · F2-9 una sola captura del cliente y del contrato en F2; encargo a Axia RH · F2-10 firma autógrafa por omisión o e.firma por enlace. Las recomendaciones R1 a R7 se integran a las reglas. Los plazos contractuales quedan fijos en el texto (VI.5).

**Riesgo de F2-4 explicado al usuario (17/12/2026; instrucciones, sección 11).** Que un tercero ejecute con su personal el mismo servicio es subcontratación de personal (LFT 12 y 13, interpretación ◐) y causa de cancelación del registro (Décimo Quinto); además, el contrato generado declara que la Empresa presta los servicios con personal propio (VI.5, cláusula 3), lo que deja de ser exacto. Alternativa lícita: que el cliente contrate directamente al tercero. El usuario mantiene la alerta sin bloqueo; no se vuelve a plantear salvo hecho nuevo.

**Convenciones de este corte** (las mismas de los cortes del hilo 1 y de F1).

- Carácter: **[H]** hallazgo jurídico · **[R]** recomendación · **[E]** decisión estratégica para el usuario.
- Verificación: **✔** fuente oficial (SIDOF o texto del decreto publicado por el IMSS) · **◐** solo en parte, en fuente secundaria o por interpretación · **✘** por verificar. Nada marcado ◐ o ✘ pasa a una regla sin cerrarse (VII).
- Niveles de materialidad: **(a)** ley laboral, de seguridad social o del registro · **(b)** requisito fiscal para deducir o acreditar · **(c)** evidencia de que el servicio existió y tiene razón de negocios.
- En el modelo, «la Empresa» es la prestadora y «el Cliente» es la beneficiaria (convenciones de `base-comun/`).

---

## 0. Lo que aplica del registro, del mapa, del hilo 1 y de F1

- **D1:** el contrato se diseña desde la posición de la prestadora; el modelo protege sus intereses dentro de lo que resiste una inspección.
- **D2:** el contrato de servicios es entidad de esta línea, varios por cliente, cada uno con sus actividades y vigencia; el catálogo de clientes REPSE de Axia RH lo lee. El encargo a Axia RH del 16/12/2026 (punto 3) anunció que, al fijar F2 los nombres, SERVICIO_CONTRATO_FECHA y CLIENTE_ACTIVIDAD_REPSE leerían el contrato; el punto 4 bloquea el oficio de asignación si el contrato con ese cliente no está vigente.
- **D3:** el cliente no entra a la plataforma; recibe por correo, con acuse en bitácora. **D4:** validación manual con bitácora. **D5:** no se genera contrato de servicios ni oficio de asignación con registro vencido o cancelado o con actividad no registrada; alerta en lo demás. **D7:** catálogo único de proveedores (F3). **D8:** con la renovación presentada en la ventana y sin resolver, no se bloquea.
- **F1:** REPSE_ESTADO, REPSE_AVISO_NUMERO y REPSE_AVISO_FECHA son calculadas de F1 (corte F1, VI.5); el contrato cita el Folio REPSE, el número y la fecha del aviso vigente y cada actividad tal como aparece en el aviso, con su folio solo si existe (corte F1, II.8). **F1-5:** aviso de la renovación a cada cliente con contrato vigente. **F1-6:** sin aviso automático de la cancelación; F2 define si el contrato obliga a avisar. **F1-7:** la pregunta de si la Empresa subcontrata a un tercero pasa a F2.
- **Hilo 1:** obligaciones O2, O9, O10, O11, O12, O13, O16, O17, O22 y O23; propuestas P9, P10 y P12; datos propuestos «verificación del objeto social y actividad del cliente por contrato» (VI.5).

---

## I. Diagnóstico ejecutivo

1. **[H] El contenido mínimo del contrato tiene tres capas, y solo la primera está en la ley.** La LFT (art. 14) exige contrato escrito con el objeto de los servicios y el número aproximado de personas trabajadoras; las disposiciones del registro (Décimo Octavo) exigen el registro y el folio vigente de la actividad; el Protocolo de Inspección revisa además cliente, domicilios donde se presta, número de personas, vigencia con inicio y término, todos los objetos y firma de ambas partes. Un contrato que cumple solo la primera capa es observado en cualquier visita (P9).
2. **[H] El contrato es la pieza que más usan las autoridades, no solo la STPS.** El ICSOE informa sus datos (objeto, inicio y fin) y el SISUB pide el contrato en PDF con monto, vigencia y número estimado de personas (◐); el cliente lo necesita para deducir y acreditar (LISR 27 fr. V; LIVA 5o. fr. II) y el SAT lo usa para probar que el CFDI ampara una operación real. Cada dato del contrato debe poder sostenerse frente a esos cuatro destinatarios.
3. **[H] La prueba de que el servicio no forma parte del objeto social ni de la actividad preponderante del cliente es carga práctica de la prestadora,** porque prestar un servicio así es causa de cancelación de su registro (Décimo Quinto, b) ✔. Ni la LFT ni las disposiciones definen «actividad económica preponderante» ✔ (no hay definición): el sistema no puede decidirlo solo; debe exigir la fuente, la declaración del cliente y el análisis del responsable (F2-3).
4. **[H] La Empresa no puede encargar a un tercero el mismo servicio que presta** (subcontratación en cadena): ese servicio forma parte de su propio objeto social y de las actividades que registró, de modo que, recibido de un tercero, no sería especializado respecto de ella (LFT 12 y 13) ◐ por interpretación, sin criterio oficial localizado. Sí puede contratar servicios distintos, como cualquier contratante. La pregunta de F1-7 distingue los dos casos (F2-4).
5. **[H] Ninguna norma obliga a la prestadora a avisar al cliente la cancelación de su registro** (corte F1, F1-6) ✔. Pero desde la cancelación prestar es subcontratación prohibida para ambas partes (LFT 1004-C) y el cliente pierde deducción y acreditamiento. **[R]** Pactar el aviso, con suspensión y terminación sin pena, protege más a la prestadora que callar (F2-5).
6. **[H] El número del aviso cambia con cada renovación o actualización** (corte F1, II.8), y el Décimo Octavo pide el registro y folio «vigente». Sin una regla, cada renovación dejaría todos los contratos con un aviso viejo. **[R]** Cláusula de sustitución automática del aviso, ejecutada con el envío de F1-5 (VI.5, cláusula 6).
7. **[H] Muchos clientes imponen su propio contrato.** Si el sistema solo sirve con el modelo de la Empresa, los contratos reales quedan fuera del control. **[E]** Dos vías: modelo de la Empresa o contrato del cliente con un «Anexo REPSE» que genera la plataforma y una lista de revisión del contenido mínimo (F2-1).
8. **[E] El estado «Vigente» del contrato decide los bloqueos de Axia RH.** El encargo del 16/12/2026 ya bloquea el oficio de asignación si el contrato no está vigente; falta definir qué es «vigente»: firmado por ambas partes, con verificación del cliente y dentro de sus fechas (F2-2).
9. **[H] El contrato es también la puerta de la materialidad (nivel c).** Es el único documento en que el cliente acepta, antes de que exista disputa, cómo se pedirán y acreditarán los servicios (órdenes de servicio, reportes, actas de entrega-recepción) y cómo recibirá la documentación de las leyes fiscales. Pactarlo ahí hace que F4 y F5 registren hechos y no fabriquen evidencia después.

---

## II. Análisis jurídico

### II.1 Fuentes revisadas en este hilo

| Fuente | Qué se confirmó | Estado |
|---|---|---|
| Decreto de reforma, DOF 23/04/2021 (texto publicado por el IMSS) | LFT 12 (prohibición de la subcontratación de personal), 13 (servicios u obras especializados que no formen parte del objeto social ni de la actividad económica preponderante de la beneficiaria; servicios complementarios o compartidos en grupo empresarial), 14 (contrato por escrito con objeto y número aproximado de personas; responsabilidad solidaria), 15 (registro) y 1004-C (multa de 2,000 a 50,000 UMA también para la beneficiaria que contrate en contravención de los arts. 12 a 15); CFF 15-D y 26 fr. XVI | ✔ en contenido |
| Disposiciones del registro, DOF 24/05/2021 (SIDOF, docFuente 5619148) | Décimo Octavo: en los contratos «deberá constar el registro y folio de la actividad u obra especializada vigente»; Décimo Séptimo: identificación plena del personal por imagen, nombre, gafete o código de identidad mientras esté en las instalaciones de la beneficiaria; el acuerdo **no define** objeto social ni actividad económica preponderante (solo los usa en la definición de «Beneficiaria») | ✔ |
| Corte del hilo 1 (II.3 a II.8; VI.1 a VI.3) y corte F1 (II.5, II.7, II.8) | Contenido que revisa el Protocolo; datos del ICSOE y del SISUB; documentación de LISR y LIVA; datos personales; causas de cancelación; identificadores del padrón | Según cada corte |
| Notas de prensa y despachos sobre subcontratación en cadena | No se localizó criterio oficial de la STPS sobre la prestadora que, a su vez, contrata a otra prestadora para el mismo servicio | ✘ (VII.4) |

### II.2 Contenido mínimo: tres capas

| Elemento | Fuente | Capa | Estado |
|---|---|---|---|
| Forma escrita | LFT 14 | Ley | ✔ |
| Objeto de los servicios u obras | LFT 14 | Ley | ✔ |
| Número aproximado de personas trabajadoras que participarán | LFT 14 | Ley | ✔ |
| Registro y folio de la actividad vigente | Disp. Décimo Octavo | Disposiciones | ✔ |
| Nombre o razón social del cliente | Protocolo (indicadores para contratistas; anexos 1, 2 y 4) | Inspección | ✔ |
| Domicilio o domicilios donde se presta | Protocolo | Inspección | ✔ |
| Vigencia con fecha de inicio y de término | Protocolo | Inspección | ✔ |
| Todos los objetos del contrato | Protocolo | Inspección | ✔ |
| Firma de ambas partes | Protocolo | Inspección | ✔ |
| Monto, número de contrato, tipo, registro patronal | Reglas del SISUB (el contrato se carga en PDF) | Informe | ◐ (VII.2) |
| Fecha de inicio y, si se conoce, de fin; objeto; servicio u obra contratado | ICSOE | Informe | ✔ |

**[H]** Ninguna norma exige cláusulas de responsabilidad, de entrega de documentos, de datos personales ni de materialidad. Son contractuales; se incluyen porque cumplen una función identificable (III y VI.4), no para aparentar cumplimiento.

### II.3 Objeto social y actividad preponderante del cliente (O10)

- **[H]** El servicio no debe formar parte del objeto social ni de la actividad económica preponderante de la beneficiaria (LFT 13) ✔. Para la prestadora, hacerlo es causa de cancelación (Décimo Quinto, b) ✔; para el cliente, multa (LFT 1004-C) y pérdida de efectos fiscales (CFF 15-D) ✔.
- **[H]** Ni la LFT ni las disposiciones definen «actividad económica preponderante» ✔. Hay al menos dos lecturas posibles: la actividad que el SAT registra con mayor porcentaje en la constancia de situación fiscal del cliente, o la que usa el IMSS para clasificar a la empresa; no se localizó criterio de la STPS ✘ (VII.5).
- **[H]** Los objetos sociales suelen ser amplios y terminan con fórmulas genéricas («y cualquier actividad relacionada»). Una comparación automática de textos daría falsos positivos y bloquearía contratos lícitos.
- **[R]** Tres piezas, por contrato: (1) **fuente**: constancia de situación fiscal del cliente (actividades con porcentaje) y su objeto social (acta o la cláusula que el cliente proporcione), con fecha; (2) **declaración del cliente** en el contrato, con obligación de avisar cambios; (3) **análisis del responsable** de la Empresa, registrado en bitácora: «no forma parte» o, si hay coincidencia, por qué no forma parte. El sistema no decide: registra quién concluyó qué y con qué fuente (F2-3).
- **[H] Grupo empresarial.** Los servicios complementarios o compartidos dentro del grupo son especializados con la misma condición (LFT 13, segundo párrafo) ✔. No requieren regla propia: pasan por la misma verificación.
- **[H] Cliente persona física.** No tiene objeto social; la fuente es su constancia de situación fiscal (criterio análogo al Octavo, numeral 3, para la prestadora) ◐.

### II.4 Subcontratación en cadena (F1-7; P12)

- **[H]** La Empresa es beneficiaria cuando contrata a un tercero. Si el tercero ejecuta, con su personal, el mismo servicio que la Empresa presta al Cliente, ese servicio forma parte del objeto social de la Empresa y de sus actividades registradas, y no es especializado respecto de ella: es subcontratación de personal (LFT 12 y 13) ◐ por interpretación. El Protocolo pregunta en la visita de constatación si la prestadora subcontrata personal ✔, y esa conducta es causa de cancelación (Décimo Quinto, e y j) ◐.
- **[H]** Si el tercero presta un servicio distinto que no forma parte del objeto ni de la actividad preponderante de la Empresa (por ejemplo, uno de apoyo que la Empresa no registró ni ofrece), la Empresa es contratante lícita de ese tercero, siempre que el tercero tenga registro vigente para esa actividad; esa verificación es de F3 (D7), en segunda etapa.
- **[H]** Comprar bienes, rentar equipo sin operador o contratar un servicio que no implica personal en la ejecución no es subcontratación. La pregunta debe redactarse sobre **personas que no son de la Empresa**, no sobre «proveedores», para no producir falsos positivos.
- **[R]** Pregunta de control por contrato, con tres respuestas y consecuencias distintas (F2-4).

### II.5 Aviso de la cancelación al cliente (F1-6)

- **[H]** No hay obligación legal de avisar la cancelación ni la negativa de la renovación ✔ (solo la renovación, Décimo Octavo, segundo párrafo). El registro es público y el cliente puede consultarlo (Décimo Noveno) ✔.
- **[H]** Desde la notificación de la cancelación o de la negativa, seguir prestando es prestar sin registro: multa para ambas partes (LFT 1004-C) y pérdida de efectos fiscales para el cliente (LISR 27 fr. V; LIVA 5o. fr. II) ✔. El cliente que lo descubre después tiene un reclamo por los efectos fiscales perdidos contra la prestadora que siguió facturando sin decirlo ◐ (responsabilidad contractual por falta de buena fe; el alcance depende del contrato y del caso).
- **[R]** Pactar el aviso en un plazo corto, con **suspensión automática** de los servicios afectados desde la notificación y **terminación sin pena** si no se obtiene un nuevo registro en un plazo razonable, convierte una omisión de riesgo indeterminado en un procedimiento cerrado y favorable a la prestadora: cobra lo prestado hasta la notificación, no paga penas y evita el reclamo por ocultamiento. El aviso del **inicio** del procedimiento de cancelación no se pacta: no es definitivo y anticiparlo daña la relación sin beneficio jurídico.
- **[R]** Con F1-6, la plataforma no envía nada sola: la tarea de F1 dice qué contratos obligan a avisar y en qué plazo, y prepara el correo para que el responsable lo confirme.

### II.6 Identificadores en el contrato y cambio de aviso

- **[H]** El Décimo Octavo pide el registro y folio de la actividad vigente ✔; el padrón muestra Folio REPSE, número y fecha del aviso, vigencia y actividades sin folio propio (corte F1, II.8) ✔.
- **[R]** El contrato cita lo que se puede acreditar con el padrón: Folio REPSE, número y fecha del aviso vigente y cada actividad tal como aparece en el aviso, con su folio solo si existe (corte F1).
- **[H]** El número del aviso cambia con la renovación y con la actualización (corte F1, II.8) ◐. **[R]** Cláusula de sustitución: el aviso que la STPS emita sustituye al citado desde que la Empresa lo entrega al Cliente; el envío de F1-5 (renovación) y el de una actualización que toque actividades del contrato son esa entrega, con acuse (D3). Sin convenio por cada renovación.
- **[H]** Durante D8 (vencido con renovación en trámite) el contrato que se genere no puede declarar un registro «vigente» sin matiz: sería una declaración falsa. **[R]** Texto condicional que declara la renovación presentada, su fecha y su folio de ingreso (VI.5, cláusula 1).

### II.7 Firma, forma escrita y vigencia

- **[H]** La ley exige forma escrita y el Protocolo revisa la firma de ambas partes ✔. La firma electrónica es válida entre las partes en materia mercantil (Código de Comercio, firma electrónica) ◐ sin revisar en este hilo; la plataforma ya prevé al **firmante externo** sin usuario, que firma por enlace con e.firma (la plataforma valida el certificado y el RFC) o de forma autógrafa (especificación de firma electrónica de Axia Plataforma, sección 11, y decisión 40) ✔ en el repositorio.
- **[H]** El Protocolo revisa vigencia con **término** ✔. Un contrato por tiempo indefinido o con prórroga automática sin fecha visible da al inspector un contrato sin término o con un término vencido en el papel.
- **[R]** Término obligatorio; prórroga solo por convenio escrito que la plataforma genera (una hoja), con alerta previa (F2-6).

### II.8 Entregas documentales y datos personales (O16, O17, O23; P10)

- **[H]** Legales: aviso de registro y su renovación; CFDI de nómina del personal que prestó el servicio, recibo del entero de retenciones, pago de cuotas IMSS y aportaciones INFONAVIT (LISR 27 fr. V, sin plazo legal); declaración del IVA y acuse de pago a más tardar el último día del mes siguiente al pago del cliente (LIVA 5o. fr. II) ✔. Contractuales: opiniones de cumplimiento, acuses del ICSOE y del SISUB limitados al contrato, lista del personal asignado (hilo 1, VI.2).
- **[H]** El plazo del IVA corre desde que el cliente paga, dato que la prestadora no siempre conoce (P3) ✔.
- **[R]** El contrato es el lugar para tres reglas que la ley no da: (1) qué entregas contractuales aplican, marcadas una por una (las no marcadas no se entregan); (2) que el envío por correo al contacto designado, con acuse, es entrega válida (hace probatorio el acuse de D3); (3) que el cliente informa la fecha de cada pago o envía el comprobante (alimenta P3 en F4).
- **[H]** El paquete de LISR transfiere datos personales de personas trabajadoras de la Empresa (RFC, CURP, salario). La ley obliga a entregarlos, lo que da base a la transferencia; el artículo de la LFPDPPP 2025 que lo exime de consentimiento no se ha confirmado ✘ (hilo 1, VII.9). **[R]** Cláusula de finalidad, confidencialidad, conservación y no transferencia por el cliente; el aviso de privacidad de Axia RH debe prever esta transferencia (ya pendiente en F4).

### II.9 Contrato impuesto por el cliente

- **[H]** El contenido mínimo (II.2) es exigible con independencia de quién redacte el contrato: si el contrato del cliente omite el número aproximado, el registro o los domicilios, la observada en la inspección es la prestadora ✔ (el Protocolo revisa el contrato que la prestadora exhibe).
- **[R]** Para el contrato del cliente: carga del ejemplar, lista de revisión del contenido mínimo con resultado por renglón y quién la hizo (D4), y un **Anexo REPSE** que la plataforma genera con los datos del contrato para cubrir lo que falte (F2-1). Si el cliente no firma el anexo y falta un elemento de la capa de ley o de disposiciones, el contrato queda con alerta roja permanente y el faltante a la vista.

---

## III. Depuración

| Lo que no aporta | Por qué | Consecuencia de quitarlo |
|---|---|---|
| Transcribir en el contrato todas las actividades registradas de la Empresa | El Décimo Octavo pide la actividad del servicio contratado; listar todas diluye el objeto y sugiere un servicio genérico | El contrato lista solo las actividades del servicio; las demás siguen en la declaración del contrato individual de Axia RH |
| Capturar en F2 la razón social, el RFC o las instalaciones del cliente que ya están en el catálogo de clientes REPSE | Doble captura (D2) | F2 lee el catálogo; los datos nuevos del cliente se agregan al mismo catálogo (F2-9) |
| Un convenio por cada renovación o actualización del registro | La cláusula de sustitución y el envío de F1-5 cubren el cambio de aviso (II.6) | Ninguna; la prueba es el acuse del envío |
| Avisar al cliente el inicio de un procedimiento de cancelación | No es definitivo y no protege a ninguna parte (II.5) | Se avisa solo la resolución |
| Pedir al cliente su acta constitutiva completa | Basta el objeto social y la constancia de situación fiscal (II.3) | Menos datos de terceros sin perder la prueba |
| Pedir la opinión de cumplimiento del cliente | No sirve para ninguna obligación de la prestadora | Ninguna |
| Cláusula de seguridad para contratistas de Axia Compliance (NOM-017) en el modelo de F2 | Esa cláusula la impone la Empresa **contratante** a sus contratistas; en F2 la Empresa es la contratista. Lo que corresponde es aceptar las reglas de seguridad que el cliente entregue por escrito | Se corrige la remisión del corte del hilo 1 (V, fila de Axia Compliance): esa cláusula aplica en F3, no en F2 (V) |
| Lista de verificación «genérica» de documentos del proveedor en el contrato | Es posición de contratante (F3) | Ninguna en esta etapa |

---

## IV. Matriz de propuestas y escenarios

### IV.1 Decisiones del usuario (aprobadas el 17/12/2026; F2-4 con cambio)

| # | Problema | Riesgo | Cambio propuesto | Carácter | Recomendación |
|---|---|---|---|---|---|
| **F2-1** [E] | Muchos clientes imponen su contrato | Contratos reales fuera del control; contenido mínimo incompleto observado en la visita | **Dos vías:** (a) modelo de la Empresa generado por la plataforma; (b) contrato del cliente cargado, con lista de revisión del contenido mínimo (D4) y **Anexo REPSE** generado por la plataforma para cubrir lo que falte. Contratos anteriores a la contratación de la línea entran por la vía (b) | Obligatorio | Sí, las dos vías |
| **F2-2** [E] | «Vigente» no está definido y decide el bloqueo del oficio de asignación | Asignar personal con un contrato sin firma o vencido: la inspección observa contrato sin firma o sin vigencia | **Vigente** = ejemplar firmado por ambas partes, verificación del cliente registrada (F2-3), fecha de inicio llegada y término no vencido. Sin «Vigente», Axia RH no genera oficio de asignación; con lugar Empresa, la asignación sin oficio (P2) queda con alerta roja | Obligatorio | Sí |
| **F2-3** [E] | El sistema no puede decidir si el servicio forma parte del objeto o de la actividad preponderante del cliente | Causa de cancelación del registro (Décimo Quinto, b) | Verificación por contrato: constancia de situación fiscal y objeto social del cliente con fecha, declaración del cliente en el contrato y análisis del responsable en bitácora. Si el responsable concluye que forma parte, el contrato no puede pasar a Vigente. Se repite en cada prórroga y cuando el cliente avise un cambio | Obligatorio | Sí |
| **F2-4** [E] | Subcontratación en cadena (F1-7) | Subcontratación de personal; causa de cancelación | Pregunta por contrato: «¿Intervendrán en la ejecución personas que no son trabajadoras de la Empresa?» No · Sí, para un servicio distinto (el tercero entra al catálogo de proveedores, D7; su verificación es de F3) · Sí, para el mismo servicio: se propuso que **no se generara el contrato** | Obligatorio | **Decidido con cambio:** con «mismo servicio» no hay bloqueo; alerta roja en el tablero general de compliance, que permanece mientras la respuesta no cambie |
| **F2-5** [E] | F1-6 dejó a F2 si el contrato obliga a avisar la cancelación | Reclamo del cliente por efectos fiscales perdidos; multa a ambos si se sigue prestando | El modelo y el Anexo REPSE obligan a avisar la **cancelación, la negativa de la renovación o la baja de una actividad del contrato** en cinco días hábiles desde la notificación, con suspensión de los servicios afectados desde esa fecha y terminación sin pena. No se avisa el inicio del procedimiento. La plataforma prepara el correo; el responsable lo confirma (F1-6) | Estratégico | Sí |
| **F2-6** [E] | Contratos sin término o con prórroga automática | Inspección con contrato sin término o vencido en el papel | Término obligatorio; prórroga solo por convenio que genera la plataforma; alerta 60 días naturales antes del término (plazo interno en REPSE_TABLA_PLAZOS) | Recomendable | Sí |
| **F2-7** [E] | El número aproximado se desactualiza | Incongruencia contrato-ICSOE-SISUB-SUA que dispara visitas (P4) | Número total y por lugar de prestación (Anexo B). Cuando las personas asignadas (P2, F5) se apartan más de un margen que fija la Empresa (20 % por omisión), alerta y Anexo B actualizado, firmado por ambas partes | Recomendable | Sí, margen 20 % |
| **F2-8** [E] | Entregas al cliente mezcladas y plazo del IVA sin fecha de pago (P3, P10) | Datos personales sin base; entrega tardía (CFF 81 fr. XLV) | El contrato lista las entregas legales (siempre) y las contractuales (solo las marcadas); pacta el correo con acuse como entrega válida y que el cliente informe la fecha de cada pago. F4 arma el paquete con esa lista | Obligatorio | Sí |
| **F2-9** [E] | Cliente y contrato capturados en dos lugares (F2 y catálogo de Axia RH) | Datos distintos entre contrato, oficio de asignación y declaración | **Una sola captura** con Axia REPSE contratada (criterio de F1-1): el cliente se captura en F2 dentro del catálogo de clientes REPSE (variables CLIENTE_ de Axia RH, más las nuevas que se le piden); SERVICIO_CONTRATO_FECHA, CLIENTE_ACTIVIDAD_REPSE y CLIENTE_DECLARACION_FECHA pasan a leerse del contrato elegido en el oficio. Sin Axia REPSE, RH captura como hoy. Encargo a Axia RH | Obligatorio | Sí |
| **F2-10** [E] | Cómo firma el cliente, que no entra a la plataforma (D3) | Contrato sin firma de ambas partes | Dos formas: autógrafa (la Empresa carga el ejemplar firmado) o e.firma por enlace como firmante externo, sin usuario (decisión 40 de Axia Plataforma). El enlace de firma no es acceso a la plataforma: no contradice D3 | Recomendable | Sí, ambas; autógrafa por omisión |

### IV.2 Recomendaciones que no requieren decisión

| # | Recomendación | Por qué |
|---|---|---|
| R1 | Sustitución automática del aviso de registro por cláusula; el envío de F1-5 y el de una actualización hacen de entrega (II.6) | Evita contratos con aviso viejo sin convenios |
| R2 | Declaración condicional en estado D8: renovación presentada, fecha y folio de ingreso (II.6) | Evita una declaración falsa |
| R3 | Dirección exclusiva de la Empresa sobre su personal, comunicación por coordinador designado, identificación por gafete o credencial (Décimo Séptimo) | El Protocolo pregunta de quién recibe instrucciones el personal y revisa su identificación |
| R4 | Mecanismo de evidencia del servicio pactado en el contrato (órdenes de servicio, reportes, actas de entrega-recepción); F5 fija cuál es obligatorio por monto y riesgo | Materialidad (c) aceptada por el cliente antes de la disputa |
| R5 | Cláusula de no contratación del personal asignado por el cliente, durante el contrato y un plazo posterior, que obliga solo al cliente | Protección comercial de la prestadora; no limita la libertad de trabajo de las personas |
| R6 | Al terminar o suspenderse un contrato, tarea a Axia RH de reasignar al personal (su regla: «fin del contrato con el cliente, alerta para reasignar, nunca baja») | Coherencia con el módulo 5 de Axia RH |
| R7 | Reglas de seguridad del cliente como Anexo D, entregadas por escrito; la Empresa proporciona el equipo de protección de su personal salvo pacto distinto | Responsabilidad de la Empresa por su propio personal (Axia NOMs); conecta con CLIENTE_LINEAMIENTOS_ENTREGA del Anexo 3 de Axia RH |

### IV.3 Escenarios

| # | Escenario | Qué pasa jurídicamente | Qué hace el sistema |
|---|---|---|---|
| E1 | El cliente exige firmar su propio contrato | El contenido mínimo sigue siendo exigible a la prestadora | Vía (b) de F2-1: lista de revisión y Anexo REPSE con lo que falte |
| E2 | El cliente no firma el Anexo REPSE y su contrato no trae el número aproximado | Incumplimiento de LFT 14 visible en la inspección | El contrato puede pasar a Vigente solo si están las capas de ley y disposiciones; si falta una, queda «Con faltante de contenido mínimo», rojo permanente, y el responsable decide (bitácora) |
| E3 | El servicio empieza antes de que el cliente firme | Prestación sin contrato escrito firmado | Sin «Vigente», no hay oficio de asignación (F2-2); alerta roja desde la fecha de inicio |
| E4 | El registro vence a media vigencia del contrato, sin renovación | Prestar sin registro (T1); el cliente pierde deducción | Contrato en «Suspendido por registro»; bloqueo D5 de contratos y oficios nuevos; tarea F2-5 si el registro se canceló |
| E5 | Vence con la renovación en trámite (D8) | D8 | El contrato sigue Vigente con alerta roja; los contratos nuevos llevan la declaración condicional (R2); la cláusula de registro dice que la renovación en trámite no suspende el servicio |
| E6 | La STPS niega la renovación o cancela el registro | Sin registro desde la notificación | «Suspendido por registro» desde la fecha capturada en F1; tarea con la lista de contratos que obligan a avisar en cinco días hábiles (F2-5); correo preparado, confirmación del responsable |
| E7 | Una actualización elimina una actividad del contrato | Prestar una actividad no registrada (Décimo Quinto, a) | Suspensión de los servicios de esa actividad; aviso F2-5; si el contrato no tiene otra actividad, «Suspendido por registro» |
| E8 | El contrato necesita una actividad no registrada | D5 | No se genera; ruta a F1 para actualizar el registro (corte F1, E7) |
| E9 | El cliente modifica su objeto social o cambia su actividad preponderante | Puede volver ilícito el servicio | El aviso del cliente (cláusula 2) abre una nueva verificación F2-3; si el responsable concluye que forma parte, suspensión y terminación |
| E10 | La Empresa quiere apoyarse en otra prestadora para el mismo servicio por un pico de demanda | Subcontratación en cadena (II.4) | Alerta roja en el tablero general de compliance (F2-4, sin bloqueo); la alerta propone la salida lícita: que el cliente contrate directamente a la otra prestadora, o que la Empresa contrate personal propio |
| E11 | El personal asignado excede el número aproximado | Incongruencia con ICSOE, SISUB y SUA (P4) | Alerta al superar el margen; Anexo B actualizado firmado (F2-7) |
| E12 | Inspección o revisión del SAT pide el contrato | Se revisan las tres capas y la operación real | Expediente del contrato con versiones, convenios, Anexo B vigente, acuses de entregas y verificación del cliente, exportable (F6) |
| E13 | Persona trabajadora reclama al cliente | Responsabilidad solidaria del cliente (LFT 14) | Cláusula de responsabilidad laboral de la Empresa; expediente por persona y contrato (F5) |
| E14 | El contrato llega a su término sin prórroga y el personal sigue en el cliente | Servicio sin contrato vigente | Alerta 60 días antes (F2-6); al vencer, «Vencido», bloqueo de oficios nuevos y tarea de reasignar (R6) |

---

## V. Integración con las líneas

| Línea o función | Qué decide F2 | Qué toma o pide | Ajuste propuesto |
|---|---|---|---|
| **Axia RH** | El contrato y su estado | Catálogo de clientes REPSE (CLIENTE_RAZON_SOCIAL, CLIENTE_RFC, CLIENTE_INSTALACION_*), REPSE_ACTIVIDADES, catálogo de centros, PERSONA_CENTRO_HISTORIAL | **Encargo (F2-9 y F2-2):** (1) única captura del cliente en F2 con Axia REPSE contratada; (2) nuevas variables del catálogo (VI.6); (3) el oficio de asignación y el de reasignación eligen un **contrato** del cliente, no solo al cliente: SERVICIO_CONTRATO_FECHA se calcula del número y la fecha del contrato, CLIENTE_ACTIVIDAD_REPSE se elige entre las actividades del contrato y CLIENTE_DECLARACION_FECHA se calcula de la fecha del contrato, que contiene la declaración del cliente; (4) el bloqueo del oficio lee REPSE_CONTRATO_ESTADO = Vigente; (5) al terminar o suspenderse un contrato, alerta para reasignar (R6). **Observación:** con CAUSA_OBRA = «vigencia del contrato de servicios», REPSE_CONTRATO_FIN puede alimentar la descripción de la obra; decide Axia RH |
| **Axia Plataforma** | Nada | Firmante externo (F2-10), generación de documentos sin marca, envío con acuse (D3), calendario (término y alerta de prórroga), bitácora, conservación de versiones | Nombres para el diccionario (VI.6); plazos nuevos en REPSE_TABLA_PLAZOS |
| **Axia NOMs** | Nada | LUGAR_TIPO «Instalación de cliente» | Informativo: el Anexo B usa las mismas instalaciones del catálogo |
| **Axia Compliance** | Nada | — | **Corrección, no contradicción:** el corte del hilo 1 (V) decía que «el anexo de F2 remite» a la cláusula de contratistas (NOM-017) de Axia Compliance. Esa cláusula la impone una contratante; en F2 la Empresa es contratista y acepta las reglas del cliente (R7). La cláusula de Compliance se usa en F3. El Cerebro decide si lo anota |
| **Axia CYA** | Nada | — | Sin ajuste |
| **F1** | — | REPSE_ESTADO, REPSE_AVISO_NUMERO, REPSE_AVISO_FECHA, REPSE_ACTIVIDADES, trámite de renovación (fecha y folio de ingreso) | F1-5 y F2-5 leen la lista de contratos vigentes de F2; un contrato con actividad no registrada abre una actualización en F1 (E8) |
| **F3** | La respuesta «servicio distinto» de F2-4 | — | El tercero entra al catálogo único de proveedores (D7) con razón social y RFC; su verificación espera a F3 *Nota de Cerebro (20/12/2026, F3): F3 decidida: el tercero de «servicio distinto» se da de alta en el catálogo único y su contrato se crea en posición Contratante (corte F3, V).* |
| **F4** | Lista de entregas por contrato (F2-8) | — | El paquete por cliente y periodo sale de esa lista; la fecha de pago informada por el cliente alimenta P3; ICSOE y SISUB leen objeto, inicio, fin, monto, número aproximado y el PDF del contrato |
| **F5** | Mecanismo de evidencia (R4) y número aproximado (F2-7) | Asignación persona-contrato-periodo (P2) | Congruencia entre asignación y Anexo B (P4); nivel de evidencia por monto y riesgo |
| **F6** | — | — | Expediente del contrato exportable (E12) |

**Contradicciones con otras líneas:** ninguna nueva.

---

## VI. Reglas decididas (base de la especificación)

### VI.1 El contrato como entidad

Por contrato: cliente (del catálogo); número y fecha; vía (modelo de la Empresa · contrato del cliente con Anexo REPSE · contrato del cliente sin anexo); actividades del aviso vigente que ampara, cada una con la descripción del servicio pactado; lugares de prestación (instalaciones del cliente del catálogo y, si aplica, centros de la Empresa) con el número aproximado de personas por lugar y total; fecha de inicio y de término; monto o forma de determinarlo; respuesta de la pregunta de terceros (F2-4); verificación del cliente (F2-3); entregas pactadas (F2-8); mecanismo de evidencia (R4); cláusula de no contratación (Sí/No); ejemplares firmados por versión; convenios (prórroga, modificación, Anexo B actualizado, terminación).

### VI.2 Estados

| Estado | Cuándo | Efecto |
|---|---|---|
| En preparación | Capturado, sin generar o sin cargar | Ninguno |
| En firma | Generado (vía a) o cargado (vía b) sin las firmas de ambas partes | Sin oficio de asignación; rojo si llega la fecha de inicio |
| Firmado, por iniciar | Firmado y verificado, antes de la fecha de inicio | Puede generarse el oficio con fecha de inicio igual o posterior |
| **Vigente** | Firmado por ambas partes, verificación F2-3 con resultado «no forma parte», inicio llegado, término no vencido, contenido mínimo completo | Oficio de asignación permitido (con D5 y D8) |
| Con faltante de contenido mínimo | Vía (b) sin anexo y sin un elemento de la capa de ley o de disposiciones | Como Vigente, con rojo permanente y decisión del responsable en bitácora (E2) |
| Suspendido por registro | Registro cancelado o negado, o actividad del contrato eliminada | Sin oficios nuevos; tarea F2-5 |
| Vencido | Término sin prórroga | Sin oficios nuevos; tarea de reasignar (R6) |
| Terminado | Terminación anticipada documentada | Ídem |

**Decidido con F2-2:** «Con faltante de contenido mínimo» permite oficios de asignación, con el rojo y la decisión del responsable, porque el faltante es del documento y no del registro.

### VI.3 Validaciones, bloqueos y alertas

- **Bloqueos de generación del contrato** (vía a) y del Anexo REPSE (vía b): REPSE_ESTADO Vencido o Cancelado (D5; no aplica con «Vencido con renovación en trámite», D8); actividad del contrato fuera de las actividades del aviso vigente (D5). La respuesta «Sí, para el mismo servicio» en F2-4 **no bloquea** (decisión del usuario): genera la alerta roja del tablero general de compliance.
- **Requisitos para Vigente:** ejemplar firmado por ambas partes (autógrafa cargada o e.firma por enlace, F2-10); verificación F2-3 registrada (fuente con fecha, declaración, análisis, quién); término capturado.
- **Alertas:** tercero que ejecuta el mismo servicio (rojo, en el tablero general de compliance, mientras REPSE_CONTRATO_TERCERO = «Sí, mismo servicio»); fecha de inicio sin firmas (rojo); 60 días antes del término (amarillo) y 30 días (rojo); asignación fuera del margen del Anexo B (amarillo; rojo si dura más de un mes); verificación del cliente con más de un año sin repetirse (amarillo); aviso F2-5 pendiente con cuenta regresiva en días hábiles (rojo).
- **Lista de revisión de la vía (b)** (manual, D4; resultado por renglón): objeto · número aproximado de personas · registro y folio (Folio REPSE, número y fecha del aviso, actividad) · cliente · domicilios · vigencia con inicio y término · todos los objetos · firma de ambas partes · declaración del cliente sobre su objeto y actividad preponderante · entregas documentales · datos personales · aviso de cancelación. Los primeros ocho son de ley, disposiciones o inspección; si faltan, el Anexo REPSE los cubre.

### VI.4 Estructura del modelo y del Anexo REPSE

*Nota de Cerebro (21/12/2026, C-4): la estructura de VI.4 y la redacción de VI.5 quedan sustituidas por el contrato base del usuario (CS-1) y por el Anexo REPSE armado con sus cláusulas (`axia-repse/especificaciones/F2-contratos.md`, 10). El contenido decidido se conserva en otras cláusulas; la tabla de 10.3 da la correspondencia. El Anexo A es ahora el aviso de registro y los servicios pasan al Anexo B.*

El modelo es genérico (sin giros), en Arial, sin marca AEXIS ni AXIA. El Anexo REPSE contiene las cláusulas marcadas «A» y se firma como anexo del contrato del cliente, con prelación en las materias que regula.

| # | Cláusula o anexo | Contenido | Fuente o función | Nivel | Anexo REPSE |
|---|---|---|---|---|---|
| 1 | Declaraciones de la Empresa | Constitución, representante, objeto social, registro (VI.5, 1), al corriente fiscal y de seguridad social | Disp. Décimo Octavo; LFT 15 | a | A |
| 2 | Declaraciones del Cliente | Constitución, representante, objeto social y actividad preponderante, servicio fuera de ellos, aviso de cambios (VI.5, 2) | LFT 13; O10 | a | A |
| 3 | Objeto | Servicios del Anexo A, cada uno con su actividad registrada (VI.5, 3) | LFT 14; Décimo Octavo | a | A |
| 4 | Personal | Número aproximado; personal propio; dirección exclusiva; coordinador; identificación (VI.5, 4) | LFT 12 a 14; Décimo Séptimo; Protocolo | a | A |
| 5 | Lugar de prestación | Domicilios del Anexo B | Protocolo | a | A |
| 6 | Registro | Vigencia, sustitución del aviso, renovación en trámite, aviso de cancelación, suspensión y terminación (VI.5, 6) | Disp. Décimo Octavo; F1-5; F2-5 | a | A |
| 7 | Vigencia y prórroga | Inicio, término, prórroga por convenio | Protocolo; F2-6 | a | A |
| 8 | Contraprestación, facturación y pago | Monto o forma de cálculo, CFDI por periodo ligado a la evidencia, aviso de la fecha de pago | SISUB (monto) ◐; P3; O22 | b | Solo el aviso de fecha de pago |
| 9 | Evidencia del servicio | Órdenes de servicio, reportes, actas de entrega-recepción; plazo de confirmación del cliente | R4; F5 | c | A |
| 10 | Documentación periódica | Entregas legales y contractuales marcadas; correo con acuse (VI.5, 7) | LISR 27 fr. V; LIVA 5o. fr. II; F2-8 | b | A |
| 11 | Datos personales | Finalidad, confidencialidad, conservación, no transferencia (VI.5, 8) | LFPDPPP 2025 ✘ | a | A |
| 12 | Seguridad y salud | Reglas del cliente por escrito (Anexo D); equipo de protección de la Empresa; acceso para investigar accidentes del personal de la Empresa en las instalaciones del Cliente e información del Cliente (VI.5, 12; nota de Cerebro del 19/12/2026) | R7; NOM-019 (encargo de Axia NOMs del 19/12/2026) | a | A |
| 13 | Responsabilidad laboral | La Empresa es la única patrona; responde por su personal; sin perjuicio de LFT 14 | LFT 14 | a | — |
| 14 | No contratación del personal | Opcional | R5 | — | — |
| 15 | Confidencialidad | Información del cliente y de la Empresa | Comercial | — | — |
| 16 | Terminación | Por término, por suspensión de registro no subsanada, por cambio del objeto del cliente (E9), por incumplimiento | F2-5; II.3 | a | A (solo las causas REPSE) |
| 17 | Comunicaciones | Contactos y correo de entregas | D3 | — | A |
| 18 | Firma | Autógrafa o electrónica | F2-10 | a | A |
| Anexo A | Servicios y actividades | Actividad del aviso (descripción y folio si existe), descripción del servicio pactado | Décimo Octavo | a | A |
| Anexo B | Lugares y personal estimado | Domicilio, número aproximado por lugar, total | LFT 14; Protocolo | a | A |
| Anexo C | Entregas documentales | Calendario y lista marcada | F2-8 | b | A |
| Anexo D | Reglas de seguridad del cliente | Las entrega el cliente | R7 | a | — |

### VI.5 Redacción decidida de las cláusulas REPSE

Se redactan aquí las cláusulas que ejecutan las decisiones; las demás se redactan con el modelo completo, cuando F2 esté decidida.

**1. Declaración del registro de la Empresa.**

> La Empresa declara que está inscrita en el Registro de Prestadoras de Servicios Especializados u Obras Especializadas a cargo de la Secretaría del Trabajo y Previsión Social con el Folio REPSE {{REPSE_FOLIO}}, conforme al aviso de registro número {{REPSE_AVISO_NUMERO}} de fecha {{REPSE_AVISO_FECHA}}[SI REPSE_ESTADO = Vigente], vigente hasta el {{REPSE_VIGENCIA}}[FIN SI][SI REPSE_ESTADO = Vencido con renovación en trámite], cuya vigencia concluyó el {{REPSE_VIGENCIA}}, y que presentó en tiempo la solicitud de renovación el {{REPSE_RENOVACION_FECHA}}, con folio de ingreso {{REPSE_RENOVACION_FOLIO}}, que se encuentra en trámite[FIN SI], y que los servicios objeto de este contrato corresponden a las actividades registradas que se identifican en el Anexo A, tal como aparecen en dicho aviso.

**2. Declaración del Cliente sobre su objeto y su actividad.**

> El Cliente declara que [SI CLIENTE_TIPO_PERSONA = Moral]su objeto social[FIN SI][SI CLIENTE_TIPO_PERSONA = Física]las actividades económicas que constan en su constancia de situación fiscal[FIN SI] y su actividad económica preponderante son los que proporcionó a la Empresa para la celebración de este contrato; que los servicios contratados no forman parte de ellos, y que avisará por escrito a la Empresa cualquier modificación de su objeto social o de su actividad económica preponderante dentro de los diez días hábiles siguientes a que ocurra, para que las partes revisen si los servicios pueden continuar.

**3. Objeto.**

> La Empresa prestará al Cliente los servicios especializados que se describen en el Anexo A, con personal propio y bajo su exclusiva responsabilidad. Cada servicio corresponde a la actividad registrada que el Anexo A le asigna. La Empresa no prestará servicios distintos de los descritos ni actividades que no estén amparadas por su registro, y el Cliente no los solicitará.

**4. Personal.**

> En la prestación de los servicios participarán aproximadamente {{REPSE_CONTRATO_PERSONAS}} personas trabajadoras de la Empresa, distribuidas por lugar de prestación como se indica en el Anexo B. Cuando la estimación cambie de forma relevante, las partes firmarán un Anexo B actualizado, que sustituirá al anterior. Las personas trabajadoras que participen son contratadas, dirigidas, supervisadas y pagadas exclusivamente por la Empresa; el Cliente comunicará sus requerimientos al coordinador que la Empresa designe y no dará instrucciones directas a ese personal. La Empresa identificará plenamente a su personal mientras se encuentre en las instalaciones del Cliente, mediante gafete o credencial con su imagen, su nombre y el nombre de la Empresa. [SI REPSE_CONTRATO_TERCERO = Sí, servicio distinto]La Empresa podrá apoyarse en terceros únicamente para servicios distintos de los que constituyen el objeto de este contrato, que no formen parte de su objeto social ni de su actividad económica preponderante, y verificará que cuenten con registro vigente para la actividad que presten.[FIN SI]

**6. Registro.**

> **6.1 Vigencia.** La Empresa mantendrá vigente su registro y las actividades del Anexo A durante la vigencia de este contrato.
>
> **6.2 Sustitución del aviso.** Cuando la Secretaría del Trabajo y Previsión Social emita un nuevo aviso de registro por renovación o actualización, ese aviso sustituirá, para efectos de este contrato, al citado en las declaraciones, a partir de que la Empresa lo entregue al Cliente en los términos de la cláusula de comunicaciones, sin necesidad de convenio.
>
> **6.3 Renovación en trámite.** La presentación oportuna de la solicitud de renovación no suspende la prestación de los servicios. Mientras se resuelva, la Empresa entregará al Cliente, a su solicitud, el acuse de presentación.
>
> **6.4 Cancelación o negativa.** Si la Secretaría cancela el registro de la Empresa, niega su renovación o elimina del registro una actividad del Anexo A, la Empresa lo comunicará al Cliente dentro de los cinco días hábiles siguientes a aquel en que le sea notificado. Desde la fecha de notificación quedará suspendida la prestación de los servicios afectados, sin responsabilidad para ninguna de las partes; el Cliente pagará los servicios prestados hasta esa fecha. Si dentro de los treinta días naturales siguientes la Empresa no acredita un registro vigente que ampare esos servicios, cualquiera de las partes podrá dar por terminado el contrato respecto de ellos, sin pena convencional ni indemnización.

**9. Evidencia del servicio.** *Nota de Cerebro (18/12/2026): redacción decidida en F5 (corte F5, VI.7; R11 aprobada por el usuario el 18/12/2026), aplicada aquí por el Cerebro.*

> **9. Evidencia del servicio.** [SI REPSE_CONTRATO_EVIDENCIA incluye «órdenes de servicio»]El Cliente solicitará los servicios mediante órdenes de servicio por escrito dirigidas a {{REPSE_CONTRATO_COORDINADOR}}, coordinador designado por la Empresa, o a quien la Empresa designe por escrito.[FIN SI] La Empresa documentará los servicios prestados en cada mes calendario mediante {{REPSE_CONTRATO_EVIDENCIA}}, que entregará al Cliente a más tardar el quinto día hábil del mes siguiente. El Cliente, por conducto de {{REPSE_CONTRATO_CONTACTO}}, manifestará por escrito su conformidad o sus observaciones dentro de los diez días hábiles siguientes a su recepción; si no lo hace, se tendrán por aceptados para efectos de facturación y pago. Las observaciones se atenderán conforme a este contrato y no suspenderán el pago de los servicios no observados. Cada parte conservará esa documentación durante el plazo que exijan las disposiciones fiscales.

**12. Seguridad y salud: accidentes en las instalaciones del Cliente.** *Nota de Cerebro (19/12/2026): redactada por el Cerebro para atender el encargo de Axia NOMs del 19/12/2026 (NOM-019 v1.2: los accidentes del personal propio en la instalación del cliente los investiga la comisión del centro de adscripción). Va también en el Anexo REPSE. Provisional hasta la revisión final del modelo.*

> **12.[n] Accidentes de trabajo.** Si una persona trabajadora de la Empresa sufre un accidente en las instalaciones del Cliente, el Cliente lo comunicará de inmediato al coordinador designado por la Empresa; permitirá el acceso al lugar de los hechos, en el horario que acuerden las partes y con las medidas de seguridad del Cliente, a la comisión de seguridad e higiene del centro de trabajo de adscripción de esa persona o a quien la Empresa designe por escrito, para investigar el accidente, y entregará a la Empresa, dentro de los cinco días hábiles siguientes a su solicitud, la información relacionada con el accidente que obre en su poder y que la norma oficial mexicana aplicable exija para su investigación y registro. La investigación no sustituye las obligaciones que correspondan al Cliente respecto de sus propias instalaciones.

**10. Documentación periódica** (cláusula 7 del Anexo REPSE).

> La Empresa entregará al Cliente la documentación que exigen las disposiciones fiscales para la deducción y el acreditamiento de los pagos por estos servicios, en los plazos que esas disposiciones establecen, [SI REPSE_CONTRATO_ENTREGAS incluye alguna contractual]así como la documentación adicional que se indica en el Anexo C, con la periodicidad que ahí se señala,[FIN SI] mediante correo electrónico dirigido a {{CLIENTE_CORREO_ENTREGAS}} o a la dirección que el Cliente designe por escrito. El registro del envío hará prueba de la entrega. El Cliente informará a la Empresa la fecha de cada pago dentro de los cinco días hábiles siguientes a que lo realice, o le enviará el comprobante.

**11. Datos personales** (cláusula 8 del Anexo REPSE).

> La documentación que la Empresa entregue contiene datos personales de sus personas trabajadoras. El Cliente los tratará únicamente para verificar el cumplimiento de las obligaciones fiscales, laborales y de seguridad social relacionadas con este contrato y para atender requerimientos de autoridad; los conservará solo durante el plazo que exijan las disposiciones aplicables; no los transferirá salvo a autoridades competentes, y aplicará medidas de seguridad que impidan su uso no autorizado.

Los plazos de cinco días hábiles (6.4, 9 y 10), diez días hábiles (2 y 9) y treinta días naturales (6.4) son contractuales, no de autoridad: pueden quedar fijos en el texto. Si el usuario quiere que la Empresa los ajuste por contrato, pasan a variables (VI.6).

### VI.6 Impacto en el sistema (nombres propuestos al Cerebro; verificados contra el diccionario v1.25: ninguno existe)

**Variables nuevas de Axia REPSE**

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_CONTRATOS | Configuración propia de Axia REPSE (entidad) | Lista de contratos con los datos de VI.1 | Cliente del catálogo obligatorio | Todo F2; F1-5; F4; F5; oficio de asignación de Axia RH *Nota de Cerebro (20/12/2026, F3): la entidad suma REPSE_CONTRATO_POSICION (Prestadora · Contratante; Prestadora por omisión), REPSE_CONTRATO_PROVEEDOR, REPSE_CONTRATO_PERSONAL_PROVEEDOR y REPSE_CONTRATO_AREA_USUARIA (corte F3, R1 y VI.9). En posición Contratante, la verificación de F2-3 es de la propia Empresa, las actividades salen del aviso del Proveedor y no aplican los datos propios de la prestadora (entregas, coordinador, no contratación, tercero).* |
| REPSE_CONTRATO_NUMERO | Del contrato | Texto | Único por Empresa; consecutivo propuesto, editable | Contrato; SERVICIO_CONTRATO_FECHA (Axia RH) |
| REPSE_CONTRATO_FECHA | Del contrato | Fecha | Fecha de la última firma | Contrato; SERVICIO_CONTRATO_FECHA y CLIENTE_DECLARACION_FECHA (Axia RH) |
| REPSE_CONTRATO_VIA | Del contrato | Modelo de la Empresa · Contrato del cliente con Anexo REPSE · Contrato del cliente sin anexo | Obligatoria | Generación del modelo o del anexo; lista de revisión (F2-1) |
| REPSE_CONTRATO_INICIO, REPSE_CONTRATO_FIN | Del contrato | Fecha | Ambas obligatorias; fin posterior al inicio | Estado; alertas de término (F2-6); ICSOE y SISUB |
| REPSE_CONTRATO_ACTIVIDADES | Del contrato | Lista: actividad de REPSE_ACTIVIDADES y descripción del servicio pactado | Al menos una; todas en el aviso vigente (D5) | Anexo A; CLIENTE_ACTIVIDAD_REPSE (Axia RH) |
| REPSE_CONTRATO_LUGARES | Del contrato | Lista: instalación del catálogo (CLIENTE_INSTALACION_*) o centro de la Empresa, con número aproximado de personas | Al menos uno | Anexo B; congruencia (F2-7, F5) |
| REPSE_CONTRATO_PERSONAS | Calculada | Entero: suma de REPSE_CONTRATO_LUGARES | Mayor que cero | Cláusula 4; ICSOE, SISUB; congruencia |
| REPSE_CONTRATO_MONTO | Del contrato | Moneda o texto (forma de cálculo) | Obligatoria *Nota de Cerebro (21/12/2026, C-4): solo con REPSE_CONTRATO_MODALIDAD_PAGO = Iguala o Mixto* | Cláusula 8; SISUB ◐ |
| REPSE_CONTRATO_TERCERO | Del contrato | No · Sí, servicio distinto · Sí, mismo servicio | Obligatoria, sin valor por omisión | Alerta roja en el tablero general de compliance con «mismo servicio», sin bloqueo (F2-4); texto condicional de la cláusula 4; alta del tercero en el catálogo de proveedores (D7) |
| REPSE_CONTRATO_VERIFICACION | Evento del contrato | Registro: fuente (constancia, objeto social) con archivo y fecha, conclusión (No forma parte · Forma parte), análisis si hay coincidencia, quién y cuándo | Obligatoria para Vigente; se repite en prórroga y con aviso del cliente | Estado (F2-2, F2-3) |
| REPSE_CONTRATO_ENTREGAS | Del contrato | Lista: legales (fijas) y contractuales (marcadas una por una) | — | Cláusula 10; Anexo C; paquete de F4 (F2-8) |
| REPSE_CONTRATO_EVIDENCIA | Del contrato | Lista: órdenes de servicio · reportes periódicos · actas de entrega-recepción · otro (texto) | Al menos uno | Cláusula 9; F5 |
| REPSE_CONTRATO_NO_CONTRATACION | Del contrato | Sí/No | Por omisión Sí | Cláusula 14 |
| REPSE_CONTRATO_COORDINADOR | Del contrato (nota de Cerebro, 18/12/2026, por F5 R10) | Persona trabajadora de la Empresa | Persona activa con REPSE_APLICA = Sí | Cláusulas 4 y 9; modelos de orden de servicio (F5) |
| REPSE_CONTRATO_CONTACTO | Del contrato (nota de Cerebro, 18/12/2026, por F5 R10) | Nombre, cargo y correo del representante del Cliente para el contrato | Correo con formato | Cláusula 9; solicitudes de confirmación (F5) |
| REPSE_CONTRATO_REVISION | Evento del contrato | Lista de revisión de la vía (b), con resultado por renglón, quién y cuándo | Obligatoria con vía (b) | Estado «Con faltante de contenido mínimo»; Anexo REPSE |
| REPSE_CONTRATO_DOCUMENTOS | Del contrato (historial) | Ejemplares firmados, Anexo REPSE, convenios de prórroga y modificación, Anexo B actualizado, terminación; con versión y forma de firma | Ejemplar firmado obligatorio para Vigente | Estado; expediente F6 |
| REPSE_CONTRATO_ESTADO | Calculada | Estados de VI.2 | — | Oficio de asignación (Axia RH); F1-5; F2-5; F4; F5 |
| REPSE_RENOVACION_FECHA, REPSE_RENOVACION_FOLIO | Calculadas (de REPSE_TRAMITES de F1: trámite de renovación abierto) | Fecha y texto | Solo con REPSE_ESTADO = Vencido con renovación en trámite | Declaración condicional (VI.5, 1) |
| REPSE_MARGEN_PERSONAS | Configuración propia de Axia REPSE (por Empresa) | Porcentaje | Por omisión 20 | Alerta F2-7 |
| REPSE_TABLA_PLAZOS (de F1; se agregan renglones) | Configuración propia (AEXIS) | Tabla con vigencia | — | Aviso previo al término (60 y 30 días naturales); aviso F2-5 (5 días hábiles, interno y contractual) |

**Variables nuevas del catálogo de clientes REPSE (de Axia RH; se le piden por encargo, F2-9)**

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| CLIENTE_TIPO_PERSONA | Catálogo de clientes REPSE | Moral · Física | Obligatoria | Texto condicional de la cláusula 2 |
| CLIENTE_DOMICILIO_FISCAL | Ídem | Texto por campos | Obligatoria | Declaraciones del contrato |
| CLIENTE_REP_NOMBRE, CLIENTE_REP_CARACTER | Ídem | Texto | Obligatorias con persona moral | Declaraciones y firma |
| CLIENTE_CORREO_ENTREGAS | Ídem | Correo | Obligatoria; formato de correo | Cláusula 10; envíos de D3, F1-5, F2-5 y F4 |
| CLIENTE_OBJETO_SOCIAL, CLIENTE_ACTIVIDAD_PREPONDERANTE | Ídem | Texto con fecha y archivo de la fuente | Obligatorias para la verificación F2-3 | REPSE_CONTRATO_VERIFICACION |

**Variables existentes de Axia RH que cambian de origen** (encargo; con Axia REPSE contratada): SERVICIO_CONTRATO_FECHA pasa a calculada de REPSE_CONTRATO_NUMERO y REPSE_CONTRATO_FECHA del contrato elegido en el oficio; CLIENTE_ACTIVIDAD_REPSE se elige entre REPSE_CONTRATO_ACTIVIDADES; CLIENTE_DECLARACION_FECHA pasa a calculada de REPSE_CONTRATO_FECHA. Sin Axia REPSE, se capturan como hoy.

---

## VII. Pendientes de validación

1. **LFPDPPP 2025** (hilo 1, VII.9): artículo que exime del consentimiento la transferencia por obligación legal; base de la cláusula 11. Lo cierra F4.
2. **SISUB:** datos del contrato que exigen las reglas (monto, número, tipo, registro patronal) y si el contrato se carga completo; confirma REPSE_CONTRATO_MONTO como obligatoria. Lo cierra F4.
3. **ICSOE:** si los convenios de prórroga o modificación se informan como contrato nuevo o como cambio del informado (hilo 1, VII.8). Lo cierra F4.
4. **Subcontratación en cadena (II.4):** criterio oficial de la STPS o del Protocolo sobre la prestadora que contrata a otra prestadora para el mismo servicio; mientras tanto, la interpretación ◐ sostiene la alerta de F2-4. Si aparece un criterio que confirme la prohibición, es hecho nuevo para replantear el bloqueo (instrucciones, sección 11).
5. **Actividad económica preponderante del cliente (II.3):** criterio para determinarla (porcentaje en la constancia de situación fiscal o clasificación del IMSS); mientras tanto, se registran ambas fuentes si existen y decide el análisis del responsable.
6. **Firma electrónica del contrato mercantil:** confirmar con la conversación «Firma electrónica» de Axia Plataforma que el firmante externo por enlace con e.firma sirve para un contrato entre empresas (F2-10).
7. **Plazos de conservación del contrato y de sus versiones** (hilo 1, VII.12): F6 con la conservación de la plataforma.
8. **Tablero general de compliance (F2-4):** el Cerebro confirma con Axia Plataforma dónde vive ese tablero y cómo recibe alertas de esta línea.
