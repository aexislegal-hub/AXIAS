# AXIA REPSE — Base común de la línea

Especificación para programación · versión 1.7 · 23/12/2026 · Hilo «Redactar especificaciones para programación» de Axia REPSE. **Aprobaciones del usuario provisionales hasta su revisión final** (instrucciones del proyecto, sección 12).

**Fuentes:** registro de decisiones de Axia REPSE (D1 a D8, C-1, C-2 y las decisiones de cada función); cortes F1 a F6, F3 y del autodiagnóstico (sección VI de cada uno, con sus notas de Cerebro); respuestas de Axia Plataforma del 19/12/2026 (`axia-plataforma/encargos-para-axia-repse.md`); especificaciones de Axia Plataforma vigentes (usuarios y perfiles v1.13, notificaciones v1.4, reglas de pantallas y documentos v1.6, calendario común v1.1, plan anual v1.6, bitácora y conservación v1.5); diccionario único v1.27, sección 14.

**Nota de Cerebro (21/12/2026, C-7 a C-9), versión 1.3:** condiciones del aviso de privacidad en los envíos (7), asignación de personas leída de Axia RH (9) y estado de las dependencias (12).

**Nota de Cerebro (21/12/2026, C-10 y C-12), versión 1.5:** las entregas que ninguna ley exige y llevan datos de personas solo incluyen a quien las autorizó (7 y 9).

**Nota de Cerebro (23/12/2026, C-18), versión 1.6:** regla de diagrama y documentos de referencia (0) y estado de los encargos a Axia Plataforma (12).

**Qué contiene:** lo que comparten todas las funciones de la línea, para que ninguna especificación lo repita: arquitectura, posiciones, responsables, permisos, semáforo, tablas con vigencia, notificaciones de autoridad, revisión mensual, lector de XML, envíos a externos, panel general, plan anual, calendario y conservación. Cada especificación de función remite aquí.

---

## 0. Convenciones

- **Términos.** «La Empresa» es la usuaria de la plataforma. En posición de prestadora, su contraparte es **«el Cliente»**; en posición de contratante, **«el Proveedor»**. En los textos que se imprimen rigen «la Empresa» y «la Persona Trabajadora» (`base-comun/arquitectura-y-convenciones.md`). Arial en todos los documentos.
- **Alineación** (usuario, 23/12/2026; C-19): el cuerpo de los documentos va justificado. Títulos, subtítulos, tablas y bloques de firma conservan la alineación de su modelo; los datos dentro de las tablas van a la izquierda, como en Axia NOMs y Axia CYA.
- **Diagrama y documentos de referencia** (regla de la familia, decisión del usuario del 23/12/2026; `base-comun/arquitectura-y-convenciones.md`): **hoy ningún documento de esta línea los lleva.** Los contratos, convenios y anexos, los modelos de evidencia, los expedientes y carpetas, los correos y el informe del autodiagnóstico quedan fuera de la regla, y las guías de F3 y F6 son textos de pantalla. Si una guía se entrega algún día como documento impreso, lleva los dos anexos, con el formato único de Axia Compliance.
- **Variables:** `{{MAYÚSCULAS_CON_GUION_BAJO}}`. **Condiciones:** `[SI condición] … [FIN SI]`. Las marcas nunca se imprimen.
- **Niveles de captura:** **E** empresa · **O** organigrama · **A** alta · **V** evento · **P** configuración propia de Axia REPSE (por Empresa) · **T** tabla con vigencia administrada por AEXIS · **S** calculada por el sistema, no editable · **B** bitácora, no editable por nadie.
- **Prefijo REPSE_ compartido** (diccionario 12.1): REPSE_FOLIO, REPSE_VIGENCIA, REPSE_ACTIVIDADES (REPSE_ACT_NUMERO, REPSE_ACT_DESCRIPCION), REPSE_EMPRESA, REPSE_APLICA y REPSE_LUGAR_TIPO son de Axia RH. Esta línea las lee y, con F1-1, las actualiza desde su captura, sin cambiar su dueño. Las demás REPSE_ de estas especificaciones son de Axia REPSE.
- **Cifras que cambian** (plazos de autoridad, multas, umbrales de tamaño, muestra de entrevistas) viven solo en las tablas de la sección 6. Nunca en el código ni en los textos.
- **Fechas:** formato largo en los documentos («20 de diciembre de 2026»); fecha y hora con horas y minutos en bitácora.
- **Días hábiles:** cada renglón de REPSE_TABLA_PLAZOS dice qué capa de días inhábiles usa (6.1). Los plazos ante una autoridad usan CAL_INHABILES_AUTORIDAD de esa autoridad y se recorren al siguiente día hábil (notificaciones v1.4, 7.2). Los plazos internos y contractuales usan el calendario de días inhábiles de la Empresa. El conteo empieza el día hábil siguiente al hecho.
- **Verificación de fuentes:** lo marcado ◐ o ✘ en los cortes no se programa como afirmación. Donde una regla depende de un pendiente, la especificación lo marca **[DEPENDE …]** y dice qué se programa mientras tanto (PROGRAMACION.md, «Partes provisionales»).
- **Sin marca.** Ningún documento ni correo que recibe un Cliente, un Proveedor o una autoridad lleva marca AEXIS ni AXIA. La única excepción es el informe del autodiagnóstico (F7), que es de AEXIS.
- **La plataforma registra, nunca genera evidencia** (F5-R, R1). Nada se fecha hacia atrás; lo que se corrige se sustituye y ambas versiones se conservan.

---

## 1. Arquitectura

### 1.1 Línea contratada

- Axia REPSE se contrata aparte (O1). Sus pantallas solo existen con LINEA_ESTADO = Activa para Axia REPSE (usuarios y perfiles, 13).
- **Sin Axia REPSE**, Axia RH captura folio, vigencia, actividades y catálogo de clientes REPSE como hoy (F1-1, F2-9), y la NOM-017 captura los datos mínimos del proveedor en la tabla REPSE_PROVEEDORES (D7). Al contratar la línea, esos datos se completan sin recaptura.

### 1.2 Funciones y su relación

| Función | Especificación | Prioridad | Posición | Qué decide |
|---|---|---|---|---|
| F1 | `F1-registro.md` | A | Prestadora | Registro de la Empresa: trámites, avisos, estado (REPSE_ESTADO), notificaciones de autoridad, revisión mensual |
| F2 | `F2-contratos.md` | A | Ambas (entidad única) | Contrato de servicios como entidad, estados, verificación del objeto, modelo y convenios de la prestadora |
| F3 | `F3-contratante.md` | A (segunda etapa, D1) | Contratante | Catálogo único de proveedores, verificación, visto bueno de pago, documentación de cada pago, estado del riesgo, Anexo REPSE del contratante |
| F4 | `F4-obligaciones-periodicas.md` | A | Prestadora | Carga mensual, ICSOE y SISUB, paquete por Cliente y mes de cobro |
| F5 | `F5-materialidad.md` | A | Ambas | Expediente por contrato y mes, niveles Base y Reforzado, evidencia, confirmación, congruencia |
| F6 | `F6-inspecciones.md` | B | Ambas | Variantes del expediente, tablero de preparación, diligencias, carpeta del Cliente y del beneficiario |
| F7 | `F7-autodiagnostico.md` | C | Prospecto (fuera de la línea, D6) | Autodiagnóstico público y gratuito; plan de arranque al contratar |

### 1.3 Una Empresa en las dos posiciones (sin duplicar datos)

- **Una sola entidad de contratos** (REPSE_CONTRATOS, F2) con REPSE_CONTRATO_POSICION = Prestadora · Contratante (F3-R, R1). Número, fechas, actividades, lugares, personas, monto, documentos, estados, verificación del objeto, expediente de F5 y conservación son los mismos campos en las dos posiciones. Lo que cambia por posición lo dice la especificación de F2 (sección 1.3).
- **Una sola revisión mensual** (REPSE_REVISIONES, 4) con un renglón por Proveedor.
- **Un solo registro de notificaciones de autoridad** (REPSE_NOTIFICACIONES, 3).
- **Un solo expediente por contrato y mes** (REPSE_EXPEDIENTES, F5) para las dos posiciones.
- **Un solo lector de XML** (5) para los CFDI emitidos (F4) y recibidos (F3).
- **RFC en los dos catálogos** (clientes REPSE y proveedores): alerta amarilla «Este RFC es tu Cliente y tu Proveedor» y factor de Reforzado en los contratos de ambos (F3-R, R5).

### 1.4 Menú de la línea

| Pantalla | Función | Se muestra |
|---|---|---|
| Registro | F1 | Siempre, salvo que la Empresa no tenga registro ni contratos en posición Prestadora y sí contratos en posición Contratante |
| Contratos | F2 (con filtro por posición) | Siempre |
| Proveedores | F3 | Si existe al menos un contrato en posición Contratante o un proveedor en el catálogo |
| Obligaciones periódicas | F4 | Con la misma regla que Registro |
| Materialidad | F5 | Siempre |
| Inspecciones | F6 | Siempre |
| Configuración de Axia REPSE | Esta base, 2 | Administrador y Consultoría |

Cada pantalla abre con **lo que hay que hacer**, en frases con verbo («Presenta la renovación este mes»), y debajo el detalle. Ninguna pantalla pide un dato que el sistema ya tiene o puede calcular (reglas de pantallas 2.4): lo muestra precargado en gris.

---

## 2. Responsables y configuración propia

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_RESPONSABLE | P | Usuario de la plataforma | Obligatoria al activar la línea | Destinatario por omisión de toda tarea y alerta de la línea |
| REPSE_RESPONSABLE_INFORMES | P | Usuario | Opcional; por omisión REPSE_RESPONSABLE | ICSOE, SISUB, carga mensual (F4) |
| REPSE_RESPONSABLE_PAQUETES | P | Usuario | Opcional; por omisión REPSE_RESPONSABLE | Paquetes a Clientes (F4) |
| REPSE_RESPONSABLE_PROVEEDORES | P | Usuario | Opcional; por omisión REPSE_RESPONSABLE | Tareas de F3 |
| REPSE_AUTORIZADOR_EXCEPCIONES | P | Usuario | Por omisión el Administrador de la Empresa; nunca igual a REPSE_RESPONSABLE_PROVEEDORES | Visto bueno por excepción (F3-3) |
| REPSE_DESTINO_PAGOS, REPSE_DESTINO_FISCAL | P | Usuarios o correos internos | Al menos uno de cada uno si hay contratos en posición Contratante | Avisos de visto bueno y de complementaria (F3) |
| REPSE_CONTRATO_RESPONSABLE | Del contrato | Usuario | Opcional; por omisión REPSE_RESPONSABLE | Tarea mensual de evidencia (F5) |
| REPSE_MARGEN_PERSONAS | P | Porcentaje | Por omisión 20; de 0 a 100 | Alerta de personas fuera del Anexo B (F2-7) |
| REPSE_UMBRAL_REFORZADO | P | Porcentaje | Por omisión 10; de 1 a 100 | Nivel Reforzado por participación (F5-2) |
| REPSE_ATIENDE_VISITAS | P | Por domicilio: persona designada, suplente, documento de facultades | Ver F6 | Indicador 3 y avisos de diligencia (F6) |

**Regla:** si un usuario responsable se da de baja, sus tareas pasan a REPSE_RESPONSABLE y, si el responsable general es quien se da de baja, al Administrador de la Empresa, con alerta para designar uno nuevo (usuarios y perfiles, 8.5).

---

## 3. Notificaciones de autoridad (REPSE_NOTIFICACIONES)

Un solo registro para todo plazo de autoridad de la línea (C-1). Lo usan F1 (STPS), F4 (requerimientos de corrección del IMSS y del INFONAVIT), F6 (diligencias) y F3 (requerimiento a la Empresa como responsable solidaria).

| Campo | Tipo | Validación |
|---|---|---|
| Autoridad | STPS · IMSS · INFONAVIT · SAT | Obligatorio |
| Tipo | Requerimiento de información en trámite · Inicio de procedimiento de cancelación · Resolución de negativa · Resolución de cancelación · Requerimiento de corrección de informe · Oficio de constatación · Orden de inspección de subcontratación · Orden de inspección transversal · Emplazamiento o requerimiento documental · Visita o requerimiento del SAT (incluido el art. 49 Bis del CFF) · Requerimiento del IMSS · Requerimiento del INFONAVIT · Requerimiento a la Empresa como responsable solidaria · Otra | Obligatorio |
| Fecha de notificación | Fecha | Obligatoria; no posterior a hoy |
| Plazo | Número y unidad (días hábiles o naturales) | El del documento; si no lo dice, el de REPSE_TABLA_PLAZOS para el tipo |
| Vencimiento | Fecha | S, con la capa de días inhábiles de la autoridad |
| Ligas | Trámite (F1), informe (F4), diligencia (F6), Proveedor (F3), contratos | Según el tipo |
| Respuesta | Archivo, fecha, acuse | Acuse obligatorio para «Respondida» |
| Estado | Registrada → En plazo → Respondida · Plazo vencido → Concluida | — |
| Archivo de la notificación | Archivo | Obligatorio, salvo que la Empresa marque «sin documento» con nota |

**Alertas:** al registrar, a la mitad del plazo y el día hábil anterior al vencimiento, a REPSE_RESPONSABLE y al Administrador. Rojo con cuenta regresiva mientras esté En plazo. Cada notificación abierta aparece en el panel general (8).

---

## 4. Revisión mensual (REPSE_REVISIONES)

Una sola tarea manual al mes (F1-4, D4), con un renglón por cosa que se revisa. Se abre el día 1 y vence el último día del mes (plazo interno). También se abre, fuera de su ciclo, en el mes en que se presenta un trámite de F1.

| Renglón | Posición | Resultado | Archivo |
|---|---|---|---|
| Padrón público: registro de la Empresa (Folio REPSE, aviso, vigencia y actividades iguales a los del sistema) | Prestadora | Coincide · No coincide · No localizado | Captura o PDF de la consulta |
| Opinión de cumplimiento del SAT | Prestadora | Positiva · Negativa · Sin opinión | PDF |
| Opinión de cumplimiento del IMSS | Prestadora | Ídem | PDF |
| Opinión de cumplimiento del INFONAVIT | Prestadora | Ídem | PDF |
| Notificaciones de la STPS (revisión del medio que la Empresa use) | Prestadora | Sin notificaciones · Con notificación (se registra en 3) | — |
| Afiliación al Instituto FONACOT (lee FONACOT_AFILIACION_ESTADO de Axia RH; sin Axia RH, se captura en esa variable) | Prestadora | Afiliada · Otro | — |
| Por cada Proveedor con contrato Vigente en posición Contratante: padrón (registro y cada actividad contratada) | Contratante | Vigente · Vencido con renovación en trámite · Vencido · Cancelado · No localizado | Captura o PDF |
| Ídem, en Reforzado: opiniones del Proveedor (SAT, IMSS, INFONAVIT) | Contratante | Positiva · Negativa · Sin opinión | PDF |

- **Resultado por renglón obligatorio** para cerrar la revisión; quién y cuándo, en bitácora.
- **Renglón del Proveedor:** su resultado crea una verificación en REPSE_PROVEEDOR_VERIFICACIONES (F3) sin recaptura.
- **Automatización** solo si el programador confirma factibilidad: padrón (pregunta F-2 de la corrida 7) y opiniones por QR o folio (F-3). Mientras tanto, manual con archivo. **[DEPENDE PLATAFORMA F-2, F-3]**
- **Semáforo:** amarillo desde el día 1 mientras esté abierta; rojo desde el día 1 del mes siguiente sin cerrar. Un renglón con resultado adverso genera la alerta de su función (F1, F3) aunque la revisión se cierre.

---

## 5. Lector de XML de CFDI

Un solo componente para F4 (CFDI de ingreso, complementos de pago, nómina de la Empresa) y F3 (CFDI recibidos del Proveedor y nómina del Proveedor). **No consulta al SAT** (D4); el estatus del CFDI ante el SAT solo si el programador confirma factibilidad (F-1). **[DEPENDE PLATAFORMA F-1, F-4]**

| Tipo de CFDI | Datos que se leen |
|---|---|
| Ingreso (emitido o recibido) | UUID, RFC emisor y receptor, fecha, total, método de pago (PUE · PPD), forma de pago |
| Complemento de pago | UUID del complemento, UUID relacionados, fecha de pago, monto; si es factible, número de operación y cuenta ordenante |
| Nómina | UUID, RFC del emisor (patrón), CURP, NSS, salario base de cotización, periodo de pago, fecha de pago; días de incapacidad (nodo de incapacidades) y deducción por crédito de vivienda (tipo 010) para el SISUB (F4, 3.4; C-16) |

- **Validaciones:** XML válido; UUID único en su entidad (repetido: se rechaza con el motivo «Este CFDI ya está cargado»); lote o ZIP admitidos.
- **Asociación:** el CFDI de ingreso se liga a un Cliente por RFC receptor y el recibido a un Proveedor por RFC emisor; si el RFC no está en el catálogo, amarillo y botón «Dar de alta».
- Los XML de nómina son datos de personas trabajadoras: acceso según 9.

---

## 6. Tablas con vigencia (T, administradas por AEXIS en el editor de tablas globales)

Toda tabla tiene fecha de inicio de vigencia obligatoria, fuente y estado de verificación (✔ · ◐ · ✘). Un cálculo usa el renglón vigente a la fecha del hecho. Lo que se calculó con un renglón anterior no se recalcula.

### 6.1 REPSE_TABLA_PLAZOS

Columnas: clave · plazo · unidad · capa de días inhábiles (STPS · IMSS · INFONAVIT · SAT · Empresa) · tipo (normativo · contractual · interno) · fuente · estado. **La clave es el identificador del renglón dentro de la tabla, no una variable del diccionario:** las especificaciones la citan en MAYÚSCULAS (por ejemplo, VENTANA_MESES) para que el código lea siempre la tabla y nunca escriba el valor.

| Clave | Plazo | Unidad | Capa | Tipo | Fuente y estado | Usa |
|---|---|---|---|---|---|---|
| VENTANA_MESES | 3 | Meses calendario anteriores al mes de vencimiento | — | Normativo | Disposiciones, Décimo Sexto (2024) ✔ | F1, F7 |
| VENTANA_INTERNO_MESES | 1 | Meses desde el inicio de la ventana | — | Interno | F1-3 | F1 |
| RESOLUCION_HASTA_10 | 5 | Días hábiles | STPS | Normativo | Acuerdo de 2026, art. Quinto ✔ (C-15) | F1 |
| RESOLUCION_MAS_10 | 20 | Días hábiles | STPS | Normativo | Se usa el más largo mientras no se cierre 15 o 20 (corte F1, VII.2) ◐ | F1 |
| UMBRAL_TAMANO | 10 | Personas trabajadoras (PLANTILLA_NUM a la fecha de presentación) | — | Normativo | Acuerdo de 2026 ✔ | F1 |
| EMISION_TRAS_REQUERIMIENTO | 3 | Días hábiles | STPS | Normativo | LFT 15 ✔; hábiles: Disposiciones, Décimo ✔ (C-15) | F1 |
| AUDIENCIA_CANCELACION | 5 | Días hábiles | STPS | Normativo | Décimo Quinto ✔ | F1 |
| AVISO_RENOVACION_CLIENTES | 5 | Días hábiles desde la carga del aviso | Empresa | Interno | F1-5 | F1 |
| AVISO_CANCELACION_CONTRAPARTE | 5 | Días hábiles desde la notificación | Empresa | Contractual | CS-1, 11.4 (F2-5); CC-1, 11.4; Anexo del contratante, A7 | F2, F3 |
| TERMINO_AMARILLO | 60 | Días naturales antes del término | — | Interno | F2-6 | F2 |
| TERMINO_ROJO | 30 | Días naturales antes del término | — | Interno | F2-6 | F2 |
| VERIFICACION_CLIENTE_MESES | 12 | Meses sin repetir la verificación del objeto | — | Interno | Corte F2, VI.3 | F2 |
| MARGEN_ROJO_MESES | 1 | Meses fuera del margen del Anexo B | — | Interno | Corte F2, VI.3 | F2 |
| CARGA_MENSUAL | 20 | Día del mes siguiente | — | Interno | F4-1 | F4 |
| INFORME_DIA | 17 | Día de enero, mayo y septiembre, recorrido al siguiente hábil | IMSS (ICSOE) · INFONAVIT (SISUB) | Normativo | LSS 15-A ✔; Ley del INFONAVIT 29 Bis ✔ | F4 |
| AVISO_ACTUALIZACION | Último día | De enero, mayo y septiembre | IMSS | Normativo | Acuerdo del IMSS de 2026 ✔ | F4 |
| INFORME_ROJO | 3 | Días hábiles antes del vencimiento | IMSS · INFONAVIT | Interno | F4 | F4 |
| COMPLEMENTARIAS_MAX | 4 | Por periodo | — | Normativo | Reglas del ICSOE ✔ | F4 |
| CORRECCION_IMSS | 10 | Días hábiles | IMSS | Normativo | ✔ | F4 |
| DOC_IVA | Último día | Del mes siguiente al cobro o al pago | — | Normativo | LIVA 5o. fr. II ✔ | F3, F4 |
| DOC_ISR | Último día | Del mes siguiente al cobro o al pago | — | Interno (igual al del IVA) | F4-2, F3-4 | F3, F4 |
| PAQUETE_PROPUESTA | 18 | Día del mes siguiente al cobro | — | Interno | F4 | F4 |
| PAQUETE_ROJO | 5 | Días hábiles antes del vencimiento | Empresa | Interno | F4 | F4 |
| SIN_COBRO | 30 | Días naturales desde la emisión del CFDI | — | Interno | F4-3 | F4 |
| EVIDENCIA_ENTREGA | 5 | Día hábil del mes siguiente | Empresa | Contractual | CS-1, 10.3 | F5 |
| CONFIRMACION_SOLICITUD | 1 a 5 | Días del mes siguiente | — | Interno | F5 | F3, F5 |
| CONFIRMACION_TACITA | 10 | Días hábiles desde la recepción | Empresa | Contractual | CS-1, 10.4; CC-1, 10.4; Anexo del contratante, A9 | F3, F5 |
| CIERRE_MES | Último día | Del mes siguiente | — | Interno | F5, R8 | F5 |
| SIN_FACTURAR_MESES | 2 | Meses seguidos | — | Interno | F5, R4 | F5 |
| PERDIDA_MESES | 3 | Meses seguidos | — | Interno | Corte F5, VI.5 | F5 |
| DOCPROV_RECORDATORIO | 10 | Días naturales antes del vencimiento | — | Interno | F3-4 | F3 |
| DOCPROV_ROJO | 5 | Días hábiles antes del vencimiento | Empresa | Interno | F3-4 | F3 |
| EXCEPCION_FACTOR_MESES | 6 | Meses | — | Interno | F3-5 | F3 |
| INFO_INSPECCION_PROVEEDOR | 2 | Días hábiles | Empresa | Contractual | CC-1, 11.5; Anexo del contratante, A8 | F3 |
| OBSERVACIONES_ACTA | 5 | Días hábiles tras el acta de inspección | STPS | Normativo | RGITAS 36 ✔; hábiles: LFPA 28 ✔ (C-15) | F6 |
| ART_49_BIS | 5 | Días hábiles | SAT | Normativo | CFF 49 Bis ✔ | F6 |
| CSF_ANTIGUEDAD | 3 | Meses | — | Interno | F6, R7 | F6 |
| MUESTRA_ENTREVISTAS | 1 a 50: 100 % · 51 a 100: 50 % · más de 100: 40 % | Personas asignadas por lugar | — | Normativo | Protocolo, tabla 1 ✔ | F6, F7 |

Los renglones normativos marcados ◐ se programan con el valor indicado y se revisan al cerrarse el pendiente; cambiar un valor es cambiar la tabla, no el código.

### 6.2 REPSE_TABLA_REQUISITOS

Requisitos del trámite del registro por modalidad (inscripción · renovación · actualización) y tamaño (hasta UMBRAL_TAMANO · más). Columnas: requisito, modalidad, tamaño, fuente, estado, documento de la plataforma que lo respalda (DOC_EMPRESA_TIPO o variable).

| Requisito | Hasta diez | Más de diez | Respaldo en la plataforma |
|---|---|---|---|
| Formulario en línea | ✔ | ✔ | — |
| Constancia del RFC o acta constitutiva con objeto social vigente | ✔ | ✔ | CSF, ACTA (entrevista inicial) |
| Identificación oficial, poder notarial | — | ✔ | PODER (entrevista inicial) |
| Comprobante de nómina, registro patronal, cédula de determinación de cuotas del SUA | — | ✔ | Carga mensual (F4); CENTRO_REGISTRO_PATRONAL |
| Al corriente fiscal y de seguridad social a la fecha de la solicitud | ✔ | ✔ | Revisión mensual (4) |
| Cuestionario de carácter especializado por actividad | ✔ | ✔ | — |
| Afiliación al Instituto FONACOT (C-2) | ✔ | ✔ | FONACOT_AFILIACION_ESTADO (Axia RH) |

Fuente: Disposiciones, Octavo; acuerdo de 2026, arts. Primero y Tercero ✔; afiliación al Instituto FONACOT, hecho confirmado por el usuario (20/12/2026).

### 6.3 REPSE_TABLA_CONSECUENCIAS

Textos de alerta de F4 y F6, e informe de F7. **Solo se muestra una cifra si el renglón está ✔** (AD-3); un renglón ◐ o ✘ se muestra sin cifra.

| Clave | Conducta | Fuente | Consecuencia | Vigente desde | Estado | Cifra visible |
|---|---|---|---|---|---|---|
| T1 | Subcontratación de personal o prestar sin registro | LFT 1004-C | Multa de 2,000 a 50,000 UMA; alcanza también a quien se beneficia | 24/04/2021 | ✔ para el rango (AD-3) | Sí |
| T2 | No permitir la inspección | LFT 1004-A | Multa de 250 a 5,000 UMA y presunción de no tener la información | 24/04/2021 | ✔ | Sí |
| T3 | No presentar o presentar fuera de plazo el ICSOE | LSS 304-A fr. XXII y 304-B fr. V | Multa de 500 a 2,000 UMA | 24/04/2021 | ✔ (C-15) | Sí |
| T4 | No presentar el SISUB | Ley del INFONAVIT y reglas; Reglamento de multas del INFONAVIT, arts. 6 fr. XVIII y 8 fr. IV | Posible multa de 251 a 300 UMA por no dar información exigida por la Ley (el reglamento no menciona el 29 Bis); el INFONAVIT informa a la STPS ✔ | — | ◐ (C-15) | No |
| T5 | No entregar al Cliente la información de LISR y LIVA | CFF 81 fr. XLV y 82 fr. XLI | Multa de $196,540.00 a $393,090.00 por cada obligación de entregar información no cumplida; revisar con el Anexo 5 de la RMF 2027 | 01/01/2026 | ✔ (C-15) | Sí |
| T6 | Causas de negativa o cancelación del registro | Disposiciones, Décimo Cuarto y Décimo Quinto | Negativa o cancelación; baja del padrón | 25/05/2021 | ✔ | Sin cifra |
| T8 | Para el Cliente o la contratante: falta de documentación | LISR 27 fr. V; LIVA 5o. fr. II | No deducible; IVA no acreditable | 01/08/2021 | ✔ | Sin cifra |
| T9 | CFDI que no ampara una operación real (emisor) | CFF 29-A fr. IX y 49 Bis | Suspensión de la emisión de CFDI; resolución en un máximo de veinticuatro días hábiles; publicación; vista penal. Efecto en el Cliente: publicado el emisor en el DOF, tiene 30 días naturales para presentar complementaria; si no, se le restringe temporalmente el certificado de sello digital (CFF 49 Bis fr. X ✔, C-15) | 01/01/2026 | ✔ | Sin cifra |

T7 queda sustituido por T9 en lo que se refiere al emisor y no se carga. Las cifras en pesos se calculan con la tabla de UMA de la base común, a la fecha que se indique.

---

## 7. Envíos a externos

- **Medio:** correo a la contraparte con **enlace de descarga, nunca adjunto**, cuando lleva datos de personas trabajadoras (paquetes, carpetas, versión para el Cliente). Vence a los NOTIF_ENLACE_DIAS; entrega, rebote, apertura y descarga quedan en NOTIF_ENVIO_EXTERNO (notificaciones v1.4, 8.5 y 10; usuarios 11).
- **Nunca automático.** La plataforma prepara; el responsable revisa, quita o corrige y confirma, uno por uno o en lote (F4-5). Un envío con faltantes se confirma uno por uno.
- **Destinatario:** el correo del contrato o del catálogo: CLIENTE_CORREO_ENTREGAS (paquetes, avisos), REPSE_CONTRATO_CONTACTO (confirmaciones, carpeta), REPSE_PROVEEDOR_CORREO (solicitudes a proveedores).
- **Aviso de privacidad (posición Prestadora; C-7).** Todo envío a un Cliente con datos de personas trabajadoras (paquete, lista del personal, versión para el Cliente de F5, carpeta de F6) cumple F4, 4.5: solo personas con renglón en ese contrato, ya informadas por el aviso; y el primer envío a cada Cliente, y el primero tras cada versión nueva, lleva el texto del aviso y las finalidades. Si el Cliente ya lo recibió con otro envío, no se repite.
- **Autorización de la persona (C-12).** Lo que ninguna ley exige (lista del personal, cédula limitada, nombres en la versión para el Cliente de F5 y en la carpeta de F6 sin inspección informada) solo incluye a quien tiene AVISO_CLIENTES_CONSENT = Sí. Los CFDI de nómina, los comprobantes de pago y lo que se entrega por una inspección o un requerimiento informado no dependen de ella. Al Cliente no se le dice quién se negó (F4, 4.5).
- **Rebote:** rojo y tarea de corregir el correo y reenviar; el plazo se cuenta como cumplido solo desde el envío que llegó.
- **Firma de externos:** el Cliente o el Proveedor firma por enlace sin usuario con e.firma o de forma autógrafa con carga del escaneo. **Mientras no exista la firma con varios firmantes, el contrato y los documentos con dos firmantes van en papel con carga del escaneo** (firma electrónica, nota de Cerebro del 19/12/2026). **[DEPENDE PLATAFORMA: firma con varios firmantes]**
- **Confirmaciones por enlace** (REPSE_CONFIRMACIONES): el contacto confirma o no, con comentario; es evidencia, no firma.

---

## 8. Panel general de la plataforma (tablero general de compliance)

Es la primera pantalla de la Empresa (reglas de pantallas 4.3 bis). Axia REPSE publica ahí, además de en su propio tablero, estas alertas con texto cerrado:

| Clave | Prioridad | Texto | Origen | Se retira cuando |
|---|---|---|---|---|
| REPSE-PG-01 | Roja | «El contrato {{REPSE_CONTRATO_NUMERO}} con {{CLIENTE_RAZON_SOCIAL}} indica que personas ajenas a la Empresa ejecutan el mismo servicio. Revísalo.» | F2-4 | REPSE_CONTRATO_TERCERO deja de ser «Sí, mismo servicio» |
| REPSE-PG-02 | Roja | «El registro REPSE está {{REPSE_ESTADO}}.» (Vencido · Cancelado · Vencido con renovación en trámite) | F1 | REPSE_ESTADO = Vigente |
| REPSE-PG-03 | Roja | «Hay una notificación de {{autoridad}} con plazo al {{vencimiento}}.» | 3 | Notificación Respondida o Concluida |
| REPSE-PG-04 | Roja | «Diligencia abierta: {{tipo}} del {{fecha}}.» | F6 | Diligencia Concluida |
| REPSE-PG-05 | Roja | «Preparación para inspección: {{n}} indicadores no cuentan.» | F6-2 | Ningún indicador en «No cuenta» |
| REPSE-PG-06 | Roja | «El riesgo del proveedor {{REPSE_PROVEEDOR_RAZON_SOCIAL}} está en rojo: {{causa}}.» | F3-7 | REPSE_PROVEEDOR_RIESGO deja de ser rojo |
| REPSE-PG-07 | Roja | «El área usuaria del contrato {{REPSE_CONTRATO_NUMERO}} indicó que da instrucciones al personal del proveedor.» | F3 (E9) | Respuesta trimestral «No» |
| REPSE-PG-08 | Roja | «No localizamos el registro REPSE de la Empresa en el padrón. Aclara la diferencia.» | Revisión mensual (F1) | Renglón del padrón «Coincide» en una revisión posterior |

---

## 9. Datos personales y accesos

- **Permisos por módulo** (usuarios y perfiles, 5): Administrador y RH, C D; Consultoría, C A D; perfil configurable, lo habilitado. Excepciones de esta línea:
  - **XML y CFDI de nómina, NSS, CURP y salario** (propios o de un Proveedor): solo los perfiles que ya ven nómina en Axia RH, REPSE_RESPONSABLE_PAQUETES y REPSE_RESPONSABLE_PROVEEDORES en lo que les toca. Nadie más, aunque tenga el módulo habilitado.
  - **Tablero de preparación (F6)**: interno; ninguna de sus variables llega a una plantilla exhibible (corte F6, VI.3).
  - **Visto bueno por excepción**: solo REPSE_AUTORIZADOR_EXCEPCIONES.
- **Minimización:** el paquete al Cliente solo incluye a las personas con renglón de ASIGNACION_CONTRATOS en el contrato y el periodo (F4, 7); la versión para el Cliente y la carpeta del Cliente no llevan nómina, CURP ni salario; el NSS solo se envía si se registró una inspección o requerimiento (F6-4, F3-7) o en la cédula limitada, si se pactó y la persona lo autorizó (F4, 4.5).
- **Sin biometría, geolocalización ni fotografías de personas** en la evidencia (F5, R9).
- **Bitácora:** toda captura, validación manual, envío, descarga, cambio de nivel, excepción y emisión queda en la bitácora de la plataforma con usuario, fecha y hora.

---

## 10. Plan anual y calendario

### 10.1 Plan anual de cumplimiento (entra si queda en ámbar o rojo)

| PAC_ID | Obligación | Referencia | Función |
|---|---|---|---|
| REPSE-RENOV-aaaa | Renovación del registro (ventana) | Plazo normativo (ventana); plazo interno (primer mes) | F1 |
| REPSE-REV-aaaa-mm | Revisión mensual | Plazo interno | Base, 4 |
| REPSE-NOTIF-n | Respuesta a una notificación de autoridad | Plazo normativo | Base, 3 |
| REPSE-ICSOE-aaaa-n | ICSOE del cuatrimestre n | Plazo normativo | F4 |
| REPSE-SISUB-aaaa-n | SISUB del cuatrimestre n | Plazo normativo | F4 |
| REPSE-ICSOEACT-aaaa-n | Aviso de actualización del ICSOE | Plazo normativo | F4 |
| REPSE-PAQ-cliente-aaaa-mm | Paquete al Cliente por mes de cobro | Plazo normativo (IVA); plazo interno (ISR) | F4 |
| REPSE-EVID-aaaa-mm | Evidencia del mes | Plazo interno | F5 |
| REPSE-DOCPROV-proveedor-aaaa-mm | Documentación del Proveedor por mes de pago | Plazo normativo (IVA); plazo interno (ISR) | F3 |
| REPSE-COMPIVA-aaaa-mm | Complementaria del IVA | Plazo interno mientras no se cierre el plazo legal (F3, pendiente) | F3 |

La carga mensual (REPSE-CARGA-aaaa-mm) no entra al plan anual: es periodicidad a tiempo.

### 10.2 Tipos de evento del calendario común (todos de fecha límite; no se crean ni se mueven en el calendario)

«Ventana de renovación REPSE» · «Revisión mensual REPSE» · «Plazo de autoridad» · «Término de contrato» · «Carga mensual REPSE» · «Informe cuatrimestral» · «Aviso de actualización» · «Paquete a cliente» · «Evidencia del mes» · «Confirmación del Cliente» · «Documentación de proveedor» · «Complementaria del IVA». Título para calendarios externos: el nombre del tipo, sin datos de personas.

---

## 11. Conservación (filas para TABLA_CONSERVACION)

| # | Documento o dato | Plazo | Inicio | Fuente | Acción |
|---|---|---|---|---|---|
| C1 | Avisos, trámites, acuses, requerimientos y resoluciones del registro (F1) | Mientras exista la Empresa | — | Criterio probatorio | Conservar |
| C2 | Contratos de servicios, Anexos REPSE, convenios, Anexo B, terminación y verificación del objeto (F2, ambas posiciones) | 10 años; nunca menos que C4 del último CFDI del contrato | Término del contrato | Código de Comercio 49 ✔ (C-15): diez años como mínimo, incluye mensajes de datos | Revisar y eliminar |
| C3 | Revisiones mensuales (padrón y opiniones) | RF (Axia RH) | Cierre fiscal del ejercicio de la revisión | CFF 30 ✔ | Revisar y eliminar |
| C4 | Carga mensual, CFDI de ingreso y complementos, ICSOE y SISUB con acuses, paquetes y acuses de envío (F4) | RF | Cierre fiscal del ejercicio del periodo o del cobro | CFF 30 ✔; LSS 15 fr. II ✔ (C-15) | Revisar y eliminar. **Excepto las declaraciones de pagos provisionales y del ejercicio y sus acuses de pago: se conservan mientras exista la Empresa** (CFF 30, tercer párrafo ✔; que alcance a la declaración mensual del IVA y al entero de retenciones es interpretación ◐, y se aplica por prudencia). *Nota de Cerebro (21/12/2026, C-15; corte de verificación de fuentes, V-6.)* |
| C5 | Expediente de materialidad: evidencias, confirmaciones y cierres (F5) | RF | Cierre fiscal del ejercicio del mes | CFF 30 ✔ | Revisar y eliminar |
| C6 | Diligencias (F6) y las demás notificaciones de autoridad, con escritos, acuses y resolución (las del trámite del registro siguen C1) | 5 años | Conclusión o resolución firme | Criterio probatorio; CFF 30 ◐ | Revisar y eliminar |
| C7 | Emisiones de F6 exhibidas o enviadas | Como la diligencia; sin ella, como C4 | — | Prueba de lo entregado | Revisar y eliminar |
| C8 | Emisiones de F6 no exhibidas ni enviadas | 1 año | Emisión | Minimización (LFPDPPP) | Eliminar |
| C9 | Verificaciones de proveedores y de la Empresa en posición Contratante | RF | Cierre fiscal del ejercicio del último pago al Proveedor | CFF 30 ✔ | Revisar y eliminar |
| C10 | CFDI recibidos, pagos, visto bueno, documentación de cada pago y solicitudes (F3) | RF | Cierre fiscal del ejercicio del pago | CFF 30 ✔; LISR 27 fr. V | Revisar y eliminar |
| C11 | Carpetas del beneficiario emitidas | Las de C7 y C8 | — | Minimización | Las de C7 y C8 |

Con recurso o juicio, los plazos de CFF 30 corren desde que quede firme la resolución ✔ (C-15). Las evidencias de cada documento lo siguen (bitácora y conservación 4.2). Una retención confirmada (F6) detiene todo lo que abarca. Las respuestas del autodiagnóstico siguen CONSERVACION_AUTODIAG_PROSPECTO (12 meses), salvo lo que pasó a la línea por el plan de arranque (F7).

---

## 12. Dependencias de otras líneas (estado al 21/12/2026)

| Línea | Qué necesita la línea | Encargo | Estado | Mientras tanto |
|---|---|---|---|---|
| Axia RH | Asignación persona-contrato-periodo con actividad registrada (P2, R5 de F5) | 16 y 18/12/2026 | **Atendido 21/12/2026:** ASIGNACION_CONTRATOS | — (F4, 7; se retiró la asignación provisional) |
| Axia RH | Aviso de privacidad: fecha de publicación por persona, archivo del aviso para clientes y alcance (actividad, cédula del SUA, NSS y constancia de alta en una inspección) | 21/12/2026 | **Atendido 21/12/2026:** AVISO_CLIENTES_FECHA, AVISO_CLIENTES_VERSION, AVISO_CLIENTES_ARCHIVO y AVISO_CLIENTES_CONSENT | — (F4, 4.5; la captura manual queda solo para Empresas sin Axia RH) |
| Axia RH | Única captura del registro (F1-1) y renovación en trámite en el módulo R (F1-2, C2) | 17/12/2026 | **Atendido 21/12/2026** | — |
| Axia RH | Cliente y contrato con una sola captura; oficio de asignación por contrato (F2-9, F2-2); CLIENTE_TIPO_PERSONA, CLIENTE_DOMICILIO_FISCAL, CLIENTE_REP_NOMBRE, CLIENTE_REP_CARACTER, CLIENTE_CORREO_ENTREGAS, CLIENTE_OBJETO_SOCIAL, CLIENTE_ACTIVIDAD_PREPONDERANTE | 17/12/2026 | **Atendido 21/12/2026,** con esos nombres | — (se capturan en F2, 1.4) |
| Axia RH | PATRON_OBJETO_SOCIAL | 20/12/2026 | **Atendido 21/12/2026** | — |
| Axia RH | Datos del modelo CS-1 (C-4): PATRON_ACTA_DATOS, REP_PODER_DATOS, PATRON_CUENTA_COBRO, CLIENTE_ACTA_DATOS, CLIENTE_REP_PODER_DATOS, CLIENTE_CURP, CLIENTE_TELEFONO | 21/12/2026 | **Atendido 21/12/2026,** con esos nombres | — (F2, 1.4) |
| Axia RH | Credencial del personal (P11) | Hilo 1 | Pendiente | Indicador 17 de F6 «Fuera de Axia REPSE · Axia RH» |
| Axia Plataforma | Diccionario de F3, F6 y F7 y nombres de C-4; conservación C9 a C11; factibilidad F-1 a F-5; firma con varios firmantes | 19 al 22/12/2026 | **Encargos atendidos 21 y 22/12/2026** (diccionario v1.28 y v1.31). Quedan por confirmar o construir en la plataforma la factibilidad (corrida 7) y la firma con varios firmantes | Validación manual con bitácora; firma autógrafa |
| Axia NOMs | Nombres canónicos del catálogo de proveedores; enlaces a la ruta de contratante del autodiagnóstico | 20/12/2026 | **Atendido 21/12/2026** (NOM-017 v1.3; autodiagnóstico NOMs v1.0) | — |
| Axia Compliance | Cláusula de seguridad para contratistas (NOM-017) | 20/12/2026 | **Atendido 21/12/2026:** COMP-CN v1.0, en 11.1.10 de CC-1 y A12 de CC-2 (F3, 10) | — |
| Axia CYA | Rubros 2 y 3 de su expediente remiten a Axia REPSE (C3) | 19/12/2026 | **Atendido 21/12/2026** | — |

---

## Impacto en el sistema

Esta base no crea variables nuevas respecto de los cortes: consolida las ya propuestas y registradas (diccionario v1.27, sección 14) y fija sus valores comunes. Lo que sí precisa:

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_NOTIFICACIONES | V | Registro de la sección 3 (tipos consolidados de C-1, F4, F6 y F3) | Autoridad, tipo y fecha obligatorios | Plazos, alertas, panel general, F1, F3, F4, F6 |
| REPSE_REVISIONES | V mensual | Renglones de la sección 4 (Empresa, FONACOT por C-2 y uno por Proveedor por F3-R2) | Resultado por renglón para cerrar | F1, F3, F6 (indicadores 1 y 19) |
| REPSE_TABLA_PLAZOS | T | Renglones de 6.1, identificados por su clave, con capa de días inhábiles y tipo por renglón (las claves no son variables del diccionario) | Fecha de vigencia obligatoria | Todos los vencimientos de la línea |
| REPSE_TABLA_REQUISITOS | T | Renglones de 6.2 | Ídem | F1 |
| REPSE_TABLA_CONSECUENCIAS | T | Renglones de 6.3; «cifra visible» solo con ✔ | Ídem | F4, F6, F7 |
| TABLA_CONSERVACION (plataforma) | T | Filas C1 a C11 de la sección 11 | — | Conservación (encargo a Axia Plataforma: entregar con estas especificaciones) |
