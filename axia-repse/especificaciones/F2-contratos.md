# AXIA REPSE — F2. Contratos de servicios especializados

Especificación para programación · versión 1.0 · 20/12/2026 · Hilo «Redactar especificaciones para programación» de Axia REPSE. **Aprobaciones del usuario provisionales hasta su revisión final.**

**Fuentes:** corte F2 (`axia-repse/cortes/Corte - F2 Contratos.md`, VI, con las notas de Cerebro del 18, 19 y 20/12/2026); registro, D2, D5, D7, D8, F2-1 a F2-10 y F2-R (R1 a R7); F3-R (R1); respuestas de Axia Plataforma del 19/12/2026 (firma con dos firmantes). **Lee primero** `00-base-comun-axia-repse.md` y `F1-registro.md` (REPSE_ESTADO).

**Alcance:** el contrato de servicios u obras especializadas como **entidad única de la línea** (REPSE_CONTRATOS), en sus dos posiciones; las reglas de la posición Prestadora; el modelo de la Empresa y el Anexo REPSE de la prestadora (textos, sección 10). Las reglas propias de la posición Contratante (verificación del Proveedor, Anexo REPSE del contratante, visto bueno) están en `F3-contratante.md`, que usa esta misma entidad.

---

## 1. El contrato como entidad (REPSE_CONTRATOS)

### 1.1 Campos comunes a las dos posiciones

| Campo | Variable | Tipo | Validación |
|---|---|---|---|
| Posición | REPSE_CONTRATO_POSICION | Prestadora · Contratante | Obligatoria; Prestadora por omisión. No se cambia después de «En firma» |
| Contraparte | Cliente del catálogo de clientes REPSE (Prestadora) o REPSE_CONTRATO_PROVEEDOR del catálogo de proveedores (Contratante) | Selección | Obligatoria |
| Número | REPSE_CONTRATO_NUMERO | Texto | Único por Empresa; consecutivo propuesto (REPSE-aaaa-nnn), editable |
| Fecha | REPSE_CONTRATO_FECHA | Fecha | S: fecha de la última firma del ejemplar vigente |
| Vía | REPSE_CONTRATO_VIA | Modelo de la Empresa · Contrato de la contraparte con Anexo REPSE · Contrato de la contraparte sin anexo | Obligatoria |
| Inicio y término | REPSE_CONTRATO_INICIO, REPSE_CONTRATO_FIN | Fecha | Ambas obligatorias; término posterior al inicio. Sin término no hay contrato (F2-6) |
| Actividades | REPSE_CONTRATO_ACTIVIDADES | Lista: actividad del aviso de la parte prestadora y descripción del servicio pactado | Al menos una. Prestadora: de REPSE_ACTIVIDADES del aviso vigente. Contratante: ligada a REPSE_PROVEEDOR_ACTIVIDADES (F3) |
| Lugares | REPSE_CONTRATO_LUGARES | Lista: instalación del Cliente (CLIENTE_INSTALACION_*) o centro de la Empresa, con número aproximado de personas por lugar | Al menos uno; número entero ≥ 0 por lugar |
| Personas | REPSE_CONTRATO_PERSONAS | S: suma de los lugares | > 0 |
| Monto | REPSE_CONTRATO_MONTO | Moneda ($1,000.00) o texto con la forma de cálculo | Obligatorio |
| Verificación del objeto | REPSE_CONTRATO_VERIFICACION | Evento (sección 4) | Obligatoria para Vigente |
| Lista de revisión | REPSE_CONTRATO_REVISION | Evento (sección 5) | Obligatoria con vía de la contraparte |
| Documentos | REPSE_CONTRATO_DOCUMENTOS | Historial: ejemplares firmados por versión, Anexo REPSE, convenios, Anexo B actualizado, terminación; cada uno con forma de firma y fecha | Ejemplar firmado por ambas partes para Vigente |
| Mecanismo de evidencia | REPSE_CONTRATO_EVIDENCIA | Lista: órdenes de servicio · reportes periódicos · actas de entrega-recepción · otro (texto) | Al menos uno |
| Factores de riesgo | REPSE_CONTRATO_FACTORES | Ver F5 | Al dar de alta el contrato |
| Origen del servicio | REPSE_CONTRATO_ORIGEN | Archivo y fecha | Obligatorio en Reforzado (F5) |
| Responsable | REPSE_CONTRATO_RESPONSABLE | Usuario | Opcional |
| Estado | REPSE_CONTRATO_ESTADO | S (sección 2) | — |

### 1.2 Campos propios de la posición Prestadora

| Campo | Variable | Tipo | Validación |
|---|---|---|---|
| Tercero en la ejecución (F2-4) | REPSE_CONTRATO_TERCERO | No · Sí, servicio distinto · Sí, mismo servicio | Obligatoria, sin valor por omisión |
| Entregas al Cliente (F2-8) | REPSE_CONTRATO_ENTREGAS | Legales (fijas, siempre) y contractuales marcadas una por una: opiniones de cumplimiento · acuses del ICSOE y del SISUB · lista del personal asignado · cédula del SUA limitada · otra (texto) | — |
| No contratación | REPSE_CONTRATO_NO_CONTRATACION | Sí/No | Por omisión Sí |
| Coordinador | REPSE_CONTRATO_COORDINADOR | Persona trabajadora de la Empresa | Persona activa con REPSE_APLICA = Sí |
| Contacto del Cliente | REPSE_CONTRATO_CONTACTO | Nombre, cargo y correo | Correo con formato |

### 1.3 Qué cambia por posición

| Tema | Prestadora | Contratante (detalle en F3) |
|---|---|---|
| Aviso cuyas actividades se citan | El de la Empresa (F1) | El del Proveedor (F3) |
| Verificación del objeto (F2-3) | Del Cliente | De la propia Empresa |
| Bloqueo por registro | REPSE_ESTADO de la Empresa (D5, D8) | REPSE_PROVEEDOR_ESTADO (F3-2) |
| Anexo REPSE | De la prestadora (10.3) | Del contratante (F3) |
| Campos de 1.2 | Aplican | No aplican; en su lugar REPSE_CONTRATO_PROVEEDOR, REPSE_CONTRATO_PERSONAL_PROVEEDOR y REPSE_CONTRATO_AREA_USUARIA |
| Oficio de asignación (Axia RH) | Lee el contrato | No aplica |

### 1.4 Ficha del Cliente (catálogo de clientes REPSE)

Con Axia REPSE contratada, el Cliente se captura una sola vez en F2, dentro del catálogo de clientes REPSE de Axia RH (F2-9). Variables de Axia RH: CLIENTE_RAZON_SOCIAL, CLIENTE_RFC, CLIENTE_INSTALACION_* . Variables nuevas pedidas a Axia RH por encargo (F2-9) **[DEPENDE AXIA RH]**; mientras no las registre, F2 las captura en esa ficha con estos nombres:

| Variable | Tipo | Validación | Qué activa |
|---|---|---|---|
| CLIENTE_TIPO_PERSONA | Moral · Física | Obligatoria | Texto de la cláusula 2 |
| CLIENTE_DOMICILIO_FISCAL | Texto por campos | Obligatoria | Declaraciones |
| CLIENTE_REP_NOMBRE, CLIENTE_REP_CARACTER | Texto | Obligatorias con persona moral | Declaraciones y firma |
| CLIENTE_CORREO_ENTREGAS | Correo | Obligatoria; formato de correo | Cláusula 10; envíos de F1-5, F2-5, F4 |
| CLIENTE_OBJETO_SOCIAL, CLIENTE_ACTIVIDAD_PREPONDERANTE | Texto con fecha y archivo de la fuente | Obligatorias para la verificación F2-3 | REPSE_CONTRATO_VERIFICACION |

**Oficio de asignación de Axia RH** (F2-2, F2-9): elige un contrato en posición Prestadora; SERVICIO_CONTRATO_FECHA se calcula de REPSE_CONTRATO_NUMERO y REPSE_CONTRATO_FECHA; CLIENTE_ACTIVIDAD_REPSE se elige entre REPSE_CONTRATO_ACTIVIDADES; CLIENTE_DECLARACION_FECHA = REPSE_CONTRATO_FECHA. **[DEPENDE AXIA RH]**

---

## 2. Estados (REPSE_CONTRATO_ESTADO)

| Estado | Cuándo | Efecto (posición Prestadora) |
|---|---|---|
| En preparación | Capturado, sin generar o sin cargar | Ninguno |
| En firma | Generado (vía a) o cargado (vía b) sin las firmas de ambas partes | Sin oficio de asignación; rojo «El servicio empieza sin contrato firmado» si llega el inicio |
| Firmado, por iniciar | Firmado por ambas partes y verificado, antes del inicio | Se puede generar el oficio con fecha de inicio igual o posterior al inicio del contrato |
| **Vigente** | Firmado por ambas partes; verificación F2-3 «No forma parte»; inicio llegado; término no vencido; contenido mínimo completo | Oficio de asignación permitido (con D5 y D8) |
| Con faltante de contenido mínimo | Vía de la contraparte sin anexo, a la que le falta un renglón de ley o de disposiciones de la lista de revisión | Como Vigente, con rojo permanente y decisión del responsable en bitácora (F2-2) |
| Suspendido por registro | REPSE_ESTADO Vencido o Cancelado, o actividad del contrato dada de baja del registro | Sin oficios nuevos; tarea F2-5 |
| Vencido | Término sin prórroga | Sin oficios nuevos; tarea a Axia RH de reasignar (R6) |
| Terminado | Terminación anticipada documentada | Ídem |

- **Suspensión parcial:** si se da de baja una actividad y el contrato tiene otras, el contrato sigue Vigente y solo los servicios de esa actividad quedan suspendidos (marca por actividad; Axia RH no genera oficios con esa actividad). Si era la única, «Suspendido por registro».
- **Salida de «Suspendido por registro»:** al volver REPSE_ESTADO a Vigente o al registrarse la actualización que ampara la actividad, el contrato regresa a Vigente si sigue cumpliendo los requisitos; queda en bitácora.
- **REPSE_ESTADO = Vencido con renovación en trámite** no suspende: el contrato sigue Vigente con rojo (D8).

---

## 3. Validaciones, bloqueos y alertas

### 3.1 Bloqueos de generación (posición Prestadora)

No se genera el contrato (vía a) ni el Anexo REPSE (vía b), ni pasa a Vigente un contrato cargado, si:

| Causa | Mensaje |
|---|---|
| REPSE_ESTADO = Vencido o Cancelado (D5; no aplica con «Vencido con renovación en trámite», D8) | «No se puede generar: el registro REPSE está {{REPSE_ESTADO}}.» |
| Una actividad del contrato no está en el aviso vigente (D5) | «La actividad {{actividad}} no está en tu registro. Solicita la actualización en Registro.» con botón que abre un trámite de actualización en F1 |
| Verificación F2-3 con conclusión «Forma parte» | «No se puede generar: concluiste que el servicio forma parte del objeto o de la actividad preponderante del Cliente.» |

**REPSE_CONTRATO_TERCERO = «Sí, mismo servicio» no bloquea** (decisión del usuario, F2-4): genera la alerta REPSE-PG-01 en el panel general y en el tablero de F2 mientras la respuesta no cambie. Al elegir esa opción se muestra una sola vez, con casilla de lectura, el texto de 3.3.

### 3.2 Requisitos para Vigente

Ejemplar firmado por ambas partes (sección 7) · verificación F2-3 registrada (sección 4) · término capturado · inicio llegado · lista de revisión sin faltantes de ley o disposiciones (vía de la contraparte sin anexo) o, con faltantes, decisión del responsable que lleva a «Con faltante de contenido mínimo».

### 3.3 Texto de la alerta de tercero (F2-4)

> Indicaste que personas que no son trabajadoras de tu empresa ejecutarán el mismo servicio de este contrato. La ley prohíbe la subcontratación de personal (LFT 12 y 13) y prestar servicios con personal de otra empresa puede ser causa de cancelación del registro. Además, la cláusula de personal propio del contrato deja de ser exacta. La salida lícita es que el Cliente contrate directamente a esa otra empresa, o que tu empresa preste el servicio con personal propio. Esta alerta permanecerá en el panel general mientras la respuesta no cambie.

Con «Sí, servicio distinto»: el tercero se da de alta en el catálogo de proveedores (F3) y se crea su contrato en posición Contratante en «En preparación»; la cláusula 4 incluye su párrafo condicional.

### 3.4 Alertas

| Alerta | Color | Cuándo |
|---|---|---|
| Inicio sin firmas | Rojo | Hoy ≥ inicio y estado En firma |
| Término próximo | Amarillo / rojo | TERMINO_AMARILLO / TERMINO_ROJO días antes del término, sin convenio de prórroga firmado |
| Personas fuera del margen | Amarillo; rojo si dura más de MARGEN_ROJO_MESES | Personas asignadas al lugar (Axia RH, P2, o asignación provisional de F4) se apartan del Anexo B más de REPSE_MARGEN_PERSONAS. Propone generar el Anexo B actualizado (F2-7) |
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
| Declaración del Cliente | S: cláusula 2 del contrato o del Anexo REPSE | — |
| Coincidencia | ¿Alguna actividad del contrato aparece en el objeto o en las actividades del Cliente? Sí · No | Obligatoria |
| Análisis | Texto del responsable | Obligatorio si hay coincidencia |
| Conclusión | No forma parte · Forma parte | Obligatoria |
| Quién y cuándo | B | — |

- **Se repite** en cada prórroga y cuando el Cliente avise un cambio de objeto o de actividad (cláusula 2). El convenio de prórroga no se genera sin una verificación nueva.
- **Con «Forma parte»** el contrato no pasa a Vigente; si estaba Vigente, tarea «Suspende y termina el contrato» (E9 del corte) y estado Terminado al cargar la terminación.
- **[DEPENDE corte F2, VII.5]** El sistema no calcula la actividad preponderante: registra ambas fuentes y decide el análisis del responsable.

---

## 5. Lista de revisión de la vía de la contraparte (REPSE_CONTRATO_REVISION)

Manual (D4), con resultado por renglón (Cumple · No cumple · No aplica), quién y cuándo.

| # | Renglón | Capa | Si no cumple |
|---|---|---|---|
| 1 | Objeto de los servicios | Ley | Lo cubre el Anexo REPSE |
| 2 | Número aproximado de personas | Ley | Ídem |
| 3 | Registro: Folio REPSE, número y fecha del aviso, actividad | Disposiciones | Ídem |
| 4 | Identificación del Cliente | Inspección | Ídem |
| 5 | Domicilios de prestación | Inspección | Ídem |
| 6 | Vigencia con inicio y término | Inspección | Ídem |
| 7 | Todos los objetos del contrato con su actividad | Inspección | Ídem |
| 8 | Firma de ambas partes | Inspección | No se cubre con el anexo: sin firma no hay Vigente |
| 9 | Declaración del Cliente sobre su objeto y actividad preponderante | Recomendable | Lo cubre el Anexo REPSE |
| 10 | Entregas documentales | Recomendable | Ídem |
| 11 | Datos personales | Recomendable | Ídem |
| 12 | Aviso de cancelación | Recomendable | Ídem |

Con vía «con Anexo REPSE», el anexo se genera siempre completo; la lista sirve para documentar el contrato del Cliente. Con vía «sin anexo», un «No cumple» en los renglones 1 a 7 obliga al responsable a decidir: firmar el Anexo REPSE (cambia la vía) o continuar en «Con faltante de contenido mínimo», con nota en bitácora.

**Contratos anteriores a la contratación de la línea** entran por la vía de la contraparte (F2-1): se cargan el ejemplar firmado y sus convenios, y se aplica la lista.

---

## 6. Convenios y aviso pactado

### 6.1 Convenios que genera la plataforma

| Documento | Cuándo | Efecto |
|---|---|---|
| CS-3 Convenio de prórroga o modificación | Antes del término, o para cambiar objeto, actividades, monto o lugares | Prórroga: nuevo REPSE_CONTRATO_FIN; exige verificación F2-3 nueva. Entra a la lista del aviso de actualización del ICSOE (F4) |
| CS-4 Anexo B actualizado | Alerta de personas fuera del margen, o a petición | Sustituye al Anexo B anterior desde su firma |
| CS-5 Convenio de terminación | Terminación anticipada por cualquier causa | Estado Terminado; tarea de reasignar (R6) |

La prórroga automática no existe: la continuación del servicio después del término deja el contrato Vencido (cláusula 7).

### 6.2 Aviso pactado de cancelación, negativa o baja de actividad (F2-5)

- **Disparador:** REPSE_ESTADO pasa a Cancelado (por negativa o cancelación notificada), o se resuelve una actualización que da de baja una actividad del contrato.
- **Plazo:** AVISO_CANCELACION_CONTRAPARTE desde la fecha de notificación (contractual).
- **Lista:** contratos en posición Prestadora no Vencidos ni Terminados cuyo texto incluye la cláusula 6.4 (modelo o Anexo REPSE). Los de vía sin anexo aparecen marcados «Sin obligación pactada»: el responsable decide (F1-6).
- **Envío:** correo preparado a CLIENTE_CORREO_ENTREGAS; el responsable confirma; acuse en bitácora. Nunca automático.
- **No se avisa el inicio del procedimiento de cancelación.**

Texto del correo (sin marca):

> Asunto: Aviso conforme a la cláusula de registro del contrato {{REPSE_CONTRATO_NUMERO}}
>
> Conforme a la cláusula 6.4 de nuestro contrato {{REPSE_CONTRATO_NUMERO}}, le informamos que el {{fecha de notificación}} la Secretaría del Trabajo y Previsión Social nos notificó [SI cancelación]la cancelación de nuestro registro[FIN SI][SI negativa]la negativa de la renovación de nuestro registro[FIN SI][SI baja]la baja de la actividad «{{actividad}}» de nuestro registro[FIN SI]. Desde esa fecha queda suspendida la prestación de [SI baja]los servicios correspondientes a esa actividad[FIN SI][SI no baja]los servicios[FIN SI], en los términos del contrato. Le informaremos cualquier cambio.
>
> {{PATRON_RAZON_SOCIAL}}

### 6.3 Aviso del Cliente sobre su objeto

Cuando el Cliente avisa un cambio (cláusula 2), el responsable lo registra en el contrato (fecha y archivo) y se abre una verificación F2-3 nueva.

---

## 7. Firma

- **Por omisión, autógrafa:** la Empresa imprime, recaba las firmas y carga el escaneo del ejemplar firmado por ambas partes; marca «Firmado por ambas partes» con la fecha de la última firma.
- **e.firma por enlace** del firmante externo (F2-10): disponible cuando exista la firma con varios firmantes en la plataforma. **[DEPENDE PLATAFORMA: firma con varios firmantes]** Mientras tanto, el documento con dos firmantes va en papel con carga del escaneo.
- La Empresa firma por su representante legal (REP_NOMBRE, REP_CARACTER).
- Cada versión firmada se conserva en REPSE_CONTRATO_DOCUMENTOS; no se reemplaza.

---

## 8. Efectos en otras funciones y líneas

| Destino | Qué lee o recibe |
|---|---|
| Axia RH, oficio de asignación | REPSE_CONTRATO_ESTADO (Vigente o Firmado, por iniciar), actividades, número y fecha (F2-2, F2-9). Con lugar Empresa, la asignación sin oficio queda en rojo |
| Axia RH, reasignación | Tarea «Reasigna al personal del contrato {{n}}» al quedar Vencido, Terminado o Suspendido por registro (R6) |
| F1 | Clientes con contrato para el aviso de renovación (F1-5) |
| F3 | Entidad, estados y documentos en posición Contratante; alta del tercero de «servicio distinto» |
| F4 | Contratos, fechas, actividades, personas, monto, entregas, correo; convenios del cuatrimestre para el aviso de actualización |
| F5 | Contrato, evidencia pactada, coordinador, contacto, factores, nivel |
| F6 | Contratos, versiones, Anexo B vigente, verificación (indicadores 4, 10, 14, 16) |
| Axia NOMs | Reglas de seguridad del Cliente (Anexo D) para la NOM-019 y la NOM-017 en instalaciones de clientes; cláusula 12 de accidentes |

---

## 9. Datos personales y accesos

El contrato no contiene datos de personas trabajadoras salvo el nombre del coordinador. Captura: REPSE_RESPONSABLE, Administrador, Consultoría y quien tenga el módulo habilitado. La decisión de continuar con faltante de contenido mínimo y la conclusión de la verificación las registra solo REPSE_RESPONSABLE, el Administrador o Consultoría.

---

## 10. Textos

Arial; sin marca AEXIS ni AXIA; genéricos, sin giros. Los plazos contractuales (cinco y diez días hábiles, treinta días naturales, seis meses) son del contrato y quedan fijos en el texto. Las cláusulas se escriben una vez como bloques y el modelo y el Anexo REPSE los ensamblan (10.3).

### 10.1 CS-1 Contrato de prestación de servicios especializados (modelo de la Empresa, posición Prestadora)

**Carátula**

> CONTRATO DE PRESTACIÓN DE SERVICIOS ESPECIALIZADOS que celebran, por una parte, {{PATRON_RAZON_SOCIAL}}, representada por {{REP_NOMBRE}} en su carácter de {{REP_CARACTER}}, a quien en lo sucesivo se denominará «la Empresa», y por la otra, {{CLIENTE_RAZON_SOCIAL}}[SI CLIENTE_TIPO_PERSONA = Moral], representada por {{CLIENTE_REP_NOMBRE}} en su carácter de {{CLIENTE_REP_CARACTER}}[FIN SI], a quien en lo sucesivo se denominará «el Cliente», al tenor de las siguientes declaraciones y cláusulas.

**DECLARACIONES**

> **1. Declara la Empresa** que es [SI PATRON_TIPO_PERSONA = Moral]una sociedad constituida conforme a las leyes mexicanas, cuyo objeto social comprende los servicios materia de este contrato, y que su representante cuenta con facultades suficientes para obligarla[FIN SI][SI PATRON_TIPO_PERSONA = Física]una persona física con actividad empresarial, cuyas actividades económicas registradas ante el Servicio de Administración Tributaria comprenden los servicios materia de este contrato[FIN SI]; que su Registro Federal de Contribuyentes es {{PATRON_RFC}} y su domicilio es {{PATRON_DOMICILIO}}; que está inscrita en el Registro de Prestadoras de Servicios Especializados u Obras Especializadas a cargo de la Secretaría del Trabajo y Previsión Social con el Folio REPSE {{REPSE_FOLIO}}, conforme al aviso de registro número {{REPSE_AVISO_NUMERO}} de fecha {{REPSE_AVISO_FECHA}}[SI REPSE_ESTADO = Vigente], vigente hasta el {{REPSE_VIGENCIA}}[FIN SI][SI REPSE_ESTADO = Vencido con renovación en trámite], cuya vigencia concluyó el {{REPSE_VIGENCIA}}, y que presentó en tiempo la solicitud de renovación el {{REPSE_RENOVACION_FECHA}}, con folio de ingreso {{REPSE_RENOVACION_FOLIO}}, que se encuentra en trámite[FIN SI]; que los servicios objeto de este contrato corresponden a las actividades registradas que se identifican en el Anexo A, tal como aparecen en dicho aviso, y que se encuentra al corriente en el cumplimiento de sus obligaciones fiscales y de seguridad social.
>
> **2. Declara el Cliente** que es [SI CLIENTE_TIPO_PERSONA = Moral]una sociedad constituida conforme a las leyes mexicanas y que su representante cuenta con facultades suficientes para obligarla[FIN SI][SI CLIENTE_TIPO_PERSONA = Física]una persona física con actividad empresarial[FIN SI]; que su Registro Federal de Contribuyentes es {{CLIENTE_RFC}} y su domicilio fiscal es {{CLIENTE_DOMICILIO_FISCAL}}; que [SI CLIENTE_TIPO_PERSONA = Moral]su objeto social[FIN SI][SI CLIENTE_TIPO_PERSONA = Física]las actividades económicas que constan en su constancia de situación fiscal[FIN SI] y su actividad económica preponderante son los que proporcionó a la Empresa para la celebración de este contrato; que los servicios contratados no forman parte de ellos, y que avisará por escrito a la Empresa cualquier modificación de su objeto social o de su actividad económica preponderante dentro de los diez días hábiles siguientes a que ocurra, para que las partes revisen si los servicios pueden continuar.

**CLÁUSULAS**

> **3. Objeto.** La Empresa prestará al Cliente los servicios especializados que se describen en el Anexo A, con personal propio y bajo su exclusiva responsabilidad. Cada servicio corresponde a la actividad registrada que el Anexo A le asigna. La Empresa no prestará servicios distintos de los descritos ni actividades que no estén amparadas por su registro, y el Cliente no los solicitará.
>
> **4. Personal.** En la prestación de los servicios participarán aproximadamente {{REPSE_CONTRATO_PERSONAS}} personas trabajadoras de la Empresa, distribuidas por lugar de prestación como se indica en el Anexo B. Cuando la estimación cambie de forma relevante, las partes firmarán un Anexo B actualizado, que sustituirá al anterior. Las personas trabajadoras que participen son contratadas, dirigidas, supervisadas y pagadas exclusivamente por la Empresa; el Cliente comunicará sus requerimientos al coordinador que la Empresa designe y no dará instrucciones directas a ese personal. La Empresa identificará plenamente a su personal mientras se encuentre en las instalaciones del Cliente, mediante gafete o credencial con su imagen, su nombre y el nombre de la Empresa. [SI REPSE_CONTRATO_TERCERO = Sí, servicio distinto]La Empresa podrá apoyarse en terceros únicamente para servicios distintos de los que constituyen el objeto de este contrato, que no formen parte de su objeto social ni de su actividad económica preponderante, y verificará que cuenten con registro vigente para la actividad que presten.[FIN SI]
>
> **5. Lugar de prestación.** Los servicios se prestarán en los domicilios señalados en el Anexo B. La Empresa no asignará personal a un domicilio distinto sin que las partes lo hagan constar en un Anexo B actualizado.
>
> **6. Registro.**
> **6.1 Vigencia.** La Empresa mantendrá vigente su registro y las actividades del Anexo A durante la vigencia de este contrato.
> **6.2 Sustitución del aviso.** Cuando la Secretaría del Trabajo y Previsión Social emita un nuevo aviso de registro por renovación o actualización, ese aviso sustituirá, para efectos de este contrato, al citado en las declaraciones, a partir de que la Empresa lo entregue al Cliente en los términos de la cláusula de comunicaciones, sin necesidad de convenio.
> **6.3 Renovación en trámite.** La presentación oportuna de la solicitud de renovación no suspende la prestación de los servicios. Mientras se resuelva, la Empresa entregará al Cliente, a su solicitud, el acuse de presentación.
> **6.4 Cancelación o negativa.** Si la Secretaría cancela el registro de la Empresa, niega su renovación o elimina del registro una actividad del Anexo A, la Empresa lo comunicará al Cliente dentro de los cinco días hábiles siguientes a aquel en que le sea notificado. Desde la fecha de notificación quedará suspendida la prestación de los servicios afectados, sin responsabilidad para ninguna de las partes; el Cliente pagará los servicios prestados hasta esa fecha. Si dentro de los treinta días naturales siguientes la Empresa no acredita un registro vigente que ampare esos servicios, cualquiera de las partes podrá dar por terminado el contrato respecto de ellos, sin pena convencional ni indemnización.
>
> **7. Vigencia y prórroga.** Este contrato estará vigente del {{REPSE_CONTRATO_INICIO}} al {{REPSE_CONTRATO_FIN}}. Solo podrá prorrogarse mediante convenio por escrito firmado por ambas partes antes de su término. La continuación de los servicios después del término no implica prórroga.
>
> **8. Contraprestación, facturación y pago.** El Cliente pagará a la Empresa, como contraprestación por los servicios, {{REPSE_CONTRATO_MONTO}}, más el impuesto al valor agregado. La Empresa emitirá un comprobante fiscal digital por cada periodo de servicio, que identificará este contrato y el periodo que ampara. El Cliente pagará cada comprobante en el plazo que las partes acuerden por escrito y, a falta de acuerdo, dentro de los treinta días naturales siguientes a su recepción.
>
> **9. Evidencia del servicio.** [SI REPSE_CONTRATO_EVIDENCIA incluye «órdenes de servicio»]El Cliente solicitará los servicios mediante órdenes de servicio por escrito dirigidas a {{REPSE_CONTRATO_COORDINADOR}}, coordinador designado por la Empresa, o a quien la Empresa designe por escrito.[FIN SI] La Empresa documentará los servicios prestados en cada mes calendario mediante {{REPSE_CONTRATO_EVIDENCIA}}, que entregará al Cliente a más tardar el quinto día hábil del mes siguiente. El Cliente, por conducto de {{REPSE_CONTRATO_CONTACTO}}, manifestará por escrito su conformidad o sus observaciones dentro de los diez días hábiles siguientes a su recepción; si no lo hace, se tendrán por aceptados para efectos de facturación y pago. Las observaciones se atenderán conforme a este contrato y no suspenderán el pago de los servicios no observados. Cada parte conservará esa documentación durante el plazo que exijan las disposiciones fiscales.
>
> **10. Documentación periódica.** La Empresa entregará al Cliente la documentación que exigen las disposiciones fiscales para la deducción y el acreditamiento de los pagos por estos servicios, en los plazos que esas disposiciones establecen, [SI REPSE_CONTRATO_ENTREGAS incluye alguna contractual]así como la documentación adicional que se indica en el Anexo C, con la periodicidad que ahí se señala,[FIN SI] mediante correo electrónico dirigido a {{CLIENTE_CORREO_ENTREGAS}} o a la dirección que el Cliente designe por escrito. El registro del envío hará prueba de la entrega. El Cliente informará a la Empresa la fecha de cada pago dentro de los cinco días hábiles siguientes a que lo realice, o le enviará el comprobante.
>
> **11. Datos personales.** La documentación que la Empresa entregue contiene datos personales de sus personas trabajadoras. El Cliente los tratará únicamente para verificar el cumplimiento de las obligaciones fiscales, laborales y de seguridad social relacionadas con este contrato y para atender requerimientos de autoridad; los conservará solo durante el plazo que exijan las disposiciones aplicables; no los transferirá salvo a autoridades competentes, y aplicará medidas de seguridad que impidan su uso no autorizado.
>
> **12. Seguridad y salud.**
> **12.1 Reglas del Cliente.** El Cliente entregará por escrito a la Empresa las reglas de seguridad y salud que rigen en sus instalaciones, que se agregan como Anexo D, y le comunicará sus cambios. La Empresa hará que su personal las cumpla y le proporcionará el equipo de protección personal que requiera la actividad, salvo que las partes pacten por escrito otra cosa.
> **12.2 Accidentes de trabajo.** Si una persona trabajadora de la Empresa sufre un accidente en las instalaciones del Cliente, el Cliente lo comunicará de inmediato al coordinador designado por la Empresa; permitirá el acceso al lugar de los hechos, en el horario que acuerden las partes y con las medidas de seguridad del Cliente, a la comisión de seguridad e higiene del centro de trabajo de adscripción de esa persona o a quien la Empresa designe por escrito, para investigar el accidente, y entregará a la Empresa, dentro de los cinco días hábiles siguientes a su solicitud, la información relacionada con el accidente que obre en su poder y que la norma oficial mexicana aplicable exija para su investigación y registro. La investigación no sustituye las obligaciones que correspondan al Cliente respecto de sus propias instalaciones.
>
> **13. Responsabilidad laboral.** La Empresa es la única patrona de las personas trabajadoras que participen en la prestación de los servicios y responde por las obligaciones laborales, de seguridad social, de vivienda y fiscales derivadas de esas relaciones de trabajo. Si una de esas personas o una autoridad reclama al Cliente el cumplimiento de esas obligaciones, la Empresa lo atenderá a su costa y reembolsará al Cliente lo que este pague por ese concepto, sin perjuicio de lo dispuesto en el artículo 14 de la Ley Federal del Trabajo.
>
> [SI REPSE_CONTRATO_NO_CONTRATACION = Sí]**14. No contratación del personal.** Durante la vigencia de este contrato y los seis meses siguientes a su terminación, el Cliente no contratará directamente ni por interpósita persona a las personas trabajadoras que la Empresa haya asignado a la prestación de los servicios, salvo autorización por escrito de la Empresa. Esta obligación es solo del Cliente y no limita la libertad de esas personas para elegir su empleo.[FIN SI]
>
> **15. Confidencialidad.** Cada parte guardará confidencialidad sobre la información de la otra que conozca con motivo de este contrato y solo la usará para cumplirlo. Esta obligación subsistirá después de su terminación, salvo respecto de la información que sea pública o que deba entregarse a una autoridad competente.
>
> **16. Terminación.** Este contrato termina: a) al llegar su término sin convenio de prórroga; b) por acuerdo de las partes, que conste por escrito; c) respecto de los servicios afectados, en el supuesto de la cláusula 6.4; d) si, con motivo del aviso previsto en la declaración 2, las partes concluyen que los servicios forman parte del objeto social o de la actividad económica preponderante del Cliente, en cuyo caso la prestación se suspenderá desde esa conclusión y el contrato terminará sin pena convencional ni indemnización, y e) por incumplimiento grave de cualquiera de las partes, mediante aviso por escrito a la otra con quince días naturales de anticipación, si en ese plazo el incumplimiento no se subsana. En todos los casos, el Cliente pagará los servicios prestados hasta la fecha de terminación.
>
> **17. Comunicaciones.** Las comunicaciones entre las partes se harán por escrito a los domicilios señalados en las declaraciones o por correo electrónico a las siguientes direcciones: la Empresa, {{PATRON_CORREO}}; el Cliente, {{CLIENTE_CORREO_ENTREGAS}}. El contacto del Cliente para este contrato es {{REPSE_CONTRATO_CONTACTO}}. Cualquier cambio surtirá efectos desde que se comunique por escrito.
>
> **18. Firma.** Este contrato se firma por duplicado [SI firma autógrafa]en forma autógrafa[FIN SI][SI firma electrónica]mediante firma electrónica avanzada, que las partes reconocen con los mismos efectos que la autógrafa[FIN SI], en la fecha de la última firma. Forman parte de él los Anexos A, B[SI REPSE_CONTRATO_ENTREGAS incluye alguna contractual], C[FIN SI] y D.
>
> Firmas: por la Empresa, {{REP_NOMBRE}}, {{REP_CARACTER}} · por el Cliente, [SI CLIENTE_TIPO_PERSONA = Moral]{{CLIENTE_REP_NOMBRE}}, {{CLIENTE_REP_CARACTER}}[FIN SI][SI CLIENTE_TIPO_PERSONA = Física]{{CLIENTE_RAZON_SOCIAL}}[FIN SI].

**Anexos**

| Anexo | Contenido (tabla generada) |
|---|---|
| A. Servicios y actividades | Por renglón: actividad tal como aparece en el aviso (con su folio si existe) · descripción del servicio pactado |
| B. Lugares y personal estimado | Por renglón: domicilio del lugar (instalación del Cliente o centro de la Empresa) · número aproximado de personas. Total. Fecha del Anexo B |
| C. Documentación adicional (solo con entregas contractuales) | Por renglón: documento marcado · periodicidad · medio (correo con enlace de descarga) |
| D. Reglas de seguridad del Cliente | Las entrega el Cliente; se carga como archivo. Si no se han entregado, la hoja dice: «El Cliente entregará sus reglas conforme a la cláusula 12.1.» |

### 10.2 Convenios

> **CS-3 Convenio de [SI prórroga]prórroga[FIN SI][SI modificación]modificación[FIN SI] del contrato {{REPSE_CONTRATO_NUMERO}}.** Las partes del contrato de prestación de servicios especializados número {{REPSE_CONTRATO_NUMERO}}, de fecha {{REPSE_CONTRATO_FECHA}}, convienen: [SI prórroga]Primero. Prorrogar su vigencia hasta el {{nuevo término}}.[FIN SI][SI modificación]Primero. Modificar [lista de lo que cambia: objeto y Anexo A · contraprestación · lugares y Anexo B], en los términos que se anexan.[FIN SI] Segundo. El Cliente ratifica la declaración 2 del contrato a la fecha de este convenio. Tercero. Subsisten las demás estipulaciones del contrato. Se firma en la fecha de la última firma. Firmas como en el contrato.
>
> **CS-4 Anexo B actualizado del contrato {{REPSE_CONTRATO_NUMERO}}**, de fecha {{fecha}}, que sustituye al Anexo B de fecha {{fecha anterior}}. Tabla del Anexo B. Firmas de ambas partes.
>
> **CS-5 Convenio de terminación del contrato {{REPSE_CONTRATO_NUMERO}}.** Las partes convienen dar por terminado el contrato [SI total]en su totalidad[FIN SI][SI parcial]respecto de los servicios de la actividad «{{actividad}}»[FIN SI] a partir del {{fecha}}, por {{causa: acuerdo de las partes · cláusula 6.4 · cláusula 16 d) · cláusula 16 e)}}. El Cliente pagará los servicios prestados hasta esa fecha. Las obligaciones de las cláusulas 10, 11, 13, 14 y 15 subsisten conforme a su texto. Firmas como en el contrato.

### 10.3 CS-2 Anexo REPSE (vía de la contraparte con anexo)

Se genera con estos bloques, en este orden, renumerados 1 a n:

> **ANEXO REPSE al contrato {{referencia del contrato del Cliente}}, de fecha {{fecha}}, celebrado entre {{PATRON_RAZON_SOCIAL}} («la Empresa») y {{CLIENTE_RAZON_SOCIAL}} («el Cliente»).** Las partes agregan este anexo al contrato citado para cumplir las disposiciones sobre servicios especializados. En las materias que regula, este anexo prevalece sobre lo que disponga el contrato.

Bloques que incluye: declaraciones 1 y 2; cláusulas 3, 4, 5, 6, 7, 9, 10, 11, 12, 16 (solo los incisos c y d) y 17; Anexos A, B y, si aplica, C. La cláusula 8 se sustituye por la última oración de la cláusula 10 (aviso de la fecha de pago), que ya la contiene. No incluye 13, 14, 15 ni 18 (las rige el contrato del Cliente). Firma: «Este anexo se firma en la fecha de la última firma.» Firmas como en el contrato.

---

## 11. Variables

### 11.1 Reutilizadas

PATRON_RAZON_SOCIAL, PATRON_TIPO_PERSONA, PATRON_RFC, PATRON_DOMICILIO, PATRON_CORREO, REP_NOMBRE, REP_CARACTER · REPSE_FOLIO, REPSE_VIGENCIA, REPSE_ACTIVIDADES, REPSE_APLICA (Axia RH) · CLIENTE_RAZON_SOCIAL, CLIENTE_RFC, CLIENTE_INSTALACION_*, SERVICIO_CONTRATO_FECHA, CLIENTE_ACTIVIDAD_REPSE, CLIENTE_DECLARACION_FECHA (catálogo de clientes REPSE) · REPSE_ESTADO, REPSE_AVISO_NUMERO, REPSE_AVISO_FECHA, REPSE_RENOVACION_FECHA, REPSE_RENOVACION_FOLIO (F1) · REPSE_MARGEN_PERSONAS, REPSE_TABLA_PLAZOS (base común).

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
| Encargos a Axia RH (F2-9, F2-2) | Captura de las CLIENTE_ nuevas en la ficha del Cliente; oficio de asignación sin lectura del contrato hasta que RH lo programe |

---

## 13. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Contrato con una actividad que no está en el aviso vigente | Bloqueo con botón a F1 «Solicita la actualización» |
| 2 | REPSE_ESTADO = Vencido con renovación en trámite; generar contrato | Se genera; declaración 1 en su forma condicional con fecha y folio de ingreso |
| 3 | REPSE_ESTADO = Vencido; generar Anexo REPSE | Bloqueo |
| 4 | Tercero «Sí, mismo servicio» | Sin bloqueo; texto de 3.3 con casilla; REPSE-PG-01 en el panel general |
| 5 | Tercero «Sí, servicio distinto» | Cláusula 4 con su párrafo; alta en el catálogo de proveedores y contrato en posición Contratante en preparación |
| 6 | Contrato firmado sin verificación F2-3 | No pasa a Vigente; mensaje con el requisito |
| 7 | Verificación con coincidencia y sin análisis | No se guarda |
| 8 | Vía sin anexo con «No cumple» en número de personas | Decisión: firmar Anexo REPSE o «Con faltante de contenido mínimo» con rojo permanente; los oficios se permiten |
| 9 | Hoy = término − 60 días sin prórroga | Amarillo; a 30, rojo; al vencer, Vencido y tarea a Axia RH de reasignar |
| 10 | Prórroga sin verificación nueva | CS-3 no se genera |
| 11 | 12 personas asignadas a un lugar con 8 en el Anexo B, margen 20 % | Amarillo y propuesta de CS-4; rojo al mes |
| 12 | Cancelación notificada con 3 contratos con cláusula 6.4 y 1 sin anexo | 3 correos preparados con plazo de 5 días hábiles; 1 marcado «Sin obligación pactada»; contratos «Suspendido por registro» |
| 13 | Baja de una de dos actividades del contrato | Contrato Vigente con la actividad suspendida; aviso F2-5 con el texto de baja |
| 14 | Generar CS-1 con REPSE_CONTRATO_NO_CONTRATACION = No | Sin cláusula 14; la numeración de las siguientes no cambia (la cláusula se omite con su número) |

---

## Impacto en el sistema

- **Sin variables nuevas** respecto del corte F2, sus notas de Cerebro y el diccionario v1.27. Se precisan: REPSE_CONTRATO_POSICION, REPSE_CONTRATO_PROVEEDOR, REPSE_CONTRATO_PERSONAL_PROVEEDOR y REPSE_CONTRATO_AREA_USUARIA (de F3) son campos de esta entidad; REPSE_RENOVACION_FECHA y REPSE_RENOVACION_FOLIO se calculan en F1.
- **Documentos nuevos para el catálogo de la plataforma:** CS-1 Contrato (Prestadora), CS-2 Anexo REPSE, CS-3 Convenio de prórroga o modificación, CS-4 Anexo B actualizado, CS-5 Convenio de terminación (encargo a Axia Plataforma: tipos de documento y firma).
- **Variables de Axia RH que se leen de otro origen con Axia REPSE** (encargo del 17/12/2026): SERVICIO_CONTRATO_FECHA, CLIENTE_ACTIVIDAD_REPSE, CLIENTE_DECLARACION_FECHA.
- **Variables nuevas del catálogo de clientes REPSE, de Axia RH** (encargo del 17/12/2026): CLIENTE_TIPO_PERSONA, CLIENTE_DOMICILIO_FISCAL, CLIENTE_REP_NOMBRE, CLIENTE_REP_CARACTER, CLIENTE_CORREO_ENTREGAS, CLIENTE_OBJETO_SOCIAL, CLIENTE_ACTIVIDAD_PREPONDERANTE.
- **Texto nuevo de esta especificación** (para la revisión final del usuario): carátula, declaraciones completas y cláusulas 5, 7, 8, 13 a 18, Anexos A a D y convenios CS-3 a CS-5. Plazo fijo de seis meses en la cláusula 14 y de quince días naturales en la 16 e).
