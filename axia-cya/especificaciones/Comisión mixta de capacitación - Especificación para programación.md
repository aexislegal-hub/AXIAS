# AXIA CYA — Comisión Mixta de Capacitación, Adiestramiento y Productividad — Especificación para programación

Versión 1.0 · 06/12/2026 · Fuente: «Modelo - Comisión mixta de capacitación» (cerrado y aprobado por el usuario el 06/12/2026) y su corte de la misma fecha. Si este documento y el modelo difieren en el texto que se imprime, manda el modelo; si difieren en una regla del sistema, manda esta especificación y la diferencia se reporta al Cerebro.

Marcas: ⚑ regla de sistema que esta especificación propone para completar el flujo y que no decidió el usuario; queda por confirmar en la revisión del programador o del Cerebro. «Ver §» remite a otra sección de este documento.

> **Nota de Cerebro (06/12/2026).** El Cerebro de Axia CYA la aplicó al integrar el corte del 06/12/2026. Donde esta nota y el texto difieran, manda la nota.
> 1. **§9.1 Prefijo.** El registro de Axia CYA ya usa CMPCA_ para la configuración propia y el sufijo _CMPCA para las personas integrantes. Desde el 05/12/2026 el diccionario único lo mantiene el Cerebro de Axia Plataforma; el alta de estas variables se le pidió en `axia-cya/encargos-para-axia-plataforma.md`.
> 2. **§0.6 Firma.** La especificación de firma electrónica pasó a Axia Plataforma el 02/12/2026 (`axia-plataforma/especificaciones/firma-electronica.md`). La inclusión de los tipos de documento de este módulo y el tratamiento de la firma digitalizada del F-3 se pidieron a Axia Plataforma.
> 3. **§0.7 Días hábiles.** El calendario global de días inhábiles ya existe (diccionario único, sección 5). La ⚑ queda resuelta; no hace falta encargo.
> 4. **§4.4, §6.2 y §9.3 FECHA_VENCIMIENTO_PERIODO.** Axia RH ya usa PERIODO_FIN para el último día del periodo (contrato y módulo 4, comunicado 7.4). Este módulo lee PERIODO_FIN; FECHA_VENCIMIENTO_PERIODO queda como alias en el modelo y en esta especificación. La equivalencia se pidió a Axia Plataforma.
> 5. **§7 Accesos.** «Usuarios y perfiles» de Axia Plataforma ya prevé la función «Integrante de comisión mixta» (firmar las actas y consultar el expediente de su comisión). Se pidió a Axia Plataforma que esa función no abra los F-2 a todos los integrantes, sino solo a la coordinación y la secretaría vigentes, además de RH.
> 6. **§4.4 Regla de orden con la terminación** (aprobada por el usuario el 06/12/2026; sustituye el texto de §4.4 y el caso de prueba 17). El F-2 y la terminación pueden tener la misma fecha. Lo que se exige es que el F-2 firmado se cargue antes que la terminación firmada (orden por fecha y hora de carga). Si F2_FECHA es posterior a la fecha de firma de la terminación, o la terminación se carga primero, el sistema avisa sin bloquear y no se genera el comunicado de respaldo del módulo 4. La validación la ejecuta el módulo 4 de Axia RH (encargo del 06/12/2026). Caso 17 corregido: «Terminación firmada con fecha anterior a F2_FECHA, o cargada antes que el F-2 → aviso no bloqueante; sin comunicado de respaldo. Misma fecha y F-2 cargado primero → sin aviso».
> 7. **§4.4 Apartados 3 y 4 del F-2** (aprobada por el usuario el 06/12/2026). Con F2_EMITIDA = No no se imprimen; la ⚑ queda como regla.
> 8. **Reglas ⚑ operativas** (aprobadas por el usuario el 06/12/2026, como están): repetición de alertas y sus plazos, destinatarios, CMPCA_CENTROS_ALCANCE, CMPCA_OFICIO_ACUSE_FECHA, una comisión por empresa, DOC-2 de renovación, F-1 extraordinario para no conservar la comisión, sesión sin quórum imprimible, Anexo B como hoja simple, avisos no bloqueantes, imagen de firma PNG de 1 MB, registro de objeciones, conservación sin borrado automático y «Expediente para inspección». **Salvo los folios (§0.9):** se usa el folio de documento de Axia Plataforma (DOC_FOLIO) con el tipo CMPCA y el subtipo OFI, ACT, F1 a F5, no un sistema propio (encargo a Axia Plataforma).
> 9. **§7 Acceso a los F-2** (aprobada por el usuario el 06/12/2026): los F-2 solo los ven RH, la coordinación y la secretaría vigentes; los demás integrantes ven el resto del expediente de la comisión en solo lectura. La ⚑ queda como regla (encargo a Axia Plataforma para la función «Integrante de comisión mixta»).
> 10. **§4.3 F-1 y la DNC** (06/12/2026, de la conversación «DNC», decisión D4, provisional). Cuando RH entrega a la comisión el resumen de la DNC por puesto, el sistema propone el punto del orden del día «Revisión del diagnóstico de necesidades de capacitación» en la siguiente sesión, o en una extraordinaria si no hay sesión dentro de 10 días hábiles. El F-1 en que la comisión hace sus observaciones queda ligado al folio de la DNC-4, y la DNC-4 al F-1. Sin sesión en el plazo, la constancia de entrega oportuna vive en la DNC-4, no en el F-1. No cambia el texto del modelo de la comisión.
> 11. **§4.3 Puntos de productividad en cada sesión ordinaria** (aprobada por el usuario el 06/12/2026, a partir de un acta real de inspección; ver `axia-cya/referencias/`). El sistema precarga en el orden del día de toda sesión ordinaria, después del seguimiento de acuerdos, los puntos: «Propuestas de cambios en maquinaria, equipo, organización del trabajo y relaciones laborales para incrementar la productividad» (Base 3, numeral 4); «Medidas acordadas por los comités de productividad» (numeral 11); y «Vigilancia de los acuerdos de productividad» (numeral 12). Con CMPCA_MOD_PRODUCTIVIDAD = Sí, también «Objeciones al reparto de beneficios de productividad» (numeral 13). El usuario puede capturar «Sin asuntos en el periodo», pero no quitarlos. Motivo: el inspector revisa que existan sesiones sobre cada una de esas funciones; un F-1 que las trata, aunque sea sin acuerdos, es la evidencia. No cambia el texto del modelo de la comisión.
> 12. **Visitas de inspección** (aprobada por el usuario el 06/12/2026). RH registra la visita (fecha, materia, autoridad, número de orden y archivo del acta, que solo ve RH). Al registrarla, el sistema avisa a la coordinación y la secretaría vigentes y les da acceso de solo lectura al expediente único para inspección de la línea. En la siguiente sesión ordinaria, o en una extraordinaria si RH lo pide, precarga el punto «Visita de inspección del {fecha}» para que conste en el F-1 quién intervino y qué se pidió. No cambia el texto del modelo.
> 13. **Planes y programas** (06/12/2026, decisiones del usuario en esa conversación). (a) **Comisión recomendada:** nueva configuración propia CMPCA_PLANTILLA_RECOMENDADA (entero; 10 por omisión; ≥ 1). Si la Comisión no es obligatoria y PLANTILLA_NUM > CMPCA_PLANTILLA_RECOMENDADA, la leyenda de §1.2 muestra «Recomendada para su empresa» en lugar de «No obligatoria» y la pantalla ofrece integrarla de forma voluntaria; sin bloqueo ni alerta. Una Comisión voluntaria sigue la Base 19 al renovarse. (b) **Orden del día:** el sistema propone los puntos «Aprobación del plan y programas», «Modificaciones operativas al plan» y «Programas de capacitación inicial aprobados» cuando planes y programas los entrega. (c) **PPC_ACUERDO:** al ligar el F-1 de la aprobación del plan, RH indica si el acta registra el acuerdo (Sí) o si el asunto quedó sin acuerdo en el apartado V (No); con No, el F-1 debe tener las posiciones de ambas representaciones. No cambia el texto del modelo.
> 14. **Planes y programas, plan aprobado con constancia** (06/12/2026, decisión del usuario). (a) Si la Comisión no sesiona sobre el plan dentro del plazo, la Empresa lo aprueba con constancia de solicitud oportuna (especificación de planes y programas, §5.1, punto 5). Después, el sistema propone en la siguiente sesión ordinaria el punto «Revisión del plan aprobado con constancia»; las observaciones se atienden por PPC-4. (b) Un F-1 de sesión sin quórum (§4.3, validación 1) puede ligarse al plan como PPC_F1_FOLIO, como prueba de que se convocó. No cambia el texto del modelo.
> 15. **La línea sale completa** (decisión del usuario del 06/12/2026). En §4.7 se elimina «Si los módulos de planes, cursos o SIRCE aún no existen, los campos de los apartados 3 a 5 se capturan a mano»: los apartados 3 a 5 del F-5 se precargan siempre de esos módulos.
> 16. **Contradicción 6 resuelta** (06/12/2026, decisión del usuario C1-A en «Constancias y SIRCE»). Con PLANTILLA_NUM a la fecha de término del curso mayor que 50, autentifica la Comisión; con 50 o menos, la Empresa por su representante legal, aunque la Comisión exista (por ejemplo, por MOD_PRUEBA), conforme al art. 24, fr. II, del Acuerdo STPS. La Base 15 del modelo queda como está; su nota de sistema sobre la contradicción 6 queda sin efecto. §9, punto 2, queda resuelto: la condición se programa en el módulo de constancias (su especificación, §4.1, paso 2), con el umbral en tabla con vigencia.
> 17. **Gestión de cursos** (06/12/2026, integración de su corte). (a) **§4.4 EXPEDIENTE_CAPACITACION** es el GC-5 (expediente de la capacitación impartida) que genera gestión de cursos, no «Constancias y SIRCE»; el F-2 lo selecciona con su folio y Axia RH lo recibe como CAPACITACION_EVIDENCIA. (b) **§4.7 F-5, apartado 4:** CURSO_N, AGENTE_N, HORAS_N y APROBADAS_N vienen de gestión de cursos; ENTREGA_OPORTUNA_N, de constancias y SIRCE. (c) Gestión de cursos entrega además los totales de la evaluación de satisfacción (GC-6) por curso y agente, sin nombres, para el apartado 4 o el 8 si la empresa la usa.

---

## 0. Reglas generales

1. **Alcance.** Este módulo genera, guarda y controla los documentos de la Comisión: oficio al sindicato (DOC-1), acta de integración e instalación con sus Bases de Funcionamiento (DOC-2) y los formatos F-1 a F-5. No genera el DC-1, la DC-3, el plan y programas ni la exportación al SIRCE: esos se especifican en «Constancias y SIRCE» y en los módulos de DNC y planes, y este módulo solo lee sus folios.
2. **Disponibilidad comercial.** El módulo solo existe para empresas que contratan Axia CYA (decisión del 06/12/2026). Sin Axia CYA no se genera ningún documento de este módulo (ver §6.3).
3. **Datos compartidos.** Toda variable de empresa, organigrama o alta se lee de Axia RH con su nombre canónico del diccionario único (`base-comun/diccionario-variables.md`). Este módulo no la vuelve a capturar ni la edita.
4. **Plantillas.** Variables `{{VARIABLE}}`; condiciones `[SI condición] … [FIN SI]`. Las marcas y todo párrafo marcado «Nota de uso» o «Nota de sistema» nunca se imprimen. Una condición falsa elimina su texto y el espacio que deja (sin líneas vacías dobles).
5. **Formato de salida.** Arial 12 en el cuerpo; títulos en negrita del mismo tamaño o uno mayor; papel carta. PDF con la impresión del navegador, sin encabezado ni pie del navegador (regla transversal del 22/11/2026). Los documentos no llevan marca AEXIS ni AXIA.
6. **Firma.** La firma electrónica se rige por la especificación transversal de firma electrónica (v1.5, proyecto de Axia RH). En este módulo todos los documentos admiten firma autógrafa sobre el PDF impreso; la firma electrónica solo se ofrece si la empresa la tiene configurada. ⚑ La tabla FIRMA_EMPRESA_DOC de esa especificación debe incluir los tipos de documento de este módulo (§4).
7. **Días hábiles.** Todo plazo en días hábiles se calcula con el calendario de días inhábiles que usa Axia RH. ⚑ Si no existe una tabla global de días inhábiles, se pide por encargo a Axia RH.
8. **Bitácora.** Cada creación, edición, generación de PDF, carga de documento firmado, cambio de estado y descarte queda en bitácora con usuario, fecha y hora.
9. **Folios.** Cada documento lleva folio único por empresa: `CMPCA-{TIPO}-{AAAA}-{consecutivo}` (TIPO = OFI, ACT, F1, F2, F3, F4, F5). ⚑ Formato propuesto; ajustable a la convención de folios del resto del sistema.

---

## 1. Activación de la Comisión

### 1.1 Condición de obligatoriedad

`CMPCA_OBLIGATORIA = (PLANTILLA_NUM > 50) O (MOD_PRUEBA = Sí)`

- PLANTILLA_NUM es calculada por el sistema (Axia RH).
- MOD_PRUEBA es pregunta de la empresa en Axia RH, sin valor por omisión. Mientras esté vacía, la condición se evalúa solo con PLANTILLA_NUM y la pantalla de la Comisión muestra un aviso para contestarla en Axia RH.

### 1.2 Leyenda fija en la configuración propia de Axia CYA

> «La Comisión Mixta de Capacitación, Adiestramiento y Productividad es obligatoria cuando la Empresa tiene más de 50 personas trabajadoras o cuando usa periodo de prueba o capacitación inicial.»

Se muestra siempre, con el estado actual debajo: «Obligatoria para su empresa» / «No obligatoria para su empresa» según CMPCA_OBLIGATORIA.

### 1.3 Estados de la Comisión

| Estado | Entra cuando | Sale cuando |
|---|---|---|
| No integrada | Valor inicial | Se registra el DOC-2 firmado |
| En integración | CMPCA_OBLIGATORIA pasa a Verdadero sin Comisión instalada, o la empresa la integra de forma voluntaria | Se registra el DOC-2 firmado |
| Instalada | Se carga el DOC-2 firmado | Vence el periodo del cargo (pasa a En renovación) |
| En renovación | Vence CMPCA_DURACION_CARGO_ANIOS contado desde FECHA_INSTALACION o desde la última renovación | Se registra la nueva integración (DOC-2 de renovación ⚑ o F-4 por cada integrante), o se agota la prórroga |
| Disuelta | Solo si CMPCA_OBLIGATORIA = Falso al renovarse y la Empresa decide no conservarla (Base 19) | Nueva integración |

- La Comisión **nunca** se disuelve automáticamente por bajar de 50 personas (Base 19). Si en la renovación CMPCA_OBLIGATORIA = Falso, el sistema pregunta: «¿La Empresa conserva la Comisión de forma voluntaria?». Con Sí, se renueva; con No, pasa a Disuelta y se guarda la respuesta con fecha y usuario. ⚑ La constancia en acta de la decisión de no conservarla se hace con un F-1 (sesión extraordinaria) que el sistema precarga con ese punto del orden del día.
- Con la Comisión Disuelta y CMPCA_OBLIGATORIA = Verdadero, vuelve a En integración.

### 1.4 Alerta de integración (contradicción 7 del mapa)

- **Disparo:** CMPCA_OBLIGATORIA pasa de Falso a Verdadero (o es Verdadero al contratar Axia CYA) y la Comisión está en No integrada o Disuelta.
- **Plazo:** CMPCA_PLAZO_INTEGRACION_DIAS días hábiles desde la fecha del disparo; se guarda como CMPCA_FECHA_LIMITE_INTEGRACION.
- **Destinatarios:** usuarios de Recursos Humanos de la empresa ⚑ (y consultoría, si la empresa la tiene asignada).
- **Repetición:** al disparo, a la mitad del plazo ⚑, a 5 días hábiles del vencimiento ⚑ y, vencido el plazo, semanal ⚑ hasta que se registre el DOC-2 firmado.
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
| PLANTILLA_NUM | Calculada | §1.1; Base 15 |
| MOD_PRUEBA | Empresa (P6) | §1.1 |
| SINDICATO, SINDICATO_NOMBRE | Empresa (1.8) | DOC-1; antecedentes del DOC-2; Base 7; F-4 |
| DESIGNACION_OBRERA | Empresa (1.8) | Antecedentes del DOC-2; Base 7; F-4. Solo existe con SINDICATO = No |
| NUM_REPRESENTANTES_POR_PARTE | Empresa (1.8) | Número de filas de integrantes; Base 4; validación de paridad |
| REPRESENTANTES_SUPLENTES | Empresa (1.8) | Filas de suplentes; Bases 4, 7 y 12 |
| CENTRO_NOMBRE, CENTRO_REGISTRO_PATRONAL | Catálogo de centros | Carátula (una fila por centro en que rige la Comisión) |
| CENTRO_MUNICIPIO_ESTADO | Derivada del catálogo | Lugar de firma del DOC-1 y del F-2 |
| TRAB_NOMBRE, PUESTO, FECHA_INICIO, PRUEBA_OPCION | Alta | F-2; selección de integrantes |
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
| CMPCA_CENTROS_ALCANCE ⚑ | Selección de centros del catálogo | Todos los centros | Al menos uno | Carátula; validación de integrantes (§4.2) |

CMPCA_CENTROS_ALCANCE es la lista de centros en que rige la Comisión que la carátula imprime («una fila por centro»). El modelo no le dio nombre; ⚑ se propone este.

Cambiar un parámetro con la Comisión Instalada no modifica documentos ya firmados. El sistema avisa: «El cambio aplicará a los documentos que se generen a partir de hoy. Las Bases firmadas solo cambian por acuerdo de ambas representaciones (Base 20); genere un F-1 con el acuerdo de reforma.» ⚑

---

## 3. Entidades

| Entidad | Campos principales | Relación |
|---|---|---|
| Comisión | Estado, FECHA_INSTALACION, fecha de vencimiento del cargo, folio del DOC-2 vigente, CMPCA_FECHA_LIMITE_INTEGRACION | Una por empresa ⚑ (las subcomisiones son atributo, no comisiones distintas) |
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
- **Firma:** REP_NOMBRE (autógrafa o electrónica). Acuse del sindicato: se carga escaneado con fecha de recepción (CMPCA_OFICIO_ACUSE_FECHA ⚑).
- **Efectos:** con el acuse cargado, el sistema calcula la fecha límite de designación = CMPCA_OFICIO_ACUSE_FECHA + CMPCA_PLAZO_DESIGNACION_DIAS días hábiles y alerta a RH al vencer sin designación registrada ⚑.

### 4.2 DOC-2 · Acta de integración e instalación con Bases de Funcionamiento (Anexo Único)

- **Disparador:** Comisión en No integrada, En integración, En renovación o Disuelta. Botón «Integrar Comisión».
- **Paso 1 · Designación de la representación de las personas trabajadoras.** La pantalla depende de SINDICATO y DESIGNACION_OBRERA:

| Caso | Se pide | Antecedente que se imprime |
|---|---|---|
| SINDICATO = No y DESIGNACION_OBRERA = Designación | FECHA_DESIGNACION_OBRERA (fecha, no futura); FORMA_DESIGNACION_OBRERA (texto libre, obligatorio; ej. «reunión de las personas trabajadoras del turno matutino»); CONFORMIDAD_FIRMAS (Sí/No, **No por omisión**); con Sí, NUM_FIRMAS_CONFORMIDAD (entero ≥ 1) y carga del Anexo A firmado | I y, con CONFORMIDAD_FIRMAS = Sí, II |
| SINDICATO = No y DESIGNACION_OBRERA = Elección | FECHA_JORNADA_ELECCION y selección del acta D-02 ya generada en el kit de PTU (Axia RH); el sistema copia de D-02 los electos de la boleta de esta Comisión | I (elección) |
| SINDICATO = Sí | FECHA_DESIGNACION_SINDICAL y carga del escrito del sindicato (Anexo A) | I (sindicato) |

- **Paso 2 · Nombramiento de la representación de la Empresa.** FECHA_NOMBRAMIENTO_EMPRESA (fecha) y REP_NOMBRE que nombra. Anexo B: nombramiento escrito ⚑ que el sistema genera como hoja simple con los nombres elegidos, o que la empresa carga.
- **Paso 3 · Integrantes.** Tabla con exactamente NUM_REPRESENTANTES_POR_PARTE propietarios por parte y, con REPRESENTANTES_SUPLENTES = Sí, el mismo número de suplentes por parte, cada suplente ligado a un propietario de su misma representación.

  Variables: INTEGRANTE_EMPRESA_CMPCA_n, INTEGRANTE_TRAB_CMPCA_n, SUPLENTE_EMPRESA_CMPCA_n, SUPLENTE_TRAB_CMPCA_n y sus PUESTO_ (el puesto se toma del alta; no se captura).

  Validaciones bloqueantes:
  1. Cada integrante es una persona con relación de trabajo vigente en el alta.
  2. Representación de las personas trabajadoras (propietarios y suplentes): CLASIFICACION ≠ Confianza y CT_DOMICILIO dentro de CMPCA_CENTROS_ALCANCE. Mensaje: «Esta persona no puede representar a las personas trabajadoras: ocupa un puesto de confianza o no trabaja en un centro donde rige la Comisión».
  3. Una persona no puede estar en las dos representaciones de esta Comisión.
  4. Igual número de propietarios por parte; ninguna fila vacía.

  Permitido: que una persona sea integrante de otras comisiones (Base 4).

- **Paso 4 · Cargos.** Automático: Coordinación = INTEGRANTE_EMPRESA_CMPCA_1; Secretaría = INTEGRANTE_TRAB_CMPCA_1; los demás propietarios, Vocal. El usuario puede elegir cuál propietario de la Empresa coordina y cuál de las personas trabajadoras ocupa la secretaría, pero no puede asignar la coordinación a la representación obrera ni la secretaría a la de la Empresa.
- **Paso 5 · Datos del acta.** LUGAR_INSTALACION, FECHA_INSTALACION (no anterior a la designación ni al nombramiento), HORA_INSTALACION, HORA_CIERRE_INSTALACION (posterior a la de inicio), FECHA_PRIMERA_SESION (posterior a FECHA_INSTALACION), PLAN_VIGENTE (Sí/No), con No FECHA_LIMITE_PLAN, con Sí VIGENCIA_PLAN ⚑ (si existe el módulo de planes, se lee de ahí y no se captura).
- **Numeración de antecedentes.** NUM_ANTECEDENTE = número romano siguiente al último antecedente impreso (II si solo se imprimió I; III si se imprimió II).
- **Bases (Anexo Único).** Se imprimen completas con estas condiciones: Base 3 numeral 13 `[SI CMPCA_MOD_PRODUCTIVIDAD = Sí]`; Base 4, 7 y 12 `[SI REPRESENTANTES_SUPLENTES = Sí]`; Base 7 por SINDICATO y DESIGNACION_OBRERA; Base 11 `[SI CMPCA_MODALIDAD_SESIONES = Híbrida]`; Base 15 por PLANTILLA_NUM y CMPCA_FIRMA_DC3 (ver §9, punto 2); Base 17 completa `[SI CMPCA_MOD_PRODUCTIVIDAD = Sí]`. Las Bases 3 (numerales 1 a 12), 1, 2, 5, 6, 8 a 10, 13, 14, 16, 18 a 20 y el transitorio se imprimen siempre.
- **Firma:** todas las personas integrantes, propietarias y suplentes. Sin firma de REP_NOMBRE en el acta (firma el nombramiento, Anexo B).
- **Efectos al cargar el acta firmada:** Comisión pasa a Instalada; se guardan FECHA_INSTALACION y la fecha de vencimiento del cargo (FECHA_INSTALACION + CMPCA_DURACION_CARGO_ANIOS años); se cierra la alerta de §1.4; se genera el aviso «Elabore y firme el DC-1 con fecha de constitución {{FECHA_INSTALACION}}» con enlace al módulo de DC-1 ⚑; se programa la primera sesión en el calendario.

### 4.3 F-1 · Acta de sesión

- **Disparador:** manual («Nueva sesión») o desde el calendario de sesiones (§5).
- **Captura:** TIPO_SESION (Ordinaria · Extraordinaria); NUM_SESION (consecutivo automático, no editable); LUGAR_SESION (con CMPCA_MODALIDAD_SESIONES = Híbrida admite «Videoconferencia en {plataforma}»); FECHA_SESION; HORA_INICIO_SESION; FECHA_CONVOCATORIA_SESION; CONVOCANTE (Coordinación · Secretaría); asistencia por integrante vigente (ASISTE_*: Sí/No); SUPLENTE_EN_FUNCIONES con SUPLENTE y PROPIETARIA_AUSENTE; CONDUCE_SECRETARIA con MOTIVO_SUPLENCIA (Coordinación no convocó oportunamente · Coordinación no asistió); ORDEN_DEL_DIA; acuerdos; asuntos sin acuerdo; PROPUESTAS_RECIBIDAS; FECHA_PROXIMA_SESION; HORA_CIERRE_SESION.
- **Precargas:** la tabla III se llena con los acuerdos de sesiones anteriores en estado Pendiente, En proceso o Vencido; el usuario actualiza su estado y evidencia. En una ordinaria, el primer punto de ORDEN_DEL_DIA es «Seguimiento de acuerdos anteriores» y no se puede quitar.
- **Validaciones:**
  1. Quórum (Base 12): propietarios presentes (o suplentes en funciones) ≥ mitad más uno de los propietarios **y** al menos uno de cada representación. Sin quórum, el sistema no deja registrar acuerdos y ofrece imprimir el acta como «sesión sin quórum» ⚑.
  2. Un suplente solo vota si su propietario está ausente.
  3. Extraordinaria: FECHA_CONVOCATORIA_SESION al menos 3 días hábiles antes de FECHA_SESION, o 1 día hábil si el orden del día solo trata opiniones de la Base 14. Si no se cumple, aviso no bloqueante ⚑.
  4. CONVOCANTE = Secretaría exige CONDUCE_SECRETARIA = Sí y MOTIVO_SUPLENCIA.
  5. Cada acuerdo (tabla IV): VOTOS_EMPRESA y VOTOS_TRABAJADORES (a favor / en contra, sobre los presentes con voto). Se aprueba solo si en **cada** representación los votos a favor superan la mitad de sus presentes con voto (Base 13). Si no, el sistema lo mueve a «Asuntos sin acuerdo» y pide POSICION_EMPRESA, POSICION_TRABAJADORES y TRATAMIENTO_DESACUERDO (Se tratará en la sesión del {fecha} · Se solicitará asistencia técnica de la STPS). Un acuerdo aprobado exige RESPONSABLE_ACUERDO y FECHA_LIMITE_ACUERDO; sin ellos, se guarda como comentario (no como acuerdo).
- **Firma:** las personas asistentes; la secretaría certifica. Si alguien se niega a firmar, se marca en la lista y el acta se carga con las firmas que reúnan el quórum.
- **Efectos:** crea los acuerdos con estado Pendiente; actualiza el estado de los acuerdos anteriores; un acuerdo con fecha límite vencida y sin evidencia pasa a Vencido automáticamente.

### 4.4 F-2 · Opinión sobre el periodo de prueba o de capacitación inicial

- **Disparador:** en Axia RH, el módulo 4 inicia una terminación al vencer el periodo de una persona con PRUEBA_OPCION = Periodo de prueba o Capacitación inicial, y la empresa tiene Axia CYA con la Comisión Instalada o En renovación. El F-2 se genera e imprime **junto con** los documentos de terminación (sin alerta previa ni días de aviso: decisión del 26/10/2026).
- **Derivadas:**
  - ARTICULO_LFT = «39-A» si PRUEBA_OPCION = Periodo de prueba; «39-B» si Capacitación inicial.
  - FECHA_VENCIMIENTO_PERIODO: la entrega el módulo 4 de Axia RH ⚑ (nombre canónico por confirmar en el diccionario; no se captura aquí).
  - FOLIO_OPINION: folio del sistema.
- **Captura (evento):**

| Variable | Tipo | Validación |
|---|---|---|
| F2_SOLICITUD_FECHA | Fecha | Obligatoria; anterior a FECHA_VENCIMIENTO_PERIODO (aviso bloqueante ⚑ si no: «La solicitud debe hacerse antes del vencimiento») |
| FECHA_EVALUACION_FINAL | Fecha | Obligatoria; ≤ F2_SOLICITUD_FECHA |
| EXPEDIENTE_CAPACITACION | Referencia | Obligatoria con PRUEBA_OPCION = Capacitación inicial; selección del expediente de la capacitación impartida (programa, asistencia y evaluación con resultado) que genera «Constancias y SIRCE», o carga de constancias de un capacitador externo |
| RESULTADOS_EVALUACION | Texto | Opcional |
| MANIFESTACIONES | Texto | Opcional |
| F2_EMITIDA | Sí/No | Obligatoria |
| ANALISIS_OPINION | Texto largo | Obligatoria con F2_EMITIDA = Sí |
| F2_SENTIDO | Favorable · Desfavorable · Sin acuerdo | Obligatoria con F2_EMITIDA = Sí; vacía con No |
| OPINION_EMPRESA, OPINION_TRABAJADORES | Texto | Obligatorias con F2_SENTIDO = Sin acuerdo |
| F2_FECHA | Fecha | Obligatoria; ≥ F2_SOLICITUD_FECHA |

- **Condiciones de texto:**
  - Apartado 2, tercera viñeta: `[SI PRUEBA_OPCION = Capacitación inicial]`.
  - Apartado 4: con F2_SENTIDO ≠ Sin acuerdo, la fórmula del 39-A (periodo de prueba) o del 39-B (capacitación inicial), con «sí» (Favorable) o «no» (Desfavorable); con Sin acuerdo, la opinión de cada representación.
  - Con F2_EMITIDA = No: se imprimen los datos y la **Constancia de solicitud oportuna**; los apartados 3 y 4 se omiten ⚑ (el modelo no los condiciona; se propone omitirlos porque no hubo opinión).
- **Firma:** con F2_EMITIDA = Sí, un integrante de cada representación (por omisión, coordinación y secretaría) y certifica la secretaría. Con F2_EMITIDA = No, el área de Recursos Humanos y la coordinación.
- **Regla de orden con la terminación:** el sistema no deja marcar como firmado el documento de terminación del módulo 4 con fecha anterior a F2_FECHA. Si la fecha de firma de la terminación es igual o anterior a F2_FECHA, muestra: «El F-2 debe quedar fechado y firmado antes que la terminación».
- **No bloquea la baja:** si RH elige «Continuar sin requisitos» en el módulo 4, la baja procede con convenio y no se genera el comunicado de respaldo (regla de Axia RH del 10/11/2026). Este módulo solo deja el F-2 sin generar y lo registra en la bitácora.
- **No se entrega a la persona trabajadora:** el F-2 se archiva en el expediente de la persona y en el de la Comisión. El sistema no lo incluye en los documentos que se entregan o envían a la persona.
- **Salida hacia Axia RH:** al guardar el F-2 firmado, se publican F2_EMITIDA, F2_FECHA, F2_SENTIDO y F2_SOLICITUD_FECHA (§6.1).

### 4.5 F-3 · Acuerdo de firma digitalizada de constancias

- **Disparador:** CMPCA_FIRMA_DC3 cambia a Digitalizada, o se sustituye un firmante autorizado.
- **Captura:** sesión en que se acuerda (liga a un F-1 existente: NUM_SESION, FECHA_SESION); FIRMANTE_EMPRESA y FIRMANTE_TRAB (integrantes propietarios vigentes); carga de la imagen de firma de cada uno (ARCHIVO_FIRMA_EMPRESA, ARCHIVO_FIRMA_TRAB: PNG con fondo transparente ⚑, tamaño máximo 1 MB ⚑); UBICACION_RESGUARDO; RESPONSABLE_RESGUARDO, PERSONAS_CON_ACCESO y RESPONSABLE_SIRCE (usuarios del sistema).
- **Validaciones:** el acuerdo exige la firma autógrafa de **todos** los propietarios vigentes (unanimidad). Hasta cargar el acuerdo firmado, la firma digitalizada no se activa.
- **Control de uso:**
  - Las imágenes se guardan cifradas y solo las ven PERSONAS_CON_ACCESO.
  - Solo se aplican a DC-3 de cursos del plan vigente y de personas marcadas como aprobadas en la lista de resultados firmada por el instructor o agente capacitador (regla que ejecuta «Constancias y SIRCE»).
  - Cada emisión crea un registro en la bitácora de firma: fecha, curso, número de constancias y usuario.
  - Cualquier firmante puede consultar la relación de constancias emitidas con su firma.
- **Revocación automática:** al registrar la baja del firmante como integrante (F-4) o al marcar «Retiro de consentimiento» o «Uso indebido», el sistema desactiva su imagen, la elimina del almacenamiento, registra quién y cuándo, y vuelve a firma autógrafa hasta un nuevo F-3.
- **Firma:** autógrafa de todas las personas integrantes propietarias.

### 4.6 F-4 · Acta de sustitución de integrante

- **Disparador:** manual, o automático (⚑ como alerta, no como documento) cuando en Axia RH:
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

  Para los casos 2 a 4, el sistema calcula la fecha límite = fecha de la causa + 20 días hábiles (Base 7) y alerta a RH ⚑.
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
| 3 | Módulo de planes y programas: INICIO_PLAN, FIN_PLAN, ETAPA_ACTUAL, TOTAL_ETAPAS; AJUSTES_PROPUESTOS se captura |
| 4 | Módulo de cursos y constancias: una fila por curso del periodo (CURSO_N, AGENTE_N, HORAS_N, APROBADAS_N, ENTREGA_OPORTUNA_N = Sí si todas las DC-3 se entregaron dentro de 20 días hábiles del término del curso) |
| 5 | Acuses del SIRCE (FECHA_SIRCE, FOLIO_ACUSE_SIRCE); si no hay, SIRCE_PRESENTADO = No con FECHA_LIMITE_SIRCE y RESPONSABLE_SIRCE |
| 6 | F-2 del periodo: emitidos, sin acuerdo y constancias de solicitud oportuna |
| 7 | Captura (MEDIDAS_PRODUCTIVIDAD, ACUERDOS_PRODUCTIVIDAD, PROPUESTAS_ORGANIZACION); objeciones recibidas y resueltas desde el registro de la Base 17 si CMPCA_MOD_PRODUCTIVIDAD = Sí, captura manual si No ⚑ |
| 8 y 9 | Captura |

  Si los módulos de planes, cursos o SIRCE aún no existen, los campos de los apartados 3 a 5 se capturan a mano.
- **Firma:** coordinación y secretaría; certifica la secretaría. Se aprueba en una sesión: se liga a un F-1 (NUM_SESION, FECHA_SESION).

---

## 5. Calendario y alertas

| Alerta | Disparo | Destinatario | Se cierra con |
|---|---|---|---|
| Integración obligatoria | §1.4 | RH | DOC-2 firmado cargado |
| Designación del sindicato vencida | Acuse del DOC-1 + CMPCA_PLAZO_DESIGNACION_DIAS sin designación registrada | RH | Designación cargada |
| Renovación | 30 días naturales antes ⚑ del vencimiento del cargo | RH y coordinación | Nueva integración |
| Prórroga agotándose | Vencido el cargo, a 5 días hábiles ⚑ de cumplir CMPCA_PRORROGA_DIAS | RH y coordinación | Nueva integración |
| Sesión ordinaria | Según CMPCA_SESIONES_PERIODICIDAD, desde la primera sesión; aviso 5 días hábiles antes ⚑ | Coordinación y secretaría | F-1 registrado en el periodo |
| Sesión no celebrada | Termina el periodo de la sesión sin F-1 ordinario | Coordinación, secretaría y RH | F-1 registrado |
| Acuerdo vencido | FECHA_LIMITE_ACUERDO sin evidencia | Responsable del acuerdo y coordinación | Estado Cumplido |
| Vacante sin cubrir | Causa de sustitución + 20 días hábiles | RH | F-4 cargado |
| Integrante con causa de sustitución | §4.6 disparadores automáticos | RH y coordinación | F-4 cargado o descartado con motivo |
| Informe anual | Aniversario de FECHA_INSTALACION | Coordinación y secretaría | F-5 firmado cargado |
| Objeción de productividad | Solo con CMPCA_MOD_PRODUCTIVIDAD = Sí: registro de objeción + CMPCA_DIAS_RESOLUCION | Coordinación y secretaría | Resolución registrada |

Todas las alertas se ven en la pantalla de la Comisión y en el tablero de alertas general del sistema.

Con CMPCA_MOD_PRODUCTIVIDAD = Sí, el módulo incluye un registro simple de objeciones ⚑: persona, fecha de pago o comunicación del beneficio, fecha de la objeción (validación: ≤ fecha de pago + CMPCA_DIAS_OBJECION días hábiles, aviso no bloqueante), resolución, fecha de resolución y notificación.

---

## 6. Interfaz con Axia RH

### 6.1 Lo que Axia RH lee de este módulo (no cambiar sin avisar al Cerebro de Axia RH)

| Variable | Tipo | Valores |
|---|---|---|
| F2_EMITIDA | Sí/No | — |
| F2_FECHA | Fecha | Fecha de la opinión o de la constancia de solicitud oportuna |
| F2_SENTIDO | Texto | Favorable · Desfavorable · Sin acuerdo; vacío con F2_EMITIDA = No |
| F2_SOLICITUD_FECHA | Fecha | — |
| CAPACITACION_EVIDENCIA | Referencia | El EXPEDIENTE_CAPACITACION del F-2 (capacitación inicial) |

**Aviso a Axia RH:** F2_SENTIDO tiene tres valores. El comunicado de respaldo del módulo 4 debe prever «Sin acuerdo» (corte, contradicción 4).

### 6.2 Lo que este módulo lee de Axia RH

Las variables de §2.1 y, del módulo 4, el evento «terminación al vencer el periodo» con FECHA_VENCIMIENTO_PERIODO ⚑ y la fecha de firma de la terminación (para la validación de §4.4).

### 6.3 Cliente sin Axia CYA

Si la empresa no contrata Axia CYA:

- No existen la pantalla ni los documentos de la Comisión.
- Si MOD_PRUEBA = Sí, Axia RH muestra en la configuración y en el módulo 4: «La Comisión Mixta de Capacitación, Adiestramiento y Productividad es obligatoria cuando la Empresa usa periodo de prueba o capacitación inicial. Se integra y opera con Axia CYA.» (Decisión comercial del 06/12/2026; encargo a Axia RH en `axia-cya/encargos-para-axia-rh.md`.)
- La terminación al vencer el periodo sigue el flujo «Continuar sin requisitos» de Axia RH.

### 6.4 Elección con D-01 y D-02

Con DESIGNACION_OBRERA = Elección, la jornada de elección se genera en el kit de PTU de Axia RH, con boleta separada para esta Comisión. Este módulo solo lee del D-02: fecha de la jornada, electos de la boleta de esta Comisión (propietarios y suplentes) y el PDF firmado, que guarda como Anexo A.

---

## 7. Archivo y conservación

- El expediente de la Comisión guarda, con su folio y su PDF firmado: DOC-1 y su acuse; DOC-2 con Anexo A, Anexo B y Anexo Único; DC-1 (enlace al módulo que lo genera); todos los F-1 a F-5; las copias de DC-3 y los acuses del SIRCE (enlaces a «Constancias y SIRCE»).
- **Plazo:** durante la vigencia del plan de capacitación y CMPCA_ANIOS_CONSERVACION años posteriores; como mínimo, las actividades de los últimos 12 meses y las constancias del último año. El sistema no borra automáticamente ⚑: al cumplirse el plazo, marca el documento como «Conservación cumplida» y RH decide.
- **Acceso:** RH, integrantes vigentes de la Comisión (solo lectura de los documentos de la Comisión) ⚑ y consultoría. Los F-2 contienen datos personales y evaluaciones: solo RH, la coordinación y la secretaría vigentes ⚑. Los datos se tratan conforme al aviso de privacidad para personas trabajadoras.
- **Inspección:** botón «Expediente para inspección» que genera un índice en PDF con el F-5 más reciente al frente y la lista de folios de los documentos anteriores ⚑.

---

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
| 17 | Se intenta registrar la terminación firmada con fecha anterior a F2_FECHA | Bloqueo con el mensaje de §4.4 |
| 18 | RH elige «Continuar sin requisitos» | La baja procede en Axia RH; no se genera F-2; queda en bitácora |
| 19 | Firma digitalizada activa; el firmante obrero termina su relación | Alerta de sustitución; al cargar el F-4 se revoca y elimina su imagen; DC-3 vuelve a firma autógrafa |
| 20 | CMPCA_MOD_PRODUCTIVIDAD = No | Base 3 imprime los numerales 11 a 13 (el 13 sin la remisión a la Base 17); no se imprime la Base 17; F-5 imprime el apartado 7 completo |
| 21 | Empresa sin Axia CYA con MOD_PRUEBA = Sí | Leyenda de §6.3 en Axia RH; ningún documento de este módulo |
| 22 | Ningún documento generado | Sin marcas visibles, sin «Nota de uso», sin AEXIS ni AXIA; Arial 12, carta |

---

## 9. Pendientes que afectan la programación

1. **Prefijo de variables.** El registro de Axia CYA aprobó CMCAP_ el 02/12/2026; el usuario decidió CMPCA_ el 06/12/2026. Esta especificación usa CMPCA_. El Cerebro debe ajustar el registro y el diccionario antes de crear los campos.
2. **Base 15 y la contradicción 6 del mapa.** Hoy la autentificación de la DC-3 depende de PLANTILLA_NUM (> 50 la Comisión; ≤ 50 la Empresa). Si la Comisión existe por MOD_PRUEBA con 50 personas o menos, la regla está por resolverse en «Constancias y SIRCE» (el art. 153-T LFT atribuye la autentificación a la Comisión sin umbral). Programar la condición como parámetro, no fija en el código, para cambiarla sin reescribir la plantilla.
3. **FECHA_VENCIMIENTO_PERIODO.** Confirmar con Axia RH su nombre canónico y que el módulo 4 la entrega en el evento.
4. **Tabla de conservación.** CMPCA_ANIOS_CONSERVACION (5) puede ajustarse cuando Axia RH publique la tabla transversal.
5. **Reglas ⚑.** Las marcadas en este documento (folios, repetición de alertas, nombre CMPCA_CENTROS_ALCANCE, omisión de los apartados 3 y 4 del F-2 sin opinión, accesos, formato de imagen de firma, registro de objeciones, expediente para inspección) requieren confirmación del Cerebro o del programador. Ninguna cambia el texto que se imprime, salvo la omisión de los apartados 3 y 4 del F-2 con F2_EMITIDA = No.

---

## 10. Impacto en el sistema

Variables nuevas que define esta especificación (las del modelo están en su apartado «Impacto en el sistema» y no se repiten):

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| CMPCA_OBLIGATORIA | Calculada | Verdadero/Falso | (PLANTILLA_NUM > 50) O (MOD_PRUEBA = Sí) | Leyenda; alerta de integración |
| CMPCA_FECHA_LIMITE_INTEGRACION | Calculada | Fecha | Fecha del disparo + CMPCA_PLAZO_INTEGRACION_DIAS hábiles | Alerta de integración |
| CMPCA_CENTROS_ALCANCE ⚑ | Configuración propia de Axia CYA | Selección de centros | Al menos uno; por omisión todos | Carátula; validación de integrantes |
| CMPCA_OFICIO_ACUSE_FECHA ⚑ | Evento (DOC-1) | Fecha | ≥ FECHA_OFICIO | Plazo de designación del sindicato |
| ARTICULO_LFT | Derivada (F-2) | 39-A · 39-B | De PRUEBA_OPCION | Título, apartados 4 y 5 del F-2 |
| FOLIO_OPINION y folios de documentos | Sistema | Texto | Únicos por empresa | Todos los documentos |
| CAPACITACION_EVIDENCIA (salida) | Evento (F-2) | Referencia | = EXPEDIENTE_CAPACITACION | Módulo 4 de Axia RH |
