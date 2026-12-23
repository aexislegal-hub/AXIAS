# AXIA CYA — Gestión de cursos — Especificación para programación

> **Nota de Cerebro (23/12/2026), texto justificado** (decisión del usuario). El cuerpo de los documentos impresos va justificado: §0.4 y caso 31.

> **Nota de Cerebro (19/12/2026), capacitaciones que piden otras líneas.** Rige `axia-cya/especificaciones/Capacitaciones que piden otras líneas - Axia CYA.md` (propuesta; reglas ⚑ por aprobar, mapa, punto 29). (1) **§4.1, punto 4:** GC_TEMAS admite POLCAP_ID; GC_VIGENCIA_MESES del curso = POLCAP_VIGENCIA_MESES. (2) **§4.8:** las preguntas de la fila son el instrumento por omisión; aprobación con POLCAP_APROBACION_PCT y POLCAP_REINTENTOS. (3) **§4.11:** el historial conserva la versión del curso; se entrega a Axia Compliance, por persona y POLCAP_ID, solo POLCAP_ULTIMA_CONSTANCIA, POLCAP_VIGENCIA_ESTADO y la versión. (4) **GC-1:** campo opcional GC_REPSE_ACTIVIDADES (solo con REPSE_EMPRESA = Sí), heredado al historial, que no se imprime en la DC-3, y consulta por actividad para Axia REPSE.

> **Nota de Cerebro (23/12/2026), guías de las políticas.** Rige el catálogo POLCAP v1.4, 1.4. Una fila con POLCAP_FORMA = Guía (VS-1, PF-3 y VH-2) no es un curso: no abre grupo, no lleva evaluación ni DC-3 y no cuenta en el plan y programas. El historial registra «Guía leída» con fecha y versión, y esa fecha se entrega como POLCAP_ULTIMA_CONSTANCIA. También rige el 2.5: nota de la Empresa (POLCAP_NOTA_EMPRESA) en el curso y suspensión de las preguntas del apartado que la Empresa cambió.

> **Nota de Cerebro (09/12/2026), corrida 4.** Rigen las respuestas A4.16 y N4.7 de `axia-cya/revision-corrida-4.md`, que prevalecen sobre esta especificación donde difieran.

Versión 1.1 · 07/12/2026 · Fuente: «Modelo - Gestión de cursos» v1.1 (v1.0 aprobada por el usuario en revisión final el 06/12/2026; v1.1 del 07/12/2026 con G10; decisiones G1 a G10) y su corte de la misma fecha. Boceto de pantallas: https://claude.ai/artifact/VDRa84JjjsPDwhLk7aUidK. Si este documento y el modelo difieren en el texto que se imprime, manda el modelo; si difieren en una regla del sistema, manda esta especificación y la diferencia se reporta al Cerebro.

Marcas: ⚑ regla de sistema que esta especificación propone para completar el flujo y que no decidió el usuario; queda por confirmar en la revisión del Cerebro o del programador. «Ver §» remite a otra sección de este documento. «Modelo, 0.n» remite a las notas para el sistema del modelo.

> **Cambio de la v1.1 (07/12/2026, decisión del usuario G10).** El módulo contempla las cuatro modalidades por igual: presencial, en línea sincrónica, en línea asincrónica y mixta. Se define la modalidad mixta (sesiones más unidades asincrónicas, §4.6), las faltas y la excusa en cada modalidad (§4.7), la aprobación y las fechas de la mixta (§4.8), los vencimientos con cualquier modalidad (§4.11, punto 5), recordatorios de sesión (§5) y casos 33 a 39. Se incorpora al cuerpo la Nota de Cerebro 9 (faltas justificadas y envío al cierre). Las reglas nuevas llevan ⚑.

> **Nota de Cerebro (06/12/2026).** El Cerebro de Axia CYA la aplicó al integrar el corte de gestión de cursos del 06/12/2026 (sexta versión). Donde esta nota y el texto difieran, manda la nota.
> 1. **§6.4 F-5, apartado 4.** Gestión de cursos es la fuente de CURSO_N, AGENTE_N, HORAS_N y APROBADAS_N; constancias solo aporta ENTREGA_OPORTUNA_N. La ⚑ queda como regla. Aplicado en las especificaciones de constancias (Nota de Cerebro, punto 7) y de la comisión (Nota de Cerebro 17). §9, punto 2, queda resuelto.
> 2. **§6.1 Fechas por persona.** El contrato de datos del curso cerrado admite DC3_FECHA_INICIO y DC3_FECHA_TERMINO por persona; cuando vienen por persona, mandan sobre las del curso, y constancias calcula por persona el plazo de entrega, la plantilla para la autentificación y el periodo del SIRCE. La ⚑ queda como regla. Aplicado en la especificación de constancias (Nota de Cerebro, punto 8). §9, punto 1, queda resuelto.
> 3. **§4.11, punto 6, cambio de puesto.** La DNC ya calcula la DNC-5 por cambio de puesto con el evento de Axia RH (especificación de la DNC, §8.4), leyendo el historial de este módulo. Para no duplicar propuestas, este módulo **no** genera su propia propuesta por cambio de puesto: solo expone el historial (§6.3). En §8, el caso 26 se lee: «la DNC genera la DNC-5 con el historial de este módulo».
> 4. **§4.11, punto 5, vencimientos.** Este módulo propone la DNC-5 por vencimiento; la DNC lo recibe como evento automático «Vencimiento de capacitación obligatoria» (especificación de la DNC, Nota de Cerebro 7).
> 5. **§2.2 y §4.11 Identificadores de temas.** La DNC expone el identificador estable de cada tema del mapa del puesto (especificación de la DNC, Nota de Cerebro 7); el de la matriz de NOM se pidió a Axia NOMs (encargo acumulado).
> 6. **Acuerdo de simplificación de mayo de 2026 (corte, sección 3).** Verificado en el texto del SIDOF (nota 5788734): firmado el 18/05/2026; publicado el 27/05/2026 según fuente secundaria. Elimina el trámite STPS-04-004 (constitución de la comisión mixta), sin eliminar la obligación de integrarla (art. 153-E LFT); quita el formato DC-5 de los requisitos del registro de agente capacitador externo (STPS-04-003) y cambia el servicio STPS-04-017 (instructor interno). No menciona DC-1, DC-2, DC-3 ni el SIRCE. El DC-1 se mantiene: no se presentaba; se conserva y se exhibe (Acuerdo de 2013, art. 8). Sin cambios en este módulo.
> 7. **G8, horas del PPC-3.** Decisión del usuario (redondeo con aviso); no se cambia el PPC-3.
> 8. **PPC-1 (I.8) y PPC-3 (sección 5) frente a G5.** Decisión del usuario (06/12/2026; mapa, punto 20): los textos se quedan como están. No cambia este módulo.
> 9. **§4.6 y §4.7 Faltas a una sesión** (aprobada por el usuario el 06/12/2026; mapa, punto 21 a). La incidencia «Falta a curso de capacitación» no sale al registrarse la falta, sino al cerrar el grupo o el corte (§4.8). Hasta el cierre, RH o el instructor puede marcar la falta como «Justificada» con motivo y evidencia (archivo o texto), aunque no haya incapacidad, vacaciones ni permiso en Axia RH (por ejemplo, comisión de trabajo, cita médica o permiso no capturado). Al cerrar, se envían solo las faltas que sigan injustificadas. Variables: GC_FALTA_JUSTIFICACION_MOTIVO (texto, obligatorio al marcar) y GC_FALTA_JUSTIFICACION_EVIDENCIA (archivo o texto); evento por persona y sesión; bitácora. Caso de prueba 7 corregido: la incidencia sale al cierre del grupo. Caso nuevo: falta marcada como justificada por comisión de trabajo antes del cierre → sin incidencia.
> 10. **Reglas ⚑ operativas.** Aprobadas por el usuario el 06/12/2026 como están; las marcas ⚑ de la v1.0 quedan como reglas.
> 11. **Integración de la v1.1, del expediente único y de los encargos atendidos** (07/12/2026, Cerebro de Axia CYA).
>    - **§0.5 GC-5 sin firma de la Empresa** (decisión del usuario del 06/12/2026; contradicción C4 de Axia Plataforma). El GC-5 lleva la **aprobación interna** de la plataforma (reglas generales 4.13: botón «Aprobar», usuario, fecha, hora y huella de la versión; leyenda opcional «Aprobado en el sistema por…»), que puede dar cualquier usuario de RH con permiso de autorizar. La captura de la evaluación final queda registrada con GC5_EVALUADOR. El enterado de la Persona Trabajadora sigue siendo firma (o negativa con dos testigos). En §4.10, punto 5, «el GC-5 firmado» se lee «el GC-5 aprobado».
>    - **§4.10, punto 4. Nombres del registro único** (Axia RH, diccionario v1.11): GC5_RESULTADO es EVAL_RESULTADO (Acredita · No acredita · Sin evaluación), con EVAL_ORIGEN (Axia CYA · Módulo 4), EVAL_FECHA y EVAL_RESUMEN. Este módulo publica además CAPACITACION_RESUMEN (programa, fechas y horas de la capacitación inicial impartida), que imprime el comunicado de respaldo del módulo 4; CAPACITACION_EVIDENCIA recibe el GC-5 y no se imprime.
>    - **§4.7 Incidencias** (Axia RH, RIT, cambio 10): «Falta a curso de capacitación» se recibe con la conducta 15 de la tabla 9.1 precargada; «Curso no concluido en el plazo» se recibe sin conducta precargada. La consecuencia la sigue decidiendo Axia RH.
>    - **§2.3 Axia NOMs:** la llave del historial para los temas de la matriz es CAP_ID + CAP_SUBCLAVE (CAP_ID estable; un cambio de fondo crea otro con CAP_SUSTITUIDA_POR); periodicidad en CAP_PERIODICIDAD; estándar en CAP_ESTANDAR.
>    - **§6.5 a §6.7** (encargos): entregados el 06/12/2026 y atendidos por Axia RH, Axia Plataforma (reglas generales 1.11 y 4.11; usuarios v1.3, 11 y 12) y Axia NOMs.
>    - **§7.4 Expediente del módulo (E6 del expediente único).** El GC-5 no entra por omisión en el expediente del módulo ni en el exhibible del expediente único: se genera a demanda. El GC-7 de las personas entrevistadas va en el EXP-4 del expediente único.
>    - **Reglas ⚑ nuevas de la v1.1** (mixta: ventanas, horas, fechas de la DC-3 y reposición de sesiones; conexión menor al 80 % en línea sincrónica como Retardo; recordatorio de sesión; aviso de cambio; orden de propuestas por vencimiento): aprobadas por el usuario el 07/12/2026 (mapa de Axia CYA, sección 4, punto 22); todas las marcas ⚑ de este documento quedan como reglas.

---

## 0. Reglas generales

1. **Alcance.** Este módulo administra el catálogo de cursos (GC-1) y de agentes capacitadores (GC-2), la programación de grupos, la selección, el aviso, la negativa del art. 153-U (solo el registro), la asistencia (GC-3), la evaluación y la lista de resultados (GC-4), el cierre del curso, el expediente de la capacitación inicial (GC-5), la evaluación de satisfacción (GC-6), el historial por persona y tema, la vista «Mi capacitación», la capacitación externa y el historial imprimible (GC-7). No arma el plan, no emite constancias, no reporta al SIRCE y no imparte cursos (los cursos en la plataforma son etapa futura).
2. **Disponibilidad.** Solo para empresas que contratan Axia CYA. La línea sale completa: constancias y SIRCE depende de este módulo y no tiene captura manual de cursos.
3. **Datos compartidos.** Las variables de empresa, organigrama y alta se leen de Axia RH con su nombre canónico (`base-comun/diccionario-variables.md`); no se capturan ni se editan aquí.
4. **Plantillas.** Variables `{{VARIABLE}}`; condiciones `[SI condición] … [FIN SI]`. Las marcas y los párrafos «Nota de uso» nunca se imprimen. Una condición falsa elimina su texto sin dejar líneas vacías dobles. Arial 12, carta, PDF con la impresión del navegador sin encabezado ni pie; GC-3 sincrónica, GC-4 y la tabla del GC-5 y del GC-7 en horizontal ⚑. Cuerpo del texto justificado (párrafos, bases, numerales, incisos y listas); títulos y subtítulos conservan su alineación (decisión del usuario, 23/12/2026); también las tablas y los bloques de firma, por legibilidad (criterio del Cerebro). Sin marca AXIA ni AEXIS.
5. **Firma.**
   - GC-3 sincrónica y GC-4: firma autógrafa del instructor, tutor o representante del agente sobre el PDF, cargada como escaneo; o firma electrónica de la plataforma si la empresa la tiene configurada y el firmante tiene usuario ⚑.
   - GC-5: responsable del programa y un usuario de RH; enterado de la persona (firma autógrafa o electrónica) o negativa con dos testigos.
   - GC-1, GC-2, GC-6 y GC-7: sin firma (GC-7 lleva el nombre de quien lo emite).
6. **Días hábiles.** Con el calendario global de días inhábiles (diccionario único, sección 5).
7. **Folios.** DOC_FOLIO de Axia Plataforma con el tipo GC y los subtipos 1 a 7.
8. **Bitácora.** Alta, baja y versión de cursos; consultas al padrón; programación, selección, aviso, lectura del aviso, negativa; asistencia; resultados; carga de listas firmadas; cortes; cierre y publicación del evento; versiones de la GC-4; captura y corrección de la evaluación final; enterado; reconocimiento de capacitación externa; generación de PDF. Con usuario, fecha y hora.
9. **Sin evaluación a disciplina.** Ningún resultado ni evaluación de este módulo se expone a los módulos de disciplina, terminación o evaluación del desempeño de Axia RH, salvo el resultado de la capacitación inicial (GC-5), que va al F-2 y al módulo 4. A Axia RH solo salen las incidencias de §4.7.

---

## 1. Estados

### 1.1 Curso del catálogo

| Estado | Entra cuando | Sale cuando |
|---|---|---|
| Activo | Alta (§4.1) o curso de capacitación inicial creado al aprobarse un PPC-3 | RH lo da de baja (G9) o se aprueba otra versión del PPC-3 que lo origina ⚑ |
| Baja | Baja con motivo | — (no se programa; se conserva con sus grupos y su historial) |

Versiones: un cambio de objetivo, contenido, horas o criterio crea versión nueva del GC-1 (los temas no se editan: G9). Los grupos ya programados conservan su versión.

### 1.2 Grupo

| Estado | Entra cuando | Sale cuando |
|---|---|---|
| Programado | RH crea el grupo con fecha o ventana, lugar o plataforma, instructor y cupo | Se envían los avisos |
| Convocado | Avisos enviados (§4.4) | Llega la fecha de inicio o GC_VENTANA_INICIO |
| En curso | Inicio (primera sesión o GC_VENTANA_INICIO, lo que ocurra antes) | Término de la última actividad: última sesión (presencial, en línea sincrónica), GC_VENTANA_FIN (asincrónico) o la última de ambas (mixta) |
| Por cerrar | Término (presencial, en línea sincrónica y mixta) o corte generado (asincrónico) | Cierre (§4.8) |
| Cerrado | Cierre con todos los requisitos | — (las correcciones crean versión de la GC-4, §4.9) |
| Cancelado ⚑ | RH lo cancela antes del inicio, con motivo | — (las personas vuelven a la bolsa de pendientes del curso) |

En el asincrónico, el grupo pasa a Cerrado cuando la ventana terminó y todas las personas quedaron en un corte cerrado o en un estado final (§1.3).

### 1.3 Persona en el grupo

| Estado | Significado |
|---|---|
| Convocada | Aviso enviado; DC3_FECHA_LECTURA del aviso cuando lo abra |
| Negativa 153-U | Manifestó tener los conocimientos (§4.5); sale del grupo |
| En curso | Asistió a una sesión o tiene primer acceso en la plataforma |
| Concluida | Presencial o en línea sincrónica: se impartieron todas las sesiones; asincrónico: la plataforma reporta conclusión; mixta: ambas cosas |
| Aprobada · No aprobada | Resultado en una GC-4 firmada |
| No concluida | Ventana del curso o de una unidad asincrónica cerrada sin conclusión; incidencia enviada (§4.7) |
| Excusada | Ausencia que excusa (§4.7); se le abre una ventana nueva o pasa a otro grupo |
| Reasignada ⚑ | No aprobada o no concluida y asignada a un grupo posterior del mismo curso |

---

## 2. Datos de entrada

### 2.1 Leídos de Axia RH

| Variable | Nivel | Uso |
|---|---|---|
| TRAB_NOMBRE, TRAB_EMAIL, PUESTO, AREA, CT_DOMICILIO, relación vigente | Alta | Selección, aviso, GC-3, GC-4, GC-5, GC-7, historial |
| FECHA_INICIO, PRUEBA_OPCION, PERIODO_FIN | Alta y módulo 4 | Capacitación inicial (GC-5); periodo del GC-7 |
| EVAL_FECHA, EVAL_RESUMEN | Módulo 4 (registro único, G3) | GC-5, sección 4 |
| PATRON_RAZON_SOCIAL | Empresa | Agente interno; GC-5; GC-7 |
| CENTRO_NOMBRE | Catálogo de centros | GC-5; GC-7; lugar de las sesiones |
| PERSONA_JEFATURA | Organigrama | Avisos a la jefatura; accesos |
| Incidencias de incapacidad, vacaciones y permiso, con su fecha de registro | Módulo de incidencias | Faltas justificadas; excusa del asincrónico (§4.7) |
| Evento de cambio de puesto | Alta (evento) | §4.11, cambio de puesto (**encargo**) |

### 2.2 Leídos de otros módulos de Axia CYA

| Dato | Módulo | Uso |
|---|---|---|
| Cursos del plan aprobado (especificación de planes y programas, §10.4): clave, plan, nombre, objetivo, contenido, puestos y centros, personas, modalidad, horas, etapa, fechas, agente, evaluación y criterio, NOM y norma, necesidades vinculadas | Planes y programas | Alta del GC-1 desde el plan (§4.1) |
| PPC-3 vigente por puesto (folio, versión, temas, horas, evaluación, criterio, responsable) y copia individual con PPC3_FECHA_RECEPCION | Planes y programas | Curso de capacitación inicial y GC-5 |
| PPC_CRITERIOS_SELECCION, PPC_AVISO_DIAS | Planes y programas (configuración) | Selección y aviso |
| Identificadores de temas del mapa del puesto y DNC_TEMA_OBLIGATORIO | DNC | GC_TEMAS; historial; vencimientos |
| Estado de cada constancia por persona y curso (DC3_ESTADO, DC3_FOLIO); CSI-2 con cotejo; CSI-3 con resultado; certificaciones | Constancias y SIRCE | Historial (§4.11) |
| Anulación de una DC-3 por aprobación errónea | Constancias y SIRCE | Versión nueva de la GC-4 (§4.9) |

### 2.3 Leídos de Axia NOMs

Matriz de capacitación por puesto o centro, con identificador estable de cada capacitación (**encargo**), periodicidad y, si existe, norma o estándar.

### 2.4 Configuración propia de Axia CYA (por empresa)

| Variable | Tipo | Por omisión | Validación | Activa |
|---|---|---|---|---|
| GC_CIERRE_PLAZO_DIAS | Entero (días hábiles) | 5 | ≥ 1 y menor que el plazo de entrega de la DC-3 de la tabla con vigencia | Alerta de cierre |
| GC_ASISTENCIA_MIN_PCT | Porcentaje | 80 | 0 a 100; 0 la desactiva | Criterio de aprobación (GC-1) y validación de la GC-4 |
| GC_SATISFACCION | Sí/No | No | — | GC-6 |
| GC_CORTE_ASINC_DIAS | Entero (días hábiles) | 10 | ≥ 1 | Cortes del asincrónico |
| GC_VENCIMIENTO_ALERTA_DIAS | Entero (días naturales) | 30 | ≥ 1 | Vencimientos (§4.11) |
| GC_AVISO_INICIO_ASINC_DIAS ⚑ | Entero (días hábiles) | 3 | ≥ 1 | Recordatorio a quien no ha iniciado un curso o una unidad asincrónica |
| GC_RECORDATORIO_FIN_ASINC_DIAS ⚑ | Entero (días hábiles) | 3 | ≥ 1 | Recordatorio antes del fin de la ventana del curso o de la unidad |
| GC_RECORDATORIO_SESION_DIAS ⚑ | Entero (días hábiles) | 1 | ≥ 0; 0 lo desactiva | Recordatorio antes de cada sesión presencial o en línea sincrónica |

---

## 3. Entidades

| Entidad | Campos principales | Relación |
|---|---|---|
| Curso (GC-1) | Folio; versión; GC_TIPO; GC_ESTADO; nombre; origen y justificación; objetivo; contenido; GC_TEMAS; horas; modalidad; área temática; objetivo SIRCE; agente; instructor por omisión; instrumento y criterio; norma; GC_VIGENCIA_MESES; DC3_EXPIDE_AGENTE; referencia al curso del plan (PPC_FOLIO + PPC_CURSO_CLAVE) o al PPC-3 (folio y versión); baja (fecha, motivo) | N por empresa |
| Agente (GC-2) | Tipo; nombre; RFC; registro; GC_AGENTE_CLASE; cursos registrados | N por empresa |
| Consulta al padrón | Agente; fecha; estatus; evidencia; usuario | N por agente |
| Instructor | Agente; nombre; registrado en la plantilla (Sí/No, con la consulta que lo respalda); persona trabajadora si es interno | N por agente |
| Grupo | Curso (versión); estado; fechas o ventana; sesiones; lugar o plataforma; instructor o tutor; cupo; cortes | N por curso |
| Sesión | Grupo; número; fecha; horario; horas; lugar o enlace; GC-3 firmada o registro de conexión | N por grupo (presencial, en línea sincrónica, mixta) |
| Unidad asincrónica | Grupo; número; nombre; horas; plataforma; ventana (inicio y fin) | N por grupo (mixta); el curso asincrónico es una sola unidad con la ventana del grupo |
| Inscripción | Grupo; persona; estado (§1.3); fechas de aviso y lectura; asistencia por sesión, con justificación de faltas; primer acceso, avance, conclusión, tiempo y reporte por unidad asincrónica; resultado; aprobada; corte | N por grupo |
| Corte | Grupo; número; fecha; personas; GC-4 (versión) | N por grupo (asincrónico) |
| Lista de resultados (GC-4) | Grupo o corte; versión; archivo firmado; motivo de la versión | N por grupo o corte |
| Expediente inicial (GC-5) | Persona; periodo; PPC-3 (versión); temas con fechas, horas, quién impartió, modalidad, asistencia y evidencia; reprogramaciones; evaluación intermedia; evaluación final (registro único); enterado; firmas | 1 por persona y periodo |
| Registro del historial | Persona; tipo (§4.11); curso o referencia; temas; agente; instructor; lugar; fechas; horas; resultado; constancia; vigente hasta; estado de vigencia | Calculado; se guarda al cerrar ⚑ |
| Capacitación externa | Persona; nombre; institución; fechas; horas; temas; archivo; cargó (persona o RH); reconocimiento (Sí/No, fecha, usuario, motivo) | N por persona |
| GC-7 | Folio; persona; fecha de corte; periodo; emisor | N por persona |

---

## 4. Procesos

### 4.1 Catálogo de cursos (GC-1)

1. **Alta desde el plan.** Al aprobarse un PPC-1 o un PPC-4 sustantivo, cada curso nuevo del plan crea un curso en estado Activo con los datos de §2.2. Si el curso del plan ya existe en el catálogo (misma referencia), no se duplica ⚑. RH completa lo que falte: área temática, objetivo SIRCE, vigencia.
2. **Alta desde el PPC-3.** Al aprobarse una versión del PPC-3, el sistema crea un curso de capacitación inicial: nombre «Capacitación inicial {{PUESTO}}» depurado de los caracteres que rechaza el SIRCE (RH puede cambiarlo ⚑), GC_HORAS = PPC3_HORAS_TOTAL redondeado al entero superior (aviso a RH si hubo redondeo), temas del PPC-3 como unidades, criterio = PPC3_CRITERIO, instructor de la DC-3 = PPC3_RESPONSABLE_PUESTO, agente interno. El curso de la versión anterior pasa a Baja con motivo «Sustituido por la versión {{n}}» ⚑; las personas que ya iniciaron conservan la versión que recibieron.
3. **Validaciones del alta:** nombre sin caracteres prohibidos (bloqueante, con la lista del contrato 0.2 de constancias); horas enteras ≥ 1 (bloqueante); al menos un tema (bloqueante); criterio de aprobación (bloqueante); agente externo con al menos una consulta al padrón (bloqueante para programar, §4.3).
4. **GC_TEMAS:** se precargan de las necesidades vinculadas al curso en el plan (sus temas del mapa del puesto) y de la capacitación de la matriz de Axia NOMs que atiende. No se editan después del alta (G9).
5. **Baja (G9):** RH da de baja con motivo. Un curso en Baja no se programa ni aparece en las propuestas de vencimiento; sus grupos y registros del historial se conservan.

### 4.2 Agentes e instructores (GC-2)

- Agente interno: uno por empresa, creado automáticamente con PATRON_RAZON_SOCIAL ⚑. Instructores internos: personas trabajadoras de Axia RH o captura libre.
- Agente externo: RFC (12 o 13 caracteres), registro, clase, consultas al padrón y plantilla de instructores.
- **Consulta al padrón:** RH registra fecha, estatus y evidencia (captura o archivo). El sistema muestra el enlace a la consulta pública de la STPS ⚑; no consulta por sí mismo.
- **Instructor registrado (art. 153-A, tercer párrafo):** RH marca, con la consulta que lo respalda, si cada instructor aparece en la plantilla registrada del agente.
- Curso no registrado del agente: aviso no bloqueante (por verificar si es requisito).

### 4.3 Programación y selección

1. RH crea un grupo de un curso Activo con la modalidad del curso:
   - **Presencial:** sesiones con fecha, horario, horas y lugar.
   - **En línea sincrónica:** sesiones con fecha, horario, horas y plataforma o enlace.
   - **En línea asincrónica:** una ventana (GC_VENTANA_INICIO, GC_VENTANA_FIN) y la plataforma.
   - **Mixta:** al menos una sesión (presencial o en línea sincrónica) y al menos una unidad asincrónica, cada unidad con su ventana dentro del periodo del grupo ⚑.
   - En todas: instructor o tutor y cupo. Validación bloqueante: la suma de las horas de las sesiones y de las unidades es igual a GC_HORAS ⚑.
2. Validaciones: con agente externo, la consulta más reciente anterior a la fecha de inicio debe tener estatus «Activo» y el instructor debe estar registrado en la plantilla, o el grupo se puede programar con aviso pero no cerrar (§4.8) ⚑; fechas dentro de la etapa del plan del curso (aviso, no bloqueo ⚑); ventanas con fin ≥ inicio; en la mixta, las ventanas de las unidades no terminan después de la última sesión más GC_CORTE_ASINC_DIAS días hábiles ⚑.
3. **Selección:** el sistema lista a las personas activas de los puestos y centros destinatarios que no tengan registro vigente de los temas del curso, en el orden de PPC_CRITERIOS_SELECCION; precarga hasta el cupo. RH confirma, agrega o quita con motivo ⚑.
4. **Capacitación inicial:** al registrarse en Axia RH un alta con PRUEBA_OPCION = Capacitación inicial, el sistema inscribe a la persona en el curso de capacitación inicial de su puesto (versión de su copia individual) y abre su GC-5 (§4.10). Los temas se programan por persona o se agregan a sesiones de otros grupos ⚑.

### 4.4 Aviso

- PPC_AVISO_DIAS días hábiles antes de la primera actividad del grupo (primera sesión o GC_VENTANA_INICIO, lo que ocurra antes), el sistema envía el aviso a cada persona inscrita en su usuario y por correo (TRAB_EMAIL), con registro de lectura. Si el grupo se programa con menos anticipación, el aviso sale al confirmar la selección, con aviso a RH ⚑.
- Contenido: nombre del curso y modalidad; cada sesión con fecha, horario y lugar o enlace; cada unidad asincrónica con su ventana y plataforma; horas, instructor o tutor y las obligaciones del art. 153-D (texto del modelo, 0.6, punto 3).
- Copia a la jefatura de la persona, sin datos de otras personas ⚑.
- Sin lectura a los 2 días hábiles, recordatorio ⚑. La falta de lectura no detiene el curso.
- GC_RECORDATORIO_SESION_DIAS días hábiles antes de cada sesión presencial o en línea sincrónica, recordatorio a la persona con fecha, horario y lugar o enlace ⚑.
- Un cambio de fecha, horario, lugar o ventana después del aviso genera un aviso de cambio con registro de lectura ⚑.

### 4.5 Negativa del art. 153-U

- Desde el aviso (o RH en su nombre), la persona pulsa «Ya tengo estos conocimientos» y elige la vía: documento (certificado de competencia) o examen de suficiencia.
- La inscripción pasa a Negativa 153-U y el sistema envía a constancias el registro (persona, curso del plan, vía, fecha de la manifestación), que abre el CSI-3.
- Con resultado «No acreditada» en el CSI-3, la persona vuelve a la bolsa de pendientes del curso para el siguiente grupo ⚑. Con «Acreditada», constancias devuelve la marca «capacidad acreditada» para el historial.

### 4.6 Asistencia por modalidad

**Sesiones (presencial, en línea sincrónica y las sesiones de la mixta):**
- Por sesión, RH o el instructor registra Asistió · Retardo · Falta justificada · Falta injustificada. Evidencia: GC-3 firmada (presencial) o registro de conexión de la plataforma cargado o importado (en línea sincrónica).
- **Falta justificada** (Nota de Cerebro 9): la que cubre una incapacidad, vacaciones o permiso registrados en Axia RH, o la que RH o el instructor marca como justificada antes del cierre, con motivo y evidencia (GC_FALTA_JUSTIFICACION_MOTIVO, GC_FALTA_JUSTIFICACION_EVIDENCIA). Hasta el cierre, toda falta sin justificación queda como injustificada provisional.
- **En línea sincrónica:** cuenta como asistencia la conexión registrada por la plataforma durante la sesión; una conexión menor al 80 % de la duración de la sesión se registra como Retardo y RH puede cambiarla con motivo ⚑.
- Horas asistidas = horas de las sesiones con Asistió o Retardo.

**Unidades asincrónicas (curso asincrónico, que es una sola unidad, y las unidades de la mixta):**
- El reporte de la plataforma (importado o cargado por RH) actualiza por persona y unidad: GC_PRIMER_ACCESO, GC_AVANCE_PCT, GC_CONCLUSION_FECHA, GC_TIEMPO_REGISTRADO, resultado de la evaluación (si la unidad la tiene) y archivo del reporte. Formato de importación: lo define Axia Plataforma (**encargo**); mientras tanto, carga de archivo y captura por RH ⚑.
- Recordatorios: a quien no ha iniciado GC_AVISO_INICIO_ASINC_DIAS días hábiles después del inicio de la ventana, y a quien no ha concluido GC_RECORDATORIO_FIN_ASINC_DIAS días hábiles antes de su fin, con copia a la jefatura ⚑.
- Horas concluidas = horas de las unidades con conclusión al 100 %.

**Porcentaje de asistencia:** GC_ASISTENCIA_PCT = (horas asistidas + horas concluidas) ÷ GC_HORAS.

**Fechas de la persona para la DC-3** (contrato con fechas por persona, Nota de Cerebro 2):

| Modalidad | DC3_FECHA_INICIO | DC3_FECHA_TERMINO |
|---|---|---|
| Presencial y en línea sincrónica | Fecha de la primera sesión del grupo | Fecha de la última sesión del grupo |
| En línea asincrónica | GC_PRIMER_ACCESO de la persona | GC_CONCLUSION_FECHA de la persona |
| Mixta | La primera entre la primera sesión del grupo y el primer acceso de la persona a una unidad ⚑ | La última entre la última sesión del grupo y la conclusión de la última unidad de la persona ⚑ |

### 4.7 Incidencias a Axia RH (G4)

| Hecho | Modalidad | Se envía | Excepción |
|---|---|---|---|
| Falta injustificada a una sesión | Presencial, en línea sincrónica, mixta | Al cerrar el grupo: incidencia «Falta a curso de capacitación», con fecha, curso y sesión | Falta justificada antes del cierre (§4.6) |
| Curso o unidad asincrónica no concluidos al cerrar su ventana | En línea asincrónica, mixta | Incidencia «Curso no concluido en el plazo», con curso, unidad y ventana; aviso a la jefatura | Regla de excusa |

**Regla de excusa del curso o de la unidad asincrónica (decisión del usuario).** No se envía la incidencia, y la inscripción pasa a Excusada con una ventana nueva para el curso o la unidad, si durante la ventana la persona tuvo:
- una incapacidad (cualquier fecha de registro); o
- vacaciones o un permiso cuya fecha de registro en Axia RH es posterior a la fecha de inscripción de la persona en el grupo.

Las vacaciones o permisos registrados antes de la inscripción no excusan. Ventana nueva: la misma duración de la original, a partir del día hábil siguiente al fin de la ausencia ⚑; nuevo aviso. En la mixta, la ventana nueva de una unidad puede terminar después de la última sesión; el grupo se cierra para las demás personas y esa persona se cierra después, con sus fechas ⚑.

**Sesiones perdidas por una ausencia que excusa:** la persona puede reponerlas en otro grupo del mismo curso; la reposición se registra como asistencia de la sesión equivalente ⚑.

El sistema no aplica ninguna medida: Axia RH decide la consecuencia conforme al RIT. La incidencia lleva solo el hecho; no lleva calificaciones ni avances.

### 4.8 Evaluación, GC-4 y cierre

1. **Resultado por persona:** GC_RESULTADO (calificación o texto) y DC3_APROBADA. Requisitos para DC3_APROBADA = Sí, según la modalidad:
   - Presencial y en línea sincrónica: GC_ASISTENCIA_PCT ≥ GC_ASISTENCIA_MIN_PCT.
   - En línea asincrónica: conclusión al 100 % ⚑.
   - Mixta: todas las unidades asincrónicas concluidas y GC_ASISTENCIA_PCT ≥ GC_ASISTENCIA_MIN_PCT ⚑.
   - En todas: el criterio de aprobación del curso.
2. **GC-4:** el sistema genera el PDF con las personas del grupo (presencial, en línea sincrónica y mixta) o del corte (asincrónico); RH lo imprime o lo envía a firma; carga la lista firmada. Sin lista firmada no hay cierre.
3. **Cortes (solo en línea asincrónica; la mixta se cierra por grupo):** cada GC_CORTE_ASINC_DIAS días hábiles desde GC_VENTANA_INICIO y al cerrarse la ventana, el sistema genera un corte con las personas que concluyeron desde el corte anterior. Corte sin personas: no se genera ⚑.
4. **Cierre.** Requisitos, todos bloqueantes: (a) asistencia de cada sesión y conclusión o no conclusión de cada unidad registradas para cada persona; (b) resultado de cada persona que concluyó; (c) GC-4 firmada cargada; (d) con agente externo: consulta al padrón «Activo» anterior al inicio e instructor registrado en la plantilla; (e) nombre y horas válidos. Alerta a RH si no se cierra dentro de GC_CIERRE_PLAZO_DIAS días hábiles después del término o del corte.
5. **Efectos del cierre:**
   - Publica a constancias el evento «curso cerrado» con el contrato 0.2 (§6.1), por grupo o por corte.
   - Entrega a planes y programas el cierre con lista de asistencia por puesto (la «R» del Anexo A) y el número de personas capacitadas.
   - Crea los registros del historial (§4.11).
   - Si GC_SATISFACCION = Sí, envía la GC-6 a cada persona que concluyó.
   - Las no aprobadas y no concluidas vuelven a la bolsa de pendientes del curso (Reasignada al programarse un grupo nuevo) ⚑.

### 4.9 Correcciones

- Un grupo o corte cerrado no se edita. «Corregir resultados» crea una versión nueva de la GC-4 con motivo obligatorio, que se imprime con el párrafo de sustitución; la anterior se conserva.
- **Disparador desde constancias:** cuando constancias anula una DC-3 por aprobación errónea, el sistema abre la corrección del grupo o corte con la persona marcada; RH captura el resultado correcto y carga la GC-4 nueva firmada ⚑.
- Una corrección que cambia DC3_APROBADA de No a Sí publica a constancias un evento «curso cerrado» complementario solo con esa persona ⚑.
- El historial se recalcula.

### 4.10 Capacitación inicial (GC-5)

1. **Apertura:** con el alta (§4.3, punto 4). La sección 1 se llena con los datos de Axia RH y de la copia individual del PPC-3.
2. **Sección 2:** cada tema del PPC-3 es una fila; se llena con las sesiones o la conclusión registradas para ese tema (fechas, horas, quién impartió, modalidad, asistencia, evidencia). Reprogramaciones: fecha original, nueva y motivo (obligatorio). Faltas injustificadas: de §4.6.
3. **Alertas:** tema no impartido en la semana del programa (aviso a RH y al responsable) ⚑; evaluación final no programada cuando falten PPC3_MARGEN_EVALUACION_DIAS días hábiles + 5 para PERIODO_FIN ⚑; evaluación final no capturada al llegar el margen (aviso al responsable, a RH y al equipo de acompañamiento de Axia ⚑).
4. **Evaluación final (registro único, G3):**
   - Si se captura aquí: GC5_RESULTADO, EVAL_FECHA, EVAL_RESUMEN, GC5_EVALUADOR; Axia RH lo lee.
   - Si ya se capturó en el módulo 4 de Axia RH: el GC-5 lo muestra en solo lectura y el botón de captura no aparece.
   - Correcciones: solo en la línea que capturó, con motivo y bitácora ⚑.
   - «Sin evaluación»: solo después de PERIODO_FIN, con motivo obligatorio.
5. **Resultado y constancia:** con «Acredita competencia», el sistema publica a constancias el evento «curso cerrado» del curso de capacitación inicial solo para esa persona, con DC3_APROBADA = Sí, DC3_FECHA_INICIO = FECHA_INICIO, DC3_FECHA_TERMINO = EVAL_FECHA, DC3_HORAS = GC_HORAS y DC3_INSTRUCTOR = PPC3_RESPONSABLE_PUESTO. La GC-4 no aplica: el GC-5 firmado hace sus veces como evidencia del resultado ⚑. Con «No acredita competencia» o «Sin evaluación», no hay evento.
6. **Enterado:** se registra la fecha; firma de la persona en el sistema o carga del GC-5 firmado; con negativa, nombres de dos testigos y carga del documento firmado por ellos.
7. **Salidas:** el GC-5 queda disponible para el F-2 como EXPEDIENTE_CAPACITACION y se publica a Axia RH como CAPACITACION_EVIDENCIA (folio, PDF y resultado). Se puede generar en cualquier momento; cada generación queda en bitácora con su fecha de corte.
8. **Baja de la persona durante el periodo:** el GC-5 se cierra con lo impartido hasta la baja ⚑.

### 4.11 Historial

1. **Registros** (modelo, 0.10): curso del plan (al cierre), curso de capacitación inicial (al capturar el resultado), constancia del agente (al recibir el CSI-2 con cotejo válido), capacidad acreditada (CSI-3), certificación de competencia (registro de constancias), capacitación externa (al reconocerla RH), y cursos no aprobados, no concluidos o con inasistencia (como antecedente).
2. **Vigencia:** GC_VIGENTE_HASTA = DC3_FECHA_TERMINO (o la fecha del registro) + GC_VIGENCIA_MESES; sin meses, «Sin vencimiento». En la capacitación externa, la vigencia la captura RH al reconocerla ⚑. GC_VIGENCIA_ESTADO se calcula a la fecha de consulta: Vigente; Por vencer (dentro de GC_VENCIMIENTO_ALERTA_DIAS); Vencida; Sin vencimiento.
3. **Regla 1 de la DNC y sección C:** «registro vigente» de un tema = al menos un registro que cuente como capacitación vigente (modelo, 0.10) con estado Vigente, Por vencer o Sin vencimiento. Se expone a la DNC como consulta por persona y tema (§6.3).
4. **Anulación:** un registro cuya DC-3 anula constancias sale del cálculo; la bitácora lo conserva.
5. **Vencimientos:** GC_VENCIMIENTO_ALERTA_DIAS días naturales antes del vencimiento de un tema obligatorio (DNC_TEMA_OBLIGATORIO = Sí o capacitación de la matriz de NOM), el sistema propone a RH la primera opción disponible que termine antes del vencimiento, en este orden ⚑:
   1. un grupo ya programado, de cualquier modalidad, de un curso Activo que cubra el tema, con cupo;
   2. un grupo nuevo de un curso asincrónico Activo que cubra el tema (preferencia del usuario por lo asincrónico), con ventana que termine antes del vencimiento;
   3. un grupo nuevo de un curso presencial, en línea sincrónico o mixto que cubra el tema;
   4. si ningún curso Activo cubre el tema: una necesidad por evento (DNC-5) con prioridad A y origen «Vencimiento».
   - RH confirma o elige otra opción; desde ahí aplica §4.4 a §4.8. Aviso a RH y a la jefatura en todos los casos.
6. **Cambio de puesto:** con el evento de Axia RH, el sistema compara el historial con los temas obligatorios del puesto nuevo y propone a la DNC una DNC-5 por cada tema sin registro vigente.
7. **Conservación:** sin borrado al terminar la relación; conforme a la tabla transversal.

### 4.12 Vista «Mi capacitación»

Pantalla del usuario de la persona (boceto: artboard «Persona · Mi capacitación»). Secciones del modelo, 0.11: totales, por hacer (próximas sesiones presenciales o en línea con fecha, horario y lugar o enlace; cursos y unidades asincrónicas en curso con avance, ventana y enlace a la plataforma; opción de negativa del 153-U), cursos recibidos (curso, temas, de quién, dónde, cuándo, horas, resultado, constancia, vigencia), vencimientos, programa de capacitación inicial durante el periodo, y carga de capacitación externa. Solo sus propios datos; sin evaluaciones de la jefatura ni notas de RH.

### 4.13 Capacitación externa

- **Carga por la persona:** desde su vista, archivo (PDF o imagen) y datos básicos (nombre, institución, fechas, horas). Queda «Pendiente de revisar» y avisa a RH.
- **Carga por RH:** mismos datos; puede reconocerla en el acto.
- **Reconocimiento:** RH elige los temas (GC_TEMAS de la capacitación externa, de los identificadores del mapa del puesto o de la matriz), la vigencia, y marca Sí o No con motivo. Con Sí, entra al historial y cuenta para la regla 1. Con No, queda como antecedente y se avisa a la persona ⚑.
- **Desde la DNC:** si la persona declaró en la sección C una capacitación que el historial no tiene, la DNC crea un pendiente «Cargar constancia externa» que se atiende aquí.
- No va al SIRCE.

### 4.14 GC-7

- Botón «Generar historial» en la ficha de la persona (RH) y en la vista de la persona (descarga de su propio historial ⚑).
- Periodo por omisión: desde FECHA_INICIO hasta la fecha de corte; RH puede cambiarlo.
- Se ofrece a la persona al registrarse la baja en Axia RH: el sistema lo genera y lo envía a TRAB_EMAIL ⚑.
- Puede agregarse al expediente de inspección (§7.4).

---

## 5. Alertas

| Alerta | Disparo | Destinatario | Se cierra con |
|---|---|---|---|
| Curso del plan sin programar | Curso del plan sin grupo cuando faltan 20 días hábiles para su fecha en el plan ⚑ | RH | Grupo programado |
| Agente externo sin consulta vigente | Grupo programado sin consulta «Activo» anterior al inicio | RH | Consulta registrada |
| Instructor no registrado | Grupo con agente externo e instructor sin registro en la plantilla | RH | Instructor registrado o cambio de instructor |
| Aviso sin leer | 2 días hábiles sin lectura ⚑ | La persona | Lectura |
| Sesión próxima | GC_RECORDATORIO_SESION_DIAS antes de cada sesión presencial o en línea sincrónica ⚑ | La persona | — |
| Asincrónico sin iniciar | GC_AVISO_INICIO_ASINC_DIAS después del inicio de la ventana del curso o de la unidad | La persona y la jefatura | Primer acceso |
| Asincrónico por vencer | GC_RECORDATORIO_FIN_ASINC_DIAS antes del fin de la ventana del curso o de la unidad sin conclusión | La persona y la jefatura | Conclusión |
| Faltas sin justificar antes del cierre | Al pasar el grupo a Por cerrar con faltas injustificadas provisionales ⚑ | RH y el instructor | Justificación o cierre |
| Curso por cerrar | GC_CIERRE_PLAZO_DIAS después del término o del corte sin cierre | RH | Cierre |
| GC-4 sin firma | Corte o grupo terminado sin lista firmada | RH y el instructor o tutor | Carga de la lista |
| Capacitación inicial | §4.10, punto 3 | RH, responsable del programa y acompañamiento | Tema impartido o evaluación capturada |
| Capacitación obligatoria por vencer | §4.11, punto 5 | RH y jefatura | Inscripción o DNC-5 |
| Capacitación externa pendiente | Carga por la persona | RH | Reconocimiento |

---

## 6. Interfaces

### 6.1 Con constancias y SIRCE
- **Entrega:** evento «curso cerrado» con el contrato 0.2, por grupo, por corte o por persona (capacitación inicial y correcciones); negativas del art. 153-U.
- **Recibe:** estado de cada constancia por persona y curso; CSI-2 con cotejo; resultado del CSI-3 y marca «capacidad acreditada»; certificaciones; anulaciones por aprobación errónea.
- **Fechas por persona en el asincrónico:** el contrato 0.2 tiene DC3_FECHA_INICIO y DC3_FECHA_TERMINO a nivel de curso. Este módulo las entrega por persona en cada evento ⚑; requiere que constancias las lea por persona (corte, sección 4, punto 2).
- F-5, apartado 4: ver §6.4.

### 6.2 Con planes y programas
- Recibe los cursos del plan y los PPC-3 vigentes (§2.2).
- Entrega por cierre: personas capacitadas y lista de asistencia por puesto (la «R» del Anexo A).
- Entrega GC_AGENTE_CLASE para el apartado I.7 del PPC-1.

### 6.3 Con la DNC
- Expone la consulta «registro vigente por persona y tema» (§4.11, punto 3) para la regla 1 y la sección C.
- Propone DNC-5 por vencimiento y por cambio de puesto.
- Recibe el pendiente «Cargar constancia externa» de la sección C.

### 6.4 Con la Comisión
- Entrega para el F-5, apartado 4: CURSO_N, AGENTE_N, HORAS_N y APROBADAS_N por curso cerrado en el periodo ⚑ (la especificación de constancias, §6.2, dice que los escribe constancias; corte, sección 4, punto 1).
- Entrega totales de la GC-6 por curso y agente, sin nombres.
- El GC-5 queda disponible para el F-2.

### 6.5 Con Axia RH (encargos acumulados; no se envían todavía)
- Registro único de la evaluación final de la capacitación inicial (EVAL_FECHA, EVAL_RESUMEN, resultado): la línea que no capturó lo lee y no crea otro.
- Recepción de las incidencias «Falta a curso de capacitación» y «Curso no concluido en el plazo».
- Consulta de incapacidades, vacaciones y permisos con su fecha de registro (§4.7).
- Evento de cambio de puesto (§4.11, punto 6) y evento de baja (§4.14).
- CAPACITACION_EVIDENCIA recibe el GC-5.

### 6.6 Con Axia Plataforma (encargos acumulados)
- Tipo GC en DOC_FOLIO (subtipos 1 a 7); alta del prefijo GC_ en el diccionario único.
- Formato de importación de reportes de plataformas de terceros (asincrónico).
- Vista «Mi capacitación» en el usuario de la persona, con carga de documentos.
- Firma electrónica de la GC-4 por instructores o tutores con usuario ⚑.

### 6.7 Con Axia NOMs (encargo acumulado)
- Identificador estable de cada capacitación de la matriz, con periodicidad y norma, para GC_TEMAS y GC_VIGENCIA_MESES.

---

## 7. Accesos, datos personales, conservación e inspección

### 7.1 Accesos

| Dato | RH | Jefatura | Persona | Comisión | Instructor o tutor |
|---|---|---|---|---|---|
| Catálogo de cursos y agentes | Sí | Lectura ⚑ | No | Lectura ⚑ | No |
| Grupo: inscritos y asistencia | Sí | De su equipo | La suya | Totales | Su grupo ⚑ |
| Resultados por persona (GC-4) | Sí | De su equipo, sin calificación ⚑ | El suyo | Totales | Su grupo ⚑ |
| GC-5 | Sí | De su equipo | El suyo | F-2: coordinación y secretaría | Responsable del programa |
| Historial | Sí | De su equipo, sin CURP | El suyo | Totales | No |
| Capacitación externa | Sí | No | La suya | No | No |
| GC-6 | Totales y respuestas sin nombre | No | La suya | Totales | Totales de su curso ⚑ |

### 7.2 Datos personales
- Resultados, evaluaciones, asistencia y avance son datos personales para la finalidad de capacitación; no salen a otros módulos (§0, punto 9). La finalidad y la remisión de la lista de constancias a la STPS van en el aviso de privacidad para personas trabajadoras (encargo existente a Axia RH).
- Los impresos colectivos (GC-3, GC-4) llevan nombres y puestos, sin CURP; el GC-7 tampoco lleva CURP.
- La GC-6 es anónima en los reportes.

### 7.3 Conservación
Fichas de cursos y agentes con todas sus versiones, consultas al padrón, GC-3, GC-4 (todas las versiones), reportes de plataforma, GC-5, capacitación externa, GC-7 y bitácora: sin borrado automático; conforme a la tabla transversal de conservación; al cumplirse el plazo, «Conservación cumplida» y RH decide ⚑. El Acuerdo STPS (art. 12) pide conservar los objetivos y contenidos de los cursos: el GC-1 con sus versiones los cubre.

### 7.4 Expediente para inspección del módulo
Botón que arma en un PDF, en este orden: índice; por cada curso cerrado del periodo, GC-1 (versión aplicada), GC-2 con la consulta al padrón, GC-3 y GC-4 firmadas; GC-5 de las capacitaciones iniciales del periodo; GC-7 de las personas que RH elija (por ejemplo, las entrevistadas). Alimenta los rubros 4 y 10 del expediente único de la línea.

---

## 8. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Se aprueba un PPC-1 con 8 cursos | 8 cursos Activos en el catálogo con sus temas precargados |
| 2 | Curso con nombre «Primeros auxilios (básico)» | Bloqueo por caracteres prohibidos |
| 3 | Se aprueba la versión 2 de un PPC-3 de 31.5 horas | Curso de capacitación inicial de 32 horas, aviso de redondeo; el de la versión 1 pasa a Baja |
| 4 | RH intenta editar los temas de un curso | No se permite; ofrece dar de baja el curso |
| 5 | Grupo con agente externo sin consulta al padrón | Se programa con alerta; no se cierra |
| 6 | Instructor del agente externo no registrado | Cierre bloqueado |
| 7 | Grupo presencial de 3 sesiones; una persona falta sin incidencia en Axia RH | Falta injustificada; incidencia a Axia RH |
| 8 | La misma falta con incapacidad registrada | Falta justificada; sin incidencia |
| 9 | Persona con 70 % de asistencia y GC_ASISTENCIA_MIN_PCT = 80 | No puede quedar aprobada |
| 10 | Asincrónico: persona concluye el día 4 de la ventana | Entra en el siguiente corte con sus fechas; DC-3 tras el cierre del corte |
| 11 | Asincrónico: persona no concluye; sin ausencias | No concluida; incidencia «Curso no concluido en el plazo» |
| 12 | Asincrónico: vacaciones registradas antes de la inscripción | No excusa; incidencia |
| 13 | Asincrónico: permiso registrado después de la inscripción | Excusada; ventana nueva; sin incidencia |
| 14 | Asincrónico: incapacidad durante la ventana | Excusada; ventana nueva |
| 15 | Corte sin lista firmada | No se cierra; alerta |
| 16 | Persona pulsa «Ya tengo estos conocimientos» | Sale del grupo; constancias abre el CSI-3 |
| 17 | CSI-3 No acreditada | La persona vuelve a pendientes del curso |
| 18 | Constancias anula una DC-3 por aprobación errónea | Corrección abierta; GC-4 versión 2 con motivo; historial recalculado |
| 19 | Alta con capacitación inicial | Inscripción al curso del puesto; GC-5 abierto con la sección 1 llena |
| 20 | Evaluación final capturada en Axia RH | GC-5 la muestra en solo lectura; no permite otra captura |
| 21 | Acredita competencia | Una sola DC-3 por el programa, con FECHA_INICIO y EVAL_FECHA y el responsable como instructor |
| 22 | No acredita competencia | Sin DC-3; GC-5 con el párrafo correspondiente; disponible para el F-2 |
| 23 | Persona se niega a firmar el enterado | Testigos obligatorios; párrafo de negativa |
| 24 | Capacitación de NOM vence en 30 días y hay curso asincrónico | Propuesta de inscripción con ventana antes del vencimiento |
| 25 | Igual, sin curso que cubra el tema | DNC-5 con prioridad A |
| 26 | Cambio de puesto a uno con un tema obligatorio sin registro | DNC-5 propuesta |
| 27 | La persona sube una constancia externa | Pendiente de revisar; no cuenta hasta el reconocimiento |
| 28 | DNC consulta un tema con registro externo reconocido y vigente | «Registro vigente»: la sección C no pregunta |
| 29 | Baja de la persona | GC-7 generado y enviado a su correo; historial conservado |
| 30 | Jefatura abre el historial de su equipo | Sin CURP; sin calificaciones |
| 31 | Cualquier impreso | Sin marcas, sin AXIA ni AEXIS, Arial, cuerpo justificado |
| 32 | Falta marcada como justificada por comisión de trabajo antes del cierre (Nota de Cerebro 9) | Sin incidencia |
| 33 | Grupo mixto de 2 sesiones (4 h) y 1 unidad asincrónica (2 h) en un curso de 6 h | Se programa; si las horas no suman 6, bloqueo |
| 34 | Mixta: asistió a las 2 sesiones y no concluyó la unidad | No aprobada; incidencia «Curso no concluido en el plazo» por la unidad, salvo excusa |
| 35 | Mixta: concluyó la unidad y faltó a 1 de 2 sesiones (50 %) con mínimo 80 % | No aprobada; incidencia por la falta al cierre si sigue injustificada |
| 36 | Mixta aprobada: primera sesión 05/01, unidad concluida 12/01, última sesión 09/01 | DC-3 del 05/01 al 12/01 |
| 37 | En línea sincrónica: conexión de 40 minutos en una sesión de 2 horas | Retardo; RH puede cambiarlo con motivo |
| 38 | Capacitación de NOM por vencer; hay un grupo presencial con cupo que termina antes | Se propone ese grupo antes que abrir uno asincrónico |
| 39 | Cambio de lugar de una sesión después del aviso | Aviso de cambio con registro de lectura |

---

## 9. Pendientes que afectan la programación

1. **Fechas por persona en el contrato 0.2** de constancias (§6.1).
2. **F-5, apartado 4:** quién escribe CURSO_N, AGENTE_N, HORAS_N y APROBADAS_N (§6.4).
3. **Encargos acumulados** de §6.5 a §6.7 (se entregan con el resto de la línea).
4. **Si el curso debe estar entre los registrados del agente externo:** por verificar en el Acuerdo; hoy, aviso.
5. **Reglas ⚑:** requieren confirmación del Cerebro o del programador. Ninguna cambia el texto que se imprime.

---

## 10. Impacto en el sistema

Variables nuevas que define esta especificación (las del modelo están en su apartado «Impacto en el sistema» y no se repiten):

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| GC_GRUPO_ESTADO | Calculada (grupo) | Programado · Convocado · En curso · Por cerrar · Cerrado · Cancelado | §1.2 | Flujo; alertas |
| GC_INSCRIPCION_ESTADO | Calculada (persona en el grupo) | §1.3 | — | Flujo; vista de la persona; incidencias |
| GC_INSCRIPCION_FECHA | Evento (persona en el grupo) | Fecha | Fecha de confirmación de la selección | Regla de excusa (§4.7) |
| GC_AVISO_FECHA, GC_AVISO_LECTURA | Evento (persona en el grupo) | Fechas | — | Recordatorios; bitácora |
| GC_CORTE_NUM, GC_CORTE_FECHA | Evento (corte) | Entero · fecha | — | GC-4 asincrónica; evento «curso cerrado» |
| GC_CANCELACION_MOTIVO ⚑ | Evento (grupo) | Texto | Obligatorio al cancelar | §1.2 |
| GC_SELECCION_MOTIVO ⚑ | Evento (persona) | Texto | Obligatorio al agregar o quitar personas de la propuesta | §4.3 |
| GC_EXCUSA_TIPO | Calculada (persona) | Incapacidad · Vacaciones · Permiso | Según §4.7 | Excusada; ventana nueva |
| GC_EXT_ESTADO | Evento (capacitación externa) | Pendiente de revisar · Reconocida · No reconocida | — | §4.13; historial |
| GC_EXT_CARGO | Evento | Persona · RH | — | §4.13 |
| GC_EXT_VIGENTE_HASTA ⚑ | Evento (RH) | Fecha o vacío | Al reconocer | Historial |
| GC_AVISO_INICIO_ASINC_DIAS ⚑, GC_RECORDATORIO_FIN_ASINC_DIAS ⚑ | Configuración propia de Axia CYA | Entero (días hábiles) | 3 y 3; ≥ 1 | Recordatorios del curso o de la unidad asincrónica |
| GC_RECORDATORIO_SESION_DIAS ⚑ | Configuración propia de Axia CYA | Entero (días hábiles) | 1; 0 lo desactiva | Recordatorio de sesión |
| GC_SESION_HORAS | Evento (sesión) | Decimal | > 0; con las unidades, suma GC_HORAS | Horas asistidas; validación del grupo |
| GC_UNIDAD_NUM, GC_UNIDAD_NOMBRE, GC_UNIDAD_HORAS, GC_UNIDAD_VENTANA_INICIO, GC_UNIDAD_VENTANA_FIN | Evento (unidad asincrónica de un grupo mixto) | Entero · texto · decimal · fechas | Al menos una en la mixta; fin ≥ inicio | §4.3; §4.6; §4.7; GC-3 asincrónica por unidad |
| GC_FALTA_JUSTIFICACION_MOTIVO, GC_FALTA_JUSTIFICACION_EVIDENCIA | Evento (persona y sesión) | Texto · archivo o texto | Motivo obligatorio al marcar (Nota de Cerebro 9) | Falta justificada; incidencia al cierre |
