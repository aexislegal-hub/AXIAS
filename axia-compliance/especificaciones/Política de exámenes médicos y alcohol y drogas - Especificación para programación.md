# AXIA COMPLIANCE — POLÍTICA DE EXÁMENES MÉDICOS Y DE PREVENCIÓN DEL CONSUMO DE ALCOHOL Y DROGAS

**Especificación para programación v1.5.1** · 27/12/2026 (v1.5, 25/12/2026; v1.4, 23/12/2026; v1.3 y v1.2, 22/12/2026; v1.1, 21/12/2026; v1.0, 16/12/2026) · Hilo 4 de Axia Compliance (exámenes médicos y alcohol y drogas)

**Estado.** El usuario aprobó en revisión final el modelo maestro (corte 3, 15/12/2026; PR 18 y PR 19). Esta especificación sale de ese modelo. El usuario la aprobó el 16/12/2026: S1 a S5 (S1, S2 y S3 con sus ajustes), S6 (prueba diaria de alcohol, encargo RH-14) y los textos de 11.2. La redactó el hilo 4 y se integró en `axia-compliance/especificaciones/` ese mismo día, con autorización del Cerebro.

**Cambios de la v1.5.1 (27/12/2026, Nota de Cerebro; respuesta de Axia Plataforma a PL-65).** V10 y sección 10: el motivo de un examen específico lo ve en la plataforma solo RH autorizado, que se lo entrega al servicio médico fuera de ella, porque el servicio médico no tiene acceso (S1). Ningún texto impreso cambia.

**Cambios de la v1.5 (25/12/2026, Nota de Cerebro; revisión final del usuario, aprobada el 26/12/2026; PR 203).** Van marcados «(v1.5)». COMP-EM v1.2, COMP-ES v1.1 y COMP-EA v1.2. Análisis: `cortes/Corte - Revisión final de exámenes médicos y alcohol y drogas.md`.

| Sección | Cambio |
|---|---|
| 2.6, 4.1, 6.3 (V14), 11.2 y 12.3 | Negativa a firmar la autorización; constancia de negativa (segunda hoja de COMP-ES) para todo examen o prueba; qué se hace ese día |
| 5.1 | La constancia de negativa del registro de políticas cuenta como acuse vigente |
| 2.4, 2.7, 6.3 (V20 a V22) y 10 | Urgencia médica; casilla de introducción o consumo; registros sobre personas de Recursos Humanos, de la Dirección, del Comité o el enlace |
| 5.4 | Salario de quien no es apto sin incapacidad, y de quien se niega sin signos en un puesto crítico |
| 11.3 (nueva) y 12.3 | Condiciones del generador: servicio médico por centro, laboratorio y puestos críticos vacíos, diagrama y documentos de referencia |
| 16 y 17 | Casos 37 a 48; claves de los numerales nuevos |

**Cambios de la v1.4 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario).** Van marcados «(v1.4)». COMP-ES v1.0.1: el registro va solo a Recursos Humanos; el Comité recibe el aviso con tres datos y conoce el registro con el expediente (2.4, paso 5, y 2.7). El texto impreso no cambia.

**Cambios de la v1.2 (22/12/2026, Nota de Cerebro; carátula de las políticas, aprobada por el usuario).** Van marcados «(carátula)». La fecha de vigencia se captura antes de la firma y la publicación ya no la escribe; paso «Revisada» antes de firmar. Reglas y formato: `modelos/Carátula de las políticas.md`. Variables: PL-19.

**Cambios de la v1.1 (21/12/2026, Nota de Cerebro; encargos de Axia RH del 19 y 21/12/2026 y de Axia NOMs del 19/12/2026).** Van marcados «(v1.1)». El usuario aprobó los textos del sistema nuevos en su revisión final el 21/12/2026.

| Sección | Cambio | Origen |
|---|---|---|
| 2.5 ter (nueva), 13.2 y casos 28, 31 y 32 | Prueba diaria de alcohol: **solo en la política, sin función en la plataforma** (S7, decisión del usuario del 21/12/2026) | Axia RH, 21/12/2026 (RH-14, S6); S7 |
| 2.5, 2.5 bis, 15.1 | Confirmación de alcohol con segunda prueba en aire espirado o en sangre, con RIT_ALCOHOL_DEPOSITADO = Sí | Axia RH, 21/12/2026 (RH-10, C7) |
| 2.7 y 12.1 | EXP_FECHA_CONOCIMIENTO no existe: EXP_FECHA_CONOCIMIENTO_JEFATURA | Axia RH, 19/12/2026 |
| 2.5, paso 1; 9.1; 9.2 y 14 | INC-1 es de Axia RH, con sus datos mínimos | Axia RH, 21/12/2026; Axia NOMs, 19/12/2026 |
| 1.3, 2.1, 6.2, 7, 9.2, 11.2 y 12.3 | Precarga de la periodicidad por puesto y del servicio médico desde la NOM-030, advertencia por periodicidad mayor y avance por puesto | Axia NOMs, 19/12/2026 |

**Cambios de la v1.3 (22/12/2026, Nota de Cerebro; aprobada por el usuario el mismo día, PR 151).** Sección 17, nueva: qué puede cambiar cada cliente, conforme a la regla común de cambios del cliente. Los textos de la política no cambian.

**Qué cubre y qué no.**
- **Cubre** lo que es propio de Axia Compliance:
  - la configuración, generación, publicación, firma y revisión periódica de la política COMP-EM;
  - la programación y el seguimiento de los exámenes médicos y la recepción de la constancia de aptitud (COMP-EA);
  - las pruebas de alcohol y drogas: sorteo, sospecha razonable (COMP-ES), accidente, resultado, contraanálisis y negativa;
  - el vínculo con el expediente disciplinario de Axia RH;
  - el tablero de cumplimiento de la categoría «Salud y aptitud»;
  - las integraciones con Axia RH, Axia NOMs, Axia CYA y Axia Plataforma.
- **No cubre:**
  - el expediente clínico, los resultados de laboratorio, los diagnósticos, los medicamentos declarados y la cadena de custodia: los genera y conserva el servicio médico o el laboratorio **fuera de la plataforma** (RIT, art. 61; NOM-004-SSA3-2012). La plataforma no tiene ningún campo ni carga de archivo para ellos;
  - el examen de ingreso de candidatos, que pertenece al reclutamiento de Axia RH (el aviso para candidatos ya lo regula); aquí solo se recibe la constancia que llega con el alta;
  - las acciones de promoción de la salud y prevención de adicciones del programa de la NOM-030 (Axia NOMs, catálogo ACCIONES_AUTORIDAD_SALUD);
  - el contenido del aviso de privacidad y del art. 60.3 del RIT (encargos RH-10 y RH-11, atendidos por Axia RH el 21/12/2026).
- **Precedencia.**
  - Accesos, perfiles, firma, folios, bitácora y conservación: mandan las especificaciones de Axia Plataforma.
  - Procedimiento, estados, plazos, validaciones y textos de esta política: manda esta.
  - Si chocan, el programador no elige: reporta a AEXIS. Los choques conocidos están en la sección 15.

**Fuente normativa** (verificada en el corte; [PV] = por verificar).
- LFT: arts. 42, fr. I y II; 47, fr. XIII; 53, fr. IV; 54; 133, fr. XI y XIV; 134, fr. II, X y XI; 135, fr. IV y V; 505 y 506; 517, fr. I (última reforma DOF 14/05/2026; (v1.5) cotejados en la copia de la Cámara de Diputados).
- (v1.5) LGS, arts. 51 Bis 2 y 103 Bis 3; LFPED, art. 9, fr. XXIX, XXXI y XXXII; LSS, art. 46; NOM-010-SSA-2023, 6.3.2.1.
- RFSST: arts. 49, fr. IV y V, y 50. NOM-030-STPS-2009: 5.4 y 7.1 b). NOM-004-SSA3-2012: 5.4.
- LFPDPPP (DOF 20/03/2025, última reforma 14/11/2025): arts. 2, fr. VI; 5; 8; 9, fr. I, IV y VII; 12; 18 y 19. Su reglamento no se ha publicado [PV].
- RIT de Axia RH: arts. 4, 59 a 63, 77, 78, 80 a 86, transitorio quinto y Anexo C (conductas 21, 25, 33, 34, 49 y 50).

---

## 0. Convenciones

- **Variables.**
  - Se usan los nombres canónicos del diccionario único v1.24.
  - Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`. Las marcas y las notas entre corchetes de los modelos nunca se imprimen.
  - Las variables del corte se pidieron a Axia Plataforma (encargo PL-7 del 15/12/2026); las nuevas de esta especificación están en 12.3. Mientras no se registren, se programan con el nombre propuesto y el motor resuelve el alias.
- **Días.** «Días hábiles» son los de la Empresa (notificaciones v1.2, 7.2). «Días naturales» no descuentan nada. Las fechas límite no se recorren, salvo que se diga lo contrario.
- **Servicio médico.** COMPLIANCE_SERVICIO_MEDICO_NOMBRE del centro. **No tiene acceso a la plataforma** (S1, decisión del usuario del 16/12/2026). Emite y firma COMP-EA en el formato que le entrega la Empresa; RH autorizado lo captura y carga.
- **Laboratorio.** COMPLIANCE_LABORATORIO_NOMBRE. Tampoco tiene acceso: entrega su resultado al servicio médico, que lo traslada a COMP-EA.
- **RH autorizado.** Usuarios de la Empresa con perfil RH incluidos en DATOS_SENSIBLES_ACCESO.
- **Puesto crítico.** Puesto con PUESTO_CRITICO_SEGURIDAD = Sí en el organigrama **a la fecha del hecho**; el sistema guarda la marca vigente en cada prueba.
- **Arial** en todos los documentos generados. Ningún documento que recibe la Empresa lleva marca AEXIS ni Axia.

---

## 1. Arquitectura

### 1.1 Activación

| Condición | Qué se genera |
|---|---|
| LINEA_ESTADO de Axia Compliance = Activa | COMP-EM; COMP-EA (por examen o prueba); COMP-ES (por sospecha); sorteos solo si PUESTOS_CRITICOS_SEGURIDAD ≠ vacío |
| LINEA_ESTADO de Axia Compliance ≠ Activa | Nada de este bloque. COMPLIANCE_POLITICA_ADICCIONES = No; el programa de la NOM-030 no imprime la remisión |

### 1.2 Bloques

1. **Implantación** (por empresa, una vez y en cada versión): configuración, generación, publicación, firma y capacitación (2.1; pantalla 3.1).
2. **Exámenes médicos** (por persona): programación, práctica y constancia (2.2; pantalla 3.2).
3. **Pruebas de alcohol y drogas** (por prueba): sorteo, sospecha razonable, accidente, resultado, contraanálisis, negativa (2.3 a 2.6; pantalla 3.3).
4. **Vínculo disciplinario** (por prueba o sospecha): reporte al Comité y expediente de Axia RH (2.7).
5. **Cumplimiento:** tablero de la categoría y plan anual (sección 8).

### 1.3 Dependencias

| Necesita | De | Si no está |
|---|---|---|
| Firma electrónica con código, por versión | Axia Plataforma | Firma autógrafa con escaneo cargado |
| Registro de políticas y acuses (art. 4) y alerta del transitorio quinto | Axia RH (RH-12) | El tablero calcula el porcentaje de firmas por su cuenta (CMP-EM-02) |
| PUESTO_CRITICO_SEGURIDAD en el organigrama | Axia RH | Sin puestos críticos: no hay sorteos; 7.1 no se imprime |
| Evento de fin de incapacidad o de ausencia por salud | Axia RH (permisos, licencias y suspensiones) | Recursos Humanos crea a mano el examen de retorno |
| Exámenes por puesto exigidos por las NOMs | Axia NOMs, NOM-030 v1.2: MATRIZ_EXAMENES_PUESTO y NOM030_EM_PERIODICIDAD_PUESTO (v1.1) | El servicio médico captura la periodicidad por puesto (COMPLIANCE_EM_PERIODICIDAD) |
| Responsable de medicina del trabajo del centro | Axia NOMs (CENTRO_MEDICINA_MODALIDAD y CENTRO_MEDICINA_SUBTIPO, _PROVEEDOR, _MEDICO y _CONTRATO; equivalencia en 9.2) | Captura de COMPLIANCE_SERVICIO_MEDICO_* |
| (v1.1) RIT depositado con los arts. 60.1 (d) y 60.3 | Axia RH (RIT_ALCOHOL_DEPOSITADO, PUESTOS_PRUEBA_DIARIA_ALCOHOL) | COMP-EM se imprime sin la prueba diaria y el alcohol solo se confirma en laboratorio |
| (v1.1) Aviso de accidente INC-1 (folio, fecha y hora, centro, área y personas señaladas) | Axia RH (permisos y licencias v2.0) | RH autorizado crea la prueba a mano, con la fecha y el lugar del accidente |
| Expediente disciplinario con origen «Prueba de alcohol y drogas» | Axia RH (sección 14) | RH crea el expediente a mano y adjunta COMP-ES y COMP-EA |
| Curso de sospecha razonable | Axia CYA (CYA-3) | Captura de la fecha con evidencia cargada |

---

## 2. Procesos

### 2.1 Implantación (por empresa)

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | Configuración: servicio médico y contacto por centro, laboratorio, periodicidad y proporción del sorteo, días de confirmación y de contraanálisis, egreso, alcohol en eventos, meses de revisión | Consultoría AEXIS con el Administrador de la Empresa | Variables de 12.3 del corte y de esta especificación, con fecha y usuario |
| 2 | Carta compromiso COMP-CC con carácter «Servicio médico», solo si COMPLIANCE_SERVICIO_MEDICO_TIPO ≠ Institución pública (S2) | Administrador de la Empresa; firma el médico responsable | COMP-CC vigente |
| 3 | Periodicidad de exámenes por puesto | RH autorizado o Consultoría AEXIS, con la precarga de Axia NOMs (9.2) y lo que indique el servicio médico; (v1.1) V19 advierte si es más larga que la de la NOM | COMPLIANCE_EM_PERIODICIDAD por puesto |
| 4 | Generación de COMP-EM en Borrador | Sistema | Documento en Borrador |
| 5 | Captura de la fecha de vigencia (COMPLIANCE_EM_FECHA), con el resumen del cambio desde la versión 2; revisión («Revisada») y firma de la Empresa (representante legal) (carátula) | Administrador de la Empresa; firma REP_NOMBRE | COMPLIANCE_POL_REVISO_NOMBRE, _PUESTO y _FECHA; estado Firmada por la Empresa |
| 6 | Publicación en el portal de cada Persona Trabajadora activa e INTRANET_NOMBRE | Sistema | Estado Publicada; COMPLIANCE_POLITICA_ADICCIONES = Sí |
| 7 | Firma de cada Persona Trabajadora | Persona Trabajadora en su portal | COMPLIANCE_EM_ACUSE por persona y versión |
| 8 | Capacitación al ingreso; curso de sospecha razonable para jefaturas y RH (CYA-3) | Axia CYA | Constancia por persona |

- **Altas nuevas:** COMP-EM llega como pendiente de firma al portal con el paquete de contratación.
- **Versión nueva:** cualquier cambio de configuración que cambie el texto impreso genera Borrador de versión nueva (COMPLIANCE_EM_VERSION + 1). El acuse sigue vigente si la versión nueva no cambia los apartados 6, 7, 8, 9 o 10 (5.1).
- **Negativa a firmar el acuse (v1.5; COMP-EM 14.2):** RH la registra en el registro de políticas de Axia RH como «Constancia de negativa», con fecha y dos testigos. Cuenta como acuse vigente desde esa fecha, nunca hacia atrás. No es una falta ni genera propuesta de expediente.
- **Paso a la v1.2 (v1.5):** cambia los apartados 7 a 10, así que pide firma nueva. Mientras la persona no firme o no exista la constancia, le obliga el texto que ya firmó.
- **Primer examen periódico:** al publicar, el sistema calcula la fecha del siguiente periódico de cada persona desde su último examen registrado; si no hay ninguno, lo marca «Sin examen registrado» para que el servicio médico lo programe.

### 2.2 Exámenes médicos

| Tipo | Se crea | Quién lo crea | Estado inicial |
|---|---|---|---|
| Periódico | Automático: fecha del último examen + COMPLIANCE_EM_PERIODICIDAD del puesto | Sistema | Por programar, con aviso a RH autorizado 30 días antes |
| De retorno | Automático al registrarse en Axia RH el fin de una incapacidad o de una ausencia por motivo de salud | Sistema | Por valorar: RH autorizado consulta al servicio médico y registra lo que este decida, «Practicar» o «No requiere examen», sin motivo |
| Específico por cambio de puesto o exposición | Automático al registrarse un cambio de puesto a otro con riesgos distintos (distinta COMPLIANCE_EM_PERIODICIDAD o PUESTO_CRITICO_SEGURIDAD) | Sistema | Por programar |
| Específico por dudas de aptitud | Manual | RH autorizado, con COMPLIANCE_EM_EXAMEN_MOTIVO (obligatorio, V10) | Por programar |
| De egreso | Al registrarse una baja, si COMPLIANCE_EM_EGRESO = Sí | Sistema ofrece en el portal (TXT-EM-EGRESO) | Ofrecido; pasa a Por programar solo si la persona acepta |
| De ingreso | Al convertirse el candidato en alta, si trae constancia | Axia RH | Constancia recibida |

Pasos del examen:
0. (v1.5) El servicio médico recaba la autorización firmada antes del examen (COMP-EM 3.5) y la conserva; la plataforma no la guarda. En COMP-EA marca la casilla que lo confirma. Si la persona no firma, 2.6.
1. RH autorizado programa fecha y hora dentro de la jornada, de acuerdo con el servicio médico; la persona y su jefatura reciben TXT-EM-CITA (sin tipo ni motivo para la jefatura).
2. RH autorizado registra «Practicado» o «No se presentó», según lo que informe el servicio médico. Si no se presentó, RH registra si hubo causa justificada (incapacidad, permiso); con causa, se reprograma; sin causa, puede registrar negativa (2.6).
3. El sistema genera el formato COMP-EA en blanco, con los datos de la persona y del examen, para que RH lo entregue al servicio médico. El servicio médico lo llena y firma. RH autorizado captura las categorías (aptitud, restricciones funcionales, fecha de revaloración) y carga el escaneo firmado (V6 y V9). El sistema la deja visible según la sección 10.
4. (v1.5) Mientras no haya tareas compatibles y no exista incapacidad ni enfermedad contagiosa, el salario se sigue pagando (5.4). Si la constancia es «No apto temporal», se crea un examen de revaloración en la fecha indicada. Si es «No apto para el puesto», aviso a RH autorizado y a Consultoría AEXIS con TXT-EM-NOAPTO (COMP-EM 5.2 d): el sistema **no** propone terminación ni sanción.

### 2.3 Sorteo de pruebas aleatorias (solo con PUESTOS_CRITICOS_SEGURIDAD ≠ vacío)

1. Al iniciar cada periodo de COMPLIANCE_AD_ALEATORIAS_PERIODICIDAD, el sistema fija al azar un día hábil del periodo para las pruebas y lo **avisa a RH autorizado con COMPLIANCE_AD_DIAS_AVISO_SORTEO días hábiles de anticipación**, para que coordine con el servicio médico y el laboratorio (S3, decisión del usuario del 16/12/2026). El día no se muestra a las personas trabajadoras ni a las jefaturas.
2. Ese día, a la hora de inicio de la jornada del centro, el sistema:
   - toma el universo: Personas Trabajadoras activas cuyo puesto tiene PUESTO_CRITICO_SEGURIDAD = Sí y que ese día tienen jornada (sin vacaciones, incapacidad ni permiso registrados);
   - calcula el tamaño: redondeo hacia arriba de (universo × COMPLIANCE_AD_ALEATORIAS_PORCENTAJE / 100) / número de periodos del año; mínimo 1;
   - selecciona con un generador de azar criptográfico; guarda en COMPLIANCE_AD_SORTEO la fecha, el universo (identificadores), el tamaño, la semilla y el valor de integridad (hash) del resultado;
   - crea una prueba por persona seleccionada, motivo «Aleatoria», estado Ordenada.
3. Aviso el mismo día a la persona (TXT-EM-SORTEO), a su jefatura y a RH autorizado, que avisa al servicio médico. Nadie ve **quiénes** fueron seleccionados antes de ese momento, ni RH ni AEXIS.
4. Si una persona seleccionada no tiene jornada ese día por un hecho no registrado, RH lo registra y la prueba se reprograma para su siguiente día laborable dentro de 5 días hábiles; si no es posible, queda «Sin aplicar, causa justificada» y no se sustituye por otra persona.

### 2.4 Sospecha razonable (COMP-ES)

0. (v1.5) **Primero la salud (COMP-EM 7.5):** la captura empieza con TXT-EM-URGENCIA. Si se marca «Se pidió atención médica de urgencia», la prueba no se ordena hasta que RH registre que la persona puede decidir; si no es posible, «Sin aplicar, causa justificada».
1. Captura de COMP-ES por un usuario con perfil RH o jefatura con acceso a la plataforma, o captura posterior por RH autorizado desde el formato firmado en papel, con el escaneo cargado (S4).
2. El sistema valida (V11 a V14) y genera el folio COMP-ES y una prueba con motivo «Sospecha razonable», estado Ordenada, ligada al folio.
3. Aviso inmediato a RH autorizado (sin la descripción de los signos en el correo), que lleva a la persona o avisa al servicio médico. (v1.5) Si la persona es de Recursos Humanos, de la Dirección o del Comité, o es el enlace, el aviso y el registro van a la Unidad de Atención y se crea el folio del canal ese día (RIT, art. 81.1; COMP-IN 5.3); la persona involucrada no lo ve.
4. Si se marca retiro por seguridad (COMPLIANCE_ES_RETIRO), el sistema registra en Axia RH el día como «Retiro por seguridad, pago pendiente de resultado» (5.4).
5. (v1.4) El COMP-ES queda como reporte a Recursos Humanos (RIT, art. 81.1), con la fecha y hora de captura. Si los hechos pueden ser una falta grave o muy grave, el Comité recibe ese día solo el nombre de la persona, la posible falta y las fechas (COMP-IN 5.1). El sistema propone el expediente (2.7).
6. (v1.5) Sin dos personas que puedan documentar, no se crea COMP-ES ni prueba. RH puede registrar una separación ese día, siempre pagada (COMP-EM 7.2).

### 2.5 Prueba y resultado

Estados en 4.1. Pasos:
1. **Ordenada.** Por sorteo, COMP-ES o accidente; (v1.1) también a mano, con motivo «Antes de iniciar el servicio» (2.5 ter). Para «Accidente o incidente grave», RH autorizado o la Comisión de Seguridad e Higiene la crea desde el aviso del accidente seleccionando, una por una, solo a las personas con intervención directa (COMP-EM 7.3); el sistema pide confirmar «Intervino directamente en el hecho» por cada persona. *(v1.1)* El aviso es INC-1 de **Axia RH** (permisos y licencias v2.0), del que solo se leen folio, fecha y hora, centro, área y personas trabajadoras señaladas; nunca lesión, diagnóstico ni incapacidad. Haber sufrido el accidente no basta para elegir a una persona.
2. **En proceso.** (v1.5) Exige que el servicio médico haya confirmado la autorización firmada (COMP-EM 8.2 d); sin ella, 2.6. RH autorizado registra la toma (fecha y hora) con lo que informa el servicio médico. Desde aquí y hasta el resultado, **todas** las pruebas se ven igual («En proceso»), sea cual sea el preliminar.
3. **Retiro del día o reasignación.** Si el servicio médico emite COMP-EA «No apto temporal» con revaloración «al recibir el resultado», RH y la jefatura solo ven esa constancia (COMP-EM 9.2 a y b).
4. **Resultado recibido.** RH autorizado captura, desde la COMP-EA firmada por el servicio médico, la categoría del resultado confirmado (Negativo o justificado por prescripción médica · Positivo confirmado sin prescripción médica · Sin resultado válido) y la fecha de confirmación. (v1.5) Si el laboratorio informa que no hubo confirmación, la categoría es «Sin resultado válido» (COMP-EM 8.4). Si la toma tiene más de COMPLIANCE_AD_DIAS_CONFIRMACION días hábiles sin resultado, alerta (sección 7). *(v1.1)* RH captura también la forma de confirmación (COMPLIANCE_AD_CONFIRMACION_FORMA). Con RIT_ALCOHOL_DEPOSITADO = Sí y solo para alcohol admite «Segunda prueba en aire espirado» (por personal médico, entre 15 y 30 minutos después de la primera) y «Sangre»; con No, solo «Laboratorio».
5. **Notificación a la persona.** Con «Positivo confirmado sin prescripción médica», el sistema publica en el portal de la persona TXT-EM-POSITIVO con su derecho al contraanálisis y la fecha límite (5.3); (v1.1) si se confirmó solo en aire espirado, publica TXT-EM-POSITIVO-AIRE. El detalle lo da el servicio médico directamente.
6. **Contraanálisis** (opcional, 2.5 bis).
7. **Cerrada.** Con resultado firme; se actualizan el pago del día (5.4), el retiro de funciones críticas (COMP-EM 9.3 a) y el expediente (2.7).

**2.5 bis. Contraanálisis.** La persona lo pide desde su portal (o RH lo registra si lo pide por escrito) hasta la fecha límite de 5.3. Estado «Contraanálisis solicitado»; RH autorizado lo comunica al servicio médico y captura el resultado del contraanálisis, con la misma categoría, desde la COMP-EA que este firme. Si no coincide con la confirmación, el sistema toma la categoría más favorable a la persona (Negativo > Sin resultado válido > Positivo). La Empresa paga: el sistema solo registra la solicitud, no cobra nada. *(v1.1)* Con confirmación solo en aire espirado no hay muestra resguardada: el portal no ofrece el contraanálisis, sino «Pedir copia de las lecturas» (COMP-EM 8.5), que atiende el servicio médico fuera de la plataforma, y la prueba se cierra al publicarse el resultado.

**2.5 ter. Prueba diaria de alcohol (v1.1; COMP-EM 7.3 bis; RIT, arts. 60.1 d, 60.2 y 60.3).** Por decisión del usuario (S7, 21/12/2026) es **solo texto de la política**:
- La plataforma imprime el apartado con RIT_ALCOHOL_DEPOSITADO = Sí y con los puestos de PUESTOS_PRUEBA_DIARIA_ALCOHOL de la versión depositada. No tiene pantalla, avisos, registro diario, control de equipos ni de personal para esta prueba.
- La Empresa la aplica y lleva su registro por su cuenta.
- Si un positivo se confirma y la Empresa quiere actuar, RH autorizado captura la prueba a mano, como cualquier otra, con motivo «Antes de iniciar el servicio» y la COMP-EA firmada por el servicio médico; sigue 2.5, pasos 4 a 7. La negativa sigue 2.6.
- No se exige médico ni convenio para imprimir el apartado.

### 2.6 Negativa

1. (v1.5) Quien registra elige el alcance (COMPLIANCE_ES_NEGATIVA_ALCANCE): **«No aceptó el examen o la prueba»**, con TXT-EM-NEGATIVA, o **«Aceptó, pero no firmó la autorización»**, con TXT-EM-FIRMA. Confirma que se lo leyó a la persona. En el segundo caso el examen o la prueba tampoco se practica (COMP-EM 10.4).
2. Obligatorios: motivo expresado (puede ser «No expresó motivo») y dos testigos distintos de la persona (V14). (v1.5) El sistema genera la constancia de negativa (segunda hoja de COMP-ES), con el folio del COMP-ES si lo hay o con uno propio, y pide cargar el escaneo firmado por los testigos.
3. Estado de la prueba o examen: «Negativa registrada». (v1.5) RH valora el motivo (COMPLIANCE_ES_NEGATIVA_JUSTIFICADA): con Sí, se reprograma y no hay propuesta; con No, se propone el expediente por conducta 33 (2.7). Si había signos, también 50.
3 bis. (v1.5) **Ese día (COMPLIANCE_ES_NEGATIVA_MEDIDA; COMP-EM 10.2):** con signos, retiro por seguridad; sin signos y en puesto crítico, funciones no críticas o separación con goce de salario, hasta que acepte la prueba o el servicio médico valore su aptitud; en los demás casos, sigue trabajando.
3 ter. (v1.5) **No es negativa (COMP-EM 10.3):** causa justificada, oposición al médico con sus razones, imposibilidad física confirmada por el servicio médico y no estar en condiciones de decidir. RH elige la causa, sin diagnóstico, y se reprograma. La oposición al médico abre una tarea a RH para designar otro.
4. Solo en exámenes obligatorios y pruebas de COMP-EM 7. En exámenes de egreso o voluntarios no existe la opción.
5. (v1.5) No firmar otro documento de la política (el acuse, COMP-ES o la recepción de una copia) no crea negativa ni propuesta: solo se anotan dos testigos.

### 2.7 Vínculo disciplinario (Axia RH)

| Hecho | Qué crea el sistema | Fecha de conocimiento (EXP_FECHA_CONOCIMIENTO_JEFATURA) |
|---|---|---|
| COMP-ES firmado | Propuesta de expediente con origen «Prueba de alcohol y drogas», conductas sugeridas 50 (y 49 si se marcó «se vio a la persona introducirlas o consumirlas», COMP-ES, punto 3; COMPLIANCE_ES_CONSUMO, v1.5), COMP-ES adjunto | Fecha y hora de la observación (COMPLIANCE_ES_FECHA_HORA) |
| Negativa registrada y no justificada (v1.5) | Propuesta con conducta 33 (y 50 si había COMP-ES), con la constancia de negativa | Fecha de la negativa |
| Resultado «Positivo confirmado sin prescripción médica» en puesto crítico | Propuesta con conducta 34; COMP-EA adjunto | Fecha de confirmación (S5, confirmado por Axia RH el 21/12/2026) |
| Resultado «Positivo…» en puesto no crítico, sin COMP-ES | **Ninguna.** Solo la tarea de valoración de aptitud y el ofrecimiento de canalización (COMP-EM 9.3 b y 9.4) | — |
| Resultado «Negativo o justificado» o «Sin resultado válido» | Si había propuesta por 34, se descarta; si era por 50, sigue con los hechos de COMP-ES y el resultado adjunto | Sin cambio |

- RH decide si abre el expediente; el sistema no lo abre solo. Abierto, el expediente sigue la ruta del RIT (arts. 81 a 83) en Axia RH; esta línea solo entrega COMP-ES y COMP-EA.
- El Comité nunca recibe más que COMP-ES y COMP-EA, y solo con el expediente que se le asigna (v1.4).

### 2.8 Ayuda (COMP-EM 11)

- El portal muestra en «Mi salud en el trabajo» la sección «Pedir ayuda» con TXT-EM-AYUDA y el contacto del servicio médico (COMPLIANCE_SERVICIO_MEDICO_CONTACTO). **La plataforma no recibe la solicitud ni la registra**: el contacto es directo con el servicio médico, para que la declaración no deje rastro en sistemas de la Empresa.
- Si el servicio médico emite COMP-EA por esa valoración, el tipo es «Específico» sin motivo visible.

### 2.9 Revisión periódica

- Alerta a Consultoría AEXIS y al Administrador de la Empresa 30 días antes de COMPLIANCE_EM_FECHA + COMPLIANCE_EM_REVISION_MESES. Termina con «Sin cambios» (COMPLIANCE_EM_REVISION_FECHA) o con versión nueva.
- Alertas por cambio: servicio médico, laboratorio o puestos críticos (COMP-EM 14.3); cambio normativo de la tabla de vigilancia de AEXIS (reglamento de la LFPDPPP; respuesta de Axia RH a RH-10).

---

## 3. Pantallas

### 3.1 «Salud y aptitud» (implantación; Consultoría AEXIS y Administrador de la Empresa)
- Tarjetas por paso de 2.1 con semáforo.
- Configuración con ayuda: «La plataforma nunca guarda diagnósticos ni resultados de laboratorio. Solo recibe la constancia de aptitud y el resultado en categorías».
- Porcentaje de firmas de la versión vigente y lista de pendientes (nombre y centro).
- Calendario de sorteos: solo periodos y estado (Realizado · Pendiente); nunca el día fijado ni las personas antes del sorteo.

### 3.2 «Exámenes» (RH autorizado)
- Agenda, lista por estado, generación del formato COMP-EA en blanco, captura de COMP-EA con su escaneo, periodicidad por puesto.
- Lista con persona, tipo, fecha, estado y aptitud; sin restricciones de otras personas en exportaciones masivas.
- Jefatura: en «Mi equipo», solo aptitud vigente y restricciones funcionales de su personal, sin tipo ni fecha del examen.

### 3.3 «Pruebas de alcohol y drogas» (RH autorizado)
- Lista: folio, motivo, persona, estado, fechas. Las pruebas «En proceso» no muestran preliminar.
- Ficha con COMP-ES (si existe), COMP-EA, contraanálisis y propuestas de expediente.
- Botón «Registrar sospecha razonable» (COMP-ES), visible para perfil RH y jefaturas con acceso.

### 3.4 «Mi salud en el trabajo» (portal de la Persona Trabajadora)
- Mis constancias (COMP-EA propias), próximos exámenes, pruebas con su estado, solicitud de contraanálisis, «Pedir ayuda» (2.8), «Avisar un medicamento» (TXT-EM-MEDICAMENTO: solo el contacto del servicio médico; **sin formulario**).

---

## 4. Estados

### 4.1 Prueba (COMPLIANCE_AD_PRUEBA_ESTADO)

| Estado | Entra cuando | Sale a |
|---|---|---|
| Ordenada | Sorteo, COMP-ES o accidente | En proceso; Negativa registrada; Sin aplicar, causa justificada |
| En proceso | RH autorizado registra la toma | Resultado recibido |
| Resultado recibido | Se captura la categoría confirmada | Contraanálisis solicitado; Cerrada |
| Contraanálisis solicitado | La persona lo pide en plazo | Cerrada (con el resultado del contraanálisis) |
| Cerrada | Vence el plazo de contraanálisis sin solicitud, o se recibe el contraanálisis; también con Negativo o Sin resultado válido al recibirse, y (v1.1) con positivo de alcohol confirmado solo en aire espirado al publicarse | — |
| Negativa registrada | 2.6 | — |
| Sin aplicar, causa justificada | 2.3, paso 4, o persona lesionada sin autorización médica (COMP-EM 7.3) | — |

### 4.2 Examen (COMPLIANCE_EM_EXAMEN_ESTADO)

Por valorar (solo retorno) → Por programar → Programado → Practicado → Constancia emitida. Salidas laterales: No requiere examen (retorno); No se presentó → Reprogramado o Negativa registrada; Ofrecido → Rechazado (egreso).

### 4.3 Documentos

| Documento | Estados |
|---|---|
| COMP-EM | Borrador → Revisada (carátula) → Firmada por la Empresa → Publicada → Sustituida |
| COMP-ES | Capturado → Firmado (dos documentantes) → Vinculado a expediente (opcional) |
| COMP-EA | Emitida (firma del servicio médico) → Sustituida (por una posterior del mismo tipo) |

---

## 5. Reglas de cálculo

### 5.1 Acuse vigente
(v1.5) «Firmó» incluye la «Constancia de negativa» del registro de políticas, con fecha y dos testigos, desde su fecha y solo para esa versión. En pantallas, tablero y exportaciones dice «Constancia de negativa», nunca firma; si la persona firma después, se guardan los dos y rige la fecha del primero (igual que COMP-CE y COMP-AN). Actualizar el Anexo 1 o el Anexo 2 no cambia los apartados 6 a 10 ni pide aviso (carátula, 4). COMPLIANCE_EM_ACUSE_VIGENTE(persona) = Sí si la persona firmó la versión Publicada vigente **o** una anterior y la vigente no cambió los apartados 6, 7, 8, 9 o 10 (COMPLIANCE_EM_APARTADOS_CAMBIADOS). Mismo criterio que COMP-TI 5.1.

### 5.2 Aptitud vigente
COMPLIANCE_EM_APTITUD_VIGENTE(persona) = la categoría de la COMP-EA más reciente que no esté sustituida y, si es «No apto temporal», cuya fecha de revaloración no haya pasado. Si pasó sin nueva constancia: «Revaloración vencida» (alerta, sección 7). La jefatura ve solo este valor y COMPLIANCE_EA_RESTRICCIONES.

### 5.3 Fecha límite de contraanálisis
Día hábil número COMPLIANCE_AD_DIAS_CONTRAANALISIS siguiente a la publicación de TXT-EM-POSITIVO en el portal. Si la persona está incapacitada o de vacaciones ese periodo, el plazo empieza al día hábil siguiente a su regreso.

### 5.4 Pago del día de retiro
- Con resultado «Negativo o justificado» o «Sin resultado válido»: el día se marca **pagado** en Axia RH (RIT, 60.3).
- Con «Positivo confirmado sin prescripción médica» y signos (COMP-ES): el día queda **sin pago** solo cuando el expediente por 50 se resuelve con la conducta acreditada; mientras tanto, «pendiente» (no se descuenta en la nómina del periodo).
- Con negativa y signos: «pendiente» hasta la resolución; si no se acredita la 50, pagado (COMP-EM 10.2).
- Separación por preliminar positivo sin signos en puesto crítico: **siempre pagada** (COMP-EM 9.2 b).
- (v1.5) Se paga también si el procedimiento no acredita que se presentó o trabajó bajo esos efectos, aunque el resultado sea positivo (COMP-EM 9.2 a).
- (v1.5) Negativa sin signos en puesto crítico, separación por falta de dos personas que documenten, espera de la valoración de un medicamento y retiro de funciones críticas: **siempre pagados** (COMP-EM 6.2, 7.2, 9.3 a y 10.2 b).
- (v1.5) «No apto temporal» o «Apto con restricciones» sin tareas compatibles: salario completo, salvo incapacidad de la institución de seguridad social o enfermedad contagiosa (COMP-EM 5.2 b y c). Asistencia no lo marca como falta ni como permiso sin goce.
- Alerta a RH si un día «pendiente» lleva más de 45 días naturales sin resolución.

### 5.5 Conservación (TABLA_CONSERVACION; encargo PL-9)
| Documento | Plazo | Inicio |
|---|---|---|
| COMP-EM y sus acuses | Mientras esté vigente y ANIOS_CONSERVACION_DISCIPLINARIOS años después de sustituida | Fecha de sustitución |
| COMP-EA, COMP-ES y pruebas sin expediente | Fila 19 de la tabla de Axia RH (relación laboral + 2 años) | BAJA_FECHA |
| COMP-ES y COMP-EA vinculados a un expediente disciplinario | El mayor entre la fila 19 y ANIOS_CONSERVACION_DISCIPLINARIOS | Cierre del expediente o BAJA_FECHA |
| COMPLIANCE_AD_SORTEO | Fila 19, contada desde la baja de la última persona del universo; mínimo ANIOS_CONSERVACION_DISCIPLINARIOS desde el sorteo | Sorteo |

---

## 6. Validaciones

### 6.1 Implantación
| # | Validación |
|---|---|
| V1 | No se genera COMP-EM sin COMPLIANCE_SERVICIO_MEDICO_NOMBRE y _CONTACTO en cada centro activo y sin AVISO_CORREO_DATOS |
| V2 | COMPLIANCE_LABORATORIO_NOMBRE obligatorio si PUESTOS_CRITICOS_SEGURIDAD ≠ vacío; si está vacío, aviso al crear la primera prueba por sospecha o accidente. (v1.5) Vacío, COMP-EM 1.4 imprime «el que la Empresa contrate…» |
| V3 | No se publica COMP-EM sin firma de la Empresa |
| V4 | Quien capture una COMP-EA no puede ser la persona a la que se refiere ni su jefatura |
| V5 | COMPLIANCE_AD_ALEATORIAS_PORCENTAJE entre 10 y 100; COMPLIANCE_AD_DIAS_CONFIRMACION entre 1 y 10; COMPLIANCE_AD_DIAS_CONTRAANALISIS entre 1 y 5; COMPLIANCE_EM_REVISION_MESES entre 6 y 24 |

### 6.2 Exámenes
| # | Validación |
|---|---|
| V6 | COMP-EA no admite campos de texto libre, salvo COMPLIANCE_EA_RESTRICCIONES, ni más adjunto que el escaneo del propio formato COMP-EA firmado. Antes de cargarlo, quien captura confirma: «Es el formato COMP-EA y no contiene diagnósticos, resultados de laboratorio ni medicamentos». Si el servicio médico entrega otro documento, no se carga: se le pide el formato (TXT-EM-SINCLINICO) |
| V7 | COMPLIANCE_EA_RESTRICCIONES: obligatorio con «Apto con restricciones»; máximo 300 caracteres; el sistema rechaza palabras de un diccionario de términos clínicos y de sustancias (lista que mantiene AEXIS) con TXT-EM-RESTRICCION |
| V8 | «No apto temporal» exige fecha de revaloración ≥ fecha de la constancia, o «Al recibir el resultado» si la constancia es de una prueba en proceso (v1.5) |
| V9 | COMP-EA solo se guarda con el escaneo firmado por el médico, su nombre y su cédula profesional capturados (COMPLIANCE_EA_MEDICO y COMPLIANCE_EA_CEDULA) |
| V10 | Examen específico por dudas de aptitud: COMPLIANCE_EM_EXAMEN_MOTIVO obligatorio, mínimo 30 caracteres; en la plataforma lo ve solo RH autorizado, con registro en la bitácora de cada consulta. (v1.5.1) RH autorizado se lo entrega al servicio médico fuera de la plataforma |
| V11 | No existen como tipos de examen ni de análisis: embarazo, VIH, genético, psicométrico (COMP-EM 4). No hay manera de agregarlos |
| V19 (v1.1) | COMPLIANCE_EM_PERIODICIDAD mayor que NOM030_EM_PERIODICIDAD_PUESTO, o «Sin examen periódico» cuando la NOM fija periodicidad: advertencia TXT-EM-PERIODICIDAD, sin bloqueo; quien captura confirma y queda en la bitácora |

### 6.3 Pruebas y sospecha
| # | Validación |
|---|---|
| V12 | COMP-ES: dos documentantes distintos entre sí y de la persona; al menos uno con PERSONA_JEFATURA o mando en la línea del organigrama sobre la persona, o con perfil RH; si la persona es jefatura, ninguno puede ser su subordinado; casilla de no conflicto marcada por ambos |
| V13 | COMP-ES: al menos un signo marcado y COMPLIANCE_ES_DESCRIPCION de al menos 30 caracteres; el sistema advierte si la descripción contiene términos de conclusión («drogado», «borracho», «adicto»): «Describe lo que viste u oíste, sin conclusiones» |
| V14 | Negativa: dos testigos distintos entre sí y de la persona; confirmación de lectura de TXT-EM-NEGATIVA o TXT-EM-FIRMA; solo en exámenes obligatorios y pruebas. (v1.5) Aviso, sin bloqueo, si un testigo es la jefatura de la persona o quien le explicó la prueba: «Es mejor que los testigos no sean su jefatura ni quien aplica la prueba» |
| V15 | Prueba aleatoria: solo la crea el sorteo; **no existe** la opción manual de motivo «Aleatoria» |
| V16 | Prueba por accidente: confirmación por persona de «Intervino directamente»; no se permite seleccionar a todo un turno o área de una vez |
| V17 | No se puede crear una prueba ni un COMP-ES desde el expediente de un folio del canal de denuncias ni con referencia a él (COMP-EM 7.4) |
| V18 | Quien toma la muestra no puede ser PERSONA_JEFATURA de la persona (casilla que marca RH autorizado al registrar la toma, con lo que informa el servicio médico) |
| V20 (v1.5) | COMP-ES: se debe marcar una opción del punto 2 (salud) y una del punto 3 (bebidas o drogas) |
| V21 (v1.5) | COMP-ES sobre una persona de Recursos Humanos, de la Dirección o del Comité, o sobre el enlace: se guarda solo en el canal; no aparece en las listas de RH |
| V22 (v1.5) | Motivo de la negativa: si contiene términos del diccionario clínico de V7, aviso: «No escribas padecimientos ni medicamentos. Pídele que lo hable con el servicio médico» |

---

## 7. Plazos y avisos

| Evento | Aviso a | Cuándo | Contenido |
|---|---|---|---|
| Examen periódico próximo | RH autorizado | 30 días antes | Lista de personas por centro |
| Examen periódico vencido | RH autorizado y Consultoría AEXIS | Al vencer; después semanal | Alerta ámbar; roja a los 30 días |
| Fin de incapacidad o ausencia por salud | RH autorizado | Al registrarse | «Consulta al servicio médico si se requiere examen de retorno» (sin diagnóstico ni motivo) |
| Examen programado | Persona (portal y correo personal) y jefatura | Al programar | TXT-EM-CITA (la jefatura no ve el tipo) |
| Revaloración vencida | RH autorizado | Al vencer | Alerta roja |
| «No apto para el puesto» | RH autorizado y Consultoría AEXIS | Al emitirse | TXT-EM-NOAPTO |
| Día de pruebas aleatorias fijado | RH autorizado | COMPLIANCE_AD_DIAS_AVISO_SORTEO días hábiles antes | «El {{fecha}} hay pruebas aleatorias en {{centro}}. Coordina con el servicio médico. Las personas seleccionadas se conocerán ese día» |
| Sorteo realizado | Persona seleccionada, su jefatura y RH autorizado | Al inicio de la jornada del día de pruebas | TXT-EM-SORTEO |
| (v1.1) Cambio de periodicidad o de servicio médico en Axia NOMs | RH autorizado y Consultoría AEXIS | Al cambiar | «Cambió el dato de la NOM-030 para {{puesto o centro}}. Revisa el valor capturado»; no se sobrescribe |
| COMP-ES firmado | RH autorizado, que avisa al servicio médico | Inmediato | «Hay una prueba por sospecha razonable por aplicar» (sin persona ni signos en el correo) |
| Resultado sin recibir | RH autorizado | COMPLIANCE_AD_DIAS_CONFIRMACION días hábiles desde la toma; después diario | Alerta roja; RH ve el aviso del art. 83 si hay COMP-ES |
| Positivo confirmado | Persona (portal) | Al recibirse | TXT-EM-POSITIVO |
| Contraanálisis por vencer | Persona | 1 día hábil antes de la fecha límite | Recordatorio |
| Propuesta de expediente | RH autorizado | Al crearse | Con la fecha límite de notificación del RIT, art. 83 |
| Día de retiro pendiente de pago | RH autorizado | 45 días naturales | 5.4 |
| Firma pendiente de COMP-EM | Persona Trabajadora | A los 5 y 10 días naturales; después semanal | Recordatorio |
| Revisión periódica | Consultoría AEXIS y Administrador de la Empresa | 30 días antes | 2.9 |

Los correos nunca llevan aptitud, restricciones, tipo de examen, motivo, signos ni resultado (notificaciones, 5.1). Todo se consulta en la plataforma.

---

## 8. Tablero de cumplimiento y plan anual

**Categoría:** «Salud y aptitud».

| ID | Obligación | Fuente | Cumple con | Regularizable (plan anual) | Referencia del plan |
|---|---|---|---|---|---|
| CMP-EM-01 | Política publicada | RIT, arts. 4 y 59 a 61 [OBL para sancionar la 21 y sostener las pruebas]; NOM-030, 5.4 (remisión del programa) | COMP-EM en estado Publicada | Sí | 1 mes |
| CMP-EM-02 | Política firmada por el personal | RIT, art. 4 [OBL] | 100 % con COMPLIANCE_EM_ACUSE_VIGENTE; ámbar desde 90 % | Sí | 1 mes |
| CMP-EM-03 | Servicio médico y laboratorio designados | RIT, arts. 59 y 60; RFSST 49 | V1 y V2 cumplidas; COMP-CC del servicio médico vigente cuando no es institución pública (S2) | Sí | 1 mes |
| CMP-EM-04 | Jefaturas capacitadas en sospecha razonable | COMP-EM 14.1 [REC; condición práctica de la conducta 50] | Dato de Axia CYA (CYA-3): % de personas con mando | No (la programa Axia CYA) | — |
| CMP-EM-05 | Exámenes periódicos al día | RIT, art. 59; LFT 134, fr. X; NOMs del puesto | Ningún periódico vencido con más de 30 días | No (operativa) | — |
| CMP-EM-06 | Sorteos realizados | COMP-EM 7.1 (solo con puestos críticos) | Un sorteo por periodo configurado | No (automático) | — |
| CMP-EM-07 | Resultados a tiempo | COMP-EM 8.4; RIT, art. 83 | Ninguna prueba con resultado vencido | No (operativa) | — |
| CMP-EM-08 | Revisión periódica | COMP-EM 14.3 | Revisión o versión en los últimos COMPLIANCE_EM_REVISION_MESES meses | Sí | 1 mes |

- Exámenes, constancias, pruebas y resultados **no entran** al tablero ni al plan anual más que como conteo de pendientes (CMP-EM-05 y 07).
- **Axia NOMs:** COMPLIANCE_POLITICA_ADICCIONES = CMP-EM-01 en verde (PL-10).

---

## 9. Integraciones

### 9.1 Axia RH
- **Registro de políticas (art. 4):** COMP-EM con versión, fecha y acuses; cuenta para el transitorio quinto (RH-12).
- **Organigrama:** lee PUESTO_CRITICO_SEGURIDAD y PERSONA_JEFATURA; escribe la marca vigente en cada prueba.
- **Permisos, licencias y suspensiones:** lee el fin de una incapacidad o ausencia por salud para el examen de retorno; lee vacaciones, incapacidades y permisos para el universo del sorteo.
- **Movimientos:** lee cambios de puesto (examen específico) y bajas (egreso, conservación).
- **Expediente disciplinario:** propuestas de 2.7 con origen nuevo «Prueba de alcohol y drogas» (EXP_ORIGEN) y adjuntos COMP-ES y COMP-EA.
- **Asistencia y nómina:** escribe el estado del día de retiro (5.4): pagado · pendiente · sin pago.
- **Constancia de ingreso:** recibe la COMP-EA que trae el alta, si existe.
- **(v1.1) Aviso de accidente (INC-1):** lee de permisos y licencias folio, fecha y hora, centro, área y personas trabajadoras señaladas, sin lesión, diagnóstico ni incapacidad, para crear pruebas por accidente (2.5, paso 1). INC-1 no es de Axia NOMs.
- **(v1.1) RIT:** lee RIT_ALCOHOL_DEPOSITADO y PUESTOS_PRUEBA_DIARIA_ALCOHOL, para imprimir COMP-EM.

### 9.2 Axia NOMs
- Expone COMPLIANCE_POLITICA_ADICCIONES (PL-10).
- **(v1.1) Periodicidad por puesto (NOM-030 v1.2, 8 bis).** NOM030_EM_PERIODICIDAD_PUESTO (meses; la más corta entre las filas de obligación) precarga COMPLIANCE_EM_PERIODICIDAD:
  - vacío o «Sin periodicidad fijada por las NOMs»: sin precarga; la captura el servicio médico;
  - puesto con alguna fila «Por determinar»: precarga lo que haya y avisa a Consultoría AEXIS;
  - las filas de buena práctica de MATRIZ_EXAMENES_PUESTO se muestran como «Recomendación, no obligación» y no precargan;
  - la norma fija un máximo: el servicio médico puede capturar una periodicidad más corta sin aviso y una más larga con la advertencia de V19.
- **(v1.1) Servicio médico (equivalencia de la NOM-030, 3.1).** Precarga editable, por centro:

| CENTRO_MEDICINA_MODALIDAD y _SUBTIPO | COMPLIANCE_SERVICIO_MEDICO_TIPO | COMPLIANCE_SERVICIO_MEDICO_NOMBRE |
|---|---|---|
| Interna, Personal propio | Personal propio | CENTRO_MEDICINA_MEDICO |
| Interna, Proveedor privado | Proveedor privado | CENTRO_MEDICINA_PROVEEDOR |
| Externa | Institución pública | Sin precarga: se captura la institución |

  CENTRO_MEDICINA_MEDICO se propone como firmante de COMP-CC cuando el tipo no es Institución pública (S2). CENTRO_MEDICINA_CONTRATO solo se consulta; no se copia.
- **(v1.1) Avance de los exámenes periódicos.** Expone a la NOM-030, por centro y puesto, el número de personas con examen periódico al día y vencido, como evidencia de las acciones SAL. Sin nombres ni aptitudes; los puestos con menos de 3 personas se agrupan en «Otros puestos».

### 9.3 Axia CYA
- Curso de COMP-EM al ingreso y en versión nueva con cambios en los apartados 6 a 10; curso de sospecha razonable para personas con mando y RH (CYA-3). Entrega la fecha de la última constancia por persona; el sistema muestra una advertencia (no bloqueo) al capturar COMP-ES si algún documentante no la tiene (S4).
- **Nota de Cerebro (19/12/2026, encargo de Axia CYA del 19/12/2026; corte `axia-compliance/cortes/Corte - Encargo de Axia CYA sobre el catálogo de capacitaciones.md`):**
  - **Curso de sospecha razonable (EM-2) sin vencimiento (CA4):** se repite solo en versión nueva por cambios en los apartados 6 a 10. La advertencia de S4 se calcula con POLCAP_VIGENCIA_ESTADO de EM-2.
  - Lectura de constancias (CA6): Axia CYA entrega por persona y POLCAP_ID POLCAP_ULTIMA_CONSTANCIA, POLCAP_VIGENCIA_ESTADO y la versión del curso (POLCAP v1.0, 1.6). Donde esta especificación usa «la fecha de la última constancia» para habilitar, advertir o calcular un indicador, se lee POLCAP_VIGENCIA_ESTADO: Vigente o Por vencer = con capacitación; Vencida o sin registro = sin capacitación. Sin Axia CYA, vale la fecha que capture la Empresa con evidencia cargada.

### 9.4 Axia Plataforma
- Firma electrónica (COMP-EM, COMP-ES, COMP-EA).
- Folios COMP-ES y COMP-EA (DOC_FOLIO_TIPO).
- Generador de azar y sello de integridad del sorteo (PL-8).
- Bitácora: cada acceso a COMP-EA, COMP-ES y pruebas, con usuario y fecha; RH autorizado no ve la bitácora de sus propias consultas como editable.
- Conservación (5.5).

---

## 10. Privacidad y accesos

| Quién | Ve | No ve |
|---|---|---|
| Servicio médico | **Sin acceso a la plataforma** (S1). Recibe de RH, fuera de la plataforma, el formato COMP-EA en blanco; para las pruebas por sospecha, copia del COMP-ES, y (v1.5.1) para un examen específico por dudas de aptitud, el motivo | Todo lo que está en la plataforma |
| RH autorizado (DATOS_SENSIBLES_ACCESO) | COMP-EA completas; COMP-ES; pruebas con estado y resultado en categoría; motivos de exámenes específicos | Preliminares, diagnósticos, medicamentos, valores (no existen en la plataforma) |
| RH sin DATOS_SENSIBLES_ACCESO | Estado de la tarea (programado, practicado) para logística | Aptitud, restricciones, resultado, COMP-ES |
| Jefatura | Aptitud vigente y restricciones de su personal; el COMP-ES que ella firmó | Tipo de examen, motivo, resultado, COMP-ES de otras personas |
| Comité | COMP-ES y COMP-EA adjuntos al expediente que resuelve | Todo lo demás |
| Persona Trabajadora | Sus constancias, sus pruebas, su COMP-ES (desde que se adjunta al expediente o lo pide) | Información de otras personas |
| Administrador de la Empresa | Configuración y conteos del tablero | Constancias, pruebas y COMP-ES, salvo que esté en DATOS_SENSIBLES_ACCESO |
| (v1.5) Unidad de Atención | Los COMP-ES de V21, en el folio del canal | Los demás |
| Consultoría AEXIS | Configuración, tablero, avisos de «No apto para el puesto» | Constancias y pruebas, salvo que la Empresa lo incluya (DATOS_SENSIBLES_ACCESO) |

- **Sin datos clínicos:** la plataforma solo acepta, en COMP-EA, el escaneo del formato firmado (V6), y ningún adjunto en las pruebas. Si alguien intenta cargar un archivo por otro módulo con la etiqueta de salud, se rechaza con TXT-EM-SINCLINICO.

---

## 11. Documentos

### 11.1 Catálogo

| Código | Documento | Modelo | Genera | Firma o acuse | Folio | Conservación |
|---|---|---|---|---|---|---|
| COMP-EM | Política de exámenes médicos y de prevención del consumo de alcohol y drogas | `modelos/Política de exámenes médicos y de prevención del consumo de alcohol y drogas (COMP-EM).md` | Sistema, por empresa y versión | Firma del representante legal; firma de cada Persona Trabajadora | No; versión | 5.5 |
| COMP-ES | Registro de sospecha razonable y orden de prueba, y constancia de negativa (v1.5) | `modelos/Registro de sospecha razonable y orden de prueba (COMP-ES).md` | Sistema, por sospecha o por negativa (v1.5) | Dos documentantes; dos testigos en la constancia de negativa | COMP-ES | 5.5 |
| COMP-EA | Constancia de aptitud y de resultado | `modelos/Constancia de aptitud y de resultado (COMP-EA).md` | Sistema, por examen o prueba | Servicio médico | COMP-EA | 5.5 |
| COMP-CC | Carta compromiso, carácter «Servicio médico» (S2; no se pide si el servicio médico es una institución pública) | `modelos/Carta compromiso (COMP-CC).md` | Sistema, por persona y versión | La de COMP-CC | COMP-CC | La de COMP-CC |

### 11.2 Textos del sistema (plantillas cerradas; aprobados por el usuario el 16/12/2026; los marcados v1.1, el 21/12/2026; los marcados v1.5, el 26/12/2026)

| Clave | Texto |
|---|---|
| TXT-EM-SORTEO | «Fuiste seleccionado al azar para la prueba de detección de alcohol y drogas de tu puesto. Preséntate hoy con {{COMPLIANCE_SERVICIO_MEDICO_NOMBRE}} a la hora que te indique tu jefatura. La selección la hace el sistema, nadie te eligió. Si tomas algún medicamento con receta, díselo al personal médico antes de la prueba.» |
| TXT-EM-CITA | «Tienes un examen médico el {{fecha}} a las {{hora}} con {{COMPLIANCE_SERVICIO_MEDICO_NOMBRE}}. Es tiempo de trabajo y no tiene costo para ti.» |
| TXT-EM-NEGATIVA | «Antes de registrar la negativa, lee esto a la persona: "Negarte sin causa justificada a este examen o prueba es una falta grave conforme al Reglamento Interior de Trabajo. ¿Por qué no deseas presentarlo?"» |
| TXT-EM-FIRMA (v1.5) | «Antes de registrar que no quiso firmar, lee esto a la persona: "La firma solo acredita que te explicaron la prueba o el examen y que lo aceptas; no significa que estés de acuerdo con el resultado. Sin ella no se puede practicar, y se registra como negativa. ¿Por qué no deseas firmar?"» |
| TXT-EM-URGENCIA (v1.5) | «Si la persona perdió el conocimiento, convulsiona, se golpeó la cabeza, tiene dolor intenso o dificultad para respirar, o si tienes duda, pide primero atención médica de urgencia. La prueba puede esperar.» |
| TXT-EM-POSITIVO | «El laboratorio confirmó un resultado positivo en tu prueba del {{fecha}}. Puedes pedir que la parte resguardada de tu muestra se analice en otro laboratorio, sin costo para ti, a más tardar el {{fecha_limite}}. El personal médico te explicará el resultado. Si necesitas ayuda, puedes pedirla con confianza.» |
| TXT-EM-AYUDA | «Si el consumo de alcohol, drogas o medicamentos te está afectando, puedes pedir ayuda directamente a {{COMPLIANCE_SERVICIO_MEDICO_NOMBRE}} en {{COMPLIANCE_SERVICIO_MEDICO_CONTACTO}}. Si lo pides antes de ser seleccionado para una prueba o de que exista una sospecha, no serás sancionado por pedirla. La Empresa solo sabrá si puedes trabajar y con qué restricciones.» |
| TXT-EM-MEDICAMENTO | «Si tomas un medicamento con receta que pueda afectar tu capacidad para trabajar con seguridad, avísalo antes de iniciar tu jornada a {{COMPLIANCE_SERVICIO_MEDICO_NOMBRE}} en {{COMPLIANCE_SERVICIO_MEDICO_CONTACTO}} y muéstrale la receta. No tienes que decírselo a tu jefatura ni a Recursos Humanos.» |
| TXT-EM-EGRESO | «La Empresa te ofrece un examen médico de egreso, sin costo. Es voluntario: puedes aceptarlo o no, sin ninguna consecuencia.» |
| TXT-EM-NOAPTO | «El servicio médico emitió una constancia de "No apto para el puesto". No es una sanción. Antes de cualquier decisión, revisa con asesoría jurídica los ajustes o la reasignación posibles y escucha a la persona (política, 5.2).» |
| TXT-EM-RESTRICCION | «Describe solo las tareas que la persona no debe realizar, sin diagnóstico, padecimiento ni sustancia.» |
| TXT-EM-SINCLINICO | «La plataforma no guarda información clínica. Carga solo el formato de constancia firmado; si el servicio médico entregó otro documento, pídele el formato. El expediente clínico lo conserva el servicio médico.» |
| TXT-EM-POSITIVO-AIRE (v1.1) | «La segunda prueba confirmó un resultado positivo de alcohol el {{fecha}}. En el aire espirado no queda muestra para otro análisis; puedes pedir al servicio médico copia de las dos lecturas y de la constancia de calibración del equipo. El personal médico te explicará el resultado. Si necesitas ayuda, puedes pedirla con confianza.» |
| TXT-EM-PERIODICIDAD (v1.1) | «La norma oficial pide para este puesto un examen al menos cada {{n}} meses y capturaste un plazo mayor. Confírmalo con el servicio médico antes de guardar.» |

### 11.3 Reglas del generador (v1.5)

- **1.4 y 6.2, servicio médico:** COMPLIANCE_SERVICIO_MEDICO_VARIOS = Sí cuando dos centros activos tienen nombre o contacto distinto. Con Sí se imprime la tabla de 1.5; con No, el nombre y el contacto en el texto, y no hay 1.5. En COMP-EA y en los textos del sistema se usa siempre el del centro de la persona.
- **1.4, puestos críticos y laboratorio:** nunca se imprime un espacio en blanco; cada variable vacía tiene su frase.
- **Anexo 1 (diagrama):** archivo `modelos/diagramas/COMP-EM.html`, una página, igual para todas las empresas. **Anexo 2 (documentos de referencia):** tabla del modelo. Van después de la firma, en ese orden, cada uno en página nueva (carátula, 4). COMP-ES y COMP-EA no los llevan.
- **COMP-ES:** las dos hojas son archivos separados con el mismo folio; la constancia de negativa puede generarse sola.

---

## 12. Variables

### 12.1 Reutilizadas (sin cambios)
PATRON_RAZON_SOCIAL, REP_NOMBRE, REP_CARACTER, FIRMA_SELLO_EMPRESA, LUGAR_FIRMA, FECHA_FIRMA, DOC_FOLIO, DOC_FOLIO_TIPO, TRAB_NOMBRE, PUESTO, PERSONA_JEFATURA, PUESTO_CRITICO_SEGURIDAD, PUESTOS_CRITICOS_SEGURIDAD, INTRANET_NOMBRE, AVISO_CORREO_DATOS, DATOS_SENSIBLES_ACCESO, BAJA_FECHA, EXP_ORIGEN (opción «Prueba de alcohol y drogas», registrada por Axia RH el 21/12/2026), EXP_FECHA_CONOCIMIENTO_JEFATURA, ANIOS_CONSERVACION_DISCIPLINARIOS, COMPLIANCE_CC_CARACTER (opción nueva «Servicio médico», S2), LINEA_ESTADO, PLANTILLA_NUM. (v1.1) De Axia RH: PUESTOS_PRUEBA_DIARIA_ALCOHOL y RIT_ALCOHOL_DEPOSITADO. De Axia NOMs, solo lectura: MATRIZ_EXAMENES_PUESTO, NOM030_EM_PERIODICIDAD_PUESTO, CENTRO_MEDICINA_MODALIDAD, CENTRO_MEDICINA_SUBTIPO, CENTRO_MEDICINA_PROVEEDOR, CENTRO_MEDICINA_MEDICO y CENTRO_MEDICINA_CONTRATO.

### 12.2 Del corte (VIII), ya pedidas en PL-7
COMPLIANCE_POLITICA_ADICCIONES, COMPLIANCE_EM_VERSION, COMPLIANCE_EM_FECHA, COMPLIANCE_EM_REVISION_MESES, COMPLIANCE_EM_EGRESO, COMPLIANCE_EM_EVENTOS_ALCOHOL, COMPLIANCE_SERVICIO_MEDICO_NOMBRE, COMPLIANCE_SERVICIO_MEDICO_CONTACTO, COMPLIANCE_LABORATORIO_NOMBRE, COMPLIANCE_AD_ALEATORIAS_PERIODICIDAD, COMPLIANCE_AD_ALEATORIAS_PORCENTAJE, COMPLIANCE_AD_DIAS_CONFIRMACION, COMPLIANCE_AD_DIAS_CONTRAANALISIS, COMPLIANCE_AD_SORTEO, COMPLIANCE_ES_*, COMPLIANCE_EA_*.

### 12.3 Nuevas de esta especificación (se piden a Axia Plataforma)

| Variable | Nivel | Tipo | Validación |
|---|---|---|---|
| COMPLIANCE_SERVICIO_MEDICO_TIPO | Configuración propia, por centro | Personal propio · Proveedor privado · Institución pública | Obligatoria; con Axia NOMs se precarga de CENTRO_MEDICINA_MODALIDAD y CENTRO_MEDICINA_SUBTIPO (9.2); activa la carta COMP-CC salvo Institución pública (S2) |
| COMPLIANCE_AD_DIAS_AVISO_SORTEO | Configuración propia | Entero, días hábiles; 5 por omisión, de 1 a 10 | Aviso del día de pruebas a RH autorizado (S3) |
| COMPLIANCE_EM_ACUSE | Evento, por persona y versión | Fecha y hora; versión; (v1.5) tipo: Firma · Constancia de negativa | Una por persona, versión y tipo; «Constancia de negativa» exige dos testigos y el archivo en Axia RH (v1.5) |
| COMPLIANCE_EM_ACUSE_VIGENTE | Calculada, por persona | Sí/No | 5.1 |
| COMPLIANCE_EM_APARTADOS_CAMBIADOS | Evento, por versión | Lista de apartados | La llena el sistema al comparar versiones |
| COMPLIANCE_EM_REVISION_FECHA | Configuración propia (empresa) | Fecha | ≤ hoy |
| COMPLIANCE_EM_PERIODICIDAD | Configuración propia, por puesto | Meses (entero de 1 a 36) o «Sin examen periódico» | Precarga de NOM030_EM_PERIODICIDAD_PUESTO (9.2); la define el servicio médico; V19; sin valor, alerta a Consultoría AEXIS (13, pendiente 4) |
| COMPLIANCE_EM_EXAMEN_TIPO, _ESTADO, _FECHA_PROGRAMADA, _FECHA_PRACTICA, _MOTIVO | Evento, por examen | Catálogos de 2.2 y 4.2; fechas; texto (solo específico por dudas) | V10 |
| COMPLIANCE_EM_APTITUD_VIGENTE | Calculada, por persona | Apto · Apto con restricciones · No apto temporal · No apto para el puesto · Revaloración vencida · Sin constancia | 5.2 |
| COMPLIANCE_AD_PRUEBA_FOLIO, _MOTIVO, _ESTADO, _FECHA_TOMA, _PUESTO_CRITICO, _ES_FOLIO, _SORTEO | Evento, por prueba | Folio; Aleatoria · Sospecha razonable · Accidente o incidente grave · (v1.1) Antes de iniciar el servicio; catálogo 4.1; fecha y hora; Sí/No (marca a la fecha); referencias | V15 a V18 |
| COMPLIANCE_AD_CONTRAANALISIS_FECHA_LIMITE, _SOLICITUD, _RESULTADO | Evento, por prueba | Fecha calculada (5.3); fecha; categoría | 2.5 bis |
| COMPLIANCE_AD_DIA_RETIRO_PAGO | Evento, por prueba | Pagado · Pendiente · Sin pago | 5.4 |
| COMPLIANCE_SERVICIO_MEDICO_VARIOS (v1.5) | Calculada, empresa | Sí/No | 11.3 |
| COMPLIANCE_ES_URGENCIA_HORA, COMPLIANCE_ES_CONSUMO, COMPLIANCE_ES_RECIBIO, COMPLIANCE_ES_RECIBIO_FECHA_HORA (v1.5) | Evento, por COMP-ES | Hora (opcional); No se observaron · Sí; nombre; fecha y hora | V20 |
| COMPLIANCE_ES_NEGATIVA_TIPO, _ALCANCE, _FECHA_HORA, _LUGAR, _EXPLICO, _MEDIDA, _LEVANTO, _JUSTIFICADA (v1.5) | Evento, por negativa | Catálogo de exámenes y pruebas; No aceptó · No firmó la autorización; fecha y hora; texto; nombre; Siguió trabajando · Funciones no críticas · Separada con goce de salario · Retiro por seguridad; nombre; Sí/No con motivo | 2.6; V14 y V22 |
| COMPLIANCE_ES_TESTIGO_1_PUESTO, COMPLIANCE_ES_TESTIGO_2_PUESTO (v1.5) | Evento, por negativa | Texto | Se precargan del organigrama |
| COMPLIANCE_EA_FOLIO, COMPLIANCE_EA_FECHA_PRACTICA (v1.5) | Evento, por constancia | Folio COMP-EA; fecha, copia de COMPLIANCE_EM_EXAMEN_FECHA_PRACTICA o de COMPLIANCE_AD_PRUEBA_FECHA_TOMA | FECHA_PRACTICA ≤ COMPLIANCE_EA_FECHA |
| COMPLIANCE_AD_CONFIRMACION_FORMA (v1.1) | Evento, por prueba | Laboratorio · Segunda prueba en aire espirado · Sangre | Las dos últimas, solo alcohol y RIT_ALCOHOL_DEPOSITADO = Sí |

---

## 13. Puntos propios de la especificación

### 13.1 Resueltos por el usuario el 16/12/2026

| # | Punto | Decisión | Dónde se aplica |
|---|---|---|---|
| S1 | ¿Quién captura COMP-EA? | **El servicio médico la emite y firma, pero no tiene acceso a la plataforma.** RH autorizado la captura y carga el escaneo del formato | Convenciones; 2.2 y 2.5; V4, V6 y V9; sección 10. Riesgo que se cuida: que RH reciba más datos de los permitidos (RIT, art. 61). Por eso solo se carga el formato COMP-EA y nunca el reporte del proveedor (V6) |
| S2 | Carta compromiso del servicio médico | **Sí cuando es privado o propio; no cuando es una institución pública** | 2.1, paso 2; COMPLIANCE_SERVICIO_MEDICO_TIPO; CMP-EM-03 |
| S3 | Día del sorteo | **El día se avisa con anticipación a RH autorizado** para preparar al servicio médico y al laboratorio; **las personas seleccionadas** solo se conocen el día de la prueba, al inicio de la jornada | 2.3; COMPLIANCE_AD_DIAS_AVISO_SORTEO; sección 7 |
| S4 | Captura de COMP-ES | Jefatura o RH en la plataforma, o RH desde el papel firmado; sin bloqueo por el curso, solo advertencia | 2.4; 9.3 |
| S5 | Fecha de conocimiento para la conducta 34 | La fecha de la confirmación; con signos, la de la observación | 2.7. Axia RH debe confirmarlo (sección 14) |

**Sobre S3.** Si lo que se busca es que también las personas trabajadoras sepan el día, el riesgo es concreto: en las pruebas de drogas en orina, unos días sin consumo bastan para que muchas sustancias ya no se detecten, y el aviso permite además preparar o alterar la muestra. La prueba aleatoria pierde su efecto disuasivo y su valor como evidencia de la conducta 34. La v0.2 aplica la lectura que conserva ese efecto: RH sabe el día y lo prepara, y la persona se entera el mismo día. Si el usuario quiere avisar también a las personas, conviene hacerlo solo para la prueba de alcohol, que no se ve afectada por el aviso de días antes.

### 13.2 S6, prueba diaria de alcohol antes de la jornada (choferes y puestos similares)

**Resuelto por el usuario el 16/12/2026: se pide a Axia RH el supuesto (encargo RH-14), con la propuesta de abajo.** Hasta que Axia RH lo incorpore, la plataforma no ofrece la prueba diaria.

**(v1.1) Atendido por Axia RH el 21/12/2026** (RIT, art. 60.1 d, 60.2 y 60.3), con una precisión del usuario del mismo día: la prueba es «antes de iniciar el servicio, una vez registrada la entrada», no «antes de iniciar la jornada», y su tiempo se paga. El texto está en COMP-EM v1.1. **S7 (usuario, 21/12/2026):** la prueba queda solo en la política, sin función en la plataforma (2.5 ter). Lo que sigue, incluido el diseño en la plataforma, se conserva como antecedente.

**No está contemplada hoy.** El RIT, art. 60.1, solo permite pruebas en tres casos: aleatorias en puestos críticos, sospecha razonable y después de un accidente. Una prueba diaria a todas las personas de un puesto no es aleatoria, y COMP-EM no puede agregar un supuesto que el RIT no prevé (art. 4). Además, el art. 60.2 exige que la practique personal médico o un laboratorio, algo poco práctico cada mañana.

**Propuesta aprobada:** encargo RH-14 a Axia RH para agregar al art. 60.1 un cuarto supuesto. Diría, en esencia: «(d) antes de iniciar la jornada, solo prueba de alcohol en aire espirado, en los puestos que la Empresa determine por su riesgo, como la conducción de vehículos: {{PUESTOS_PRUEBA_DIARIA_ALCOHOL}}». La aplicaría personal capacitado con un equipo calibrado, aunque no sea personal médico. Si el resultado es positivo, la persona no inicia la jornada y se sigue el art. 60.3 (confirmación y retiro). Diseño en la plataforma: atributo de puesto nuevo en el organigrama (lo decide Axia RH); registro diario solo como «Sin alcohol» o «No inicia jornada», sin cifras. Las cifras quedan con quien aplica la prueba y los positivos siguen la ruta de 2.5. Después, una versión 1.1 de COMP-EM con el apartado correspondiente.

**Por verificar:** para choferes del autotransporte federal pueden existir exámenes propios de la autoridad de transporte (medicina preventiva en el transporte). No lo cotejé; si aplica a algún cliente, se suma y no se sustituye.

Textos de 11.2: aprobados por el usuario el 16/12/2026.

Otros pendientes (no bloquean):
1. (v1.5) Resuelto: LFT, arts. 47, 134 y 135, cotejados el 25/12/2026.
2. (v1.1) Resuelto: RH-10 atendido por Axia RH el 21/12/2026; 8.4 ampliado en COMP-EM v1.1, con efectos desde el depósito del RIT.
3. Reglamento de la LFPDPPP (C8).
4. Sin periodicidad capturada para un puesto: el sistema no inventa un valor; alerta a Consultoría AEXIS hasta que se capture.

---

## 14. Encargos que derivan de esta especificación (los escribe el Cerebro)

- **Axia Plataforma:** (a) generación del formato COMP-EA en blanco con los datos de la persona y carga de su escaneo con la confirmación de V6; (b) variables nuevas de 12.3; (c) rechazo de adjuntos clínicos (V6, TXT-EM-SINCLINICO) y diccionario de términos de V7 y V13; (d) sorteo de 2.3 con aviso del día a RH autorizado y selección oculta hasta ese día (S3). Complementa PL-7 a PL-10.
- **Axia RH:** (a) opción «Prueba de alcohol y drogas» en EXP_ORIGEN y recepción de COMP-ES y COMP-EA como adjuntos; (b) estado del día de retiro en asistencia y nómina (5.4); (c) eventos de fin de incapacidad o ausencia por salud, cambio de puesto y baja hacia esta línea; (d) confirmar S5 (fecha de conocimiento de la conducta 34); (e) RH-14 (S6, aprobado por el usuario el 16/12/2026): cuarto supuesto del art. 60.1 (prueba diaria de alcohol antes de la jornada en puestos determinados) y atributo de puesto en el organigrama. Complementa RH-10 a RH-12.
- **Axia NOMs:** precarga de COMPLIANCE_EM_PERIODICIDAD (complementa el encargo del 15/12/2026). *(v1.1)* El aviso de accidente INC-1 se pide a **Axia RH**, no a Axia NOMs; ya lo entrega (permisos y licencias v2.0).
- **Axia CYA:** el curso de COMP-EM se repite en versión nueva solo si COMPLIANCE_EM_APARTADOS_CAMBIADOS incluye 6 a 10; reporte por persona del curso de sospecha razonable.
- **Esta línea (Nota de Cerebro):** carácter «Servicio médico» en COMP-CC (S2), solo para servicio médico propio o privado: confidencialidad, uso exclusivo del formato COMP-EA y ninguna entrega de datos clínicos a la Empresa.

---

## 15. Choques con lo ya especificado

| # | Choque | Propuesta |
|---|---|---|
| 15.1 | RIT, art. 60.3: confirmación de alcohol solo en laboratorio (C7) | (v1.1) **Resuelto** en el RIT (RH-10, 21/12/2026). Mientras RIT_ALCOHOL_DEPOSITADO = No, el servicio médico solo puede capturar la categoría de alcohol con confirmación de laboratorio; el sistema avisa a Consultoría AEXIS al publicar COMP-EM |
| 15.2 | RIT, art. 60.3: RH recibe el resultado «positivo o negativo»; COMP-EA reporta «Negativo o justificado por prescripción médica» | Más favorable (art. 4); aviso a Axia RH en RH-11 |
| 15.3 | Aviso de privacidad sin base expresa para datos de salud (C8) | (v1.1) **Resuelto** en el aviso de privacidad (RH-11, 21/12/2026; paquete de contratación, cambio 29), que conserva el consentimiento expreso. COMP-EA no se emite sin la firma de la persona en la constancia del servicio médico, que el servicio médico confirma con una casilla al registrar la toma o el examen |
| 15.5 | Tabla de conservación de Axia RH, fila 19: cubre el dictamen y el resultado, no COMP-ES ni el sorteo | Se extiende por 5.5; confirmar con Axia RH al registrar la tabla |

---

## 16. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Se intenta generar COMP-EM sin contacto del servicio médico en un centro | Bloqueo V1 |
| 2 | Empresa sin puestos críticos | No hay sorteos; 7.1 no se imprime; V2 no exige laboratorio hasta la primera prueba |
| 3 | 40 personas en puestos críticos, sorteo mensual, 25 % | 1 persona por sorteo (40 × 25 / 100 / 12 = 0.83, redondeo hacia arriba); RH conoce el día 5 días hábiles antes; la persona seleccionada se conoce al inicio de la jornada de ese día |
| 4 | Persona seleccionada de vacaciones registradas ese día | No entra al universo |
| 5 | Jefatura intenta crear una prueba «Aleatoria» a mano | No existe la opción (V15) |
| 6 | COMP-ES con un solo documentante | Bloqueo V12 |
| 7 | COMP-ES firmado por dos subordinados de la persona señalada, que es jefatura | Bloqueo V12 |
| 8 | Descripción de COMP-ES: «estaba drogado» | Advertencia V13; no bloquea si hay 30 caracteres y signos marcados |
| 9 | Toma el lunes 11/01/2027, sin resultado | Alerta roja el lunes 18/01/2027 (5 días hábiles, semana de lunes a viernes) |
| 10 | Prueba con preliminar positivo en puesto no crítico, sin signos | RH ve «En proceso» y luego la categoría; con positivo, no hay propuesta de expediente; tarea de valoración y TXT-EM-AYUDA en el portal |
| 11 | Positivo confirmado en puesto crítico, publicado el martes 19/01/2027 | Fecha límite de contraanálisis jueves 21/01/2027; propuesta de expediente por 34 con fecha de conocimiento 19/01/2027 (S5) |
| 12 | Contraanálisis negativo contra confirmación positiva | Resultado final «Negativo o justificado»; la propuesta por 34 se descarta; retiro de funciones críticas termina |
| 13 | Positivo con prescripción avisada | RH ve «Negativo o justificado por prescripción médica»; aptitud «Apto con restricciones» si aplica |
| 14 | Negativa con signos y luego el Comité no acredita la 50 | Día de retiro pasa de Pendiente a Pagado (5.4) |
| 15 | Separación de un día por preliminar positivo sin signos en puesto crítico | Día Pagado siempre |
| 16 | Restricción «no operar montacargas por diabetes» | Rechazo V7 con TXT-EM-RESTRICCION |
| 17 | Intento de adjuntar resultados de laboratorio a COMP-EA | No existe la opción (V6) |
| 18 | Jefatura consulta a una persona de su equipo | Ve «Apto con restricciones: no trabajar en alturas»; no ve tipo, fecha ni resultado |
| 19 | Fin de incapacidad registrado en Axia RH | Tarea «Por valorar» a RH autorizado; registra lo que decida el servicio médico, sin motivo |
| 26 | Servicio médico del IMSS u otra institución pública | No se pide COMP-CC; CMP-EM-03 en verde con V1 y V2 |
| 27 | RH intenta cargar como COMP-EA un reporte del laboratorio con valores | No se puede sin la confirmación de V6; la ayuda indica pedir el formato |
| 20 | Baja con COMPLIANCE_EM_EGRESO = Sí | TXT-EM-EGRESO en el portal; si la persona no responde, no pasa nada |
| 21 | «No apto para el puesto» | Aviso TXT-EM-NOAPTO; ninguna propuesta disciplinaria ni de terminación |
| 22 | Intento de crear una prueba desde un folio del canal | No existe la opción (V17) |
| 23 | Accidente con 6 personas en el área, 2 intervinieron | Solo se pueden seleccionar con confirmación individual (V16) |
| 24 | Versión nueva que solo cambia el nombre del laboratorio | Acuses siguen vigentes (apartado 1, fuera de 6 a 10); se publica la versión |
| 25 | COMP-EM publicada | COMPLIANCE_POLITICA_ADICCIONES = Sí; el programa de la NOM-030 imprime la remisión; Arial; sin marca AEXIS ni Axia |
| 28 (v1.1) | Chofer con puesto de prueba diaria; RIT_ALCOHOL_DEPOSITADO = No | COMP-EM se imprime sin 7.3 bis; con Sí, se imprime y no aparece ninguna pantalla ni aviso |
| 31 (v1.1) | La Empresa hizo la prueba diaria por su cuenta: positiva a las 06:05 y confirmada en aire por el médico a las 06:25; RH la captura a mano con la COMP-EA | Confirmación válida (20 minutos); propuesta por 34 con fecha de conocimiento de ese día; TXT-EM-POSITIVO-AIRE |
| 32 (v1.1) | Segunda prueba en aire a las 06:45 | No se admite como confirmación (40 minutos); se pide sangre o laboratorio; sin ella, «Sin resultado válido» y día pagado |
| 35 (v1.1) | Puesto con NOM030_EM_PERIODICIDAD_PUESTO = 12; el servicio médico captura 24 | Advertencia TXT-EM-PERIODICIDAD; se guarda si se confirma |
| 36 (v1.1) | INC-1 con tres personas señaladas; solo una operaba el equipo | Se eligen una por una; el sistema no muestra la lesión ni la incapacidad |
| 37 (v1.5) | Una persona se niega a firmar el acuse de la v1.2; RH registra la constancia con dos testigos | Acuse vigente = Sí desde esa fecha; sin propuesta de expediente |
| 38 (v1.5) | Acepta la prueba aleatoria, pero no firma la autorización | No se practica; TXT-EM-FIRMA; constancia de negativa con ese alcance; RH valora el motivo |
| 39 (v1.5) | Chofer (puesto crítico) se niega a la prueba aleatoria, sin signos | Funciones no críticas o separación pagada; propuesta por 33 si no se justifica |
| 40 (v1.5) | Persona de oficina se niega a un examen periódico | Sigue trabajando; constancia de negativa; propuesta por 33 si no se justifica |
| 41 (v1.5) | Se opone al médico designado y da sus razones | No es negativa; tarea a RH para designar otro |
| 42 (v1.5) | Persona inconsciente después de un golpe | Atención médica; no se ordena la prueba |
| 43 (v1.5) | Turno nocturno con una sola persona con mando y nadie de RH | No hay COMP-ES ni prueba; separación pagada si hay riesgo |
| 44 (v1.5) | «No apto temporal» sin incapacidad ni tareas compatibles, diez días | Salario completo |
| 45 (v1.5) | Dos centros con servicios médicos distintos | COMP-EM con la tabla de 1.5; COMP-EA con el del centro |
| 46 (v1.5) | Empresa sin puestos críticos ni laboratorio capturado | 1.4 sin espacios en blanco |
| 47 (v1.5) | COMP-ES sobre la única persona de Recursos Humanos | Va al canal; no aparece en las listas de RH |
| 48 (v1.5) | COMP-EA de una prueba con preliminar positivo, antes de la confirmación | «No apto temporal», nueva valoración «Al recibir el resultado»; sin bloque de resultado |

---

## 17. Qué puede cambiar cada cliente (tabla de marcas; aprobada el 22/12/2026)

Rige `Cambios del cliente a las políticas - Regla común.md`. COMP-EM entra al primer grupo (opciones, agregar, cambiar y quitar). COMP-EA y COMP-ES, solo opciones. El motivo completa la frase «Este punto no se puede cambiar porque…». Las letras después del guion dividen un numeral en frases.

Es la política con menos margen: trata datos de salud y aplica casi por completo la Ley y el Reglamento. La Empresa la adapta con sus opciones y con reglas propias que den más a la persona.

| Clave | Contenido | Marca | Motivo en pantalla, variable o nota |
|---|---|---|---|
| EM-1.1 a EM-1.3 | Objeto, alcance y propósito | Fijo | explican cómo se relaciona esta política con el Reglamento |
| EM-1.4-a | Servicio médico y laboratorio | Con opciones | COMPLIANCE_SERVICIO_MEDICO_NOMBRE y COMPLIANCE_LABORATORIO_NOMBRE |
| EM-1.5 (v1.5) | Servicio médico por centro | Con opciones | COMPLIANCE_SERVICIO_MEDICO_NOMBRE y _CONTACTO de cada centro |
| EM-1.4-b | Sustancias | Fijo | de esta definición depende qué se puede analizar |
| EM-1.4-c | Puestos críticos para la seguridad | Con opciones | PUESTO_CRITICO_SEGURIDAD, en el organigrama. La lista debe coincidir con la del Reglamento depositado |
| EM-2.1 a EM-2.4 | Autonomía del servicio médico y confidencialidad | Fijo | protege datos de salud |
| EM-3.1-a | Exámenes de ingreso, periódicos, de retorno y específicos | Fijo | aplica el Reglamento y evita exámenes sin justificación. La frecuencia la fija el servicio médico |
| EM-3.1-b | Examen de egreso | Con opciones | COMPLIANCE_EM_EGRESO |
| EM-3.2-a | Los exámenes cuentan como tiempo de trabajo | Fijo | es un derecho de la persona |
| EM-3.2-b | Anticipación del aviso | **Modificable** | Se puede fijar un número de días. No procede quitar el aviso. La plataforma avisa al programar; cumplir los días corresponde a Recursos Humanos |
| EM-3.3 a EM-3.5 (v1.5) | Resultados, oposición al médico y autorización firmada | Fijo | son derechos de la persona |
| EM-4 | Lo que nunca se solicita | Fijo | evita una discriminación y protege datos de salud. Pedir un certificado de no embarazo lo prohíbe la Ley |
| EM-5.1, EM-5.2 | Constancia de aptitud y sus efectos | Fijo | protege datos de salud y evita una discriminación |
| EM-6.1-a | Embriaguez, drogas y consumo en el trabajo | Fijo | la Ley lo prohíbe |
| EM-6.1-b | Eventos de la Empresa con alcohol | Con opciones | COMPLIANCE_EM_EVENTOS_ALCOHOL |
| EM-6.2-a | Aviso de medicamentos al servicio médico | Fijo | la Ley lo pide y protege datos de salud |
| EM-6.2-b | Contacto del servicio médico | Con opciones | COMPLIANCE_SERVICIO_MEDICO_CONTACTO |
| EM-6.3 | Vida privada | Fijo | la Empresa no interviene en la vida privada |
| EM-7.1-a | Pruebas aleatorias solo en puestos críticos y al azar | Fijo | el Reglamento las limita a esos puestos y la plataforma hace el sorteo |
| EM-7.1-b | Cada cuánto y a cuántas personas | Con opciones | COMPLIANCE_AD_ALEATORIAS_PERIODICIDAD y _PORCENTAJE (10 a 100) |
| EM-7.5 (v1.5) | Urgencia médica | Fijo | protege la vida y la salud |
| EM-7.2 a EM-7.4 | Sospecha, accidente y denuncias | Fijo | fuera de esos casos la prueba podría impugnarse |
| EM-7.3 bis | Prueba diaria de alcohol | Fijo | sale del Reglamento depositado. Los puestos se cambian ahí |
| EM-8.1 a EM-8.3 | Quién y cómo aplica la prueba | Fijo | sin ese procedimiento el resultado no sirve como prueba |
| EM-8.4-a | Confirmación | Fijo | el Reglamento la exige |
| EM-8.4-b | Días para confirmar | Con opciones | COMPLIANCE_AD_DIAS_CONFIRMACION (1 a 10) |
| EM-8.5-a | Contraanálisis a cargo de la Empresa | Fijo | es la defensa de la persona frente al resultado |
| EM-8.5-b | Días para pedirlo | Con opciones | COMPLIANCE_AD_DIAS_CONTRAANALISIS (1 a 5) |
| EM-9.1 a EM-9.4 | Resultados y efectos | Fijo | aplican el Reglamento y protegen el salario |
| EM-10.1 a EM-10.4 (v1.5) | Negativa a presentarse o a firmar | Fijo | aplica el Reglamento y la Ley pide autorización por escrito |
| EM-11.1, EM-11.2 | Pedir ayuda | Fijo | protege a quien reconoce un problema de salud |
| EM-11.3 | Prevención de adicciones | **Modificable** | Se pueden describir las acciones propias. Quitarlo no elimina la obligación del programa de seguridad y salud |
| EM-12.1 a EM-12.4 | Datos de salud | Fijo | lo pide la ley de datos personales |
| EM-13.1, EM-13.2 | Cumplimiento | Fijo | las faltas solo se regulan en el Reglamento |
| EM-13.3 (v1.5) | Denuncia | Fijo | es un derecho de la persona |
| EM-14.1-a | Capacitación al ingreso y con cambios relevantes | **Modificable** | Se puede agregar una repetición. Quitarla procede con advertencia. Se avisa a Axia CYA |
| EM-14.1-b | Capacitación de las jefaturas | Fijo | una sospecha mal documentada puede invalidar la prueba |
| EM-14.2 | Publicación y firma | Fijo | sin la firma, o la constancia de quien se negó, la política no se puede exigir |
| EM-14.3-a | Cada cuánto se revisa | Con opciones | COMPLIANCE_EM_REVISION_MESES (6 a 24) |
| EM-14.3-b | Otras causas de revisión | Fijo | la política debe coincidir con la ley y con quien practica los exámenes |

No hay numerales con parámetro: los modificables no tienen efecto en el sistema.

**Notas para el generador.**
- Remisiones internas (v1.5): 1.4 y 6.2 → 1.5; 3.5 y 8.2 → 10.4; 5.2 b → 5.2 c; 7.5 → 7.2; 10.2 → 9.2 a; 10.3 → 3.4 y 7.5; 10.4 → 10.2; 14.2 → 6 a 10. Las anteriores: 2.2 → 5, 9 y 7.3 bis; 6.1 y 13.2 → 6.2; 6.2 → 5; 8.2 → 6.2 y 7.3 bis; 8.1, 9.1 y 9.2 → 7.3 bis; 9.3 → 11; 10.1 → 7; 10.2 → 9.2; 13.2 → 11.1. La de 9.3 usa 11.1 y 11.2, que son fijos: quitar EM-11.3 no la afecta.
- Una regla propia no puede crear un caso nuevo de prueba, un examen distinto ni un destinatario nuevo de resultados: contradice el Reglamento (pregunta 2) o usa datos de salud (pregunta 6).
- **Firma nueva** (5.1): si cambian los apartados 6 a 10, y siempre que la regla nueva imponga una obligación.
- El apartado final «Reglas propias de la Empresa» va después del 14 y antes de la firma.

**Peticiones de prueba.**

| Petición | Resultado |
|---|---|
| «Avisar los exámenes con cinco días» | Procede (EM-3.2-b) |
| «Pruebas aleatorias a todo el personal» | No procede (EM-7.1-a): el Reglamento las limita a puestos críticos. Alternativa: revisar si otros puestos cumplen la definición de puesto crítico |
| «Que un positivo sea despido inmediato» | No procede (EM-9.4): la medida depende de los hechos y del procedimiento del Reglamento |
| «Que RH reciba el resultado completo del laboratorio» | No procede (EM-2.2): son datos de salud que la Empresa no necesita |
| «Pedir prueba de embarazo en puestos con químicos» | No procede (EM-4). Alternativa: el servicio médico orienta de forma confidencial y se protege a quien avise su embarazo |
| «Ofrecer un chequeo médico anual gratuito» | Procede como regla propia, voluntario y con resultados solo para la persona |
| «Que quien no firme la autorización presente la prueba de todos modos» (v1.5) | No procede (EM-10.4): sin autorización, el resultado puede impugnarse |
| «Que el costo del contraanálisis lo pague quien lo pide» | No procede (EM-8.5-a) |

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué texto activa |
|---|---|---|---|---|
| COMPLIANCE_EM_ACUSE, COMPLIANCE_EM_ACUSE_VIGENTE | Evento / calculada (persona) | Fecha y versión / Sí-No | 5.1 | Ninguno impreso; CMP-EM-02 |
| COMPLIANCE_EM_APARTADOS_CAMBIADOS | Evento (versión) | Lista | Calculada | Ninguno; 5.1 y Axia CYA |
| COMPLIANCE_EM_REVISION_FECHA | Configuración propia (empresa) | Fecha | ≤ hoy | CMP-EM-08 |
| COMPLIANCE_EM_PERIODICIDAD | Configuración propia (puesto) | Meses o «Sin examen periódico» | 1 a 36 | Exámenes periódicos; CMP-EM-05 |
| COMPLIANCE_EM_EXAMEN_* | Evento (examen) | Catálogos, fechas, motivo | V10 | TXT-EM-CITA, TXT-EM-EGRESO |
| COMPLIANCE_EM_APTITUD_VIGENTE | Calculada (persona) | Catálogo | 5.2 | Vista de jefatura; alertas |
| COMPLIANCE_AD_PRUEBA_* | Evento (prueba) | Folio, motivo, estado, fechas, marcas | V15 a V18 | TXT-EM-SORTEO, TXT-EM-POSITIVO; 2.7 |
| COMPLIANCE_AD_CONTRAANALISIS_* | Evento (prueba) | Fechas, categoría | 5.3 | TXT-EM-POSITIVO |
| COMPLIANCE_AD_DIA_RETIRO_PAGO | Evento (prueba) | Pagado · Pendiente · Sin pago | 5.4 | Asistencia y nómina de Axia RH |
| COMPLIANCE_SERVICIO_MEDICO_TIPO | Configuración propia (centro) | Catálogo | Obligatoria | COMP-CC (S2); CMP-EM-03 |
| COMPLIANCE_AD_DIAS_AVISO_SORTEO | Configuración propia (empresa) | Entero | 1 a 10 | Aviso del día de pruebas (7) |
| COMPLIANCE_SERVICIO_MEDICO_VARIOS (v1.5) | Calculada (empresa) | Sí/No | 11.3 | COMP-EM 1.4, 1.5 y 6.2 |
| COMPLIANCE_ES_NEGATIVA_* (v1.5) | Evento (negativa) | 12.3 | V14 y V22 | COMP-ES, constancia de negativa; TXT-EM-FIRMA |
| COMPLIANCE_ES_URGENCIA_HORA, _CONSUMO, _RECIBIO, _RECIBIO_FECHA_HORA, _TESTIGO_1_PUESTO y _TESTIGO_2_PUESTO (v1.5) | Evento (COMP-ES) | 12.3 | V20 | COMP-ES, 2, 3, 8 y testigos |
| COMPLIANCE_EA_FOLIO, COMPLIANCE_EA_FECHA_PRACTICA (v1.5) | Evento (constancia) | 12.3 | 12.3 | COMP-EA, encabezado y tabla |
| COMPLIANCE_AD_CONFIRMACION_FORMA (v1.1) | Evento (prueba) | Catálogo | 2.5, paso 4 | TXT-EM-POSITIVO-AIRE |
| RIT_ALCOHOL_DEPOSITADO, PUESTOS_PRUEBA_DIARIA_ALCOHOL (v1.1; de Axia RH) | Sistema | Sí/No; lista | Depósito del RIT | COMP-EM 2.2, 7.3 bis, 8.1 a 8.5, 9.1 y 9.2 d); COMP-EA, motivo |
