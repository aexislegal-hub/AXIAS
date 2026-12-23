# Corte - Autodiagnóstico NOMs (21/12/2026, actualización 6)

**Nota (23/12/2026, Cerebro):** Decisión del usuario: el cuerpo de los documentos se imprime justificado; los títulos y subtítulos conservan su formato. Quedó en el apartado 0 de la especificación, sin versión nueva y sin cambiar ningún texto. Dependencia: Axia Plataforma, que lo aplica en el generador de documentos.

1. DOCUMENTO
Autodiagnóstico de cumplimiento de NOMs de seguridad y salud en el trabajo de Axia NOMs. Pregunta que responde: «si hoy llega un inspector a este centro, ¿qué no podrías acreditar?». No compite con el ASINOM de la STPS (que solo identifica NOMs aplicables): pregunta por evidencia.
Piezas:
- «Autodiagnóstico NOMs – Banco de preguntas» (hoja, versión del banco v1.2): https://claude.ai/artifact/QiFXVwVTtQkiPHB6e9W4Rx. Pestañas: Perfil (21 preguntas, P00 a P21, con columna «En instalación de cliente»), Prueba del inspector (46 preguntas), Señales de riesgo (5), Reglas del resultado (R01 a R16), Fuentes y cotejo, Normas (nombre corto y motivo de cada norma; nueva en la v1.2).
- «Autodiagnóstico NOMs - Pantallas, informe y aviso de privacidad» (aprobado el 19/12/2026, provisional; en esta carpeta).
- «Autodiagnóstico NOMs - Especificación para programación» v1.0 (21/12/2026; en esta carpeta). **Aprobada por el usuario el 21/12/2026.** Contiene el banco completo en la v1.2. Sustituye a las secciones 1, 2, 3.1 y 4 de «Pantallas, informe y aviso»; el aviso integral (3.2) sigue vigente ahí.

2. ESTADO
**Especificación para programación v1.0 aprobada por el usuario el 21/12/2026**, con sus 15 precisiones (E-1 a E-15, sección 1). Con ella, el diseño, las reglas, las pantallas, el informe y el aviso dejan de ser provisionales (el usuario los había dejado así hasta tener la especificación). El banco pasó a la v1.2. Las marcas «provisional» que siguen son históricas. La lógica se probó con centros de ejemplo (23 casos calculados y 12 de operación, sección 12).
Diseño aprobado por el usuario (provisional). Banco v1 con los encargos de la NOM-017, la NOM-037, la NOM-019 y la instalación de cliente aplicados el 18/12/2026. Cotejos de la sección 7 del corte anterior cerrados, salvo los que se indican en Pendientes. Pantallas, informe y aviso del prospecto aprobados por el usuario el 19/12/2026 (provisional). Reglas R01 a R16 aprobadas (provisionales); R03, R04, R05 (con dos aclaraciones), R09, R10, R11 y R15 el 19/12/2026. Advertencia del art. 992 aprobada el 19/12/2026. Banco en versión v1.1.
Fuentes cotejadas el 27/11/2026: NOM-001-STPS-2008, NOM-002-STPS-2010, NOM-004-STPS-1999 (5.2 y 5.3), NOM-006-STPS-2023, NOM-009-STPS-2011, NOM-017-STPS-2024, NOM-018-STPS-2015, NOM-019-STPS-2011, NOM-020-STPS-2011, NOM-025-STPS-2008, NOM-026-STPS-2008, NOM-029-STPS-2011, NOM-036-1-STPS-2018, NOM-037-STPS-2023.
Cotejadas el 18/12/2026: NOM-004, num. 2 (gob.mx); NOM-006-STPS-2023, DOF 07/03/2024 y vigor 03/09/2024 (PLATIICA); Acuerdo de simplificación de trámites de la STPS, DOF 31/08/2026, firmado 17/08/2026, vigor 01/09/2026 (STPS-08-003: número de control de equipos de categoría III con solicitud, dictamen e identificación); LFT 153-V (constancias y envío de listas a la STPS), 992 y 994, fr. V; Reglamento General de Inspección del Trabajo y Aplicación de Sanciones, arts. 27, fr. III, y 28; Lineamientos Operativos de Inspección Federal del Trabajo de 2025 (DOF), 8.1, 8.2 m), 9.8 y 10.1 a); LFPDPPP, DOF 20/03/2025, reforma 14/11/2025, arts. 7, 11, 14, 15 y 16 (consulta, no cotejo literal de cada fracción).
Consultadas el 21/12/2026: NOM-005-STPS-2025 (DOF 24/11/2026, transitorios primero a tercero); campo de aplicación de las NOM-005, 010, 011, 015, 022, 024, 027, 033 y 034; NOM-009, 5.3, 5.10 y 14.1; LFPDPPP, arts. 15 y 16 (elementos del aviso simplificado); LFT 153-V y 994, fr. V.
Tomados de otras conversaciones: NOM-035, 5.2, 5.3, 5.5 y 7.9 (especificación v1.2 de la NOM-035, edición impresa del DOF); LFT 330-A (conversación NOM-037, 07/12/2026); NOM-030, RFSST y LFT 504 (conversación NOM-030).

3. DECISIONES NUEVAS (18/12/2026; aplicación de encargos ya aprobados por el usuario en otras conversaciones)
- NOM-017 (aprobado el 04/12/2026): P21 nueva («¿Alguna persona usa, o por su tarea debería usar, equipo de protección…?»); P20 se activa si P21 o alguna de P06 a P15 es Sí o No sé; I-017-1 a peso 3 con evidencia de los incisos a) a g) del 5.1 y firma; I-017-2 sustituida por la de entregas firmadas (5.12, peso 2) y la mención de la versión 2024 pasa a nota del informe; I-017-3 con la constancia de la tabla del 9.3; I-017-4 nueva, opcional, peso 1 (5.5), que no se muestra si R11 la excluye.
- NOM-037 (aprobado el 07/12/2026): P04 dice «más del 40 % de su tiempo de trabajo» (LFT 330-A), cotejado 07/12/2026; I-037-2 lleva la nota del informe sobre la validación de la comisión; I-037-4 nueva, peso 2 (5.7; LFT 330-K, fr. I).
- NOM-019 (alineación con el módulo): I-019-2 pide un recorrido por trimestre con acta y el programa anual; I-019-4 nueva, solicitud del 5.3 (peso 2); I-019-5 nueva, nombramientos de dos años con alternancia de coordinación y secretaría (9.1; solo con 15 o más, peso 2). El tramo de 15 ya estaba en P01. Ninguna pregunta menciona suplentes. Los pesos de I-019-4 e I-019-5 son propuesta mía.
- Instalación de cliente (decisión del usuario del 09/12/2026, N3.1): R16 y columna «En instalación de cliente» en Perfil. En una instalación de cliente el cuestionario trae solo P21 y P06 a P15 sobre lo que hace ahí el personal de la Empresa; solo puede activarse la NOM-017; sin prueba del inspector ni semáforo; la versión pública no ofrece este caso.
- R12 dice «40 % del tiempo de trabajo».
- (Usuario, 19/12/2026, provisional) R03, R04, R09, R10 y R11 como estaban propuestas. R05 con dos aclaraciones: «las demás de peso 3» incluye las «Declarado sin evidencia»; si no se juntan tres hallazgos, se completan con preguntas de peso 2 que no sean Acreditable y, si aun así no hay, el informe dice que no se encontraron hallazgos graves. R15, con el banco en v1.1 desde los cambios del 18/12/2026.
- (Usuario, 19/12/2026, provisional) R07: el informe conserva el rango por infracción sin calcular nada y advierte que, si una misma omisión afecta a varias personas trabajadoras, la ley prevé una sanción por cada una (LFT 992).
- Pantallas, informe y aviso (aprobados por el usuario el 19/12/2026, provisional): el resultado gratuito muestra solo el color general y el conteo por color; responsable del aviso del prospecto es AEXIS; ofrecer servicios de AEXIS es finalidad que se puede rechazar con una casilla sin marcar; conservación de los datos del prospecto 12 meses desde el envío del informe.
- (Cerebro, 21/12/2026; encargo de Axia REPSE del 20/12/2026, R8 y R10) El enlace de I-T-1 abre el autodiagnóstico REPSE con la ruta de contratante preseleccionada, sin pasar datos de uno a otro. El informe REPSE remite a este autodiagnóstico cuando el personal trabaja en instalaciones de clientes. Va en «Pantallas, informe y aviso», 4, y en la hoja (Perfil, P05). La versión del banco no cambia: no cambia ninguna pregunta ni regla.
- (Usuario, 21/12/2026) Se escribe la especificación para programación.
- (Usuario, 21/12/2026) **Aprobada la especificación v1.0 con sus precisiones:** Obligaciones generales como grupo que se califica (E-1); S-2 y S-4 mueven el color de la NOM-019 y la NOM-001 (E-2); opción que no cuenta en I-020-3, I-035-3 e I-035-4, y ajuste de I-009-1 e I-T-3 (E-3); I-T-2 sin el Programa de Inspección 2026 (E-4); domicilio de AEXIS en el aviso simplificado, obligatorio (E-5); «le aplican o pueden aplicarle» (E-6); efecto de «No sé» en P16, P17, S-1, S-4 y S-5 (E-7); campo del centro evaluado (E-8); «No» pasa a «Pendiente» al contratar (E-9); textos nuevos del informe (E-10); ayuda de P01 sobre personal en instalaciones de clientes (E-11); no guardar nada si no se pide el informe (E-12); PDF en el servidor (E-13); preguntas de peso 1 para completar hasta tres hallazgos (E-14); lista de prospectos y límites (E-15).

4. DECISIONES QUE CAMBIAN EL REGISTRO
- Catálogo de Axia NOMs: autodiagnóstico público como puerta de entrada; alimenta PERFIL_SST_CENTRO.
- El CUESTIONARIO_APLICABILIDAD de la NOM-030 y el bloque 1 del autodiagnóstico son el mismo catálogo; el bloque 1 agrega P01 a P03, P21 y P20 (derivada para la NOM-017).
- En una instalación de cliente, el cuestionario solo trae P21 y P06 a P15 (R16).
- El autodiagnóstico tiene ahora 46 preguntas de prueba (antes 42).
- Claves vigentes: NOM-017-STPS-2024 (vigor 28/09/2025) y NOM-006-STPS-2023 (DOF 07/03/2024; vigor 03/09/2024). Trámite STPS-08-003 según el acuerdo DOF 31/08/2026.
- **La NOM-005-STPS-2025 ya es definitiva** (DOF 24/11/2026; vigor a los tres años, noviembre de 2029; mientras tanto rige la de 1998 y se puede adoptar antes la nueva). Sale de vigilancia como proyecto y entra como norma por entrar en vigor.
- Vigilancia: PROY-NOM-032-STPS-2026; PROY-NOM-004-STPS-2020; modificación de la NOM-002 (PNIC 2026); una posible versión 2026 de los Lineamientos Operativos de Inspección.

5. VARIABLES (propuestas)
- BANCO_AUTODIAGNOSTICO · plataforma · tabla de preguntas (la hoja), con versión y vigencia por fila; columna nueva de instalación de cliente · alimenta el cuestionario público y CUESTIONARIO_APLICABILIDAD.
- AUTODIAG_BANCO_VERSION · plataforma · texto · se guarda con cada respuesta (R15).
- UMBRALES_NOM · plataforma · tabla con vigencia (3 kg, 1.80 m, 40 %, 15, 50, 100, 300) · reglas de activación y textos (R12).
- AUTODIAG_RESPUESTAS · evento (prospecto y centro) · respuestas, fecha, versión · al contratar pasa a PERFIL_SST_CENTRO y a la matriz (R13).
- AUTODIAG_PROSPECTO · evento · nombre, empresa, correo, teléfono, versión del aviso mostrado con fecha y hora · obligatoria para enviar el informe.
- AUTODIAG_CONTACTO_COMERCIAL · evento · Sí/No · excluye del contacto comercial.
- AUTODIAG_SEMAFORO · sistema · por NOM y general (R02 a R04). AUTODIAG_NOMS_CON_PRUEBA, _ROJO, _AMBAR, _VERDE, _REVISION y AUTODIAG_PREGUNTAS_NO_EVALUADAS · sistema · pantalla de resultado e informe.
- Nuevas de la especificación: AUTODIAG_CENTRO y AUTODIAG_CENTRO_VINCULADO · evento; AUTODIAG_HALLAZGOS, AUTODIAG_ENVIO_ESTADO y AUTODIAG_ENVIO_FECHA · sistema; AUTODIAG_LIMITE_DIARIO · plataforma. Se adopta AUTODIAG_PRODUCTO (NOMs · REPSE), pedida por Axia REPSE a Plataforma.
- AUTODIAG_AVISO_VERSION y AUTODIAG_AVISO_URL · plataforma · aviso del prospecto.
- AEXIS_RAZON_SOCIAL, AEXIS_DOMICILIO, AEXIS_CORREO_DATOS · plataforma · aviso integral · ya existen (diccionario, 11).
- AEXIS_CORREO_RESPUESTAS · plataforma · recibe las respuestas al correo del informe (confirmado por Axia Plataforma, 19/12/2026).
- CONSERVACION_AUTODIAG_PROSPECTO · tabla de plazos con vigencia · propuesta 12 meses · supresión automática.
- Rango de multa: tabla de cifras de la base común (UMA y LFT 994, fr. V), con vigencia. La UMA ya tiene tabla (diccionario, 5); la de la multa también desde el 21/12/2026 (diccionario v1.28, 15).
No se crean variables de empresa, organigrama ni alta: P01 y P02 son datos del prospecto; al contratar, el conteo sale del alta de Axia RH y los sustituye.

6. DEPENDENCIAS
- NOM-030: motor de aplicabilidad, matriz, estados de fila y visita de confirmación.
- NOM-017, NOM-019, NOM-035 y NOM-037: criterios de sus preguntas, ya alineados al 18/12/2026.
- Ficha de trabajo de pie (por abrir; antes del 03/03/2027): define las preguntas de bipedestación del autodiagnóstico (punto 7 de su encargo).
- Autodiagnóstico REPSE: enlace desde I-T-1 (contratistas) a su ruta de contratante; su informe remite a este.
- Axia Compliance: mecanismo de quejas (S-5).
- Axia CYA: constancias DC-3 y DC-4 (I-T-2).
- Axia Plataforma: datos de AEXIS para el aviso y correo del informe (atendidos).
- Encargos de la especificación (su sección 10), atendidos por Axia Plataforma y Axia REPSE el 21/12/2026: Axia Plataforma, informe generado en el servidor, tabla de la multa de la LFT 994, fr. V, y variables nuevas; Axia REPSE, equivalencia de secciones y domicilio de AEXIS en su aviso simplificado; NOM-017, domicilio de la Empresa en el aviso simplificado de visitantes (corregido por su conversación el 21/12/2026); NOM-030, banco v1.2.

7. PENDIENTES
Del usuario:
- Ninguno por ahora.
Cotejo:
- Normas sectoriales de P17 (construcción, agrícola, minas y forestal). El campo de aplicación de las demás sin prueba se consultó el 21/12/2026.
- Programa de Inspección 2026: localizado en gob.mx, sin poder abrir el PDF. Ya no hace falta: ningún texto depende de él (E-4).
Encargos esperando a otra conversación:
- Preguntas de trabajo de pie: las define la ficha (punto 7 de su encargo).
Encargos generales que no aplican al autodiagnóstico: ruta de implementación, tipos de pendiente y filas de MATRIZ_CAPACITACION_NOM (no es un módulo de NOM: no tiene pasos ni capacitación propios).

8. CONTRADICCIONES
- Resuelta (19/12/2026, usuario): rango de multa frente al art. 992 de la LFT; se conserva el rango por infracción y se agrega la advertencia de sanción por cada persona afectada.
- Resuelta: la Guía I de la NOM-035 corresponde al 5.5 (confirmado por la conversación NOM-035).
- Resuelta (E-5, 21/12/2026): el aviso simplificado aprobado no llevaba el domicilio de AEXIS y la LFPDPPP lo pide (arts. 15, fr. I, y 16, fr. II). El mismo hueco está en el aviso del autodiagnóstico REPSE y en el de visitantes de la NOM-017.
- Resuelta (E-14, 21/12/2026): con R03 y R05 aprobadas, un centro al que solo le falta un estudio de peso 1 sale en rojo y su informe dice que no hay hallazgos graves.
- Resuelta en Axia NOMs (E-13, 21/12/2026), con encargo a Axia Plataforma: la regla general es imprimir los PDF desde el navegador; este informe tiene que generarse en el servidor.
- Resuelta en la especificación: R06 hablaba de una casilla de aviso de privacidad; mandan las pantallas aprobadas, sin casilla de aceptación.
