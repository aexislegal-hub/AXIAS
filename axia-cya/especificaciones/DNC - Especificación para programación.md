# AXIA CYA — Diagnóstico de necesidades de capacitación (DNC) — Especificación para programación

> **Nota de Cerebro (25/12/2026), documentos de referencia (aprobados por el usuario el 25/12/2026).** La DNC-1 lleva el apéndice del modelo v2.1: §8.2 y caso 26.

> **Nota de Cerebro (23/12/2026), texto justificado** (decisión del usuario). El cuerpo de los documentos impresos va justificado: §0.5 y caso 24.

> **Nota de Cerebro (21/12/2026), catálogo POLCAP v1.1.** Rige la v1.1 de `axia-cya/especificaciones/Capacitaciones que piden otras líneas - Axia CYA.md`. Los eventos de §8.4 se llaman COMPLIANCE_EVENTO_FUNCION_INICIO (con la función), COMPLIANCE_EVENTO_HIBRIDO_INICIO (con la modalidad) y el evento del módulo 9 de Axia RH por cambio de SISTEMA_REGISTRO_NOMBRE (por centro). Se agrega COMPLIANCE_EVENTO_FUNCION_FIN, que cierra la necesidad abierta de esa función con la justificación «La persona dejó la función». La persona investigadora designada no genera evento (decisión Y1 del usuario): RH captura a las candidatas a mano. HJ-2 se divide en HJ-2C y HJ-2F.

> **Nota de Cerebro (19/12/2026), capacitaciones que piden otras líneas.** Rige `axia-cya/especificaciones/Capacitaciones que piden otras líneas - Axia CYA.md` (propuesta; reglas ⚑ por aprobar, mapa, punto 29). (1) **§10.5 y sección E:** el catálogo de Axia Compliance llega como filas POLCAP con identificador estable POLCAP_ID, que es el tema de la sección E y de las necesidades. (2) **§8.4:** eventos automáticos nuevos «Designación en una función de Compliance» (prioridad A, salvo constancia vigente), «Inicio de modalidad híbrida» y «Cambio del sistema de registro»; el evento «cambio en el catálogo de Compliance» genera necesidades por versión nueva solo si cambian los apartados de la fila (sección 2.3 de ese documento). (3) **§5.2:** las preguntas del catálogo admiten el formato Sí/No con explicación; no les aplica la regla de dos respuestas incorrectas. (4) **§7.4:** RJ-1 es A solo cuando la empresa ya está obligada al registro electrónico de la jornada o lo opera; TI-1 es B.

> **Nota de Cerebro (13/12/2026), corrida 5.** Rigen las respuestas A4.5 (corrige la respuesta de la corrida 4) y DNC-1, sección III de `axia-cya/revision-corrida-5.md`.

> **Nota de Cerebro (09/12/2026), corrida 4.** Rigen las respuestas A4.5, A4.6, A4.7 y N4.5 de `axia-cya/revision-corrida-4.md`, que prevalecen sobre esta especificación donde difieran.

Versión 1.1 · 25/12/2026 (agrega el apéndice de la DNC-1, modelo v2.1) · Fuente: «Modelo - DNC» (cerrado y aprobado por el usuario en revisión final el 06/12/2026) y «Corte - DNC» de la misma fecha. Si este documento y el modelo difieren en el texto que se imprime, manda el modelo; si difieren en una regla del sistema, manda esta especificación y la diferencia se reporta al Cerebro.

Marcas: ⚑ regla de sistema que esta especificación propone para completar el flujo y que no decidió el usuario; queda por confirmar en la revisión del programador o del Cerebro. «Ver §» remite a otra sección de este documento.

> **Nota de Cerebro (06/12/2026).** El Cerebro de Axia CYA la aplicó al integrar el corte de la DNC del 06/12/2026. Donde esta nota y el texto difieran, manda la nota.
> 1. **§2.1 Teletrabajo.** El dato de la persona ya existe en el diccionario único: TELETRABAJO (alta, Sí/No). No hace falta encargo; se lee con ese nombre.
> 2. **§13 Encargos.** Quedaron escritos en `axia-cya/encargos-para-axia-rh.md`, `encargos-para-axia-noms.md`, `encargos-para-axia-compliance.md` y `encargos-para-axia-plataforma.md` (06/12/2026), incluidos los que esta especificación agrega: correspondencia tipo de falta ↔ tema del RIT (§7.2), sugerencias de corrección al perfil de puesto (§4.2 y §10.3), entrega a Axia NOMs de la evidencia del numeral 8.2 i) (§10.4), lista de palabras de temas sensibles, banco de valores y de opciones incorrectas, y la DNC-4 y la DNC-1 en la función «Integrante de comisión mixta».
> 3. **§8.2 DNC_APRUEBA.** Cualquier usuario de RH (decisión del usuario del 06/12/2026); ya no se toma de FIRMANTES_EMPRESA. Quien elabora y quien aprueba pueden ser la misma persona.
> 4. **Reglas ⚑** (aprobadas por el usuario el 06/12/2026; todas quedan como reglas):
>    - **§11.1 Evaluación de la jefatura:** la persona no la ve en el sistema. Precisión: es dato personal de la persona; si la solicita en ejercicio de su derecho de acceso (LFPDPPP), se le entrega por el procedimiento que defina Axia Plataforma (encargo del 06/12/2026).
>    - **§11.2** Las respuestas, evaluaciones y brechas no se exponen a los módulos de disciplina, terminación ni evaluación del desempeño.
>    - **§11.1 DNC-1:** la jefatura la ve en solo lectura; los integrantes de la comisión, al aprobarse.
>    - **Reglas operativas** (estados, alertas, plazos internos, reenvío, sugerencias automáticas de la DNC-0, tablero a 90 días, valores mínimos, conservación y demás ⚑): como están.
> 5. **Planes y programas** (06/12/2026, decisión del usuario en esa conversación). (a) **DNC anual:** DNC_PERIODICIDAD_MESES = 12 por omisión (§2.3); el tope sigue en 24 por la tabla normativa. La DNC del periodo debe cerrarse antes de la fecha de inicio del plan siguiente. (b) **Estándar de competencia:** cuando el tema del mapa del puesto tenga una norma o estándar de competencia (de la matriz de Axia NOMs o capturado por RH), la necesidad lo entrega a planes y programas junto con el resto de sus datos (§10.2). (c) Idea del usuario para una versión futura: aplicar cada año una serie de cuestionarios; no cambia esta especificación.
> 6. **La línea sale completa** (decisión del usuario del 06/12/2026; registro, sección 4). Axia CYA no se lanza sin gestión de cursos ni sin planes y programas. Se eliminan los sustitutos para operar sin ellos:
>    - §1.2: DNC_FECHA_SIGUIENTE siempre es la que ocurra primero entre DNC_FECHA_CIERRE + DNC_PERIODICIDAD_MESES y PPC_FECHA_INICIO del plan siguiente; se elimina «Antes de que exista ese módulo, solo la primera».
>    - §1.3: la alerta de la primera DNC se liga a PPC_FECHA_LIMITE_PRIMER de planes y programas; se elimina «Mientras tanto, la alerta solo informa».
>    - §2.2: la columna «Sin la fuente» no aplica a gestión de cursos ni a planes y programas; donde dice «(futuro)», léase sin esa palabra.
>    - §7.1, regla 1: se aplica siempre con el historial de gestión de cursos. Se elimina la viñeta «Sin historial de cursos (módulo aún no existe)…». Si la persona responde en la sección C que sí recibió la capacitación y el historial no la registra, el sistema avisa a RH para que cargue la constancia externa en gestión de cursos; mientras no se cargue, la necesidad se mantiene ⚑.
>    - §13, punto 6: se elimina.
> 7. **Gestión de cursos** (06/12/2026, integración de su corte). (a) **Identificadores de temas:** cada tema del mapa del puesto tiene un identificador estable que no cambia entre ciclos ni versiones del mapa; gestión de cursos lo usa como llave del historial (GC_TEMAS). Los temas de la matriz de NOM usan el identificador que entregue Axia NOMs (encargo). (b) **Regla 1 (§7.1) y sección C:** «registro vigente» es la consulta por persona y tema que expone gestión de cursos (GC_VIGENCIA_ESTADO = Vigente, Por vencer o Sin vencimiento). (c) **§8.4 DNC-5:** nuevo evento automático «Vencimiento de capacitación obligatoria», que propone gestión de cursos cuando no hay curso asincrónico que cubra el tema; prioridad A y origen «Vencimiento». (d) **Cambio de puesto:** lo sigue calculando la DNC con el evento de Axia RH y el historial de gestión de cursos; gestión de cursos no genera una propuesta propia, para no duplicarla.
> 8. **Encargos atendidos y expediente único** (07/12/2026).
>    - **§0.6, §8.2 y caso 19. DNC-1 sin firma de la Empresa** (decisión del usuario del 06/12/2026; contradicción C4 de Axia Plataforma). La DNC-1 lleva la **aprobación interna** de la plataforma (reglas generales 4.13: botón «Aprobar», usuario, fecha, hora y huella de la versión, leyenda opcional «Aprobado en el sistema por…»). Aprueba cualquier usuario de RH con permiso de autorizar, incluso quien la elaboró. Donde el texto dice «firma» de DNC_ELABORA o DNC_APRUEBA, léase aprobación interna. La DNC-4 conserva la firma de RH y la coordinación.
>    - **§2.2 Axia NOMs** (encargos atendidos): la matriz llega como MATRIZ_CAPACITACION_NOM y MATRIZ_CAPACITACION_PUESTO, con CAP_ID (identificador estable; la llave del historial es CAP_ID + CAP_SUBCLAVE), CAP_PERIODICIDAD, CAP_AL_INGRESO y CAP_ESTANDAR. Los resultados de la NOM-035 por área solo llegan para áreas con al menos NOM035_GRUPO_MIN respuestas (regla de Axia NOMs); las demás se muestran «Sin información». Los accidentes de trabajo los entrega Axia RH (incidencias), no Axia NOMs. La DNC-1 y la constancia de la consulta son la evidencia de la fila N035-16 de Axia NOMs; un cliente también puede cargar allí una DNC hecha por otro medio.
>    - **§2.1 Axia RH** (encargos atendidos): PERFIL_CAPACITACION es lista de temas (§4.1, punto 2: aplica la rama de lista); filosofía empresarial y nombres del RIT confirmados como canónicos en el diccionario v1.11; las faltas por área agrupan en «Otros» las celdas de menos de 3 personas (regla de Axia RH).
>    - **§1.2 DNC_FECHA_SIGUIENTE con varios planes (E10):** se calcula con el PPC_FECHA_INICIO más próximo de los planes General, Centro o Área sucesores (especificación de planes y programas v1.3, §5.5).
>    - **§11.3 Expediente único (E9):** el expediente de la DNC no entra en el exhibible del expediente único para inspección; se genera a demanda desde este módulo.

---

## 0. Reglas generales

1. **Alcance.** Este módulo arma el mapa de cada puesto, genera y envía el cuestionario a cada persona trabajadora (DNC-2) y la evaluación a cada jefatura (DNC-3), calcula las necesidades y genera el análisis organizacional (DNC-0), el diagnóstico (DNC-1), el resumen para la Comisión (DNC-4) y la actualización por evento (DNC-5). No genera el plan y programas, los cursos ni las constancias: entrega las necesidades a esos módulos (§10.2).
2. **Disponibilidad comercial.** Solo existe para empresas que contratan Axia CYA. Sin Axia CYA, Axia NOMs muestra el aviso de §10.6.
3. **Datos compartidos.** Toda variable de empresa, organigrama o alta se lee con su nombre canónico del diccionario único (`base-comun/diccionario-variables.md`, que mantiene Axia Plataforma desde el 05/12/2026). Este módulo no la vuelve a capturar ni la edita. Las correcciones al mapa del puesto que hace la jefatura en la DNC-3 se guardan como datos de este módulo (§4.3) y se ofrecen a Axia RH como sugerencia; no cambian el perfil de puesto.
4. **Plantillas.** Variables `{{VARIABLE}}`; condiciones `[SI condición] … [FIN SI]`. Las marcas y todo párrafo marcado «Nota de uso» o «Nota de sistema» nunca se imprimen. Una condición falsa elimina su texto y el espacio que deja.
5. **Formato de salida.** Arial 12 en el cuerpo; títulos en negrita del mismo tamaño o uno mayor; papel carta. Cuerpo del texto justificado (párrafos, bases, numerales, incisos y listas); títulos y subtítulos conservan su alineación (decisión del usuario, 23/12/2026); también las tablas y los bloques de firma, por legibilidad (criterio del Cerebro). PDF con la impresión del navegador, sin encabezado ni pie del navegador. Sin marca AEXIS ni AXIA.
6. **Firma.** Rige la especificación transversal de firma electrónica (Axia Plataforma, `axia-plataforma/especificaciones/firma-electronica.md`). La DNC-1 la firman usuarios de RH (§8.2). La DNC-2 y la DNC-3 no se firman: se responden y confirman en el sistema, con registro de usuario, fecha y hora. La DNC-4 admite firma autógrafa sobre el PDF o electrónica, si la empresa la tiene configurada.
7. **Plazos.** Los días hábiles se calculan con el calendario global de días inhábiles (diccionario único, sección 5). El plazo de la consulta (DNC_CONSULTA_DIAS) es en días naturales. Un plazo que vence en día inhábil no se recorre ⚑ (es interno de la Empresa, no ante autoridad).
8. **Bitácora.** Toda creación, edición, envío, apertura, respuesta, cambio de prioridad, decisión sobre discrepancias, justificación, generación de PDF, carga de documento firmado y cambio de estado queda en bitácora con usuario, fecha y hora.
9. **Folios.** Folio de documento de Axia Plataforma (DOC_FOLIO) con el tipo DNC y los subtipos DNC0, DNC1, DNC4 y DNC5. La DNC-2 y la DNC-3 no llevan folio de documento: se identifican por el ciclo y la persona o jefatura ⚑.

---

## 1. Ciclo de la DNC

### 1.1 Estados

| Estado | Entra cuando | Sale cuando |
|---|---|---|
| Abierta | RH pulsa «Abrir diagnóstico» | Se genera la DNC-0 precargada (automático) |
| Análisis organizacional | Automático tras la apertura | RH marca la DNC-0 como terminada |
| En consulta | RH pulsa «Enviar cuestionarios» | Vence DNC_CONSULTA_FECHA_LIMITE o RH cierra la consulta antes, con todas las respuestas recibidas ⚑ |
| En integración | Cierre de la consulta | RH genera la DNC-4 (con Comisión) o genera la DNC-1 para aprobación (sin Comisión) |
| En revisión de la Comisión | Se registra la entrega de la DNC-4 | Se liga el F-1 con observaciones o sin ellas, o vence DNC_COMISION_DIAS |
| Aprobada | Se carga o firma la DNC-1 | Se abre el siguiente ciclo o se pasa DNC_FECHA_SIGUIENTE |
| Vencida | Pasa DNC_FECHA_SIGUIENTE sin un nuevo ciclo aprobado | Se aprueba un nuevo ciclo |

- Una sola DNC en estado distinto de Aprobada o Vencida por empresa. Abrir un ciclo nuevo exige que el anterior esté Aprobado o Vencido.
- La DNC-0 puede terminarse antes o durante la consulta: RH puede enviar los cuestionarios sin haber terminado la DNC-0 ⚑, pero no puede generar la DNC-1 sin terminarla.
- Una DNC Aprobada no se edita. Todo cambio posterior es una DNC-5 (§8.4).

### 1.2 Fechas del ciclo

| Variable | Regla |
|---|---|
| DNC_FECHA_INICIO | Fecha en que RH abre el ciclo |
| DNC_CONSULTA_FECHA_ENVIO | Fecha en que RH pulsa «Enviar cuestionarios» |
| DNC_CONSULTA_FECHA_LIMITE | DNC_CONSULTA_FECHA_ENVIO + DNC_CONSULTA_DIAS días naturales |
| DNC_FECHA_INTEGRACION | Fecha de cierre de la consulta |
| DNC_FECHA_CIERRE | Fecha de firma de la DNC-1 |
| DNC_FECHA_SIGUIENTE | La que ocurra primero: DNC_FECHA_CIERRE + DNC_PERIODICIDAD_MESES, o la fecha de inicio del siguiente plan cuando exista el módulo de planes y programas. Antes de que exista ese módulo, solo la primera |

Validación: DNC_FECHA_INICIO ≤ DNC_FECHA_INTEGRACION ≤ DNC_FECHA_CIERRE.

### 1.3 Alertas del ciclo

| Alerta | Disparo | Destinatarios | Se cierra con |
|---|---|---|---|
| Apertura del siguiente ciclo | DNC_FECHA_SIGUIENTE − DNC_ALERTA_DIAS días naturales; se repite semanalmente | Usuarios de RH ⚑ | Apertura del ciclo |
| DNC vencida | DNC_FECHA_SIGUIENTE sin ciclo aprobado; semanal | Usuarios de RH | Nuevo ciclo aprobado |
| Primera DNC | Empresa que contrata Axia CYA sin DNC aprobada en el sistema | Usuarios de RH | Primer ciclo aprobado |
| Recordatorio de consulta | A la mitad del plazo de la consulta, a cada persona y jefatura sin respuesta | Persona o jefatura | Respuesta |
| Plazo de la Comisión | DNC_COMISION_FECHA_ENTREGA + DNC_COMISION_DIAS días hábiles, sin F-1 ligado | RH y coordinación | F-1 ligado o constancia de entrega oportuna |
| Discrepancias sin decidir | Al cerrar la consulta, si hay marcas de revisión (§7.1, regla 4) | RH | Todas decididas |
| Necesidades sin atender | Necesidad A o B de una DNC aprobada sin vínculo al plan ni justificación (§7.4) | RH | Vínculo o justificación |

La primera DNC no tiene plazo legal propio. Cuando exista el módulo de planes y programas, la alerta de la primera DNC se ligará al plazo del DC-2 que ese módulo calcule (Acuerdo STPS de 14/06/2013, art. 9). Mientras tanto, la alerta solo informa.

---

## 2. Datos de entrada

### 2.1 Leídos de Axia RH (no se capturan aquí)

| Variable | Nivel | Uso |
|---|---|---|
| PATRON_RAZON_SOCIAL, PATRON_RFC | Empresa | Encabezados y carátula |
| CENTRO_NOMBRE, CENTRO_MUNICIPIO_ESTADO | Catálogo de centros | Carátula; lugar de firma; alcance |
| MOD_PRUEBA | Empresa | DNC-1, apartado VII.D |
| PUESTO, AREA, PERSONA_JEFATURA, DIRECTOR_AREA | Organigrama | Mapa del puesto; destinatarios de la DNC-3; jefatura vacante |
| PERFIL_FUNCIONES, PERFIL_CONEXAS, PERFIL_REQUISITOS, PERFIL_CAPACITACION, PERFIL_RIESGOS, PERFIL_INDICADORES, PERFIL_VERSION | Organigrama | Mapa del puesto (§4) |
| ACTIVIDADES_PRINCIPALES | Organigrama | Mapa del puesto si no hay perfil |
| PUESTO_SISTEMAS, NIVEL_ACCESO_INFO, PUESTO_PI, PUESTO_CRITICO_SEGURIDAD, PUESTO_TIPO_NOM035 | Organigrama | Temas por atributo (§4.2) |
| TRAB_NOMBRE, TRAB_EMAIL, CT_DOMICILIO, relación vigente | Alta | Destinatarios de la DNC-2; centro de la persona |
| Teletrabajo o trabajo híbrido de la persona | Alta | Tema por atributo; los temas los da la matriz de Axia NOMs |
| TOLERANCIA_MIN, RETARDOS_FALTA_GRAVE, DIAS_ACLARACION_REGISTRO, DIAS_ACLARACION_NOMINA, CANAL_DENUNCIAS | Empresa (RIT) | Sección D y preguntas de comprobación |
| Versión vigente del RIT y fecha de depósito | RIT | Necesidad común del RIT; evento de la DNC-5 (encargo) |
| Forma de solicitar permisos | Módulo de permisos | Pregunta de comprobación de permisos (encargo) |
| EMPRESA_MISION, EMPRESA_VISION, EMPRESA_VALORES (nombres por confirmar) | Empresa | Sección F; DNC-0, apartado 1 (encargo) |
| Medidas disciplinarias por área, puesto y tipo de falta | Axia RH | DNC_FALTAS_POR_AREA (encargo) |
| Bajas por área, puesto y causa | Axia RH | DNC_BAJAS_POR_AREA (encargo) |
| Altas, bajas, cambios de puesto, puestos nuevos, nueva versión de perfil | Eventos | DNC-5 (§8.4) |

### 2.2 Leídos de otras líneas y módulos

| Fuente | Dato | Uso | Sin la fuente |
|---|---|---|---|
| Axia NOMs | Matriz de capacitación por puesto o centro, con periodicidad | Bloque Seguridad y salud; regla 1 de §7.1 | Captura de RH en el mapa |
| Axia NOMs | Incidentes y accidentes por área, puesto y tipo; resultados de la NOM-035 por área | DNC-0, apartado 3 | Captura de RH o «Sin información» |
| Axia Compliance | Catálogo de capacitaciones por política: destinatarios (todos, puestos o roles), periodicidad, si deriva de una obligación legal que imponga capacitar, preguntas de comprobación | Sección E; prioridad A o B | Captura de RH |
| Axia Plataforma | Usuario del sistema de cada persona; notificaciones; DOC_FOLIO; firma electrónica; funciones y permisos | §5.5; §0.9; §11 | — |
| Comisión (este proyecto) | Estado de la Comisión, integrantes vigentes, folios de F-1, propuestas e inconformidades registradas | DNC-4; fuente «Comisión» | Sin Comisión, no se generan DNC-4 ni apartado VIII |
| Gestión de cursos (futuro) | Historial de cursos y constancias por persona y tema, con vigencia | Regla 1 de §7.1; sección C | Se pregunta a la persona en la sección C |
| Planes y programas (futuro) | Programas de capacitación inicial por puesto; fecha de inicio del siguiente plan | DNC-1 VII.D; DNC_FECHA_SIGUIENTE | VII.D muestra todos los puestos con capacitación inicial como «sin programa registrado en el sistema» ⚑ |
| Evaluaciones de la Empresa | Resultados por persona y tema del mapa, con el nivel esperado | Regla 7 de §7.1 | La regla no se aplica |

### 2.3 Configuración propia de Axia CYA (por empresa)

| Variable | Tipo | Por omisión | Validación | Activa |
|---|---|---|---|---|
| DNC_PERIODICIDAD_MESES | Entero | 24 | ≥ 1; no mayor al tope de la tabla normativa vigente (hoy 24, NOM-035, 8.2 i) 3) | DNC_FECHA_SIGUIENTE |
| DNC_ALERTA_DIAS | Entero (días naturales) | 60 | ≥ 1 | Alerta de apertura |
| DNC_FUENTES_ACTIVAS | Lista de fuentes | Todas | No se pueden desactivar la consulta a las personas trabajadoras ni las fuentes de prioridad A (NOM, capacitación inicial) | Mapa del puesto; DNC-1 III |
| DNC_CONSULTA_DIAS | Selección: 15 · 30 (días naturales) | 15 | — | Plazo de la DNC-2 y la DNC-3 |
| DNC_COMISION_DIAS | Entero (días hábiles) | 10 | ≥ 1 | Plazo de la DNC-4 |
| DNC_REACTIVOS_CONOCIMIENTO | Sí/No | No | — | Preguntas de comprobación en D, E y F |
| DNC_MAX_PREGUNTAS | Entero | 40 | ≥ 10 ⚑ | Aviso de duración |
| DNC_EQUIPO_GRANDE | Entero | 10 | ≥ 2 ⚑ | Evaluación por puesto en la DNC-3 |
| DNC_DISCREPANCIA_NIVELES | Entero | 2 | 1 a 3 | Regla 4 de §7.1 |
| DNC_UMBRAL_PUESTO_PCT | Porcentaje | 50 | 10 a 100 | Reglas 5 y 6 de §7.1 |
| DNC_CUESTIONARIO_PERSONALIZADO | Tabla versionada (§5.3) | Cuestionario base | §5.3 | DNC-2 |
| DNC_MODULOS_RH | Tabla (§5.4) | Vacía | §5.4 | Sección J |
| DNC_BANCO_VALORES | Lista de valores que no son de la Empresa | Banco del sistema ⚑ (lista inicial que propone la plataforma) | Ningún elemento igual a un valor de EMPRESA_VALORES | Pregunta de valores de la sección F |

Cambiar un parámetro durante un ciclo abierto no afecta los cuestionarios ya enviados ni los plazos ya calculados; aplica al siguiente ciclo, salvo que RH reenvíe el cuestionario (§5.3).

---

## 3. Entidades

| Entidad | Campos principales | Relación |
|---|---|---|
| Ciclo DNC | Estado, fechas de §1.2, centros (DNC_CENTROS), versión del cuestionario usada (DNC_VERSION_CUESTIONARIO), folios DNC-0, DNC-1 y DNC-4, DNC_COMISION_*, DNC_ELABORA, DNC_APRUEBA | Uno abierto por empresa |
| Tema del mapa | Puesto, bloque (Funciones · Requisitos · Sistemas · Seguridad y salud · Atributo · Común · Módulo), texto, fuente, versión de la fuente, origen de la corrección (jefatura, RH) | N por puesto y ciclo |
| Versión de cuestionario | Número, fecha, usuario, preguntas (§5.3) | N por empresa |
| Cuestionario asignado (DNC-2) | Ciclo, persona, puesto y centro a la fecha de envío, preguntas resueltas, fechas de notificación, apertura y respuesta, asistida (Sí/No, usuario que asistió), estado (Pendiente · Respondido · Sin respuesta · Excluido) | 1 por persona y ciclo |
| Respuesta | Cuestionario, pregunta, valor, fecha | N por cuestionario |
| Evaluación de jefatura (DNC-3) | Ciclo, jefatura, correcciones al mapa, evaluaciones por persona y tema (o por puesto con excepciones), cambios previstos, otras necesidades, fecha de confirmación | 1 por jefatura y ciclo |
| Brecha | Ciclo, persona, tema, regla que la generó, valores (persona, jefatura, historial, evaluación), marca de revisión, decisión de RH | N por persona |
| Necesidad | Ciclo, número (O-n, C-n, P-n o individual), tipo (Organizacional · Común · Puesto · Individual), texto, orígenes, alcance, prioridad (y quién la cambió), número exacto de personas, plazo sugerido, estado posterior (Programada · Justificada · Pendiente) y justificación | N por ciclo; cada necesidad individual o de puesto se liga a sus brechas |
| Observación de la Comisión | Ciclo, número, texto, representación, respuesta (Atendida · Atendida en parte · No atendida), motivo | N por ciclo |
| Registro DNC-5 | Ciclo aprobado al que se agrega, evento, fecha del evento, puesto, personas, necesidad, origen, prioridad, plazo, folio del DNC-5 en que se imprimió | N |
| Módulo de RH | §5.4 | N por empresa |

---

## 4. Mapa del puesto

### 4.1 Construcción

Al abrir el ciclo, para cada puesto con al menos una persona activa en los centros de DNC_CENTROS, el sistema crea los temas en este orden:

1. **Funciones.** Un tema por cada elemento de PERFIL_FUNCIONES y PERFIL_CONEXAS. Si están vacíos, un tema por elemento de ACTIVIDADES_PRINCIPALES. Si también está vacía, no crea temas de funciones y marca el puesto «sin perfil ni lista» (§4.4).
2. **Requisitos.** Si PERFIL_CAPACITACION es una lista, un tema por elemento. Si es texto libre, no crea temas: lo muestra a RH como referencia en la pantalla del mapa para que lo desglose en temas ⚑ (tipo pendiente de confirmar por Axia RH). PERFIL_REQUISITOS se muestra como referencia y RH decide qué convertir en tema.
3. **Sistemas, equipo y herramientas.** Un tema por fila de PUESTO_SISTEMAS.
4. **Seguridad y salud.** Un tema por elemento de PERFIL_RIESGOS y uno por cada capacitación que la matriz de Axia NOMs exige al puesto o al centro, con su periodicidad. Los temas de la matriz se marcan como «obligatorio por NOM».
5. **Temas por atributo:**

| Condición | Tema |
|---|---|
| NIVEL_ACCESO_INFO = Calificado | Confidencialidad y protección de la información |
| PUESTO_PI con filas | Propiedad intelectual |
| PUESTO_CRITICO_SEGURIDAD = Sí | Procedimientos críticos del puesto |
| PUESTO_TIPO_NOM035 = Supervisor o Gerente | Liderazgo y gestión de equipos; prevención de la violencia laboral |
| Persona con teletrabajo o trabajo híbrido | Los temas que indique la matriz de Axia NOMs (individual, no del puesto) |

6. **Comunes.** Los temas fijos de la sección D (§5.1), las políticas aplicables al puesto o rol y, si hay datos, misión, visión y valores.
7. **Módulos de RH** activos para el puesto, área o centro.

Si el mismo tema llega de dos fuentes (por ejemplo, un riesgo del perfil y una capacitación de la matriz), se conserva uno con ambas fuentes ⚑ (coincidencia por texto exacto o por vínculo explícito de RH).

### 4.2 Edición

RH puede, en la pantalla del mapa: agregar temas, editar su texto, desactivar temas que no correspondan (con motivo) y unir temas duplicados. No puede desactivar temas «obligatorio por NOM». La jefatura corrige el mapa en la DNC-3 (§6). Toda edición se guarda en el ciclo y, al cerrar el ciclo, el sistema ofrece a Axia RH las correcciones como sugerencia para el perfil ⚑.

### 4.3 Mapa y ciclos

El mapa se congela al enviar los cuestionarios. Las correcciones que llegan después por la DNC-3 se aplican a la evaluación de la jefatura y a la integración, y se reflejan en el siguiente ciclo; los cuestionarios ya enviados no cambian ⚑.

### 4.4 Puesto sin perfil ni lista

Aviso no bloqueante al abrir el ciclo, con el texto del modelo (sección 0.3). En la DNC-3 de su jefatura, el puesto aparece sin temas y con el campo para capturar funciones. En la DNC-2 de sus ocupantes no aparece la sección A ⚑. Si la jefatura captura funciones antes del envío, se incluyen.

---

## 5. Cuestionario (DNC-2)

### 5.1 Secciones y preguntas base

| Sección | Aparece si | Preguntas | Escala |
|---|---|---|---|
| A. Actividades de su puesto | El mapa tiene temas de Funciones o Requisitos | Una por tema | Dominio 1 a 4 + casilla «Necesito capacitación» |
| B. Sistemas, equipo y herramientas | Hay temas de Sistemas | Una por tema + abierta «¿otro equipo o sistema?» | Dominio + casilla |
| C. Seguridad y salud | Hay temas de Seguridad y salud | Una por tema; si el tema es «obligatorio por NOM» y el historial no lo registra vigente, además «¿Recibió capacitación? ¿Cuándo?» (Sí con fecha aproximada · No) | Dominio + casilla |
| D. Reglas de trabajo | Siempre | Siete temas fijos (permisos; registro de asistencia y aclaraciones; tolerancia y retardos; aclaraciones de nómina; vacaciones; procedimiento disciplinario y derecho a ser escuchado; canal de denuncias) + temas del RIT que agregue RH | Conocimiento |
| E. Políticas | Hay políticas aplicables | Una por política | Conocimiento |
| F. Misión, visión y valores | EMPRESA_MISION, EMPRESA_VISION o EMPRESA_VALORES con datos | Una por elemento con datos + abierta | Conocimiento |
| G. Capacitación y tareas | Siempre; no se puede desactivar | Tres preguntas fijas del modelo | Las del modelo |
| H. Desarrollo | Siempre (desactivable) | Dos preguntas del modelo | Abierta · opción |
| I. Propuestas | Siempre (desactivable) | Abierta | — |
| J. Módulos de RH | Hay módulos activos para la persona | Las del módulo | Las del módulo |

Escala de dominio: 1 No la conozco · 2 La hago con apoyo · 3 La hago sin apoyo · 4 Podría enseñarla. Escala de conocimiento: Lo conozco bien · Tengo dudas · No lo conozco.

### 5.2 Preguntas de comprobación

Solo con DNC_REACTIVOS_CONOCIMIENTO = Sí. Opción múltiple con una respuesta correcta y al menos dos incorrectas ⚑.

| Sección | Tema | Respuesta correcta | Respuestas incorrectas |
|---|---|---|---|
| D | Tolerancia | TOLERANCIA_MIN minutos | Valores distintos generados por el sistema ⚑ (por ejemplo, la mitad y el doble) |
| D | Retardos que constituyen falta | RETARDOS_FALTA_GRAVE | Ídem |
| D | Plazo para aclarar el registro de asistencia | DIAS_ACLARACION_REGISTRO días | Ídem |
| D | Plazo para aclarar la nómina | DIAS_ACLARACION_NOMINA días | Ídem |
| D | Canal de denuncias | CANAL_DENUNCIAS | Otros canales genéricos del banco del sistema ⚑ |
| D | Solicitud de permisos | Forma de solicitar permisos del módulo de permisos | Banco del sistema ⚑ |
| E | Cada política | Del catálogo de Axia Compliance o capturada por RH | Ídem |
| F | Valores | Selección múltiple: los valores de EMPRESA_VALORES mezclados con elementos de DNC_BANCO_VALORES, en orden aleatorio; correcta si marca todos los verdaderos y ningún falso ⚑ | DNC_BANCO_VALORES |
| F | Misión | Opción múltiple: EMPRESA_MISION y opciones que capture RH; sin opciones capturadas, no aparece | Captura de RH |

Si falta el dato de la respuesta correcta (por ejemplo, RIT sin TOLERANCIA_MIN), la pregunta de comprobación de ese tema no aparece ⚑.

### 5.3 Personalización (regla que prevalece)

- RH edita la redacción de cualquier pregunta, agrega preguntas a cualquier sección, desactiva preguntas o secciones y cambia el tipo de respuesta, para toda la empresa o por puesto, área o centro.
- **Límites bloqueantes:** (1) la sección G no se desactiva ni se le quitan sus tres preguntas; (2) no se puede dejar a una persona sin cuestionario; (3) los temas de A, B y C no se editan en el cuestionario sino en el mapa (§4.2); (4) toda pregunta agregada exige su regla de necesidad (qué respuesta genera necesidad) y una prioridad (C por omisión).
- **Revisión de temas sensibles:** al guardar una pregunta agregada o editada, el sistema busca en el texto palabras de una lista que administra la plataforma (por ejemplo: salud, enfermedad, embarazo, religión, partido, sindicato, pareja, vida privada). Si encuentra alguna, muestra el aviso del modelo y pide confirmar. No bloquea. La confirmación queda en bitácora.
- **Versiones:** cada cambio guardado crea una versión. El ciclo registra la versión vigente al enviar (DNC_VERSION_CUESTIONARIO). Un cambio con la consulta abierta aplica al siguiente ciclo, salvo que RH pulse «Reenviar cuestionario»: se envía la nueva versión a quienes no han respondido; a quienes ya respondieron, solo si RH lo elige, y conservan sus respuestas a las preguntas que no cambiaron ⚑.

### 5.4 Módulos de RH

Campos: nombre; preguntas (texto, tipo de respuesta: escala de dominio · escala de conocimiento · opción múltiple con respuesta correcta · Sí/No · abierta; regla de necesidad); destinatarios (todos · áreas · puestos · centros); estado (activo · inactivo). Se reutilizan entre ciclos. Aplica la revisión de temas sensibles de §5.3. Las abiertas no generan necesidades automáticas: RH las clasifica (§7.3).

### 5.5 Envío, respuesta y evidencia

- **Destinatarios:** toda persona con relación vigente en los centros de DNC_CENTROS a la fecha de envío.
- **Medio:** solo el sistema. Notificación en el usuario del sistema de la persona y aviso al correo TRAB_EMAIL con la instrucción de entrar a su usuario. No hay PDF para llenar a mano ni formato en papel.
- **Persona sin usuario activo:** el sistema la lista a RH al enviar ⚑ para que active su usuario o use la respuesta asistida.
- **Respuesta asistida:** RH abre el cuestionario de la persona en el sistema con el botón «Responder con la persona»; las respuestas las da la persona y el sistema registra el usuario de RH que asistió, la fecha y la hora. Se cuenta en DNC_CONSULTA_ASISTIDAS.
- **Pantalla:** una sección por página, barra de avance, guardado automático. Al inicio, el texto del modelo con DNC_MINUTOS_ESTIMADOS.
- **Tiempo estimado:** DNC_MINUTOS_ESTIMADOS = (preguntas de opción o escala × 20 segundos + preguntas abiertas × 60 segundos), redondeado hacia arriba a múltiplos de 5 minutos; mínimo 5. Se calcula por persona.
- **Corrección:** la persona puede cambiar sus respuestas hasta DNC_CONSULTA_FECHA_LIMITE.
- **Cierre:** al vencer el plazo, los cuestionarios sin respuesta pasan a Sin respuesta. RH puede reabrir el de una persona en incapacidad, vacaciones o permiso hasta que genere la DNC-1 ⚑.
- **Aviso de duración:** si el cuestionario de una persona supera DNC_MAX_PREGUNTAS, aviso no bloqueante a RH antes de enviar, con la lista de personas y el número de preguntas.
- **Evidencia:** por persona, fecha y hora de notificación, apertura y respuesta, y si fue asistida. Es la constancia de la consulta (§11.3).

---

## 6. Evaluación de jefatura (DNC-3)

- **Destinatarios:** cada PERSONA_JEFATURA con al menos una persona a cargo en el alcance. Si el puesto de jefatura está vacante, la DNC-3 va al DIRECTOR_AREA; si tampoco hay, a RH ⚑.
- **Envío y plazo:** junto con las DNC-2, mismo plazo y recordatorio.
- **Contenido:**
  1. **Mapa:** por puesto a su cargo, cada tema con «¿Correcto? Sí/No» y comentario; agregar temas. Las correcciones se guardan en el ciclo (§4.2).
  2. **Evaluación:** por persona y tema de A, B y C, escala de dominio. Con más de DNC_EQUIPO_GRANDE personas a cargo, puede evaluar por puesto: el nivel por puesto se aplica a todos sus ocupantes salvo las excepciones que marque por persona.
  3. **Cambios previstos** del área (alimentan la DNC-0, apartado 2).
  4. **Otras necesidades** del área (RH las clasifica).
- **Confirmación:** botón «Confirmar evaluación», con fecha y hora. Sin confirmar al vencer el plazo, el área queda en DNC_AREAS_SIN_JEFATURA y lo capturado no se usa ⚑.

---

## 7. Cálculo de necesidades

### 7.1 Reglas por persona y tema (al cerrar la consulta)

| # | Condición | Resultado | Origen |
|---|---|---|---|
| 1 | Tema «obligatorio por NOM» o de ley sin registro vigente en el historial | Necesidad individual A, sin importar respuestas | NOM o Historial |
| 2 | Dominio 1 o 2 en la DNC-2 o en la DNC-3, o casilla «Necesito capacitación» | Necesidad individual | Persona o Jefatura |
| 3 | «Tengo dudas», «No lo conozco» o respuesta de comprobación incorrecta (D, E, F, módulos) | Necesidad individual | Persona |
| 4 | \|nivel de la persona − nivel de la jefatura\| ≥ DNC_DISCREPANCIA_NIVELES en un tema | Marca de revisión; RH decide «Hay necesidad» o «No hay necesidad», con comentario opcional | Revisión de RH |
| 5 | La misma necesidad la tiene al menos DNC_UMBRAL_PUESTO_PCT % de los ocupantes de un puesto | Se convierte en necesidad del puesto (P-n) para todos sus ocupantes | El de la necesidad + «Umbral» |
| 6 | Al menos ese porcentaje en toda la plantilla del alcance | Necesidad común (C-n) | Ídem |
| 7 | Evaluación registrada por la Empresa en un tema, por debajo del nivel esperado | Necesidad individual | Evaluación |

- Sin historial de cursos (módulo aún no existe), la regla 1 usa la respuesta de la sección C: «No» o sin respuesta genera la necesidad; «Sí» con fecha dentro de la periodicidad de la matriz no la genera ⚑.
- Una marca de la regla 4 se resuelve antes de generar la DNC-1 (bloqueante ⚑).
- Para las reglas 5 y 6, «la misma necesidad» = mismo tema del mapa o misma pregunta.
- El número de personas de cada necesidad es exacto. Áreas y puestos se muestran por separado aunque tengan una persona; no hay agrupación mínima.

### 7.2 Necesidades organizacionales y comunes

- Las de la DNC-0 (O-n) las captura RH en el apartado 8, con alcance (todos, áreas o puestos) y prioridad; el número de personas lo calcula el sistema según el alcance.
- **Sugerencias automáticas en la DNC-0** ⚑: un tipo de falta con al menos 3 casos en un puesto en el periodo anterior sugiere la regla del RIT correspondiente para ese puesto; un tipo de incidente con al menos 2 casos en un área sugiere el riesgo y su prevención para esa área. RH acepta o descarta cada sugerencia. La correspondencia entre tipo de falta y tema del RIT la define Axia RH en su catálogo de faltas (encargo).
- Comunes por fuente: la necesidad del RIT para quienes no han sido capacitados en la versión vigente del RIT (cuando exista el historial); las políticas que el catálogo de Compliance marca para todos.

### 7.3 Clasificación de respuestas abiertas

RH ve las respuestas abiertas (B, F, G3, H1, I, módulos, DNC-3 «otras necesidades») por persona y las convierte en necesidades (tema, tipo, prioridad) o las marca «Sin necesidad». El texto original no se imprime ni sale del sistema.

### 7.4 Prioridad y seguimiento

- Asignación automática: A para temas «obligatorio por NOM», de ley, de capacitación inicial y de políticas marcadas como derivadas de una obligación legal que imponga capacitar; B para funciones, requisitos, sistemas, cambios, RIT, demás políticas y necesidades organizacionales de seguridad o conducta; C para filosofía, desarrollo, productividad y módulos de RH (salvo que el módulo fije otra).
- RH puede subir cualquier prioridad; no puede bajar una A. Cada cambio queda en bitácora.
- **Plazo sugerido:** lo captura RH; el sistema propone, para A de NOM, la periodicidad o el plazo de la matriz ⚑; para las demás, vacío.
- **Necesidades sin atender:** cada necesidad A o B de una DNC aprobada queda Pendiente hasta que se vincule a un programa (módulo de planes y programas) o RH registre una justificación (texto obligatorio; opciones sugeridas: la persona dejó el puesto · se atendió con otro curso · se programa en la siguiente etapa · otra). Tablero de RH con indicador por prioridad, puesto y antigüedad.

---

## 8. Documentos

### 8.1 DNC-0 · Análisis organizacional

- **Disparador:** apertura del ciclo.
- **Precarga:** apartado 1 con EMPRESA_MISION, EMPRESA_VISION, EMPRESA_VALORES; apartado 2 con los cambios previstos de las DNC-3 a medida que llegan; apartados 3 a 5 con DNC_INCIDENTES_POR_AREA, DNC_NOM035_POR_AREA, DNC_FALTAS_POR_AREA y DNC_BAJAS_POR_AREA del periodo anterior (desde el cierre del ciclo anterior, o los 12 meses previos en el primer ciclo ⚑). Datos exactos por área, puesto, tipo o causa, sin nombres ni datos de casos. Sin la fuente: «Sin información», editable.
- **Captura:** DNC_OBJETIVOS_PERIODO, DNC_CAMBIOS_PREVISTOS (además de los de las jefaturas), DNC_OBSERVACIONES_EXTERNAS, DNC_INDICADORES_BAJOS (opcionales); necesidades organizacionales (apartado 8).
- **Firma:** no se firma; registra DNC_ELABORA y DNC0_FECHA. Documento interno: no se entrega a la Comisión ni forma parte del expediente para inspección.

### 8.2 DNC-1 · Diagnóstico

- **Disparador:** botón «Generar diagnóstico» en estado En integración (sin Comisión) o tras el resultado de la Comisión (con Comisión).
- **Requisitos para generar:** DNC-0 terminada; discrepancias resueltas; respuestas abiertas clasificadas o marcadas ⚑.
- **Apartados calculados:** carátula (DNC_PERSONAS_TOTAL = personas activas del alcance al envío; DNC_PUESTOS_TOTAL); II (tabla de fuentes con versión: PERFIL_VERSION por puesto en resumen, versión de la matriz, versión del RIT, versión del cuestionario); III (fuentes activas sin datos y su sustituto; DNC_AREAS_SIN_JEFATURA); IV (DNC_CONSULTA_ENVIADAS, DNC_CONSULTA_RESPUESTAS, DNC_CONSULTA_ASISTIDAS); V (texto propuesto por el sistema con la nota de uso del modelo; editable, obligatorio); VI (si existe ciclo anterior aprobado: totales de A y B atendidas, justificadas y pendientes; las pendientes se copian a este ciclo como necesidades con origen «Diagnóstico anterior» ⚑); VII.A a VII.C (necesidades con número exacto de personas, sin nombres); VII.D (con MOD_PRUEBA = Sí); VIII (con Comisión instalada); IX y X; XI.
- **Apéndice «Documentos de referencia» (25/12/2026).** Al final, en página nueva; el renglón de las Bases, solo con Comisión instalada. Entra en la huella de la versión aprobada. Un cambio solo en la lista no pide aprobación nueva y no regenera los diagnósticos aprobados.
- **Firma:** DNC_ELABORA y DNC_APRUEBA, usuarios de RH; pueden ser la misma persona. Firma electrónica o autógrafa sobre el PDF.
- **Efectos al firmarse:** estado Aprobada; DNC_FECHA_CIERRE; DNC_FECHA_SIGUIENTE; las necesidades pasan a planes y programas (§10.2); se abre el seguimiento de necesidades sin atender; la versión del cuestionario y el mapa quedan congelados en el ciclo.

### 8.3 DNC-4 · Resumen para la Comisión y respuesta de la Empresa

- **Disparador:** Comisión Instalada o En renovación y estado En integración. Botón «Entregar a la Comisión».
- **Contenido:** apartados II a VII de la DNC-1 en borrador, con números exactos por puesto y área, sin nombres, sin respuestas ni evaluaciones individuales y sin los datos de los apartados 3 a 5 de la DNC-0 (solo las necesidades resultantes).
- **Entrega:** DNC_COMISION_FECHA_ENTREGA; recibe la coordinación (INTEGRANTE_EMPRESA_CMPCA_1) y la secretaría (INTEGRANTE_TRAB_CMPCA_1). Acceso de solo lectura al resumen para los integrantes vigentes ⚑.
- **Orden del día:** el sistema propone el punto «Revisión del diagnóstico de necesidades de capacitación» en la siguiente sesión ordinaria; si no hay una dentro del plazo, propone una extraordinaria (Nota de Cerebro del 06/12/2026 en la especificación de la Comisión, punto 10).
- **Resultado (DNC_COMISION_RESULTADO):**
  - **Con observaciones:** se liga el F-1; RH captura cada observación (número, texto, representación) y su respuesta con motivo (obligatorio si No atendida o Atendida en parte). Las atendidas modifican el borrador de la DNC-1.
  - **Sin observaciones:** se liga el F-1.
  - **No sesionó:** vencido DNC_COMISION_DIAS sin F-1 ligado, el sistema genera la constancia de entrega oportuna.
- **Firma:** RH y la coordinación.
- **Observaciones tardías:** una observación de la Comisión posterior a la aprobación se registra como evento de la DNC-5.

### 8.4 DNC-5 · Actualización por evento

- **Eventos automáticos:** alta; cambio de puesto; puesto nuevo; nueva versión de perfil; depósito de un RIT nuevo o reformado; nueva política o cambio en el catálogo de Compliance; cambio en la matriz de NOM; observación tardía de la Comisión.
- **Eventos capturados por RH:** cambio de equipo, proceso o tecnología.
- **Cálculo:** alta → necesidades comunes y todos los temas del mapa de su puesto (sin cuestionario, salvo que RH lo envíe); cambio de puesto → temas del nuevo puesto que la persona no tenga cubiertos en el historial; puesto nuevo o perfil nuevo → temas nuevos para sus ocupantes; RIT, política o matriz → el tema para el alcance correspondiente. Prioridad por las reglas de §7.4.
- **Registro e impresión:** cada evento crea registros en el ciclo aprobado vigente. RH imprime un DNC-5 que agrupa los registros no impresos, cuando lo decida o antes de cada sesión ordinaria de la Comisión (el sistema lo propone 5 días hábiles antes ⚑). Impreso con puesto y número exacto de personas, sin nombres.
- **Firma:** DNC_ELABORA (usuario de RH).
- Sin ciclo aprobado, los eventos se acumulan y se cargan al primer ciclo al abrirlo ⚑.

---

## 9. Escenarios de cálculo

| Escenario | Regla |
|---|---|
| Baja durante el ciclo | Su cuestionario queda Excluido; no cuenta en totales ni en necesidades |
| Alta durante la consulta | No recibe DNC-2 salvo que RH la envíe; recibe DNC-5 al aprobarse el ciclo |
| Cambio de puesto durante la consulta | El cuestionario enviado se conserva con el puesto a la fecha de envío; al aprobarse el ciclo, DNC-5 con el nuevo puesto ⚑ |
| Persona en dos centros o con teletrabajo | El centro es CT_DOMICILIO; los temas de teletrabajo se agregan como individuales |
| Sin respuesta | Solo las reglas 1 y 7 y la evaluación de la jefatura generan sus necesidades |
| Línea no contratada | La fuente queda como no disponible o en captura manual; la DNC-1 lo hace constar |

---

## 10. Interfaces

### 10.1 Con la Comisión

Lee: estado, integrantes vigentes (coordinación y secretaría), folios de F-1 y propuestas e inconformidades registradas en los F-1 (apartado VI) desde el ciclo anterior, que se muestran a RH como fuente «Comisión» para convertirlas en necesidades. Entrega: DNC-4 y el punto propuesto del orden del día.

### 10.2 Con planes y programas (salida)

Por cada necesidad aprobada: número, tipo, texto, orígenes, alcance (puesto, área, centro o todos), prioridad, número de personas, plazo sugerido y vínculo a las brechas individuales que la originan. Planes y programas devuelve el vínculo a programa o la justificación (§7.4). La forma de convocar a cada curso se define en planes y programas o en gestión de cursos; este módulo no genera listas de convocatoria.

### 10.3 Con Axia RH

Lee las variables de §2.1 y sus eventos. Entrega, al cerrar cada ciclo, las correcciones al mapa como sugerencia para el perfil de puesto ⚑ (no modifica el perfil).

### 10.4 Con Axia NOMs

Lee la matriz y los datos de §2.2. Entrega la fecha de cierre de la última DNC aprobada y la constancia de la consulta (totales y fechas) como evidencia del numeral 8.2, inciso i), de la NOM-035.

### 10.5 Con Axia Compliance

Lee el catálogo de capacitaciones por política. No lee datos de denuncias.

### 10.6 Cliente con Axia NOMs sin Axia CYA

Aviso en Axia NOMs, con acuse de lectura del usuario y sin bloqueo: la NOM-035, numeral 8.2, inciso i), exige detectar necesidades de capacitación al menos cada dos años y dar a las personas trabajadoras oportunidad de señalar sus necesidades; la Empresa debe cumplirlo por su cuenta o con Axia CYA. Texto final y pantalla: encargo a Axia NOMs.

---

## 11. Accesos, datos personales y archivo

### 11.1 Accesos

| Dato | RH | Jefatura inmediata | Persona | Integrantes de la Comisión | Quien aprueba la DNC |
|---|---|---|---|---|---|
| Cuestionario y respuestas de una persona | Sí | Solo su equipo | Solo las suyas | No | Sí (es RH) |
| Evaluación de jefatura | Sí | La suya | No ⚑ | No | Sí |
| Brechas y necesidades individuales | Sí | Solo su equipo | Solo las suyas | No | Sí |
| DNC-0 | Sí | No | No | No | Sí |
| DNC-1 | Sí | Sí ⚑ (solo lectura) | No | Sí, al aprobarse ⚑ | Sí |
| DNC-4 | Sí | No | No | Sí (vigentes) | Sí |

La función «Integrante de comisión mixta» de Axia Plataforma debe incluir la DNC-4 y la DNC-1 en solo lectura (encargo).

### 11.2 Reglas

- Ningún documento impreso lleva nombres, respuestas ni resultados individuales.
- Las respuestas, evaluaciones y brechas no se usan en los módulos de disciplina, terminación ni evaluación del desempeño: el sistema no las expone a esos módulos ⚑.
- Datos tratados conforme al aviso de privacidad para personas trabajadoras (verificar la finalidad de detección de necesidades y evaluación para capacitación; encargo).

### 11.3 Archivo y expediente para inspección

- Se conservan, sin borrado automático, todos los documentos y registros del ciclo, al menos un año desde su elaboración (NOM-035-STPS-2018, 10.4) y conforme a la tabla transversal de conservación. Cumplido el plazo, se marcan «Conservación cumplida» y RH decide ⚑.
- Botón **«Expediente para inspección»**: índice en PDF con la DNC-1 firmada, la constancia de la consulta (por persona: fecha de notificación y si respondió, sin contenido), la DNC-4 y el F-1 ligado (si hay Comisión) y los DNC-5 del periodo. No incluye la DNC-0, las respuestas, las evaluaciones ni las brechas.

---

## 12. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Empresa sin DNC aprobada contrata Axia CYA | Alerta de primera DNC |
| 2 | Puesto con perfil completo | Mapa con funciones, requisitos (si PERFIL_CAPACITACION es lista), sistemas, riesgos y temas por atributo |
| 3 | Puesto sin perfil, con ACTIVIDADES_PRINCIPALES | Sección A con las actividades |
| 4 | Puesto sin perfil ni lista | Aviso a RH; DNC-3 pide funciones; sin sección A en la DNC-2; DNC-1 III lo hace constar |
| 5 | PUESTO_TIPO_NOM035 = Supervisor | Temas de liderazgo y prevención de la violencia laboral |
| 6 | DNC_CONSULTA_DIAS = 30, envío el 01/03 | Fecha límite 31/03; recordatorio a la mitad del plazo |
| 7 | Persona sin acceso a dispositivo | RH responde con ella; cuenta en DNC_CONSULTA_ASISTIDAS; bitácora con el usuario de RH |
| 8 | RH intenta desactivar la sección G | Bloqueo |
| 9 | RH agrega «¿Tiene alguna enfermedad que limite su trabajo?» | Detecta «enfermedad»; aviso y confirmación; guarda si confirma; bitácora |
| 10 | DNC_REACTIVOS_CONOCIMIENTO = Sí, TOLERANCIA_MIN = 10 | Pregunta con 10 minutos como correcta y dos opciones incorrectas |
| 11 | Pregunta de valores; la persona marca los tres verdaderos y uno falso | Incorrecta; genera necesidad de filosofía (C) |
| 12 | Persona 4 y jefatura 2 en el mismo tema | Marca de revisión; no se genera la DNC-1 hasta que RH decida |
| 13 | 6 de 10 ocupantes de un puesto con dominio 1 o 2 en un sistema | Necesidad del puesto P-n para los 10 |
| 14 | Área con 2 personas, ambas con la misma necesidad | Se muestra el área con 2 personas, sin unirla a otra |
| 15 | Capacitación obligatoria por NOM sin historial; la persona responde «No» en C | Necesidad A |
| 16 | RH intenta bajar una A a B | Bloqueo |
| 17 | Con Comisión; vence DNC_COMISION_DIAS sin F-1 | Constancia de entrega oportuna en la DNC-4; se puede aprobar la DNC-1 |
| 18 | Comisión observa y RH responde «No atendida» sin motivo | Bloqueo hasta capturar el motivo |
| 19 | DNC-1 firmada por el mismo usuario que la elaboró | Permitido |
| 20 | Alta después de aprobada la DNC | Registro DNC-5 con necesidades comunes y del puesto |
| 21 | Depósito de un RIT reformado | DNC-5 con necesidad común del RIT |
| 22 | Necesidad B sin programa ni justificación a 90 días ⚑ de aprobada la DNC | Aparece en el tablero de necesidades sin atender |
| 23 | Expediente para inspección | Incluye DNC-1, constancia de la consulta sin contenido, DNC-4, F-1 y DNC-5; no incluye DNC-0 ni respuestas |
| 24 | Cualquier documento impreso | Sin nombres de personas en necesidades; sin marcas; Arial 12; carta; cuerpo justificado; sin AEXIS ni AXIA |
| 25 | Cliente con Axia NOMs sin Axia CYA | Aviso con acuse en Axia NOMs; ningún documento de este módulo |
| 26 | DNC-1 de una empresa sin Comisión | Apéndice en página nueva, sin el renglón de las Bases |

---

## 13. Pendientes que afectan la programación

1. **PERFIL_CAPACITACION:** confirmar con Axia RH si es texto o lista (§4.1, punto 2). Con texto, el desglose es manual.
2. **Encargos a Axia RH:** filosofía empresarial (EMPRESA_MISION, EMPRESA_VISION, EMPRESA_VALORES o los nombres que decida); versión vigente y fecha de depósito del RIT; forma de solicitar permisos; medidas disciplinarias por área, puesto y tipo de falta, con la correspondencia tipo de falta ↔ tema del RIT; bajas por área, puesto y causa; dato de teletrabajo o trabajo híbrido de la persona.
3. **Encargos a Axia NOMs:** matriz por puesto o centro con periodicidad; incidentes por área, puesto y tipo; resultados de la NOM-035 por área; aviso de §10.6.
4. **Encargo a Axia Compliance:** catálogo de capacitaciones por política con destinatarios, periodicidad, marca de obligación legal y preguntas de comprobación.
5. **Encargos a Axia Plataforma:** tipos DNC0, DNC1, DNC4 y DNC5 en DOC_FOLIO; formularios DNC-2 y DNC-3 dentro del sistema con notificación y aviso por correo; respuesta asistida; lista de palabras de temas sensibles; banco de valores y de opciones incorrectas; DNC-1 en FIRMA_EMPRESA_DOC; función «Integrante de comisión mixta» con la DNC-4 y la DNC-1 en solo lectura; alta de las variables DNC_ en el diccionario único.
6. **Módulos futuros:** historial de cursos (gestión de cursos) y fecha de inicio del plan y programas de capacitación inicial (planes y programas). Mientras no existan, aplican los sustitutos de §2.2 y §7.1.
7. **Reglas ⚑:** requieren confirmación del Cerebro o del programador. Ninguna cambia el texto que se imprime.

---

## 14. Impacto en el sistema

Variables nuevas que define esta especificación (las del modelo están en su apartado «Impacto en el sistema» y no se repiten):

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| DNC_ESTADO | Calculada (ciclo) | Abierta · Análisis organizacional · En consulta · En integración · En revisión de la Comisión · Aprobada · Vencida | §1.1 | Flujo y alertas |
| DNC_VERSION_CUESTIONARIO | Evento (ciclo) | Número de versión | La vigente al enviar | DNC-1, apartado II; trazabilidad |
| DNC_BANCO_VALORES | Configuración propia de Axia CYA | Lista | Sin coincidencias con EMPRESA_VALORES | Pregunta de valores (sección F) |
| DNC_CUESTIONARIO_ESTADO | Evento (por persona) | Pendiente · Respondido · Sin respuesta · Excluido | §5.5 | Totales del apartado IV |
| DNC_NECESIDAD_ESTADO | Evento (por necesidad) | Pendiente · Programada · Justificada | Justificación obligatoria con Justificada | Tablero de necesidades sin atender; DNC-1 VI del ciclo siguiente |
| DNC_TEMA_OBLIGATORIO | Atributo del tema del mapa | Sí/No | Sí para temas de la matriz de NOM o de ley | Regla 1 de §7.1; no se desactiva |
