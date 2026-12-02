# Registro de decisiones — Axia NOMs

Lo escribe solo el Cerebro de Axia NOMs. Creado el 15/11/2026. Última integración de cortes: 02/12/2026 (Corte - Módulo NOM-019, 02/12/2026, act. 8; Corte - Módulo NOM-035, 30/11/2026, act. 13; Corte - Módulo NOM-030, 27/11/2026; Corte - Autodiagnóstico NOMs, 27/11/2026, act. 1) y cambios de Axia RH del 30/11 y 01/12/2026 (diccionario único v1.4).

La arquitectura general (niveles de captura, atributos de puesto), las convenciones de redacción y los nombres canónicos de las variables compartidas **no se repiten aquí**: rigen `base-comun/arquitectura-y-convenciones.md` y `base-comun/diccionario-variables.md`. Este registro solo contiene lo propio de la línea. El detalle de cada módulo vive en su corte y en sus documentos de trabajo (documentos del proyecto Axia NOMs).

Estados: **provisional** (decisión tomada en una conversación, sujeta a revisión final), **aprobada** (el usuario la aprobó expresamente; sigue siendo revisable en la revisión final), **propuesta** (planteada en una conversación o por Cerebro, sin decisión del usuario), **borrador** (texto redactado, sin revisión del usuario).

---

## 1. Catálogo de documentos y módulos

| Módulo / documento | NOM | Se activa cuando | Estado |
|---|---|---|---|
| **Autodiagnóstico NOMs** (banco de preguntas: perfil del centro, prueba del inspector, señales de riesgo, reglas del resultado). Versión pública (gancho comercial, con marca AEXIS) e interna (primera versión de PERFIL_SST_CENTRO) | Todas las del catálogo | Prospecto o centro nuevo | Diseño aprobado (provisional); banco v1 armado; reglas R03, R04, R05, R09, R10, R11 y R15 por aprobar; faltan pantallas, informe y aviso de privacidad del prospecto |
| **Carga de plantilla** (nómina en Excel, cédula del SUA o formato propio; control contra el «Total de Cotizantes»; asignación de centros; constancia de plantilla) | Todas | Cliente sin Axia RH (modalidad 2) | Reglas aprobadas el 26/11/2026; formato, asignación y constancia en borrador (documento de la NOM-035) |
| Módulo NOM-035: Guías I, II o III y V, calificación, análisis individual y por centro, borrador del programa de intervención, informe y difusión | NOM-035-STPS-2018 | Todo centro; guía según NOM035_TRAMO | **Modelo completo en borrador** (30/11/2026): aviso, carga, actualización, Guía V y calificación, flujo y textos T1 a T12, ficha individual, reporte para la Empresa, versión para el personal, informe, programa con IA, catálogo de 43 acciones, matriz de permisos, alerta 7.9 y registros 5.8. Sigue la revisión final; después, la especificación funcional |
| Aviso de privacidad de la evaluación de factores de riesgo psicosocial | NOM-035 / LFPDPPP | Cada evaluación | Borrador |
| Política de prevención de riesgos psicosociales | NOM-035 (5.1) | Todo centro | Axia Compliance, en coordinación con esta línea |
| Módulo NOM-030: designación (D-1 patrón, D-2 interno, D-3 externo y mixto), diagnóstico (DX), programa (PR), respuesta inmediata (RI), informe anual (IA), comunicado y acuse de las personas trabajadoras (CO-2) | NOM-030-STPS-2009; RFSST | Todo centro | Todos los modelos en borrador (27/11/2026); falta la revisión del usuario. CO-1 (acta de recepción) eliminado |
| Matriz de obligaciones, motor de aplicabilidad y catálogo ACCIONES_AUTORIDAD_SALUD (transversales) | Todas | Todo centro | Diseño propuesto en la conversación de la NOM-030 |
| Módulo NOM-019: comisión de seguridad e higiene. Modelos CSH-1 (solicitud y convocatoria), CSH-2 (designación obrera), CSH-3 (acta de constitución y actualización), CSH-4 (programa de recorridos, generado del calendario), CSH-5 (acta de recorrido), CSH-6 (investigación), CSH-7 (programa de capacitación), CSH-8 a, b y c (difusión), CSH-9 (respuesta de la Empresa a las medidas), CSH-10 (nombramiento y constancia de integrante; BP) y EXP-019 (índice del expediente de inspección). Diseño de la comisión dentro de la plataforma y calendario | NOM-019-STPS-2011 | Todo centro; TRAMO019 (<15 / ≥15) | **Todos los modelos y el diseño aprobados** (02/12/2026, provisionales). Sigue la especificación para programación cuando el usuario dé el modelo por terminado |
| Módulo NOM-002: prevención y protección contra incendios | NOM-002-STPS-2010 | Todo centro | Por diseñar; se diseña sin esperar la modificación. **Siguiente conversación** |
| Contrato de prestación de servicios AEXIS–cliente | — | Todo servicio | Otra conversación, sin iniciar. Contenido mínimo acumulado en el mapa, apartado 6 |
| Resto del catálogo | Ver `mapa.md`, apartado 2 | — | Catálogo y orden aprobados el 15/11/2026 |

---

## 2. Arquitectura propia de la línea

- (15/11/2026, aprobada; anotada en la base común el 17/11/2026) **Configuración propia de Axia NOMs.** Por empresa y por centro, ligada a la empresa y a los centros de Axia RH, para los datos que solo usa esta línea. No duplica datos de Axia RH; lo que use otra línea o se capture en el organigrama o el alta se pide por encargo.
- (15/11/2026, aprobada) **Unidad de cumplimiento: el centro de trabajo** (catálogo único de centros de Axia RH, CENTRO_NOMBRE, incluidas las instalaciones del catálogo de clientes REPSE donde se prestan servicios).
- (15/11/2026, aprobada; estructura del 16/11/2026, propuesta) **Matriz de obligaciones en dos capas.** (1) Catálogo de filas de plataforma (MATRIZ_OBLIGACIONES), con versión y vigencia por fila: NOM y numeral, fuente (NOM, RFSST o LFT), tipo (obligación, buena práctica o medida estratégica), condición de activación, responsable, plazo o periodicidad, evidencia, quién puede elaborarla o validarla, alerta. (2) Una instancia por centro con estado y evidencia. Una fila solo pasa a «Cumple» con evidencia vigente; sin evidencia queda «Declarada sin evidencia».
- (15/11/2026, aprobada; reglas del 16/11/2026, propuestas) **Motor de aplicabilidad.** Cuestionario por centro (CUESTIONARIO_APLICABILIDAD, plataforma) con respuestas Sí / No / No sé; «No sé» nunca equivale a «No aplica». Se revalida con cada diagnóstico anual y por evento. Sus respuestas forman PERFIL_SST_CENTRO. Genera el inciso d) del diagnóstico de la NOM-030 (6.1 y 6.2). (27/11/2026) El bloque 1 del autodiagnóstico y CUESTIONARIO_APLICABILIDAD son el mismo catálogo; el autodiagnóstico agrega P01 a P03 y P20.
- (27/11/2026, propuesta) **Ingreso desde el autodiagnóstico.** Al contratar, las respuestas del autodiagnóstico pasan a PERFIL_SST_CENTRO y a la instancia de la matriz; nada entra como «Cumple»: queda «Declarada sin evidencia» o «Por determinar» hasta la visita de confirmación (R13).
- (15/11/2026, aprobada) **Estudios técnicos de terceros.** El sistema registra el estudio, su fecha, vigencia, autor y acreditación, y alerta la renovación; no lo elabora.
- (15/11/2026, aprobada; precisada el 16/11/2026) **AEXIS como responsable de seguridad y salud.** AEXIS puede ser el responsable externo de la NOM-030. Cuando interviene AEXIS, la modalidad por omisión es **mixta**: AEXIS más un enlace interno por centro (NOM-030, 3.15 y 9.2); el cliente puede cambiarla a externa. Requiere contrato o anexo por centro con el contenido de 4.1 y 4.2, personas físicas titular y suplente, y evidencia de la capacitación de su personal. **AEXIS no asume:** las obligaciones patronales, la ejecución de las acciones, la medicina del trabajo, los estudios de terceros, el dictamen de unidad de verificación ni la integración de la comisión.
- (16/11/2026, usuario) **Método de captura con visita de confirmación.** La Empresa contesta en la plataforma (cuestionario, fotografías, documentos, estudios) y AEXIS confirma con una visita al centro antes de firmar cada diagnóstico (inicial y anual). Sin visita registrada, el diagnóstico queda «Preliminar». Los cambios entre visitas se actualizan con evidencia de la Empresa y se confirman en la siguiente. La Empresa da acceso y responde de lo que declara; el diagnóstico declara su método. En los textos: «visita de confirmación».
- (16/11/2026, usuario) **Catálogo de responsables.** RESPONSABLES_NOMS (configuración NOMs, empresa) es el catálogo común; cada NOM tiene su propia variable de responsable que lo referencia. Los responsables de la NOM-030 y de la NOM-035 no se unifican.
- (27/11/2026, usuario) **Clientes sin Axia RH (modalidad 2).** Un cliente puede contratar solo NOMs: entrega siempre su plantilla (nómina, cédula del SUA o formato propio) y el sistema la carga con las reglas de la NOM-035. Se descarta el registro abierto sin plantilla. **Regla común a todas las NOMs.** (30/11/2026, aprobada) Esos datos de empresa, centro y persona se guardan en la capa de datos de Axia RH (mismas tablas y nombres del diccionario único), llenada por la carga; **no se habilita ninguna función de Axia RH**: el acceso a pantallas, módulos y documentos es por producto contratado. Si el cliente contrata después Axia RH, los datos se completan sin recaptura.
- (16/11/2026, propuesta) **Conteo por centro.** Personas trabajadoras de la Empresa con alta activa asignadas al centro; no cuentan las de contratistas. Al bajar de tramo no se retira nada de lo ya implantado.
- (27/11/2026) **Claves vigentes en los textos.** Los módulos citan la NOM-017-STPS-2024 aunque otras NOMs vigentes (NOM-006-STPS-2023, NOM-029-STPS-2011) remitan todavía a la NOM-017-STPS-2008.
- (27/11/2026, propuesta) **Umbrales.** Los umbrales de activación (kilogramos, alturas, porcentaje de teletrabajo, tramos de plantilla) viven en la tabla de plataforma UMBRALES_NOM con vigencia, no en los textos ni en las preguntas.
- (15/11/2026, aprobada) **Alcance de la línea.** Entran los grupos A y B del mapa y, como filas de la matriz, el grupo C. Quedan fuera por ahora las NOMs de producto y las de un sector.
- (15/11/2026, regla del proyecto) Cada obligación se clasifica como obligación de la NOM (con numeral), del RFSST o de la LFT, buena práctica o medida estratégica.
- (30/11/2026 y 02/12/2026, aprobada) **Excepción de marca: hoja membretada de AEXIS.** Llevan membrete de AEXIS (AEXIS_MEMBRETE) solo los documentos que AEXIS emite como trabajo profesional propio: ficha individual, reporte del centro e informe de la NOM-035; informe anual del responsable al patrón (NOM-030, 5.7) cuando el responsable es AEXIS; informe del autodiagnóstico. Van sin marca los que la Empresa emite, adopta, firma o exhibe como propios (designaciones, diagnóstico y programa de la NOM-030, programas —incluido el de la NOM-035—, versión para el personal, respuesta inmediata, comunicados, actas y procedimientos); ahí AEXIS aparece solo con los datos que exija la NOM. La marca Axia nunca aparece. La implementación es de Axia Plataforma (encargo del 02/12/2026).
- (02/12/2026, aprobadas) **Reglas comunes de la línea.** (1) Las periodicidades de todas las NOMs se cuentan por mes calendario, con avisos de anticipación y un aviso adicional el día exacto de vencimiento que advierte que, contado por días, el plazo se excede al día siguiente; el usuario acepta el riesgo del conteo por mes con ese aviso como mitigante. (2) ~~Una sola regla de ajuste de tramo~~: **sustituida el 02/12/2026** por la decisión «plazo por NOM y plan anual de cumplimiento» (abajo). (3) Los reportes de resultados para la Empresa van de lo general a lo particular, con patrón visual.
- (02/12/2026, usuario) **Plazo de ajuste por NOM y plan anual de cumplimiento.** Cada NOM tiene su propio plazo interno de ajuste por cambio de tramo (NOM030_DIAS_AJUSTE_TRAMO, CSH_DIAS_AJUSTE_TRAMO, el que defina la NOM-035 y los que creen las demás). Además, el cliente podrá configurar un **plan anual de cumplimiento**, común a todo el software, en el que elige en qué mes regulariza cada pendiente (filas de la matriz que no cumplen y ajustes por cambio de tramo). Riesgo explicado una vez: el plan es interno, no suspende la obligación ni amplía los plazos que fija la norma; mientras la fila esté «por regularizar» hay incumplimiento sancionable (LFT 994). Regla propuesta: elección libre del mes; si rebasa un plazo normativo, el sistema advierte sin bloquear; la fila solo pasa a «Cumple» con evidencia vigente. El plan anual se pide a Axia Plataforma (encargo del 02/12/2026).
- (02/12/2026, usuario) **Axia Plataforma (a cargo de Giorgio)** ve los niveles de usuario, perfiles y cuestiones generales del software (firma electrónica, reglas de pantallas y documentos, notificaciones, bitácora, conservación). Esta línea le pide lo que necesita en `encargos-para-axia-plataforma.md`.
- (02/12/2026, aprobada en la NOM-019) **Catálogo de puntos de verificación de los recorridos** (CSH_PUNTOS_VERIFICACION, plataforma): se construye NOM por NOM en la conversación de cada NOM; carga inicial con las NOMs del grupo A del mapa.
- (02/12/2026, aprobada en la NOM-019) **Avisos dentro del turno.** Las tareas y notificaciones a integrantes de la comisión solo llegan dentro de su turno (LFT 510). Candidata a regla de la plataforma (encargo).
- (02/12/2026, aprobada en la NOM-019) **AEXIS no integra la comisión** (LFT 11; NOM-019, 7.2): asesora sin voto ni firma (perfil ASESOR_CSH). Confirma el límite «integración de la comisión» de AEXIS como responsable.
- (01/12/2026, base común) **Reglas de todo el sistema** (registro de Axia RH; hoy a cargo de Axia Plataforma): formato de moneda $1,000.00; ninguna pantalla pide un dato que el sistema ya tiene o puede calcular (se muestra precargado y, si procede, editable). Aplican a Axia NOMs.
- (01/12/2026, base común) **Sin AUTORIDAD_INSPECCION.** La variable se eliminó en Axia RH; los documentos que se dirijan a la autoridad usan texto fijo («la Inspección del Trabajo competente») y, si hace falta el ámbito, COMPETENCIA.
- (22/11/2026, base común) **PDF.** Rige la regla vigente de la base común: el PDF se genera con la impresión del navegador, sin encabezado ni pie. Sustituye la regla anterior de generarlo en el servidor; el usuario actualiza las instrucciones del proyecto (30/11/2026).

---

## 3. Decisiones por módulo

### 3.1 NOM-035-STPS-2018 (factores de riesgo psicosocial)

Fuente: «Corte - Módulo NOM-035» (27/11/2026, act. 3; sustituye la act. 6 del 10/11/2026 del proyecto de Axia RH, que queda como historial en `cortes/`).

| Fecha | Decisión | Estado |
|---|---|---|
| 10/11/2026 | Tramos por centro: ≤15, Guía I, política y difusión; 16-50, Guía II a todo el personal; >50, Guía III, censo o muestra | Provisional |
| 10/11/2026 | Tres niveles de acceso: responsable de la evaluación (ficha completa); RH (lo necesario para actuar); jefaturas y dirección (agregados con mínimo de 5 respuestas) | Provisional |
| 10/11/2026 | Respuestas identificadas por persona, sin modo anónimo. AEXIS recibe todos los resultados, conserva respaldo y decide a quién del cliente se envían | Provisional |
| 10/11/2026 | Censo por omisión; muestra solo en centros >50 | Provisional |
| 10/11/2026 | El programa lo valida AEXIS o un profesional de la salud del cliente; sin profesional, el tercer nivel se redacta como canalización (8.5 c y 5.6) | Provisional |
| 10/11/2026 | Guía I positiva: aviso «requiere valoración clínica», sin respuestas, al contacto de canalización y a AEXIS; el cliente marca «canalizado»; recordatorio | Provisional |
| 10/11/2026 | Programa de intervención obligatorio si al menos un cuestionario resulta medio, alto o muy alto (II.4 y III.4); alcance limitable a áreas o personas (8.4 a) | Provisional |
| 10/11/2026 | Resultado del centro: distribución por nivel (principal) y promedio calificado (complementario); el informe declara el método (7.7 d) | Provisional |
| 10/11/2026 | Uso exclusivo de los resultados para mejorar el ambiente de trabajo; se dice en la pantalla de instrucciones | Provisional |
| 10/11/2026 | Aviso de privacidad propio de la evaluación, emitido por el cliente; AEXIS como persona encargada, sin nombrarla; casilla de consentimiento expreso; negativa con constancia y alerta; «no contestó» si nunca abre el acceso | **Aprobada** |
| 10/11/2026 | Bitácora de envíos con destinatarios abiertos; medio Sistema / Externo | Provisional |
| 10/11/2026 | Se retira la alerta de incongruencia entre la pregunta filtro y el organigrama | Provisional |
| 16/11/2026 | Conservación fija de 5 años desde la conclusión de cada evaluación (criterio de AEXIS, no plazo legal). Se elimina NOM035_CONSERVACION_ANOS | Provisional |
| 16/11/2026 | La casilla de consentimiento se mantiene; el apartado 5 del aviso distingue las finalidades que la requieren | Provisional |
| 16/11/2026 | El responsable de la NOM-035 no se unifica con el de la NOM-030 (ambos referencian RESPONSABLES_NOMS); si la NOM-030 es AEXIS, el sistema propone AEXIS, editable | Provisional |
| 26/11/2026 | Dos modalidades, un solo flujo; cada dato lleva su origen (sistema, carga del cliente o captura de la persona) | Provisional |
| 26/11/2026 | Reglas de carga de la modalidad 2: fuentes, datos mínimos, código impreso, sexo de la CURP, constancia de plantilla sin la cual no se abren los accesos; lectura de la cédula del SUA con control contra el «Total de Cotizantes»; mapeo de columnas de nómina por AEXIS, guardado por cliente | **Aprobadas** |
| 26/11/2026 | Formulario opcional de actualización de datos antes de la evaluación; alimenta la precarga de la Guía V | Provisional |
| 27/11/2026 | La regla de carga por nómina y cédula del SUA aplica a todas las NOMs | **Aprobada** |
| 27/11/2026 | Universo: plantilla confirmada a la fecha de corte; bajas antes de contestar salen del denominador; altas posteriores van a la siguiente evaluación; rige el tramo a la fecha de corte; la Guía I puede aplicarse fuera de la ventana | **Aprobada** |
| 27/11/2026 | Aviso breve para la actualización de datos, solo en modalidad 2 sin aviso propio del cliente; sin casilla; registro de fecha y hora | **Aprobada** (texto en borrador) |
| 27/11/2026 | Ficha de la Guía V al final del cuestionario, precargada, con las opciones textuales de la NOM; contrato de temporada como tiempo indeterminado; «Honorarios» se conserva, con aviso a AEXIS si aparece | Borrador |
| 27/11/2026 | Calificación: límite inferior inclusivo y superior exclusivo; muy alto ≥; preguntas condicionadas con «No» al filtro valen 0; regla GR.I tal como la NOM; sin nivel por dimensión (la NOM no fija cortes) | Borrador |
| 27/11/2026 | Acciones por nivel (Tablas 4 y 7); rige el nivel más alto de Cfinal del centro | Borrador |
| 27/11/2026 | Si ningún Cfinal llega a medio, pero una categoría o dominio sí, el borrador del programa incluye acciones recomendadas, registradas como recomendación y no como programa obligatorio | **Aprobada** |
| 27/11/2026 | Cortes por grupo: no se muestran grupos menores al mínimo, ni por diferencia ni por cruce; la Guía I no entra al reporte del centro | Borrador |
| 30/11/2026 | Periodicidad (7.9) por mes calendario: ancla en el mes de cierre de la ventana de la última evaluación completa; vence el mismo mes dos años después. Avisos tres meses antes, un mes antes, al iniciar el mes, el día exacto («vence hoy», a AEXIS, RH y Dirección, con la advertencia de que contado por días el plazo se excede al día siguiente) y cada mes si se vence. Riesgo del conteo por mes aceptado por el usuario | **Aprobada** |
| 30/11/2026 | Centro que pasa de 50 a más de 50: el sistema exige una evaluación con la Guía III («requiere evaluación por cambio de tramo», aviso mensual hasta cerrarla). Criterio de AEXIS, más estricto que la NOM | **Aprobada** |
| 30/11/2026 | Inciso c) del 5.8: en inspección se muestra en consulta y no va en el expediente | **Aprobada** |
| 30/11/2026 | Permisos: jefaturas sin lista de pendientes; el programa lo adopta y firma la Dirección (NOM035_FIRMANTE_PROGRAMA); expediente de inspección en PDF sin datos individuales; dos perfiles de AEXIS. La configuración general de perfiles de la familia se hará en otra conversación | **Aprobada** |
| 30/11/2026 | Reporte e informe separados; comparativo automático; vista de varios centros si AEXIS la activa; reporte completo para Dirección y RH; jefaturas solo su área si cumple el mínimo; reporte visual de lo general a lo particular | **Aprobada** |
| 30/11/2026 | Inciso c) del informe: operaciones del centro. Evaluación posterior: la fija AEXIS; si no, la siguiente periódica. Catálogo de acciones redactado en el módulo y mantenido por AEXIS. Recordatorio de adopción cada NOM035_DIAS_CANALIZACION días | **Aprobada** |
| 30/11/2026 | Versión para el personal: solo resultados generales; ficha propia solo si la persona la pide; contacto de consulta (7.8): RH | **Aprobada** |
| 30/11/2026 | Hoja membretada de AEXIS en ficha, reporte e informe; programa y versión para el personal a nombre de la Empresa; PDF carta con vista previa, vigencia y versión por documento | **Aprobada** (excepción de marca, sección 2) |
| 30/11/2026 | Flujo: solo AEXIS abre el evento y fija ventana y recordatorios; avance en tiempo real; Guía I para todo el universo; reapertura solo por AEXIS, sin envíos; umbral de cobertura 80 %; código de un solo uso o código más fecha de nacimiento | **Aprobada** |
| 30/11/2026 | Riesgos legales aceptados por el usuario: no se sanciona la negativa al aviso (LFPDPPP, art. 8); las invitaciones piden contestar dentro de la jornada (LFT, art. 58) | **Aprobada** |
| 30/11/2026 | Alerta 7.9 solo para centros de 16 o más; la evaluación anticipada mueve el ancla; el evento cancelado no cuenta; centro nuevo o que pasa de 15 a 16 o más queda «sin evaluación» con aviso inmediato; centro que baja a 15 o menos detiene el plazo; cambio de tramo con la regla de ajuste de tramo de la línea | Provisional (sin objeción) |
| 30/11/2026 | Registros 5.8 por centro con historial y conservación de cinco años; NOM035_VALORACION (dato sensible) con tres orígenes (Guía I, violencia laboral y factores de riesgo, exámenes del 5.6), visible solo para AEXIS y el contacto de canalización | Provisional (sin objeción) |
| 30/11/2026 | Centros de hasta 15: sin informe ni programa | Provisional (sin objeción) |

### 3.2 NOM-019-STPS-2011 (comisiones de seguridad e higiene)

Fuente: «Corte - Módulo NOM-019» (02/12/2026, act. 8) y sus documentos de trabajo. NOM cotejada literalmente el 02/12/2026.

| Fecha | Decisión | Estado |
|---|---|---|
| 26/10/2026 | La comisión y su alerta salen de Axia RH y pasan a esta línea | Aprobada (en Axia RH) |
| 27/11/2026 | La comisión **recibe y conoce** el diagnóstico y el programa de la NOM-030 (bloque de acuses, sin acta aparte), no los aprueba; no designa al responsable ni emite el diagnóstico | Provisional; confirmada por la NOM-019 |
| 02/12/2026 | P1: TRAMO019 (<15 / ≥15) con el mismo conteo de la NOM-030 (CENTRO_PLANTILLA_NUM); al llegar a 15, reintegración en plazo interno; al bajar, no cambia nada | Aprobada (provisional) |
| 02/12/2026 | P2: fin de periodo a los dos años con alerta y alternancia propuesta de coordinador y secretario (9.1); también dos años en centros de menos de 15 (BP) | Aprobada (provisional) |
| 02/12/2026 | P3: CSH_REPRESENTANTES_POR_PARTE por centro; 1 con <15; mínimo recomendado 2 con ≥15; paridad (LFT 509). No usa NUM_REPRESENTANTES_POR_PARTE (por empresa) ni suplentes (9.2: suple un vocal) | Aprobada (provisional) |
| 02/12/2026 | P4 (resuelve C3): se reutiliza DESIGNACION_OBRERA. Sin sindicato, mayoría de las personas trabajadoras **del centro** por asamblea con quórum de más de la mitad o por firmas de conformidad de más de la mitad; si no se acredita, marca «Sin mayoría acreditada» con alerta, sin bloquear (no se imprime). Con sindicato, oficio sindical. Solo personas que laboran en el centro (7.2), nunca de confianza como candidatas (LFT 183); el personal de confianza sí vota o firma | Aprobada (provisional) |
| 02/12/2026 | La Empresa solo convoca y da el lugar; las personas trabajadoras eligen la mesa de su asamblea. La Empresa no firma CSH-2. El representante de la Empresa firma CSH-3 por la designación patronal y las garantías | Aprobada (provisional) |
| 02/12/2026 | P5: solicitud del 5.3 con acuse obligatoria antes del acta; convocatoria y constancia de publicación en un solo documento (CSH-1); la designación patronal (5.2) va dentro del acta | Aprobada (provisional) |
| 02/12/2026 | P6: registro único de medidas. La Empresa responde Aceptada (entra al programa de la NOM-030 con origen «Comisión»), Alternativa equivalente o No procedente (motivadas); sin «No procedente» si la medida cita una obligación normativa; seguimiento trimestral desde ese registro | Aprobada (provisional) |
| 02/12/2026 | P7: disparadores automáticos del recorrido extraordinario (9.9): defunción o incapacidad permanente, cambio de instalaciones o procesos, reporte calificado por la comisión | Aprobada (provisional) |
| 02/12/2026 | P8: INC-1 abre la investigación; entrega de la información del 5.9 con acuse; la investigación omite salario, NSS, CURP, domicilio, teléfono, beneficiarios, edad y sexo, y no acepta la culpa individual como única causa | Aprobada (provisional) |
| 02/12/2026 | P9: avisos de difusión generados por el sistema (integrantes con puesto, turno y área; resultados; medidas), sin identificar a la persona accidentada; fecha solo por mes | Aprobada (provisional) |
| 02/12/2026 | P10 (resuelve la NOM-035, 6.4 y 6.5, y C4): la comisión solo canaliza (al mecanismo de quejas o al responsable de la NOM-035) en CSH_HORAS_CANALIZACION; en su expediente solo queda folio y fecha | Aprobada (provisional) |
| 02/12/2026 | P11: inducción inmediata como tarea del alta de integrante; programa anual de capacitación con los ocho temas del 10.2, impartido por Axia CYA (los temas 10.2 e) y f) los imparte AEXIS según las NOMs del centro); lo aprueba la Empresa | Aprobada (provisional) |
| 02/12/2026 | P12 (estratégica): la visita de confirmación de la NOM-030 coincide con un recorrido ordinario; AEXIS asiste como asesor sin voto | Aprobada (provisional) |
| 02/12/2026 | Se elimina la constancia de recorridos (el índice lo genera EXP-019). Acta de recorrido con la estructura del usuario más lugar de cierre, firma de todos, consenso y entrega a la Empresa; prioridades Inmediata / Alta / Media / Baja | Aprobada (provisional) |
| 02/12/2026 | CSH-10: documento personal de designación en la hoja membretada **de la Empresa** (BP), en dos variantes (nombramiento de la representación de la Empresa; constancia de integración de la representación obrera); con acuse; no modifica condiciones ni promete inamovilidad; la garantía de no represalia solo en la variante obrera | Aprobada (provisional) |
| 02/12/2026 | Se elimina toda mención al uso del celular o dispositivo personal; CSH_MODO_CAPTURA (Plataforma / Papel). Riesgo explicado una vez (LFT 132, fr. III); no se vuelve a plantear | Aprobada (provisional) |
| 02/12/2026 | La comisión opera en la plataforma: perfiles INTEGRANTE_CSH (permisos por cargo) y ASESOR_CSH (sin firma ni voto); bandeja de tareas; recorrido guiado con modo sin conexión, lista desde CSH_PUNTOS_VERIFICACION y acta automática con firma; investigación guiada en siete pasos; inducción y curso anual en línea; reportes por QR; asistente con IA opcional limitado a catálogo cerrado. La guía nunca fija prioridades, consensos ni causas | Aprobada (provisional) |
| 02/12/2026 | Calendario visual del programa de recorridos (CSH-4 se genera de él): vistas de año a semana, sugerencia de un recorrido por trimestre, no se presenta con un trimestre vacío, turnos a la vista, bitácora, nueva versión de CSH-4 con acuse si un recorrido cambia de trimestre o se cancela. Conexión por fases con calendarios externos (invitación y suscripción; después Google o Microsoft 365), voluntaria, con datos mínimos y retiro del acceso al dejar la comisión. Se propone como componente común de la familia | Aprobada (provisional) |
| 02/12/2026 | Fundamento impreso en los modelos: solo LFT 509 y NOM-019. Se elimina la cita a la LFT 343-D de los documentos del usuario | Aprobada (provisional) |

### 3.3 NOM-030-STPS-2009 (servicios preventivos)

Fuente: «Corte - Módulo NOM-030» (16/11/2026, act. 27/11/2026) y «NOM-030 - Diagnóstico y diseño».

| Fecha | Decisión | Estado |
|---|---|---|
| 10/11/2026 | La NOM-035 se integra al diagnóstico de la NOM-030 | Provisional |
| 16/11/2026 | El sistema genera siempre el formato de programa (7.1), también en centros con menos de 100 (responsable por acción opcional ahí). Cubre 4.4.1 y RFSST 48, fr. II | Provisional |
| 16/11/2026 | P1: el motor de aplicabilidad genera el inciso d) del diagnóstico; en centros con menos de 100, motor y matriz bastan para el diagnóstico mínimo | Provisional |
| 16/11/2026 | P2: los tres modelos de designación incluyen siempre accesos, información de procesos, puestos y actividades, y medios y facilidades (4.2) | Provisional |
| 16/11/2026 | P6: seguimiento de cada acción con estado y evidencia; los reportes (4.6), el registro de resultados (5.8) y el informe anual (5.7) salen de ese registro | Provisional |
| 17/11/2026 | P4: catálogo de plataforma ACCIONES_AUTORIDAD_SALUD, administrado por AEXIS con fuente y vigencia, que precarga promoción de la salud, prevención de adicciones y contingencias sanitarias (5.4, 5.5, 7.1 b y c; RFSST 48, fr. III). Ninguna campaña ni cifra en los textos | Provisional |
| 17/11/2026 | P5: diagnóstico y programa se comunican a las personas trabajadoras con acuse en la plataforma y a la comisión (4.5; RFSST 48, fr. VI y 45). La evidencia documental sustituye la dependencia de la entrevista del 90% | Provisional |
| 17/11/2026 | LFT 504, fr. II y III (enfermería con más de 100; hospital con más de 300; alternativa de la fr. IV): el umbral se cuenta **por empresa**, no por centro (TRAMO504) | Provisional |
| 26/11/2026 | Cotejo del RFSST: medicina del trabajo externa solo a través de instituciones públicas de seguridad social (art. 3, fr. XXIX; 49, fr. I); art. 49, fr. IV y V aplican siempre; fr. II, III y VI solo con servicio interno; art. 7, fr. XX dice «supervisar» a los contratistas | Verificado |
| 27/11/2026 | El proveedor privado de medicina del trabajo es modalidad **interna** (subtipo «proveedor privado contratado»); se le aplican RFSST 49, fr. II, III y VI; su contrato debe prever que presta el servicio en el centro | Provisional |
| 27/11/2026 | P8: en centros con menos de 100, el diagnóstico incluye también condiciones físicas, agentes y peligros circundantes (NOM030_DIAG_COMPLETO, Sí por omisión) | Provisional |
| 27/11/2026 | Sin acta de recepción aparte: el diagnóstico y el programa se envían a cada integrante de la comisión y el acuse se imprime en un bloque final del propio documento, sin alterar lo firmado; las observaciones de la comisión entran como propuesta de ajuste (5.9). CO-2: resumen con acuse individual; el porcentaje de acuses es indicador de preparación para la entrevista del 9.2; se envía también en cada alta del centro junto con RI | Provisional |
| 27/11/2026 | Programa: cobertura obligatoria (al menos una acción por aspecto del diagnóstico, por requisito no cumplido y por «Por determinar»; sin cobertura no se emite); responsable de ejecución por acción (nunca el externo, salvo que el contrato incluya la ejecución); lo firman el responsable (elabora) y la Empresa (aprueba) | Propuesta |
| 27/11/2026 | RI nombra puestos, no personas; en modalidad externa o mixta, quien detiene y quien autoriza la reanudación son puestos del centro; incluye la garantía de no sanción por reportar de buena fe (buena práctica), sin crear un derecho general a negarse a trabajar | Propuesta |
| 27/11/2026 | IA se genera del registro de seguimiento; la valoración de eficacia (5.9) es obligatoria para firmar; los ajustes aceptados pasan como tareas al siguiente diagnóstico o programa | Propuesta |
| 02/12/2026 | Las filas ACC_* del programa llevan campo de origen («Comisión» para las medidas aceptadas de la NOM-019, P6). Los integrantes de la comisión (CSH_*) son derivadas de CSH_INTEGRANTES | Provisional (decisión del módulo NOM-019) |

### 3.4 NOM-002-STPS-2010 (incendios)

| Fecha | Decisión | Estado |
|---|---|---|
| 15/11/2026 | Se diseña sin esperar la modificación; numerales y obligaciones en la matriz | Aprobada |
| 27/11/2026 | Debe aportar el plan de atención a emergencias y el directorio de emergencia del centro que cita RI, y las acciones de emergencia que precarga el programa de la NOM-030 (7.1 c) | Dependencia registrada |

### 3.5 Autodiagnóstico NOMs

Fuente: «Corte - Autodiagnóstico NOMs» (27/11/2026, act. 1) y la hoja «Autodiagnóstico NOMs – Banco de preguntas».

| Fecha | Decisión | Estado |
|---|---|---|
| 27/11/2026 | Pregunta que responde: «si hoy llega un inspector a este centro, ¿qué no podrías acreditar?». No compite con el ASINOM: pregunta por evidencia | Provisional |
| 27/11/2026 | Un solo banco con dos usos: público (10 a 12 minutos, sin cuenta) e interno (primera versión de PERFIL_SST_CENTRO; AEXIS lo confirma en la visita) | Provisional |
| 27/11/2026 | Tres bloques: perfil del centro (sin números de NOM), prueba del inspector (formulada como evidencia) y señales de riesgo grave. Sí / No / No sé; «No sé» cuenta como riesgo | Provisional |
| 27/11/2026 | Resultado: semáforo por NOM (Acreditable / Declarado sin evidencia / No sabe o no tiene), 3 a 5 hallazgos, NOMs aplicables con su detonante y apartado de lo que no se ve sin visita | Provisional |
| 27/11/2026 | Semáforo general gratis y sin datos; informe con hallazgos por correo a cambio de los datos de contacto | Provisional |
| 27/11/2026 | Multas solo en el informe, como «rango de ley por infracción», desde la tabla de cifras con vigencia, sin multiplicar por persona | Provisional |
| 27/11/2026 | Un centro por diagnóstico; con varios centros, el informe advierte que cada uno se evalúa aparte | Provisional |
| 27/11/2026 | La versión pública y el informe llevan la marca AEXIS (no son documentos del cliente) | Provisional |
| 27/11/2026 | R01 (opciones de la prueba), R03 (pesos 1 a 3; rojo si falla una pregunta de peso 3), R04, R05, R09, R10 (NOMs sin prueba como «te aplica, requiere revisión»), R11 (tope de duración), R13 y R15 | Propuestas en la hoja; R03, R04, R05, R09, R10, R11 y R15 por aprobar |

---

## 4. Reglas del sistema

- (10/11/2026, provisional) NOM035_TRAMO se calcula por centro con la plantilla a la fecha de corte: ≤15 / 16-50 / >50.
- (10/11/2026, provisional) Muestra (solo >50): n = 0.9604·N / (0.0025·(N−1) + 0.9604), redondeo hacia arriba; selección aleatoria proporcional por sexo.
- (10/11/2026, provisional) NOM035_PERIODO_MESES ≤ 24; NOM035_GRUPO_MIN ≥ 5. Sin aceptación del aviso no se habilita el cuestionario.
- (26/11/2026, aprobada) Sin constancia de plantilla no se abren los accesos (modalidad 2).
- (30/11/2026) NOM035_TRAMO se calcula con CENTRO_PLANTILLA_NUM a la fecha de corte (Axia RH: relación vigente, incluidas las suspendidas, por lugar de prestación titular según PERSONA_CENTRO_HISTORIAL).
- (30/11/2026, aprobada) Umbral de cobertura de la evaluación: NOM035_UMBRAL_COBERTURA (plataforma, vigente 80).
- (30/11/2026, aprobada) NOM035_ESTADO_PERIODICIDAD: al corriente / por vencer / vence este mes / vence hoy / vencida / sin evaluación / requiere evaluación por cambio de tramo / no aplica.
- (16/11/2026, propuesta) TRAMO030 por centro (<100 / ≥100) y TRAMO504 por empresa (≤100 / 101-300 / >300), calculados desde el alta.
- (16/11/2026, usuario) Diagnóstico sin visita de confirmación registrada: estado «Preliminar»; con visita: «Confirmado». Cada diferencia con lo declarado genera un aspecto identificado.
- (16/11/2026, propuesta) Fila de la matriz: «Cumple» solo con evidencia vigente; sin evidencia, «Declarada sin evidencia».
- (02/12/2026, usuario) Cada fila de la instancia por centro que no cumple, y cada ajuste por cambio de tramo, puede llevar un mes de regularización elegido por el cliente en el plan anual de cumplimiento; advertencia sin bloqueo si rebasa un plazo normativo.
- (27/11/2026, propuesta) El programa de la NOM-030 no se emite sin cobertura completa; el informe anual no se firma sin valoración de eficacia.
- (27/11/2026, propuesta) Autodiagnóstico: cada respuesta se guarda con la versión del banco (R15).

---

## 5. Variables de la línea

Detalle de tipo, validación y uso: en el corte de cada módulo. Nombres compartidos: diccionario único.

**Configuración NOMs (empresa):** RESPONSABLES_NOMS (con cédula opcional, que la NOM-035 usa como NOM035_RESPONSABLE_CEDULA); NOM035_RESPONSABLE (referencia a RESPONSABLES_NOMS), NOM035_CANALIZACION_DESTINO, NOM035_CONTACTO_CANALIZACION, NOM035_DIAS_CANALIZACION, NOM035_GRUPO_MIN, NOM035_PERIODO_MESES, NOM035_CONTACTO_CONSULTA, NOM035_PERFILES, NOM035_FIRMANTE_PROGRAMA, NOM035_ALERTA_MESES (3 y 1 por omisión); NOM030_ALERTA_DIAS (30), NOM030_DIAS_AJUSTE_TRAMO, NOM030_DIAS_COMUNICACION; de la NOM-019: CSH_ALERTA_DIAS, CSH_DIAS_AJUSTE_TRAMO, CSH_DIAS_SUSTITUCION, CSH_DIAS_RESPUESTA_MEDIDAS, CSH_HORAS_CANALIZACION, CSH_DIAS_PUBLICACION_CONVOCATORIA, CSH_DIAS_INVESTIGACION (plazos internos, sin valor legal); provisionalmente EMPRESA_MEMBRETE (encargo a Axia RH); Un plazo de ajuste de tramo por NOM (02/12/2026); NOMS_DIAS_AJUSTE_TRAMO se descarta. Carga de plantilla: CARGA_MAPEO_NOMINA y CARGA_CLAVE_UBICACION (30/11/2026, C8). Eliminadas: NOM035_CONSERVACION_ANOS (16/11/2026); NOM035_PLANTILLA_TOTAL (30/11/2026, sustituida por CENTRO_PLANTILLA_NUM).

**Configuración NOMs (centro):** PERFIL_SST_CENTRO; NOM030_MODALIDAD (Patrón, solo <100 / Interno / Externo / Mixto; Mixto por omisión con AEXIS); NOM030_RESPONSABLE; NOM030_DIAGNOSTICO_ALCANCE; NOM030_DIAG_COMPLETO; NOM030_CONTRATO_FECHA; NOM030_APOYO_EXTERNO; NOM030_RI_PUESTOS_AUTORIZADOS; NOM030_RI_PUESTOS_AVISO; CO2_CONSULTA; CENTRO_PASST_SAST; CENTRO_RECIBE_CONTRATISTAS; CENTRO_MEDICINA_MODALIDAD; de la NOM-019: CSH_REPRESENTANTES_POR_PARTE, CSH_COMISIONES, CSH_INTEGRANTES (sustituye la captura provisional de CSH_*), CSH_ASESOR_EXTERNO, CSH_CAP_RESPONSABLE, CSH_CAP_DURACION, CSH_INTEGRANTE_CONTACTO y CSH_MODO_CAPTURA (por integrante), CSH_CAL_MODO; provisionalmente, hasta que Axia RH las cree, CENTRO_FECHA_INICIO_OPERACIONES y CENTRO_NUM_TURNOS.

**Sistema:** de la NOM-035 (además de las de calificación y alertas, las del flujo, reportes, informe, periodicidad y registros del 5.8 listadas en su corte, act. 13, entre ellas NOM035_ESTADO_PERIODICIDAD, NOM035_REGISTROS_58, NOM035_BITACORA_ACCESOS y NOM035_EXPEDIENTE_INSPECCION); NOM035_TRAMO, NOM035_GUIA1_RESULTADO, NOM035_CDOM, NOM035_CCAT, NOM035_CFINAL, NOM035_NIVEL_MAX_CENTRO, NOM035_DOMINIOS_ALERTA, NOM035_HONORARIOS_ALERTA, NOM035_AVISO_FECHA_HORA, NOM035_INVITACION_FECHAS, ACTUALIZACION_AVISO_FECHA_HORA; TRAMO030; TRAMO019; TRAMO504; AUTODIAG_SEMAFORO.

**Evento:** de la NOM-035 (fecha de corte, ventana, modalidad, origen de datos, fuente y control de la carga, constancia de plantilla, acceso, aviso aceptado, canalizado, envíos); de la NOM-030 (NOM030_DESIGNACION, NOM030_VISITA, NOM030_DIAGNOSTICO, NOM030_PROGRAMA, NOM030_SEGUIMIENTO, NOM030_INFORME, NOM030_COMUNICACION, NOM030_RIESGO_GRAVE, NOM030_OPINION_MEDICA_FECHA, NOM030_FECHA_INICIO, acuses CSH_ACUSE_* y CO2_FECHA_ACUSE); del autodiagnóstico (AUTODIAG_RESPUESTAS, AUTODIAG_PROSPECTO); de la NOM-019 (CSH_SOLICITUD, CSH_DESIGNACION, CSH_ACTA, CSH_PROGRAMA, CSH_RECORRIDO, CSH_MEDIDA, CSH_INVESTIGACION, CSH_CAPACITACION, CSH_DIFUSION, CSH_REPORTE, CSH_CANALIZACION, CSH_SUSTITUCION, CSH-10 y calendario; detalle en sus documentos de trabajo).

**Plataforma:** AEXIS_CORREO_ALERTAS, AEXIS_MEMBRETE, NOM035_AVISO_VERSION, catálogo de ítems y cortes de la NOM-035, NOM035_CATALOGO_ACCIONES (43 acciones), NOM035_NUMERALES_PERMITIDOS, NOM035_UMBRAL_COBERTURA (80), MATRIZ_OBLIGACIONES, CUESTIONARIO_APLICABILIDAD, ACCIONES_AUTORIDAD_SALUD, CATALOGO_PELIGROS_EXTERNOS, BANCO_AUTODIAGNOSTICO, AUTODIAG_BANCO_VERSION, UMBRALES_NOM, CSH_PUNTOS_VERIFICACION, CSH_INV_CLASIF_CATEGORIA (clasificación de agentes y condiciones basada en la Guía de referencia I).

**De Axia RH (existentes, nombre canónico):** PATRON_RAZON_SOCIAL, PATRON_DOMICILIO, AVISO_CORREO_DATOS, AVISO_URL, CENTRO_NOMBRE (sustituye a CENTRO_TRABAJO_NOMBRE), CENTRO_DOMICILIO, CENTRO_REGISTRO_PATRONAL, TRAB_NOMBRE, TRAB_SEXO y TRAB_EDAD (de la CURP), SINDICATO, PUESTO_TIPO_NOM035, TRAB_ESTADO_CIVIL, TRAB_ESCOLARIDAD, TRAB_EXPERIENCIA_LABORAL, PUESTO_CRITICO_SEGURIDAD, PUESTO_RIESGO_EMBARAZO_LACTANCIA, PUESTO_VEDADO_MENORES, TELETRABAJO, TELE_DIAS, PORC_TIEMPO_DOMICILIO, PLANTILLA_NUM, CENTRO_PLANTILLA_NUM, PERSONA_CENTRO_HISTORIAL, CT_DOMICILIO (centro de adscripción), CLIENTE_AVISO_PROPIO, PATRON_NOMBRE_COMERCIAL, PATRON_ACTIVIDAD, PUESTO, AREA, CLASIFICACION, JORNADA_TIPO, TRAB_CURP, TRAB_NSS, TRAB_EMAIL, TRAB_TELEFONO, TRAB_DOMICILIO, FECHA_INICIO, TIPO_RELACION, SINDICALIZADO, COMPETENCIA. AUTORIDAD_INSPECCION ya no existe (eliminada el 01/12/2026); para la NOM-019: DESIGNACION_OBRERA (sí), SINDICATO_NOMBRE, SINDICATO_REPRESENTANTE, PATRON_RFC, CENTRO_ESTADO, LUGARES_PUBLICACION, JORNADA_ID e INC-1; **no usa** NUM_REPRESENTANTES_POR_PARTE ni REPRESENTANTES_SUPLENTES.

**Derivadas para otras líneas:** NOM035_PROGRAMA_VIGENTE y NOM035_PROGRAMA_FECHA (al programa de la NOM-030). **De Axia Compliance (por pedir):** COMPLIANCE_POLITICA_ADICCIONES y COMPLIANCE_MEDIO_QUEJAS (nombre provisional).

---

## 6. Fuentes verificadas

| Instrumento | Estado | Dato | Verificado |
|---|---|---|---|
| NOM-035-STPS-2018 | Vigente | DOF 23/10/2018 (edición impresa); catálogo de ítems cotejado | 10, 15 y 16/11/2026 |
| NOM-030-STPS-2009 | Vigente | DOF 22/12/2009; cotejo literal; no está en el PNIC 2026 ni en su Suplemento | 26/11/2026 |
| RFSST | Vigente, sin reformas (confirmado por el usuario) | DOF 13/11/2014; artículos citados cotejados | 26/11/2026 |
| LFT | Vigente | Última reforma DOF 14/05/2026; arts. 11, 132, 134, 183, 474, 509, 510 y 994 cotejados por la NOM-019 | 26 y 27/11/2026; 02/12/2026 |
| NOM-004-SSA3-2012 | Vigente | DOF 15/10/2012; 5.4: conservación mínima de 5 años desde el último acto médico, a cargo del prestador. Rige sobre el art. 61 del RIT (decisión del 30/11/2026) | 26/11/2026 |
| NOM-001, NOM-002, NOM-004 (5.2 y 5.3), NOM-006-STPS-2023, NOM-009, NOM-017-STPS-2024, NOM-018, NOM-019, NOM-020 (y acuerdo de simplificación del trámite STPS-08-003), NOM-025, NOM-026, NOM-029, NOM-036-1, NOM-037 | Vigentes | Cotejo de las NOMs con prueba en el autodiagnóstico | 27/11/2026 |
| NOM-019-STPS-2011 | Vigente | DOF 13/04/2011; vigor 13/07/2011 (tres meses; no 60 días); nombramientos de dos años (no uno); revisión sistemática con informe del 13/05/2026, resultado «Confirmación» (PLATIICA); no está en el PNIC 2026 ni en su Suplemento; cotejo literal | 02/12/2026 |
| NOM-002-STPS-2010 | Vigente; en modificación | Suplemento del PNIC 2026 (DOF 26/08/2026), ago-dic 2026 | 15/11/2026 |
| NOM-017-STPS-2024 | Vigente | DOF 28/03/2025; vigor 28/09/2025 | 15/11/2026 |
| LFPDPPP | Vigente | Última reforma DOF 14/11/2025 | 10/11/2026 |

---

## 7. Pendientes

- [x] (15/11/2026) Nivel de la configuración propia; catálogo, alcance y orden.
- [x] (16/11/2026) Unificar los responsables de la NOM-030 y la NOM-035: no se unifican.
- [x] (30/11/2026) C5: el usuario aprueba remitir el art. 61 del RIT a la norma sanitaria; encargo enviado a Axia RH.
- [x] (30/11/2026) C8 aprobada: solo la capa de datos compartida, sin funciones de Axia RH; encargo enviado.
- [ ] Revisión del usuario de los modelos de la NOM-030 (D-1, D-2, D-3, DX, PR, RI, IA, CO-2); después, su especificación para programación.
- [ ] Aprobar R03, R04, R05, R09, R10, R11 y R15 del autodiagnóstico; pantallas, informe y aviso de privacidad del prospecto.
- [ ] NOM-035: revisión final del modelo completo y después especificación funcional; revisión del catálogo de acciones por el usuario; valorar CENTRO_ACTIVIDAD para el informe (7.7 a); verificaciones de la LFPDPPP (comunicación a la institución de canalización y a la autoridad; art. 9 frente al art. 8; artículos del derecho de acceso y del deber de seguridad); LFT 330-E, fr. VI (acción D14) y recorridos de la NOM-019 (acción D02).
- [x] (02/12/2026) Alcance de la hoja membretada (C15) y reglas comunes (C16): aprobados.
- [ ] Cotejos del autodiagnóstico: NOM-035 (5.2, 5.3, 5.5 y 7.9), LFT 330-A, 992 y 994, fr. V, y el artículo del DC-3; NOM-004, num. 2; fecha del acuerdo del trámite STPS-08-003; Reglamento General de Inspección; Lineamientos Operativos y Programa de Inspección 2026 en fuente oficial; campo de aplicación de las NOMs sin prueba.
- [ ] NOM-019: aplicar C16 (periodos por mes calendario) y el plan anual de cumplimiento; especificación para programación cuando el usuario dé el modelo por terminado; no verificado: vigencia de las herramientas informáticas de la STPS del 9.7 y 9.8.
- [ ] Tabla de conservación de documentos (transversal).
