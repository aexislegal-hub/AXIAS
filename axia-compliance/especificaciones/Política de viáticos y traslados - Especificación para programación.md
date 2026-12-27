# AXIA COMPLIANCE — POLÍTICA DE VIÁTICOS Y TRASLADOS

**Especificación para programación v1.3.1** · 27/12/2026 (v1.3, 26/12/2026; v1.2, 23/12/2026; v1.1 y v1.0, 22/12/2026) · Hilo 12 de Axia Compliance (viáticos y traslados)

**Estado.** El usuario aprobó en revisión final los modelos maestros (corte 4, 22/12/2026; PR 131): `modelos/Política de viáticos y traslados (COMP-VT).md` v1.0 y `modelos/Autorización y comprobación de gastos de viaje (COMP-VC).md` v1.0 (v1.0.1 con esta especificación). Esta especificación sale de esos modelos. El usuario la aprobó el 22/12/2026 («Aprobado»), con los puntos propios EV1 a EV3 (sección 13), los textos de 11.2 y la tabla de marcas de 11.3 (PR 142). La redactó el hilo 12 y se integró en `axia-compliance/especificaciones/` ese mismo día, con autorización del Cerebro. Las decisiones VT1 a VT5 solo se aplican aquí.

**Cambio de la v1.3.1 (27/12/2026, Nota de Cerebro; respuesta de Axia Plataforma y de Axia RH a PL-55 c).** El inicio del plazo de conservación usa el cálculo común de Axia RH (5.9). Ningún texto cambia.

**Cambios de la v1.3 (26/12/2026, Nota de Cerebro; revisión final de COMP-VT v1.1 y COMP-VC v1.1, aprobada por el usuario el 26/12/2026; PR 210).** Van marcados «(v1.3)». Los numerales que se citan son los de COMP-VT v1.1; los que ya existían no cambiaron. Decisiones VT1 a VT5 y EV1 a EV3, sin cambio.

| Tema | Secciones |
|---|---|
| Negativa a firmar; firma nueva solo por los apartados 2 a 8 o una obligación nueva | 2.1, 2.2, 5.1, 9.1, 11.3, 12.3 |
| Traslado y viaje se distinguen con tres preguntas | 0, 2.2, 6.2 (V28), 12.3 |
| Suplencia, cambios y cancelación en el texto | 2.3, 5.2 |
| Plazos de traslados, días en casa, resolución y revisión de Recursos Humanos; comprobación tardía | 2.5, 2.6, 5.4, 7 |
| Terminación de la relación de trabajo | 2.6, 9.1 |
| Vehículo rentado sin política de vehículos | 2.2, 6.2 (V29), 9.2, 11.3 |
| COMP-VC en tres partes: la C es de la Empresa | 0, 2.4, 11.1, 12.3 |
| Conservación desde la declaración anual | 5.9 |
| Diagrama y documentos de referencia; el anexo de límites es el Anexo 1 | 11.1, 11.3 |

**Cambios de la v1.2 (23/12/2026, Nota de Cerebro; respuesta de Axia RH a RH-33 a RH-36).** Van marcados «(v1.2)». La publicación junto con el aviso de privacidad se comprueba en AVISO_PRIVACIDAD_PUBLICACION (2.1, 10 y 12.1); caso nuevo. Ningún texto cambia.

**Cambios de la v1.1 (22/12/2026, Nota de Cerebro; respuesta de Axia RH a RH-23 y RH-30).** Axia RH ya tiene la capa «viaje autorizado» (módulo 9 v1.7, 3.1, punto 15), el aviso de privacidad con viajes y gastos (paquete de contratación, cambio 45) y las cláusulas M-C.7 y M-H.4 (cambio 43), estos dos aprobados por el usuario. Cambian 1.3, 9.1, 10, 15.2, 15.6 y 15.7. Ningún texto cambia.

**Ajustes de integración posteriores a la aprobación** (para respetar lo que otras líneas ya registraron ese mismo día; no cambian ningún punto aprobado):
- quien viaja y tendría que autorizarse o revisarse a sí mismo se suple con el **Administrador de la Empresa** y, si viaja el Administrador, con el representante legal o quien este designe (usuarios, 6). Se elimina la variable de puesto suplente que proponía la v0.1;
- la tabla fiscal se llama VIATICOS_LIMITES_FISCALES y la edita Administración AEXIS con segunda aprobación (reglas de pantallas, 4.17);
- el módulo 4 (v1.8), el módulo 9 (v1.6) y el RIT (v2.2) de Axia RH ya tienen lo que les toca de RH-23.

**Qué cubre y qué no.**
- **Cubre** lo que es propio de Axia Compliance:
  - configuración, generación, publicación, firma y revisión de COMP-VT, con su carátula y su anexo de límites;
  - el ciclo de COMP-VC: solicitud, autorización, recursos, comprobación, revisión y liquidación;
  - la comprobación semanal de traslados y la mensual de los días en casa (COMP-VT 1.5);
  - el control de las tarjetas para viáticos, sin datos bancarios completos;
  - la tabla de marcas para que cada Empresa modifique el texto;
  - el tablero de la categoría «Viáticos y traslados».
- **No cubre:**
  - **mover dinero.** La plataforma registra depósitos, cargos y reembolsos que la Empresa hace en su banco; no transfiere, no cobra ni se conecta a la tarjeta;
  - la autorización del vehículo propio, los vehículos de la Empresa, sus multas y su combustible: COMP-VH y su especificación;
  - el descanso entre jornadas, las pausas y la conducción continua: COMP-PF;
  - el cómputo de la jornada, las órdenes de horas extra y la prenómina: módulo 9 de Axia RH;
  - el timbrado del CFDI de nómina y la decisión sobre qué es deducible o gravado: el contador de la Empresa;
  - el cobro de viáticos al cliente: contratos de Axia REPSE.
- **Precedencia.** Accesos, perfiles, firma, bitácora y conservación: Axia Plataforma. Jornada, descuentos y baja: Axia RH. Carátula: `modelos/Carátula de las políticas.md`. Cambios al texto: `especificaciones/Cambios del cliente a las políticas - Regla común.md`. Procedimiento, estados, plazos, validaciones y textos de viáticos: esta. Si chocan, el programador no elige: reporta a AEXIS. Los choques conocidos están en la sección 15.

**Fuente normativa** (verificada en el corte, II.1).
- LFT, arts. 58, 66 y 68 (jornada y máximo de 12 horas diarias); 110, fr. I (descuentos); 516 y 517, fr. I (un año para reclamar; un mes para descontar o disciplinar); 784 y 804.
- LISR, arts. 27, fr. III, 28, fr. V, y 93, fr. XVII; su Reglamento, arts. 57, 58 y 152. CFF, art. 20 (tipo de cambio) y 30 (conservación).
- RIT de Axia RH, arts. 4, 9, 17, 18, 27 y 28, y conductas 5, 14, 19, 21, 26, 35 y 59.
- (v1.3) Resolución Miscelánea Fiscal para 2026, regla 2.7.5.3 (DOF 28/12/2025): leída en el DOF. El CFDI de nómina que refleja los viáticos hace las veces de la constancia y del comprobante. La regla no señala las claves; estas siguen solo en fuente secundaria [PV]. Por eso el sistema exporta importes, no claves. La regla cambia cada año: se coteja al publicarse la de cada ejercicio.

---

## 0. Convenciones

- **Variables.** Las del corte (VIII) ya están en el diccionario (13.15); las nuevas de 12.3 se piden en PL-28. Mientras no se registren, se programan con el nombre propuesto y el motor resuelve el alias. Las marcas `[SI …]` y las notas entre corchetes nunca se imprimen.
- **Días.** «Días hábiles» son los de la Empresa (notificaciones, 7.2). Una fecha límite en días hábiles empieza a contar el día hábil siguiente al hecho.
- **Jefatura:** PERSONA_JEFATURA del puesto en la fecha de la solicitud. **Responsable:** quien ocupa COMPLIANCE_VT_RESPONSABLE. **RH:** perfil de Recursos Humanos. **Área contable:** perfil configurable con el módulo «Viáticos», en Ver y Descargar.
- **Tipos de COMP-VC** (COMPLIANCE_VC_TIPO):
  - **Viaje:** usa las partes A, B y C (v1.3).
  - **Traslados:** solo las partes B y C, sin letra; una por persona y semana (lunes a domingo).
  - **Días en casa:** solo las partes B y C, sin letra; una por persona y mes; solo con HIBRIDO_APOYO_MODO = Reembolso.
- **Recursos:** el anticipo depositado más el efectivo retirado con la tarjeta. **Cargos:** los pagos hechos con la tarjeta. **Gasto propio:** lo que la persona pagó con su dinero.
- **Viaje o traslado (v1.3; COMP-VT 1.3).** Quien captura contesta tres preguntas: ¿pasará la noche fuera?, ¿usará avión o autobús foráneo?, ¿saldrá o regresará fuera de su jornada? Con un Sí es Viaje; con tres No es Traslado y no pide autorización previa. Si un traslado termina con la noche fuera, se convierte en Viaje con urgencia (2.2).
- Arial en todos los documentos. Ningún documento que recibe la Empresa lleva marca AEXIS ni Axia.

---

## 1. Arquitectura

### 1.1 Activación

| Condición | Qué se genera |
|---|---|
| LINEA_ESTADO de Axia Compliance = Activa y COMPLIANCE_VT_ACTIVA = Sí | COMP-VT, COMP-VC, tarjetas (con COMPLIANCE_VT_TARJETA = Sí) y tablero |
| LINEA_ESTADO = Activa y COMPLIANCE_VT_ACTIVA = No | Nada de este bloque |
| LINEA_ESTADO ≠ Activa | Nada nuevo. Las comprobaciones abiertas se pueden terminar y exportar |

**COMPLIANCE_VT_ACTIVA:**
- **Forzada a Sí** con REPSE_EMPRESA = Sí o COMPLIANCE_VH_PROPIO = Con autorización. No se puede cambiar mientras exista la causa, que se muestra en pantalla.
- **Se propone Sí** con HIBRIDO_APOYO_MODO = Reembolso o con personas en el módulo de comisiones por ventas.
- **No pasa a No** con algún COMP-VC abierto, tarjetas sin devolver o saldos sin liquidar.

### 1.2 Bloques

1. **Implantación:** configuración, límites, generación, firma, publicación y acuse (2.1).
2. **Viajes:** solicitud, autorización, recursos, comprobación, revisión y liquidación (2.2 a 2.6).
3. **Traslados y días en casa:** comprobación periódica (2.7).
4. **Tarjetas:** entrega, cargos, bloqueo y devolución (2.8).
5. **Cumplimiento:** saldos vencidos, tablero y reportes (2.9; secciones 7 y 8).

### 1.3 Dependencias

| Necesita | De | Si no está |
|---|---|---|
| Registro de políticas y acuses por persona | Axia RH (RH-23 a) | El tablero calcula las firmas por su cuenta |
| Días de viaje como capa de la jornada esperada | Axia RH, módulo 9 v1.7, 3.1, punto 15 (atendido, v1.1) | Regla transitoria de 15.2 |
| TE_ORDEN | Axia RH, módulo 9 | La orden se carga como archivo y RH la captura |
| Autorización vigente del vehículo propio | COMP-VH y su especificación | COMPLIANCE_VH_PROPIO vacía cuenta como «No se permite» |
| Saldos y tarjeta en la baja | Axia RH, módulo 4 (RH-23 c y d) | Aviso a RH con la lista (7) |
| Generador por numeral, con clave y marca | Axia Plataforma (PL-22) | Solo opciones; no se ofrece «Pedir un cambio» |
| VIATICOS_LIMITES_FISCALES | Axia Plataforma (diccionario, 5) | Sin avisos fiscales; la pantalla lo dice. No se bloquea ningún viaje |
| Carátula e historial | Axia Plataforma (PL-19) | No se publica COMP-VT |

---

## 2. Procesos

### 2.1 Implantación (por empresa)

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | Configuración: responsable, puestos que autorizan, formas de pago, extranjero, plazos, propina y puestos que viajan | Consultoría AEXIS con el Administrador de la Empresa | Variables con fecha y usuario |
| 2 | Límites del anexo, con su fecha de vigencia. El sistema no propone importes y avisa si superan el límite deducible | Administrador de la Empresa | Tabla de límites con vigencia |
| 3 | Generación de COMP-VT en Borrador, con carátula y anexo | Sistema | Borrador |
| 4 | Fecha de vigencia (COMPLIANCE_VT_FECHA), resumen del cambio desde la versión 2 y «Revisada» | Administrador de la Empresa | COMPLIANCE_POL_REVISO_NOMBRE, _PUESTO y _FECHA |
| 5 | Firma de la Empresa. Si llega después de la fecha de vigencia, el sistema pide otra y regenera | REP_NOMBRE | Firmada por la Empresa |
| 6 | Publicación en el portal. (v1.2) Si la versión vigente de AVISO_PRIVACIDAD_PUBLICACION no incluye «viajes y gastos», el aviso ajustado se publica en el mismo acto | Sistema | Publicada |
| 7 | Firma de quienes están en el alcance (5.1). (v1.3) Si alguien se niega: constancia ante dos testigos | Cada persona; en la negativa, RH | COMPLIANCE_VT_ACUSE por persona, versión y tipo |

- **Altas y cambios de puesto:** si el puesto está en el alcance, COMP-VT llega como pendiente de firma.
- **Negativa a firmar (v1.3; COMP-VT 12.2):** RH la registra con fecha, dos testigos y archivo, con el bloque común de negativa del RIT. Vale desde su fecha, nunca hacia atrás; no genera falta. Si la persona firma después, se conservan las dos y rige la primera fecha.
- **Versión nueva:** la genera todo cambio de configuración que modifique el texto impreso, o un cambio aceptado de la Empresa (11.3). (v1.3) Firman de nuevo las personas del alcance solo si cambió alguno de los apartados 2 a 8 o se agregó una obligación en otro, como al activar los viajes al extranjero; en los demás casos (razón social, puesto responsable en 1.3, referencias) basta el aviso con registro de lectura. Sustituye la regla de firmar cada versión. No la generan el cambio de quien ocupa un puesto ni el de los límites.
- **Cambio de límites (COMP-VT 12.1 y 12.2):** no genera versión ni pide firma.
  1. El Administrador captura los importes y una fecha de vigencia que no puede ser anterior al día siguiente.
  2. El sistema emite una edición nueva del anexo, la publica y avisa a las personas del alcance, con registro de lectura.
  3. La edición anterior se conserva. Cada viaje usa los límites vigentes **el día en que se autorizó**.
  4. En la siguiente versión de la política se imprime la edición vigente.
- **Revisión anual de límites:** aviso al Administrador 11 meses después de COMPLIANCE_VT_LIMITES_FECHA. Puede confirmar «Sin cambios»; queda la fecha de la revisión.

### 2.2 Solicitud y autorización del viaje (COMP-VC, parte A)

| Paso | Qué pasa | Quién |
|---|---|---|
| 1 | Captura: motivo, cliente u orden de servicio si aplica, destino, salida y regreso con hora, transporte, si va a conducir, hospedaje, presupuesto por concepto y forma de pago de cada uno | Quien viaja, su jefatura o RH |
| 2 | Si la captura la jefatura, quien viaja recibe el viaje para conocerlo. Puede marcar «Tengo un impedimento» (TXT-VT-IMPEDIMENTO). El sistema no pregunta la causa | Quien viaja |
| 3 | Validaciones de 6.2 y comparación con los límites (5.3) | Sistema |
| 4 | Autorización, devolución para corregir o negativa con motivo | Quien autoriza (5.2) |
| 5 | Segunda autorización, si el presupuesto excede un límite o el viaje es al extranjero | Quien ocupa COMPLIANCE_VT_AUTORIZA_PUESTO |
| 6 | Firma de la persona, que confirma los recursos que recibe y la fecha límite | Quien viaja |
| 7 | Registro del depósito del anticipo o habilitación de la tarjeta, a más tardar el día hábil anterior a la salida | Responsable |

- **Impedimento:** el viaje regresa a la jefatura para cambiar la fecha o a la persona, o para confirmarlo después de hablar con ella. El sistema solo guarda que existió y qué se resolvió. No genera ninguna falta ni sugerencia de expediente.
- **Sin acuse ni constancia de la política, o sin firma de la parte A (COMP-VT 6.4; v1.3):** no se entrega anticipo ni tarjeta. El viaje no se bloquea: la Empresa paga directamente, y lo que la persona gaste con su dinero se le reembolsa.
- **Urgencia (COMP-VT 2.5):** la jefatura registra el viaje a más tardar el día hábil siguiente a la autorización, con la captura del mensaje. Queda como «Autorizado por urgencia». Vencido ese plazo, el registro sigue abierto, con aviso a RH; los gastos no se rechazan por esa causa.
- **Quien no puede adelantar un gasto (v1.3; COMP-VT 6.2):** opción «No puedo adelantar este gasto» en la solicitud, sin pedir la causa. El concepto pasa a pago directo de la Empresa y avisa al responsable.
- **Vehículo rentado (v1.3; COMP-VT 4.2):** con VEHICULOS_ASIGNADOS = Sí rige COMP-VH. En los demás casos la autorización lo incluye y pide confirmar seguro de daños a terceros y licencia vigente (V29); las fotografías de recepción y devolución se adjuntan a la comprobación.
- **Negativa a viajar (v1.3; COMP-VT 2.4):** el sistema no la califica. Si la jefatura confirma el viaje después del impedimento y la persona no viaja, avisa a RH, que la escucha y decide.
- **Habitación compartida:** se elige a la otra persona y cada una responde en su portal. Si alguna no acepta o no contesta antes de la autorización, el viaje sigue con habitación individual. La jefatura solo ve el resultado «Individual», nunca quién no aceptó.

### 2.3 Cambios y cancelación

| Caso | Qué hace el sistema |
|---|---|
| Cambia el destino, las fechas o el presupuesto antes de salir | Nueva autorización. La anterior queda en la bitácora |
| El regreso se retrasa (COMP-VT 2.7) | La persona o su jefatura captura el regreso efectivo; se recalcula la fecha límite (5.4) y se avisa. Si el gasto adicional excede el presupuesto, pasa por autorización, sin suspender el pago de lo indispensable |
| El regreso se retrasa por accidente, enfermedad o delito | Casilla «Emergencia», sin datos de salud. Los gastos adicionales de regreso no se comparan con los límites (COMP-VT 8.2) |
| Se cancela | Motivo de lista: Decisión de la Empresa · Causa de fuerza mayor · Causa personal justificada · Causa personal por revisar. Los recursos se devuelven en tres días hábiles. Los cargos por cancelar los paga la Empresa; en el último caso, RH escucha a la persona antes de decidir |
| La persona prolonga su estancia por motivos personales | Se captura la fecha en que termina el trabajo. Para los límites y el plazo cuenta esa fecha |

### 2.4 Comprobación (COMP-VC, partes B y C)

| Paso | Qué pasa | Quién |
|---|---|---|
| 1 | Registra cada gasto desde el celular, durante el viaje o al volver: fecha, concepto, lugar, importe, forma de pago y archivo (PDF y XML, o fotografía) | Quien viaja |
| 2 | Lee del XML el UUID, el RFC de quien emite y de quien recibe, la fecha, el total y la forma de pago. Aplica las validaciones de 6.3 | Sistema |
| 3 | Captura el regreso efectivo y una línea sobre el trabajo realizado | Quien viaja |
| 4 | Muestra el saldo provisional (5.5) y, si hay importe por devolver, los datos de la cuenta de la Empresa | Sistema |
| 5 | Firma y envía | Quien viaja |

- La jefatura confirma en su bandeja que el trabajo se realizó (COMP-VT 10.2). Si no contesta en el plazo de revisión, la comprobación sigue y la omisión queda registrada. (v1.3) La parte C imprime «Confirmado en el sistema el {fecha y hora}» o «Sin confirmar».
- **La parte B se cierra con la firma de la persona (v1.3).** Lo que captura la Empresa después (gastos aprobados y no aceptados, saldo, devolución y reembolso) va en la parte C y no altera lo firmado. Si la persona corrige un gasto, firma otra vez la parte B; se conservan las dos.
- **Sin comprobante fiscal (COMP-VT 7.3):** exige evidencia y una explicación breve. No se admite en hospedaje ni en boletos de avión.

### 2.5 Revisión

1. El responsable aprueba, rechaza o pide aclarar **gasto por gasto**, en COMPLIANCE_VT_DIAS_REVISION días hábiles. Rechazar y pedir aclaración exigen una razón.
2. La persona tiene tres días hábiles para responder o corregir.
3. El responsable resuelve en un plazo igual al de revisión, contado desde la respuesta o desde que vence el plazo para darla (COMP-VT 7.5). Sin respuesta de la persona, resuelve con lo que hay.
   - **Desacuerdo (v1.3):** la persona puede pedir la revisión de RH dentro de tres días hábiles, con «No estoy de acuerdo». El gasto pasa a «En aclaración con RH», sale del saldo y no se cobra mientras tanto. RH resuelve con motivo en COMPLIANCE_VT_DIAS_REVISION días hábiles. Si RH es quien viaja, resuelve el Administrador de la Empresa. No pedirla no extingue el derecho a reclamar.
4. Un gasto por encima del límite sin autorización previa se puede aprobar con la explicación de COMP-VT 3.4 y la segunda autorización (5.2).
5. Si el gasto parece falso, ajeno o repetido, el responsable usa «Turnar a RH». El sistema no califica la conducta ni avisa a la persona que hay una sospecha; el gasto queda «En aclaración con RH» y el resto de la comprobación continúa.

### 2.6 Liquidación

| Resultado de 5.5 | Qué sigue |
|---|---|
| Saldo a favor de la Empresa | La persona deposita dentro del plazo de comprobación y carga el comprobante. Lo que resulte de un rechazo, dentro de los tres días hábiles siguientes a la resolución |
| Saldo a favor de la persona | El responsable registra la transferencia dentro de COMPLIANCE_VT_DIAS_REEMBOLSO días hábiles desde la aprobación, separada del salario |
| Cero | Se cierra |

- Los saldos de viajes distintos no se compensan entre sí, salvo que la persona lo acepte en ese momento.
- **Comprobación tardía (COMP-VT 7.7; v1.3):** nunca se rechaza por tardía. La revisión y el reembolso usan los mismos plazos, contados desde la entrega. Sustituye «el siguiente ciclo», que no estaba definido.
- **Terminación de la relación de trabajo (COMP-VT 7.9; v1.3):** la comprobación vence el último día laborado; si no es posible, en el plazo de 5.4. Lo aprobado se paga a más tardar con el finiquito, en renglón separado; lo que se apruebe después, en COMPLIANCE_VT_DIAS_REEMBOLSO. La persona conserva el acceso para comprobar hasta que se cierre.

### 2.7 Traslados y días en casa

1. La persona agrega gastos durante el periodo; el sistema los agrupa solo.
2. Al cerrar la semana o el mes con gastos, se crea la tarea de firmar y enviar la parte B.
3. En cada traslado se captura quién lo ordenó o la orden de servicio. La jefatura confirma los de su equipo en una sola pantalla.
4. Los alimentos solo se aceptan con la autorización de la jefatura (COMP-VT 3.1 c).
5. En «Días en casa» solo se admiten los conceptos que el contrato reembolsa, y solo por los días en casa registrados.
6. Revisión y liquidación: 2.5 y 2.6.

### 2.8 Tarjetas (solo con COMPLIANCE_VT_TARJETA = Sí)

| Momento | Qué pasa |
|---|---|
| Alta | El responsable registra banco, últimos cuatro dígitos, límite y persona a cargo. **Nunca** el número completo, la vigencia, el NIP ni el código de seguridad (V20) |
| Entrega permanente | La persona firma la fila de la tarjeta en el inventario de la carta responsiva (RH-23 d) |
| Entrega para un viaje | La firma de la parte A de COMP-VC es el acuse |
| Cargos | Se capturan a mano o se importa el estado de cuenta (CSV o XLSX). El sistema los empareja con los gastos por importe exacto y fecha, con margen de tres días naturales; lo demás lo empareja la persona |
| Cargo sin gasto | Aviso a la persona para comprobarlo o marcarlo «Personal por error» o «No lo reconozco» |
| Personal por error | Tres días hábiles para reintegrar. No genera falta ni expediente |
| No reconocido | Se excluye del saldo mientras el banco lo aclara. No se cobra a la persona |
| Robo, extravío o clonación | Botón «Reportar mi tarjeta», con el teléfono de bloqueo. Guarda fecha y hora del aviso. Los cargos posteriores al aviso no se le atribuyen |
| Comprobación vencida | Aviso al responsable para suspenderla. La plataforma no la bloquea en el banco |
| Devolución | El responsable registra la fecha. En la baja, aviso el mismo día para bloquearla y recogerla |

### 2.9 Saldos vencidos

1. Al vencer la fecha límite: aviso a la persona ese día y a RH el día hábil siguiente.
2. Se detienen el anticipo y la tarjeta para viajes nuevos, no los viajes ni el pago directo (COMP-VT 6.4).
3. Alertas a RH a los 10 y a los 20 días naturales de la fecha límite, con la fecha en que se cumple el mes (LFT, art. 517, fr. I).
4. **RH decide (EV3):** dar un plazo mayor, formalizar un acuerdo, abrir un expediente o cerrar el caso sin acción. El sistema no elige ni sugiere una sanción.
5. **Descuento:** estos registros nunca generan uno. RH lo captura en Axia RH solo con el acuerdo firmado (RH-23 b). **Ningún documento, aviso o pantalla que vea la persona menciona ese acuerdo**, salvo el propio acuerdo cuando RH se lo presente.
6. Lo que al cierre del ejercicio siga sin comprobar ni devolver va a la lista del contador (9.4).

---

## 3. Pantallas

| # | Pantalla | Quién | Contenido |
|---|---|---|---|
| 3.1 | «Viáticos: configuración» | Consultoría y Administrador de la Empresa | Pasos 1 y 2 de 2.1 en preguntas; vista previa; estado de la versión; límites con historial; «Pedir un cambio» |
| 3.2 | «Mis viajes y gastos» | Persona Trabajadora | Viajes, traslados y días en casa; «Agregar gasto» con cámara; saldo y fecha límite; «Reportar mi tarjeta»; límites vigentes |
| 3.3 | «Viajes del equipo» | Jefaturas | Por autorizar, impedimentos, traslados por confirmar y trabajo realizado por confirmar |
| 3.4 | «Gastos de viaje» | Responsable | Recursos por entregar, comprobaciones por revisar, reembolsos por pagar, devoluciones por confirmar y tarjetas |
| 3.5 | «Comprobaciones vencidas» | RH | Saldos vencidos con los días que faltan para el mes, gastos turnados y saldos de personas en proceso de baja |
| 3.6 | «Reporte para el contador» | Área contable, responsable y Administrador | Exportación de 9.4 |

Con COMPLIANCE_VT_TARJETA y COMPLIANCE_VT_ANTICIPO en No, la pantalla 3.1 muestra TXT-VT-SINRECURSOS y pide confirmar.

---

## 4. Estados

### 4.1 COMP-VC (COMPLIANCE_VC_ESTADO)

| Estado | Entra cuando | Sale a | Color |
|---|---|---|---|
| Borrador | Se crea | Por autorizar; Cancelado | Gris |
| Por autorizar | Se envía | Autorizado; Borrador (devuelto); No autorizado; Cancelado | Ámbar |
| Autorizado | Con todas las autorizaciones de 5.2 | En viaje, el día de la salida; Cancelado | Azul |
| En viaje | Llega la salida | Por comprobar, al registrar o cumplirse el regreso | Azul |
| Por comprobar | Regreso, o cierre de la semana o del mes | En revisión; Vencido | Ámbar |
| Vencido | Pasa la fecha límite sin envío | En revisión; Cerrado sin comprobar (RH) | Rojo |
| En revisión | Se firma la parte B | Por aclarar; Por liquidar; Cerrado | Azul |
| Por aclarar | El responsable pide aclaración o rechaza | En revisión | Ámbar |
| Por liquidar | Hay saldo | Cerrado | Ámbar; rojo si vence el plazo de 2.6 |
| Cerrado | Saldo cero, depósito o reembolso registrado | — | Verde |
| Cerrado sin comprobar | RH lo resuelve con motivo | — | Gris |
| No autorizado · Cancelado | Decisión con motivo; con recursos entregados, espera su devolución | — | Gris |

Los tipos Traslados y Días en casa empiezan en Por comprobar.

### 4.2 Gasto (COMPLIANCE_VC_GASTO_ESTADO)
Capturado → Aprobado · Por aclarar · No aceptado · En aclaración con RH. Un gasto Aprobado solo se reabre con motivo y antes de Cerrado.

### 4.3 Tarjeta (COMPLIANCE_VT_TARJETA_ESTADO)
Disponible → A cargo → Suspendida · Reportada → Devuelta · Baja. Solo hay una persona a cargo por tarjeta.

### 4.4 Documentos

| Documento | Estados |
|---|---|
| COMP-VT | Borrador → Revisada → Firmada por la Empresa → Publicada → Sustituida |
| Anexo de límites | Programado → Vigente → Sustituido |

---

## 5. Reglas de cálculo

### 5.1 Quién debe firmar la política (EV1)
COMPLIANCE_VT_ALCANCE(persona) = Sí si se cumple alguna:
1. su puesto está en COMPLIANCE_VT_PUESTOS;
2. tiene un COMP-VC de cualquier tipo;
3. es jefatura de alguien de los casos 1 o 2;
4. es responsable o autoriza conforme a 5.2.

Con REPSE_EMPRESA = Sí, el sistema propone marcados en COMPLIANCE_VT_PUESTOS los puestos con personal REPSE. La Empresa puede desmarcar los que no se trasladan entre instalaciones.

COMPLIANCE_VT_ACUSE_VIGENTE(persona) = Sí si tiene acuse de la versión Publicada vigente **o** de una anterior, cuando ninguna posterior cambió los apartados 2 a 8 ni agregó una obligación en otro (v1.3; COMP-VT 12.2). Se calcula con COMPLIANCE_VT_APARTADOS_CAMBIADOS. **La constancia de negativa cuenta como acuse** desde su fecha, si tiene dos testigos y archivo; tipos «Firma» y «Constancia de negativa», los mismos valores que COMP-CE, COMP-AN, COMP-EM y COMP-TI. En pantallas, tablero y exportaciones, la constancia nunca aparece como firma. En la alerta del transitorio quinto y para la conducta 21 cuentan solo las personas del alcance. La conducta 59 no depende de este acuse.

### 5.2 Quién autoriza

| Paso | Autoriza | Si es la misma persona que viaja, o el puesto está vacante |
|---|---|---|
| Primera autorización | PERSONA_JEFATURA | Quien ocupa COMPLIANCE_VT_AUTORIZA_PUESTO |
| Segunda autorización (exceso de límite, extranjero) | Quien ocupa COMPLIANCE_VT_AUTORIZA_PUESTO | Administrador de la Empresa |
| Revisión de la comprobación y reembolso | Responsable | Administrador de la Empresa |

- Si viaja el Administrador, lo suple el representante legal o quien este designe (usuarios, 6). Lo mismo si la persona no tiene jefatura y ocupa ella misma COMPLIANCE_VT_AUTORIZA_PUESTO: autoriza el Administrador.
- (v1.3) COMP-VT 2.2 lo dice en el texto: otra persona que la Empresa designa. Esta tabla es esa designación.
- Nadie interviene en su propio COMP-VC. La excepción de las reglas de pantallas y documentos, 4.13 («incluso quien elaboró el documento»), **no aplica** aquí.
- Si una misma persona puede dar las dos autorizaciones, se registra una sola con las dos calidades.

### 5.3 Límite por viaje

| Concepto | Límite |
|---|---|
| Alimentos | Importe por día × días naturales entre la salida y el regreso, ambos incluidos. Al comprobar se compara **cada día** |
| Hospedaje | Importe por noche × noches; importe alto si el destino está en COMPLIANCE_VT_CIUDADES_ALTAS. Al comprobar se compara cada noche |
| Transporte en la localidad | Importe por día × días. Al comprobar se compara cada día (v1.3; COMP-VT 3.2) |
| Lavandería | Solo con más de cinco noches: importe × semanas o fracción |
| Vehículo propio | Tarifa × kilómetros de la ruta autorizada |
| Extranjero | Importes del extranjero, en pesos |
| Transporte al destino, casetas, estacionamiento y otros | Sin límite en el anexo: rige el presupuesto autorizado |

La propina se acepta hasta COMPLIANCE_VT_PROPINA_MAX % del consumo antes de propina. El excedente no se acepta; el resto del gasto sí.

### 5.4 Fechas límite

| Plazo | Cálculo |
|---|---|
| Comprobación de un viaje (COMPLIANCE_VC_FECHA_LIMITE) | Regreso efectivo + COMPLIANCE_VT_DIAS_COMPROBACION días hábiles. Nunca antes de la fecha que la persona firmó en la parte A |
| Comprobación de traslados | Domingo de la semana + COMPLIANCE_VT_DIAS_COMPROBACION días hábiles |
| Comprobación de días en casa | Último día del mes + COMPLIANCE_VT_DIAS_COMPROBACION días hábiles |
| Aclaración | 3 días hábiles desde que se pide |
| Resolución (v1.3) | COMPLIANCE_VT_DIAS_REVISION desde la respuesta o desde que venció su plazo |
| Revisión de RH (v1.3) | 3 días hábiles para pedirla; COMPLIANCE_VT_DIAS_REVISION para resolver |
| Terminación (v1.3) | Último día laborado; si no es posible, el plazo del viaje, de la semana o del mes |
| Revisión y reembolso | COMPLIANCE_VT_DIAS_REVISION desde el envío; COMPLIANCE_VT_DIAS_REEMBOLSO desde la aprobación |
| Cancelación y cargo personal | 3 días hábiles desde la cancelación o el cargo |
| Mes para actuar | Un mes calendario desde la fecha límite. Es informativo: RH confirma desde cuándo se conoció el hecho |

### 5.5 Saldo

**Saldo = (Recursos + Cargos) − (gastos aprobados pagados con recursos o con dinero propio + gastos aprobados pagados con tarjeta) − devoluciones ya hechas**

- Positivo: lo devuelve la persona. Negativo: lo reembolsa la Empresa.
- No entran los pagos directos de la Empresa, los cargos no reconocidos ni los gastos en aclaración con RH.
- El retiro de efectivo con tarjeta suma en Recursos, no en Cargos.

### 5.6 Gastos sin comprobante fiscal
Por persona, el límite es el menor de:
1. 20 % del total de viáticos que ella erogó en ese viaje, sin contar los pagos directos de la Empresa; y
2. $15,000 menos lo ya aceptado sin comprobante en el ejercicio.

Las dos cifras salen de VIATICOS_LIMITES_FISCALES (12.4). El excedente solo se aprueba con la segunda autorización y se marca para el contador. Si otro gasto del viaje se pagó en efectivo, aviso al contador: la regla fiscal pide que el resto se pague con tarjeta.

### 5.7 Moneda extranjera
Con tarjeta, el importe en pesos del cargo. En efectivo, el de la compra de la moneda, si la persona carga el comprobante (v1.3; COMP-VT 9.2; CFF, art. 20). Si no, el tipo de cambio que el Banco de México publicó en el Diario Oficial para ese día o, si no hubo publicación, el último anterior. Lo captura la persona y lo confirma el responsable.

### 5.8 Avisos fiscales
Son informativos, no bloquean ni reducen lo que se paga a la persona, y solo los ven el responsable, el Administrador y el área contable:
- límite de la Empresa o gasto mayor que el importe deducible;
- destino dentro de la franja de 50 kilómetros, según lo que marque quien captura;
- alimentos sin comprobante de hospedaje ni de transporte; o solo con el de transporte y sin tarjeta de crédito de quien viaja;
- gasto en efectivo mayor que el importe permitido, o combustible en efectivo;
- tarifa por kilómetro, o kilómetros del año, por encima de lo deducible;
- comprobante a nombre de la persona y no de la Empresa.

### 5.9 Conservación (TABLA_CONSERVACION)

| Documento | Plazo | Inicio |
|---|---|---|
| COMP-VT, ediciones del anexo y acuses | PAGO_CONSERVACION_ANIOS años, nunca menos que ANIOS_CONSERVACION_DISCIPLINARIOS | Declaración anual del ejercicio en que se sustituye |
| COMP-VC, comprobantes, autorizaciones, cargos y saldos | PAGO_CONSERVACION_ANIOS años | Declaración anual del ejercicio del viaje |
| Registro de tarjetas | Igual que COMP-VC | Declaración anual del ejercicio de la devolución |
| Respuestas sobre habitación compartida | Las aceptadas, igual que COMP-VC. Las no aceptadas se eliminan al autorizar el viaje | — |

**Inicio (v1.3; COMP-VT 11.2; CFF, art. 30):** la fecha en que la Empresa presentó la declaración anual de ese ejercicio o, si no se captura, la fecha límite legal para presentarla. Nunca el 31 de diciembre. **(v1.3.1) Se usa el «cierre fiscal» de Axia RH** (`axia-rh/especificaciones/parametros/conservacion-axia-rh.md`, sección 2, regla 1): la fecha más tardía entre el 30 de abril del año siguiente al ejercicio, o el siguiente día hábil, y la presentación de la declaración anual, si consta; con complementarias, la última. No se pide un dato nuevo. Si la declaración se presentó antes del 30 de abril, el sistema conserva unas semanas más que el mínimo del 11.2; nunca menos.

Lo ligado a un procedimiento o reclamación se retiene hasta que concluya (CONS_RETENCION).

---

## 6. Validaciones

### 6.1 Configuración

| # | Regla | Efecto |
|---|---|---|
| V1 | COMPLIANCE_VT_RESPONSABLE y COMPLIANCE_VT_AUTORIZA_PUESTO obligatorios y distintos entre sí | Bloqueo |
| V2 | Rangos: _DIAS_AVISO 1 a 10; _DIAS_COMPROBACION 3 a 10; _DIAS_REVISION 1 a 5; _DIAS_REEMBOLSO 1 a 10; _PROPINA_MAX 0 a 15 | Bloqueo |
| V3 | COMPLIANCE_VT_TARJETA y COMPLIANCE_VT_ANTICIPO contestadas; con tarjeta, teléfono de bloqueo | Bloqueo |
| V4 | Límites de alimentos, hospedaje, transporte y lavandería mayores que 0; los del extranjero con COMPLIANCE_VT_EXTRANJERO = Sí; la tarifa con COMPLIANCE_VH_PROPIO = Con autorización; el importe alto si hay ciudades altas, y mayor que el general | Bloqueo |
| V5 | COMPLIANCE_VT_PUESTOS puede quedar vacía | Aviso: «Cada persona firmará antes de su primer viaje» |
| V6 | COMP-VT no se publica sin fecha de vigencia, «Revisada» y firma de la Empresa | Bloqueo |

### 6.2 Solicitud

| # | Regla | Efecto |
|---|---|---|
| V7 | Regreso no anterior a la salida; no se empalma con otro viaje, vacaciones, incapacidad, licencia o suspensión de la persona. El sistema no dice a la jefatura el motivo de la ausencia | Bloqueo |
| V8 | Destino en el extranjero con COMPLIANCE_VT_EXTRANJERO = No | Bloqueo con TXT-VT-EXTRANJERO |
| V9 | Al extranjero: casillas de pasaporte vigente, visa o permiso si se requiere, y seguro médico de viaje | Sin ellas no pasa a Autorizado |
| V10 | «Vehículo propio» solo con COMPLIANCE_VH_PROPIO = Con autorización y autorización vigente de la persona en COMP-VH | No se ofrece |
| V11 | Con pernocta y menos de COMPLIANCE_VT_DIAS_AVISO días hábiles | Pide marcar «Urgencia» con motivo; no bloquea |
| V12 | Conducción o trabajo fuera de la jornada: TE_ORDEN ligada, capturada antes | Sin ella no pasa a Autorizado, salvo urgencia |
| V13 | Jornada, horas extra y conducción de un mismo día suman más de 12 horas | Bloqueo; se propone pasar la noche fuera o cambiar el horario |
| V14 | El viaje toca el día de descanso semanal o un descanso obligatorio | Aviso a quien autoriza con TXT-VT-DESCANSO; no bloquea |
| V15 | Más de 30 días seguidos en el mismo destino | Aviso a RH: valorar una asignación o un cambio de condiciones |
| V16 | Habitación compartida: dos aceptaciones; nunca entre una persona y alguien de su línea de jefatura | No se ofrece |
| V17 | Comprobación vencida, política sin acuse ni constancia, o parte A sin firma (v1.3) | No se ofrecen anticipo ni tarjeta; TXT-VT-SINANTICIPO |
| V18 | Presupuesto o gasto por encima del límite | Segunda autorización |
| V28 (v1.3) | Las tres preguntas de la sección 0, contestadas | Sin ellas no se crea el registro; deciden COMPLIANCE_VC_TIPO |
| V29 (v1.3) | Vehículo rentado con VEHICULOS_ASIGNADOS ≠ Sí: casillas de seguro de daños a terceros y licencia vigente de quien conduce | Sin ellas no pasa a Autorizado, salvo urgencia; entonces se confirman antes de recibir el vehículo |

### 6.3 Comprobación y tarjetas

| # | Regla | Efecto |
|---|---|---|
| V19 | UUID ya usado en cualquier COMP-VC de la Empresa | Bloqueo del gasto; TXT-VT-REPETIDO |
| V20 | Campo de tarjeta con más de cuatro dígitos, o texto libre con 13 a 19 dígitos seguidos | Bloqueo; no se guarda |
| V21 | Fecha del gasto fuera del viaje, con un día de margen antes y después | Pide explicación; no bloquea |
| V22 | RFC de quien recibe distinto de PATRON_RFC | Aviso; no bloquea (Reglamento de la LISR, art. 57) |
| V23 | Hospedaje o avión sin comprobante fiscal | No se puede enviar como «Sin comprobante»; pide el comprobante o la explicación para aclaración |
| V24 | Gasto sin comprobante fiscal que rebasa 5.6 | Segunda autorización |
| V25 | Concepto de bebidas alcohólicas, entretenimiento, acompañantes o multas | El responsable lo separa. Una multa se turna a COMP-VH, 8 |
| V26 | Rechazo o aclaración sin razón de al menos 20 caracteres | No se guarda |
| V27 | Cierre con cargos de tarjeta sin emparejar | Bloqueo, salvo los «No reconocidos», que siguen su propio curso |

El sistema no consulta al SAT si el comprobante está vigente. Si Axia Plataforma ofrece esa consulta, se agrega como aviso.

---

## 7. Plazos y avisos

| Evento | Aviso a | Cuándo |
|---|---|---|
| Viaje por autorizar | Quien autoriza | Al enviarse; recordatorio al día hábil siguiente y dos días hábiles antes de la salida |
| Viaje asignado, autorizado, devuelto o no autorizado | Quien viaja | En el momento |
| Recursos por entregar | Responsable | Al firmarse la parte A; recordatorio dos días hábiles antes de la salida |
| Recursos sin entregar | Responsable y Administrador | El día hábil anterior a la salida, a las 12:00 |
| Regreso | Quien viaja | El día del regreso: TXT-VT-REGRESO |
| Comprobación por vencer | Quien viaja | Un día hábil antes y el día límite |
| Comprobación vencida | Quien viaja; RH | El día límite al cierre; el día hábil siguiente (COMP-VT 10.3) |
| Mes para actuar | RH | A los 10 y 20 días naturales de la fecha límite |
| Comprobación por revisar; aclaración por responder | Responsable; quien viaja | En el momento y un día hábil antes de vencer |
| Gasto resuelto en contra (v1.3) | Quien viaja | En el momento: TXT-VT-DESACUERDO |
| Desacuerdo por revisar (v1.3) | RH | En el momento y un día hábil antes de vencer |
| Reembolso por vencer y vencido | Responsable; Administrador al vencer | Un día hábil antes; el día siguiente |
| Reembolso con 30 días naturales de atraso | Administrador y Consultoría | Una vez, y después cada mes. La persona tiene un año para reclamarlo |
| Cargo sin gasto | Quien tiene la tarjeta | Al importar el estado de cuenta |
| Tarjeta reportada | Responsable y Administrador | En el momento |
| Baja con saldos o tarjeta | RH, responsable y, desde la v1.3, la persona, con lo que le falta por comprobar | El día en que se captura la baja |
| Emergencia registrada (v1.3; COMP-VT 8.2) | RH | En el momento, sin datos de salud |
| Límites sin revisar | Administrador | A los 11 y 12 meses |
| Edición nueva del anexo | Personas del alcance | Al publicarse |
| Firma pendiente de COMP-VT | Persona | A los 5 y 10 días naturales; después, semanal |

Los correos solo dicen que hay un pendiente en la plataforma. Nunca llevan destino, fechas del viaje, importes, compañía de habitación ni motivos (notificaciones, 5.1).

---

## 8. Tablero de cumplimiento

**Categoría:** «Viáticos y traslados».

| ID | Obligación | Fuente | Cumple con | Regularizable (plan anual) | Referencia |
|---|---|---|---|---|---|
| CMP-VT-01 | Política publicada | RIT, arts. 4 y 9 [OBL con REPSE_EMPRESA = Sí]; en las demás, [REC] | COMP-VT Publicada | Sí | 1 mes |
| CMP-VT-02 | Acuses | RIT, art. 4 [OBL para exigirla] | 100 % del alcance con acuse vigente (cuenta la constancia de negativa, v1.3); ámbar desde 90 % | Sí | 1 mes |
| CMP-VT-03 | Límites revisados | COMP-VT 12.1 | Revisión en los últimos 12 meses | Sí | 1 mes |
| CMP-VT-04 | Comprobaciones al día | COMP-VT 7 | Ninguna vencida; ámbar si hay alguna; rojo si alguna pasa de un mes sin resolución de RH | No (operativa) | — |
| CMP-VT-05 | Reembolsos en plazo | COMP-VT 7.6 | Ninguno vencido | No (operativa) | — |
| CMP-VT-06 | Tarjetas bajo control | COMP-VT 6.5 y 6.8 | Ninguna a cargo de una persona dada de baja; ninguna reportada sin cierre | No (operativa) | — |

Los viajes, destinos y saldos individuales no entran al tablero más que como conteo. El plan anual no lleva importes.

---

## 9. Integraciones

### 9.1 Axia RH
- **Registro de políticas:** versión, fecha y acuse, con su tipo (v1.3; RH-50). Esta línea entrega a Axia RH, por persona y al día, quién debe firmar (COMPLIANCE_VT_ALCANCE) y quién tiene acuse vigente (COMPLIANCE_VT_ACUSE_VIGENTE). Sin esa lista, Axia RH no asigna la firma ni ofrece la conducta 21 (RIT v2.2; respuesta de Axia RH del 22/12/2026, punto 1).
- **Módulo 9:** recibe por persona los viajes en estado Autorizado o En viaje (COMPLIANCE_VC_ESTADO), con salida, regreso y lugar, **sin gastos ni hospedaje** (v1.1). El efecto está en 15.2. Entrega TE_ORDEN y los días en casa registrados.
- **Trayecto como pasajero (VT3):** no se envía como jornada ni como hora extra (módulo 9, 4.1, punto 4). Si la persona registra tiempo trabajado durante el trayecto, el módulo 9 lo trata como a cualquier otro (RIT, art. 18): lo laborado se paga.
- **Módulo 4 (baja; 7.7, reglas 8 y 9):** saldo por comprobar, reembolso pendiente y tarjeta por devolver. No bloquean el finiquito. El reembolso pendiente se paga a más tardar con el finiquito, como renglón separado; ahora lo dice también COMP-VT 7.9 (v1.3). Al registrarse la devolución de la tarjeta, Axia RH avisa y aquí pasa a Devuelta.
- **Prenómina (módulo 9, 8.1):** al pasar un COMP-VC a Cerrado o Cerrado sin comprobar se entrega lo entregado, lo comprobado y lo no comprobado, como dato informativo para el CFDI de nómina. Las claves las confirma el contador.
- **Descuentos:** solo con el acuerdo firmado que RH captura en Axia RH (DESCUENTO_ORIGEN = Gastos de viaje reconocidos), ligado al COMP-VC y vencido el plazo de comprobación.
- **Expediente disciplinario:** «Abrir expediente» desde 3.5 lleva la fecha límite, la solicitud y los comprobantes. RH elige la conducta. No lleva la habitación ni la palabra «sospecha».
- **INC-1:** un accidente durante el viaje se registra ahí; COMP-VC solo guarda la casilla «Emergencia».

### 9.2 Otras políticas de esta línea
- **COMP-VH:** entrega COMPLIANCE_VH_PROPIO y COMPLIANCE_VH_PROPIO_VIGENTE por persona (nombre propuesto por esa especificación). Se lee **a la fecha del viaje**: si la autorización vence después, los kilómetros recorridos se pagan. (v1.3) Los vehículos rentados siguen COMP-VH solo con VEHICULOS_ASIGNADOS = Sí; en los demás casos, COMP-VT 4.2.
- **COMP-PF:** el aviso de descanso entre jornadas usa su regla (RH-20 c); aquí no se repite.
- **COMP-AN:** los gastos con clientes o autoridades se dirigen a su registro de regalos y atenciones; no se capturan en COMP-VC. (v1.3) Un viaje que ofrece pagar un tercero sigue COMP-AN 5.4 c) y su registro.
- **COMP-CD:** COMP-VT 11.1 imprime CANAL_DENUNCIAS. Ningún dato de una denuncia llega a este bloque.

### 9.3 Axia REPSE
- COMP-VC guarda cliente y orden de servicio. Axia REPSE lee folio, persona, cliente, fechas y estado, para la evidencia del servicio. No lee importes de la persona, comprobantes ni habitación.
- Lo que el cliente deba o pague no cambia lo que la Empresa paga a la persona.

### 9.4 Contador
Exportación por mes y por ejercicio (XLSX): persona, folio, fechas, entregado, comprobado con y sin comprobante fiscal, devuelto, reembolsado, por comprobar, UUID y avisos de 5.8. Los importes por comprobar al cierre se listan aparte, para que decida si son ingreso de la persona. No incluye el motivo del viaje.

### 9.5 Axia CYA y Axia NOMs
Ninguna. No hay curso ni requisito de NOM; basta la ayuda en pantalla.

---

## 10. Privacidad y accesos

| Quién | Ve | No ve |
|---|---|---|
| Persona Trabajadora | Todo lo suyo | Lo de otras personas |
| Jefatura | Viajes de su equipo: fechas, destino, presupuesto y trabajo realizado | Comprobantes, saldos, tarjeta, y quién no aceptó compartir habitación |
| Responsable | Recursos, comprobaciones y tarjetas | Expedientes y acuerdos de pago |
| Quien da la segunda autorización | El viaje o gasto que autoriza | Lo demás |
| RH | Todo lo de este bloque | — |
| Área contable | Comprobantes, saldos y exportación | Impedimentos, habitación compartida y expedientes |
| Administrador de la Empresa | Configuración, tablero, totales y vencidos; y lo que autorice o revise en suplencia | Habitación compartida |
| Consultoría AEXIS | Configuración, documentos y tablero | Comprobantes y destinos individuales, salvo soporte con bitácora |

- **Sin ubicación en tiempo real** ni lectura de los metadatos de ubicación de las fotografías: se eliminan al cargarlas.
- Junto al archivo: «Carga solo el comprobante. Tapa los datos de tu tarjeta personal y los de otras personas».
- Cada consulta de RH, del área contable y de Consultoría a un COMP-VC queda en la bitácora.
- **Aviso de privacidad integral (v1.1).** El de Axia RH ya cubre los viajes, los gastos, la cuenta de reembolso y los últimos cuatro dígitos de la tarjeta (2 c, 2 d y 3 c), con COMPLIANCE_VT_ACTIVA = Sí. COMP-VT se publica junto con él, con registro de lectura; así queda siempre **antes del primer COMP-VC de la Empresa**. Si falta, la pantalla 3.1 lo muestra a Consultoría como pendiente y no se publica la política. (v1.2) El sistema lo comprueba en AVISO_PRIVACIDAD_PUBLICACION. A quien no lo haya leído se le muestra al abrir su primera solicitud, sin impedírsela.

---

## 11. Documentos

### 11.1 Catálogo

| Código | Documento | Firma o aprobación | Folio | Carátula |
|---|---|---|---|---|
| COMP-VT | Política de viáticos y traslados, con tres anexos: límites, diagrama y documentos de referencia (v1.3) | Representante legal; personas del alcance | No; versión | **Sí** |
| Anexo suelto | Edición nueva de los límites, entre versiones | Aprueba el Administrador; registro de lectura | No; fecha de vigencia | No; título, razón social y fecha |
| COMP-VC | Autorización y comprobación de gastos de viaje | Persona Trabajadora, partes A y B. Quien autoriza, confirma, aprueba un exceso y revisa: aprobación con su usuario (EV2) | COMP-VC-AAAA-NNNNN | No |

- **Carátula de COMP-VT:** la de `modelos/Carátula de las políticas.md`, sin variantes. Título «Política de viáticos y traslados»; clave COMP-VT; versión COMPLIANCE_VT_VERSION; vigencia COMPLIANCE_VT_FECHA; aplica a «Quienes viajan o se trasladan por encargo de la Empresa y quienes autorizan o revisan sus gastos» (v1.3). El historial toma los apartados de COMPLIANCE_VT_APARTADOS_CAMBIADOS; el de límites cuenta como «Anexo 1». El texto empieza en la página 2. DOC_MEMBRETE = Ninguno.
- **Numeración.** Al omitirse 1.5, 6.5 a 6.8 o el apartado 9, el sistema renumera y ajusta las remisiones, también en los Anexos 2 y 3. Los numerales 4.2 (v1.3) y 4.3 siempre se imprimen, en una de sus dos versiones. Los que cita el diagrama no cambian con ninguna combinación.
- **Anexo 2, diagrama (v1.3; DR-1):** `modelos/diagramas/COMP-VT.html`, una página, sin variables. **Anexo 3, documentos de referencia:** los renglones condicionados salen solo con su condición. Los dos van después del Anexo 1, cada uno en página nueva. Actualizar el Anexo 3 no genera versión ni pide acuse.
- **COMP-VC:** las columnas de tarjeta y de anticipo, el bloque de tarjeta y «Tarjeta devuelta» solo se imprimen con su forma de pago activa. En Traslados y Días en casa se omite la parte A, las otras dos salen sin letra y el título es «Comprobación de gastos». (v1.3) El nombre, el puesto y el área salen siempre. El compromiso de devolver sale solo con COMPLIANCE_VC_RECURSOS = Sí. La parte C se agrega al resolver y la persona recibe la hoja completa. Nunca lleva constancia de negativa.
- **En papel:** COMP-VC se puede imprimir en blanco con folio. Quien lo captura después carga el documento firmado.

### 11.2 Textos del sistema (aprobados el 22/12/2026; los marcados «(v1.3)», el 26/12/2026)

| Clave | Texto |
|---|---|
| TXT-VT-SINRECURSOS | «Sin tarjeta ni anticipo, su personal pagará los viajes con su dinero hasta que se le reembolse. Le sugerimos activar al menos una opción o pagar directamente el transporte y el hospedaje. ¿Desea continuar?» |
| TXT-VT-IMPEDIMENTO | «Si no puedes hacer este viaje, avísanos y tu jefatura hablará contigo para buscar otra fecha o a otra persona. No necesitas escribir la causa ni datos médicos.» |
| TXT-VT-DESCANSO | «Este viaje toca un día de descanso de {{TRAB_NOMBRE}}. Si es posible, programa la salida en un día laborable. Si va a trabajar o a conducir ese día, captura antes la orden.» |
| TXT-VT-PASAJERO | «Durante el trayecto como pasajera, la persona dispone de su tiempo. No le envíes trabajo ni esperes respuesta. Si necesitas que trabaje, autorízalo antes.» (a la jefatura, al autorizar un viaje fuera de la jornada) |
| TXT-VT-EXTRANJERO | «La política de tu Empresa no incluye viajes al extranjero. Pide al Administrador que los active.» |
| TXT-VT-SINANTICIPO | «Este viaje se pagará directamente por la Empresa. {{Tienes una comprobación pendiente desde el {{fecha}} · Falta tu firma de la política · Falta tu firma de la autorización}}. Al resolverlo podrás recibir recursos de nuevo.» |
| TXT-VT-REGRESO | «Ya puedes comprobar tu viaje. Tienes hasta el {{COMPLIANCE_VC_FECHA_LIMITE}}. Si algo te lo impide, avísanos antes de esa fecha.» |
| TXT-VT-VENCIDA | «Tu comprobación venció el {{COMPLIANCE_VC_FECHA_LIMITE}}. Envíala en cuanto puedas o explica qué te falta. Los gastos autorizados se te pagarán aunque la entregues tarde.» |
| TXT-VT-REPETIDO | «Este comprobante ya está registrado. Revisa si lo cargaste antes. Si crees que es un error, avisa al responsable de gastos de viaje.» |
| TXT-VT-ACLARAR | «Necesitamos una aclaración sobre un gasto: {{razón}}. Responde o corrige antes del {{fecha}}.» |
| TXT-VT-DEVOLVER | «Hay {{importe}} por devolver a la Empresa. Deposítalo antes del {{fecha}} y carga el comprobante.» |
| TXT-VT-TARJETA | «Llama ahora al {{COMPLIANCE_VT_TARJETA_TELEFONO}} para bloquear la tarjeta. Ya registramos tu aviso: {{fecha y hora}}.» |
| TXT-VT-HABITACION | «{{Nombre}} y tú pueden compartir habitación en este viaje, en camas separadas. Es voluntario. Si prefieres una habitación individual, elígela: nadie sabrá tu respuesta.» |
| TXT-VT-DESACUERDO (v1.3) | «No se aceptó un gasto: {{razón}}. Si no estás de acuerdo, puedes pedir a Recursos Humanos que lo revise antes del {{fecha}}. Mientras lo revisa, no tienes que depositar ese importe.» |
| TXT-VT-ADELANTO (v1.3) | «Si no puedes adelantar este gasto, márcalo aquí y la Empresa lo pagará directamente. No necesitas explicar por qué.» |
| TXT-VT-LIMITES | «Cambiaron los límites de gasto desde el {{fecha}}. Tus viajes ya autorizados conservan los anteriores.» |

### 11.3 Qué puede modificar cada Empresa (tabla de marcas)

Rige la regla común. Los cambios de texto **se incluyen en el servicio** (decisión del usuario, 22/12/2026, MC-6): ninguna pantalla muestra un costo ni pide una cotización.

**Motivos que ve la Empresa en un numeral fijo:**

| Clave | Texto de {{motivo}} |
|---|---|
| R | «desarrolla su Reglamento Interior de Trabajo» |
| F | «cumple un requisito fiscal» |
| S | «evita que los viáticos se consideren salario» |
| D | «protege un derecho de las personas» |
| G | «protege la seguridad o la dignidad de las personas» |
| C | «impide que alguien autorice o revise sus propios gastos» |
| O | «lo regula otra política o documento de su Empresa» |
| P | «describe cómo funciona la plataforma» |

La clave interna es «VT-» y el número del modelo v1.0 (los nuevos, el de la v1.1), con letra si el numeral se divide. No cambia aunque cambie el número impreso.

| Clave interna | Contenido | Marca | Motivo u opción |
|---|---|---|---|
| VT-1.1, 1.2 | Objeto y a quién aplica | Fijo | R |
| VT-1.3-a | Traslado, viaje y viáticos | Fijo | S |
| VT-1.3-b | Responsable de gastos de viaje | Con opciones | COMPLIANCE_VT_RESPONSABLE |
| VT-1.4 | Trayecto habitual | Fijo | R |
| VT-1.5 | Gastos de los días en casa | Fijo | O |
| VT-2.1 | Autorización previa y su contenido | Fijo | P |
| VT-2.2-a | La jefatura autoriza; nadie autoriza lo suyo | Fijo | C |
| VT-2.2-b | Segunda autorización | Con opciones | COMPLIANCE_VT_AUTORIZA_PUESTO; COMPLIANCE_VT_EXTRANJERO |
| VT-2.3 | Traslado sin autorización formal | Modificable | — |
| VT-2.4-a | Días de aviso | Con opciones | COMPLIANCE_VT_DIAS_AVISO |
| VT-2.4-b | Impedimento, sin detalles médicos ni falta por avisarlo | Fijo | D |
| VT-2.4-c (v1.3) | Negativa sin causa justificada | Fijo | R |
| VT-2.5 | Urgencias | Modificable | — |
| VT-2.6-a | Plazo para devolver si se cancela | Modificable | — |
| VT-2.6-b | La Empresa paga los cargos por cancelar, salvo causa acreditada después de escuchar a la persona | Fijo | D |
| VT-2.7-a (v1.3) | Los cambios se autorizan antes | Modificable | — |
| VT-2.7-b (v1.3) | La Empresa cubre el retraso ajeno a la persona | Fijo | D |
| VT-3.1-a, -b, -e | Transporte; hospedaje; otros gastos indispensables | Fijo | D |
| VT-3.1-c | Alimentos | Modificable | Quitar los alimentos de los viajes no procede (pregunta 4) |
| VT-3.1-d | Lavandería | Modificable | — |
| VT-3.2-a | Gasto real con comprobante | Fijo | S |
| VT-3.2-b (v1.3) | El límite de un día no se suma al siguiente | Modificable | — |
| VT-3.3, 3.4 | Opción más económica; sin opciones dentro del límite | Modificable | — |
| VT-3.5-a, -b | Alcohol, compras personales, mejoras | Modificable | — |
| VT-3.5-c | Propinas | Con opciones | COMPLIANCE_VT_PROPINA_MAX |
| VT-3.5-d | Multas | Fijo | O |
| VT-3.6 | Prolongar la estancia | Modificable | — |
| VT-3.7 | Atenciones a clientes y autoridades; viajes que paga un tercero | Fijo | O |
| VT-4.1 | Medios de transporte y taxis | Modificable | — |
| VT-4.2-a | Vehículos de la Empresa o rentados, con política de vehículos | Fijo | O |
| VT-4.2-b (v1.3) | Vehículos rentados, sin política de vehículos | Fijo | G |
| VT-4.3 | Vehículo propio | Con opciones | COMPLIANCE_VH_PROPIO; COMPLIANCE_VT_TARIFA_KM |
| VT-4.4-a | Hospedaje formal, limpio y seguro | Fijo | G |
| VT-4.4-b | Habitación individual o compartida con aceptación | Modificable | Quitar la aceptación procede solo con advertencia |
| VT-4.4-d (v1.3) | No explicar la preferencia por habitación individual | Fijo | G |
| VT-4.4-c | Una jefatura no comparte con su equipo | Fijo | G |
| VT-5.1 a 5.5 | Tiempo de viaje | Fijo | R |
| VT-6.1 | Formas de pago | Con opciones | COMPLIANCE_VT_TARJETA; COMPLIANCE_VT_ANTICIPO |
| VT-6.2 | Recursos antes de la salida; depósito separado | Fijo | S |
| VT-6.2-b (v1.3) | Pago directo a quien no puede adelantar un gasto | Fijo | D |
| VT-6.3 | Pagos con tarjeta o transferencia | Fijo | F |
| VT-6.4-a | Sin recursos nuevos con comprobación vencida | Modificable | — |
| VT-6.4-c (v1.3) | Sin recursos si falta el acuse o la firma de la autorización | Fijo | S |
| VT-6.4-b | Pago directo de lo indispensable | Fijo | D |
| VT-6.5-a | Uso personal e intransferible de la tarjeta | Fijo | F |
| VT-6.5-b | Retiro de efectivo | Modificable | — |
| VT-6.6-a | Todo cargo se comprueba | Fijo | F |
| VT-6.6-b, -c | Cargo personal por error; cargo no reconocido | Modificable | — |
| VT-6.7 | Robo, extravío o clonación | Fijo | G |
| VT-6.8 | Devolución de la tarjeta | Modificable | — |
| VT-7.1-a | Plazo para comprobar | Con opciones | COMPLIANCE_VT_DIAS_COMPROBACION |
| VT-7.1-b | Traslados, una vez por semana; el plazo corre desde el fin del periodo | Modificable | — |
| VT-7.2, 7.3 | Comprobantes fiscales y su falta | Fijo | F |
| VT-7.4 | Devolver lo no comprobado | Fijo | S |
| VT-7.5-a | Plazo de revisión | Con opciones | COMPLIANCE_VT_DIAS_REVISION |
| VT-7.5-b | Razón del rechazo y plazo para responder | Fijo | D |
| VT-7.6 | Reembolso | Con opciones | COMPLIANCE_VT_DIAS_REEMBOLSO |
| VT-7.5-c (v1.3) | Plazo para resolver y revisión de Recursos Humanos | Fijo | D |
| VT-7.7 | Comprobación tardía | Fijo | D |
| VT-7.8 | Comprobantes falsos | Fijo | R |
| VT-7.9 (v1.3) | Terminación de la relación de trabajo | Fijo | D |
| VT-8.1 a 8.4 | Seguridad y emergencias | Fijo | G |
| VT-9 | Viajes al extranjero | Con opciones, completo | COMPLIANCE_VT_EXTRANJERO |
| VT-10.1 a 10.3 | Responsabilidades | Fijo | P |
| VT-11.1 | Incumplimiento y denuncia | Fijo | R |
| VT-11.2 | Consulta y conservación | Fijo | D |
| VT-12.1 a 12.3 | Límites, firma y revisión | Fijo | R |
| VT-ANEXO | Límites de gasto (Anexo 1) | Con opciones | Variables del anexo; solo se comunica |
| VT-ANEXO-2, VT-ANEXO-3 (v1.3) | Diagrama y documentos de referencia | Fijo | P |

**Ajustes frente a la tabla del corte de cambios del cliente, VI.2** (la regla común, 2.2, pide dividir los numerales que mezclan una preferencia con una protección):
- pasan a Fijo las frases que protegen a la persona o cumplen un requisito: 2.6-b, 3.1-a, -b y -e, 3.5-d, 4.4-a y -c, 6.4-b y 6.6-a;
- pasan a Modificable 6.5-b y 7.1-b, que solo organizan;
- pasan a Con opciones 1.3-b, 2.2-b, 7.5-a y 7.6, que ya tienen variable.

**El texto y el sistema deben decir lo mismo.** Al incorporar un cambio, Consultoría ajusta el parámetro de la regla (COMPLIANCE_VT_AJUSTES). El sistema no permite publicar si un numeral de esta lista cambió y su parámetro no se confirmó:

| Clave | Parámetro | Valor base | Valores admitidos |
|---|---|---|---|
| VT-2.3 | Traslado con autorización en la plataforma | No | Sí · No |
| VT-2.5 | Días hábiles para registrar una urgencia | 1 | 1 a 5 |
| VT-2.6-a | Días hábiles para devolver por cancelación | 3 | 1 a 10 |
| VT-3.1-c | Alimentos en traslados | Con autorización | Con autorización · Siempre · Desde n horas |
| VT-3.1-d | Lavandería desde | Más de 5 noches | Más de 0 a 10 noches · No se cubre |
| VT-4.4-b | Habitación | Individual; compartida con aceptación | La base · Solo individual · Compartida preferente, con aceptación · Compartida por regla (con advertencia) |
| VT-6.4-a | Comprobación vencida detiene recursos | Sí | Sí · No · Después de n días |
| VT-6.5-b | Retiro de efectivo con tarjeta | Con autorización | Con autorización · Hasta un importe · No se permite |
| VT-6.6-b | Días hábiles para reintegrar un cargo personal | 3 | 1 a 10 |
| VT-7.1-b | Periodo de los traslados | Semanal | Semanal · Quincenal · Mensual |

Si la petición no cabe en estos valores, la respuesta 8 de la revisión es Sí: el cambio se redacta de otra forma o no procede. Los demás numerales modificables no tienen efecto en el sistema. Con «Compartida por regla» no se piden las aceptaciones de V16, pero se conserva la prohibición de compartir con la jefatura.

---

## 12. Variables

### 12.1 Reutilizadas (sin cambios)
PATRON_RAZON_SOCIAL, PATRON_RFC, REP_NOMBRE, REP_CARACTER, FIRMA_SELLO_EMPRESA, FIRMA_SELLO_TRAB, LUGAR_FIRMA, FECHA_FIRMA, DOC_FOLIO, DOC_FOLIO_TIPO, DOC_MEMBRETE, TRAB_NOMBRE, PUESTO, AREA, PERSONA_JEFATURA, BAJA_FECHA, REPSE_EMPRESA, REPSE_APLICA, VEHICULOS_ASIGNADOS, HIBRIDO_APOYO_MODO, CANAL_DENUNCIAS, PAGO_CONSERVACION_ANIOS, ANIOS_CONSERVACION_DISCIPLINARIOS, TE_ORDEN, LINEA_ESTADO, AVISO_PRIVACIDAD_PUBLICACION (v1.2). De esta línea: las COMPLIANCE_POL_* de la carátula, las COMPLIANCE_CAMBIO_* de la regla común y COMPLIANCE_VH_PROPIO. COMPLIANCE_VH_PROPIO_VIGENTE la pide la especificación de vehículos.

### 12.2 Del corte (VIII), ya en el diccionario (13.15, PL-21)
COMPLIANCE_VT_ACTIVA, _RESPONSABLE, _AUTORIZA_PUESTO, _TARJETA, _ANTICIPO, _TARJETA_TELEFONO, _EXTRANJERO, _DIAS_AVISO, _DIAS_COMPROBACION, _DIAS_REVISION, _DIAS_REEMBOLSO, _PROPINA_MAX, _VERSION, _FECHA, _APARTADOS_CAMBIADOS; las del anexo (_ALIMENTOS_DIA, _HOSPEDAJE_NOCHE, _HOSPEDAJE_NOCHE_ALTA, _CIUDADES_ALTAS, _TRANSPORTE_DIA, _LAVANDERIA_SEMANA, _TARIFA_KM, _ALIMENTOS_DIA_EXT, _HOSPEDAJE_NOCHE_EXT, _LIMITES_FECHA), y los campos COMPLIANCE_VC_* que imprime COMP-VC.

### 12.3 Nuevas de esta especificación (se piden a Axia Plataforma)

| Variable | Nivel | Tipo | Validación |
|---|---|---|---|
| COMPLIANCE_VT_PUESTOS | Configuración propia | Selección de puestos vigentes | Puede quedar vacía (V5) |
| COMPLIANCE_VT_AJUSTES | Configuración propia, solo Consultoría | Tabla: clave del numeral y valor | Lista cerrada de 11.3; cambia solo con un cambio aceptado |
| COMPLIANCE_VT_LIMITES_REVISION | Evento | Fecha y usuario | «Sin cambios» o edición nueva |
| COMPLIANCE_VT_ACUSE | Evento, por persona, versión y tipo (v1.3) | Fecha y hora; versión; tipo (Firma · Constancia de negativa); en la constancia, dos testigos y archivo | Una por persona, versión y tipo; testigos distintos entre sí y de la persona |
| COMPLIANCE_VT_ALCANCE, COMPLIANCE_VT_ACUSE_VIGENTE | Calculadas, por persona | Sí/No | 5.1 |
| COMPLIANCE_VT_TARJETA_LISTA | Registro, por tarjeta | Tabla: banco, cuatro dígitos, límite, persona a cargo, entrega, devolución, reporte | V20; una persona a cargo |
| COMPLIANCE_VT_TARJETA_ESTADO | Evento, por tarjeta | Lista de 4.3 | — |
| COMPLIANCE_VT_CARGO | Evento, por cargo | Fecha, comercio, importe, gasto ligado, tipo (Viaje · Personal por error · No reconocido · Retiro de efectivo) | Sin duplicados por tarjeta, fecha, importe y referencia |
| COMPLIANCE_VC_TIPO | Evento | Viaje · Traslados · Días en casa | 0 |
| COMPLIANCE_VC_ESTADO, COMPLIANCE_VC_GASTO_ESTADO | Evento | Listas de 4.1 y 4.2 | Transiciones de la sección 4 |
| COMPLIANCE_VC_PASO | Evento | Tabla: paso, usuario, puesto, decisión, motivo, fecha y hora | 5.2 |
| COMPLIANCE_VC_CONDUCE | Evento | Sí/No | V12 y V13 |
| COMPLIANCE_VC_IMPEDIMENTO | Evento | Existió Sí/No y resolución (Otra fecha · Otra persona · Se confirma) | Sin causa ni texto libre |
| COMPLIANCE_VC_URGENCIA, COMPLIANCE_VC_EMERGENCIA | Evento | Sí/No; la primera, con archivo del mensaje | 2.2 y 2.3 |
| COMPLIANCE_VC_HABITACION_ACUERDO | Evento | Persona y aceptación | V16; 5.9 |
| COMPLIANCE_VC_AUTORIZA_SELLO, COMPLIANCE_VC_AUTORIZA_2_SELLO, COMPLIANCE_VC_REVISA_SELLO | Calculadas, de COMPLIANCE_VC_PASO | Texto | «Aprobado en el sistema el {fecha y hora}», con el folio de la bitácora. En el formato impreso en blanco, línea para firma autógrafa |
| COMPLIANCE_VC_KM | Evento | Número, mayor que 0 | Con vehículo propio |
| COMPLIANCE_VC_RECURSOS (v1.3) | Calculada | Sí/No | Sí con anticipo mayor que 0 o tarjeta a cargo para el viaje |
| COMPLIANCE_VC_TOTAL_RETIROS (v1.3) | Calculada | Importe | Suma de COMPLIANCE_VT_CARGO de tipo Retiro de efectivo |
| COMPLIANCE_VC_PERIODO (v1.3) | Calculada | Texto | Semana o mes; solo Traslados y Días en casa |
| COMPLIANCE_VC_GASTO_ORDEN (v1.3) | Evento, por gasto | Persona u orden de servicio | Obligatoria en Traslados (2.7, paso 3) |
| COMPLIANCE_VC_CONFIRMA, _CONFIRMA_SELLO (v1.3) | Calculadas, de COMPLIANCE_VC_PASO | Texto | Jefatura que confirma el trabajo; «Sin confirmar» si no contestó |
| COMPLIANCE_VC_EXCESO, _EXCESO_SELLO (v1.3) | Calculadas, de COMPLIANCE_VC_PASO | Texto | Quien da la segunda autorización al comprobar (2.5, punto 4, y 5.6) |
| COMPLIANCE_VC_SIN_ADELANTO (v1.3) | Evento, por concepto | Sí/No | Sin causa |
| COMPLIANCE_VC_SALDO | Calculada | Importe con signo | 5.5 |
| COMPLIANCE_VC_VENCIDO_RESOLUCION | Evento, solo RH | Plazo nuevo · Acuerdo · Expediente · Cierre; motivo | 2.9 |

### 12.4 Valores iniciales de VIATICOS_LIMITES_FISCALES
La tabla ya está en el diccionario (5). Valores leídos el 22/12/2026 en los textos vigentes. Administración AEXIS los coteja al cargarlos, con segunda aprobación, y registra la fuente y la fecha. No se imprimen en ningún documento.

| Concepto | Valor | Fuente |
|---|---|---|
| Alimentos por día, en el país / en el extranjero | $750 / $1,500 | LISR, art. 28, fr. V |
| Hospedaje por día en el extranjero | $3,850 | LISR, art. 28, fr. V |
| Renta de automóvil por día | $850 | LISR, art. 28, fr. V |
| Franja alrededor del establecimiento | 50 km | LISR, art. 28, fr. V |
| Pago en efectivo, máximo | $2,000; combustible, nunca | LISR, art. 27, fr. III |
| Vehículo propio: tarifa y kilómetros al año | $0.93 y 25,000 km | Reglamento de la LISR, art. 58 |
| Sin comprobante fiscal: porcentaje por viaje y tope por ejercicio | 20 % y $15,000 | Reglamento de la LISR, art. 152 |

---

## 13. Puntos propios de la especificación (aprobados el 22/12/2026, todos con la opción a)

| # | Punto | Opciones | Opción aprobada y motivo |
|---|---|---|---|
| **EV1** | **Quién firma la política** (5.1) | (a) La Empresa marca los puestos que viajan y el sistema agrega a cualquier otra persona antes de su primer viaje; (b) todo el personal | **(a).** COMP-VT 12.2 la dirige a quien viaja o se traslada y a sus jefaturas. Pedirla a todos agrega firmas que no prueban nada |
| **EV2** | **Cómo autorizan la jefatura y el responsable** (11.1) | (a) Aprueban con su usuario; el formato imprime nombre, puesto, fecha y hora; (b) firman por la Empresa | **(a).** En la plataforma solo firman por la Empresa el representante legal y RH designado. Exigirles firma detendría cada viaje. La persona que viaja sí firma |
| **EV3** | **Qué hace el sistema con una comprobación vencida** (2.9) | (a) Avisa a RH, le muestra cuánto falta para el mes y RH decide; (b) sugiere un expediente en automático | **(a).** La causa suele ser una factura que no llega. Un expediente automático castigaría retrasos ajenos, y VT4 dejó la recuperación en manos de RH |

---

## 14. Encargos que derivan de esta especificación (22/12/2026)

- **Axia RH: RH-30** (complementa RH-23): (a) capa «viaje autorizado» en la jornada esperada; (b) aviso de privacidad integral; (c) lista de quienes firman y expediente desde un COMP-VC.
- **Axia Plataforma: PL-28** (complementa PL-21): variables de 12.3, función y módulo, aprobación interna, lectura del XML, metadatos, tarjetas y conservación.
- **Axia REPSE:** datos de 9.3 (aviso).
- **Axia CYA y Axia NOMs:** ninguno.
- **En esta línea:** COMP-VC v1.0.1 (EV2). Solo cambian las tres líneas de quien autoriza y revisa.
- **De la v1.3 (26/12/2026):** RH-50 (registro de políticas, negativa, REPSE y baja) y PL-55 (diccionario, generador y COMP-VC en tres partes). Axia CYA, Axia NOMs y Axia REPSE: ninguno.

---

## 15. Choques con lo ya especificado

| # | Choque | Propuesta |
|---|---|---|
| 15.1 | COMP-VC v1.0 imprimía {{FIRMA_SELLO_EMPRESA}} junto a la jefatura y al responsable; usuarios, 3, solo admite la firma del representante legal y de RH designado | **Resuelto** (EV2): COMP-VC v1.0.1 imprime la leyenda de aprobación |
| 15.2 | El módulo 9 no tiene una capa para viajes: un día de viaje sin registros sería falta por confirmar (PN-01), y la entrada en otro horario, retardo (PN-03) | Capa nueva «viaje autorizado»: se espera registro desde cualquier lugar, sin PN-16-R; PN-01 a PN-04 pasan a «Revisión de RH» y nunca cuentan solas para una conducta. **Regla transitoria:** el sistema lista a RH los días de viaje del periodo antes de validar. **Resuelto** (v1.1): módulo 9 v1.7, 3.1, punto 15. La regla transitoria solo queda mientras esa capa no esté programada |
| 15.3 | RIT, art. 9, numeral 3: el personal REPSE registra cada llegada a una instalación y cada salida. COMP-VT 5.5 solo habla de la entrada y la salida del día en un viaje | No se contradicen: en los **traslados** de personal con REPSE_APLICA = Sí rige el RIT; 5.5 aplica a los viajes. La pantalla de registro lo recuerda |
| 15.4 | Clientes con VEHICULOS_ASIGNADOS = No cuyo personal usa su vehículo | **Resuelto** en la especificación de vehículos (PR 143): COMPLIANCE_VH_PROPIO se puede elegir también en ese caso, con la versión corta de COMP-VH. Aquí, vacía = «No se permite» |
| 15.5 | COMP-VT 7.3 acepta gastos sin comprobante «hasta el límite que fija la ley fiscal»; la persona pudo gastar más de buena fe | El excedente no se rechaza solo: pasa a segunda autorización y al contador (5.6). Es más favorable y no contradice el texto |
| 15.6 | M-C.7 y M-H.4 del contrato no nombran esta política | **Resuelto** (v1.1): aprobado por el usuario y aplicado (RH-23 g; paquete, cambio 43). Los contratos firmados no cambian |
| 15.8 (v1.3) | COMP-VT v1.0, 12.2, pedía firma en cada versión. La carátula (3.13 y 4.5) genera versión por un cambio de razón social o de referencias sin pedir acuse nuevo | **Resuelto** en COMP-VT v1.1, 12.2 |
| 15.9 (v1.3) | RIT, art. 9, numeral 4: en REPSE, el traslado ordenado que prolonga la jornada sigue las reglas de horas extra. COMP-VT 5.3 podía leerse en contra si el cliente está en otra localidad | **Resuelto** en COMP-VT v1.1, 5.2 y 5.3: prevalece el RIT, aunque el registro sea de tipo Viaje. El módulo 9 lo trata como traslado |
| 15.7 | El aviso de privacidad integral no menciona viajes ni gastos | **Resuelto** (v1.1): RH-30 b; paquete, cambio 45. Se publica antes del primer COMP-VC de cada Empresa |

---

## 16. Casos de prueba

Calendario: el 1/01/2027 es viernes; el lunes 1/02/2027 es descanso obligatorio. Días hábiles de lunes a viernes. Valores por omisión: aviso 3, comprobación 5, revisión 3, reembolso 5, propina 10 %. Límites: alimentos $600 por día; hospedaje $1,500 por noche; ciudad alta $2,200. Tarjeta y anticipo activos.

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | REPSE_EMPRESA pasa a Sí con COMPLIANCE_VT_ACTIVA = No | Cambia a Sí, se bloquea y muestra la causa; borrador de COMP-VT |
| 2 | Tarjeta y anticipo en No | TXT-VT-SINRECURSOS; al confirmar, 6.1 imprime dos formas de pago y se omiten 6.5 a 6.8 |
| 3 | Viaje del lunes 18 al viernes 22/01/2027 | Límite: alimentos 5 × $600 = $3,000; hospedaje 4 × $1,500 = $6,000. Fecha límite: viernes 29/01/2027 |
| 4 | El mismo viaje; el regreso real es el viernes 29/01/2027 | Fecha límite nueva: lunes 8/02/2027, porque el 1/02 no cuenta |
| 5 | El mismo viaje; el regreso real es el miércoles 20/01/2027 | Se conserva el 29/01/2027, la fecha que la persona firmó |
| 6 | Una jefatura viaja y quiere autorizarse | No puede; autoriza su propia jefatura (PERSONA_JEFATURA) y, si no tiene o está vacante, quien ocupa COMPLIANCE_VT_AUTORIZA_PUESTO |
| 7 | Viaja quien ocupa COMPLIANCE_VT_AUTORIZA_PUESTO y excede un límite | Primera: su jefatura; segunda: el Administrador de la Empresa |
| 8 | Hospedaje presupuestado en $1,800, ciudad general | Segunda autorización |
| 9 | Persona sin firma de la política | Sin anticipo ni tarjeta; el viaje sigue con pago directo |
| 10 | Vuelo de regreso a las 22:00 después de la jornada, como pasajera | No pide orden; no se envía jornada; TXT-VT-PASAJERO a la jefatura |
| 11 | El mismo regreso, conduciendo | Pide TE_ORDEN. Con 8 horas de jornada y 5 de conducción, bloqueo: 13 horas |
| 12 | Salida en domingo, su día de descanso | Aviso TXT-VT-DESCANSO; no bloquea |
| 13 | Dos personas aceptan compartir habitación | Se imprime «Compartido, aceptado por ambas personas» |
| 14 | Una no acepta | Habitación individual; la jefatura no ve quién no aceptó; la respuesta se elimina al autorizar |
| 15 | Jefatura y persona de su equipo en la misma habitación | No se ofrece |
| 16 | Anticipo $3,000; cargos $4,500 (hotel $3,900 aprobado y $600 personales); gastos aprobados en efectivo $3,400 | Saldo: 7,500 − 7,300 = $200 por devolver |
| 17 | Sin anticipo; gastos propios aprobados $1,250 | Saldo −$1,250: reembolso |
| 18 | Envío el viernes 5/02/2027 y aprobación el último día | Revisión hasta el miércoles 10/02/2027; reembolso hasta el miércoles 17/02/2027 |
| 19 | Mismo UUID en dos viajes | Bloqueo con TXT-VT-REPETIDO; sin expediente automático |
| 20 | Gastó $10,000 y $1,500 no tienen comprobante fiscal; $0 acumulado | Se admite: el límite es $2,000 |
| 21 | Igual, con $2,500 sin comprobante | $500 pasan a segunda autorización y al contador |
| 22 | Igual que el 20, con $14,200 acumulados en el año | Límite: $800; $700 pasan a segunda autorización |
| 23 | Consumo de $400 y propina de $60 | Se aceptan $440 |
| 24 | Fecha límite 29/01/2027 sin envío | Aviso a la persona el 29/01 y a RH el 2/02. Alertas el 8/02 y el 18/02. Mes: 28/02/2027. Sin expediente ni descuento |
| 25 | Envía la comprobación dos meses tarde | Se acepta; se revisa en 3 días hábiles y se paga en los 5 siguientes a la aprobación (v1.3) |
| 26 | Escribe el número completo de la tarjeta en un comentario | Bloqueo; no se guarda (V20) |
| 27 | Reporta la tarjeta robada a las 15:10; cargo a las 15:40 | El cargo no se le atribuye y sale del saldo |
| 28 | Baja con anticipo pendiente y tarjeta a cargo | Aviso el mismo día; el finiquito no se bloquea ni se descuenta |
| 29 | Suben los límites el 1/03/2027; viaje autorizado el 26/02 | Usa los anteriores; anexo nuevo con registro de lectura, sin firma ni versión nueva |
| 30 | Versión 2 de la política, con cambio en el apartado 7 (v1.3) | Las personas del alcance firman de nuevo; historial con el apartado y el resumen |
| 31 | Pide 10 días para comprobar | Se ofrece la opción; no hay petición |
| 32 | Pide pagar la comida en traslados de más de seis horas | Procede; texto nuevo y parámetro «Desde 6 horas»; versión nueva; sin costo en pantalla |
| 33 | Aceptado el cambio 32, Consultoría no ajusta el parámetro | No se puede publicar |
| 34 | Pide quitar 6.4-b | Fijo: muestra el motivo «protege un derecho de las personas» y solo ofrece agregar |
| 35 | Pide descontar de la nómina lo no comprobado | No procede |
| 36 | COMPLIANCE_VT_EXTRANJERO = No, destino Houston | Bloqueo con TXT-VT-EXTRANJERO |
| 37 | Viaje en vehículo propio el 5/03/2027; la autorización vence el 10/03 y la comprobación se envía el 12/03 | Los kilómetros se pagan |
| 38 | COMP-VT con tarjeta, anticipo y extranjero en Sí | Carátula en la página 1, texto desde la 2, anexo con todas sus filas activas, sin marcas AEXIS ni Axia, sin etiquetas visibles |
| 39 | Correo de cualquier aviso | Sin destino, fechas del viaje, importes ni nombres de terceros |
| 40 (v1.2) | AVISO_PRIVACIDAD_PUBLICACION no incluye «viajes y gastos» | El aviso ajustado y COMP-VT se publican en el mismo acto. Si ya lo incluye, solo se publica la política |
| 41 (v1.3) | Versión 3, que solo cambia la razón social | Versión nueva con aviso; COMPLIANCE_VT_ACUSE_VIGENTE sigue en Sí |
| 42 (v1.3) | Persona que se niega a firmar; RH carga la constancia con dos testigos el 10/02/2027 | Acuse vigente desde el 10/02/2027, tipo «Constancia de negativa»; sin falta. Un hecho del 5/02 no se sanciona por esta política |
| 43 (v1.3) | La misma persona no firma la parte A | Sin anticipo ni tarjeta; pago directo; sin constancia y sin falta |
| 44 (v1.3) | Visita a otra ciudad, en auto y dentro de la jornada | Traslado; sin autorización previa; comprobación semanal |
| 45 (v1.3) | La misma visita, en avión | Viaje, aunque regrese el mismo día |
| 46 (v1.3) | Persona REPSE que va de un cliente a otro en otra ciudad y rebasa su jornada como pasajera | El tiempo excedente se rige por el RIT (horas extra); TXT-VT-PASAJERO no se muestra |
| 47 (v1.3) | VEHICULOS_ASIGNADOS = No y vehículo rentado | COMP-VT imprime el 4.2 propio; V29 pide seguro y licencia |
| 48 (v1.3) | Gasto de $900 rechazado; la persona pide la revisión de RH al segundo día hábil | Sale del saldo; no se cobra. RH resuelve en 3 días hábiles; si lo confirma, 3 días hábiles para depositar |
| 49 (v1.3) | Sin tarjeta ni anticipo; un gasto propio de $300 no se acepta | Saldo: no se reembolsa. No se pide depósito |
| 50 (v1.3) | Baja el 15/02/2027 con un reembolso aprobado y un viaje sin comprobar | El reembolso se paga con el finiquito; el viaje vence el 15/02 o, si no es posible, en su plazo; el finiquito no se bloquea |
| 51 (v1.3) | Traslados: gastos de lunes a viernes | COMP-VC con nombre, puesto, área y periodo; sin parte A; cada gasto dice quién lo ordenó |
| 52 (v1.3) | Todas las combinaciones de condiciones de COMP-VT (512) y COMP-VC (768) | Sin marcas visibles, espacios en blanco ni remisiones a un numeral omitido |

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué texto activa |
|---|---|---|---|---|
| COMPLIANCE_VT_PUESTOS | Configuración propia | Puestos | V5 | Ninguno impreso; 5.1 |
| COMPLIANCE_VT_AJUSTES | Configuración propia | Tabla cerrada | 11.3 | Los numerales modificados y sus reglas |
| COMPLIANCE_VT_ALCANCE, _ACUSE, _ACUSE_VIGENTE | Calculada / evento | Sí/No / fecha y versión | 5.1 | Ninguno; tablero y conducta 21 |
| COMPLIANCE_VT_LIMITES_REVISION | Evento | Fecha | 2.1 | Ninguno; CMP-VT-03 |
| COMPLIANCE_VT_TARJETA_LISTA, _TARJETA_ESTADO, COMPLIANCE_VT_CARGO | Registro / evento | Tablas y lista | V20 y V27 | Bloque de tarjeta de COMP-VC |
| COMPLIANCE_VC_TIPO | Evento | Lista | 0 | Parte A y título de COMP-VC |
| COMPLIANCE_VC_ESTADO, _GASTO_ESTADO, _PASO, _SALDO, _CONDUCE, _IMPEDIMENTO, _URGENCIA, _EMERGENCIA, _HABITACION_ACUERDO, _KM, _VENCIDO_RESOLUCION | Evento / calculada | 12.3 | Sección 6 | Leyendas de aprobación y saldos de COMP-VC |
| COMPLIANCE_VC_AUTORIZA_SELLO, _AUTORIZA_2_SELLO, _REVISA_SELLO | Calculadas | Texto | 12.3 | Leyenda de aprobación de COMP-VC v1.0.1 |
| COMPLIANCE_VT_ACUSE, tipo (v1.3) | Evento | Firma · Constancia de negativa | 5.1 | Ninguno; COMP-VT 12.2 |
| COMPLIANCE_VC_RECURSOS (v1.3) | Calculada | Sí/No | 12.3 | Compromiso de la parte A |
| COMPLIANCE_VC_TOTAL_RETIROS, _PERIODO, _GASTO_ORDEN, _CONFIRMA, _CONFIRMA_SELLO, _EXCESO, _EXCESO_SELLO (v1.3) | Calculadas / evento | 12.3 | 12.3 | Partes B y C de COMP-VC v1.1 |
| COMPLIANCE_VC_SIN_ADELANTO (v1.3) | Evento | Sí/No | 12.3 | Ninguno; pago directo (COMP-VT 6.2) |
| VEHICULOS_ASIGNADOS ≠ Sí (v1.3, ya existe) | Empresa (Axia RH) | Lista | V29 | COMP-VT 4.2, segunda versión |
| HIBRIDO_APOYO_MODO = Reembolso (v1.3, ya existe) | Empresa (Axia RH) | Lista | — | COMP-VT 1.2, 1.5 y 7.1 y un renglón del Anexo 3 |
