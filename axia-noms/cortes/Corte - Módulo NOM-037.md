# Corte - Módulo NOM-037 (27/12/2026, actualización 14)

**Actualización 14 (27/12/2026, Cerebro):** Encargo de Axia RH del 25/12/2026, a petición del usuario el 27/12/2026. La consulta mensual del módulo 9 (v1.9, 3.1) ya entrega las horas de cada día: NOM037_TELETRABAJO_DE_HECHO se calcula solo por horas y se quita la salvedad del cálculo por días. Un registro remoto en descanso, vacaciones, permiso o incapacidad no lleva horas y no cuenta. Casos 61 y 62. Sin variables nuevas, pendientes ni contradicciones; la especificación sigue en v1.2. Lo demás, igual.

**Actualización 13 (27/12/2026, Cerebro):** Encargos de Axia Compliance del 25 y 27/12/2026, con aprobación final del usuario el 27/12/2026 (PR 221). La especificación sigue en v1.2, con Nota de Cerebro; el texto de NOM037-PT no cambia.
- **Decisiones nuevas:** (1) con Axia Compliance activa y sin Axia NOMs funcionan la política y sus acuses, sin las demás filas (decisión del usuario del 27/12/2026, CP2; especificación, 3.5 bis). (2) El aviso previo a la firma se confirma con una oración más: «La Empresa debe cumplirlas por su cuenta». (3) En ese cliente, los avisos, el horario flexible, la lactancia y las sugerencias que la política ofrece desde el portal llegan como mensaje escrito a Recursos Humanos; la violencia familiar, solo al contacto designado. (4) N037-21 cuenta también la constancia de negativa ante dos testigos.
- **Variables:** ninguna nueva.
- **Dependencias:** Axia Compliance, mostrar el aviso con la oración agregada; Axia Plataforma, el mensaje a Recursos Humanos (encargos del 27/12/2026). Un cambio en el 4.4 de la política (cámara y micrófono) se avisa a Axia Compliance.
- **Pendientes y contradicciones:** se cierra el pendiente sobre los acuses de la política (sección 16, punto 2). Lo demás, igual que en la actualización 12.

**Actualización 12 (25/12/2026, Cerebro):** NOM037_TELETRABAJO_DE_HECHO se mide por horas y no por días, para seguir la decisión del usuario del 25/12/2026 sobre PORC_TIEMPO_DOMICILIO (Axia RH, cambio 47; LFT, 330-A). Los días que cuentan y los que no cuentan siguen igual. Dependencias: Axia RH, horas de cada día en la consulta mensual del módulo 9 (mientras, sigue por días); Axia Plataforma, definición en el diccionario. Sin variables nuevas ni cambios en los modelos; la especificación sigue en v1.2. Lo demás, igual.

**Nota (23/12/2026, Cerebro):** Decisión del usuario: el cuerpo de los documentos se imprime justificado; los títulos y subtítulos conservan su formato. Quedó en el apartado 0 de la especificación, sin versión nueva y sin cambiar ningún texto. Dependencia: Axia Plataforma, que lo aplica en el generador de documentos.

**Actualización 11 (23/12/2026, Cerebro):** Anexos de diagrama y documentos de referencia, aprobados por el usuario (23/12/2026). NOM037-PT lleva referencias y también diagrama, que el encargo no pedía: la política contiene el proceso de cambio de modalidad (NOM-037, 5.6). El diagrama resume los apartados 3, 4, 10 y 12. Fuentes: títulos y fechas de publicación cotejados en el DOF el 23/12/2026. Regla común: `axia-compliance/modelos/Carátula de las políticas.md`, sección 4 (decisión DR-1 del usuario, 23/12/2026). Sin variables nuevas ni contradicciones; la especificación solo lleva una nota. Lo demás, igual.

**Actualización 10 (23/12/2026, Cerebro):** Nota en la especificación, que sigue en v1.2, por los avisos de Axia Compliance del 22 y 23/12/2026. El horario flexible salió de COMP-HJ («política de trabajo híbrido») a la política de trabajo flexible (COMP-TF); quien teletrabaja lo sigue pidiendo en el 6.4 de NOM037-PT. COMP-TI v1.1 pide firma nueva y N037-21 se pone al día sola. NOM037-PT se imprime con la carátula común de las políticas (aprobado por el usuario el 23/12/2026); su texto no cambia. Sin variables nuevas. Lo demás, igual que en la actualización 9.

**Actualización 9 (21/12/2026, Cerebro):** El usuario dio la **aprobación final** a la especificación v1.2, a los modelos y a las decisiones de este módulo. Las marcas «provisional» junto a una aprobación o decisión de este corte son históricas. No cambia ningún contenido.

1. DOCUMENTO
Módulo NOM-037-STPS-2023 (teletrabajo: condiciones de seguridad y salud en el trabajo) de Axia NOMs.
Documentos del proyecto:
- «NOM-037 - Diagnóstico y diseño» (07/12/2026);
- «NOM-037 - Modelos de lista de verificación y validación» (07/12/2026): NOM037-LV, acuerdo de adopción para el acta de la NOM-019, NOM037-VL, NOM037-VL-C y NOM037-NR;
- «NOM-037 - Modelo de política de teletrabajo» (07/12/2026): NOM037-PT, con 5.2, 5.6, 5.10 y 5.13;
- «NOM-037 - Modelos de información de riesgos, avisos, mantenimiento y expediente» (08/12/2026): NOM037-IR, NOM037-AV (AV-1 a AV-3), NOM037-PM y EXP-037;
- «NOM-037 - Revisión de sencillez y flujo» (08/12/2026);
- «NOM-037 - Especificación para programación» v1.0 (08/12/2026), sustituida por
- **«NOM-037 - Especificación para programación» v1.2 (21/12/2026)**, emitida por Cerebro: conecta el módulo con fuentes que ya existen en Axia RH, la NOM-019 y Axia Plataforma. Sustituye a la v1.1 (18/12/2026), con tabla de cambios al inicio. Atiende los encargos de la revisión del 18/12/2026 (sección D): corrida 5 (13/12), instalaciones de clientes REPSE (09/12) y Axia Compliance (15, 16 y 17/12).
Orden de trabajo: el usuario adelantó la NOM-037 a la NOM-002 el 07/12/2026 (mapa, apartado 7).

2. ESTADO
**Especificación v1.2 emitida y aprobada por el usuario el 21/12/2026; aprobación final el mismo día.** No cambia obligaciones, modelos ni decisiones del usuario.
Diseño aprobado por el usuario el 07/12/2026 (provisional): P1 a P14, C-037-1 y D1 a D5.
Modelos LV, VL y política (NOM037-PT) aprobados (07/12/2026, provisionales). IR, AV, PM y EXP-037 aprobados (08/12/2026, provisionales). Todos los modelos del módulo están redactados y aprobados. Revisión de sencillez y flujo aprobada (08/12/2026, provisional). Especificación v1.0 aprobada por el usuario el 08/12/2026 (provisional). **Especificación v1.1 aprobada por el usuario el 18/12/2026. Módulo cerrado en esta conversación.** Los textos de los modelos no cambian.
Fuentes cotejadas literalmente el 07/12/2026, sobre los PDF del usuario:
- NOM-037-STPS-2023 completa: numerales 1 a 13, transitorio, tabla del 10.3 y Apéndices 1 a 3. DOF 08/06/2023; vigor 05/12/2023. Vigente según PLATIICA.
- LFT, arts. 330-A a 330-K (última reforma DOF 14/05/2026) y transitorio Segundo del decreto de 2021.
- NOM-019-STPS-2011, 7.2.
- RFSST: sin disposiciones de teletrabajo.
- PNIC 2026 y su Suplemento: no inscriben modificación de la NOM-037.

3. DECISIONES NUEVAS (provisionales, usuario, 07/12/2026)
- P1. Listado del 5.1 generado de Axia RH, sin captura; «Género» con TRAB_SEXO (D3).
- P2. Disparador: TELETRABAJO_ACTIVO (más del 40 % del tiempo; exactamente 40 no activa); el híbrido queda fuera.
- P3. Lista de verificación propia en dos secciones; un reactivo por cada elemento del cap. 7 y del 5.1.1; sin preguntas personales ni de salud; adoptada por la comisión en sesión (4.17).
- P4. Validación de la comisión por persona y lugar: Apto, Apto con medidas o No apto.
- P5. El teletrabajo no inicia sin validación; no se bloquea el alta ni la firma. Comprende D4 (nuevo ingreso: sección I como aspirante).
- P6. Un lugar por omisión; un segundo lugar solo por MOD-1 y con validación propia.
- P7. El Anexo T1 y la carta responsiva son el único registro de insumos; silla obligatoria o negativa firmada con motivos.
- P8. Programa de mantenimiento de equipos TIC.
- P9. Información de riesgos con acuse de la persona y de la comisión.
- P10. Capacitación: CAP-037-01 y CAP-037-02.
- P11. Regreso urgente por alteración de condiciones o por violencia familiar, con canal confidencial.
- P12. Avisos de la persona (6.3, 6.7 y 6.9) como formularios del portal.
- P13. Alerta de teletrabajo de hecho con el registro de jornada.
- P14. Conservación durante la modalidad y dos años después.
- D1. Esta conversación redacta la política de teletrabajo (5.2, con 5.6, 5.10 y 5.13); Axia Compliance la adopta como dueña.
- D2. Fotografías del área de trabajo obligatorias en cada lista, inicial y periódica. Si la persona se niega, no procede la autorización del teletrabajo, también en la comprobación periódica. Riesgo explicado una vez (diagnóstico, 11.1); decisión mantenida.
- D5. Comprobación periódica cada 12 meses (mes calendario), más por evento (avisos 6.3 y 6.7).
- C-037-1. La NOM-019 conserva su criterio, escrito como PORC_TIEMPO_DOMICILIO = 100; con menos, la persona es elegible.
- Modelos LV y VL: reactivos esenciales A1, A2, B1, B2, B3, C3, D1, D4 y G1; validación firmada por al menos un integrante de cada representación; una adecuación del inmueble que la Empresa no pueda hacer lleva a «No apto».
- Política (apartado G del modelo): las reuniones contra el aislamiento y la convocatoria a reuniones presenciales quedan **fuera del software** (sin variables ni alertas); la política conserva una cláusula genérica sin cifra porque el 5.2 b) y el 5.6 b) exigen que contenga el mecanismo. Respuesta al horario flexible en 5 días naturales; revisión anual de la política; violencia familiar con medidas a elección de la persona, sin pruebas y con registro solo de la medida y la fecha; solución por escrito para quien fue contratado desde el inicio en teletrabajo y no tiene un centro cercano.
- IR, AV, PM y EXP-037 (08/12/2026): la comisión recibe el aviso de acontecimiento traumático severo sin la descripción, que va al responsable de la NOM-035; **plazos internos de atención de avisos y de correctivos fuera del software** (operativos; se eliminan NOM037_DIAS_ATENCION_AVISO y NOM037_DIAS_CORRECTIVO); **sin enlace público para familiares**: el familiar se comunica con la Empresa y RH registra el aviso; fotografías, acontecimientos traumáticos, violencia familiar, lactancia y datos médicos fuera del expediente impreso.
- Criterio general del usuario (07 y 08/12/2026): lo operativo (reuniones, plazos internos de atención) no se programa.
- Revisión de sencillez (08/12/2026): ruta de seis pasos; «Prepara a cada persona»; tarjeta «Mi teletrabajo»; lista solo Sí/No, E1 a E3 como «Entendido» y sección II con «Sigue igual» o «Cambió algo»; segundo integrante confirma con un toque; **validación de la comisión sin plazo, con un solo recordatorio** al recibir la lista (ajuste del usuario); fecha de cada medida fijada por la comisión, sin valor por omisión; NOM037_DIAS_REGRESO_URGENTE y NOM037_DIAS_RESPUESTA_FLEX solo como texto de la política, sin alerta. Se eliminan NOM037_DIAS_VALIDACION y NOM037_DIAS_MEDIDAS.
- Canalización (08/12/2026): sin catálogo por estado. NOM037_CANALIZACION_VF se precarga con contactos nacionales (911 y Línea de las Mujeres, 079 opción 1) de una tabla de la plataforma con vigencia que administra AEXIS; la Empresa puede agregar instituciones locales.

Decisiones de la v1.2 (21/12/2026; Cerebro, aplicación de encargos):
- N037-19 se lee de RIT_TELETRABAJO_DEPOSITADO si el cliente tiene el RIT en Axia RH (encargo de Axia RH del 21/12/2026); sin él, captura manual; con sindicato, «No aplica».
- NOM037_TELETRABAJO_DE_HECHO lee el tipo de día de la consulta mensual del módulo 9; se retira el cálculo provisional. Un registro remoto sin tipo cuenta como día en casa.
- N037-16 se lee de CSH_PUB_DISTANCIA_MEDIO y CSH_PUB_DISTANCIA_FECHA; con sindicato y en la comisión mixta de capacitación sigue manual.
- La adopción de la lista va en CSH-11 por medio de CSH_ACUERDOS_PENDIENTES; CSH-12 es el acta de hechos del centro sin representación. Se retira «Cargar acta firmada».
- NOM037_DIAS_RESPUESTA_FLEX y NOM037_TELETRABAJO_DE_HECHO están en el diccionario (v1.27).

Decisiones de la v1.1 (18/12/2026). Aplican respuestas ya tomadas por Cerebro o por el usuario en otras líneas; ninguna cambia un modelo aprobado:
- Corrida 5 (Cerebro, 13/12/2026), incorporada: 5.3 rige solo AV-1 y AV-3; el AV-2 acepta fecha futura o pasada y con fecha pasada la comisión valida igual. Catálogos fijos (NOM037_LUGAR_TIPO, tipo de bien, catálogos de los avisos, riesgos de IR) frente a tablas de sugerencias en borrador (NOM037_PM_ACTIVIDADES, NOM037_LV_OPCIONES_RAPIDAS, NOM037_MEDIDAS_SUGERIDAS); mientras estén en borrador, la lista solo ofrece «Otro», la comisión escribe la medida y el programa de mantenimiento va en texto libre. EXP-037 en ZIP de los PDF guardados, en el orden del índice. Acuerdo de adopción como punto de la siguiente sesión; el acta lo imprime con ordinal y al firmarse registra NOM037_LV_ADOPCION y cumple N037-05; si el acta se firma sin tratarlo, el punto pasa a la siguiente sesión; transitorio: «Cargar acta firmada» mientras la NOM-019 no tenga el lugar en el acta. N037-16 y N037-19 en captura manual con evidencia hasta tener fuente; N037-20 se confirma.
- Instalaciones de clientes REPSE (usuario, 09/12/2026): la NOM-037 no aplica; la instalación no activa la NOM, no es lugar de teletrabajo y sus días son presenciales para el teletrabajo de hecho.
- Fila nueva N037-21 (6.6; LFT 330-E, fr. V), por encargo de Axia Compliance del 15/12/2026. El 6.6 es obligación de la persona; la del patrón es el 330-E, fr. V. Con Axia Compliance: CMP-TI-01 y COMPLIANCE_TIC_ACUSE_VIGENTE de cada persona en teletrabajo (no el porcentaje de CMP-TI-02, que mide a todo el personal). Sin Axia Compliance: NOM037-PT (cap. 14 y 11.2, punto 6) con los acuses de esas personas; no se genera un documento adicional. Entra al plan anual como «Vigente».
- NOM037_TELETRABAJO_DE_HECHO lee los días del módulo 9 por su tipo (RH-16): cuentan pactados, ocasionales, intercambios a casa y remotos sin autorización; no cuentan regreso urgente, suspensión ni días en instalación de cliente. **Medidas de la Empresa por causa ajena: no cuentan (decisión del usuario, 18/12/2026; congruente con COMP-HJ 5.5).** Mientras RH-16 no exista, se usan los registros remotos sin distinguir.
- Avisos de Axia Compliance del 16 y 17/12/2026 (COMP-HJ): acuse; sin cambios en NOM037-PT. COMP-HJ lee NOM037_DIAS_RESPUESTA_FLEX y NOM037_CANALIZACION_BASE: un cambio en ellas o en el 6.4 se avisa a Compliance.

4. DECISIONES QUE CAMBIAN EL REGISTRO
- **v1.2 (21/12/2026):** registro, 1 y 3.3 quater; mapa, apartados 3, 4 y 6. Encargo de Axia RH del 21/12/2026, atendido. Aplicado en el repositorio el 21/12/2026.
- **v1.1 (18/12/2026):** registro, 3.3 quater: especificación v1.1 aprobada por el usuario (18/12/2026, provisional); fila N037-21; regla de instalación de cliente en la especificación; lectura por tipo de día del módulo 9. Mapa, apartado 3: NOM-037 con v1.1. Mapa, apartado 6: marcar atendidos los encargos a la NOM-037 del 09/12 (REPSE) y del 13/12 (corrida 5). Encargos de Axia Compliance para Axia NOMs: marcar atendidos el del 15/12 (evidencia del 6.6, en la v1.1, 8, 11 y 11.1) y los avisos del 16 y 17/12 (acuse, v1.1, 1 y 15). Repositorio: sustituir la especificación v1.0 y quitar la nota de Cerebro del 13/12, que la v1.1 absorbe.
- **Para Axia Compliance (v1.1):** pedir que COMPLIANCE_TIC_ACUSE_VIGENTE quede expuesta por persona para N037-21; sigue pendiente exponer versión, vigencia y acuses de NOM037-PT (N037-03).
- **Para Cerebro (v1.1):** valorar si se pide a Axia CYA el dato de si la comisión mixta de capacitación llegó al personal en teletrabajo (N037-16); la corrida 5 solo lo pidió a la NOM-019.
- Mapa, apartado 3: módulo NOM-037 con todos los modelos y la especificación v1.0 aprobados (08/12/2026, provisionales).
- Repositorio: `especificaciones/NOM-037 - Especificación para programación.md` y, como anexos de textos, los tres documentos de modelos (sección 17 de la especificación).
- Mapa, apartado 6, encargos a la NOM-019: la tarea «Validar lugar de teletrabajo» va **sin plazo NOM037_DIAS_VALIDACION**, con un recordatorio (corrige el texto del encargo del 07/12/2026).
- Mapa, apartado 7: la NOM-037 se adelantó a la NOM-002 (decisión del usuario, 07/12/2026).
- Mapa, apartado 2 (B2): medición cotejada. La LFT 330-A dice «más del cuarenta por ciento del tiempo», ni días ni jornada; el 40 % de la «jornada laboral semanal» solo aparece en el Apéndice 2, que es informativo.
- Mapa, apartado 4 (Axia Compliance): la política de trabajo híbrido y teletrabajo la redacta la conversación NOM-037 en lo que toca al teletrabajo (D1); Compliance la adopta y la administra.
- Mapa, apartado 5: C-037-1, resuelta. Cerebro asigna el número.
- Registro, sección de fuentes: NOM-037-STPS-2023 y LFT 330-A a 330-K cotejadas literalmente el 07/12/2026.
- **Para la NOM-035:** la acción D14 cita la LFT 330-E, fr. VI (desconexión): cotejada literal el 07/12/2026. Cierra esa verificación de su corte.
- **Para la NOM-019:** tarea «Validar lugar de teletrabajo»; acuerdo de adopción de la lista en el acta de sesión; validación 4 escrita con PORC_TIEMPO_DOMICILIO = 100.
- **Para Axia RH:** once encargos del diagnóstico, 9.2 (Anexo T2; M-T.8 con la condición de las fotografías; M-T.9 con el regreso urgente; regla de T1; inicio de la modalidad condicionado; INC-1; módulo 9; aviso de privacidad con las fotografías como requisito; aviso de cierre de dos pendientes del módulo H; capa C8; TELE_FECHA_INICIO y TELE_FECHA_REGRESO).
- **Autodiagnóstico:** nueva redacción de P04 («de su tiempo de trabajo») e I-037-4 nueva (silla y equipo firmados o negativa).

5. VARIABLES
Detalle en el diagnóstico, 9.1, y en los modelos, 7.1:
- NOM037_REQUIERE, NOM037_RESPONSABLE, NOM037_RESPONSABLE_MANTENIMIENTO;
- NOM037_LUGAR (con NOM037_LUGAR_DOMICILIO y NOM037_LUGAR_TIPO);
- NOM037_LV_CATALOGO, NOM037_LV_VERSION, NOM037_LV_ADOPCION, NOM037_LV (SECCION, MOTIVO, FECHA, RESPUESTA, FOTOS, NEGATIVA_FOTOS, CONECTIVIDAD_DOC);
- NOM037_VL (METODO, AUTORIZACION_FECHA, SIN_OBSERVACIONES, RESULTADO, FECHA), VL_OBS_*, VL_INTEGRANTE_*, VL_MEDIDA_*;
- NOM037_ESTADO_LUGAR (incluye «No procede por negativa de fotografías»), NOM037_PROXIMA_COMPROBACION, NOM037_MEDIDAS_SUGERIDAS;
- NOM037_IR, NOM037_POLITICA, NOM037_PM, NOM037_MANTENIMIENTO, NOM037_AVISO, NOM037_REGRESO_URGENTE (acceso restringido), NOM037_TELETRABAJO_DE_HECHO;
- tabla de plazos del diagnóstico, 5.4.
Encargo a Axia RH: TELE_FECHA_INICIO y TELE_FECHA_REGRESO.
De la política (modelo, apartado F): NOM037_POLITICA_VERSION y NOM037_POLITICA_FECHA; en configuración NOMs, NOM037_CONTACTO_VF, NOM037_CONTACTO_VF_SUPLENTE, NOM037_CANALIZACION_VF, NOM037_DIAS_RESPUESTA_FLEX y NOM037_POLITICA_REVISION_MESES; eventos NOM037_LACTANCIA y NOM037_FLEX_SOLICITUD; filas nuevas LFT_LACTANCIA_* en la tabla de cifras de la base común.
De IR, AV, PM y EXP (modelo, apartado 5): NOM037_IR_*, NOM037_AVISO_* y su registro de atención (sin fecha límite), PM_* y NOM037_MANT_*, NOM037_PM_ACTIVIDADES, EXP037_FECHA.
Encargo nuevo a Axia RH: tipo de bien «TIC» / «Mobiliario» / «Otro» en EQUIPO_DESCRIPCION.
De la v1.1 (lecturas, sin variables nuevas del módulo): LUGAR_TIPO; días del módulo 9 por tipo (RH-16); RIT_TELETRABAJO_DEPOSITADO (Axia RH, lista desde el 21/12/2026); CMP-TI-01 y COMPLIANCE_TIC_ACUSE_VIGENTE (Axia Compliance); CSH_PUB_DISTANCIA_* de CSH-1 B (NOM-019 v1.2). Fila nueva de la matriz: N037-21.
De la revisión de sencillez: se eliminan NOM037_DIAS_VALIDACION y NOM037_DIAS_MEDIDAS; nuevas NOM037_LV_OPCIONES_RAPIDAS y NOM037_LV_CONFIRMACION. De la especificación (cálculos): NOM037_PUEDE_INICIAR, NOM037_PREPARACION, NOM037_RUTA_PASO. Nueva tabla de plataforma: NOM037_CANALIZACION_BASE. Lista completa en la especificación, sección 14.

6. DEPENDENCIAS
- Axia RH: módulo T, Anexos T1 y T2, MOD-1, INC-1, módulo 9 (con tipo de día, RH-16), aviso de privacidad, capa C8, fechas de la modalidad, RIT_TELETRABAJO_DEPOSITADO y LUGAR_TIPO sin instalación de cliente como lugar de teletrabajo.
- Axia Compliance: adoptó la política de teletrabajo (D1) el 07/12/2026; falta exponer versión, vigencia y acuses. COMP-TI (CMP-TI-01 y acuses por persona) para N037-21. Protocolo del 132, fr. XXXI. COMP-HJ congruente con el 6.4 (avisos del 16 y 17/12/2026).
- Base común: filas LFT_LACTANCIA_* en la tabla de cifras.
- Axia CYA: CAP-037-01 y CAP-037-02.
- Axia Plataforma: formularios del portal (avisos, horario flexible, lactancia, sugerencias y comunicación confidencial de violencia familiar); fotografías sin metadatos de ubicación y con acceso restringido; videollamada sin grabación; bloqueo del envío sin fotografías.
- NOM-019: tarea de validación, acuerdo de adopción y C-037-1; de la corrida 5, CSH-11, CSH-12 y CSH_PUB_DISTANCIA_* (atendidos en su v1.2).
- NOM-030: fila «Teletrabajo» en el diagnóstico; exámenes del programa (5.11).
- NOM-035: el aviso AV-1 de acontecimiento traumático severo abre el proceso «Guía I individual», igual que la canalización de la comisión de ese tipo.

7. PENDIENTES
Ninguno del usuario en esta conversación.
No bloquean (25/12/2026): Axia RH, horas de cada día en la consulta del módulo 9; Axia Plataforma, definición por horas en el diccionario.
No bloquea: dato de la comisión mixta de capacitación para N037-16 (Axia CYA). Atendido por Axia Compliance el 21/12/2026: COMPLIANCE_TIC_ACUSE_VIGENTE por persona; la versión, la fecha y los acuses de NOM037-PT se leen de este módulo. Las copias del RIT y del módulo 9 en el repositorio de Axia RH ya traen RIT_TELETRABAJO_DEPOSITADO y el tipo de día (PR 78, 21/12/2026); cotejadas con la v1.2, coinciden, y el encargo quedó atendido.
Verificación cerrada (08/12/2026): no hay criterios ni guías de la STPS sobre la NOM-037 posteriores a 2023 (confirmado por el usuario).

8. CONTRADICCIONES
- C-037-1, resuelta (07/12/2026, usuario): NOM-019, validación 4, frente al 5.14 de la NOM-037. La NOM-019 conserva su criterio; la regla se escribe con PORC_TIEMPO_DOMICILIO = 100; con menos, la persona es elegible (NOM-019, 7.2). Las facilidades del 5.14 son sesiones por videollamada y tiempo dentro de la jornada.
