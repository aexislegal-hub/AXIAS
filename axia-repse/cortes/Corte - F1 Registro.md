# Corte - F1 Registro

Fecha: 17/12/2026 · Hilo de F1 de Axia REPSE: «Registro REPSE de la Empresa prestadora» · Estado: **función decidida: el usuario aprobó F1-1 a F1-7 el 17/12/2026 (provisionales hasta la revisión final, instrucciones, sección 12).** La sección VI contiene las reglas decididas; la especificación para programación se redacta a partir de ellas cuando el Cerebro integre este corte. Los nombres de datos son propuestas al Cerebro; no se crean variables.

**Decisiones del usuario (17/12/2026).** F1-1 una sola captura en F1, que actualiza los datos de Axia RH · F1-2 encargo a Axia RH para que no bloquee el módulo R con la renovación en trámite (C2) · F1-3 renovar en el primer mes de la ventana; desde el segundo mes, semáforo rojo · F1-4 revisión mensual con bitácora (padrón, opiniones de cumplimiento, notificaciones de la STPS) · F1-5 aviso de la renovación a los clientes en cinco días hábiles, preparado por la plataforma y confirmado por el responsable · F1-6 sin aviso automático a los clientes si se cancela el registro; la Empresa decide · F1-7 la pregunta sobre subcontratar a un tercero pasa a F2. El usuario aportó además una captura del padrón público de un tercero (II.8).

**Convenciones de este corte** (las mismas del corte del hilo 1).

- Carácter: **[H]** hallazgo jurídico · **[R]** recomendación · **[E]** decisión estratégica para el usuario.
- Verificación: **✔** fuente oficial (SIDOF) · **◐** solo en parte o en fuente secundaria · **✘** por verificar. Nada marcado ◐ o ✘ pasa a una regla sin cerrarse (VII).
- Las cifras y plazos de la autoridad viven en tablas con vigencia (VI.4); aquí se citan solo para fundar el diseño.

---

## 0. Lo que aplica del registro, del mapa y del hilo 1

- **D2:** Axia RH es dueña de REPSE_FOLIO, REPSE_VIGENCIA, REPSE_ACTIVIDADES (REPSE_ACT_NUMERO, REPSE_ACT_DESCRIPCION) y REPSE_EMPRESA, de las alertas de vigencia (90, 60 y 30 días) y del bloqueo del módulo R al vencer. F1 lleva el trámite: inscripción, renovación, actualización y cancelación.
- **D3:** la prestadora entrega a sus clientes por correo desde la plataforma, con acuse en bitácora. **D4:** validación manual con bitácora. **D5:** bloqueo de contrato de servicios y oficio de asignación con registro vencido o cancelado o actividad no registrada; alerta en lo demás. **D8:** con la renovación presentada en la ventana y sin resolver al vencer, no hay bloqueo: alerta roja y tarea de requerir la afirmativa ficta.
- **Hilo 1:** obligaciones O1 a O8; propuestas P1 (identificadores y fecha de otorgamiento, encargada a Axia RH), P5, P6, P7, P12 y P13; pendientes VII.1, VII.2, VII.3 (criterio de D8), VII.4 y VII.11.

---

## I. Diagnóstico ejecutivo

1. **[H] El plazo que importa no es el vencimiento, sino el cierre de la ventana.** La renovación solo se presenta en los tres meses calendario anteriores al mes en que vence el registro; pasada la ventana, el módulo de la plataforma de la STPS se deshabilita y el registro se cancela al no renovarse (Décimo Sexto y Décimo Quinto, g, mod. 2024) ✔. La ventana cierra el último día del mes anterior al del vencimiento. Las alertas de Axia RH (90, 60 y 30 días antes de REPSE_VIGENCIA) no miran la ventana: la de 30 días puede llegar con la ventana ya cerrada.
2. **[H] El criterio de D8 se sostiene, y el riesgo se reduce con una regla de calendario.** La afirmativa ficta alcanza expresamente a la renovación: vencido el plazo de resolución sin respuesta, la prestadora requiere y, si la STPS no emite en tres días, «se tendrá por efectuado el registro o la renovación» (Décimo, texto de 2024; LFT 15) ✔. El hueco de D8 solo existe si la renovación se presenta tarde o si la prestadora no requiere a tiempo. Presentada en el primer mes de la ventana, el plazo de resolución y el requerimiento caben antes del vencimiento.
3. **[E] D8 no funciona hoy en Axia RH (contradicción C2).** El módulo R se bloquea y REPSE_EMPRESA pasa a «No» al vencer REPSE_VIGENCIA, aunque haya una renovación en trámite. Sin un encargo a Axia RH, D8 no se aplica en el oficio de asignación ni en el alta (V).
4. **[E] Hay dos capturas posibles de los mismos datos.** Cada renovación o actualización cambia el número de registro, la vigencia o las actividades, que hoy se capturan en el perfil de empresa de Axia RH. Si F1 registra la resolución y RH vuelve a capturarla, habrá doble captura y riesgo de datos distintos (F1-1).
5. **[H] El registro se pierde por más causas que el vencimiento,** y la mayoría se detecta solo vigilando: créditos firmes, dejar de cumplir requisitos, datos que no coinciden en una visita, personas no inscritas en el IMSS (Décimo Quinto, incisos a a k, mod. 2023) ◐. Una revisión mensual corta, con bitácora, cubre la mayoría (F1-4).
6. **[H] La actualización tiene su propio plazo y su propia afirmativa ficta,** no cambia la vigencia del registro y exige que la actividad nueva esté en el objeto social o en la constancia de situación fiscal (Décimo Quinto-B y C, mod. 2023 ◐; Décimo Tercero ✔). Mientras se resuelve, D5 bloquea el contrato con la actividad nueva.
7. **[H] El padrón público no usa los nombres de las disposiciones** (II.8). Muestra un «Folio REPSE» numérico, un número de aviso de registro con año (que cambia con cada aviso) y la vigencia; las actividades aparecen numeradas, sin folio propio. **[E]** El encargo P1 a Axia RH del 16/12/2026 debe corregirse (V).

---

## II. Análisis jurídico

### II.1 Fuentes revisadas en este hilo

| Fuente | Qué se confirmó | Estado |
|---|---|---|
| Disposiciones generales del registro, DOF 24/05/2021 (SIDOF, docFuente 5619148) | Folio de ingreso (Noveno); resolución en 20 días hábiles y afirmativa ficta (Décimo); información adicional sin plazo fijo (Décimo Primero); aviso con número de registro y un folio por servicio u obra (Décimo Segundo); vigencia de tres años (Décimo Tercero); negativa, incisos a a f (Décimo Cuarto); cancelación, incisos a a g, con cinco días hábiles para manifestar (Décimo Quinto); identificación del personal (Décimo Séptimo); registro y folio vigente en los contratos (Décimo Octavo); consulta de vigencia en la plataforma (Décimo Noveno) | ✔ |
| Acuerdo modificatorio, DOF 03/02/2023 | Negativa, incisos g y h; cancelación, incisos h a k; vigilancia (Décimo Tercero-A a F); cancelación voluntaria justificada (Décimo Quinto-A); modificación o actualización de actividades con resolución en 20 días hábiles y, sin respuesta, el procedimiento del art. 15 de la LFT (Décimo Quinto-B y C). Texto tomado de la reproducción de un despacho (nota PKF); el DOF no fue accesible | ◐ |
| Acuerdo modificatorio, DOF 21/02/2024 (SIDOF, docFuente 5717562) | Vigencia de tres años desde la inscripción, aunque haya actualizaciones (Décimo Tercero); renovación solo en la ventana de la tabla, módulo que se deshabilita al cerrar, cancelación por no renovar (Décimo Sexto); registros otorgados desde el 01/01/2024 usan los mismos meses (transitorio primero); aviso de la renovación a los beneficiarios (Décimo Octavo); afirmativa ficta para «el registro o la renovación» (Décimo) | ✔ |
| Acuerdo de simplificación, DOF 09/06/2026 (SIDOF, docFuente 5790015) | Trámite único STPS-086-002; modalidades inscripción, renovación y cancelación (art. Segundo) y alta, actualización y cancelación (arts. Tercero y Cuarto): la actualización queda dentro del trámite; requisitos por tamaño; 5 días hábiles para hasta diez personas, 15 días hábiles para más de diez sin claridad sobre si cambia; la STPS no pide documentos que ella emite ni copias simples; trámites presentados antes se resuelven con las reglas anteriores; un año para adecuar sistemas (hasta el 09/06/2027). No toca la vigencia ni la ventana | ✔ en contenido; ◐ en el plazo para más de diez y en el conteo de personas |

### II.2 La ventana de renovación

- **[H] Regla.** La tabla del Décimo Sexto (2024) asigna a cada mes de otorgamiento los tres meses calendario anteriores al mismo mes, tres años después: otorgado en junio de 2023, ventana de marzo a mayo de 2026; en enero de 2023, de octubre a diciembre de 2025; en febrero de 2022, de noviembre de 2024 a enero de 2025. Los 31 renglones de la tabla siguen ese patrón ✔.
- **[R] Cálculo.** Inicio de la ventana: día 1 del tercer mes anterior al mes de REPSE_VIGENCIA; fin: último día del mes anterior. El número de meses vive en la tabla de plazos con vigencia, no en el código.
- **[H] Después de renovar,** el texto no dice si la nueva vigencia corre desde la resolución o desde el vencimiento anterior ✘. **[R]** El sistema no la calcula: toma la fecha de vencimiento del aviso renovado.
- **[H] Fuera de la ventana** no hay renovación posible; queda la nueva inscripción, que abre un nuevo periodo de tres años (Décimo Sexto, 2024) ✔. Si puede presentarse antes del vencimiento para evitar el hueco, no está resuelto ✘.

### II.3 Afirmativa ficta y criterio de D8 (pendiente VII.3 del hilo 1)

- **[H]** LFT 15 y Décimo: vencido el plazo de resolución, la prestadora puede requerir la emisión; si en tres días no se emite, el registro o la renovación se tienen por efectuados ✔. Si esos tres días son hábiles no es claro ◐; el sistema usa hábiles, que es lo más largo.
- **[H]** El plazo de resolución es de 20 días hábiles, 5 para quien tiene hasta diez personas (acuerdo de 2026) y 15 para más de diez según la tabla del acuerdo ◐.
- **[H]** Ninguna norma dice qué vigencia tiene el registro entre el vencimiento y la resolución o la afirmativa ficta ✘. El criterio de D8 se apoya en que la prestadora hizo todo lo que la norma le permite (presentó en la ventana) y en que la ley le da la afirmativa ficta. **[R]** Es sostenible si el sistema obliga a requerir al día hábil siguiente al vencimiento del plazo de resolución, no al vencimiento del registro, y conserva el acuse del requerimiento como prueba.
- **[R] Calendario seguro.** Presentada en el primer mes de la ventana, la resolución (20 días hábiles) y el requerimiento (3 días) caben antes del vencimiento, que está al menos dos meses después de abrir la ventana. Por eso F1-3 propone el primer mes como plazo interno.

### II.4 Actualización del registro

- **[H]** Para agregar o modificar actividades se presenta solicitud en la plataforma; la actividad debe estar en el objeto social o, en persona física, en la constancia de situación fiscal; resolución en 20 días hábiles y, sin respuesta, el procedimiento del art. 15 de la LFT (Décimo Quinto-B y C, 2023) ◐. El acuerdo de 2026 la incluye en el trámite STPS-086-002 y, por su art. Quinto, el plazo de 5 días hábiles para hasta diez personas parece alcanzarla ◐.
- **[H]** La actualización no reinicia la vigencia (Décimo Tercero, 2024) ✔.
- **[H]** Prestar una actividad no registrada es causa de cancelación (Décimo Quinto, a) ✔: de ahí el bloqueo de D5 mientras la actualización no esté resuelta.

### II.5 Negativa y cancelación

- **[H] Causas de cancelación** (Décimo Quinto): a) servicios no registrados; b) servicios del objeto social o de la actividad preponderante de la beneficiaria; c) créditos firmes ante el SAT, el IMSS o el INFONAVIT; d) dejar de cumplir los requisitos del registro; e) incumplir la LFT en subcontratación; f) no atender requerimientos; g) no renovar en plazo ✔; h) datos o documentos distintos en una visita; i) información falsa en una visita; j) incumplimientos a la LFT en subcontratación; k) personas no inscritas en el IMSS o irregularidades de salario o contrato ◐. Procedimiento: notificación y cinco días hábiles para manifestar ✔.
- **[H] Cancelación voluntaria:** en cualquier momento, exponiendo y justificando las razones (Décimo Quinto-A, 2023) ◐.
- **[H] Negativa de la renovación:** mismos supuestos que la negativa del registro (Décimo Cuarto, a a h) ◐ en g y h. El medio por el que la STPS notifica (plataforma, correo, domicilio) no se pudo confirmar ✘.

### II.6 Requisitos por tamaño (P13) y umbral de diez personas (pendiente VII.11)

- **[H]** Hasta diez personas trabajadoras: formulario en línea y constancia del RFC o acta constitutiva con objeto social vigente. Más de diez: además identificación oficial, poder notarial, comprobante de nómina, registro patronal y cédula de determinación de cuotas del SUA. Para todos: al corriente fiscal y de seguridad social a la fecha de la solicitud y cuestionario de carácter especializado por actividad (Octavo; acuerdo de 2026, arts. Primero y Tercero) ✔.
- **[H]** El acuerdo no dice si se cuenta toda la plantilla o solo el personal que presta servicios especializados ✘.
- **[R]** Contar toda la plantilla (PLANTILLA_NUM a la fecha de presentación) es la lectura segura en ambos casos: si la plantilla total es de diez o menos, el personal especializado también lo es; si es mayor, se presentan los documentos de más, lo que no causa negativa. No hace falta decisión del usuario.

### II.7 Aviso de la renovación a los clientes (P6, O6)

- **[H]** Renovado el registro, la prestadora «deberá de informar a sus beneficiarios» (Décimo Octavo, segundo párrafo, 2024) ✔. Sin plazo ni forma.
- **[R]** Beneficiarios: los clientes con contrato de servicios vigente a la fecha de la renovación (F2; antes de F2, el catálogo de clientes REPSE de Axia RH). Medio: el envío con acuse de D3. Plazo interno: cinco días hábiles desde que se carga el aviso renovado (F1-5).

### II.8 Identificadores (pendiente VII.4 del hilo 1)

- **[H] Lo que dicen las disposiciones.** El aviso de registro contiene el número de registro y un folio por cada servicio u obra (Décimo Segundo) ✔; el trámite tiene folio de ingreso (Noveno) ✔; el contrato debe indicar «el registro y folio vigente» de la actividad (Décimo Octavo) ✔.
- **[H] Lo que muestra el padrón público** (captura de pantalla de la ficha de un tercero, aportada por el usuario el 17/12/2026; no se transcriben sus datos personales):

| Campo del padrón | Ejemplo de formato | Lectura |
|---|---|---|
| Folio REPSE | Número de cinco dígitos | Identificador del contratista en el padrón. Es probable que sea el «número de registro» de las disposiciones y que no cambie al renovar ◐ |
| Aviso de registro N. / Fecha de aviso de registro | `ARR-nnnnn/aaaa` (siglas, número y año) | Número del aviso vigente; el año es el de su emisión. Cambia con cada aviso (inscripción, renovación, actualización) ◐. Qué significan las siglas no está confirmado ✘ |
| Vigencia del registro | Fecha `d/m/aaaa` | Fecha de vencimiento. Confirma que REPSE_VIGENCIA es la fecha de vencimiento (P1, punto 3) ✔ |
| Servicios | Lista numerada de descripciones | El padrón no muestra un folio por actividad ✔ |

- **[H] Vigencia renovada.** En el ejemplo, un aviso emitido en 2024 da vigencia hasta 2027, consistente con tres años contados desde el vencimiento anterior y no desde la resolución; es un solo caso ◐ (VII.4).
- **[R] Captura.** Folio REPSE (texto; aviso si no son solo dígitos, sin bloqueo); número del aviso vigente (texto tal como aparece; aviso si no sigue el patrón siglas-número/año, sin bloqueo); vigencia (fecha); actividades: descripción obligatoria y folio de actividad opcional, solo si el aviso lo trae. La validación de fondo es la consulta manual al padrón con bitácora (D4), comparando los cuatro campos.
- **[R] Contrato de servicios (F2).** Para cumplir el Décimo Octavo con lo que se puede acreditar, el contrato cita el Folio REPSE, el número y la fecha del aviso vigente y la actividad tal como aparece en el aviso, con su folio cuando exista.

---

## III. Depuración

| Lo que no aporta | Por qué | Consecuencia de quitarlo |
|---|---|---|
| Pregunta de control sobre subcontratar a un tercero en F1 (P12) | Es un riesgo por contrato, no del registro: se detecta cuando se arma el contrato de servicios | Pasa a F2 (F1-7); en F1 no queda nada |
| Una alerta propia de vencimiento en F1 | La tiene Axia RH (D2) | F1 alerta sobre la ventana y el trámite, que RH no ve |
| Calcular la nueva vigencia tras renovar | La norma no dice desde cuándo corre (II.2) | Se toma del aviso renovado; menos riesgo de error |
| Pedir a quien tiene hasta diez personas los documentos de más de diez | Eliminados en 2026 | Ninguna; siguen en Axia RH para otros fines |
| Comprobante de domicilio y documentos que emite la STPS | Eliminados en 2026 (arts. Primero y Octavo) | Ninguna |
| Exigir el acuse del requerimiento de afirmativa ficta para todo trámite | Solo se requiere si vence el plazo de resolución | La tarea aparece solo en ese caso |

---

## IV. Matriz de propuestas y escenarios

### IV.1 Propuestas

| # | Problema | Por qué importa y riesgo | Cambio | Carácter |
|---|---|---|---|---|
| **F1-1** [E] | Número de registro, vigencia y actividades se capturarían dos veces (resolución en F1 y perfil en Axia RH) | Datos distintos entre el trámite, los contratos y el contrato individual; un contrato con datos viejos no acredita el registro (Décimo Octavo) | Con Axia REPSE contratada, la pantalla de F1 es la única captura: al cargar un aviso (inscripción, renovación o actualización) se actualizan REPSE_FOLIO, REPSE_VIGENCIA y REPSE_ACTIVIDADES, que siguen siendo de Axia RH en el diccionario. Sin Axia REPSE, RH captura como hoy (criterio de D7). Encargo a Axia RH | Obligatorio |
| **F1-2** [E] | El bloqueo del módulo R y REPSE_EMPRESA no reconocen la renovación en trámite (C2) | Sin esto D8 no se aplica: RH bloquea el oficio de asignación y el alta deja de ofrecer REPSE_APLICA | Encargo a Axia RH: con Axia REPSE contratada, el bloqueo del módulo R y REPSE_EMPRESA leen REPSE_ESTADO (VI.5): «Vencido con renovación en trámite» cuenta como vigente; sus alertas de vigencia dicen «renovación presentada el [fecha], folio [folio de ingreso]» en lugar de pedir renovar | Obligatorio (ejecuta D8) |
| **F1-3** [E] | La ventana cierra antes del vencimiento y la afirmativa ficta necesita tiempo | Renovar tarde deja el hueco de D8 o la cancelación | Plazo interno: presentar la renovación en el primer mes de la ventana. Semáforo amarillo al abrir; rojo desde el segundo mes sin presentar | Recomendable |
| **F1-4** [E] | Las causas de cancelación se detectan solo vigilando (P5) | Una opinión negativa o una baja del padrón no detectadas terminan en negativa, cancelación y bloqueo D5 | Revisión mensual en una sola tarea, manual con bitácora (D4): padrón público (registro y actividades iguales a los del sistema), opiniones de cumplimiento ante el SAT, el IMSS y el INFONAVIT, y revisión de notificaciones de la STPS. Además, en el mes de presentación de una renovación o actualización | Recomendable |
| **F1-5** [E] | El aviso de renovación a los clientes no tiene plazo ni forma | Obligación de la prestadora (Décimo Octavo); el cliente verifica el registro para deducir (LISR 27 V) | Al cargar el aviso renovado, la plataforma prepara el correo para cada cliente con contrato vigente y el responsable lo confirma con un clic; plazo interno de cinco días hábiles; acuse en bitácora (D3) | Obligatorio (aviso) y recomendable (plazo) |
| **F1-6** [E] | La cancelación (por la STPS o voluntaria) no obliga a avisar a los clientes | Avisar tiene efecto comercial; callar expone al cliente, que pierde deducción y acreditamiento | Sin aviso automático: al cancelarse, tarea para que la Empresa decida a quién y cuándo avisa; F2 define si el contrato de servicios obliga a avisar | Estratégico |
| **F1-7** [R] | P12 (subcontratar a un tercero) en F1 | Ver III | Pasa a F2, por contrato | Depuración |
| F1-8 [R] | Requisitos que cambian por tamaño y por acuerdo (P13) | La lista cambió en 2026 y puede volver a cambiar | Tabla de requisitos con vigencia; F1 muestra la que aplica según PLANTILLA_NUM a la fecha de presentación (II.6) | Recomendable |
| F1-9 [R] | Notificaciones de la STPS con cinco días hábiles (P7) | Se pierde la audiencia de cancelación | Evento «notificación de la STPS» con vencimiento en días hábiles, responsable y acuse de la respuesta; el expediente de respuesta lo arman F5 y F6 | Obligatorio |
| F1-10 [R] | Trámite como fecha y no como proceso (P6) | Sin folio de ingreso y acuse no hay prueba de la presentación oportuna, que es la base de D8 | Trámite con estados (VI.2); el folio de ingreso y el acuse son obligatorios para marcarlo como presentado | Obligatorio |

### IV.2 Escenarios

| # | Escenario | Qué pasa jurídicamente | Qué hace el sistema |
|---|---|---|---|
| E1 | Se cierra la ventana sin presentar | Ya no hay renovación; al vencer, cancelación (Décimo Quinto, g) | Alerta roja al cerrar con la única salida (nueva inscripción); al vencer, bloqueo D5 y alerta en todos los contratos vigentes |
| E2 | Vence con la renovación presentada en la ventana y sin resolver | D8 | Estado «Vencido con renovación en trámite»; sin bloqueo; alerta roja; tarea de requerimiento al día hábil siguiente al plazo de resolución |
| E3 | La STPS niega la renovación | Sin registro desde la notificación | Bloqueo D5 desde la fecha de notificación capturada; alerta en todos los contratos; tareas F1-6 y de nueva inscripción |
| E4 | Notificación de inicio de cancelación | Cinco días hábiles para manifestar | Evento F1-9; rojo con cuenta regresiva; si se cancela, como E3 |
| E5 | Opinión negativa en la revisión mensual | Riesgo de cancelación (c, d) y de negativa de la renovación | Rojo; tarea de regularización; si la ventana está abierta, aviso de que presentar con opinión negativa arriesga la negativa |
| E6 | El padrón no coincide con el sistema | Posible cancelación no detectada o error de captura | Rojo; tarea de aclarar; si el registro no aparece, se trata como posible cancelación hasta que se aclare |
| E7 | Un contrato necesita una actividad no registrada | Prestarla es causa de cancelación (a) | F2 bloquea (D5) y abre en F1 una actualización; al cargar el aviso actualizado, se desbloquea |
| E8 | Reforma al objeto social que deja fuera una actividad registrada | Deja de cumplirse un requisito (d) | Tarea de revisar actividades al registrar la reforma; si una queda fuera, alerta y propuesta de actualizar el registro |
| E9 | La STPS requiere información durante el trámite | No atender es causa de negativa (e) | Evento F1-9 con el plazo que fije el requerimiento |
| E10 | La plantilla cruza diez personas entre la preparación y la presentación | Cambia la lista de requisitos | Se recalcula con PLANTILLA_NUM a la fecha de presentación |
| E11 | La Empresa decide cancelar | Cancelación voluntaria justificada | Trámite de cancelación; al resolverse, bloqueo D5, tareas de reasignar personal (Axia RH) y de terminar contratos (F2) |
| E12 | Renovación por afirmativa ficta | Se tiene por efectuada, sin aviso renovado | Estado «Renovado por afirmativa ficta», con el acuse del requerimiento como prueba; vigencia de tres años desde el vencimiento anterior hasta que la STPS emita el aviso ◐ |

---

## V. Integración con las líneas

| Línea | Qué toma o pide F1 | Ajuste propuesto |
|---|---|---|
| **Axia RH** | REPSE_FOLIO, REPSE_VIGENCIA, REPSE_ACTIVIDADES, REPSE_EMPRESA, PLANTILLA_NUM, catálogo de clientes REPSE | **Contradicción C2 (nueva):** D8 frente al bloqueo del módulo R y al cálculo de REPSE_EMPRESA; solución F1-2 (aprobada). Encargo F1-1 (aprobado): única captura con Axia REPSE. **Corrección del encargo P1 (16/12/2026), por II.8:** (1) REPSE_FOLIO es el «Folio REPSE» del padrón público, no el número del aviso; (2) el número del aviso vigente (`ARR-nnnnn/aaaa`) es un dato distinto, que cambia con cada aviso: lo lleva F1 (REPSE_AVISO_NUMERO, VI.5) y el contrato individual puede leerlo si RH lo quiere en la declaración; (3) REPSE_ACT_NUMERO pasa a opcional, porque el padrón no muestra folio por actividad; (4) REPSE_VIGENCIA es la fecha de vencimiento: no hace falta la fecha de otorgamiento. Observación: sin Axia REPSE, las alertas de RH (90, 60 y 30 días) no miran la ventana; conviene que RH alerte al abrir la ventana y un mes antes de que cierre |
| **Axia Plataforma** | Plan anual y calendario (ventana, revisión mensual, plazos en días hábiles), notificaciones, bitácora, envío con acuse (D3), conservación de avisos y acuses | Nombres de las tablas con vigencia: REPSE_TABLA_PLAZOS y REPSE_TABLA_REQUISITOS (VI.4), para el encargo ya enviado; días inhábiles (encargo ya enviado) |
| **F2** | Lee el aviso vigente: número de registro y folios de actividad que el contrato debe citar (Décimo Octavo) | P12 pasa a F2 (F1-7); F2 decide si el contrato obliga a avisar la cancelación (F1-6) |
| **F4** | Las opiniones de la revisión mensual | El paquete al cliente las reutiliza si el contrato las pide; no se piden dos veces |
| **F5 y F6** | Notificaciones de la STPS | Arman el expediente de respuesta a la audiencia de cancelación |
| **Axia NOMs, CYA y Compliance** | Nada | Sin ajuste |

---

## VI. Reglas decididas (base de la especificación)

### VI.1 Pantalla del registro

Un panel con: estado del registro (VI.3), número de registro, vencimiento, ventana, actividades con su folio, trámite abierto y siguiente paso. El semáforo dice qué hacer: «Presenta la renovación este mes», «Requiere a la STPS la emisión del aviso hoy», «Responde la notificación antes del [fecha]».

### VI.2 Trámite

- **Tipos:** inscripción · renovación · actualización · cancelación voluntaria.
- **Estados:** En preparación → Presentado (folio de ingreso y acuse obligatorios) → Con requerimiento de información (opcional) → Plazo de resolución vencido (tarea de requerir) → Requerido (fecha y acuse del requerimiento) → Resuelto: favorable (carga del aviso), negado (fecha de notificación) o por afirmativa ficta.
- **Validaciones:** la renovación solo puede marcarse como presentada con fecha dentro de la ventana; si la fecha cae fuera, el sistema no la acepta como renovación y ofrece la nueva inscripción. Fecha límite de resolución = presentación más el plazo de la tabla según PLANTILLA_NUM a esa fecha, en días hábiles.
- **Al cargar un aviso:** archivo del aviso (obligatorio); Folio REPSE, número y fecha del aviso, vigencia y actividades (descripción y, si existe, folio), tal como aparecen (II.8); verificación manual en el padrón con bitácora (D4); con F1-1, actualización de REPSE_FOLIO, REPSE_VIGENCIA y REPSE_ACTIVIDADES de Axia RH; con renovación, aviso a clientes (F1-5).

### VI.3 Estado del registro y consecuencias

| Estado | Cuándo | Contrato de servicios y oficio de asignación |
|---|---|---|
| Vigente | Aviso vigente | Se generan (con actividad registrada, D5) |
| Vigente, ventana abierta | Dentro de la ventana | Se generan; amarillo y luego rojo hasta presentar (F1-3) |
| Vencido con renovación en trámite | Vencido, renovación presentada en la ventana y sin resolver | Se generan (D8); rojo en todos los contratos vigentes |
| Vencido | Vencido sin renovación presentada | Bloqueo (D5) |
| Cancelado | Cancelación o negativa notificada | Bloqueo (D5) desde la notificación |

### VI.4 Tablas con vigencia (configuración propia de Axia REPSE, administrada por AEXIS)

- **REPSE_TABLA_PLAZOS:** meses de la ventana (3), plazo de resolución por tamaño (5 y 15 o 20 días hábiles ◐), plazo para emitir tras el requerimiento (3 días ◐), audiencia de cancelación (5 días hábiles), aviso a clientes (5 días hábiles, interno).
- **REPSE_TABLA_REQUISITOS:** requisitos del trámite por modalidad y tamaño (II.6).

*Nota de Cerebro (20/12/2026): el usuario confirmó que el portal del REPSE valida la afiliación de la Empresa al Instituto FONACOT (dato de IDC, 23/07/2026, señalado por el corte del autodiagnóstico, I.8 y VII.2; instrumento oficial no identificado). Efectos en F1: (1) REPSE_TABLA_REQUISITOS suma, para toda modalidad y tamaño, «Afiliación al Instituto FONACOT»; (2) antes de marcar como presentado un trámite de inscripción, renovación o actualización, F1 lee FONACOT_AFILIACION_ESTADO de Axia RH: con «Afiliada» sigue; con cualquier otro valor o sin valor, alerta roja «El portal del REPSE valida la afiliación al Instituto FONACOT» y tarea para el responsable, sin bloqueo (D5 solo bloquea por registro o actividad); (3) la revisión mensual (F1-4, REPSE_REVISIONES) agrega el renglón «Afiliación al Instituto FONACOT», leído de Axia RH; si la Empresa no tiene Axia RH, se captura en la misma variable (criterio de las empresas sin Axia RH). Los demás cambios del portal que menciona la misma nota (cancelación en línea, historial de trámites, aclaración de no adeudos por correo) quedan por verificar en la especificación de F1.*

### VI.5 Impacto en el sistema (nombres propuestos al Cerebro; verificados contra el diccionario v1.25: ninguno existe)

| Dato | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_AVISOS | Configuración propia de Axia REPSE (historial) | Lista: tipo, archivo, Folio REPSE, número y fecha del aviso, vigencia, actividades (descripción y folio opcional), verificación en padrón (quién, cuándo y resultado) | Archivo, Folio REPSE, número del aviso, vigencia y al menos una actividad obligatorios; formatos de II.8 como aviso, sin bloqueo | Con F1-1, actualiza REPSE_FOLIO, REPSE_VIGENCIA y REPSE_ACTIVIDADES |
| REPSE_AVISO_NUMERO, REPSE_AVISO_FECHA | Calculadas (del aviso vigente de REPSE_AVISOS) | Texto y fecha | — | Contrato de servicios (F2, Décimo Octavo); declaración del contrato individual si Axia RH la quiere |
| REPSE_TRAMITES | Evento | Registro con estados (VI.2) | Folio de ingreso y acuse para «Presentado»; fecha dentro de la ventana para renovación | Estado del registro, D8, tareas |
| REPSE_NOTIFICACIONES | Evento | Autoridad (STPS · IMSS · INFONAVIT · SAT), tipo (incluido «Requerimiento de corrección de informe»), fecha de notificación, plazo en días hábiles, vencimiento, respuesta y acuse. *Nota de Cerebro (18/12/2026), por el corte F4 (R6): suma la autoridad y el tipo de requerimiento de corrección, para que todas las notificaciones de autoridad de la línea vivan en un solo registro* *Nota de Cerebro (19/12/2026), por el corte F6 (F6-3): suma los tipos de diligencia del corte F6, VI.5 (visita de constatación, inspección y revisión de autoridad) y la liga a REPSE_DILIGENCIAS.* | Fecha de notificación y autoridad obligatorias | F1-9; requerimientos de corrección de F4; expediente F5 y F6 *Nota de Cerebro (20/12/2026, F3): suma el tipo «Requerimiento a la Empresa como responsable solidaria», ligado al Proveedor, que pone en rojo su estado del riesgo (corte F3, VI.7 y VI.9).* |
| REPSE_REVISIONES | Evento mensual | Padrón, opiniones SAT, IMSS e INFONAVIT (resultado, fecha, archivo), notificaciones; quién y cuándo | Resultado por renglón obligatorio | F1-4; semáforo *Nota de Cerebro (20/12/2026, F3): suma un renglón por cada Proveedor con contrato Vigente en posición Contratante: padrón y actividad; en Reforzado, opiniones de cumplimiento (corte F3, R2 y VI.9). Una sola revisión mensual para las dos posiciones.* |
| REPSE_VENTANA_INICIO, REPSE_VENTANA_FIN | Calculadas | Fecha | De REPSE_VIGENCIA y REPSE_TABLA_PLAZOS | Plan anual, calendario, F1-3 |
| REPSE_ESTADO | Calculada | Vigente · Vencido con renovación en trámite · Vencido · Cancelado | — | Bloqueos D5 y D8 en F2 y, con F1-2, en Axia RH |
| REPSE_RESPONSABLE | Configuración propia | Usuario de la plataforma | Obligatorio al contratar la línea | Destinatario de tareas y alertas de F1 |
| REPSE_TABLA_PLAZOS, REPSE_TABLA_REQUISITOS | Configuración propia (AEXIS) | Tablas con vigencia | Fecha de inicio de vigencia obligatoria | VI.4 |

---

## VII. Pendientes de validación

1. **Formato** (hilo 1, VII.4): cerrado en lo que muestra el padrón (II.8). Queda por confirmar, con un aviso real con datos tachados, si el aviso trae folio por actividad y qué significan las siglas del número de aviso ✘.
2. **Plazo de resolución para más de diez personas** (15 o 20 días hábiles) y si el de 5 días alcanza a la actualización (acuerdo de 2026, art. Quinto) ◐. La tabla usa el más largo mientras tanto.
3. **Texto oficial del acuerdo de 03/02/2023** (incisos h a k, Décimo Quinto-A a C): leído en reproducción de un despacho ◐.
4. **Desde cuándo corre la vigencia renovada:** un caso del padrón apunta al vencimiento anterior (II.8) ◐; vigencia con afirmativa ficta ✘.
5. **Medio de notificación de la STPS** (plataforma, correo o domicilio) ✘, para la revisión mensual.
6. **Si la nueva inscripción puede presentarse antes del vencimiento** cuando se perdió la ventana ✘.
7. **Días de la afirmativa ficta** (tres días hábiles o naturales) ◐.
8. Cerrados en este hilo: hilo 1, VII.1 (modalidades: la actualización está dentro del trámite; la ventana no cambió), VII.3 (criterio de D8, II.3) y VII.11 (umbral: toda la plantilla, II.6). VII.2 queda en parte (punto 3).

**Fuentes consultadas:** SIDOF, docFuente 5619148, 5717562 y 5790015; nota de PKF sobre el acuerdo de 03/02/2023; notas de ECIJA e IDC sobre el acuerdo de 2026; captura del padrón público aportada por el usuario (17/12/2026).
