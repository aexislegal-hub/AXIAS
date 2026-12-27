# AXIA RH — MÓDULO 9: ANÁLISIS DE JORNADA Y VISOR DE PRE-NÓMINA

Especificación para programación · Versión 1.10 · 27/12/2026 (días que se pagan completos por seguridad o salud, horario temporal sin esperar la firma, traslados REPSE y avisos de cambio del sistema de registro; en la 1.9, del 25/12/2026, horas de cada día en la consulta mensual de la NOM-037; en la 1.8, del 23/12/2026, horario autorizado, emergencia que no se pudo avisar antes y pregunta de consulta al importar un rol; en la 1.7, del 22/12/2026, entrada recorrida sin mover la salida, vista previa y tope diario de la orden de tiempo extra, y viaje autorizado; en la 1.6, del mismo día, entrada recorrida por descanso, aviso de descanso corto y gastos de viaje; en la 1.5, del mismo día, recomendación del registro electrónico según el total de la Empresa, en las tres etapas; en la 1.3, del mismo día, obligatoriedad del registro electrónico por centro de trabajo; sobre la 1.2 del 21/12/2026: tipo de cada día en casa, ventana de registro y disposiciones de la STPS; sobre la 1.1 del 21/11/2026)
Fuente: decisiones del usuario del 20/11/2026 en la conversación del módulo 9; «AXIARH - Registro de decisiones» (secciones 2, 4.1, 4.4, 4.9, 4.10, 4.14, 5.0 y 5.4, actualizado al 21/11/2026); «Axia RH - Mapa del PMV» (encargos del 21/11/2026); especificaciones del RIT v1.4, permisos v1.6 a v1.9, vacaciones v1.0 a v1.3, módulo 4 v1.4 y v1.5, módulo 5 v1.0 y módulos 6 y 8 v1.0; LFT compilada por la Cámara de Diputados (última reforma DOF 14-05-2026).

**Aprobación final del usuario: 21/12/2026.** Comprende todo el documento, incluidas las notas y los cambios que dicen «aprobación provisional».

> **Nota de Cerebro (03/12/2026, primera corrida de los módulos 6 a 11; aprobado por el usuario, registro 4.15).** **Configuración del checador con archivo de ejemplo** (sustituye la pantalla en la que RH escribía el encabezado de cada columna). 1. En «Dispositivos del checador», RH da nombre al dispositivo y sube un archivo de ejemplo exportado de su reloj (CSV o XLSX). 2. El sistema detecta el formato (un renglón por marcaje o un renglón por día) y propone qué columna es cada dato, como la carga masiva de colaboradores: número de la persona en el checador, fecha, hora (o fecha y hora juntas), tipo de marca, dispositivo, modo de verificación, CURP y número de empleado. Muestra las primeras 10 filas ya interpretadas. 3. RH confirma o corrige con listas desplegables; los datos opcionales pueden quedar «No viene en el archivo». Si falta un dato obligatorio (número en el checador y fecha y hora), no se guarda y se resalta. 4. Se guarda como `CHECADOR_MAPEO` del dispositivo; las cargas siguientes lo usan solas y solo vuelven a preguntar si el archivo trae columnas distintas. 5. Las columnas de ubicación se ignoran (2.1). 6. **Etiquetas en lenguaje común:** la pantalla no muestra nombres de variables, números de sección ni claves de incidencias (por ejemplo, «Número de la persona en el checador» en lugar de «CHECADOR_ID»; sin «(2.1)» ni «(PN-18 y PN-16)»). La lógica de importación (2.2 a 2.6) no cambia.

> **Nota de Cerebro (05/12/2026, decisión del usuario; negativa a firmar y decisión 30 de Axia Plataforma).** Ningún documento se envía al correo personal de la Persona Trabajadora. Con negativa a firmar, los dos testigos firman como hasta ahora; el sistema pone el documento a disposición en su portal (`DOC_PUESTA_DISPOSICION`) y al correo personal solo se envía un aviso, sin el documento ni adjuntos («Tiene un documento nuevo en su portal»). Las variables de fecha de envío conservan su nombre y guardan la fecha y hora de la puesta a disposición. No aplica a los documentos de la baja (módulo 4), que conservan su forma de entrega. Cambios: 7.1 (resumen del periodo: queda en «Mis registros»; al correo solo el aviso) y 7.2 (respuesta a la aclaración en el portal; al correo solo el aviso). 7.3 no cambia: ya era solo un aviso.

> **Nota de Cerebro (07/12/2026, encargo de Axia Plataforma: tabla única de conservación).** Las marcas, la ubicación de cada registro, las aclaraciones y las correcciones siguen con `REGISTRO_CONSERVACION_ANIOS` desde la baja. La **prenómina validada** de cada periodo (días trabajados, faltas, tiempo extra, prima dominical, descansos y festivos laborados) y su exportación se conservan como documentación de nómina: `PAGO_CONSERVACION_ANIOS` (5) desde el cierre fiscal del ejercicio del periodo (LSS 15, fr. II; CFF 30). Por eso la prenómina validada debe poder leerse sola, sin las marcas. Detalle en `parametros/conservacion-axia-rh.md`, filas 12 y 13.

> **Nota de Cerebro (09/12/2026, encargo de Axia NOMs del 07/12/2026, NOM-037).** Consulta para Axia NOMs, en solo lectura, por persona y mes calendario: días laborables esperados, días en casa pactados (`TELE_DIAS` de su versión) y días con registro de origen remoto (pactados o no). Axia NOMs calcula con ella `NOM037_TELETRABAJO_DE_HECHO`. Solo modo Conectado. No cambia la lógica del módulo. **(25/12/2026)** Cada día laborable esperado lleva también sus horas (3.1, «Consulta mensual de la NOM-037»).

> **Nota de Cerebro (19/12/2026, encargo RH-13 de Axia Compliance y su complemento del 19/12/2026, y disposiciones de la STPS del registro electrónico de la jornada, DOF 16/12/2026; aplicados sin consulta por instrucción del usuario, aprobación provisional).** Cambios en el cuerpo, marcados «(19/12/2026)»: **(1) Ventana de registro (4.1):** con `RIT_VENTANA_REGISTRO` = Sí en la fecha del registro, una marca de entrada dentro de los minutos de la ventana antes de la hora de entrada pactada (incluida la del acuerdo de horario flexible, COMP-TS parte C) se computa desde esa hora, y una de salida dentro de los minutos posteriores a la hora de salida pactada, hasta esa hora, salvo `TE_ORDEN` que cubra ese tiempo. Los minutos son los de la versión depositada del RIT. Las marcas originales se conservan. **(2) «Registro fuera de la ventana» (subtipo de PN-09, 5):** marca de entrada anterior a la ventana o de salida posterior a ella, sin `TE_ORDEN`; con Axia Compliance activa y modo Conectado, la Plataforma pregunta a la persona (COMP-RJ 5, `COMPLIANCE_RJ_CONFIRMACION`), agrupado por periodo (ER3 de Axia Compliance). No se crea la pregunta con `TE_ORDEN`, con PN-05 o PN-07 ese día, ni para personas con `REGISTRO_JORNADA_EXENTO` = Sí; una pregunta se anula si después se carga una orden previa válida o el día se reclasifica como PN-05 o PN-07. Con «No», RH puede corregir con tipo «permanencia sin labor acreditada» y la respuesta como soporte (7.3); con «Sí» o sin respuesta, sigue PN-09 y se paga. Desde `COMPLIANCE_RJ_REGISTROS_EXPEDIENTE` respuestas «No» en 30 días naturales, con COMP-RJ acusada, expediente sugerido por la conducta 21; antes, recordatorio no disciplinario (lo calcula Axia Compliance). Con `RIT_VENTANA_REGISTRO` = No la ventana mide 0. **(3) Personas exentas:** desde la fecha de efectos de `REGISTRO_JORNADA_EXENTO` = Sí no se generan PN-01 a PN-04 ni la pregunta de (2); si registran por su cuenta, sus marcas se muestran y el tiempo extra sigue 4.2. **(4) Plazo de aclaración (7.1, 7.2; C11):** fecha límite por registro = la mayor entre la fecha del registro + `PLAZO_ACLARACION_STPS_DIAS` días hábiles (parámetro legal, 15; Disposición Sexta) y el cierre del periodo + `DIAS_ACLARACION_REGISTRO` días hábiles. Un registro no queda «Conforme» antes de su fecha límite, aunque el periodo ya esté exportado; una aclaración procedente posterior genera ajuste (8.3). **(5) Disposiciones de la STPS (11 y 16):** exportación para la autoridad con los datos de la Disposición Cuarta, en JSON o CSV y en PDF; registro manual y medio alterno con la fecha y hora en que se generó el registro, además de la de captura (Séptima, VI); indicador de obligatoriedad por tamaño (transitorio segundo). Fuente: `axia-compliance/especificaciones/Política de registro de jornada - Especificación para programación.md` (v1.0) y dof.gob.mx, nota 5807804, leída el 19/12/2026.

> **Nota de Cerebro (21/12/2026, encargos de Axia Compliance del 16 y 17/12/2026 y de Axia CYA del 19/12/2026; aplicados sin consulta por instrucción del usuario, aprobación provisional).** Cambios en el cuerpo, marcados «(21/12/2026)»: **(1) Capas de la jornada esperada (3.1, puntos 10 a 12)** con Axia Compliance activa: horario flexible, cambios de lugar por día y medidas de la Empresa. **(2) Registro remoto sin autorización:** alerta «PN-16-R», sin bloquear el registro ni descontar tiempo. **(3) Día de retiro** por un posible estado de alcohol o drogas: tres estados de pago (3.1, punto 13). **(4) Consulta de la NOM-037** (nota del 09/12/2026): cada día remoto o en casa se entrega con su tipo; las medidas de la Empresa, el regreso urgente y la suspensión no cuentan como días en casa. **(5) Capacitación del registro (RJ-1):** evento al cambiar el sistema de registro y consulta de obligatoriedad a una fecha (16, punto 8). Sin Axia Compliance, (1) a (3) no operan. `REGISTRO_JORNADA_EXENTO` y `PUESTO_EXPUESTO_INTEGRIDAD` conservan sus nombres.

## Cambios de la versión 1.10 respecto de la 1.9 (27/12/2026)

Encargos RH-42, RH-45, RH-47 a RH-50 y RH-52 de Axia Compliance; aplicados sin consulta por instrucción del usuario, posteriores a su aprobación final. No cambia el cálculo del tiempo extra. Sin Axia Compliance activa, solo operan los cambios 6 y 7.

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 3.1, punto 10; 18 | El horario temporal rige desde que se autoriza, aunque falte la firma. Con banda, la salida más tardía no puede cambiar el tipo de jornada. Reserva en los roles que se publican. Casos 50 y 51 |
| 2 | 3.1, punto 13; 5; 18 | Días que se pagan completos: retiro por fatiga, persona no apta sin tareas compatibles y esperas por la vestimenta o la protección. Casos 52 a 54 |
| 3 | 3.1, punto 15; 4.1, punto 4; 18 | Personal REPSE: el viaje entre la Empresa y un cliente, o entre clientes, que prolonga la jornada sigue el RIT, art. 9, numeral 4. Caso 55 |
| 4 | 3.4 | No se ofrece un descanso menor si hubo aviso de fatiga en la jornada que termina |
| 5 | 5 (PN-09-V); 18 | Una orden «Siniestro» capturada después anula la pregunta a la persona. Caso 56 |
| 6 | 5 (PN-01) | Persona detenida: no es falta injustificada |
| 7 | 7.3 | Modo Solo archivo: respuesta escrita y firmada como soporte de «permanencia sin labor acreditada» |
| 8 | 10 | Cambios de `REGISTRO_BIOMETRICO` y de `REPSE_EMPRESA` se avisan a Axia Compliance |

## Cambios de la versión 1.9 respecto de la 1.8 (25/12/2026)

Encargo de Axia NOMs del 25/12/2026; aplicado sin consulta por instrucción del usuario, posterior a su aprobación final. No cambia el cálculo de la jornada, del tiempo extra ni del salario. Sin variables nuevas.

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 3.1, al final; 15; 18 | La consulta mensual de la NOM-037 entrega cada día laborable esperado con su tipo y sus horas pactadas. Casos 47 a 49 |

## Cambios de la versión 1.8 respecto de la 1.7 (23/12/2026)

Encargos RH-34 y RH-36 de Axia Compliance; aplicados sin consulta por instrucción del usuario, posteriores a su aprobación final. No cambia el cálculo del tiempo extra ni del salario. Sin Axia Compliance activa, ninguno de estos cambios opera.

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 3.1, punto 10; 14.2; 18 | **Corrige la 1.6:** el horario temporal se muestra como «Horario autorizado». Prevalece sobre el flexible en sus fechas, puede durar hasta 90 días naturales y puede registrarse al día siguiente de su inicio. Caso 34 corregido; 41 a 43 nuevos |
| 2 | 3.1, punto 6; 18 | Una emergencia que no se pudo avisar antes protege desde la hora del hecho. Caso 44 |
| 3 | 3.5 (nueva); 9; 18 | Pregunta «¿Ya se consultó?» al importar un rol con un turno que el área no usaba. Avisa, no bloquea. Casos 45 y 46 |
| 4 | 10 | Un cambio de `REGISTRO_GEOLOC` se avisa a Axia Compliance |

## Cambios de la versión 1.7 respecto de la 1.6 (22/12/2026)

Encargos RH-29 a RH-31 de Axia Compliance; aplicados sin consulta por instrucción del usuario, posteriores a su aprobación final. Ningún texto aprobado cambia. El cambio 3 opera también sin Axia Compliance; los demás, solo con esa línea activa.

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 3.1, punto 14; 9; 14.2; 18 | **Corrige la 1.6:** la entrada recorrida ya no permite recorrer la salida del día. El día se paga completo y no se repone. Estados, tope de 60 minutos y caso en que la hora nueva alcanza la salida. Casos 29 y 30 corregidos; 35 y 36 nuevos |
| 2 | 3.4 | Vista previa de la orden, textos aprobados, «Decidir después», quien conduce y clasificación del descanso real |
| 3 | 4.2; 14.2; 18 | `TE_ORDEN`: momento de la orden y tope diario. No se guarda una orden que rebase el máximo del día, salvo Siniestro. Casos 37 y 38 |
| 4 | 3.1, punto 15 (nuevo; el anterior 15 pasa a 16); 9; 14.2; 18 | Capa «viaje autorizado». Casos 39 y 40 |
| 5 | 10 | Horario y ausencia Sí/No para Axia Compliance (vehículos) |

## Cambios de la versión 1.6 respecto de la 1.5 (22/12/2026)

Encargos RH-20, RH-22, RH-23 y RH-26 de Axia Compliance; aplicados sin consulta por instrucción del usuario, posteriores a su aprobación final. No cambia el cálculo del tiempo extra ni del salario. Sin Axia Compliance activa, ninguno de estos cambios opera.

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 3.1, punto 14 | Capa nueva: entrada recorrida por descanso (`JORNADA_ENTRADA_RECORRIDA`) |
| 2 | 3.4 (nueva); 9 | Aviso de descanso corto al capturar `TE_ORDEN` o `ROL_PERIODO`; avisa, no bloquea |
| 3 | 4.1, punto 4 | Trayecto de viaje como pasajero, fuera de la jornada |
| 4 | 8.1 | Renglón informativo de gastos de viaje, para el CFDI de nómina |
| 5 | 8.1 | Los descuentos por multa de tránsito o por gastos de viaje solo se exportan con acuerdo firmado |
| 6 | 14.2; 18 | Variable nueva y casos 28 a 32 |
| 7 | 3.1, puntos 6 y 10; 14.2; 18 | Horario flexible en COMP-TS, horario temporal por emergencia familiar y ausencia por emergencia sin falta ni retardo automáticos; casos 33 y 34 |

## Cambios de las versiones 1.4 y 1.5 respecto de la 1.3 (22/12/2026)

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 16, punto 7 | Aviso de recomendación según el total de la Empresa. La 1.4 solo cubría 251 personas o más; la 1.5 cubre las tres etapas, con `REGISTRO_ELECTRONICO_RECOMENDADO_FECHA` en lugar de `REGISTRO_ELECTRONICO_RECOMENDADO` |
| 2 | 18 | Caso 26 con el aviso y caso 27 nuevo |

## Cambios de la versión 1.3 respecto de la 1.2 (22/12/2026)

Decisión del usuario: el tamaño que fija la fecha del registro electrónico se cuenta por centro de trabajo. No cambia ningún cálculo de jornada ni de pago.

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 13 | La tabla de obligatoriedad se aplica a cada centro |
| 2 | 16, punto 7 | La configuración muestra la fecha de cada centro con `CENTRO_PLANTILLA_NUM`; ya no una sola fecha con `PLANTILLA_NUM` |
| 3 | 16, punto 8 | La consulta para Axia CYA responde por centro |
| 4 | 16, punto 9 | El conteo deja de estar pendiente; queda su sustento y su riesgo |
| 5 | 18 | Caso de prueba 25 ajustado y caso 26 nuevo |

## Cambios de la versión 1.2 respecto de la 1.1 (21/12/2026)

Reúne las notas de Cerebro del 19 y del 21/12/2026, que ya están en el cuerpo. Las del 03 al 09/12/2026 ya venían con la 1.1. Si la 1.1 ya está cargada, aplicar solo esta tabla.

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 3.1, puntos 9 a 12 | Tipo de cada día en casa: pactado, ocasional, intercambio, regreso urgente o temporal, suspensión y medida de la Empresa. La consulta mensual de la NOM-037 entrega cada día con su tipo |
| 2 | 3.1, punto 10 | Horario flexible, con banda de entrada o por desplazamiento del rol |
| 3 | 3.1, punto 13; 9 | Día de retiro por seguridad, con pago pendiente de resultado |
| 4 | 5; 9 | PN-16-R, registro remoto sin autorización: alerta, sin bloquear ni descontar |
| 5 | 4.1; 5; 7.3 | Ventana de registro y PN-09-V, registro fuera de la ventana. Personas exentas de registrar (`REGISTRO_JORNADA_EXENTO`) |
| 6 | 7.1; 7.2; 13 | Fecha límite de aclaración por registro (`PLAZO_ACLARACION_STPS_DIAS`) |
| 7 | 11; 13; 16 | Disposiciones de la STPS del registro electrónico (DOF 16/12/2026): datos y formatos para la autoridad, obligatoriedad por tamaño y capacitación en el sistema de registro |
| 8 | 8.1 | El descuento de Infonavit no se reduce por faltas, permisos sin goce ni incapacidades |
| 9 | 14.2; 18 | Variables nuevas y casos de prueba 20 a 25 |

## Cambios respecto de la versión 1.0 (encargos 3, 4 y 5 del mapa, 21/11/2026)

La 1.0 no se ha corrido en el software. Si ya se cargó, basta aplicar esta tabla; ante cualquier duda rige el texto completo.

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 4.5; 8.1; 17; 18 | **Sin descuento del descanso proporcional** (decisión del usuario del 21/11/2026, registro 4.10 y 4.14; sustituye la decisión 5 del 20/11). La falta confirmada y el día sin goce descuentan solo el salario de su propio día. Se elimina la fórmula del art. 72 y el renglón «Descanso proporcional (art. 72)» de la salida a nómina. Caso 6: $480.00 |
| 2 | 5 (PN-18); 14.2; 15 | `BIOMETRICO_CONSENTIMIENTO` se renombra **`BIOMETRICO_JORNADA_CONSENT`** (nombre fijado por Cerebro); se quita «confirmar el nombre con el kit». Es distinta de `BIOMETRICO_FIRMA_CONSENT` |
| 3 | 6.2; 8.4 (nueva); 9; 10; 18 | **Personas con baja.** Desde que se registra la baja, la persona no se exporta en ninguna exportación posterior y todos sus conceptos variables no exportados quedan como «Revisar en el finiquito», fuera de la salida a nómina. Evita el doble pago, porque el módulo 4 precarga esos conceptos en el finiquito y no avisa a este módulo (decisión del usuario en el módulo 4). Caso 19 nuevo |

**Alcance.** Un solo motor de análisis de jornada cuya pantalla de resultados es el visor de pre-nómina. Importa el archivo del reloj checador del cliente, arma la jornada esperada de cada persona y día, compara, clasifica incidencias, permite a RH resolverlas con soporte, entrega a nómina cantidades e importes brutos estimados por concepto y conserva la evidencia. **No** timbra, **no** calcula ISR ni cuotas del IMSS y **no** captura ausencias: la fuente única de ausencias justificadas es el módulo de permisos (eventos) y el módulo de vacaciones (VAC-1). La app de registro del colaborador es fase 2.

**Partes provisionales.** Las disposiciones generales de la STPS del art. 132, fr. XXXIV LFT (vigencia 1/01/2027) no estaban publicadas al cierre de esta versión. Lo que depende de ellas se marca **[DEPENDE STPS]** (sección 16). (19/12/2026) Ya se publicaron (DOF 16/12/2026): ver la sección 16 y la nota de Cerebro del 19/12/2026; las marcas [DEPENDE STPS] que quedan se leen con esa sección.

---

## 0. Convenciones

- Variables `{{MAYÚSCULAS_CON_GUION_BAJO}}`; condiciones `[SI …] … [FIN SI]`; las marcas nunca se imprimen.
- Términos fijos: «la Empresa» y «la Persona Trabajadora».
- Niveles: **E** empresa · **O** organigrama o puesto · **K** catálogo de jornadas · **A** alta · **V** evento (pantallas de este módulo) · **S** calculada · **B** bitácora · **X** solo consultoría (global).
- Reglas de pantalla de todo el sistema (registro 5.0): campos faltantes resaltados; tablas con botones visibles de guardar y quitar; sin candados por fecha; guardar nunca se bloquea; opciones sin valor por omisión cuando la Ley no lo fija; concordancia de número; Arial; PDF con la impresión del navegador (Nota de Cerebro, 22/11/2026: rige la impresión del navegador; ver el registro, sección 3.).
- **Días hábiles para la aclaración (art. 13 del RIT):** los días laborables del centro de trabajo, según el turno de la persona (art. 5 del RIT), sin los días de descanso obligatorio. No se usa aquí el calendario del módulo 4.
- Ninguna cifra que cambia por reforma se fija en código ni en textos: vive en `TE_LIMITES` y en `JORNADA_MAXIMA` (tabla global con vigencia y aprobación, mecánica del módulo 4, 5.3).
- Montos en MXN con dos decimales; horas en minutos enteros internamente y en horas con dos decimales en pantalla.

---

## 1. Arquitectura

### 1.1 Modos (`PRENOMINA_MODO`, E)

| Modo | Fuentes | Qué alimenta |
| --- | --- | --- |
| **Conectado** | Versión de condiciones de la persona (módulo 5), incluida la reasignación temporal MOD-5; catálogo de jornadas; rol (opcional); eventos del módulo de permisos; VAC-1; órdenes de tiempo extra (`TE_ORDEN`); calendario de días de descanso obligatorio; `SALARIO_PERSONA`; créditos y descuentos del alta | Alertas de faltas y de patrón del módulo de permisos; `AGUINALDO_COMPUTA` (faltas confirmadas); días computables de PTU; tiempo extra pendiente del módulo 4; claves para el cotejo del módulo 6 |
| **Solo archivo** | Horarios capturados o importados para ese corte | Nada. Lo que RH clasifica queda en el corte |

- Una empresa opera en un solo modo; no se mezclan en el mismo periodo. El cambio de modo aplica desde el periodo siguiente.
- El modo «Solo archivo» se ofrece **solo a clientes de Axia RH** (decisión del 20/11/2026); no es un servicio para terceros. Uso típico: empresa cuyo organigrama, altas o eventos aún no están cargados.
- En «Solo archivo» toda ausencia queda «por confirmar»; nunca se califica como falta injustificada. Los resultados llevan la leyenda «Diagnóstico del archivo del reloj checador; no sustituye el registro de jornada de la Empresa».

### 1.2 Unidades

- **Periodo de pago:** el de la periodicidad del puesto en la versión de la persona (semanal o quincenal). El visor trabaja por empresa y periodo.
- **Semana de cómputo:** inicia en `SEMANA_INICIO` (E, sin valor por omisión). Los límites semanales (jornada máxima, tiempo extra, descanso) se calculan por semana de cómputo, aunque el periodo de pago sea quincenal.
- **Día de jornada:** el día del turno, no el del calendario. Un turno nocturno que cruza la medianoche pertenece al día en que inicia.

---

## 2. Importación

### 2.1 Formatos aceptados

| Formato | Contenido mínimo | Opcional |
| --- | --- | --- |
| Un renglón por marcaje (CSV o XLSX) | `CHECADOR_ID`, fecha, hora | Tipo (entrada, salida, inicio de reposo, fin de reposo), dispositivo, modo de verificación (biométrico, PIN, tarjeta, manual, remoto), CURP, `NUM_EMPLEADO` |
| Un renglón por día (CSV o XLSX) | `CHECADOR_ID`, fecha, entrada, salida | Inicio y fin de reposo, más pares de entrada y salida, dispositivo, modo de verificación, CURP, `NUM_EMPLEADO` |

- Mapeo de columnas guardado por empresa y dispositivo (`CHECADOR_MAPEO`). Sin mapeo no se importa. (03/12/2026) El mapeo se arma con un archivo de ejemplo (nota de Cerebro al inicio).
- Se aceptan varios archivos por periodo (varios dispositivos o centros).
- Sin integración directa ni API con el checador en el PMV.
- Las columnas de ubicación, si existen, se descartan al importar en los días en casa (cláusula 6.5b del contrato) y no se guardan.

### 2.2 Identificación de la persona

1. `CHECADOR_ID` (A) es obligatorio para ligar marcas.
2. Si el renglón trae CURP o `NUM_EMPLEADO`, el sistema verifica que coincidan con la persona del `CHECADOR_ID`; si no coinciden, el renglón va a PN-06.
3. Un `CHECADOR_ID` sin persona, o una marca anterior al alta o posterior a la baja, va a PN-06 y se excluye hasta conciliar.

### 2.3 Integridad

- El archivo original se conserva sin cambios, con su hash SHA-256 (`PRENOMINA_ARCHIVO_HASH`), usuario, fecha y hora de carga. El mismo hash en el mismo periodo se rechaza como duplicado.
- Las marcas importadas nunca se sobrescriben. Las correcciones van en una capa aparte (sección 7.3).
- **Errores de archivo** (formato, mapeo, fechas fuera del periodo en su totalidad): bloquean la importación de ese archivo. **Errores de renglón:** se excluyen, se listan en un reporte descargable y no detienen a las demás personas.

### 2.4 Depuración y asignación

1. **Duplicados:** marcas de la misma persona separadas por menos de `CHECADOR_DUPLICADO_MIN` minutos (E, por omisión 2) se tratan como una; se conserva la primera y las demás quedan en la bitácora como «duplicada».
2. **Asignación al turno:** cada marca se asigna al turno cuya ventana la contiene: de la entrada pactada menos `CHECADOR_VENTANA_HORAS` (E, por omisión 4) a la salida pactada más `CHECADOR_VENTANA_HORAS`. Una marca fuera de toda ventana en un día sin turno se asigna al día calendario y se analiza como trabajo en día de descanso o festivo.
3. **Marcas sin tipo:** dentro del turno, en orden cronológico, se alternan entrada y salida; si `CHECADOR_REGISTRA_COMIDA` = Sí, los pares intermedios son reposos. Un número impar de marcas genera PN-02.
4. **Traslados REPSE (art. 9 del RIT):** con `REPSE_EMPRESA` = Sí y varias llegadas y salidas en el día, el tiempo entre una salida y la siguiente llegada es jornada, salvo que el par esté marcado como reposo.
5. **Zona horaria:** las horas se interpretan con `CENTRO_ZONA_HORARIA` del centro de la persona.

### 2.5 Versiones

- Volver a importar un periodo genera una versión nueva (`PRENOMINA_VERSION`); la anterior queda en el historial.
- Antes de «Exportado», la versión nueva sustituye el cálculo del periodo.
- Después de «Exportado», las diferencias entre versiones se registran como ajustes del periodo siguiente (sección 8.3).

### 2.6 Frecuencia

- Al menos una importación por periodo de pago; se recomienda semanal.
- Alerta a RH «Periodo sin importación» si faltan 2 días hábiles para el día de pago y el periodo no tiene archivo.
- Motivo (no se imprime): el plazo de 30 días del art. 83 del RIT corre desde que la jefatura conoce la falta.

---

## 3. Jornada esperada por persona y día

### 3.1 Construcción (modo Conectado)

En este orden; cada capa sustituye a la anterior para el día:

1. **Turno de la versión de condiciones** de la persona (módulo 5, `JORNADA_ID`) vigente en la fecha.
2. **Reasignación temporal MOD-5** con horario distinto, en sus fechas.
3. **Rol** (archivo opcional, `ROL_PERIODO`): persona, fecha y turno o «descanso». Prevalece sobre el turno base para puestos con varios turnos o descanso rotativo.
4. **Descanso rotativo sin rol:** la persona labora `DIAS_TRABAJO_SEMANA` días por semana de cómputo; los días laborados en exceso, empezando por el último de la semana, se tratan como descanso laborado (PN-13).
5. **Días de descanso obligatorio** (art. 74 LFT, calendario de días inhábiles del módulo 4, incluida la jornada electoral).
6. **Eventos del módulo de permisos** (todas las familias) y **VAC-1**: el día pasa a «ausencia justificada» del tipo correspondiente, con o sin goce. La incapacidad prevalece. (22/12/2026, RH-26 e) Una solicitud nacida de un aviso de emergencia familiar cuenta desde el aviso: mientras corre el plazo de comprobación no se generan PN-01, PN-03 ni PN-04 por ese tiempo (especificación de permisos, 3.5). (23/12/2026, RH-34 d) Con «No pudo avisar antes», cuenta desde la hora del hecho; si las marcas ya estaban clasificadas, se reclasifican.
7. **Lactancia (B1):** con `LACTANCIA_MODALIDAD` = Reducción, la jornada esperada baja una hora en el horario de `LACTANCIA_HORARIO`; con Reposos, hasta 60 minutos de reposo registrados al día no se descuentan del tiempo laborado.
8. **Suspensión disciplinaria** (FD-3 del RIT, fechas de suspensión) y **fin de temporada** (módulo 4): ausencia esperada sin goce; no es falta.
9. **Días en casa** (`TELE_DIAS` de la versión): el día se marca «en casa»; se espera registro de origen remoto, sin ubicación.
10. (21/12/2026) **Horario flexible** (COMP-TS, parte C, vigente en la fecha; los firmados en COMP-HS, parte C, valen hasta su fecha de término; 22/12/2026, RH-26 d): sustituye la entrada y la salida del turno, sin cambiar su duración.
    - Sin banda: rige la hora de entrada y de salida autorizada, con `TOLERANCIA_MIN`.
    - Con banda de entrada (`COMPLIANCE_HIB_FLEX_BANDA_MIN`): el retardo cuenta desde el fin de la banda más `TOLERANCIA_MIN`; la salida esperada es la entrada real más la duración de la jornada con su descanso. La ventana de registro se mide desde el inicio de la banda y hasta esa salida esperada.
    - (22/12/2026) Con `COMPLIANCE_TS_TIPO` = Horario temporal (emergencia familiar, COMP-TF 3.4 y 3.7), se aplica igual, en sus fechas. Este módulo recibe solo el horario, nunca la causa.
    - (23/12/2026, RH-34 c) **Se muestra como «Horario autorizado»,** nunca como «Horario temporal», en toda vista, alerta, resumen y archivo exportado: junto con la duración, ese nombre puede delatar un caso de violencia familiar. La jefatura ve «Horario autorizado por Recursos Humanos», con horas y fechas, en cualquier horario que ella no decidió, sea flexible o temporal; no ve `COMPLIANCE_TS_TIPO` ni un filtro por tipo.
    - (23/12/2026, RH-34 c) Si un horario temporal coincide con uno flexible, rige el temporal en sus fechas y después continúa el flexible, sin cambiar su fecha de término. Un horario temporal atendido por RH puede durar hasta 90 días naturales; el tope lo valida Axia Compliance.
    - (23/12/2026, RH-36 f) RH registra el horario pedido por la vía directa a más tardar el día natural siguiente. Si llega con una fecha de inicio ya transcurrida, se reclasifican las marcas de esos días conforme al horario autorizado y se cierran las alertas que ya no correspondan; si el periodo ya se exportó, ajuste (8.3).
    - (27/12/2026, RH-47 d) **El horario temporal rige desde que se autoriza,** aunque falte la firma de la persona.
    - (27/12/2026, RH-47 d) Con banda de entrada, la salida más tardía que la banda permite no puede cambiar el tipo de jornada; se valida con esa salida, no solo con la habitual.
    - (27/12/2026, RH-47 d) Los horarios «Autorizado por Recursos Humanos» no se imprimen en roles, tableros ni listas que se publiquen a otras personas. Esas salidas omiten las horas de todas las personas con un horario así, sea flexible o temporal, sin decir por qué.
    - Con rol o descanso rotativo: se guarda como desplazamiento en minutos y se aplica al turno de cada día, no como hora fija.
    - La jornada resultante no puede cambiar el tipo de jornada ni rebasar los máximos de 3.3; si lo haría, alerta a RH y rige el turno sin desplazar.
11. (21/12/2026) **Cambios de lugar por día**, cada uno con su tipo: *día ocasional* en casa (`COMPLIANCE_HIB_OCASIONAL`); *intercambio* (`COMPLIANCE_HIB_INTERCAMBIO`: un día pasa a presencial y otro de la misma semana a casa); *regreso urgente* (`COMPLIANCE_HIB_URGENTE`), *regreso temporal* de MOD-2 (`MOD_DIAS_CASA_TEMPORAL`) y *suspensión* (`COMPLIANCE_HIB_SUSPENSION`): los días pactados pasan a presenciales en sus fechas. Los días en casa esperan registro remoto, sin ubicación.
12. (21/12/2026) **Medida de la Empresa por causa ajena** (`COMPLIANCE_HIB_MEDIDA_EMPRESA`): quien confirmó que trabaja desde casa, día en casa; quien no tiene condiciones, «a disposición»: no es falta, no espera registro y se paga completo. Prevalece sobre 9 a 11. No sustituye una ausencia justificada (punto 6).
13. (21/12/2026) **Día de retiro por seguridad** (`COMPLIANCE_ES_RETIRO`): Axia Compliance escribe el estado Pagado · Pendiente · Sin pago. Pendiente no es falta: el día se exporta sin descuento y con la leyenda «Pago pendiente de resultado». Solo pasa a Sin pago cuando el expediente disciplinario se resuelve con la conducta acreditada. Si el periodo ya se exportó, el importe se recupera como pago en exceso en los periodos siguientes (8.3), con aviso previo a la persona y dentro de los límites del art. 110, fr. I, LFT. Pagado cierra sin movimiento. A los 45 días naturales en Pendiente, alerta a RH.
    - (27/12/2026) **Otros días que se pagan completos.** No generan PN-01, PN-03 ni PN-04, no cuentan para las conductas 23, 24 o 44, no son permiso sin goce y no se descuentan. Una incapacidad u otra ausencia justificada (punto 6) prevalece.
      - **Retiro con pago por fatiga (RH-48 c; COMP-PF 5.4).** Cuando la Empresa retira a la persona y no hay otra tarea segura. Llega Sí/No y la hora, sin el motivo. Si es la persona quien prefiere irse, es un permiso (especificación de permisos).
      - **Persona no apta temporalmente o con restricciones (RH-42 d; COMP-EM 5.2).** Sin tareas compatibles, sin incapacidad y sin enfermedad contagiosa: «a disposición», como en el punto 12. No se muestra la causa.
      - **Vestimenta y protección (RH-52 d; COMP-VS 6.2, 9.1 y 10.3).** El tiempo en que la persona espera la prenda de seguridad, trabaja en otra tarea por su vestimenta o no entra con un cliente por un ajuste autorizado.
14. (22/12/2026, RH-20 b; corregido por RH-31 a, decisión EF1 del usuario) **Entrada recorrida por descanso** (`JORNADA_ENTRADA_RECORRIDA`; COMP-PF 3.2 y 3.4), por persona y día laborable. Última capa que cambia el horario, después del horario flexible.
    - La jefatura captura la hora en que la persona salió o saldrá de la jornada anterior. El sistema propone la entrada nueva: esa hora + `COMPLIANCE_PF_HORAS_DESCANSO`. La jefatura puede poner una hora posterior, hasta 60 minutos después de la propuesta; para más tiempo, permiso. Al guardarla, la persona recibe el aviso (estado Comunicada).
    - **Solo cambia la entrada; la salida del día se mantiene en su hora.** La jornada esperada baja en los minutos recorridos, el día se paga completo y no se repone. El retardo y la ventana de registro se miden desde la hora nueva; no hay PN-03 antes de ella más `TOLERANCIA_MIN`, y los minutos recorridos no generan PN-04.
    - Lo que se trabaje después de la hora de salida es tiempo extra, sin compensarlo con los minutos recorridos, y necesita `TE_ORDEN`. Una marca anterior a la hora nueva sigue las reglas de la ventana de registro y de PN-09-V: lo laborado se paga.
    - **Si la hora nueva es igual o posterior a la salida,** ese día no se esperan marcas: se paga completo, no es falta y no usa vacaciones ni permisos.
    - Al importar las marcas, el sistema propone la hora real de salida de la jornada **anterior** y RH la confirma, de una en una o en grupo (Confirmada o Corregida). **La corrección de RH nunca genera un retardo hacia atrás:** vale la hora que se comunicó a la persona. Se puede anular solo antes de la hora nueva y con aviso a la persona (Anulada).
    - No sustituye una ausencia justificada ni un descanso. Si se captura después de la entrada original, evita el retardo, pero nunca quita tiempo ya registrado.
15. (22/12/2026, RH-30 a) **Viaje autorizado** (COMP-VC en estado Autorizado o En viaje; solo con `COMPLIANCE_VT_ACTIVA` = Sí), por persona y día, desde la salida hasta el regreso. Llega con fechas, horas y lugar. No cambia el horario ni el pago: cambia desde dónde se registra y cómo se tratan las incidencias.
    - Se admite el registro desde cualquier lugar, sin PN-16-R.
    - PN-01 a PN-04 de esos días pasan a «Revisión de RH»: no sugieren expediente ni cuentan solas para una conducta (tampoco para `RETARDOS_FALTA_GRAVE` ni para el patrón de ausentismo). RH confirma el día trabajado, lo corrige con soporte o confirma la incidencia. PN-02 sigue deteniendo los conceptos variables hasta la corrección.
    - No sustituye una ausencia justificada, una suspensión ni un descanso. El trayecto como pasajero sigue la regla de 4.1, punto 4.
    - Los traslados de personal con `REPSE_APLICA` = Sí no son viaje: rige el registro de cada llegada y salida (RIT, art. 9). (27/12/2026, RH-50 c) Tampoco cuando el traslado entre la Empresa y un cliente, o entre clientes, se documenta con COMP-VC: si prolonga la jornada, sigue el numeral 4 de ese artículo.
    - Mientras el software no tenga esta capa, RH recibe la lista de días de viaje del periodo antes de validarlo.
16. **Antes del alta y después de la baja:** sin jornada esperada.

**Consulta mensual de la NOM-037 (25/12/2026, encargo de Axia NOMs).** En solo lectura, por persona y mes calendario; solo modo Conectado. Entrega cada día laborable esperado con su tipo (puntos 9 a 12) y sus **horas de jornada**:

- Son las horas pactadas para ese día, según el turno que le toca (puntos 1 a 4), con la misma regla de horas diarias de `HORAS_SEMANA`: horas efectivas, sin el reposo que no cuenta como jornada. Si el horario cambia de un día a otro, cada día lleva las suyas; no se promedia la semana.
- No las cambian el tiempo extra, los retardos, las salidas anticipadas, el horario flexible (que conserva la duración), la reducción por lactancia ni la entrada recorrida.
- Los descansos, los días de descanso obligatorio, las vacaciones, los permisos y las incapacidades no son días laborables esperados y no llevan horas. Tampoco un registro remoto hecho en uno de esos días.
- Axia NOMs suma las horas y calcula `NOM037_TELETRABAJO_DE_HECHO`; este módulo no calcula el porcentaje.

### 3.2 Modo Solo archivo

RH captura o importa los horarios del corte (persona, días, entrada, salida, reposo). No se leen eventos ni versiones.

### 3.3 Validaciones del catálogo que usa este módulo (encargo al catálogo de jornadas)

| Validación | Efecto |
| --- | --- |
| Horas diarias del turno ≤ máximo diario del art. 61 según su tipo (diurna, nocturna, mixta) | Bloqueo. Los topes diarios operan como máximos aunque la jornada se distribuya de común acuerdo (art. 58) |
| Horas semanales del turno ≤ `JORNADA_MAXIMA` del año | Bloqueo. Lectura literal: el mismo tope semanal para todo tipo de jornada, más el tope diario de cada tipo |
| Semana que incluye el 1 de enero | Tope prorrateado por días de cada año |

`JORNADA_MAXIMA` (X): 2026 48 · 2027 46 · 2028 44 · 2029 42 · 2030 40 horas, cada cambio el 1 de enero (transitorio segundo, DOF 01-05-2026).

### 3.4 Aviso de descanso corto (22/12/2026, RH-20 c)

Solo modo Conectado, con Axia Compliance activa y COMP-PF publicada.

- **Cuándo:** al capturar una `TE_ORDEN` y al importar o cambiar un `ROL_PERIODO`; en el rol, como lista de personas y fechas.
- **Cálculo:** descanso = inicio de la jornada siguiente − fin de la que termina. El inicio es el esperado (3.1). El fin es la marca de salida, si ya existe, o la salida esperada más las horas autorizadas de la orden. (RH-31 b) Una orden «Antes de la entrada» resta sus horas al inicio de esa jornada y revisa el descanso anterior. Los días de descanso, vacaciones y permisos entre dos jornadas cuentan como descanso.
- **A quién:** puestos de `COMPLIANCE_PF_PUESTOS`; puestos con `PUESTO_CRITICO_SEGURIDAD` = Sí; (RH-31 b) quien tenga `COMPLIANCE_VH_ROL` = Conduce; y cualquier persona con tiempo extra en la jornada que termina. No a personas con `REGISTRO_JORNADA_EXENTO` = Sí.
- **Vista previa de la orden (RH-31 b).** Antes de guardar una `TE_ORDEN`, la jefatura ve las horas trabajadas ese día, las horas extra de esa semana, el descanso que quedará (TXT-PF-ORDEN) y si la persona avisó fatiga ese día. Si la avisó, debe contestar «¿Es para una tarea de riesgo?»; con Sí se muestra TXT-PF-ORDEN-FATIGA.
- **Qué dice:** si el descanso es menor que `COMPLIANCE_PF_HORAS_DESCANSO`, TXT-PF-DESCANSO, con la entrada que lo completa. Los tres textos los mantiene Axia Compliance (especificación de fatiga, 12.2). Botones: «Recorrer la entrada» (3.1, punto 14), «Autorizar un descanso menor» (`COMPLIANCE_PF_EXCEPCION`, con los límites que fija Axia Compliance; (27/12/2026, RH-48 f) no se ofrece si en la jornada que termina hubo un aviso sobre la fatiga de esa persona) y «Decidir después», que deja a la jefatura una tarea que vence al inicio de la jornada siguiente.
- **Descanso real (RH-31 b).** Al clasificar cada importación, cada descanso queda como Completo · Con excepción (excepción válida y al menos 8 horas) · Incompleto. «Incompleto» no genera incidencia, sanción ni descuento a la persona; se entrega a Axia Compliance.
- **Avisa, no bloquea** la orden ni el rol. Con una orden de tipo Siniestro, el aviso se muestra al registrar la salida, porque el descanso se cuenta desde que termina.

### 3.5 Consulta antes de cambiar horarios (23/12/2026, RH-34 e)

Solo modo Conectado, con Axia Compliance activa y COMP-TF publicada.

- **Cuándo:** al importar o cambiar un `ROL_PERIODO` que asigna a un área un turno que no usó en los 60 días naturales anteriores. El plazo se ajusta en la configuración de la plataforma.
- **Qué pregunta:** «¿Ya se consultó?», una vez por área y no por persona. Respuestas: «Sí» (elige la consulta) · «Es urgente» · «Sigue las mismas reglas» · «Es por una reforma».
- **Avisa, no bloquea.** El rol se importa con cualquier respuesta. La respuesta, el usuario y la fecha quedan en la bitácora y pasan a Axia Compliance, que lleva la consulta (`COMPLIANCE_TF_CONSULTA`).
- **El rol de cada semana con turnos ya usados no pregunta nada:** se consultan las reglas del rol, no cada publicación (decisión ET1 del usuario).
- La consulta no sustituye el acuerdo de la persona. Si el cambio modifica lo pactado, sigue el módulo 5, que hace la misma pregunta al cambiar la jornada (su especificación, 3.1).

---

## 4. Reglas de cálculo

### 4.1 Tiempo laborado del día

1. **Inicio:** la marca de entrada, aunque sea anterior a la hora pactada (art. 9 del RIT). **Fin:** la marca de salida.
   - (19/12/2026, RH-13 c) **Ventana de registro:** con `RIT_VENTANA_REGISTRO` = Sí en la fecha del registro, una marca de entrada dentro de los minutos de la ventana de la versión depositada del RIT antes de la hora de entrada pactada del día (incluido el acuerdo de horario flexible) inicia el cómputo a esa hora; una marca de salida dentro de los minutos posteriores a la hora de salida pactada lo termina a esa hora. No aplica al tiempo cubierto por `TE_ORDEN`. La marca original se conserva y se muestra. Una marca fuera de la ventana se computa desde la marca y genera el subtipo «Registro fuera de la ventana» de PN-09 (5). Con `RIT_VENTANA_REGISTRO` = No, la ventana mide 0.
2. **Reposos:**
   - Con `CHECADOR_REGISTRA_COMIDA` = Sí: se descuenta el reposo registrado. Si es menor que 30 minutos en jornada continua, PN-15 (art. 63 LFT); si excede el pactado, PN-15 (conducta 4).
   - Con `CHECADOR_REGISTRA_COMIDA` = No: se presume el reposo pactado en el turno y se descuenta.
   - El sistema no evalúa en automático si la persona podía salir durante el reposo (decisión 29 del paquete).
3. Minuto a minuto; sin redondeo a la baja.
4. (22/12/2026, RH-23 f; decisión del usuario, VT3) **Viaje a otra localidad como pasajero, fuera de la jornada:** el trayecto no genera jornada ni tiempo extra y no espera registro. Conducir o trabajar en ese tiempo exige `TE_ORDEN`. Si aun así hay marcas, no se borran: siguen la regla de PN-09. Los traslados del personal REPSE durante la jornada son tiempo de trabajo (RIT, art. 9, numerales 3 y 4). (27/12/2026, RH-50 c) A esos traslados no se les aplica la regla del pasajero, aunque prolonguen la jornada: el excedente es tiempo extra (RIT, arts. 9, numeral 4, 17 y 18).

### 4.2 Tiempo extra

- **Cálculo diario (método neto):** tiempo extra del día = minutos laborados − minutos de la jornada esperada del día, si es positivo. Un retardo compensado con salida posterior no genera tiempo extra.
- En día de descanso o de descanso obligatorio laborado, el día se paga por PN-13 o PN-14; solo los minutos que excedan la jornada diaria pactada cuentan como tiempo extra.
- **Orden previa:** cada bloque de tiempo extra se cruza con `TE_ORDEN`.
  - Orden capturada antes del inicio del tiempo extra, dentro de las horas autorizadas: «con orden» (PN-08).
  - Sin orden, orden capturada después o minutos que excedan las horas autorizadas: «sin orden previa» (PN-09).
  - Orden de tipo «Siniestro» (art. 65 LFT; art. 19 del RIT): se paga sencillo (art. 67) y no cuenta para los límites.
  - (22/12/2026, RH-31 b) **Momento:** toda orden en día laborable dice «Antes de la entrada» o «Después de la salida». Solo cubre el tiempo de ese momento.
  - (22/12/2026, RH-31 b) **Tope diario al guardar.** El sistema no guarda una orden con la que, sumadas las demás del día, el tiempo extra rebase el máximo diario de `TE_LIMITES` o la jornada más el tiempo extra pasen de la suma por día de esa tabla. Mensaje: «Con esta orden, [persona] rebasaría el máximo de horas que permite la ley en un día. Puedes autorizar hasta [horas].» En un día de descanso o de descanso obligatorio solo cuentan como tiempo extra las horas que excedan la jornada diaria pactada. Excepciones: Siniestro, y la orden capturada después de iniciado el tiempo, que se guarda porque documenta lo ya laborado. Si la orden rebasa el límite semanal, avisa sin bloquear. Fundamento: art. 17 del RIT. Nada de esto cambia el pago: lo laborado se paga siempre (4.3, paso 4).

### 4.3 Clasificación doble y triple (`TE_LIMITES`, X)

| Año | Tope semanal con 100 % más | Máximo diario | Máximo de días | Excedente semanal con 200 % más | Ordinaria + extra por día |
| --- | --- | --- | --- | --- | --- |
| 2026 | 9 | 4 | 4 | 4 | 12 |
| 2027 | 9 | 4 | 4 | 4 | 12 |
| 2028 | 10 | 4 | 4 | 4 | 12 |
| 2029 | 11 | 4 | 4 | 4 | 12 |
| 2030 | 12 | 4 | 4 | 4 | 12 |

Fundamento: arts. 66 y 68 LFT y transitorio cuarto (DOF 01-05-2026). Que el máximo diario y el de días rijan junto con el tope gradual del transitorio es una lectura propia; por eso vive en la tabla.

Asignación por semana de cómputo, en orden cronológico de los días y, dentro del día, de los minutos:

1. Si la persona es menor de 18 años (edad de la CURP): todo el tiempo extra se paga con 200 % más desde el primer minuto (art. 178 LFT) y genera PN-11.
2. Si no: los minutos del día van a «doble» mientras (a) no se rebasen las horas del máximo diario en ese día, (b) el día sea uno de los primeros días con tiempo extra hasta el máximo de días y (c) quede tope semanal con 100 % más.
3. Lo que no cabe en «doble» va a «triple» hasta el excedente semanal con 200 % más.
4. Lo que rebase el excedente semanal, o los minutos de un día cuya suma de ordinaria y extra pase de 12 horas, se paga también como «triple» y genera PN-10 (alerta crítica). Nunca se deja de pagar lo laborado.
5. Semana que incluye el 1 de enero: se usa el menor de los topes semanales de los dos años.
6. Con orden o sin orden, la clasificación de pago es la misma.

### 4.4 Importes brutos estimados

- `TASA_HORA` = `SALARIO_PERSONA` ÷ horas diarias pactadas de la versión (horas semanales del turno ÷ días laborables del turno).
- Doble = `TASA_HORA` × 2 × horas · Triple = `TASA_HORA` × 3 × horas · Siniestro = `TASA_HORA` × horas.
- Prima dominical = `SALARIO_PERSONA` × `PRIMA_DOMINICAL_PCT` ÷ 100 por domingo laborado (art. 71).
- Descanso laborado (art. 73) y festivo laborado (art. 75) = `SALARIO_PERSONA` × 2, adicional al salario del día.
- Menores de 18 en domingo o día de descanso obligatorio: salario conforme a los arts. 73 y 75 (art. 178), además de la prima dominical en domingo (interpretación; ver sección 17).
- Las tasas (100 %, 200 %, mínimo de la prima dominical) viven en `TE_LIMITES` y en la tabla de parámetros; el código no las fija.
- No se calculan ISR, exenciones ni cuotas: los define nómina.

### 4.5 Faltas y días sin goce

- Falta confirmada (PN-01 confirmada) o día sin goce del módulo de permisos: se descuenta solo `SALARIO_PERSONA` de ese día.
- **Nunca se descuenta la parte proporcional del día de descanso** (decisión del usuario del 21/11/2026). Es más favorable que el art. 72 LFT; no genera riesgo legal.
- No se descuentan retardos ni salidas anticipadas (PN-03, PN-04).

---

## 5. Catálogo de incidencias

| Clave | Incidencia | Regla | Efecto en nómina | Conducta del catálogo del RIT | Bloqueo |
| --- | --- | --- | --- | --- | --- |
| PN-01 | Ausencia sin evento (19/12/2026: nunca para personas con `REGISTRO_JORNADA_EXENTO` = Sí desde su fecha de efectos; tampoco PN-02, PN-03 ni PN-04) | Día laborable esperado, sin marcas, sin evento ni VAC-1, sin PN-07 | «Falta por confirmar»: sin descuento hasta que RH la confirme. (27/12/2026, RH-49 d) Con aviso de que la persona está detenida, sigue por confirmar mientras se registra el evento D1 (especificación de permisos, 5) | 23, 44 (vía módulo de permisos) | No |
| PN-02 | Registro incompleto | Número impar de marcas o falta entrada o salida | Ninguno hasta que RH corrija | 3 | Detiene los conceptos variables de la persona en el periodo |
| PN-03 | Retardo | Entrada después de la hora pactada + `TOLERANCIA_MIN` | Ninguno | 1; cuenta para la 22 (`RETARDOS_FALTA_GRAVE` en ventana móvil de 30 días) | No |
| PN-04 | Salida anticipada | Salida antes de la hora pactada sin permiso del módulo de permisos | Ninguno automático | 24 | No |
| PN-05 | Trabajo durante vacaciones, incapacidad, suspensión o licencia | Marcas en día con VAC-1 o evento B (salvo B1), C o D | Crítica; RH concilia con el módulo de origen | — | Detiene los conceptos variables |
| PN-06 | Marcaje sin persona, antes del alta o después de la baja | Sección 2.2 | Excluido hasta conciliar | — | Excluye las marcas |
| PN-07 | Posible falla del checador | En un centro y día, el porcentaje de personas esperadas sin marcas ≥ `FALLA_CHECADOR_PCT` | Suspende PN-01 ese día en ese centro; RH confirma con el medio alterno o el registro manual (art. 13 del RIT) | — | No |
| PN-08 | Tiempo extra con orden | 4.2 y 4.3 | Doble y triple según 4.3 | — | No |
| PN-09 | Tiempo extra sin orden previa | 4.2 | «Por validar»: la jefatura confirma o RH corrige el registro con soporte (7.3). Lo no corregido se paga como PN-08 | 5 (a quien omitió la orden) | No; si llega a «Validado» sin resolver, se paga |
| PN-09-V | (19/12/2026, RH-13 d) Registro fuera de la ventana (subtipo de PN-09) | Marca de entrada anterior a la ventana o de salida posterior a ella, sin `TE_ORDEN`. Con Axia Compliance activa y modo Conectado: pregunta a la persona (`COMPLIANCE_RJ_CONFIRMACION`), salvo PN-05, PN-07 o persona exenta. (27/12/2026, RH-45 b) Si después se captura una `TE_ORDEN` «Siniestro» que cubre ese tiempo, la pregunta se anula | Como PN-09. Con respuesta «No», RH puede corregir con tipo «permanencia sin labor acreditada»; con «Sí» o sin respuesta, se paga | 5 (a quien omitió la orden, si la persona respondió «Sí»); 21 solo por el conteo de Axia Compliance | No |
| PN-10 | Rebasa límites legales | 4.3, paso 4; o jornada ordinaria semanal > `JORNADA_MAXIMA` | Se paga lo laborado; alerta crítica a RH y consultoría | — | No |
| PN-11 | Persona protegida | Menor de 18 con tiempo extra, domingo o día de descanso obligatorio (art. 178); menor de 16 con más de 6 h diarias o periodos de más de 3 h (art. 177); embarazo o lactancia (B1) con tiempo extra (art. 166), solo si el embarazo consta en el sistema | Crítica; menores: 4.3, paso 1 | — | No |
| PN-12 | Domingo laborado | Marcas en domingo | Prima dominical | — | No |
| PN-13 | Descanso laborado | Marcas en día de descanso del turno o del rol, o día en exceso del descanso rotativo | Salario doble adicional | — | No |
| PN-14 | Festivo laborado | Marcas en día de descanso obligatorio | Salario doble adicional | — | No |
| PN-15 | Comida o reposo irregular | Solo con `CHECADOR_REGISTRA_COMIDA` = Sí: reposo < 30 min en jornada continua (art. 63) o mayor que el pactado | Ninguno | 4 (si excede) | No |
| PN-16 | Día en casa sin registro | Día en casa esperado sin marcas de origen remoto | Ninguno; alerta «registro faltante» a RH. No es falta por confirmar | — | No |
| PN-16-R | Registro remoto sin autorización (21/12/2026; solo con Axia Compliance activa) | Marca de origen remoto en un día sin día en casa pactado, ocasional, intercambio, medida de la Empresa ni comisión | Ninguno: el tiempo se registra y se paga; alerta a la jefatura y a RH, y aviso a Axia Compliance | — | No |
| PN-17 | Más de seis días seguidos de trabajo | Cómputo continuo entre semanas (art. 69) | Ninguno; alerta | — | No |
| PN-18 | Verificación biométrica sin consentimiento | Modo de verificación biométrico para persona con `BIOMETRICO_JORNADA_CONSENT` = No o revocado | Ninguno; alerta de privacidad a RH | — | No |

- **Ninguna incidencia impone sanción.** Las que tienen conducta generan un «expediente sugerido» con la conducta precargada; RH decide si abre FD-4 o FD-1 por la vía del RIT. La fecha en que la alerta se mostró a la jefatura precarga `EXP_FECHA_CONOCIMIENTO_JEFATURA`.
- Los bloqueos **nunca** detienen el salario ordinario: la persona se exporta con los días pagados según la jornada esperada y los conceptos variables bloqueados quedan como ajuste del periodo siguiente cuando se resuelven.

---

## 6. Flujo y estados

### 6.1 Flujo

Importar → depurar y asignar → cruzar con jornada esperada, eventos, órdenes y festivos → clasificar → revisión de RH → validar → exportar → cerrar.

### 6.2 Estados del periodo (`PRENOMINA_ESTADO`)

| Estado | Cómo se llega | Qué permite |
| --- | --- | --- |
| Importado | Al menos un archivo cargado | Ver resultados; corregir |
| En revisión | RH abre la bandeja de incidencias | Resolver incidencias, confirmar faltas, validar tiempo extra sin orden |
| Validado | RH valida (`PRENOMINA_VALIDACION`: usuario, fecha y hora) | Exportar. Un cambio posterior regresa a En revisión |
| Exportado | Se genera el archivo para nómina (sin las personas con baja registrada, 8.4) | Envía el resumen a cada persona (7.1); abre el plazo de aclaración |
| Cerrado | Vence `DIAS_ACLARACION_REGISTRO` y no quedan aclaraciones abiertas | El periodo queda «conforme para nómina» (art. 13 del RIT). Cambios posteriores: solo ajustes del periodo siguiente |

La validación de RH no espera al cierre: la nómina se paga con lo registrado y las aclaraciones resueltas entran como ajustes del periodo siguiente (art. 17 del RIT: el tiempo extra se paga en la nómina del periodo en que se laboró).

### 6.3 Faltas por confirmar

- RH confirma o descarta cada PN-01 antes de «Validado»; puede descartarla con soporte (falla del checador, evento registrado después).
- Lo no resuelto al validar queda «por confirmar» y no descuenta. Después de «Cerrado», solo puede confirmarse como ajuste del periodo siguiente, con soporte.
- Si después llega un evento justificado por ese día, la falta se borra (validación 1 del módulo de permisos) y el descuento se revierte en el periodo siguiente.

---

## 7. Aclaraciones y correcciones

### 7.1 Consulta de la Persona Trabajadora (portal)

- Pantalla «Mis registros» en el portal de la Plataforma, de solo lectura: días del periodo, marcas, tiempo laborado, tiempo extra, incidencias que le afectan y estado del periodo. No muestra conductas ni expedientes sugeridos.
- Al pasar a «Exportado», el resumen del periodo queda en «Mis registros» y el sistema envía al correo personal (`TRAB_EMAIL`) solo un aviso, sin el resumen ni adjuntos, con la leyenda: «Puede consultar sus registros y solicitar su aclaración por la Plataforma hasta la fecha límite que se muestra en cada registro. Sin aclaración en ese plazo, el registro se tiene por conforme para el cálculo de la nómina, sin perjuicio de sus derechos.» (19/12/2026) «Mis registros» muestra la fecha límite de cada registro y, con Axia Compliance activa, la sección «Registros por confirmar». El envío queda en la bitácora.

### 7.2 Aclaraciones (art. 13 del RIT)

- La persona solicita por la Plataforma hasta la fecha límite de cada registro, señalando día y motivo; puede adjuntar soporte. (19/12/2026, RH-13 g) Fecha límite = la mayor entre la fecha del registro + `PLAZO_ACLARACION_STPS_DIAS` días hábiles (sección 13) y el cierre del periodo de pago + `DIAS_ACLARACION_REGISTRO` días hábiles (sección 0).
- RH responde dentro de `DIAS_RESPUESTA_NOMINA` días hábiles: «Procede» (genera corrección y ajuste) o «No procede» (con motivo). La respuesta se muestra en el portal y el sistema avisa al correo personal, sin el texto de la respuesta.
- Sin aclaración en plazo, el registro de la persona queda «Conforme». (19/12/2026) Ningún registro queda «Conforme» antes de su fecha límite, aunque el periodo ya esté exportado; una aclaración procedente posterior al cierre se paga como ajuste del periodo siguiente (8.3).

### 7.3 Correcciones

- Solo RH. Obligatorios: motivo, soporte (archivo) y tipo (olvido de marca, falla del checador, registro manual firmado del art. 13.3 del RIT, permanencia sin labor acreditada, otro). Se guardan usuario, fecha y hora, valor anterior y valor nuevo.
- Cada corrección se avisa a la persona por la Plataforma y al correo personal.
- La marca original nunca se borra.
- (19/12/2026, RH-13) En «permanencia sin labor acreditada», la pantalla muestra `COMPLIANCE_RJ_CONFIRMACION` del registro (respuesta, fecha y hora, firma con código) y la ofrece como soporte; sin respuesta «No», RH debe cargar otro soporte.
- (27/12/2026, RH-45 c) En modo Solo archivo no existe esa pregunta: se acepta como soporte la respuesta escrita y firmada de la persona, con el día y las horas.
- (19/12/2026, Disposición Séptima, VI) El registro manual del art. 13.3 del RIT y el del medio alterno guardan la fecha y hora en que se generó el registro, además de la de su captura.
- Una corrección que reduce tiempo ya pagado no se descuenta en automático: sigue la vía de pago en exceso del art. 28 del RIT (notificación y plan de recuperación con reconocimiento).

---

## 8. Salida a nómina

### 8.1 Archivo de exportación

Una fila por persona y periodo (CSV o XLSX), con `CONCEPTO_CLAVE_NOMINA` por concepto (clave interna del sistema de nómina del cliente y su clave SAT de `PAGO_CLAVES_SAT`, para que el módulo 6 coteje el CFDI).

| Concepto | Cantidad | Importe bruto estimado | Fuente |
| --- | --- | --- | --- |
| Días pagados | Días | — | Jornada esperada y eventos |
| Faltas confirmadas | Días | Descuento del salario de cada día (4.5) | PN-01 confirmada |
| Días sin goce | Días | Descuento del salario de cada día (4.5) | Módulo de permisos |
| Incapacidades y días de espera pagados | Días | Solo días de espera con `PAGO_DIAS_ESPERA` = Sí | Módulo de permisos |
| Vacaciones y prima vacacional | Días | Del módulo de vacaciones | VAC-1 |
| Horas extra con 100 % más | Horas | 4.4 | PN-08, PN-09 |
| Horas extra con 200 % más | Horas | 4.4 | PN-08, PN-09, PN-10, PN-11 |
| Horas por siniestro | Horas | 4.4 | `TE_ORDEN` tipo Siniestro |
| Prima dominical | Domingos | 4.4 | PN-12 |
| Descansos laborados | Días | 4.4 | PN-13 |
| Festivos laborados | Días | 4.4 | PN-14 |
| Apoyo de gastos de días en casa | Periodo | `HIBRIDO_APOYO_MONTO` o reembolso | Versión de la persona |
| Infonavit esperado | — | Según `INFONAVIT_DESCUENTO_TIPO` y `_VALOR`; «Descuento pendiente de capturar» si falta. (21/12/2026) No se reduce por faltas, permisos sin goce ni incapacidades (Ley del Infonavit, art. 29, reforma DOF 21-02-2025); si el salario del periodo no alcanza, alerta a RH y al contador. Excepción: Declaración Especial de Ausencia (D5) | Alta |
| Fonacot esperado | — | `FONACOT_DESCUENTO_MONTO` proporcional al periodo; aviso si rebasa el 20 % del salario | Alta (la cédula del módulo 8 es la evidencia) |
| Pensión alimenticia | — | Según `PENSION_PORCENTAJE` | Alta |
| Descuentos de los arts. 27 y 46 del RIT | — | Importe del acuerdo de descuento, con estado de evidencia (FD-5 o FD-3); sin evidencia, alerta, no bloqueo. (22/12/2026) Con `DESCUENTO_ORIGEN` = Multa de tránsito reconocida o Gastos de viaje reconocidos, no se exporta sin el acuerdo firmado | RIT |
| Gastos de viaje (22/12/2026, RH-23 e) | — | Informativo, por COMP-VC cerrada en el periodo: entregado, comprobado y no comprobado. No es salario, no suma a los importes a pagar ni genera un descuento; sirve para el CFDI de nómina. Las claves del SAT y el tratamiento de lo no comprobado los confirma el contador en `PAGO_CLAVES_SAT` | Axia Compliance (COMP-VC) |
| Ajustes de periodos anteriores | — | Diferencias por concepto, con folio de origen | 8.3 |

- Aviso, sin bloqueo, si la suma de descuentos por deudas rebasa los límites del art. 110 LFT (tabla del sistema).
- Los importes son estimados y brutos; nómina determina los definitivos.

### 8.2 Validación previa a la exportación

- Bloqueo de la exportación del periodo: archivo con PN-06 sin conciliar que afecte a una persona activa sin otra marca (solo esa persona se exporta sin conceptos variables), o periodo sin `CONCEPTO_CLAVE_NOMINA` para algún concepto con importe.
- Nunca se bloquea por PN-02, PN-05 o PN-09: rige la regla de 5 (salario ordinario siempre).

### 8.3 Ajustes

Aclaraciones procedentes, faltas descartadas o confirmadas después, incapacidades que llegan tarde, reversiones del art. 31 del RIT (evidencia de permisos) y diferencias de una importación posterior a «Exportado» se registran como ajustes con folio de origen y se exportan en el periodo siguiente, salvo la regla de 8.4.

### 8.4 Personas con baja

1. Al registrarse la baja en el módulo 4 (`BAJA_FECHA`), la persona queda fuera de toda exportación a nómina que se genere después, incluida la del periodo que contiene `BAJA_FECHA` si aún no se había exportado. Las exportaciones ya generadas no cambian.
2. Todos sus conceptos variables no exportados (validados y no exportados, por validar, bloqueados y ajustes pendientes) pasan al estado **«Revisar en el finiquito»**, con su periodo, folio, horas e importe bruto estimado. No entran a la salida a nómina.
3. Lo que cambie o aparezca después del registro de la baja (aclaración procedente, corrección, falta descartada, incapacidad que llega tarde) también queda «Revisar en el finiquito» y genera alerta a RH y consultoría: «Concepto posterior a la baja; revise si debe incluirse en el finiquito o pagarse por separado».
4. Si la baja se cancela en el módulo 4, los conceptos regresan a su estado anterior y la persona vuelve a exportarse.
5. Motivo (no se imprime): el módulo 4 precarga como «Sugerido» los conceptos pendientes del módulo 9 a `BAJA_FECHA` y, por decisión del usuario, no informa a este módulo cuáles pagó. Con esta regla, este módulo nunca los manda a nómina; el finiquito es la única vía de pago. Lo que el módulo 4 no haya precargado (por ejemplo, PN-09 por validar) queda visible aquí con su etiqueta para que RH lo revise.

---

## 9. Alertas

| Alerta | Momento | Destinatarios |
| --- | --- | --- |
| Periodo sin importación | 2 días hábiles antes del día de pago | RH |
| Incidencias críticas (PN-05, PN-10, PN-11) | Al clasificar | RH; PN-10 y PN-11 también consultoría |
| Tiempo extra sin orden (PN-09) | Al clasificar | Jefatura y RH |
| Faltas por confirmar sin resolver | Al intentar validar | RH |
| Expediente sugerido (conductas 1, 3, 4, 5, 22, 24) | Al clasificar | Jefatura y RH |
| Aclaración recibida | Al recibirla | RH; vencimiento de respuesta a `DIAS_RESPUESTA_NOMINA` |
| Posible falla del checador (PN-07) | Al clasificar | RH |
| Registro faltante en día en casa (PN-16) | Al clasificar | RH |
| Registro remoto sin autorización (PN-16-R; 21/12/2026) | Al clasificar | Jefatura y RH |
| Día de retiro con pago pendiente (21/12/2026) | A los 45 días naturales | RH |
| Descanso corto entre jornadas (22/12/2026) | Al capturar `TE_ORDEN` o `ROL_PERIODO` (3.4) | Jefatura |
| Entrada recorrida: confirmar la hora de salida de la jornada anterior (22/12/2026) | Al importar las marcas de esa jornada | RH |
| «Decidir después» sin resolver (22/12/2026) | 2 horas antes de la siguiente entrada | Jefatura |
| Rol con un turno que el área no usaba (23/12/2026; 3.5) | Al importar o cambiar `ROL_PERIODO` | Quien importa el rol |
| Días de viaje por revisar (22/12/2026; 3.1, punto 15) | Al clasificar y antes de validar | RH |
| Más de seis días seguidos (PN-17) | Al clasificar | RH |
| Privacidad (PN-18) | Al importar | RH |
| Turno o jornada sobre el máximo del año siguiente | `DIAS_AVISO_AJUSTE_HORARIO` antes del 1 de enero | RH (lo genera el RIT, 2.6) |
| Concepto posterior a la baja | Al aparecer o cambiar un concepto de una persona con baja registrada (8.4) | RH y consultoría |

---

## 10. Efectos en otros módulos

| Módulo | Qué recibe de este módulo | Qué le da a este módulo |
| --- | --- | --- |
| Permisos y licencias | Ausencias sin evento: «por confirmar» (alertas preventivas y patrón, etiquetadas) y «confirmadas» (alerta de cuarta falta, art. 47, fr. X) | Eventos, LACTANCIA_MODALIDAD, días sin goce |
| Vacaciones y aguinaldo | Faltas confirmadas para `AGUINALDO_COMPUTA` | VAC-1, prima vacacional |
| PTU | Faltas confirmadas y días laborados por persona | — |
| Módulo 4 | Tiempo extra pendiente a `BAJA_FECHA` (validado no exportado y ajustes pendientes), con horas, tipo e importe; precarga «Otros devengados» con tipo Tiempo extra, Prima dominical, Descanso laborado y Festivo laborado (cambio 18 de su v1.5) | `BAJA_FECHA` y su registro, que excluye a la persona de la exportación y deja sus conceptos como «Revisar en el finiquito» (8.4); calendario de días inhábiles. El módulo 4 no informa qué conceptos pagó |
| Módulo 5 | — | Versión de condiciones, MOD-5, `SALARIO_PERSONA` |
| Módulo 6 | Claves SAT por concepto para el cotejo | `PAGO_CLAVES_SAT` |
| Módulo 8 | — | Cédula como evidencia del Fonacot esperado |
| RIT | Expedientes sugeridos; alerta de conductas | `TOLERANCIA_MIN`, `RETARDOS_FALTA_GRAVE`, `DIAS_ACLARACION_REGISTRO`, `DIAS_RESPUESTA_NOMINA`, catálogo de conductas |
| Axia Compliance (22/12/2026, RH-29 c, RH-30 y RH-31) | Horario esperado y ausencia Sí/No por persona y fecha, sin motivo; descanso real; horas, marcas y órdenes de las personas de 3.4; `JORNADA_ENTRADA_RECORRIDA` y su estado; (23/12/2026) respuesta a la pregunta de 3.5; `REGISTRO_GEOLOC`, con un evento cada vez que cambia, porque COMP-TI y COMP-RJ necesitan versión nueva; (27/12/2026, RH-45 b) también `REGISTRO_BIOMETRICO` y `REPSE_EMPRESA`, con el mismo evento | Viajes autorizados; excepciones; `COMPLIANCE_VH_ROL`; aviso de fatiga Sí/No en el día; (27/12/2026) retiro con pago Sí/No y hora; días «a disposición» por aptitud y tiempos de vestimenta |

En modo «Solo archivo» no hay efectos en otros módulos.

---

## 11. Evidencia y conservación

- **Paquete probatorio** exportable por persona y periodo: archivo original con su hash, marcas asignadas, jornada esperada, correcciones con soporte, órdenes de tiempo extra, aclaraciones y respuestas, resumen enviado con su constancia de envío, y archivo exportado a nómina.
- **Entrega a la autoridad (art. 132, fr. XXXIV; 19/12/2026, Disposiciones Cuarta y Séptima, V):** exportación por centro y rango de fechas, en JSON o CSV y en PDF, con: razón social y RFC o registro patronal de la Empresa; nombre, CURP y puesto de cada persona; fecha, hora de inicio y de término, horas ordinarias y extraordinarias, incidencias y, en su caso, periodos de descanso. Incluye las marcas originales y las correcciones con su autor.
- **Conservación:** durante la relación de trabajo y `REGISTRO_CONSERVACION_ANIOS` años después de su terminación (E, mínimo 1, por omisión 1; arts. 804, fr. III, y 805 LFT). Sin borrado automático: alerta de depuración.

---

## 12. Pantallas

1. **Importación:** carga de archivos, mapeo por dispositivo, reporte de errores, versiones e historial con hash.
2. **Visor del periodo:** tabla persona × día con semáforo (sin incidencias, informativa, por resolver, crítica), filtros por centro, área, jefatura e incidencia; totales por concepto.
3. **Bandeja de incidencias:** por tipo; acciones: confirmar o descartar falta, validar o corregir tiempo extra sin orden, corregir registro con soporte, abrir expediente sugerido, conciliar PN-06.
4. **Ficha persona-periodo:** jornada esperada contra real día por día, marcas originales y corregidas, cálculo de tiempo extra con su clasificación, conceptos e importes.
5. **Órdenes de tiempo extra (jefatura):** captura previa con horas autorizadas, fecha y motivo; tipo Extraordinaria o Siniestro.
6. **Aclaraciones:** bandeja de RH con plazos.
7. **Validación y exportación.**
8. **Configuración:** parámetros de la sección 14 (empresa) y consulta de `TE_LIMITES` y `JORNADA_MAXIMA` (solo consultoría edita).
9. **Portal de la Persona Trabajadora:** «Mis registros» y aclaraciones (7.1, 7.2).

---

## 13. Parámetros legales

| Tabla | Contenido | Fundamento |
| --- | --- | --- |
| `JORNADA_MAXIMA` (X) | Máximo semanal por año: 48, 46, 44, 42, 40 (2026 a 2030); máximos diarios por tipo: 8, 7 y 7.5 | Arts. 59 y 61 LFT; transitorio segundo |
| `TE_LIMITES` (X) | Sección 4.3; tasas 100 % y 200 %; rama de menores | Arts. 66, 68 y 178 LFT; transitorio cuarto |
| Prima dominical mínima | 25 % | Art. 71 LFT |
| `PLAZO_ACLARACION_STPS_DIAS` (X; 19/12/2026) | 15, en días hábiles (las disposiciones no dicen si son naturales o hábiles; se toma la lectura que da el plazo mayor hasta que la STPS lo aclare) | Disposiciones de la STPS del registro electrónico de la jornada (DOF 16/12/2026), Sexta |
| Obligatoriedad del registro electrónico (X; 19/12/2026) | **Por centro de trabajo (22/12/2026).** Desde el 1/05/2027, centros con 251 o más personas trabajadoras; desde el 1/01/2029, con 51 a 250; desde el 1/01/2030, con 11 a 50; con 1 a 10, exceptuados | Mismas disposiciones, transitorio segundo y Quinta, fr. I |

Mecánica de vigencia, aprobación y monitor: módulo 4, 5.3 (tabla única de parámetros de Cerebro).

---

## 14. Diccionario de variables

### 14.1 Reutilizadas

`SALARIO_PERSONA`, versión de condiciones y `JORNADA_ID` (módulo 5); catálogo de jornadas (`TURNO_*`, `DESCANSO_SEMANAL`, `DIAS_TRABAJO_SEMANA`, `JORNADA_TIPO`); `TELE_DIAS`, `HIBRIDO_APOYO_MODO`, `HIBRIDO_APOYO_MONTO`; `REPSE_EMPRESA`; eventos del módulo de permisos, `LACTANCIA_MODALIDAD`, `LACTANCIA_HORARIO`, `PAGO_DIAS_ESPERA`; VAC-1; `TOLERANCIA_MIN`, `RETARDOS_FALTA_GRAVE`, `DIAS_ACLARACION_REGISTRO`, `DIAS_RESPUESTA_NOMINA`, `DIAS_AVISO_AJUSTE_HORARIO`, `EXP_FECHA_CONOCIMIENTO_JEFATURA` (RIT); `PERSONA_JEFATURA`; `INFONAVIT_CREDITO`, `INFONAVIT_DESCUENTO_TIPO`, `INFONAVIT_DESCUENTO_VALOR`, `FONACOT_CREDITO`, `FONACOT_DESCUENTO_MONTO`, `PENSION_ALIMENTICIA`, `PENSION_PORCENTAJE` (alta); `PAGO_CLAVES_SAT` (módulo 6); `BAJA_FECHA` y calendario de días inhábiles (módulo 4); `TRAB_EMAIL`, CURP.

### 14.2 Variables del módulo

| Variable | Nivel | Tipo | Validación u omisión | Activa |
| --- | --- | --- | --- | --- |
| PRENOMINA_MODO | E | Conectado · Solo archivo | Sin valor por omisión; uno por empresa; solo clientes de Axia RH | 1.1 |
| CHECADOR_ID | A | Texto (uno por dispositivo si difiere) | Obligatorio para importar; único por empresa | 2.2 |
| NUM_EMPLEADO | A | Texto | Opcional; único por empresa (si no existe ya en el diccionario) | 2.2 |
| CHECADOR_MAPEO | E | Plantilla por dispositivo | Obligatoria para importar | 2.1 |
| CHECADOR_DUPLICADO_MIN | E | Minutos | 2 | 2.4 |
| CHECADOR_VENTANA_HORAS | E | Horas | 4 | 2.4 |
| CHECADOR_REGISTRA_COMIDA | E (o por centro) | Sí/No | Sin valor por omisión | 4.1; PN-15; (19/12/2026) art. 10 del RIT |
| RIT_VENTANA_REGISTRO (19/12/2026) | S (del RIT) | Sí/No con historial por fecha, y minutos de la versión depositada | Especificación del RIT, 8.2 | 4.1; PN-09-V |
| COMPLIANCE_HIB_FLEX_BANDA_MIN, _OCASIONAL, _INTERCAMBIO, _URGENTE, _SUSPENSION, _MEDIDA_EMPRESA (21/12/2026) | De Axia Compliance, solo lectura | Eventos por persona y fecha; banda en minutos | Solo con la línea activa | 3.1 |
| COMPLIANCE_ES_RETIRO (21/12/2026) | Evento de Axia Compliance | Fecha y estado (Pagado · Pendiente · Sin pago) | Lo escribe Axia Compliance | 3.1; 8.3 |
| JORNADA_ENTRADA_RECORRIDA (22/12/2026) | V, por persona y fecha | Hora de salida de la jornada anterior que se consideró; hora de entrada nueva (jefatura); fecha y hora en que se comunicó (B); hora de salida real de la jornada anterior (RH); estado (Comunicada · Confirmada · Corregida · Anulada); usuarios | Entrada nueva posterior a la original y no más de 60 minutos después de la que completa el descanso; la salida del día no cambia. Solo con Axia Compliance activa. No se imprime | 3.1, punto 14 |
| COMPLIANCE_PF_HORAS_DESCANSO, COMPLIANCE_PF_PUESTOS, COMPLIANCE_PF_EXCEPCION (22/12/2026) | De Axia Compliance, solo lectura | Entero, lista de puestos y evento | Solo con la línea activa. COMPLIANCE_PF_PUESTOS no modifica PUESTO_CRITICO_SEGURIDAD | 3.4 |
| COMPLIANCE_TS_TIPO (22/12/2026) | De Axia Compliance, solo lectura | Horario flexible · Horario temporal | Solo con la línea activa. La causa no se recibe. (23/12/2026) No se muestra a la jefatura ni se exporta: la etiqueta es «Horario autorizado» | 3.1, punto 10 |
| COMPLIANCE_VC_ESTADO, con salida, regreso y lugar (22/12/2026) | De Axia Compliance, solo lectura | Autorizado · En viaje | Solo con COMPLIANCE_VT_ACTIVA = Sí. No se reciben gastos ni hospedaje | 3.1, punto 15 |
| COMPLIANCE_VH_ROL (22/12/2026) | De Axia Compliance, solo lectura | Conduce y otros | Solo con la línea activa | 3.4 |
| REGISTRO_JORNADA_EXENTO (19/12/2026) | A | Sí/No con fecha de efectos | Especificación del RIT, 8.2 | PN-01 a PN-04; PN-09-V |
| COMPLIANCE_RJ_CONFIRMACION (19/12/2026) | Evento de Axia Compliance, por registro | Estado, respuesta, fecha límite | Axia Compliance | PN-09-V; 7.3 |
| FALLA_CHECADOR_PCT | E | Porcentaje | 50 | PN-07 |
| SEMANA_INICIO | E | Día de la semana | Sin valor por omisión | 1.2; 4.3 |
| PRIMA_DOMINICAL_PCT | E | Porcentaje | 25; ≥ 25 | 4.4; PN-12 |
| CONCEPTO_CLAVE_NOMINA | E | Tabla: concepto, clave interna, clave SAT | Clave SAT de PAGO_CLAVES_SAT; obligatoria por concepto con importe | 8.1 |
| REGISTRO_CONSERVACION_ANIOS | E | Entero | ≥ 1; 1 | 11 |
| CENTRO_ZONA_HORARIA | Catálogo de centros | Lista | Obligatoria | 2.4 |
| BIOMETRICO_JORNADA_CONSENT | A (la otorga la persona en la casilla de biométricos del apartado 10 del aviso) | Sí / No, con fecha | Con No o revocado opera SISTEMA_REGISTRO_ALTERNO; distinta de BIOMETRICO_FIRMA_CONSENT | PN-18 |
| JORNADA_MAXIMA | X | Tabla con vigencia | Solo aprobados | 3.3; PN-10 |
| TE_LIMITES | X | Tabla con vigencia | Solo aprobados | 4.3 |
| ROL_PERIODO | V | Archivo: persona, fecha, turno o descanso | Opcional | 3.1 |
| TE_ORDEN | V | Persona, fecha, momento (Antes de la entrada · Después de la salida; 22/12/2026), horas autorizadas, tipo (Extraordinaria · Siniestro), motivo, autorizador, fecha y hora de captura | Captura posterior al inicio = sin orden previa. Momento obligatorio en día laborable. (22/12/2026) Bloqueo si rebasa el tope diario, salvo Siniestro | 4.2; 3.4 |
| PRENOMINA_ESTADO | S | Sección 6.2 | — | Flujo |
| PRENOMINA_VERSION | S | Entero | — | 2.5 |
| PRENOMINA_ARCHIVO_HASH | S | SHA-256 | Único por periodo | 2.3; 11 |
| PRENOMINA_VALIDACION | S | Usuario, fecha y hora | Se revierte con cambios | 6.2 |
| PN_RESOLUCION | V | Por incidencia: acción, usuario, fecha, soporte | Soporte obligatorio en correcciones | 5; 7.3 |
| TASA_HORA | S | Moneda | 4.4 | Importes |

### 14.3 No se usan

`PUEDE_SALIR` (eliminada por la decisión 29 del paquete). `SALARIO_DIARIO` como base: la sustituye `SALARIO_PERSONA`.

---

## 15. Dependencias y encargos

| Pieza | Qué se necesita |
| --- | --- |
| Cerebro | Dar de alta las variables de empresa, alta y catálogo de centros de 14.2; `JORNADA_MAXIMA` y `TE_LIMITES` en la tabla única de parámetros |
| Catálogo de jornadas | Validaciones de 3.3 (tope diario por tipo como máximo; tope semanal literal; prorrateo en la semana del 1 de enero) |
| Módulo de permisos | Recibir faltas «por confirmar» y «confirmadas» con la regla de 10; la alerta de cuarta falta solo con confirmadas |
| Módulo 4 | Leer el tiempo extra pendiente y los conceptos de 10 para «Otros devengados» |
| Vacaciones y aguinaldo; PTU | Usar solo faltas confirmadas |
| Módulo 6 | Cotejo por la clave SAT de `CONCEPTO_CLAVE_NOMINA` |
| Axia Compliance | Política de registro de jornada que limite las entradas anticipadas y regule el uso del checador (la jornada cuenta desde la marca de entrada, art. 9 del RIT) |
| Kit de contratación | `BIOMETRICO_JORNADA_CONSENT` en su diccionario (encargo 8 del paquete, a cargo de Cerebro) |
| Axia NOMs (25/12/2026) | Lee la consulta mensual de la NOM-037 (3.1): días laborables esperados, con tipo y horas |

---

## 16. Disposiciones de la STPS del registro electrónico de la jornada (19/12/2026)

Publicadas en el DOF el 16/12/2026 («Disposiciones de carácter general que determinan el ámbito de aplicación y excepción del Registro Electrónico de la Jornada Laboral»); vigentes desde el 1/01/2027. Leídas en dof.gob.mx (nota 5807804) el 19/12/2026. Efecto en este módulo:

1. **Ámbito y excepciones (Quinta):** centros de 1 a 10 personas trabajadoras exceptuados (fr. I); personas de confianza y puestos de dirección, gerencia, administración, contraloría, auditoría, subdirección, jefatura o encargo de departamento y supervisión de área no están obligadas a registrar (fr. XV): `REGISTRO_JORNADA_EXENTO`. La excepción no modifica límites de jornada, descansos ni tiempo extra.
2. **Datos mínimos (Cuarta):** sección 11, entrega a la autoridad.
3. **Aclaración (Sexta):** 15 días desde la fecha del registro: `PLAZO_ACLARACION_STPS_DIAS` (13) y 7.2.
4. **Formatos (Séptima, V):** JSON o CSV, y PDF (11).
5. **Registro alternativo (Séptima, VI):** fecha y hora originales (7.3).
6. **Conservación (Octava):** el último año de la relación y un año después; coincide con `REGISTRO_CONSERVACION_ANIOS` (mínimo 1).
7. **Obligatoriedad por tamaño (transitorio segundo):** la configuración muestra, por centro, la fecha desde la que el registro electrónico es obligatorio (sección 13), según `CENTRO_PLANTILLA_NUM`, o «Exceptuado» en los de 1 a 10 personas. (22/12/2026) Se usa el lugar donde se presta el servicio, como en la definición de centro de trabajo de las disposiciones (Segunda, fr. II). Es informativo: no bloquea ni cambia el cálculo, porque el RIT y el contrato ya obligan a registrar. **Recomendación (aprobada por el usuario, 22/12/2026):** `REGISTRO_ELECTRONICO_RECOMENDADO_FECHA` (calculada, Empresa) es la fecha de la etapa que corresponde a `PLANTILLA_NUM`; vacía con 10 personas o menos. Si algún centro tiene una fecha posterior o está exceptuado, la configuración muestra: «Por el total de personas de su Empresa, se recomienda llevar el registro electrónico en todos los centros desde el {{REGISTRO_ELECTRONICO_RECOMENDADO_FECHA}}, aunque sean pequeños: si la autoridad contara el tamaño por empresa, sería exigible desde ese día». Solo lo ve RH; no bloquea, no cambia las fechas por centro ni la consulta del punto 8.
8. **Capacitación en el sistema de registro (21/12/2026, RJ-1 de Axia CYA):**
   - *Evento.* Al cambiar `SISTEMA_REGISTRO_NOMBRE` se publica a Axia CYA el nombre anterior y el nuevo, la fecha del cambio y los centros afectados. Axia CYA programa la recapacitación de quienes registran, sin las personas con `REGISTRO_JORNADA_EXENTO` = Sí.
   - *Consulta, en solo lectura.* A una fecha dada: (a) por centro, si ya está obligado al registro electrónico, según la tabla de la sección 13 y `CENTRO_PLANTILLA_NUM` (22/12/2026); (b) la fecha desde la que lo estará, o «Exceptuado»; y (c) si la Empresa ya opera un sistema electrónico, es decir, si `SISTEMA_REGISTRO_NOMBRE` tiene valor y hay marcas importadas o recibidas en el periodo.
9. **Conteo por centro de trabajo (decisión del usuario, 22/12/2026).** Texto releído ese día en sidof.segob.gob.mx (nota 5807804).
   - *Sustento.* La Quinta, fr. I, define a las microempresas como «centros de trabajo que empleen de 1 a 10 personas trabajadoras»: mide el tamaño de la empresa por el del centro. La Segunda, fr. II, define el centro de trabajo e incluye las sucursales.
   - *Riesgo.* El transitorio segundo titula su columna «Tamaño de Empresa» y no dice cómo se cuenta. La interpretación corresponde a la STPS (Décima Segunda). Si contara por empresa, a una con 300 personas en centros pequeños la obligación le habría llegado el 1/05/2027, con multa de 250 a 5,000 UMA (LFT 994, fr. IV Bis).
   - *Efecto.* El dato es informativo y el RIT y el contrato ya obligan a registrar. Si la STPS emite un criterio distinto, se cambia la variable del conteo, sin otro ajuste.
   - **Sigue pendiente [PV]:** si los 15 días de la aclaración son naturales o hábiles.

---

## 17. Pendientes que no bloquean la programación

- Lecturas propias no confirmadas (21/12/2026: ninguna disposición de la STPS las aclara y no se cuenta con criterio judicial que las respalde); se mantienen como criterio de diseño: convivencia del máximo diario y de días del art. 66 con el tope gradual del transitorio cuarto; asignación cronológica de doble y triple; quinto día o quinta hora como triple; método neto del tiempo extra diario; tope semanal literal para nocturna y mixta; topes diarios como máximos frente a la distribución del art. 58; prima dominical además del pago de los arts. 73 y 75 para menores en domingo.
- Art. 784, fr. VIII LFT: la carga de la prueba del patrón sigue en 9 h semanales de tiempo extra; desde 2028 el tope legal la rebasa. Sin efecto en el diseño; vigilar criterios.
- El aviso del 20 % del Fonacot viene del paquete de contratación; su fundamento lo verifica esa conversación.

---

## 18. Casos de prueba

Datos comunes salvo indicación: año 2026; turno diurno de lunes a sábado, 09:00 a 17:30 con 30 min de comida (8 h efectivas, 48 h semanales); descanso el domingo; `SALARIO_PERSONA` $480.00; `TASA_HORA` $60.00; `CHECADOR_REGISTRA_COMIDA` = No; `TOLERANCIA_MIN` 10; `SEMANA_INICIO` lunes; `PRIMA_DOMINICAL_PCT` 25.

| # | Datos | Resultado esperado |
| --- | --- | --- |
| 1 | Tiempo extra con orden: lunes 3 h, martes 3 h, miércoles 3 h, jueves 2 h | Doble 9 h = $1,080.00; triple 2 h = $360.00 |
| 2 | Con orden, 1 h de lunes a viernes | Doble 4 h (lunes a jueves) = $480.00; triple 1 h (viernes, quinto día) = $180.00 |
| 3 | Con orden, martes 5 h | Doble 4 h = $480.00; triple 1 h = $180.00 |
| 4 | Persona de 17 años, 2 h con orden | Triple 2 h = $360.00; PN-11 crítica |
| 5 | Con orden: lunes 4, martes 4, miércoles 4, jueves 3 (15 h) | Doble 9 h (lunes, martes y 1 h del miércoles) = $1,080.00; triple 6 h = $1,080.00; PN-10 por 2 h sobre el excedente semanal |
| 6 | Falta confirmada el martes | Descuento $480.00 (solo el día; sin descuento del descanso) |
| 7 | Descanso los lunes; labora el domingo como día laborable | Prima dominical $120.00 |
| 8 | Labora su domingo de descanso | Descanso laborado $960.00 + prima dominical $120.00 |
| 9 | Labora el 16 de septiembre, día laborable | Festivo laborado $960.00 |
| 10 | Entrada 08:20, salida 17:30, sin orden | 40 min de tiempo extra sin orden previa; PN-09 por validar; si no se corrige, doble $80.00; expediente sugerido conducta 5 |
| 11 | Entrada 09:15, salida 17:45 | Tiempo laborado 8 h; sin tiempo extra (método neto); PN-03 sin efecto en nómina; cuenta para la conducta 1 |
| 12 | En un centro, 60 % de las personas sin marcas un día (`FALLA_CHECADOR_PCT` 50) | PN-07; no se generan PN-01 ese día en ese centro |
| 13 | Entrada a las 09:00 sin salida | PN-02; conceptos variables detenidos; salario ordinario se exporta |
| 14 | Turno nocturno de 7 h × 6 días en 2030 | El catálogo bloquea: 42 h > 40 h |
| 15 | Semana del lunes 28/12/2026 al domingo 3/01/2027 | Máximo semanal prorrateado (48 × 4 + 46 × 3) ÷ 7 = 47.14 h; tope semanal de tiempo extra con 100 % más: 9 h |
| 16 | Lactancia con reducción; marca 7 h | Jornada esperada 7 h; sin PN-04 |
| 17 | Día en casa sin marcas | PN-16; no se genera PN-01 |
| 18 | Ausencia sin evento en modo Conectado, confirmada por RH antes de validar | El módulo de permisos la recibe como confirmada; descuento como en el caso 6 ($480.00) |
| 19 | Periodo semanal validado con 3 h de tiempo extra con orden (doble $360.00), no exportado; el mismo día RH registra la baja | La persona no entra a la exportación; las 3 h quedan «Revisar en el finiquito» con su importe; el módulo 4 las precarga como «Sugerido». Una aclaración procedente posterior queda también «Revisar en el finiquito», con alerta a RH y consultoría |
| 20 | (21/12/2026) Horario flexible con banda de 09:00 a 10:00, jornada de 8 h y 30 min de comida, `TOLERANCIA_MIN` 10; entrada 09:40 | Sin PN-03; salida esperada 18:10. Con entrada 10:15, retardo |
| 21 | (21/12/2026) Persona con rol, desplazamiento de +60 min; turno del día 07:00 a 15:30 | Jornada esperada 08:00 a 16:30 |
| 22 | (21/12/2026) Medida de la Empresa por contingencia; la persona confirma «No tengo condiciones» | «A disposición»: sin PN-01, sin descuento; no cuenta en la consulta de la NOM-037 |
| 23 | (21/12/2026) Marca remota un viernes sin autorización | PN-16-R; el tiempo se paga |
| 24 | (21/12/2026) Retiro por seguridad el martes; el expediente se resuelve con la conducta acreditada después de exportar | El periodo se exporta sin descuento, con leyenda; después, recuperación como pago en exceso dentro del límite legal |
| 25 | (21/12/2026) Consulta de Axia CYA al 1/06/2027, empresa con 300 personas en un solo centro y sistema en operación | Centro obligado: Sí (desde el 1/05/2027); sistema electrónico: Sí |
| 26 | (22/12/2026) Empresa de 300 personas: centro A con 260, centro B con 32 y centro C con 8; consulta al 1/06/2027 | A: obligado desde el 1/05/2027. B: desde el 1/01/2030. C: «Exceptuado». Con el aviso de recomendación desde el 1/05/2027, porque la Empresa suma 300 |
| 27 | (22/12/2026) Empresa de 120 personas en tres centros de 40 | Los tres: desde el 1/01/2030. Aviso de recomendación desde el 1/01/2029. Con un solo centro de 120, obligado desde el 1/01/2029 y sin aviso |
| 28 | (22/12/2026) `COMPLIANCE_PF_HORAS_DESCANSO` 11; con tiempo extra autorizado, la persona sale a las 22:30 y su turno siguiente es de 07:00 a 15:30 | Aviso a la jefatura: 8.5 h de descanso; entrada que lo completa, 09:30. La orden se guarda aunque no recorra la entrada |
| 29 | (22/12/2026) Mismo caso, entrada recorrida a las 09:30; entra 09:35 y sale 15:30 | Sin PN-03 ni PN-04; el día se paga completo y no se repone |
| 30 | (22/12/2026; corregido en la 1.7) Mismo caso; la persona sale a las 18:00 | La salida esperada sigue siendo 15:30. 2.5 h de tiempo extra: PN-08 con `TE_ORDEN`, PN-09 sin ella. RH no puede recorrer la salida |
| 31 | (22/12/2026) Persona con `REGISTRO_JORNADA_EXENTO` = Sí en el mismo supuesto | Sin aviso |
| 32 | (22/12/2026) Gastos de viaje: entregado $5,000.00, comprobado $4,200.00, sin acuerdo firmado | Renglón informativo con $800.00 no comprobado; ningún descuento |
| 33 | (22/12/2026) Aviso de emergencia familiar a las 11:00; la persona sale a las 11:10 y el plazo de comprobación está abierto | Sin PN-04 ni falta; el tiempo queda «Pendiente de comprobar» en el módulo de permisos |
| 34 | (22/12/2026) Horario temporal de 11:00 a 19:30 por 15 días naturales; entrada 11:05 | Sin PN-03; el resumen dice «Horario autorizado», sin tipo ni causa (corregido en la 1.8). Al día 16 rige el horario pactado |
| 35 | (22/12/2026) Siniestro que termina a las 05:00; turno de 07:00 a 15:30; `COMPLIANCE_PF_HORAS_DESCANSO` 11 | Entrada nueva 16:00, posterior a la salida: no se esperan marcas; día pagado, sin falta |
| 36 | (22/12/2026) Entrada comunicada a las 09:30; las marcas muestran que la persona salió a las 22:00 y no a las 22:30; entró 09:35 | RH corrige la salida anterior; sin retardo hacia atrás |
| 37 | (22/12/2026) Turno de 8 h; la jefatura captura una orden de 5 h después de la salida | No se guarda: el máximo diario es 4. Con tipo Siniestro, sí se guarda |
| 38 | (22/12/2026) Orden de 3 h capturada cuando la persona ya trabajó 5 h extra | Se guarda como documento de lo laborado; las 5 h se pagan; lo que exceda la orden queda en PN-09 |
| 39 | (22/12/2026) Viaje autorizado del martes al jueves; el miércoles no hay marcas | «Revisión de RH»; sin descuento ni expediente sugerido |
| 40 | (22/12/2026) Mismo viaje; el martes la persona registra su entrada desde otra ciudad a las 09:40 (turno 09:00) | Sin PN-16-R; el retardo queda en revisión de RH y no cuenta para la conducta 22 |
| 41 | (23/12/2026) Horario flexible vigente hasta el 31/07/2027 y uno temporal del 14/06 al 28/06/2027 | Rige el temporal en esas fechas; el flexible sigue el 29/06 y termina el 31/07 |
| 42 | (23/12/2026) RH registra el jueves 14/01/2027 un horario pedido por la vía directa el miércoles 13/01, con inicio ese miércoles; la persona entró a las 11:00, como pidió, y su turno pactado era a las 08:00 | El PN-03 del miércoles se cierra al reclasificar. Sin rastro del motivo |
| 43 | (23/12/2026) La jefatura abre el calendario y exporta el resumen de su equipo; una persona tiene horario flexible decidido por RH y otra, horario temporal | Las dos dicen «Horario autorizado por Recursos Humanos», con horas y fechas; no se distinguen |
| 44 | (23/12/2026) Accidente familiar el lunes a las 07:30; la persona avisa el martes y RH marca «No pudo avisar antes»; su turno del lunes era a las 08:00 | El lunes queda «Pendiente de comprobar», sin PN-01 |
| 45 | (23/12/2026) RH importa el rol semanal con los turnos de siempre | Sin pregunta |
| 46 | (23/12/2026) RH importa un rol con un turno nocturno que el área no usó en 60 días; contesta «Es urgente» | Una pregunta para el área; el rol se importa; la respuesta pasa a Axia Compliance |
| 47 | (25/12/2026) Persona con 9 horas efectivas de lunes a jueves y 4 el viernes; mes de cuatro semanas con 4 lunes pactados y 4 martes ocasionales en casa | La consulta entrega 20 días y 160 horas; 72 horas son de días en casa. No entrega 8 horas por día |
| 48 | (25/12/2026) Un lunes en casa de 9 horas con 2 horas extra autorizadas, y un martes de 9 horas con la entrada recorrida 60 minutos | Los dos días llevan 9 horas |
| 49 | (25/12/2026) Vacaciones de lunes a viernes en un mes de cuatro semanas; un registro remoto el miércoles de esa semana | Esa semana no lleva horas; la consulta entrega las otras tres |
| 50 | (27/12/2026) RH autoriza el lunes un horario temporal de 11:00 a 19:30; la persona firma el jueves | Rige desde el lunes, sin retardos |
| 51 | (27/12/2026) Turno diurno de 8 h con banda de 10:00 a 13:00; con entrada a las 13:00 la salida sería a las 21:30, con 1.5 h de periodo nocturno | La banda no se acepta y RH recibe la alerta: con esa salida la jornada sería mixta |
| 52 | (27/12/2026) Retiro con pago por fatiga a las 14:00; turno de 09:00 a 17:30 | Sin PN-04; día completo pagado; no cuenta para la conducta 24 |
| 53 | (27/12/2026) La persona prefiere irse a las 14:00 | Permiso, con el goce que corresponda |
| 54 | (27/12/2026) Persona no apta temporalmente por tres días, sin tareas compatibles ni incapacidad | «A disposición»: tres días pagados, sin falta ni permiso |
| 55 | (27/12/2026) Persona REPSE trasladada con COMP-VC de un cliente a otro al final del turno; llega una hora después de su salida | Una hora de tiempo extra; no se aplica la regla del pasajero |
| 56 | (27/12/2026) Salida a las 21:00 sin orden, con pregunta enviada; al día siguiente se captura una orden «Siniestro» por ese tiempo | La pregunta se anula; el tiempo pasa a PN-08 |
