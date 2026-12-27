# Corte - Módulo NOM-035 (27/12/2026, act. 30)

**Act. 30 (27/12/2026, Cerebro):** Especificación v1.5, con aprobación final del usuario el 27/12/2026 (PR 221). Atiende cuatro encargos de Axia Compliance del 26 y 27/12/2026 y los avisos del canal y del protocolo.
- **Decisiones nuevas:** (1) NOM035-PO con texto corregido: cada centro, lo que le toca por su número de personas (3.1, 3.2 y 8.2); exámenes con los límites del 5.6 (3.4 y 9.4.8); un solo protocolo (5.2); quejas sin frases que desalienten denunciar (2 y 6.3); acontecimientos traumáticos severos conforme al 4.1 y al 5.5 (7); acuse por persona solo con Axia RH (10.1). Detalle en el apartado I del modelo. (2) COMP-PO-035 se genera en lugar de NOM035-PO solo con Axia Compliance activa y CANAL_DENUNCIAS_PLATAFORMA = Sí. (3) NOM035_VALORACION agrega «No autorizó», con la constancia NOM035-NA, sin motivo, que solo ven el contacto de canalización y AEXIS; en inspección se informa el número. (4) Los datos que necesita COMP-PO-035 funcionan sin Axia NOMs y se toman al contratarla. (5) COMP-PA acredita también 8.2 h) 1 y 3 (D19 y D20).
- **Decisiones que cambian el registro:** la condición para sustituir NOM035-PO (antes, «CANAL_DENUNCIAS no vacío») y el texto de NOM035-PO del 08/12/2026.
- **Variables:** ninguna nueva. Cambian los valores de NOM035_VALORACION y el detalle de NOM035_POLITICA_DIFUSION. Lee COMPLIANCE_PO_ACUSE, COMPLIANCE_PO_ACUSE_VIGENTE, COMPLIANCE_PO_EVALUACION y COMPLIANCE_PROTOCOLO_ACUERDO_FECHA.
- **Dependencias:** Axia Plataforma, registrar el valor nuevo y la clave NOM035-NA (encargo del 27/12/2026; no bloquea).
- **Fuentes:** NOM-035-STPS-2018 (DOF 23/10/2018), 2, 4.1, 5.1 a 5.8, 6.1 a 6.7, 8.2 h) y evaluación de la conformidad del 5.6; Reglamento Federal de Seguridad y Salud en el Trabajo (DOF 13/11/2014), art. 43. Leídos el 27/12/2026. El numeral 2 de la norma no incluye el 5.6 ni el 5.8 para los centros de hasta 15 personas; ahí N035-06 y el registro c) se fundan en el art. 43, fracs. IV y VI, del Reglamento.
- **Interpretación propia:** que la constancia de que la persona no autorizó el examen baste para el 5.6; la norma no lo dice.
- **Pendientes y contradicciones:** ninguno propio. Lo demás, igual que en la act. 29.

**Act. 29 (25/12/2026, Cerebro):** Aviso de Axia Compliance del 23/12/2026. La sección 14 dice qué fecha se muestra de cada fila CMP-TF, CMP-PF y CMP-PA, y que CMP-PF-07 «Sin datos» no se muestra como «Cumple» ni sirve de soporte de una acción (caso 67). Nuestros encargos del 23/12/2026 a Axia Compliance y a Axia Plataforma quedaron atendidos. Decisión del usuario (23/12/2026): no hace falta un procedimiento de evaluación con diagrama. Sin variables nuevas ni contradicciones; la especificación sigue en v1.4. Lo demás, igual.

**Nota (23/12/2026, Cerebro):** Decisión del usuario: el cuerpo de los documentos se imprime justificado; los títulos y subtítulos conservan su formato. Quedó en el apartado 0 de la especificación, sin versión nueva y sin cambiar ningún texto. Dependencia: Axia Plataforma, que lo aplica en el generador de documentos.

**Act. 28 (23/12/2026, Cerebro):** Anexos de diagrama y documentos de referencia, aprobados por el usuario (23/12/2026). Los llevan la política NOM035-PO (Anexo 1, referencias) y el programa NOM035-PR (referencias; los renglones de D01, D11, D14 y D29 dependen de que el programa lleve esas acciones). Sin diagrama: ninguno describe un procedimiento. Dependencia: Axia Compliance usa la misma lista en COMP-PO-035. Fuentes: títulos y fechas de publicación cotejados en el DOF el 23/12/2026. Regla común: `axia-compliance/modelos/Carátula de las políticas.md`, sección 4 (decisión DR-1 del usuario, 23/12/2026). Sin variables nuevas ni contradicciones; la especificación solo lleva una nota. Lo demás, igual.

**Act. 27 (23/12/2026, Cerebro):** Especificación v1.4, **aprobada por el usuario el 23/12/2026 (aprobación final)**. Atiende los encargos de Axia RH del 22/12/2026 y de Axia Compliance del 22 y 23/12/2026.
- **Decisiones nuevas:** (1) SINDICALIZADO se elimina; «Tipo de personal» de la Guía V solo propone Confianza y en los demás casos contesta la persona, siempre con las tres opciones de la NOM. (2) Las políticas de trabajo flexible (COMP-TF), fatiga (COMP-PF) y puertas abiertas (COMP-PA) se muestran como evidencia en N035-04 y como soporte de las acciones D04, D09, D11, D12, D13, D17 y D22; ninguna cambia un estado por sí sola. (3) D13 pide definir de común acuerdo con el personal las emergencias familiares y los mecanismos de protección, para todos los clientes. (4) NOM035-PO se imprime con la carátula común de las políticas; su texto no cambia.
- **Decisiones que cambian el registro:** ninguna anterior.
- **Variables:** sin nuevas; lee CMP-TF-01, 03, 04 y 06, CMP-PF-01 y 07, y CMP-PA-01, 02 y 05. Se elimina la lectura de SINDICALIZADO.
- **Dependencias:** Axia Compliance expone esos estados (no bloquea).
- **Fuente:** NOM-035-STPS-2018, 8.1, 8.2 y tabla del 10.2, cotejados en el DOF del 23/10/2018 el 23/12/2026.
- **Pendientes y contradicciones:** ninguno propio. Lo demás, igual que en la act. 26.

**Act. 26 (21/12/2026, Cerebro):** El usuario dio la **aprobación final** a la especificación v1.3, a los modelos y a las decisiones de este módulo. Las marcas «provisional» junto a una aprobación o decisión de este corte son históricas. No cambia ningún contenido.

Este corte sustituye al del 18/12/2026 (act. 23). Act. 23: atención de los encargos pendientes al 18/12/2026 (revisión «Encargos de Axia NOMs al 18/12/2026», sección D) y especificación v1.3. Act. 24: el usuario resuelve P-1 con la opción recomendada; la v1.3 queda sin pendientes propios.

**Act. 25 (21/12/2026, Cerebro):** NOM035_TRAMO lee PLANTILLA_CENTRO_ADSCRIPCION (diccionario v1.27, 6), que Axia Plataforma ajustó a la regla de esta línea (C38 resuelta); ya no se calcula en el módulo. Quién se evalúa sigue la regla de la sección 0 de la especificación. La especificación sigue en v1.3, con Nota de Cerebro. Lo demás, igual que en la act. 24.

1. DOCUMENTO
Módulo de la NOM-035-STPS-2018 en Axia NOMs: aplicación en línea de las Guías I, II o III y V, calificación, análisis individual y por centro de trabajo, programa de intervención, informe y difusión, con acompañamiento de AEXIS. Funciona con clientes de Axia RH (modalidad 1) y con clientes que solo contratan NOMs (modalidad 2, plantilla entregada por el cliente).
Especificación para programación **v1.3** (18/12/2026): documento del proyecto «NOM-035 - Especificación para programación», con su tabla de cambios. Sustituye a la v1.2 (06/12/2026, act. 08/12/2026), que está en el repositorio. Manda sobre los documentos de diseño en el detalle.
Documentos de diseño: sin cambios respecto del corte act. 22 (política NOM035-PO, aviso de privacidad, catálogos de ítems y de acciones, carga de plantilla, Guía V, flujo y textos, ficha y reporte, informe y programa, matriz de permisos, alerta 7.9 y registros 5.8). En el repositorio están en `axia-noms/especificaciones/anexos/nom-035/`.
La v1.3 manda sobre el «Flujo de la evaluación y textos del sistema» en dos puntos: el aviso de T9 a AEXIS va por perfil (AEXIS_CORREO_ALERTAS no existe) y NOM035_REMITENTE lee NOTIF_REMITENTE_NOMBRE.

2. ESTADO
Modelo definitivo (02/12/2026). Especificación v1.3 emitida el 18/12/2026 con los seis encargos que le tocaban. Especificación v1.3 y este corte **aprobados por el usuario el 18/12/2026; aprobación final el 21/12/2026**. **Sin pendientes propios** (P-1 resuelta por el usuario el 18/12/2026).
Fuentes del 18/12/2026 (lectura del repositorio en d4065c4, sin escribir): mapa de Axia NOMs, sección 6; `revision-corrida-4.md` (A3.6 a A3.8 y sección 3); `revision-corrida-5.md`, sección 2; encargos de Axia Plataforma (14/12/2026) y de Axia Compliance (13 y 15/12/2026) para Axia NOMs; especificación del canal y protocolo de Axia Compliance (1.1, 2.2, 6, 9.2) y su variante para clientes que solo tienen Axia NOMs; notificaciones de Axia Plataforma v1.3, 5.1; diccionario único v1.24; especificación y modelos de avisos de la NOM-037 (AV-1). No se volvió a cotejar el DOF: la v1.3 no cita numerales nuevos.

3. DECISIONES NUEVAS
- (18/12/2026, aplicación de la decisión del usuario del 09/12/2026, N3.1) **Instalaciones de clientes REPSE:** la NOM-035 no tiene unidad de cumplimiento en la instalación (sin tramo, evento, filas, política, difusión ni tarjeta). El universo del centro propio incluye a las personas con lugar de prestación en una instalación de cliente y CT_DOMICILIO en ese centro. NOM035_TRAMO deja de leer CENTRO_PLANTILLA_NUM tal cual: suma a ese personal. En modalidad 2, AEXIS registra adscripción y lugar de prestación en la capa de datos de Axia RH, sin dato nuevo.
- (18/12/2026) **Advertencia de difusión** (recomendación, no requisito): si un centro tiene personal en instalaciones de clientes y solo difundió la política por cartel o folleto, el sistema lo advierte sin bloquear.
- (18/12/2026, aplicación del encargo de la NOM-037 del 08/12/2026) **AV-1 de acontecimiento traumático severo:** tarea «Atiende el aviso de [persona]» al responsable de la NOM-035, sin fecha límite y sin el tipo en el título; abre la Guía I individual con motivo «Aviso de teletrabajo (AV-1)»; la descripción no se copia a la NOM-035; si ya contestó la Guía I por ese hecho, se cierra con «Ya atendido». NOM035_GUIA1_MOTIVO pasa a lista cerrada de cuatro valores.
- (18/12/2026, aplicación de A3.7) **NOM035_PROGRAMA_ALCANCE:** «Todo el centro» por omisión o áreas con al menos NOM035_GRUPO_MIN respuestas; las demás se muestran deshabilitadas sin decir cuántas respuestas tienen.
- (18/12/2026, aplicación de la corrida 5 y del encargo de Axia Plataforma del 14/12/2026) **Correo de NOM035_ENVIOS** con el texto aprobado, NOTIF_REMITENTE_NOMBRE y NOTIF_CORREO_REPORTES; sin adjunto.
- (18/12/2026, depuración) **AEXIS_CORREO_ALERTAS se elimina:** los avisos a AEXIS van por perfil. **NOM035_REMITENTE** lee NOTIF_REMITENTE_NOMBRE en lugar de repetir su regla.
- (18/12/2026, aplicación de la corrida 5 y de los avisos de Axia Compliance del 13/12/2026) **N035-14:** con canal de la plataforma (Axia Compliance o su variante para clientes que solo tienen Axia NOMs), CANAL_DENUNCIAS no vacío y CMP-CP-03 en «Cumple»; sin canal de la plataforma, evidencia de un mecanismo propio.
- (18/12/2026, encargo de Axia Compliance del 15/12/2026) **Evidencia común:** N035-08 lee CMP-CP-02 (5.7 b) y CMP-CP-03 (5.7 d); N035-14 lee CMP-CP-03; CMP-CP-01 se muestra como evidencia del 8.2 g) 2 en N035-04. Estados por empresa aplicados a cada centro; ámbar deja la fila «En curso». **N035-01 no lee CMP-CP-01:** el 5.1 exige la política por escrito y el protocolo es otro documento; con el protocolo como evidencia, la autoridad podría tener por incumplido el 5.1.
- (18/12/2026, usuario, P-1) **Ruta de entorno del canal en el programa: acción del programa, validada.** v1.3, 3.7: acción del catálogo, sin datos del folio, alcance de todo el centro o áreas con el mínimo, estado «Por validar» hasta que AEXIS la valida; con programa adoptado es una acción más (sin nueva firma mientras no cambie el contenido mínimo); sin programa, medida del capítulo 8 para N035-04. Variable nueva NOM035_ACCION_ORIGEN.
- Vigentes sin cambio: las del corte act. 22 (CAP_RELACIONADA, NOM035-PO y sus reglas, quién investiga, enlace en «Antes de comenzar», compromiso de confidencialidad del contacto externo, actividad del centro, LFPDPPP, aviso de la DNC).

4. DECISIONES QUE CAMBIAN EL REGISTRO
- Para Cerebro: sustituir en el repositorio la especificación por la **v1.3** (18/12/2026); las notas de Cerebro del 08, 09 y 13/12/2026 ya están integradas en el texto.
- **Mapa, sección 6:** quedan atendidos los cuatro encargos de la NOM-035 (08/12 AV-1; 09/12 A3.6 y A3.7; 09/12 instalaciones de clientes; 13/12 correo y N035-14).
- **Encargos de otras líneas para Axia NOMs que se pueden marcar atendidos:** Axia Plataforma, 14/12/2026 (correo de NOM035_ENVIOS); Axia Compliance, 15/12/2026 (evidencia de N035-01, 08 y 14), atendido con una diferencia: N035-01 no lee CMP-CP-01 (ver 8); el pendiente 13.3 de Axia Compliance (ruta de entorno) queda respondido: sí, como acción del catálogo en el programa del centro, sin datos del folio y validada por AEXIS; sin programa, medida del capítulo 8 (decisión del usuario del 18/12/2026). Los avisos informativos de Axia Compliance del 13/12/2026 (COMP-PO-035, CANAL_DENUNCIAS, subcomité, variante) quedan acusados; NOM035-PO no cambia 6.1, 6.2 ni 9.2.
- **Diccionario:** AEXIS_CORREO_ALERTAS fuera de la lista de plataforma de Axia NOMs (registro, variables de plataforma).
- **Propuesta para Axia Plataforma (por conducto de Cerebro):** un conteo común por centro con la excepción de las instalaciones de clientes, que también necesitan la NOM-019 y la NOM-030; mientras no exista, cada módulo lo calcula. Registrar en NOTIF_TIPO el aviso de valoración clínica a AEXIS por perfil.
- **Para Axia Compliance (por conducto de Cerebro):** exponer por empresa el estado y la fecha de CMP-CP-01 a CMP-CP-03; entregar la propuesta de acciones de entorno sin datos del folio, para que la Empresa la cargue.
- **Para la NOM-037 (aviso):** la NOM-035 ya recibe el AV-1 con las reglas de su modelo, 2.2, regla 2; nada que cambiar allá.

5. VARIABLES
Listado completo en la especificación v1.3, sección 15. Cambios:
- NOM035_PROGRAMA_ALCANCE: evento; «Todo el centro» o lista de áreas con al menos NOM035_GRUPO_MIN respuestas, más descripción opcional; valida 6.4, punto 4; define las personas de CAP-035-01.
- NOM035_GUIA1_MOTIVO: lista cerrada «Escrito de la persona (6.5)» / «Hecho en el centro» / «Canalización de la comisión» / «Aviso de teletrabajo (AV-1)».
- NOM035_ACCION_ORIGEN (nueva): evento, por acción; «Programa» / «Canal de denuncias»; solo AEXIS, RH y Dirección; no se imprime.
- NOM035_REMITENTE: derivada, igual a NOTIF_REMITENTE_NOMBRE.
- Eliminada: AEXIS_CORREO_ALERTAS.
- De otras líneas, nuevas en el módulo: NOTIF_REMITENTE_NOMBRE, NOTIF_CORREO_REPORTES, NOTIF_DOMINIO, NOTIF_TIPO (Plataforma); LUGAR_TIPO, CLIENTE_INSTALACION_* (diccionario); CANAL_DENUNCIAS_PLATAFORMA, DENUNCIAS_ENLACE, LINEA_ESTADO, COMP-PO-035, estados de CMP-CP-01 a 03 (Axia Compliance); NOM037_AVISO, NOM037_AVISO_TIPO, NOM037_AVISO_DESCRIPCION (NOM-037).
- Ninguna variable nueva de empresa, organigrama ni alta.

6. DEPENDENCIAS
Tabla completa en la especificación v1.3, sección 16. Nuevas: NOM-037 (envío del AV-1; sin él, Guía I individual a mano), conteo común de Axia Plataforma (no bloquea) y estados de CMP-CP de Axia Compliance (sin ellos, evidencia cargada). Bloquean solo las ya conocidas: códigos, correo y perfiles de Axia Plataforma, y PERSONA_CENTRO_HISTORIAL en modalidad 1.

7. PENDIENTES
Ninguno propio.
- Externos, que no bloquean: C28 (fecha de la DNC, Cerebro de Axia CYA); un ejemplo de exportación de nómina en Excel para probar el mapeo (opcional).
Hechos:
- [x] P-1: acciones de la ruta de entorno como acción del programa, validada por AEXIS (usuario, 18/12/2026).
- [x] Encargos al 18/12/2026: AV-1, A3.6, A3.7, A3.8, instalaciones de clientes, correo de NOM035_ENVIOS, N035-14, evidencia de Axia Compliance (18/12/2026, v1.3).
- [x] Nombre canónico del medio de quejas: CANAL_DENUNCIAS (Axia Compliance, 13/12/2026).
- [x] Carga inicial de CAP_RELACIONADA (08/12/2026).
- [x] Política NOM035-PO y especificación v1.2 (08/12/2026).

8. CONTRADICCIONES
- **N035-01 frente al encargo de Axia Compliance del 15/12/2026:** pedía tomar la evidencia de N035-01 de CMP-CP-01 a 03. La NOM-035 la deja con la política (NOM035-PO o COMP-PO-035) y lleva CMP-CP-01 a N035-04, con fundamento en el 5.1 frente al 8.2 g). Para que Cerebro lo comunique a Axia Compliance.
- **AEXIS_CORREO_ALERTAS:** figuraba en la lista de variables de plataforma del registro de Axia NOMs y en el «Flujo» (T9); Axia Plataforma dice que no existe. Resuelta en la v1.3 (aviso por perfil); falta quitarla del registro.
- **CENTRO_PLANTILLA_NUM** (diccionario) cuenta al personal en la instalación de cliente; la NOM-035, la NOM-019 y la NOM-030 lo cuentan en su centro de adscripción. Resuelta con el conteo común PLANTILLA_CENTRO_ADSCRIPCION (21/12/2026).
- C1 de Axia Compliance (quién investiga): atendida en NOM035-PO; Compliance emitió COMP-PO-035 con su propio criterio (persona investigadora capacitada; art. 85 del RIT), que rige solo con Axia Compliance activa.
- C2 de Axia Compliance (dos nombres para el canal): resuelta, CANAL_DENUNCIAS.
- Dimensiones por área en la interfaz con Axia CYA: resuelta (interfaz v1.4).
- C24, C22, C4 y C15: resueltas.
