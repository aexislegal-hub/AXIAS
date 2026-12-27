# AXIA NOMs — MÓDULO NOM-019: COMISIÓN DE SEGURIDAD E HIGIENE

**Especificación para programación v1.2** · 18/12/2026 · Conversación NOM-019 · Aprobada por el usuario el 18/12/2026; **aprobación final el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas)

Estado: modelo aprobado por el usuario (02/12/2026; aprobación final el 21/12/2026). La v1.2 aplica los encargos del mapa de Axia NOMs del 06/12/2026 al 13/12/2026 para la NOM-019 (detalle en la tabla de cambios). Las decisiones nuevas de esta versión (CSH-11, CSH-12 y la candidatura en instalaciones de clientes) las aprobó el usuario el 18/12/2026; aprobación final el 21/12/2026.

Fuente normativa: NOM-019-STPS-2011 (DOF 13/04/2011; confirmada en la revisión sistemática del 13/05/2026); RFSST, arts. 7, 8, 45, 47 y 115 a 117; LFT, arts. 11, 132, fr. V, 183, 509 y 510; Disposiciones sobre trabajo en bipedestación (DOF 03/12/2026; vigor 03/03/2027), Quinta, frs. II, VII y X, y Sexta, inciso c), cotejadas el 04/12/2026 sobre el DOF. Para las interfaces de esta versión se toman los numerales tal como los cotejaron las conversaciones de cada NOM: NOM-017-STPS-2024, 5.3 a) 4 y los del 4.5 de su diagnóstico; NOM-037-STPS-2023, 4.17, 4.27, 5.3, 5.4, 5.5, 5.12 y 5.14. Esta conversación no volvió a cotejarlos.

Documentos de diseño (en caso de duda sobre el porqué; **la especificación manda** en el detalle):
- «NOM-019 - Diagnóstico y diseño»;
- «NOM-019 - Depuración de los documentos del usuario»;
- «NOM-019 - Comisión en la plataforma»;
- «NOM-019 - Modelos de integración de la comisión» (ajustado el 18/12/2026);
- «NOM-019 - Modelo de nombramiento y constancia de integrante»;
- «NOM-019 - Modelos de operación de la comisión» (ajustado el 18/12/2026);
- «Corte - Módulo NOM-019».

Versiones anteriores: v1.0 (02/12/2026, aprobada como definitiva); v1.1 (04/12/2026, trabajo de pie; visto bueno del usuario el 05/12/2026).

### Cambios respecto de la v1.1

Si la v1.1 ya está cargada, basta aplicar esta tabla. Lo que la corrida 2 (sección 5) y la corrida 4 (sección 4.4) ya mandaron programar queda aquí sin cambios de fondo.

| # | Encargo (mapa, apartado 6) | Cambio | Secciones |
|---|---|---|---|
| 1 | 06/12/2026, corrida 2, sección 5 | **La Empresa no justifica a sus representantes.** Se elimina CSH_EMP_FUNCIONES y su validación. En CSH-3, acuerdo PRIMERO, la columna «Funciones que motivan la designación» pasa a «Cargo en la comisión» (o «Integrante» con menos de 15) y el texto remite a las funciones del acuerdo TERCERO (5.2) | 3.1, 5.1, 16.4; anexo de integración |
| 2 | 07/12/2026, corrida 4, 4.4 | **Fotografía de la publicación opcional y recomendada** (CSH_FOTO_PUBLICACION). La variante B se acredita con la constancia firmada por quien publicó y dos testigos; la constancia solo dice «Se adjunta fotografía» si se subió | 5.1.5, 3.14; anexo de integración |
| 3 | 07/12/2026, corrida 4, 4.4 | **Validaciones de fechas de la convocatoria** (cierre de candidaturas, inicio de firmas o asamblea, fin de firmas, publicación y retiro) | 5.1.7 |
| 4 | 07/12/2026, de la NOM-037 (C27) | **Validación 4 escrita como PORC_TIEMPO_DOMICILIO = 100.** Con menos, la persona es elegible | 5.1.4 |
| 5 | 07/12/2026, de la NOM-037 (5.14), y 13/12/2026, corrida 5 | **Convocatorias que llegan al personal que no trabaja físicamente en el centro** (teletrabajo; también instalaciones de clientes, cambio 9): CSH-1 B registra el medio y la fecha de envío (CSH_PUB_DISTANCIA_MEDIO y CSH_PUB_DISTANCIA_FECHA); con eso se lee sola la fila N037-16. Participación por videollamada en la asamblea y en las sesiones (facilidades del 5.14, C27) | 3.14, 5.1.8; anexo de integración |
| 6 | 07/12/2026 y 08/12/2026, de la NOM-037 | **Tareas de teletrabajo en la bandeja de la comisión:** «Revisa el lugar de teletrabajo de [persona]» (sin fecha límite, un solo recordatorio; firma al menos un integrante de cada representación), acuse de NOM037-IR por un integrante de cualquier representación, recepción de AV-1 (el de hecho grave, sin descripción) y AV-3, y acceso de los integrantes del centro a lo del 5.12. Las pantallas siguen siendo las de la especificación de la NOM-037 | 3.15, 9, 14 |
| 7 | 07/12/2026 (4.17) y 13/12/2026, corrida 5 | **Acta de sesión de la comisión (CSH-11)** con los acuerdos que mandan otras NOMs, con ordinal; el primero, la adopción de la lista de verificación de la NOM-037. Sin calendario ni alertas: lo operativo no se programa (aprobada por el usuario el 18/12/2026, provisional) | 2, 3.16, 13; anexo de operación |
| 8 | 06/12/2026, de la NOM-017 | **Tarea «Opinión sobre selección de EPP»** (5.3 a) 4 de la NOM-017) y **puntos PV-017-01 a PV-017-10** en CSH_PUNTOS_VERIFICACION. Las medidas sobre EPP llevan marca (CSH_MED_EPP) para que la NOM-017 revalide su análisis | 3.17, 8 |
| 9 | 09/12/2026, N3.1 | **Instalación de cliente REPSE:** sin comisión ni filas N019 en la instalación. El personal pertenece a la comisión de su centro de adscripción (CT_DOMICILIO) y cuenta ahí para el tramo (CSH_PLANTILLA_CENTRO); esa comisión investiga sus accidentes y recibe sus reportes, sin recorridos en la instalación | 1, 3.18, 9 |
| 10 | Hueco detectado al aplicar los encargos | **Acta de hechos sobre la representación de las personas trabajadoras (CSH-12)**, que el diagnóstico ya preveía para «nadie acepta», «solo personal de confianza» y que la NOM-037 cita para el centro con todo el personal en teletrabajo total. Estado nuevo de la comisión «Sin representación posible» (aprobada por el usuario el 18/12/2026, provisional) | 4.1, 5.9; anexo de integración |
| 11 | 05/12/2026 y 06/12/2026, todas las NOM | **Ruta de implementación, tipos de pendiente y filas de MATRIZ_CAPACITACION_NOM** en la forma de la corrida 1 (3.3 y 4.3), con los pasos y tareas nuevos | 3.0, 3.4, 11 |
| 12 | — | Casos de prueba 25 a 44 | 20 |

---

> **Nota de Cerebro (21/12/2026; sustituye a la del 19/12/2026).** (1) CSH_PLANTILLA_CENTRO **lee PLANTILLA_CENTRO_ADSCRIPCION** (diccionario v1.27, 6) y ya no se calcula en el módulo. Axia Plataforma confirmó que su definición es la de esta especificación: CENTRO_PLANTILLA_NUM del centro, con las suspendidas incluidas, más las personas adscritas al centro (CT_DOMICILIO) que prestan servicios en una instalación de cliente (C38 del mapa, resuelta). (2) CSH-11 y CSH-12 tienen varios firmantes: van en papel con escaneo mientras la plataforma no tenga esa firma, igual que CSH-1 a CSH-10. (3) La NOM-017 v1.3 y la NOM-037 v1.2 ya confirmaron lo que pedía la sección de dependencias (CSH_MED_EPP, CSH_PUB_DISTANCIA_*, CSH-11 y CSH-12). Nada más cambia.

> **Nota de Cerebro (23/12/2026; encargo de Axia Compliance del 22/12/2026 sobre prevención de la fatiga).** (1) Las propuestas de la comisión sobre pausas y rotación de tareas se registran como cualquier otra medida (CSH_MEDIDA) y la Empresa las contesta con CSH-9. No hay otro registro: esa respuesta es también la que pide la política de prevención de la fatiga (COMP-PF, 8.4). Si la medida se acepta, la NOM-030 propone actualizar su bloque de tareas de riesgo (NOM-030 v1.3, 3.5). (2) Cuando Recursos Humanos revisa si la fatiga influyó en un accidente, la comisión recibe solo la conclusión y las correcciones. Nunca recibe los avisos de fatiga de una persona. La investigación de la comisión (CSH-6) no cambia. La especificación sigue en v1.2.

> **Nota de Cerebro (23/12/2026; diagrama y documentos de referencia; aprobado por el usuario ese día).** Ningún documento de este módulo los lleva: todos son actas, nombramientos, constancias, calendarios, avisos o respuestas. Regla común: `axia-compliance/modelos/Carátula de las políticas.md`, sección 4 (decisión DR-1 del usuario, 23/12/2026).

> **Nota de Cerebro (27/12/2026; encargo de Axia Compliance del mismo día; con aprobación final del usuario el 27/12/2026 (PR 221)).** (1) El botón «Canalizar» pregunta antes de enviar «¿Los hechos te señalan a ti?», para que un integrante de la comisión no tramite sin aviso una queja en su contra (sección 12; casos 45 y 46). La respuesta la ve solo la Unidad de Atención y no se guarda en la comisión. (2) Donde se citaba COMPLIANCE_MEDIO_QUEJAS se lee ya su nombre canónico, CANAL_DENUNCIAS. Sin variables propias nuevas ni cambios en los modelos. La especificación sigue en v1.2.

## 0. Convenciones

- Nombres de variables canónicos del diccionario único. Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`; las marcas nunca se imprimen.
- **Cifras.** Ningún plazo, periodicidad ni umbral se escribe en el código ni en los textos. Viven en la tabla de plazos con vigencia (sección 6.1) y en UMBRALES_NOM (el umbral de 15). Los textos imprimen fechas ya calculadas.
- **PDF.** Rige la regla general de PROGRAMACION.md: impresión del navegador, con vista previa y «Descargar todos».
- **Texto justificado (23/12/2026, decisión del usuario).** El cuerpo de todos los documentos se imprime justificado: párrafos, numerales, incisos, viñetas y notas, con el último renglón de cada párrafo a la izquierda. Los títulos y subtítulos conservan su formato. Tampoco se justifican las celdas de las tablas, los datos de identificación, los bloques de firma ni los diagramas. La vista previa se ve igual.
- **Marca.**
  - Ningún documento de este módulo lleva marca AEXIS ni Axia.
  - CSH-10 se imprime sobre la hoja membretada de la Empresa (EMPRESA_MEMBRETE), como imagen de fondo en cada página.
  - Si la Empresa no tiene membrete cargado, CSH-10 sale en hoja blanca y el sistema avisa a RH.
- **Unidad de cumplimiento:** el centro de trabajo. Cada centro tiene al menos una comisión.
- Configuración propia de la línea: «configuración NOMs», por empresa y por centro (base común, 17/11/2026).

---

## 1. Arquitectura

| Entidad | Nivel | Contenido |
|---|---|---|
| Comisión | Centro | CSH_COMISIONES: una fila por comisión (la principal y las adicionales del 7.5), con ámbito y justificación |
| Integrantes | Comisión | CSH_INTEGRANTES: persona (referencia al alta), representación, cargo, funciones, origen de la designación, periodo, fecha de inducción, estado |
| Periodo | Comisión | CSH_PERIODO_NUM, CSH_PERIODO_INICIO y CSH_PERIODO_FIN; cambia con cada renovación |
| Eventos | Comisión | Los de la sección 2. Cada uno genera su documento y su evidencia |
| Medidas | Comisión | CSH_MEDIDA: registro único de medidas propuestas en actas e investigaciones, con la respuesta de la Empresa y su seguimiento |
| Matriz | Centro | Instancia de las filas N019-01 a N019-27 (sección 15), con estado y evidencia, como en la NOM-030. Solo en lugares con LUGAR_TIPO = «Centro propio» (3.18) |
| Sesiones | Comisión | CSH_SESION: acta CSH-11 con los acuerdos que mandan otras NOMs (3.16) |

Cálculos de sistema por centro:
- **CSH_PLANTILLA_CENTRO** (v1.2) = CENTRO_PLANTILLA_NUM del centro, más las personas cuyo lugar de prestación titular es una instalación de cliente (LUGAR_TIPO = «Instalación de cliente») y cuyo centro de adscripción (CT_DOMICILIO) es este centro. Mismo criterio de relación vigente, con las suspendidas incluidas. Es la excepción de la línea a la regla de conteo por lugar de prestación (N3.1, decisión del usuario del 09/12/2026). Si Axia Plataforma crea un conteo común para la NOM-019, la NOM-030 y la NOM-035, lo sustituye.
- **TRAMO019** = «<15» o «≥15». Sale de CSH_PLANTILLA_CENTRO. El umbral se lee de UMBRALES_NOM. Se recalcula con cada evento de alta, baja o cambio de centro o de lugar de prestación (PERSONA_CENTRO_HISTORIAL).
- **CSH_CARGO_OBRERO** = «Secretario» si CSH_PERIODO_NUM es impar y «Coordinador» si es par (9.1, alternancia).

Clientes sin Axia RH (modalidad 2): las personas vienen de la carga de plantilla, con los mismos nombres de variable. El contacto de cada integrante se captura en CSH_INTEGRANTE_CONTACTO.

**Instalaciones de clientes REPSE** (LUGAR_TIPO = «Instalación de cliente»): el módulo no crea comisión, filas de la matriz, tarjeta ni ruta en ellas (3.18).

---

## 2. Catálogo de eventos

| Evento | Lo abre | Disparador | Documento | Firma |
|---|---|---|---|---|
| CSH_SOLICITUD | RH o AEXIS | Centro sin comisión; renovación; vacante obrera; cambio de tramo | CSH-1 A (sindicato) o B (convocatoria con constancia de publicación) | A: representante. B: representante; constancia: quien publica y dos testigos (fotografía opcional) |
| CSH_DESIGNACION | La mesa de la asamblea o quien reúne firmas (con usuario temporal; ver 3.10) | Cierre de la asamblea o del periodo de firmas | CSH-2 A (asamblea) o B (firmas); con sindicato, carga del oficio sindical | Mesa o recabadores y personas designadas. **La Empresa no firma** |
| CSH_ACTA | RH o AEXIS | Designación obrera registrada | CSH-3 (constitución, actualización o renovación) | Representante, todos los integrantes y, con sindicato, su representante |
| CSH_CONSTANCIA | Sistema | CSH-3 firmada | CSH-10 A (representación de la Empresa) o B (representación obrera), en hoja membretada | Representante; acuse de la persona integrante |
| CSH_PROGRAMA | Coordinador | Constitución, renovación o inicio del año | CSH-4 (se genera del calendario) | Coordinador y secretario; acuse de la Empresa |
| CSH_RECORRIDO | Coordinador o sistema (extraordinario) | Fecha del programa o disparador del 9.9 | CSH-5 | Integrantes que participaron; acuse de la Empresa |
| CSH_INVESTIGACION | Sistema (INC-1, también con lugar de teletrabajo o instalación de cliente), coordinador o reporte calificado | Accidente, enfermedad o incidente | CSH-6 | Integrantes que investigaron; acuse de la Empresa; acuse de la comisión por la información recibida |
| CSH_MEDIDA | Sistema | Cierre de CSH-5 o CSH-6, o transmisión de un reporte de falla de asiento o de área de descanso (3.13.1) | CSH-9 (respuesta de la Empresa) | Representante o persona designada (CSH_RESP_FIRMA_NOMBRE); acuse del coordinador |
| CSH_CAPACITACION | Secretario (programa); sistema (inducción) | Inicio de año; alta de integrante | CSH-7; constancias de Axia CYA | Secretario, coordinador y representante |
| CSH_DIFUSION | Sistema | Cambio de integración, investigación concluida, acta de recorrido | CSH-8 a, b o c | Sin firma; registro de publicación |
| CSH_REPORTE | Persona trabajadora (QR, sin cuenta) o integrante | Reporte de condición insegura (RFSST 8, fr. III) o de falla de asiento o de área de descanso (disposiciones de bipedestación, Sexta, c) | Sin documento; puede abrir un extraordinario. La falla de asiento crea una CSH_MEDIDA con origen «Reporte» (3.13) | — |
| CSH_CANALIZACION | Integrante | Reporte de violencia laboral o acontecimiento traumático severo | Sin documento; solo folio y fecha | — |
| CSH_SESION (v1.2) | Secretario o coordinador (con <15, la representación de las personas trabajadoras) | Hay al menos un acuerdo pendiente de otra NOM (CSH_ACUERDOS_PENDIENTES) o la comisión decide sesionar | CSH-11 (acta de sesión) | Integrantes presentes, al menos uno de cada representación |
| CSH_HECHOS (v1.2) | RH o AEXIS | No hay quien pueda integrar la representación de las personas trabajadoras (5.9) | CSH-12 (acta de hechos) | Representante y dos testigos |
| CSH_OPINION_EPP (v1.2) | Sistema (NOM-017) | Envío a recomendación de una selección de EPP (NOM-017, 3.6) | Sin documento de este módulo; la respuesta se imprime en NOM017-SE | Cada integrante que responde |
| CSH_SUSTITUCION | Sistema o coordinador | Baja, cambio de centro, cambio a confianza, más de dos inasistencias consecutivas injustificadas o petición de quien designó | Abre CSH_SOLICITUD (vacante obrera) o CSH_ACTA (actualización) | — |

---

## 3. Pantallas

La forma de todas las pantallas la fijan las corridas 1 y 2 de experiencia de Axia NOMs (tablero, ruta guiada, un paso por pantalla, asistentes). Esta sección fija el fondo.

### 3.0 Ruta de implementación (v1.2; forma de la corrida 1, 4.1)

Tarjeta del tablero: «Comisión de seguridad e higiene · NOM-019». Aparece en todo centro con LUGAR_TIPO = «Centro propio»; nunca en una instalación de cliente (3.18).

| # | Paso | Qué hace la persona | Se completa con | Bloqueado por |
|---|---|---|---|---|
| 1 | Configura | Representantes por parte, asesor, responsable de la capacitación (3.1) | Configuración completa | — |
| 2 | Pide la designación | Oficio al sindicato (CSH-1 A) o convocatoria con su constancia de publicación y el registro del envío al personal que trabaja a distancia (CSH-1 B) | Acuse del sindicato o constancia firmada | Paso 1 |
| 3 | Las personas trabajadoras designan | Acceso temporal para la mesa o para quien reúne firmas (CSH-2), o carga del oficio sindical | Designación registrada. Si no hay quien pueda representar, el paso queda en ámbar con el acta de hechos firmada (CSH-12) y el botón «Repetir la convocatoria» | Paso 2 |
| 4 | Constituye la comisión | Acta CSH-3 y constancias CSH-10 | Acta firmada por todas las personas integrantes | Paso 3 |
| 5 | Capacita | Inducción y programa anual (CSH-7) | Constancias de inducción | Paso 4 |
| 6 | Programa los recorridos | Calendario visual (CSH-4) | Programa con acuse de la Empresa | Paso 4 |
| 7 | Opera | Recorridos guiados, medidas y respuestas, investigaciones, reportes, difusión, sesiones (CSH-11) y tareas que mandan otras NOMs (opinión sobre el EPP, lugares de teletrabajo) | Recurrente | Paso 6 |

Reglas:
- Los pasos 5 a 7 muestran «Todavía no aplica: primero constituye la comisión» mientras el paso 4 no esté completo (corrida 1, sección 5).
- Las rutas de otras NOMs que dependen de la comisión muestran el candado con el botón al paso 4 de esta ruta: NOM-030 paso 6 (Comunica), NOM-037 paso 4 (La comisión revisa la lista). La NOM-017 no se bloquea: sin comisión envía la selección solo al responsable (NOM-017, 3.6).

### 3.1 Configuración de la comisión (centro)

- TRAMO019 calculado, sin edición.
- CSH_REPRESENTANTES_POR_PARTE: 1 con <15; con ≥15, 2 por omisión y mínimo 1, igual para ambas partes.
- CSH_COMISIONES, con justificación obligatoria desde la segunda comisión (7.5).
- CSH_ASESOR_EXTERNO y CSH_CAP_RESPONSABLE.
- CSH_PLATAFORMA (Sí por omisión).
- Mientras Axia RH no los cree: CENTRO_FECHA_INICIO_OPERACIONES y CENTRO_NUM_TURNOS.

### 3.2 Configuración de la comisión (empresa)

Plazos internos, sin valor legal y editables por AEXIS o RH:
- CSH_ALERTA_DIAS, CSH_DIAS_AJUSTE_TRAMO, CSH_DIAS_SUSTITUCION, CSH_DIAS_RESPUESTA_MEDIDAS y CSH_HORAS_CANALIZACION;
- CSH_DIAS_PUBLICACION_CONVOCATORIA y CSH_DIAS_INVESTIGACION;
- CSH_CAP_DURACION (en el centro).

Además, EMPRESA_MEMBRETE mientras Axia RH no lo cree.

### 3.3 Tablero de la comisión (RH, Dirección, AEXIS)

Por centro:
- estado de la comisión (sección 4.1) e integrantes con su cargo, periodo y estado de inducción;
- próximos vencimientos y filas N019 con su estado;
- medidas sin respuesta y medidas abiertas;
- investigaciones abiertas;
- documentos pendientes de firma o acuse;
- acuerdos de otras NOMs pendientes de sesión (3.16) y tareas de otras NOMs abiertas (lugares de teletrabajo por revisar, opiniones sobre EPP), solo con su estado;
- botón «Expediente de inspección» (EXP-019).

La Empresa responde aquí las medidas (CSH-9).

### 3.4 Bandeja: tipos de pendiente (v1.2; forma de la corrida 1, 3.3)

Cada pendiente sale de un aviso o de una tarea ya especificados. Lo puramente informativo va a notificaciones, no a la bandeja. La fecha límite sale de la tabla de plazos (6.1) o de la configuración; «—» significa que no tiene fecha límite.

| Pendiente | Para quién | Se cierra cuando | Fecha límite |
|---|---|---|---|
| Configura la comisión | RH, AEXIS | Configuración completa | — |
| Firma la solicitud de designación (oficio o convocatoria) | Representante | CSH-1 firmado | Centro nuevo: la referencia de N019-01 (sección 7.2 de esta especificación) |
| Registra la publicación de la convocatoria y su envío al personal a distancia | Quien publica (RH) | Constancia firmada por quien publicó y dos testigos | Cierre de candidaturas |
| Captura la designación | Mesa o quien reúne firmas (acceso temporal) | CSH-2 firmado | Fecha de la asamblea o fin de firmas |
| Firma el acta de la comisión | Representante, integrantes y, con sindicato, su representante | CSH-3 firmada | — |
| Firma el acta de hechos | Representante y testigos | CSH-12 firmada | — |
| Acusa tu nombramiento o tu constancia | Persona integrante | Acuse de CSH-10 | — |
| Toma tu curso de inducción o el anual | Persona integrante (Axia CYA) | Constancia registrada | Inducción: inmediata (10.3). Anual: 6.2 |
| Integra el programa de recorridos | Coordinador, secretario | CSH-4 con acuse de la Empresa | PLAZO_CSH_PROGRAMA_CONSTITUCION o PLAZO_CSH_PROGRAMA_ANUAL |
| Haz el recorrido del [fecha] | Integrantes convocados | CSH-5 firmada y entregada | Vencimiento por mes calendario (6.2) |
| Haz el recorrido extraordinario | Todos los integrantes | CSH-5 extraordinaria firmada y entregada | Disparador + PLAZO_CSH_EXTRAORDINARIO |
| Firma el acta del recorrido | Integrantes que participaron | Firmas completas | — |
| Responde las medidas de la comisión | Dirección o CSH_RESP_FIRMA_NOMBRE | CSH-9 firmada | CSH_DIAS_RESPUESTA_MEDIDAS |
| Da seguimiento a las medidas | Coordinador, secretario | Seguimiento registrado | Vencimiento por mes calendario (6.2) |
| Investiga el accidente de [mes] | Integrantes asignados | CSH-6 cerrada y entregada | CSH_DIAS_INVESTIGACION |
| Entrega la información para la investigación | RH | Entrega registrada con acuse de la comisión | — |
| Revisa el reporte recibido | Integrantes | Transmitido, calificado o descartado con motivo | Falla de asiento: CSH_ALERTA_DIAS |
| Canaliza un reporte | Integrante que lo recibió | CSH_CANALIZACION registrada | CSH_HORAS_CANALIZACION |
| Publica el aviso de difusión | RH | CSH_DIFUSION registrada | — |
| Cubre la vacante o ajusta la integración | RH | Acta de actualización firmada | CSH_DIAS_SUSTITUCION o CSH_DIAS_AJUSTE_TRAMO |
| Renueva la comisión | RH | Acta de renovación firmada | CSH_PERIODO_FIN |
| **Celebra una sesión para: [acuerdos pendientes]** (v1.2) | Secretario y coordinador; con <15, la representación de las personas trabajadoras | CSH-11 firmada con esos acuerdos | — (sin recordatorio: lo operativo no se programa) |
| **Acusa la hoja de riesgos del teletrabajo** (v1.2) | Integrantes de la comisión del centro | Primer acuse de cualquier integrante (NOM037_IR_ACUSE_CSH_FECHA) | — |
| **Revisa el lugar de teletrabajo de [persona]** (v1.2) | Integrantes de la comisión del centro, nunca la persona evaluada | Validación firmada por un integrante de cada representación | **Sin fecha límite**; un solo recordatorio, al recibir la lista |
| **Confirma la revisión de [persona]** (v1.2) | Integrante de la otra representación | «Estoy de acuerdo» o «Tengo observaciones» | — |
| **Da tu opinión sobre el equipo de protección elegido** (v1.2) | Integrantes vigentes de la comisión del centro | Respuesta propia, o vence NOM017_DIAS_RECOMENDACION | La que fija la NOM-017 (NOM017_DIAS_RECOMENDACION) |

Reglas:
- Las tareas y notificaciones a las personas integrantes solo se envían dentro de su turno (JORNADA_ID; LFT 510).
- El coordinador ve, además, el estado de toda la comisión.
- Los pendientes de teletrabajo y de EPP se resuelven en las pantallas de la NOM-037 (3.6 y 3.7) y de la NOM-017 (3.6); el botón «Resolver» abre esa pantalla. Este módulo solo aporta quién los recibe y cuándo se cierran.
- Los avisos AV-1 y AV-3 de la NOM-037 llegan como notificación, no como pendiente (3.15).

### 3.5 Calendario

Diseño completo en «NOM-019 - Comisión en la plataforma», apartado 7. Es la primera capa del calendario común de la familia (encargo a Axia Plataforma).

- **Vistas:** año, trimestre, mes y semana.
- **Colores por tipo de evento:** recorrido ordinario, recorrido extraordinario, capacitación, visita de AEXIS y fechas límite.
- **Edición:** arrastrar y soltar; clic en un día para crear un recorrido con áreas, hora (CSH_REC_HORA_PROG), duración (CSH_REC_DURACION_EST) y convocados (CSH_REC_CONVOCADOS).
- **Sugerencia inicial:** fechas que respetan la regla de periodicidad (6.2), con las áreas de prioridad alta primero.
- **Turnos:** se ven los turnos de los convocados. Si la hora cae fuera del turno de alguno, el sistema avisa y pide confirmación.
- **Bitácora:** CSH_PROG_BITACORA registra cada cambio. Un cambio que rompe la periodicidad, o una cancelación, sube CSH_PROG_VERSION y genera un CSH-4 nuevo para acuse de la Empresa.
- **Calendarios externos** (CSH_CAL_MODO, por persona):
  - fase 1, invitación por correo;
  - fase 2, suscripción con enlace personal revocable;
  - fase 3, más adelante: cuenta de Google o Microsoft 365, solo para crear eventos y consultar si la persona está libre u ocupada.
- **Reglas de los eventos externos:** llevan solo título, fecha, hora, áreas y enlace. La plataforma manda: si alguien mueve el evento en su calendario, el programa no cambia. Solo se lee la respuesta de asistencia (CSH_CAL_RESPUESTA).

### 3.6 Recorrido guiado (móvil, con modo sin conexión)

1. Inicio: se registra la hora.
2. Lista de verificación por área, armada con:
   - los puntos de CSH_PUNTOS_VERIFICACION de las NOMs activas del centro;
   - las recomendaciones pendientes;
   - los aspectos del diagnóstico de la NOM-030 en el área;
   - los puntos libres que agregue la comisión.
3. Respuesta por punto: Cumple / No cumple / No aplica / No se pudo verificar.
4. Por hallazgo:
   - tipo, descripción y fotografía tomada en la aplicación (no se guarda en la galería);
   - aviso de no fotografiar rostros;
   - fundamento y medida sugeridos del catálogo, editables.
5. Orientación a las personas trabajadoras (9.10): Sí o No, y áreas.
6. Cierre:
   - se registra la hora de término;
   - cada participante confirma las recomendaciones y su prioridad, y solo pasan al acta las que confirman todos (consenso);
   - las discrepancias quedan en observaciones.
7. Generación de CSH-5, firma de los participantes y entrega automática a la Empresa con acuse.

### 3.7 Investigación guiada

Siete pasos:
1. Apertura.
2. Hechos.
3. Información de la Empresa (5.9), con solicitud a RH y acuse de la comisión.
4. Testimonios.
5. Análisis de causas: clasificación con el catálogo de la Guía de referencia I y preguntas sucesivas de «¿por qué ocurrió?».
6. Medidas.
7. Informe.

Genera CSH-6 completo y la versión de difusión (CSH-8 b).

**Accidentes fuera del centro (v1.2):**
- **Lugar de teletrabajo** (INC-1 con RT_LUGAR_TIPO = «Lugar de teletrabajo», o AV-3 de la NOM-037): la investigación se hace a distancia, con la información de la persona, la lista de verificación y las fotografías ya validadas (5.12 de la NOM-037). La comisión solo visita el lugar con la autorización escrita de la persona, con el mismo formulario del portal que usa la NOM-037 para las visitas. CSH-6 imprime como lugar «Lugar de teletrabajo», sin el domicilio.
- **Instalación de cliente** (3.18): la investigación la hace la comisión del centro de adscripción. La información del 5.9 que esté en poder del cliente la pide RH al cliente; si no la obtiene, la entrega se registra como «No proporcionada por el cliente», con fecha. CSH-6 imprime como lugar el nombre de la instalación.

### 3.8 Medidas

Registro CSH_MEDIDA, con filtros por centro, estado, prioridad y origen. La Empresa responde con CSH-9 (regla de la sección 5.6). El seguimiento lo registran los integrantes en cada recorrido, o como tarea aparte cuando vence la periodicidad de seguimiento (6.2).

### 3.9 Capacitación

- Programa anual (CSH-7).
- Asignación de cursos de Axia CYA: inducción y curso anual.
- Sesiones de los temas 10.2 e) y f) con AEXIS.
- Constancias por persona.

### 3.10 Designación obrera sin sindicato

Pantalla para la mesa de la asamblea o para quienes reúnen firmas, con acceso temporal por código de un solo uso que solo ve este evento.

**Captura:**
- mesa y asistencia (o firmas de conformidad);
- candidaturas, ya filtradas con la validación 5.1.4;
- votos y cargo obrero.

**Lo que ve la Empresa:** únicamente la relación de personas del centro y el resultado final, sin intervenir.

**Relación de personas del centro (v1.2):** las de CSH_PLANTILLA_CENTRO a la fecha, incluidas las que trabajan en teletrabajo y en instalaciones de clientes; todas pueden votar o firmar. Con la variante de asamblea, la mesa puede registrar la asistencia por videollamada (CSH_ASAMBLEA_ENLACE); quien asiste así cuenta como presente y firma la lista en la plataforma.

### 3.11 Reportes (público por QR)

- Formulario sin cuenta, con opción anónima. Las personas que trabajan a distancia (teletrabajo o instalaciones de clientes) lo encuentran en su portal, con su centro de adscripción ya elegido.
- Tipos: condición insegura, propuesta, violencia laboral o acontecimiento traumático severo, riesgo grave e inminente y, solo en centros con HAY_BIPEDESTACION = Sí, falla de asiento o de área de descanso (flujo en 3.13).
- **Riesgo grave e inminente:** dispara el procedimiento RI de la NOM-030 y avisa de inmediato a NOM030_RI_PUESTOS_AVISO, sin esperar a la comisión.
- **Violencia laboral o acontecimiento traumático severo:** se canaliza (sección 12) y no se guarda el contenido en la comisión.

### 3.12 Expediente de inspección (EXP-019)

PDF con el índice y los documentos en el orden de la sección 13.2. Lo pueden generar RH, Dirección, AEXIS y el secretario.

### 3.13 Trabajo de pie (solo con HAY_BIPEDESTACION = Sí)

Datos que se leen de Axia RH, sin recapturarlos: HAY_BIPEDESTACION, PUESTO_BIPEDESTACION, PUESTO_ASIENTO_EN_PUESTO, CENTRO_DESCANSO_BIPEDESTACION y CENTRO_DESCANSO_UBICACION. Sin Axia RH (modalidad 2) se capturan en la capa de datos de Axia RH, como el resto de la plantilla.

#### 3.13.1 Reporte de falla de asiento o de área de descanso

1. **Quién reporta.** Cualquier persona trabajadora por QR (con opción anónima) o un integrante desde su bandeja.
2. **Captura.** Puesto o área, tipo de falla (asiento dañado o inestable; respaldo dañado; asientos insuficientes; área de descanso sin asientos, ocupada para otro uso o sin señalización; otra), descripción y fotografía opcional tomada en la aplicación.
3. **Transmisión.** El reporte llega a la bandeja de la comisión. Cualquier integrante lo confirma con un clic y el sistema crea una CSH_MEDIDA con:
   - origen «Reporte» y referencia al reporte;
   - recomendación precargada: «Reparar o reemplazar el asiento o acondicionar el área de descanso», editable;
   - fundamento: disposiciones de bipedestación, Quinta, fr. VII, y Sexta, inciso c); para las áreas de descanso, además, Quinta, frs. II y X; antes del 03/03/2027, LFT, art. 132, fr. V;
   - prioridad Alta por omisión, editable.
4. **Si la comisión lo descarta** (duplicado, no es falla), anota el motivo y el reporte se cierra sin medida.
5. **Respuesta de la Empresa.** Con CSH-9, origen «Reporte». Como el fundamento es obligatorio, no se ofrece «No procedente» (5.6).
6. **Seguimiento.** El de cualquier medida (3.8 y 6.2). La comisión verifica el arreglo en el siguiente recorrido (punto BIP-2).
7. **No abre recorrido extraordinario.** Solo lo abre si la comisión lo califica como condición insegura que lo amerita (9.9 c), con el flujo general.

#### 3.13.2 Puntos de verificación (catálogo CSH_PUNTOS_VERIFICACION)

| Clave | Punto (lenguaje sencillo) | Se incluye en | Fundamento (con vigencia) |
|---|---|---|---|
| BIP-1 | Los puestos que trabajan de pie con asiento en el puesto lo tienen, con respaldo, adecuado a la actividad y sin estorbar ni generar riesgos | Áreas con algún puesto con PUESTO_ASIENTO_EN_PUESTO = Sí | LFT 132, fr. V; desde el 03/03/2027, disposiciones, Quinta, frs. II a) y VII |
| BIP-2 | Los asientos y sillas están completos, estables y con el respaldo en buen estado; las fallas reportadas se atendieron | Todas las áreas con puestos de pie | LFT 132, fr. V; desde el 03/03/2027, disposiciones, Quinta, fr. VII, y Sexta, c) |
| BIP-3 | El área de descanso del Anexo D existe, está en el lugar acordado y tiene asientos o sillas con respaldo suficientes y libres | Centros con algún puesto de pie sin asiento en el puesto; el lugar se lee de CENTRO_DESCANSO_UBICACION | LFT 132, fr. V; desde el 03/03/2027, disposiciones, Quinta, fr. II |
| BIP-4 | El área de descanso está señalizada | Igual que BIP-3 | Desde el 03/03/2027, disposiciones, Quinta, fr. X. Antes, no se incluye |

Un «No cumple» genera una recomendación con el flujo normal del recorrido (consenso, CSH-5, CSH_MEDIDA y CSH-9). El acta no lleva un apartado propio de trabajo de pie.

#### 3.13.3 Lo que la comisión no hace

- No fija la frecuencia ni la duración de los descansos; esas cifras están en el RIT y en las tablas de Axia RH.
- No evalúa la salud ni recibe molestias de las personas trabajadoras: la canalización médica es de la Empresa (disposiciones, Quinta, fr. XI) y se registra en la ficha de trabajo de pie.
- No acuerda el lugar de descanso: lo acuerda la Comisión Mixta del RIT (Axia RH).

#### 3.13.4 Datos para la ficha de trabajo de pie (por centro, derivados)

- CSH_BIP_FALLAS_ABIERTAS: medidas con origen «Reporte» de tipo falla de asiento o de área que no están «Concluida con evidencia».
- CSH_BIP_ULTIMA_VERIFICACION: fecha del último recorrido cerrado que evaluó BIP-1 a BIP-4.
- CSH_BIP_HALLAZGOS: resultado de BIP-1 a BIP-4 en ese recorrido.

La ficha los muestra como evidencia de su punto 5, sin captura doble.

### 3.14 Convocatoria y su publicación (CSH-1 B) (v1.2)

1. **Captura.** Asistente de un paso por pantalla. Las fechas se validan al capturarlas (5.1.6 y 5.1.7).
2. **Personal que trabaja a distancia.** Si en el centro hay personas con TELETRABAJO_ACTIVO = Sí o personas adscritas al centro que trabajan en una instalación de cliente (3.18), la convocatoria les llega por un medio a distancia y queda registrado:
   - CSH_PUB_DISTANCIA_MEDIO: Portal / Correo / Portal y correo;
   - CSH_PUB_DISTANCIA_FECHA: con «Portal», la pone el sistema al publicar en el portal de cada persona; con «Correo», se captura.
   - La constancia de publicación lo imprime (texto en el anexo de integración).
3. **Fotografía de la colocación** (CSH_FOTO_PUBLICACION): opcional y recomendada. Si falta, aviso en ámbar: «Sin fotografía, la publicación se acredita con la firma de quien publicó y de dos testigos. La fotografía la refuerza; puedes subirla después.» El botón «Registrar la publicación» sigue activo. Si se sube después, la constancia se vuelve a generar con la frase «Se adjunta fotografía de su colocación».
4. **Fila N037-16 de la NOM-037** (5.14): en un centro con NOM037_REQUIERE = Sí, se lee de aquí. Está en «Cumple» si la última convocatoria CSH-1 B del centro tiene CSH_PUB_DISTANCIA_MEDIO y CSH_PUB_DISTANCIA_FECHA dentro del periodo de candidaturas. Con sindicato (CSH-1 A) la convocatoria es del sindicato y la fila sigue con captura manual, como hoy. La parte de la comisión mixta de capacitación es de Axia CYA.

### 3.15 Teletrabajo: lo que hace la comisión (v1.2; solo con NOM037_REQUIERE = Sí)

Las pantallas son las de la especificación de la NOM-037 (3.6 y 3.7). Este módulo aporta las personas integrantes, sus permisos, sus pendientes y el acta donde se adopta la lista.

| Tarea | Regla |
|---|---|
| Adoptar la lista de verificación (NOM-037, 4.17) | Acuerdo en el acta de sesión CSH-11 (3.16). Al firmarse el acta se registra NOM037_LV_ADOPCION (versión y fecha) y la fila N037-05 pasa a «Cumple» |
| Acusar la hoja de riesgos (NOM037-IR) | La firma un integrante de cualquier representación; el primer acuse cierra el pendiente de todos (NOM037_IR_ACUSE_CSH_FECHA) |
| Revisar el lugar de teletrabajo de cada persona | Resultado Apto / Apto con medidas / No apto («Listo para teletrabajar», «Listo, con ajustes», «No se puede teletrabajar ahí»). Firma al menos un integrante de cada representación; nunca la persona evaluada. **Sin fecha límite, sin vencimiento ni escalamiento; un solo recordatorio, al recibir la lista** |
| Recibir los avisos AV-1 y AV-3 | Notificación a las personas integrantes del centro. El AV-1 de hecho grave llega sin tipo ni descripción: «Se recibió un aviso que atiende otra área» (lo atiende el responsable de la NOM-035). El AV-3 abre INC-1 en Axia RH y, con él, la investigación (3.7). La comisión no canaliza estos avisos: la NOM-037 los dirige |
| Consultar lo del 5.12 | Listas, fotografías, validaciones y T1 de las personas en teletrabajo adscritas al centro, en pantalla, con bitácora de accesos. No se descargan ni se integran a EXP-019 |

Reglas:
- **Facilidades del 5.14 (C27).** Las personas integrantes que trabajan parte de su jornada en teletrabajo participan por videollamada en las sesiones (CSH-11) y, con la variante de asamblea, en la designación. Los recorridos son presenciales y dentro de su jornada.
- **Sin puntos de verificación de teletrabajo** en los recorridos (mapa, apartado 4).
- **Centro sin representación de las personas trabajadoras** porque todo el personal está en teletrabajo total (CSH-12 con ese motivo): la lista la adopta el representante de la Empresa con constancia y la Empresa valida los lugares (NOM-037, 3.6). Este módulo solo aporta el acta de hechos.

### 3.16 Acta de sesión de la comisión (CSH-11) (v1.2; aprobada por el usuario el 18/12/2026, provisional)

La NOM-019 vigente no establece sesiones periódicas: la comisión opera con recorridos. Pero otras NOMs le piden acuerdos que no pueden esperar al siguiente recorrido. CSH-11 es el acta para esos acuerdos.

1. **Acuerdos pendientes** (CSH_ACUERDOS_PENDIENTES, por comisión). Cada NOM que necesita un acuerdo deposita uno con: NOM de origen, clave, texto del acuerdo tomado de su modelo (con las variables resueltas), anexo si lo hay y el registro que se hace al firmarse. Carga inicial: «Adoptar la lista de verificación de teletrabajo, versión X» (NOM-037, modelo LV, apartado 2; registra NOM037_LV_ADOPCION).
2. **Pendiente** «Celebra una sesión para: [acuerdos]» al secretario y al coordinador (con <15, a la representación de las personas trabajadoras). **Sin fecha límite, sin recordatorio y sin alerta**: lo operativo no se programa (criterio del usuario, 07 y 08/12/2026). La sesión puede celebrarse el mismo día que un recorrido, con su propia acta.
3. **Asistente:** fecha, hora, lugar o «por videollamada»; personas presentes (al menos una de cada representación); asesor, si asiste (sin voto).
4. **Acuerdos:** primero los de otras NOMs, en el orden en que llegaron; después, si la comisión quiere, acuerdos propios en texto libre. El ordinal (PRIMERO, SEGUNDO…) lo pone el sistema según el orden.
5. **Por cada acuerdo de otra NOM:** «Se aprueba» o «Se pospone» (con nota). Si la comisión quiere cambiar el contenido (por ejemplo, reactivos de la lista), el cambio se hace en la NOM de origen, que genera una versión nueva y sustituye el acuerdo pendiente. Lo pospuesto sigue en CSH_ACUERDOS_PENDIENTES.
6. **Firma:** las personas presentes. Al quedar firmada, cada acuerdo aprobado hace su registro en la NOM de origen y sale de la lista de pendientes. La Empresa recibe copia por notificación; no hace falta su acuse.

### 3.17 Equipo de protección personal (v1.2; solo con NOM017_REQUIERE = Sí)

**Opinión sobre la selección del EPP** (NOM-017-STPS-2024, 5.3 a) 4; NOM-017, especificación v1.1, 3.6):
- La NOM-017 envía la selección a la persona titular de NOM030_RESPONSABLE y a los integrantes vigentes de CSH_INTEGRANTES del centro. Este módulo le da la lista de destinatarios y el pendiente «Da tu opinión sobre el equipo de protección elegido».
- Cada integrante responde por su cuenta en la pantalla de la NOM-017: «Sin observaciones» / «Recomiendo con cambios» / «No recomiendo», con texto si no es «Sin observaciones». Si la comisión quiere una postura común, puede acordarla en sesión (CSH-11) y cada integrante la responde igual; no es obligatorio.
- Para opinar, la persona integrante ve en modo de consulta el análisis de riesgos (NOM017-AR) y la propuesta de selección de su centro.
- Destinatarios según el estado de la comisión (4.1): con «Vigente», «Integración incompleta», «Integración por ajustar» o «Periodo vencido», las personas integrantes vigentes; con «Sin comisión», «En integración» o «Sin representación posible», nadie de la comisión, y la NOM-017 deja la constancia «sin comisión constituida».
- El plazo (NOM017_DIAS_RECOMENDACION) y sus avisos los fija la NOM-017. La falta de respuesta no bloquea la firma de la selección.

**Puntos de verificación PV-017** (CSH_PUNTOS_VERIFICACION; texto y fundamento de «NOM-017 - Diagnóstico y diseño», 4.5):

| Clave | Punto (lenguaje sencillo) | Fundamento (NOM-017-STPS-2024) | Se incluye en |
|---|---|---|---|
| PV-017-01 | Las personas del área usan el equipo de protección que corresponde a su puesto | 5.10 a) | Todas las áreas del centro |
| PV-017-02 | El equipo está en buen estado: sin daños, sin desgaste excesivo, no caducado | 5.3 b); 7.1 e) | Todas las áreas del centro |
| PV-017-03 | Guantes, calzado, mascarillas, tapones y ropa de protección no se comparten | 5.3 d) | Todas las áreas del centro |
| PV-017-04 | Las áreas donde el equipo es obligatorio están señalizadas | 5.11 | Áreas con NOM017_AREA_USO_OBLIGATORIO = Sí |
| PV-017-05 | Hay equipo disponible para visitantes en el acceso a esas áreas | 5.5 a) | Áreas con NOM017_AREA_USO_OBLIGATORIO = Sí |
| PV-017-06 | Las personas de contratistas portan su equipo | 5.10 b) | Todas las áreas del centro |
| PV-017-07 | El equipo se guarda en el lugar y la forma indicados | 7.1 m) | Todas las áreas del centro |
| PV-017-08 | Hay contenedores para el equipo contaminado o desechado | 7.1 n), p) | Todas las áreas del centro |
| PV-017-09 | La ropa de protección contaminada no se lleva a casa | 7.1 o) | Todas las áreas del centro |
| PV-017-10 | El procedimiento del equipo está disponible para consulta en el área | 7.2 | Todas las áreas del centro |

- Solo en centros con NOM017_REQUIERE = Sí. Cada punto admite «No aplica» (por ejemplo, PV-017-06 en un área sin contratistas).
- Un «No cumple» sigue el flujo normal del recorrido (consenso, CSH-5, CSH_MEDIDA y CSH-9). Como el fundamento es una NOM, la Empresa no ve «No procedente» (5.6).
- Los recorridos no sustituyen la supervisión de uso de la NOM-017 (NOM017_FRECUENCIA_SUPERVISION).

**Medidas sobre EPP** (CSH_MED_EPP, Sí/No): vale Sí, sin edición, si la medida sale de un punto PV-017; en las demás medidas, la comisión la puede marcar. Cuando la Empresa responde «Aceptada» o «Alternativa equivalente» a una medida con CSH_MED_EPP = Sí, la NOM-017 recibe el evento de revalidación de su análisis («NOM-017 - Diagnóstico y diseño», 4.2, paso 9, y 6).

### 3.18 Instalaciones de clientes REPSE (v1.2; N3.1, decisión del usuario del 09/12/2026)

Las instalaciones de los clientes no son de la Empresa: ahí la Empresa solo responde por su propio personal.

- **En la instalación no hay** comisión, filas N019, tarjeta, ruta, carteles con QR, recorridos ni puntos BIP o PV-017 de este módulo. La comisión del cliente es la que recorre su instalación.
- **El personal que trabaja ahí** pertenece a la comisión de su centro de adscripción (CT_DOMICILIO):
  - cuenta ahí para el tramo (CSH_PLANTILLA_CENTRO, sección 1) y en la base de la mayoría (CSH_PLANTILLA_FECHA);
  - recibe la convocatoria por el medio a distancia (3.14) y puede votar o firmar;
  - no puede ser candidato a la representación de las personas trabajadoras, porque no labora en el centro (7.2; mismo criterio que el teletrabajo total, C27). Aprobado por el usuario el 18/12/2026 (provisional).
- **Reportes:** los envía desde su portal (3.11). Un reporte de condición insegura en la instalación no se califica para recorrido, porque la comisión no recorre ahí: un integrante lo transmite como CSH_MEDIDA con origen «Reporte», CSH_MED_LUGAR = la instalación y la recomendación precargada «Gestionar con el cliente beneficiario la corrección de la condición reportada», editable. La Empresa responde con CSH-9.
- **Riesgo grave e inminente en la instalación:** aviso inmediato a RH para que la Empresa proteja a su personal y lo gestione con el cliente. No dispara el procedimiento RI de la NOM-030, que no aplica en la instalación.
- **Accidentes:** los investiga la comisión del centro de adscripción (3.7).
- **Medidas** con CSH_MED_LUGAR = instalación: se siguen solo en CSH_MEDIDA. No crean acción en el programa de la NOM-030, que no aplica en la instalación.

---

## 4. Estados

### 4.1 Estado de la comisión (por comisión)

| Estado | Condición |
|---|---|
| Sin comisión | No hay CSH-3 firmado |
| En integración | Hay CSH_SOLICITUD abierta y no hay CSH-3 firmado |
| Vigente | CSH-3 firmado, periodo no vencido, integración conforme al tramo, sin vacantes |
| Integración incompleta | Vacante sin cubrir (baja, cambio de centro o a confianza) o paridad rota |
| Integración por ajustar | TRAMO019 cambió de «<15» a «≥15» y la integración no corresponde (sección 7.2) |
| Periodo vencido | CSH_PERIODO_FIN pasado sin acta de renovación |
| Sin representación posible (v1.2) | CSH-12 firmada y vigente: no hay quien pueda integrar la representación de las personas trabajadoras (5.9) |

Con «Sin representación posible», las filas N019-01 y N019-06 no pasan a «Cumple»: el acta documenta el intento y la causa, no resuelve el incumplimiento. El estado se revisa con cada alta, baja o cambio de clasificación o de modalidad en el centro; en cuanto hay al menos una persona elegible (5.1.4), RH recibe el aviso «Ya hay personas que pueden representar: repite la convocatoria» y el estado vuelve a «Sin comisión» o a «Integración incompleta».

### 4.2 Medidas

Sin respuesta → Aceptada / Alternativa equivalente / No procedente → En curso → Concluida con evidencia.

Una medida solo llega a «Concluida» con evidencia adjunta. Las medidas aceptadas o con alternativa se crean como acción en el programa de la NOM-030, con origen «Comisión», y comparten estado con esa acción.

### 4.3 Documentos

Borrador → Pendiente de firma → Firmado → Entregado (acuse) → No vigente (solo CSH-10, versiones superadas de CSH-4 y CSH-12 cuando se integra la comisión). CSH-11 no lleva acuse de la Empresa: termina en «Firmado».

### 4.4 Filas de la matriz

Se usan los estados comunes de la NOM-030: No aplica · Por determinar · Pendiente · En curso · Cumple · Declarada sin evidencia · Vencida · Incumplida. Una fila solo pasa a «Cumple» con evidencia vigente.

---

## 5. Validaciones

### 5.1 Integración

1. **Paridad.** El acta no se emite con distinto número de integrantes por parte (LFT 509). La Empresa solo elige a sus representantes y, con ≥15, su cargo: no captura funciones ni justificación (v1.2; 5.2 de la NOM-019, cuyas «funciones por desempeñar» son las del acuerdo TERCERO de CSH-3).
2. **Cargos con ≥15.** Debe haber un coordinador y un secretario, uno de cada representación según CSH_CARGO_OBRERO.
3. **Cargos con <15.** Un integrante por parte, sin cargos.
4. **Representación obrera** (v1.2). Puede ser candidata la persona que cumple las tres condiciones:
   - su lugar de prestación titular es el centro (PERSONA_CENTRO_HISTORIAL); no lo es quien trabaja en una instalación de cliente (3.18);
   - CLASIFICACION = Base;
   - PORC_TIEMPO_DOMICILIO < 100 (C27). Con PORC_TIEMPO_DOMICILIO = 100 no puede ser candidata; con menos, sí, y recibe las facilidades del 3.15.

   Quien no cumple puede votar o firmar.
5. **Requisitos previos de CSH-3:**
   - CSH_SOLICITUD con acuse (variante A) o con la constancia de publicación firmada por quien publicó y dos testigos (variante B). La fotografía no es requisito (v1.2);
   - CSH_DESIGNACION u oficio sindical cargado.
6. **Convocatoria.** La fecha de la asamblea o del inicio de firmas no puede ser anterior a CSH_FECHA_PUBLICACION más CSH_DIAS_PUBLICACION_CONVOCATORIA.
7. **Fechas de la convocatoria** (v1.2; corrida 4, 4.4):

   | Regla | Cuándo se revisa | Si no se cumple |
   |---|---|---|
   | CSH_FECHA_CIERRE_CANDIDATURAS no anterior a la fecha de firma de CSH-1 | Al firmar la solicitud | No deja firmar: «El cierre de candidaturas ya pasó. Cambia la fecha.» |
   | Inicio de firmas (CSH_FIRMAS_INICIO) o fecha de la asamblea no anterior a CSH_FECHA_CIERRE_CANDIDATURAS | Al capturar la solicitud | No deja continuar: «Primero se registran las candidaturas y después se vota o se firma.» |
   | CSH_FIRMAS_FIN no anterior a CSH_FIRMAS_INICIO | Al capturar la solicitud | No deja continuar |
   | CSH_FECHA_PUBLICACION no posterior a CSH_FECHA_CIERRE_CANDIDATURAS | Al registrar la publicación | Aviso: «Publicaste después de que cerraban las candidaturas. Cambia las fechas de la convocatoria y vuelve a firmarla.» Botón principal «Cambiar fechas», que crea una nueva versión de la solicitud para firma |
   | CSH_FECHA_RETIRO no anterior a CSH_FECHA_CIERRE_CANDIDATURAS | Al registrar la publicación | No deja registrar: «La convocatoria debe seguir publicada al menos hasta que cierren las candidaturas.» |

8. **Envío a distancia** (v1.2). Si el centro tiene personas en teletrabajo o personas adscritas que trabajan en instalaciones de clientes, «Registrar la publicación» pide CSH_PUB_DISTANCIA_MEDIO y CSH_PUB_DISTANCIA_FECHA. CSH_PUB_DISTANCIA_FECHA no puede ser posterior a CSH_FECHA_CIERRE_CANDIDATURAS (mismo mensaje que la publicación tardía).

### 5.2 Mayoría (P4)

- **CSH_MAYORIA = Sí** si:
  - en la variante A, CSH_PRESENTES supera la mitad de CSH_PLANTILLA_FECHA;
  - en la variante B, cada persona designada supera la mitad de firmas.
- **Variante A sin mayoría.** El acta se emite y registra los números, pero no imprime la marca. El sistema marca «Sin mayoría acreditada» y alerta a RH y a AEXIS. No bloquea.
- **Variante B.** Solo se registra como designada a quien supera la mitad. Si nadie la supera, no hay designación y se ofrece una nueva convocatoria.

### 5.3 Programa de recorridos

- No se presenta si algún intervalo entre recorridos ordinarios excede la periodicidad (6.2).
- Necesita al menos un área con prioridad.
- Se valida el turno de los convocados (solo aviso).

### 5.4 Recorrido

- Al menos un participante de cada representación.
- No se cierra sin hora de término, lugar de cierre y la confirmación de recomendaciones de todos los participantes.

### 5.5 Investigación

- Al menos una causa de fondo.
- No se acepta como única causa de fondo un texto del catálogo CSH_CAUSAS_NO_ADMITIDAS («negligencia», «descuido», «falta de atención» y equivalentes): el sistema pide la condición organizacional detrás.
- Sin datos sensibles: los campos de salario, NSS, CURP, domicilio, teléfono, beneficiarios, edad y sexo no existen en el formulario.
- La versión de difusión no imprime nombre, puesto ni turno de la persona, y la fecha sale solo por mes.
- Con TRAMO019 = <15, aviso de redactar el resumen en términos generales.

### 5.6 Respuesta a medidas (P6)

- «No procedente» no se ofrece si CSH_MED_FUNDAMENTO cita una obligación del RFSST, de una NOM, de la LFT o de las disposiciones de bipedestación (catálogo de fundamentos marcados como obligatorios).
- El motivo es obligatorio en «Alternativa equivalente» y en «No procedente».
- «Aceptada» y «Alternativa» exigen acción, responsable y fecha de término, y crean la acción en el programa de la NOM-030.

### 5.7 Capacitación

- El programa incluye siempre los ocho temas del 10.2 e integra a todas las personas integrantes vigentes.
- Si una persona va a participar en un recorrido sin haber concluido la inducción, el sistema avisa (sin bloquear).

### 5.8 Acta de sesión (CSH-11) (v1.2)

- Al menos una persona presente de cada representación.
- Al menos un acuerdo.
- Un acuerdo de otra NOM no se edita en la sesión: se aprueba o se pospone (3.16).
- No se firma con un acuerdo cuya versión ya no es la vigente en la NOM de origen: el sistema lo sustituye por la versión nueva y pide revisarlo.

### 5.9 Acta de hechos sobre la representación (CSH-12) (v1.2; aprobada por el usuario el 18/12/2026, provisional)

Se ofrece en tres casos, con su motivo (CSH_HECHOS_MOTIVO):
- **Convocatoria sin resultado:** una convocatoria (CSH-1 B) terminó sin candidaturas, sin asistencia a la asamblea o, en la variante de firmas, sin persona que supere la mitad (CSH_HECHOS_CAUSA). Se adjunta la convocatoria con su constancia.
- **Solo personal de confianza:** ninguna persona del centro tiene CLASIFICACION = Base (LFT 183).
- **Nadie trabaja en el centro:** todas las personas de CSH_PLANTILLA_CENTRO tienen PORC_TIEMPO_DOMICILIO = 100 o trabajan en instalaciones de clientes (7.2; C27).

El sistema verifica el motivo con los datos (solo deja elegir el que se cumple). La firman el representante y dos testigos. No sustituye a la comisión ni cambia el estado de las filas N019 (4.1).

---

## 6. Plazos, periodicidades y alertas

### 6.1 Tabla de plazos (con vigencia; la administra AEXIS)

| Clave | Valor vigente | Unidad de cómputo | Fuente |
|---|---|---|---|
| PLAZO_CSH_CONSTITUCION | 90 | Días naturales desde CENTRO_FECHA_INICIO_OPERACIONES | RFSST 47 |
| PLAZO_CSH_PROGRAMA_CONSTITUCION | 30 | Días naturales desde CSH_ACTA_FECHA (constitución o renovación) | 9.3 |
| PLAZO_CSH_PROGRAMA_ANUAL | 30 | Días naturales desde el 1 de enero | 9.3 |
| PLAZO_CSH_EXTRAORDINARIO | 30 | Días naturales desde el disparador | 9.9 |
| PERIODICIDAD_CSH_RECORRIDO | 3 | Meses calendario (C16) | 9.5 |
| PERIODICIDAD_CSH_SEGUIMIENTO | 3 | Meses calendario (C16) | 9.11 |
| PERIODICIDAD_CSH_CAPACITACION | 12 | Meses calendario (C16) | 5.13 |
| PERIODO_CSH_NOMBRAMIENTO | 24 | Meses calendario (C16) | 9.1 |
| CONSERVACION_CSH | 24 | Meses calendario (C16) | 12.4 |
| VIGENCIA_CSH_DICTAMEN_UV | 24 | Meses calendario (C16) | 11.4 |

La columna «Unidad de cómputo» es un dato de la tabla, no del código. Los cuatro plazos que la norma fija en días (constitución, programa a la constitución, programa anual y recorrido extraordinario) se cuentan en días naturales por decisión del usuario (02/12/2026): son plazos cortos de los que depende el cumplimiento, y contarlos por mes calendario podría alargarlos hasta casi el doble. Las periodicidades se cuentan por mes calendario (6.2).

### 6.2 Regla de mes calendario (C16)

Para una periodicidad de N meses con ancla en una fecha del mes M:
- **Vencimiento:** el último día del mes M + N.
- **Día exacto:** la misma fecha del mes M + N (o el último día del mes, si ese día no existe). Ese día se emite el aviso «vence hoy contado por días». Advierte que, contado por días, el plazo se excede al día siguiente.

Anclas:

| Periodicidad | Ancla |
|---|---|
| Recorrido ordinario | Fecha del último recorrido ordinario cerrado. El primero se ancla en el acta de constitución o de renovación |
| Seguimiento de una medida | Fecha de recepción del acta o de la investigación que la propuso y, después, la del último seguimiento registrado. Se detiene al concluir la medida |
| Capacitación anual | Fecha de la última constancia del curso anual de cada persona. La primera se ancla en la constancia de inducción |
| Periodo de nombramientos | Fecha del acta de constitución o de renovación. CSH_PERIODO_FIN = último día del mes M + 24 |
| Conservación | Fecha de cada documento |
| Dictamen de unidad de verificación | Fecha del dictamen |

**CSH_PERIODO_FIN** se imprime en CSH-1, CSH-3 y CSH-10 como fecha de fin de mes. El aviso del día exacto se envía en la fecha aniversario.

### 6.3 Avisos

| Qué | Cuándo | A quién |
|---|---|---|
| Comisión pendiente en centro nuevo | Al alta del centro; a la mitad del plazo; CSH_ALERTA_DIAS antes; al vencer | RH, Dirección, AEXIS |
| Centro que ya operaba sin comisión | Inmediato; fila N019-01 en «Incumplida» | RH, Dirección, AEXIS |
| Programa anual | CSH_ALERTA_DIAS antes del 1 de enero; al vencer | Coordinador, secretario, RH |
| Recorrido ordinario | CSH_ALERTA_DIAS antes del vencimiento; al iniciar el mes de vencimiento; día exacto; cada mes si se vence | Integrantes convocados, RH, AEXIS |
| Recorrido extraordinario | Al abrirse; a la mitad; CSH_ALERTA_DIAS antes; al vencer | Todos los integrantes, RH, AEXIS |
| Medida sin respuesta | Al vencer CSH_DIAS_RESPUESTA_MEDIDAS | RH, Dirección |
| Seguimiento de medidas | Igual que el recorrido ordinario | Coordinador, secretario |
| Inducción | Inmediato al alta del integrante; cada semana hasta concluir | Persona integrante, RH |
| Capacitación anual | Igual que el recorrido ordinario | Persona integrante, RH |
| Fin del periodo | CSH_ALERTA_DIAS antes; al iniciar el mes; día exacto; cada mes si se vence | RH, coordinador, AEXIS |
| Sustitución | Al ocurrir el evento; al vencer CSH_DIAS_SUSTITUCION | RH, coordinador |
| Ajuste de tramo | Al cambiar TRAMO019 a «≥15»; al vencer CSH_DIAS_AJUSTE_TRAMO | RH, AEXIS |
| Canalización | Al vencer CSH_HORAS_CANALIZACION sin registro | Integrante que recibió, RH |
| Investigación | Al vencer CSH_DIAS_INVESTIGACION | Coordinador, secretario |
| Difusión | Si un evento que exige aviso no tiene CSH_DIFUSION en CSH_ALERTA_DIAS | RH |
| Constancia sin acuse | CSH_ALERTA_DIAS después de emitida | Persona integrante |
| Reporte de falla de asiento sin transmitir | CSH_ALERTA_DIAS después de recibido | Coordinador, secretario |
| Lugar de teletrabajo por revisar (v1.2) | **Una vez**, al recibir la lista; sin vencimiento ni escalamiento | Integrantes de la comisión del centro, salvo la persona evaluada |
| Aviso AV-1 o AV-3 de una persona en teletrabajo (v1.2) | Inmediato; el AV-1 de hecho grave, sin tipo ni descripción | Integrantes de la comisión del centro |
| Ya hay personas que pueden representar (v1.2) | Al aparecer la primera persona elegible en un centro con «Sin representación posible» | RH, AEXIS |
| Opinión sobre el EPP (v1.2) | Los que fija la NOM-017 (a la mitad de NOM017_DIAS_RECOMENDACION y al vencer) | Integrantes que no han respondido |

Sin aviso (lo operativo no se programa): los acuerdos pendientes de sesión (3.16) y la publicación sin fotografía (solo el aviso en ámbar de la pantalla, 3.14).

Los avisos a personas trabajadoras se envían dentro de su turno. Los avisos a RH, Dirección y AEXIS siguen la regla general de notificaciones de Axia Plataforma.

---

## 7. Plan anual de cumplimiento (encargo del 02/12/2026)

El plan es común a todo el software y lo diseña Axia Plataforma. Esta sección define qué aporta la NOM-019.

### 7.1 Reglas

1. Entran al plan las filas N019 del centro en estado Pendiente, Por determinar, Vencida, Incumplida o Declarada sin evidencia, además del ajuste por cambio de tramo.
2. **No entran las periodicidades que se cumplen en tiempo.** Los recorridos, el seguimiento y la capacitación se programan en su calendario (3.5 y 3.9). Solo entran al plan si se vencen.
3. El cliente elige libremente el mes de regularización de cada pendiente.
4. Si el mes elegido rebasa el plazo normativo de la tabla 7.2, el sistema advierte sin bloquear: «El mes elegido rebasa el plazo que fija la norma; mientras tanto hay incumplimiento sancionable».
5. El plan no cambia el estado de la fila ni detiene los avisos de la sección 6.3. La fila solo pasa a «Cumple» con evidencia vigente.
6. El plan es interno y no se imprime en ningún documento de la NOM-019 ni en EXP-019.

### 7.2 Pendientes de la NOM-019 y referencia para la advertencia

| Fila | Pendiente | Referencia para advertir |
|---|---|---|
| N019-01 / N019-02 | Constituir la comisión | Centro nuevo: CENTRO_FECHA_INICIO_OPERACIONES + PLAZO_CSH_CONSTITUCION. Centro que ya operaba: incumplimiento vigente desde la contratación; cualquier mes genera la advertencia |
| N019-04 | Solicitud de designación | La misma de N019-01 |
| N019-05 / N019-06 | Integración o acta incompleta, vacante sin cubrir | Vigente desde el evento: cualquier mes genera la advertencia. El plazo interno CSH_DIAS_SUSTITUCION se muestra como referencia |
| Ajuste de tramo | Reintegrar con coordinador, secretario y vocales al llegar a 15 | La NOM no fija plazo. Se advierte contra el plazo interno CSH_DIAS_AJUSTE_TRAMO (se conserva por C18), aclarando que la integración no corresponde al tramo desde la fecha del cambio |
| N019-09 | Renovación del periodo | CSH_PERIODO_FIN |
| N019-10 | Programa anual | El plazo de 6.1 que corresponda |
| N019-11 | Recorrido ordinario vencido | Vencimiento por mes calendario (6.2) |
| N019-12 | Recorrido extraordinario vencido | Disparador + PLAZO_CSH_EXTRAORDINARIO |
| N019-15 | Respuesta o seguimiento vencido | CSH_DIAS_RESPUESTA_MEDIDAS (interno) o vencimiento del seguimiento (6.2) |
| N019-16 | Difusión pendiente | La NOM no fija plazo; cualquier mes posterior al evento genera la advertencia |
| N019-17 / N019-18 | Capacitación anual vencida; inducción pendiente | Vencimiento por mes calendario; la inducción es inmediata (10.3), así que cualquier mes genera la advertencia |
| N019-21, N019-19 | Facilidades no acreditadas | Vigente; cualquier mes genera la advertencia |
| N019-25 | Dictamen de unidad de verificación vencido (opcional) | No genera advertencia: es estratégico |

Con «Sin representación posible» (4.1), N019-01 sigue en el plan con su advertencia; la pantalla del plan muestra la fecha del acta de hechos y su motivo. Las instalaciones de clientes no aportan pendientes (3.18).

---

## 8. Medidas y conexión con la NOM-030

- Cada recomendación confirmada en CSH-5, cada medida de CSH-6, cada reporte de falla de asiento o de área de descanso transmitido (3.13.1) y cada reporte de una instalación de cliente transmitido (3.18) crea una fila de CSH_MEDIDA.
- Campos nuevos de CSH_MEDIDA (v1.2): CSH_MED_EPP (3.17) y CSH_MED_LUGAR (centro, por omisión, o la instalación de cliente; 3.18).
- La respuesta «Aceptada» o «Alternativa» crea una acción en el programa de la NOM-030 (filas ACC_*), con origen «Comisión» (encargo a la NOM-030). La acción y la medida comparten responsable, fechas, evidencia y estado. Excepción: las medidas con CSH_MED_LUGAR = instalación de cliente se siguen solo en CSH_MEDIDA (3.18).
- Con CSH_MED_EPP = Sí, la respuesta «Aceptada» o «Alternativa» manda además el evento de revalidación a la NOM-017 (3.17).
- Los hallazgos de cada acta quedan disponibles como insumo del inciso a) de la siguiente versión del diagnóstico de la NOM-030.
- El acuse de recepción del diagnóstico y del programa de la NOM-030 por la comisión lo genera la NOM-030 (bloque de acuses). Este módulo solo aporta CSH_INTEGRANTES, de donde se derivan CSH_INTEGRANTE_NOMBRE y CSH_INTEGRANTE_REPRESENTACION.

---

## 9. Investigaciones e INC-1

- **Apertura.** Cada INC-1 de Axia RH abre una investigación en el centro del evento. Solo se copian: fecha, hora, lugar, actividad, nombre, puesto, área, turno y antigüedad en el puesto.
- **Recorrido extraordinario automático.** El evento de resultado del riesgo de trabajo (encargo a Axia RH) con incapacidad permanente o defunción abre un recorrido extraordinario.
- **Información de la Empresa (5.9).** La solicitud llega a RH como tarea. La entrega se registra con fecha y acuse de la comisión.
- **Sin Axia RH.** La investigación se abre a mano. El sistema pide los mismos datos mínimos.
- **Lugar del evento** (v1.2). Con RT_LUGAR_TIPO = «Lugar de teletrabajo» (INC-1, o AV-3 de la NOM-037) o con el evento en una instalación de cliente, la investigación la abre la comisión del centro de adscripción (CT_DOMICILIO) y sigue las reglas de 3.7. El domicilio del lugar de teletrabajo no se copia.

---

## 10. Difusión

| Aviso | Se genera | Contenido |
|---|---|---|
| CSH-8 a | Al firmarse CSH-3 y en cada actualización | Relación de integrantes con puesto, turno y área |
| CSH-8 b | Al cerrar una investigación | Versión sin identificación de la persona |
| CSH-8 c | Al cerrar un recorrido con medidas | Medidas propuestas |

- Se publican en la plataforma y como PDF para LUGARES_PUBLICACION, con registro de publicación: fecha, lugares y fotografía opcional. Las personas que trabajan a distancia los reciben en su portal (v1.2).
- Todos llevan CSH_QR_REPORTE.

---

## 11. Capacitación (interfaz con Axia CYA)

- **Inducción.** El alta de una persona en CSH_INTEGRANTES asigna el curso de inducción (10.2 a a d). La constancia de Axia CYA llena CSH_INT_INDUCCION_FECHA.
- **Programa anual (CSH-7).** Asigna el curso anual (10.2 a a h).
- **Temas e) y f).** Los imparte AEXIS con contenido derivado de las NOMs activas del centro (CSH_CAP_NOMS_CENTRO). Se registran como sesión en el calendario.
- **Evidencia.** Las constancias son la evidencia de N019-17 y N019-18. La DC-3 es opcional y la decide Axia CYA.
- **Filas de MATRIZ_CAPACITACION_NOM** (v1.2; ya cargadas en la interfaz con Axia CYA v1.4, sin cambios):

| CAP_ID | Fuente | Tema | Para quién | Ingreso | Periodicidad | Evidencia | Fila |
|---|---|---|---|---|---|---|---|
| CAP-019-01 | NOM-019, sección 11 de esta especificación | Inducción de integrantes de la comisión de seguridad e higiene (10.2 a a d) | Alta en CSH_INTEGRANTES | Sí, al ser designado | — | Constancia de Axia CYA (DC-3 opcional) | N019-18 |
| CAP-019-02 | NOM-019, 5.13 | Capacitación anual de integrantes (10.2 a a h; e y f, AEXIS con las NOMs del centro) | Integrantes vigentes de CSH_INTEGRANTES | No | PERIODICIDAD_CSH_CAPACITACION | Constancias de Axia CYA (DC-3 opcional) | N019-17 |

  Los temas de teletrabajo y de EPP no generan filas de este módulo: son de la NOM-037 (CAP-037) y de la NOM-017 (CAP-017).

---

## 12. Reportes y canalización (NOM-035, 6.4 y 6.5)

- Un integrante que reciba un reporte de violencia laboral, de prácticas contrarias al entorno favorable o de un acontecimiento traumático severo usa «Canalizar».
- El contenido va directo al canal de denuncias, CANAL_DENUNCIAS (6.4), o al responsable de la NOM-035 (6.5). En la comisión solo quedan CSH_CANALIZACION (folio, tipo y fechas).
- **Pregunta previa (27/12/2026).** En los reportes del 6.4 que van al canal de la plataforma (CANAL_DENUNCIAS_PLATAFORMA = Sí), antes de capturar los hechos el sistema pregunta «¿Los hechos te señalan a ti?» (COMPLIANCE_QUEJA_REGISTRA_SENALADO). Es obligatoria y no trae respuesta marcada.
  - **Con No,** sigue como siempre.
  - **Con Sí,** muestra el texto de Axia Compliance TXT-PA-SENALADO y ofrece primero que la persona lo escriba ahora en el canal o que lo reciba alguien más. Si elige una de esas dos, aquí no se registra nada: ni CSH_CANALIZACION ni la respuesta, porque dejarían ver a la comisión que hubo una queja contra uno de sus integrantes.
  - **Si aun así lo registra el integrante señalado,** se envía igual, porque la queja no puede perderse. CSH_CANALIZACION queda como cualquier otra, con folio, tipo y fechas.
  - **La respuesta la ve solo la Unidad de Atención.** No se guarda en CSH_CANALIZACION, no aparece en la bitácora que consulta la Empresa ni en ningún reporte de la comisión.
- **La clave de seguimiento nunca se muestra a la comisión,** se conteste lo que se conteste; ve solo el folio.
- Si pasa CSH_HORAS_CANALIZACION sin registro, se envía el aviso de la sección 6.3.
- Los reportes por QR de ese tipo siguen el mismo camino sin pasar por la comisión.

---

## 13. Documentos

### 13.1 Catálogo

| Clave | Documento | Variantes | Se genera | Membrete | Conservación |
|---|---|---|---|---|---|
| CSH-1 | Solicitud de designación | A sindicato / B convocatoria con constancia de publicación | CSH_SOLICITUD | No | CONSERVACION_CSH, y mientras esté vigente el acta que originó |
| CSH-2 | Acta de designación obrera | A asamblea / B firmas | CSH_DESIGNACION | No | Igual |
| CSH-3 | Acta de constitución, actualización o renovación | Por CSH_TIPO_ACTA y TRAMO019 | CSH_ACTA | No | Mientras esté vigente y CONSERVACION_CSH después |
| CSH-4 | Programa anual de recorridos | Versiones por CSH_PROG_VERSION | Calendario | No | CONSERVACION_CSH |
| CSH-5 | Acta de recorrido | Ordinario / extraordinario | Recorrido guiado | No | CONSERVACION_CSH |
| CSH-6 | Investigación | Accidente / enfermedad / incidente | Investigación guiada | No | CONSERVACION_CSH |
| CSH-7 | Programa anual de capacitación | — | Capacitación | No | CONSERVACION_CSH |
| CSH-8 | Avisos de difusión | a / b / c | Difusión | No | CONSERVACION_CSH |
| CSH-9 | Respuesta a medidas | Por origen | Medidas | No | CONSERVACION_CSH |
| CSH-10 | Nombramiento / constancia de integración | A Empresa / B personas trabajadoras | CSH-3 firmada | **EMPRESA_MEMBRETE** | Mientras esté vigente y CONSERVACION_CSH después |
| CSH-11 (v1.2) | Acta de sesión de la comisión | — | CSH_SESION | No | CONSERVACION_CSH, y mientras esté vigente lo que adoptó (por ejemplo, la versión de la lista de teletrabajo) |
| CSH-12 (v1.2) | Acta de hechos sobre la representación de las personas trabajadoras | Por CSH_HECHOS_MOTIVO | CSH_HECHOS | No | CONSERVACION_CSH desde que se integra la comisión |
| EXP-019 | Índice del expediente | — | A petición | No | No se conserva; se genera cada vez |

La conservación es mínima. El sistema no borra automáticamente: marca como «Conservación cumplida» y deja la depuración a decisión de la Empresa.

### 13.2 Orden de EXP-019

1. Actas CSH-3.
2. CSH-1 y CSH-2 u oficio sindical.
3. CSH-4 vigente y su acuse.
4. Relación de recorridos y actas CSH-5.
5. Acuse del diagnóstico de la NOM-030.
6. CSH-6.
7. CSH-9 y su seguimiento.
8. CSH-8.
9. CSH-7 y constancias.
10. Facilidades (acuerdo SÉPTIMO de CSH-3).
11. Actas de sesión CSH-11 (v1.2).
12. Actas de hechos CSH-12, si las hay (v1.2).

Las validaciones de lugares de teletrabajo, sus fotografías y las opiniones sobre EPP no entran a EXP-019: viven en EXP-037 y EXP-017.

El periodo por omisión es el ejercicio en curso y el anterior (8.3 i), y se puede ampliar.

### 13.3 Firmas (encargo a Axia Plataforma, firma electrónica)

- **Personas integrantes y mesa:** FES.
- **Representante de la Empresa:** e.firma o FES institucional.
- **Papel como respaldo:** si CSH_MODO_CAPTURA = Papel, se imprime y se sube firmado.
- **Varios firmantes por documento,** en cualquier orden.
- **Si el representante también es integrante,** firma una sola vez.
- **CSH-2 nunca pide firma de la Empresa.**
- **CSH-11** (v1.2): las personas integrantes presentes, con FES; sin acuse de la Empresa.
- **CSH-12** (v1.2): el representante de la Empresa y dos testigos.

---

## 14. Privacidad y accesos

| Perfil | Ve | Hace |
|---|---|---|
| Administración AEXIS / Consultoría AEXIS | Todo el módulo de sus clientes | Configura, abre eventos, revisa, asesora |
| RH (Empresa) | Todo el módulo del centro, salvo el contenido de las canalizaciones | Abre solicitudes y actas, entrega información (5.9), publica avisos |
| Dirección (Empresa) | Tablero, documentos y medidas | Responde medidas (CSH-9), firma como representante si lo es |
| INTEGRANTE_CSH — coordinador | Expediente de su comisión; NOMs del centro; diagnóstico y programa de la NOM-030; medidas; investigaciones (versión completa) | Programa, abre recorridos e investigaciones, entrega actas, propone capacitación, canaliza |
| INTEGRANTE_CSH — secretario | Igual | Convoca, integra actas y capacitación, recaba firmas, custodia el expediente, canaliza |
| INTEGRANTE_CSH — vocal / integrante (<15) | Igual | Captura hallazgos, revisa actas, participa en investigaciones, canaliza |
| INTEGRANTE_CSH — cualquier cargo (v1.2) | Con NOM037_REQUIERE = Sí: listas, fotografías, validaciones y T1 de las personas en teletrabajo adscritas al centro (5.12 de la NOM-037), en pantalla y con bitácora; avisos AV-1 y AV-3 (el de hecho grave, sin tipo ni descripción). Con NOM017_REQUIERE = Sí: análisis de riesgos y propuesta de selección del EPP, solo consulta | Adopta la lista (en sesión), acusa NOM037-IR, valida lugares (nunca el propio), opina sobre el EPP |
| ASESOR_CSH | Todo el expediente de la comisión | Comenta; sin firma ni voto |
| Mesa de designación (temporal) | Solo el evento de designación y la relación de personas del centro | Captura asistencia, firmas, votos y resultado |
| Persona trabajadora (QR) | Solo el formulario | Envía reportes |

**Ningún perfil de la comisión ve:** salarios, expediente laboral, datos clínicos, resultados individuales de la NOM-035, contenido de las canalizaciones, descripción de los hechos graves de la NOM-037, domicilios de teletrabajo fuera de la pantalla de validación ni información de otros centros. T1 se ve solo en lo que toca al equipo de teletrabajo. Los accesos a investigaciones y a lo del 5.12 quedan en bitácora.

---

## 15. Matriz de obligaciones (carga inicial)

Las filas N019-01 a N019-27 son las de «NOM-019 - Diagnóstico y diseño», apartado 5, con estos cambios por C16:

| Fila | Cambio |
|---|---|
| N019-09 | Periodicidad: PERIODO_CSH_NOMBRAMIENTO por mes calendario; aviso el día exacto |
| N019-11 | Periodicidad: PERIODICIDAD_CSH_RECORRIDO por mes calendario desde el último recorrido; ya no «por trimestre calendario» |
| N019-15 | Seguimiento: PERIODICIDAD_CSH_SEGUIMIENTO por mes calendario |
| N019-17 | Capacitación: PERIODICIDAD_CSH_CAPACITACION por mes calendario por persona |
| N019-25 | Vigencia: VIGENCIA_CSH_DICTAMEN_UV por mes calendario |

Las filas N019-02, N019-10 y N019-12 conservan su cómputo en días naturales (6.1). Ver también la sección 7 para su entrada al plan anual.

Cambios de la v1.2:
- Las filas se instancian solo en lugares con LUGAR_TIPO = «Centro propio». En una instalación de cliente no hay filas N019 (3.18).
- N019-04 (solicitud): con la variante B, su evidencia es la constancia firmada por quien publicó y dos testigos; la fotografía es opcional.
- Las filas N019 no leen nada de las tareas de teletrabajo ni de EPP: esas evidencias alimentan filas de la NOM-037 (N037-04, N037-05, N037-16) y de la NOM-017 (N017-04).

---

## 16. Diccionario de variables

### 16.1 Reutilizadas (Axia RH y base común)

PATRON_RAZON_SOCIAL, PATRON_RFC, PATRON_ACTIVIDAD, REP_NOMBRE, HAY_BIPEDESTACION, PUESTO_BIPEDESTACION, PUESTO_ASIENTO_EN_PUESTO, CENTRO_DESCANSO_BIPEDESTACION, CENTRO_DESCANSO_UBICACION (Axia RH, 03/12/2026), CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_ESTADO, CENTRO_MUNICIPIO_ESTADO, CENTRO_REGISTRO_PATRONAL, CENTRO_PLANTILLA_NUM, PERSONA_CENTRO_HISTORIAL, LUGARES_PUBLICACION, SINDICATO, SINDICATO_NOMBRE, SINDICATO_REPRESENTANTE, DESIGNACION_OBRERA, CLASIFICACION, PUESTO, AREA, JORNADA_ID, TRAB_NOMBRE, TRAB_EMAIL, TRAB_TELEFONO, TELETRABAJO_ACTIVO y PORC_TIEMPO_DOMICILIO (sustituyen a TELETRABAJO, v1.2), CT_DOMICILIO, RT_LUGAR_TIPO, INC-1, LUGAR_FIRMA, FECHA_FIRMA. De Axia Plataforma: LUGAR_TIPO (v1.2).

Ninguna variable de este módulo usa AUTORIDAD_INSPECCION ni NUM_REPRESENTANTES_POR_PARTE ni REPRESENTANTES_SUPLENTES.

### 16.2 De otras líneas de Axia NOMs

NOM030_DIAG_FECHA, NOM030_RESPONSABLE, RESPONSABLES_NOMS, NOM030_RI_PUESTOS_AVISO, programa de la NOM-030 (filas ACC_*), CANAL_DENUNCIAS y CANAL_DENUNCIAS_PLATAFORMA (antes COMPLIANCE_MEDIO_QUEJAS), COMPLIANCE_QUEJA_REGISTRA_SENALADO (Axia Compliance; se captura en «Canalizar» y no se lee aquí; 27/12/2026), responsable de la NOM-035, UMBRALES_NOM, MATRIZ_OBLIGACIONES, MATRIZ_CAPACITACION_NOM, motor de aplicabilidad (NOMs activas del centro).

De la NOM-037 (v1.2): NOM037_REQUIERE, NOM037_LV_ADOPCION, NOM037_LV_VERSION, NOM037_IR_ACUSE_CSH_FECHA, NOM037_VL (y sus campos), NOM037_AVISO, fila N037-16. De la NOM-017 (v1.2): NOM017_REQUIERE, NOM017_AREA_USO_OBLIGATORIO, NOM017_SE_RECOMENDACION, NOM017_DIAS_RECOMENDACION, fila N017-04.

### 16.3 Del módulo

Definición completa (nivel, tipo y validación) en el apartado «Impacto en el sistema» de cada documento de diseño:

| Grupo | Variables | Documento |
|---|---|---|
| Sistema y configuración | TRAMO019, CSH_REPRESENTANTES_POR_PARTE, CSH_COMISIONES, CSH_INTEGRANTES, CSH_ASESOR_EXTERNO, CSH_CAP_RESPONSABLE, CSH_PLATAFORMA, CSH_ALERTA_DIAS, CSH_DIAS_AJUSTE_TRAMO, CSH_DIAS_SUSTITUCION, CSH_DIAS_RESPUESTA_MEDIDAS, CSH_HORAS_CANALIZACION, CSH_DIAS_PUBLICACION_CONVOCATORIA, CSH_DIAS_INVESTIGACION, CSH_CAP_DURACION, CSH_INTEGRANTE_CONTACTO, CSH_MODO_CAPTURA, CSH_CAL_MODO, CSH_CARGO_OBRERO, CSH_PERIODO_NUM, CSH_PERIODO_INICIO, CSH_PERIODO_FIN | Diagnóstico y diseño (10); Comisión en la plataforma (9); Modelos de integración |
| Eventos | CSH_SOLICITUD, CSH_DESIGNACION, CSH_ACTA, CSH_CONSTANCIA, CSH_PROGRAMA, CSH_RECORRIDO, CSH_MEDIDA, CSH_INVESTIGACION, CSH_CAPACITACION, CSH_DIFUSION, CSH_REPORTE, CSH_CANALIZACION, CSH_SUSTITUCION | Diagnóstico y diseño (10) |
| CSH-1 a CSH-3 | CSH_MOTIVO_SOLICITUD … CSH_ASESOR_RAZON_SOCIAL | Modelos de integración, «Impacto en el sistema» |
| CSH-4 a CSH-9, EXP-019 | CSH_PROG_* … EXP_* | Modelos de operación, «Impacto en el sistema» |
| CSH-10 | EMPRESA_MEMBRETE (provisional), CSH_CONSTANCIA_FOLIO, CSH_CONSTANCIA_ACUSE_FECHA, CSH_CONSTANCIA_ESTADO, CSH_INT_*, CSH_INT_SUPLE_CARGO | Modelo de nombramiento y constancia |
| Calendario | CSH_REC_HORA_PROG, CSH_REC_DURACION_EST, CSH_REC_CONVOCADOS, CSH_PROG_BITACORA, CSH_PROG_VERSION, CSH_CAL_RESPUESTA | Comisión en la plataforma (9) |
| Catálogos de plataforma | CSH_PUNTOS_VERIFICACION, CSH_INV_CLASIF_CATEGORIA (categorías de la Guía de referencia I), CSH_CAUSAS_NO_ADMITIDAS (nuevo; textos de culpa individual), catálogo de fundamentos obligatorios para P6 (marca en MATRIZ_OBLIGACIONES) | Modelos de operación; esta especificación |
| Tabla de plazos | Claves de la sección 6.1 | Esta especificación |
| Convocatoria (v1.2) | CSH_FOTO_PUBLICACION (evento; archivo opcional), CSH_PUB_DISTANCIA_MEDIO (evento; Portal / Correo / Portal y correo; obligatoria si hay personal a distancia), CSH_PUB_DISTANCIA_FECHA (evento; fecha), CSH_ASAMBLEA_ENLACE (evento; texto o enlace; opcional) | Modelos de integración, «Impacto en el sistema» |
| Conteo (v1.2) | CSH_PLANTILLA_CENTRO (sistema, por centro; sección 1). CSH_PLANTILLA_FECHA y CSH_REC_PLANTILLA pasan a leerla | Esta especificación |
| Sesiones y hechos (v1.2) | CSH_SESION y CSH_HECHOS (eventos); CSH_ACUERDOS_PENDIENTES (por comisión); CSH_SES_* y CSH_ACU_* (acta de sesión); CSH_HECHOS_* (acta de hechos) | Modelos de operación (CSH-11); Modelos de integración (CSH-12) |
| Otras NOMs (v1.2) | CSH_OPINION_EPP (evento; lo crea la NOM-017); CSH_MED_EPP (Sí/No) y CSH_MED_LUGAR (centro o instalación) en CSH_MEDIDA; filas PV-017-01 a PV-017-10 del catálogo | Esta especificación (3.17 y 3.18) |
| Trabajo de pie (v1.1) | CSH_REP_TIPO (tipos de 3.11; incluye «Falla de asiento o de área de descanso»), CSH_REP_FALLA (tipo de falla, catálogo de 3.13.1), CSH_REP_DESCARTE_MOTIVO, CSH_MED_ORIGEN (Recorrido / Investigación / Reporte), CSH_RESP_ORIGEN (valor nuevo «Reporte»); derivadas CSH_BIP_FALLAS_ABIERTAS, CSH_BIP_ULTIMA_VERIFICACION y CSH_BIP_HALLAZGOS; filas BIP-1 a BIP-4 del catálogo | Esta especificación (3.13); Modelos de operación (CSH-9) |

### 16.4 Eliminadas (no programar)

- CSH_DISPOSITIVO: sustituida por CSH_MODO_CAPTURA.
- NOMS_DIAS_AJUSTE_TRAMO: descartada por C18.
- Captura provisional de CSH_* en la configuración NOMs del centro: sustituida por CSH_INTEGRANTES.
- CSH_EMP_FUNCIONES y su validación (v1.2): la Empresa no justifica a sus representantes (corrida 2, sección 5).
- TELETRABAJO como condición de la validación 5.1.4 (v1.2): sustituida por PORC_TIEMPO_DOMICILIO (C27).

---

## 17. Dependencias

| Destino | Encargo | Bloquea |
|---|---|---|
| Axia RH | CENTRO_FECHA_INICIO_OPERACIONES; CENTRO_NUM_TURNOS; evento de cambio de CLASIFICACION; evento de resultado del riesgo de trabajo ligado a INC-1; SINDICATO por centro (si aplica); RIT, art. 11 (el 54.2 quedó resuelto en el RIT v1.9); nota del criterio de comisiones (C3); EMPRESA_MEMBRETE | No. Mientras tanto, captura provisional en la configuración NOMs y apertura manual del extraordinario |
| Axia Plataforma | Firma de CSH-1 a CSH-12 con varios firmantes y acuse (CSH-11 y CSH-12 son nuevos en la v1.2); calendario común; perfiles INTEGRANTE_CSH y ASESOR_CSH; notificaciones dentro del turno; captura móvil sin conexión; QR; asistente con IA; hoja membretada; plan anual de cumplimiento. Si crea un conteo común por centro de adscripción para la NOM-019, la NOM-030 y la NOM-035, sustituye a CSH_PLANTILLA_CENTRO | Firma y perfiles: sí, para operar en la plataforma (sin ellos, solo papel). Los demás no |
| NOM-030 | Origen «Comisión» en ACC_*; derivación de CSH_*. Sin acción en su programa para medidas de instalaciones de clientes (3.18) | No |
| NOM-037 | Pantallas de 3.6 y 3.7; deposita el acuerdo de adopción en CSH_ACUERDOS_PENDIENTES y recibe NOM037_LV_ADOPCION al firmarse CSH-11; lee CSH_PUB_DISTANCIA_* para N037-16; adopta en su siguiente versión el nombre «acta de sesión (CSH-11)» y «acta de hechos (CSH-12)» donde hoy cita «acta de sesión» y «acta de hechos de la NOM-019» | No (hasta que exista CSH-11, la adopción se programa como en la NOM-037 v1.0) |
| NOM-017 | Pantalla de 3.6 (opinión); lee CSH_INTEGRANTES y el estado de la comisión; recibe el evento de revalidación de las medidas con CSH_MED_EPP = Sí | No |
| NOM-035 | Recepción de canalizaciones del 6.5; redacción de D02 | No |
| Axia Compliance | Recepción de canalizaciones del 6.4 en CANAL_DENUNCIAS, con la pregunta previa y el texto TXT-PA-SENALADO (ya en su especificación del canal, 2.2) | No (sin él, la canalización va a RH con aviso) |
| Axia CYA | Cursos de inducción y anual; cápsulas | No (sin ellos, CSH-7 se imparte presencial y se cargan constancias) |
| Ficha de trabajo de pie (Axia NOMs) | Lee CSH_BIP_FALLAS_ABIERTAS, CSH_BIP_ULTIMA_VERIFICACION y CSH_BIP_HALLAZGOS para su punto 5 | No |
| Catálogo CSH_PUNTOS_VERIFICACION | Carga inicial con las NOMs del grupo A del mapa; crece con cada NOM | No (sin él, la lista solo trae pendientes, diagnóstico y puntos libres) |

---

## 18. Pendientes que no bloquean

1. No verificado: vigencia y dirección de las herramientas informáticas de la STPS del 9.7 y 9.8. Ningún texto las cita.
2. Fase 3 del calendario (conexión de cuenta) y asistente con IA: se programan después.
3. CSH-11 (3.16), CSH-12 (5.9) y la regla de candidatura del personal de instalaciones de clientes (3.18) quedaron aprobadas el 18/12/2026, con aprobación final el 21/12/2026: ya no están pendientes y se programan como están escritas.
4. Instalaciones de clientes: la entrega de información del 5.9 y el acceso para investigar dependen del contrato de la Empresa con su cliente (Axia REPSE). Sin él, la entrega se registra como «No proporcionada por el cliente» (3.7).

---

## 19. Textos de los documentos

Se programan **literalmente** desde los modelos aprobados, sin corregir la redacción:

| Documentos | Fuente |
|---|---|
| CSH-1, CSH-2, CSH-3, CSH-12 | «NOM-019 - Modelos de integración de la comisión» (ajustado el 18/12/2026: CSH-1 B con fotografía opcional y envío a distancia; CSH-3 sin justificación de la representación de la Empresa y con la facilidad del 5.14; CSH-12 nuevo) |
| CSH-4 a CSH-9, CSH-11, EXP-019 | «NOM-019 - Modelos de operación de la comisión» (ajustado el 18/12/2026: CSH-11 nuevo; CSH-5 y CSH-6 con el conteo y el lugar del evento; EXP-019 con los puntos 11 y 12) |
| CSH-10 | «NOM-019 - Modelo de nombramiento y constancia de integrante» |

Para el repositorio: el Cerebro copia esos tres documentos junto con esta especificación, como anexos de textos. **Aviso:** las copias del repositorio de «Modelos de integración» (CSH-3, acuerdo SÉPTIMO d) y de «Modelo de nombramiento y constancia» (CSH-10 A y B, punto 3) conservan frases sobre el «dispositivo propio» que el usuario mandó quitar el 02/12/2026. Rigen las del proyecto: la de integración, en su versión del 18/12/2026; la de CSH-10, sin cambios en la v1.2.

---

## 20. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Centro nuevo de 8 personas, sin sindicato, alta el 10/03 | TRAMO019 = <15; N019-02 vence a los 90 días naturales; avisos a la mitad, CSH_ALERTA_DIAS antes y al vencer; CSH-1 B ofrece las dos vías |
| 2 | Convocatoria por asamblea con 5 asistentes de 12 | CSH-2 A se emite con los números; CSH_MAYORIA = No; alerta a RH y AEXIS; el acta no imprime ninguna marca |
| 3 | Designación por firmas: candidata A con 7 de 12, candidata B con 5 de 12 | Solo A queda designada; B no |
| 4 | Candidatura de una persona de confianza o en teletrabajo total | No aparece como candidata elegible; sí puede votar o firmar |
| 5 | Intento de emitir CSH-3 sin acuse de CSH-1 | Bloqueado (N019-04) |
| 6 | Acta con 2 representantes de la Empresa y 1 obrero | Bloqueada por paridad |
| 7 | Constitución el 15/05/2026 | CSH_PERIODO_FIN = 31/05/2028; aviso «vence hoy contado por días» el 15/05/2028; primer recorrido ordinario vence el 31/08/2026, con aviso del día exacto el 15/08/2026 |
| 8 | Último recorrido el 31/01; se programa el siguiente el 30/05 | El programa no se presenta: vence el 30/04 |
| 9 | Centro que pasa de 14 a 16 | Estado «Integración por ajustar»; alerta; plazo interno CSH_DIAS_AJUSTE_TRAMO; entra al plan anual con advertencia contra el plazo interno |
| 10 | El cliente pone en el plan anual la constitución de un centro nuevo en un mes posterior a los 90 días | Advertencia sin bloqueo; la fila sigue «Pendiente» y los avisos continúan |
| 11 | INC-1 con incapacidad permanente | Investigación abierta y recorrido extraordinario con vencimiento a los 30 días naturales |
| 12 | Investigación con única causa de fondo «negligencia» | No se cierra; el sistema pide la condición organizacional |
| 13 | Medida con fundamento en una NOM | La Empresa no ve «No procedente»; «Alternativa» exige motivo |
| 14 | Medida aceptada | Aparece en el programa de la NOM-030 con origen «Comisión»; el siguiente CSH-5 la muestra en el inciso k) |
| 15 | Integrante que pasa a confianza | Estado «Integración incompleta»; CSH-10 de esa persona pasa a «No vigente»; se abre CSH_SOLICITUD por vacante |
| 16 | Reporte por QR de violencia laboral | Va a CANAL_DENUNCIAS; la comisión solo ve folio y fecha |
| 17 | Recorrido programado fuera del turno de un convocado | Aviso y confirmación; la invitación llega dentro del turno de la persona |
| 18 | Empresa sin EMPRESA_MEMBRETE cargado | CSH-10 sale en hoja blanca y RH recibe aviso |
| 19 | Centro de 9 personas: aviso CSH-8 b | Aviso de redactar en términos generales; el PDF no lleva nombre, puesto ni turno, y la fecha sale solo por mes |
| 20 | Generar EXP-019 | PDF en el orden de 13.2, con la relación de recorridos y sus acuses |
| 21 | Centro sin puestos de pie (HAY_BIPEDESTACION = No) | El formulario QR no ofrece «Falla de asiento o de área de descanso» y la lista del recorrido no trae BIP-1 a BIP-4 |
| 22 | Persona trabajadora reporta por QR una silla con el respaldo roto | Llega a la bandeja; un integrante lo confirma; se crea CSH_MEDIDA con origen «Reporte», prioridad Alta y fundamento obligatorio; la Empresa no ve «No procedente» en CSH-9 |
| 23 | Reporte de falla sin confirmar después de CSH_ALERTA_DIAS | Aviso al coordinador y al secretario |
| 24 | Recorrido el 15/02/2027 en un centro con puestos de pie sin asiento en el puesto | La lista trae BIP-2 y BIP-3, pero no BIP-4 (vigente desde el 03/03/2027); si el puesto tiene asiento, trae BIP-1 |
| 25 | Constituir la comisión con la Empresa representada por una persona (v1.2) | No se piden funciones ni justificación; el acuerdo PRIMERO imprime «Cargo en la comisión» (o «Integrante» con <15) |
| 26 | Registrar la publicación de la convocatoria sin fotografía | Se registra; aviso en ámbar; la constancia no dice «Se adjunta fotografía»; CSH-3 se puede emitir |
| 27 | Subir la fotografía después | La constancia se regenera con «Se adjunta fotografía de su colocación» |
| 28 | Firmar una solicitud con el cierre de candidaturas en el pasado | Bloqueado: «El cierre de candidaturas ya pasó. Cambia la fecha.» |
| 29 | Registrar una publicación posterior al cierre de candidaturas | Aviso y botón «Cambiar fechas»; nueva versión de la solicitud para firma |
| 30 | Firmas del 10/12 al 09/12 | No deja continuar |
| 31 | Candidatura de una persona con PORC_TIEMPO_DOMICILIO = 60 | Elegible; si queda designada, puede sesionar por videollamada |
| 32 | Candidatura de una persona con PORC_TIEMPO_DOMICILIO = 100 | No aparece como candidata; sí puede votar o firmar |
| 33 | Centro con personas en teletrabajo: registrar la publicación sin el medio a distancia | No deja registrar; con «Portal», la fecha se llena sola y N037-16 pasa a «Cumple» |
| 34 | La NOM-037 deposita la adopción de la lista versión 1 | Pendiente «Celebra una sesión para: adoptar la lista de verificación de teletrabajo, versión 1» al secretario y al coordinador, sin fecha límite ni recordatorio |
| 35 | Sesión con dos acuerdos: la adopción y uno propio | CSH-11 imprime PRIMERO (adopción, con la lista anexa) y SEGUNDO (propio); al firmarse, NOM037_LV_ADOPCION queda con versión y fecha y N037-05 pasa a «Cumple» |
| 36 | La comisión pospone la adopción | CSH-11 la registra como pospuesta; el acuerdo sigue pendiente; N037-05 sigue «Pendiente» |
| 37 | Llega la lista de una persona en teletrabajo | Un solo recordatorio a los integrantes del centro, salvo la persona evaluada; sin vencimiento; la validación se cierra con la firma de un integrante de cada representación |
| 38 | AV-1 de hecho grave | Los integrantes reciben «Se recibió un aviso que atiende otra área», sin tipo ni descripción |
| 39 | AV-3 de accidente en el lugar de teletrabajo | INC-1 con «Lugar de teletrabajo»; investigación abierta en la comisión del centro de adscripción; CSH-6 imprime «Lugar de teletrabajo» sin domicilio; la visita solo con autorización escrita |
| 40 | La NOM-017 envía una selección de EPP; la comisión está «Vigente» con cuatro integrantes | Cuatro pendientes «Da tu opinión…»; cada uno se cierra con la respuesta de su titular; al vencer NOM017_DIAS_RECOMENDACION se cierran los que falten |
| 41 | Recorrido en un centro con NOM017_REQUIERE = Sí; un área sin uso obligatorio | La lista trae PV-017-01 a 03 y 06 a 10, sin PV-017-04 y 05; un «No cumple» crea una medida con CSH_MED_EPP = Sí y la Empresa no ve «No procedente» |
| 42 | La Empresa acepta una medida con CSH_MED_EPP = Sí | Acción en el programa de la NOM-030 y evento de revalidación en la NOM-017 |
| 43 | Centro con 10 personas propias y 8 adscritas que trabajan en instalaciones de clientes | CSH_PLANTILLA_CENTRO = 18; TRAMO019 = ≥15; las 8 votan o firman y no pueden ser candidatas; la instalación no tiene tarjeta, filas N019 ni recorridos |
| 44 | Centro cuyo personal está todo en teletrabajo total | Solo se ofrece CSH-12 con el motivo «Nadie trabaja en el centro»; estado «Sin representación posible»; N019-01 no pasa a «Cumple»; cuando entra una persona elegible, aviso «Ya hay personas que pueden representar» |
| 45 | (27/12/2026) Una persona cuenta a un integrante de la comisión que él mismo la hostiga; el integrante contesta «Sí» a la pregunta previa y la persona acepta escribirlo en el canal | TXT-PA-SENALADO; la persona escribe su queja; en la comisión no queda CSH_CANALIZACION ni la respuesta |
| 46 | (27/12/2026) En el mismo caso, la persona no quiere escribir ni acudir con nadie más | El integrante lo registra; ve el folio y no la clave; CSH_CANALIZACION no dice que lo señalan; la Unidad de Atención sí lo sabe |
