# AXIA REPSE — F6. Preparación para inspecciones y revisiones

Especificación para programación · versión 1.4 · 21/12/2026 · Hilo «Redactar especificaciones para programación» de Axia REPSE. **Aprobaciones del usuario provisionales hasta su revisión final.**

**Fuentes:** corte F6 (`axia-repse/cortes/Corte - F6 Inspecciones.md`, VI, con la nota de Cerebro del 20/12/2026); registro, F6-1 a F6-5, F6-R (R1 a R10), F3-7 y F3-R (R10); Protocolo de Inspección en Materia de Subcontratación (STPS, septiembre de 2025; anexos 1 a 5). **Lee primero** `00-base-comun-axia-repse.md` y las especificaciones de F1 a F5.

**Nota de Cerebro (21/12/2026, C-7), versión 1.3:** las personas asignadas se leen de ASIGNACION_CONTRATOS (Axia RH; F4, 7) a la fecha de corte; la carpeta del Cliente sigue las condiciones del aviso de privacidad (sección 6).

**Nota de Cerebro (21/12/2026, C-12), versión 1.4:** la carpeta del Cliente distingue lo que lleva con y sin inspección informada, y ya no incluye la cédula completa del SUA, que muestra el salario (sección 6). Precisa F6-4.

**Alcance:** expedientes que se generan de lo que existe (cuatro variantes, la carpeta del Cliente y la carpeta del beneficiario), tablero interno de preparación, muestra de entrevistas, diligencias y quién atiende las visitas. **Nada de este módulo crea evidencia:** reúne y fotografía lo que las demás funciones ya registraron.

---

## 1. Pantalla «Inspecciones»

Tres pestañas:

| Pestaña | Contenido |
|---|---|
| Preparación | Tablero de la sección 3, con arriba lo que hay que hacer («Firma pendiente del Cliente en 2 contratos», «Falta el acuse del SISUB de septiembre», «Verifica el padrón de este mes») |
| Generar expediente | Variante, alcance y formato (sección 2) |
| Diligencias | Las registradas con su plazo; botón «Registrar visita o requerimiento» (sección 5) |

Además: botón «Carpeta para un Cliente» en la ficha de cada contrato en posición Prestadora (sección 6) y «Carpeta del beneficiario» por centro de la Empresa (sección 7). **Guía breve de cómo atender una visita** (R3, R4), visible solo si se abre: pedir la credencial del inspector y la orden, verificarla con los teléfonos que trae (RGITAS 29), proponer dos testigos (RGITAS 30), asentar manifestaciones, no firmar lo que no se entiende sin asentarlo. Es texto de pantalla, no un documento: no lleva diagrama ni documentos de referencia (base común, 0; C-18). Toda la pantalla funciona desde el teléfono.

---

## 2. Variantes del expediente (F6-1)

### 2.1 Contenido, en el orden del Protocolo (R1)

| Contenido | 1 Constatación (anexo 1) | 2 Inspección de subcontratación (anexo 2) | 3 Inspección en un lugar (anexo 4) | 4 Revisión fiscal o de SS | Fuente |
|---|---|---|---|---|---|
| Ficha de datos generales; acta constitutiva; constancia de situación fiscal; comprobante de domicilio | ✔ | ✔, más tarjeta patronal, clase y prima de riesgo, plantilla desglosada | — | Constancia | Entrevista inicial; Axia RH (R7) |
| Aviso de registro vigente con QR y, si lo hay, trámite en curso con su acuse | ✔ | ✔ | ✔ | ✔ | F1 |
| Contratos vigentes firmados, con convenios y Anexo B vigente | ✔ todos | ✔ todos | Los que tienen ese lugar | Los del alcance, con sus versiones | F2 |
| Últimos tres acuses del ICSOE y del SISUB | ✔ | ✔ | — | Los del periodo | F4 |
| Cédula del SUA y su pago del último mes; CFDI de cuotas; constancias de alta de las personas asignadas | Cédula | ✔ todo | Constancias de alta de las personas del lugar | Los del periodo | F4; Axia RH |
| Personas que prestan los servicios, por sexo y por contrato | ✔ | ✔ | Las del lugar, con actividad y credencial | Por contrato y mes | ASIGNACION_CONTRATOS (Axia RH; F4, 7) |
| CFDI de nómina del último mes de esas personas | ✔ | ✔ | — | Los del periodo | F4 |
| Constancias de capacitación de esas personas, doce meses | ✔ | ✔ | — | — | Axia CYA |
| Contratos individuales firmados de esas personas | ✔ | ✔ | — | — | Axia RH |
| Verificación del objeto y la actividad del Cliente | — | ✔ | ✔ | ✔ | F2-3 |
| Expediente de materialidad por contrato y mes, con huellas y marcas de carga tardía | — | — | — | ✔ | F5 |
| CFDI de ingreso, cobros y paquetes enviados con acuse | — | — | — | ✔ | F4 |
| Opiniones de cumplimiento del periodo | — | — | — | ✔ | Revisión mensual |

**Variante 4 en posición Contratante** (revisión del SAT a la Empresa por pagos a un Proveedor): contratos del alcance con su verificación del Proveedor y de la Empresa, CFDI recibidos, pagos, visto bueno, documentación de cada pago y expediente de F5 de esa posición.

### 2.2 Reglas de emisión

- **Alcance:** fecha de corte (hoy por omisión); en la 3, el lugar (centro de la Empresa o instalación del Cliente); en la 4, posición, contratos y meses. «Último mes» = último mes con carga mensual cerrada a la fecha de corte.
- **Formato:** PDF o ZIP con un PDF por documento (reglas de pantallas 1.12).
- **Índice:** orden, indicador del Protocolo como separador, documento, folio, fecha, estado de firma y huella. **El índice no lista faltantes;** si una sección no tiene documento, no aparece.
- **Hoja interna** (R2), generada junto y **nunca dentro del archivo exhibible**: lo que falta, su estado real (por ejemplo, «Renovación presentada el 10/03/2027, folio de ingreso …») y dónde está. Nunca una razón redactada de antemano.
- **Fotografía:** la emisión no cambia; si algo cambia, se genera otra. Los documentos firmados entran tal como se firmaron. Cada emisión tiene DOC_FOLIO y huella por documento.
- **Quién emite:** REPSE_RESPONSABLE, el Administrador o quien la Empresa autorice con acceso a nómina; la persona designada para visitas (sección 8) puede emitir las variantes 1 y 3.
- **Velocidad:** el índice y la primera sección en segundos; las demás conforme terminen.
- **Envío a la autoridad** (R5): desde la plataforma, correo con acuse confirmado por el responsable, o descarga y entrega. La emisión enviada queda ligada a la diligencia.
- **Registro:** REPSE_EMISIONES (variante, alcance, fecha de corte, formato, archivos con huella, quién, destino, acuse, diligencia ligada). No se edita.

---

## 3. Tablero «Preparación para inspección» (F6-2)

**Interno.** Ninguna de sus variables llega a una plantilla exhibible; la separación se implementa en el código (REPSE_PREPARACION solo la leen el tablero, el panel general y, por encargo C3, Axia CYA). Se recalcula con cada cambio de sus fuentes. **Sin tarea periódica:** los faltantes ya tienen alerta en su función. Cada «No cuenta» enlaza al faltante en su función y va al panel general (REPSE-PG-05).

Resultado por indicador: **Cuenta · No cuenta · Manifestación** (depende de lo que se declare, con el estado real) **· Fuera de Axia REPSE** (con la línea que lo cubre). Acciones: C constatación · IS inspección de subcontratación · IT inspección transversal.

| # | Indicador (acciones) | Cuenta si | No cuenta o Manifestación |
|---|---|---|---|
| 1 | Aviso de registro y actividades (C, IS, IT) | REPSE_ESTADO Vigente y padrón verificado en el mes | Vencido o Cancelado: No cuenta. Vencido con renovación en trámite: Manifestación. Padrón sin verificar en el mes: amarillo |
| 2 | Datos generales y documentos de la Empresa (C, IS) | ACTA, CSF con antigüedad ≤ CSF_ANTIGUEDAD, PODER y comprobante de domicilio cargados | Falta o CSF antigua |
| 3 | Quién atiende las visitas (C, IS, IT) | Persona y suplente en cada domicilio con personal, con facultad cargada | Domicilio sin designación |
| 4 | Contratos con el contenido que revisa la inspección (C, IS, IT) | Todo contrato Vigente en posición Prestadora firmado por ambas partes, con lugares, número de personas, inicio y término, objetos, registro y folio | Lista de contratos con faltante |
| 5 | Últimos tres acuses del ICSOE (C) | Los tres periodos vencidos más recientes con acuse | Periodo sin acuse |
| 6 | Últimos tres acuses del SISUB (C) | Ídem | Ídem |
| 7 | Cédula del SUA y pago del último mes (C, IS) | Cargados en la carga mensual | Faltan |
| 8 | Personas por sexo (C, IS) | Toda persona asignada tiene sexo derivado de la CURP | Personas sin dato |
| 9 | Recibos de nómina del último mes (C, IS) | Toda persona asignada tiene CFDI de nómina en el mes | Personas sin CFDI. Informativo: CFDI distintos de la periodicidad |
| 10 | Subcontratación de personal (C, IS) | Ningún contrato con tercero | «Servicio distinto»: Manifestación (se exhibe el contrato con el tercero). «Mismo servicio»: No cuenta |
| 11 | Capacitación acorde a la actividad (C, IS) | Toda persona asignada con al menos una constancia en doce meses (relacionada con su actividad cuando Axia CYA lo permita) | Personas sin constancia. Sin Axia CYA: Fuera de Axia REPSE · Axia CYA |
| 12 | Contratos individuales (C, IS) | Toda persona asignada con contrato firmado | Personas sin contrato firmado |
| 13 | Inscripción al IMSS de las personas asignadas (IS, IT) | Personas asignadas del mes ≤ personas de la cédula y constancias de alta disponibles | Diferencia |
| 14 | Número aproximado de personas (IS, IT) | Todos los lugares dentro del margen | Lugares fuera del margen |
| 15 | El personal realiza el objeto del contrato (IS, IT) | Toda persona asignada con una actividad del contrato y sin rojos de congruencia abiertos en F5 | Personas sin actividad o con actividad ajena |
| 16 | No realiza actividades del objeto o la actividad preponderante del Cliente (IS, IT) | Verificación F2-3 registrada y vigente en todo contrato | Contrato sin verificación o con cambio avisado sin repetirla |
| 17 | Identificación del personal (IS, IT) | Credencial entregada a toda persona con lugar Cliente | Personas sin credencial. Mientras Axia RH no atienda P11: Fuera de Axia REPSE · Axia RH |
| 18 | Proceso productivo, recipientes y sustancias (IS) | — | Fuera de Axia REPSE · Axia NOMs |
| 19 | Prestadoras que la Empresa contrata (IS) | Todo contrato en posición Contratante Vigente, con verificación del mes y sin documentación vencida | Lista de contratos que no cumplen. Sin contratos en posición Contratante: no se muestra |

Los indicadores 1 y 4 a 17 se muestran si la Empresa es prestadora; el 19, si es contratante; el 2 y el 3, siempre.

**Lo que dicen los registros** (debajo, por contrato en posición Prestadora): cada pregunta del anexo 5 con el dato que la contrasta y el resultado **Coincide · Revisar · Sin dato**. Ejemplos de «Revisar»: persona con más de un contrato determinado en doce meses; lugar del registro de jornada distinto del asignado; contrato sin coordinador designado; persona sin PTU pagada con antigüedad suficiente. Es informativo: no genera alertas propias.

---

## 4. Muestra de entrevistas (R6)

Por lugar: personas asignadas a la fecha de corte y muestra estimada con MUESTRA_ENTREVISTAS. Lista de esas personas para convocarlas si la autoridad lo pide; sin teléfonos en ningún exhibible.

---

## 5. Diligencias (F6-3)

### 5.1 Registro

«Registrar visita o requerimiento» crea una notificación en REPSE_NOTIFICACIONES (base común, 3) con su autoridad y uno de los tipos de diligencia, y su detalle en **REPSE_DILIGENCIAS**:

| Campo | Validación |
|---|---|
| Autoridad, tipo, fecha y hora | Obligatorios; fecha ≤ hoy |
| Número de oficio u orden | Opcional |
| Lugar | Domicilio de la Empresa o instalación del Cliente |
| Alcance | Contratos y periodo |
| Quién atendió y testigos | Nombres |
| Emisiones exhibidas o enviadas | Ligadas a REPSE_EMISIONES |
| Documentos no exhibidos | Por documento, **razón asentada obligatoria** |
| Personas entrevistadas | Personas asignadas; con su ficha (R9: vista de F5 emitida y ligada a la diligencia) |
| Minuta o acta | Archivo; se puede cargar después |
| Manifestaciones relevantes | Texto |

Al registrar: aviso inmediato a REPSE_RESPONSABLE y al Administrador; alerta REPSE-PG-04 en el panel general.

### 5.2 Estados y plazos

```
Registrada → En plazo → Respondida (escrito y acuse) | Plazo vencido → Concluida (archivo · procedimiento sancionador · procedimiento de cancelación)
Constatación: Registrada → En revisión de la autoridad (sin plazo) → Concluida
```

- **Plazo:** el del documento; si no lo dice, el de REPSE_TABLA_PLAZOS para el tipo (OBSERVACIONES_ACTA tras el acta de inspección; ART_49_BIS para el SAT). Alertas al registrar, a la mitad y el día hábil anterior al vencimiento, con la capa de la autoridad.
- **Procedimiento de cancelación** que resulte: se registra como notificación nueva ligada (F1, sección 5).

### 5.3 Retención y efectos

- **Retención:** al registrar, el sistema propone una retención (bitácora y conservación 5.4) con el alcance de la diligencia y las personas entrevistadas; el responsable la confirma o la ajusta. Al concluir, tarea «Decide si levantas la retención».
- **Reforzado:** los contratos del alcance pasan a Reforzado en F5 desde el mes en curso (factor 6).
- **Panel general:** la diligencia aparece mientras esté abierta.

---

## 6. Carpeta para la inspección del Cliente (F6-4)

- **Solicitud:** desde un contrato en posición Prestadora, el responsable indica el lugar y si el Cliente informó una inspección o requerimiento (fecha, autoridad, número de orden si lo tiene). Ese dato queda registrado.
- **Contenido, según lo que informó el Cliente (C-12):**

| Documento | Sin inspección ni requerimiento informado | Con inspección o requerimiento informado |
|---|---|---|
| Aviso vigente con QR; contrato y Anexo B vigente | ✔ | ✔ |
| Lista de las personas asignadas al lugar: nombre, puesto, actividad y persona empleadora | Solo quien tiene AVISO_CLIENTES_CONSENT = Sí (F4, 4.5) | Todas, **con NSS** |
| Constancias de alta en el IMSS de esas personas | — | ✔ |
| Comprobante de pago de las cuotas del último mes | ✔ | ✔ |
| Relación de cuotas limitada del último mes: nombre, NSS y días cotizados | — (va en el paquete de F4, si se pactó) | Solo si la autoridad pide la prueba por persona; de todas las personas del lugar. La carga el responsable y confirma «Solo contiene a las personas de este lugar, sin salario ni importes por persona» |
| Credenciales (cuando existan, P11) | Solo de quien autorizó | ✔ |

- **Nunca** salario, importes por persona, CURP ni fecha de nacimiento. Por eso **la cédula completa del SUA no entra a esta carpeta:** muestra el salario. Si una constancia de alta muestra el salario o la CURP, el responsable la carga con esos datos ocultos.
- **Envío:** correo al REPSE_CONTRATO_CONTACTO con enlace de descarga y acuse, solo con la confirmación del responsable; nunca automático. La emisión queda en REPSE_EMISIONES con destino Cliente. Con las condiciones del aviso de privacidad (base común, 7).
- **Aviso de privacidad:** lo que se entrega por una inspección o un requerimiento no depende de la autorización de la persona (apartado 6, inciso a, del aviso de Axia RH), pero sí de que el Cliente lo haya informado y quede registrado. Sin ese registro, el sistema arma la primera columna.

---

## 7. Carpeta del beneficiario (F3-7, posición Contratante)

Variante de F6-1 para una inspección a la Empresa como beneficiaria (anexo 3), **por centro de la Empresa**:

- Proveedores con personal en el centro; contrato Vigente con su contenido; verificación del registro del mes; lista de personas del Proveedor (nombre, puesto, actividad, Proveedor) de NOM017_CONTRATISTA_PERSONAL o de la lista mensual de Reforzado; comprobante de cuotas del último periodo.
- **NSS solo si se registra una diligencia o un requerimiento** que la abarque (criterio de F6-4). Si la Empresa no tiene el NSS, la carpeta dice «Solicitado al Proveedor el {{fecha}}» en la hoja interna y la plataforma prepara la solicitud al Proveedor conforme a la cláusula 11.5 de CC-1 o A8 del Anexo del contratante (F3).
- Con su folio y huella; conservación C11.

---

## 8. Quién atiende las visitas (REPSE_ATIENDE_VISITAS, R3)

Por cada domicilio de la Empresa con personal: persona designada y suplente (usuarios o personas trabajadoras), documento de facultades (PODER de la entrevista inicial o carta poder cargada). Ambos tienen acceso al expediente desde el teléfono y pueden emitir las variantes 1 y 3. Alimenta el indicador 3.

---

## 9. Datos personales y accesos

- Las variantes 1, 2 y 4 incluyen nómina: solo las emite quien tiene acceso a nómina (base común, 9).
- La variante 3 y la carpeta del Cliente no llevan salario ni CURP.
- Las emisiones no exhibidas ni enviadas se eliminan al año (C8).
- La ficha de la persona entrevistada solo se emite ligada a una diligencia.

---

## 10. Variables

### 10.1 Reutilizadas

Todas las de F1 a F5 que se listan como fuente en 2.1 y 3; DOC_FOLIO (plataforma); ACTA, CSF, PODER (entrevista inicial, DOC_EMPRESA_TIPO); CENTRO_REGISTRO_PATRONAL, PLANTILLA_NUM (Axia RH); NOM017_CONTRATISTA_PERSONAL (Axia NOMs).

### 10.2 De F6

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_DILIGENCIAS | V (ligada a REPSE_NOTIFICACIONES) | Sección 5.1, con estado, resultado y retención | Autoridad, tipo y fecha; fecha ≤ hoy; razón por documento no exhibido | Plazos, retención, factor 6 de F5, panel general |
| REPSE_EMISIONES | V | DOC_FOLIO, variante (1 a 4, Carpeta del Cliente, Carpeta del beneficiario, Versión para el Cliente de F5), alcance, fecha de corte, formato, archivos con huella, quién, destino (descarga · autoridad · Cliente) con acuse, diligencia ligada, inspección informada (para el NSS) | No se edita; NSS solo con inspección informada o diligencia | Diligencias; conservación C7, C8 y C11; bitácora |
| REPSE_PREPARACION | S | Resultado por indicador con motivo y enlace; «lo que dicen los registros» por contrato | Nunca disponible para plantillas exhibibles | Tablero; panel general; Axia CYA (C3) |
| REPSE_ATIENDE_VISITAS | P | Sección 8 | Persona y facultad obligatorias por domicilio con personal | Indicador 3; avisos; permiso de emisión |

---

## 11. Pendientes que no bloquean la programación

| Pendiente (corte F6, VII) | Qué se programa mientras tanto |
|---|---|
| VII.1 Anexo 6 del Protocolo | Los cruces de F5 como aproximación |
| VII.2 RGITAS 36: hábiles o naturales | Hábiles, capa STPS |
| VII.3, VII.4 CFF 30, LSS 15, Código de Comercio 49 | Plazos de conservación de la base común, 11 |
| VII.6 Plazo tras la minuta de constatación | «En revisión de la autoridad» sin plazo |
| VII.7 Comprobante de domicilio y tarjeta patronal en la entrevista inicial | Si no existen como tipo de documento, se piden por carga en la ficha de datos generales |

---

## 12. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Variante 1 con un acuse del SISUB faltante | El índice no lo lista; la hoja interna sí, con su estado |
| 2 | Variante 3 para una instalación del Cliente | Solo contratos y personas de ese lugar; sin nómina |
| 3 | Variante 4 por dos contratos y seis meses | Incluye expedientes de F5 con marcas de carga tardía |
| 4 | Generar una variante dos veces con un cambio entre ellas | Dos emisiones con folios distintos; la primera no cambia |
| 5 | REPSE_ESTADO = Vencido con renovación en trámite | Indicador 1 en «Manifestación»; hoja interna con fecha y folio de ingreso |
| 6 | Tercero «Sí, mismo servicio» en un contrato | Indicador 10 «No cuenta»; REPSE-PG-05 |
| 7 | Registrar orden de inspección con acta y sin plazo en el documento | Plazo OBSERVACIONES_ACTA en días hábiles STPS; retención propuesta; contratos a Reforzado |
| 8 | Documento no exhibido sin razón | No se guarda la diligencia |
| 9 | Carpeta del Cliente sin inspección informada | Lista sin NSS y solo con quien autorizó; sin constancias de alta; con el comprobante de pago de las cuotas |
| 10 | Carpeta del Cliente con inspección informada | Lista de todas las personas del lugar, con NSS, y constancias de alta, sin importar su autorización; sin la cédula completa del SUA; dato de la inspección registrado; envío solo con confirmación |
| 11 | Usuario sin acceso a nómina intenta emitir la variante 2 | No puede; puede emitir la 3 si es la persona designada |
| 12 | Empresa solo contratante | Se muestran los indicadores 2, 3 y 19 |
| 13 | Emisión no enviada de hace 13 meses | Eliminada (C8), salvo retención |

---

## Impacto en el sistema

- **Sin variables nuevas** respecto del corte F6, su nota de Cerebro y la propuesta del corte F3 (indicador 19 calculado; carpeta del beneficiario como variante).
- **Se precisan:** REPSE_EMISIONES admite las variantes «Carpeta del beneficiario» y «Versión para el Cliente» (F5-5); los indicadores 1 y 4 a 17 solo se muestran a la prestadora, el 19 solo a la contratante y el 2 y el 3 siempre.
- **De la plataforma:** un tipo de DOC_FOLIO para las emisiones de F6 con subtipos por variante; retención propuesta (bitácora y conservación 5.4); emisión desde el teléfono.
