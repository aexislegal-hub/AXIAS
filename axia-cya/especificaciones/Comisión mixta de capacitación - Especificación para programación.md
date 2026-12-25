# AXIA CYA — Comisión Mixta de Capacitación, Adiestramiento y Productividad — Especificación para programación

> **Nota de Cerebro (25/12/2026), diagrama y documentos de referencia (en revisión del usuario; no programar hasta su aprobación).** Las Bases llevan los Apéndices 1 y 2 del modelo v1.2: §4.2 y casos 29 a 31.

> **Nota de Cerebro (23/12/2026), texto justificado** (decisión del usuario). El cuerpo de los documentos impresos va justificado: §0.5 y caso 22.

> **Nota de Cerebro (13/12/2026), corrida 5.** Rigen las respuestas A4.4 de `axia-cya/revision-corrida-5.md`.

> **Nota de Cerebro (09/12/2026), corrida 4.** Rigen las respuestas A4.1 (caso 1), A4.3 y A4.4 de `axia-cya/revision-corrida-4.md`, que prevalecen sobre esta especificación donde difieran.

Versión 1.1 · 07/12/2026 · Fuente: «Modelo - Comisión mixta de capacitación» v1.1 (07/12/2026; modelo aprobado por el usuario el 06/12/2026) y su corte del 07/12/2026. La versión 1.1 integra en el cuerpo las Notas de Cerebro 1 a 17 de la versión 1.0 y los efectos del expediente único para inspección (ver §11, historial). Si este documento y el modelo difieren en el texto que se imprime, manda el modelo; si difieren en una regla del sistema, manda esta especificación y la diferencia se reporta al Cerebro.

Marcas: las reglas que en la versión 1.0 llevaban ⚑ quedaron aprobadas por el usuario el 06/12/2026 y ya no se marcan. «Ver §» remite a otra sección de este documento.

> **Nota de Cerebro (07/12/2026).** El Cerebro de Axia CYA la aplicó al integrar el corte de la Comisión del 07/12/2026. Donde esta nota y el texto difieran, manda la nota.
> 1. **§4.4 F2_FIRMANTE_RH.** Es cualquier usuario de RH que la Empresa elija en cada F-2 con F2_EMITIDA = No; firma la constancia de solicitud oportuna junto con la coordinación. Es **firma**, no la aprobación interna sin firma de Axia Plataforma (reglas generales 4.13), porque la constancia se exhibe ante la autoridad y en juicio. No exige estar en FIRMANTES_EMPRESA. Respuesta al encargo de Axia Plataforma del 06/12/2026 (`axia-plataforma/encargos-para-axia-cya.md`).
> 2. **§6.2 Fecha de firma de la terminación.** Axia RH la publica como TERMINACION_FIRMA_FECHA (diccionario v1.11); la regla de orden la ejecuta el módulo 4 (encargo atendido el 06/12/2026).
> 3. **§6.1 Evaluación final de la capacitación inicial.** Registro único EVAL_RESULTADO, EVAL_ORIGEN, EVAL_FECHA y EVAL_RESUMEN (diccionario v1.11); el comunicado de respaldo del módulo 4 imprime CAPACITACION_RESUMEN y no imprime CAPACITACION_EVIDENCIA. La leyenda para el cliente sin Axia CYA (§6.3) quedó en Axia RH con la redacción ajustada a los arts. 39-A, 39-B y 153-E: «Para terminar la relación al concluir el periodo de prueba o de capacitación inicial, la ley pide tomar en cuenta la opinión de la Comisión Mixta de Capacitación, Adiestramiento y Productividad; las empresas con más de 50 personas trabajadoras deben tenerla integrada. Se integra y opera con Axia CYA.»
> 4. **§9, punto 3. Encargos atendidos** por Axia Plataforma (diccionario v1.11, sección 12; folios en reglas generales 1.11; firma electrónica, Nota de Cerebro del 06/12/2026; usuarios v1.3, sección 4) y por Axia RH (módulo 4, notas de Cerebro 1 a 5). Pendiente en Axia Plataforma: la variante Comisión del expediente único durante una visita y las variables PLAN_FOLIO_N y PLAN_ALCANCE_N (mensaje adicional del 07/12/2026).

---

## 0. Reglas generales

1. **Alcance.** Este módulo genera, guarda y controla los documentos de la Comisión: oficio al sindicato (DOC-1), acta de integración e instalación con sus Bases de Funcionamiento (DOC-2) y los formatos F-1 a F-5. No genera el DC-1, la DC-3, el plan y programas ni la exportación al SIRCE: esos se especifican en «Constancias y SIRCE» y en los módulos de DNC y planes, y este módulo solo lee sus folios.
2. **Disponibilidad comercial.** El módulo solo existe para empresas que contratan Axia CYA (decisión del 06/12/2026). Sin Axia CYA no se genera ningún documento de este módulo (ver §6.3).
3. **Datos compartidos.** Toda variable de empresa, organigrama o alta se lee de Axia RH con su nombre canónico del diccionario único (`base-comun/diccionario-variables.md`). Este módulo no la vuelve a capturar ni la edita.
4. **Plantillas.** Variables `{{VARIABLE}}`; condiciones `[SI condición] … [FIN SI]`. Las marcas y todo párrafo marcado «Nota de uso» o «Nota de sistema» nunca se imprimen. Una condición falsa elimina su texto y el espacio que deja (sin líneas vacías dobles).
5. **Formato de salida.** Arial 12 en el cuerpo; títulos en negrita del mismo tamaño o uno mayor; papel carta. Cuerpo del texto justificado (párrafos, bases, numerales, incisos y listas); títulos y subtítulos conservan su alineación (decisión del usuario, 23/12/2026); también las tablas y los bloques de firma, por legibilidad (criterio del Cerebro). PDF con la impresión del navegador, sin encabezado ni pie del navegador (regla transversal del 22/11/2026). Los documentos no llevan marca AEXIS ni AXIA.
6. **Firma.** La firma electrónica se rige por la especificación transversal de Axia Plataforma (`axia-plataforma/especificaciones/firma-electronica.md`, desde el 02/12/2026). En este módulo todos los documentos admiten firma autógrafa sobre el PDF impreso; la firma electrónica solo se ofrece si la empresa la tiene configurada. La inclusión de los tipos de documento de este módulo (§4) y el tratamiento de la firma digitalizada del F-3 están pedidos a Axia Plataforma.
7. **Días hábiles.** Todo plazo en días hábiles se calcula con el calendario global de días inhábiles (diccionario único, sección 5).
8. **Bitácora.** Cada creación, edición, generación de PDF, carga de documento firmado, cambio de estado y descarte queda en bitácora con usuario, fecha y hora.
9. **Folios.** Cada documento lleva el folio de documento de Axia Plataforma (DOC_FOLIO) con el tipo CMPCA y el subtipo OFI, ACT, F1, F2, F3, F4 o F5. No hay sistema de folios propio (encargo a Axia Plataforma).

---

## 1. Activación de la Comisión

### 1.1 Condición de obligatoriedad

`CMPCA_OBLIGATORIA = (PLANTILLA_NUM > 50) O (MOD_PRUEBA = Sí)`

- PLANTILLA_NUM es calculada por el sistema (Axia RH).
- MOD_PRUEBA es pregunta de la empresa en Axia RH, sin valor por omisión. Mientras esté vacía, la condición se evalúa solo con PLANTILLA_NUM y la pantalla de la Comisión muestra un aviso para contestarla en Axia RH.

### 1.2 Leyenda fija en la configuración propia de Axia CYA

> «La Comisión Mixta de Capacitación, Adiestramiento y Productividad es obligatoria cuando la Empresa tiene más de 50 personas trabajadoras o cuando usa periodo de prueba o capacitación inicial.»

Se muestra siempre, con el estado actual debajo:
- «Obligatoria para su empresa» si CMPCA_OBLIGATORIA = Verdadero.
- «Recomendada para su empresa» si CMPCA_OBLIGATORIA = Falso y PLANTILLA_NUM > CMPCA_PLANTILLA_RECOMENDADA. La pantalla ofrece integrarla de forma voluntaria, sin bloqueo ni alerta. Una Comisión voluntaria sigue la Base 19 al renovarse.
- «No obligatoria para su empresa» en los demás casos.

### 1.3 Estados de la Comisión

| Estado | Entra cuando | Sale cuando |
|---|---|---|
| No integrada | Valor inicial | Se registra el DOC-2 firmado |
| En integración | CMPCA_OBLIGATORIA pasa a Verdadero sin Comisión instalada, o la empresa la integra de forma voluntaria | Se registra el DOC-2 firmado |
| Instalada | Se carga el DOC-2 firmado | Vence el periodo del cargo (pasa a En renovación) |
| En renovación | Vence CMPCA_DURACION_CARGO_ANIOS contado desde FECHA_INSTALACION o desde la última renovación | Se registra la nueva integración (DOC-2 de renovación o F-4 por cada integrante), o se agota la prórroga |
| Disuelta | Solo si CMPCA_OBLIGATORIA = Falso al renovarse y la Empresa decide no conservarla (Base 19) | Nueva integración |

- La Comisión **nunca** se disuelve automáticamente por bajar de 50 personas (Base 19). Si en la renovación CMPCA_OBLIGATORIA = Falso, el sistema pregunta: «¿La Empresa conserva la Comisión de forma voluntaria?». Con Sí, se renueva; con No, pasa a Disuelta y se guarda la respuesta con fecha y usuario. La constancia en acta de la decisión de no conservarla se hace con un F-1 (sesión extraordinaria) que el sistema precarga con ese punto del orden del día.
- Con la Comisión Disuelta y CMPCA_OBLIGATORIA = Verdadero, vuelve a En integración.

### 1.4 Alerta de integración (contradicción 7 del mapa)

- **Disparo:** CMPCA_OBLIGATORIA pasa de Falso a Verdadero (o es Verdadero al contratar Axia CYA) y la Comisión está en No integrada o Disuelta.
- **Plazo:** CMPCA_PLAZO_INTEGRACION_DIAS días hábiles desde la fecha del disparo; se guarda como CMPCA_FECHA_LIMITE_INTEGRACION.
- **Destinatarios:** usuarios de Recursos Humanos de la empresa (y consultoría, si la empresa la tiene asignada).
- **Repetición:** al disparo, a la mitad del plazo, a 5 días hábiles del vencimiento y, vencido el plazo, semanal hasta que se registre el DOC-2 firmado.
- **Mensaje:** «La Comisión Mixta de Capacitación, Adiestramiento y Productividad es obligatoria para su empresa y no está integrada. Fecha límite sugerida: {{CMPCA_FECHA_LIMITE_INTEGRACION}}.»

### 1.5 Opinión aun con 50 personas o menos

Mientras la Comisión esté Instalada o En renovación, el F-2 se genera para toda terminación al vencer el periodo de prueba o de capacitación inicial, cualquiera que sea PLANTILLA_NUM.

---

## 2. Datos de entrada

### 2.1 Leídos de Axia RH (no se capturan aquí)

| Variable | Nivel | Uso en este módulo |
|---|---|---|
| PATRON_RAZON_SOCIAL, PATRON_RFC, PATRON_DOMICILIO, PATRON_ACTIVIDAD | Empresa | Carátula de DOC-1 y DOC-2; título de todos los formatos |
| REP_NOMBRE, REP_CARACTER | Empresa | Firma del DOC-1; nombramiento de la representación de la Empresa (DOC-2, F-4). Si hay varios representantes, el usuario elige uno |
| PLANTILLA_NUM | Calculada (función por fecha de corte) | §1.1 y §1.2 con la fecha del día; autentificación de la DC-3 con la fecha de término de cada curso (la ejecuta el módulo de constancias; no condiciona el texto de la Base 15) |
| MOD_PRUEBA | Empresa (P6) | §1.1 |
| SINDICATO, SINDICATO_NOMBRE | Empresa (1.8) | DOC-1; antecedentes del DOC-2; Base 7; F-4 |
| DESIGNACION_OBRERA | Empresa (1.8) | Antecedentes del DOC-2; Base 7; F-4. Solo existe con SINDICATO = No |
| NUM_REPRESENTANTES_POR_PARTE | Empresa (1.8) | Número de filas de integrantes; Base 4; validación de paridad |
| REPRESENTANTES_SUPLENTES | Empresa (1.8) | Filas de suplentes; Bases 4, 7 y 12 |
| CENTRO_NOMBRE, CENTRO_REGISTRO_PATRONAL | Catálogo de centros | Carátula (una fila por centro en que rige la Comisión) |
| CENTRO_MUNICIPIO_ESTADO | Derivada del catálogo | Lugar de firma del DOC-1 y del F-2 |
| TRAB_NOMBRE, PUESTO, FECHA_INICIO, PRUEBA_OPCION | Alta | F-2; selección de integrantes |
| PERIODO_FIN | Alta y módulo 4 | F-2: fecha de vencimiento del periodo (FECHA_VENCIMIENTO_PERIODO queda como alias; equivalencia pedida a Axia Plataforma) |
| CT_DOMICILIO | Alta | Centro de cada integrante (validación §4.2) |
| CLASIFICACION | Organigrama | Validación de representantes obreros (no Confianza) |

### 2.2 Configuración propia de Axia CYA (por empresa)

| Variable | Tipo | Por omisión | Validación | Activa |
|---|---|---|---|---|
| CMPCA_DURACION_CARGO_ANIOS | Entero | 2 | ≥ 1 | Base 5; estado En renovación |
| CMPCA_PRORROGA_DIAS | Entero (días hábiles) | 30 | ≥ 0 | Base 5; alerta de prórroga |
| CMPCA_SESIONES_PERIODICIDAD | Mensual · Bimestral · Trimestral · Semestral | Trimestral | — | Base 11; calendario de sesiones |
| CMPCA_MODALIDAD_SESIONES | Presencial · Híbrida | Presencial | — | Base 11 |
| CMPCA_FIRMA_DC3 | Autógrafa · Digitalizada | Autógrafa | Digitalizada exige F-3 vigente (§4.5) | Base 15; F-3; F-4 QUINTO |
| CMPCA_MOD_PRODUCTIVIDAD | Sí/No | No | — | Solo Base 17 y su remisión en la Base 3, numeral 13 |
| CMPCA_DIAS_OBJECION | Entero (días hábiles) | 10 | ≥ 1; visible y obligatoria solo con CMPCA_MOD_PRODUCTIVIDAD = Sí | Base 17 |
| CMPCA_DIAS_RESOLUCION | Entero (días hábiles) | 15 | ≥ 1; ídem | Base 17 |
| CMPCA_ANIOS_CONSERVACION | Entero | 5 | ≥ 1; sujeto a la tabla transversal de conservación de Axia RH | Base 16; §7 |
| CMPCA_PLAZO_INTEGRACION_DIAS | Entero (días hábiles) | 30 | ≥ 1 | §1.4 |
| CMPCA_PLAZO_DESIGNACION_DIAS | Entero (días hábiles) | 10 | ≥ 1 | DOC-1 |
| CMPCA_SUBCOMISIONES | Sí/No | No | Con Sí exige CMPCA_LISTA_SUBCOMISIONES | DOC-2, acuerdo QUINTO |
| CMPCA_LISTA_SUBCOMISIONES | Selección de centros del catálogo | — | Al menos un centro; solo centros del alcance | DOC-2, acuerdo QUINTO |
| CMPCA_CENTROS_ALCANCE | Selección de centros del catálogo | Todos los centros | Al menos uno | Carátula; validación de integrantes (§4.2) |
| CMPCA_PLANTILLA_RECOMENDADA | Entero | 10 | ≥ 1 | Leyenda «Recomendada» (§1.2). Decisión 2 de planes y programas |

CMPCA_CENTROS_ALCANCE es la lista de centros en que rige la Comisión que la carátula imprime («una fila por centro»).

Cambiar un parámetro con la Comisión Instalada no modifica documentos ya firmados. El sistema avisa: «El cambio aplicará a los documentos que se generen a partir de hoy. Las Bases firmadas solo cambian por acuerdo de ambas representaciones (Base 20); genere un F-1 con el acuerdo de reforma.»

---

## 3. Entidades

| Entidad | Campos principales | Relación |
|---|---|---|
| Comisión | Estado, FECHA_INSTALACION, fecha de vencimiento del cargo, folio del DOC-2 vigente, CMPCA_FECHA_LIMITE_INTEGRACION | Una por empresa (las subcomisiones son atributo, no comisiones distintas) |
| Integrante | Persona (ID del alta), representación (Empresa · Personas trabajadoras), carácter (Propietaria · Suplente), cargo (Coordinación · Secretaría · Vocal · —), suplente de (ID del propietario), fecha de alta, fecha de baja, causa de baja, folio de alta (DOC-2 o F-4), firma digitalizada autorizada (Sí/No, folio F-3) | N por Comisión |
| Sesión (F-1) | Número consecutivo, tipo, fecha, convocante, asistencia, quórum, conduce secretaría, acuerdos, asuntos sin acuerdo, próxima sesión | N por Comisión |
| Acuerdo | Número `{NUM_SESION}-{nn}`, texto, votos por representación, responsable, fecha límite, estado (Pendiente · En proceso · Cumplido · Vencido), evidencia | N por sesión |
| Opinión (F-2) | Persona, modalidad, fechas, sentido, emitida, folio | 1 por terminación al vencer el periodo |
| Acuerdo de firma digitalizada (F-3) | Firmantes, archivos, responsable de resguardo, vigencia | N; solo uno vigente |
| Sustitución (F-4) | Saliente, entrante, causa, forma de cobertura | N |
| Informe anual (F-5) | Periodo, datos agregados | 1 por cada 12 meses |

**Integración vigente** = integrantes con fecha de alta y sin fecha de baja. Todos los formatos leen la integración vigente a la fecha del documento.

---

## 4. Documentos

Para cada documento: disparador, pantalla de captura, validaciones, firmantes, salida y efectos. Los textos que se imprimen son los del modelo; aquí solo se indican variables y condiciones.

### 4.1 DOC-1 · Oficio al sindicato

- **Disparador:** SINDICATO = Sí y Comisión en No integrada, En integración o En renovación. Botón «Generar oficio al sindicato».
- **Captura (evento):**

| Variable | Tipo | Validación |
|---|---|---|
| CCT_DATOS | Texto | Obligatoria |
| CCT_REGULA_COMISION | Sí/No | No por omisión |
| CCT_CLAUSULA_COMISION | Texto | Obligatoria con CCT_REGULA_COMISION = Sí |
| FECHA_OFICIO | Fecha | Hoy por omisión; no futura |

- **Condiciones de texto:** `[SI REPRESENTANTES_SUPLENTES = Sí]` agrega «y a igual número de suplentes»; `[SI CCT_REGULA_COMISION = Sí]` agrega la remisión a la cláusula.
- **Firma:** REP_NOMBRE (autógrafa o electrónica). Acuse del sindicato: se carga escaneado con fecha de recepción (CMPCA_OFICIO_ACUSE_FECHA).
- **Efectos:** con el acuse cargado, el sistema calcula la fecha límite de designación = CMPCA_OFICIO_ACUSE_FECHA + CMPCA_PLAZO_DESIGNACION_DIAS días hábiles y alerta a RH al vencer sin designación registrada.

### 4.2 DOC-2 · Acta de integración e instalación con Bases de Funcionamiento (Anexo Único)

- **Disparador:** Comisión en No integrada, En integración, En renovación o Disuelta. Botón «Integrar Comisión».
- **Paso 1 · Designación de la representación de las personas trabajadoras.** La pantalla depende de SINDICATO y DESIGNACION_OBRERA:

| Caso | Se pide | Antecedente que se imprime |
|---|---|---|
| SINDICATO = No y DESIGNACION_OBRERA = Designación | FECHA_DESIGNACION_OBRERA (fecha, no futura); FORMA_DESIGNACION_OBRERA (texto libre, obligatorio; ej. «reunión de las personas trabajadoras del turno matutino»); CONFORMIDAD_FIRMAS (Sí/No, **No por omisión**); con Sí, NUM_FIRMAS_CONFORMIDAD (entero ≥ 1) y carga del Anexo A firmado | I y, con CONFORMIDAD_FIRMAS = Sí, II |
| SINDICATO = No y DESIGNACION_OBRERA = Elección | FECHA_JORNADA_ELECCION y selección del acta D-02 ya generada en el kit de PTU (Axia RH); el sistema copia de D-02 los electos de la boleta de esta Comisión | I (elección) |
| SINDICATO = Sí | FECHA_DESIGNACION_SINDICAL y carga del escrito del sindicato (Anexo A) | I (sindicato) |

- **Paso 2 · Nombramiento de la representación de la Empresa.** FECHA_NOMBRAMIENTO_EMPRESA (fecha) y REP_NOMBRE que nombra. Anexo B: nombramiento escrito que el sistema genera como hoja simple con los nombres elegidos, o que la empresa carga.
- **Paso 3 · Integrantes.** Tabla con exactamente NUM_REPRESENTANTES_POR_PARTE propietarios por parte y, con REPRESENTANTES_SUPLENTES = Sí, el mismo número de suplentes por parte, cada suplente ligado a un propietario de su misma representación.

  Variables: INTEGRANTE_EMPRESA_CMPCA_n, INTEGRANTE_TRAB_CMPCA_n, SUPLENTE_EMPRESA_CMPCA_n, SUPLENTE_TRAB_CMPCA_n y sus PUESTO_ (el puesto se toma del alta; no se captura).

  Validaciones bloqueantes:
  1. Cada integrante es una persona con relación de trabajo vigente en el alta.
  2. Representación de las personas trabajadoras (propietarios y suplentes): CLASIFICACION ≠ Confianza y CT_DOMICILIO dentro de CMPCA_CENTROS_ALCANCE. Mensaje: «Esta persona no puede representar a las personas trabajadoras: ocupa un puesto de confianza o no trabaja en un centro donde rige la Comisión».
  3. Una persona no puede estar en las dos representaciones de esta Comisión.
  4. Igual número de propietarios por parte; ninguna fila vacía.

  Permitido: que una persona sea integrante de otras comisiones (Base 4).

- **Paso 4 · Cargos.** Automático: Coordinación = INTEGRANTE_EMPRESA_CMPCA_1; Secretaría = INTEGRANTE_TRAB_CMPCA_1; los demás propietarios, Vocal. El usuario puede elegir cuál propietario de la Empresa coordina y cuál de las personas trabajadoras ocupa la secretaría, pero no puede asignar la coordinación a la representación obrera ni la secretaría a la de la Empresa.
- **Paso 5 · Datos del acta.** LUGAR_INSTALACION, FECHA_INSTALACION (no anterior a la designación ni al nombramiento), HORA_INSTALACION, HORA_CIERRE_INSTALACION (posterior a la de inicio), FECHA_PRIMERA_SESION (posterior a FECHA_INSTALACION), PLAN_VIGENTE (Sí/No), con No FECHA_LIMITE_PLAN, con Sí VIGENCIA_PLAN (si existe el módulo de planes, se lee de ahí y no se captura).
- **Numeración de antecedentes.** NUM_ANTECEDENTE = número romano siguiente al último antecedente impreso (II si solo se imprimió I; III si se imprimió II).
- **Bases (Anexo Único).** Se imprimen completas con estas condiciones: en el numeral 13 de la Base 3, solo la remisión a la Base 17 `[SI CMPCA_MOD_PRODUCTIVIDAD = Sí]`; Base 4, 7 y 12 `[SI REPRESENTANTES_SUPLENTES = Sí]`; Base 7 por SINDICATO y DESIGNACION_OBRERA; Base 11 `[SI CMPCA_MODALIDAD_SESIONES = Híbrida]`; Base 15 completa (las dos reglas, sin condición por PLANTILLA_NUM; decisión del 07/12/2026), con su párrafo de firma digitalizada `[SI CMPCA_FIRMA_DC3 = Digitalizada]`; Base 17 completa `[SI CMPCA_MOD_PRODUCTIVIDAD = Sí]`. Las Bases 3 (numerales 1 a 13; corregido el 25/12/2026 conforme al modelo v1.1), 1, 2, 5, 6, 8 a 10, 13, 14, 16, 18 a 20 y el transitorio se imprimen siempre.
- **Apéndices de las Bases (25/12/2026).** Después del transitorio, cada uno en página nueva. **Apéndice 1:** el HTML `axia-cya/modelos/diagramas/Bases de Funcionamiento.html`, insertado tal como está, en una página y con su texto alternativo; se imprime siempre, sin variables ni condiciones. **Apéndice 2:** la tabla del modelo; el renglón de D-01 y D-02 `[SI SINDICATO = No Y DESIGNACION_OBRERA = Elección]` y el del acuerdo de productividad `[SI CMPCA_MOD_PRODUCTIVIDAD = Sí]`. Los dos forman parte del acta que se firma y entran en su huella. Un cambio solo en el Apéndice 2 no pide acta, acuerdo ni firma nuevos: se aplica a las actas que se generen después. Las Comisiones ya instaladas conservan sus Bases y reciben los apéndices en su siguiente renovación o reforma.
- **Firma:** todas las personas integrantes, propietarias y suplentes. Sin firma de REP_NOMBRE en el acta (firma el nombramiento, Anexo B).
- **Efectos al cargar el acta firmada:** Comisión pasa a Instalada; se guardan FECHA_INSTALACION y la fecha de vencimiento del cargo (FECHA_INSTALACION + CMPCA_DURACION_CARGO_ANIOS años); se cierra la alerta de §1.4; se genera el aviso «Elabore y firme el DC-1 con fecha de constitución {{FECHA_INSTALACION}}» con enlace al módulo de DC-1; se programa la primera sesión en el calendario.

### 4.3 F-1 · Acta de sesión

- **Disparador:** manual («Nueva sesión») o desde el calendario de sesiones (§5).
- **Captura:** TIPO_SESION (Ordinaria · Extraordinaria); NUM_SESION (consecutivo automático, no editable); LUGAR_SESION (con CMPCA_MODALIDAD_SESIONES = Híbrida admite «Videoconferencia en {plataforma}»); FECHA_SESION; HORA_INICIO_SESION; FECHA_CONVOCATORIA_SESION; CONVOCANTE (Coordinación · Secretaría); asistencia por integrante vigente (ASISTE_*: Sí/No); SUPLENTE_EN_FUNCIONES con SUPLENTE y PROPIETARIA_AUSENTE; CONDUCE_SECRETARIA con MOTIVO_SUPLENCIA (Coordinación no convocó oportunamente · Coordinación no asistió); ORDEN_DEL_DIA; acuerdos; asuntos sin acuerdo; PROPUESTAS_RECIBIDAS; FECHA_PROXIMA_SESION; HORA_CIERRE_SESION.
- **Precargas:** la tabla III se llena con los acuerdos de sesiones anteriores en estado Pendiente, En proceso o Vencido; el usuario actualiza su estado y evidencia. En una ordinaria, el primer punto de ORDEN_DEL_DIA es «Seguimiento de acuerdos anteriores» y no se puede quitar.
- **Puntos del orden del día que propone el sistema.** Cada punto precargado conserva un identificador de origen y su resultado (tratado con acuerdo, tratado sin acuerdo, «Sin asuntos en el periodo»), porque el expediente único los lee:
  1. **Productividad, en toda sesión ordinaria**, después del seguimiento de acuerdos: «Propuestas de cambios en maquinaria, equipo, organización del trabajo y relaciones laborales para incrementar la productividad» (Base 3, numeral 4), «Medidas acordadas por los comités de productividad» (numeral 11) y «Vigilancia de los acuerdos de productividad» (numeral 12); con CMPCA_MOD_PRODUCTIVIDAD = Sí, también «Objeciones al reparto de beneficios de productividad» (numeral 13). El identificador es el numeral de la Base 3. Se puede capturar «Sin asuntos en el periodo», pero no quitarlos. El inspector revisa que haya sesiones sobre cada función; el F-1 que las trata, aun sin acuerdos, es la evidencia.
  2. **DNC:** cuando RH entrega el resumen de la DNC por puesto, «Revisión del diagnóstico de necesidades de capacitación» en la siguiente sesión, o en una extraordinaria si no hay sesión dentro de 10 días hábiles. El F-1 queda ligado al folio de la DNC-4 y viceversa. Sin sesión en el plazo, la constancia de entrega oportuna vive en la DNC-4.
  3. **Planes y programas:** «Aprobación del plan y programas», «Modificaciones operativas al plan» y «Programas de capacitación inicial aprobados», cuando ese módulo los entrega; y «Revisión del plan aprobado con constancia» en la siguiente ordinaria cuando el plan se aprobó sin sesión (sus observaciones se atienden por PPC-4). Al ligar el F-1 de la aprobación del plan, RH indica PPC_ACUERDO (Sí, si el acta registra el acuerdo; No, si quedó en el apartado V, y entonces el F-1 debe tener las posiciones de ambas representaciones). Un F-1 de sesión sin quórum puede ligarse al plan como PPC_F1_FOLIO, como prueba de que se convocó.
  4. **Visita de inspección:** «Visita de inspección del {fecha}» en la siguiente ordinaria, o en una extraordinaria si RH lo pide, para que conste quién intervino y qué se pidió (§7.1).
  5. **Conservación de la Comisión:** el F-1 extraordinario de §1.3.
- **Validaciones:**
  1. Quórum (Base 12): propietarios presentes (o suplentes en funciones) ≥ mitad más uno de los propietarios **y** al menos uno de cada representación. Sin quórum, el sistema no deja registrar acuerdos y ofrece imprimir el acta como «sesión sin quórum».
  2. Un suplente solo vota si su propietario está ausente.
  3. Extraordinaria: FECHA_CONVOCATORIA_SESION al menos 3 días hábiles antes de FECHA_SESION, o 1 día hábil si el orden del día solo trata opiniones de la Base 14. Si no se cumple, aviso no bloqueante.
  4. CONVOCANTE = Secretaría exige CONDUCE_SECRETARIA = Sí y MOTIVO_SUPLENCIA.
  5. Cada acuerdo (tabla IV): VOTOS_EMPRESA y VOTOS_TRABAJADORES (a favor / en contra, sobre los presentes con voto). Se aprueba solo si en **cada** representación los votos a favor superan la mitad de sus presentes con voto (Base 13). Si no, el sistema lo mueve a «Asuntos sin acuerdo» y pide POSICION_EMPRESA, POSICION_TRABAJADORES y TRATAMIENTO_DESACUERDO (Se tratará en la sesión del {fecha} · Se solicitará asistencia técnica de la STPS). Un acuerdo aprobado exige RESPONSABLE_ACUERDO y FECHA_LIMITE_ACUERDO; sin ellos, se guarda como comentario (no como acuerdo).
- **Firma:** las personas asistentes; la secretaría certifica. Si alguien se niega a firmar, se marca en la lista y el acta se carga con las firmas que reúnan el quórum.
- **Efectos:** crea los acuerdos con estado Pendiente; actualiza el estado de los acuerdos anteriores; un acuerdo con fecha límite vencida y sin evidencia pasa a Vencido automáticamente.

### 4.4 F-2 · Opinión sobre el periodo de prueba o de capacitación inicial

- **Disparador:** en Axia RH, el módulo 4 inicia una terminación al vencer el periodo de una persona con PRUEBA_OPCION = Periodo de prueba o Capacitación inicial, y la empresa tiene Axia CYA con la Comisión Instalada o En renovación. El F-2 se genera e imprime **junto con** los documentos de terminación (sin alerta previa ni días de aviso: decisión del 26/10/2026).
- **Derivadas:**
  - ARTICULO_LFT = «39-A» si PRUEBA_OPCION = Periodo de prueba; «39-B» si Capacitación inicial.
  - PERIODO_FIN: la entrega el módulo 4 de Axia RH; no se captura aquí.
  - DOC_FOLIO: tipo CMPCA, subtipo F2.
- **Captura (evento):**

| Variable | Tipo | Validación |
|---|---|---|
| F2_SOLICITUD_FECHA | Fecha | Obligatoria; anterior a PERIODO_FIN (bloqueante si no: «La solicitud debe hacerse antes del vencimiento») |
| FECHA_EVALUACION_FINAL | Fecha | Obligatoria; ≤ F2_SOLICITUD_FECHA |
| EXPEDIENTE_CAPACITACION | Referencia | Obligatoria con PRUEBA_OPCION = Capacitación inicial; selección, por su folio, del expediente de la capacitación impartida (GC-5 de gestión de cursos: temas impartidos con su evidencia y evaluación final), o carga de constancias de un capacitador externo |
| RESULTADOS_EVALUACION | Texto | Opcional |
| MANIFESTACIONES | Texto | Opcional |
| F2_EMITIDA | Sí/No | Obligatoria |
| ANALISIS_OPINION | Texto largo | Obligatoria con F2_EMITIDA = Sí |
| F2_SENTIDO | Favorable · Desfavorable · Sin acuerdo | Obligatoria con F2_EMITIDA = Sí; vacía con No |
| OPINION_EMPRESA, OPINION_TRABAJADORES | Texto | Obligatorias con F2_SENTIDO = Sin acuerdo |
| F2_FECHA | Fecha | Obligatoria; ≥ F2_SOLICITUD_FECHA |
| F2_FIRMANTE_RH | Usuario de RH | Obligatorio con F2_EMITIDA = No |

- **Condiciones de texto:**
  - Apartado 2, tercera viñeta: `[SI PRUEBA_OPCION = Capacitación inicial]`.
  - Apartado 4: con F2_SENTIDO ≠ Sin acuerdo, la fórmula del 39-A (periodo de prueba) o del 39-B (capacitación inicial), con «sí» (Favorable) o «no» (Desfavorable); con Sin acuerdo, la opinión de cada representación.
  - Apartados 3 a 5 y firmas de la Comisión: `[SI F2_EMITIDA = Sí]` (aprobado; apartado 5 y bloque de firmas, el 07/12/2026).
  - Con F2_EMITIDA = No: se imprimen los apartados 1 y 2 y la **Constancia de solicitud oportuna** como apartado 3, con su propio bloque de firmas.
- **Firma:** con F2_EMITIDA = Sí, un integrante de cada representación (por omisión, coordinación y secretaría) y certifica la secretaría. Con F2_EMITIDA = No, F2_FIRMANTE_RH y la coordinación.
- **Regla de orden con la terminación** (la ejecuta el módulo 4 de Axia RH; encargo del 06/12/2026). El F-2 y la terminación pueden tener la misma fecha. El F-2 firmado debe cargarse antes que la terminación firmada (orden por fecha y hora de carga). Si F2_FECHA es posterior a la fecha de firma de la terminación, o la terminación se carga primero, el sistema avisa sin bloquear y no se genera el comunicado de respaldo.
- **No bloquea la baja:** si RH elige «Continuar sin requisitos» en el módulo 4, la baja procede con convenio y no se genera el comunicado de respaldo (regla de Axia RH del 10/11/2026). Este módulo solo deja el F-2 sin generar y lo registra en la bitácora.
- **No se entrega a la persona trabajadora:** el F-2 se archiva en el expediente de la persona y en el de la Comisión. El sistema no lo incluye en los documentos que se entregan o envían a la persona.
- **Salida hacia Axia RH:** al guardar el F-2 firmado, se publican F2_EMITIDA, F2_FECHA, F2_SENTIDO y F2_SOLICITUD_FECHA (§6.1).

### 4.5 F-3 · Acuerdo de firma digitalizada de constancias

- **Disparador:** CMPCA_FIRMA_DC3 cambia a Digitalizada, o se sustituye un firmante autorizado.
- **Captura:** sesión en que se acuerda (liga a un F-1 existente: NUM_SESION, FECHA_SESION); FIRMANTE_EMPRESA y FIRMANTE_TRAB (integrantes propietarios vigentes); carga de la imagen de firma de cada uno (ARCHIVO_FIRMA_EMPRESA, ARCHIVO_FIRMA_TRAB: PNG con fondo transparente, tamaño máximo 1 MB); UBICACION_RESGUARDO; RESPONSABLE_RESGUARDO, PERSONAS_CON_ACCESO y RESPONSABLE_SIRCE (usuarios del sistema).
- **Validaciones:** el acuerdo exige la firma autógrafa de **todos** los propietarios vigentes (unanimidad). Hasta cargar el acuerdo firmado, la firma digitalizada no se activa.
- **Control de uso:**
  - Las imágenes se guardan cifradas y solo las ven PERSONAS_CON_ACCESO.
  - Solo se aplican a DC-3 de cursos del plan vigente y de personas marcadas como aprobadas en la lista de resultados firmada por el instructor o agente capacitador (regla que ejecuta «Constancias y SIRCE»).
  - Cada emisión crea un registro en la bitácora de firma: fecha, curso, número de constancias y usuario.
  - Cualquier firmante puede consultar la relación de constancias emitidas con su firma.
- **Revocación automática:** al registrar la baja del firmante como integrante (F-4) o al marcar «Retiro de consentimiento» o «Uso indebido», el sistema desactiva su imagen, la elimina del almacenamiento, registra quién y cuándo, y vuelve a firma autógrafa hasta un nuevo F-3.
- **Firma:** autógrafa de todas las personas integrantes propietarias.

### 4.6 F-4 · Acta de sustitución de integrante

- **Disparador:** manual, o automático (como alerta, no como documento) cuando en Axia RH:
  - termina la relación de trabajo de un integrante; o
  - un integrante de la representación de las personas trabajadoras pasa a un puesto con CLASIFICACION = Confianza; o
  - un integrante acumula tres inasistencias consecutivas injustificadas a sesiones ordinarias (contadas en los F-1).
- **Captura:** sesión en que se registra (NUM_SESION, LUGAR_SESION, FECHA_SESION); NOMBRE_SALIENTE (integrante vigente); CARACTER_SALIENTE y REPRESENTACION_SALIENTE (se leen del integrante); CAUSA_SUSTITUCION (Terminación de la relación de trabajo · Renuncia escrita al cargo · Promoción a puesto de confianza · Tres inasistencias consecutivas injustificadas · Decisión de quien la designó); DOCUMENTO_CAUSA (carga); VACANTE (se deriva de la representación).
- **Forma de cobertura (se elige automáticamente, el usuario confirma):**
  1. Vacante obrera con suplente: el suplente del saliente asume (HAY_SUPLENTE = Sí). Si el saliente era suplente, la vacante es de suplente y sigue las reglas 2 a 4.
  2. Vacante obrera sin suplente, SINDICATO = No y DESIGNACION_OBRERA = Designación: se capturan los datos de la designación (como §4.2, paso 1) y NOMBRE_ENTRANTE.
  3. Vacante obrera sin suplente y DESIGNACION_OBRERA = Elección: se liga a un acta D-02 posterior.
  4. Vacante obrera sin suplente y SINDICATO = Sí: se carga la designación sindical.
  5. Vacante de la Empresa: nombramiento escrito de REP_NOMBRE.

  Para los casos 2 a 4, el sistema calcula la fecha límite = fecha de la causa + 20 días hábiles (Base 7) y alerta a RH.
- **Validaciones del entrante:** las de §4.2, paso 3.
- **Cargo:** si el saliente tenía Coordinación o Secretaría, se pide NOMBRE_NUEVO_CARGO entre los propietarios de **la misma** representación.
- **Firma digitalizada:** `[SI CMPCA_FIRMA_DC3 = Digitalizada]` y el saliente era firmante autorizado: se ejecuta la revocación de §4.5 y se imprime el punto QUINTO.
- **Firma:** asistentes y entrante. Si la causa es terminación de la relación, no se pide la firma del saliente.
- **Efectos:** fecha de baja del saliente; alta del entrante con el mismo periodo restante (concluye el periodo de quien sustituye).

### 4.7 F-5 · Informe anual de actividades

- **Disparador:** alerta cada 12 meses desde FECHA_INSTALACION (§5). Se genera desde la pantalla de la Comisión.
- **Periodo:** FECHA_INICIO_PERIODO = aniversario anterior (o FECHA_INSTALACION); FECHA_FIN_PERIODO = día anterior al aniversario.
- **Precarga automática:**

| Apartado | Fuente |
|---|---|
| 1 | Integración vigente (TABLA_INTEGRANTES) y folios de F-4 del periodo (FOLIOS_F4) |
| 2 | Calendario y F-1 del periodo: programadas, celebradas, extraordinarias, folios, acuerdos adoptados, cumplidos y pendientes |
| 3 | Módulo de planes y programas: una fila por programa vigente en el periodo (PLAN_FOLIO_N, PLAN_ALCANCE_N, INICIO_PLAN_N, FIN_PLAN_N, ETAPA_ACTUAL_N, TOTAL_ETAPAS_N; decisión E10; nombres aprobados el 07/12/2026). Mientras planes y programas admita un solo programa, una fila. AJUSTES_PROPUESTOS se captura |
| 4 | Gestión de cursos: una fila por curso del periodo (CURSO_N, AGENTE_N, HORAS_N, APROBADAS_N). Constancias y SIRCE: ENTREGA_OPORTUNA_N = Sí si todas las DC-3 se entregaron dentro de 20 días hábiles del término del curso. Si la empresa usa la evaluación de satisfacción (GC-6), gestión de cursos entrega sus totales por curso y agente, sin nombres, para el apartado 4 o el 8 |
| 5 | Acuses del SIRCE (FECHA_SIRCE, FOLIO_ACUSE_SIRCE); si no hay, SIRCE_PRESENTADO = No con FECHA_LIMITE_SIRCE y RESPONSABLE_SIRCE |
| 6 | F-2 del periodo: emitidos, sin acuerdo y constancias de solicitud oportuna |
| 7 | Captura (MEDIDAS_PRODUCTIVIDAD, ACUERDOS_PRODUCTIVIDAD, PROPUESTAS_ORGANIZACION), con la lista de los F-1 del periodo que trataron los puntos de productividad (§4.3) como ayuda; objeciones recibidas y resueltas desde el registro de la Base 17 si CMPCA_MOD_PRODUCTIVIDAD = Sí, captura manual si No |
| 8 y 9 | Captura |
- **Firma:** coordinación y secretaría; certifica la secretaría. Se aprueba en una sesión: se liga a un F-1 (NUM_SESION, FECHA_SESION).

---

## 5. Calendario y alertas

| Alerta | Disparo | Destinatario | Se cierra con |
|---|---|---|---|
| Integración obligatoria | §1.4 | RH | DOC-2 firmado cargado |
| Designación del sindicato vencida | Acuse del DOC-1 + CMPCA_PLAZO_DESIGNACION_DIAS sin designación registrada | RH | Designación cargada |
| Renovación | 30 días naturales antes del vencimiento del cargo | RH y coordinación | Nueva integración |
| Prórroga agotándose | Vencido el cargo, a 5 días hábiles de cumplir CMPCA_PRORROGA_DIAS | RH y coordinación | Nueva integración |
| Sesión ordinaria | Según CMPCA_SESIONES_PERIODICIDAD, desde la primera sesión; aviso 5 días hábiles antes | Coordinación y secretaría | F-1 registrado en el periodo |
| Sesión no celebrada | Termina el periodo de la sesión sin F-1 ordinario | Coordinación, secretaría y RH | F-1 registrado |
| Acuerdo vencido | FECHA_LIMITE_ACUERDO sin evidencia | Responsable del acuerdo y coordinación | Estado Cumplido |
| Vacante sin cubrir | Causa de sustitución + 20 días hábiles | RH | F-4 cargado |
| Integrante con causa de sustitución | §4.6 disparadores automáticos | RH y coordinación | F-4 cargado o descartado con motivo |
| Informe anual | Aniversario de FECHA_INSTALACION | Coordinación y secretaría | F-5 firmado cargado |
| Objeción de productividad | Solo con CMPCA_MOD_PRODUCTIVIDAD = Sí: registro de objeción + CMPCA_DIAS_RESOLUCION | Coordinación y secretaría | Resolución registrada |

Todas las alertas se ven en la pantalla de la Comisión y en el tablero de alertas general del sistema.

Con CMPCA_MOD_PRODUCTIVIDAD = Sí, el módulo incluye un registro simple de objeciones: persona, fecha de pago o comunicación del beneficio, fecha de la objeción (validación: ≤ fecha de pago + CMPCA_DIAS_OBJECION días hábiles, aviso no bloqueante), resolución, fecha de resolución y notificación.

---

## 6. Interfaz con Axia RH

### 6.1 Lo que Axia RH lee de este módulo (no cambiar sin avisar al Cerebro de Axia RH)

| Variable | Tipo | Valores |
|---|---|---|
| F2_EMITIDA | Sí/No | — |
| F2_FECHA | Fecha | Fecha de la opinión o de la constancia de solicitud oportuna |
| F2_SENTIDO | Texto | Favorable · Desfavorable · Sin acuerdo; vacío con F2_EMITIDA = No |
| F2_SOLICITUD_FECHA | Fecha | — |
| CAPACITACION_EVIDENCIA | Referencia | El EXPEDIENTE_CAPACITACION del F-2: folio del GC-5 de gestión de cursos (capacitación inicial) |

**Aviso a Axia RH:** F2_SENTIDO tiene tres valores. El comunicado de respaldo del módulo 4 debe prever «Sin acuerdo» (encargo a Axia RH del 06/12/2026). La evaluación final de la capacitación inicial vive en un solo registro, en el GC-5 o en el módulo 4 (decisión G3); la otra línea la lee.

### 6.2 Lo que este módulo lee de Axia RH

Las variables de §2.1 y, del módulo 4, el evento «terminación al vencer el periodo» con PERIODO_FIN. La regla de orden de §4.4 la valida el módulo 4 con F2_FECHA y la hora de carga del F-2.

### 6.3 Cliente sin Axia CYA

Si la empresa no contrata Axia CYA:

- No existen la pantalla ni los documentos de la Comisión.
- Si MOD_PRUEBA = Sí, Axia RH muestra en la configuración y en el módulo 4: «La Comisión Mixta de Capacitación, Adiestramiento y Productividad es obligatoria cuando la Empresa usa periodo de prueba o capacitación inicial. Se integra y opera con Axia CYA.» (Decisión comercial del 06/12/2026; encargo a Axia RH en `axia-cya/encargos-para-axia-rh.md`.)
- La terminación al vencer el periodo sigue el flujo «Continuar sin requisitos» de Axia RH.

### 6.4 Elección con D-01 y D-02

Con DESIGNACION_OBRERA = Elección, la jornada de elección se genera en el kit de PTU de Axia RH, con boleta separada para esta Comisión. Este módulo solo lee del D-02: fecha de la jornada, electos de la boleta de esta Comisión (propietarios y suplentes) y el PDF firmado, que guarda como Anexo A.

---

## 7. Archivo, acceso e inspección

- El expediente de la Comisión guarda, con su folio y su PDF firmado: DOC-1 y su acuse; DOC-2 con Anexo A, Anexo B y Anexo Único; DC-1 (enlace al módulo que lo genera); todos los F-1 a F-5; el registro de objeciones; las copias de DC-3 y los acuses del SIRCE (enlaces a «Constancias y SIRCE»).
- **Plazo:** durante la vigencia del plan de capacitación y CMPCA_ANIOS_CONSERVACION años posteriores; como mínimo, las actividades de los últimos 12 meses y las constancias del último año. El sistema no borra automáticamente: al cumplirse el plazo, marca el documento como «Conservación cumplida» y RH decide.
- **Acceso:** RH y consultoría, todo. Integrantes vigentes de la Comisión (función «Integrante de comisión mixta» de Axia Plataforma), solo lectura de los documentos de la Comisión, salvo los F-2. Los F-2 contienen datos personales y evaluaciones: solo RH, la coordinación y la secretaría vigentes (Base 18). Los datos se tratan conforme al aviso de privacidad para personas trabajadoras.
- **Expediente del módulo:** botón «Expediente para inspección», que genera un índice en PDF con el F-5 más reciente al frente y la lista de folios de los documentos anteriores. Se conserva junto al expediente único de la línea, que lo ordena e indexa en su sección de la Comisión (donde va también el DC-1). En el exhibible del expediente único, el F-2 solo sale a demanda.

### 7.1 Visitas de inspección

- RH registra la visita: fecha, materia, autoridad, número de orden y archivo del acta (el acta solo la ve RH). El sistema calcula la fecha límite para observaciones y pruebas (cinco días hábiles de la autoridad desde el día hábil siguiente a la llegada; tabla normativa con vigencia).
- Al registrarla, avisa a la coordinación y la secretaría vigentes y les da acceso de solo lectura a la **variante Comisión** del expediente único (sin CURP, sin imágenes de DC-3, sin GC-3, GC-4, GC-5, F-2 ni GC-7) desde el registro hasta esa fecha límite. Al vencer, el acceso se retira solo.
- Propone el punto «Visita de inspección del {fecha}» (§4.3, punto 4).

## 8. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Empresa con 40 personas, MOD_PRUEBA = No, contrata Axia CYA | Leyenda «No obligatoria»; sin alerta; puede integrar la Comisión de forma voluntaria |
| 2 | La plantilla pasa de 50 a 51 | Alerta de integración con plazo de 30 días hábiles; se repite hasta cargar el DOC-2 |
| 3 | Empresa con 30 personas cambia MOD_PRUEBA a Sí | Misma alerta que el caso 2 |
| 4 | Comisión instalada; la plantilla baja a 45 y MOD_PRUEBA = No | Sigue Instalada; al renovarse, el sistema pregunta si la conserva |
| 5 | SINDICATO = Sí | Se ofrece el DOC-1; el DOC-2 imprime el antecedente sindical; Base 7 «por escrito del sindicato» |
| 6 | SINDICATO = No, Designación, CONFORMIDAD_FIRMAS sin tocar | CONFORMIDAD_FIRMAS = No; el DOC-2 imprime el antecedente I y no el II; NUM_ANTECEDENTE = II |
| 7 | Igual que 6 con CONFORMIDAD_FIRMAS = Sí | Exige NUM_FIRMAS_CONFORMIDAD y el Anexo A; imprime I y II; NUM_ANTECEDENTE = III |
| 8 | Se elige como representante obrero a una persona con CLASIFICACION = Confianza | Bloqueo con el mensaje de §4.2 |
| 9 | REPRESENTANTES_SUPLENTES = No | Sin filas de suplentes; Bases 4, 7 y 12 sin los textos condicionados |
| 10 | F-1 con 2 propietarios por parte; asisten los 2 de la Empresa y ninguno obrero | Sin quórum; no se registran acuerdos |
| 11 | Acuerdo con Empresa 2/0 y trabajadores 1/1 | No aprobado; pasa a Asuntos sin acuerdo con posiciones |
| 12 | La coordinación no asiste; convoca y conduce la secretaría | CONDUCE_SECRETARIA = Sí; imprime el párrafo de la Base 9 con el motivo |
| 13 | Terminación al vencer un periodo de prueba, opinión Desfavorable | ARTICULO_LFT = 39-A; fórmula «no acredita satisfacer los requisitos…»; Axia RH recibe F2_SENTIDO = Desfavorable |
| 14 | Terminación al vencer una capacitación inicial sin expediente | No se puede guardar el F-2: falta EXPEDIENTE_CAPACITACION |
| 15 | Capacitación inicial, Comisión sin acuerdo | Fórmula 39-B omitida; imprime la opinión de cada representación; F2_SENTIDO = Sin acuerdo |
| 16 | La Comisión no emite opinión a tiempo | F2_EMITIDA = No; imprime la constancia de solicitud oportuna, firmada por RH y la coordinación |
| 17 | Terminación firmada con fecha anterior a F2_FECHA, o cargada antes que el F-2 | Aviso no bloqueante en el módulo 4; sin comunicado de respaldo. Misma fecha y F-2 cargado primero: sin aviso |
| 18 | RH elige «Continuar sin requisitos» | La baja procede en Axia RH; no se genera F-2; queda en bitácora |
| 19 | Firma digitalizada activa; el firmante obrero termina su relación | Alerta de sustitución; al cargar el F-4 se revoca y elimina su imagen; DC-3 vuelve a firma autógrafa |
| 20 | CMPCA_MOD_PRODUCTIVIDAD = No | Base 3 imprime los numerales 11 a 13 (el 13 sin la remisión a la Base 17); no se imprime la Base 17; F-5 imprime el apartado 7 completo |
| 21 | Empresa sin Axia CYA con MOD_PRUEBA = Sí | Leyenda de §6.3 en Axia RH; ningún documento de este módulo |
| 22 | Ningún documento generado | Sin marcas visibles, sin «Nota de uso», sin AEXIS ni AXIA; Arial 12, carta; cuerpo justificado |
| 23 | Empresa con 25 personas, MOD_PRUEBA = No | Leyenda «Recomendada para su empresa»; sin alerta |
| 24 | F-1 ordinario | Precarga los puntos de los numerales 4, 11 y 12 (y 13 con el módulo de productividad) con su identificador; no se pueden quitar |
| 25 | RH registra una visita de inspección | Aviso y acceso a la variante Comisión para coordinación y secretaría hasta la fecha límite; punto propuesto en la siguiente sesión |
| 26 | Integrante vocal abre el expediente de la Comisión | Ve todo en solo lectura, salvo los F-2 |
| 27 | F-2 con F2_EMITIDA = No | Imprime apartados 1 y 2 y la constancia como apartado 3; firman F2_FIRMANTE_RH y la coordinación; sin firmas de las representaciones |
| 28 | Comisión integrada por MOD_PRUEBA, curso que termina con 40 personas | El módulo de constancias asigna la autentificación a la Empresa; la Base 15 impresa ya prevé ese caso |
| 29 | Acta nueva, SINDICATO = No, Designación, CMPCA_MOD_PRODUCTIVIDAD = No | Apéndice 1 en una sola página; Apéndice 2 sin los renglones de D-01 y D-02 ni del acuerdo de productividad |
| 30 | Igual que 29, con Elección y CMPCA_MOD_PRODUCTIVIDAD = Sí | El Apéndice 2 imprime los dos renglones |
| 31 | Comisión instalada antes de los apéndices | No se regenera el acta firmada ni se pide otra firma |

---

## 9. Pendientes que afectan la programación

Resueltos desde la versión 1.0: prefijo CMPCA_ (registro, sección 2); Base 15 y contradicción 6 (C1-A); nombre de la fecha de vencimiento (PERIODO_FIN); reglas ⚑ (aprobadas el 06/12/2026).

1. **Tabla de conservación.** CMPCA_ANIOS_CONSERVACION (5) puede ajustarse cuando Axia RH publique la tabla transversal.
2. **Varios programas por empresa (E10).** El F-5, apartado 3, depende de que planes y programas admita varios programas vigentes; los nombres PLAN_FOLIO_N y PLAN_ALCANCE_N los aprobó el usuario el 07/12/2026 y planes y programas debe entregarlos.
3. **Encargos a otras líneas** de los que depende este módulo: Axia Plataforma (alta de variables CMPCA_ y _CMPCA, DOC_FOLIO tipo CMPCA, tipos de firma y F-3, función «Integrante de comisión mixta» con la restricción de los F-2 y la variante Comisión durante una visita, equivalencia PERIODO_FIN); Axia RH (regla de orden del F-2 en el módulo 4, F2_SENTIDO «Sin acuerdo», leyenda para clientes sin Axia CYA).

## 10. Impacto en el sistema

Variables nuevas que define esta especificación (las del modelo están en su apartado «Impacto en el sistema» y no se repiten):

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| CMPCA_OBLIGATORIA | Calculada | Verdadero/Falso | (PLANTILLA_NUM > 50) O (MOD_PRUEBA = Sí) | Leyenda; alerta de integración |
| CMPCA_FECHA_LIMITE_INTEGRACION | Calculada | Fecha | Fecha del disparo + CMPCA_PLAZO_INTEGRACION_DIAS hábiles | Alerta de integración |
| CMPCA_CENTROS_ALCANCE | Configuración propia de Axia CYA | Selección de centros | Al menos uno; por omisión todos | Carátula; validación de integrantes |
| CMPCA_OFICIO_ACUSE_FECHA | Evento (DOC-1) | Fecha | ≥ FECHA_OFICIO | Plazo de designación del sindicato |
| ARTICULO_LFT | Derivada (F-2) | 39-A · 39-B | De PRUEBA_OPCION | Título, apartados 4 y 5 del F-2 |
| DOC_FOLIO (tipo CMPCA; subtipos OFI, ACT, F1 a F5) | Sistema (Axia Plataforma) | Texto | Único por empresa | Todos los documentos (sustituye a FOLIO_OPINION y al folio propio CMPCA-{TIPO}-{AAAA}-{n}) |
| CMPCA_PLANTILLA_RECOMENDADA | Configuración propia de Axia CYA | Entero | ≥ 1; 10 por omisión | Leyenda «Recomendada» (§1.2) |
| F2_FIRMANTE_RH | Evento (F-2) | Usuario de RH | Obligatorio con F2_EMITIDA = No | Firma de la constancia de solicitud oportuna |
| Identificador de origen de cada punto del orden del día del F-1 | Evento (F-1) | Numeral de la Base 3 (4, 11, 12, 13) · DNC · Plan · Visita · Conservación | Lo asigna el sistema | Expediente único, incisos 7 b) a e); F-5, apartado 7 |
| Visita de inspección (fecha, materia, autoridad, número de orden, acta, fecha límite) | Evento | Fecha y texto; acta solo para RH | Fecha límite calculada | §7.1 |
| PLAN_FOLIO_N, PLAN_ALCANCE_N, INICIO_PLAN_N, FIN_PLAN_N, ETAPA_ACTUAL_N, TOTAL_ETAPAS_N | Calculadas por planes y programas | Una fila por programa | — | F-5, apartado 3 |
| CAPACITACION_EVIDENCIA (salida) | Evento (F-2) | Referencia | = EXPEDIENTE_CAPACITACION | Módulo 4 de Axia RH |

---

## 11. Historial

- **v1.0 (06/12/2026).** Primera versión, con reglas ⚑ por confirmar. El Cerebro le agregó las Notas de Cerebro 1 a 17 el mismo día.
- **v1.1 (07/12/2026).** Integra en el cuerpo las Notas de Cerebro 1 a 17 (firma en Axia Plataforma, calendario global, PERIODO_FIN, accesos, regla de orden con la terminación, apartados del F-2, reglas operativas aprobadas, DOC_FOLIO, puntos del orden del día de DNC, productividad, planes y visita de inspección, CMPCA_PLANTILLA_RECOMENDADA, línea completa, C1-A y gestión de cursos), y los efectos 1 y 2 del corte del expediente único (acceso a la variante Comisión hasta la fecha límite; identificador de origen de los puntos del F-1). Agrega el apartado 5 y el bloque de firmas del F-2 sin opinión, F2_FIRMANTE_RH, la fila por programa del F-5 y la Base 15 sin condición, aprobados por el usuario el 07/12/2026. Quita las marcas ⚑.
- **v1.2 (25/12/2026; en revisión del usuario).** Apéndices 1 y 2 de las Bases (§4.2, casos 29 a 31). Corrige §4.2: el numeral 13 de la Base 3 se imprime siempre, como dice el modelo v1.1.
