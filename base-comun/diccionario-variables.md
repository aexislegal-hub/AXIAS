# AXIA — Diccionario único de variables (familia Axia)

Versión 1.42 · 27/12/2026 · Responsable: **Cerebro de Axia Plataforma** desde el 05/12/2026 (decisión del usuario; hasta la v1.8, Cerebro de Axia RH). Aprobaciones provisionales hasta la revisión final del usuario.

**Cambios de la v1.42 (27/12/2026, encargo PL-66 de Axia Compliance):** otros cinco datos de exámenes médicos y pruebas de alcohol y drogas, y el nombre del resultado confirmado (13.4).

**Cambios de la v1.41 (27/12/2026, encargo PL-65 de Axia Compliance):** cinco datos de exámenes médicos y pruebas de alcohol y drogas que faltaban por su nombre (13.4).

**Cambios de la v1.40 (27/12/2026, dos encargos de Axia RH y uno de Axia NOMs):** cierre fiscal, desde cuándo cuenta (PAGO_CONSERVACION_ANIOS y TABLA_CONSERVACION, 5); NOM035_POLITICA_PUBLICADA también con COMP-PO-035; EXP_FECHA_AVISO_COMITE, REGISTRO_BIOMETRICO, REPSE_EMPRESA y edad para conducir (TRAB_EDAD); «No autorizó» y constancia NOM035-NA (15). Variable nueva: PORTAL_MENSAJE_RH (11).

**Cambios de la v1.39 (27/12/2026, encargos PL-47, PL-48 y PL-50 a PL-64 de Axia Compliance):** el tipo «Constancia de negativa» en los acuses de sus políticas, con una sola regla (reglas, 4.8 bis); variables de la revisión final de cada política (13.3 a 13.7, 13.11, 13.12, 13.14, 13.15, 13.17 y 13.18); cláusula para contratistas (13.10); COMPLIANCE_QUEJA_REGISTRA_SENALADO y tercera persona firmante del acta (13.20); política de riesgos psicosociales (13.21) y catálogo de políticas por cliente (13.22), nuevas; LINEA_ESTADO de Axia Compliance exige Axia RH Activa (11).

**Cambios de la v1.38 (25/12/2026, encargo PL-49 de Axia Compliance):** tipo de acuse en COMPLIANCE_CE_ACUSE y COMPLIANCE_AN_ACUSE, y COMPLIANCE_RG_SOLICITADO obligatoria en «Recibido» (13.6); tope del 40 % del mes por horas (13.5). Sin variables nuevas.

**Cambios de la v1.37 (25/12/2026, encargo de Axia RH, cambio 47 del paquete, y PL-46 de Axia Compliance):** variables de la declaración de intereses y del registro de regalos (13.6); de Axia NOMs, NOM037_TELETRABAJO_DE_HECHO por horas (15); PI_ACTIVAR activa sola la cláusula de propiedad intelectual (P5) y PUESTO_PI queda para el Anexo A del convenio; PORC_TIEMPO_DOMICILIO se calcula por horas, sin ajuste manual. Sin variables nuevas.

**Cambios de la v1.36 (23/12/2026, encargos PL-42 a PL-44 de Axia Compliance y uno de Axia RH):** formatos de la investigación (13.19); origen de las consultas de horario (13.18), precarga del diagnóstico de fatiga (13.12), valores nuevos de integridad (13.6 y 13.16); expediente disciplinario del RIT v2.8 (6.1).

**Cambios de la v1.35 (23/12/2026, 24 encargos: PL-25 a PL-41 de Axia Compliance, cinco de Axia RH y dos de Axia NOMs):** procedimiento de investigación (13.19) y folios COMP-AE, COMP-II y COMP-RA (13.8); variables de las especificaciones de vestimenta, fatiga, vehículos, viáticos, puertas abiertas y trabajo flexible (13.11, 13.12, 13.14, 13.15, 13.17 y 13.18); ajustes de la Empresa a otras políticas (13.16); canal: solicitudes de derechos, audiencia en el acta y consentimiento de identidad (13.20). De Axia RH: EMPRESA_LOGO confirmada (1.1), valores nuevos de EXP_ORIGEN y columna «momento» de TE_ORDEN (6), tipos de bien (4.3) y las variables de 6.1. COMPLIANCE_VH_GPS ya admite Sí: el candado pasa a cada vehículo. NOM-030 v1.3 (15). ARCO_PLAZOS: los días son hábiles (5).

**Cambios de la v1.34 (22/12/2026, encargo PL-24 de Axia Compliance):** política de trabajo flexible (13.18); COMPLIANCE_HIB_SOLICITUD_TIPO pierde el valor «Horario flexible» para solicitudes nuevas (13.5); folio COMP-TS (13.8). Las COMPLIANCE_HIB_FLEX_* conservan su nombre: no cambia nada en los documentos de Axia RH.

**Cambios de la v1.33 (22/12/2026, encargos PL-22 y PL-23 de Axia Compliance):** cambios del cliente a las políticas (13.16), puertas abiertas (13.17) y denuncia recibida de otra persona (13).

**Cambios de la v1.32 (22/12/2026, segunda entrega del día; encargos PL-17 a PL-21 de Axia Compliance y respuesta de Axia RH sobre la entrevista inicial):** cinco políticas de Axia Compliance: vestimenta, fatiga, carátula, vehículos y viáticos (13.11 a 13.15) y sus tipos de folio (13.8); cambia el momento en que se capturan las _FECHA de vigencia de las políticas (13.13); tabla VIATICOS_LIMITES_FISCALES (5). **Se elimina SINDICALIZADO** y la sustituye SALARIO_SINDICALIZADO_MAX, por ejercicio de PTU (4.2 y 6). EMPRESA_LOGO queda reservada: la decide Axia RH (RH-21).

**Cambios de la v1.31 (22/12/2026, encargos de Axia RH, Axia REPSE y Axia Compliance del 22/12/2026):** autodiagnóstico laboral y de capacitación (Axia RH y Axia CYA), con su producto, sus variables RHCYA_ y las multas de los arts. 994 y 1002 LFT (15); UMBRAL_CMPCA_PERSONAS (5) y JORNADA_MAXIMA_ANIO (15); REGISTRO_ELECTRONICO_RECOMENDADO_FECHA y uso de CENTRO_PLANTILLA_NUM en el registro electrónico (6); CLIENTE_REGISTRO_PATRONAL y PATRON_ACTA_DATOS por campos (6.1); REPSE_CONTRATO_NUM_SISUB (14). No se registran RHCYA_REGISTRO_ELECTRONICO_FECHA, REGISTRO_ELECTRONICO_RECOMENDADO ni RHCYA_REGISTRO_ELECTRONICO_RECOMENDADO (retiradas por Axia RH).

**Cambios de la v1.30 (21/12/2026):** encargo de Axia RH, cuadro general de antigüedades: prefijo CGA_, ANTIGUEDAD_FECHA_RECONOCIDA y ANTIGUEDAD_REVISADA (6.1), y opción nueva en COMISIONES_ELECCION y COMISION_ELECCION (6). Entrevista inicial, corte del 06/12/2026 (11): DOC_EMPRESA_VIGENCIA, DOC_EMPRESA_REVISION, CONSULTORIA_VALIDACION_DIAS y ENTREVISTA_CONFIRMACION; cambian DOC_EMPRESA_ESTADO, DOC_EMPRESA_TIPO, ENTREVISTA_AVANCE y DATO_ORIGEN.

**Cambios de la v1.29 (21/12/2026):** familia REF_ART_n de Axia RH (6.1), que incluye REF_ART_51.

**Cambios de la v1.28 (21/12/2026, encargos de Axia RH, Axia REPSE, Axia NOMs y Axia Compliance del 19 al 21/12/2026):** variables de Axia RH del módulo 5 (sustitución patronal), del registro de jornada, del expediente disciplinario y su revisión, de la prueba diaria de alcohol, de prestaciones fijas, de la carta responsiva y el Anexo A, del aviso para clientes REPSE y de los clientes REPSE (6.1); definición final de RIT_VENTANA_REGISTRO, REGISTRO_JORNADA_EXENTO, PUESTO_EXPUESTO_INTEGRIDAD y PUESTOS_EXPUESTOS_INTEGRIDAD (6); cambian INFONAVIT_AVISO_DIAS, INFONAVIT_DESCUENTO_TIPO, PUESTO_INFO_CATEGORIAS, EQUIPO_DESCRIPCION, REPSE_FOLIO, REPSE_VIGENCIA, REPSE_EMPRESA, ASIGNACION_INICIO y las del contrato con el cliente; se elimina TEMPORADA_AVISO_DIAS; Axia REPSE: F3, F6, F7 y el contrato de la prestadora (14); Axia NOMs: autodiagnóstico y tabla de la multa del art. 994, fr. V (15); Axia Compliance: cláusula para contratistas y variables del 21/12/2026 (13.10). No se registran MOD_RATIFICACION, MOD_RATIFICACION_FECHA ni MOD_RATIFICACION_EXPEDIENTE (retiradas por Axia RH).

**Cambios de la v1.27 (19/12/2026, tarde; encargos de Axia RH, Axia NOMs y Axia Compliance):** REP_CORREO, REP_CORREO_CONFIRMADO y REP_CELULAR (1); variables del expediente disciplinario, los formatos del RIT y el módulo 9 de Axia RH (6); EMPRESA_VALORES_DESCRIPCION confirmada, definición base de RIT_VENTANA_REGISTRO y REGISTRO_JORNADA_EXENTO y reserva de PUESTO_EXPUESTO_INTEGRIDAD y PUESTOS_EXPUESTOS_INTEGRIDAD (6 y 13.6); PLANTILLA_CENTRO_ADSCRIPCION con la regla de Axia NOMs (6); NOM037_DIAS_RESPUESTA_FLEX y NOM037_TELETRABAJO_DE_HECHO (15); apartados cambiados del canal, el protocolo y el Comité, y eventos de Axia Compliance hacia Axia CYA (13.1, 13.2 y 13.9); AEXIS_CORREO_RESPUESTAS (11). Se corrige 13.4: EXP_FECHA_CONOCIMIENTO no existe.

**Cambios de la v1.26 (19/12/2026, encargos del 15 al 19/12/2026 de Axia Compliance, Axia REPSE, Axia NOMs, Axia RH y Axia CYA):** variables de las especificaciones de Axia Compliance (canal y protocolo v1.1, Comité, TI, exámenes y alcohol y drogas, trabajo híbrido, integridad y anticorrupción, registro de jornada) en 13.1 a 13.8; COMPLIANCE_DIAS_SUBCOMITE pasa a ser el plazo del acta y se retira COMPLIANCE_PLANTILLA_TOTAL; sección 14 nueva con las variables de Axia REPSE (F1, F2, F4 y F5); sección 15 nueva con las de Axia NOMs (NOM-030 v1.2, NOM-019 v1.2, NOM-035 v1.3, autodiagnóstico); prefijo POLCAP_ de Axia CYA (12); validación del contador por correo de Axia RH (11); TELETRABAJO_EMPRESA y PLANTILLA_CENTRO_ADSCRIPCION (6); enlaces para personas sin usuario, días inhábiles por autoridad, sorteo verificable y datos de AEXIS (11). Se reservan a nombre de Axia RH, sin definir, RIT_VENTANA_REGISTRO y REGISTRO_JORNADA_EXENTO. Ninguna variable existente que use un documento de Axia RH cambia de nombre, nivel ni validación.

**Cambios de la v1.25 (15/12/2026, decisión del usuario: línea Axia REPSE):** el prefijo REPSE_ pasa a ser compartido entre Axia RH, dueña de las variables que ya existen, y Axia REPSE, que registra aquí las nuevas sin repetir nombres (12.1); LINEA_ESTADO incluye Axia REPSE (11). Ninguna variable existente cambia.

**Cambios de la v1.24 (14/12/2026, encargos de Axia Compliance —cortes 6 y 7 del canal y protocolo— y de Axia RH —votación por comisión en D-01 y D-02—, y revisión de la corrida 5 de Axia NOMs):** variables del formulario de queja, persona consejera, carta compromiso, padrón y subcomité, partes del folio y acta de cierre, y COMPLIANCE_DIAS_MARGEN_COMITE pasa a 10, de 8 a 14 (13); EXP_PROTOCOLO_ACTA_CIERRE_FECHA, COMISIONES_ELECCION, COMISIONES_ELECCION_TEXTO, NUM_COMISIONES_ELECCION, COMISION_ELECCION y VOTOS_NULOS por comisión (6); equivalencias CC_*, ACTA_*, COMPLIANCE_FOLIO y COMPLIANCE_PLANTILLA_TOTAL (7); NOTIF_CORREO_REPORTES (11). Ninguna variable existente que use un documento de Axia RH cambia de nombre, nivel ni validación.

**Cambios de la v1.23 (13/12/2026, encargo de Axia RH: canal de denuncias en el RIT, cambio 13):** CANAL_DENUNCIAS_PLATAFORMA, DENUNCIAS_ENLACE y DENUNCIAS_ENLACE_SUPLENTE (1); EXP_ORIGEN, EXP_FOLIO_CANAL, EXP_FECHA_RECEPCION_CANAL, EXP_RUTA_PROTOCOLO, EXP_PROTOCOLO_AVISO_FECHA y EXP_PROTOCOLO_AUDIENCIA_FECHA (6; prefijo EXP_ compartido); prefijos FD6_ y PR_ACTA_ de Axia RH (6). Con CANAL_DENUNCIAS_PLATAFORMA = Sí, CANAL_DENUNCIAS y DIAS_ACUSE_DENUNCIA pasan a calculadas.

**Cambios de la v1.22 (13/12/2026, encargos de Axia Compliance):** CANAL_DENUNCIAS es el nombre canónico del canal único, y COMPLIANCE_MEDIO_QUEJAS pasa a ser su equivalencia (7); prefijo COMPLIANCE_ reservado y variables de Axia Compliance (13). CANAL_DENUNCIAS y DIAS_ACUSE_DENUNCIA, que usa el RIT, no cambian de nombre, nivel, tipo ni validación.

**Cambios de la v1.21 (09/12/2026, encargos de Axia RH y Axia NOMs):** variables de la corrida 5 de Axia RH (2.1, 4 y 6); tablas NOM037_CANALIZACION_BASE y LFT_LACTANCIA (5). Ninguna variable existente que use un documento de Axia RH cambia de nombre.

**Cambios de la v1.20 (09/12/2026, decisión del usuario N3.1):** LUGAR_TIPO (6). No cambia ninguna variable que use un documento de Axia RH.

**Cambios de la v1.19 (09/12/2026, revisión de la corrida 4):** CONS_ESTADO agrega «Anonimizado»; evento CONS_ANONIMIZAR (sección 11). No cambia ninguna variable que use un documento de Axia RH.

**Cambios de la v1.18 (07/12/2026, encargos de Axia RH, Axia NOMs y Axia CYA):** RE_AUTORIZA_DESCUENTO (6); PAC_ID y CAMPO_COMPROBACION_REMOTA (11); TABLA_CONSERVACION con piso, remisión a otra fila y cierre fiscal como evento de inicio (5); PAGO_CONSERVACION_ANIOS cuenta desde el cierre fiscal del ejercicio del pago (encargo de Axia RH; no cambia su valor). Ninguna otra variable que usen documentos de Axia RH cambia.

**Cambios de la v1.17 (07/12/2026, encargo de Axia RH: salarios mínimos profesionales):** PUESTO_OFICIO_CONASAMI (3; lo capturan Consultoría, Administración AEXIS, RH y el Administrador de la Empresa, corrección del usuario del 07/12/2026) y SALARIO_MINIMO_PROFESIONAL (5).

**Cambios de la v1.16 (07/12/2026, bitácora general y conservación):** TABLA_CONSERVACION (sección 5; reúne los plazos que ya fijan las líneas, que conservan sus variables) y variables BIT_ y CONS_ (sección 11; prefijos reservados). No cambia ninguna variable que use un documento de Axia RH.

**Cambios de la v1.15 (07/12/2026, notificaciones):** variables NOTIF_ (sección 11; prefijo reservado). VAC_NOTIFICACION_CANALES no cambia: manda para los avisos de vacaciones. No cambia ninguna variable que use un documento de Axia RH.

**Cambios de la v1.14 (07/12/2026, componentes de campo y resumen para juntas del plan anual):** variables CAMPO_ (prefijo reservado) y PAC_CORTE_MENSUAL y PAC_RESUMEN_GENERADO (sección 11). No cambia ninguna variable que use un documento de Axia RH.

**Cambios de la v1.13 (07/12/2026, calendario común y plan anual de cumplimiento de Axia Plataforma):** variables CAL_ y PAC_ (sección 11; prefijos reservados para esas funciones); equivalencias MATRIZ_MES_REGULARIZACION → PAC_MES, CSH_CAL_MODO → CAL_EXTERNO_MODO y CSH_CAL_RESPUESTA → CAL_RESPUESTA (sección 7); F2_FIRMANTE_RH con la contradicción C5 resuelta (12.3).

**Cambios de la v1.12 (07/12/2026, encargos de Axia CYA y Axia RH):** variables del expediente único para inspección, de varios planes y de gestión de cursos v1.1 (sección 12; el prefijo EXP_ es compartido y EXP_FOLIO sigue siendo del RIT); TRAB_IDIOMA (4.1), ACCIDENTE_TIPO y CONTRATO_FIRMADO (6), CL_CAPACITACION (6); calendario de días inhábiles de la autoridad del trabajo y plazo de observaciones tras una visita (5); NOM en «La usan» de PERFIL_RIESGOS y CYA en la de PERSONA_CENTRO_HISTORIAL.

**Cambios de la v1.11 (06/12/2026, encargos de Axia CYA y posición de Axia RH):** sección 12 nueva con las variables de Axia CYA (prefijos reservados CMPCA_, DNC_, PPC_, PPC3_, PPC4_, DC3_, SIRCE_, CERT_ y GC_); PATRON_TELEFONO, PATRON_CORREO y EMPRESA_MISION, EMPRESA_VISION y EMPRESA_VALORES (1.1); PUESTO_DIRECCION_TECNICO con cuatro valores y nivel de captura (3; decisión del usuario del 06/12/2026, aviso de Axia RH); PUESTO_OCUPACION_SIRCE (3); PERFIL_CAPACITACION como lista de temas (3); escolaridad con catálogos del SIRCE y TRAB_ESCOLARIDAD derivada (4.1); CAPINICIAL_PROGRAMA_ARCHIVO (4.2); PERIODO_FIN, TERMINACION_FIRMA_FECHA, registro único de evaluación (EVAL_), CAPACITACION_RESUMEN, CAPACITACION_EVIDENCIA, variables del F-2 y del plan que leen otros módulos (6); tablas normativas de capacitación (5); equivalencias (7); Axia CYA en «La usan» de las variables que lee.

**Cambios de la v1.10 (05/12/2026, entrevista inicial):** ENTREVISTA_AVANCE, DOC_EMPRESA_TIPO y DATO_ORIGEN (sección 11). El documento fuente de cada dato, la pregunta con que se pide y qué datos necesita cada documento de Axia RH para generarse están en `axia-plataforma/especificaciones/entrevista-inicial.md` (secciones 2 a 4); no se duplican aquí. No cambia ninguna variable que use un documento de Axia RH.

**Cambios de la v1.9 (05/12/2026, primera versión del Cerebro de Axia Plataforma):** PORTAL_ACCESO_MODO y USUARIO_TEMPORAL_NOM035 (sección 11; especificación de usuarios v1.2); valor «Empresa» de DOC_MEMBRETE, con EMPRESA_MEMBRETE, y DOC_MEMBRETE_VERSION para cualquiera de los dos membretes (secciones 10 y 11; reglas generales v1.1); descripción precisa de DOC_EMPRESA_ESTADO. No cambia ninguna variable que use un documento de Axia RH.

**Cambios de la v1.8 (05/12/2026, decisiones del usuario y encargo de Axia Plataforma):** AEXIS_MEMBRETE, DOC_MEMBRETE y DOC_MEMBRETE_VERSION (sección 11), con la equivalencia NOM035_MEMBRETE_VERSION → DOC_MEMBRETE_VERSION (7); sindicato del centro solo para la NOM-019, a cargo de Axia NOMs (2.1); FECHA_ENVIO, FD1_FECHA_ENVIO y FR1_FECHA_ENVIO guardan la fecha de la puesta a disposición en el portal: con negativa a firmar ya no se envía el documento al correo (10).

**Cambios de la v1.7 (05/12/2026, encargos de Axia Plataforma y de Axia NOMs):** variables de configuración de la plataforma (sección 11, las decide Axia Plataforma); DATOS_SENSIBLES_ACCESO con su nueva descripción; PORTAL_DESCARGA eliminada (entrega por puesta a disposición en el portal); EMPRESA_MEMBRETE (1.1); CENTRO_FECHA_INICIO_OPERACIONES y CENTRO_NUM_TURNOS (2.1); TRAB_TELEFONO obligatorio para integrantes de comisiones (4.1); PERSONA_CLASIFICACION_HISTORIAL y RT_RESULTADO (6).

**Cambios de la v1.6 (03/12/2026, encargo de Axia NOMs y primera corrida de los módulos 6 a 11):** RIT_MODELO_VERSION y RIT_BIPEDESTACION_DEPOSITADO (6), que lee Axia NOMs con HAY_BIPEDESTACION; el calendario global de días inhábiles guarda el nombre de cada día de descanso obligatorio, que muestran los calendarios (5).

**Cambios de la v1.5 (03/12/2026, disposiciones de bipedestación, DOF 03/12/2026; aprobado por el usuario):** PUESTO_BIPEDESTACION y PUESTO_ASIENTO_EN_PUESTO (3, organigrama); CENTRO_DESCANSO_BIPEDESTACION y CENTRO_DESCANSO_UBICACION (2.1); validación de MINUTOS_DESCANSO_BIPEDESTACION (≥ 10) y HORAS_ENTRE_DESCANSOS_BIPEDESTACION (≤ 2.5) (1.7).

**Cambios de la v1.4 (01/12/2026, corte del kit de PTU, actualización 6):** SINDICATO_REPRESENTANTE nueva en la empresa (1.8, junto a SINDICATO_NOMBRE); SINDICATO_NOMBRE ya no se precarga en el evento, se captura una vez en la empresa; AUTORIDAD_INSPECCION se elimina (decisión del usuario): el kit de PTU (D-03) y el aviso INC-1 remiten a la autoridad de inspección competente con texto fijo; PORCENTAJE_PTU se carga aprobado en 10 %.

**Cambios de la v1.3 (01/12/2026, decisión del usuario):** con REPSE_LUGAR_TIPO = Cliente, CT_DOMICILIO (centro de adscripción) es obligatorio y el registro patronal sale siempre de él; CLIENTE_INSTALACION_REG_PATRONAL se sustituye por CLIENTE_INSTALACION_CENTRO (2.3); PERSONA_CENTRO_HISTORIAL guarda centro de adscripción y lugar de prestación (6).

**Cambios de la v1.2 (30/11/2026, encargos de Axia NOMs):** CLIENTE_AVISO_PROPIO (1.4); PERSONA_CENTRO_HISTORIAL y CENTRO_PLANTILLA_NUM (6), y criterio de conteo de PLANTILLA_NUM; regla de empresas sin Axia RH (0). Registro de Axia RH, sección 2.

**Cambios de la v1.1:** el usuario aprobó las diez propuestas P1 a P10 (sección 8). Cerebro las aplicó directamente en este diccionario, en el archivo de variables del paquete de contratación y en las especificaciones de firma electrónica, kit de PTU, permisos y licencias y RIT (notas de Cerebro en cada una). Variables nuevas: CLIENTE_INSTALACION_REG_PATRONAL y CLIENTE_INSTALACION_ZONA_SM (sección 10).

**Fuentes:** «Paquete de contratación — Variables y dependencias» (versión final, 21/11/2026, 205 variables; contrato rev. 507, biblioteca rev. 91), registro de decisiones (21/11/2026) y especificaciones vigentes: RIT v1.7, kit de PTU v1.3, módulo 4 v1.5, módulo 5 v1.1, módulos 6 y 8 v1.1, módulo 9 v1.1, permisos y licencias v1.9, vacaciones y aguinaldo v1.4 y firma electrónica v1.5.

---

## 0. Cómo se usa

- **Alcance.** Este diccionario fija el nombre, el nivel, el tipo y la validación de cada dato que se captura en la **configuración de la empresa** (con sus catálogos), en el **organigrama** (con el catálogo de jornadas) y en el **alta** (con el expediente de la persona), y de las **tablas globales**. Las variables de evento y las calculadas de un solo módulo viven en la especificación de ese módulo; aquí solo se listan las que leen varios módulos (sección 6).
- **Empresas sin Axia RH (30/11/2026).** Una empresa puede existir en la plataforma sin Axia RH, con empresa, centros y personas llenados en parte por la carga de plantilla de Axia NOMs, en los mismos campos y con estos nombres. La columna «Validación u omisión» (obligatoria, sin valor por omisión, etc.) se exige cuando se genera un documento de la línea que la usa, no al cargar datos de otra línea. Cada pantalla, módulo y documento solo se muestra si el cliente contrató su línea.
- **Un dato, un campo.** El sistema guarda un solo campo por dato, con el **nombre canónico** de este diccionario. Si una especificación o una plantilla usa otro nombre, la sección 7 da la equivalencia y el motor de plantillas lo resuelve al canónico. No hace falta renombrar las especificaciones ya entregadas.
- **Texto que activa.** El detalle de en qué cláusula o documento se imprime cada variable del paquete de contratación está en su archivo de variables (columnas «Documento y apartado» y «Activa»). Aquí solo se indica qué módulos la usan.
- **Marcas.** ⚑ nivel inferido de una regla, por confirmar. «P1» a «P10» remiten a las decisiones del usuario de la sección 8. Las variables nuevas de este diccionario se listan en la sección 10, «Impacto en el sistema».
- **Quién lo mantiene (05/12/2026, decisión del usuario).** El Cerebro de Axia Plataforma, como Cerebro general, es el único que escribe en este archivo. Cada línea le pide variables nuevas o cambios en `[su carpeta]/encargos-para-axia-plataforma.md`. Antes de cambiar el nombre, el nivel, el tipo o la validación de una variable que usa un documento de Axia RH (columna «La usan»), lo avisa a Axia RH por encargo, para que ajuste sus especificaciones; las validaciones que aplican una regla legal de un documento de Axia RH (por ejemplo, salario mínimo por zona, jornada máxima, duración del periodo de prueba) no cambian sin el visto bueno de Axia RH.
- **Claves de módulo.** PAQ paquete de contratación (contrato, biblioteca y kit) · RIT · PTU (módulo 3) · M4 terminación · M5 modificación · M6 validación de pagos · M8 Fonacot · M9 análisis de jornada · PER permisos y licencias · VAC vacaciones y aguinaldo · FIR firma electrónica · CMR acta de la CMRIT · NOM Axia NOMs · CYA Axia CYA.

---

## 1. Configuración de la empresa (nivel 1)

### 1.1 Datos generales y representante

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| PATRON_TIPO_PERSONA | Moral · Física | Obligatoria; con Física se muestran nacionalidad, edad, sexo, estado civil y CURP | PAQ, PTU (como EMPRESA_TIPO_PERSONA), M6 |
| PATRON_RAZON_SOCIAL | Texto | Obligatoria | Todos |
| PATRON_NOMBRE_COMERCIAL | Texto | Opcional | RIT (como NOMBRE_COMERCIAL) |
| PATRON_RFC | Texto | 12 caracteres (moral) o 13 (física) | PAQ, RIT, PTU, M4, M6 |
| PATRON_DOMICILIO | Texto por campos | Obligatoria; domicilio fiscal | PAQ, RIT, PER, M4 |
| PATRON_ACTIVIDAD | Texto | Obligatoria | PAQ, RIT |
| PATRON_TELEFONO, PATRON_CORREO (06/12/2026) | Teléfono, 10 dígitos / correo | Teléfono y correo de contacto de la Empresa; un solo dato para el DC-1 y el DC-2 | CYA (DC-1, DC-2) |
| EMPRESA_MISION, EMPRESA_VISION, EMPRESA_VALORES (06/12/2026) | Texto / texto / lista | Opcionales; filosofía de la Empresa. Una sola captura: la hace Axia Compliance si está contratada; si no, Axia CYA | CYA (DNC, banco de valores), Compliance |
| PATRON_REG_PATRONAL | Derivada (no se captura) | P1 (ajustada el 01/12/2026): CENTRO_REGISTRO_PATRONAL del centro de adscripción de la persona (CT_DOMICILIO), también con REPSE_LUGAR_TIPO = Cliente | PAQ |
| PATRON_NACIONALIDAD, PATRON_EDAD, PATRON_SEXO, PATRON_ESTADO_CIVIL, PATRON_CURP | Texto / número | Solo persona física; mayor de edad; formato CURP | PAQ |
| REP_NOMBRE | Texto | Obligatoria; puede haber más de un representante | Todos |
| REP_CORREO (19/12/2026, Axia RH) | Correo, una por cada representante de REP_NOMBRE | Obligatoria para cada representante con alta en la entrevista inicial o en la configuración; debe ser del representante (alerta, sin bloqueo, si es un buzón genérico de la Empresa o el del Administrador de la Empresa); la capturan Consultoría o el Administrador con el poder; su cambio avisa también al correo anterior; no se imprime | Plataforma: avisos de usuarios 8.7 |
| REP_CORREO_CONFIRMADO (19/12/2026) | Sistema, Sí/No | Confirmación por enlace, como CONTADOR_CORREO_CONFIRMADO | Usuarios 8.7 |
| REP_CELULAR (19/12/2026, Axia RH) | 10 dígitos, por representante | Opcional; solo para el aviso por SMS de los mismos eventos; no se imprime | Usuarios 8.7 |
| EMPRESA_MEMBRETE (05/12/2026) | Archivo con versión | Opcional; hoja membretada de la empresa empleadora para toda la familia. En los documentos de Axia RH solo se usa con el nivel de servicio que incluye el logo del cliente (registro, decisión 18 del 26/10/2026); la impresión como fondo del PDF la define Axia Plataforma | NOM (CSH-10), nivel con logo |
| EMPRESA_LOGO (22/12/2026; confirmada por Axia RH el 23/12/2026) | Imagen con versión | Opcional; PNG, JPG o SVG; al menos 600 px de ancho. No la sustituye EMPRESA_MEMBRETE, que es la hoja completa de fondo. Vacía: la carátula sale sin logo. La cargan el Administrador de la Empresa o Consultoría; un SVG se limpia de código activo al cargarlo; cada documento guarda la versión con que se emitió. No se imprime en documentos de Axia RH | Carátula de las políticas de Axia Compliance |
| REP_CARACTER | Texto | Obligatoria | PAQ, PER, M4, M5 |
| REP_EFIRMA_RFC, REP_EFIRMA_VIGENCIA | Texto / fecha | Se leen del certificado (.cer) del representante; alerta 30 días antes del vencimiento | FIR |
| COMPETENCIA | Federal · Local | Obligatoria; según la actividad de la Empresa. P2: única fuente del ámbito federal o local | PAQ, PTU, PER |
| RH_RESPONSABLE_NOMBRE | Texto | — | RIT (FD-1, FR-2) |
| RESCISION_RESPONSABLE | Puesto | No se imprime | RIT |

### 1.2 REPSE

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| REPSE_FOLIO | Texto | Folio REPSE del padrón público (21/12/2026); aviso, sin bloqueo, si no son solo dígitos. Obligatoria si la Empresa presta servicios especializados | PAQ, Axia REPSE |
| REPSE_VIGENCIA | Fecha de vencimiento | 21/12/2026: el bloqueo pasa a REPSE_ESTADO. Sin Axia REPSE, alertas al abrir la ventana de renovación (día 1 del tercer mes anterior al mes del vencimiento) y un mes antes de su cierre (último día del mes anterior al vencimiento) | PAQ, Axia REPSE |
| REPSE_ACTIVIDADES (REPSE_ACT_NUMERO, REPSE_ACT_DESCRIPCION) | Lista | Cada actividad con su número y descripción del registro | PAQ |
| ASIGNACION_AVISO_DIAS | Entero | Solo si el catálogo de clientes tiene instalaciones | PAQ, M5 |
| REPSE_EMPRESA | Sí/No calculada | 21/12/2026: Sí con REPSE_FOLIO y REPSE_ESTADO Vigente o «Vencido con renovación en trámite» (antes, P7: con REPSE_FOLIO y REPSE_VIGENCIA vigentes); no se captura. Con Sí, el alta ofrece REPSE_APLICA | RIT (art. 9), M9, PAQ, Axia Compliance (evento en cada cambio, 27/12/2026) |

### 1.3 Registro de jornada y firma electrónica

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| SISTEMA_REGISTRO_NOMBRE ⚑ | Texto | Obligatoria; sin designación no se genera el contrato | PAQ |
| SISTEMA_REGISTRO_TIPO ⚑ | Aplicación móvil · Dispositivo · Plataforma en línea | Obligatoria | PAQ |
| REGISTRO_GEOLOC | Sí/No | La preestablece la Empresa; la ubicación no admite negativa | PAQ, M9, Axia Compliance (evento en cada cambio, 23/12/2026) |
| REGISTRO_BIOMETRICO | Sí/No | Con Sí exige SISTEMA_REGISTRO_ALTERNO; la casilla del aviso se imprime siempre (decisión del 21/11/2026) | PAQ, M9, Axia Compliance (evento en cada cambio, 27/12/2026) |
| SISTEMA_REGISTRO_ALTERNO ⚑ | Texto | Obligatoria con REGISTRO_BIOMETRICO = Sí; solo PIN o tarjeta | PAQ, M9 |
| PLATAFORMA_FIRMA ⚑ | Texto | Obligatoria si algún alta usa firma electrónica | PAQ, FIR |
| FES_CANAL_OTP | Correo · Correo y SMS | Por omisión Correo y SMS | PAQ, FIR |
| NOM151_SERVICIO | Sí/No | Por omisión No | PAQ, FIR |
| IDV_SERVICIO | Sí/No | Por omisión No; se cobra aparte | PAQ, FIR |
| FIRMA_ENLACE_DIAS | Entero | 5; de 1 a 30 | FIR |
| FIRMANTES_EMPRESA | Tabla | Persona, puesto (solo Confianza), correo institucional, celular, inicio, fin, folio de designación | FIR, PAQ, PER, M5, VAC, M8 |
| FIRMA_EMPRESA_DOC | Por tipo de documento y momento | Representante · RH designado · Sin firma de la Empresa; valores fijos de FIR, sección 11 | FIR, PAQ |
| DATOS_SENSIBLES_ACCESO | Lista de usuarios de la Empresa | Al menos uno; lista única de **usuarios de la Empresa** autorizados para datos sensibles. Administración AEXIS y Consultoría acceden por su perfil, no por esta lista; los resultados individuales de la NOM-035 no entran a esta lista: los ve solo AEXIS (05/12/2026, decisión del usuario; Axia Plataforma, registro 7) | PER, FIR, M8, expediente clínico, expediente completo, NOM |

### 1.4 Comunicaciones, intranet y datos personales

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| INTRANET_NOMBRE ⚑ | Texto | Obligatoria si algún alta tiene INTRANET = Sí | PAQ |
| INTRANET_ACUSE_MEDIO ⚑ | Texto | Debe registrar usuario, fecha y hora | PAQ |
| CANAL_AVISO_AUSENCIA ⚑ | Texto | Prellenado con la intranet | PAQ |
| MEDIO_ENTREGA_RECIBOS ⚑ | Texto | Prellenado con la intranet | PAQ |
| AVISO_CORREO_DATOS | Correo | Obligatoria | PAQ |
| AVISO_URL | Texto | Sin exigir http ni https; obligatoria si publica vacantes en línea | PAQ |
| CAND_PLAZO_CONSERVACION, CAND_PLAZO_BOLSA | Texto (plazo) | Obligatorias | PAQ |
| CORREO_AUDITORIA | Sí/No | Por omisión No | PAQ |
| CORREO_RETENCION_MESES ⚑ | Entero | 24; obligatoria con CORREO_AUDITORIA = Sí | PAQ |
| CLIENTE_AVISO_PROPIO | Sí/No | Sin valor por omisión; si el cliente tiene aviso de privacidad propio para personas trabajadoras. No cambia el aviso del paquete de contratación | NOM |

### 1.5 Contratación, confidencialidad y perfiles

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| PERFIL_AVISO_DIAS | Entero | 15; > 0 | PAQ, M5 |
| PERFIL_ORIGEN | Empresa · Sistema | Solo con PERFIL_MODALIDAD = Perfil de puesto; con Sistema exige aprobación | PAQ |
| PI_ACTIVAR | Sí/No | P5: la Empresa usa la cláusula de propiedad intelectual; la cláusula se imprime con solo PI_ACTIVAR = Sí (25/12/2026; antes exigía además PUESTO_PI con filas). Validar con especialista antes de activarla | PAQ |
| PI_CATALOGO | Tabla | Opcional; alimenta PUESTO_PI | PAQ |
| CONV_PENA | Sí/No | No | PAQ |
| CONV_PENA_MONTO, CONV_PENA_DIAS | Moneda / entero | > 0; obligatorias con CONV_PENA = Sí | PAQ |
| CONF_CLAUSULA_BASE | Texto del sistema | No editable | PAQ |
| MODULO_REVISION_MESES | Entero | — | PAQ |
| ACTUALIZACION_ANUAL_MES | Mes | Obligatoria | M5 |
| MOD_PRUEBA | Sí/No | P6: «¿La Empresa usa periodo de prueba o capacitación inicial?»; sin valor por omisión. Alerta si un alta elige PRUEBA_OPCION ≠ No aplica con MOD_PRUEBA = No. Cambiarla con el RIT depositado activa la alerta de depósito | RIT (art. 41), comisión de capacitación (CYA), PAQ (alerta) |

### 1.6 Teletrabajo y trabajo híbrido

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| DIAS_EN_CASA_EMPRESA | Sí/No | Sin valor por omisión; alerta si un alta tiene DIAS_EN_CASA_ACTIVO = Sí y aquí dice No | RIT |
| TELE_AVISO_DIAS ⚑ | Entero | — | PAQ, M5 |
| TELE_CANALES ⚑ | Texto | — | PAQ |
| HIBRIDO_APOYO_MODO | Sin apoyo · Monto fijo · Reembolso | Con HIBRIDO_ORIGEN = Decisión de la Empresa no admite Sin apoyo | PAQ, M5, M9 |
| HIBRIDO_APOYO_MONTO | Moneda | Solo con Monto fijo | PAQ, M5, M9 |
| TELE_COMPENSACION_MODO, TELE_COMPENSACION_MONTO, TELE_POLITICA_COMPENSACION, TELE_REVISION_MESES, TELE_SUPERVISION, TELE_VIGENCIA ⚑ | Varios | Módulo T | PAQ |

### 1.7 Condiciones generales y RIT

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| DIA_PAGO_SEMANAL | Día | Obligatorio si algún puesto paga semanal | RIT, PAQ (DIA_PAGO), PER |
| DIAS_PAGO_QUINCENAL | Opción | Obligatorio si algún puesto paga quincenal | RIT, PAQ (DIA_PAGO), PER |
| REGLA_AJUSTE_JORNADA | Opción | — | RIT |
| DIAS_AVISO_AJUSTE_HORARIO | Entero | 15 | RIT, M9 |
| DIAS_ACLARACION_REGISTRO | Entero | 5 | RIT, M9 |
| TOLERANCIA_MIN | Entero | 10 | RIT, M9 |
| RETARDOS_FALTA_GRAVE | Entero | 4 | RIT, M9 |
| DIAS_ACLARACION_NOMINA / DIAS_RESPUESTA_NOMINA | Entero | 10 / 5 | RIT, M9 |
| PAGO_DIAS_ESPERA | Sí/No | No | RIT, PER, VAC, M9 |
| PRIMA_VACACIONAL_PCT | Porcentaje | 25; ≥ 25 | RIT, VAC, M4 |
| MOMENTO_PAGO_PRIMA | Opción | — | RIT, VAC |
| LACTARIO | Sí/No | Sin valor por omisión; se pregunta antes que la ubicación | RIT, PER |
| UBICACION_LACTARIO / LACTARIO_EQUIPAMIENTO | Texto | Solo con LACTARIO = Sí | RIT, PER |
| VEHICULOS_ASIGNADOS | Sí/No | No | RIT |
| ANIOS_CONSERVACION_DISCIPLINARIOS | Entero | 5 | RIT |
| MESES_REINCIDENCIA / MESES_CANCELACION_ANTECEDENTES | Entero | 12 / 12 (≥ reincidencia) | RIT |
| MINUTOS_LIMPIEZA, HORARIO_LIMPIEZA_GENERAL, PERIODICIDAD_MANTENIMIENTO, MINUTOS_DESCANSO_BIPEDESTACION, HORAS_ENTRE_DESCANSOS_BIPEDESTACION, SIMULACROS_AL_ANIO, UBICACION_PROCEDIMIENTO_PRIMEROS_AUXILIOS | Varios | Valores de RIT 8.2; (03/12/2026) MINUTOS_DESCANSO_BIPEDESTACION ≥ 10 y HORAS_ENTRE_DESCANSOS_BIPEDESTACION > 0 y ≤ 2.5 | RIT |
| CANAL_DENUNCIAS / DIAS_ACUSE_DENUNCIA | Texto / entero | Opcional / 5. (13/12/2026) CANAL_DENUNCIAS es el nombre canónico del canal único de denuncias, quejas y protocolo (Axia Compliance, D1). Con CANAL_DENUNCIAS_PLATAFORMA = Sí son calculadas y no se editan | RIT, Axia Compliance, NOM-035 |
| CANAL_DENUNCIAS_PLATAFORMA (13/12/2026) | Sí/No | Configuración de la plataforma por empresa; la activa Administración AEXIS al contratar el canal | RIT, Axia Compliance |
| DENUNCIAS_ENLACE / DENUNCIAS_ENLACE_SUPLENTE (13/12/2026) | Persona con relación vigente | Obligatorias con CANAL_DENUNCIAS_PLATAFORMA = Sí; distintas entre sí; las capturan el Administrador de la Empresa o Consultoría; alerta al terminar la relación de una de ellas | RIT, canal de denuncias (usuarios, 7.2) |
| RIT_ANTERIOR / FECHA_DEPOSITO_RIT_ANTERIOR | Sí/No / fecha | No | RIT |
| DIAS_EMISION_POLITICAS | Entero | 60 | RIT |
| COMITE_INTEGRANTES | Catálogo interno, lista con los campos de la especificación del RIT v1.9, 8.2 (21/12/2026) | Lo alimenta el documento del Comité (Axia Compliance) | RIT |

### 1.8 Comisiones mixtas (criterio común)

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| SINDICATO | Sí/No | Obligatoria | RIT, CMR, PTU |
| SINDICATO_NOMBRE | Texto | Con SINDICATO = Sí; se captura una vez (01/12/2026: el evento de PTU ya no lo pide) | CMR, PTU |
| SINDICATO_REPRESENTANTE (01/12/2026) | Texto | Con SINDICATO = Sí; se captura una vez y se actualiza con cada oficio sindical | PTU (D-03, D-05) |
| DESIGNACION_OBRERA | Designación · Elección | Designación; solo con SINDICATO = No | CMR, PTU, CYA |
| NUM_REPRESENTANTES_POR_PARTE | Entero | ≥ 1 | CMR, PTU, CYA |
| REPRESENTANTES_SUPLENTES | Sí/No | Sí | CMR, PTU, CYA |
| CMRIT_PLAZO_RIT_DIAS, DIAS_DIFUSION_RIT, CMRIT_DIAS_CONVOCATORIA, CMRIT_DIAS_VACANTE, CMRIT_ANIOS_CONSERVACION, CMRIT_DURACION_CARGO_ANIOS | Entero | 60 / 10 / 5 / 30 / 5 / 2 | CMR |

CONFORMIDAD_FIRMAS no es dato de empresa: se decide en cada acta (dato del evento en CMR y en PTU).

### 1.9 PTU, vacaciones, aguinaldo y permisos

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| PTU_ISR_METODO | Art. 174 RLISR · Art. 96 LISR | Art. 174 | PTU |
| PTU_AVISO_RECORDATORIO_DIAS | Entero | 60 | PTU, M6 |
| TRABAJO_HOGAR | Sí/No | No | PTU |
| VAC_PROGRAMACION_MODO | Calendario anual · Periodos de solicitud por antigüedad · A solicitud | Sin valor por omisión; un solo campo para RIT y VAC | RIT, VAC |
| MES_CALENDARIO_VACACIONES | Mes | Solo con Calendario anual | RIT, VAC |
| DIAS_ANTICIPACION_VACACIONES | Entero | 15 | RIT, VAC |
| VAC_PREFERENCIAS_DIAS, VAC_ANIO_PROGRAMACION, VAC_PERIODOS_SOLICITUD, VAC_BLOQUEOS, VAC_CUPOS, VAC_NOTIFICACION_CANALES, VAC_CONFIRMACION_DIAS, REINGRESO_ALERTA_DIAS | Varios | VAC, sección 14.2 | VAC |
| AGUINALDO_DIAS | Entero | ≥ 15; 15 | VAC, M4 |
| AGUINALDO_FECHA_PAGO | Día y mes | ≤ 19 de diciembre; 15 de diciembre | VAC, M6 |
| PERMISOS_EMPRESA (con DIAS_PERMISO_MATRIMONIO, DIAS_PERMISO_HOSPITALIZACION, DIAS_ADAPTACION_GUARDERIA, HORAS_CITA_MEDICA, CITAS_MEDICAS_AL_MES, DIAS_ASUNTOS_PERSONALES, PERMISOS_HORAS_AL_MES, GOCE_PERMISO_HOSPITALIZACION, DIAS_FALLECIMIENTO_GRADO_1/2/3, KM_FUNERAL_FORANEO, DIAS_FUNERAL_FORANEO) | Catálogo editable | Precargado con las filas del maestro; columna «Autorizan» | RIT, PER |
| CADENA_AUTORIZACION | Pasos ordenados | RH obligatorio; por omisión Jefatura, RH, Dirección | PER, VAC |
| AUTORIZACION_PLAZO_DIAS | Entero | 1 a 5; 1 | PER, VAC |
| EVIDENCIA_VENCIDA_EFECTO | Sin goce · Alerta | Alerta mientras el RIT no esté depositado | PER |
| LIC3_MAX_DIAS, REINCORPORACION_UMBRAL_DIAS | Entero | 90 / 30 | PER |
| ALERTA_PATRON_MESES, ALERTA_PATRON_FALTAS, ALERTA_PATRON_RECURRENCIA, ALERTA_PATRON_ADYACENCIA_PCT | Entero / porcentaje | 6 / 6 / 4 / 50 | PER |

### 1.10 Terminación, pagos y Fonacot

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| ALERTA_BAJA_INTERVALO | Entero (días hábiles) | 5 | M4, M6, M8 |
| VENC_AVISO_DIAS | Entero | 5 | M4 |
| FONACOT_AVISO_DIAS | Entero (días hábiles) | 5, de FONACOT_PLAZOS | M4, M8 |
| INFONAVIT_AVISO_DIAS | Entero, días hábiles | 5 por omisión y como máximo, contados desde el día siguiente a la baja (Ley del Infonavit, art. 31, y su reglamento, art. 20; verificado por Axia RH el 21/12/2026) | M4 |
| UMBRAL_DESVIACION_PCT / UMBRALES_CONCEPTO | Porcentaje / tabla | 0 / opcional | M4 |
| BENEF_UMBRAL | Moneda | — | M4 |
| PAGO_TOLERANCIA | Moneda | 1.00 | M6, PTU |
| PAGO_EVIDENCIA_DIAS | Entero | 5 | M6, PTU |
| PAGO_ALERTAS_AGUINALDO / PAGO_ALERTAS_PTU | Lista de días | 10 y 3 hábiles / 15 y 5 hábiles | M6 |
| PAGO_CONSERVACION_ANIOS | Entero | 5; nunca menos que el art. 804. (07/12/2026, encargo de Axia RH) Cuenta desde el **cierre fiscal** del ejercicio del pago (27/12/2026, regla de Axia RH: la fecha más tardía entre el 30 de abril del año siguiente al ejercicio (si es viernes o inhábil, el siguiente día hábil; CFF, art. 12) y la presentación de la declaración anual, si consta en el kit de PTU (FECHA_PRESENTACION; con complementarias, la última)) | M6 |
| FONACOT_AFILIACION_ESTADO | Afiliada · En trámite · No procedente · No afiliada | Sin valor por omisión | M8 |
| FONACOT_NUM_CLIENTE, FONACOT_AFILIACION_FECHA, FONACOT_CONVENIO_ARCHIVO, FONACOT_CONVENIO_VERSION, FONACOT_RESPONSABLE, FONACOT_SOLICITUD_FECHA, FONACOT_NO_PROCEDENTE_MOTIVO | Varios | Según estado (M8, 18.2) | M8 |
| FONACOT_AFILIACION_ALERTA_DIAS / FONACOT_REINTENTO_MESES | Entero | 30 / 12 | M8 |
| FONACOT_AVISO_PERSONA | Sí/No | Sí | M8, M4 |

### 1.11 Análisis de jornada

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| PRENOMINA_MODO | Conectado · Solo archivo | Sin valor por omisión; solo clientes de Axia RH | M9 |
| CHECADOR_MAPEO | Plantilla por dispositivo | Obligatoria para importar | M9 |
| CHECADOR_DUPLICADO_MIN / CHECADOR_VENTANA_HORAS | Minutos / horas | 2 / 4 | M9 |
| CHECADOR_REGISTRA_COMIDA | Sí/No (o por centro) | Sin valor por omisión; obligatoria para generar el RIT (21/12/2026) | M9, RIT |
| FALLA_CHECADOR_PCT | Porcentaje | 50 | M9 |
| SEMANA_INICIO | Día | Sin valor por omisión | M9 |
| PRIMA_DOMINICAL_PCT | Porcentaje | 25; ≥ 25 | M9 |
| CONCEPTO_CLAVE_NOMINA | Tabla: concepto, clave interna, clave SAT | Clave SAT de PAGO_CLAVES_SAT | M9, M6 |
| REGISTRO_CONSERVACION_ANIOS | Entero | 1; ≥ 1 | M9 |

---

## 2. Catálogos de la empresa

### 2.1 Catálogo único de centros de trabajo

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| CENTRO_NOMBRE | Texto | Obligatoria; único | Todos (sustituye a CENTRO_TRABAJO_NOMBRE) |
| CENTRO_DOMICILIO | Calle, número, colonia, código postal, municipio | Obligatoria | PAQ (CT_DOMICILIO), RIT, PTU, M4, M5 |
| CENTRO_ESTADO | Entidad federativa | Obligatoria | RIT, PTU |
| CENTRO_REGISTRO_PATRONAL | Texto | Obligatoria. P1: fuente única del registro patronal | RIT, PTU, PAQ |
| CENTRO_ZONA_SM | General · Zona Libre de la Frontera Norte | P3: obligatoria, sin valor por omisión | Validación de salario mínimo (PAQ, M5), SALARIO_TOPADO (M4) |
| CENTRO_ZONA_HORARIA | Lista | Obligatoria | M9, FIR |
| CENTRO_FONACOT | Sí · No · No aplica | Sin valor por omisión | M8 |
| CENTRO_ACTIVIDAD (09/12/2026) | Texto | Opcional. Actividad propia del centro cuando es distinta de la de la empresa; si está vacía se usa PATRON_ACTIVIDAD. Ningún documento de Axia RH la imprime | NOM-035 (informe 7.7 a) |
| LUGARES_PUBLICACION | Texto | Por centro; se precarga en los documentos de las comisiones | PTU, CMR |
| CENTRO_FECHA_INICIO_OPERACIONES (05/12/2026) | Fecha | Opcional para Axia RH; la pide Axia NOMs para constituir la comisión de seguridad e higiene y Axia CYA para el plazo del primer plan y del centro nuevo | NOM, CYA |
| CENTRO_NUM_TURNOS (05/12/2026) | Calculada | Número de turnos del catálogo de jornadas asignados al centro | NOM |
| Sindicato del centro para la NOM-019 (05/12/2026, decisión del usuario) | Lo nombra y lo captura Axia NOMs | Por centro, solo en su módulo de NOM-019; precarga SINDICATO y SINDICATO_NOMBRE de la empresa y se cambia solo cuando la titularidad del contrato colectivo no es la misma en ese centro. Axia RH no lo lee: el RIT, la CMR y la PTU usan el sindicato de la empresa | NOM |
| CENTRO_DESCANSO_BIPEDESTACION (03/12/2026) | Área cercana · Lugar alejado acordado · Rotación en área común | Sin valor por omisión; obligatoria si el centro tiene algún puesto de pie sin asiento en el puesto. «Lugar alejado acordado»: el lugar se acuerda con las personas trabajadoras en la Comisión Mixta del RIT | RIT (Anexo D), NOM |
| CENTRO_DESCANSO_UBICACION (03/12/2026) | Texto | Ubicación de los asientos para el descanso (por ejemplo, «sala de descanso de piso de ventas»); obligatoria con la anterior | RIT (Anexo D), NOM |

Derivadas del catálogo: NUM_CENTROS_TRABAJO, CENTRO_MUNICIPIO_ESTADO (municipio y estado de CENTRO_DOMICILIO y CENTRO_ESTADO).

### 2.2 Catálogo de jornadas (se liga a cada puesto con JORNADA_ID)

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| JORNADA_ID | Referencia | Liga el puesto con el turno; no se captura en el alta | PAQ, M5, M9 |
| Nombre y centro del turno | Texto / centro | Todo turno pertenece a un centro del catálogo | RIT, M9 |
| JORNADA_TIPO | Diurna · Nocturna · Mixta | Calculada con los horarios; nunca «Rotativa» | PAQ, RIT, M9 |
| DIAS_LABORADOS | Selección de días | Solo con descanso fijo | PAQ, RIT, M9 |
| HORARIO (entrada y salida por día) | Horas | No se edita en el alta | PAQ, RIT, M9 |
| DESCANSO_MINUTOS | Entero | ≥ 30 en jornada continua | PAQ, RIT, M9 |
| DESCANSO_SEMANAL | Fijo · Rotativo | — | PAQ, RIT, M9 |
| DESCANSO_DIAS | Selección de días | Obligatoria con Fijo | PAQ, RIT |
| DIAS_TRABAJO_SEMANA | Entero 1 a 6 | Solo con Rotativo; 6 | PAQ, RIT, M9 |
| DESCANSO_AVISO / DIAS_ANTICIPACION | Ninguna · Semana · Mes / entero | Solo con Rotativo; DIAS_ANTICIPACION es la anticipación del aviso del descanso rotativo (no confundir con DIAS_ANTICIPACION_VACACIONES) | PAQ |
| HORAS_SEMANA | Calculada | ≤ JORNADA_MAXIMA del año; topes diarios del art. 61 como máximos | PAQ, RIT, M9 |
| JORNADA_VERSION | Identificador | Versión del turno (M5) | M5, M9, VAC |

### 2.3 Catálogo de clientes REPSE

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| CLIENTE_RAZON_SOCIAL | Texto | Obligatoria | PAQ, M5 |
| CLIENTE_RFC | Texto | Formato RFC | PAQ |
| CLIENTE_INSTALACION_DOMICILIO | Texto | Por instalación | PAQ, M4, M5 |
| CLIENTE_INSTALACION_ZONA_SM | General · Zona Libre de la Frontera Norte | P3: por instalación; obligatoria, sin valor por omisión. Rige el salario mínimo de quien trabaja en esa instalación | PAQ, M5, M4 |
| CLIENTE_INSTALACION_CENTRO | Selección del catálogo de centros de la Empresa | Por instalación; obligatoria. Centro de adscripción que el sistema propone para quien trabaja en esa instalación (RH puede cambiarlo en el alta); sustituye a CLIENTE_INSTALACION_REG_PATRONAL (01/12/2026) | PAQ, RIT |
| SERVICIO_CONTRATO_FECHA | Texto | Fecha y número del contrato de servicios; con Axia REPSE activa se calcula del contrato (21/12/2026) | PAQ |
| CLIENTE_ACTIVIDAD_REPSE | Texto | Actividad registrada que se presta; con Axia REPSE activa se elige de REPSE_CONTRATO_ACTIVIDADES (21/12/2026) | PAQ |
| CLIENTE_DECLARACION_FECHA | Fecha | Con Axia REPSE activa se calcula del contrato (21/12/2026) | PAQ |

---

## 3. Organigrama (nivel 2: atributos del puesto)

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| PUESTO | Texto | Del catálogo; igual en carátula, perfil y nómina | Todos |
| AREA | Texto | — | PAQ, PER, M5, CYA |
| CLASIFICACION | Base · Confianza | Confianza exige FUNCIONES_CONFIANZA | PAQ, RIT, PTU, CMR, FIR |
| FUNCIONES_CONFIANZA | Texto largo | Obligatoria con Confianza | PAQ |
| PUESTO_DIRECCION_TECNICO | No · Dirección o administración · Técnico especializado · Profesional especializado | (06/12/2026, decisión del usuario; arts. 39-A y 39-B LFT; validación de Axia RH) Lo contesta el cliente y lo confirma Consultoría; independiente de la clasificación. Distinto de No: periodo de prueba hasta 180 días; capacitación inicial hasta 6 meses solo con Dirección o administración o Profesional especializado, 3 meses con Técnico especializado. Migración: los puestos con Sí quedan «Por reclasificar», con 180 días de prueba y 3 meses de capacitación inicial mientras tanto, y alerta a Consultoría (revisión de Axia RH de la entrevista inicial, punto 4) | PAQ, M5, CYA (tope del art. 39-B) |
| PUESTO_OFICIO_CONASAMI (07/12/2026) | Número del oficio del catálogo de salarios mínimos profesionales de la CONASAMI · Ninguno · Sin revisar | Valor inicial Sin revisar. **Lo capturan Consultoría, Administración AEXIS, RH y el Administrador de la Empresa** (decisión del usuario del 07/12/2026, corregida el mismo día para incluir a RH; el Administrador lo tiene porque tiene todo lo de RH, decisión 20); no un perfil configurable. Nadie lo edita en el puesto que ocupa (regla sobre lo propio). El sistema sugiere hasta tres oficios por nombre y actividades del puesto; se confirma uno por uno o en lote | PAQ, M5 |
| TRABAJO_MATERIAL | Sí/No | Con Sí, periodicidad solo semanal | PAQ |
| PERIODICIDAD | Semanal · Quincenal | P9: atributo del puesto, no derivada ni capturada en el alta; con TRABAJO_MATERIAL = Sí solo Semanal (bloqueo de Quincenal) | PAQ, RIT, PER, M9 |
| PUESTO_SALARIO_BASE | Moneda | P4: ≥ salario mínimo de la zona de los centros donde se usa el puesto; precarga SALARIO_PERSONA en el alta | PAQ, M5 |
| ESTRUCTURA_SALARIO | Salario fijo · Base + comisión · Comisión | Las dos últimas activan el módulo C | PAQ |
| COMISION_BASE, COMISION_DEVENGO, COMISION_PERIODICIDAD, COMISION_PLAZO_DIAS, COMISION_OBJECION_DIAS, COMISION_RESPUESTA_DIAS, PLAN_AVISO_DIAS, SISTEMA_REGISTRO_CAMPO ⚑ | Varios | Solo con módulo C | PAQ |
| SALARIO_OTROS ⚑ | Texto | «Ninguna» si no hay | PAQ |
| PRESTACIONES_EXTRA | Texto largo | Opcional; vacía omite la fila | PAQ, M4 (como PRESTACIONES_SUPERIORES), VAC |
| NIVEL_ACCESO_INFO | General · Calificado | Obligatoria | PAQ, M4 |
| PUESTO_SISTEMAS | Tabla | Opcional; con filas activa la carta responsiva | PAQ, M4 |
| PUESTO_INFO_CATEGORIAS | Tabla (21/12/2026): categoría (incisos a) a g) del convenio de confidencialidad), descripción y secreto industrial Sí/No | Mínimo una fila con nivel Calificado. Migración: el texto capturado pasa a una fila «Por clasificar» que RH completa antes de generar un Anexo A nuevo | PAQ, PER, M5 |
| PUESTO_PI | Selección de PI_CATALOGO | Propiedad intelectual a la que accede el puesto; se imprime en el Anexo A del convenio. Desde el 25/12/2026 ya no condiciona la cláusula del contrato (P5) | PAQ |
| PERFIL_CLAVE, PERFIL_FECHA, PERFIL_OBJETIVO, PERFIL_FUNCIONES, PERFIL_CONEXAS, PERFIL_REQUISITOS, PERFIL_INDICADORES, PERFIL_RIESGOS, PERFIL_CAPACITACION | Varios | Lineamientos de perfiles; sin criterios discriminatorios. (07/12/2026) PERFIL_RIESGOS se precarga del análisis de riesgos vigente de la NOM-017 | PAQ, NOM (PERFIL_RIESGOS) |
| PERFIL_CAPACITACION (06/12/2026) | Lista de temas | Lista estructurada de temas de capacitación del puesto, no texto libre; el perfil de puesto la imprime como lista | PAQ, CYA (mapa del puesto en la DNC) |
| PUESTO_OCUPACION_SIRCE (06/12/2026) | Clave del catálogo de ocupaciones del SIRCE | Al crear o editar un puesto, el sistema propone las tres ocupaciones más parecidas al nombre y RH elige; para los puestos existentes, confirmación en lote con la primera preseleccionada. Obligatoria solo para generar la DC-3; no afecta documentos de Axia RH | CYA (DC-3, SIRCE) |
| PERFIL_APROBADO_POR / PERFIL_APROBADO_FECHA | Texto / fecha | Obligatorias con PERFIL_ORIGEN = Sistema | PAQ |
| ACTIVIDADES_PRINCIPALES (lista del puesto) | Lista | 5 a 10; precarga del alta | PAQ |
| PERSONA_JEFATURA | Puesto | Jefatura inmediata; sustituye a JEFE_INMEDIATO | RIT, PER, VAC, M9, CYA |
| DIRECTOR_AREA | Puesto | Opcional | PER, VAC |
| PTU_EXCLUIDO | Sí/No | Independiente del atributo de dirección | PTU |
| PUESTO_CRITICO_SEGURIDAD | Sí/No | — | RIT (art. 60) |
| PUESTO_RIESGO_EMBARAZO_LACTANCIA | Sí/No | — | RIT (art. 65), PER (INC-2) |
| PUESTO_VEDADO_MENORES | Sí/No | — | RIT (art. 67) |
| PUESTO_BIPEDESTACION (03/12/2026) | No · Estática · Dinámica | Sin valor por omisión. Estática: de pie con desplazamientos mínimos; Dinámica: de pie con desplazamientos amplios y continuos (disposiciones de bipedestación, Cuarta) | RIT (arts. 11 y 54, Anexo D), NOM, M9 |
| PUESTO_ASIENTO_EN_PUESTO (03/12/2026) | Sí/No | Solo con PUESTO_BIPEDESTACION ≠ No; sin valor por omisión. Sí: el puesto tiene asiento o silla con respaldo y no aplican los descansos periódicos | RIT (art. 54, Anexo D), NOM, M9 |
| PUESTO_TIPO_NOM035 | Operativo · Supervisor · Profesional o técnico · Gerente | — | NOM |
| PUESTO_VERSION, PERFIL_VERSION, PRESTACIONES_VERSION | Identificador | Versionado (M5) | M4, M5, M9, VAC |

---

## 4. Alta y expediente de la persona (nivel 3)

### 4.1 Identificación y contacto

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| TRAB_NOMBRE | Nombre y apellidos por campos | Obligatoria | Todos |
| TRAB_CURP | Texto | 18 caracteres con dígito verificador | Todos |
| TRAB_RFC | Texto | Prellenado con la CURP más la homoclave; 13 caracteres | PAQ, M4, M6 |
| TRAB_NSS | Texto | 11 dígitos; necesaria para la baja, no bloquea el contrato | PAQ, M4 |
| TRAB_EDAD, TRAB_SEXO | Derivadas (número / texto) | P10: se toman de TRAB_CURP (edad cumplida a FECHA_FIRMA; sexo de la CURP); editables solo si la CURP no permite derivarlas. (27/12/2026) A Axia Compliance se entrega solo «18 años cumplidos», Sí/No, por persona y sin la fecha de nacimiento, para el rol «Conduce» | PAQ, M9 (menores), VAC |
| TRAB_NACIONALIDAD | Texto | Obligatoria | PAQ |
| TRAB_ESTADO_CIVIL | Texto | La captura la persona; se guarda en el expediente | PAQ, NOM |
| TRAB_ESCOLARIDAD_NIVEL, TRAB_ESCOLARIDAD_DOCUMENTO, TRAB_ESCOLARIDAD_INSTITUCION (06/12/2026) | Claves de los catálogos del SIRCE | Las captura la persona; nivel con la opción «Ninguno», documento e institución vacíos en ese caso; precarga en la siguiente captura | CYA (DC-3, SIRCE), NOM |
| TRAB_ESCOLARIDAD | Derivada (texto) | (06/12/2026) Ya no se captura: es el nombre del nivel de TRAB_ESCOLARIDAD_NIVEL (un dato, un campo; posición de Axia RH). Axia NOMs la sigue leyendo con este nombre | NOM |
| TRAB_EXPERIENCIA_LABORAL | Texto | La captura la persona; precarga en la siguiente captura | NOM |
| TRAB_IDIOMA (07/12/2026) | Catálogo de lenguas | Opcional; lengua de la persona cuando no habla español (para entregarle la información en su lengua) | PAQ, NOM |
| TRAB_DOMICILIO | Texto por campos | Obligatoria | PAQ, PER, M4 |
| TRAB_EMAIL | Correo | Obligatoria; medio de notificaciones | Todos |
| TRAB_TELEFONO | Celular, 10 dígitos | Obligatoria con FES y Correo y SMS; (05/12/2026) también para quien integre una comisión (lo valida la línea al designarla). TRAB_EMAIL es siempre obligatoria y JORNADA_ID sale del puesto | PAQ, FIR, NOM |
| TRAB_CONTACTO_NOMBRE, TRAB_CONTACTO_PARENTESCO, TRAB_CONTACTO_TELEFONO | Texto / teléfono | Obligatorias | PAQ |
| NUM_EMPLEADO | Texto | Opcional; único por empresa | PTU, M9 |
| CHECADOR_ID | Texto (uno por dispositivo si difiere) | Obligatorio para importar al M9; único por empresa | M9 |

### 4.2 Relación de trabajo, lugar y condiciones

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| FECHA_INICIO | Fecha | Obligatoria; vacía por omisión | Todos |
| TIPO_RELACION | Tiempo indeterminado · Obra determinada · Tiempo determinado · Temporada | Obligatoria | PAQ, PTU, M4, M5 |
| CAUSA_TEMPORALIDAD, CAUSA_TIPO, CAUSA_OBRA, OBRA_DESCRIPCION, FECHA_TERMINO, PERSONA_SUSTITUIDA_PUESTO, TEMPORADA_PERIODOS, TEMPORADA_AVISO_DIAS ⚑ (eliminada el 21/12/2026: ya no se pide en el alta; los contratos firmados conservan su texto) | Varios | Según TIPO_RELACION (PAQ) | PAQ, M4 |
| PRUEBA_OPCION | No aplica · Periodo de prueba · Capacitación inicial | No se repite con la misma persona | PAQ, M4, CYA |
| CAPINICIAL_PROGRAMA_ARCHIVO (06/12/2026) | Archivo | Solo con PRUEBA_OPCION = Capacitación inicial y sin Axia CYA: el programa de la capacitación inicial que entrega la Empresa | PAQ, M4 |
| PERFIL_MODALIDAD | Perfil de puesto · Lista de actividades | Precarga de la empresa | PAQ |
| ACTIVIDADES_PRINCIPALES | Lista | 5 a 10; obligatoria con Lista de actividades | PAQ |
| CT_DOMICILIO ⚑ | Selección del catálogo de centros | Centro de adscripción de la persona; obligatorio siempre, también con REPSE_LUGAR_TIPO = Cliente (se propone CLIENTE_INSTALACION_CENTRO). Lo usan el RIT, sus constancias y el registro patronal | PAQ, RIT, todos (centro de la persona) |
| CT_AMBITO, CT_OTROS ⚑ | Selección de centros | — | PAQ, M5 |
| REPSE_APLICA | Sí/No | P7: «¿Es trabajador REPSE?»; visible solo con REPSE_EMPRESA = Sí. Activa el módulo R, el oficio de asignación (con Cliente) y la fila REPSE del Anexo 3 | PAQ, M5 |
| REPSE_LUGAR_TIPO | Empresa · Cliente | Empresa; Cliente solo con instalaciones en el catálogo | PAQ, M5 |
| ASIGNACION_INICIO | Fecha | También con lugar Empresa (21/12/2026) | PAQ, M5, Axia REPSE |
| SALARIO_PERSONA | Moneda | Precarga de PUESTO_SALARIO_BASE; ≥ mínimo de CENTRO_ZONA_SM del centro de la persona (con REPSE_LUGAR_TIPO = Cliente, de CLIENTE_INSTALACION_ZONA_SM); menor que el vigente solo por MOD-1 | Todos |
| FORMA_PAGO | Efectivo · Depósito o transferencia | Obligatoria | PAQ |
| BANCO, CLABE | Texto | Obligatorias si no es efectivo; CLABE de 18 dígitos | PAQ |
| TELETRABAJO | Sí/No | «¿Trabaja días en casa?» | PAQ, M5 |
| TELE_DIAS | Selección de días | Dentro de los días laborados | PAQ, M5, M9 |
| TELE_DOMICILIO_IGUAL / TELE_DOMICILIO | Casilla / texto | — | PAQ |
| TELE_FECHA_INICIO (09/12/2026) | Fecha | Con NOM-037 activa, no anterior a la fecha en que NOM037_PUEDE_INICIAR = Sí; nunca bloquea el alta ni la firma | PAQ (M-T.1), M5, NOM-037 |
| TELE_T2_ARCHIVO (09/12/2026) | Archivo | Anexo T2 cuando la empresa no tiene Axia NOMs | PAQ |
| T1_SILLA_NEGATIVA / T1_SILLA_NEGATIVA_MOTIVOS (09/12/2026) | Sí/No / texto | Negativa firmada a la silla de trabajo; si falta silla y negativa, aviso a RH sin bloqueo | PAQ (Anexo T1), NOM-037 |
| TELE_ORIGEN, TELE_SOLICITUD_FECHA, TELE_AUTORIZACION_ORGANO, TELE_AUTORIZACION_FECHA, TELE_ADAPTACION ⚑, TELE_ADAPTACION_DIAS ⚑ | Varios | Módulo T | PAQ, M5 |
| HIBRIDO_ORIGEN | Solicitud de la Persona Trabajadora · Decisión de la Empresa | — | PAQ, M5 |

### 4.3 Firma, herramientas y entregas

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| FIRMA_MODALIDAD | Autógrafa · Electrónica | Una sola vez para el contrato y el kit | Todos |
| TIPO_FIRMA | FES · e.firma | Solo con Electrónica; FES | PAQ, FIR |
| MEDIO_IDENTIFICACION | Presencial · INE y video de aceptación · e.firma · Remota sin verificación | Obligatoria con Electrónica | PAQ, FIR |
| BIOMETRICO_FIRMA_CONSENT | Sí/No con fecha, hora y versión del texto | La otorga la persona en la Plataforma; solo en la contratación | PAQ, FIR |
| BIOMETRICO_JORNADA_CONSENT | Sí/No con fecha y hora | La otorga la persona en la casilla del aviso; solo se pide con REGISTRO_BIOMETRICO = Sí | PAQ, M9 |
| FECHA_FIRMA / LUGAR_FIRMA | Fecha / texto | LUGAR_FIRMA: municipio del centro por omisión | Todos |
| INTRANET | Sí/No | Obligatoria | PAQ |
| CORREO_INSTITUCIONAL | Correo | Dominio de la empresa; obligatoria con INTRANET = Sí | PAQ, M4 |
| EQUIPO_DESCRIPCION | Tabla: descripción, marca y modelo, serie o identificador, estado, valor de reposición; (09/12/2026) tipo de bien: TIC · Mobiliario · Uniforme · Vehículo · Tarjeta para viáticos (estos tres, desde el 23/12/2026) · Otro, que no se imprime | Una fila por bien. **21/12/2026:** agrega la columna «Para uso en casa» (Sí/No, No por omisión; solo con DIAS_EN_CASA_ACTIVO = Sí) | PAQ, RIT (FD-5), M4 |
| BENEFICIARIOS | Tabla | Hasta 4; suman 100 | PAQ, M4 |
| BENEF_CONFIRMACION_FECHA | Fecha | La actualiza ACT-1 | M4, M5, PER |
| AVISO_ENTREGA, DOCUMENTOS_ENTREGA, DOCUMENTOS_ENTREGADOS, RIT_ENTREGA, CLIENTE_LINEAMIENTOS_ENTREGA ⚑ | Texto (fecha y medio) | Anexo 3 | PAQ |

### 4.4 Créditos, pensión y datos protegidos

| Variable | Tipo | Validación u omisión | La usan |
|---|---|---|---|
| INFONAVIT_CREDITO | Sí/No | Opcional | PAQ, M4, M9 |
| INFONAVIT_DESCUENTO_TIPO ⚑ | Porcentaje · Cuota fija (pesos) · Factor de descuento (veces UMI) (21/12/2026; sustituye a «Veces salario mínimo», procedimiento del IMSS 1A14-003-010) | Con crédito. Migración: un alta con el valor anterior queda «Por confirmar» y RH la vuelve a capturar antes del siguiente cálculo; no hay conversión automática porque las unidades no son equivalentes. Hoy no hay clientes reales | PAQ, M4, M9 |
| INFONAVIT_DESCUENTO_VALOR | Número | Con crédito | PAQ, M4, M9 |
| FONACOT_CREDITO | Sí/No | Opcional | PAQ, M4, M8, M9 |
| FONACOT_DESCUENTO_MONTO | Moneda mensual | Valor esperado; prevalece la cédula | PAQ, M4, M8, M9 |
| PENSION_ALIMENTICIA | Sí/No | Opcional | M4, PTU, M9 |
| PENSION_AUTORIDAD, PENSION_EXPEDIENTE | Texto | Obligatorias con PENSION_ALIMENTICIA = Sí | M4 |
| PENSION_PORCENTAJE | Porcentaje | De la resolución | M4, PTU, M9 |
| PENSION_INCLUYE_PTU / PENSION_BASE_PTU | Sí/No / Bruta · Neta de ISR | Sin dato, la PTU no calcula pensión | PTU |
| EMBARAZO_INFORMADO_FECHA | Fecha | Expediente; la captura RH; nunca se imprime; deja de usarse con C3 | M4, M5 |

---

## 5. Tablas globales (las administra AEXIS; vigencia y aprobación humana)

| Tabla | Contenido | La usan |
|---|---|---|
| Parámetros fiscales y de seguridad social (UMA, TARIFA_ISR_96, SUBSIDIO_EMPLEO, CUOTAS_IMSS, EXENCIONES_93) y REF_EXENCION | M4, 5.3 | M4, PTU |
| SALARIO_MINIMO | Año, zona, monto | Todos los que validan salario; M4 |
| SALARIO_MINIMO_PROFESIONAL (07/12/2026) | Año, número, oficio, monto en la Zona Libre de la Frontera Norte y monto en la zona del salario mínimo general, con vigencia y aprobación; carga 2027 en `axia-rh/especificaciones/parametros/salarios-minimos-2027.md` | PAQ, M5 (con PUESTO_OFICIO_CONASAMI) |
| JORNADA_MAXIMA / TE_LIMITES | Máximos por año y límites del tiempo extra | M9, catálogo de jornadas, RIT; autodiagnóstico RH y CYA (JORNADA_MAXIMA_ANIO) |
| VIATICOS_LIMITES_FISCALES (22/12/2026) | Límites de deducción y exención de viáticos, por concepto (alimentos, hospedaje, renta de automóvil y demás), en el país y en el extranjero, con fuente: LISR, arts. 27, fr. III, y 28, fr. V; Reglamento, arts. 58 y 152. Como toda tabla global, la edita y la aprueba Administración AEXIS (reglas 4.17). Solo avisa; no bloquea | Axia Compliance (COMP-VT y COMP-VC) |
| UMBRAL_CMPCA_PERSONAS (22/12/2026) | Entero con vigencia; 50, comparación «mayor que» (LFT, art. 153-E): desde cuántas personas es obligatoria la comisión mixta de capacitación. Es la misma cifra que el umbral de autentificación de CAPACITACION_PLAZOS, que la lee de aquí: se captura una sola vez | Autodiagnóstico RH y CYA; CYA |
| PARAMETROS_LEGALES_VACACIONES / PARAMETROS_LEGALES_PERMISOS | Días, plazos y duraciones | VAC, PER |
| PORCENTAJE_PTU / PTU_COMPUTA / AGUINALDO_COMPUTA | Porcentaje vigente (PORCENTAJE_PTU se carga aprobado en 10 %, DOF 18-09-2020; kit de PTU, Anexo B) y tablas gemelas de días computables | PTU, VAC, PER |
| FONACOT_PLAZOS / FONACOT_CALENDARIO / PAGO_CLAVES_SAT | Plazos del convenio, calendario de cédulas, claves de percepción | M8, M4, M6, M9 |
| PERMISO_LEY_* | Filas fijas de la tabla I del RIT | RIT, PER |
| Calendario de días inhábiles | Fines de semana y días de descanso obligatorio (global, con el nombre de cada día, las fechas móviles calculadas por año y el día de la jornada electoral que fijen las autoridades) más los días de descanso que marque la empresa. (07/12/2026) Lleva además, por separado, los días inhábiles de la autoridad del trabajo (STPS y autoridades locales, según el centro), que no siempre coinciden con los de la Empresa; los plazos ante la autoridad usan esos | Todos los plazos en días hábiles; calendario de vacaciones y permisos (03/12/2026); CYA (plazos ante la autoridad) |
| NOM037_CANALIZACION_BASE (09/12/2026) | Tabla de plataforma con vigencia de lugares a los que se canaliza a una persona en situación de violencia familiar (nombre, número, cómo acudir). Carga inicial: «Emergencias, 911» y «Línea de las Mujeres, 079 opción 1». Se edita en el editor de tablas globales (reglas generales, 4.17) | NOM-037 |
| LFT_LACTANCIA (09/12/2026) | Cifras con vigencia de los periodos de lactancia (LFT, art. 170, fr. IV): LFT_LACTANCIA_MESES (6), LFT_LACTANCIA_REPOSOS (2), LFT_LACTANCIA_REPOSO_MINUTOS (30) y LFT_LACTANCIA_REDUCCION_HORAS (1) | NOM-037; Axia RH si las usa |
| TABLA_CONSERVACION (07/12/2026) | Tabla única de conservación con vigencia: por tipo de documento o dato, plazo y unidad, evento de inicio (también calculado, como el cierre fiscal, que desde el 27/12/2026 se calcula como dice PAGO_CONSERVACION_ANIOS), piso mínimo (por ejemplo, nunca antes de un año después de BAJA_FECHA), remisión a otra fila, fuente, variable de la línea si existe (PAGO_CONSERVACION_ANIOS, CONSERVACION_CSH, NOM035_CONSERVACION_ANOS, CMPCA_ANIOS_CONSERVACION, etc., que no cambian), quién conserva y acción al cumplirse. La llenan las líneas; las evidencias siguen al documento | Todas; bitácora y conservación v1.0 |
| CAPACITACION_PLAZOS (06/12/2026) | Tabla normativa de capacitación con vigencia: (07/12/2026) plazo para observaciones y pruebas después de una visita de inspección (5 días hábiles de la autoridad); fecha del formato DC-2 publicado en el DOF; plazo del primer plan y del centro nuevo (60 días hábiles); tope de vigencia del plan (24 meses); topes del art. 39-B; plazo de entrega de la DC-3 (20 días hábiles); plazo del aviso de la lista de constancias (60 días hábiles); umbral de autentificación por la Comisión (más de 50 personas) | CYA |
| SIRCE_CATALOGOS (06/12/2026) | Plantilla de carga del SIRCE vigente y sus catálogos (entidades, municipios, ocupaciones, niveles de estudio, documentos probatorios, instituciones, áreas temáticas, modalidades, objetivos, tipos de agente, normas de competencia), cargados de «Manuales y Ayuda» del SIRCE con versión | CYA, organigrama (PUESTO_OCUPACION_SIRCE), alta (escolaridad) |
| ARCO_PLAZOS (06/12/2026) | Plazos de respuesta y de entrega de las solicitudes de derechos de los titulares, con vigencia (hoy 20 y 15 días **hábiles**, ampliables una sola vez por un periodo igual; LFPDPPP, arts. 2, fr. VIII, 31 y 32; cotejado el 23/12/2026). La leen también las solicitudes que llegan por el canal (13.20) | Plataforma |
| DNC_TEMAS_SENSIBLES / DNC_BANCO_OPCIONES (06/12/2026) | Catálogos de plataforma con versión: lista de palabras de temas sensibles (aviso al guardar preguntas de RH, sin bloquear) y banco de valores y de opciones incorrectas para las preguntas de comprobación | CYA (DNC) |

---

## 6. Calculadas o de evento que leen varios módulos

| Variable | Qué es | Dueño | La leen |
|---|---|---|---|
| SALARIO_PERSONA_LETRA | «… pesos NN/100 M.N.» | PAQ / M5 | PAQ, M5 |
| DIA_PAGO | Texto por persona, de PERIODICIDAD y DIA_PAGO_SEMANAL o DIAS_PAGO_QUINCENAL | PAQ | PAQ |
| PERIODICIDADES_PAGO_EMPRESA / DIAS_PAGO_RESUMEN | Periodicidades usadas por los puestos | RIT | RIT, PER |
| TELETRABAJO_ACTIVO / HIBRIDO_ACTIVO / DIAS_EN_CASA_ACTIVO / PORC_TIEMPO_DOMICILIO | Modalidad calculada. **PORC_TIEMPO_DOMICILIO (25/12/2026):** por horas: horas de jornada de los días TELE_DIAS ÷ HORAS_SEMANA × 100, con el horario de cada día; sin ajuste manual; se compara con 40 sin redondear (mayor de 40, TELETRABAJO_ACTIVO; mayor de 0 y hasta 40, HIBRIDO_ACTIVO; nunca ambos); se imprime con un decimal, o sin decimales si es entero | PAQ | PAQ, M5, M9, RIT |
| PLANTILLA_NUM | Función por fecha de corte: personas con relación de trabajo vigente (FECHA_INICIO igual o anterior y sin BAJA_FECHA anterior), incluidas las suspendidas | Sistema | RIT, CYA, NOM (TRAMO504), Axia Compliance |
| CENTRO_PLANTILLA_NUM | El mismo conteo por centro del catálogo y por instalación del cliente REPSE, según el lugar de prestación titular de PERSONA_CENTRO_HISTORIAL a la fecha de corte (el RIT cuenta por centro de adscripción) | Sistema | NOM (TRAMO030 y plantilla de la NOM-035); módulo 9 (fecha del registro electrónico por centro, 22/12/2026); Axia Compliance (CMP-RJ-07); CYA (RJ-1) |
| REGISTRO_ELECTRONICO_RECOMENDADO_FECHA (22/12/2026) | Fecha de la etapa del registro electrónico de la jornada que corresponde a PLANTILLA_NUM, según la tabla del módulo 9 (sección 13); vacía con 10 personas o menos. Es recomendación: no bloquea ni se captura (módulo 9 v1.5, 16, punto 7) | Calculada, Empresa | Módulo 9; Axia Compliance (CMP-RJ-07) |
| SALARIO_SINDICALIZADO_MAX (22/12/2026; sustituye a SINDICALIZADO, eliminada) | Evento, por ejercicio de PTU: salario diario más alto entre el personal sindicalizado, en moneda, o «No hubo personas sindicalizadas». Solo con SINDICATO = Sí; obligatoria para calcular. Se pide cada año; no se guarda como dato fijo de la Empresa | Captura, por ejercicio (Axia RH) | Kit de PTU v1.6 (SALARIO_REFERENCIA) |
| PERSONA_CENTRO_HISTORIAL | Por persona: fecha de efectos, centro de adscripción y lugar de prestación (instalación del cliente, si aplica) de origen y de destino, tipo (Alta · Cambio · Reasignación temporal · Baja) y documento de origen | Alta, M5 y M4 | NOM, M9, RIT, CYA, todos |
| RIT_ESTADO / RIT_DEPOSITADO / RIT_FECHA_DEPOSITO | Estado del RIT | RIT | PAQ, PER, NOM |
| RIT_MODELO_VERSION / RIT_BIPEDESTACION_DEPOSITADO / HAY_BIPEDESTACION (03/12/2026) | Versión del modelo de cada versión del RIT; Sí si la vigente está depositada con el art. 54 y el Anexo D (modelo 1.9 o posterior); Sí si algún puesto activo se trabaja de pie | RIT | NOM (ficha de trabajo de pie), Axia Compliance (RIT_MODELO_VERSION, 23/12/2026) |
| Versión de condiciones de la persona | PUESTO, PERFIL, JORNADA y PRESTACIONES vigentes de la persona | M5 | Todos |
| BAJA_FECHA / BAJA_MOTIVO | Baja | M4 | Todos |
| SITUACION_PROTEGIDA / SITUACION_PROTEGIDA_TIPO | Situación protegida | PER | M4, M5 |
| Estado de cada falta (Por confirmar · Confirmada) | Ausencias sin evento | M9 vía PER | PER, VAC, PTU |
| FIRMA_SELLO_TRAB / FIRMA_SELLO_EMPRESA / FIRMA_EMPRESA_NOMBRE / FIRMA_EMPRESA_CARGO | Sello y firmante | FIR | Todos los documentos con firma electrónica |
| CFDI_REGISTRADO / UUID_CFDI | Evidencia del pago | M6 | PTU |
| D4_REUBICACION / D4_REUBICACION_FIN | Reubicación en D4 | M5 | PER, VAC, PTU |
| INCAPACIDAD_PARCIAL / INCAPACIDAD_PARCIAL_FECHA | Al cerrar C2 | PER | M5 |
| RT_RESULTADO / RT_RESULTADO_FECHA (05/12/2026) | Al cerrar C2: Sin incapacidad permanente · Incapacidad permanente parcial · Incapacidad permanente total · Defunción | PER | M5, NOM (recorrido extraordinario, NOM-019) |
| PERSONA_CLASIFICACION_HISTORIAL (05/12/2026) | Por persona: fecha de efectos y clasificación (Base · Confianza) de origen y destino, por cambio de puesto (MOD-1 o MOD-2) o por cambio del atributo del puesto en el organigrama | Alta, M5, organigrama | NOM (sustitución de representantes obreros), comisiones |
| ACCIDENTE_TIPO (07/12/2026) | Evento C2 con INC-1: En el trabajo · En trayecto; sin valor por omisión | PER | PER, CYA (DNC) |
| CONTRATO_FIRMADO (07/12/2026) | Por persona: Sí cuando el contrato vigente está firmado por ambas partes o marcado como firmado | PAQ | PAQ, CYA (expediente para inspección) |
| CL_CAPACITACION (07/12/2026) | Identificador de la cláusula de capacitación del contrato, para citarla | PAQ | CYA |
| PERIODO_FIN (06/12/2026, en el diccionario) | Último día del periodo de prueba o de capacitación inicial de la persona | PAQ / M4 | M4, CYA (F-2, GC, PPC-3) |
| TERMINACION_FIRMA_FECHA (06/12/2026) | Fecha de firma de la terminación al vencer el periodo | M4 | CYA (orden del F-2) |
| EVAL_RESULTADO, EVAL_ORIGEN, EVAL_FECHA, EVAL_RESUMEN (06/12/2026) | Registro único de la evaluación del periodo entre Axia CYA y el módulo 4: Acredita · No acredita · Sin evaluación; origen Axia CYA · Módulo 4; fecha y resumen | CYA o M4, según EVAL_ORIGEN | M4, CYA |
| CAPACITACION_RESUMEN (06/12/2026) | Programa, fechas y horas de la capacitación inicial impartida | CYA (o M4 sin Axia CYA) | M4 |
| CAPACITACION_EVIDENCIA (06/12/2026, en el diccionario) | Referencia al expediente de la capacitación inicial (EXPEDIENTE_CAPACITACION de Axia CYA) | CYA | M4 |
| FD3_DESCUENTO_PROCEDE, FD3_SIN_DESCUENTO_CAUSA, FD3_AUTORIZACION_DOC (09/12/2026) | Calculadas del FD-3: si procede el descuento por el bien dañado; causa por la que no procede (sin valor de reposición, sin autorización firmada, equipo desechable); documento de la autorización («la carta responsiva» o «el registro de entrega del equipo de protección») | Axia RH (RIT, cambio 12) | RIT (FD-3) |
| BAJA_CANCELACION, BAJA_IMSS_PRESENTADA, BAJA_DIAS_CLASIFICACION (09/12/2026) | Evento del módulo 4: cancelación de una baja (usuario, fecha y hora, motivo; solo sin documentos firmados ni pago del finiquito); si la baja ya se presentó ante el IMSS (Sí/No, sin valor por omisión); clasificación de cada día entre la baja y la cancelación (Laborado · No laborado por la baja · Falta por confirmar). La cancelación anula con su folio los documentos sin firmar (reglas generales, 1.11) y regresa el expediente al acceso anterior (usuarios, 8.5 bis) | Axia RH (módulo 4) | M4, M6, Axia NOMs, Axia CYA |
| TELE_FECHA_REGRESO, TELE_DOMICILIO_NUEVO (09/12/2026) | Evento del módulo 5: fecha de regreso de la modalidad de teletrabajo; nuevo lugar de teletrabajo (MOD-1, cambio definitivo) | Axia RH (módulo 5) | M5, NOM-037 |
| RT_LUGAR_TIPO, RT_AVISA (09/12/2026) | Evento del INC-1: tipo de lugar del accidente (con «Lugar de teletrabajo» precarga TELE_DOMICILIO y avisa a la comisión); quién avisó (si fue un familiar, RH captura en nombre de la persona) | Axia RH (permisos y licencias) | PER, NOM-037, NOM-019 |
| NOM035_POLITICA_PUBLICADA (09/12/2026) | Calculada: Sí si la política de prevención de riesgos psicosociales (NOM035-PO) del centro está publicada **o**, desde el 27/12/2026, si COMP-PO-035 está Publicada, tenga o no Axia NOMs la Empresa; activa su fila en el Anexo 3 y su publicación en el portal con acuse de lectura | Axia NOMs | PAQ (Anexo 3), NOM-035 |
| EXP_ORIGEN, EXP_FOLIO_CANAL, EXP_FECHA_RECEPCION_CANAL, EXP_RUTA_PROTOCOLO, EXP_PROTOCOLO_AVISO_FECHA, EXP_PROTOCOLO_AUDIENCIA_FECHA (13/12/2026) | Calculadas del expediente disciplinario cuando nace del canal: origen, folio y fecha de recepción del canal, si siguió la ruta del protocolo y sus fechas de aviso y audiencia, tomadas del informe de AEXIS. EXP_ORIGEN admite además «Registro de vehículos», «Código de vestimenta» y «Gastos de viaje» (23/12/2026). Prefijo EXP_ compartido (EXP_FOLIO es del RIT) | Axia RH (RIT, cambio 13) | RIT, M4 |
| EXP_PROTOCOLO_ACTA_CIERRE_FECHA (14/12/2026) | Calculada del expediente disciplinario que nace del canal por la ruta del protocolo: fecha del acta de cierre (COMPLIANCE_ACTA_CIERRE_FECHA) | Axia Compliance (canal) | RIT (art. 85 y FD-3) |
| TELETRABAJO_EMPRESA (19/12/2026) | Calculada: Sí cuando al menos una persona con relación vigente tiene TELETRABAJO_ACTIVO = Sí | Axia Plataforma (lee Axia RH) | COMP-TI de Axia Compliance |
| PLANTILLA_CENTRO_ADSCRIPCION (19/12/2026; precisada el mismo día con la regla de Axia NOMs, C38) | Calculada, por centro propio del catálogo y fecha de corte: CENTRO_PLANTILLA_NUM del centro (personas con relación vigente, **suspendidas incluidas**, cuyo lugar de prestación titular es ese centro) **más** las personas adscritas al centro (CT_DOMICILIO) que prestan servicios en una instalación de cliente. Así no cambia el tramo que decidió el usuario (N3.1). Es distinta de CENTRO_PLANTILLA_NUM, que no suma a las de instalaciones de clientes | Axia Plataforma (regla de Axia NOMs) | NOM-035 (NOM035_TRAMO), NOM-019 (CSH_PLANTILLA_CENTRO), NOM-030 (TRAMO030) |
| RIT_VENTANA_REGISTRO (definición final, 19/12/2026, Axia RH) | Sistema, Sí/No con historial por fecha y los minutos impresos en la versión depositada: Sí desde la fecha de depósito de la versión vigente del RIT cuando imprime el párrafo de la ventana del art. 9 (COMPLIANCE_RJ_VENTANA_MIN > 0); No en otro caso. Con Sí, Axia Compliance bloquea COMPLIANCE_RJ_VENTANA_MIN hasta una versión nueva del RIT | Axia RH | Módulo 9, COMP-RJ |
| REGISTRO_JORNADA_EXENTO (definición final, 19/12/2026, Axia RH) | Alta o ficha, Sí/No con fecha de efectos e historial; No por omisión; solo se muestra con Axia Compliance activa y puesto con CLASIFICACION = Confianza o PUESTO_MANDO = Sí; efectos desde la firma de COMP-RX; nunca retroactiva | Axia RH | Módulo 9, COMP-RJ |
| PUESTO_EXPUESTO_INTEGRIDAD y PUESTOS_EXPUESTOS_INTEGRIDAD (definición final, 19/12/2026, Axia RH) | Organigrama, por puesto, Sí/No: solo con Axia Compliance activa; sin valor por omisión (sin valor cuenta como No, con aviso en la implantación); la plataforma sugiere sin marcar; historial con fecha y usuario. La segunda, calculada por empresa: lista alfabética de los puestos con Sí vigente | Axia RH | COMP-AN, COMP-DI |
| EXP_TIPO, EXP_CONDUCTAS_CATALOGO, EXP_NIVEL, EXP_TENTATIVA, EXP_FECHA_HECHOS, EXP_HORA_HECHOS, EXP_LUGAR_HECHOS, EXP_REPORTA, EXP_FECHA_CONOCIMIENTO_JEFATURA, EXP_FECHA_AVISO_COMITE, EXP_FECHA_LIMITE_NOTIFICACION, EXP_EVIDENCIA_LISTA, EXP_LUGAR_CONSULTA, EXP_POSIBLE_RESCISION, EXP_MEDIDA_* (19/12/2026) | Evento, por expediente disciplinario. Tipo y validación: especificación del RIT v1.9, 8.3. Con origen «Canal de denuncias», la fecha base del plazo es la más antigua entre EXP_FECHA_RECEPCION_CANAL y EXP_FECHA_CONOCIMIENTO_JEFATURA (RIT, 8.4). EXP_FECHA_AVISO_COMITE no se pide con ese origen ni, desde el 27/12/2026, en una falta leve con reincidencia. **EXP_FECHA_CONOCIMIENTO no existe** | Axia RH | RIT, FD-1 a FD-6, Axia Compliance |
| FD1_ a FD6_, FR1_ y FR2_ (incluida FD4_FECHA, fecha de la conversación de la falta leve), COMITE_ASISTENTES, COMITE_INTEGRANTE_NOMBRE y COMITE_INTEGRANTE_2_NOMBRE (19/12/2026) | Evento, por formato (especificación del RIT v1.9, 8.3). Los del Comité se eligen de COMITE_INTEGRANTES: al menos 2, ninguno relacionado con los hechos | Axia RH | RIT, Axia Compliance (Comité) |
| TE_ORDEN (19/12/2026) | Evento: persona, fecha, horas autorizadas, tipo (Extraordinaria · Siniestro), motivo, autorizador, fecha y hora de captura; la captura posterior al inicio se marca «Sin orden previa» (módulo 9 v1.1); momento (23/12/2026): Antes de la entrada · Después de la salida | Axia RH | Módulo 9, Axia Compliance |
| ROL_PERIODO (19/12/2026) | Evento: archivo opcional con persona, fecha y turno o descanso; prevalece sobre el turno base (módulo 9 v1.1) | Axia RH | Módulo 9, Axia Compliance |
| COMISIONES_ELECCION, COMISIONES_ELECCION_TEXTO, NUM_COMISIONES_ELECCION, COMISION_ELECCION (14/12/2026) | Evento de la jornada de elección (kit de PTU, D-01 y D-02): comisiones que se votan (selección múltiple: Participación de los Trabajadores en las Utilidades · Capacitación, Adiestramiento y Productividad · Reglamento Interior de Trabajo · Cuadro General de Antigüedades (21/12/2026); al menos una; solo sin sindicato y con DESIGNACION_OBRERA = Elección), su texto y número, y la fila de cómputo y de personas electas de cada comisión. VOTOS_NULOS es uno por comisión | Axia RH (kit de PTU) | PTU (D-01, D-02, D-03), CYA (acta de integración), RIT (6.9) |
| FD6_* y PR_ACTA_* (13/12/2026) | Prefijos de Axia RH: formato FD-6 (medida preventiva) y acta de acuerdo del protocolo con la Comisión del RIT | Axia RH (RIT, cambio 13) | RIT |
| LUGAR_TIPO (09/12/2026) | Calculada, por lugar de trabajo: Centro propio (catálogo de centros) · Instalación de cliente (catálogo CLIENTE_INSTALACION_*). En una instalación de cliente aplican solo las obligaciones de la Empresa respecto de su propio personal, que cuenta por su lugar de prestación titular (PERSONA_CENTRO_HISTORIAL) | Plataforma (decisión del usuario del 09/12/2026, N3.1) | Axia NOMs, Axia CYA, USUARIO_CENTROS |
| RE_AUTORIZA_DESCUENTO (07/12/2026) | Evento del registro de entrega de equipo NOM017-RE: Sí/No, sin valor por omisión. Con Sí, la Persona Trabajadora firmó por separado el bloque «Autorización de descuento» (firma, Nota de Cerebro del 07/12/2026); si no lo firma, el registro se cierra con No | NOM-017 (Axia NOMs) | NOM-017; Axia RH (descuento por equipo de protección) |
| F2_EMITIDA, F2_FECHA, F2_SENTIDO, F2_SOLICITUD_FECHA (06/12/2026) | Opinión de la Comisión sobre el periodo de prueba o la capacitación inicial: emitida (Sí/No), fecha, sentido (Favorable · Desfavorable · Sin acuerdo) y fecha de la solicitud | CYA | M4 |
| INICIO_PLAN, FIN_PLAN, ETAPA_ACTUAL, TOTAL_ETAPAS, PLAN_VIGENTE, VIGENCIA_PLAN, FECHA_LIMITE_PLAN (06/12/2026) | Datos del plan de capacitación vigente: inicio, fin, etapa actual y total de etapas; PLAN_VIGENTE es Sí cuando PPC_ESTADO = Vigente; VIGENCIA_PLAN es el periodo de INICIO_PLAN a FIN_PLAN; FECHA_LIMITE_PLAN es PPC_FECHA_LIMITE_PRIMER para el primer plan y, después, la fecha límite del siguiente | CYA (planes y programas) | CYA (comisión, constancias y SIRCE) |


### 6.1 Variables de Axia RH registradas por encargo (19 y 21/12/2026)

Tipo, validación y lo que activan: la especificación de Axia RH que se cita, que manda.

| Tema | Nombres | Fuente |
|---|---|---|
| Sustitución patronal (MOD-6) | Evento de empresa que solo abren Consultoría o el Administrador: SUST_ROL (Sustituida · Sustituta), SUST_FECHA, SUST_ALCANCE (Empresa · Establecimiento), SUST_CENTROS (obligatoria con Establecimiento), SUST_OTRO_RAZON_SOCIAL, SUST_OTRO_RFC (12 o 13 caracteres), SUST_OTRO_REG_PATRONAL, SUST_OTRO_REP_NOMBRE, SUST_OTRO_REP_CARACTER, SUST_BIENES_CONFIRMACION (sin Sí, bloqueo), SUST_BIENES_SOPORTE; derivadas: SUST_SUSTITUIDO_RAZON_SOCIAL, SUST_SUSTITUTO_RAZON_SOCIAL, SUST_SUSTITUTO_RFC, SUST_SUSTITUTO_REG_PATRONAL; por persona, sistema: SUST_AVISO_FECHA y SUST_SOLIDARIA_FIN (SUST_AVISO_FECHA + 6 meses) | Maestro del módulo 5, 10 y 11 |
| Cuadro general de antigüedades (LFT, art. 158; prefijo CGA_, reservado) | **Empresa:** CGA_MES_ACTUALIZACION (mes; enero), CGA_DIAS_OBJECION (días hábiles; 10, mayor que 0), CGA_DIAS_RESOLUCION (días hábiles; 15, mayor que 0), CGA_LUGARES_PUBLICACION (texto; el portal y el lugar visible del centro). **Alta o ficha:** ANTIGUEDAD_FECHA_RECONOCIDA (fecha; se precarga con FECHA_INICIO y no puede ser posterior; cambiarla exige motivo y documento, con bitácora; no cambia por sí sola vacaciones ni finiquito). **Evento:** ANTIGUEDAD_REVISADA (Sí/No por persona marcada; obligatoria para generar CGA-2); CGA_LUGAR, CGA_FECHA_ACTA, CGA_HORA, CGA_REP_EMPRESA_NOMBRE y _CARACTER, CGA_REP_TRABAJADORES_NOMBRE y _CARACTER, CGA_FECHA_CORTE, CGA_FECHA_PUBLICACION; CGA_OBJ_FOLIO, _FECHA, _FECHA_RESOLUCION, _FECHA_ENTREGA, _TEXTO, _DOCUMENTOS, _RESULTADO (Procedente · Improcedente · Sin acuerdo), _CORRECCION, _RAZONES y _POSTURAS. **Sistema:** CGA_VERSION, CGA_VERSION_ANTERIOR, CGA_AJUSTADO, CGA_CATEGORIA, CGA_ANTIGUEDAD_TEXTO, CGA_FECHA_CATEGORIA, CGA_FECHA_LIMITE_OBJECION | Cuadro general de antigüedades v1.1, 5 |
| Artículos del RIT | REF_ART_n (sistema, número): número final del artículo n tras la renumeración, en la versión vigente del RIT de cada empresa. Ningún número es fijo entre clientes. En uso: 27, 51, 71, 80, 82 y 84 | Especificación del RIT v1.9, 2.2 |
| Registro de jornada y RIT | PUESTO_MANDO (organigrama, Sí/No, No por omisión; Disposición Quinta, fr. XV, DOF 16/12/2026); PLAZO_ACLARACION_STPS_DIAS (parámetro legal con vigencia: 15 días hábiles, Disposición Sexta) | Registro de Axia RH, 19/12/2026 |
| Prueba diaria de alcohol | PUESTO_PRUEBA_DIARIA_ALCOHOL (organigrama, Sí/No, No por omisión; solo con PUESTO_CRITICO_SEGURIDAD = Sí); PUESTOS_PRUEBA_DIARIA_ALCOHOL (sistema, lista); RIT_ALCOHOL_DEPOSITADO (sistema, con la lista impresa en la versión depositada) | Especificación del RIT v1.9, 8.2 |
| Teletrabajo y días en casa | RIT_TELETRABAJO_DEPOSITADO (sistema; la lee Axia NOMs); MOD_DIAS_CASA_RECORDATORIO (folio COMP-HR); MOD_DIAS_CASA_CAUSA (Operación · Falta de condiciones · Petición de la Persona Trabajadora), MOD_DIAS_CASA_CAUSA_TEXTO, MOD_DIAS_CASA_TEMPORAL, MOD_DIAS_CASA_FIN | Módulo 5 v1.6, 12.2 |
| Expediente disciplinario y revisión de falta leve | EXP_REVISION_ESTADO (Sin revisión · Solicitada · Resuelta · Extemporánea); EXP_COMITE_DECLARACIONES; EXP_RECUSACION (con RECUSACION_INTEGRANTE, _CAUSA, _RESULTADO, _RAZONES y _SUSTITUTO); EXP_COMITE_VOTOS; EXP_AUDIENCIA_DISTANCIA; FD3_RAZONES_MEDIDA; EXP_RESCISION_AVISO_FECHA; EXP_REVISION_PETICION_FECHA, EXP_REVISION_EXPUESTO, EXP_REVISION_AUDIENCIA, EXP_REVISION_AUDIENCIA_FECHA, EXP_REVISION_RESOLUCION_FECHA, EXP_REVISION_SENTIDO (Confirma · Sustituye por una menor · Revoca), EXP_REVISION_MEDIDA_SUSTITUTA, EXP_REVISION_RAZONES, EXP_REVISION_NOTIFICACION_FECHA; FD7_FECHA_ENVIO, FD7_NEGATIVA; folio del FD-7 (resolución de la revisión). EXP_ORIGEN agrega «Prueba de alcohol y drogas»; PR_ACTA_TIPO agrega «Designaciones». EXP_PROTOCOLO_ACTA_CIERRE_FECHA ya estaba registrada (sección 6) | Especificación del RIT v1.9, 8.2 |
| Devolución de equipo | DEV_PERFIL_BORRADO_FECHA (de la tarea de Axia Compliance; acta de devolución) | Paquete, cambio 30 |
| Prestaciones fijas | PRESTACIONES_FIJAS (organigrama, por puesto; tabla: concepto, importe mayor que 0 y periodicidad Diario · Semanal · Quincenal · Mensual; opcional; versionada con PRESTACIONES_VERSION; no se imprime); SALARIO_BASE_PRESTACIONES (sistema, moneda diaria: SALARIO_PERSONA más el importe diario de cada renglón, entre 1, 7, 15 o 30); VAC_SALARIO_BASE y AGUINALDO_SALARIO_BASE toman SALARIO_BASE_PRESTACIONES (decisión del usuario del 21/12/2026; jurisprudencia, registro 173974) | Vacaciones y aguinaldo, 8, 10.2 y 14 |
| Carta responsiva y Anexo A | HERRAMIENTAS_SUSPENDIDAS (evento, Sí/No; se captura al emitir el LIC-3); HERRAMIENTAS_TEMPORAL (evento; tabla de herramienta o acceso, serie, fechas y estado de entrega y restitución; mínimo una fila; restitución no anterior a la entrega); ANEXO_A_VERSION (sistema, por persona, desde 1); ANEXO_A_FECHA_ANTERIOR (sistema). El Anexo A posterior al alta lo firma por la Empresa la persona de RH designada | Paquete, cambios 32 a 34 |
| Contrato por temporada | TEMPORADA_PERIODOS captura solo los periodos de la temporada que se contrata; quien vuelve otra temporada es reingreso con contrato nuevo | Paquete, cambio 36 |
| Aviso de privacidad para clientes REPSE | Solo con REPSE_APLICA = Sí; no se capturan ni se imprimen: AVISO_CLIENTES_FECHA (por persona), AVISO_CLIENTES_VERSION (empresa), AVISO_CLIENTES_ARCHIVO (empresa y versión; apartados 1 a 9, sin datos de ninguna persona); AVISO_CLIENTES_CONSENT (alta o portal, por persona, Sí/No sin preselección; sin respuesta cuenta como No y no bloquea el alta; fecha, hora y versión con historial; la persona puede cambiarla en el portal). Las lee Axia REPSE (F4 y F6) | Paquete, cambios 38 y 39 |
| Empresa, para Axia REPSE | PATRON_OBJETO_SOCIAL (texto con fecha y archivo del acta o de la última reforma); PATRON_ACTA_DATOS (persona moral; desde el 22/12/2026 se captura por campos: número de escritura, fecha, nombre y número del notario, folio mercantil, y administrador único o presidente del consejo, con su nombre como aparece en el acta, fecha y archivo del acta que lo nombró e historial; el administrador no se imprime en el contrato de servicios; lo usa el archivo del SISUB de Axia REPSE); REP_PODER_DATOS (por representante; persona moral); PATRON_CUENTA_COBRO (banco, titular y CLABE de 18 dígitos con dígito de control; distinta de la de nómina). Con Axia REPSE contratada se preguntan en la entrevista inicial y solo son obligatorias al generar el contrato de servicios | Registro de Axia RH, 21/12/2026 |
| Catálogo de clientes REPSE (solo con Axia REPSE activa) | CLIENTE_TIPO_PERSONA (Moral · Física), CLIENTE_DOMICILIO_FISCAL, CLIENTE_REP_NOMBRE y CLIENTE_REP_CARACTER (persona moral), CLIENTE_CORREO_ENTREGAS, CLIENTE_OBJETO_SOCIAL y CLIENTE_ACTIVIDAD_PREPONDERANTE (con fecha y archivo de la fuente), CLIENTE_ACTA_DATOS y CLIENTE_REP_PODER_DATOS (persona moral), CLIENTE_CURP (persona física), CLIENTE_TELEFONO (10 dígitos), CLIENTE_REGISTRO_PATRONAL (22/12/2026; registro patronal del cliente ante el IMSS, 11 letras y números, opcional; no admite 12345678912, que solo lo pone el archivo del SISUB cuando está vacía) | Registro de Axia RH, 21/12/2026 |
| Asignación por persona | ASIGNACION_CONTRATOS (lista: contrato, actividad, lugar, inicio, fin y origen Oficio · Sin oficio), ASIGNACION_ACTIVIDAD (de las actividades del contrato; obligatoria), ASIGNACION_FIN (no anterior a ASIGNACION_INICIO; vacía mientras siga vigente). Las usa también Axia REPSE (REPSE_INFORMES, REPSE_PAQUETES y REPSE_EXPEDIENTES guardan copia de la asignación leída) | Registro de Axia RH, 21/12/2026 |
| Artículos del RIT que cambian (23/12/2026) | Sistema, por versión del RIT: RIT_ARTICULOS_MODIFICADOS (lista: identificador, número impreso y tipo) y RIT_POLITICA_NOMBRE_ANTERIOR (Sí/No) | Especificación del RIT, 8.2 |
| Entrada recorrida por descanso (23/12/2026) | JORNADA_ENTRADA_RECORRIDA (evento, por persona y fecha): hora de salida de la jornada anterior que se consideró, entrada nueva, comunicación, salida real confirmada, usuarios y estado (Comunicada · Confirmada · Corregida · Anulada). La salida del día no cambia. La lee Axia Compliance (13.12) | Módulo 9 v1.7, 14.2 |
| Descuentos y bienes (23/12/2026) | DESCUENTO_ORIGEN (Reconocimiento FD-5 · Resolución FD-3 · Multa de tránsito reconocida · Gastos de viaje reconocidos); BIEN_IMPORTE_PAGADO (evento, por expediente; moneda con comprobante; solo en vehículos; tope de DESCUENTO_MONTO; se imprime en el FD-5); BIEN_DOCUMENTO (sistema, por expediente: Resguardo · Entrega de vehículo; activa textos del FD-5) | Especificación del RIT v2.5, 4.5, 8.2 y 8.3 |
| Aviso de privacidad (23/12/2026) | AVISO_GPS_FECHA (sistema, por persona; fecha en que recibió el aviso con el texto de localización; no se imprime; vacía, no se activa el GPS del vehículo que se le asigne); AVISO_PRIVACIDAD_PUBLICACION (sistema, por empresa y versión del aviso: versión, fecha en que quedó publicada a todo el personal activo y textos condicionales que incluye —localización, viajes y gastos, ajustes de vestimenta y puertas abiertas—; no se imprime; la lee Axia Compliance) | Paquete, cambios 43 y 46 |
| Expediente disciplinario, RIT v2.8 (23/12/2026) | **Evento, por expediente:** EXP_AUDIENCIA_IMPEDIMENTO (obligatoria si la persona no asistió: Sin causa justificada · Justificada, puede defenderse por escrito o por videollamada · Su salud le impide toda defensa; sin diagnóstico); FD3_MEDIDA_ALTERNA (Amonestación escrita · Suspensión); EXP_RESCISION_DECISION (Rescinde · No rescinde) y EXP_RESCISION_DECISION_FECHA (no se imprimen); EXP_DEFENSA_OFERTA_FECHA y EXP_DEFENSA_LIMITE (se imprimen en el FD-2). **Calculadas, se imprimen en el FD-3:** FD3_MEDIDA_ALTERNA_INICIO y FD3_RESCISION_LIMITE. EXP_COMITE_DECLARACIONES agrega el motivo cuando se asigna a quien nunca se capacitó. COMITE_ASISTENTES se imprime también en el FD-1. El FD-3 lee COMPLIANCE_ACTA_AUDIENCIA | Especificación del RIT v2.8, 4.3, 4.4, 4.8, 4.9 y 8.3 |
| Acta sobre emergencias familiares (23/12/2026) | Evento, por sesión: TF_ACTA_LUGAR, TF_ACTA_FECHA, TF_ACTA_HORA_INICIO, TF_ACTA_HORA_CIERRE, TF_ACTA_ASISTENTES, TF_ACTA_RESULTADO (Acuerdo · Sin acuerdo), TF_ACTA_OBSERVACIONES y TF_ACTA_POSTURAS | Especificación del RIT v2.3, 6.13 y 8.2 |
| Variables de Axia Compliance que lee Axia RH (23/12/2026) | **En textos impresos:** COMPLIANCE_VH_GPS, COMPLIANCE_PA_ACTIVA, COMPLIANCE_VT_ACTIVA, COMPLIANCE_TF_VERSION, COMPLIANCE_IN_VERSION, COMPLIANCE_VS_VERSION y COMPLIANCE_ACTA_AUDIENCIA (13.20). **Sin imprimir:** COMPLIANCE_VC_ESTADO, COMPLIANCE_VH_ROL, COMPLIANCE_VH_PROPIO, COMPLIANCE_VT_ALCANCE, COMPLIANCE_VT_ACUSE_VIGENTE, COMPLIANCE_IN_* (con _INVESTIGADORES y _RH_SUSTITUTO), COMPLIANCE_II_* (con _SIN_MEDIDA y _COMPLEMENTA), COMPLIANCE_PA_RECIBE, COMPLIANCE_PA_ACUSE_VIGENTE, COMPLIANCE_TF_DEBE_FIRMAR, COMPLIANCE_TF_ACUSE_VIGENTE y COMPLIANCE_TS_TIPO (no se muestra a la jefatura ni se exporta). **Un cambio en ellas se avisa antes a Axia RH** | Especificación del RIT v2.6; módulo 9 v1.8; paquete, cambios 43 a 46 |
| Pregunta «¿Ya se consultó?» (23/12/2026) | Plazos ajustables en la configuración de la plataforma: 60 días naturales (turno que el área no usaba) y 30 días (cambio de jornada de dos o más personas del área) | Módulo 9 v1.8, 3.5; módulo 5 v1.8, 3.1 |

---

## 7. Equivalencias (nombre en un documento → nombre canónico)

El motor de plantillas resuelve el nombre de la izquierda al campo de la derecha. Las especificaciones no se reescriben por esto.

| Nombre usado | Dónde | Canónico |
|---|---|---|
| RAZON_SOCIAL | RIT, PTU | PATRON_RAZON_SOCIAL |
| RFC | RIT, PTU | PATRON_RFC |
| DOMICILIO_FISCAL | RIT | PATRON_DOMICILIO |
| ACTIVIDAD_ECONOMICA | RIT | PATRON_ACTIVIDAD |
| NOMBRE_COMERCIAL | RIT | PATRON_NOMBRE_COMERCIAL |
| REGISTRO_PATRONAL | RIT, PTU | CENTRO_REGISTRO_PATRONAL (P1) |
| EMPRESA_TIPO_PERSONA, TIPO_PATRON | PTU, comisiones | PATRON_TIPO_PERSONA |
| REPRESENTANTE_LEGAL, REPRESENTANTE_LEGAL_NOMBRE | PTU, CMR | REP_NOMBRE |
| NOMBRE_PERSONA, PERSONA_NOMBRE | PTU, RIT | TRAB_NOMBRE |
| CURP, PERSONA_CURP | PTU, M9, CMR | TRAB_CURP |
| PERSONA_PUESTO | RIT | PUESTO |
| PERSONA_CENTRO, CENTRO_TRABAJO, CENTRO_TRABAJO_NOMBRE | RIT, PER, VAC | CENTRO_NOMBRE del centro de la persona (CT_DOMICILIO) |
| PERSONA_CORREO | RIT | TRAB_EMAIL |
| NOM035_MEMBRETE_VERSION (05/12/2026) | NOM-035 (Axia NOMs) | DOC_MEMBRETE_VERSION |
| DOMICILIO_CENTRO | PTU | CENTRO_DOMICILIO |
| MUNICIPIO_ESTADO | PTU | CENTRO_MUNICIPIO_ESTADO (derivada) |
| FECHA_BAJA | PTU | BAJA_FECHA |
| BIEN_DESCRIPCION, BIEN_IDENTIFICACION, BIEN_ESTADO_ENTREGA, BIEN_VALOR_REPOSICION | RIT | Columnas de EQUIPO_DESCRIPCION |
| RESGUARDO_FECHA | RIT | FECHA_FIRMA de la carta responsiva |
| TURNO_NOMBRE, TURNO_CENTRO | RIT, M9 | Nombre y centro del turno (JORNADA_ID) |
| TURNO_TIPO_JORNADA | RIT | JORNADA_TIPO |
| TURNO_DIAS_LABORABLES | RIT | DIAS_LABORADOS |
| TURNO_ENTRADA, TURNO_SALIDA | RIT, M9 | Campos de HORARIO |
| TURNO_COMIDA | RIT | DESCANSO_MINUTOS |
| TURNO_DESCANSO_TIPO | RIT | DESCANSO_SEMANAL |
| TURNO_DESCANSO_SEMANAL | RIT | DESCANSO_DIAS |
| TURNO_DIAS_TRABAJO_SEMANA | RIT | DIAS_TRABAJO_SEMANA |
| TURNO_HORAS_SEMANA | RIT | HORAS_SEMANA |
| PUESTOS_CRITICOS_SEGURIDAD, AREAS_RESTRINGIDAS_EMBARAZO_LACTANCIA, AREAS_RESTRINGIDAS_MENORES | RIT (listas calculadas) | Puestos con PUESTO_CRITICO_SEGURIDAD, PUESTO_RIESGO_EMBARAZO_LACTANCIA o PUESTO_VEDADO_MENORES = Sí |
| PRESTACIONES_SUPERIORES | M4 | PRESTACIONES_EXTRA |
| SALARIO_DIARIO | Versiones anteriores (INC-1 ya usa SALARIO_PERSONA desde el 21/11/2026) | SALARIO_PERSONA (en el layout de importación de PTU, SALARIO_DIARIO solo es el nombre de la columna de cotejo) |
| JEFE_INMEDIATO | Versiones anteriores | PERSONA_JEFATURA |
| PRESTACION_SEGURO_VIDA | Versiones anteriores | SEGURO_VIDA |
| TRAB_EMAIL_INSTITUCIONAL | Versiones anteriores | CORREO_INSTITUCIONAL |
| N_REP, NUM_REP_TRAB, NUM_REP_POR_PARTE | Versiones anteriores | NUM_REPRESENTANTES_POR_PARTE |
| CMRIT_INTEGRACION_MODO | Versiones anteriores | DESIGNACION_OBRERA |
| BIOMETRICO_CONSENTIMIENTO | M9 v1.0 | BIOMETRICO_JORNADA_CONSENT |
| FALTAS_VENTANA_30 | PER v1.8 | FALTAS_VENTANA_30_CONFIRMADAS / _POR_CONFIRMAR |
| FECHA_VENCIMIENTO_PERIODO (06/12/2026) | Comisión mixta de capacitación (CYA) | PERIODO_FIN |
| CENTRO_INICIO_OPERACIONES (06/12/2026) | Planes y programas (CYA) | CENTRO_FECHA_INICIO_OPERACIONES |
| EXPEDIENTE_CAPACITACION (06/12/2026) | Comisión mixta de capacitación (CYA) | CAPACITACION_EVIDENCIA |
| MATRIZ_MES_REGULARIZACION (07/12/2026) | Axia NOMs (instancia de la matriz) | PAC_MES |
| CSH_CAL_MODO (07/12/2026) | NOM-019 | CAL_EXTERNO_MODO |
| COMPLIANCE_MEDIO_QUEJAS (13/12/2026) | NOM-035 (nombre provisional de Axia NOMs) | CANAL_DENUNCIAS |
| COMPLIANCE_FOLIO (14/12/2026) | Acta de cierre (corte 7 de Axia Compliance) | EXP_FOLIO_CANAL |
| CC_* (14/12/2026) | Carta compromiso (corte 7 de Axia Compliance) | COMPLIANCE_CC_* |
| ACTA_* (14/12/2026) | Acta de cierre (corte 7 de Axia Compliance) | COMPLIANCE_ACTA_* |
| CSH_CAL_RESPUESTA (07/12/2026) | NOM-019 | CAL_RESPUESTA |

Nombres que el módulo 4 pidió verificar: TRAB_RFC (confirmado, 4.1), PRIMA_VACACIONAL_PCT (confirmado, 1.7), BENEFICIARIOS (confirmado, 4.3); JORNADA_RESUMEN y CARTA_RESPONSIVA son textos o documentos del propio módulo 4, no datos de captura.

---

## 8. Decisiones del usuario (21/11/2026)

El usuario aprobó las diez propuestas. Cerebro las aplicó directamente; las conversaciones de cada documento no deben revertirlas.

| # | Decisión | Dónde quedó aplicada |
|---|---|---|
| P1 | Registro patronal por centro: CENTRO_REGISTRO_PATRONAL es la fuente única. PATRON_REG_PATRONAL (carátula del contrato) es derivada: el registro del centro de la persona; (01/12/2026) también con REPSE_LUGAR_TIPO = Cliente, porque esa persona conserva su centro de adscripción; CLIENTE_INSTALACION_REG_PATRONAL se sustituye por CLIENTE_INSTALACION_CENTRO | Diccionario 1.1, 2.1 y 2.3; variables del paquete; notas en PTU y RIT |
| P2 | COMPETENCIA es la única fuente del ámbito federal o local; AUTORIDAD_INSPECCION guarda solo el nombre de la autoridad. (01/12/2026) AUTORIDAD_INSPECCION eliminada: PTU e INC-1 usan texto fijo | Diccionario 1.1; permisos (INC-1) y PTU (D-03), sin la variable desde el 01/12/2026 |
| P3 | Zona de salario mínimo por centro (CENTRO_ZONA_SM) y por instalación del cliente (CLIENTE_INSTALACION_ZONA_SM), sin valor por omisión | Diccionario 2.1, 2.3 y 4.2; variables del paquete (SALARIO_PERSONA) |
| P4 | El salario base del puesto se llama PUESTO_SALARIO_BASE | Diccionario 3; variables del paquete (SALARIO_PERSONA) |
| P5 | La cláusula de propiedad intelectual se imprime con solo PI_ACTIVAR = Sí (decisión del usuario del 25/12/2026; antes, además, con PUESTO_PI con filas) | Diccionario 1.5 y 3; variables del paquete (columna «Activa»). Texto completo del paquete (cláusula décima quinta), aplicado por Cerebro el 22/11/2026 |
| P6 | MOD_PRUEBA es pregunta de la empresa, sin valor por omisión, con alerta frente a PRUEBA_OPCION | Diccionario 1.5; RIT; variables del paquete (PRUEBA_OPCION) |
| P7 | REPSE_EMPRESA calculada (folio y vigencia); REPSE_APLICA se pregunta en el alta y solo aparece con REPSE_EMPRESA = Sí | Diccionario 1.2 y 4.2; variables del paquete |
| P8 | PORTAL_DESCARGA se captura una vez en la empresa. (05/12/2026) Eliminada | Diccionario 1.3; firma electrónica (3.1); variables del paquete |
| P9 | PERIODICIDAD es atributo del puesto, con bloqueo de Quincenal si TRABAJO_MATERIAL = Sí | Diccionario 3; variables del paquete |
| P10 | TRAB_EDAD y TRAB_SEXO se toman de la CURP; editables solo si la CURP no permite derivarlas | Diccionario 4.1; variables del paquete |

Además, INC-1 (permisos) usa SALARIO_PERSONA en lugar de SALARIO_DIARIO.

---

## 9. Variables eliminadas (no programar)

SALARIO, SALARIO_LETRA, CENTAVOS y SALARIO_DIARIO como base de cálculo (sustituidas por SALARIO_PERSONA y SALARIO_PERSONA_LETRA) · PUEDE_SALIR · TELE_APTO · PRESTACIONES_SUPERIORES como variable de empresa · TIPO_PATRON · JEFE_INMEDIATO · TRIBUNAL_COMPETENTE · DIA_PAGO como dato de empresa (sigue como texto derivado por persona) · PERIODICIDAD_PAGO · MODULO_TELETRABAJO · MODULO_PAGO_DIAS_ESPERA · TRATAMIENTO_EXCEDENTE · ANEXO5 · ANEXO_COMITE, INTEGRANTES_COMITE, COMITE_PUESTO, COMITE_CARACTER · RIT_REVISION_FIJACION_MESES · ALERTA_PATRON_VENTANAS · BIOMETRICO_CONSENTIMIENTO · CLIENTE_INSTALACION_REG_PATRONAL (sustituida por CLIENTE_INSTALACION_CENTRO) · AUTORIDAD_INSPECCION (01/12/2026; texto fijo en D-03 de PTU e INC-1) · MOD_ORIGEN, MOD_SOLICITUD_FECHA, MOD_MOTIVO (módulo 5; 01/12/2026) · FALTAS_VENTANA_30 · RENUNCIA_*, RATIFICACION*, RECIBE_NOMBRE, RECIBE_CARGO, CONV_PENA_DIARIA · VAC_PROGRAMACION_EMPRESA_DIAS, VAC_VENTANA_PROGRAMACION_DIAS, VAC_AVISO_REPROGRAMACION_DIAS · PORTAL_DESCARGA (05/12/2026; entrega por puesta a disposición en el portal, DOC_PUESTA_DISPOSICION). El detalle de cada eliminación está en la sección de variables eliminadas de cada especificación.

---

## 10. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| PATRON_NOMBRE_COMERCIAL (nombre canónico del NOMBRE_COMERCIAL del RIT) | Empresa | Texto | Opcional | Dictamen y art. 1 del RIT |
| PATRON_REG_PATRONAL (P1; derivada; ajustada el 01/12/2026) | Derivada | Texto | Del centro de adscripción | Carátula del contrato |
| CLIENTE_INSTALACION_CENTRO (01/12/2026; sustituye a CLIENTE_INSTALACION_REG_PATRONAL) | Catálogo de clientes REPSE, por instalación | Selección del catálogo de centros | Obligatoria | Centro de adscripción propuesto en el alta; con él, registro patronal y RIT |
| CT_DOMICILIO (01/12/2026; obligatorio también con REPSE) | Alta | Selección del catálogo de centros | Obligatoria siempre | Carátula (centro de trabajo), RIT, FR-1, FR-2 |
| AUTORIDAD_INSPECCION (P2; eliminada el 01/12/2026) | — | — | Sale de la pantalla de la empresa | Nada: D-03 (PTU) e INC-1 (permisos) usan texto fijo |
| CENTRO_ZONA_SM (P3; nueva) | Catálogo de centros | General · Zona Libre de la Frontera Norte | Obligatoria, sin valor por omisión | Validación del salario mínimo; SALARIO_TOPADO |
| CLIENTE_INSTALACION_ZONA_SM (P3; nueva) | Catálogo de clientes REPSE, por instalación | General · Zona Libre de la Frontera Norte | Obligatoria, sin valor por omisión | Validación del salario mínimo de quien trabaja en la instalación |
| PUESTO_SALARIO_BASE (P4; nombre nuevo de un dato existente) | Organigrama | Moneda | ≥ salario mínimo de la zona | Precarga de SALARIO_PERSONA |
| PI_ACTIVAR + PUESTO_PI (P5; cambia la condición) | Empresa + organigrama | Sí/No + tabla | — | Cláusula de propiedad intelectual: [SI PI_ACTIVAR = Sí] desde el 25/12/2026; PUESTO_PI, solo Anexo A del convenio |
| MOD_PRUEBA (P6; nueva) | Empresa | Sí/No | Sin valor por omisión; alerta con PRUEBA_OPCION ≠ No aplica y MOD_PRUEBA = No | Art. 41 del RIT; activación de la comisión de capacitación |
| REPSE_APLICA (P7; cambia de empresa a alta) | Alta | Sí/No | Visible solo con REPSE_EMPRESA = Sí | Módulo R, oficio de asignación y fila REPSE del Anexo 3 |
| PORTAL_DESCARGA (P8; eliminada el 05/12/2026) | — | — | — | Nada: la cláusula 22.4 pacta la puesta a disposición en el portal |
| PERIODICIDAD (P9; cambia de derivada a organigrama) | Organigrama | Semanal · Quincenal | Quincenal bloqueada con TRABAJO_MATERIAL = Sí | Carátula (periodicidad y DIA_PAGO) |
| TRAB_EDAD, TRAB_SEXO (P10; cambian de capturadas a derivadas) | Alta, derivadas de TRAB_CURP | Número / texto | Editables solo si la CURP no permite derivarlas | Carátula del contrato |
| PUESTO_CRITICO_SEGURIDAD, PUESTO_RIESGO_EMBARAZO_LACTANCIA, PUESTO_VEDADO_MENORES (nombres) | Organigrama | Sí/No | — | Arts. 60, 65 y 67 del RIT; INC-2 |
| PENSION_ALIMENTICIA, PENSION_AUTORIDAD, PENSION_EXPEDIENTE, PENSION_PORCENTAJE, PENSION_INCLUYE_PTU, PENSION_BASE_PTU (alta formal; las pedían M4 y PTU) | Alta | Sección 4.4 | Sección 4.4 | Deducción en el finiquito, la PTU y la prenómina |
| CENTRO_MUNICIPIO_ESTADO | Derivada | Texto | Del catálogo de centros | Documentos de PTU |
| CLIENTE_AVISO_PROPIO (30/11/2026; nueva) | Empresa | Sí/No | Sin valor por omisión | Axia NOMs |
| PUESTO_BIPEDESTACION, PUESTO_ASIENTO_EN_PUESTO (03/12/2026; nuevas) | Organigrama | No · Estática · Dinámica / Sí/No | Sin valor por omisión | Art. 54 y Anexo D del RIT; alerta de depósito |
| CENTRO_DESCANSO_BIPEDESTACION, CENTRO_DESCANSO_UBICACION (03/12/2026; nuevas) | Catálogo de centros | Opción / texto | Obligatorias con puestos de pie sin asiento en el puesto | Anexo D del RIT; alerta de depósito |
| MINUTOS_DESCANSO_BIPEDESTACION, HORAS_ENTRE_DESCANSOS_BIPEDESTACION (03/12/2026; cambia la validación) | Empresa | Entero / decimal | ≥ 10 / > 0 y ≤ 2.5 | Art. 54 del RIT |
| RIT_MODELO_VERSION, RIT_BIPEDESTACION_DEPOSITADO (03/12/2026; nuevas) | Calculadas (RIT) | Número / Sí/No | — | Alerta de depósito por bipedestación; ficha de trabajo de pie de Axia NOMs |
| PERSONA_CENTRO_HISTORIAL (30/11/2026; nueva) | Calculada (alta, M5, M4) | Tabla por persona | Un registro por alta, cambio, reasignación y baja, con fecha de efectos | Plantilla por centro y tramos de Axia NOMs |
| CENTRO_PLANTILLA_NUM (30/11/2026; nueva) y PLANTILLA_NUM (criterio precisado) | Calculadas | Entero por fecha de corte | Relación vigente, incluidas las suspendidas; centro titular | TRAMO030 y TRAMO504 de Axia NOMs; comisión de capacitación (CYA) |
| EMPRESA_MEMBRETE, CENTRO_FECHA_INICIO_OPERACIONES, CENTRO_NUM_TURNOS (05/12/2026; nuevas, encargos de Axia NOMs) | Empresa / catálogo de centros | Archivo / fecha / calculada | Opcionales para Axia RH | NOM-019 de Axia NOMs |
| PERSONA_CLASIFICACION_HISTORIAL, RT_RESULTADO (05/12/2026; nuevas) | Calculada / evento (PER) | Tabla / opción | — | Sustitución de representantes y recorrido extraordinario (Axia NOMs) |
| FECHA_ENVIO, FD1_FECHA_ENVIO, FR1_FECHA_ENVIO (05/12/2026; cambia su contenido, no su nombre) | Sistema, por documento | Fecha y hora | Igual a la de DOC_PUESTA_DISPOSICION | Bloque de negativa a firmar: «…quedó a su disposición en su portal electrónico el…»; al correo solo va un aviso, sin el documento |
| AEXIS_MEMBRETE, DOC_MEMBRETE, DOC_MEMBRETE_VERSION (05/12/2026; nuevas, encargo de Axia Plataforma) | Plataforma / tipo de documento / sistema | Imagen con versión / Ninguno · AEXIS · Empresa / versión | DOC_MEMBRETE por omisión Ninguno | Membrete de AEXIS de fondo. En Axia RH: nunca AEXIS (los documentos que recibe el cliente no llevan «AEXIS» ni «AXIARH», registro del 26/10/2026); Empresa (con EMPRESA_MEMBRETE) solo con el nivel de servicio que incluye el logo del cliente; en otro caso, Ninguno |

---

## 11. Variables de configuración de la plataforma (las decide Axia Plataforma)

Registradas el 05/12/2026 (v1.7 a v1.9). Las decide y las mantiene Axia Plataforma; sus especificaciones: `axia-plataforma/especificaciones/usuarios-y-perfiles.md` y `reglas-de-pantallas-y-documentos.md`.

| Variable | Nivel | Qué es | La usan |
|---|---|---|---|
| CONTADOR_NOMBRE / CONTADOR_CORREO | Empresa | Contador externo, sin usuario; aprueba u observa por botones en el correo (19/12/2026: CALCULO_VALIDADO, PTU_CALCULO_VALIDADO, AGUINALDO_VALIDADO y PAGO_ACEPTADO_MOTIVO pasan de captura de un usuario a respuesta del contador por correo, con su nombre y correo, fecha y hora y CALCULO_VERSION; mecanismo en notificaciones, 10). Obligatorias si alguna línea contratada pide validación del contador | M4 (CALCULO_VALIDADO), PTU (PTU_CALCULO_VALIDADO), VAC (AGUINALDO_VALIDADO), M6 (observadas) |
| CONTADOR_CORREO_CONFIRMADO | Sistema | El correo del contador se confirma antes del primer envío | Ídem |
| CALCULO_VERSION (19/12/2026, Axia RH) | Sistema, por envío al contador | Entero + huella; se crea en cada envío y un cambio de monto o de evento crea otra; con ella vencen la aprobación anterior y los enlaces del correo | M4, PTU, VAC, M6 |
| VALIDACION_CONTADOR_BITACORA (19/12/2026, Axia RH) | Sistema, por envío | Versión, huella, destinatario, fecha y hora de envío y de recordatorios, respuesta (Aprobada · Observada · Sin vigencia), comentario y fecha y hora de la respuesta; no editable, nunca se borra; va al expediente y al paquete probatorio | M4, PTU, VAC, M6 |
| CONTADOR_RECORDATORIO_DIAS (19/12/2026, Axia RH) | Empresa | Entero, días hábiles; 2 por omisión, mínimo 1; recordatorio al contador y aviso a RH | M4, PTU, VAC, M6 |
| NOTIF_ENLACE_DIAS (19/12/2026) | Configuración de la plataforma | Entero, días naturales; 15 por omisión, de 1 a 60. Vigencia máxima de un enlace enviado a una persona sin usuario (notificaciones, 10); el enlace vence antes si cambia la versión de lo enviado | Contador (Axia RH), Órgano (Axia Compliance), contactos del cliente (Axia REPSE) |
| NOTIF_ENVIO_EXTERNO (19/12/2026) | Sistema, por envío | Destinatario, contenido (lista de documentos con su huella), enlace, fecha y hora de envío, entrega o rebote, aperturas, descargas, respuesta y su fecha; no editable | Notificaciones, 10 |
| CAL_INHABILES_AUTORIDAD (19/12/2026) | Tabla de plataforma con vigencia, administrada por AEXIS (editor de tablas globales) | Por autoridad (STPS · IMSS · INFONAVIT · SAT) y año: días inhábiles publicados, con fuente y fecha de publicación. Los plazos ante cada autoridad la leen además de los días de descanso obligatorio (notificaciones, 7.2) | Calendario común; Axia REPSE; Axia NOMs; Axia CYA |
| SORTEO_REGISTRO (19/12/2026) | Sistema, por sorteo | Universo con su huella, semilla, fecha y hora, método, personas seleccionadas y fecha de revelación; inmutable (componentes de campo, 8 ter) | Axia Compliance (COMPLIANCE_AD_SORTEO) |
| AEXIS_RAZON_SOCIAL, AEXIS_DOMICILIO, AEXIS_CORREO_DATOS (19/12/2026) | Configuración de la plataforma (AEXIS) | Texto; datos de AEXIS como responsable en los avisos de privacidad de sus propios productos para prospectos (autodiagnósticos). Nunca en documentos de un cliente | Autodiagnóstico de Axia NOMs y de Axia REPSE |
| AEXIS_CORREO_RESPUESTAS (19/12/2026) | Configuración de la plataforma (AEXIS) | Buzón de AEXIS que recibe las respuestas de los prospectos; va como dirección de respuesta de los correos de los autodiagnósticos (notificaciones 8.5, regla 7) | Autodiagnósticos de Axia NOMs y de Axia REPSE |
| FIRMA_SELLO_EJECUTA (19/12/2026) | Sistema | Sello visible de firma de quien ejecuta una revisión (firma electrónica, sello) | COMP-TR de Axia Compliance |
| USUARIO_EMPRESAS | Plataforma | Empresas a las que tiene acceso un usuario, con permisos por empresa | Todas |
| USUARIO_CENTROS | Plataforma | Centros a los que se limita un perfil configurable (sin centros, ve todos) | Todas |
| USUARIO_CURP | Plataforma | Liga el usuario con su alta; bloquea que tramite lo suyo (frente a TRAB_CURP) | PAQ, M5 y toda pantalla de trámite |
| USUARIO_ESTADO | Plataforma | Estado del usuario (activo, suspendido, desactivado); la baja del módulo 4 lo desactiva | Todas |
| LINEA_ESTADO | Plataforma, por cliente y línea (Axia RH, Axia NOMs, Axia CYA, Axia Compliance, Axia REPSE) | Activa · Suspendida · Cancelada. (27/12/2026, PL-63, decisión del usuario) La de Axia Compliance solo admite Activa si la de Axia RH es Activa (usuarios, 13) | Todas |
| LINEA_EXPORTACION_DIAS | Plataforma | Días de exportación completa al cancelar una línea; 15 | Todas |
| ACCESO_PERICIAL | Plataforma | Usuario temporal de solo lectura para peritos, limitado a los documentos ofrecidos, con vencimiento | Todas |
| DOC_PUESTA_DISPOSICION | Sistema, por documento | Fecha, hora y hash de la puesta a disposición en el portal y confirmación de la persona | PAQ (22.4) y todo documento firmado |
| DOC_EMPRESA_ESTADO | Sistema, por documento cargado en la entrevista inicial | Cargado · Validado · Observado · Vencido · Sustituido (los dos últimos, 21/12/2026), con comentario, quién validó y fecha; solo con Validado se habilita la generación de los documentos que dependen de él; qué bloquea «Vencido»: entrevista inicial, 2.2 | Todas |
| DOC_EMPRESA_VIGENCIA (21/12/2026) | Sistema, por documento de la entrevista inicial | Fecha en que vence, solo en tipos con vigencia o antigüedad máxima (REPSE, certificado de e.firma, CSF) | Plataforma |
| DOC_EMPRESA_REVISION (21/12/2026) | Sistema, por documento de la entrevista inicial | Lista de revisión marcada: puntos, versión de la lista, quién y fecha; todos cumplidos para Validado | Plataforma |
| CONSULTORIA_VALIDACION_DIAS (21/12/2026) | Configuración de la plataforma (AEXIS) | Entero, días hábiles, mayor que 0; 3 (valor comercial). Plazo para validar un documento; al vencer escala a Administración AEXIS | Plataforma |
| ENTREVISTA_CONFIRMACION (21/12/2026) | Sistema, por empresa y sección | Quién confirmó, fecha y hora, versión de la leyenda y resumen de respuestas; obligatoria para «Completa» | Plataforma |
| DOC_FOLIO / DOC_FOLIO_TIPO (06/12/2026) | Sistema, por documento / catálogo de la plataforma | Folio de cada documento, `{TIPO}-{SUBTIPO}-{AAAA}-{NNNNN}`, único por empresa y nunca reutilizado; tipos y subtipos que registran las líneas (reglas generales, 1.11) | Todas |
| ARCO_SOLICITUD (06/12/2026) | Evento, por solicitud | Solicitudes de derechos de acceso, rectificación, cancelación y oposición (usuarios, 7.1) | Todas |
| ENTREVISTA_AVANCE (05/12/2026) | Sistema, por empresa y sección de la entrevista inicial | Por contestar · En validación · Completa · No aplica · Todavía no aplica (secciones diferidas, 21/12/2026) | Plataforma; «Primeros pasos» de cada línea |
| DOC_EMPRESA_TIPO (05/12/2026) | Catálogo de la plataforma (Administración AEXIS, con versión) | Tipos de documento de la entrevista inicial (constancia de situación fiscal, acta, poder, registro patronal, REPSE, contrato colectivo, etc.), cuándo se piden, qué variables respaldan, forma de validación, lista de revisión y regla de vigencia (21/12/2026) | Plataforma; candado de generación |
| DATO_ORIGEN (05/12/2026) | Sistema, por variable de empresa, catálogo u organigrama | De dónde viene el dato (documento con su estado, respuesta, valor sugerido confirmado o cálculo), quién lo capturó, quién lo confirmó y cuándo; «Por confirmar» si lo capturó Consultoría (21/12/2026) | Plataforma; candado de generación |
| PORTAL_ACCESO_MODO (05/12/2026) | Calculada, por empresa | Cómo entra la Persona Trabajadora a su portal: «Código de un solo uso» si la empresa tiene activa Axia NOMs y no Axia RH; «Contraseña» si tiene Axia RH | Portal; NOM |
| PORTAL_MENSAJE_RH (27/12/2026) | Evento, por mensaje de una Persona Trabajadora | Asunto (Aviso sobre mi lugar de trabajo · Salud · Horario flexible · Lactancia · Sugerencia), texto, fecha y hora, constancia de envío, quién lo abrió y respuesta. Solo con Axia Compliance Activa, sin Axia NOMs y con NOM037-PT publicada en su centro | Usuarios, 12 |
| USUARIO_TEMPORAL_NOM035 (05/12/2026) | Plataforma, por persona externa designada en la NOM-035 | Usuario de solo lectura para el validador de salud o el contacto de canalización externos: empresa, función, vencimiento y aceptación de confidencialidad con fecha y hora | NOM (NOM-035) |
| AEXIS_MEMBRETE (05/12/2026) | Configuración de la plataforma (Administración AEXIS) | Imagen de fondo de página carta, con versión y fecha de vigencia; solo Administración AEXIS la carga y se conservan las versiones anteriores | Documentos con DOC_MEMBRETE = AEXIS |
| DOC_MEMBRETE (05/12/2026) | Por tipo de documento, en la especificación de cada línea | Ninguno · AEXIS · Empresa (con su condición, si la hay); por omisión Ninguno; «Empresa» sin EMPRESA_MEMBRETE cargado sale sin membrete | Todas las líneas. En Axia RH: nunca AEXIS (los documentos que recibe el cliente no llevan «AEXIS» ni «AXIARH», registro del 26/10/2026); Empresa (con EMPRESA_MEMBRETE) solo con el nivel de servicio que incluye el logo del cliente; en otro caso, Ninguno |
| DOC_MEMBRETE_VERSION (05/12/2026) | Sistema, por documento generado | Versión de AEXIS_MEMBRETE o de EMPRESA_MEMBRETE con que se emitió; un documento firmado no cambia. Sustituye a NOM035_MEMBRETE_VERSION (equivalencia, sección 7) | Todas |
| CAL_EVENTO_TIPO (07/12/2026) | Catálogo de la plataforma (cada línea registra sus tipos; lo administra AEXIS) | Tipo de evento del calendario común: línea, módulo dueño, nombre, ícono, color de tipo (fuera de los cinco del semáforo), si se crea o se mueve en el calendario, convocados, respuesta, recordatorio y título fijo para calendarios externos (sin datos de persona) | Calendario común; NOM-019, NOM-030, GC |
| CAL_EVENTO, CAL_EVENTO_LIGADO (07/12/2026) | Evento (lo crea el módulo dueño) | Evento: tipo, módulo, centro, inicio, fin, lugar o áreas, convocados, estado (Programado · Realizado · Cancelado · Vencido). La liga une dos eventos (la visita de la NOM-030 con un recorrido: NOM030_VISITA_RECORRIDO se guarda así) | Calendario común; todas |
| CAL_BITACORA (07/12/2026) | Evento, por cambio | Quién, cuándo, antes, después, motivo y respuesta del módulo; alimenta CSH_PROG_BITACORA | Calendario común; NOM-019 |
| CAL_RESPUESTA (07/12/2026) | Evento, por convocado | Asistiré · No asistiré · Sin respuesta | Calendario común; NOM-019, GC |
| CAL_RECORDATORIO_DIAS (07/12/2026) | Catálogo, por tipo de evento | Días de anticipación de los recordatorios (0 a 60); el módulo puede fijar el suyo (GC_RECORDATORIO_SESION_DIAS) | Calendario común |
| CAL_EXTERNO_MODO (07/12/2026) | Persona (la elige ella) | Ninguno · Invitación por correo · Suscripción · Cuenta de Google · Cuenta de Microsoft 365 (las dos últimas en la fase 3) | Calendario común; NOM-019 |
| CAL_SUSCRIPCION_ENLACE (07/12/2026) | Sistema, por persona | Enlace personal de suscripción; no visible, cifrado, revocable y revocado con la baja | Calendario común |
| PAC_MES (07/12/2026) | Evento, por obligación regularizable (en Axia NOMs, por fila de la instancia de la matriz) | Mes y año en que el cliente planea regularizar; del mes en curso a diciembre del año siguiente; vacío = «Sin mes». No cambia el estado de la obligación | Plan anual; NOM; las líneas que declaren obligaciones regularizables |
| PAC_REFERENCIA_TIPO, PAC_REFERENCIA_FECHA (07/12/2026) | Calculadas (las entrega cada línea) | Plazo normativo · Vigente · Plazo interno · Sin plazo, con su fecha cuando la hay | Plan anual |
| PAC_ADVERTENCIA, PAC_MES_VENCIDO, PAC_REPROGRAMACIONES (07/12/2026) | Calculadas | Advertencia sin bloqueo; mes del plan vencido; número de cambios de mes (de la bitácora) | Plan anual |
| PAC_AVISO_DIAS_FIN_MES (07/12/2026) | Configuración de la plataforma, por empresa | Días antes de fin de mes para el aviso de pendientes del plan (1 a 15; 7 por omisión) | Plan anual |
| PAC_CORTE_MENSUAL, PAC_RESUMEN_GENERADO (07/12/2026) | Sistema (corte el primer día de cada mes, inalterable); evento de bitácora | Corte mensual de cifras del plan para el resumen para juntas; registro de cada resumen generado (usuario, fecha y hora, filtros) | Plan anual |
| CAMPO_HORA_DISPOSITIVO, CAMPO_HORA_RECEPCION (07/12/2026) | Sistema, por registro capturado | Hora del teléfono al capturar y hora del servidor al recibir | Componentes de campo; NOM-019, NOM-030, NOM-017 |
| CAMPO_DESFASE_MINUTOS, CAMPO_OFFLINE_HORAS, CAMPO_QR_LIMITE_HORA (07/12/2026) | Configuración de la plataforma (AEXIS) | Desfase que imprime la nota «Capturado sin conexión» (30 min); horas de vigencia de la copia sin conexión (72; se borra al doble); límite de reportes por QR por dispositivo y hora (10) | Componentes de campo |
| CAMPO_KIOSCO_MINUTOS (07/12/2026) | Configuración de la empresa, por centro | Minutos de inactividad para que el kiosco vuelva al inicio (1 a 10; 2) | NOM-017 |
| CAMPO_QR_TOKEN (07/12/2026) | Sistema, por QR de área o de persona | Identificador opaco, regenerable; el anterior queda inválido | NOM-019, NOM-017 |
| CAMPO_PLANO, CAMPO_PLANO_ZONAS (07/12/2026) | Centro | Plano del centro con versión; zonas ligadas a áreas existentes de la línea | NOM-017; las NOMs que lo usen |
| CAMPO_FOTO_DIFUMINADA, CAMPO_EXTRACCION_CONFIRMADA, CAMPO_TRADUCCION_VALIDADA (07/12/2026) | Sistema, por fotografía, campo extraído o documento traducido | Versión difuminada con la original restringida; confirmación humana de un campo propuesto; validación de una traducción (quién, fecha, lengua y versión del español) | NOM-017; las que lo usen |
| CAMPO_LENGUAS_ASISTIDAS (07/12/2026) | Catálogo de la plataforma (AEXIS) | Lenguas del catálogo de TRAB_IDIOMA con borrador automático de traducción | Componentes de campo |
| NOTIF_TIPO, NOTIF_PLANTILLA (07/12/2026) | Catálogo de la plataforma (cada línea registra sus tipos; AEXIS mantiene las plantillas con versión) | Tipo de aviso (destinatarios por función o perfil, urgencia: inmediata · dentro del turno · resumen diario, medios, si crea pendiente, si es obligatorio, anticipaciones) y su texto por medio y lengua, sin datos sensibles ni montos (salvo el correo del contador) | Notificaciones; todas las líneas |
| NOTIF_ENVIO (07/12/2026) | Sistema, por aviso y medio | Bitácora inalterable del envío: plantilla y versión, destinatario, medio, horas, respuesta del proveedor, lectura y entrada por el enlace; sin píxeles de rastreo | Notificaciones |
| NOTIF_PREFERENCIAS, NOTIF_RESUMEN_HORA, NOTIF_MENSAJERIA_ACTIVA (07/12/2026) | Persona o usuario | Medio por grupo de avisos (los obligatorios no se apagan); hora del resumen diario; activación de mensajería (fase 2) con fecha y hora | Notificaciones |
| NOTIF_ANTICIPACION (07/12/2026) | Por tipo de vencimiento (la fija la línea; editable por empresa dentro del rango) | Cuándo avisar: meses o días antes, al iniciar el mes, día exacto, día del vencimiento, cada n días después | Notificaciones; NOM, RH, CYA |
| NOTIF_CONTACTO_INVALIDO (07/12/2026) | Sistema, por correo o teléfono | Rebote definitivo con fecha y motivo; se limpia al corregir el dato | Notificaciones; RH |
| NOTIF_DOMINIO, NOTIF_MODO_PRUEBA, NOTIF_LISTA_PRUEBA, NOTIF_REINTENTO_HORAS, NOTIF_LIMITE_CODIGOS (07/12/2026) | Configuración de la plataforma (AEXIS) | Dominio neutro de envío; modo de prueba con su lista (con Sí no se habilita la firma con clientes); horas entre reintentos (2); límite de códigos por persona y hora (5) | Notificaciones; FIR |
| NOTIF_REMITENTE_NOMBRE (07/12/2026) | Empresa | Nombre visible del remitente; por omisión, el nombre comercial o la razón social | Notificaciones |
| NOTIF_CORREO_REPORTES (14/12/2026) | Configuración de la plataforma (AEXIS) | Dirección del dominio neutro (NOTIF_DOMINIO), sin marca AEXIS ni Axia, que atiende Administración AEXIS, para que quien recibe un correo por error lo reporte | Notificaciones (5.1); correo de NOM035_ENVIOS |
| BIT_EVENTO, BIT_TIPO, BIT_SELLO_DIARIO (07/12/2026) | Sistema; catálogo de la plataforma | Registro de la bitácora general (quién, cuándo, qué, antes y después, desde dónde, motivo) en modo solo agregar con cadena de huellas; tipos de evento; sello diario de la cadena (NOM-151 si se contrata, o sello de tiempo). Nunca contiene el dato sensible | Todas |
| BIT_SEGURIDAD_MESES (07/12/2026) | Configuración de la plataforma (AEXIS) | Conservación de registros de acceso y seguridad que no tocan un documento (24 meses) | Bitácora |
| CONS_ESTADO, CONS_FECHA_VENCE, CONS_VERIFICACION (07/12/2026) | Sistema, por documento o dato | Vigente · Plazo cumplido · Retenido · Bloqueado · Anonimizado · Eliminado; vencimiento calculado desde el evento de inicio (nunca se acorta sin aprobación de AEXIS); última verificación mensual de la huella | Todas |
| CONS_ANONIMIZAR (09/12/2026) | Evento de la plataforma al módulo dueño de los datos | Al aprobarse una anonimización, el módulo quita los datos de persona de sus tablas y confirma; el acta registra la confirmación | Todas |
| CONS_RETENCION, CONS_BLOQUEO_MESES (07/12/2026) | Evento | Retención por litigio, inspección, requerimiento, queja o solicitud de derechos (motivo, alcance, quién la ordenó); meses de bloqueo | Todas |
| CONS_DIAS_DECISION, CONS_RESPALDO_DIAS, CONS_ACTA_ANIOS (07/12/2026) | Configuración de la plataforma (AEXIS) | Días para decidir antes del bloqueo automático (60); rotación de respaldos; años de conservación del acta de eliminación (10) | Conservación |
| PAC_ID (07/12/2026) | Sistema, por obligación regularizable (lo entrega la línea) | Identificador estable de la obligación en el plan anual, único por empresa (en Axia NOMs, la fila de la instancia por centro; en Axia CYA, CYA-CMPCA-INT, CYA-DC1, CYA-PPC-PRIMER-{centro}, etc.) | Plan anual; NOM, CYA |
| CAMPO_COMPROBACION_REMOTA (07/12/2026) | Evento, por comprobación | Comprobación a distancia del lugar de teletrabajo: fecha y hora, participantes, medio, resultado y declaración obligatoria de que no se grabó | NOM-037 |

---

## 12. Variables de Axia CYA (06/12/2026)

Registradas por encargo de Axia CYA (`axia-cya/encargos-para-axia-plataforma.md`, 06/12/2026). Las define y las cambia Axia CYA por encargo; su nivel, tipo, validación y texto que activan están en el apartado «Impacto en el sistema» de cada modelo de Axia CYA y en la sección indicada de cada especificación (`axia-cya/especificaciones/`). Aquí se reserva el prefijo y se listan los nombres, para que ninguna otra línea los use con otro significado.

### 12.1 Prefijos reservados

| Prefijo | Módulo de Axia CYA | Detalle |
|---|---|---|
| EXP_ (compartido) | Expedientes | No es un prefijo reservado: lo usan el RIT de Axia RH (expediente disciplinario: EXP_FOLIO, EXP_HECHOS, etc.), los expedientes de inspección de Axia NOMs y el expediente único para inspección de Axia CYA. Cada nombre es de una sola línea; EXP_FOLIO es del RIT, y el folio del expediente de Axia CYA es su DOC_FOLIO (tipo EXP) |
| CMPCA_ y sufijo _CMPCA | Comisión mixta de capacitación, adiestramiento y productividad | Especificación de la comisión, §10. El prefijo COMISION_ es de las comisiones por ventas (organigrama) y no se usa aquí |
| DNC_ | Detección de necesidades de capacitación | Especificación de la DNC, §14 |
| PPC_, PPC3_, PPC4_ | Planes y programas | Especificación de planes y programas, §14 |
| DC3_, SIRCE_, CERT_ | Constancias y SIRCE | Especificación de constancias y SIRCE, §10 |
| GC_ | Gestión de cursos | Especificación de gestión de cursos, §10 |
| F2_ | Opinión de la Comisión sobre el periodo (F-2) | Sección 6 de este diccionario |
| POLCAP_ (19/12/2026) | Catálogo de capacitaciones por política | POLCAP_ID, POLCAP_POLITICA, POLCAP_NOMBRE, POLCAP_DESTINATARIOS, POLCAP_DISPARADORES, POLCAP_FUENTE, POLCAP_OBLIGACION, POLCAP_VIGENCIA_MESES, POLCAP_APARTADOS_VERSION, POLCAP_PREGUNTAS, POLCAP_SUSTITUIDA_POR, POLCAP_PUESTOS_JEFATURA, POLCAP_PUESTOS_RH, POLCAP_APROBACION_PCT, POLCAP_REINTENTOS (configuración propia); POLCAP_ULTIMA_CONSTANCIA y POLCAP_VIGENCIA_ESTADO (evento, por persona y POLCAP_ID); GC_REPSE_ACTIVIDADES (por curso); enlace EXP-3 ↔ COMPLIANCE_TA_REGISTRO. Tipos y validaciones: `axia-cya/especificaciones/Capacitaciones que piden otras líneas - Axia CYA.md`, sección 7 |
| REPSE_ (compartido, 15/12/2026) | No es de Axia CYA: Axia RH (REPSE_FOLIO, REPSE_VIGENCIA, REPSE_ACTIVIDADES, REPSE_ACT_*, REPSE_EMPRESA, REPSE_APLICA, REPSE_LUGAR_TIPO) y Axia REPSE (las nuevas) | Las que ya existen siguen siendo de Axia RH. Axia REPSE pide las suyas por encargo al Cerebro de Axia Plataforma, que verifica que no repitan un nombre |

### 12.2 Variables nombradas en los encargos

| Variables | Nivel | Notas |
|---|---|---|
| CMPCA_DURACION_CARGO_ANIOS, CMPCA_SESIONES_PERIODICIDAD, CMPCA_ANIOS_CONSERVACION, CMPCA_DIAS_OBJECION, CMPCA_DIAS_RESOLUCION, CMPCA_PRORROGA_DIAS, CMPCA_MODALIDAD_SESIONES, CMPCA_FIRMA_DC3, CMPCA_MOD_PRODUCTIVIDAD, CMPCA_PLAZO_DESIGNACION_DIAS, CMPCA_PLAZO_INTEGRACION_DIAS, CMPCA_SUBCOMISIONES, CMPCA_LISTA_SUBCOMISIONES, CMPCA_CENTROS_ALCANCE, CMPCA_PLANTILLA_RECOMENDADA | Configuración propia de Axia CYA (empresa) | — |
| CMPCA_OBLIGATORIA, CMPCA_FECHA_LIMITE_INTEGRACION | Calculadas | CMPCA_OBLIGATORIA = (PLANTILLA_NUM > 50) o (MOD_PRUEBA = Sí) |
| CMPCA_OFICIO_ACUSE_FECHA, ARTICULO_LFT, FOLIO_OPINION | Evento | FOLIO_OPINION es el DOC_FOLIO del F-2 (reglas generales, 1.11) |
| INTEGRANTE_EMPRESA_CMPCA_n, INTEGRANTE_TRAB_CMPCA_n, SUPLENTE_EMPRESA_CMPCA_n, SUPLENTE_TRAB_CMPCA_n y sus PUESTO_ | Evento (acta de integración) | Alimentan la función calculada «Integrante de comisión mixta» (usuarios, 4) |
| PERSONAS_CON_ACCESO | Comisión (evento) | Quienes pueden ver las imágenes de la firma digitalizada del F-3 |
| DNC_ESTADO, DNC_VERSION_CUESTIONARIO, DNC_BANCO_VALORES, DNC_CUESTIONARIO_ESTADO, DNC_NECESIDAD_ESTADO, DNC_TEMA_OBLIGATORIO y las del modelo de la DNC | Calculadas, evento y configuración propia | DNC_BANCO_VALORES no coincide con EMPRESA_VALORES |
| PPC_ESTADO, PPC_FECHA_LIMITE_PRIMER, PPC_COMISION_FECHA_ENTREGA, PPC_COMISION_DIAS, PPC_PLAZO_CONSTANCIA_DIAS, PPC_CONSTANCIA_FECHA_ENTREGA, PPC_CONSTANCIA_FECHA_VENCIMIENTO, PPC_CONSTANCIA_DESTINATARIOS, PPC_CONSTANCIA_MEDIO, PPC4_ACUERDO, PPC4_CONSTANCIA_FECHA_ENTREGA, PPC_CURSO_ORIGEN, PPC3_ESTADO, PPC_NOTIFICACION_ESTADO y las del modelo v3.2 | Calculadas, evento y configuración propia | PPC3_PUESTO_TOPE_SEIS_MESES eliminada: se usa PUESTO_DIRECCION_TECNICO |
| DC3_ESTADO, DC3_ORIGEN, DC3_ENTREGA_TARDIA, DC3_REEXPIDE_FOLIO, DC3_ANULACION_MOTIVO, DC3_ALERTA_DIAS (10 y 5), DC3_FECHA_INICIO, DC3_FECHA_TERMINO y las del modelo | Calculadas, evento y configuración propia | — |
| SIRCE_REVISION_DIAS, SIRCE_MODO_LISTA, SIRCE_CENTRO_LISTA | Configuración propia de Axia CYA (empresa) | — |
| SIRCE_CLAVE_ESTADO, SIRCE_CLAVE_MUNICIPIO, SIRCE_CLAVE_ESTABLECIMIENTO | Por centro (catálogo de centros) | Claves del SIRCE del centro; CYA |
| SIRCE_PERIODO_ESTADO, SIRCE_EXTEMPORANEO, SIRCE_CIERRE_PLAN | Calculadas | — |
| CERT_NORMA, CERT_FECHA, CERT_ARCHIVO | Evento (por persona) | Certificaciones de competencia; opcional |
| GC_GRUPO_ESTADO, GC_INSCRIPCION_ESTADO, GC_INSCRIPCION_FECHA, GC_AVISO_FECHA, GC_AVISO_LECTURA, GC_CORTE_NUM, GC_CORTE_FECHA, GC_CANCELACION_MOTIVO, GC_SELECCION_MOTIVO, GC_EXCUSA_TIPO, GC_EXT_ESTADO, GC_EXT_CARGO, GC_EXT_VIGENTE_HASTA, GC_AVISO_INICIO_ASINC_DIAS, GC_RECORDATORIO_FIN_ASINC_DIAS y las del modelo | Calculadas, evento y configuración propia | — |

### 12.3 Variables del 07/12/2026 (expediente único, varios planes, gestión de cursos v1.1, comisión v1.1)

| Variables | Notas |
|---|---|
| EXP_ACTIVAS_N, EXP_CENTRO, EXP_CONTRATO_FECHA, EXP_CONTRATO_FOLIO, EXP_DC3_TARDIAS_CURSOS, EXP_DC3_TARDIAS_N, EXP_DOC_DEMANDA_TIPO, EXP_EMISION_ESTADO, EXP_ENTREVISTADO_LIBRE, EXP_F1_PRODUCTIVIDAD_FOLIOS, EXP_F5_FECHA_LIMITE, EXP_F5_VENCIDO, EXP_FECHA_CORTE, EXP_FORMATO, EXP_HUELLA, EXP_LIGADO_VISITA, EXP_LINEA_RESPONSABLE, EXP_MOTIVO, EXP_OBSERVACIONES_FECHA, EXP_OBSERVACIONES_FECHA_LIMITE, EXP_OBSERVACIONES_PRESENTADAS, EXP_PERIODO_INICIO, EXP_RESULTADO, EXP_SESIONES_CELEBRADAS, EXP_SESIONES_PROGRAMADAS, EXP_SIN_CURSO_N, EXP_SIN_CURSO_PCT, EXP_VARIANTE, EXP_VISITA_ACTA_ARCHIVO, EXP_VISITA_AUTORIDAD, EXP_VISITA_CIERRE_FECHA, EXP_VISITA_ESTADO, EXP_VISITA_FECHA, EXP_VISITA_MATERIA, EXP_VISITA_ORDEN, EXP_VISITA_REPRESENTANTES, EXP_VISITA_REQUERIMIENTOS | Expediente único para inspección de Axia CYA (especificación del expediente único v1.0). **EXP_FOLIO no se registra para Axia CYA** (ya es del RIT con otro significado): su folio es DOC_FOLIO tipo EXP (encargo a Axia CYA del 07/12/2026). EXP_HUELLA es la huella SHA-256 de cada archivo emitido |
| PPC_ALCANCE, PPC_ALCANCE_CENTROS, PPC_ALCANCE_AREAS, PPC_ALCANCE_TEMA, PPC_ALCANCE_TITULO, PPC_OTROS_PLANES, PPC_COBERTURA_COMPLETA, PPC_I12_PAGINA | Varios planes (planes y programas v1.3) |
| GC_FALTA_JUSTIFICACION_*, GC_UNIDAD_*, GC_SESION_HORAS, GC_RECORDATORIO_SESION_DIAS | Gestión de cursos v1.1 |
| F2_FIRMANTE_RH, PLAN_FOLIO_N, PLAN_ALCANCE_N, INICIO_PLAN_N, FIN_PLAN_N, ETAPA_ACTUAL_N, TOTAL_ETAPAS_N | Comisión v1.1: datos de cada plan cuando hay varios (n = 1, 2, …). F2_FIRMANTE_RH: usuario de RH que elige la Empresa para firmar el F-2 cuando la Comisión no emitió opinión; firma aunque no esté en FIRMANTES_EMPRESA (C5 resuelta, 07/12/2026) |

Las variables que Axia CYA lee de otras líneas (FECHA_INICIO, PRUEBA_OPCION, PERIODO_FIN, AREA, PERSONA_JEFATURA, CT_DOMICILIO, PLANTILLA_NUM, PUESTO_DIRECCION_TECNICO, MOD_PRUEBA, CLASIFICACION, SINDICATO, DESIGNACION_OBRERA, NUM_REPRESENTANTES_POR_PARTE, REPRESENTANTES_SUPLENTES) conservan su nombre canónico; su columna «La usan» incluye CYA.

---

## 13. Variables de Axia Compliance (13/12/2026)

Prefijo reservado: **COMPLIANCE_** (configuración propia y eventos de Axia Compliance). Lo propone Axia Compliance y lo registra Axia Plataforma.

| Variable | Nivel | Tipo y validación | La usan |
|---|---|---|---|
| COMPLIANCE_DIAS_PAQUETE | Configuración propia | Entero, días hábiles; 3 por omisión, de 1 a 5. Plazo para entregar el paquete de hechos de la ruta ordinaria, desde la fecha de recepción | Canal de denuncias (usuarios, 7.2) |
| COMPLIANCE_DIAS_MARGEN_COMITE | Configuración propia | Entero, días naturales; 10 por omisión, de 8 a 14 (14/12/2026; antes 7, de 5 a 10). El informe de investigación se entrega al subcomité a más tardar en la fecha límite de notificación menos este margen | Canal de denuncias |
| COMPLIANCE_DIAS_RESPUESTA_ENTORNO | Configuración propia | Entero, días hábiles; 20 por omisión, de 10 a 30 | Axia Compliance (política psicosocial) |
| COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS | Configuración propia | Entero; 5 por omisión (decisión del usuario del 13/12/2026); nunca menor que ANIOS_CONSERVACION_DISCIPLINARIOS | Conservación (TABLA_CONSERVACION) |
| COMPLIANCE_PROTOCOLO_ACUERDO_FECHA | Evento | Fecha ≤ hoy; obligatoria para la versión final del protocolo (acuerdo con las personas trabajadoras, LFT 132, fr. XXXI) | Protocolo |
| COMPLIANCE_INVESTIGADOR_DESIGNADO | Evento, por folio | Usuario designado por la Empresa por excepción (o por la Dirección en clientes que solo tienen Axia NOMs); acceso solo a ese expediente, con excusa y bitácora | Canal de denuncias (usuarios, 7.2) |
| COMPLIANCE_FECHA_RECEPCION, COMPLIANCE_FECHA_LIMITE_NOTIFICACION | Calculadas, por folio | Fecha que registra el canal; la primera entre recepción + 30 días naturales y el mismo día del mes siguiente (LFT, art. 517, fr. I; decisión Q2) | Tablero de la persona de enlace |
| COMPLIANCE_POLITICA_ADICCIONES | Configuración propia | La define Axia Compliance cuando especifique la política (la pidió Axia NOMs para la NOM-030) | NOM-030 |
| COMPLIANCE_DIAS_SUBCOMITE (14/12/2026; cambia el 19/12/2026) | Configuración propia | Entero, días hábiles de la Empresa; 3 por omisión, de 1 a 5. **Plazo del subcomité para emitir el acta desde que recibe el informe** (COMPLIANCE_FECHA_LIMITE_ACTA). La instalación del subcomité es en 2 días hábiles fijos desde la clasificación del folio (decisión del usuario del 14/12/2026) | Canal de denuncias (usuarios, 7.2, 12 y 14) |
| COMPLIANCE_PROTOCOLO_VERSION (14/12/2026) | Evento | Texto: versión del protocolo que se acuerda | Acta 6.11 del RIT; protocolo |
| COMPLIANCE_QUEJA_IDENTIFICA, _CONTACTO, _RELACION, _AFECTADA, _AFECTADA_SABE, _CATEGORIA, _HECHOS, _SENALADOS, _CUANDO, _TESTIGOS, _PRUEBAS, _RIESGO, _CONSEJERA, _EXPECTATIVA (14/12/2026) | Evento, por folio | Campos del formulario de queja; tipos y reglas en usuarios, 7.2 (9). Con _RIESGO = Sí, alerta inmediata a la Unidad de Atención | Canal de denuncias |
| COMPLIANCE_QUEJA_RECIBIDA (Sí/No; No), COMPLIANCE_QUEJA_REGISTRA (usuario que captura; la llena el sistema) y COMPLIANCE_QUEJA_CONSTANCIA (fecha, hora y huella; sin contenido) (22/12/2026, PL-23) | Evento, por folio | Opción «La recibí de otra persona» de jefaturas, RH y la Dirección; reglas en usuarios, 7.2 (9). COMPLIANCE_QUEJA_REGISTRA solo la ve AEXIS | Canal de denuncias; COMP-CD, COMP-PR y COMP-PA |
| COMPLIANCE_PERSONAS_CONSEJERAS (14/12/2026) | Configuración propia, por empresa | Lista: persona (Persona Trabajadora con relación vigente), centro, sexo, medio de contacto, fecha de carta vigente, fecha de capacitación. Al menos 2; alerta si todas son del mismo sexo; solo actúa quien tiene carta y capacitación. La escribe el acta de acuerdo del protocolo o su modificación | Formulario de queja; protocolo (se imprimen nombre y medio de contacto) |
| COMPLIANCE_CONSEJERA_AUTORIZADA (14/12/2026) | Evento, por folio | Persona consejera autorizada por la persona afectada para ver el estado del folio; fechas de autorización y revocación | Canal de denuncias |
| COMPLIANCE_CC_NOMBRE, COMPLIANCE_CC_CARACTER, COMPLIANCE_CC_LUGAR, COMPLIANCE_CC_FECHA, COMPLIANCE_CC_VERSION (14/12/2026) | Evento, carta compromiso por persona y versión | Texto; _CARACTER: Persona consejera · Padrón del subcomité · Integrante del Comité (19/12/2026) · Revisión de herramientas digitales (19/12/2026); _FECHA ≤ hoy; _VERSION: versión del texto. Sin carta vigente la persona no puede ser elegida | Carta compromiso (corte 7 de Axia Compliance, VII.4.1) |
| COMPLIANCE_PADRON_SUBCOMITE (14/12/2026) | Configuración propia, por empresa | Lista: persona, sexo, origen (personas trabajadoras · Empresa), fecha de carta, fecha de capacitación. Mitades por origen (bloqueo); al menos 40 % de cada sexo (alerta) | Instalación del subcomité |
| COMPLIANCE_FOLIO_PARTES (14/12/2026) | Evento, por folio; solo AEXIS | Lista: persona y papel (afectada · señalada · testigo), ligada al alta si es Persona Trabajadora | Exclusiones del subcomité y de la persona designada |
| COMPLIANCE_SUBCOMITE_INTEGRANTES (14/12/2026) | Evento, por folio | Lista tomada del padrón: 3 (de 15 a 100 personas, PLANTILLA_NUM) o 5 (101 o más); exclusiones y una persona de cada origen (usuarios, 7.2, 12); fechas de instalación, sustitución y disolución | Acceso del subcomité; acta de cierre |
| COMPLIANCE_ACTA_CIERRE_FECHA, _CIERRE_HORA_INICIO, _CIERRE_HORA_CIERRE, _PERSONA_SENALADA, _PERSONA_PUESTO, _INVESTIGADOR, _INFORME_FECHA, _RECONOCIMIENTO, _AMPLIACION, _AMPLIACION_FECHA, _AMPLIACION_RECEPCION, _HECHOS, _DEFENSA, _RESULTADO, _CONDUCTAS, _NIVEL, _MEDIDA_PROPUESTA, _POSIBLE_RESCISION, _MEDIDAS_PROTECCION, _MEDIDAS_FIN, _MEDIDAS_NO_DISCIPLINARIAS, _VOTACION, _VOTO_DISIDENTE (14/12/2026; todas con prefijo COMPLIANCE_ACTA_) | Evento, acta de cierre por folio | Fechas, horas, texto, Sí/No y listas del corte 7, VII.4.2. _RESULTADO: Acreditado · Acreditado en parte · No acreditado; _CIERRE_FECHA ≤ COMPLIANCE_FECHA_LIMITE_NOTIFICACION − 3 días naturales, salvo confirmación de la Unidad de Atención; _NIVEL, _MEDIDA_PROPUESTA y _POSIBLE_RESCISION se calculan con el RIT de Axia RH o, sin él, se capturan en texto (usuarios, 7.2, 14) | Acta de cierre; tablero de la persona de enlace |
| COMPLIANCE_ACTA_FIRMANTES (14/12/2026) | Evento, por folio | Sin subcomité (menos de 15 personas o padrón insuficiente): dos personas de la Unidad de Atención, distintas de quien investigó; en la variante para clientes que solo tienen Axia NOMs, la persona designada y una segunda persona que designe la Dirección. (27/12/2026, PL-62) Si las dos no coinciden, admite una tercera: persona de la Unidad de Atención o, en la variante, la que designe quien designó a la investigadora (usuarios, 7.2, 14 y 15) | Acta de cierre |

DENUNCIAS_ENLACE y DENUNCIAS_ENLACE_SUPLENTE (personas de enlace de la Empresa) son variables de empresa de Axia RH, registradas en la sección 1 (13/12/2026). El folio del canal es EXP_FOLIO_CANAL y la plantilla total es PLANTILLA_NUM (sección 7).

### 13.1 a 13.8 Variables de las especificaciones de Axia Compliance (19/12/2026)

Nombres registrados para que nadie los repita. **El tipo, la validación y lo que activan están en la sección 12 de cada especificación** (`axia-compliance/especificaciones/`) o en la sección VIII de su corte, que mandan.

| # | Especificación | Nombres |
|---|---|---|
| 13.1 | Canal de denuncias y protocolo v1.1 | COMPLIANCE_FOLIO_ESTADO, COMPLIANCE_RUTA, COMPLIANCE_FECHA_CLASIFICACION, COMPLIANCE_FECHA_ACUSE, COMPLIANCE_FECHA_LIMITE_INFORME, COMPLIANCE_FECHA_LIMITE_ACTA, COMPLIANCE_FECHA_CIERRE, COMPLIANCE_FOLIOS_VINCULADOS, COMPLIANCE_SENALADA_DIRECCION, COMPLIANCE_SENALADA_EXTERNA, COMPLIANCE_POSIBLE_DELITO, COMPLIANCE_SEGUIMIENTO, COMPLIANCE_PROTOCOLO_REVISION_FECHA, COMPLIANCE_CD_VERSION; COMPLIANCE_CD_APARTADOS_CAMBIADOS y COMPLIANCE_PR_APARTADOS_CAMBIADOS (evento, por versión de COMP-CD y de COMP-PR; lista de apartados que llena el sistema; en COMP-PR un subnumeral cambiado arrastra su apartado) |
| 13.2 | Comité de Integridad y Disciplina v1.0 | COMITE_INTEGRACION_FECHA (fecha de la última designación o cese firmados; Anexo 1), COMPLIANCE_CI_VERSION, COMPLIANCE_CI_APARTADOS_CAMBIADOS (evento, por versión de COMP-CI; lista de apartados), COMPLIANCE_CI_REVISION_FECHA; carácter «Para el caso» de COMITE_INTEGRANTES, ligado a un expediente. Las EXP_, FD3_, FD4_ y COMITE_ASISTENTES de esa especificación las registra Axia RH (encargos RH-1 a RH-5) |
| 13.3 | Tecnologías de la información v1.0 | COMPLIANCE_TIC_VERSION, _FECHA, _RESPONSABLE, _AUTORIZA_REVISION_NOMBRE y _PUESTO, _AUTORIZA_SUPLENTE_NOMBRE y _PUESTO, _INCIDENTES_MEDIO, _USO_PERSONAL (Incidental por omisión), _DISPOSITIVOS_PERSONALES (No se permiten por omisión), _REGLAS_DISPOSITIVOS, _IA_AUTORIZADAS, _CONTROLES, _REVISION_MESES, _REVISION_FECHA, _ACUSE, _ACUSE_VIGENTE, _APARTADOS_CAMBIADOS, **_CANALES** (canales institucionales de toda la Empresa; 19/12/2026, ver nota); COMPLIANCE_TIC_INCIDENTE_* (por incidente); COMPLIANCE_TR (revisión; campos COMPLIANCE_TR_*: _TIPO, _CASO, _ESTADO, _EXPEDIENTE, _ORDEN_ORIGEN y los de las partes A a C); COMPLIANCE_TD y COMPLIANCE_TD_* (dispositivo, herramientas, estado, revocación). **Nota:** TELE_CANALES sigue siendo el canal del contrato de teletrabajo (Axia RH); los canales de toda la Empresa son COMPLIANCE_TIC_CANALES. **Desde el 27/12/2026 (PL-48; especificación v1.6, 12.3):** COMPLIANCE_TIC_PRESERVACION_MESES (configuración propia; entero, 6 a 24; 12 por omisión; menos de 12, con advertencia); COMPLIANCE_TR_ACUSE (calculada por orden: tipo, versión y fecha, o «Sin acuse vigente»; se congela al firmar la parte B); por orden, COMPLIANCE_TR_FECHA_LIMITE (fecha, opcional, no anterior a la solicitud), COMPLIANCE_TR_RESGUARDO (texto, obligatorio en una preservación), COMPLIANCE_TR_OTROS_HECHOS (Sí/No con texto; nunca se imprime; la ve solo quien ordenó o la Unidad de Atención), COMPLIANCE_TR_URGENTE (Sí/No) y COMPLIANCE_TR_ELIMINACION_FECHA (fecha). COMPLIANCE_TR_TIPO agrega «Consulta de registros»; COMPLIANCE_TIC_ACUSE, tipo «Constancia de negativa», una por persona, versión y tipo (reglas, 4.8 bis) |
| 13.4 | Exámenes médicos y alcohol y drogas v1.0 | COMPLIANCE_EM_VERSION, _FECHA, _REVISION_MESES, _REVISION_FECHA, _ACUSE, _ACUSE_VIGENTE, _APARTADOS_CAMBIADOS, _EXAMEN_TIPO, _PERIODICIDAD, _APTITUD_VIGENTE, _EGRESO, _EVENTOS_ALCOHOL; COMPLIANCE_SERVICIO_MEDICO_TIPO, _NOMBRE, _CONTACTO (con Axia NOMs se precargan de CENTRO_MEDICINA_*, sección 15); COMPLIANCE_LABORATORIO_NOMBRE; COMPLIANCE_AD_ALEATORIAS_PERIODICIDAD, _ALEATORIAS_PORCENTAJE, _DIAS_CONFIRMACION, _DIAS_CONTRAANALISIS, _CONTRAANALISIS_FECHA_LIMITE, _DIAS_AVISO_SORTEO, _DIA_RETIRO_PAGO, _PRUEBA_FOLIO, _SORTEO (lee SORTEO_REGISTRO); COMPLIANCE_ES y COMPLIANCE_EA (formatos, campos cerrados). No se reutilizan PERIODICIDAD_EXAMEN_MEDICO, DIAS_INCAPACIDAD_EXAMEN_RETORNO ni DIAS_AVISO_EXAMEN_MEDICO (eliminadas por el RIT). EXP_FECHA_CONOCIMIENTO no existe: se usa EXP_FECHA_CONOCIMIENTO_JEFATURA (sección 6). **Desde el 27/12/2026 (PL-47; especificación v1.5, 12.3):** COMPLIANCE_SERVICIO_MEDICO_VARIOS (calculada, empresa; Sí/No). Por COMP-ES: COMPLIANCE_ES_URGENCIA_HORA (hora, opcional), _CONSUMO (No se observaron · Sí), _RECIBIO, _RECIBIO_FECHA_HORA, _TESTIGO_1_PUESTO y _TESTIGO_2_PUESTO. Por negativa a un examen o prueba: COMPLIANCE_ES_NEGATIVA_TIPO, _ALCANCE (No aceptó · No firmó la autorización), _FECHA_HORA, _LUGAR, _EXPLICO, _MEDIDA (Siguió trabajando · Funciones no críticas · Separada con goce de salario · Retiro por seguridad), _LEVANTO y _JUSTIFICADA (Sí/No con motivo, sin datos de salud). Por COMP-EA: COMPLIANCE_EA_FOLIO y COMPLIANCE_EA_FECHA_PRACTICA (no posterior a COMPLIANCE_EA_FECHA). COMPLIANCE_EM_ACUSE, tipo «Constancia de negativa», una por persona, versión y tipo (reglas, 4.8 bis): no debe confundirse con la negativa a un examen. La autorización firmada la conserva el servicio médico; la plataforma no la guarda. **PL-65 (27/12/2026; especificación, 4.1, 4.2 y V10):** por examen, COMPLIANCE_EM_EXAMEN_ESTADO (Por valorar · Por programar · Programado · Practicado · Constancia emitida; salidas: No requiere examen · No se presentó · Reprogramado · Negativa registrada · Ofrecido · Rechazado), COMPLIANCE_EM_EXAMEN_FECHA_PRACTICA (fecha) y COMPLIANCE_EM_EXAMEN_MOTIVO (texto, mínimo 30 caracteres; obligatorio en el examen específico por dudas de aptitud; **dato sensible**: usuarios, 7). Por prueba, COMPLIANCE_AD_PRUEBA_ESTADO (Ordenada · En proceso · Resultado recibido · Contraanálisis solicitado · Cerrada · Negativa registrada · Sin aplicar, causa justificada) y COMPLIANCE_AD_PRUEBA_FECHA_TOMA (fecha y hora). **PL-66 (27/12/2026; especificación, 2.2, 2.5, 2.5 bis y 12.3):** por examen, COMPLIANCE_EM_EXAMEN_FECHA_PROGRAMADA (fecha y hora de la cita, dentro de la jornada; la jefatura la recibe sin tipo ni motivo). Por prueba, COMPLIANCE_AD_PRUEBA_PUESTO_CRITICO (Sí/No; copia de PUESTO_CRITICO_SEGURIDAD a la fecha de la prueba, no cambia después), COMPLIANCE_AD_PRUEBA_ES_FOLIO (folio del COMP-ES que la origina; vacío si no hay) y COMPLIANCE_AD_PRUEBA_RESULTADO (resultado confirmado, copia de la COMP-EA firmada: Negativo o justificado por prescripción médica · Positivo confirmado sin prescripción médica · Sin resultado válido; **dato sensible**; nombre que agrega la plataforma, porque la especificación no se lo daba). Por contraanálisis, COMPLIANCE_AD_CONTRAANALISIS_SOLICITUD (fecha en que la persona lo pide; no posterior a COMPLIANCE_AD_CONTRAANALISIS_FECHA_LIMITE) y COMPLIANCE_AD_CONTRAANALISIS_RESULTADO (mismas categorías que COMPLIANCE_AD_PRUEBA_RESULTADO; **dato sensible**: usuarios, 7). Si los dos resultados difieren, se conservan ambos y surte efectos el más favorable a la persona (2.5 bis) |
| 13.5 | Trabajo híbrido y jornada flexible v1.0 | COMPLIANCE_HIB_VERSION, _FECHA, _FOLIO, _FLEX, _FLEX_TIPOS, _FLEX_BANDA_MIN, _FLEX_VIGENCIA_MESES (6), _FLEX_INICIO, _FLEX_FIN, _FLEX_HORARIO, _PERIODO_PRUEBA (Sí), _MESES_NUEVA_SOLICITUD, _OCASIONALES_MES (2), _OCASIONAL, _INTERCAMBIO, _MEDIDA_EMPRESA, _MEDIDA_CONFIRMACION, _DIAS_EXPLICACION, _EXPLICACION_LIMITE, _MESES_RECORDATORIO (3), _RECORDATORIO, _RECORDATORIO_VENCE, _RECORDATORIO_ESTADO, _SOLICITUD, _SOLICITUD_ESTADO, _RESPUESTA, _NUEVA_SOLICITUD_FECHA, _URGENTE, _ACUSE, _ACUSE_VIGENTE, _APARTADOS_CAMBIADOS, _DECIDE_DIRECCION, _CONFLICTO_JEFATURA (ver usuarios, 7.2, 16), _CIRCUNSTANCIAS, _HECHO_REPETIDO, _TERMINACION, _SUSPENSION, _REVISION_SEMESTRE, _REVISION_FECHA; DIAS_RESPUESTA_DIAS_EN_CASA (5 días naturales, de 1 a 15; propone NOM037_DIAS_RESPUESTA_FLEX de Axia NOMs y alerta si difieren). NOM037_DIAS_RESPUESTA_FLEX, NOM037_TELETRABAJO_DE_HECHO y ROL_PERIODO los registran sus líneas dueñas. **22/12/2026 (PL-24):** el horario flexible pasa a COMP-TF y COMP-TS (13.18). COMPLIANCE_HIB_FLEX, _FLEX_*, _PERIODO_PRUEBA, _MESES_NUEVA_SOLICITUD, _DIAS_EXPLICACION, _MESES_RECORDATORIO, _SOLICITUD_*, _RESPUESTA*, _RECORDATORIO_*, _NUEVA_SOLICITUD_FECHA y DIAS_RESPUESTA_DIAS_EN_CASA conservan su nombre, se capturan una vez y valen para las dos políticas. COMPLIANCE_HIB_SOLICITUD_TIPO ya no admite «Horario flexible» en solicitudes nuevas. **25/12/2026 (PL-49):** el tope del 40 % del mes (pactados y ocasionales) se calcula en horas, con las horas pactadas de cada día y sin redondear, y se valida también al aceptar un intercambio (V18). **Desde el 27/12/2026 (PL-51; especificación v1.8, 12.3; comunes con COMP-TF):** COMPLIANCE_HIB_DESIGNADOS (configuración propia, empresa; lista de 1 a 3 personas con usuario activo, en orden); COMPLIANCE_HIB_RESPUESTA_REVISION (evento, por decisión revisada: petición, quién revisa, Confirma · Modifica · Revoca, razón y fecha); COMPLIANCE_HIB_EXPLICACION_RESULTADO (evento, por recordatorio: Justifica · No justifica, con razón y fecha); COMPLIANCE_HIB_REPARTO (evento, por solicitud: Sí, no hubo acuerdo · No aplica, con explicación). COMPLIANCE_HIB_ACUSE, tipo «Constancia de negativa», una por persona, versión y tipo (reglas, 4.8 bis); COMPLIANCE_HIB_RECORDATORIO_ESTADO agrega «Sin efecto»; COMPLIANCE_HIB_SUSPENSION agrega explicación y conclusión. COMPLIANCE_HIB_CONFLICTO_JEFATURA cubre también a quien decide, da el visto bueno o revisa (usuarios, 7.2, 17). El límite de teletrabajo se lee de UMBRALES_NOM, tenga o no el cliente Axia NOMs |
| 13.6 | Código de ética e integridad y anticorrupción v1.0 | COMPLIANCE_CE_VERSION, _FECHA, _ACUSE, _ACUSE_VIGENTE, _APARTADOS_CAMBIADOS, _REVISION_FECHA, _MENSAJE, _MENSAJE_FIRMA, _GOBIERNO, _EXTRANJERO, _CONSUMIDORES, _GRUPO (Sí/No, obligatorias al activar), _LAVADO (Sí · No · No sé), _LAVADO_RESPONSABLE, _CONSULTAS, _FORMATOS; COMPLIANCE_AN_VERSION, _FECHA, _ACUSE, _ACUSE_VIGENTE, _APARTADOS_CAMBIADOS, _REVISION_FECHA; COMPLIANCE_REGALOS_UMBRAL_UMA (> 0; 3), COMPLIANCE_REGALOS_UMBRAL_PESOS (calculada con la tabla de UMA vigente a la fecha del regalo); COMPLIANCE_DI_MES_ANUAL (1 a 12; enero), COMPLIANCE_DI_ESTADO, _TIPO, _RESPUESTAS, _MEDIDA, _RESUELVE, _EXSP_HASTA; COMPLIANCE_RG_ESTADO, _CLASIFICACION, _FUENTE, _VALOR, _DECISION; COMPLIANCE_TA_REGISTRO; COMPLIANCE_INT_ESTADO, _VERIFICACION_VENCE; COMPLIANCE_DON_ESTADO; COMPLIANCE_IN_ASUNTO, COMPLIANCE_IN_INFORME; COMPLIANCE_AUTORIDAD_ATIENDE; COMPLIANCE_INTERMEDIARIO_AUTORIZA_PUESTO (obligatoria al activar COMP-AN); COMPLIANCE_ORGANO_CONTACTO (nombre y correo; obligatoria salvo único socio; nunca la Dirección General), COMPLIANCE_ORGANO_UNICO_SOCIO; COMPLIANCE_ANIOS_CONSERVACION_INTEGRIDAD (≥ 7; nunca menor que ANIOS_CONSERVACION_DISCIPLINARIOS). EMPRESA_VALORES_DESCRIPCION (empresa, confirmada por Axia RH el 19/12/2026): una frase opcional por cada valor de EMPRESA_VALORES, con su misma regla de captura (Axia Compliance si está contratada; si no, Axia CYA); se borra con su valor; ningún documento de Axia RH la imprime; Axia CYA lee solo el nombre. PUESTO_EXPUESTO_INTEGRIDAD y PUESTOS_EXPUESTOS_INTEGRIDAD: reservadas a Axia RH (sección 6). **23/12/2026 (PL-44):** COMPLIANCE_DI_TIPO agrega «inicial» y COMPLIANCE_RG_DECISION agrega «Entregado para donar». **25/12/2026 (PL-46; especificación v1.5, 2.3, 2.4 y 12.3), de evento:** por declaración, COMPLIANCE_DI_FECHA, COMPLIANCE_DI_RESOLUCION_FECHA, COMPLIANCE_DI_MEDIDA_DESDE y COMPLIANCE_DI_MEDIDA_HASTA (fechas; las dos últimas opcionales, HASTA ≥ DESDE); por registro, COMPLIANCE_RG_FECHA; COMPLIANCE_RG_TRAMITE (Recibido · Dado · Solicitud para dar · Solicitud de viaje; V19); COMPLIANCE_RG_TIPO (objeto · comida de trabajo · otra atención o evento · viaje u hospedaje · efectivo o equivalente; V20); COMPLIANCE_RG_EN_CURSO (negociación · concurso · auditoría · inspección · otra · ninguna); COMPLIANCE_RG_SOLICITADO y COMPLIANCE_RG_A_CAMBIO (Sí/No); COMPLIANCE_RG_RESUELVE (RH · Comité · Órgano · Único socio); COMPLIANCE_RG_ACUMULADO (calculada; suma de 12 meses de la misma fuente y el mismo sentido). COMPLIANCE_RG_DECISION agrega «Se toma nota», «Autorizado» y «No autorizado». COMPLIANCE_DI_RESPUESTAS guarda la clave de cada pregunta, no su número. **PL-49 (25/12/2026):** COMPLIANCE_CE_ACUSE y COMPLIANCE_AN_ACUSE guardan el tipo (Firma · Constancia de negativa), una por persona, versión y tipo; la constancia exige fecha, dos testigos y archivo, cuenta como acuse y nunca se muestra como firma en pantallas, tablero ni exportaciones; si la persona firma después, se conservan las dos y rige la primera fecha. COMPLIANCE_RG_SOLICITADO es obligatoria con trámite «Recibido». **Desde el 27/12/2026 (PL-61; cuestionario v1.1; sin variables nuevas):** COMPLIANCE_CE_LAVADO es obligatoria al activar; COMPLIANCE_CE_LAVADO_RESPONSABLE guarda un puesto o área, nunca el nombre de una persona; COMPLIANCE_CE_MENSAJE_FIRMA es obligatoria si hay mensaje; COMPLIANCE_CE_FORMATOS agrega, por formato, la fecha en que está listo y la versión del código |
| 13.7 | Registro de jornada v1.0 | COMPLIANCE_RJ_VERSION, _FECHA, _VENTANA_MIN (0 a 30; 15; la leen el RIT y el módulo 9), _REGISTROS_EXPEDIENTE (≥ 2; 3), _ACUSE, _ACUSE_VIGENTE, _APARTADOS_CAMBIADOS, _CONFIRMACION, _UMBRAL_EQUIPO_PCT, _EXENCION_RIESGO. **Desde el 27/12/2026 (PL-50; especificación v1.7; sin variables nuevas):** COMPLIANCE_RJ_ACUSE, tipo «Constancia de negativa», una por persona, versión y tipo (reglas, 4.8 bis). COMP-RJ lee también REGISTRO_BIOMETRICO y REPSE_EMPRESA; REGISTRO_JORNADA_EXENTO ya no activa texto en COMP-RJ. Sin la ventana depositada en el RIT, los registros dentro de los minutos configurados no cuentan para la conducta 21, y un «No» desmentido por una aclaración deja de contar |
| 13.9 | Eventos de Axia Compliance hacia Axia CYA (19/12/2026; decisión Y1 del usuario) | COMPLIANCE_EVENTO_FUNCION_INICIO y COMPLIANCE_EVENTO_FUNCION_FIN (persona, fecha y función: persona consejera · padrón del subcomité · Comité · persona de enlace · TI; desde el 23/12/2026, padrón de investigación · recibe por puertas abiertas · conduce · asigna o programa vehículos, PL-41) y COMPLIANCE_EVENTO_HIBRIDO_INICIO (persona, fecha y modalidad). **Nunca llevan datos de un folio ni se disparan por COMPLIANCE_INVESTIGADOR_DESIGNADO, por la exclusión de una persona en un caso ni por una constancia vencida.** Axia CYA los lee para POLCAP_DISPARADORES. Validación V18 del canal: al registrar COMPLIANCE_INVESTIGADOR_DESIGNADO se lee POLCAP_VIGENCIA_ESTADO de CP-3; bloquea con Axia Compliance activa y solo avisa en la variante para clientes que solo tienen Axia NOMs |
| 13.10 | Cambios del 21/12/2026 | COMPLIANCE_AD_CONFIRMACION_FORMA (evento, por prueba); COMPLIANCE_ENTORNO_PROPUESTA (evento, por folio de entorno); COMPLIANCE_AD_PRUEBA_MOTIVO agrega «Antes de iniciar el servicio»; COMPLIANCE_RJ_VENTANA_MIN se bloquea con RIT_VENTANA_REGISTRO = Sí; la prueba diaria de alcohol no lleva variables de Axia Compliance (solo la política). Cláusula para contratistas: COMPLIANCE_CN_VERSION (configuración, por empresa), COMPLIANCE_CN_FORMA y COMPLIANCE_CN_FECHA (evento, por contratista y centro). REF_ART_51 es de la familia REF_ART_n de Axia RH (6.1). **Desde el 27/12/2026 (PL-59; especificación de COMP-CN v1.0):** COMPLIANCE_CN_FIRMANTE_NOMBRE (evento, por hoja; texto, obligatoria; propone CT_REPRESENTANTE_NOMBRE), COMPLIANCE_CN_ARCHIVO (evento, por firma; PDF con huella), COMPLIANCE_CN_CONFIRMA (evento, por contrato; Sí, con usuario y fecha; no se pide en CC-1 ni CC-2), COMPLIANCE_CN_CUBRE (evento, por firma; lista de CT_FOLIO o, sin Axia NOMs, centro y CT_TRABAJOS), COMPLIANCE_CN_MEDIDAS (evento, por contratista y centro; tabla) y COMPLIANCE_CN_ANIOS_CONSERVACION (configuración de la plataforma, con vigencia; 10, mínimo 10) |
| 13.11 | Código de vestimenta v1.0 (22/12/2026, PL-17; tipos y validaciones: corte del hilo 9, VIII) | **Configuración propia:** COMPLIANCE_VS_ESTANDAR, _DIA_LIBRE, _PUESTOS_UNIFORME, _PUESTOS_ATENCION, _APARIENCIA, _DIAS_RESPUESTA_AJUSTE (1 a 10 días hábiles; 5), _MESES_ORIENTACION (6 a 24; 12), _VERSION, _FECHA. **Evento:** COMPLIANCE_VS_APARTADOS_CAMBIADOS (por versión); COMPLIANCE_VA_AJUSTE, _HASTA, _MOTIVO (sensible), _ALTERNATIVA, _MOTIVO_NEGATIVA, _FECHA_SOLICITUD, _FECHA_RESPUESTA, _RESPONDE; COMPLIANCE_VS_ORIENTACION (persona, regla, fecha y jefatura; nombre que fija la plataforma). **Especificación v1.1, 12.3 (23/12/2026, PL-26):** COMPLIANCE_VS_ACUSE, _ACUSE_VIGENTE, _APARIENCIA_AVISO, _ORIENTACION_ESTADO, _ORIENTACION_RESOLUCION, _FLEX_AVISO y _REVISION_SEMESTRE; COMPLIANCE_VA_ESTADO, _CONSENTIMIENTO (obligatorio antes de enviar), _CONSTANCIA (sensible) y _SUSPENSION. **Desde el 27/12/2026 (PL-57; especificación v1.3):** por solicitud de ajuste, COMPLIANCE_VA_CAUSA_NEGATIVA (Seguridad o higiene · Derechos de otras personas · Carga desproporcionada) y COMPLIANCE_VA_ALTERNATIVAS_REVISADAS (texto, hasta 300), obligatorias al negar. COMPLIANCE_VS_ACUSE, tipo «Constancia de negativa», una por persona, versión y tipo (reglas, 4.8 bis). COMPLIANCE_VS_ORIENTACION_RESOLUCION y _ESTADO agregan «Se atiende por el canal», sin el folio de la denuncia |
| 13.12 | Prevención de la fatiga v1.0 (22/12/2026, PL-18; corte del hilo 10, VIII) | **Configuración propia:** COMPLIANCE_PF_HORAS_DESCANSO (10 a 12; 11), _HORAS_CONTINUAS (2 a 5; 4), _MINUTOS_CONDUCCION (15 a 60; 30; mínimo 30 con _AUTOTRANSPORTE = Sí), _MINUTOS_PAUSA (10 a 60; 15), _AUTOTRANSPORTE (Sí/No, sin valor por omisión), _PUESTOS (no se imprime; no cambia PUESTO_CRITICO_SEGURIDAD), _MESES_REGISTRO (24 a 60; 24), _VERSION, _FECHA. **Evento:** COMPLIANCE_PF_AVISO y COMPLIANCE_PF_EXCEPCION (campos cerrados, sin datos de salud); COMPLIANCE_PF_APARTADOS_CAMBIADOS. **Especificación v1.1, 13.2 y 13.3 (23/12/2026, PL-29):** COMPLIANCE_PF_PUESTOS lleva la tarea de cada puesto (Conducir · Maquinaria · Ambas) y la casilla «Ningún puesto»; _AVISO y _EXCEPCION, con los campos de 13.2. Nuevas: COMPLIANCE_PF_ACUSE, _ACUSE_VIGENTE (por persona y apartado), _RETIRO_VIGENTE (calculada, Sí/No; la lee la entrega de vehículos, sin motivo), _AVISO_FALTANTE, _REVISION y _DIAGNOSTICO (Sí · No · En proceso). COMPLIANCE_PF_DIAGNOSTICO se precarga de NOM030_PAUSAS_DX (15) y pide motivo al corregirse; la corrección no se sobrescribe (PL-43). **Desde el 27/12/2026 (PL-53; especificación v1.3; sin variables nuevas):** COMPLIANCE_PF_ACUSE, tipo «Constancia de negativa», una por persona, versión y tipo (reglas, 4.8 bis). COMPLIANCE_PF_AVISO agrega la medida «Retiro con pago», atención médica (Sí/No), quién lo recibió (Jefatura · A cargo del turno · RH) y, al conducir fuera de la localidad, «Se envía relevo» u «Hospedaje autorizado» |
| 13.13 | Carátula de las políticas v1.0 (22/12/2026, PL-19; `axia-compliance/modelos/Carátula de las políticas.md`) | **Evento, por documento y versión:** COMPLIANCE_POL_HISTORIAL (tabla: documento, versión, fecha de vigencia, resumen de hasta 160 caracteres, apartados, quién autorizó; no se edita después de la firma), COMPLIANCE_POL_REVISO_NOMBRE, _PUESTO y _FECHA (las llena el sistema con quien marca «Revisada»). **Configuración propia:** COMPLIANCE_CD_FECHA, COMPLIANCE_PR_FECHA (no anterior a COMPLIANCE_PROTOCOLO_ACUERDO_FECHA) y COMPLIANCE_CI_FECHA. **Cambio de momento:** las _FECHA de vigencia de COMP-CE, AN, TI, EM, RJ, HJ, VS, PF, VH y VT se capturan antes de «Listo para firma», no al publicar; si la firma llega después de esa fecha, se pide otra y se regenera. No cambian de nombre, nivel ni tipo. **23/12/2026:** COMPLIANCE_POL_HISTORIAL admite también NOM035-PO y NOM037-PT, aunque el cliente solo tenga Axia NOMs |
| 13.14 | Vehículos v1.0 (22/12/2026, PL-20; corte del hilo 11, VIII) | **Configuración propia:** COMPLIANCE_VH_RESPONSABLE, _RESPONSABLE_TELEFONO, _GPS (sin valor por omisión), _GPS_CONSULTA, _GPS_DIAS (30 a 180; 90), _PROPIO, _MESES_REGISTRO (24 a 60; 24), _REVISION_MESES (1 a 12 o vacía), _VERSION, _FECHA. **Por vehículo:** COMPLIANCE_VH_DESCRIPCION, _PLACAS, _NIV, _ASEGURADORA, _ASEGURADORA_TELEFONO, _POLIZA, _POLIZA_VENCE. **Por persona:** COMPLIANCE_VH_LICENCIA_TIPO, _NUMERO, _VENCE. **Evento:** COMPLIANCE_VH_FALLA, _MULTA, _SINIESTRO, _APARTADOS_CAMBIADOS; los campos COMPLIANCE_VR_* de COMP-VR y COMPLIANCE_VL_* de COMP-VL (los fija cada modelo). Lee VEHICULOS_ASIGNADOS (1). **Especificación v1.1, 12.2 y 12.3 (23/12/2026, PL-27 y PL-34):** COMPLIANCE_VH_GPS ya admite Sí, pero no activa ningún equipo: el candado está en COMPLIANCE_VH_GPS_VEHICULO (por vehículo), que solo admite Sí si quien lo conduce tiene AVISO_GPS_FECHA y firmó en esa fecha o después la versión de COMP-VH con localización. COMPLIANCE_VH_PROPIO se ofrece también con VEHICULOS_ASIGNADOS = No (versión corta de COMP-VH). Columnas de _FALLA, _MULTA y _SINIESTRO: 12.2. Nuevas: COMPLIANCE_VH_ALCANCE, _ROL, _ACUSE, _ACUSE_VIGENTE, _HABILITADA, _LICENCIA_ESTADO, _TIPO, _LICENCIA_REQUERIDA, _TARJETA_VENCE, _VERIFICACION_VENCE, _ESTADO, _PROPIO_REGISTRO, _PROPIO_VIGENTE, _GPS_CONSULTA_REGISTRO, _GPS_ELIMINACION_FECHA, _BITACORA y _FECHA_LIMITE. _APARTADOS_CAMBIADOS guarda la clave del apartado del modelo, no el número impreso, y la versión, completa o corta (PL-41). **Desde el 27/12/2026 (PL-54; especificación v1.4, 12.4):** por persona, COMPLIANCE_VH_LICENCIA_PERMANENTE (Sí/No; No) y COMPLIANCE_VH_LICENCIA_REVISADA (fecha y evidencia; solo con la anterior en Sí). Por devolución, COMPLIANCE_VR_DEVOLUCION_SIN_FIRMA y COMPLIANCE_VL_DEVOLUCION_SIN_FIRMA (no estuvo presente · no quiso firmar · vacío), COMPLIANCE_VR_TESTIGO_1 y _2 y COMPLIANCE_VL_TESTIGO_1 y _2, cada una con _PUESTO, y COMPLIANCE_VL_DEVOLUCION_REVISADA (fecha y hora). Por persona y viaje, COMPLIANCE_VH_RENTADO (tabla). COMPLIANCE_VH_ACUSE, tipo «Constancia de negativa», una por persona, versión y tipo (reglas, 4.8 bis); COMPLIANCE_VH_ESTADO agrega «Por revisar» |
| 13.15 | Viáticos y traslados v1.0 (22/12/2026, PL-21; corte del hilo 12, VIII) | **Configuración propia:** COMPLIANCE_VT_ACTIVA, _RESPONSABLE y _AUTORIZA_PUESTO (distintas), _TARJETA y _ANTICIPO (sin valor por omisión), _TARJETA_TELEFONO, _EXTRANJERO, _DIAS_AVISO (3), _DIAS_COMPROBACION (5), _DIAS_REVISION (3), _DIAS_REEMBOLSO (5), _PROPINA_MAX (0 a 15 %; 10), _VERSION, _FECHA. **Límites con vigencia, que define la Empresa:** COMPLIANCE_VT_ALIMENTOS_DIA, _HOSPEDAJE_NOCHE, _HOSPEDAJE_NOCHE_ALTA, _CIUDADES_ALTAS, _TRANSPORTE_DIA, _LAVANDERIA_SEMANA, _TARIFA_KM, _ALIMENTOS_DIA_EXT, _HOSPEDAJE_NOCHE_EXT, _LIMITES_FECHA. **Evento:** COMPLIANCE_VT_APARTADOS_CAMBIADOS y los campos COMPLIANCE_VC_* de COMP-VC (los fija el modelo); COMPLIANCE_VC_FOLIO es el DOC_FOLIO de ese documento; COMPLIANCE_VC_TARJETA_TERMINACION, solo cuatro dígitos. **Especificación v1.1, 12.3 (23/12/2026, PL-28):** configuración propia COMPLIANCE_VT_PUESTOS y COMPLIANCE_VT_AJUSTES (solo Consultoría); evento COMPLIANCE_VT_LIMITES_REVISION, _ACUSE, _TARJETA_LISTA, _TARJETA_ESTADO, _CARGO, COMPLIANCE_VC_TIPO, _ESTADO, _GASTO_ESTADO, _PASO, _CONDUCE, _IMPEDIMENTO, _URGENCIA, _EMERGENCIA, _HABITACION_ACUERDO, _KM y _VENCIDO_RESOLUCION; calculadas COMPLIANCE_VT_ALCANCE, _ACUSE_VIGENTE, COMPLIANCE_VC_SALDO, _AUTORIZA_SELLO, _AUTORIZA_2_SELLO y _REVISA_SELLO. Valores iniciales de VIATICOS_LIMITES_FISCALES: 12.4, que coteja Administración AEXIS al cargarlos. **Desde el 27/12/2026 (PL-55; especificación v1.3, 12.3):** calculadas, COMPLIANCE_VC_RECURSOS (Sí/No), _TOTAL_RETIROS (importe), _PERIODO (texto), _CONFIRMA, _CONFIRMA_SELLO, _EXCESO y _EXCESO_SELLO (texto); evento, COMPLIANCE_VC_GASTO_ORDEN (por gasto; obligatoria en Traslados) y COMPLIANCE_VC_SIN_ADELANTO (por concepto; Sí/No, sin causa). COMPLIANCE_VT_ACUSE, tipo «Constancia de negativa», una por persona, versión y tipo (reglas, 4.8 bis). El plazo de conservación corre desde el cierre fiscal del ejercicio (PAGO_CONSERVACION_ANIOS) |
| 13.16 | Cambios del cliente a las políticas v1.0 (22/12/2026, PL-22; tipos y validaciones: `axia-compliance/especificaciones/Cambios del cliente a las políticas - Regla común.md`, 11) | **Evento:** COMPLIANCE_CAMBIO_LISTA (por documento), COMPLIANCE_CAMBIO_ESTADO, _REVISION (11 respuestas), _RESULTADO, _OBLIGA y _ACEPTACION (nunca Consultoría; con advertencia, solo REP_NOMBRE). **Configuración de la plataforma:** COMPLIANCE_CAMBIO_DIAS (días hábiles, mayor que 0; 5). La clave, la marca (Fijo · Con opciones · Modificable; vacía = Fijo) y el motivo de cada numeral, y el tipo de actualización (Mejora · Obligatorio), son datos de la plantilla, no variables. **Ajustes a numerales con opciones (23/12/2026, PL-33):** COMPLIANCE_CE_AJUSTES, COMPLIANCE_AN_AJUSTES, COMPLIANCE_TIC_AJUSTES y COMPLIANCE_RJ_AJUSTES, configuración propia, solo Consultoría; tabla de clave del numeral y valor, con lista cerrada, igual que COMPLIANCE_VT_AJUSTES. No se publica si cambió un numeral con parámetro y Consultoría no lo confirmó. COMPLIANCE_AN_AJUSTES incluye el parámetro AN-5.2-e (PL-44) |
| 13.17 | Puertas abiertas v1.0 (22/12/2026, PL-23; corte del hilo 13, VIII) | **Configuración propia:** COMPLIANCE_PA_ACTIVA (Sí/No; No; desde el 23/12/2026, solo admite Sí con CANAL_DENUNCIAS_PLATAFORMA = Sí), _DIAS_CITA (1 a 5 días hábiles; 3), _DIAS_RESPUESTA (5 a 15 días hábiles; 10), _DIRECCION_ESPACIO (hasta 120 caracteres; opcional), _MESES_REGISTRO (12 a 36; 12), _VERSION, _FECHA (se fija antes de firmar, 13.13). **Evento:** COMPLIANCE_PA_ASUNTO (solo asuntos pendientes de respuesta) y COMPLIANCE_PA_APARTADOS_CAMBIADOS. **Especificación, 13.2 y 13.3 (23/12/2026, PL-31):** COMPLIANCE_PA_ASUNTO agrega los campos de 13.2. Configuración propia: COMPLIANCE_PA_DIRECCION (1 a 3 personas) y COMPLIANCE_PA_RIT_DOBLE. Calculadas: COMPLIANCE_PA_RECIBE y COMPLIANCE_PA_ACUSE_VIGENTE. Evento: COMPLIANCE_PA_PETICION (sin campo de tema), COMPLIANCE_PA_ACUSE y COMPLIANCE_PA_INFORME (sin nombres). **Desde el 27/12/2026 (PL-56; especificación v1.1):** COMPLIANCE_PA_ACUSE, tipo «Constancia de negativa», una por persona, versión y tipo (reglas, 4.8 bis), solo para quienes reciben. COMPLIANCE_PA_PETICION agrega el ajuste para comunicarse (texto, opcional, hasta 120) y «avisó que no puede atender» (Sí/No) |
| 13.18 | Trabajo flexible v1.0 (22/12/2026, PL-24; corte de la política de trabajo flexible, VIII) | **Configuración propia:** COMPLIANCE_TF_VERSION, _FECHA (se fija antes de firmar, 13.13), _DIAS_EMERGENCIA (5 a 30 días naturales; 15), _AVISO_DIAS (5 a 30 días naturales; 15; con días en casa, propone TELE_AVISO_DIAS). **Evento:** COMPLIANCE_TF_ACUERDO_FECHA (por versión del apartado 3; ≤ hoy, con acta o constancia; vacía, alerta ámbar sin bloquear), _CONSULTA (por área y cambio de horario), _CONSULTA_ANUAL (por centro y año, sin nombres; grupos de menos de 3 personas no se separan), _EMERGENCIA (por persona; sin texto libre ni datos médicos), _ACUSE, _ACUSE_VIGENTE, _APARTADOS_CAMBIADOS, _REVISION_FECHA; COMPLIANCE_TS_FOLIO (es el DOC_FOLIO de COMP-TS), COMPLIANCE_TS_TIPO (Horario flexible · Horario temporal), COMPLIANCE_TS_SOLICITUD_FIN. **Especificación v1.1, 12.2 y 12.3 (23/12/2026, PL-32):** _ACUERDO_FECHA, _CONSULTA, _CONSULTA_ANUAL, _EMERGENCIA y COMPLIANCE_TS_SOLICITUD_FIN, con las precisiones de 12.2 (la vía directa con RH, hasta 90 días naturales). Nuevas: COMPLIANCE_TF_DEBE_FIRMAR (calculada, por persona); COMPLIANCE_TS_ORIGEN y COMPLIANCE_TF_PETICION_RH (evento; solo RH con DATOS_SENSIBLES_ACCESO; no se imprimen ni pasan a otra línea). COMPLIANCE_TS_TIPO no se muestra a la jefatura ni se exporta: la leyenda es «Horario autorizado». _APARTADOS_CAMBIADOS guarda la clave del apartado del modelo, no el número impreso (PL-41). COMPLIANCE_TF_CONSULTA agrega origen (Trabajo flexible · Rol · Cambio de jornada) y la respuesta a «¿Ya se consultó?» (PL-43). **Desde el 27/12/2026 (PL-52; especificación v1.4, 12.3):** COMPLIANCE_TF_GUARDIA (configuración propia, por centro y turno; usuario activo y teléfono de quien recibe los avisos de emergencia sin personal de RH, distinto de la jefatura del turno; no se imprime). COMPLIANCE_TF_ACUSE, tipo «Constancia de negativa», una por persona, versión y tipo (reglas, 4.8 bis). COMPLIANCE_TF_EMERGENCIA agrega dos valores de relevo (La asumió la jefatura · Se detuvo la tarea) y la explicación de quien no comprobó |
| 13.19 | Investigación y resolución de faltas v1.3 (23/12/2026, PL-25, PL-30, PL-34 y PL-40; tipos y validaciones: especificación, 12.2 y 12.3) | **Configuración propia:** COMPLIANCE_IN_VERSION, _FECHA (se fija antes de firmar, 13.13), _APARTADOS_CAMBIADOS, _REVISION_FECHA, _INVESTIGADORES (lista). **Evento, en el expediente:** COMPLIANCE_IN_INVESTIGADOR, _DECLARACION, _AVISO, _APOYO, _LIMITE_INFORME, _SEGUIMIENTO, _ACUSE, _ESTADO, _TIPO, _COMO_SUPO, _PRUEBAS, _PLAN, _ACARGO_UA, _LIMITE_AJUSTE, _APOYO_FECHA, _APOYO_FIN, _AMPLIACION, _SININFORME_MOTIVO, _FIN_RELACION, _CAUSA, _CORRECCION y _RH_SUSTITUTO (persona y fecha de designación). **En el folio, solo Unidad de Atención:** COMPLIANCE_IN_VINCULO; nunca se expone a la Empresa. **Campos de los formatos:** COMPLIANCE_AE_* (con _EXTERNA, calculada; _AVISO, _TRANSFERENCIA y _SENSIBLES), COMPLIANCE_II_* y COMPLIANCE_RA_* (con _CASOS, _ESTADO, _FECHA_LIMITE y _RESERVADA). COMPLIANCE_IN_ASUNTO y COMPLIANCE_IN_INFORME (13.6) **son de integridad, no de este procedimiento**, aunque compartan prefijo: no se reutilizan. **Especificación v1.4, 12.3 (PL-42), todas de evento:** COMPLIANCE_AE_CONTACTO (correo o teléfono; obligatoria con una persona externa; no se imprime ni se exporta), COMPLIANCE_AE_LEIDA (Sí/No; No por omisión; con Sí, dos testigos), COMPLIANCE_II_SIN_MEDIDA (calculada: No · No trabaja en la Empresa · Terminó la relación de trabajo · Venció la fecha límite · No se identificó a la persona), COMPLIANCE_II_COMPLEMENTA (folio del informe original) y COMPLIANCE_RA_EJEMPLAR (calculada: Dirección · Órgano de administración) |
| 13.20 | Canal, protocolo y acta de cierre: cambios del 23/12/2026 (PL-35, PL-38 y PL-39; especificación del canal v1.10) | **Evento, por folio:** COMPLIANCE_ACTA_AUDIENCIA (Compareció · No asistió · No se celebró; obligatoria), COMPLIANCE_ACTA_AUDIENCIA_CAUSA (texto; obligatoria con «No se celebró»), COMPLIANCE_IDENTIDAD_CONSENTIMIENTO (Sí/No, con fecha de otorgamiento y de retiro; vacía cuenta como No). **Evento, por empresa:** COMPLIANCE_DERECHOS_SOLICITUD (folio opcional, tipo, fecha, vencimientos según ARCO_PLAZOS, ampliación y resultado; solo Unidad de Atención). **Configuración propia:** COMPLIANCE_AVISO_VERSION y COMPLIANCE_AVISO_FECHA (las fija la publicación del aviso; cada folio guarda la versión que se mostró). **Desde el 27/12/2026 (PL-56 y PL-62; especificación del canal v1.12):** COMPLIANCE_QUEJA_REGISTRA_SENALADO (evento, por registro; Sí/No, sin valor por omisión y obligatoria en «La recibí de otra persona» y en «Canalizar»; con Sí, quien captura ve el folio y nunca la clave; la lee solo la Unidad de Atención). El acuse de COMP-PR, tipo «Constancia de negativa», una por persona, versión y tipo (reglas, 4.8 bis) (PL-63) |
| 13.21 | Política de prevención de riesgos psicosociales, COMP-PO-035 v2.0 (27/12/2026, PL-58 y PL-60; especificación v1.0) | COMPLIANCE_PO_ACUSE (evento, por persona y versión; Registro de lectura · Acuse impreso · Constancia ante dos testigos, con fecha, hora, archivo y testigos, que no pueden ser la jefatura de la persona), COMPLIANCE_PO_ACUSE_VIGENTE (calculada, por persona y fecha; Sí/No, con la versión que le obliga), COMPLIANCE_PO_SIN_PROTOCOLO (evento, por versión; persona, fecha y hora de la confirmación del representante legal) y COMPLIANCE_PO_EVALUACION (configuración propia, solo sin Axia NOMs; Hecha y vigente · En proceso · No se ha hecho, con fecha y archivo opcional). Se genera de su propio modelo, sin condiciones: ya no lee PLANTILLA_NUM ni se arma con NOM035-PO. Usa, **también sin Axia NOMs**, NOM035_RESPONSABLE, NOM035_CONTACTO_CANALIZACION, NOM035_CANALIZACION_DESTINO, NOM035_VALORACION, NOM035_BITACORA_ACCESOS y NOM035_POLITICA_*, que siguen siendo de Axia NOMs y no se recapturan si después se contrata |
| 13.22 | Catálogo de políticas por cliente v1.0 (27/12/2026, PL-63; `axia-compliance/especificaciones/Catálogo de políticas por cliente.md`) | **Configuración de la plataforma, igual para todas las empresas:** COMPLIANCE_CATALOGO (tabla, con vigencia por fila; no se activa una fila incompleta), con COMPLIANCE_CAT_ID (única), _NOMBRE, _LINEA, _CONDICION, _OBLIGACION (Ley · Reglamento · Recomendable · Estratégica, con su fuente), _FIRMA_EMPRESA, _QUIEN_FIRMA, _QUIEN_LEE, _FORMATOS, _POLCAP, _CMP, _ETAPA, _DEPENDE_DE, _PLAZO_RIT, _REVISION, _CONSERVACION y _VIGENTE_DESDE. **Calculadas:** COMPLIANCE_PAQUETE (empresa; documento, motivo, etapa y estado: Por generar · En proceso · Publicado · Ya no aplica) y COMPLIANCE_PAQUETE_ACUSE (por persona y documento; Firma · Lectura · Ninguno). **Empresa, por etapa:** COMPLIANCE_ETAPA_FECHA (fecha, la edita Consultoría; avisa si pasa de DIAS_EMISION_POLITICAS). NOM037_REQUIERE y NOM037_POLITICA (de Axia NOMs, sin cambio) se calculan también con Axia Compliance Activa y sin Axia NOMs |
| 13.8 | Tipos de folio (DOC_FOLIO_TIPO) | COMP-IA (informe anual), COMP-CI (lineamientos del Comité y Anexo 1), COMP-TR, COMP-TD, COMP-DI, COMP-RG, COMP-RX, COMP-CC y COMP-AC; desde el 22/12/2026, COMP-VA, COMP-VR, COMP-VL, COMP-VC y COMP-TS; desde el 23/12/2026, COMP-AE, COMP-II y COMP-RA |

---

## 14. Variables de Axia REPSE (19/12/2026)

Prefijo REPSE_ compartido (12.1): las que ya existen son de Axia RH; estas son de Axia REPSE. **Tipo, validación y lo que activan: la sección VI del corte de cada función** (`axia-repse/cortes/`), que manda. Las CLIENTE_ nuevas de F2 las registra Axia RH.

| Función | Configuración propia | Eventos | Calculadas |
|---|---|---|---|
| F1 Registro | REPSE_AVISOS (historial de avisos de registro), REPSE_RESPONSABLE (usuario; obligatorio al contratar la línea), REPSE_TABLA_PLAZOS y REPSE_TABLA_REQUISITOS (tablas con vigencia administradas por AEXIS) | REPSE_TRAMITES, REPSE_NOTIFICACIONES (con autoridad: STPS · IMSS · INFONAVIT · SAT, y tipo «Requerimiento de corrección de informe»), REPSE_REVISIONES | REPSE_AVISO_NUMERO, REPSE_AVISO_FECHA, REPSE_VENTANA_INICIO, REPSE_VENTANA_FIN, REPSE_ESTADO (Vigente · Vencido con renovación en trámite · Vencido · Cancelado; la leen F2 y, por encargo, el módulo R de Axia RH) |
| F2 Contratos | REPSE_CONTRATOS (entidad) con REPSE_CONTRATO_NUMERO, _FECHA, _VIA, _INICIO, _FIN, _ACTIVIDADES, _LUGARES, _MONTO, _TERCERO, _ENTREGAS, _EVIDENCIA, _NO_CONTRATACION, _DOCUMENTOS, _COORDINADOR, _CONTACTO; REPSE_MARGEN_PERSONAS (%, 20) | REPSE_CONTRATO_VERIFICACION, REPSE_CONTRATO_REVISION | REPSE_CONTRATO_NUM_SISUB (22/12/2026; entero consecutivo por Empresa; se asigna la primera vez que el contrato entra al SISUB, no cambia ni se reutiliza; F4 v1.6, 3.4), REPSE_CONTRATO_PERSONAS, REPSE_CONTRATO_ESTADO, REPSE_RENOVACION_FECHA, REPSE_RENOVACION_FOLIO |
| F4 Obligaciones periódicas | REPSE_CFDI_INGRESOS (entidad), REPSE_RESPONSABLE_INFORMES y REPSE_RESPONSABLE_PAQUETES (opcionales; por omisión REPSE_RESPONSABLE), REPSE_TABLA_CONSECUENCIAS (tabla con vigencia administrada por AEXIS) | REPSE_CARGAS, REPSE_INFORMES, REPSE_PAQUETES (su envío usa NOTIF_ENVIO_EXTERNO) | — |
| F5 Materialidad | REPSE_UMBRAL_REFORZADO (%, 10); del contrato: REPSE_CONTRATO_FACTORES, _ORIGEN, _RESPONSABLE | REPSE_EXPEDIENTES, REPSE_EVIDENCIAS (no se editan ni se borran), REPSE_CONFIRMACIONES (por enlace, notificaciones 10) | REPSE_CONTRATO_NIVEL, REPSE_CONGRUENCIA |
| F3 Contratante (21/12/2026) | Catálogo REPSE_PROVEEDORES con REPSE_PROVEEDOR_RAZON_SOCIAL, _RFC, _TIPO_PERSONA, _CORREO, _FOLIO, _AVISO_NUMERO, _AVISO_FECHA, _VIGENCIA, _ACTIVIDADES, _DOMICILIO, _REP_NOMBRE, _REP_CARACTER; REPSE_RESPONSABLE_PROVEEDORES, REPSE_AUTORIZADOR_EXCEPCIONES (distinto del responsable), REPSE_DESTINO_PAGOS, REPSE_DESTINO_FISCAL | REPSE_PROVEEDOR_VERIFICACIONES, _RECLAMACIONES; REPSE_CFDI_RECIBIDOS, REPSE_PAGO_VISTO_BUENO, REPSE_DOC_PROVEEDOR; en contratos: REPSE_CONTRATO_POSICION, _PROVEEDOR, _PERSONAL_PROVEEDOR, _AREA_USUARIA. Cambian: REPSE_REVISIONES (renglón por proveedor), REPSE_NOTIFICACIONES (tipo «Requerimiento a la Empresa como responsable solidaria»), REPSE_CONFIRMACIONES (origen «Área usuaria»), REPSE_CONTRATO_FACTORES (factores de F3-5) | REPSE_PROVEEDOR_ESTADO, REPSE_PROVEEDOR_RIESGO |
| F6 Inspecciones y revisiones (21/12/2026) | REPSE_ATIENDE_VISITAS (persona designada, suplente y documento de facultades, por domicilio) | REPSE_DILIGENCIAS (ligado a REPSE_NOTIFICACIONES, que suma los tipos de diligencia); REPSE_EMISIONES (no se edita; NSS solo con inspección informada por el Cliente) | REPSE_PREPARACION (nunca disponible para plantillas exhibibles) |
| F7 Autodiagnóstico (21/12/2026) | REPSE_AUTODIAG_BANCO, REPSE_AUTODIAG_BANCO_VERSION | REPSE_AUTODIAG_RUTA, _MUESTRA, _ORIENTACION | REPSE_AUTODIAG_SEMAFORO, _AREAS, _AREAS_ROJO, _AREAS_AMBAR, _AREAS_VERDE, _SENALES, _HALLAZGOS, _VENCIMIENTO, _VENTANA_INICIO, _VENTANA_FIN; T1_MIN_PESOS y T1_MAX_PESOS (calculadas con T1_MIN_UMA, T1_MAX_UMA y la tabla de la UMA) |
| Contrato de la prestadora (21/12/2026) | REPSE_CONTRATO_OBJETO, _CONCEPTO_FACTURA, _MODALIDAD_PAGO (Por evento · Iguala · Mixto; obligatoria, sin valor por omisión), _LUGAR_FIRMA, _ANEXO_B_FECHA (una por versión del Anexo B), _SERVICIO_PRECIO (por servicio), _COTIZACION (PDF, opcional), _ENTREGA_OTRA_PERIODICIDAD. REPSE_CONTRATO_MONTO es obligatoria solo con modalidad Iguala o Mixto. REPSE_CONTRATO_VIA: en posición Prestadora, Modelo de la Empresa · Contrato de la contraparte; «con Anexo REPSE» solo en posición Contratante (segunda etapa). Campos de listas que ya existen, no variables: REPSE_CONTRATO_SERVICIO_DESCRIPCION y _SERVICIO_ACTIVIDAD (de REPSE_CONTRATO_ACTIVIDADES), REPSE_CONTRATO_LUGAR_NOMBRE, _LUGAR_TIPO, _LUGAR_DOMICILIO y _LUGAR_PERSONAS (de REPSE_CONTRATO_LUGARES), REPSE_CONTRATO_ENTREGA_OTRA (de REPSE_CONTRATO_ENTREGAS) | — | REPSE_AVISO_ARCHIVO (PDF del aviso vigente, de REPSE_AVISOS); REPSE_RENOVACION_ACUSE (de REPSE_TRAMITES) |

Las tablas REPSE_TABLA_PLAZOS y REPSE_TABLA_CONSECUENCIAS reúnen los renglones de los cortes F1, F2 (VI.6), F4 (VI.9) y F5 (VI.8), y desde el 21/12/2026 los de F3 y F6 (VI.8). REPSE_PAQUETES guarda además la versión del aviso de privacidad enviada. Tipos de documento: CS-1, CS-3 (prórroga), CS-4 (Anexo B actualizado), CS-5 (terminación) y CS-6 (convenio modificatorio) de la prestadora; CC-1 y CC-2 de la contratante (segunda etapa); EV-1 a EV-3 (modelos de evidencia). Las emisiones de F6 llevan el tipo de folio REPSE-EM con subtipos CON (constatación), INS (inspección de subcontratación), LUG (inspección en un lugar), REV (revisión fiscal o de seguridad social) y CLI (carpeta del Cliente). Variables que decide Axia RH y se registran cuando las confirme: CLIENTE_ACTA_DATOS, CLIENTE_REP_PODER_DATOS, CLIENTE_CURP, CLIENTE_TELEFONO, PATRON_ACTA_DATOS, REP_PODER_DATOS y PATRON_CUENTA_COBRO (ya confirmadas el 21/12/2026: sección 6.1).

---

## 15. Variables de Axia NOMs registradas por encargo (19/12/2026)

Tipo, validación y lo que activan: la especificación de cada NOM, que manda.

| NOM | Nombres | Fuente |
|---|---|---|
| NOM-030 v1.2 | NOM030_RUTA_PASO, NOM030_DX_DISPONIBLE, ACC_EPP_REF, valor «Análisis de EPP» de DX_ORIGEN, las EXP_ del diagnóstico, MATRIZ_EXAMENES_PUESTO, NOM030_EM_PERIODICIDAD_PUESTO, CENTRO_MEDICINA_MODALIDAD, CENTRO_MEDICINA_SUBTIPO, _PROVEEDOR, _MEDICO y _CONTRATO, y las periodicidades de exámenes de la tabla de plazos. Tabla **MATRIZ_EXAMENES_NOM** con vigencia, administrada por AEXIS (editor de tablas globales), con la carga inicial EXN-009-01, EXN-011-01, EXN-011-02 y EXN-036-01. Cuando cambie una precarga, aviso a Axia Compliance (COMPLIANCE_SERVICIO_MEDICO_* se precarga de CENTRO_MEDICINA_*) | Especificación de la NOM-030 v1.2, 8 bis, 13 y 16 |
| NOM-030 v1.3 (23/12/2026) | **Evento del diagnóstico, por puesto y tarea:** PAU_PUESTO, PAU_TAREA, PAU_TIEMPO_MAX, PAU_DURACION, PAU_ESTADO y PAU_FUENTE. **Derivada:** NOM030_PAUSAS_PUESTO (centro, puesto y tarea; sin nombres). **Sistema, por centro:** NOM030_PAUSAS_DX (Sí · En proceso · No · No aplica). DX_ORIGEN agrega «Tareas de riesgo» | Especificación de la NOM-030 v1.3, 13.3 |
| NOM-019 v1.2 | CSH_PLANTILLA_CENTRO (lee PLANTILLA_CENTRO_ADSCRIPCION), CSH_FOTO_PUBLICACION, CSH_PUB_DISTANCIA_*, CSH_SESION, CSH_ACUERDOS_PENDIENTES, CSH_SES_*, CSH_ACU_*, CSH_HECHOS y CSH_HECHOS_*, CSH_OPINION_EPP, CSH_MED_EPP, CSH_MED_LUGAR. Se elimina CSH_EMP_FUNCIONES | Especificación de la NOM-019 v1.2, 13, 16 y 17 |
| NOM-035 v1.3 | NOM035_ACCION_ORIGEN (evento por acción: Programa · Canal de denuncias; solo AEXIS, RH y Dirección; no se imprime); NOM035_REMITENTE lee NOTIF_REMITENTE_NOMBRE; NOM035_TRAMO lee PLANTILLA_CENTRO_ADSCRIPCION | Especificación de la NOM-035 v1.3, 3.7, 15 y 16. **v1.4 (23/12/2026):** sin variables nuevas; deja de leer SINDICALIZADO (eliminada) y cambia el texto de la acción D13 en NOM035_CATALOGO_ACCIONES |
| NOM-035 v1.5 (27/12/2026) | NOM035_VALORACION agrega el resultado «No autorizó», sin motivo ni campo para escribirlo; genera la constancia **NOM035-NA** (sin folio, a nombre de la Empresa). NOM035_POLITICA_DIFUSION guarda, en «portal con acuse», el número de personas por tipo de acuse | Especificación de la NOM-035 v1.5, 3.8 bis y 3.12 |
| NOM-037 (19/12/2026) | **NOM037_DIAS_RESPUESTA_FLEX:** configuración de Axia NOMs por empresa, en opciones avanzadas solo para AEXIS; entero de 1 a 15, 5 por omisión, días naturales; solo escribe el texto del 6.4 de NOM037-PT, sin alerta; COMP-HJ propone con él DIAS_RESPUESTA_DIAS_EN_CASA. **NOM037_TELETRABAJO_DE_HECHO:** calculada, por persona y mes calendario cerrado; Sí cuando la proporción de horas de jornada en casa del mes, según el horario de cada día, sin redondear (25/12/2026) supera el umbral de UMBRALES_NOM y TELETRABAJO_ACTIVO = No; lee los días del módulo 9 por su tipo (RH-16); no cuentan las medidas de la Empresa por causa ajena, el regreso urgente, la suspensión ni los días en instalación de cliente | Especificación de la NOM-037 |
| Autodiagnóstico, registro común del prospecto (21/12/2026; vale para Axia NOMs, Axia REPSE y, desde el 22/12/2026, Axia RH y Axia CYA) | AUTODIAG_PRODUCTO (evento del prospecto: NOMs · REPSE · RH y CYA; separa conservación, informes y reportes comerciales); AUTODIAG_PROSPECTO (con la aceptación expresa de persona física); AUTODIAG_CENTRO, AUTODIAG_CENTRO_VINCULADO, AUTODIAG_HALLAZGOS, AUTODIAG_ENVIO_ESTADO, AUTODIAG_ENVIO_FECHA, AUTODIAG_LIMITE_DIARIO y las de evento y sistema de su 9.1; AUTODIAG_AVISO_VERSION y AUTODIAG_AVISO_URL, una por producto. Tabla con vigencia administrada por AEXIS: MULTA_994_V_MIN_UMA (250) y MULTA_994_V_MAX_UMA (5,000), con fuente; calculadas con la tabla de la UMA: MULTA_994_V_MIN_PESOS, MULTA_994_V_MAX_PESOS y UMA_FECHA | Especificación del autodiagnóstico de Axia NOMs, 9; F7 de Axia REPSE |
| Autodiagnóstico de Axia NOMs | BANCO_AUTODIAGNOSTICO (tabla con versión y vigencia por fila y columna «En instalación de cliente»), AUTODIAG_BANCO_VERSION, UMBRALES_NOM, AUTODIAG_AVISO_VERSION, AUTODIAG_AVISO_URL, CONSERVACION_AUTODIAG_PROSPECTO (12 meses desde el envío del informe, con supresión automática); datos de AEXIS en la sección 11 | `axia-noms/autodiagnostico/` |
| Autodiagnóstico laboral y de capacitación, Axia RH y Axia CYA (22/12/2026; prefijo RHCYA_) | **Plataforma:** RHCYA_AUTODIAG_BANCO (tabla con versión y vigencia por fila; admite que Axia CYA publique solo el área de Capacitación), RHCYA_AUTODIAG_BANCO_VERSION. **Sistema:** RHCYA_AUTODIAG_AREAS, _AREAS_ROJO, _AREAS_AMBAR, _AREAS_VERDE. **Calculadas con la tabla del módulo 9:** RHCYA_REGISTRO_ELECTRONICO_MINIMO (251, 51 u 11; vacía antes del 1/05/2027), RHCYA_REGISTRO_ELECTRONICO_ETAPAS (texto), RHCYA_REGISTRO_ELECTRONICO_RECOMENDADO_MINIMO (251, 51 u 11) y RHCYA_REGISTRO_ELECTRONICO_RECOMENDADO_FECHA (las tres últimas, vacías con 10 personas o menos); JORNADA_MAXIMA_ANIO (horas del año en curso, de JORNADA_MAXIMA). **Evento:** RHCYA_AUTODIAG_EMPRESA_VINCULADA (la fija Consultoría AEXIS). No usa AUTODIAG_CENTRO ni AUTODIAG_CENTRO_VINCULADO: es por empresa | `axia-rh/especificaciones/autodiagnostico-rh-y-cya.md` v1.4, 5 y 10 |
| Multas de la LFT, en veces la UMA (22/12/2026) | Tabla con vigencia administrada por AEXIS, con fuente, igual que MULTA_994_V: MULTA_994_I (50 a 250), MULTA_994_II, MULTA_994_IV y MULTA_994_IV_BIS (250 a 5,000), MULTA_994_III (50 a 1,500) y MULTA_1002 (50 a 5,000); cada una con _MIN_UMA y _MAX_UMA, y _MIN_PESOS y _MAX_PESOS calculadas con la tabla de la UMA | Autodiagnóstico RH y CYA |
