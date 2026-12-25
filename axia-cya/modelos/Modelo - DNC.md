# Modelo - Diagnóstico de necesidades de capacitación (DNC)

Línea: Axia CYA (módulo 3, DNC). Versión 2.1 del 25/12/2026: agrega a la DNC-1 el apéndice «Documentos de referencia» (encargo CYA-23; registro, K21), **aprobado por el usuario el 25/12/2026**; el texto del diagnóstico no cambia y no hay variables nuevas. Versión 2 del 06/12/2026: sustituye el borrador del mismo día. Incorpora R1 a R4 (tres niveles de análisis, cuestionario por secciones, preguntas de conocimiento, datos de otras líneas) y los módulos de preguntas de RH. Ajustes del 06/12/2026 por comentarios del usuario: plazo de la consulta en días naturales (15 o 30); envío solo por el software (usuario del sistema y correo), sin formato en papel; prioridad A para políticas que deriven de una obligación legal; evaluaciones registradas como fuente; teletrabajo según la matriz de Axia NOMs; cuestionario personalizable por empresa, con comprobación de valores en la sección F; datos exactos por área y puesto, sin agrupar áreas pequeñas; sin datos de denuncias; valores técnicos confirmados; detalles técnicos decididos por el usuario. **Cerrado: aprobado por el usuario en revisión final el 06/12/2026.** Decisiones en «Corte - DNC».

Convenciones: variables en MAYÚSCULAS_CON_GUION_BAJO y, dentro del texto, entre llaves dobles: {{VARIABLE}}. Texto condicional: [SI condición] … [FIN SI]. Las marcas nunca se imprimen. «la Empresa»; «las personas trabajadoras» en los documentos colectivos y «la Persona Trabajadora» en los individuales. Los documentos que recibe el cliente no llevan marca del sistema. Arial 12. Cuerpo del texto justificado; títulos, subtítulos, tablas y bloques de firma conservan su alineación. ⚑ = regla o valor por confirmar.

---

## 0. Notas para el sistema (no se imprimen)

### 0.1 Fundamento, activación y documentos

**Fundamento.** La DNC no tiene formato oficial. La exige la NOM-035-STPS-2018, numeral 8.2, inciso i), a todo centro de trabajo: analizar la relación entre la capacitación y las tareas (subinciso 1), dar a las personas trabajadoras oportunidad de señalar sus necesidades (subinciso 2) y detectar necesidades al menos cada dos años e integrar el resultado en el programa (subinciso 3). Además acredita que los planes y programas toman en cuenta las necesidades de todos los puestos y niveles (Acuerdo STPS de 14/06/2013, art. 10, fr. I).

**Activación.** Todo cliente con Axia CYA, con o sin Comisión. Sin Axia CYA, Axia NOMs muestra el aviso del encargo correspondiente.

**Tres niveles de análisis (R1).**
1. **Organización (DNC-0):** qué necesita la Empresa como conjunto, por sus objetivos, cambios, incidentes, conducta y rotación.
2. **Puesto (mapa del puesto, 0.3):** qué exige cada puesto.
3. **Persona (DNC-2 y DNC-3, 0.5):** la brecha entre lo que exige el puesto y lo que domina cada persona.

**Documentos.**

| Núm. | Documento | Se genera | Lo ven | Firma |
| --- | --- | --- | --- | --- |
| DNC-0 | Análisis organizacional | Al abrir cada ciclo | RH y quien apruebe la DNC; documento interno | Elabora RH |
| DNC-1 | Diagnóstico de necesidades de capacitación | Al cerrar cada ciclo | RH; Comisión (resumen); autoridad | Elabora y aprueba RH por la Empresa (puede ser la misma persona) |
| DNC-2 | Cuestionario a la Persona Trabajadora | Al abrir cada ciclo, uno por persona | La persona, RH y su jefatura inmediata | Respuesta en el sistema |
| DNC-3 | Evaluación de jefatura | Al abrir cada ciclo, uno por jefatura | RH y la jefatura | Confirmación en el sistema |
| DNC-4 | Resumen para la Comisión y respuesta de la Empresa | [SI existe Comisión instalada] | Comisión y RH | RH; coordinación recibe |
| DNC-5 | Actualización por evento | Entre ciclos | RH; Comisión en su siguiente sesión | RH |

### 0.2 Ciclo

1. **Apertura.** RH abre el ciclo (DNC_FECHA_INICIO). El sistema genera la DNC-0 precargada, arma el mapa de cada puesto (0.3) y prepara la DNC-2 de cada persona y la DNC-3 de cada jefatura.
2. **Análisis organizacional.** RH completa la DNC-0. Sus necesidades se suman como comunes o por área.
3. **Consulta y evaluación.** Envío de la DNC-2 y la DNC-3 por el sistema (0.4, «Envío y evidencia»). Plazo de {{DNC_CONSULTA_DIAS}} días naturales; recordatorio a la mitad del plazo. La falta de respuesta no detiene el ciclo.
4. **Integración.** El sistema calcula las brechas (0.5) y propone necesidades con origen y prioridad. RH revisa las discrepancias marcadas, ajusta prioridades (0.6) y genera el borrador de la DNC-1.
5. **Comisión** [SI existe Comisión instalada]. DNC-4 con el resumen por puesto; {{DNC_COMISION_DIAS}} días hábiles para observaciones en F-1; respuesta de la Empresa a cada una. Sin sesión en plazo, constancia de entrega oportuna.
6. **Aprobación.** La Empresa firma la DNC-1 (DNC_FECHA_CIERRE). Las necesidades pasan a planes y programas con origen y prioridad.
7. **Siguiente ciclo.** DNC_FECHA_SIGUIENTE = la que ocurra primero entre DNC_FECHA_CIERRE + DNC_PERIODICIDAD_MESES y el inicio del siguiente plan. Alerta {{DNC_ALERTA_DIAS}} días naturales antes, semanal hasta que se abra el ciclo. Primera DNC: alerta ligada al plazo del DC-2 que calcule planes y programas (se define en ese módulo).

**Estados:** Abierta → Análisis organizacional → En consulta → En integración → En revisión de la Comisión (si existe) → Aprobada → Vencida. Una sola DNC abierta por empresa. Una DNC aprobada no se edita: los cambios van por DNC-5.

### 0.3 Mapa del puesto

Para cada puesto, el sistema arma la lista de temas que el puesto exige. Cada tema guarda su fuente. Ninguna fuente es indispensable; si falta, el mapa se arma con las demás y la DNC-1 lo hace constar.

| Bloque | Se arma con | Si no existe |
| --- | --- | --- |
| Funciones | Un tema por cada elemento de PERFIL_FUNCIONES y PERFIL_CONEXAS | ACTIVIDADES_PRINCIPALES del puesto; si tampoco existe, la jefatura captura las funciones en la DNC-3 |
| Requisitos | PERFIL_REQUISITOS y PERFIL_CAPACITACION (si es lista, un tema por elemento; si es texto, RH lo desglosa) | Se omite y se hace constar |
| Sistemas, equipo y herramientas | PUESTO_SISTEMAS, más lo que capture la jefatura | Captura de la jefatura |
| Seguridad y salud | PERFIL_RIESGOS y la capacitación que exige la matriz de Axia NOMs para el puesto o centro | Captura de RH |
| Temas por atributo del puesto | NIVEL_ACCESO_INFO = Calificado → confidencialidad y protección de la información · PUESTO_PI con filas → propiedad intelectual · PUESTO_CRITICO_SEGURIDAD = Sí → procedimientos críticos del puesto · PUESTO_TIPO_NOM035 = Supervisor o Gerente → liderazgo, gestión de equipos y prevención de la violencia laboral · teletrabajo o trabajo híbrido → los temas que indique la matriz de Axia NOMs | — |
| Comunes a todos los puestos | RIT vigente (0.4, sección D), políticas de Axia Compliance aplicables al puesto o rol, filosofía empresarial | Captura de RH; filosofía sin datos se omite y se hace constar |
| Módulos de RH | Módulos activos para el puesto, área o centro (0.4, sección J) | — |

Aviso no bloqueante al abrir el ciclo si un puesto no tiene perfil ni lista de actividades: «El puesto {{PUESTO}} no tiene perfil ni lista de actividades. Sus funciones las capturará la jefatura en la evaluación. Complete el perfil en el organigrama para fortalecer el diagnóstico.»

### 0.4 Cuestionario de la Persona Trabajadora (DNC-2): secciones y reglas (R2, R3)

El cuestionario se arma por persona con el mapa de su puesto. Cada sección aparece solo si tiene temas.

**Escalas.**
- **Dominio** (secciones A, B y C): 1 No la conozco · 2 La hago con apoyo · 3 La hago sin apoyo · 4 Podría enseñarla. Cada tema agrega la casilla «Necesito capacitación en esto».
- **Conocimiento** (secciones D, E y F): Lo conozco bien · Tengo dudas · No lo conozco.

**Secciones.**
- **A. Funciones del puesto.** Un tema por función (bloque Funciones y Requisitos).
- **B. Sistemas, equipo y herramientas.**
- **C. Seguridad y salud.** Un tema por riesgo o capacitación obligatoria. Si el historial de cursos no registra la capacitación obligatoria vigente, pregunta además: «¿Recibió capacitación sobre este tema? ¿Cuándo, aproximadamente?» Si el historial la registra vigente, no pregunta.
- **D. Reglas de trabajo.** Temas fijos, con la información del RIT vigente: solicitud de permisos; registro de asistencia y aclaraciones del registro; tolerancia y retardos; aclaraciones de nómina; vacaciones y su solicitud; procedimiento disciplinario y derecho a ser escuchado; canal de denuncias. RH puede agregar temas del RIT.
- **E. Políticas.** Un tema por política de Axia Compliance aplicable al puesto o rol, o capturada por RH.
- **F. Filosofía empresarial.** Si conoce la misión, la visión y los valores, y una pregunta abierta: «¿Cómo se relacionan con su trabajo diario?»
- **G. Capacitación y tareas** (acredita el subinciso 1 del 8.2 i)). Tres preguntas fijas: si la capacitación recibida le sirve para sus tareas (Sí, completamente · En parte · No · No he recibido capacitación); si recibió capacitación la última vez que cambiaron sus tareas, equipo o procedimientos (Sí · No · No han cambiado); qué le faltó.
- **H. Desarrollo.** Funciones o puestos que le interesaría desempeñar; modalidad que prefiere (Presencial · En línea · Mixta · Indistinto).
- **I. Propuestas.** Pregunta abierta.
- **J. Módulos de RH.** Los que estén activos para su puesto, área o centro.

**Preguntas de conocimiento (R3)** [SI DNC_REACTIVOS_CONOCIMIENTO = Sí]. En las secciones D, E y F, una pregunta de opción múltiple por tema. En la sección D el sistema toma la respuesta correcta de la configuración vigente del RIT, por ejemplo: minutos de tolerancia (TOLERANCIA_MIN), número de retardos que constituyen falta (RETARDOS_FALTA_GRAVE), plazo para aclarar el registro de asistencia (DIAS_ACLARACION_REGISTRO), plazo para aclarar la nómina (DIAS_ACLARACION_NOMINA), canal de denuncias (CANAL_DENUNCIAS) y forma de solicitar permisos (configuración del módulo de permisos de Axia RH, por encargo). En la sección E, las preguntas las proporciona el catálogo de Axia Compliance o las captura RH. En la sección F, si EMPRESA_VALORES tiene datos, el sistema pide seleccionar los valores de la Empresa en una lista que mezcla los registrados con otros que no lo son (el sistema los propone de un banco propio y RH puede cambiarlos); si EMPRESA_MISION tiene datos, puede pedir identificar la misión entre varias opciones que captura RH. Una respuesta incorrecta genera la necesidad igual que «No lo conozco». El resultado no es evaluación ni se usa para fines disciplinarios; la capacitación que se imparta después es la que acredita el conocimiento de la regla.

**Módulos de preguntas de RH (sección J).**
- RH puede crear módulos propios en la configuración de Axia CYA (DNC_MODULOS_RH) y reutilizarlos en cada ciclo: nombre, preguntas, tipo de respuesta (escala de dominio · escala de conocimiento · opción múltiple con respuesta correcta · Sí/No · abierta), destinatarios (todos · áreas · puestos · centros) y estado (activo o inactivo).
- Cada pregunta de un módulo indica qué respuesta genera una necesidad (por ejemplo, dominio 1 o 2, «No lo conozco», respuesta incorrecta). Las abiertas solo las clasifica RH.
- Las necesidades que generen guardan el origen «Módulo de RH: {{nombre}}», con prioridad C por omisión, que RH puede subir.
- Al guardar un módulo, aviso no bloqueante: «Las preguntas deben referirse a la capacitación. No incluya preguntas sobre salud, religión, opiniones políticas, afiliación sindical, vida privada u otros datos personales sensibles.» El sistema busca palabras clave de esos temas (por ejemplo: salud, enfermedad, embarazo, religión, partido, sindicato, pareja, vida privada) y, si las detecta, pide a RH confirmar antes de guardar; no bloquea. La lista de palabras la administra la plataforma.
- Un módulo modificado durante un ciclo abierto aplica al siguiente ciclo, salvo que RH lo reenvíe.

**Personalización del cuestionario (decisión del usuario, 06/12/2026).** Las secciones y preguntas de este modelo son la base; cada empresa adapta el cuestionario a su operación, y esta regla prevalece sobre la redacción base.
- RH puede, en la configuración de Axia CYA (DNC_CUESTIONARIO_PERSONALIZADO), editar la redacción de cualquier pregunta, agregar preguntas a cualquier sección, desactivar preguntas o secciones y cambiar el tipo de respuesta, para toda la empresa o por puesto, área o centro.
- Límites: (1) no se puede desactivar la sección G ni dejar a una persona sin cuestionario, porque acreditan los subincisos 1) y 2) del numeral 8.2, inciso i), de la NOM-035; (2) los temas de las secciones A, B y C salen del mapa del puesto, así que se cambian en el mapa (organigrama o DNC-3), no en el cuestionario; (3) toda pregunta agregada indica qué respuesta genera una necesidad y pasa por el aviso de datos sensibles, igual que los módulos de RH.
- Cada cambio genera una nueva versión del cuestionario. La DNC-1 de cada ciclo registra qué versión se usó; un cambio durante un ciclo abierto aplica al siguiente, salvo que RH reenvíe el cuestionario.

**Duración.** Si el cuestionario de una persona supera {{DNC_MAX_PREGUNTAS}} preguntas, aviso a RH al abrir el ciclo para que desactive módulos o agrupe temas. No bloquea.

**Envío y evidencia (decisión del usuario, 06/12/2026).** Solo por el software. La persona recibe la notificación en su usuario del sistema y un aviso en su correo (TRAB_EMAIL) que la dirige a su usuario; responde dentro del sistema. No hay formato en papel. Si una persona no tiene acceso a un dispositivo, RH puede abrir su cuestionario en el sistema para que lo responda con apoyo (respuesta asistida); el sistema registra quién asistió y cuándo. El sistema registra por persona la fecha y hora de la notificación, de apertura y de respuesta. La persona puede corregir su respuesta hasta la fecha límite. La DNC-3 se notifica y se responde por el mismo medio.

### 0.5 Evaluación de jefatura y cálculo de brechas

**DNC-3.** La jefatura evalúa a cada persona de su equipo con la escala de dominio en los temas de las secciones A, B y C. Con más de {{DNC_EQUIPO_GRANDE}} personas, puede evaluar por puesto y marcar solo a quienes se apartan de la evaluación del grupo. Además confirma o corrige el mapa de cada puesto a su cargo y captura los cambios previstos de su área.

**Reglas de necesidad (por persona y tema).**
1. Capacitación obligatoria por ley o NOM sin registro vigente en el historial → necesidad A, sin importar las respuestas.
2. Dominio 1 o 2 en la DNC-2 o en la DNC-3, o casilla «Necesito capacitación en esto» → necesidad individual.
3. «Tengo dudas», «No lo conozco» o respuesta incorrecta (secciones D, E y módulos) → necesidad individual.
4. Diferencia de {{DNC_DISCREPANCIA_NIVELES}} niveles o más entre la persona y la jefatura en un mismo tema → marca de revisión. RH decide si hay necesidad y el sistema guarda la decisión.
5. Si la misma necesidad la tienen al menos el {{DNC_UMBRAL_PUESTO_PCT}} % de las personas de un puesto, se convierte en necesidad del puesto.
6. Si la tienen al menos ese porcentaje en toda la plantilla del alcance, se convierte en necesidad común.
7. Evaluaciones: solo si la Empresa las registra en el sistema, ligadas a un tema del mapa del puesto. Un resultado por debajo del nivel esperado que fije la Empresa en ese tema → necesidad individual, con origen «Evaluación». Sin evaluaciones registradas, la regla no se aplica y no se hace constar.

**Exactitud (decisión del usuario, 06/12/2026).** Los datos no se agrupan: cada área y cada puesto se muestran por separado, aunque tengan pocas personas, con totales exactos.

### 0.6 Prioridad y necesidades sin atender

- **A:** capacitación que exige la ley o una NOM; capacitación inicial; capacitación que exige una política cuando la política derive de una obligación legal que imponga capacitar.
- **B:** funciones, requisitos y sistemas del puesto; cambios de puesto, equipo, proceso o tecnología; RIT; las demás políticas; necesidades organizacionales de seguridad, conducta o cumplimiento.
- **C:** filosofía empresarial, desarrollo, productividad, preferencias y módulos de RH.

RH puede subir una prioridad, no bajar una A. El sistema registra quién la cambió y cuándo. El catálogo de Axia Compliance indica qué políticas derivan de una obligación legal que imponga capacitar; si la política la captura RH, RH lo indica.

**Necesidades sin atender.** Toda necesidad A o B debe terminar en el plan y programas o quedar con una justificación registrada (por ejemplo: la persona dejó el puesto; se atendió con otro curso; se programa en la siguiente etapa). El tablero de RH muestra el indicador «Necesidades sin atender» por prioridad, puesto y antigüedad. Al abrir el siguiente ciclo, la DNC-1 informa cómo se atendieron las necesidades A y B del diagnóstico anterior.

### 0.7 Datos personales, acceso y expediente

- Respuestas individuales, evaluaciones de jefatura y brechas: RH, la jefatura inmediata (solo de su equipo) y la propia persona.
- DNC-0: interno, para RH y quien apruebe la DNC. Sus datos de otras líneas llegan exactos por área, puesto, tipo o causa, sin nombres ni datos de casos.
- La Comisión recibe el resumen por puesto con números exactos y sin nombres (DNC-4) y las necesidades resultantes de la DNC-0, no sus datos de conducta o incidentes, que corresponden a materias excluidas de la Comisión (Base 2). Sus integrantes guardan confidencialidad (Base 18).
- Ningún documento impreso lleva nombres, respuestas ni resultados individuales.
- Las respuestas no son evaluación del desempeño ni se usan para medidas disciplinarias o para decidir la terminación de la relación.
- **Expediente para inspección:** DNC-1 firmada; constancia de la consulta (por persona: fecha de notificación y si respondió, sin el contenido de las respuestas); DNC-4 y F-1 de la sesión, si hay Comisión; DNC-5 del periodo. La DNC-0, las respuestas y las evaluaciones no forman parte del expediente.
- Conservación: tabla transversal de conservación; como mínimo un año desde su elaboración (NOM-035-STPS-2018, numeral 10.4). Sin borrado automático.

### 0.8 Escenarios

- **Persona sin acceso a un dispositivo:** respuesta asistida por RH dentro del sistema (0.4).
- **Incapacidad, vacaciones o permiso durante la consulta:** se le notifica igual; RH puede reabrir su cuestionario hasta el cierre de la integración.
- **Baja durante el ciclo:** su cuestionario se conserva y se excluye de los totales.
- **Alta durante el ciclo o después de aprobada la DNC:** recibe por DNC-5 las necesidades comunes y las de su puesto; su DNC-2 llega en el siguiente ciclo, salvo que RH la envíe antes.
- **Cambio de puesto:** DNC-5 con los temas del mapa del nuevo puesto que la persona no tenga cubiertos.
- **Jefatura que no responde:** el cálculo usa solo la DNC-2, el historial y, en su caso, las evaluaciones; la DNC-1 hace constar las áreas sin evaluación de jefatura.
- **Jefatura vacante:** evalúa la jefatura del nivel superior (DIRECTOR_AREA) o RH.
- **Comisión sin quórum o sin sesionar en plazo:** constancia de entrega oportuna; la DNC se aprueba.
- **Desacuerdo con la Comisión:** la DNC es acto de la Empresa; cada observación queda respondida con motivo. La falta de acuerdo no suspende la obligación de capacitar (Base 13).
- **Línea no contratada** (Axia NOMs o Axia Compliance): sus fuentes se capturan a mano o se omiten y se hace constar.
- **DNC vencida:** alerta semanal; el expediente muestra la fecha de la última DNC aprobada.

---

## DNC-0. Análisis organizacional

**ANÁLISIS ORGANIZACIONAL PARA EL DIAGNÓSTICO DE NECESIDADES DE CAPACITACIÓN**

{{PATRON_RAZON_SOCIAL}} · Folio: {{DOC_FOLIO}} · Ciclo: {{DNC_FECHA_INICIO}} a {{DNC_FECHA_SIGUIENTE}} · Documento interno

**1. Filosofía y objetivos.** Misión: {{EMPRESA_MISION}}. Visión: {{EMPRESA_VISION}}. Valores: {{EMPRESA_VALORES}}. Objetivos de la Empresa para el periodo que requieren capacitación: {{DNC_OBJETIVOS_PERIODO}}.

**2. Cambios previstos.** Procesos, tecnología, equipos, sistemas, puestos nuevos, centros nuevos o reorganizaciones previstos en el periodo, por área: {{DNC_CAMBIOS_PREVISTOS}} (incluye los que capturen las jefaturas en la DNC-3).

**3. Seguridad y salud.** Incidentes y accidentes de trabajo del periodo anterior, por área, puesto y tipo: {{DNC_INCIDENTES_POR_AREA}}. Resultados de la evaluación de factores de riesgo psicosocial y del entorno organizacional, por área, en lo que se relacione con capacitación: {{DNC_NOM035_POR_AREA}}.

**4. Conducta.** Medidas disciplinarias del periodo anterior por área, puesto y tipo de falta: {{DNC_FALTAS_POR_AREA}}.

**5. Rotación.** Bajas del periodo anterior por área, puesto y causa: {{DNC_BAJAS_POR_AREA}}.

**6. Inspecciones, auditorías y observaciones externas.** {{DNC_OBSERVACIONES_EXTERNAS}}

**7. Desempeño.** Puestos o áreas con indicadores por debajo de lo esperado (PERFIL_INDICADORES), según la información de la Empresa: {{DNC_INDICADORES_BAJOS}}.

**8. Necesidades organizacionales detectadas.**

| Núm. | Necesidad | Origen (apartado) | Alcance (todos, áreas o puestos) | Personas | Prioridad |
| --- | --- | --- | --- | --- | --- |
| O-{{N}} | {{NECESIDAD}} | {{ORIGEN}} | {{ALCANCE}} | {{PERSONAS}} | {{PRIORIDAD}} |

Elaboró: {{DNC_ELABORA}} · Fecha: {{DNC0_FECHA}}

> Notas de uso (no se imprimen): (1) Los apartados 3 a 5 se precargan con datos de Axia NOMs y Axia RH, exactos por área, puesto, tipo o causa y sin nombres; sin la línea correspondiente, RH los captura o los deja vacíos con la leyenda «Sin información». (2) El sistema sugiere necesidades y su alcance exacto: un tipo de falta frecuente en un puesto sugiere capacitación sobre la regla correspondiente del RIT para ese puesto; un tipo de incidente frecuente, sobre el riesgo y su prevención. RH decide. (3) Los apartados 1, 2, 6 y 7 los captura RH; los objetivos y cambios pueden quedar vacíos.

---

## DNC-1. Diagnóstico de necesidades de capacitación

**DIAGNÓSTICO DE NECESIDADES DE CAPACITACIÓN Y ADIESTRAMIENTO DE {{PATRON_RAZON_SOCIAL}}**

Folio: {{DOC_FOLIO}} · Periodo que cubre: del {{DNC_FECHA_INICIO}} al {{DNC_FECHA_SIGUIENTE}}

**Carátula**

| Dato | Valor |
| --- | --- |
| Razón social | {{PATRON_RAZON_SOCIAL}} |
| RFC | {{PATRON_RFC}} |
| Centros de trabajo comprendidos | {{CENTRO_NOMBRE}} (una fila por centro de DNC_CENTROS) |
| Personas trabajadoras comprendidas | {{DNC_PERSONAS_TOTAL}} |
| Puestos comprendidos | {{DNC_PUESTOS_TOTAL}} |
| Plan y programas que alimenta | {{DNC_PLAN_DESTINO}} |

**I. Objeto.** Este diagnóstico identifica las necesidades de capacitación y adiestramiento de todos los puestos y niveles de los centros señalados en la carátula, para integrarlas en el plan y programas de capacitación de la Empresa. Se elabora en cumplimiento de la NOM-035-STPS-2018, numeral 8.2, inciso i), y para los efectos del artículo 10, fracción I, del Acuerdo por el que se dan a conocer los criterios administrativos, requisitos y formatos para realizar los trámites y solicitar los servicios en materia de capacitación, adiestramiento y productividad de los trabajadores (DOF 14/06/2013).

**II. Método.** El diagnóstico se integró del {{DNC_FECHA_INICIO}} al {{DNC_FECHA_INTEGRACION}} en tres niveles: (a) un análisis organizacional de los objetivos, cambios previstos, seguridad y salud, conducta, cumplimiento y rotación de la Empresa; (b) un análisis de lo que exige cada puesto, a partir de sus funciones, requisitos, sistemas, riesgos y la capacitación obligatoria que le aplica; y (c) un análisis por persona, que compara lo que exige su puesto con el dominio que declaró la propia persona, la evaluación de su jefatura inmediata y la capacitación registrada. Se usaron las fuentes siguientes:

| Fuente | Información utilizada | Fecha o versión |
| --- | --- | --- |
| {{DNC_FUENTE_N}} | {{DNC_FUENTE_DETALLE_N}} | {{DNC_FUENTE_VERSION_N}} |

**III. Fuentes no disponibles.** [SI DNC_FUENTES_NO_DISPONIBLES con filas] Las fuentes siguientes no contaban con información; las necesidades correspondientes se detectaron por los medios que se indican:

| Fuente | Puestos o materias afectados | Medio sustituto |
| --- | --- | --- |
| {{DNC_FUENTE_FALTANTE_N}} | {{DNC_FUENTE_FALTANTE_ALCANCE_N}} | {{DNC_FUENTE_SUSTITUTO_N}} |
[FIN SI] [SI DNC_FUENTES_NO_DISPONIBLES sin filas] Todas las fuentes previstas contaron con información. [FIN SI] [SI DNC_AREAS_SIN_JEFATURA con filas] Las áreas siguientes no contaron con evaluación de jefatura: {{DNC_AREAS_SIN_JEFATURA}}. [FIN SI]

**IV. Consulta a las personas trabajadoras.** El {{DNC_CONSULTA_FECHA_ENVIO}} se dio a cada persona trabajadora de los centros comprendidos la oportunidad de señalar sus necesidades de capacitación conforme a sus actividades, mediante un cuestionario elaborado con las funciones, sistemas y riesgos de su puesto, notificado en su usuario del sistema y por correo electrónico, con plazo para responder hasta el {{DNC_CONSULTA_FECHA_LIMITE}}.

| Concepto | Número |
| --- | --- |
| Cuestionarios notificados | {{DNC_CONSULTA_ENVIADAS}} |
| Respondidos | {{DNC_CONSULTA_RESPUESTAS}} |
| De ellos, con asistencia de Recursos Humanos | {{DNC_CONSULTA_ASISTIDAS}} |

La constancia de notificación por persona se conserva en el sistema. Las respuestas individuales no se imprimen en este documento.

**V. Relación entre la capacitación y las tareas.** {{DNC_ANALISIS_TAREAS}}

> Nota de uso (no se imprime): el sistema propone un texto con (a) los resultados por área y puesto de las tres preguntas de la sección G del cuestionario; (b) los temas del mapa de puesto con dominio 1 o 2 más frecuentes; (c) los puestos con capacitación obligatoria sin registro vigente. RH lo revisa y completa. Este apartado acredita el subinciso 1) del numeral 8.2, inciso i).

**VI. Atención de las necesidades del diagnóstico anterior.** [SI existe DNC anterior aprobada] De las {{DNC_ANT_AB_TOTAL}} necesidades de prioridad A y B del diagnóstico {{DNC_ANT_FOLIO}}: atendidas, {{DNC_ANT_ATENDIDAS}}; justificadas, {{DNC_ANT_JUSTIFICADAS}}; pendientes que se trasladan a este diagnóstico, {{DNC_ANT_PENDIENTES}}. [FIN SI] [SI no existe DNC anterior] Este es el primer diagnóstico de la Empresa en el sistema. [FIN SI]

**VII. Necesidades detectadas.**

**A. Necesidades organizacionales y comunes a todos los puestos**

| Núm. | Necesidad | Origen | Alcance | Prioridad | Personas | Plazo sugerido |
| --- | --- | --- | --- | --- | --- | --- |
| C-{{N}} | {{NECESIDAD}} | {{ORIGEN}} | {{ALCANCE}} | {{PRIORIDAD}} | {{PERSONAS}} | {{PLAZO}} |

**B. Necesidades por puesto**

| Núm. | Puesto | Área | Necesidad | Origen | Prioridad | Personas | Plazo sugerido |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P-{{N}} | {{PUESTO}} | {{AREA}} | {{NECESIDAD}} | {{ORIGEN}} | {{PRIORIDAD}} | {{PERSONAS}} | {{PLAZO}} |

**C. Necesidades individuales.** Por tema y puesto, con el número exacto de personas:

| Tema | Puesto | Área | Personas | Origen | Prioridad |
| --- | --- | --- | --- | --- | --- |
| {{TEMA}} | {{PUESTO}} | {{AREA}} | {{PERSONAS}} | {{ORIGEN}} | {{PRIORIDAD}} |
[SI MOD_PRUEBA = Sí]
**D. Capacitación inicial.** Puestos que se usan con capacitación inicial y cuentan con programa vigente: {{DNC_PUESTOS_CAPINICIAL_CON_PROGRAMA}}. [SI DNC_PUESTOS_CAPINICIAL_SIN_PROGRAMA con filas] Sin programa: {{DNC_PUESTOS_CAPINICIAL_SIN_PROGRAMA}}; la Empresa lo elaborará antes de contratar a alguien en capacitación inicial en esos puestos. [FIN SI]
[FIN SI]

Origen: Organización, NOM, Perfil, Actividades, Sistemas, Atributo del puesto, RIT, Política, Filosofía, Evento, Persona, Jefatura, Evaluación, Historial, Comisión o Módulo de RH. Prioridad: A, exigida por la ley, una NOM o una política que derive de una obligación legal, o capacitación inicial; B, necesaria para el puesto, derivada de un cambio, del RIT, de una política o del análisis organizacional; C, desarrollo, productividad u otros temas.

[SI existe Comisión instalada]
**VIII. Participación de la Comisión Mixta de Capacitación, Adiestramiento y Productividad.** Conforme a la Base 3, numeral 1, de sus Bases de Funcionamiento, el resumen de este diagnóstico se entregó a la Comisión el {{DNC_COMISION_FECHA_ENTREGA}}. [SI DNC_COMISION_RESULTADO = Con observaciones] La Comisión formuló observaciones en la sesión {{DNC_COMISION_SESION}}; la respuesta de la Empresa a cada una consta en el formato DNC-4, que forma parte de este diagnóstico. [FIN SI] [SI DNC_COMISION_RESULTADO = Sin observaciones] La Comisión revisó el resumen en la sesión {{DNC_COMISION_SESION}} sin formular observaciones. [FIN SI] [SI DNC_COMISION_RESULTADO = No sesionó] La Comisión no formuló observaciones dentro del plazo de {{DNC_COMISION_DIAS}} días hábiles; la constancia de entrega oportuna consta en el formato DNC-4. [FIN SI]
[FIN SI]

**IX. Integración al plan y programas.** Las necesidades de este diagnóstico, con su origen y prioridad, se integran al plan y programas de capacitación que se formulen [SI existe Comisión instalada] de común acuerdo con la Comisión [FIN SI] para el periodo {{DNC_PLAN_DESTINO}}. Las de prioridad A se programan en la primera etapa del plan, salvo que su norma de origen fije otro plazo. Las de prioridad A y B que no se programen quedan con justificación registrada.

**X. Actualización.** Las necesidades que surjan durante el periodo por altas, cambios de puesto, puestos nuevos, cambios de equipo, proceso o tecnología, o reformas al Reglamento Interior de Trabajo o a las políticas de la Empresa, se incorporan mediante el formato DNC-5 sin necesidad de un nuevo diagnóstico. El siguiente diagnóstico se elaborará a más tardar el {{DNC_FECHA_SIGUIENTE}}.

**XI. Datos personales.** Las respuestas individuales y las evaluaciones que sirvieron para este diagnóstico se tratan conforme al aviso de privacidad para personas trabajadoras, solo para fines de capacitación. No constituyen evaluación del desempeño ni se usan para fines disciplinarios.

{{CENTRO_MUNICIPIO_ESTADO}}, a {{DNC_FECHA_CIERRE}}.

| | Nombre | Puesto | Firma |
| --- | --- | --- | --- |
| Elaboró | {{DNC_ELABORA}} | {{PUESTO_DNC_ELABORA}} | |
| Aprobó por la Empresa | {{DNC_APRUEBA}} | {{PUESTO_DNC_APRUEBA}} | |

*Anexos: DNC-4 (si existe Comisión); relación de DNC-5 del periodo anterior integradas.*

### Apéndice. Documentos de referencia

Se consultan en su texto vigente. Actualizar esta lista no modifica este diagnóstico.

| Documento | Para qué se usa y en qué apartado |
| --- | --- |
| **Leyes, acuerdos y normas** | |
| NOM-035-STPS-2018, Factores de riesgo psicosocial en el trabajo-Identificación, análisis y prevención (DOF 23/10/2018) | Obligación de detectar las necesidades de capacitación (I), consulta a las personas trabajadoras (IV) y relación entre la capacitación y las tareas (V) |
| Acuerdo por el que se dan a conocer los criterios administrativos, requisitos y formatos para realizar los trámites y solicitar los servicios en materia de capacitación, adiestramiento y productividad de los trabajadores (DOF 14/06/2013) | Necesidades de todos los puestos y niveles (I) |
| Ley Federal de Protección de Datos Personales en Posesión de los Particulares (DOF 20/03/2025) | Respuestas y evaluaciones individuales (XI) |
| **Documentos de la Empresa** | |
| Perfiles de puesto | Lo que exige cada puesto (II) |
| Reglamento Interior de Trabajo y políticas de la Empresa | Actualización del diagnóstico cuando se reforman (X) |
| Plan y programas de capacitación, adiestramiento y productividad | Destino de las necesidades detectadas (IX) |
| [SI existe Comisión instalada] Bases de Funcionamiento de la Comisión Mixta de Capacitación, Adiestramiento y Productividad | Participación de la Comisión (VIII) [FIN SI] |
| Aviso de privacidad para personas trabajadoras | Tratamiento de los datos personales (XI) |

> Nota de sistema (no se imprime): en página nueva, después de los anexos. No lleva diagrama: es un informe de resultados y su método ya está en el apartado II. No repite la tabla de fuentes de información del apartado II, que da la fecha o versión de cada una. Un cambio solo en esta lista no pide aprobar de nuevo el diagnóstico: entra en el siguiente. Las DNC-0 y DNC-2 a DNC-5 no lo llevan.

---

## DNC-2. Cuestionario de necesidades de capacitación

**CUESTIONARIO DE NECESIDADES DE CAPACITACIÓN**

{{PATRON_RAZON_SOCIAL}} · Periodo: {{DNC_FECHA_INICIO}} a {{DNC_FECHA_SIGUIENTE}}

| Dato | Valor |
| --- | --- |
| Nombre | {{TRAB_NOMBRE}} |
| Puesto | {{PUESTO}} |
| Área | {{AREA}} |
| Centro de trabajo | {{CENTRO_NOMBRE}} |
| Fecha límite para responder | {{DNC_CONSULTA_FECHA_LIMITE}} |

La Empresa pide a la Persona Trabajadora que indique qué tanto domina las actividades de su puesto y qué capacitación necesita. Responder es voluntario y toma aproximadamente {{DNC_MINUTOS_ESTIMADOS}} minutos. Las respuestas sirven solo para preparar el plan de capacitación: no son una evaluación del desempeño ni tienen consecuencia alguna en la relación de trabajo. Las conocen Recursos Humanos y la jefatura inmediata; [SI existe Comisión instalada] a la Comisión Mixta de Capacitación, Adiestramiento y Productividad solo llegan números por puesto, sin nombres; [FIN SI] sus datos se tratan conforme al aviso de privacidad para personas trabajadoras.

**Cómo responder.** En las secciones A, B y C, marque el nivel que mejor describe cómo realiza cada actividad: **1** No la conozco · **2** La hago con apoyo · **3** La hago sin apoyo · **4** Podría enseñarla. Si necesita capacitación en una actividad, marque además la casilla. En las secciones D, E y F indique si conoce el tema: **Lo conozco bien** · **Tengo dudas** · **No lo conozco**.

[SI sección A con temas]
**A. Actividades de su puesto**

| Actividad | 1 | 2 | 3 | 4 | Necesito capacitación |
| --- | --- | --- | --- | --- | --- |
| {{TEMA_FUNCION_N}} | ☐ | ☐ | ☐ | ☐ | ☐ |
[FIN SI]

[SI sección B con temas]
**B. Sistemas, equipo y herramientas**

| Sistema, equipo o herramienta | 1 | 2 | 3 | 4 | Necesito capacitación |
| --- | --- | --- | --- | --- | --- |
| {{TEMA_SISTEMA_N}} | ☐ | ☐ | ☐ | ☐ | ☐ |

¿Usa o usará algún otro equipo, sistema o herramienta para el que necesite capacitación? {{RESPUESTA_B_ABIERTA}}
[FIN SI]

[SI sección C con temas]
**C. Seguridad y salud en su trabajo**

| Tema | 1 | 2 | 3 | 4 | Necesito capacitación |
| --- | --- | --- | --- | --- | --- |
| {{TEMA_SST_N}} | ☐ | ☐ | ☐ | ☐ | ☐ |

[SI TEMA_SST_N sin registro vigente] ¿Ha recibido capacitación sobre «{{TEMA_SST_N}}»? ☐ Sí, aproximadamente en {{FECHA_APROX}} ☐ No [FIN SI]
[FIN SI]

**D. Reglas de trabajo**

| Tema | Lo conozco bien | Tengo dudas | No lo conozco |
| --- | --- | --- | --- |
| Cómo solicitar un permiso | ☐ | ☐ | ☐ |
| Registro de asistencia y cómo aclarar un registro | ☐ | ☐ | ☐ |
| Tolerancia y retardos | ☐ | ☐ | ☐ |
| Cómo aclarar un pago de nómina | ☐ | ☐ | ☐ |
| Vacaciones y cómo solicitarlas | ☐ | ☐ | ☐ |
| Procedimiento disciplinario y derecho a ser escuchado | ☐ | ☐ | ☐ |
| Canal para presentar denuncias | ☐ | ☐ | ☐ |
| {{TEMA_RIT_RH_N}} | ☐ | ☐ | ☐ |

[SI DNC_REACTIVOS_CONOCIMIENTO = Sí]
Preguntas de comprobación (marque una respuesta):
{{REACTIVO_RIT_N}}: ☐ {{OPCION_1}} ☐ {{OPCION_2}} ☐ {{OPCION_3}}
[FIN SI]

[SI sección E con temas]
**E. Políticas de la Empresa**

| Política | Lo conozco bien | Tengo dudas | No lo conozco |
| --- | --- | --- | --- |
| {{TEMA_POLITICA_N}} | ☐ | ☐ | ☐ |

[SI DNC_REACTIVOS_CONOCIMIENTO = Sí] {{REACTIVO_POLITICA_N}}: ☐ {{OPCION_1}} ☐ {{OPCION_2}} ☐ {{OPCION_3}} [FIN SI]
[FIN SI]

[SI EMPRESA_MISION O EMPRESA_VISION O EMPRESA_VALORES con datos]
**F. Misión, visión y valores**

| Tema | Lo conozco bien | Tengo dudas | No lo conozco |
| --- | --- | --- | --- |
| Misión de la Empresa | ☐ | ☐ | ☐ |
| Visión de la Empresa | ☐ | ☐ | ☐ |
| Valores de la Empresa | ☐ | ☐ | ☐ |

[SI DNC_REACTIVOS_CONOCIMIENTO = Sí Y EMPRESA_VALORES con datos] Seleccione los valores de la Empresa: ☐ {{VALOR_OPCION_1}} ☐ {{VALOR_OPCION_2}} ☐ {{VALOR_OPCION_N}} [FIN SI]

¿Cómo se relacionan con su trabajo diario? {{RESPUESTA_F}}
[FIN SI]

**G. Capacitación y tareas**

1. La capacitación que ha recibido en la Empresa, ¿le sirve para realizar las tareas que tiene asignadas? ☐ Sí, completamente ☐ En parte ☐ No ☐ No he recibido capacitación
2. La última vez que cambiaron sus tareas, equipo o procedimientos, ¿recibió capacitación? ☐ Sí ☐ No ☐ No han cambiado
3. ¿Qué capacitación le hizo falta? {{RESPUESTA_G3}}

**H. Desarrollo**

1. ¿Qué otras actividades o puestos de la Empresa le interesaría desempeñar? {{RESPUESTA_H1}}
2. ¿Qué modalidad de capacitación prefiere? ☐ Presencial ☐ En línea ☐ Mixta ☐ Indistinto

**I. Propuestas.** ¿Qué otro tema de capacitación propone para usted o para su área? {{RESPUESTA_I}}

[SI módulos de RH activos para la persona]
**J. {{NOMBRE_MODULO_RH}}**
{{PREGUNTAS_MODULO_RH}}
[FIN SI]

> Notas de uso (no se imprimen): (1) El orden de las secciones es fijo; las vacías no aparecen y la numeración se ajusta. (2) Se responde dentro del sistema, en el usuario de la persona: una sección por página, con barra de avance y guardado automático. (3) Notificación en el usuario del sistema y aviso por correo (TRAB_EMAIL); sin formato en papel; respuesta asistida por RH cuando la persona no tenga acceso a un dispositivo, con registro de quién asistió. (4) DNC_MINUTOS_ESTIMADOS se calcula para cada persona: 20 segundos por pregunta de opción y 1 minuto por pregunta abierta, redondeado hacia arriba a múltiplos de 5 minutos. (5) Las respuestas abiertas las clasifica RH en necesidades; el texto original no sale del sistema. (6) La sección G acredita el subinciso 1) y la notificación acredita el subinciso 2) del numeral 8.2, inciso i).

---

## DNC-3. Evaluación de jefatura

**EVALUACIÓN DE NECESIDADES DE CAPACITACIÓN DEL ÁREA {{AREA}}**

Jefatura: {{PERSONA_JEFATURA_NOMBRE}} · Puesto: {{PUESTO_JEFATURA}} · Fecha límite: {{DNC_CONSULTA_FECHA_LIMITE}}

**1. Mapa de cada puesto a su cargo.** Confirme, corrija o complete las actividades, sistemas y riesgos de cada puesto:

| Puesto | Tema | Bloque | Fuente | ¿Correcto? | Corrección o comentario |
| --- | --- | --- | --- | --- | --- |
| {{PUESTO}} | {{TEMA}} | {{BLOQUE}} | {{FUENTE}} | ☐ Sí ☐ No | {{COMENTARIO}} |

Temas que agrega: {{TEMAS_AGREGADOS}}

> Nota de uso (no se imprime): sin perfil ni lista de actividades, la tabla aparece vacía con el aviso de la sección 0.3 y la jefatura captura las funciones.

**2. Evaluación de su equipo.** Para cada persona, marque el nivel de dominio en cada tema de su puesto (1 No lo conoce · 2 Lo hace con apoyo · 3 Lo hace sin apoyo · 4 Podría enseñarlo):

| Persona | Puesto | Tema | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- | --- |
| {{TRAB_NOMBRE}} | {{PUESTO}} | {{TEMA}} | ☐ | ☐ | ☐ | ☐ |

[SI personas a cargo > DNC_EQUIPO_GRANDE] Puede evaluar por puesto: el nivel que marque se aplica a todas las personas del puesto, salvo a las que señale por separado. [FIN SI]

**3. Cambios previstos en el área.** Procesos, equipo, sistemas o puestos que cambiarán en el periodo: {{CAMBIOS_PREVISTOS}}

**4. Otras necesidades del área.** {{NECESIDADES_AREA}}

La información de este formato se usa solo para fines de capacitación y no constituye evaluación del desempeño.

Confirmación de la jefatura en el sistema, con fecha y hora.

---

## DNC-4. Resumen para la Comisión y respuesta de la Empresa [SI existe Comisión instalada]

**RESUMEN DEL DIAGNÓSTICO DE NECESIDADES DE CAPACITACIÓN QUE SE SOMETE A LA COMISIÓN MIXTA DE CAPACITACIÓN, ADIESTRAMIENTO Y PRODUCTIVIDAD DE {{PATRON_RAZON_SOCIAL}}**

Folio: {{DOC_FOLIO}} · Diagnóstico: {{DNC_FOLIO_DNC1}}

**1. Entrega.** La Empresa entrega a la Comisión, por conducto de la coordinación, el resumen del diagnóstico de necesidades de capacitación del periodo {{DNC_FECHA_INICIO}} a {{DNC_FECHA_SIGUIENTE}}, para los efectos de la Base 3, numeral 1, de sus Bases de Funcionamiento. La Comisión puede formular observaciones dentro de los {{DNC_COMISION_DIAS}} días hábiles siguientes, en sesión ordinaria o extraordinaria.

Fecha de entrega: {{DNC_COMISION_FECHA_ENTREGA}} · Recibe por la coordinación: {{INTEGRANTE_EMPRESA_CMPCA_1}} · Recibe por la secretaría: {{INTEGRANTE_TRAB_CMPCA_1}}

**2. Resumen.** Se acompañan los apartados II a VII de la DNC-1 en borrador, con el número exacto de personas por puesto y área, sin nombres. No se incluyen respuestas ni evaluaciones individuales, ni los datos de conducta o incidentes del análisis organizacional; solo las necesidades que de él resultan. Las personas integrantes de la Comisión guardan confidencialidad sobre esta información (Base 18).

[SI DNC_COMISION_RESULTADO = Con observaciones]
**3. Observaciones de la Comisión y respuesta de la Empresa.** Observaciones formuladas en la sesión {{DNC_COMISION_SESION}}:

| Núm. | Observación | Representación que la formula | Respuesta de la Empresa | Motivo |
| --- | --- | --- | --- | --- |
| {{N}} | {{OBSERVACION}} | {{REPRESENTACION}} | ☐ Atendida ☐ Atendida en parte ☐ No atendida | {{MOTIVO_RESPUESTA}} |

La Empresa comunica esta respuesta a la Comisión en su siguiente sesión.
[FIN SI]

[SI DNC_COMISION_RESULTADO = No sesionó]
**3. Constancia de entrega oportuna.** La Empresa hace constar que entregó el resumen a la Comisión el {{DNC_COMISION_FECHA_ENTREGA}} y que, vencido el plazo de {{DNC_COMISION_DIAS}} días hábiles, la Comisión no formuló observaciones. El diagnóstico se aprueba sin perjuicio de que la Comisión formule observaciones posteriores, que se atenderán mediante el formato DNC-5.
[FIN SI]

| | Nombre | Firma |
| --- | --- | --- |
| Recursos Humanos | {{DNC_ELABORA}} | |
| Coordinación de la Comisión | {{INTEGRANTE_EMPRESA_CMPCA_1}} | |

> Nota de uso (no se imprime): el sistema propone el punto «Revisión del diagnóstico de necesidades de capacitación» en el orden del día del F-1 y vincula su folio a DNC_COMISION_SESION.

---

## DNC-5. Actualización de la DNC por evento

**ACTUALIZACIÓN DEL DIAGNÓSTICO DE NECESIDADES DE CAPACITACIÓN {{DNC_FOLIO_DNC1}}**

Folio: {{DOC_FOLIO}} · Fecha: {{DNC5_FECHA}}

| Núm. | Evento | Fecha del evento | Puesto | Personas | Necesidad | Origen | Prioridad | Plazo sugerido |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| {{N}} | {{DNC5_EVENTO}} | {{DNC5_FECHA_EVENTO}} | {{PUESTO}} | {{PERSONAS}} | {{NECESIDAD}} | {{ORIGEN}} | {{PRIORIDAD}} | {{PLAZO}} |

Estas necesidades se integran al plan y programas vigentes [SI existe Comisión instalada] y se informan a la Comisión en su siguiente sesión ordinaria [FIN SI].

Elaboró: {{DNC_ELABORA}} · Firma: ________

> Notas de uso (no se imprimen): (1) Eventos que la generan solos: alta, cambio de puesto, puesto nuevo, nueva versión del perfil, depósito de un RIT nuevo o reformado, nueva política, cambio en la matriz de NOM, observación tardía de la Comisión. RH captura los cambios de equipo, proceso o tecnología. (2) Se acumulan y se imprimen en un solo DNC-5 en la fecha que RH elija o antes de cada sesión ordinaria de la Comisión. (3) En el expediente de la persona aparecen solo sus propias necesidades. (4) El impreso lleva el puesto y el número exacto de personas, sin nombres.

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación u omisión | Qué activa |
| --- | --- | --- | --- | --- |
| DNC_PERIODICIDAD_MESES | Configuración propia de Axia CYA | Entero | 24; no mayor al tope de la tabla normativa vigente | DNC_FECHA_SIGUIENTE |
| DNC_ALERTA_DIAS | Configuración propia de Axia CYA | Entero (días naturales) | 60; > 0 | Alerta de apertura |
| DNC_FUENTES_ACTIVAS | Configuración propia de Axia CYA | Lista de fuentes | Todas por omisión; no se desactivan la consulta ni las fuentes de prioridad A | Mapa del puesto; DNC-1 III |
| DNC_CONSULTA_DIAS | Configuración propia de Axia CYA | Selección (días naturales): 15 · 30 | 15 por omisión | Plazo de DNC-2 y DNC-3; recordatorio a la mitad del plazo |
| DNC_COMISION_DIAS | Configuración propia de Axia CYA | Entero (días hábiles) | 10; > 0 | DNC-4 |
| DNC_REACTIVOS_CONOCIMIENTO | Configuración propia de Axia CYA | Sí/No | No | Preguntas de comprobación en D, E y F |
| DNC_CUESTIONARIO_PERSONALIZADO | Configuración propia de Axia CYA | Tabla versionada: sección, pregunta (base, editada o agregada), tipo de respuesta, regla de necesidad, alcance (empresa, puesto, área o centro), estado | No permite desactivar la sección G; aviso de datos sensibles en preguntas agregadas | Contenido de la DNC-2; versión registrada en la DNC-1 |
| DNC_MODULOS_RH | Configuración propia de Axia CYA | Tabla: nombre, preguntas, tipo de respuesta, regla de necesidad, destinatarios, estado | Aviso de datos sensibles al guardar | Sección J de la DNC-2 |
| DNC_MAX_PREGUNTAS | Configuración propia de Axia CYA | Entero | 40; aviso no bloqueante | Aviso de duración |
| DNC_EQUIPO_GRANDE | Configuración propia de Axia CYA | Entero | 10 | Evaluación por puesto en DNC-3 |
| DNC_DISCREPANCIA_NIVELES | Configuración propia de Axia CYA | Entero | 2; de 1 a 3 | Marca de revisión (0.5, regla 4) |
| DNC_UMBRAL_PUESTO_PCT | Configuración propia de Axia CYA | Porcentaje | 50; de 10 a 100 | Conversión a necesidad de puesto o común (0.5, reglas 5 y 6) |
| DNC_FECHA_INICIO, DNC_FECHA_INTEGRACION, DNC_FECHA_CIERRE, DNC0_FECHA | Evento (DNC) | Fecha | Inicio ≤ integración ≤ cierre | DNC-0 a DNC-4 |
| DNC_FECHA_SIGUIENTE | Calculada | Fecha | Primero entre cierre + periodicidad e inicio del siguiente plan | Alertas; estado Vencida |
| DNC_CENTROS | Evento (DNC) | Selección del catálogo de centros | Todos por omisión | Carátula; destinatarios |
| DNC_PERSONAS_TOTAL, DNC_PUESTOS_TOTAL | Calculadas | Entero | — | Carátula |
| DNC_PLAN_DESTINO | Evento (DNC) | Referencia al plan (texto hasta que exista el módulo de planes y programas) | — | Carátula; IX |
| DNC_OBJETIVOS_PERIODO, DNC_CAMBIOS_PREVISTOS, DNC_OBSERVACIONES_EXTERNAS, DNC_INDICADORES_BAJOS | Evento (DNC-0) | Texto largo | Opcionales | DNC-0, apartados 1, 2, 6 y 7 |
| DNC_INCIDENTES_POR_AREA, DNC_NOM035_POR_AREA | Lectura de Axia NOMs (encargo) | Tabla exacta por área, puesto y tipo | Sin nombres | DNC-0, apartado 3 |
| DNC_FALTAS_POR_AREA, DNC_BAJAS_POR_AREA | Lectura de Axia RH (encargo) | Tabla exacta por área, puesto y tipo o causa | Sin nombres | DNC-0, apartados 4 y 5 |
| DNC_FUENTE_*, DNC_FUENTES_NO_DISPONIBLES, DNC_AREAS_SIN_JEFATURA | Calculadas | Tablas | — | DNC-1 II y III |
| DNC_CONSULTA_FECHA_ENVIO, DNC_CONSULTA_FECHA_LIMITE, DNC_CONSULTA_ENVIADAS, DNC_CONSULTA_RESPUESTAS, DNC_CONSULTA_ASISTIDAS | Evento / calculadas | Fecha / entero | Límite = notificación + DNC_CONSULTA_DIAS días naturales | DNC-1 IV; DNC-2; DNC-3 |
| DNC_MINUTOS_ESTIMADOS | Calculada | Entero | 20 segundos por pregunta de opción y 1 minuto por abierta; redondeo hacia arriba a múltiplos de 5 | DNC-2 |
| DNC_ANALISIS_TAREAS | Evento (DNC) | Texto largo | Propuesto por el sistema | DNC-1 V |
| DNC_ANT_FOLIO, DNC_ANT_AB_TOTAL, DNC_ANT_ATENDIDAS, DNC_ANT_JUSTIFICADAS, DNC_ANT_PENDIENTES | Calculadas | Folio / entero | Solo si existe DNC anterior | DNC-1 VI |
| DNC_PUESTOS_CAPINICIAL_CON_PROGRAMA, DNC_PUESTOS_CAPINICIAL_SIN_PROGRAMA | Calculadas | Lista | Solo con MOD_PRUEBA = Sí | DNC-1 VII.D |
| DNC_COMISION_FECHA_ENTREGA, DNC_COMISION_SESION, DNC_COMISION_RESULTADO | Evento (DNC-4) | Fecha · folio F-1 · Con observaciones / Sin observaciones / No sesionó | Solo con Comisión instalada | DNC-1 VIII; DNC-4 |
| DNC_ELABORA, DNC_APRUEBA (y sus PUESTO_) | Evento (DNC) | Selección de usuarios de RH | Obligatorias; pueden ser la misma persona (decisión del usuario) | Firmas |
| DNC_FOLIO_DNC1 | Calculada | DOC_FOLIO de la DNC-1 | — | DNC-4, DNC-5 |
| DNC5_FECHA, DNC5_EVENTO, DNC5_FECHA_EVENTO | Evento (DNC-5) | Fecha · catálogo de eventos · fecha | — | DNC-5 |
| DOC_FOLIO | Axia Plataforma | Folio de documento | Tipos DNC0 a DNC5 (encargo a Axia Plataforma) | Todos |
| EMPRESA_MISION, EMPRESA_VISION, EMPRESA_VALORES (nombres por confirmar) | Empresa (encargo a Axia RH) | Texto largo | Opcionales | DNC-0 apartado 1; DNC-2 sección F |

**Eliminadas:** DNC_CONSULTA_PAPEL (sin formato en papel; la sustituye DNC_CONSULTA_ASISTIDAS); DNC_MINIMO_AGREGADO (los datos son exactos por área y puesto); DNC_INCIDENTES_AGREGADOS, DNC_NOM035_AGREGADOS, DNC_FALTAS_AGREGADAS y DNC_BAJAS_AGREGADAS (sustituidas por las variables «POR_AREA»); DNC_DENUNCIAS_AGREGADAS (la DNC no usa datos de denuncias; el conocimiento del canal de denuncias se pregunta en la sección D del cuestionario).

**Lee de otras líneas sin crear variables:** PATRON_RAZON_SOCIAL, PATRON_RFC, CENTRO_NOMBRE, CENTRO_MUNICIPIO_ESTADO, PUESTO, AREA, PERSONA_JEFATURA, DIRECTOR_AREA, PERFIL_FUNCIONES, PERFIL_CONEXAS, PERFIL_REQUISITOS, PERFIL_CAPACITACION, PERFIL_RIESGOS, PERFIL_INDICADORES, PERFIL_VERSION, ACTIVIDADES_PRINCIPALES, PUESTO_SISTEMAS, NIVEL_ACCESO_INFO, PUESTO_PI, PUESTO_CRITICO_SEGURIDAD, PUESTO_TIPO_NOM035, TRAB_NOMBRE, TRAB_EMAIL, MOD_PRUEBA, FIRMANTES_EMPRESA, TOLERANCIA_MIN, RETARDOS_FALTA_GRAVE, DIAS_ACLARACION_REGISTRO, DIAS_ACLARACION_NOMINA, CANAL_DENUNCIAS (Axia RH); usuario del sistema de cada persona y notificaciones (Axia Plataforma); matriz de capacitación por NOM (Axia NOMs); catálogo de capacitaciones y preguntas por política, con la indicación de las que derivan de una obligación legal (Axia Compliance); evaluaciones registradas por la Empresa, si existen; INTEGRANTE_EMPRESA_CMPCA_1, INTEGRANTE_TRAB_CMPCA_1 y folios de F-1 (Comisión); historial de cursos y constancias (gestión de cursos, cuando exista).
