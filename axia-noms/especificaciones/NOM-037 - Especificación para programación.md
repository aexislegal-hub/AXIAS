# AXIA NOMs — MÓDULO NOM-037: TELETRABAJO

**Especificación para programación v1.2** · 21/12/2026 · Cerebro de Axia NOMs · Sustituye a la v1.1 (aprobada por el usuario el 18/12/2026, provisional) y a la nota de Cerebro del 19/12/2026. Conecta el módulo con fuentes que ya existen en otras líneas; no cambia obligaciones, modelos ni decisiones del usuario. **Aprobada por el usuario el 21/12/2026; aprobación final el mismo día** (las marcas «provisional» junto a una aprobación o decisión son históricas, salvo las tablas de sugerencias de 6.4, que siguen en borrador hasta que AEXIS las apruebe en la plataforma).

### Cambios de la v1.2

| # | Origen | Qué cambia | Dónde |
|---|---|---|---|
| 1 | Axia RH, 21/12/2026 | N037-19 se lee de RIT_TELETRABAJO_DEPOSITADO si el cliente tiene el RIT en Axia RH; sin él, sigue la captura manual | 8; 11 y 11.1; 14.1; 15; 16; casos 44 y 50 |
| 2 | Axia RH, 21/12/2026 (RH-16) | NOM037_TELETRABAJO_DE_HECHO lee el tipo de día de la consulta mensual del módulo 9. Se retira el cálculo provisional sin tipo de día | 1; 8; 15; 16; caso 51 |
| 3 | NOM-019 v1.2 | N037-16 se lee de CSH_PUB_DISTANCIA_MEDIO y CSH_PUB_DISTANCIA_FECHA. Con sindicato y en la parte de la comisión mixta de capacitación, sigue manual | 8; 11 y 11.1; 14.1; 15; 16; casos 43 y 52 |
| 4 | NOM-019 v1.2 | La adopción de la lista va en el acta de sesión (CSH-11) por medio de CSH_ACUERDOS_PENDIENTES. En el centro sin representación se cita el acta de hechos (CSH-12). Se retira el transitorio «Cargar acta firmada» | 2; 3.6; 8; 11; 14.1; 15; casos 41 y 42 |
| 5 | Axia Plataforma, 19/12/2026 | NOM037_DIAS_RESPUESTA_FLEX y NOM037_TELETRABAJO_DE_HECHO ya están en el diccionario único (v1.27) | Sin cambio en el módulo |

### Cambios de la v1.1 (historial)

| # | Encargo que atiende | Qué cambia | Dónde |
|---|---|---|---|
| 1 | Corrida 5, nota de Cerebro del 13/12/2026, (1) | La fecha de ocurrencia no posterior a la de elaboración rige solo AV-1 y AV-3. El AV-2 acepta la fecha del cambio, futura o pasada; con fecha pasada no se rechaza y la comisión valida el lugar nuevo igual | 5.3; caso 37 |
| 2 | Corrida 5, (2) | Catálogos fijos (valores de los modelos) frente a tablas de sugerencias (globales, en borrador hasta que AEXIS las aprueba, sin detener la publicación) y conducta de las pantallas mientras no estén aprobadas | 6.4 (nuevo); 3.7; casos 38 y 39 |
| 3 | Corrida 5, (3) | EXP-037 en ZIP: junta los PDF ya guardados, en el orden del índice (modelo, 4.1), igual que el EXP-017 | 3.10; caso 40 |
| 4 | Corrida 5, (4) | El acuerdo de adopción se inserta como punto de la siguiente sesión de la comisión del centro; el acta lo imprime con su ordinal; al firmarse el acta se registra NOM037_LV_ADOPCION y se cumple N037-05 | 2; 3.6; 4.2; 11; casos 41 y 42 |
| 5 | Corrida 5, (5) | N037-16 y N037-19: captura manual con evidencia hasta que existan el dato de la convocatoria de la NOM-019 y RIT_TELETRABAJO_DEPOSITADO de Axia RH; después se leen solas. N037-20 se confirma | 11 y 11.1 (nuevo); 15; casos 43 y 44 |
| 6 | Axia NOMs, 09/12/2026 (N3.1, instalaciones de clientes REPSE) | La NOM-037 no aplica en una instalación de cliente: no activa NOM037_REQUIERE, no puede ser lugar de teletrabajo y sus días no cuentan como días en casa | 0; 1; 3.4; 15 (Axia RH, 14); caso 45 |
| 7 | Axia Compliance, 15/12/2026 | Fila nueva **N037-21** (6.6; LFT 330-E, fr. V): con Axia Compliance toma su evidencia de CMP-TI-01 y de los acuses de COMP-TI de las personas en teletrabajo; sin Axia Compliance, del capítulo 14 de NOM037-PT con sus acuses | 7; 8; 11 y 11.1; 14.1; 15; casos 46 y 47 |
| 8 | Axia Compliance, 16/12 y 17/12/2026 (avisos de COMP-HJ) | Acuse. NOM037_TELETRABAJO_DE_HECHO lee los días del módulo 9 por su tipo y excluye las medidas de la Empresa por causa ajena (**decisión del usuario del 18/12/2026**). Se registra que COMP-HJ lee NOM037_DIAS_RESPUESTA_FLEX y NOM037_CANALIZACION_BASE y dirige al 6.4 de NOM037-PT a quien teletrabaja | 1; 3.4; 8; 15; 16; casos 48 y 49 |
| 9 | — (coherencia) | Integración con Axia Compliance actualizada: ya tiene registro; la política NOM037-PT queda adoptada (07/12/2026) y falta que exponga versión, vigencia y acuses | 8; 15; 16 |

Sin cambios de fondo en los modelos aprobados: los textos de la sección 17 siguen iguales.

**Estado del modelo** (aprobado por el usuario; aprobación final el 21/12/2026):
- diseño, P1 a P14, C-037-1 (C27 del mapa) y D1 a D5, el 07/12/2026;
- NOM037-LV, NOM037-VL y la política NOM037-PT, el 07/12/2026;
- NOM037-IR, NOM037-AV, NOM037-PM y EXP-037, el 08/12/2026;
- revisión de sencillez y flujo, el 08/12/2026, con el ajuste de que la validación tiene solo un recordatorio;
- respuestas de Cerebro a la corrida 5, el 13/12/2026 (de Cerebro), incorporadas en la v1.1 y comprendidas en la aprobación final.

**Incluye:**
- el encargo del mapa para la NOM-037: ruta y pendientes con la forma de la corrida 1 y las reglas de la corrida 2;
- las filas CAP-037-01 y CAP-037-02 con los campos de `interfaz-con-axia-cya.md`, 1.1;
- la sección «Impacto en el sistema».

**Criterio del usuario que rige todo el módulo (07 y 08/12/2026): lo operativo no se programa.** Las reuniones, los plazos internos de atención y los plazos de revisión de la comisión no tienen variables, fechas límite ni alertas de vencimiento. Solo se alerta lo que la norma exige como evidencia y las periodicidades decididas.

**Fuente normativa** (cotejada literalmente sobre los PDF del usuario el 07/12/2026):
- NOM-037-STPS-2023 (DOF 08/06/2023; vigor 05/12/2023), completa, con la tabla del 10.3 y los Apéndices 1 a 3. Vigente según PLATIICA; el PNIC 2026 y su Suplemento no la modifican;
- LFT (última reforma DOF 14/05/2026): arts. 132, fr. XXXI a XXXIII; 170, fr. IV; 330-A a 330-K;
- NOM-019-STPS-2011, 7.2.

**Documentos de diseño** (en caso de duda sobre el porqué; **la especificación manda** en el detalle):
- «NOM-037 - Diagnóstico y diseño»;
- «NOM-037 - Revisión de sencillez y flujo» (manda en la forma de las pantallas, junto con las corridas 1 y 2);
- los modelos de la sección 17;
- «Corte - Módulo NOM-037».

En el repositorio, los modelos y los dos documentos de diseño están en `anexos/nom-037/` (nota de Cerebro del 08/12/2026).

---

> **Nota de Cerebro (23/12/2026; avisos de Axia Compliance del 22 y 23/12/2026).** (1) El horario flexible salió de COMP-HJ y ahora está en la política de trabajo flexible (COMP-TF), con su solicitud COMP-TS. COMP-HJ queda solo para los días en casa y se llama «política de trabajo híbrido». Donde esta especificación diga que se pide horario flexible desde COMP-HJ, se lee COMP-TF, y no se crea COMP-TS. (2) Quien teletrabaja sigue pidiendo su horario flexible en el 6.4 de NOM037-PT; nada cambia. (3) COMP-TI v1.1, que da la evidencia de N037-21, pide firma nueva: la fila lee COMPLIANCE_TIC_ACUSE_VIGENTE, así que se pone al día sola cuando cada persona firma. (4) NOM037-PT se imprime con la carátula común de las políticas; reglas en la nota del apartado B del modelo. El texto no cambia y los acuses vigentes siguen valiendo. La especificación sigue en v1.2.

> **Nota de Cerebro (23/12/2026; diagrama y documentos de referencia; aprobado por el usuario ese día).** La política NOM037-PT lleva el Anexo 1 (diagrama del cambio de modalidad, `anexos/diagramas/NOM037-PT.html`) y el Anexo 2 (documentos de referencia). Axia Compliance la adopta tal cual, con sus anexos. La lista de verificación, la validación, la información de riesgos, los avisos y el programa de mantenimiento, que es un calendario con su registro, no los llevan. Textos: `anexos/nom-037/`, política (B). El diagrama es parte del documento: entra en su huella, lleva texto alternativo y sus marcas [SI …] se resuelven al generar. Un cambio solo en la lista de referencias genera versión nueva con apartados «Anexo de referencias», sin acuse nuevo. Si una marca del cliente cambia un numeral que el diagrama cita, se avisa a AEXIS antes de publicar. Un documento ya firmado no se vuelve a emitir por esto. Sin variables nuevas. Regla común: `axia-compliance/modelos/Carátula de las políticas.md`, sección 4 (decisión DR-1 del usuario, 23/12/2026).

> **Nota de Cerebro (25/12/2026; el 40 % se mide por horas).** El usuario decidió ese día que PORC_TIEMPO_DOMICILIO se calcule por horas, porque el art. 330-A de la LFT habla de más del 40 % del **tiempo**, no de los días (Axia RH, paquete de contratación, cambio 47). NOM037_TELETRABAJO_DE_HECHO mide lo mismo y sigue la misma regla: compara horas, no días (sección 1; 3.4; casos 48, 51, 53 y 54). Los días que cuentan y los que no cuentan son los mismos de antes. La consulta mensual del módulo 9 ya entrega las horas de cada día (Axia RH, v1.9, 25/12/2026), así que el cálculo por días deja de usarse (27/12/2026). Sin variables nuevas ni cambios en los modelos. La especificación sigue en v1.2.

> **Nota de Cerebro (27/12/2026; encargos de Axia Compliance del 25 y 27/12/2026; con aprobación final del usuario el 27/12/2026 (PR 221)).** (1) **La política funciona con Axia Compliance activa aunque Axia NOMs no lo esté** (decisión del usuario del 27/12/2026, CP2): solo la política, con sus acuses, y sin las demás filas de la matriz. Reglas en 3.5 bis; casos 55 a 59. El texto de NOM037-PT no cambia. (2) **N037-21:** COMPLIANCE_TIC_ACUSE_VIGENTE vale «Sí» también cuando la persona se negó a firmar COMP-TI y consta ante dos testigos, desde esa fecha. La fila se lee igual (11.1; caso 60). (3) COMP-TI 8.2 remite al 4.4 de NOM037-PT para los únicos casos en que se usan la cámara y el micrófono: un cambio en ese numeral se avisa a Axia Compliance. Sin variables nuevas. La especificación sigue en v1.2.

## 0. Convenciones

- **Variables:** nombres canónicos del diccionario único. Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`; las marcas nunca se imprimen.
- **Cifras:**
  - Ninguna periodicidad ni plazo va en el código. Viven en la tabla de plazos con vigencia (6.1).
  - Las cifras de ley de la lactancia van en la tabla de cifras de la base común (LFT_LACTANCIA_*).
- **PDF:** rige la regla general de Axia Plataforma. Arial 12, carta.
- **Texto justificado (23/12/2026, decisión del usuario).** El cuerpo de todos los documentos se imprime justificado: párrafos, numerales, incisos, viñetas y notas, con el último renglón de cada párrafo a la izquierda. Los títulos y subtítulos conservan su formato. Tampoco se justifican las celdas de las tablas, los datos de identificación, los bloques de firma ni los diagramas. La vista previa se ve igual.
- **Membrete:** DOC_MEMBRETE = Empresa; en NOM037-PT, Ninguno, porque lleva la carátula común (23/12/2026). Ningún documento lleva la marca AEXIS ni Axia (C15).
- **Unidad de cumplimiento:** el centro de adscripción de la persona (CT_DOMICILIO). Unidad de evidencia: la persona y cada lugar convenido.
- **Instalaciones de clientes REPSE** (decisión del usuario del 09/12/2026, N3.1): la NOM-037 **no aplica** en un lugar con LUGAR_TIPO = «Instalación de cliente». Una instalación de cliente no es domicilio de teletrabajo: no activa la NOM, no se pregunta en su cuestionario de aplicabilidad y no puede registrarse como NOM037_LUGAR. Los días que la persona presta servicio en una instalación de cliente son presenciales para el cálculo de NOM037_TELETRABAJO_DE_HECHO.
- **Experiencia:** rigen las corridas 1 y 2:
  - un paso por pantalla, con «Guardar y continuar»;
  - siempre un siguiente paso;
  - semáforo único;
  - títulos con verbo;
  - «¿Por qué?» en cada paso;
  - sin recaptura, con «Viene de Axia RH»;
  - celular;
  - ancho completo;
  - jerarquía de botones;
  - opciones avanzadas solo para AEXIS.
- **Clientes sin Axia RH (modalidad 2):** las personas, los datos del 5.1 y los lugares vienen de la carga de plantilla, en la capa de datos de Axia RH (C8), con las columnas del 5.1 (encargo).
- **Plazos:** las periodicidades se cuentan por mes calendario (C16). Los compromisos en días que quedan en la política se cuentan en días naturales (C23).
- **Lenguaje de pantalla:** palabras comunes en pantalla y las de la norma en los documentos. El portal habla de tú; los documentos impresos, de usted.

  | En el documento (norma) | En pantalla |
  |---|---|
  | Lista de verificación de las condiciones de seguridad y salud | Revisión de tu lugar de trabajo |
  | Validación de la comisión | Revisión de la comisión |
  | Apto / Apto con medidas / No apto | Listo para teletrabajar / Listo, con ajustes que hará la Empresa / No se puede teletrabajar ahí |
  | Información de riesgos del teletrabajo | Cuida tu salud en teletrabajo |
  | Factores de riesgo psicosocial / ergonómico | Estrés, aislamiento y carga de trabajo / Postura y movimientos |
  | Desconexión | Desconectarte al terminar tu jornada |
  | Reversibilidad | Regresar a trabajar en el centro |
  | Acontecimiento traumático severo | Un hecho grave que viviste o presenciaste por tu trabajo |
  | Mecanismo de atención a la violencia familiar | Apoyo confidencial |
  | Programa de mantenimiento seguro de los equipos TIC | Mantenimiento de tu equipo |
  | Negativa firmada con motivos | No quiero recibirlo (y por qué) |
  | Lugar de trabajo convenido | Tu lugar de teletrabajo |

---

## 1. Arquitectura

| Entidad | Nivel | Contenido |
|---|---|---|
| Configuración NOM-037 | Empresa | NOM037_RESPONSABLE, NOM037_RESPONSABLE_MANTENIMIENTO, NOM037_CONTACTO_VF, NOM037_CONTACTO_VF_SUPLENTE, NOM037_CANALIZACION_VF. En opciones avanzadas (AEXIS): NOM037_DIAS_REGRESO_URGENTE, NOM037_DIAS_RESPUESTA_FLEX y NOM037_POLITICA_REVISION_MESES |
| Política | Empresa | NOM037_POLITICA versionada, con acuses por persona de cada centro con NOM037_REQUIERE = Sí |
| Información de riesgos | Empresa | NOM037_IR versionada, con acuses por persona y por comisión de centro |
| Lista adoptada | Centro | NOM037_LV_ADOPCION por versión de NOM037_LV_CATALOGO |
| Lugar | Persona | NOM037_LUGAR (uno por omisión; segundo solo con MOD-1) |
| Lista llenada | Persona y lugar | NOM037_LV (sección I o II), con respuestas, confirmaciones y fotografías |
| Validación | Persona y lugar | NOM037_VL, con observaciones, medidas y su constancia (VL-C) |
| Avisos | Persona | NOM037_AVISO (AV-1 a AV-3), con su registro de atención |
| Regreso urgente | Persona, acceso restringido | NOM037_REGRESO_URGENTE |
| Mantenimiento | Persona y equipo | NOM037_PM (calendario) y NOM037_MANTENIMIENTO (registros) |
| Solicitudes | Persona | NOM037_FLEX_SOLICITUD; NOM037_LACTANCIA (acceso restringido) |

**Cálculos de sistema:**
- **NOM037_REQUIERE** (centro): Sí si hay al menos una persona con relación vigente, TELETRABAJO_ACTIVO = Sí y CT_DOMICILIO en el centro; si no, No. No existe «Por determinar». Con No, la NOM no aparece en el tablero del centro. Se calcula también con Axia Compliance activa y sin Axia NOMs, solo para la política (3.5 bis; 27/12/2026). En un lugar con LUGAR_TIPO = «Instalación de cliente» siempre es No (sección 0).
- **NOM037_ESTADO_LUGAR** (persona y lugar), con las reglas de 4.3: Sin validar · En revisión · Apto · Apto con medidas · Medidas vencidas · No apto · No procede por negativa de fotografías · Comprobación vencida.
- **NOM037_PUEDE_INICIAR** (persona): Sí si su lugar principal está en Apto o Apto con medidas. Es la única condición que bloquea TELE_FECHA_INICIO (P5).
- **NOM037_PREPARACION** (persona): cinco marcas de «Prepara a cada persona»: lugar, hoja de riesgos, política, silla y equipo, cursos. Ver 3.7.
- **NOM037_TELETRABAJO_DE_HECHO** (persona y mes calendario cerrado): Sí cuando la proporción de **horas** en casa del mes supera el umbral de UMBRALES_NOM y TELETRABAJO_ACTIVO = No. Se compara sin redondear (25/12/2026).
  - **Numerador:** horas de jornada de los días en casa que el módulo 9 de Axia RH entrega por su tipo (RH-16): días pactados (TELE_DIAS), días ocasionales autorizados, días que pasan a casa por intercambio y registros remotos sin autorización (V16 de COMP-HJ).
  - **No cuentan:** los días de una medida de la Empresa por causa ajena (COMP-HJ 2.7), igual que en el tope del 40 % de COMP-HJ (5.5) (**decisión del usuario del 18/12/2026**); los días presenciales por regreso urgente o suspensión; los días en una instalación de cliente.
  - **Denominador:** horas de jornada de los días laborables esperados del mes según el módulo 9 (sin descansos, días de descanso obligatorio, vacaciones, permisos ni incapacidades).
  - **Horas de cada día (25/12/2026):** las del horario pactado para ese día, con la misma regla de horas diarias de HORAS_SEMANA. Las entrega la consulta mensual del módulo 9 (v1.9, 3.1); el cálculo por días ya no se usa (27/12/2026). No las cambian el tiempo extra, los retardos, el horario flexible, la reducción por lactancia ni la entrada recorrida.
  - **Días sin horas (27/12/2026):** un registro remoto en descanso, vacaciones, permiso o incapacidad no lleva horas y no entra en el numerador ni en el denominador.
  - **Fuente (v1.2):** la consulta mensual del módulo 9 de Axia RH, que entrega cada día con su tipo (Axia RH, 21/12/2026). Un registro remoto que llegue sin tipo cuenta como día en casa, igual que hasta ahora, para no ocultar un teletrabajo de hecho; el desglose de la alerta lo muestra como «sin tipo».
  - Cliente sin el módulo 9 de Axia RH, o con ese módulo en modo Solo archivo: no hay consulta y no se calcula; no se genera la alerta.
- **NOM037_PROXIMA_COMPROBACION** (persona y lugar): mes calendario de la última validación más PERIODICIDAD_NOM037_COMPROBACION (C16).
- **NOM037_RUTA_PASO** (centro): estado de cada paso de la ruta (3.1).

---

## 2. Catálogo de eventos

| Evento | Lo abre | Disparador | Documento | Firma |
|---|---|---|---|---|
| Activación | Sistema | Primera persona del centro con TELETRABAJO_ACTIVO = Sí | — | — |
| NOM037_POLITICA | RH; AEXIS | Activación sin política vigente; revisión (NOM037_POLITICA_REVISION_MESES); reforma de la LFT, capítulo XII Bis, o de la NOM-037 | NOM037-PT | Representante; acuse de cada persona de los centros con NOM037_REQUIERE = Sí |
| NOM037_IR | RH; AEXIS | Activación sin versión vigente; cambio de texto | NOM037-IR | Acuse de la persona; acuse de la comisión del centro |
| NOM037_LV_ADOPCION | Sistema (deja el punto en la siguiente sesión de la comisión del centro); se registra al firmarse el acta | Activación en el centro; nueva versión del catálogo | Acuerdo con ordinal en el acta de sesión de la comisión (CSH-11 de la NOM-019); en centro solo con teletrabajo total, constancia del representante con remisión al acta de hechos (CSH-12) | Integrantes, en el acta; o el representante en la constancia |
| NOM037_LV sección I | Sistema | Alta con módulo T (como aspirante); MOD-1 a teletrabajo; cambio de domicilio (AV-2); lugar adicional | NOM037-LV | La persona |
| NOM037_LV sección II | Sistema | NOM037_PROXIMA_COMPROBACION; AV-1 de alteración que no impide trabajar | NOM037-LV | La persona |
| NOM037_VL | Comisión | Lista recibida | NOM037-VL y NOM037-NR | Al menos un integrante de cada representación |
| VL-C | Comisión | Medida cumplida | NOM037-VL-C | Un integrante |
| NOM037_AVISO | La persona; RH en nombre de la persona | Portal «Avisar algo»; llamada de un familiar | NOM037-AV | La persona; RH si lo capturó |
| NOM037_REGRESO_URGENTE | La persona; RH; contacto de apoyo | AV-1 con petición de regreso; apoyo confidencial | Sin documento; registro restringido | — |
| NOM037_PM | Sistema | Equipo TIC registrado en T1 para una persona con TELETRABAJO_ACTIVO = Sí | NOM037-PM | — |
| NOM037_MANTENIMIENTO | Responsable de mantenimiento | Preventivo programado; falla reportada (G2, portal o mesa de ayuda) | Registro en NOM037-PM | La persona, salvo el mantenimiento a distancia |
| NOM037_FLEX_SOLICITUD | La persona | Portal | Respuesta por escrito | RH |
| NOM037_LACTANCIA | La persona | Portal, «Más opciones» | Confirmación por escrito | RH |
| EXP-037 | RH; AEXIS; responsable | «Inspección hoy» | Carátula e índice | Sin firma |

---

## 3. Pantallas

### 3.1 Ruta de implementación (seis pasos)

| # | Paso | Qué hace la persona | Se completa con | Bloqueado por |
|---|---|---|---|---|
| 1 | Configura | Confirma lo precargado (3.3) | Configuración completa | — |
| 2 | Confirma quién teletrabaja | Revisa las excepciones del listado y atiende las alertas de teletrabajo de hecho (3.4) | Listado sin faltantes; sin alertas abiertas | — |
| 3 | Publica la política | Revisa, firma y publica; ve el avance de los acuses (3.5) | Política firmada; acuses (porcentaje visible) | Paso 1 (persona de apoyo confidencial) |
| 4 | La comisión revisa la lista y la hoja de riesgos | La comisión adopta la lista en su sesión y acusa la hoja de riesgos (3.6) | Acuerdo de adopción y acuse de la hoja | Comisión constituida (NOM-019, paso 4) |
| 5 | Prepara a cada persona | Una fila por persona con cinco marcas (3.7) | Todas las personas con lugar en Apto o Apto con medidas | Paso 4 |
| 6 | Opera | Revisiones anuales, avisos, mantenimiento, cursos anuales y revisión de la política (3.9) | Recurrente | Paso 5 |

- **Al completar los pasos 1 a 5,** la NOM pasa a «Operación».
- **Contador ámbar en la ruta:** «N personas todavía no pueden empezar a teletrabajar», con «Completar», que abre el paso 5 filtrado.
- **Tarjeta del tablero:** «Teletrabajo · NOM-037». Solo aparece con NOM037_REQUIERE = Sí.

### 3.2 Tipos de pendiente para la bandeja

| Pendiente | Para quién | Se cierra cuando | Fecha límite |
|---|---|---|---|
| Configura el teletrabajo | RH, AEXIS | Configuración completa | — |
| Completa en Axia RH los datos de [persona] | RH | Dato registrado | — |
| [Persona] registró más días en casa de lo pactado en [mes] | NOM037_RESPONSABLE | «Formalizar el teletrabajo» (abre MOD-1 en Axia RH) o «Ya regresó a lo pactado» | — |
| Firma y publica la política de teletrabajo; revísala | Representante; RH | Versión firmada | Revisión: aniversario (6.2) |
| Lee y confirma la política de teletrabajo | Toda persona de los centros con NOM037_REQUIERE = Sí | Acuse | — |
| Adopta la lista y acusa la hoja de riesgos | Integrantes de la comisión | Acuerdo y acuse registrados | — |
| Revisa tu lugar de teletrabajo | La persona | Lista enviada o negativa de fotografías firmada | Comprobación anual: NOM037_PROXIMA_COMPROBACION |
| Revisa el lugar de teletrabajo de [persona] | Integrantes de la comisión del centro (nunca la persona evaluada) | Validación firmada por ambas representaciones | **Sin fecha límite**; un recordatorio al recibir la lista |
| Confirma la revisión de [persona] | Segundo integrante | «Estoy de acuerdo» o «Tengo observaciones» | — |
| Haz el ajuste del lugar de [persona] | Responsable de la medida | Constancia VL-C | La fecha que fijó la comisión |
| Cuida tu salud en teletrabajo | La persona | Acuse de NOM037-IR | — |
| Entrega la silla y el equipo de [persona] o registra su negativa | RH (enlace a T1 en Axia RH) | Silla en T1 o negativa firmada | — |
| Toma tus cursos de teletrabajo | La persona (Axia CYA) | Constancias CAP-037-01 y CAP-037-02 | Anual: vencimiento de CAP-037-01 |
| Atiende el aviso de [persona] | NOM037_RESPONSABLE, o el responsable de la NOM-035 en un hecho grave | Cierre registrado | **Sin fecha límite** |
| [Persona] pidió regresar al centro | NOM037_RESPONSABLE | Regreso o cambio de lugar registrado | — (compromiso de la política, sin alerta) |
| Responde la solicitud de horario de [persona] | RH | Respuesta registrada | — (compromiso de la política, sin alerta) |
| Confirma el horario de lactancia de [persona] | RH | Confirmación registrada | — |
| Haz el mantenimiento del equipo de [persona] | NOM037_RESPONSABLE_MANTENIMIENTO | Registro | Preventivo: fecha programada. Correctivo: **sin fecha límite** |

**Privacidad de los pendientes:**
- El apoyo confidencial no genera ningún pendiente visible para nadie, salvo NOM037_CONTACTO_VF y su suplente. Su título es «Tienes un mensaje de apoyo confidencial», sin nombre en la notificación.
- El pendiente de un hecho grave dice «Atiende el aviso de [persona]», sin el tipo.
- La lactancia la ve solo RH.
- La jefatura no recibe pendientes del módulo.
- Nunca hay un pendiente sobre uno mismo (regla de la plataforma).

### 3.3 Configura (paso 1)

Asistente de preguntas, una por pantalla, con la respuesta precargada (corrida 2, 2.4):
1. **¿Quién es responsable del teletrabajo?** Se precarga la persona titular de NOM030_RESPONSABLE; se cambia por otra de RESPONSABLES_NOMS.
2. **¿Quién da mantenimiento a los equipos?** Se precarga la jefatura del área de sistemas si el organigrama la tiene; si no, el responsable del paso 1.
3. **¿Con quién puede hablar en confianza una persona que tenga un problema grave en casa?** Debajo: «Solo esta persona sabrá del caso. No debe ser jefa o jefe directo de nadie en teletrabajo». Luego: «¿Y si esa persona no está?» (suplente). El sistema avisa si alguno es jefatura inmediata de una persona con TELETRABAJO_ACTIVO = Sí.
4. **¿A qué instituciones podemos orientar a la persona?** Se muestran precargados los contactos nacionales de NOM037_CANALIZACION_BASE (911 y Línea de las Mujeres, 079 opción 1). La Empresa puede agregar instituciones locales con su contacto; no es obligatorio. Los contactos nacionales no se pueden borrar.

Al terminar: «Listo. Siguiente: confirma quién teletrabaja».

**Opciones avanzadas** (solo AEXIS, cerradas): NOM037_DIAS_REGRESO_URGENTE, NOM037_DIAS_RESPUESTA_FLEX y NOM037_POLITICA_REVISION_MESES. Solo cambian el texto de la política; no generan alertas.

### 3.4 Confirma quién teletrabaja (paso 2)

- **Muestra solo las excepciones:** personas con TELETRABAJO_ACTIVO = Sí con algún dato del 5.1 faltante en Axia RH, con «Completar en Axia RH».
- El listado completo (NOM037-LT) está en «Documentos», con sus versiones.
- **Alertas de teletrabajo de hecho** del mes cerrado (P13). No se avisa a la persona ni a su jefatura. La alerta muestra el porcentaje del mes, por horas y con un decimal (sin decimales si es entero), y el desglose por tipo de día (pactados, ocasionales, intercambios, remotos sin autorización), sin las causas. Los días en una instalación de cliente nunca cuentan como días en casa.
- **Datos del listado, todos de Axia RH:**
  - TRAB_NOMBRE;
  - TRAB_SEXO, con el rótulo «Género» (D3);
  - TRAB_ESTADO_CIVIL;
  - ACTIVIDADES_PRINCIPALES o perfil del puesto;
  - PUESTO;
  - PORC_TIEMPO_DOMICILIO;
  - TRAB_TELEFONO;
  - TRAB_DOMICILIO;
  - lugares de NOM037_LUGAR;
  - PATRON_RAZON_SOCIAL y domicilio del centro de adscripción;
  - EQUIPO_DESCRIPCION o «Negativa firmada: [motivo]».

### 3.5 Publica la política (paso 3)

- Vista previa de NOM037-PT con las variables resueltas; condiciones según SINDICATO.
- Firma del representante; con la firma se crea la versión.
- **Al publicar:** pendiente «Lee y confirma la política de teletrabajo» para cada persona de los centros con NOM037_REQUIERE = Sí, también el personal presencial. Las altas posteriores lo reciben con su alta.
- Avance: «N de M personas la confirmaron», con la lista de quienes faltan (solo RH).

### 3.5 bis La política sin Axia NOMs (27/12/2026)

Con LINEA_ESTADO de Axia Compliance = Activa y sin Axia NOMs, un centro con NOM037_REQUIERE = Sí genera, firma y difunde NOM037-PT desde el catálogo de políticas de Axia Compliance. Es la misma política, con el mismo texto y las mismas variables.

- **Qué funciona:** NOM037_REQUIERE, NOM037_POLITICA con su versión y fecha, y el acuse de cada persona del centro, también la presencial. Para generarla se piden solo los datos que su texto imprime: NOM037_CONTACTO_VF, NOM037_CONTACTO_VF_SUPLENTE y NOM037_CANALIZACION_VF (3.3, preguntas 3 y 4). Los plazos y las periodicidades llevan sus valores por omisión, que ajusta AEXIS.
- **Qué no funciona:** tarjeta y ruta de la NOM-037, listado, información de riesgos, lista de verificación, validación, avisos con sus formatos, mantenimiento, capacitación, filas N037, plan anual y EXP-037.
- **Aviso antes de firmar.** El representante legal lo acepta con una casilla sin marcar; queda en la bitácora con la versión de la política:

  > Esta política cumple solo una parte de la norma de teletrabajo. La lista de verificación de seguridad y salud, la capacitación y las demás obligaciones no están incluidas. La Empresa debe cumplirlas por su cuenta.

  Las dos primeras oraciones son las de Axia Compliance. La última la agrega este módulo: la política firmada compromete a la Empresa a validar el lugar, capacitar y dar mantenimiento, y sin esa oración podría entenderse que esas obligaciones no existen para ese cliente.
- **Lo que la política ofrece desde el portal sí debe servir.** El texto dice que la persona puede enviar avisos (9.2 y 10.1), pedir horario flexible (6.4), elegir la opción de lactancia (8.2) y mandar sugerencias (16.2). Sin Axia NOMs, esas cinco acciones se reciben como **un mensaje escrito a Recursos Humanos**, con asunto, fecha y constancia de envío para la persona, sin los formatos del módulo ni su flujo de atención. Lactancia y avisos de salud los ve solo RH, nunca la jefatura. La comunicación de violencia familiar (13) va solo a NOM037_CONTACTO_VF o a su suplente, igual que siempre. Sin esto, la Empresa firmaría un medio que no existe.
- **Al contratar Axia NOMs** se toman la versión firmada, su fecha, los acuses y los contactos, sin volver a pedirlos. N037-03 pasa a «Cumple» si los acuses están completos; las demás filas empiezan en su estado normal. Los mensajes ya recibidos se conservan y no se convierten en avisos AV-1 a AV-3.
- **Al terminar Axia NOMs** con Axia Compliance activa, la política sigue vigente y se muestra el aviso de arriba en la siguiente firma.

### 3.6 La comisión revisa la lista y la hoja de riesgos (paso 4)

- **Acuerdo de adopción dentro del acta** (corrida 5). No es un documento aparte. Flujo:
  1. Al activarse la NOM en el centro, o al publicarse una versión nueva de NOM037_LV_CATALOGO, la NOM-037 deposita en los acuerdos pendientes de la comisión del centro (CSH_ACUERDOS_PENDIENTES; NOM-019, 3.16) el punto «Adoptar la lista de verificación de teletrabajo, versión {{NOM037_LV_VERSION}}».
  2. El acta de sesión (CSH-11) imprime el acuerdo con su ordinal y el texto literal del modelo LV, apartado 2, entre los acuerdos que mandan otras NOMs.
  3. Al firmarse CSH-11, se registra NOM037_LV_ADOPCION con la versión y NOM037_LV_ADOPCION_FECHA = fecha de la firma del acta, y la fila N037-05 pasa a «Cumple».
  4. Si la comisión pospone el punto o el acta se firma sin tratarlo, sigue en los acuerdos pendientes para la siguiente sesión. Mientras no haya acta firmada con el acuerdo, el paso 4 sigue abierto y no se envían listas (5.1).
  5. CSH-11 se firma en papel con escaneo mientras la plataforma no tenga la firma con varios firmantes (NOM-019). La adopción se registra igual, con la fecha de la firma del acta.
- En la misma pantalla, el acuse de NOM037-IR, que firma un integrante de cualquier representación.
- **Centro sin representación de los trabajadores** (todo el personal en teletrabajo total, NOM-019 7.2): adopta la lista el representante de la Empresa con constancia firmada que remite al acta de hechos (CSH-12 de la NOM-019; modelo LV, apartado 2, regla 3) y registra NOM037_LV_ADOPCION con la fecha de la firma, y la validación la hace la Empresa. Es interpretación por analogía de las observaciones del 5.4 y del 5.5 (diagnóstico, apartado 6).

### 3.7 Prepara a cada persona (paso 5)

Tabla con una fila por persona con TELETRABAJO_ACTIVO = Sí, o con MOD-1 o módulo T en trámite:

| Persona | Lugar | Hoja de riesgos | Política | Silla y equipo | Cursos | Estado |
|---|---|---|---|---|---|---|
| Nombre | Revisado por la comisión / En revisión / Falta que la persona lo envíe / No se puede teletrabajar ahí | Leída / Pendiente | Leída / Pendiente | Entregados / Falta silla o negativa («Registrar en Axia RH») | Tomados / Pendientes | «Puede empezar el [TELE_FECHA_INICIO]» o «Todavía no puede empezar: falta revisar su lugar» |

**Regla:** solo «Lugar» bloquea el inicio (P5). Las demás marcas en ámbar advierten, no bloquean. En la ficha de la persona, cada marca abre su acción.

**Revisión de tu lugar (portal de la persona; sección I):**
1. **Encabezado** precargado; la persona confirma el domicilio del lugar.
2. **Seis pantallas por bloque** (A a F), con barra de avance.
   - Respuesta Sí / No.
   - Con «No», opciones rápidas de NOM037_LV_OPCIONES_RAPIDAS o «Otro». Mientras la tabla no esté aprobada por AEXIS (6.4), solo aparece «Otro».
   - Las fotografías se piden en su bloque: F-3 en B, F-2 en D y F-1 al final.
   - En A2, se ofrece adjuntar un recibo de internet (opcional).
3. **Tres tarjetas E1 a E3** con «Entendido».
4. **Instrucciones** del modelo (1.2) visibles en «¿Por qué te pedimos esto?».
5. **Envío:** bloqueado sin las tres fotografías y sin las confirmaciones. Botón terciario «No enviaré fotografías», que pide firma y advierte que sin ellas no procede la autorización (D2).
6. **Firma** de la persona según FIRMA_MODALIDAD.

**Revisión de la comisión:**
1. Una pantalla: fotografías a la izquierda y respuestas a la derecha, con los «No» arriba y los esenciales en rojo.
2. Botones: «Listo para teletrabajar», «Listo, con ajustes» y «No se puede teletrabajar ahí».
3. «Listo para teletrabajar» no está disponible con un esencial en «No».
4. Con «Listo, con ajustes»: una medida por cada esencial en «No», con la medida sugerida (NOM037_MEDIDAS_SUGERIDAS) editable, responsable y fecha elegida en calendario, sin valor por omisión. Mientras la tabla no esté aprobada por AEXIS (6.4), el campo de la medida aparece vacío y la comisión la escribe.
5. «Pedir otra fotografía» y «Pedir videollamada»: dejan la validación «En revisión».
6. **Visita:** solo después de la autorización escrita de la persona (formulario del portal).
7. **Firma:** al firmar el primer integrante, el segundo, de la otra representación, recibe «Confirma la revisión de [persona]» con la misma vista y «Estoy de acuerdo» o «Tengo observaciones». Con «Tengo observaciones», la validación regresa a «En revisión» con la nota.
8. **Al quedar firmada,** se genera NOM037-NR en el portal de la persona y se recalcula NOM037_PUEDE_INICIAR.

**Silla y equipo:** el registro vive en T1 de Axia RH; aquí solo se muestra el estado. Regla de Axia RH (encargo): con TELETRABAJO_ACTIVO = Sí, T1 debe tener una silla o la negativa firmada con motivos.

**Inicio de la modalidad:** TELE_FECHA_INICIO (Axia RH) no puede ser anterior a la fecha en que NOM037_PUEDE_INICIAR = Sí. El alta y la firma del contrato o de MOD-1 no se bloquean.

### 3.8 «Mi teletrabajo» (portal de la Persona Trabajadora)

Tarjeta única con:
- **arriba,** lo que le falta, con su botón: revisa tu lugar, cuida tu salud en teletrabajo, lee la política, toma tus cursos;
- **estado:** «Puedes empezar el [fecha]» / «Todavía no puedes empezar: falta que la comisión revise tu lugar»;
- **«Avisar algo»:** pregunta «¿Qué pasó?» con tres opciones:
  - cambió algo en mi lugar o no puedo trabajar (AV-1, con «un hecho grave que viví o presencié por mi trabajo» dentro);
  - me cambio de domicilio (AV-2);
  - tuve un accidente o me enfermé por el trabajo (AV-3);
- **«Pedir un cambio de horario»** (NOM037_FLEX_SOLICITUD);
- **«Más opciones»:** horario de lactancia, sugerencias sobre la política, mis documentos y mi equipo con su mantenimiento.

**Apoyo confidencial:** entrada aparte en el menú del portal, llamada «Apoyo confidencial».
- No muestra la palabra «violencia» hasta que la persona entra.
- Al entrar: el nombre de NOM037_CONTACTO_VF, un formulario breve sin campos obligatorios salvo «¿Cómo prefieres que te contactemos?», y las instituciones de NOM037_CANALIZACION_VF.
- Lo que la persona escribe lo ve solo el contacto o su suplente. No queda en el historial visible del portal.

### 3.9 Opera (paso 6)

- **Comprobación anual (sección II):**
  - por bloque, «Sigue igual» o «Cambió algo»;
  - fotografías nuevas obligatorias;
  - E1 a E3 con «Entendido»;
  - reglas G1 a G4 del modelo LV, 1.4.

  La comisión la revisa con la misma pantalla de 3.7.
- **Avisos:** la vista del responsable es una lista con el tipo (salvo el hecho grave, que solo ve el responsable de la NOM-035), la fecha y la acción («Regreso urgente», «Nueva revisión del lugar», «Mantenimiento», «Ir al INC-1», «Guía I individual», «Sin acción»), más el cierre con nota. Sin fecha límite.
- **Regreso urgente:** registro restringido. El sistema genera para RH el pendiente con la fecha de regreso o el cambio de lugar. La política fija el compromiso (NOM037_DIAS_REGRESO_URGENTE); el sistema no alerta su vencimiento.
- **Mantenimiento:**
  - calendario generado desde T1, con un preventivo cada PERIODICIDAD_NOM037_MANTENIMIENTO meses;
  - el responsable acuerda la fecha con la persona;
  - un mantenimiento a distancia se cierra con «Hecho» y nota opcional;
  - con recolección o en el centro, firma la persona;
  - los correctivos no tienen fecha límite;
  - carga por archivo desde una mesa de ayuda externa.
- **Cursos anuales** (Axia CYA).
- **Revisión de la política** al aniversario.

### 3.10 Inspección hoy (EXP-037)

- **Revisión previa con semáforo** (modelo IR-AV-PM-EXP, 4.2). Un rojo no impide generar.
- **Índice** en el orden del modelo (4.1), con estado y «Resolver».
- **No se integran** fotografías, hechos graves, apoyo confidencial, lactancia ni datos médicos. Las fotografías se muestran en pantalla, desde la validación, si la autoridad las pide.
- **Sugerencias para entrevistas** (modelo, 4.3).
- **Descarga** como PDF único o ZIP (corrida 5, igual que el EXP-017, N3.5 de la corrida 4).
  - El ZIP junta los PDF ya guardados de cada documento; no genera documentos nuevos.
  - Orden: el del índice del modelo (4.1). La carátula e índice va primero.
  - Lo que no se integra al PDF tampoco entra al ZIP (fotografías, hechos graves, apoyo confidencial, lactancia, datos médicos).
  - Un documento faltante no detiene el ZIP: el índice lo marca como faltante, igual que en el PDF.

---

## 4. Estados

### 4.1 Política e información de riesgos
Borrador → Pendiente de firma → Firmada → Publicada (acuses) → No vigente (al publicarse otra versión).

### 4.2 Lista adoptada (por centro)
Sin adoptar → En el orden del día (punto en la siguiente sesión) → Adoptada (versión; al firmarse el acta) → Por actualizar (nueva versión del catálogo). Mientras está «Por actualizar», la adoptada sigue vigente.

### 4.3 Lugar (NOM037_ESTADO_LUGAR)

| Estado | Condición | Semáforo |
|---|---|---|
| Sin validar | No hay lista enviada | Ámbar |
| En revisión | Lista enviada; la comisión pidió fotografía o videollamada, o falta la segunda firma | Azul |
| Apto | Validación firmada sin medidas, o todas las medidas con VL-C | Verde |
| Apto con medidas | Validación firmada con medidas pendientes cuya fecha no ha pasado | Azul |
| Medidas vencidas | Una medida pasó su fecha sin VL-C. El teletrabajo en ese lugar se suspende | Rojo |
| No apto | Validación firmada «No apto» | Rojo |
| No procede por negativa de fotografías | La persona firmó «No enviaré fotografías» | Rojo |
| Comprobación vencida | Pasó NOM037_PROXIMA_COMPROBACION sin una sección II validada | Rojo |

### 4.4 Aviso
Recibido → En atención → Cerrado (con acción y nota). Sin estado «Vencido».

### 4.5 Mantenimiento
Programado → Acordado → Realizado; Vencido solo para el preventivo cuya fecha programada pasó. El correctivo no vence.

### 4.6 Filas de la matriz
Estados comunes de la línea (No aplica · Por determinar · Pendiente · En curso · Cumple · Declarada sin evidencia · Vencida · Incumplida). Solo «Cumple» con evidencia vigente.

---

## 5. Validaciones

### 5.1 Lista (NOM037_LV)
- Respuestas solo Sí o No en todos los reactivos visibles.
- Con «No», nota obligatoria (opción rápida u «Otro» de hasta 200 caracteres).
- F-1, F-2 y F-3 obligatorias, sin metadatos (se eliminan al cargar); o la negativa firmada.
- E1 a E3 confirmadas (E3 solo con NOM037_LUGAR_TIPO = Domicilio particular).
- No se envía si el centro no tiene NOM037_LV_ADOPCION vigente.

### 5.2 Validación (NOM037_VL)
- «Apto» bloqueado con un esencial en «No» (A1, A2, B1, B2, B3, C3, D1, D4 y, en sección II, G1).
- Con «Apto con medidas», una medida por cada esencial en «No», cada una con responsable y fecha.
- Una adecuación del inmueble que la Empresa no pueda hacer no se registra como medida: corresponde «No apto». Ayuda en pantalla, no bloqueo.
- Firmas de al menos un integrante de cada representación. Nunca la persona evaluada.
- Con método «Visita», exige NOM037_VL_AUTORIZACION_FECHA.

### 5.3 Avisos
- **AV-1 y AV-3:** fecha de ocurrencia no posterior a la de elaboración (avisan lo que ya ocurrió: 6.3 y 6.9).
- **AV-2:** la fecha es la del cambio de domicilio y puede ser futura o pasada. El aviso se da antes del cambio (6.7), por eso acepta fecha futura. Si llega tarde, con fecha pasada, no se rechaza: se registra con su fecha real y la comisión valida el lugar nuevo igual (sección I del lugar nuevo).
- Descripción obligatoria.
- AV-2 temporal exige fecha de regreso.
- AV-3: sin diagnósticos.

### 5.4 Política
- No se publica sin NOM037_CONTACTO_VF ni su suplente.
- Advertencia si alguno es jefatura inmediata de una persona en teletrabajo.

### 5.5 Inicio de la modalidad (Axia RH)
TELE_FECHA_INICIO ≥ fecha en que NOM037_PUEDE_INICIAR = Sí.

---

## 6. Plazos, periodicidades y alertas

### 6.1 Tabla de plazos (con vigencia; la administra AEXIS)

| Clave | Valor | Unidad de cómputo | Fuente | Alerta |
|---|---|---|---|---|
| PERIODICIDAD_NOM037_COMPROBACION | 12 | Mes calendario | 5.5.1; D5 | Sí |
| PERIODICIDAD_NOM037_CAPACITACION | 12 | Mes calendario | 5.9 | Sí |
| PERIODICIDAD_NOM037_MANTENIMIENTO | 12 | Mes calendario | 5.8 (interno) | Sí (preventivo) |
| NOM037_POLITICA_REVISION_MESES | 12 | Mes calendario | BP | Sí |
| CONSERVACION_NOM037 | 12 mínimo; listas, validaciones, fotografías y registros de entrega durante la modalidad y 24 meses después; política y lista adoptada, todas sus versiones | Mes calendario | 10.4; P14; LFT 519 | — |
| VIGENCIA_NOM037_DICTAMEN_UI | 24 | Mes calendario | 9.4 | Sí, si existe |
| NOM037_ALERTA_DIAS | 30 | Días naturales | Anticipación de los avisos de periodicidad | — |
| NOM037_DIAS_REGRESO_URGENTE | 1 | Días naturales | Texto de la política (12.2) | **No** |
| NOM037_DIAS_RESPUESTA_FLEX | 5 | Días naturales | Texto de la política (6.4) | **No** |
| LFT_LACTANCIA_MESES, _REPOSOS, _REPOSO_MINUTOS, _REDUCCION_HORAS | 6, 2, 30, 1 | — | LFT 170, fr. IV (tabla de cifras de la base común) | **No** |

**No existen** (criterio del usuario): NOM037_DIAS_VALIDACION, NOM037_DIAS_MEDIDAS, NOM037_DIAS_ATENCION_AVISO, NOM037_DIAS_CORRECTIVO, NOM037_REUNION_MESES y NOM037_DIAS_CONVOCATORIA_PRESENCIAL.

### 6.2 Regla de mes calendario (C16)
La de la NOM-030 (especificación, 6.2): aviso el día exacto del aniversario y estado «Vencido» desde el primer día del mes siguiente.

### 6.3 Avisos

| Qué | Cuándo | A quién |
|---|---|---|
| La NOM-037 se activó en el centro | Al activarse | RH, AEXIS |
| Teletrabajo de hecho | Al cerrar el mes calendario | NOM037_RESPONSABLE |
| Lugar por revisar | **Una vez**, al recibir la lista | Integrantes de la comisión del centro |
| Ajuste del lugar | En la fecha que fijó la comisión | Responsable de la medida |
| Medidas vencidas | Al vencer sin VL-C | RH, la persona, NOM037_RESPONSABLE |
| Negativa de fotografías | Al firmarse | RH, comisión |
| Comprobación anual | NOM037_ALERTA_DIAS antes; día exacto | La persona, RH |
| Curso anual | NOM037_ALERTA_DIAS antes; día exacto | La persona, RH |
| Preventivo de mantenimiento | NOM037_ALERTA_DIAS antes | Responsable de mantenimiento |
| Revisión de la política | NOM037_ALERTA_DIAS antes; día exacto | Responsable; RH |
| Aviso recibido | Inmediato | Responsable que corresponda (2.2 del modelo AV); la comisión según el tipo |
| Petición de regreso urgente | Inmediato | NOM037_RESPONSABLE |
| Mensaje de apoyo confidencial | Inmediato, sin nombre en la notificación | NOM037_CONTACTO_VF y su suplente |
| Persona con inicio próximo sin silla ni negativa | Al fijarse TELE_FECHA_INICIO | RH |

Los avisos a personas trabajadoras se envían dentro de su horario.

### 6.4 Catálogos fijos y tablas de sugerencias (corrida 5)

**Fijos** (valores de los modelos aprobados; se programan tal como están escritos y no son provisionales):

| Catálogo | Valores | Fuente |
|---|---|---|
| NOM037_LUGAR_TIPO | Domicilio particular / Otro lugar fijo | Modelo LV, 7.1 |
| Tipo de bien de EQUIPO_DESCRIPCION (Axia RH) | TIC / Mobiliario / Otro | Modelo IR-AV-PM-EXP, 5 |
| Catálogos de los avisos AV-1 a AV-3 y del registro de atención: NOM037_AVISO_TIPO, _IMPIDE, _PIDE_REGRESO, _CAMBIO_TIPO, _QUIEN, _RT_TIPO, _RT_LUGAR, _ATENCION y acciones de atención | Los del modelo | Modelo IR-AV-PM-EXP, apartado 2 |
| Riesgos de la información de riesgos | Los del texto de NOM037-IR | Modelo IR-AV-PM-EXP, 1.2 |

**Tablas de sugerencias** (provisionales): NOM037_PM_ACTIVIDADES, NOM037_LV_OPCIONES_RAPIDAS y NOM037_MEDIDAS_SUGERIDAS.
- Son tablas globales de la plataforma que AEXIS aprueba en /admin/tablas, con segunda aprobación.
- Se cargan en borrador. Solo sugieren: no detienen la publicación del módulo.
- Mientras estén en borrador, las pantallas funcionan sin ellas: la lista ofrece solo «Otro» (3.7), la comisión escribe la medida (3.7) y el programa de mantenimiento se captura con texto libre.
- Al aprobarse, se usan desde su fecha de vigencia, sin tocar lo ya capturado.

---

## 7. Plan anual de cumplimiento

Rigen las reglas de la especificación de la NOM-030, 7.1.

| Fila | Referencia para advertir |
|---|---|
| N037-01, 03, 05, 08, 12, 14, 15, 21 | Vigente: cualquier mes advierte |
| N037-04, 06, 09 | Inicio de la modalidad de cada persona |
| N037-07, 10, 11 | Vencimiento por mes calendario |
| N037-13 | Vigente mientras haya avisos abiertos (informativo) |
| N037-20 | No entra (estratégica) |

La NOM-037 no tiene tramos: no hay ajuste por cambio de tramo.

---

## 8. Integraciones

| Con | Qué recibe | Qué entrega |
|---|---|---|
| Axia RH | TELETRABAJO_ACTIVO, PORC_TIEMPO_DOMICILIO, TELE_DOMICILIO, TELE_AVISO_DIAS, datos del 5.1, T1 y carta responsiva (EQUIPO_DESCRIPCION con tipo de bien), MOD-1 y módulo T, consulta mensual del módulo 9 (días en casa por tipo, RH-16), LUGAR_TIPO, RIT_TELETRABAJO_DEPOSITADO, INC-1, eventos de alta, cambio y baja, organigrama | NOM037_PUEDE_INICIAR para TELE_FECHA_INICIO; Anexo T2 = LV + VL; pendiente de MOD-1 por cambio de domicilio o teletrabajo de hecho; INC-1 con «Lugar de teletrabajo» |
| NOM-019 | CSH_INTEGRANTES por centro y representación; actas de sesión (firma de CSH-11 con el acuerdo de adopción); actas de hechos (CSH-12); CSH_PUB_DISTANCIA_MEDIO y CSH_PUB_DISTANCIA_FECHA de la convocatoria CSH-1 B (N037-16) | Tarea «Validar lugar de teletrabajo» (sin plazo; un recordatorio); punto de adopción en CSH_ACUERDOS_PENDIENTES, con el texto del acuerdo (3.6); acuse de IR; avisos AV-1 y AV-3 (AV-1 de hecho grave, sin descripción); acceso del 5.12 |
| NOM-030 | NOM030_RESPONSABLE (precarga); programa (exámenes) | Fila «Teletrabajo» en el diagnóstico (6.1) cuando NOM037_REQUIERE = Sí |
| NOM-035 | Responsable de la NOM-035; proceso «Guía I individual» | AV-1 de hecho grave, como CSH_CANALIZACION de ese tipo |
| Axia CYA | Constancias | Filas CAP-037-01 y CAP-037-02 (sección 13); asignación por persona |
| Axia Compliance | CMP-TI-01 y COMPLIANCE_TIC_ACUSE_VIGENTE de las personas en teletrabajo (evidencia de N037-21; «Sí» incluye la constancia de negativa ante dos testigos, 27/12/2026); de COMP-HJ, nada que cambie el módulo: los días del módulo 9 llegan por su tipo desde Axia RH | La política NOM037-PT, adoptada en su catálogo el 07/12/2026, con versión, vigencia y acuses. Lecturas de COMP-HJ: NOM037_DIAS_RESPUESTA_FLEX (propone el plazo de DIAS_RESPUESTA_DIAS_EN_CASA) y NOM037_CANALIZACION_BASE (TXT-HJ-APOYO); quien tiene TELETRABAJO_ACTIVO = Sí y pide horario flexible va a NOM037_FLEX_SOLICITUD (6.4 de NOM037-PT). Con Axia Compliance y sin Axia NOMs, la política y sus acuses (3.5 bis). Un cambio en esas variables, en el 6.4 o en el 4.4 (cámara y micrófono; COMP-TI 8.2) se avisa a Axia Compliance por conducto de Cerebro |
| Autodiagnóstico | P04 | I-037-1 a I-037-4 |
| Axia Plataforma | Bandeja, firmas, portal, perfiles | Tipos de pendiente (3.2); formularios del portal; carga de fotografías sin metadatos; videollamada sin grabación; acceso restringido |

---

## 9. Documentos

### 9.1 Catálogo

| Clave | Documento | Numeral | Firma |
|---|---|---|---|
| NOM037-LT | Listado de personas en teletrabajo | 5.1 | Sin firma; versión con fecha |
| NOM037-PT | Política de teletrabajo | 5.2, 5.6, 5.10, 5.13 | Representante; acuses |
| NOM037-IR | Información de riesgos del teletrabajo | 5.3 | Acuse de la persona; acuse de la comisión |
| NOM037-LV | Lista de verificación (secciones I y II) | 5.4, 5.5, 5.5.1, cap. 7 | La persona |
| — | Acuerdo de adopción (en el acta de la NOM-019) | 4.17 | Comisión |
| NOM037-VL | Validación de la comisión | 4.27, 5.5 | Un integrante de cada representación |
| NOM037-VL-C | Constancia de cumplimiento de medidas | 5.4 | Un integrante |
| NOM037-NR | Comunicación del resultado | 5.5 | Sin firma; confirmación de recepción |
| NOM037-AV | Avisos AV-1, AV-2 y AV-3 | 6.3, 6.7, 6.9 | La persona; RH si lo capturó |
| NOM037-PM | Programa y registro de mantenimiento | 5.8 | La persona en los registros con recolección o en el centro |
| EXP-037 | Carátula e índice del expediente | 10.3 | Sin firma |

### 9.2 Firmas (encargo a Axia Plataforma)
- Códigos nuevos: NOM037-PT, NOM037-IR, NOM037-LV, NOM037-VL, NOM037-VL-C, NOM037-AV y NOM037-PM.
- Persona Trabajadora: según FIRMA_MODALIDAD.
- Representante: e.firma o según la especificación de firma.
- Integrantes de la comisión: el mismo mecanismo que en los documentos de la NOM-019.

---

## 10. Privacidad y accesos

| Perfil o figura | Ve | Hace |
|---|---|---|
| Administración y Consultoría AEXIS | Todo el módulo, salvo apoyo confidencial, lactancia y la descripción de hechos graves. Fotografías solo si AEXIS es NOM037_RESPONSABLE | Configura, opciones avanzadas, EXP-037 |
| RH | Todo el módulo del centro, salvo apoyo confidencial y la descripción de hechos graves | Política, preparación, avisos, solicitudes, lactancia, EXP-037 |
| NOM037_RESPONSABLE | Listado, estados, avisos (sin descripción de hechos graves), fotografías | Atiende avisos y teletrabajo de hecho |
| Integrantes de la comisión del centro | Listas, fotografías, validaciones, T1 de las personas del centro (5.12); avisos AV-1 y AV-3 (hecho grave sin descripción) | Adoptan, validan, acusan |
| Responsable de la NOM-035 | AV-1 de hecho grave completo | Guía I individual |
| NOM037_CONTACTO_VF y suplente | Solo los mensajes de apoyo confidencial | Atienden; registran la medida y la fecha |
| Responsable de mantenimiento | Equipo TIC y calendario de las personas | Registra mantenimientos |
| Jefatura | Si una persona de su equipo puede empezar a teletrabajar, sin detalle | — |
| Persona Trabajadora | Lo suyo en «Mi teletrabajo» | Envía la lista, avisos y solicitudes |

**Reglas:**
- Las fotografías se cargan sin metadatos; el acceso a cada fotografía queda en la bitácora.
- El apoyo confidencial no deja rastro visible para la jefatura ni en el historial del portal. Solo se registran la medida y la fecha.
- Nada de este módulo es dato de salud, salvo lo que vive en el INC-1, con su acceso.

---

## 11. Matriz de obligaciones (carga inicial)

| FILA_ID | Numeral | Tipo | Condición | Periodicidad | Evidencia |
|---|---|---|---|---|---|
| N037-01 | 5.1 | Obligación | NOM037_REQUIERE = Sí | Por evento | NOM037-LT sin faltantes |
| N037-02 | 5.1.1; 5.1.2 | Obligación | Igual | Por lugar | Validación con conectividad y condiciones |
| N037-03 | 5.2 | Obligación | Igual | Por versión | Política vigente y acuses del personal del centro |
| N037-04 | 5.3 | Obligación | Igual | Al iniciar la modalidad; por versión | NOM037-IR con acuses de las personas y de la comisión |
| N037-05 | 5.4; 4.17; cap. 7 | Obligación | Igual | Por versión | Acuerdo de adopción en el acta de sesión firmada (CSH-11; NOM037_LV_ADOPCION), o constancia del representante en centro solo con teletrabajo total |
| N037-06 | 5.5 | Obligación | Igual | Antes de iniciar; por lugar | NOM037-VL Apto o Apto con medidas |
| N037-07 | 5.5.1 | Obligación | Igual | PERIODICIDAD_NOM037_COMPROBACION o por evento | Sección II validada |
| N037-08 | 5.6 | Obligación | Igual | Por versión | Capítulo 4 de la política |
| N037-09 | 5.7; LFT 330-E I y IV | Obligación | Igual | Por entrega | T1 con silla o negativa firmada |
| N037-10 | 5.8 | Obligación | Igual | PERIODICIDAD_NOM037_MANTENIMIENTO | NOM037-PM y registros |
| N037-11 | 5.9; cap. 8; LFT 330-E VIII | Obligación | Igual | Al iniciar y PERIODICIDAD_NOM037_CAPACITACION | Constancias CAP-037-01 y CAP-037-02 |
| N037-12 | 5.10 | Obligación | Igual | Por versión | Política (12) y M-T.9 con la excepción de regreso urgente |
| N037-13 | 5.11 | Obligación | Igual | Por evento | AV-3 con INC-1 y su cierre; exámenes del programa de la NOM-030 |
| N037-14 | 5.12 | Obligación | Igual | Continua | Acceso de la comisión (bitácora) |
| N037-15 | 5.13 | Obligación | Igual | Por versión | Política (13) y configuración del apoyo confidencial |
| N037-16 | 5.14 | Obligación | Igual | Por convocatoria | Convocatorias de la NOM-019 y de la mixta de capacitación que llegaron al personal en teletrabajo. Lectura de la NOM-019; captura manual con sindicato y en la comisión mixta (11.1) |
| N037-17 | 10.4 | Obligación | Igual | CONSERVACION_NOM037 | Tabla de conservación |
| N037-18 | LFT 330-B; 330-E III | Obligación (LFT) | Igual | Por persona | Módulo T o MOD-1 firmado (lectura de Axia RH) |
| N037-19 | LFT 330-D | Obligación (LFT) | SINDICATO = No (con sindicato, «No aplica») | Por versión del RIT | RIT vigente con el artículo de teletrabajo, depositado. Lectura de RIT_TELETRABAJO_DEPOSITADO; captura manual sin el RIT en Axia RH (11.1) |
| N037-20 | 9 | Estratégica | Si el cliente lo decide | VIGENCIA_NOM037_DICTAMEN_UI | Dictamen cargado a mano con su vigencia; no entra al plan ni avisa (se confirma en la corrida 5) |
| N037-21 | 6.6; LFT 330-E, fr. V | Obligación (LFT); el 6.6 es obligación de la persona | Igual | Por versión de la política que se lea | Con Axia Compliance: CMP-TI-01 en «Cumple» y COMPLIANCE_TIC_ACUSE_VIGENTE = Sí de cada persona con TELETRABAJO_ACTIVO = Sí del centro. Sin Axia Compliance: NOM037-PT vigente (capítulo 14 y 11.2, punto 6) con el acuse de esas mismas personas (11.1) |

### 11.1 Filas con fuente externa

| Fila | Con la fuente | Sin la fuente |
|---|---|---|
| N037-16, comisión de seguridad e higiene | Sin sindicato (CSH-1 B): «Cumple» si la última convocatoria del centro tiene CSH_PUB_DISTANCIA_MEDIO y CSH_PUB_DISTANCIA_FECHA dentro del periodo de candidaturas (NOM-019, 3.14) | Con sindicato (CSH-1 A), la convocatoria es del sindicato: captura manual de la convocatoria con la constancia de que llegó al personal en teletrabajo. También es manual para las convocatorias anteriores a la NOM-019 v1.2 |
| N037-16, comisión mixta de capacitación | Axia CYA todavía no registra ese dato | Si el centro tiene comisión mixta, captura manual de su convocatoria o integración con la misma constancia. La fila está en «Cumple» solo con las dos partes |
| N037-19 | Cliente con el RIT en Axia RH: «Cumple» con RIT_TELETRABAJO_DEPOSITADO = Sí; con No, «Pendiente», con enlace al RIT en Axia RH. RIT_DEPOSITADO no basta, porque no dice si la versión depositada trae el artículo | Sin el RIT en Axia RH, captura manual del RIT depositado con el artículo de teletrabajo. Con SINDICATO = Sí, «No aplica» en los dos casos |
| N037-21 | Con Axia Compliance: lectura de CMP-TI-01 y de COMPLIANCE_TIC_ACUSE_VIGENTE por persona. Se leen los acuses de las personas en teletrabajo y no el porcentaje de CMP-TI-02, que mide a todo el personal. Quien se negó a firmar, con constancia ante dos testigos, cuenta desde la fecha de la constancia; la pantalla la muestra como constancia, nunca como firma (27/12/2026) | Sin cambio |
| N037-21 sin Axia Compliance | NOM037-PT vigente (cap. 14) con acuses de las personas en teletrabajo; no se genera un documento adicional. Si el cliente tiene una política propia de TIC o de protección de datos, puede cargarla como evidencia adicional | Sin cambio |

La carga manual sigue la regla general de la matriz: «Cumple» solo con archivo cargado y vigente; sin archivo, «Declarada sin evidencia».

---

## 12. Motor de aplicabilidad y autodiagnóstico

- **Motor:** NOM037_REQUIERE (sección 1). Umbral en UMBRALES_NOM: más del 40 % del **tiempo** (LFT 330-A); exactamente 40 no activa; el híbrido no entra.
- **Autodiagnóstico (encargo):**
  - P04: «¿Alguna persona trabaja desde su casa u otro lugar fuera del centro más del 40 % de su tiempo de trabajo?», con fuente «Cotejado 07/12/2026».
  - I-037-1 a I-037-3 se mantienen; I-037-2 lleva la nota «la lista que llena la persona no basta; la valida la comisión».
  - I-037-4 nueva, peso 2: «¿Cada persona que teletrabaja firmó la recepción de su silla y su equipo, o su negativa con motivos?» (5.7; LFT 330-K, fr. I).

---

## 13. Capacitación (MATRIZ_CAPACITACION_NOM)

| Campo | CAP-037-01 | CAP-037-02 |
|---|---|---|
| CAP_SUBCLAVE | — | — |
| CAP_NOM, CAP_NUMERAL | NOM-037, 5.9 y 8.1 a), b) | NOM-037, 5.9 y 8.1 c); LFT 330-E, fr. VIII |
| CAP_FILA_ID | N037-11 | N037-11 |
| CAP_TEMA | Seguridad y salud en el lugar de teletrabajo y política de teletrabajo: reconocimiento de peligros con la lista de verificación (condiciones peligrosas e inseguras; posturas forzadas, movimientos repetitivos y sedestación prolongada; factores de riesgo psicosocial del teletrabajo) y comprensión y aplicación de la política | Manejo de las tecnologías de la información y comunicación para el teletrabajo |
| CAP_TIPO | Obligación (NOM) | Obligación (NOM) |
| CAP_DESTINATARIOS | Personas con TELETRABAJO_ACTIVO = Sí del centro | Igual |
| CAP_NIVEL | Figura (persona en teletrabajo) | Figura (persona en teletrabajo) |
| CAP_AL_INGRESO | Sí: antes de iniciar la modalidad (BP; la NOM pide al menos una vez al año) | Sí: al iniciar la modalidad (LFT 330-E, fr. VIII: énfasis en quien cambia de modalidad) |
| CAP_PERIODICIDAD | PERIODICIDAD_NOM037_CAPACITACION | — |
| CAP_POR_EVENTO | Nueva versión de la política | Cambio de los sistemas o herramientas de trabajo |
| CAP_MODALIDAD | Teórica (remota, presencial o mixta, dentro de la jornada; nota del 8.1) | Teórica y práctica |
| CAP_ESTANDAR | Vacío (no verificado) | Vacío (no verificado) |
| CAP_EVIDENCIA | Constancia de Axia CYA ligada a la versión de la política | Constancia de Axia CYA |

- **Comisión mixta de capacitación:** participa en los casos aplicables (más de 50 personas en el centro, def. 4.7). La regla vive en Axia RH; aquí solo se cita.
- La hoja NOM037-IR es material de CAP-037-01.

---

## 14. Diccionario de variables

### 14.1 Reutilizadas
- **Axia RH:**
  - TELETRABAJO, TELETRABAJO_ACTIVO, HIBRIDO_ACTIVO, PORC_TIEMPO_DOMICILIO;
  - TELE_DIAS, TELE_DOMICILIO, TELE_DOMICILIO_IGUAL, TELE_ORIGEN, TELE_AVISO_DIAS, TELE_CANALES, TELE_SUPERVISION;
  - TRAB_NOMBRE, TRAB_SEXO, TRAB_ESTADO_CIVIL, TRAB_TELEFONO, TRAB_DOMICILIO;
  - PUESTO, PERFIL_MODALIDAD, ACTIVIDADES_PRINCIPALES;
  - CT_DOMICILIO, CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_ESTADO;
  - PATRON_RAZON_SOCIAL, REP_NOMBRE, SINDICATO, CLASIFICACION, PLANTILLA_NUM;
  - EQUIPO_DESCRIPCION, INC-1, FECHA_INICIO, MOD_FECHA_EFECTOS;
  - FIRMA_MODALIDAD, FIRMA_SELLO_TRAB, FIRMA_SELLO_EMPRESA, LUGAR_FIRMA, FECHA_FIRMA, DOC_MEMBRETE.
- **Axia RH, nuevas lecturas de las v1.1 y v1.2:** LUGAR_TIPO («Instalación de cliente»; diccionario v1.20); días del módulo 9 por tipo (RH-16); RIT_TELETRABAJO_DEPOSITADO (especificación del RIT, 8.2; Axia RH, 21/12/2026).
- **Axia Compliance:** CMP-TI-01 y COMPLIANCE_TIC_ACUSE_VIGENTE (N037-21).
- **Comunes:** RESPONSABLES_NOMS, UMBRALES_NOM, MATRIZ_OBLIGACIONES, MATRIZ_CAPACITACION_NOM.
- **NOM-019:** CSH_INTEGRANTES, CSH_ACUERDOS_PENDIENTES, CSH_PUB_DISTANCIA_MEDIO, CSH_PUB_DISTANCIA_FECHA, CSH-11 y CSH-12.
- **NOM-030:** NOM030_RESPONSABLE.

### 14.2 Del módulo (definición completa en el «Impacto en el sistema» de cada documento)

| Grupo | Variables | Definición en |
|---|---|---|
| Cálculos | NOM037_REQUIERE, NOM037_ESTADO_LUGAR, NOM037_PUEDE_INICIAR, NOM037_PREPARACION, NOM037_TELETRABAJO_DE_HECHO, NOM037_PROXIMA_COMPROBACION, NOM037_RUTA_PASO | Sección 1 |
| Configuración | NOM037_RESPONSABLE, NOM037_RESPONSABLE_MANTENIMIENTO, NOM037_CONTACTO_VF, NOM037_CONTACTO_VF_SUPLENTE, NOM037_CANALIZACION_VF, NOM037_DIAS_REGRESO_URGENTE, NOM037_DIAS_RESPUESTA_FLEX, NOM037_POLITICA_REVISION_MESES | Diagnóstico 9.1; política F |
| Lugar | NOM037_LUGAR, NOM037_LUGAR_DOMICILIO, NOM037_LUGAR_TIPO | Diagnóstico 9.1; modelo LV 7.1 |
| Lista | NOM037_LV_CATALOGO, NOM037_LV_VERSION, NOM037_LV_ADOPCION, NOM037_LV_ADOPCION_FECHA, NOM037_LV_SECCION, NOM037_LV_MOTIVO, NOM037_LV_FECHA, NOM037_LV_RESPUESTA, NOM037_LV_CONFIRMACION, NOM037_LV_OPCIONES_RAPIDAS, NOM037_LV_FOTOS, NOM037_LV_NEGATIVA_FOTOS, NOM037_LV_CONECTIVIDAD_DOC | Modelo LV 7.1 |
| Validación | NOM037_VL_METODO, NOM037_VL_AUTORIZACION_FECHA, NOM037_VL_SIN_OBSERVACIONES, NOM037_VL_RESULTADO, NOM037_VL_FECHA, VL_OBS_*, VL_INTEGRANTE_*, VL_MEDIDA_*, NOM037_MEDIDAS_SUGERIDAS | Modelo LV 7.1 |
| Política | NOM037_POLITICA, NOM037_POLITICA_VERSION, NOM037_POLITICA_FECHA, NOM037_FLEX_SOLICITUD, NOM037_LACTANCIA | Política F |
| Riesgos | NOM037_IR, NOM037_IR_VERSION, NOM037_IR_FECHA, NOM037_IR_ACUSE_FECHA, NOM037_IR_ACUSE_CSH_FECHA, CSH_ACUSE_NOMBRE, CSH_ACUSE_FIRMA | Modelo IR-AV-PM-EXP 5 |
| Avisos | NOM037_AVISO_*, NOM037_AVISO_ATENCION_REG, NOM037_REGRESO_URGENTE | Modelo IR-AV-PM-EXP 5; diagnóstico 9.1 |
| Mantenimiento | NOM037_PM, NOM037_PM_ANIO, PM_*, NOM037_MANTENIMIENTO, NOM037_MANT_*, NOM037_PM_ACTIVIDADES | Modelo IR-AV-PM-EXP 5 |
| Expediente | EXP037_FECHA | Modelo IR-AV-PM-EXP 5 |
| Plazos | Sección 6.1 | Esta especificación |
| Canalización | NOM037_CANALIZACION_BASE (plataforma, con vigencia; la administra AEXIS): filas con nombre, contacto, a quién atiende y vigencia. Carga inicial: «Emergencias, 911» (cualquier persona) y «Línea de las Mujeres, 079 opción 1» (mujeres). Precarga NOM037_CANALIZACION_VF, que conserva estas filas y admite filas locales de la Empresa | Esta especificación |
| Base común | LFT_LACTANCIA_MESES, LFT_LACTANCIA_REPOSOS, LFT_LACTANCIA_REPOSO_MINUTOS, LFT_LACTANCIA_REDUCCION_HORAS | Política C |
| Encargo a Axia RH | TELE_FECHA_INICIO, TELE_FECHA_REGRESO; tipo de bien en EQUIPO_DESCRIPCION | Modelo LV 7.1; modelo IR-AV-PM-EXP 5 |

### 14.3 Eliminadas (no programar)
NOM037_DIAS_VALIDACION, NOM037_DIAS_MEDIDAS, NOM037_DIAS_ATENCION_AVISO, NOM037_DIAS_CORRECTIVO, NOM037_REUNION_MESES, NOM037_DIAS_CONVOCATORIA_PRESENCIAL, NOM037_AVISO_FECHA_LIMITE, FIRMA_SELLO_AVISO, enlace público para avisos de familiares, respuesta «No aplica» de la lista.

---

## 15. Dependencias (encargos, por conducto de Cerebro)

**Axia RH:**
1. Anexo T2 = NOM037-LV + NOM037-VL; se firma la lista, no un «cuestionario».
2. M-T.8:
   - la comisión valida;
   - las adecuaciones corren a cargo de la Empresa;
   - las fotografías son requisito de la autorización y de cada comprobación; sin ellas no procede o termina la modalidad.
3. M-T.9: regreso urgente, sin esperar TELE_AVISO_DIAS, por alteración de las condiciones o por violencia familiar.
4. Regla de T1: con TELETRABAJO_ACTIVO = Sí, silla o negativa firmada con motivos.
5. TELE_FECHA_INICIO y TELE_FECHA_REGRESO. El inicio queda condicionado a NOM037_PUEDE_INICIAR, sin bloquear el alta ni la firma.
6. INC-1 con «Lugar de teletrabajo» y aviso a la comisión. El aviso de un familiar lo captura RH.
7. Módulo 9: días en casa por persona y mes, **con su tipo** (pactado, ocasional, intercambio, medida de la Empresa, regreso urgente o suspensión, registro remoto sin autorización). Atendido por Axia RH (21/12/2026; RH-16). Las horas de jornada de cada día, también atendidas (módulo 9 v1.9, 25/12/2026).
8. Aviso de privacidad (Anexo 4):
   - datos del lugar, respuestas de la lista y fotografías como requisito;
   - su comunicación a la comisión (5.12).
9. Cierre de dos pendientes del módulo H: el 330-A mide «tiempo»; la NOM-037 no aplica al híbrido.
10. Capa C8: columnas del 5.1 en la plantilla de carga.
11. EQUIPO_DESCRIPCION con tipo de bien: TIC / Mobiliario / Otro.
12. MOD-1 de cambio de domicilio del lugar, a partir de AV-2 validado.
13. RIT_TELETRABAJO_DEPOSITADO (calculada, Sí/No), atendida por Axia RH (21/12/2026); la lee N037-19 (11.1). Su registro en el diccionario lo pidió Axia RH a Axia Plataforma el mismo día.
14. LUGAR_TIPO = «Instalación de cliente» no se ofrece como lugar de teletrabajo en el módulo T ni en MOD-1.

**NOM-019** (atendido en su especificación v1.2):
- tarea «Validar lugar de teletrabajo», **sin plazo, con un recordatorio**, firmada por al menos un integrante de cada representación;
- acuerdo de adopción en el acta de sesión (CSH-11);
- validación 4 escrita como PORC_TIEMPO_DOMICILIO = 100 (C27);
- convocatorias con las personas en teletrabajo elegibles;
- recepción de AV-1 (hecho grave sin descripción) y AV-3.

**NOM-019, de la corrida 5** (atendido en su v1.2): acuerdos que mandan otras NOMs en CSH-11, con ordinal (el primero, la adopción de la lista: 3.6); CSH_PUB_DISTANCIA_MEDIO y CSH_PUB_DISTANCIA_FECHA en la convocatoria CSH-1 B (N037-16).

**NOM-030:** fila «Teletrabajo» en el diagnóstico; los exámenes del programa incluyen a las personas en teletrabajo.

**NOM-035:** AV-1 de hecho grave abre «Guía I individual», como CSH_CANALIZACION.

**Axia CYA:** CAP-037-01 y CAP-037-02 (sección 13). Para N037-16, el dato de si la convocatoria o integración de la comisión mixta de capacitación llegó al personal en teletrabajo: **lo valora Cerebro**; la corrida 5 solo lo pidió a la NOM-019.

**Axia Compliance:**
- NOM037-PT ya está adoptada (07/12/2026). N037-03 lee directamente la versión, la fecha y los acuses de NOM037_POLITICA, que genera este módulo; Axia Compliance los lee de aquí y no crea otro registro (21/12/2026).
- COMP-HJ es congruente con el 6.4 (avisos del 16 y 17/12/2026): acuse, sin cambios en el texto de la política.
- Respuesta a su encargo del 15/12/2026: la fila N037-21 toma su evidencia de CMP-TI-01 y de COMPLIANCE_TIC_ACUSE_VIGENTE de las personas en teletrabajo (11.1). Atendido el 21/12/2026: la variable está expuesta por persona.
- Aviso: COMP-HJ lee NOM037_DIAS_RESPUESTA_FLEX y NOM037_CANALIZACION_BASE; esta línea avisará cualquier cambio en ellas.
- (27/12/2026) Mostrar en su pantalla de firma el aviso de 3.5 bis, con la última oración, y recibir los mensajes de las personas cuando el cliente no tiene Axia NOMs. No detiene la política.

**Base común:** filas LFT_LACTANCIA_* en la tabla de cifras.

**Axia Plataforma:**
- códigos de firma (9.2);
- tipos de pendiente (3.2);
- formularios del portal: lista por bloques, avisos, horario, lactancia, sugerencias, apoyo confidencial y autorización de visita;
- carga de fotografías sin metadatos con bitácora de acceso;
- videollamada sin grabación;
- apoyo confidencial sin rastro visible;
- revisión previa de EXP-037.

**Autodiagnóstico:** P04, I-037-2 (nota) e I-037-4.

---

## 16. Pendientes que no bloquean

1. Cerrado (08/12/2026): la STPS no ha publicado criterios ni guías de aplicación de la NOM-037 posteriores a 2023 (confirmado por el usuario).
2. Cerrado (21/12/2026): Axia Compliance lee de este módulo la versión, la vigencia y los acuses de la política; no crea otro registro (15).
4. N037-16: el dato equivalente de la comisión mixta de capacitación (Axia CYA); mientras tanto, captura manual (11.1).
5. Copias del repositorio de Axia RH: **resuelto el 21/12/2026** (PR 78). `axia-rh/especificaciones/rit.md` trae RIT_TELETRABAJO_DEPOSITADO (cambio 19 y 8.2) y `modulo-9-jornada-prenomina.md` trae el tipo de cada día (nota del 21/12/2026, 3.1, puntos 9 a 12, y PN-16-R). Cerebro las cotejó con la sección 1 y con el 11.1 de esta especificación y coinciden: las dos lecturas se programan con esos textos.
3. Resuelto (08/12/2026, usuario): no hay catálogo por estado. NOM037_CANALIZACION_VF se precarga con NOM037_CANALIZACION_BASE (contactos nacionales) y la Empresa puede agregar instituciones locales.

---

## 17. Textos de los documentos

Se programan **literalmente** desde los modelos aprobados, sin corregir la redacción:

| Documentos | Fuente |
|---|---|
| NOM037-LV, acuerdo de adopción, NOM037-VL, NOM037-VL-C, NOM037-NR | «NOM-037 - Modelos de lista de verificación y validación», apartados 1 a 5 |
| NOM037-PT | «NOM-037 - Modelo de política de teletrabajo», apartado B |
| NOM037-IR, NOM037-AV, NOM037-PM, EXP-037 | «NOM-037 - Modelos de información de riesgos, avisos, mantenimiento y expediente», apartados 1 a 4 |

Los criterios, mapas de cumplimiento, notas y decisiones de esos documentos no se programan. Cerebro copia los modelos al repositorio como anexos de esta especificación.

---

## 18. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Centro sin personas con TELETRABAJO_ACTIVO = Sí | NOM037_REQUIERE = No; la NOM no aparece |
| 2 | Persona con PORC_TIEMPO_DOMICILIO = 40 | No activa la NOM (híbrido) |
| 3 | Persona con 60 % en casa registrada en el módulo 9 y TELETRABAJO_ACTIVO = No | Al cerrar el mes, pendiente «registró más días en casa de lo pactado» para el responsable; nada a la persona ni a su jefatura |
| 4 | Alta en teletrabajo | La sección I se envía como aspirante; el contrato se firma; TELE_FECHA_INICIO no puede fijarse antes de la validación |
| 5 | Lista sin la fotografía F-3 | Envío bloqueado |
| 6 | La persona firma «No enviaré fotografías» | Estado «No procede por negativa de fotografías»; NR al portal; aviso a RH y comisión |
| 7 | Comprobación anual con negativa de fotografías | Regreso a presencial conforme a M-T.8 y M-T.9; NR con TELE_FECHA_REGRESO |
| 8 | Lista con D4 (silla) en «No» | «Listo para teletrabajar» no disponible; con «Listo, con ajustes», medida sugerida «Entregar silla» y fecha elegida sin valor por omisión |
| 9 | La comisión no revisa la lista en semanas | Un solo recordatorio al recibirla; sin vencimiento ni escalamiento; la persona no puede empezar |
| 10 | Primer integrante firma; el segundo marca «Tengo observaciones» | Validación «En revisión», con la nota |
| 11 | Integrante de la comisión que es la persona evaluada | No puede validar su lugar |
| 12 | Medida que pasa su fecha sin constancia | «Medidas vencidas»; teletrabajo suspendido en ese lugar; avisos a RH, persona y responsable |
| 13 | Centro sin lista adoptada | No se envían listas; N037-05 «Pendiente»; paso 5 bloqueado |
| 14 | Centro sin comisión constituida | Paso 4 bloqueado; botón a la NOM-019 |
| 15 | Centro con todo el personal en teletrabajo total | Constancia de adopción por el representante y validación por la Empresa (analogía de 5.4 y 5.5) |
| 16 | Revisión anual sin cambios | La persona marca «Sigue igual» en los seis bloques, sube tres fotografías y confirma E1 a E3 |
| 17 | Revisión anual con G1 = No | La lista se detiene; se abre AV-2 y una sección I del lugar nuevo |
| 18 | AV-1 «no puedo trabajar» con petición de regreso | Pendiente al responsable; registro restringido de regreso urgente; sin alerta de plazo |
| 19 | AV-1 de hecho grave | El responsable de la NOM-035 recibe la descripción y abre «Guía I individual»; la comisión solo ve que existe el aviso; el pendiente no dice el tipo |
| 20 | AV-3 de accidente | Abre INC-1 con «Lugar de teletrabajo»; aviso a la comisión; sin diagnósticos en el formulario |
| 21 | Familiar llama a la Empresa por un accidente | RH captura AV-3 desde la ficha con «Quién avisa: un familiar»; no hay enlace público |
| 22 | Aviso abierto un mes | Sigue en «En atención»; sin vencimiento; EXP-037 lo muestra como informativo |
| 23 | Correctivo reportado en G2 | Pendiente al responsable de mantenimiento sin fecha límite |
| 24 | Preventivo cuya fecha programada pasó | Estado «Vencido»; N037-10 «Vencida» |
| 25 | Mantenimiento a distancia | Se cierra con «Hecho»; sin firma de la persona |
| 26 | Publicar la política sin persona de apoyo confidencial | Bloqueado; faltante pulsable al paso 1 |
| 27 | Contacto de apoyo que es jefatura inmediata de alguien en teletrabajo | Advertencia; sugiere el suplente |
| 28 | Mensaje de apoyo confidencial | Solo el contacto y su suplente lo ven; la notificación no lleva nombre; el portal no lo muestra en el historial |
| 29 | Persona presencial del centro | Recibe «Lee y confirma la política»; no ve «Mi teletrabajo» |
| 30 | Persona con lugar validado sin silla ni negativa | Puede empezar; marca ámbar «Falta silla o negativa»; aviso a RH; N037-09 «Pendiente» |
| 31 | Solicitud de horario flexible | Pendiente a RH sin alerta de plazo; la política dice el compromiso de respuesta |
| 32 | Generar EXP-037 con avisos abiertos y sin fotografías | Revisión previa con semáforo; fotografías fuera del PDF; avisos abiertos como informativos |
| 33 | Usuario de RH busca plazos internos | No ve ninguno; las opciones avanzadas solo las ve AEXIS |
| 34 | Cliente sin Axia RH | Datos del 5.1 desde la carga de plantilla; el listado se genera igual |
| 35 | La Empresa no agrega instituciones locales | «Apoyo confidencial» muestra el 911 y la Línea de las Mujeres; la configuración se da por completa |
| 36 | AEXIS cambia el número de una fila nacional con nueva vigencia | Todas las empresas muestran el número nuevo desde la fecha de vigencia, sin tocar sus filas locales |
| 37 | AV-2 con fecha de cambio dentro de un mes; y otro AV-2 con fecha de hace dos semanas | Ambos se aceptan; en los dos se abre la sección I del lugar nuevo y la comisión lo valida. Un AV-1 o AV-3 con fecha futura se rechaza |
| 38 | Persona marca «No» en un reactivo con NOM037_LV_OPCIONES_RAPIDAS en borrador | Solo aparece «Otro» con texto de hasta 200 caracteres; la lista se envía |
| 39 | AEXIS aprueba NOM037_MEDIDAS_SUGERIDAS con segunda aprobación | Desde su vigencia, «Listo, con ajustes» propone la medida; las validaciones anteriores no cambian |
| 40 | «Inspección hoy» con descarga en ZIP y un documento faltante | El ZIP trae la carátula e índice y los PDF guardados en el orden del índice; el faltante aparece marcado en el índice; no entran fotografías |
| 41 | Se activa la NOM en el centro con comisión constituida | El punto «Adoptar la lista de verificación de teletrabajo, versión 1» queda en CSH_ACUERDOS_PENDIENTES; al firmarse CSH-11 con el acuerdo, NOM037_LV_ADOPCION se registra con la fecha del acta y N037-05 pasa a «Cumple» |
| 42 | La comisión pospone el punto de adopción o firma CSH-11 sin tratarlo | No se registra la adopción; el punto pasa a la siguiente sesión; no se envían listas |
| 43 | N037-16 en un centro con sindicato | Captura manual: sin archivo, «Declarada sin evidencia»; con la convocatoria y su constancia, «Cumple» |
| 44 | Cliente con sindicato | N037-19 «No aplica». Sin sindicato y sin el RIT en Axia RH, captura manual |
| 45 | Persona del centro que presta servicio todo el mes en una instalación de cliente REPSE | No activa la NOM; esos días no cuentan como días en casa; la instalación no se ofrece como lugar de teletrabajo |
| 46 | Cliente con Axia Compliance: COMP-TI publicada, una persona en teletrabajo sin acuse vigente | N037-21 «Pendiente» aunque CMP-TI-02 esté en ámbar por encima del 90 %; «Cumple» cuando esa persona firma |
| 47 | Cliente sin Axia Compliance | N037-21 «Cumple» con NOM037-PT vigente y el acuse de todas las personas en teletrabajo; no se genera otro documento |
| 48 | Persona sin teletrabajo con 4 días pactados, 2 ocasionales y una medida de la Empresa de 10 días en un mes de 20 días laborables, con jornadas iguales | 6/20 = 30 %, sin alerta: la medida de la Empresa no cuenta (decisión del usuario del 18/12/2026) |
| 49 | Persona en teletrabajo pide horario flexible desde COMP-HJ | Va a NOM037_FLEX_SOLICITUD (6.4 de NOM037-PT); no se crea COMP-HS |
| 50 | (v1.2) Cliente con el RIT en Axia RH; la versión depositada no trae el artículo de teletrabajo | RIT_TELETRABAJO_DEPOSITADO = No; N037-19 «Pendiente» con enlace al RIT; pasa a «Cumple» al depositarse una versión que lo traiga |
| 51 | (v1.2) Persona sin teletrabajo, mes de 20 días laborables con jornadas iguales: 6 pactados, 2 ocasionales, 1 intercambio a casa y 3 por medida de la Empresa por causa ajena | 9/20 = 45 %: alerta. Los 3 de la medida no cuentan |
| 52 | (v1.2) Centro sin sindicato, con personas en teletrabajo y sin comisión mixta de capacitación; última CSH-1 B enviada por portal dentro del periodo de candidaturas | N037-16 «Cumple» sin captura |
| 53 | (25/12/2026) Persona sin teletrabajo que trabaja 9 horas de lunes a jueves y 4 el viernes; mes de cuatro semanas (20 días, 160 horas), con 4 lunes pactados y 4 martes ocasionales en casa | 72/160 = 45 %: alerta, aunque por días sería 8/20 = 40 % |
| 54 | (25/12/2026) La misma persona, con 4 lunes pactados, 4 viernes ocasionales y 1 viernes con registro remoto sin autorización, en un mes de cinco viernes (21 días, 164 horas) | 56/164 = 34.1 %: sin alerta, aunque por días sería 9/21 = 42.9 % |
| 55 | (27/12/2026) Cliente con Axia Compliance y sin Axia NOMs; un centro con dos personas en teletrabajo | NOM037-PT aparece en el catálogo de Axia Compliance; pide contacto, suplente e instituciones; no hay tarjeta de la NOM-037 ni filas N037 |
| 56 | (27/12/2026) El representante firma sin marcar el aviso | No se firma; con la casilla marcada, la bitácora guarda la fecha y la versión |
| 57 | (27/12/2026) En ese cliente, una persona en teletrabajo avisa que cambiará de domicilio | Mensaje a RH con fecha y constancia de envío; no se crea un AV-2 ni un pendiente para la comisión |
| 58 | (27/12/2026) En ese cliente, una persona comunica violencia familiar | Lo recibe solo NOM037_CONTACTO_VF o su suplente; no hay rastro para RH ni para la jefatura |
| 59 | (27/12/2026) El mismo cliente contrata Axia NOMs con todos los acuses completos | N037-03 «Cumple» con sus fechas originales, sin firmar ni confirmar de nuevo; las demás filas, en su estado normal |
| 60 | (27/12/2026) Una persona en teletrabajo se niega a firmar COMP-TI y consta ante dos testigos | N037-21 la cuenta desde la fecha de la constancia y la muestra como constancia, no como firma |
| 61 | (27/12/2026) Persona sin teletrabajo con jornadas de 8 horas de lunes a viernes; mes de cuatro semanas; una semana de vacaciones, con un registro remoto el miércoles de esa semana; 6 días pactados en casa en las otras tres | 48/120 = 40 % exacto: sin alerta. El miércoles de vacaciones no suma |
| 62 | (27/12/2026) La misma persona, con 2 horas extra autorizadas en uno de sus días en casa | El resultado no cambia: 48/120 |
