# Corte - F5 Materialidad

Fecha: 18/12/2026 · Hilo de F5 de Axia REPSE: «Expediente de materialidad» · Estado: **función decidida: el usuario aprobó F5-1 a F5-5 el 18/12/2026, todas como se recomendaron («Todas»), provisionales hasta la revisión final (instrucciones, sección 12).** La sección VI contiene las reglas decididas: base de la especificación para programación, que se redacta cuando el Cerebro integre este corte y el usuario la pida. Los nombres de datos son propuestas al Cerebro; no se crean variables.

**Decisiones del usuario (18/12/2026).** F5-1 expediente por contrato y mes calendario · F5-2 niveles Base y Reforzado (participación de al menos el 10 % de la facturación de doce meses, ajustable, o factor de riesgo) · F5-3 confirmación del Cliente cada mes: tácita en Base, expresa en Reforzado · F5-4 modelos de orden de servicio, reporte y acta fechados al generarse, sin fecha anterior, con firma del Cliente por enlace · F5-5 versión del expediente para el Cliente, sin nómina, NSS, CURP ni salario, con confirmación del responsable. Las recomendaciones R1 a R11 se integran a las reglas. Observación del usuario al aprobar: con el expediente mensual, el riesgo abierto se limita al mes en curso, y el Cliente probablemente conserva su parte de la evidencia (órdenes, accesos, actas), que el nivel Reforzado pide como evidencia de origen Cliente.

**Convenciones de este corte** (las mismas de los cortes del hilo 1, F1, F2 y F4).

- Carácter: **[H]** hallazgo jurídico · **[R]** recomendación · **[E]** decisión estratégica para el usuario.
- Verificación: **✔** fuente oficial (SIDOF, texto de la ley publicado por la Cámara de Diputados, Protocolo) · **◐** solo en parte, en fuente secundaria o por interpretación · **✘** por verificar. Nada marcado ◐ o ✘ pasa a una regla sin cerrarse (VII).
- Niveles de materialidad: **(a)** ley laboral, de seguridad social o del registro · **(b)** requisito fiscal para deducir o acreditar · **(c)** evidencia de que el servicio existió y tiene razón de negocios. **F5 es el nivel (c)**; toma (a) y (b) de F2 y F4 sin pedirlos otra vez.
- «La Empresa» es la prestadora; «el Cliente», la beneficiaria.

---

## 0. Lo que aplica del registro, del mapa y de los cortes anteriores

- **D1:** F5 se diseña desde la posición de la prestadora. La materialidad que la contratante debe reunir sobre sus proveedores es de la segunda etapa (F3).
- **D2:** F5 absorbe el «expediente por cliente» del módulo R de Axia RH, incluida la acreditación de qué actividad registrada ejecuta cada persona.
- **D3:** el Cliente no entra a la plataforma; lo que se le pide o se le entrega va por correo con acuse. **D4:** validación manual con bitácora; automática solo donde el programador confirme factibilidad. **D5:** en F5 no hay bloqueos, solo alertas, porque el expediente no condiciona el registro ni los documentos laborales.
- **F2:** el contrato como entidad (REPSE_CONTRATOS); número aproximado por lugar y margen (F2-7, REPSE_MARGEN_PERSONAS); mecanismo de evidencia pactado (R4, REPSE_CONTRATO_EVIDENCIA, cláusula 9, cuya redacción quedó pendiente para F5); tercero en la ejecución (F2-4, REPSE_CONTRATO_TERCERO); verificación del Cliente (F2-3).
- **F4:** carga mensual única (F4-1, REPSE_CARGAS); CFDI de ingreso por contrato y periodo de servicio, con su cobro (REPSE_CFDI_INGRESOS, F4-3); paquetes enviados (REPSE_PAQUETES); asignación provisional mientras Axia RH no atienda P2 (VI.8); el cruce de congruencia se ejecuta en F4 al preparar informes y paquetes (R7), **con la regla y los márgenes que fija F5**.
- **Hilo 1:** O11, O12, O13 y O22; propuestas P2 (asignación persona-contrato-periodo, encargada a Axia RH y pendiente), P4 (congruencia, de F5) y P11 (identificación del personal); escenarios E8, E9 y E12; II.7: «un mínimo para todos y un nivel reforzado por monto o riesgo que fijará F5».
- **Plataforma:** bitácora inalterable con cadena de huellas y sello diario; huella SHA-256 de todo archivo al guardarse; pantalla «Verificar un documento» (bitácora y conservación v1.4, secciones 2 y 3). Esto da **fecha cierta de carga** a cada evidencia sin que F5 invente un mecanismo propio.

---

## I. Diagnóstico ejecutivo

1. **[H] Ninguna norma da una lista cerrada de la evidencia del nivel (c),** pero tres autoridades la revisan por caminos distintos. La STPS, en la inspección, verifica que el personal realice el objeto del contrato, en número aproximado al pactado, sin realizar actividades del objeto o de la actividad preponderante del Cliente y debidamente identificado, con documentos, entrevistas y recorridos (Protocolo; hilo 1, VI.3) ✔. El SAT puede desconocer en sus facultades de comprobación una operación que no se materializó, sin agotar el procedimiento del art. 69-B del CFF (2a./J. 78/2019 (10a.), registro 2020068) ◐. El TFJA sostiene que el contrato, aun con su CFDI, no acredita por sí mismo que el servicio se prestó (VIII-P-SS-649) ◐.
2. **[H] Desde 2026 el riesgo es también de la prestadora, no solo de su Cliente.** El CFDI debe amparar «operaciones existentes, verdaderas o actos jurídicos reales»; si no, se considera falso (CFF 29-A fr. IX) ✔. El nuevo procedimiento del art. 49 Bis permite visitar al emisor por presunción de CFDI falsos, **suspende la emisión de CFDI desde la notificación**, da cinco días hábiles para ofrecer pruebas y concluye en un máximo de veinticuatro días hábiles, con publicación y efectos generales; los Clientes tienen treinta días naturales para corregir (CFF 49 Bis, DOF 07/11/2025, vigente desde el 01/01/2026) ✔. Para una prestadora, quedarse sin poder facturar es quedarse sin operar: el expediente debe existir **antes** de la visita, porque cinco días hábiles no alcanzan para reconstruirlo.
3. **[H] La razón de negocios se mide en quien obtiene el beneficio fiscal** (CFF 5-A) ✔, normalmente el Cliente que deduce. A la prestadora le toca probar que el servicio existió, que lo prestó su personal y que corresponde a lo contratado y facturado; la razón de negocios del Cliente solo se refuerza con documentos que la Empresa sí tiene: el requerimiento o la propuesta aceptada que dio origen al contrato.
4. **[H] Casi todo lo que prueba el servicio ya existe en el sistema.** El contrato, sus convenios y la verificación del Cliente (F2); el CFDI de ingreso ligado al contrato y al periodo, su cobro y el paquete fiscal enviado (F4); la nómina de cada persona (F4-1). **Lo único que el sistema no conoce es lo que pasó en la operación:** qué se pidió, qué se hizo, qué se entregó y si el Cliente lo recibió. F5 pide solo eso.
5. **[H] El hueco de P2 pesa más aquí que en F4.** Sin la asignación persona-contrato-periodo **con la actividad registrada que ejecuta cada persona**, no se acredita lo que D2 trasladó a esta línea ni lo que revisa la STPS (personal realizando el objeto del contrato). F5 pide a Axia RH agregar la actividad a la asignación (V) y, mientras tanto, la toma de la asignación provisional de F4 (VI.8).
6. **[R] La congruencia es la prueba más barata y la que más visitas dispara.** La STPS cruza información con el IMSS, el SAT y el INFONAVIT (hilo 1, I.5). Un CFDI de ingreso por un periodo en que ninguna persona estuvo asignada al contrato es, en sí mismo, el indicio típico de una operación inexistente. El sistema puede detectarlo solo, con datos que ya tiene (VI.5).
7. **[H] La evidencia vale por su origen y por su fecha.** Un reporte que la Empresa hace de sí misma prueba menos que una orden del Cliente, un acta que el Cliente firma o un registro de acceso de sus instalaciones. Y un documento creado después, con fecha anterior, no solo no prueba: destruye la credibilidad del resto del expediente. **[R]** Cada evidencia registra su origen (Empresa · Cliente · Tercero), la fecha del hecho y la fecha de carga sellada por la plataforma, y ningún documento se fecha hacia atrás (VI.3).
8. **[E] La proporcionalidad necesita una regla que el sistema calcule solo.** Pedir lo mismo a un contrato menor que a uno que concentra la facturación satura a la Empresa o deja expuesto lo importante. Se propone un nivel **Base** para todos y uno **Reforzado** por participación en la facturación o por factores de riesgo (F5-2).

---

## II. Análisis jurídico

### II.1 Fuentes revisadas en este hilo

| Fuente | Qué aporta a F5 | Estado |
|---|---|---|
| Decreto de reformas al CFF, DOF 07/11/2025 (SIDOF, docFuente 5772358) | Art. 29-A fr. IX: el CFDI debe amparar operaciones existentes, verdaderas o actos jurídicos reales; si no, es falso. Art. 49 Bis (nuevo): visita por presunción de CFDI falsos, suspensión de la emisión de CFDI desde la notificación, cinco días hábiles para pruebas, resolución en quince días hábiles y conclusión en veinticuatro, publicación en el portal del SAT y en el DOF, treinta días naturales a terceros para complementarias, vista penal (113 Bis). Art. 113 Bis: el delito se persigue con independencia del procedimiento administrativo. Vigencia: 01/01/2026 | ✔ en contenido (SIDOF, leído por resumen; transcripción literal pendiente, VII.2) |
| CFF, art. 5-A (texto vigente, Cámara de Diputados; última reforma en el encabezado: DOF 09/04/2026) | Razón de negocios: actos sin razón de negocios que generen un beneficio fiscal directo o indirecto | ✔ |
| CFF, art. 15-D | Sin efectos de deducción o acreditamiento los pagos por subcontratación de personal | ✔ |
| CFF, art. 69-B | Presunción de operaciones inexistentes por falta de activos, personal, infraestructura o capacidad material | ◐ (texto no releído en este hilo; contenido conocido y citado por el hilo 1) |
| Jurisprudencia 2a./J. 78/2019 (10a.), registro digital 2020068 | El SAT puede corroborar la autenticidad de las operaciones en sus facultades de comprobación sin agotar el 69-B | ◐ (IDC; no consultada en el Semanario) |
| Precedente VIII-P-SS-649 del TFJA (revista, marzo de 2022) | El contrato no acredita por sí mismo la materialidad del servicio | ◐ (IDC) |
| Reglamento del CFF, art. 33, apartado A, fr. VIII | La contabilidad incluye la documentación e información de todas las operaciones, conforme a los controles internos | ◐ (resumen de mley.mx) |
| Protocolo de Inspección en Materia de Subcontratación (STPS, septiembre de 2025) | Indicadores de la inspección y cuestionario de entrevistas (hilo 1, VI.3) | ✔ (leído por el hilo 1) |
| Disposiciones del registro, Décimo Séptimo | Identificación del personal en las instalaciones del Cliente | ✔ (hilo 1) |
| LFT, arts. 12 a 15 y 1004-C | Prohibición de la subcontratación de personal; servicio especializado; contrato; sanción | ✔ (hilo 1) |
| LFPDPPP (DOF 20/03/2025) | Minimización y finalidad en la evidencia que contiene datos de personas | ✔ (hilo F4) |

### II.2 Qué protege el expediente y frente a quién

| Riesgo | Autoridad | Qué se le acredita | Nivel |
|---|---|---|---|
| Cancelación del registro por prestar servicios no registrados o que forman parte del objeto del Cliente (Décimo Quinto) | STPS | Que cada persona ejecutó una actividad registrada del contrato, bajo dirección de la Empresa | a, c |
| Subcontratación de personal (LFT 12 y 1004-C) | STPS | Dirección propia (coordinador, órdenes dirigidas a la Empresa), entregables propios, identificación | a, c |
| CFDI falso del emisor (CFF 29-A fr. IX y 49 Bis) y presunción del 69-B | SAT | Que cada CFDI corresponde a un servicio prestado en su periodo, con personal, nómina y evidencia | b, c |
| Rechazo de la deducción o del acreditamiento al Cliente (LISR 27 fr. V; LIVA 5o. fr. II; 5-A) | SAT al Cliente | Paquete fiscal (F4) y evidencia del servicio que el Cliente pueda exhibir (F5-5) | b, c |
| Reclamación de una persona trabajadora al Cliente (LFT 14) | Tribunal laboral | Qué persona atendió qué contrato, cuándo y con qué actividad | a, c |

### II.3 Lo que la ley no pide y el expediente no debe aparentar

- **[H]** No existe un «certificado de materialidad», ni una lista oficial de documentos que, reunidos, la acrediten. Un expediente completo con documentos hechos para el expediente prueba menos que uno corto con documentos que nacieron de la operación. **[R]** F5 no mide el número de documentos; mide si cada periodo tiene personal, evidencia de ejecución, comprobante y cobro **congruentes entre sí**.
- **[H]** La confirmación del Cliente pactada en el contrato (aceptación tácita si no objeta en un plazo) es válida entre las partes para facturar y cobrar, pero como prueba ante el SAT vale menos que una aceptación expresa ◐ (interpretación). Por eso el nivel Reforzado pide la expresa (F5-3).
- **[H]** La plataforma no puede saber si un documento cargado es auténtico. Lo que sí puede acreditar es **cuándo** se cargó, **quién** lo cargó y que **no cambió** desde entonces (huella y sello diario). Eso, y no un juicio sobre el contenido, es lo que F5 certifica.

### II.4 Datos personales en la evidencia

- **[H]** Listas de asistencia, registros de acceso, fotografías y reportes pueden contener datos de personas trabajadoras. Su tratamiento para acreditar el cumplimiento de obligaciones legales (fiscales y laborales) tiene base en la ley ✔ (hilo F4, II.5), pero sigue sujeto a finalidad y minimización.
- **[R]** F5 no pide datos biométricos, geolocalización de personas ni fotografías de personas; la Empresa puede cargar fotografías de trabajos o instalaciones. Las listas se limitan al personal asignado al contrato. La entrega del expediente al Cliente (F5-5) excluye nómina, NSS, CURP y salario. *Nota de Cerebro (21/12/2026, C-11): los nombres del personal van solo con su autorización, salvo inspección o requerimiento informado (especificación de F5, 8).*

---

## III. Depuración

| Lo que no aporta | Por qué | Consecuencia de quitarlo |
|---|---|---|
| Volver a cargar en F5 el contrato, el CFDI, el cobro, la nómina o el paquete | Ya están en F2 y F4 | Ninguna; F5 los muestra ligados al periodo |
| Pedir evidencia por persona y día (bitácoras diarias individuales) | Carga desproporcionada; la STPS revisa el número aproximado y el objeto, no la jornada de cada día | Ninguna; la asignación con fechas y la evidencia del periodo bastan. Si el contrato pacta bitácoras, se cargan como evidencia del mecanismo |
| Fotografías del personal o geolocalización como prueba de presencia | Datos personales de más; fácil de cuestionar | Ninguna; se usan registros del Cliente (accesos) o actas |
| «Carta de materialidad» genérica firmada por el Cliente al final del año | Documento hecho para aparentar; no prueba ningún periodo concreto | Se sustituye por la confirmación de cada periodo (F5-3) |
| Opiniones de cumplimiento en el expediente de materialidad | Acreditan situación fiscal, no que el servicio existió; ya están en F1-4 | Ninguna; F6 las exporta desde F1 |
| Un nivel único y alto para todos los contratos | Satura y, al no cumplirse, pinta todo en rojo y el rojo deja de significar algo | Dos niveles (F5-2) |
| Una calificación numérica de «materialidad» | Aparenta precisión que no existe | Semáforo por periodo con la lista de lo que falta |

---

## IV. Matriz de propuestas y escenarios

### IV.1 Decisiones del usuario (aprobadas el 18/12/2026, todas como se recomendaron)

| # | Problema | Riesgo | Cambio propuesto | Carácter | Recomendación |
|---|---|---|---|---|---|
| **F5-1** [E] | Unidad del expediente | Por CFDI: un CFDI trimestral deja dos meses sin revisar y uno sin CFDI no aparece. Por cuatrimestre: la evidencia se reúne tarde | **Expediente por contrato y mes calendario.** Cada CFDI de ingreso se liga a los meses de su periodo de servicio (F4); la nómina, el SUA y la carga mensual ya son mensuales | Obligatorio (operación) | Sí, mes calendario |
| **F5-2** [E] | Proporcionalidad | Todo reforzado: saturación y rojo permanente. Todo base: lo importante queda expuesto | **Dos niveles. Base** para todos. **Reforzado** si el contrato representa al menos el 10 % de la facturación de la Empresa en los últimos doce meses (umbral ajustable por la Empresa, calculado solo con REPSE_CFDI_INGRESOS) **o** tiene un factor de riesgo: (1) el Cliente es del mismo grupo o tiene socios o administradores comunes con la Empresa; (2) el servicio se presta solo desde centros de la Empresa; (3) su resultado no queda en un bien o instalación del Cliente (informes, análisis, gestión); (4) tercero que ejecuta el mismo servicio (F2-4); (5) CFDI emitido antes del periodo de servicio o cobro anticipado; (6) requerimiento o visita del SAT sobre el Cliente o el contrato *(Nota de Cerebro, 19/12/2026, por F6-3: «requerimiento, visita o inspección de cualquier autoridad —SAT, STPS, IMSS o INFONAVIT— sobre el Cliente o el contrato»; se calcula de REPSE_NOTIFICACIONES y REPSE_DILIGENCIAS)*. Solo (1) y (3) se capturan, una vez por contrato; los demás los calcula el sistema. La Empresa puede subir un contrato a Reforzado, no bajarlo | Estratégico | Sí, participación o factor |
| **F5-3** [E] | Confirmación del Cliente | Sin confirmación, la evidencia es solo de la Empresa. Exigir siempre la expresa: Clientes que no contestan dejan todo en rojo | **Se pide cada mes en todos los contratos** (correo preparado por la plataforma y confirmado por el responsable, o acta por enlace si se aprueba F5-4). **Base:** la aceptación tácita pactada basta. **Reforzado:** debe ser expresa (acta firmada o respuesta escrita del Cliente); la tácita deja el periodo en amarillo | Recomendable | Sí |
| **F5-4** [E] | Muchas prestadoras no tienen formatos de orden de servicio, reporte ni acta | Sin formato, la evidencia no se genera o se improvisa al final | **Modelos de la plataforma** (orden de servicio, reporte del periodo, acta de entrega-recepción), sin marca AEXIS ni AXIA, **fechados el día en que se generan, sin posibilidad de fecha anterior**, con firma del Cliente por enlace (mecanismo de F2-10) o autógrafa cargada. La Empresa puede seguir cargando sus propios documentos | Recomendable | Sí |
| **F5-5** [E] | El SAT revisa al Cliente y este pide a la Empresa la prueba del servicio | Entregar todo expone datos de personas; no entregar nada pone en riesgo al Cliente y la relación | **Versión para el Cliente** por contrato y periodos elegidos: contrato, CFDI, cobros, evidencia y confirmaciones, con nombres y actividad del personal asignado, **sin nómina, NSS, CURP ni salario**; solo cuando el responsable lo confirma, por correo con acuse (D3) | Recomendable | Sí |

### IV.2 Recomendaciones que no requieren decisión

| # | Recomendación | Por qué |
|---|---|---|
| R1 | **Fecha del hecho y fecha de carga.** Toda evidencia registra la fecha del hecho (la del documento) y la fecha de carga (sistema, con huella y sello diario). Se puede cargar un documento antiguo que existía, pero queda marcado «cargado después del cierre» si el periodo ya estaba cerrado. Nada se fecha hacia atrás ni se edita: una corrección es una evidencia nueva que sustituye a la anterior, y ambas se conservan | «Nunca generes evidencia» (instrucciones, sección 5); fecha cierta de carga (plataforma) |
| R2 | **Origen de cada evidencia:** Empresa · Cliente · Tercero. Reforzado exige al menos una de origen Cliente o Tercero por periodo | La evidencia de la contraparte o de un tercero prueba más (I.7) |
| R3 | **Reglas de congruencia (P4)** fijadas aquí y ejecutadas por F4 (R7 del corte F4) y por F5 al cerrar cada mes (VI.5) | Detectar la incongruencia antes que la autoridad |
| R4 | **CFDI de ingreso de un periodo sin personas asignadas al contrato: rojo inmediato,** con tarea de explicar (servicio sin personal en sitio, error de asignación o CFDI mal ligado). Personas asignadas dos meses sin CFDI que cubra el periodo: amarillo «¿Servicio sin facturar?» | Es el indicio típico de operación inexistente (I.6); sin bloqueo (D5) |
| R5 | **La asignación lleva la actividad registrada** que ejecuta la persona en el contrato (encargo a Axia RH, V). Con una sola actividad en el contrato se toma sola. La asignación provisional de F4 (VI.8) la pide solo si el contrato tiene más de una (cambio a F4, para el Cerebro) | Ejecuta D2: acreditar qué actividad ejecuta cada persona |
| R6 | **Ficha por persona y contrato** (vista, sin dato nuevo): periodos asignados, actividad, oficio de asignación (Axia RH), credencial (P11), capacitación relacionada con la actividad (Axia CYA), CFDI de nómina por mes | Responde a una reclamación (E8 del hilo 1) y prepara las entrevistas de la inspección |
| R7 | **Tarea mensual única «Evidencia del mes»,** con la lista de contratos y lo que falta en cada uno; responsable por contrato opcional (por omisión, REPSE_RESPONSABLE) | Una tarea por contrato satura; el que opera el contrato es quien tiene la evidencia |
| R8 | **Cierre del mes por el responsable** al completar o, a más tardar, el último día del mes siguiente. Cerrar con faltantes exige una nota en bitácora y deja el periodo en rojo permanente | Un periodo sin cierre nunca se revisa |
| R9 | **Sin biometría, geolocalización ni fotografías de personas** (II.4) | Minimización |
| R10 | **Coordinador del contrato** (persona trabajadora que recibe los requerimientos del Cliente, cláusula 4 de F2) y **contacto del Cliente** para la confirmación: datos del contrato que F5 necesita y F2 no capturó. Se proponen al Cerebro para agregarlos a F2 (V) | Las órdenes de servicio dirigidas al coordinador prueban la dirección propia (pregunta del Protocolo: «¿de quién recibe instrucciones?») |
| R11 | **Cláusula 9 del modelo de F2** con la redacción de VI.7, que aplica el Cerebro al corte F2 con nota | El Cliente acepta el mecanismo de evidencia y la confirmación antes de que exista disputa (F2, I.9) |

### IV.3 Escenarios

| # | Escenario | Qué pasa jurídicamente | Qué hace el sistema |
|---|---|---|---|
| E1 | CFDI de ingreso de marzo y ninguna persona asignada al contrato en marzo | Indicio de operación inexistente (29-A fr. IX; 69-B) | Rojo inmediato (R4); tarea de explicar; la explicación y la corrección quedan en bitácora |
| E2 | El Cliente no firma actas ni contesta | Prueba solo de la Empresa | Base: la tácita pactada basta, con acuse del correo. Reforzado: amarillo; la tarea propone obtener evidencia de origen Cliente por otra vía (registros de acceso, órdenes por correo) |
| E3 | El Cliente objeta el reporte del mes | Disputa sobre el servicio prestado | Confirmación «con observaciones»; amarillo hasta que el responsable registre cómo se resolvió (nota de crédito, servicio adicional, aclaración) |
| E4 | Servicio prestado desde la Empresa (sin presencia en el Cliente) | Más difícil de probar ante el SAT; la STPS revisa igual el objeto | Factor (2) de F5-2: Reforzado; entregables con origen Cliente (recepción) o Tercero |
| E5 | Visita del SAT por el art. 49 Bis a la Empresa | Cinco días hábiles para ofrecer pruebas; emisión de CFDI suspendida | Expediente exportable por contrato y periodo desde F6, con huellas y fechas de carga; tarea en REPSE_NOTIFICACIONES (autoridad SAT) con vencimiento en días hábiles; el contrato pasa a Reforzado (factor 6) |
| E6 | El SAT revisa al Cliente y este pide la prueba | El Cliente debe acreditar la operación para deducir | Versión para el Cliente (F5-5) |
| E7 | La Empresa encuentra en junio la orden de servicio de febrero | Documento auténtico cargado tarde | Se carga con su fecha del hecho; queda «cargado después del cierre» con la fecha real de carga (R1) |
| E8 | Alguien quiere «completar» un periodo pasado con un documento nuevo | Evidencia fabricada | Los modelos de la plataforma solo llevan la fecha del día (F5-4); un reporte que describe un periodo pasado puede generarse, pero dice la fecha en que se hizo |
| E9 | Persona que atiende dos contratos en el mismo mes | Debe ser congruente con ambos | La asignación admite contratos simultáneos con fechas; la ficha muestra ambos; su CFDI de nómina va a los dos expedientes |
| E10 | Persona trabajadora que reclama al Cliente | Responsabilidad solidaria (LFT 14) | Ficha por persona y contrato exportable (R6) |
| E11 | Inspección de la STPS con entrevistas | El personal declara de quién recibe instrucciones y qué hace | La ficha y las órdenes dirigidas al coordinador sostienen las respuestas; el autodiagnóstico (D6) usa las mismas preguntas |
| E12 | Personas asignadas por encima del Anexo B | Incongruencia (F2-7) | Alerta de F2-7; F5 la muestra en el periodo y no la duplica |
| E13 | Contrato terminado con CFDI posteriores | Servicio sin contrato o cobro de lo ya prestado | CFDI con periodo de servicio posterior al término: rojo (regla de F4, O22); CFDI posterior que cubre periodos del contrato: normal |
| E14 | Registro cancelado a mitad del mes | Lo prestado después de la notificación no está amparado | El expediente sigue; los periodos posteriores a la suspensión (F2-5) muestran rojo si hay personal asignado o CFDI |

---

## V. Integración con las líneas

| Línea o función | Qué decide F5 | Qué toma o pide | Ajuste propuesto |
|---|---|---|---|
| **Axia RH** | El expediente por cliente que D2 trasladó, ahora por contrato y mes | Asignación persona-contrato-periodo (P2, pendiente); oficio de asignación; PERSONA_CENTRO_HISTORIAL; credencial (P11) | **Encargo (por el Cerebro):** (1) la asignación de P2 lleva la **actividad registrada** del contrato que ejecuta la persona (con una sola actividad, se toma sola; con lugar Cliente, es CLIENTE_ACTIVIDAD_REPSE del oficio); (2) informativo: el pendiente del paquete de contratación («la acreditación de cuál actividad presta cada persona queda en el expediente por cliente; verificar que baste ante una inspección») lo atiende F5 con la asignación con actividad y la ficha por persona y contrato (R6) |
| **Axia CYA** | Nada | Constancias filtrables por actividad REPSE (encargo del hilo 1) | Sin encargo nuevo: la ficha (R6) las lee cuando existan |
| **Axia NOMs, Compliance** | Nada | — | Sin ajuste |
| **Axia Plataforma** | Nada | Bitácora, huellas, sello diario, firma por enlace, envío con acuse, plan anual, calendario, conservación | **Encargo (por el Cerebro):** (1) nombres para el diccionario (VI.8); (2) modelos de evidencia con fecha de generación no editable (F5-4); (3) firma por enlace de actas recurrentes por un firmante externo sin usuario (extiende el pendiente VII.6 de F2); (4) factibilidad de leer del complemento de pago el número de operación y la cuenta ordenante (D4); (5) envío en lote de solicitudes de confirmación (mismo mecanismo de F4-5) |
| **F2** | Mecanismo de evidencia obligatorio por nivel (R4 de F2) | REPSE_CONTRATOS, REPSE_CONTRATO_EVIDENCIA, REPSE_CONTRATO_TERCERO, REPSE_MARGEN_PERSONAS | **Para el Cerebro (aplicación directa con nota):** (1) cláusula 9 con la redacción de VI.7; (2) dos datos del contrato: coordinador y contacto del Cliente (R10). Cambia un documento de F2: no lo modifica este hilo |
| **F4** | Reglas y márgenes de congruencia (VI.5) | REPSE_CARGAS, REPSE_CFDI_INGRESOS, REPSE_PAQUETES, asignación provisional | **Para el Cerebro:** la asignación provisional (F4, VI.8) pide la actividad solo si el contrato tiene más de una (R5) |
| **F6** | — | — | Exporta el expediente por contrato y periodo, la ficha por persona y la versión para el Cliente; fija la conservación (VII.5) |
| **F1** | — | REPSE_NOTIFICACIONES (autoridad SAT) | Factor de riesgo (6) se calcula de las notificaciones del SAT ligadas a un Cliente o contrato |

**Contradicciones con otras líneas:** ninguna. **Precisión, no contradicción:** D2 habla de «expediente por cliente»; F5 lo lleva por contrato y mes, y la vista por Cliente agrega sus contratos. No cambia ningún documento aprobado.

---

## VI. Reglas decididas (base de la especificación)

### VI.1 Pantalla del expediente

Tablero con una fila por contrato y doce columnas de meses; cada celda es un semáforo. Arriba, lo que hay que hacer: «Sube la evidencia de noviembre de 4 contratos», «Explica el CFDI de marzo sin personal asignado», «Confirma el envío de 6 solicitudes de confirmación». Al abrir una celda: lo que el sistema ya tiene (en gris, sin captura) y lo que falta (con botón de carga o de generar modelo). Filtro por Cliente (la vista «expediente por cliente» de D2).

### VI.2 Contenido por nivel (F5-1, F5-2)

| Elemento | Base | Reforzado | De dónde sale |
|---|---|---|---|
| **Del contrato (una vez)** | | | |
| Contrato vigente, convenios, verificación del Cliente | ✔ | ✔ | F2 (automático) |
| Factores de riesgo (1) y (3) | ✔ | ✔ | Captura única al dar de alta el contrato en F5 |
| Origen del servicio: requerimiento del Cliente, propuesta o cotización aceptada | Opcional | ✔ | Carga única |
| **De cada mes** | | | |
| Personas asignadas, con actividad registrada | ✔ | ✔ | Axia RH (P2) o asignación provisional (F4, VI.8) |
| CFDI de nómina de esas personas | ✔ | ✔ | F4-1 (automático) |
| CFDI de ingreso que cubre el mes | ✔ | ✔ | F4 (automático); si la facturación del contrato no es mensual, el mes queda cubierto por el CFDI de su periodo |
| Cobro | ✔ | ✔, con número de operación o comprobante de la transferencia | F4-3 (automático); en Reforzado, del complemento si es factible (V) o carga |
| Paquete fiscal enviado (si hubo cobro) | ✔ | ✔ | F4 (automático) |
| Evidencia de ejecución conforme al mecanismo pactado (REPSE_CONTRATO_EVIDENCIA) | Al menos una | Cada tipo pactado, y al menos una de origen Cliente o Tercero | Carga o modelo (F5-4) |
| Confirmación del Cliente | Expresa o tácita | Expresa | Correo con acuse o acta por enlace (F5-3) |
| Congruencia sin rojos abiertos | ✔ | ✔ | Automática (VI.5) |

**Reforzado se recalcula cada mes:** la participación usa los doce meses anteriores; un contrato que entra a Reforzado lo hace desde el mes en curso, sin exigir hacia atrás lo que no se pidió en su momento.

### VI.3 Evidencia (R1, R2)

- **Datos de cada evidencia:** contrato; mes o meses que cubre; tipo (orden de servicio · reporte del periodo · acta de entrega-recepción · entregable · registro de acceso o asistencia del Cliente · comunicación del Cliente · otro, con texto); origen (Empresa · Cliente · Tercero); fecha del hecho; personas relacionadas (opcional, solo asignadas); archivo; fecha y usuario de carga, huella (sistema).
- **No se edita ni se borra.** Una corrección es una evidencia nueva que sustituye a la anterior; ambas quedan.
- **Carga tardía:** permitida, con la marca «cargado después del cierre» y la fecha real de carga, visible en la pantalla y en toda exportación.
- **Modelos (F5-4):** orden de servicio, reporte del periodo y acta de entrega-recepción, con los datos del contrato, el mes y las personas asignadas precargados; la fecha del documento es la de su generación y no se edita. La firma del Cliente, por enlace o autógrafa cargada, completa la evidencia con origen Cliente.

### VI.4 Confirmación del Cliente (F5-3)

- **Solicitud:** del día 1 al 5 del mes siguiente, la plataforma prepara una solicitud por contrato (correo al contacto del Cliente, R10, con el reporte o acta del mes) y el responsable las confirma en lote. Nunca envío automático (criterio de F4-5).
- **Estados:** Solicitada → Confirmada expresamente · Aceptada tácitamente (diez días hábiles sin respuesta, conforme a la cláusula 9) · Con observaciones (hasta que el responsable registre la solución) · Rebotada (corregir el contacto y reenviar).
- **Respuesta del Cliente por correo:** el responsable la carga (origen Cliente) y queda en bitácora quién lo hizo; con acta por enlace, se registra sola.

### VI.5 Congruencia (P4; R3, R4)

| Cruce | Momento | Regla | Semáforo |
|---|---|---|---|
| Personas asignadas frente al Anexo B | Continuo | Margen REPSE_MARGEN_PERSONAS (F2-7) | Lo da F2; F5 lo muestra |
| Personas asignadas frente a CFDI de nómina del mes | Cierre del mes | Toda persona asignada tiene nómina en el mes; toda persona con REPSE_APLICA = Sí y nómina tiene asignación (F4, VI.8) | Amarillo por persona |
| CFDI de ingreso frente a personas asignadas | Al cargar el CFDI | Mes cubierto por un CFDI con cero personas asignadas | **Rojo inmediato** (R4) |
| Personas asignadas frente a CFDI de ingreso | Cierre del mes | Dos meses seguidos con personas asignadas y sin CFDI que los cubra | Amarillo «¿Servicio sin facturar?» |
| Personas por contrato frente a ICSOE y SISUB | Al preparar el informe (F4, R7) | Cada persona asignada en el periodo está en el informe del contrato | Amarillo antes de presentar |
| Total REPSE frente a la cédula del SUA | Si la cédula se cargó (F4-1) | Personas con REPSE_APLICA = Sí y asignación en el mes ≤ personas en la cédula | Amarillo |
| Facturación frente a costo de nómina del personal asignado | Cierre del mes, solo Reforzado | Facturación del mes menor que el costo de nómina asignado, tres meses seguidos | Amarillo informativo (servicio a pérdida: revisar precio o asignación) |

Los márgenes y plazos internos de esta tabla viven en REPSE_TABLA_PLAZOS (no en el texto). Ninguno bloquea (D5).

### VI.6 Semáforo, cierre, plan anual y calendario

- **Por contrato y mes:** gris durante el mes; amarillo desde el día 1 del mes siguiente mientras falte algo; **verde** al completar el nivel y cerrar; **rojo** desde el día siguiente al último día del mes siguiente sin cierre, al cerrar con faltantes (rojo permanente, nota en bitácora, R8) o de inmediato por la regla R4.
- **Tarea mensual «Evidencia del mes» (REPSE-EVID-aaaa-mm):** se abre el día 1 del mes siguiente; fecha límite interna, último día de ese mes; destinatarios, los responsables por contrato (R7).
- **Plan anual:** entra cada periodo en rojo como regularizable, con referencia **«Plazo interno»** (PAC_REFERENCIA_TIPO de la plataforma), porque no es plazo normativo.
- **Calendario:** tipo de evento nuevo «Evidencia del mes», de fecha límite; y «Confirmación del Cliente», con la fecha de la aceptación tácita.

### VI.7 Cláusula 9 del modelo de F2 (redacción propuesta; la aplica el Cerebro al corte F2)

> **9. Evidencia del servicio.** [SI REPSE_CONTRATO_EVIDENCIA incluye «órdenes de servicio»]El Cliente solicitará los servicios mediante órdenes de servicio por escrito dirigidas a {{REPSE_CONTRATO_COORDINADOR}}, coordinador designado por la Empresa, o a quien la Empresa designe por escrito.[FIN SI] La Empresa documentará los servicios prestados en cada mes calendario mediante {{REPSE_CONTRATO_EVIDENCIA}}, que entregará al Cliente a más tardar el quinto día hábil del mes siguiente. El Cliente, por conducto de {{REPSE_CONTRATO_CONTACTO}}, manifestará por escrito su conformidad o sus observaciones dentro de los diez días hábiles siguientes a su recepción; si no lo hace, se tendrán por aceptados para efectos de facturación y pago. Las observaciones se atenderán conforme a este contrato y no suspenderán el pago de los servicios no observados. Cada parte conservará esa documentación durante el plazo que exijan las disposiciones fiscales.

Los plazos de cinco y diez días hábiles son contractuales y pueden quedar fijos en el texto (criterio del corte F2, VI.5).

### VI.8 Impacto en el sistema (nombres propuestos al Cerebro; verificados contra el diccionario v1.25 y los cortes F1, F2 y F4: ninguno existe)

**Variables nuevas de Axia REPSE**

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_EXPEDIENTES | Evento (contrato y mes) | Registro: contrato, mes, nivel aplicado, elementos (VI.2) con su estado, semáforo, cierre (quién, cuándo, nota si hay faltantes) | Uno por contrato vigente y mes; cierre con faltantes exige nota | Tablero; tarea mensual; plan anual (Plazo interno); F6 |
| REPSE_EVIDENCIAS | Evento | Registro: contrato, meses, tipo, origen (Empresa · Cliente · Tercero), fecha del hecho, personas relacionadas, archivo; sistema: fecha y usuario de carga, huella, marca «cargado después del cierre», evidencia que sustituye | Fecha del hecho obligatoria y no posterior a la carga; personas solo asignadas al contrato; no se edita ni se borra | REPSE_EXPEDIENTES; versión para el Cliente (F5-5); F6 |
| REPSE_CONFIRMACIONES | Evento (contrato y mes) | Registro: solicitud (fecha, acuse), estado (VI.4), respuesta (archivo, origen Cliente), solución de observaciones | Estado obligatorio; «Aceptada tácitamente» solo tras el plazo | Elemento de REPSE_EXPEDIENTES; calendario *Nota de Cerebro (20/12/2026, F3): admite el origen «Área usuaria» para la recepción del servicio en posición Contratante: tácita a los diez días hábiles en Base, expresa en Reforzado (corte F3, R6).* |
| REPSE_CONTRATO_NIVEL | Calculada (contrato y mes) | Base · Reforzado, con el motivo (participación o factor) | La Empresa puede subirlo, no bajarlo; el cambio manual queda en bitácora | Contenido exigido (VI.2) |
| REPSE_CONTRATO_FACTORES | Del contrato | Dos respuestas: Cliente del mismo grupo o con socios o administradores comunes (Sí/No); resultado que no queda en un bien o instalación del Cliente (Sí/No) | Obligatorias, sin valor por omisión, al dar de alta el contrato en F5 | REPSE_CONTRATO_NIVEL *Nota de Cerebro (20/12/2026, F3): en posición Contratante suma los factores de Reforzado de F3-5 (corte F3, IV.1 y VI.9); el expediente por contrato y mes sirve a esa posición (R3).* |
| REPSE_CONTRATO_ORIGEN | Del contrato | Archivo y fecha: requerimiento, propuesta o cotización aceptada | Obligatorio en Reforzado | Elemento del contrato |
| REPSE_CONTRATO_RESPONSABLE | Del contrato | Usuario de la plataforma | Opcional; por omisión REPSE_RESPONSABLE | Destinatario de la tarea mensual (R7) |
| REPSE_CONTRATO_COORDINADOR | Del contrato (dato de F2, propuesto al Cerebro) | Persona trabajadora de la Empresa | Persona activa con REPSE_APLICA = Sí | Cláusulas 4 y 9; modelos de orden de servicio |
| REPSE_CONTRATO_CONTACTO | Del contrato (dato de F2, propuesto al Cerebro) | Nombre, cargo y correo del representante del Cliente para el contrato | Correo con formato | Cláusula 9; solicitudes de confirmación (VI.4) |
| REPSE_UMBRAL_REFORZADO | Configuración propia de Axia REPSE (por Empresa) | Porcentaje | Por omisión 10 | REPSE_CONTRATO_NIVEL |
| REPSE_CONGRUENCIA | Calculada (contrato y mes) | Resultado de cada cruce de VI.5 | — | Semáforo; alerta R4; F4 (R7) |
| REPSE_TABLA_PLAZOS (de F1; se agregan renglones) | Configuración propia (AEXIS) | Tabla con vigencia | — | Internos: cierre el último día del mes siguiente; solicitud de confirmación del día 1 al 5; diez días hábiles de aceptación tácita (contractual); dos meses sin CFDI; tres meses de facturación menor que la nómina |
| REPSE_TABLA_CONSECUENCIAS (de F4; se agrega renglón) | Configuración propia (AEXIS) | Tabla con vigencia | Fecha de inicio de vigencia obligatoria | **T9:** CFDI que no ampara una operación real (CFF 29-A fr. IX y 49 Bis): suspensión de la emisión de CFDI desde la notificación, resolución en un máximo de veinticuatro días hábiles, publicación con efectos generales, vista penal (113 Bis). Vigente desde 01/01/2026 ✔ (sustituye a T7 ◐ en lo que se refiere al emisor) |

**Variable existente de Axia RH que se pide ampliar (encargo):** la asignación persona-contrato-periodo de P2 (aún sin nombre en el diccionario) agrega la actividad registrada del contrato.

**Sin cambios a variables de F1. Cambios a F2 y F4 solo por decisión del Cerebro (V).**

---

## VII. Pendientes de validación

1. **Jurisprudencia y precedentes** (2a./J. 78/2019 (10a.), registro 2020068; VIII-P-SS-649 del TFJA): consultar el texto en el Semanario Judicial de la Federación y en la revista del TFJA. Solo sostienen el diagnóstico; ninguna regla depende de ellos.
2. **Texto literal del CFF 29-A fr. IX y 49 Bis** (DOF 07/11/2025): el contenido se confirmó en el SIDOF por resumen; transcribir para la tabla de consecuencias (T9).
3. **CFF 69-B y RCFF 33 A fr. VIII:** releer el texto vigente. No cambian las reglas.
4. **Aceptación tácita como prueba ante el SAT** (II.3) ◐: es interpretación; si aparece un criterio que la descarte, la Base también tendría que pedir la expresa (hecho nuevo para F5-3).
5. **Conservación** del expediente (CFF 30, LFT 804; hilo 1, VII.12): la fija F6 con la plataforma; mientras tanto, rige el plazo más largo que aplique a sus documentos.
6. **Factibilidad técnica** (programador): número de operación y cuenta ordenante del complemento de pago; firma por enlace de actas recurrentes; modelos con fecha no editable.
7. **P2 de Axia RH** sigue pendiente: sin ella, F5 funciona con la asignación provisional de F4 (VI.8).

**Fuentes de este hilo:** [SIDOF, decreto de reformas al CFF, DOF 07/11/2025 (docFuente 5772358)](https://sidof.segob.gob.mx/notas/docFuente/5772358) · [IDC, reformas 2026 al CFF, 11/11/2025](https://idconline.mx/fiscal-contable/2025/11/11/alerta-fiscal-publican-reformas-2026-de-cff-y-liesps) · [CFF vigente, Cámara de Diputados](https://www.diputados.gob.mx/LeyesBiblio/pdf/CFF.pdf) · [IDC, operaciones inexistentes en facultades de comprobación (2a./J. 78/2019)](https://idconline.mx/fiscal-contable/2019/07/01/operaciones-inexistentes-en-facultades-de-comprobacion) · [IDC, los contratos no bastan para acreditar la materialidad (VIII-P-SS-649)](https://idconline.mx/fiscal-contable/2022/07/12/contratos-no-bastan-para-acreditar-la-materialidad) · [Reglamento del CFF, art. 33 (mley.mx)](https://mley.mx/Reg_CFF/articulo/33/).
