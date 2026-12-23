# AXIA REPSE — F2. Contratos de servicios especializados

Especificación para programación · versión 1.8 · 23/12/2026 · Hilo «Redactar especificaciones para programación» de Axia REPSE; la mantiene el Cerebro (C-3). **Aprobaciones del usuario provisionales hasta su revisión final.**

**Fuentes:** corte F2 (`axia-repse/cortes/Corte - F2 Contratos.md`, VI, con las notas de Cerebro del 18, 19 y 20/12/2026); registro, D2, D5, D7, D8, F2-1 a F2-10 y F2-R (R1 a R7); F3-R (R1); respuestas de Axia Plataforma del 19/12/2026 (firma con dos firmantes). **Lee primero** `00-base-comun-axia-repse.md` y `F1-registro.md` (REPSE_ESTADO).

**Nota de Cerebro (21/12/2026, C-4), versión 1.1:** el modelo CS-1 se sustituye por el contrato base del usuario, adaptado y aprobado por él el 21/12/2026 (versión 4; correcciones aprobadas el mismo día, versión 5). Cambian las secciones 1.1, 1.2, 1.4, 3.1 a 3.3, 4 a 8 y 10 a 13 y el Impacto; las reglas, los estados y las decisiones F2-1 a F2-10 no cambian.

**Nota de Cerebro (21/12/2026, C-5), versión 1.3:** el usuario eliminó el Anexo REPSE de la prestadora (CS-2). El contrato que impone un Cliente se carga y se revisa, sin anexo; lo que le falte queda como faltante de contenido mínimo. Cambian 1.1, 1.3, 3 a 6, 8, 10.2, 10.3, los casos de prueba y el Impacto.

**Nota de Cerebro (21/12/2026, C-6), versión 1.4:** el usuario aprobó los convenios de prórroga (CS-3), modificatorio (CS-6, antes parte de CS-3) y de terminación (CS-5). Cambian 6.1, 10.2, los casos de prueba y el Impacto. Con esto quedan aprobados todos los textos de la prestadora.

**Nota de Cerebro (21/12/2026, C-7), versión 1.5:** Axia RH atendió sus encargos: se quitan las capturas provisionales de 1.4 y se agrega «Asignar personas». **Ningún texto del contrato ni de los convenios cambia.**

**Nota de Cerebro (21/12/2026, C-10), versión 1.6:** por decisión del usuario, la entrega «Cédula del SUA limitada» se ofrece al registrar el contrato; qué lleva y cuándo se envía, en F4, 4.5.

**Nota de Cerebro (21/12/2026, C-12), versión 1.7:** la lista del personal y la cédula limitada solo incluyen a quien autorizó su entrega (F4, 4.5); la pantalla lo avisa al marcarlas (1.2) y el Anexo C de CS-1 lo dice, con aprobación del usuario (10.1; versión 6 del modelo).

**Alcance:** el contrato de servicios u obras especializadas como **entidad única de la línea** (REPSE_CONTRATOS), en sus dos posiciones; las reglas de la posición Prestadora; el modelo de la Empresa y sus convenios (textos, sección 10). Las reglas propias de la posición Contratante (verificación del Proveedor, Anexo REPSE del contratante, visto bueno) están en `F3-contratante.md`, que usa esta misma entidad.

---

## 1. El contrato como entidad (REPSE_CONTRATOS)

### 1.1 Campos comunes a las dos posiciones

| Campo | Variable | Tipo | Validación |
|---|---|---|---|
| Posición | REPSE_CONTRATO_POSICION | Prestadora · Contratante | Obligatoria; Prestadora por omisión. No se cambia después de «En firma» |
| Contraparte | Cliente del catálogo de clientes REPSE (Prestadora) o REPSE_CONTRATO_PROVEEDOR del catálogo de proveedores (Contratante) | Selección | Obligatoria |
| Número | REPSE_CONTRATO_NUMERO | Texto | Único por Empresa; consecutivo propuesto (REPSE-aaaa-nnn), editable |
| Fecha | REPSE_CONTRATO_FECHA | Fecha | S: fecha de la última firma del ejemplar vigente |
| Vía | REPSE_CONTRATO_VIA | Prestadora: Modelo de la Empresa · Contrato de la contraparte. Contratante (F3): además, Contrato de la contraparte con Anexo REPSE del contratante | Obligatoria |
| Inicio y término | REPSE_CONTRATO_INICIO, REPSE_CONTRATO_FIN | Fecha | Ambas obligatorias; término posterior al inicio. Sin término no hay contrato (F2-6) |
| Objeto | REPSE_CONTRATO_OBJETO | Texto breve: en qué consisten los servicios | Obligatorio para generar CS-1 o CC-1 |
| Actividades y servicios | REPSE_CONTRATO_ACTIVIDADES | Lista, por servicio: descripción (REPSE_CONTRATO_SERVICIO_DESCRIPCION), actividad del aviso de la parte prestadora que lo ampara (REPSE_CONTRATO_SERVICIO_ACTIVIDAD) y precio (REPSE_CONTRATO_SERVICIO_PRECIO: importe y unidad, por ejemplo mensual, por evento o por hora) | Al menos una; el precio, obligatorio por servicio para generar CS-1 o CC-1. Prestadora: de REPSE_ACTIVIDADES del aviso vigente. Contratante: ligada a REPSE_PROVEEDOR_ACTIVIDADES (F3) |
| Lugares | REPSE_CONTRATO_LUGARES | Lista, por lugar: nombre (REPSE_CONTRATO_LUGAR_NOMBRE), tipo (REPSE_CONTRATO_LUGAR_TIPO: Instalación del Cliente · Centro del Prestador), domicilio (REPSE_CONTRATO_LUGAR_DOMICILIO, S: de CLIENTE_INSTALACION_* o del centro, sin recaptura) y número aproximado de personas (REPSE_CONTRATO_LUGAR_PERSONAS) | Al menos uno; número entero ≥ 0 por lugar |
| Personas | REPSE_CONTRATO_PERSONAS | S: suma de los lugares | > 0 |
| Modalidad de pago | REPSE_CONTRATO_MODALIDAD_PAGO | Por evento · Iguala · Mixto | Obligatoria, sin valor por omisión |
| Monto | REPSE_CONTRATO_MONTO | Moneda ($1,000.00) o texto con la forma de cálculo | **Obligatorio solo con Iguala o Mixto.** Con Por evento no se pide: la carátula dice «Conforme a los servicios efectivamente prestados en el mes» |
| Concepto de facturación | REPSE_CONTRATO_CONCEPTO_FACTURA | Texto | Obligatorio para generar CS-1 o CC-1 |
| Lugar de firma | REPSE_CONTRATO_LUGAR_FIRMA | Texto: ciudad y entidad | Obligatorio para generar CS-1 o CC-1 |
| Fecha del Anexo B | REPSE_CONTRATO_ANEXO_B_FECHA | Fecha | Obligatoria al generar el Anexo B; cada Anexo B actualizado (CS-4) lleva la suya |
| Cotización | REPSE_CONTRATO_COTIZACION | Archivo PDF | Opcional; se agrega al Anexo B, que prevalece si se contradicen |
| Verificación del objeto | REPSE_CONTRATO_VERIFICACION | Evento (sección 4) | Obligatoria para Vigente |
| Lista de revisión | REPSE_CONTRATO_REVISION | Evento (sección 5) | Obligatoria con vía de la contraparte |
| Documentos | REPSE_CONTRATO_DOCUMENTOS | Historial: ejemplares firmados por versión, convenios, cada versión del Anexo B, terminación (convenio o aviso con su constancia de entrega); cada uno con forma de firma y fecha | Ejemplar firmado por ambas partes para Vigente |
| Mecanismo de evidencia | REPSE_CONTRATO_EVIDENCIA | Lista: órdenes de servicio · reportes periódicos · actas de entrega-recepción · otro (texto) | Al menos uno |
| Factores de riesgo | REPSE_CONTRATO_FACTORES | Ver F5 | Al dar de alta el contrato |
| Origen del servicio | REPSE_CONTRATO_ORIGEN | Archivo y fecha | Obligatorio en Reforzado (F5) |
| Responsable | REPSE_CONTRATO_RESPONSABLE | Usuario | Opcional |
| Estado | REPSE_CONTRATO_ESTADO | S (sección 2) | — |

### 1.2 Campos propios de la posición Prestadora

| Campo | Variable | Tipo | Validación |
|---|---|---|---|
| Tercero en la ejecución (F2-4) | REPSE_CONTRATO_TERCERO | No · Sí, servicio distinto · Sí, mismo servicio | Obligatoria, sin valor por omisión |
| Entregas al Cliente (F2-8) | REPSE_CONTRATO_ENTREGAS | Legales (fijas, siempre) y contractuales marcadas una por una: opiniones de cumplimiento · acuses del ICSOE y del SISUB · lista del personal asignado · cédula del SUA limitada · otra (REPSE_CONTRATO_ENTREGA_OTRA, texto, con REPSE_CONTRATO_ENTREGA_OTRA_PERIODICIDAD: mensual, bimestral, a solicitud) | Periodicidad obligatoria si se marca «otra». «Cédula del SUA limitada»: contenido y condiciones de envío en F4, 4.5. Al marcar la lista o la cédula se muestra: «Solo incluirá a las personas que autoricen su entrega.» Junto a «otra» se muestra: «Si lleva datos de personas trabajadoras, solo puede incluir nombre, puesto, actividad y la identificación necesaria para el acceso.» |
| No contratación | REPSE_CONTRATO_NO_CONTRATACION | Sí/No | Por omisión Sí |
| Coordinador | REPSE_CONTRATO_COORDINADOR | Persona trabajadora de la Empresa | Persona activa con REPSE_APLICA = Sí |
| Responsable del servicio por el Cliente (da la conformidad mensual) | REPSE_CONTRATO_CONTACTO | Nombre, cargo y correo | Correo con formato |

### 1.3 Qué cambia por posición

| Tema | Prestadora | Contratante (detalle en F3) |
|---|---|---|
| Aviso cuyas actividades se citan | El de la Empresa (F1) | El del Proveedor (F3) |
| Verificación del objeto (F2-3) | Del Cliente | De la propia Empresa |
| Bloqueo por registro | REPSE_ESTADO de la Empresa (D5, D8) | REPSE_PROVEEDOR_ESTADO (F3-2) |
| Anexo REPSE | No existe (C-5) | Del contratante (F3) |
| Campos de 1.2 | Aplican | No aplican; en su lugar REPSE_CONTRATO_PROVEEDOR, REPSE_CONTRATO_PERSONAL_PROVEEDOR y REPSE_CONTRATO_AREA_USUARIA |
| Oficio de asignación (Axia RH) | Lee el contrato | No aplica |

### 1.4 Ficha del Cliente (catálogo de clientes REPSE)

Con Axia REPSE contratada, el Cliente se captura una sola vez en F2, dentro del catálogo de clientes REPSE de Axia RH (F2-9). Variables de Axia RH: CLIENTE_RAZON_SOCIAL, CLIENTE_RFC, CLIENTE_INSTALACION_* . Variables que Axia RH aceptó con estos nombres el 21/12/2026 (encargos F2-9 y C-4), solo con Axia REPSE contratada; se capturan en esta ficha y en Axia RH son de consulta:

| Variable | Tipo | Validación | Qué activa |
|---|---|---|---|
| CLIENTE_TIPO_PERSONA | Moral · Física | Obligatoria | Renglones de la carátula, declaraciones I.1, I.2 y I.5 y firmas |
| CLIENTE_DOMICILIO_FISCAL | Texto por campos | Obligatoria | Carátula |
| CLIENTE_REP_NOMBRE, CLIENTE_REP_CARACTER | Texto | Obligatorias con persona moral | Carátula y firmas |
| CLIENTE_ACTA_DATOS (**nueva, 21/12/2026**) | Texto: escritura, fecha, notaría y folio mercantil | Obligatoria con persona moral para generar CS-1 | Carátula, «Datos constitutivos» |
| CLIENTE_REP_PODER_DATOS (**nueva, 21/12/2026**) | Texto: escritura, fecha y notaría del poder | Obligatoria con persona moral para generar CS-1 | Carátula, renglón del representante |
| CLIENTE_CURP (**nueva, 21/12/2026**) | Texto, formato CURP | Obligatoria con persona física para generar CS-1 | Carátula, CURP |
| CLIENTE_TELEFONO (**nueva, 21/12/2026**) | Teléfono, 10 dígitos | Obligatoria para generar CS-1 | Carátula; notificaciones (cláusula Vigésima) |
| CLIENTE_CORREO_ENTREGAS | Correo | Obligatoria; formato de correo | Carátula; cláusulas 6.3 y 20.1; envíos de F1-5, F2-5, F4 |
| CLIENTE_OBJETO_SOCIAL, CLIENTE_ACTIVIDAD_PREPONDERANTE | Texto con fecha y archivo de la fuente | Obligatorias para la verificación F2-3 | REPSE_CONTRATO_VERIFICACION; la actividad preponderante, además, carátula |

**Datos de la Empresa que pide CS-1**, de Axia RH, que los aceptó con estos nombres el 21/12/2026. Vienen de la entrevista inicial; si faltan al generar el primer contrato, F2 los pide una sola vez y los guarda en las mismas variables:

| Variable | Tipo | Validación | Qué activa |
|---|---|---|---|
| PATRON_ACTA_DATOS (**nueva**) | Texto: escritura, fecha, notaría y folio mercantil | Obligatoria con persona moral para generar CS-1 | Carátula, «Datos constitutivos» |
| REP_PODER_DATOS (**nueva**; una por representante) | Texto: escritura, fecha y notaría del poder | Obligatoria con persona moral para generar CS-1 | Carátula, renglón del representante |
| PATRON_CUENTA_COBRO (**nueva**) | Banco, titular y CLABE de 18 dígitos | Obligatoria para generar CS-1 | Carátula, datos bancarios; cláusula 8.1 |

**Oficio de asignación de Axia RH** (F2-2, F2-9): elige un contrato en posición Prestadora; SERVICIO_CONTRATO_FECHA se calcula de REPSE_CONTRATO_NUMERO y REPSE_CONTRATO_FECHA; CLIENTE_ACTIVIDAD_REPSE se elige entre REPSE_CONTRATO_ACTIVIDADES; CLIENTE_DECLARACION_FECHA = REPSE_CONTRATO_FECHA. Aceptado por Axia RH el 21/12/2026.

**Asignar personas (C-7).** La pantalla del contrato tiene el botón «Asignar personas», que abre la asignación en lote de Axia RH con el contrato ya elegido. Llena ASIGNACION_CONTRATOS; F2 no guarda otra lista (F4, 7).

---

## 2. Estados (REPSE_CONTRATO_ESTADO)

| Estado | Cuándo | Efecto (posición Prestadora) |
|---|---|---|
| En preparación | Capturado, sin generar o sin cargar | Ninguno |
| En firma | Generado (vía a) o cargado (vía b) sin las firmas de ambas partes | Sin oficio de asignación; rojo «El servicio empieza sin contrato firmado» si llega el inicio |
| Firmado, por iniciar | Firmado por ambas partes y verificado, antes del inicio | Se puede generar el oficio con fecha de inicio igual o posterior al inicio del contrato |
| **Vigente** | Firmado por ambas partes; verificación F2-3 «No forma parte»; inicio llegado; término no vencido; contenido mínimo completo | Oficio de asignación permitido (con D5 y D8) |
| Con faltante de contenido mínimo | Vía de la contraparte, a la que le falta un renglón de ley o de disposiciones de la lista de revisión | Como Vigente, con rojo permanente y decisión del responsable en bitácora (F2-2) |
| Suspendido por registro | REPSE_ESTADO Vencido o Cancelado, o actividad del contrato dada de baja del registro | Sin oficios nuevos; tarea F2-5 |
| Vencido | Término sin prórroga | Sin oficios nuevos; tarea a Axia RH de reasignar (R6) |
| Terminado | Terminación anticipada documentada | Ídem |

- **Suspensión parcial:** si se da de baja una actividad y el contrato tiene otras, el contrato sigue Vigente y solo los servicios de esa actividad quedan suspendidos (marca por actividad; Axia RH no genera oficios con esa actividad). Si era la única, «Suspendido por registro».
- **Salida de «Suspendido por registro»:** al volver REPSE_ESTADO a Vigente o al registrarse la actualización que ampara la actividad, el contrato regresa a Vigente si sigue cumpliendo los requisitos; queda en bitácora.
- **REPSE_ESTADO = Vencido con renovación en trámite** no suspende: el contrato sigue Vigente con rojo (D8).

---

## 3. Validaciones, bloqueos y alertas

### 3.1 Bloqueos de generación (posición Prestadora)

No se genera el contrato (modelo de la Empresa), ni pasa a Vigente un contrato cargado (contrato de la contraparte), si:

| Causa | Mensaje |
|---|---|
| REPSE_ESTADO = Vencido o Cancelado (D5; no aplica con «Vencido con renovación en trámite», D8) | «No se puede generar: el registro REPSE está {{REPSE_ESTADO}}.» |
| Una actividad del contrato no está en el aviso vigente (D5) | «La actividad {{actividad}} no está en tu registro. Solicita la actualización en Registro.» con botón que abre un trámite de actualización en F1 |
| Verificación F2-3 con conclusión «Forma parte» | «No se puede generar: concluiste que el servicio forma parte del objeto o de la actividad preponderante del Cliente.» |
| No hay archivo del aviso vigente en Registro (REPSE_AVISO_ARCHIVO) o, con «Vencido con renovación en trámite», del acuse (REPSE_RENOVACION_ACUSE) | «Falta el aviso de registro. Cárgalo en Registro.» con botón a F1 |
| Falta un dato obligatorio para generar (1.1, 1.2 y 1.4) | Lista de los datos que faltan, cada uno con enlace a su campo |

**REPSE_CONTRATO_TERCERO = «Sí, mismo servicio» no bloquea** (decisión del usuario, F2-4): genera la alerta REPSE-PG-01 en el panel general y en el tablero de F2 mientras la respuesta no cambie. Al elegir esa opción se muestra una sola vez, con casilla de lectura, el texto de 3.3.

### 3.2 Requisitos para Vigente

Ejemplar firmado por ambas partes (sección 7) · verificación F2-3 registrada (sección 4) · término capturado · inicio llegado · lista de revisión sin faltantes de ley o disposiciones (vía de la contraparte) o, con faltantes, decisión del responsable que lleva a «Con faltante de contenido mínimo».

### 3.3 Texto de la alerta de tercero (F2-4)

> Indicaste que personas que no son trabajadoras de tu empresa ejecutarán el mismo servicio de este contrato. La ley prohíbe la subcontratación de personal (LFT 12 y 13) y prestar servicios con personal de otra empresa puede ser causa de cancelación del registro. Además, la cláusula de personal propio del contrato deja de ser exacta. La salida lícita es que el Cliente contrate directamente a esa otra empresa, o que tu empresa preste el servicio con personal propio. Esta alerta permanecerá en el panel general mientras la respuesta no cambie.

Con «Sí, servicio distinto»: el tercero se da de alta en el catálogo de proveedores (F3) y se crea su contrato en posición Contratante en «En preparación»; el contrato incluye la cláusula 3.7 (CS-1).

### 3.4 Alertas

| Alerta | Color | Cuándo |
|---|---|---|
| Inicio sin firmas | Rojo | Hoy ≥ inicio y estado En firma |
| Término próximo | Amarillo / rojo | TERMINO_AMARILLO / TERMINO_ROJO días antes del término, sin convenio de prórroga firmado |
| Personas fuera del margen | Amarillo; rojo si dura más de MARGEN_ROJO_MESES | Personas con renglón vigente hoy en ese lugar (ASIGNACION_CONTRATOS, Axia RH) se apartan del Anexo B más de REPSE_MARGEN_PERSONAS. Propone generar el Anexo B actualizado (F2-7) |
| Verificación del Cliente antigua | Amarillo | Más de VERIFICACION_CLIENTE_MESES sin repetirse |
| Aviso F2-5 pendiente | Rojo con cuenta regresiva | Desde la notificación de cancelación, negativa o baja de actividad hasta confirmar el envío |
| Renovación en trámite | Rojo | REPSE_ESTADO = Vencido con renovación en trámite, en todos los contratos Vigentes |
| Tercero en el mismo servicio | Rojo en el panel general | Sección 3.1 |
| Con faltante de contenido mínimo | Rojo permanente | Mientras dure el estado |

---

## 4. Verificación del objeto y la actividad preponderante (F2-3)

Evento REPSE_CONTRATO_VERIFICACION, uno o más por contrato.

| Campo | Tipo | Validación |
|---|---|---|
| Fuente | Constancia de situación fiscal del Cliente (actividades y porcentajes) y objeto social (acta), cada una con archivo y fecha | Al menos una con archivo y fecha |
| Declaración del Cliente | S: declaraciones I.5 y I.6 de CS-1. Con contrato de la contraparte, la que ese contrato contenga (sección 5, renglón 9) | — |
| Coincidencia | ¿Alguna actividad del contrato aparece en el objeto o en las actividades del Cliente? Sí · No | Obligatoria |
| Análisis | Texto del responsable | Obligatorio si hay coincidencia |
| Conclusión | No forma parte · Forma parte | Obligatoria |
| Quién y cuándo | B | — |

- **Se repite** en cada prórroga y cuando el Cliente avise un cambio de objeto o de actividad (declaración I.6 de CS-1). El convenio de prórroga no se genera sin una verificación nueva.
- **Con «Forma parte»** el contrato no pasa a Vigente; si estaba Vigente, tarea «Suspende y termina el contrato» (E9 del corte) y estado Terminado al cargar la terminación.
- **[DEPENDE corte F2, VII.5]** El sistema no calcula la actividad preponderante: registra ambas fuentes y decide el análisis del responsable.

---

## 5. Lista de revisión de la vía de la contraparte (REPSE_CONTRATO_REVISION)

Manual (D4), con resultado por renglón (Cumple · No cumple · No aplica), quién y cuándo.

| # | Renglón | Capa | Si no cumple |
|---|---|---|---|
| 1 | Objeto de los servicios | Ley | Faltante de contenido mínimo |
| 2 | Número aproximado de personas | Ley | Ídem |
| 3 | Registro: Folio REPSE, número y fecha del aviso, actividad | Disposiciones | Ídem |
| 4 | Identificación del Cliente | Inspección | Ídem |
| 5 | Domicilios de prestación | Inspección | Ídem |
| 6 | Vigencia con inicio y término | Inspección | Ídem |
| 7 | Todos los objetos del contrato con su actividad | Inspección | Ídem |
| 8 | Firma de ambas partes | Inspección | Sin firma no hay Vigente |
| 9 | Declaración del Cliente sobre su objeto y actividad preponderante | Recomendable | Observación en el contrato; no cambia su estado |
| 10 | Entregas documentales | Recomendable | Ídem |
| 11 | Datos personales | Recomendable | Ídem |
| 12 | Aviso de cancelación | Recomendable | Ídem |

Un «No cumple» en los renglones 1 a 7 obliga al responsable a decidir, con nota en bitácora: pedir al Cliente que complete su contrato antes de iniciar, o continuar en «Con faltante de contenido mínimo». El contrato sale de ese estado cuando se carga el contrato corregido, o el convenio que agrega lo que faltaba, y el renglón pasa a «Cumple».

**Contratos anteriores a la contratación de la línea** entran por la vía de la contraparte (F2-1): se cargan el ejemplar firmado y sus convenios, y se aplica la lista.

---

## 6. Convenios y aviso pactado

### 6.1 Convenios que genera la plataforma

| Documento | Cuándo | Efecto |
|---|---|---|
| CS-3 Convenio de prórroga | Antes del término | Nuevo REPSE_CONTRATO_FIN; exige verificación F2-3 nueva. Entra a la lista del aviso de actualización del ICSOE (F4) |
| CS-6 Convenio modificatorio | Para cambiar servicios, precio, lugares o personal durante la vigencia | Valores nuevos desde la fecha en que surte efectos; no cambia el término. Si cambian los servicios, exige verificación F2-3 nueva y entra a la lista del aviso de actualización del ICSOE (F4) |
| CS-4 Anexo B actualizado | Alerta de personas fuera del margen, o a petición | Sustituye al Anexo B anterior desde su firma |
| CS-5 Convenio de terminación | Terminación anticipada convenida por las partes. La terminación por aviso de una sola parte no lo necesita (10.2) | Estado Terminado; tarea de reasignar (R6) |

La prórroga automática no existe: la continuación del servicio después del término deja el contrato Vencido (cláusula 9.3 de CS-1).

### 6.2 Aviso pactado de cancelación, negativa o baja de actividad (F2-5)

- **Disparador:** REPSE_ESTADO pasa a Cancelado (por negativa o cancelación notificada), o se resuelve una actualización que da de baja una actividad del contrato.
- **Plazo:** AVISO_CANCELACION_CONTRAPARTE desde la fecha de notificación (contractual).
- **Lista:** contratos en posición Prestadora no Vencidos ni Terminados cuyo texto obliga al aviso (cláusula 11.4 de CS-1, o contrato de la contraparte con «Cumple» en el renglón 12 de la sección 5). Los demás aparecen marcados «Sin obligación pactada»: el responsable decide (F1-6).
- **Envío:** correo preparado a CLIENTE_CORREO_ENTREGAS; el responsable confirma; acuse en bitácora. Nunca automático.
- **No se avisa el inicio del procedimiento de cancelación.**

Texto del correo (sin marca):

> Asunto: Aviso conforme a la cláusula de registro del contrato {{REPSE_CONTRATO_NUMERO}}
>
> [SI vía = Modelo de la Empresa]Conforme a la cláusula 11.4 de nuestro contrato[FIN SI][SI vía = Contrato de la contraparte]En relación con nuestro contrato[FIN SI] {{REPSE_CONTRATO_NUMERO}}, le informamos que el {{fecha de notificación}} la Secretaría del Trabajo y Previsión Social nos notificó [SI cancelación]la cancelación de nuestro registro[FIN SI][SI negativa]la negativa de la renovación de nuestro registro[FIN SI][SI baja]la baja de la actividad «{{actividad}}» de nuestro registro[FIN SI]. Desde esa fecha queda suspendida la prestación de [SI baja]los servicios correspondientes a esa actividad[FIN SI][SI no baja]los servicios[FIN SI], en los términos del contrato. Le informaremos cualquier cambio.
>
> {{PATRON_RAZON_SOCIAL}}

### 6.3 Aviso del Cliente sobre su objeto

Cuando el Cliente avisa un cambio (declaración I.6 de CS-1, o por cualquier medio si el contrato es de la contraparte), el responsable lo registra en el contrato (fecha y archivo) y se abre una verificación F2-3 nueva.

---

## 7. Firma

- **Por omisión, autógrafa:** la Empresa imprime, recaba las firmas y carga el escaneo del ejemplar firmado por ambas partes; marca «Firmado por ambas partes» con la fecha de la última firma.
- **e.firma por enlace** del firmante externo (F2-10): disponible cuando exista la firma con varios firmantes en la plataforma. **[DEPENDE PLATAFORMA: firma con varios firmantes]** Mientras tanto, el documento con dos firmantes va en papel con carga del escaneo.
- **La cláusula 32.1 y el párrafo final de CS-1 se imprimen según la forma de firma** (la que se registra en REPSE_CONTRATO_DOCUMENTOS). Mientras no exista la firma con varios firmantes, siempre sale el texto de firma autógrafa.
- La Empresa firma por su representante legal (REP_NOMBRE, REP_CARACTER).
- Cada versión firmada se conserva en REPSE_CONTRATO_DOCUMENTOS; no se reemplaza.

---

## 8. Efectos en otras funciones y líneas

| Destino | Qué lee o recibe |
|---|---|
| Axia RH, oficio de asignación | REPSE_CONTRATO_ESTADO (Vigente o Firmado, por iniciar), actividades, número y fecha (F2-2, F2-9). Con lugar Empresa, la asignación a un contrato no vigente queda en rojo, sin bloqueo |
| Axia RH, reasignación | Tarea «Reasigna al personal del contrato {{n}}» al quedar Vencido, Terminado o Suspendido por registro (R6) |
| F1 | Clientes con contrato para el aviso de renovación (F1-5) |
| F3 | Entidad, estados y documentos en posición Contratante; alta del tercero de «servicio distinto» |
| F4 | Contratos, fechas, actividades, personas, monto, entregas, correo; convenios del cuatrimestre para el aviso de actualización |
| F5 | Contrato, evidencia pactada, coordinador, contacto, factores, nivel |
| F6 | Contratos, versiones, Anexo B vigente, verificación (indicadores 4, 10, 14, 16) |
| Axia NOMs | Reglas de seguridad del Cliente (Anexo D) para la NOM-019 y la NOM-017 en instalaciones de clientes; accidentes: cláusula 12.1.8 de CS-1 |

---

## 9. Datos personales y accesos

El contrato no contiene datos de personas trabajadoras salvo el nombre del coordinador. Contiene datos bancarios de la Empresa (PATRON_CUENTA_COBRO) y, si una parte es persona física, su CURP: van solo en la carátula y no se copian a correos ni a otros documentos. Captura: REPSE_RESPONSABLE, Administrador, Consultoría y quien tenga el módulo habilitado. La decisión de continuar con faltante de contenido mínimo y la conclusión de la verificación las registra solo REPSE_RESPONSABLE, el Administrador o Consultoría.

---

## 10. Textos

*Nota de Cerebro (21/12/2026, C-4): el usuario desechó el CS-1 de la versión 1.0 y aprobó como modelo de la prestadora su propio contrato base adaptado (versión 4, 21/12/2026). 10.1 lo transcribe completo. El mismo día aprobó tres correcciones: 5.1.3 remite a la CARÁTULA, 32.1 (y el párrafo final) admite la firma electrónica avanzada y se corrigen erratas en II.1, 5.1.3, 8.2, 9.2 y 23.1. El archivo de origen es `axia-repse/Contrato de servicios especializados v7 - limpio.docx` de los archivos del proyecto (la versión 6 agregó el párrafo final del Anexo C, C-12; la 7 solo justifica los datos de las tablas, con el mismo texto, C-19). 10.2 se ajusta a él; 10.3 se eliminó (C-5). El texto anterior queda en el historial del repositorio.*

Arial; sin marca AEXIS ni AXIA; genéricos, sin giros. Los plazos contractuales son del contrato y quedan fijos en el texto. En los textos de esta sección, «EL PRESTADOR» es la Empresa y «EL CLIENTE» es el Cliente: es la denominación del contrato del usuario y se conserva.

**Reglas de composición**

- **Las marcas** `[SI …] … [FIN SI]` y `[POR CADA …] … [FIN POR CADA …]` nunca se imprimen. `[POR CADA …]` repite el renglón de la tabla por cada elemento de la lista.
- **Numeración fija.** Lo que no se imprime por una condición (cláusulas 3.7 y 15.2, incisos 5.1.1 a 5.1.3, declaración I.2, Anexo C) se omite con su número; lo demás conserva el suyo, porque las remisiones internas (por ejemplo, 19.4 a la declaración I.6) dependen de él. Los números de las declaraciones se escriben como texto, no como lista automática.
- **Renglones de la carátula:** los que tienen condición se omiten completos, con su rótulo, cuando no se cumple.
- **Fecha de firma:** al generar el ejemplar, el renglón se imprime en blanco para llenarse al firmar; REPSE_CONTRATO_FECHA se registra después, con la fecha de la última firma (1.1).

### 10.1 CS-1 Contrato de prestación de servicios especializados (modelo de la Empresa, posición Prestadora)

Orden: carátula con firmas · antecedentes · declaraciones I a III · cláusulas PRIMERA a TRIGÉSIMA SEGUNDA · firmas · Anexos A a D.

#### Carátula

**CARÁTULA DEL CONTRATO DE PRESTACIÓN DE SERVICIOS ESPECIALIZADOS**

| Bloque | Renglón | Contenido |
|---|---|---|
| **DATOS DE IDENTIFICACIÓN DEL PRESTADOR** | Denominación/Nombre del PRESTADOR | {{PATRON_RAZON_SOCIAL}} |
| | [SI PATRON_TIPO_PERSONA = Moral]Datos constitutivos | {{PATRON_ACTA_DATOS}}[FIN SI] |
| | [SI PATRON_TIPO_PERSONA = Moral]Representante legal/Apoderado | {{REP_NOMBRE}}, {{REP_CARACTER}}, {{REP_PODER_DATOS}}[FIN SI] |
| | Domicilio fiscal | {{PATRON_DOMICILIO}} |
| | [SI PATRON_TIPO_PERSONA = Física]CURP | {{PATRON_CURP}}[FIN SI] |
| | RFC | {{PATRON_RFC}} |
| | Actividad económica preponderante | {{PATRON_ACTIVIDAD}} |
| | Datos Bancarios del PRESTADOR | {{PATRON_CUENTA_COBRO}} |
| | Teléfono · Correo electrónico | {{PATRON_TELEFONO}} · {{PATRON_CORREO}} |
| **REGISTRO REPSE DEL PRESTADOR** | Folio REPSE | {{REPSE_FOLIO}} |
| | Aviso de registro | {{REPSE_AVISO_NUMERO}}, de fecha {{REPSE_AVISO_FECHA}} |
| | Vigencia del registro | [SI REPSE_ESTADO = Vigente]Hasta el {{REPSE_VIGENCIA}}[FIN SI][SI REPSE_ESTADO = Vencido con renovación en trámite]Concluyó el {{REPSE_VIGENCIA}}; renovación presentada en tiempo el {{REPSE_RENOVACION_FECHA}}, folio de ingreso {{REPSE_RENOVACION_FOLIO}}, en trámite[FIN SI] |
| **DATOS DE IDENTIFICACIÓN DEL CLIENTE** | Denominación/Nombre del CLIENTE | {{CLIENTE_RAZON_SOCIAL}} |
| | [SI CLIENTE_TIPO_PERSONA = Moral]Datos constitutivos | {{CLIENTE_ACTA_DATOS}}[FIN SI] |
| | [SI CLIENTE_TIPO_PERSONA = Moral]Representante legal/Apoderado | {{CLIENTE_REP_NOMBRE}}, {{CLIENTE_REP_CARACTER}}, {{CLIENTE_REP_PODER_DATOS}}[FIN SI] |
| | Domicilio fiscal | {{CLIENTE_DOMICILIO_FISCAL}} |
| | [SI CLIENTE_TIPO_PERSONA = Física]CURP | {{CLIENTE_CURP}}[FIN SI] |
| | RFC | {{CLIENTE_RFC}} |
| | Actividad económica preponderante | {{CLIENTE_ACTIVIDAD_PREPONDERANTE}} |
| | Teléfono · Correo electrónico | {{CLIENTE_TELEFONO}} · {{CLIENTE_CORREO_ENTREGAS}} |
| **DEL CONTRATO** | Folio del contrato | {{REPSE_CONTRATO_NUMERO}} |
| | Objeto | Prestación de los servicios especializados consistentes en {{REPSE_CONTRATO_OBJETO}}, los cuales están descritos en el Anexo B |
| | Concepto (s) de facturación | {{REPSE_CONTRATO_CONCEPTO_FACTURA}} |
| | Monto de Honorarios | Modalidad: {{REPSE_CONTRATO_MODALIDAD_PAGO}}. [SI REPSE_CONTRATO_MODALIDAD_PAGO = Por evento]Conforme a los servicios efectivamente prestados en el mes[FIN SI][SI REPSE_CONTRATO_MODALIDAD_PAGO = Iguala o Mixto]{{REPSE_CONTRATO_MONTO}}, más el impuesto al valor agregado[FIN SI] |
| | Personal estimado | Aproximadamente {{REPSE_CONTRATO_PERSONAS}} personas trabajadoras del PRESTADOR, distribuidas por lugar en el Anexo B |
| | Lugares de prestación | Los señalados en el Anexo B |
| | Coordinador del PRESTADOR | {{REPSE_CONTRATO_COORDINADOR}} |
| | Responsable del servicio por el CLIENTE | {{REPSE_CONTRATO_CONTACTO}} |
| | Soporte del informe mensual | {{REPSE_CONTRATO_EVIDENCIA}} |
| | Vigencia | Del {{REPSE_CONTRATO_INICIO}} al {{REPSE_CONTRATO_FIN}} |
| | Fecha de firma | {{REPSE_CONTRATO_FECHA}} |
| | Lugar de firma | {{REPSE_CONTRATO_LUGAR_FIRMA}} |

Vigencia, fecha y lugar de firma son siempre los últimos renglones. Debajo va el **bloque de firmas**, que se repite al final del clausulado:

| Firma | Firma |
|---|---|
| {{CLIENTE_RAZON_SOCIAL}} | {{PATRON_RAZON_SOCIAL}} |
| [SI CLIENTE_TIPO_PERSONA = Moral]A través de quien le representa, {{CLIENTE_REP_NOMBRE}}[FIN SI] | [SI PATRON_TIPO_PERSONA = Moral]A través de quien le representa, {{REP_NOMBRE}}[FIN SI] |
| EL CLIENTE | EL PRESTADOR |

#### Antecedentes, declaraciones y cláusulas

> CONTRATO DE PRESTACIÓN DE SERVICIOS ESPECIALIZADOS QUE CELEBRAN POR UNA PARTE EL PRESTADOR DE SERVICIOS Y POR OTRA EL CLIENTE Y EN SU CONJUNTO LAS PARTES CUYOS DATOS DE IDENTIFICACIÓN SE ENCUENTRAN DEBIDAMENTE DESCRITOS EN LA CARÁTULA DEL PRESENTE CONTRATO, OBLIGÁNDOSE EN LOS TÉRMINOS DE LOS SIGUIENTES
>
> **ANTECEDENTES**
>
> I. Que EL PRESTADOR DE SERVICIOS tiene como actividad principal la señalada en la carátula del contrato y cuenta con la estructura operativa suficiente para garantizar la ejecución de los servicios en los términos ahora pactados.
>
> II. Que EL CLIENTE tiene como actividad principal la señalada en la carátula del contrato y en razón de ello, requiere de los servicios del PRESTADOR DE SERVICIOS.
>
> III. Que después de diversas negociaciones, LAS PARTES acordaron celebrar el presente CONTRATO en los términos de las siguientes:
>
> **DECLARACIONES**
>
> I. Manifiesta EL CLIENTE[SI CLIENTE_TIPO_PERSONA = Moral], a través de quien le representa,[FIN SI] que:
>
> 1. [SI CLIENTE_TIPO_PERSONA = Moral]Se encuentra debidamente constituida de conformidad con la información establecida en el apartado de datos de identificación del CLIENTE.[FIN SI][SI CLIENTE_TIPO_PERSONA = Física]Es una persona física con actividad empresarial.[FIN SI]
>
> 2. [SI CLIENTE_TIPO_PERSONA = Moral]Su representante cuenta con las facultades suficientes para la celebración del presente.[FIN SI]
>
> 3. Para todos los efectos del presente CONTRATO, cuenta con los datos de contacto establecidos en el apartado de datos de identificación del CLIENTE.
>
> 4. Tiene la voluntad de celebrar el presente instrumento, con la finalidad de contratar los servicios especializados del PRESTADOR.
>
> 5. Los servicios que contrata no forman parte de [SI CLIENTE_TIPO_PERSONA = Moral]su objeto social[FIN SI][SI CLIENTE_TIPO_PERSONA = Física]las actividades económicas que tiene registradas ante el Servicio de Administración Tributaria[FIN SI] ni de su actividad económica preponderante.
>
> 6. Avisará por escrito al PRESTADOR cualquier modificación de su objeto social o de su actividad económica preponderante dentro de los diez días hábiles siguientes a que ocurra, para que LAS PARTES revisen si los servicios pueden continuar.
>
> II. Manifiesta EL PRESTADOR[SI PATRON_TIPO_PERSONA = Moral], a través de quien le representa,[FIN SI] que:
>
> 1. Es [SI PATRON_TIPO_PERSONA = Moral]una sociedad legalmente constituida, cuyo objeto social comprende los servicios materia de este CONTRATO,[FIN SI][SI PATRON_TIPO_PERSONA = Física]una persona física con actividad empresarial que comprende los servicios materia de este CONTRATO,[FIN SI] que cuenta con elementos propios y suficientes y con la capacidad profesional necesaria para ejecutar y/o cumplir las actividades y servicios especializados objeto del presente contrato, por lo que está en condiciones de obligarse en este contrato para prestar sus servicios al CLIENTE.
>
> 2. Se identifica debidamente con los datos de identificación establecidos en el apartado de datos generales del PRESTADOR.
>
> 3. Cuenta con el registro de prestadora de servicios especializados señalado en la carátula, y los servicios objeto del presente CONTRATO corresponden a las actividades registradas que constan en su aviso de registro, que se agrega como Anexo A.
>
> 4. Se encuentra al corriente en el cumplimiento de sus obligaciones fiscales y de seguridad social.
>
> 5. Para todos los efectos del presente CONTRATO, cuenta con los datos de contacto establecidos en el apartado de datos de identificación del PRESTADOR.
>
> 6. Que sus servicios especializados los presta a toda persona que lo solicite, por lo que manifiesta que cuenta con los conocimientos y la experiencia necesaria para realizar de forma independiente los servicios establecidos en el presente CONTRATO.
>
> 7. Tiene voluntad de celebrar el presente CONTRATO, con la finalidad de prestar sus servicios especializados al CLIENTE.
>
> III. Manifiestan ambas PARTES que:
>
> Cuentan con la capacidad legal suficiente y la voluntad necesaria para obligarse en los términos de este CONTRATO. Se reconocen mutuamente la personalidad con la que comparecen, manifestando que suscriben el presente documento de forma libre y plena, sin que exista circunstancia alguna que afecte su validez. Asimismo, acuerdan que este acto se rige por los principios de buena fe y las disposiciones legales que resulten aplicables según la naturaleza de su relación, aceptando los alcances aquí establecidos de conformidad con la normativa vigente.
>
> **CLÁUSULAS**
>
> **PRIMERA. CONSENTIMIENTO.**
>
> 1.1 En este acto LAS PARTES emiten su consentimiento para obligarse entre sí a los acuerdos que emanan del objeto de este CONTRATO, aceptando que de los mismos derivan derechos y obligaciones para ambas PARTES, mismos que se comprometen a cumplir y respetar.
>
> **SEGUNDA. CARÁTULA.**
>
> 2.1 LAS PARTES reconocen que la información contenida en la CARÁTULA anexa es fidedigna y acuerdan que será vinculante al presente CONTRATO.
>
> 2.2. Forman parte del presente CONTRATO los siguientes anexos: Anexo A, Aviso de registro REPSE del PRESTADOR; Anexo B, Descripción de los servicios;[SI REPSE_CONTRATO_ENTREGAS incluye alguna contractual] Anexo C, Documentación adicional;[FIN SI] y Anexo D, Reglas de seguridad y salud del CLIENTE.
>
> **TERCERA. OBJETO.**
>
> 3.1. La celebración del presente CONTRATO tiene por objetivo la prestación, por parte del PRESTADOR al CLIENTE, de los servicios especializados consistentes en {{REPSE_CONTRATO_OBJETO}}, señalados en la CARÁTULA y descritos en el Anexo B.
>
> 3.2. Los servicios por ejecutar serán los establecidos de manera expresa en el anexo correspondiente a la propuesta de servicios emitida por EL PRESTADOR debidamente identificado por las partes como Anexo B, en el que se identifica, para cada servicio, la actividad registrada que lo ampara, el lugar de prestación y el número aproximado de personas trabajadoras. Dicho anexo definirá el contenido y los límites de la prestación del servicio, obligándose los intervinientes a sujetarse a lo ahí estipulado conforme a la naturaleza de los servicios.
>
> 3.3. Para la correcta ejecución de dichos servicios, EL PRESTADOR podrá llevarlos a cabo de forma presencial dentro de las instalaciones del CLIENTE o en los lugares que este designe y que se señalen en el Anexo B, así como de manera remota, según las necesidades que se le soliciten y requieran, sin que ello implique subordinación, dependencia económica o vínculo laboral de ningún tipo.
>
> 3.4. EL PRESTADOR no prestará servicios distintos de los descritos en el Anexo B ni actividades que no estén amparadas por su registro, y EL CLIENTE no los solicitará.
>
> 3.5. En la prestación de los servicios participará aproximadamente el número de personas trabajadoras del PRESTADOR señalado en la CARÁTULA, distribuidas por lugar de prestación como se indica en el Anexo B. Cuando la estimación cambie de forma relevante, LAS PARTES firmarán un Anexo B actualizado, que sustituirá al anterior.
>
> 3.6. El personal que participe en la prestación de los servicios es contratado, dirigido, supervisado y pagado exclusivamente por EL PRESTADOR. EL CLIENTE comunicará sus requerimientos al coordinador designado por EL PRESTADOR en la CARÁTULA y no dará instrucciones directas a ese personal. EL PRESTADOR identificará plenamente a su personal mientras se encuentre en las instalaciones del CLIENTE, mediante gafete o credencial con su imagen, su nombre y el nombre del PRESTADOR.
>
> [SI REPSE_CONTRATO_TERCERO = Sí, servicio distinto]3.7. EL PRESTADOR podrá apoyarse en terceros únicamente para servicios distintos de los que constituyen el objeto de este CONTRATO, que no formen parte de su objeto social ni de su actividad económica preponderante, y verificará que cuenten con registro vigente para la actividad que presten.[FIN SI]
>
> **CUARTA. CONDICIONES ACTUALES DE LA EMPRESA.**
>
> 4.1. Los servicios especializados contratados mediante el presente CONTRATO son con base en las condiciones actuales de la empresa, de acuerdo con la información compartida por EL CLIENTE al PRESTADOR, por lo que cualquier variación de sus condiciones podrán resultar a la modificación de los honorarios o la reestructura de la vigencia.
>
> **QUINTA. HONORARIOS.**
>
> 5.1. LAS PARTES acuerdan que, debido a la identificación de las necesidades del CLIENTE, conforme a los diversos servicios especializados que brinda EL PRESTADOR, la forma en la que se generarán los honorarios que resulten por los servicios brindados durante el mes facturado será conforme a la modalidad señalada en la CARÁTULA:
>
> [SI REPSE_CONTRATO_MODALIDAD_PAGO = Por evento]5.1.1. POR EVENTO: EL CLIENTE pagará mensualmente el monto que resulte del conjunto de servicios efectivamente recibidos o ejecutados a petición de éste, objeto del mes facturado. Señalado lo anterior, LAS PARTES reconocen que no existirá límite en el número de servicios que pueda solicitar EL CLIENTE toda vez que serán debido a las necesidades de este, lo anterior, siempre y cuando EL PRESTADOR cuente con las herramientas necesarias para el otorgamiento del número de servicios que requiera EL CLIENTE.[FIN SI]
>
> [SI REPSE_CONTRATO_MODALIDAD_PAGO = Iguala]5.1.2. IGUALA: LAS PARTES convienen en que EL CLIENTE podrá pagar al PRESTADOR a cambio de sus servicios especializados, una iguala mensual por la cantidad establecida en la carátula del presente contrato, más el Impuesto al Valor Agregado.[FIN SI]
>
> [SI REPSE_CONTRATO_MODALIDAD_PAGO = Mixto]5.1.3 MIXTO: Corresponden a esta calidad, los honorarios que sean pagados en modalidad de IGUALA y POR EVENTO, o bien, en caso de que EL CLIENTE esté pagando honorarios en calidad IGUALA y con ella no se cubra la totalidad de los servicios brindados mensualmente por EL PRESTADOR, los servicios excedentes serán facturados de manera independiente, mismos que deberá pagar EL CLIENTE, sumado al monto señalado en la CARÁTULA.[FIN SI]
>
> 5.2. Por lo anterior, aceptan LAS PARTES que, en caso de que EL PRESTADOR desarrolle actividades adicionales a las pactadas en el objeto del presente CONTRATO, las mismas generarán la obligación del CLIENTE de pagar la cantidad que resulte por honorarios de dichos servicios, adicional a la iguala mensual que corresponda los cuales serán facturados de manera extraordinaria.
>
> **SEXTA. FACTURACIÓN Y DOCUMENTACIÓN PERIÓDICA.**
>
> 6.1. Acuerdan LAS PARTES que la facturación de los servicios objeto del presente contrato podrá ser emitida bajo el concepto señalado en LA CARÁTULA o por cualquier otro que resulte aplicable, de conformidad con los servicios facturados que hayan sido brindados por EL PRESTADOR.
>
> 6.2. EL PRESTADOR emitirá un comprobante fiscal digital por cada periodo de servicio, que identificará este CONTRATO y el periodo que ampara.
>
> 6.3. EL PRESTADOR entregará al CLIENTE la documentación que exigen las disposiciones fiscales para la deducción y el acreditamiento de los pagos por estos servicios, en los plazos que esas disposiciones establecen,[SI REPSE_CONTRATO_ENTREGAS incluye alguna contractual] así como la documentación adicional que se indica en el Anexo C, con la periodicidad que ahí se señala,[FIN SI] mediante correo electrónico dirigido a la dirección del CLIENTE señalada en la CARÁTULA o a la que este designe por escrito. El registro del envío hará prueba de la entrega.
>
> 6.4. EL CLIENTE informará al PRESTADOR la fecha de cada pago dentro de los cinco días hábiles siguientes a que lo realice, o le enviará el comprobante.
>
> **SÉPTIMA. AJUSTE EN LOS HONORARIOS.**
>
> 7.1. LAS PARTES acuerdan que los honorarios antes señalados no son limitativos para el caso que por así necesitarlo EL CLIENTE requiera servicios adicionales o extraordinarios durante el periodo señalado, mismos que deberán ser cubiertos previo acuerdo de LAS PARTES y sujetándose a los términos y condiciones que se pactan en el presente contrato. Dicho lo anterior y bajo el supuesto que EL CLIENTE no requiera la totalidad de los servicios especializados acordados el precio pactado podrá ser disminuido y reflejado en la factura de honorarios que para tal efecto expida EL PRESTADOR previo acuerdo de LAS PARTES.
>
> **OCTAVA. FORMA DE PAGO.**
>
> 8.1. EL CLIENTE realizará el pago de los honorarios establecidos, mediante transferencia electrónica personalizada o depósito bancario a nombre del PRESTADOR, en la cuenta que este le indique.
>
> 8.2. EL CLIENTE acepta expresamente que los honorarios señalados no contemplan los gastos a terceros, que a manera de ejemplo se mencionan: el pago de derechos gubernamentales, viáticos, transporte u otros conceptos que requiera en la ejecución de sus servicios EL PRESTADOR.
>
> 8.3. EL CLIENTE pagará cada comprobante en el plazo que LAS PARTES acuerden por escrito y, a falta de acuerdo, dentro de los treinta días naturales siguientes a su recepción.
>
> **NOVENA. VIGENCIA.**
>
> 9.1. LAS PARTES manifiestan que la vigencia del presente CONTRATO será la señalada en la carátula del presente.
>
> 9.2. El presente CONTRATO podrá darse por terminado a voluntad de cualquiera de los contratantes, previo aviso que dé al otro con 30 días hábiles de anticipación, con el propósito de que durante ese lapso exista la posibilidad de que EL PRESTADOR, haga la devolución de los documentos que del CLIENTE tenga en su tutela, así como, que EL CLIENTE tenga oportunidad de celebrar un nuevo contrato con otro prestador. Este derecho lo gozará EL CLIENTE una vez concluido el periodo mencionado en esta cláusula.
>
> 9.3. El presente CONTRATO solo podrá prorrogarse mediante convenio por escrito firmado por LAS PARTES antes de su término. La continuación de los servicios después del término no implica prórroga.
>
> **DÉCIMA. INFORME DE ACTIVIDADES.**
>
> 10.1. Con la finalidad de que EL CLIENTE tenga conocimiento del estatus de avance de cada servicio especializado brindado resultante del presente contrato, EL PRESTADOR le emitirá un informe mensual, mismo que podrá ser presentado mediante reunión presencial, virtual o a través del envío del mismo vía correo electrónico o bien, a través de cualquier otra plataforma digital que resulte factible.
>
> 10.2. Con el objetivo de salvaguardar la información confidencial del CLIENTE, este deberá informar al PRESTADOR, a través de los medios establecidos en la Cláusula Vigésima del presente CONTRATO, las personas que estarán autorizadas para conocer dichos informes.
>
> 10.3. [SI REPSE_CONTRATO_EVIDENCIA incluye «órdenes de servicio»]EL CLIENTE solicitará los servicios mediante órdenes de servicio por escrito dirigidas al coordinador designado por EL PRESTADOR en la CARÁTULA. [FIN SI]El informe mensual constará por escrito, se acompañará del soporte señalado en la CARÁTULA y se entregará a más tardar el quinto día hábil del mes siguiente.
>
> 10.4. EL CLIENTE, por conducto del responsable del servicio que designó en la CARÁTULA, manifestará por escrito su conformidad o sus observaciones dentro de los diez días hábiles siguientes a la recepción del informe; si no lo hace, los servicios se tendrán por aceptados para efectos de facturación y pago. Las observaciones no suspenderán el pago de los servicios no observados. Cada parte conservará esa documentación durante el plazo que exijan las disposiciones fiscales.
>
> **DÉCIMA PRIMERA. OBLIGACIONES DEL PRESTADOR.**
>
> 11.1. Acepta expresamente que durante la vigencia del presente instrumento se encontrará obligado a lo siguiente:
>
> 11.1.1. Cumplir con los servicios especializados conforme a lo estipulado en la cláusula tercera del presente instrumento.
>
> 11.1.2. Se obliga a no ceder los derechos derivados del presente instrumento sin la previa autorización por escrito del CLIENTE.
>
> 11.1.3. Se obliga a no divulgar a terceros ajenos al presente contrato la información confidencial propiedad del CLIENTE.
>
> 11.1.4. Prestar sus servicios al CLIENTE en días y horas hábiles, salvo casos extraordinarios o de fuerza mayor.
>
> 11.1.5. Emitir las facturas correspondientes por el pago de los servicios de acuerdo a lo estipulado dentro del presente contrato.
>
> 11.1.6. Cumplir con todas las obligaciones vinculadas a la protección de datos personales estipulados dentro del presente contrato.
>
> 11.1.7. Se obliga a colaborar con el CLIENTE en caso de que el CLIENTE se vea involucrado en cualquier procedimiento legal o administrativo derivado, directa o indirectamente, de la prestación de los servicios especializados por parte del PRESTADOR, este último se compromete a colaborar, incluyendo la entrega oportuna de información, comparecencias y asistencias en los procesos requeridos.
>
> 11.1.8. Mantener vigente su registro en el Registro de Prestadoras de Servicios Especializados u Obras Especializadas y las actividades del Anexo A durante la vigencia del presente CONTRATO.
>
> 11.1.9. No asignar personal a un lugar distinto de los señalados en el Anexo B sin que LAS PARTES lo hagan constar en un Anexo B actualizado.
>
> 11.1.10. Hacer que su personal cumpla las reglas de seguridad y salud del CLIENTE que integran el Anexo D y proporcionarle el equipo de protección personal que requiera la actividad, salvo pacto por escrito en contrario.
>
> 11.2. Cuando la Secretaría del Trabajo y Previsión Social emita un nuevo aviso de registro por renovación o actualización, ese aviso sustituirá, para efectos de este CONTRATO, al señalado en la CARÁTULA, a partir de que EL PRESTADOR lo entregue al CLIENTE conforme a la Cláusula Vigésima, sin necesidad de convenio.
>
> 11.3. La presentación oportuna de la solicitud de renovación del registro no suspende la prestación de los servicios. Mientras se resuelva, EL PRESTADOR entregará al CLIENTE, a su solicitud, el acuse de presentación.
>
> 11.4. Si la Secretaría del Trabajo y Previsión Social cancela el registro del PRESTADOR, niega su renovación o elimina una actividad del Anexo A, EL PRESTADOR lo comunicará al CLIENTE dentro de los cinco días hábiles siguientes a aquel en que le sea notificado. Desde la fecha de notificación quedará suspendida la prestación de los servicios afectados, sin responsabilidad para ninguna de LAS PARTES; EL CLIENTE pagará los servicios prestados hasta esa fecha. Si dentro de los treinta días naturales siguientes EL PRESTADOR no acredita un registro vigente que ampare esos servicios, cualquiera de LAS PARTES podrá dar por terminado el CONTRATO respecto de ellos, sin pena convencional ni indemnización.
>
> **DÉCIMA SEGUNDA. OBLIGACIONES DEL CLIENTE.** Esta parte acepta expresamente que durante la vigencia del presente instrumento se encontrará obligado a lo siguiente:
>
> 12.1.1. Pagarle al PRESTADOR los honorarios resultantes de los servicios objeto del presente contrato y los pagos extraordinarios, así como los pagos a terceros que resulten necesarios conforme a lo establecido en el segundo párrafo de la Cláusula Octava.
>
> 12.1.2. Informar al PRESTADOR, sobre las personas que autoriza para tener acceso a los informes resultantes de los servicios objeto del presente contrato.
>
> 12.1.3. Informar al PRESTADOR cualquier actualización de información que pueda afectar el cumplimiento de servicios del presente contrato o que modifiquen los acuerdos y autorizaciones pactados en este.
>
> 12.1.4. Respetar estrictamente las condiciones contractuales establecidas con EL PRESTADOR, salvo pacto por escrito.
>
> 12.1.5. Entregar al PRESTADOR, la información y/o documentación que le sea solicitada por este último, para la integración de su expediente como cliente y la prestación de los servicios contratados, aceptando EL CLIENTE que las consecuencias que resulten de la falta de entrega en tiempo y forma de la información y/o documentos solicitados o por la falta de seguimiento del CLIENTE o de su personal, serán estrictamente responsabilidad del CLIENTE.
>
> 12.1.6. Proporcionar al PRESTADOR la información y/o documentación que éste requiera para dar correcto cumplimiento a los servicios objeto del presente contrato.
>
> 12.1.7. Entregar por escrito al PRESTADOR las reglas de seguridad y salud que rigen en sus instalaciones, que integran el Anexo D, y comunicarle sus cambios.
>
> 12.1.8. Si una persona trabajadora del PRESTADOR sufre un accidente en sus instalaciones, comunicarlo de inmediato al coordinador designado por EL PRESTADOR; permitir el acceso al lugar de los hechos, en el horario que acuerden LAS PARTES y con sus medidas de seguridad, a la comisión de seguridad e higiene del centro de trabajo de adscripción de esa persona o a quien EL PRESTADOR designe por escrito, para investigar el accidente, y entregarle, dentro de los cinco días hábiles siguientes a su solicitud, la información relacionada con el accidente que obre en su poder y que la norma oficial mexicana aplicable exija para su investigación y registro.
>
> **DÉCIMA TERCERA. TERRITORIALIDAD Y APLICACIÓN.**
>
> 13.1. De común acuerdo LAS PARTES pactan que, el lugar para la prestación presencial y directa de los servicios del PRESTADOR será el del lugar donde tiene el asiento principal de sus negocios, entendiéndose por tal, el domicilio declarado en la carátula del presente CONTRATO, o bien, aquel lugar donde cuente con una oficina física respectiva. Igualmente, EL PRESTADOR podrá prestar sus servicios en forma digital en cualquier lugar, con independencia de contar o no con una oficina física dentro de dicha localidad, sin implicar traslado de su personal a lugar fuera de la circunscripción de su oficina física.
>
> 13.2. En el supuesto de que el personal del PRESTADOR tenga que trasladarse fuera del lugar donde tiene el asiento principal de sus negocios, o bien, alguna oficina física oficial, se generará el pago de viáticos a cargo del CLIENTE, de conformidad con lo establecido en la Cláusula Décima Cuarta siguiente.
>
> 13.3. Lo dispuesto en esta cláusula se entiende sin perjuicio de los lugares de prestación señalados en el Anexo B.
>
> **DÉCIMA CUARTA. VIÁTICOS Y GASTOS NO INCLUIDOS.**
>
> 14.1. En el supuesto de que EL CLIENTE solicite al PRESTADOR prestar sus servicios en forma presencial o fuera del lugar donde éste tiene el asiento principal de sus negocios o de su domicilio físico en oficina oficial, y el personal asignado por EL PRESTADOR deba desplazarse a una distancia mayor a un radio de 30 kilómetros a la redonda de dichos lugares o domicilios, se generará el pago de viáticos a cargo del CLIENTE, contemplándose, enunciativa más no limitativa, los de transporte terrestre o aéreo, casetas y peajes, de hospedaje, alimentación y los traslados dentro y fuera del domicilio del CLIENTE, así como, el pago de los gastos a terceros y cualquiera otro de cualquier naturaleza para el debido cumplimiento de los servicios prestados por EL PRESTADOR dentro de este supuesto exclusivamente, el pago de viáticos anteriormente señalado, deberá ser cotizado por EL PRESTADOR y autorizado previamente por EL CLIENTE.
>
> 14.2. De igual forma, se señala que no se encuentran incluidos en los pactos celebrados, el pago de cualquier gasto a terceros (sin importar el lugar donde se ejecute) los que a manera de ejemplo se mencionan: pago de derechos por trámites, certificaciones, ratificaciones, peritajes, entre otros; por lo que su entero pago corresponderá a cargo del CLIENTE.
>
> **DÉCIMA QUINTA. AUSENCIA DE EXCLUSIVIDAD.**
>
> 15.1. Ninguna de LAS PARTES tendrá una obligación de exclusividad con la otra, por tanto, EL PRESTADOR, podrá prestar sus servicios a cualquier tercero, a su vez, EL CLIENTE podrá contratar a otros prestadores para desempeñar actividades similares a las que realice EL PRESTADOR.
>
> [SI REPSE_CONTRATO_NO_CONTRATACION = Sí]15.2. Durante la vigencia de este CONTRATO y los seis meses siguientes a su terminación, EL CLIENTE no contratará directamente ni por interpósita persona a las personas trabajadoras que EL PRESTADOR haya asignado a la prestación de los servicios, salvo autorización por escrito del PRESTADOR. Esta obligación es solo del CLIENTE y no limita la libertad de esas personas para elegir su empleo.[FIN SI]
>
> **DÉCIMA SEXTA. PUBLICIDAD.**
>
> 16.1. EL CLIENTE autoriza al PRESTADOR, para hacer uso de su nombre en la gama de clientes que este último utiliza para los fines publicitarios propios.
>
> **DÉCIMA SÉPTIMA. AUSENCIA DE SUBORDINACIÓN.**
>
> 17.1. El presente CONTRATO al ser celebrado entre dos personas jurídicas no se podrá considerar como una relación laboral, de igual forma EL PRESTADOR, se compromete a relevar al CLIENTE de cualquier responsabilidad en materia laboral o cualquier otra materia que en derecho corresponda, y que pudiera confundirse por los trabajadores, comisionistas o personal del PRESTADOR, ya que el presente CONTRATO no genera la subordinación del personal del PRESTADOR.
>
> 17.2. EL PRESTADOR es el único patrón de las personas trabajadoras que participen en la prestación de los servicios y responde por las obligaciones laborales, de seguridad social, de vivienda y fiscales derivadas de esas relaciones de trabajo. Si una de esas personas o una autoridad reclama al CLIENTE el cumplimiento de esas obligaciones, EL PRESTADOR lo atenderá a su costa y reembolsará al CLIENTE lo que este pague por ese concepto, sin perjuicio de la responsabilidad solidaria que establece el artículo 14 de la Ley Federal del Trabajo.
>
> **DÉCIMA OCTAVA. RESCISIÓN.**
>
> 18.1. El CONTRATO podrá ser rescindido por cualquiera de LAS PARTES, con o sin causa justificada, en términos de lo establecido en la Cláusula Novena, dando al otro aviso correspondiente por escrito con una anticipación de por lo menos 30 días hábiles de anticipación.
>
> **DÉCIMA NOVENA. SUSPENSIÓN Y TERMINACIÓN.**
>
> 19.1. LAS PARTES acuerdan que en el supuesto que durante un periodo de tiempo de 90 días naturales, EL CLIENTE muestre inactividad en seguimiento, envío de información solicitada y/o pago de honorarios en cumplimiento al presente contrato, EL PRESTADOR suspenderá la prestación de los servicios especializados resultantes del presente CONTRATO, mismas que serán reanudadas hasta en tanto EL CLIENTE conceda el cumplimiento que corresponda.
>
> 19.2. LAS PARTES acuerdan que, si hubiese incumplimiento de pago de honorarios y/o ajuste de honorarios por parte del CLIENTE, EL PRESTADOR podrá suspender la prestación de los servicios, sin que esto exima al CLIENTE del pago correspondiente por los Comprobantes Fiscales Digitales por Internet que EL PRESTADOR hubiera llegado a emitir previo o durante el periodo de inactividad o incumplimiento y que se encuentren pendientes de ser cubiertos.
>
> 19.3. LAS PARTES acuerdan que el incumplimiento a lo dispuesto en la presente cláusula o cualquier otra que genere una obligación para EL CLIENTE, y que no hubiese sido efectivamente cumplida, constituirá un motivo de terminación del presente contrato sin responsabilidad para EL PRESTADOR.
>
> 19.4. Si, con motivo del aviso previsto en la declaración I.6, LAS PARTES concluyen que los servicios forman parte de su objeto social o de su actividad económica preponderante, la prestación se suspenderá desde esa conclusión y el CONTRATO terminará sin pena convencional ni indemnización. EL CLIENTE pagará los servicios prestados hasta esa fecha.
>
> **VIGÉSIMA. NOTIFICACIONES.**
>
> 20.1. LAS PARTES establecen que cualquier notificación que se deba realizar en virtud del presente CONTRATO será a través de los datos de contacto señalados por LAS PARTES en la carátula del presente CONTRATO, así mismo, deberán ser en forma escrita y podrán hacerse a través de mensajería privada, correo certificado o correo electrónico (e-mail), siempre que:
>
> - Sean dirigidas al domicilio o dirección de correo electrónico de la parte correspondiente y;
>
> - Conste fehacientemente la entrega de la notificación.
>
> 20.2. Toda notificación relacionada con la modificación, suspensión o cancelación total o parcial de los acuerdos que formen parte del presente contrato, deberán ser realizadas a la parte que corresponda conforme a los datos de contacto establecidos en el rubro de declaraciones de LAS PARTES.
>
> **VIGÉSIMA PRIMERA. NATURALEZA DEL CONTRATO.**
>
> 21.1. El presente CONTRATO se rige por la legislación civil o mercantil que corresponda conforme a la calidad de LAS PARTES, y no es de naturaleza laboral. Derivado de lo anterior, no existe relación laboral entre LAS PARTES, y EL PRESTADOR, asumirá sus responsabilidades patronales respecto de sus propios empleados que colaboren en la ejecución de este contrato, en los términos de la cláusula 17.2, sin perjuicio de la responsabilidad solidaria que la ley impone al CLIENTE.
>
> **VIGÉSIMA SEGUNDA. MODIFICACIONES AL CONTRATO.**
>
> 22.1. Cualquier modificación a las cláusulas pactadas en el presente CONTRATO, deberá ser estipulada por los contratantes por escrito en un convenio modificatorio que se anexará al presente instrumento en su carácter de Adendum, debidamente firmado por LAS PARTES.
>
> **VIGÉSIMA TERCERA. PROPIEDAD INTELECTUAL.**
>
> 23.1. LAS PARTES reconocen que los servicios especializados objeto del presente contrato, pueden implicar la aplicación de propiedad intelectual de la que LAS PARTES son titulares respectivamente, razón por la cual LAS PARTES se comprometen a no replicar a través de sí o de terceros las actividades, documentos o servicios que consistan en propiedad intelectual debidamente protegida y compartida en virtud del presente contrato.
>
> 23.2. Por lo anterior se entiende que, de terminar el presente CONTRATO, LAS PARTES no podrán en ningún momento continuar implementando la propiedad intelectual de la contraparte.
>
> **VIGÉSIMA CUARTA. CONFIDENCIALIDAD.**
>
> 24.1. LAS PARTES reconocen que, en desarrollo del presente contrato, ambas tendrán acceso a información privilegiada de la otra parte, por lo que mutuamente se obligan a proteger y no divulgar la información que, por su parte, cada una de LAS PARTES hubiera compartido con la otra con motivo del presente, estableciendo que, de manera enunciativa, más no limitativa, se considerará como información privilegiada y confidencial a la siguiente:
>
> 24.1.1. Know How: Se refiere a: (a) secretos industriales, (b) estrategias financieras, fiscales y/o laborales implementadas en la prestación de servicios, (c) procedimientos para la implementación de estrategias relacionadas con su objeto social, (d) procedimientos para el cumplimiento de normatividad vigente y (e) cualquier ventaja competitiva que cualquiera de las partes hubiera desarrollado para ser implementada en la persona moral que representa.
>
> 24.1.2. La información técnica y de productos: La cual incluye, pero no limitado a lo siguiente: (a) derechos, (b) registros, (c) títulos, (d) licencias de propiedad intelectual, (e) los protocolos de pruebas, (f) investigaciones, (g) resúmenes de datos, (h) procesos de comercialización, administrativos, ventas, servicios o de proyectos, (i) manuales de imágenes, diseños, estrategias, (j) información sobre los bienes muebles e inmuebles propiedad del CLIENTE así como (k) los derechos, registros, títulos y licencias de propiedad intelectual y cualquier otra información que sea exclusiva del CLIENTE.
>
> 24.1.3. La información financiera: Misma que incluye (a) estados de cuenta, (b) estrategias financieras, (c) portafolios de inversión, (d) estados financieros, (e) informes de crédito, (f) facturación, (g) nóminas, (h) contabilidad, (i) chequeras y (j) cuentas de banco.
>
> 24.2. Por lo anterior, LAS PARTES se obligan mutuamente a no hacer uso ni en todo ni en parte de la información confidencial, secreta o reservada de LA OTRA PARTE para fines propios y/o de terceros y/o familiares, es decir, a sus ascendientes, descendientes, padres, hijos, cónyuge, concubino, concubina, hermanos, medios hermanos, o cualquier otra persona con la que tenga cierto grado de parentesco ya sea consanguíneo, de afinidad o por adopción, que tenga, ni dentro ni fuera de territorio nacional, aun cuando se trate de incluirla o entregarla en otros documentos como estudios, reportes, propuestas u ofertas, y a no revelar, divulgar, exhibir, mostrar ni comunicar, enajenar, prestar, negociar por cualquier medio ya sea impreso, fonográfico, gráfico, plástico, audiovisual, electrónico, fotográfico u otro similar a ninguna persona ajena a LA PARTE TITULAR.
>
> 24.3. Toda la información que obtenga con motivo de la celebración y ejecución del presente CONTRATO será utilizada exclusivamente para el objeto del desarrollo del mismo. Dicha obligación de confidencialidad se mantendrá vigente de manera indefinida después de haber concluido las relaciones entre ambas partes según lo pactado en este instrumento.
>
> 24.4. La documentación que EL PRESTADOR entregue contiene datos personales de sus personas trabajadoras. EL CLIENTE los tratará únicamente para verificar el cumplimiento de las obligaciones fiscales, laborales y de seguridad social relacionadas con este CONTRATO y para atender requerimientos de autoridad; los conservará solo durante el plazo que exijan las disposiciones aplicables; no los transferirá salvo a autoridades competentes, y aplicará medidas de seguridad que impidan su uso no autorizado.
>
> **VIGÉSIMA QUINTA. LIBERTAD CONTRACTUAL.**
>
> 25.1. Ambas partes suscribimos este CONTRATO conscientemente y sin que exista ningún vicio de la voluntad que pudiera afectar la validez o los efectos del presente CONTRATO.
>
> **VIGÉSIMA SEXTA. NO ESTIPULACIÓN EN FAVOR DE TERCEROS.**
>
> 26.1. Ninguna disposición en el presente CONTRATO está diseñada ni podrá ser interpretada de tal manera que confiera a persona o entidad alguna ningún derecho bajo este CONTRATO en la forma de estipulación en favor de terceros.
>
> **VIGÉSIMA SÉPTIMA. ENCABEZADOS.**
>
> 27.1. LAS PARTES aceptan expresamente que los encabezados y/o títulos de las cláusulas de este CONTRATO, se encuentran para instruir su contenido, por lo que no deberán afectar en ningún sentido su interpretación.
>
> **VIGÉSIMA OCTAVA. ÉTICA DE NEGOCIOS Y CUMPLIMIENTO NORMATIVO.**
>
> 28.1. LAS PARTES se comprometen a conducir su relación comercial bajo los más altos estándares éticos y de integridad. En este sentido, ambas PARTES declaran que, en el cumplimiento del presente Contrato, observarán estrictamente las disposiciones legales aplicables en materia administrativa y penal, absteniéndose de realizar cualquier acto que pudiera interpretarse como soborno, corrupción o tráfico de influencias, ya sea con particulares o con autoridades gubernamentales. El incumplimiento de lo anterior por cualquiera de LAS PARTES será causal suficiente para la terminación inmediata de este Contrato, sin responsabilidad para la parte afectada.
>
> **VIGÉSIMA NOVENA. PREVENCIÓN DE LAVADO DE DINERO Y FINANCIAMIENTO AL TERRORISMO.**
>
> 29.1. Las PARTES declaran que los recursos que destinan al cumplimiento del presente contrato provienen de fuentes lícitas y no están vinculados directa ni indirectamente con actividades ilícitas o con el financiamiento al terrorismo, de conformidad con lo previsto en la Ley Federal para la Prevención e Identificación de Operaciones con Recursos de Procedencia Ilícita, el Código Penal Federal, y demás disposiciones aplicables.
>
> 29.2. LAS PARTES se obligan a implementar, dentro del ámbito de sus operaciones y conforme a su capacidad y naturaleza jurídica, controles y medidas razonables de verificación, orientadas a prevenir y detectar operaciones inusuales o sospechosas derivadas de actividades ilícitas, incluyendo aquellas relacionadas con sus socios, clientes, proveedores o empleados.
>
> **TRIGÉSIMA. ACUERDO TOTAL.**
>
> 30.1. El presente CONTRATO incluye todas las disposiciones que regirán la prestación de los servicios y sustituye todos los contratos y convenios anteriores, escritos u orales, entre LAS PARTES. Ningún contrato celebrado con anterioridad ni ninguna negociación entre LAS PARTES en el curso de sus transacciones, así como, ninguna declaración de cualquier funcionario, empleado, apoderado o representante de alguna de LAS PARTES hecha con anterioridad a la celebración del presente CONTRATO será admitido en la interpretación de los términos y condiciones de este.
>
> **TRIGÉSIMA PRIMERA. DERECHO APLICABLE Y JURISDICCIÓN.**
>
> 31.1. Cualquier controversia derivada o relacionada con el presente CONTRATO deberá ser resuelta en forma definitiva por los tribunales establecidos en territorio geográfico en que se encuentre el domicilio fiscal del CLIENTE.
>
> **TRIGÉSIMA SEGUNDA. FIRMAS Y VALIDEZ DEL CONTRATO.**
>
> 32.1. LAS PARTES acuerdan y reconocen expresamente que el presente CONTRATO será suscrito mediante [SI firma autógrafa]firma autógrafa[FIN SI][SI firma electrónica]firma electrónica avanzada, que LAS PARTES reconocen con los mismos efectos que la autógrafa[FIN SI], lo que producirá plenos efectos jurídicos, probatorios y obligacionales, siendo plenamente válido, exigible y vinculante para ambas PARTES.
>
> 32.2. LAS PARTES manifiestan que la firma plasmada permite identificar al firmante y expresa de manera inequívoca su consentimiento respecto del contenido del presente CONTRATO, garantizando la integridad de este; por lo que renuncian desde este momento a desconocer su validez, eficacias o fuerza legal.
>
> Leído que fue el presente CONTRATO por LAS PARTES que en él intervienen y manifestándose sabedoras de sus fines y alcance legal, lo firman de plena conformidad[SI firma autógrafa] en 2 originales[FIN SI].

Bloque de firmas de la carátula.

#### Anexo A. Aviso de registro REPSE

> **ANEXO A. AVISO DE REGISTRO REPSE DEL PRESTADOR**
>
> Se agrega el aviso de registro número {{REPSE_AVISO_NUMERO}}, de fecha {{REPSE_AVISO_FECHA}}, emitido por la Secretaría del Trabajo y Previsión Social a favor del PRESTADOR, vigente a la fecha de firma del presente CONTRATO.[SI REPSE_ESTADO = Vencido con renovación en trámite] Se agrega también el acuse de la solicitud de renovación presentada el {{REPSE_RENOVACION_FECHA}}, con folio de ingreso {{REPSE_RENOVACION_FOLIO}}.[FIN SI]
>
> {{REPSE_AVISO_ARCHIVO}}[SI REPSE_ESTADO = Vencido con renovación en trámite]{{REPSE_RENOVACION_ACUSE}}[FIN SI]
>
> Cuando EL PRESTADOR entregue un nuevo aviso conforme a la cláusula 11.2, ese aviso sustituirá al presente anexo desde su entrega.

El sistema inserta las páginas del PDF que la Empresa cargó en Registro (F1, 1.1), tal como las emitió la STPS. Nadie lo vuelve a cargar. Este anexo no lista los servicios: van en el Anexo B.

#### Anexo B. Descripción de los servicios

> **ANEXO B. DESCRIPCIÓN DE LOS SERVICIOS**
>
> Anexo B del contrato de prestación de servicios especializados número {{REPSE_CONTRATO_NUMERO}}, celebrado entre {{CLIENTE_RAZON_SOCIAL}} y {{PATRON_RAZON_SOCIAL}}.
>
> Fecha de este anexo: {{REPSE_CONTRATO_ANEXO_B_FECHA}}.
>
> **1. Servicios.**
>
> | Descripción del servicio | Actividad registrada que lo ampara (Anexo A) | Contraprestación (más IVA) |
> |---|---|---|
> | [POR CADA SERVICIO]{{REPSE_CONTRATO_SERVICIO_DESCRIPCION}} | {{REPSE_CONTRATO_SERVICIO_ACTIVIDAD}} | {{REPSE_CONTRATO_SERVICIO_PRECIO}}[FIN POR CADA SERVICIO] |
>
> [SI REPSE_CONTRATO_MODALIDAD_PAGO = Iguala o Mixto]La contraprestación total es la señalada en la CARÁTULA: {{REPSE_CONTRATO_MONTO}}, más el impuesto al valor agregado.[FIN SI][SI REPSE_CONTRATO_MODALIDAD_PAGO = Por evento]La contraprestación se calcula con los precios anteriores sobre los servicios efectivamente prestados en el mes.[FIN SI]
>
> **2. Lugares de prestación y personal estimado.**
>
> | Lugar | Tipo | Domicilio | Personas trabajadoras (aprox.) |
> |---|---|---|---|
> | [POR CADA LUGAR]{{REPSE_CONTRATO_LUGAR_NOMBRE}} | {{REPSE_CONTRATO_LUGAR_TIPO}} | {{REPSE_CONTRATO_LUGAR_DOMICILIO}} | {{REPSE_CONTRATO_LUGAR_PERSONAS}}[FIN POR CADA LUGAR] |
> | Total | | | {{REPSE_CONTRATO_PERSONAS}} |
>
> [SI REPSE_CONTRATO_COTIZACION]**3. Cotización.** Se agrega la propuesta o cotización del PRESTADOR aceptada por EL CLIENTE, que detalla los servicios anteriores. En lo que se oponga a este anexo, prevalece este anexo.
>
> {{REPSE_CONTRATO_COTIZACION}}[FIN SI]
>
> Este anexo forma parte del CONTRATO. Cuando LAS PARTES firmen un Anexo B actualizado conforme a las cláusulas 3.5 o 11.1.9, este sustituirá al anterior desde su firma.
>
> | EL CLIENTE | EL PRESTADOR |
> |---|---|
> | __________________________________ | __________________________________ |
> | {{CLIENTE_RAZON_SOCIAL}} | {{PATRON_RAZON_SOCIAL}} |
> | [SI CLIENTE_TIPO_PERSONA = Moral]{{CLIENTE_REP_NOMBRE}}[FIN SI] | [SI PATRON_TIPO_PERSONA = Moral]{{REP_NOMBRE}}[FIN SI] |

#### Anexo C. Documentación adicional

> [SI REPSE_CONTRATO_ENTREGAS incluye alguna contractual]**ANEXO C. DOCUMENTACIÓN ADICIONAL**
>
> Además de la documentación que exigen las disposiciones fiscales (cláusula 6.3), EL PRESTADOR entregará al CLIENTE, por el medio que señala esa cláusula, la siguiente:
>
> | Documento | Periodicidad |
> |---|---|
> | [SI REPSE_CONTRATO_ENTREGAS incluye Opiniones]Opiniones de cumplimiento de obligaciones fiscales (SAT), en materia de seguridad social (IMSS) y de aportaciones de vivienda (INFONAVIT) del PRESTADOR | Mensual[FIN SI] |
> | [SI REPSE_CONTRATO_ENTREGAS incluye Acuses]Acuses de la información de este CONTRATO presentada ante el Instituto Mexicano del Seguro Social y el Instituto del Fondo Nacional de la Vivienda para los Trabajadores | Con la documentación del mes siguiente a su presentación[FIN SI] |
> | [SI REPSE_CONTRATO_ENTREGAS incluye Lista del personal]Lista del personal asignado a este CONTRATO, con nombre, puesto y actividad | Mensual[FIN SI] |
> | [SI REPSE_CONTRATO_ENTREGAS incluye Cédula]Cédula de determinación de cuotas obrero-patronales, limitada al personal asignado a este CONTRATO | Mensual[FIN SI] |
> | [POR CADA OTRA ENTREGA]{{REPSE_CONTRATO_ENTREGA_OTRA}} | {{REPSE_CONTRATO_ENTREGA_OTRA_PERIODICIDAD}}[FIN POR CADA OTRA ENTREGA][FIN SI] |
>
> [SI REPSE_CONTRATO_ENTREGAS incluye Lista del personal, Cédula u Otra]La documentación de la tabla anterior que contenga datos de personas trabajadoras del PRESTADOR incluye solo a quienes autorizaron su entrega y no muestra salarios ni importes por persona. La falta de autorización de una persona no constituye incumplimiento del PRESTADOR ni afecta la entrega de la documentación que exigen las disposiciones fiscales.[FIN SI]

*Nota de Cerebro (21/12/2026, C-12): el usuario aprobó agregar el párrafo final (versión 6 de CS-1). Lo demás del contrato no cambia.*

Se llena solo: al registrar el contrato, la pantalla muestra cuatro casillas (opiniones, acuses, lista del personal, cédula) y «Otro» con su periodicidad. Solo se imprimen los renglones marcados.

#### Anexo D. Reglas de seguridad y salud del Cliente

> **ANEXO D. REGLAS DE SEGURIDAD Y SALUD DEL CLIENTE**
>
> Las reglas que EL CLIENTE entregue por escrito conforme a la cláusula 12.1.7.

Se cargan como archivo y se insertan. Mientras no se entreguen, el anexo dice: «EL CLIENTE entregará sus reglas de seguridad y salud conforme a la cláusula 12.1.7.»

### 10.2 Convenios

*Nota de Cerebro (21/12/2026, C-6): textos aprobados por el usuario el 21/12/2026. Sustituyen los convenios de una hoja de la versión 1.0. El archivo de origen es `axia-repse/Convenios v3.docx` de los archivos del proyecto (la versión 3 solo justifica los datos de las tablas, con el mismo texto de la 2, C-19).*

Los tres convenios empiezan con el antecedente del contrato original y de sus convenios anteriores, y terminan con el bloque de firmas de la carátula. El de prórroga y el modificatorio repiten completos los servicios, los lugares, el personal y el precio, aunque no cambien (decisión del usuario).

#### CS-3 Convenio de prórroga

> **CONVENIO DE PRÓRROGA DEL CONTRATO DE PRESTACIÓN DE SERVICIOS ESPECIALIZADOS NÚMERO {{REPSE_CONTRATO_NUMERO}}**
>
> CONVENIO DE PRÓRROGA que celebran, por una parte, EL PRESTADOR, {{PATRON_RAZON_SOCIAL}}[SI PATRON_TIPO_PERSONA = Moral], representada por {{REP_NOMBRE}}, en su carácter de {{REP_CARACTER}}[FIN SI]; y por la otra, EL CLIENTE, {{CLIENTE_RAZON_SOCIAL}}[SI CLIENTE_TIPO_PERSONA = Moral], representada por {{CLIENTE_REP_NOMBRE}}, en su carácter de {{CLIENTE_REP_CARACTER}}[FIN SI], a quienes en su conjunto se les denominará LAS PARTES, conforme a los siguientes:
>
> **ANTECEDENTES**
>
> I. Con fecha {{REPSE_CONTRATO_FECHA}}, LAS PARTES celebraron el contrato de prestación de servicios especializados número {{REPSE_CONTRATO_NUMERO}} (en adelante, el CONTRATO), por el que EL PRESTADOR se obligó a prestar al CLIENTE los servicios especializados consistentes en {{REPSE_CONTRATO_OBJETO}}.
>
> II. La vigencia del CONTRATO se pactó del {{REPSE_CONTRATO_INICIO}} al {{término pactado originalmente}}.
>
> III. [POR CADA CONVENIO ANTERIOR]Con fecha {{fecha del convenio}}, LAS PARTES celebraron un convenio de {{prórroga o modificación}} del CONTRATO[SI prórroga], por el que su vigencia se extendió hasta el {{término de esa prórroga}}[FIN SI].[FIN POR CADA CONVENIO ANTERIOR]
>
> IV. El CONTRATO vence el {{REPSE_CONTRATO_FIN}}. LAS PARTES desean que EL PRESTADOR continúe prestando los servicios y, antes de ese vencimiento, acuerdan prorrogarlo en los términos de este convenio.
>
> **DECLARACIONES**
>
> I. Manifiesta EL PRESTADOR que:
>
> 1. [SI REPSE_ESTADO = Vigente]Mantiene vigente su registro de prestadora de servicios especializados, con Folio REPSE {{REPSE_FOLIO}}, conforme al aviso de registro número {{REPSE_AVISO_NUMERO}}, de fecha {{REPSE_AVISO_FECHA}}, vigente hasta el {{REPSE_VIGENCIA}}.[FIN SI][SI REPSE_ESTADO = Vencido con renovación en trámite]Cuenta con el Folio REPSE {{REPSE_FOLIO}}, cuya vigencia concluyó el {{REPSE_VIGENCIA}}, y presentó en tiempo la solicitud de renovación el {{REPSE_RENOVACION_FECHA}}, con folio de ingreso {{REPSE_RENOVACION_FOLIO}}, que se encuentra en trámite.[FIN SI]
>
> 2. Los servicios de este convenio corresponden a las actividades registradas en ese aviso.
>
> II. Manifiesta EL CLIENTE que:
>
> 1. Los servicios de este convenio no forman parte de [SI CLIENTE_TIPO_PERSONA = Moral]su objeto social[FIN SI][SI CLIENTE_TIPO_PERSONA = Física]las actividades económicas que tiene registradas ante el Servicio de Administración Tributaria[FIN SI] ni de su actividad económica preponderante.
>
> III. Manifiestan LAS PARTES que:
>
> 1. Se reconocen la personalidad con la que comparecen[SI alguna de LAS PARTES es persona moral] y sus representantes cuentan con facultades suficientes para celebrar este convenio, que no les han sido revocadas ni limitadas[FIN SI].
>
> **CLÁUSULAS**
>
> **PRIMERA. OBJETO.**
>
> 1.1. LAS PARTES prorrogan la vigencia del CONTRATO, para que EL PRESTADOR continúe prestando al CLIENTE los servicios especializados que se describen en la cláusula tercera.
>
> **SEGUNDA. DURACIÓN DE LA PRÓRROGA.**
>
> 2.1. La prórroga tendrá una duración de {{duración de la prórroga}}, que inicia el {{día siguiente al vencimiento}} y concluye el {{nuevo término}}.
>
> 2.2. Al concluir ese plazo, el CONTRATO solo podrá prorrogarse de nuevo mediante otro convenio por escrito firmado por LAS PARTES antes de su término.
>
> **TERCERA. SERVICIOS.**
>
> 3.1. Durante la prórroga, EL PRESTADOR prestará al CLIENTE los siguientes servicios especializados:
>
> | Descripción del servicio | Actividad registrada que lo ampara (Anexo A) | Contraprestación (más IVA) |
> |---|---|---|
> | [POR CADA SERVICIO]{{REPSE_CONTRATO_SERVICIO_DESCRIPCION}} | {{REPSE_CONTRATO_SERVICIO_ACTIVIDAD}} | {{REPSE_CONTRATO_SERVICIO_PRECIO}}[FIN POR CADA SERVICIO] |
>
> 3.2. Los servicios se prestarán en los lugares y con el número aproximado de personas trabajadoras del PRESTADOR siguientes:
>
> | Lugar | Tipo | Domicilio | Personas trabajadoras (aprox.) |
> |---|---|---|---|
> | [POR CADA LUGAR]{{REPSE_CONTRATO_LUGAR_NOMBRE}} | {{REPSE_CONTRATO_LUGAR_TIPO}} | {{REPSE_CONTRATO_LUGAR_DOMICILIO}} | {{REPSE_CONTRATO_LUGAR_PERSONAS}}[FIN POR CADA LUGAR] |
> | Total |  |  | {{REPSE_CONTRATO_PERSONAS}} |
>
> 3.3. Lo señalado en esta cláusula sustituye, durante la prórroga, al Anexo B del CONTRATO.
>
> **CUARTA. PRECIO Y FORMA DE PAGO.**
>
> 4.1. [SI REPSE_CONTRATO_MODALIDAD_PAGO = Iguala]EL CLIENTE pagará al PRESTADOR, por los servicios señalados, una iguala mensual de {{REPSE_CONTRATO_MONTO}}, más el impuesto al valor agregado.[FIN SI][SI REPSE_CONTRATO_MODALIDAD_PAGO = Por evento]EL CLIENTE pagará al PRESTADOR los servicios efectivamente prestados en el mes, conforme a los precios señalados en la cláusula 3.1, más el impuesto al valor agregado.[FIN SI][SI REPSE_CONTRATO_MODALIDAD_PAGO = Mixto]EL CLIENTE pagará al PRESTADOR una iguala mensual de {{REPSE_CONTRATO_MONTO}} y, por separado, los servicios que la excedan, conforme a los precios señalados en la cláusula 3.1, ambos más el impuesto al valor agregado.[FIN SI]
>
> 4.2. Este precio rige a partir del inicio de la prórroga. La facturación, el plazo y la forma de pago serán los pactados en el CONTRATO.
>
> **QUINTA. SUBSISTENCIA DEL CONTRATO.**
>
> 5.1. Este convenio forma parte del CONTRATO y no constituye novación. Subsisten, con toda su fuerza legal, las estipulaciones del CONTRATO y de sus anexos que no se modifican en este convenio.
>
> Leído que fue el presente convenio por LAS PARTES y manifestándose sabedoras de sus alcances, lo firman de plena conformidad[SI firma autógrafa] en 2 originales[FIN SI], en {{lugar de firma del convenio}}, el {{fecha de firma del convenio}}.

#### CS-6 Convenio modificatorio

> **CONVENIO MODIFICATORIO DEL CONTRATO DE PRESTACIÓN DE SERVICIOS ESPECIALIZADOS NÚMERO {{REPSE_CONTRATO_NUMERO}}**
>
> CONVENIO MODIFICATORIO que celebran, por una parte, EL PRESTADOR, {{PATRON_RAZON_SOCIAL}}[SI PATRON_TIPO_PERSONA = Moral], representada por {{REP_NOMBRE}}, en su carácter de {{REP_CARACTER}}[FIN SI]; y por la otra, EL CLIENTE, {{CLIENTE_RAZON_SOCIAL}}[SI CLIENTE_TIPO_PERSONA = Moral], representada por {{CLIENTE_REP_NOMBRE}}, en su carácter de {{CLIENTE_REP_CARACTER}}[FIN SI], a quienes en su conjunto se les denominará LAS PARTES, conforme a los siguientes:
>
> **ANTECEDENTES**
>
> I. Con fecha {{REPSE_CONTRATO_FECHA}}, LAS PARTES celebraron el contrato de prestación de servicios especializados número {{REPSE_CONTRATO_NUMERO}} (en adelante, el CONTRATO), por el que EL PRESTADOR se obligó a prestar al CLIENTE los servicios especializados consistentes en {{REPSE_CONTRATO_OBJETO}}.
>
> II. La vigencia del CONTRATO se pactó del {{REPSE_CONTRATO_INICIO}} al {{término pactado originalmente}}.
>
> III. [POR CADA CONVENIO ANTERIOR]Con fecha {{fecha del convenio}}, LAS PARTES celebraron un convenio de {{prórroga o modificación}} del CONTRATO[SI prórroga], por el que su vigencia se extendió hasta el {{término de esa prórroga}}[FIN SI].[FIN POR CADA CONVENIO ANTERIOR]
>
> IV. El CONTRATO está vigente hasta el {{REPSE_CONTRATO_FIN}}. LAS PARTES desean modificarlo en los términos de este convenio.
>
> **DECLARACIONES**
>
> I. Manifiesta EL PRESTADOR que:
>
> 1. [SI REPSE_ESTADO = Vigente]Mantiene vigente su registro de prestadora de servicios especializados, con Folio REPSE {{REPSE_FOLIO}}, conforme al aviso de registro número {{REPSE_AVISO_NUMERO}}, de fecha {{REPSE_AVISO_FECHA}}, vigente hasta el {{REPSE_VIGENCIA}}.[FIN SI][SI REPSE_ESTADO = Vencido con renovación en trámite]Cuenta con el Folio REPSE {{REPSE_FOLIO}}, cuya vigencia concluyó el {{REPSE_VIGENCIA}}, y presentó en tiempo la solicitud de renovación el {{REPSE_RENOVACION_FECHA}}, con folio de ingreso {{REPSE_RENOVACION_FOLIO}}, que se encuentra en trámite.[FIN SI]
>
> 2. Los servicios de este convenio corresponden a las actividades registradas en ese aviso.
>
> II. Manifiesta EL CLIENTE que:
>
> 1. Los servicios de este convenio no forman parte de [SI CLIENTE_TIPO_PERSONA = Moral]su objeto social[FIN SI][SI CLIENTE_TIPO_PERSONA = Física]las actividades económicas que tiene registradas ante el Servicio de Administración Tributaria[FIN SI] ni de su actividad económica preponderante.
>
> III. Manifiestan LAS PARTES que:
>
> 1. Se reconocen la personalidad con la que comparecen[SI alguna de LAS PARTES es persona moral] y sus representantes cuentan con facultades suficientes para celebrar este convenio, que no les han sido revocadas ni limitadas[FIN SI].
>
> **CLÁUSULAS**
>
> **PRIMERA. OBJETO.**
>
> 1.1. LAS PARTES modifican {{lo que cambia: los servicios, los lugares de prestación, el personal estimado o el precio}} del CONTRATO a partir del {{fecha en que surte efectos}}, para quedar en los términos de las cláusulas siguientes. La vigencia del CONTRATO no cambia.
>
> **SEGUNDA. SERVICIOS.**
>
> 2.1. A partir de esa fecha, EL PRESTADOR prestará al CLIENTE los siguientes servicios especializados:
>
> | Descripción del servicio | Actividad registrada que lo ampara (Anexo A) | Contraprestación (más IVA) |
> |---|---|---|
> | [POR CADA SERVICIO]{{REPSE_CONTRATO_SERVICIO_DESCRIPCION}} | {{REPSE_CONTRATO_SERVICIO_ACTIVIDAD}} | {{REPSE_CONTRATO_SERVICIO_PRECIO}}[FIN POR CADA SERVICIO] |
>
> 2.2. Los servicios se prestarán en los lugares y con el número aproximado de personas trabajadoras del PRESTADOR siguientes:
>
> | Lugar | Tipo | Domicilio | Personas trabajadoras (aprox.) |
> |---|---|---|---|
> | [POR CADA LUGAR]{{REPSE_CONTRATO_LUGAR_NOMBRE}} | {{REPSE_CONTRATO_LUGAR_TIPO}} | {{REPSE_CONTRATO_LUGAR_DOMICILIO}} | {{REPSE_CONTRATO_LUGAR_PERSONAS}}[FIN POR CADA LUGAR] |
> | Total |  |  | {{REPSE_CONTRATO_PERSONAS}} |
>
> 2.3. Lo señalado en esta cláusula sustituye al Anexo B del CONTRATO.
>
> **TERCERA. PRECIO Y FORMA DE PAGO.**
>
> 3.1. [SI REPSE_CONTRATO_MODALIDAD_PAGO = Iguala]EL CLIENTE pagará al PRESTADOR, por los servicios señalados, una iguala mensual de {{REPSE_CONTRATO_MONTO}}, más el impuesto al valor agregado.[FIN SI][SI REPSE_CONTRATO_MODALIDAD_PAGO = Por evento]EL CLIENTE pagará al PRESTADOR los servicios efectivamente prestados en el mes, conforme a los precios señalados en la cláusula 2.1, más el impuesto al valor agregado.[FIN SI][SI REPSE_CONTRATO_MODALIDAD_PAGO = Mixto]EL CLIENTE pagará al PRESTADOR una iguala mensual de {{REPSE_CONTRATO_MONTO}} y, por separado, los servicios que la excedan, conforme a los precios señalados en la cláusula 2.1, ambos más el impuesto al valor agregado.[FIN SI]
>
> 3.2. Este precio rige a partir del {{fecha en que surte efectos}}. La facturación, el plazo y la forma de pago serán los pactados en el CONTRATO.
>
> **CUARTA. SUBSISTENCIA DEL CONTRATO.**
>
> 4.1. Este convenio forma parte del CONTRATO y no constituye novación. Subsisten, con toda su fuerza legal, las estipulaciones del CONTRATO y de sus anexos que no se modifican en este convenio.
>
> Leído que fue el presente convenio por LAS PARTES y manifestándose sabedoras de sus alcances, lo firman de plena conformidad[SI firma autógrafa] en 2 originales[FIN SI], en {{lugar de firma del convenio}}, el {{fecha de firma del convenio}}.

#### CS-5 Convenio de terminación

> **CONVENIO DE TERMINACIÓN DEL CONTRATO DE PRESTACIÓN DE SERVICIOS ESPECIALIZADOS NÚMERO {{REPSE_CONTRATO_NUMERO}}**
>
> CONVENIO DE TERMINACIÓN que celebran, por una parte, EL PRESTADOR, {{PATRON_RAZON_SOCIAL}}[SI PATRON_TIPO_PERSONA = Moral], representada por {{REP_NOMBRE}}, en su carácter de {{REP_CARACTER}}[FIN SI]; y por la otra, EL CLIENTE, {{CLIENTE_RAZON_SOCIAL}}[SI CLIENTE_TIPO_PERSONA = Moral], representada por {{CLIENTE_REP_NOMBRE}}, en su carácter de {{CLIENTE_REP_CARACTER}}[FIN SI], a quienes en su conjunto se les denominará LAS PARTES, conforme a los siguientes:
>
> **ANTECEDENTES**
>
> I. Con fecha {{REPSE_CONTRATO_FECHA}}, LAS PARTES celebraron el contrato de prestación de servicios especializados número {{REPSE_CONTRATO_NUMERO}} (en adelante, el CONTRATO), por el que EL PRESTADOR se obligó a prestar al CLIENTE los servicios especializados consistentes en {{REPSE_CONTRATO_OBJETO}}.
>
> II. La vigencia del CONTRATO se pactó del {{REPSE_CONTRATO_INICIO}} al {{término pactado originalmente}}.
>
> III. [POR CADA CONVENIO ANTERIOR]Con fecha {{fecha del convenio}}, LAS PARTES celebraron un convenio de {{prórroga o modificación}} del CONTRATO[SI prórroga], por el que su vigencia se extendió hasta el {{término de esa prórroga}}[FIN SI].[FIN POR CADA CONVENIO ANTERIOR]
>
> IV. El CONTRATO está vigente hasta el {{REPSE_CONTRATO_FIN}}. LAS PARTES desean darlo por terminado de forma anticipada, por [SI acuerdo]así convenir a sus intereses[FIN SI][SI registro]la cancelación del registro del PRESTADOR, la negativa de su renovación o la baja de una actividad registrada[FIN SI][SI objeto del CLIENTE]formar parte los servicios del objeto social o de la actividad económica preponderante del CLIENTE[FIN SI][SI incumplimiento]incumplimiento de {{parte que incumplió}}[FIN SI].
>
> **DECLARACIONES**
>
> I. Manifiestan LAS PARTES que:
>
> 1. Se reconocen la personalidad con la que comparecen[SI alguna de LAS PARTES es persona moral] y sus representantes cuentan con facultades suficientes para celebrar este convenio, que no les han sido revocadas ni limitadas[FIN SI].
>
> **CLÁUSULAS**
>
> **PRIMERA. OBJETO.**
>
> 1.1. LAS PARTES dan por terminado el CONTRATO [SI total]en su totalidad[FIN SI][SI parcial]únicamente respecto de los servicios de la actividad «{{actividad}}»[FIN SI] a partir del {{fecha de terminación}}.
>
> **SEGUNDA. PAGO.**
>
> 2.1. EL CLIENTE pagará al PRESTADOR los servicios prestados hasta esa fecha, al precio y en el plazo pactados en el CONTRATO.
>
> **TERCERA. OBLIGACIONES QUE SUBSISTEN.**
>
> 3.1. Subsisten, conforme a su texto, las obligaciones del CONTRATO sobre documentación periódica, responsabilidad laboral, no contratación del personal, confidencialidad y datos personales.[SI parcial] Los demás servicios continúan en los términos del CONTRATO.[FIN SI]
>
> Leído que fue el presente convenio por LAS PARTES y manifestándose sabedoras de sus alcances, lo firman de plena conformidad[SI firma autógrafa] en 2 originales[FIN SI], en {{lugar de firma del convenio}}, el {{fecha de firma del convenio}}.

#### CS-4 Anexo B actualizado

Es el Anexo B de 10.1 con los datos vigentes y su propia REPSE_CONTRATO_ANEXO_B_FECHA. Debajo de la fecha agrega: «Sustituye al Anexo B de fecha {{fecha del Anexo B anterior}}.» Se usa cuando solo cambian los lugares o el personal dentro de lo pactado (cláusulas 3.5 y 11.1.9 de CS-1); si cambian los servicios o el precio, se usa CS-6.

#### Datos de los convenios

Se guardan con cada convenio en REPSE_CONTRATO_DOCUMENTOS; no son variables nuevas.

| Dato en el texto | De dónde sale | Validación |
|---|---|---|
| Término pactado originalmente | S: término del contrato original, antes de cualquier prórroga | — |
| Convenios anteriores (fecha, tipo y término de cada prórroga) | S: convenios firmados del contrato, del más antiguo al más reciente. Sin convenios, el antecedente se omite y los demás se recorren | — |
| Nuevo término | Captura | Posterior a REPSE_CONTRATO_FIN |
| Día siguiente al vencimiento | S: REPSE_CONTRATO_FIN + 1 día | — |
| Duración de la prórroga | S: del día siguiente al vencimiento al nuevo término, en meses completos; si no son exactos, en meses y días | — |
| Lo que cambia (CS-6) | Captura, una o más: los servicios · los lugares de prestación · el personal estimado · el precio | Al menos una |
| Fecha en que surte efectos (CS-6) y fecha de terminación (CS-5) | Captura | Dentro de la vigencia del contrato |
| Servicios, lugares, personal, modalidad y precio | Se precargan los vigentes; el responsable los confirma o los cambia. Los campos del contrato toman los valores nuevos al iniciar la prórroga o al surtir efectos el convenio | Las de 1.1 y 3.1 |
| Total o parcial, actividad, causa y parte que incumplió (CS-5) | Captura | Actividad obligatoria si es parcial; parte, si la causa es incumplimiento |
| Lugar y fecha de firma del convenio | Captura; la fecha se imprime en blanco y se registra al firmar, como en 10 | Prórroga: última firma no posterior a REPSE_CONTRATO_FIN |

**Reglas**

- **Antecedentes y declaraciones:** la numeración se recorre cuando un renglón se omite; ningún texto remite a ellos por número.
- **Contrato de la contraparte (sección 5):** los convenios se generan igual. Donde el texto dice «Anexo B del CONTRATO» se imprime «descripción de los servicios del CONTRATO», y la tabla de servicios va sin «(Anexo A)».
- **Bloqueos:** los de 3.1 aplican a CS-3 y CS-6. CS-5 se genera siempre, también con el registro cancelado o vencido.
- **Prórroga firmada después del término:** no se registra como prórroga (cláusula 9.3 de CS-1); el contrato queda Vencido y hace falta uno nuevo.

**Terminación por aviso de una de las partes** (cláusulas 9.2 y 18.1 de CS-1, treinta días hábiles de anticipación): no necesita CS-5. El responsable carga el aviso con su constancia de entrega y la fecha en que surte efectos; ese día el contrato pasa a Terminado y se abre la tarea de reasignar (R6).

### 10.3 CS-2 Anexo REPSE de la prestadora (eliminado)

*Eliminado por decisión del usuario del 21/12/2026 (C-5). La plataforma no genera ningún anexo para el contrato del Cliente: se carga y se revisa (sección 5). El número CS-2 no se reutiliza; el texto anterior queda en el historial del repositorio.*

---

## 11. Variables

### 11.1 Reutilizadas

PATRON_RAZON_SOCIAL, PATRON_TIPO_PERSONA, PATRON_RFC, PATRON_DOMICILIO, PATRON_CURP, PATRON_ACTIVIDAD, PATRON_TELEFONO, PATRON_CORREO, REP_NOMBRE, REP_CARACTER · REPSE_FOLIO, REPSE_VIGENCIA, REPSE_ACTIVIDADES, REPSE_APLICA (Axia RH) · CLIENTE_RAZON_SOCIAL, CLIENTE_RFC, CLIENTE_INSTALACION_*, SERVICIO_CONTRATO_FECHA, CLIENTE_ACTIVIDAD_REPSE, CLIENTE_DECLARACION_FECHA (catálogo de clientes REPSE) · REPSE_ESTADO, REPSE_AVISO_NUMERO, REPSE_AVISO_FECHA, REPSE_RENOVACION_FECHA, REPSE_RENOVACION_FOLIO, REPSE_AVISO_ARCHIVO, REPSE_RENOVACION_ACUSE (F1) · REPSE_MARGEN_PERSONAS, REPSE_TABLA_PLAZOS (base común).

### 11.2 De F2

Las de 1.1, 1.2 y 1.4 con su tipo y validación. Además:

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_CONTRATOS | P (entidad) | Lista de contratos (1.1) | Contraparte obligatoria | Todas las funciones |
| REPSE_CONTRATO_ESTADO | S | Estados de la sección 2 | — | Oficio de asignación; F1-5; F2-5; F3; F4; F5; F6 |

---

## 12. Pendientes que no bloquean la programación

| Pendiente | Qué se programa mientras tanto |
|---|---|
| Corte F2, VII.4: criterio oficial sobre la subcontratación en cadena | Alerta sin bloqueo (F2-4). Si aparece un criterio que confirme la prohibición, es hecho nuevo para replantear el bloqueo |
| Corte F2, VII.5: criterio para la actividad preponderante | Ambas fuentes y análisis del responsable |
| Firma con varios firmantes | Autógrafa con escaneo |
| **CS-1, 19.1 y 19.2:** el Prestador puede suspender el servicio por inactividad o falta de pago; F2 no tiene un estado para esa suspensión | El contrato conserva su estado; el responsable lo anota en el contrato y en el expediente del mes (F5) |
| **SISUB y monto con Por evento** (corte F4, VII.2): no se ha confirmado si el informe exige el monto del contrato | La hoja muestra «Por evento» y los precios del Anexo B (F4, 10) |

---

## 13. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Contrato con una actividad que no está en el aviso vigente | Bloqueo con botón a F1 «Solicita la actualización» |
| 2 | REPSE_ESTADO = Vencido con renovación en trámite; generar contrato | Se genera; carátula con la vigencia concluida, la fecha y el folio de ingreso; Anexo A con el aviso y el acuse de la renovación |
| 3 | REPSE_ESTADO = Vencido; generar contrato o pasar a Vigente uno cargado | Bloqueo |
| 4 | Tercero «Sí, mismo servicio» | Sin bloqueo; texto de 3.3 con casilla; REPSE-PG-01 en el panel general |
| 5 | Tercero «Sí, servicio distinto» | Cláusula 3.7 impresa; alta en el catálogo de proveedores y contrato en posición Contratante en preparación |
| 6 | Contrato firmado sin verificación F2-3 | No pasa a Vigente; mensaje con el requisito |
| 7 | Verificación con coincidencia y sin análisis | No se guarda |
| 8 | Contrato de la contraparte con «No cumple» en número de personas | Decisión: pedir al Cliente que lo complete o «Con faltante de contenido mínimo» con rojo permanente; los oficios se permiten |
| 9 | Hoy = término − 60 días sin prórroga | Amarillo; a 30, rojo; al vencer, Vencido y tarea a Axia RH de reasignar |
| 10 | Prórroga sin verificación nueva | CS-3 no se genera |
| 10 bis | Segunda prórroga, de seis meses, sin cambios en servicios ni precio | Antecedentes: contrato original, su vigencia, la primera prórroga con su término y el vencimiento; duración «seis meses» con inicio y fin; servicios, lugares, personal y precio impresos completos |
| 10 ter | Convenio de prórroga con última firma posterior a REPSE_CONTRATO_FIN | No se registra como prórroga; contrato Vencido |
| 11 | 12 personas asignadas a un lugar con 8 en el Anexo B, margen 20 % | Amarillo y propuesta de CS-4; rojo al mes |
| 12 | Cancelación notificada con 2 contratos CS-1 y 2 de la contraparte, uno con aviso de cancelación pactado y otro sin él | 3 correos preparados con plazo de 5 días hábiles, dos citan la cláusula 11.4 y uno «nuestro contrato» sin cláusula; 1 marcado «Sin obligación pactada»; contratos «Suspendido por registro» |
| 13 | Baja de una de dos actividades del contrato | Contrato Vigente con la actividad suspendida; aviso F2-5 con el texto de baja |
| 14 | Generar CS-1 con REPSE_CONTRATO_NO_CONTRATACION = No | Sin cláusula 15.2; las demás conservan su número |
| 15 | Modalidad Por evento sin monto | Se genera; solo se imprime 5.1.1; la carátula dice «Conforme a los servicios efectivamente prestados en el mes»; Anexo B con precio por servicio |
| 16 | Modalidad Iguala o Mixto sin REPSE_CONTRATO_MONTO | Bloqueo con enlace al campo |
| 17 | Cliente persona física | Sin renglones de datos constitutivos ni de representante, con CURP; sin declaración I.2; la I.6 conserva su número y la 19.4 la cita bien |
| 18 | Generar CS-1 sin archivo del aviso en Registro | Bloqueo «Falta el aviso de registro. Cárgalo en Registro.» |
| 19 | Entregas: opiniones y «otra» con periodicidad bimestral | Anexo C con dos renglones; 2.2 y 6.3 lo mencionan |
| 20 | Sin entregas contractuales | Sin Anexo C ni sus menciones; el Anexo D conserva su letra |
| 20 bis | Entregas: solo opiniones y acuses · lista del personal | Sin el párrafo de autorización · con él |
| 21 | Contrato de la contraparte en posición Prestadora | La plataforma no ofrece generar ningún anexo; pide el ejemplar firmado y la lista de revisión |
| 22 | Aviso de terminación de una parte cargado con fecha de efectos | Vigente hasta esa fecha; después, Terminado y tarea de reasignar, sin CS-5 |
| 23 | Generar CS-1 con firma autógrafa | 32.1 dice «firma autógrafa» y el cierre «en 2 originales»; no se imprime el texto de firma electrónica |

---

## Impacto en el sistema

- **Variables nuevas de Axia REPSE (C-4, 21/12/2026; encargo a Axia Plataforma para el diccionario).** Ninguna existe en la v1.27:

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_CONTRATO_OBJETO | Del contrato | Texto breve | Obligatoria para generar CS-1 o CC-1 | Carátula; cláusula 3.1 |
| REPSE_CONTRATO_CONCEPTO_FACTURA | Del contrato | Texto | Obligatoria para generar CS-1 o CC-1 | Carátula; cláusula 6.1 |
| REPSE_CONTRATO_MODALIDAD_PAGO | Del contrato | Por evento · Iguala · Mixto | Obligatoria, sin valor por omisión | Un solo inciso de 5.1; monto en la carátula y en el Anexo B; validación de REPSE_CONTRATO_MONTO |
| REPSE_CONTRATO_LUGAR_FIRMA | Del contrato | Texto: ciudad y entidad | Obligatoria para generar CS-1 o CC-1 | Carátula, último renglón |
| REPSE_CONTRATO_ANEXO_B_FECHA | Del contrato, por versión del Anexo B | Fecha | Obligatoria en cada Anexo B | Anexo B; CS-4; REPSE_CONTRATO_DOCUMENTOS |
| REPSE_CONTRATO_SERVICIO_PRECIO | Del contrato, por servicio de REPSE_CONTRATO_ACTIVIDADES | Texto: importe y unidad | Obligatoria por servicio para generar CS-1 o CC-1 | Anexo B, tabla de servicios |
| REPSE_CONTRATO_COTIZACION | Del contrato | Archivo PDF | Opcional | Anexo B, punto 3 |
| REPSE_CONTRATO_ENTREGA_OTRA_PERIODICIDAD | Del contrato, por cada «otra» de REPSE_CONTRATO_ENTREGAS | Texto | Obligatoria si se marcó «otra» | Anexo C |
| REPSE_AVISO_ARCHIVO | S, de REPSE_AVISOS (F1) | Archivo PDF del aviso vigente | Sin archivo no se genera CS-1 | Anexo A |
| REPSE_RENOVACION_ACUSE | S, de REPSE_TRAMITES (F1) | Archivo del acuse de la renovación | Obligatoria con «Vencido con renovación en trámite» | Anexo A |

- **Campos con nombre de listas que ya existen** (no son variables nuevas): REPSE_CONTRATO_SERVICIO_DESCRIPCION y REPSE_CONTRATO_SERVICIO_ACTIVIDAD (de REPSE_CONTRATO_ACTIVIDADES); REPSE_CONTRATO_LUGAR_NOMBRE, _LUGAR_TIPO, _LUGAR_DOMICILIO y _LUGAR_PERSONAS (de REPSE_CONTRATO_LUGARES); REPSE_CONTRATO_ENTREGA_OTRA (de REPSE_CONTRATO_ENTREGAS).
- **Cambia una validación:** REPSE_CONTRATO_MONTO es obligatoria solo con Iguala o Mixto.
- **Cambian los valores de REPSE_CONTRATO_VIA (C-5):** en posición Prestadora, Modelo de la Empresa · Contrato de la contraparte. El valor «con Anexo REPSE» queda solo para la posición Contratante (F3).
- **Variables nuevas que decide Axia RH** (encargo del 21/12/2026): PATRON_ACTA_DATOS, REP_PODER_DATOS, PATRON_CUENTA_COBRO, CLIENTE_ACTA_DATOS, CLIENTE_REP_PODER_DATOS, CLIENTE_CURP y CLIENTE_TELEFONO (1.4).
- **Se precisan:** REPSE_CONTRATO_POSICION, REPSE_CONTRATO_PROVEEDOR, REPSE_CONTRATO_PERSONAL_PROVEEDOR y REPSE_CONTRATO_AREA_USUARIA (de F3) son campos de esta entidad; REPSE_RENOVACION_FECHA y REPSE_RENOVACION_FOLIO se calculan en F1.
- **Documentos nuevos para el catálogo de la plataforma:** CS-1 Contrato (Prestadora), CS-3 Convenio de prórroga, CS-4 Anexo B actualizado, CS-5 Convenio de terminación, CS-6 Convenio modificatorio (encargo a Axia Plataforma: tipos de documento y firma).
- **Variables de Axia RH que se leen de otro origen con Axia REPSE** (encargo del 17/12/2026): SERVICIO_CONTRATO_FECHA, CLIENTE_ACTIVIDAD_REPSE, CLIENTE_DECLARACION_FECHA.
- **Variables nuevas del catálogo de clientes REPSE, de Axia RH** (encargo del 17/12/2026): CLIENTE_TIPO_PERSONA, CLIENTE_DOMICILIO_FISCAL, CLIENTE_REP_NOMBRE, CLIENTE_REP_CARACTER, CLIENTE_CORREO_ENTREGAS, CLIENTE_OBJETO_SOCIAL, CLIENTE_ACTIVIDAD_PREPONDERANTE.
- **Textos:** CS-1 aprobado por el usuario el 21/12/2026 (C-4). CS-2 eliminado por el usuario el mismo día (C-5). CS-3, CS-5 y CS-6 aprobados el mismo día (C-6). No quedan textos de la prestadora por revisar.
