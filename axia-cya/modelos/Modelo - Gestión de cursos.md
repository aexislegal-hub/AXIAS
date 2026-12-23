# Modelo - Gestión de cursos

Línea: Axia CYA (módulo 5, Gestión de cursos). **Versión 1.1 del 07/12/2026.** La v1.0 fue aprobada por el usuario en revisión final el 06/12/2026. Cambio de la v1.1 (decisión del usuario G10): el módulo contempla por igual las modalidades presencial, en línea sincrónica, en línea asincrónica y mixta (0.4, 0.6, 0.7, 0.10, GC-3, GC-4 e «Impacto en el sistema»). Decisiones G1 a G10 del corte.

Convenciones: variables en MAYÚSCULAS_CON_GUION_BAJO y, en el texto, {{VARIABLE}}. Texto condicional: [SI condición] … [FIN SI]. Las marcas nunca se imprimen. «la Empresa»; «la Persona Trabajadora» en los documentos individuales; «las personas trabajadoras» en los colectivos. Arial. Los documentos que recibe el cliente no llevan marca AXIA ni AEXIS. Prefijo propio: GC_ (por verificar en el diccionario único antes del alta). Cuerpo del texto justificado; títulos, subtítulos, tablas y bloques de firma conservan su alineación.

Fuentes: LFT (texto de la Cámara de Diputados, última reforma DOF 14-05-2026, aportado por el usuario; cotejados el 06/12/2026 los arts. 39-B, 153-A, 153-D, 153-G, 153-U y 153-V); Acuerdo STPS del 14/06/2013, arts. 2 (agentes capacitadores), 12 (conservación de objetivos y contenidos de los cursos) y 24 (constancias; tutor en línea), con sus reformas; contrato de datos del curso cerrado («Modelo - Constancias y SIRCE», 0.2); «Modelo - Planes y programas» (PPC-1, I.6 y I.9; PPC-3); «Modelo - DNC» (0.4, sección C; 0.5, regla 1); «Referencia - Inspección en capacitación» (sección 3).

---

## 0. Notas para el sistema (no se imprimen)

### 0.1 Alcance

Este módulo administra el catálogo de cursos y de agentes capacitadores, la convocatoria, la asistencia, la evaluación y el cierre de cada curso, el expediente de la capacitación impartida en la capacitación inicial y el historial de capacitación de cada persona. No arma el plan (planes y programas), no emite constancias ni reporta al SIRCE (constancias y SIRCE) y no imparte cursos en la plataforma (etapa futura): los cursos asincrónicos se imparten en la plataforma del agente o de la Empresa y aquí se registran.

### 0.2 Documentos del modelo

| Núm. | Documento | Tipo | Se genera cuando |
| --- | --- | --- | --- |
| GC-1 | Ficha del curso | Interno; se conserva y se exhibe | Alta de un curso en el catálogo, incluido el curso de capacitación inicial de cada puesto (0.3) |
| GC-2 | Ficha del agente capacitador | Interno | Alta de un agente o instructor |
| GC-3 | Registro de asistencia | Colectivo (sesiones) o individual (unidades asincrónicas) | Cada sesión presencial o en línea sincrónica; cada unidad asincrónica, al concluir cada persona |
| GC-4 | Lista de resultados | Colectivo | Al terminar la evaluación de un grupo (presencial, en línea sincrónica, mixta) o de cada corte (en línea asincrónica) (0.6) |
| GC-5 | Expediente de la capacitación impartida | Individual | Cada persona con PRUEBA_OPCION = Capacitación inicial |
| GC-6 | Evaluación de satisfacción | Individual, opcional | Al cierre del curso, con GC_SATISFACCION = Sí |
| GC-7 | Historial de capacitación | Individual | A solicitud de la persona o de RH, en el expediente de inspección y al terminar la relación |

Sin documento propio: el aviso del curso (notificación del sistema con registro de lectura; decisión 7 de planes y programas), la negativa del art. 153-U (este módulo registra el hecho y constancias genera el CSI-3) y la vista de la persona (pantalla, 0.11).

Folios: DOC_FOLIO de Axia Plataforma con el tipo GC y los subtipos 1 a 7.

### 0.3 Tipos de curso (G1)

| Tipo | Origen | Constancia |
| --- | --- | --- |
| Curso del plan | Curso del PPC-1 o de un PPC-4 | Una DC-3 por persona aprobada en cada curso. Cada curso es independiente, con su propia justificación y evidencia |
| Curso de capacitación inicial | PPC-3 vigente del puesto, como un solo curso; sus temas son unidades del curso | **Una sola DC-3 al final del programa**, solo si la persona acredita competencia en la evaluación final (G2) |
| Curso de agente con constancia propia | Curso del plan impartido por un agente externo que expide su DC-3 | CSI-2 de constancias (DC3_EXPIDE_AGENTE = Sí) |

El curso de capacitación inicial se crea solo en el catálogo al aprobarse cada versión del PPC-3. Gestión de cursos completa los datos que el SIRCE exige y que el PPC-3 no contiene (nombre válido, área temática, objetivo, modalidad); no los agrega al PPC-3.

### 0.4 Modalidades (G6 y G10)

| GC_MODALIDAD | Clave del SIRCE (DC3_MODALIDAD) | Evidencia de asistencia |
| --- | --- | --- |
| Presencial | Presencial | Lista por sesión firmada (GC-3) |
| En línea sincrónica | En línea | Lista por sesión con el registro de conexión de la plataforma |
| En línea asincrónica | En línea | Reporte de la plataforma por persona: primer acceso, avance, conclusión y tiempo registrado (GC-3, variante asincrónica) |
| Mixta | Mixta | Lista por sesión (variante de sesiones del GC-3) y reporte de la plataforma por unidad asincrónica (variante asincrónica del GC-3) |

**Las cuatro modalidades se tratan por igual (G10).** Todas siguen el mismo ciclo (0.6), generan la misma constancia y alimentan el mismo historial; cambian la forma de programar, la evidencia de asistencia, las faltas y las fechas de la DC-3.

**Curso presencial y en línea sincrónico.** Se programa por sesiones, cada una con fecha, horario, horas y lugar (presencial) o enlace de la plataforma (en línea). La evidencia es la lista firmada (presencial) o el registro de conexión de la plataforma (en línea). La DC-3 lleva como periodo la primera y la última sesión del grupo.

**Curso mixto.** Combina sesiones (presenciales o en línea sincrónicas) con unidades asincrónicas. Cada unidad tiene sus horas y su ventana dentro del periodo del grupo; las horas de sesiones y unidades suman las horas del curso. Para aprobar, la persona debe cubrir la asistencia mínima en las sesiones, concluir todas las unidades y cumplir el criterio de aprobación. El grupo se cierra completo, no por cortes. La DC-3 lleva como inicio la primera actividad de la persona y como término la última.

**Curso asincrónico.** Se programa con una ventana (GC_VENTANA_INICIO, GC_VENTANA_FIN). Cada persona lo hace a su ritmo dentro de la ventana. En el curso asincrónico basta el nombre del tutor en línea (Acuerdo, art. 24, fr. IV, inciso c, num. 5). Decisión del usuario G5: el curso puede tomarse dentro o fuera de la jornada, sin convenio y sin validación.

**Cursos en la plataforma.** La emisión automática de la DC-3 al terminar un curso en línea corresponde al módulo de cursos en la plataforma (etapa futura). En este módulo, el curso asincrónico se cierra por corte (0.6, punto 6), igual que los demás, con la lista de resultados firmada por el tutor o el agente.

### 0.5 Reglas del catálogo

- **Nombre del curso:** sin los caracteres que rechaza el SIRCE (lista del contrato 0.2). Se valida al dar de alta el curso; el nombre es el mismo en la DC-3 y en el aviso.
- **Horas:** enteras. En el curso de capacitación inicial, GC_HORAS = PPC3_HORAS_TOTAL **redondeado al entero superior** (decisión del usuario), con aviso a RH cuando haya redondeo.
- **Temas que cubre (GC_TEMAS):** cada curso declara los temas que cubre, con los mismos identificadores de los temas del mapa del puesto de la DNC y de la matriz de Axia NOMs. Se precargan de las necesidades vinculadas al curso en el plan y de la capacitación de la matriz que atiende. **Los temas de un curso no se editan (G9):** si no corresponden, RH da de baja el curso con motivo y da de alta otro. La baja no borra el curso de los grupos ya impartidos ni del historial. Es la llave del historial por tema (0.10).
- **Agente externo:** las instituciones, escuelas u organismos especializados, los instructores independientes **y su personal docente** deben estar autorizados y registrados por la STPS (art. 153-A, tercer párrafo, LFT). Antes de programar el curso, RH registra la consulta del padrón de la STPS con fecha, estatus y evidencia (GC-2). No se puede cerrar el curso si el agente no tiene estatus «Activo» a la fecha de inicio o si el instructor no aparece en su plantilla registrada. Si el curso no aparece entre los registrados del agente, aviso no bloqueante (por verificar si es requisito).
- **Agente interno:** el agente es la Empresa (DC3_AGENTE_NOMBRE = PATRON_RAZON_SOCIAL), que capacita por conducto de personal propio (art. 153-A, segundo párrafo); el instructor es una persona trabajadora o la persona que la Empresa designe.
- **Vigencia del curso:** GC_VIGENCIA_MESES (vacía = sin vencimiento). Si el curso atiende una capacitación de la matriz de Axia NOMs, se precarga con la periodicidad de la matriz. Alimenta el historial y la regla 1 de brechas de la DNC.

### 0.6 Ciclo del curso

1. **Programación.** Gestión de cursos recibe los cursos del plan aprobado (especificación de planes y programas, §10.4) o el curso de capacitación inicial (0.3). RH crea uno o varios grupos según la modalidad (0.4): sesiones, ventana, o sesiones y unidades; con lugar o plataforma, instructor y cupo.
2. **Selección.** El sistema propone a las personas de los puestos destinatarios en el orden de PPC_CRITERIOS_SELECCION (PPC-1, I.6). RH confirma.
3. **Aviso.** PPC_AVISO_DIAS días hábiles antes de la primera actividad del grupo (primera sesión o inicio de la ventana), el sistema avisa a cada persona en su usuario y por correo, con registro de lectura. El aviso dice nombre del curso, fechas o ventana, lugar o plataforma, horas, instructor y las obligaciones del art. 153-D (asistir puntualmente, atender las indicaciones de quien imparte y cumplir el programa, y presentar las evaluaciones requeridas).
4. **Negativa del art. 153-U.** Desde el aviso, la persona puede manifestar que tiene los conocimientos necesarios para su puesto y el inmediato superior. El sistema la saca del grupo y envía el registro a constancias, que abre el CSI-3.
5. **Asistencia** (GC-3) y **evaluación** (GC-4).
6. **Cierre.** Dentro de GC_CIERRE_PLAZO_DIAS días hábiles después del término del grupo (presencial, en línea sincrónica y mixta) o de cada corte (en línea asincrónica), RH cierra el curso. Requisitos: asistencia o conclusión registrada, resultados capturados, GC-4 firmada y cargada, agente externo e instructor verificados (0.5). El cierre publica el evento «curso cerrado» con el contrato 0.2. En el curso asincrónico, las fechas de inicio y término de cada persona son las de su primer acceso y su conclusión.

### 0.7 Faltas (G4)

- Falta injustificada a una sesión (presencial, en línea sincrónica o sesión de un curso mixto): se envía a Axia RH como incidencia, con su fecha, al cerrar el grupo. Una falta justificada (incapacidad, vacaciones o permiso registrados en Axia RH, o justificada por RH o el instructor con motivo y evidencia antes del cierre) no se envía; la persona puede reponer la sesión en otro grupo.
- Curso asincrónico, o unidad asincrónica de un curso mixto, no concluidos al cerrarse su ventana (decisión del usuario, G4 modificada): se envía a Axia RH como incidencia «Curso no concluido en el plazo», con el nombre del curso y la ventana, para la llamada de atención que prevea el Reglamento Interior de Trabajo; aviso a la jefatura. Este módulo no aplica la medida: solo envía el hecho (incumplimiento del art. 153-D, fracciones I y II). No se envía, y se le abre una ventana nueva, si durante la ventana la persona tuvo una incapacidad, o vacaciones o un permiso que se registraron en Axia RH después de asignarle el curso. Las vacaciones o permisos ya programados al asignarle el curso no la excusan: pudo concluirlo antes de ausentarse (decisión del usuario).
- Ninguna evaluación ni resultado sale a los módulos de disciplina, terminación o evaluación del desempeño, salvo el resultado de la capacitación inicial (GC-5), que va al F-2 y a Axia RH.

### 0.8 Capacitación inicial (G2 y G3)

- El curso de capacitación inicial es el PPC-3 vigente del puesto a la fecha de alta de la persona (la versión que recibió en su copia individual).
- La evaluación final es la evaluación de competencia del art. 39-B («de no acreditar competencia el trabajador, a juicio del patrón, tomando en cuenta la opinión de la Comisión […] así como la naturaleza de la categoría o puesto») y es un **registro único** por persona y periodo: se captura en el GC-5 o en el módulo 4 de Axia RH (EVAL_FECHA, EVAL_RESUMEN), y la otra línea lo lee. La línea que no lo capturó no puede crear otro; las correcciones quedan en bitácora.
- Ese resultado es el resultado del curso: con «Acredita competencia», DC3_APROBADA = Sí y se emite una sola DC-3; con «No acredita competencia», no hay DC-3.
- Fechas de la DC-3: inicio = FECHA_INICIO; término = fecha de la evaluación final.
- Instructor de la DC-3: la persona responsable de coordinar el programa (PPC3_RESPONSABLE_PUESTO); las personas que impartieron cada tema constan en el GC-5.
- Salidas: el F-2 selecciona el GC-5 como EXPEDIENTE_CAPACITACION; Axia RH lo recibe como CAPACITACION_EVIDENCIA.

### 0.9 Pendientes de verificación

- Si la DC-3 de un agente externo exige que el curso esté entre los registrados del agente (Acuerdo STPS).
- Acuerdo de simplificación de la STPS de mayo de 2026: fecha de publicación (corte, sección 3).

### 0.10 Historial de capacitación (encargo 4)

**Una sola fuente.** El historial se arma con los registros de este módulo y los que devuelve constancias; nadie lo captura por separado. Lo leen la DNC, la vista de la persona (0.11), el GC-7 y el expediente de inspección, así que todos muestran lo mismo.

**Registros que entran al historial de cada persona:**

| Tipo de registro | Fuente | Cuenta como capacitación vigente en sus temas |
| --- | --- | --- |
| Curso del plan | Cierre del curso (0.6) | Solo si aprobó |
| Curso de capacitación inicial | GC-5 | Solo si acreditó competencia |
| Constancia del agente | CSI-2 de constancias | Sí, con cotejo «Coincide» o diferencias justificadas |
| Capacidad acreditada (art. 153-U) | CSI-3 de constancias | Sí, en los temas del curso al que se negó |
| Certificación de competencia | Registro de constancias | Sí, en los temas ligados a la norma |
| Capacitación externa | Carga de RH (0.12) | Solo si RH la reconoce |
| Curso no aprobado, no concluido o con inasistencia | Cierre del curso | No; queda como antecedente |

**Datos de cada registro:** curso, temas que cubre, agente, instructor o tutor, lugar o plataforma, modalidad, fechas de inicio y término, horas, resultado, constancia (folio y estado que devuelve constancias: por emitir, en firma, entregada, anulada), vigencia hasta y estado de vigencia.

**Vigencia.** GC_VIGENTE_HASTA = fecha de término + GC_VIGENCIA_MESES del curso (vacía = sin vencimiento). Estado: Vigente · Por vencer (dentro de GC_VENCIMIENTO_ALERTA_DIAS) · Vencida · Sin vencimiento. Un registro anulado por constancias (corrección de aprobación errónea) sale del cálculo y se conserva en la bitácora.

**Regla 1 de la DNC.** Un tema obligatorio por ley o NOM tiene «registro vigente» para una persona si existe al menos un registro del historial que cuente como capacitación vigente en ese tema, con estado Vigente, Por vencer o Sin vencimiento a la fecha de consulta. La sección C del cuestionario usa la misma regla para decidir si pregunta.

**Vencimientos.** GC_VENCIMIENTO_ALERTA_DIAS días naturales antes de que venza una capacitación obligatoria por ley o NOM, el sistema avisa a RH y a la jefatura y propone la primera opción que termine antes del vencimiento: un grupo ya programado de cualquier modalidad con cupo; si no lo hay, un grupo nuevo de un curso asincrónico que cubra el tema; si no lo hay, un grupo nuevo de un curso de otra modalidad. RH confirma. Si la persona no cumple, aplica 0.7. Si el catálogo no tiene un curso que cubra el tema, el sistema propone una necesidad por evento (DNC-5) con prioridad A.

**Cambio de puesto.** El historial sigue a la persona. Al cambiar de puesto, el sistema compara su historial con los temas obligatorios del puesto nuevo y propone las necesidades faltantes como DNC-5.

**Conservación.** El historial no se borra al terminar la relación de trabajo; se conserva con la tabla transversal de conservación.

### 0.11 Vista de la persona: «Mi capacitación» (encargo 5)

Pantalla en el usuario de la persona, en lenguaje sencillo, pensada para que pueda contestar las preguntas que hace el inspector («Referencia - Inspección en capacitación», sección 3): qué cursos recibió, de quién, dónde, cuándo y de qué temas.

| Sección | Contenido |
| --- | --- |
| Cursos recibidos | Por cada registro del historial: nombre del curso, temas, quién lo impartió (agente e instructor), dónde (lugar o plataforma), cuándo (fechas), horas y resultado (Aprobado · No aprobado · No concluido) |
| Mis constancias | DC-3 entregadas para consultar y descargar; constancias del agente; certificaciones; capacidad acreditada |
| Vencimientos | Capacitaciones obligatorias con su fecha de vencimiento |
| Próximos cursos | Cursos a los que está convocada: sesiones con fecha, horario y lugar o enlace; unidades asincrónicas con su ventana y plataforma |
| Mi programa de capacitación inicial | Solo durante el periodo: programa recibido, temas cubiertos y fecha de la evaluación final |

Totales al inicio: número de cursos recibidos, horas y fecha del último curso. La persona no ve calificaciones de otras personas, ni la evaluación que haga su jefatura (DNC), ni notas internas de RH; sí ve su propio resultado de cada curso y el de su capacitación inicial (que conoce por el enterado del GC-5).

**Accesos al historial:** la persona, el suyo; la jefatura inmediata, el de su equipo, sin CURP; RH, todo; la Comisión, solo totales por curso, puesto y área, sin nombres (Base 3); el inspector, por medio del GC-7 y del expediente de inspección.

### 0.12 Capacitación externa

- **Qué es:** capacitación que la persona recibió fuera de los cursos de la Empresa (empleos anteriores, estudios por su cuenta) y que acredita con un documento. Incluye el caso de la DNC: la persona declara en la sección C una capacitación que el historial no registra (Nota de Cerebro 6 de la especificación de la DNC).
- **Carga:** RH carga el documento y captura institución o agente, fechas, horas y temas. La persona puede adjuntar el documento desde su vista, y RH lo revisa.
- **Reconocimiento:** RH decide si la reconoce para los temas indicados (GC_EXT_RECONOCIDA), con fecha, usuario y motivo. Mientras no la reconozca, no cuenta para la regla 1 de la DNC y la necesidad sigue abierta.
- **No va al SIRCE:** no es una constancia expedida por la Empresa. Las certificaciones de competencia se registran en constancias (hoja NORMAS).

---

## GC-1. Ficha del curso

**FICHA DEL CURSO**

Folio: {{GC_FOLIO}} · Versión {{GC_VERSION}} · Alta: {{GC_FECHA_ALTA}}

| Dato | Valor |
| --- | --- |
| Nombre del curso | {{GC_NOMBRE}} |
| Tipo | {{GC_TIPO}} |
| Plan o programa al que pertenece | [SI GC_TIPO = Curso del plan] {{PPC_FOLIO}}, curso {{PPC_CURSO_CLAVE}} [FIN SI][SI GC_TIPO = Capacitación inicial] Programa de capacitación inicial del puesto {{PUESTO}}, {{PPC3_FOLIO}}, versión {{PPC3_VERSION}} [FIN SI] |
| Justificación | {{GC_JUSTIFICACION}} (origen: {{GC_ORIGEN}}) |
| Objetivo | {{GC_OBJETIVO}} |
| Contenido | {{GC_CONTENIDO}} |
| Temas que cubre | {{GC_TEMAS}} |
| Duración | {{GC_HORAS}} horas |
| Modalidad | {{GC_MODALIDAD}} |
| Área temática (catálogo del SIRCE) | {{DC3_AREA_TEMATICA}} |
| Objetivo de la capacitación (catálogo del SIRCE) | {{DC3_OBJETIVO}} |
| Agente capacitador | {{DC3_AGENTE_NOMBRE}} ({{DC3_AGENTE_TIPO}}) [SI DC3_AGENTE_TIPO = Externo] · registro {{DC3_AGENTE_REGISTRO}} [FIN SI] |
| Instructor o tutor | {{DC3_INSTRUCTOR}} |
| Evaluación | {{GC_EVAL_INSTRUMENTO}} |
| Criterio de aprobación | {{GC_CRITERIO}} [SI GC_ASISTENCIA_MIN_PCT > 0] y asistencia mínima de {{GC_ASISTENCIA_MIN_PCT}} % de las horas del curso [FIN SI] |
| Norma o estándar de competencia | {{PPC_CURSO_NORMA}} |
| Vigencia | [SI GC_VIGENCIA_MESES con dato] {{GC_VIGENCIA_MESES}} meses desde la conclusión [FIN SI][SI GC_VIGENCIA_MESES vacía] Sin vencimiento [FIN SI] |
| Constancia | [SI DC3_EXPIDE_AGENTE = Sí] La expide el agente capacitador [FIN SI][SI DC3_EXPIDE_AGENTE = No] La expide la Empresa [FIN SI] |

[SI GC_TIPO = Capacitación inicial]
**Unidades del curso.** Los temas del programa de capacitación inicial son unidades de este curso: {{PPC3_TEMA}} ({{PPC3_TEMA_HORAS}} horas). La aprobación del curso depende de la evaluación final de competencia del programa.
[FIN SI]

Nota de uso: la ficha se conserva con su versión. Un cambio en el objetivo, el contenido, los temas, las horas o el criterio crea una versión nueva; los grupos ya programados conservan la versión con la que se programaron.

---

## GC-2. Ficha del agente capacitador

| Dato | Valor |
| --- | --- |
| Tipo | {{DC3_AGENTE_TIPO}} (Interno · Externo · Otro) |
| Nombre o razón social | {{DC3_AGENTE_NOMBRE}} |
| RFC (externo) | {{DC3_AGENTE_RFC}} |
| Número de registro ante la STPS (externo) | {{DC3_AGENTE_REGISTRO}} |
| Tipo de proveedor | {{GC_AGENTE_CLASE}} (agente registrado · proveedor de bienes o servicios · instructor extranjero · capacitación en el extranjero · plataforma en línea) |
| Consultas al padrón de la STPS | Fecha {{GC_PADRON_FECHA}} · estatus {{GC_PADRON_ESTATUS}} · evidencia {{GC_PADRON_EVIDENCIA}} |
| Instructores | {{GC_INSTRUCTOR_NOMBRE}} · [SI agente externo] registrado en la plantilla del agente: {{GC_INSTRUCTOR_REGISTRADO}} [FIN SI] |
| Cursos registrados del agente | {{GC_AGENTE_CURSOS}} |

Nota de uso: la clase del proveedor alimenta el apartado I.7 del PPC-1 (cursos por adquisición de bienes o servicios, instructores extranjeros o capacitación en el extranjero). Las consultas al padrón se conservan todas; el cierre de un curso usa la más reciente anterior a su fecha de inicio. Con agente externo, el instructor no registrado en la plantilla del agente impide cerrar el curso (art. 153-A, tercer párrafo).

---

## GC-3. Registro de asistencia

### Variante de sesiones (presencial, en línea sincrónica o sesión de un curso mixto)

**LISTA DE ASISTENCIA**

Curso: {{GC_NOMBRE}} · Grupo {{GC_GRUPO}} · Sesión {{GC_SESION_NUM}} de {{GC_SESIONES_TOTAL}}
Fecha: {{GC_SESION_FECHA}} · Horario: {{GC_SESION_HORARIO}} · Lugar o plataforma: {{GC_SESION_LUGAR}}
Instructor o tutor: {{DC3_INSTRUCTOR}}

| Núm. | Nombre | Puesto | Firma o registro de conexión | Asistencia |
| --- | --- | --- | --- | --- |
| {{N}} | {{TRAB_NOMBRE}} | {{PUESTO}} | | {{GC_ASISTENCIA}} |

Valores de asistencia: Asistió · Falta justificada · Falta injustificada · Retardo.

Firma del instructor o tutor: ____________

### Variante asincrónica (curso asincrónico o unidad de un curso mixto)

**REGISTRO DE AVANCE Y CONCLUSIÓN**

| Dato | Valor |
| --- | --- |
| Persona | {{TRAB_NOMBRE}} · {{PUESTO}} |
| Curso y plataforma | {{GC_NOMBRE}} [SI GC_MODALIDAD = Mixta] · unidad {{GC_UNIDAD_NUM}}: {{GC_UNIDAD_NOMBRE}} [FIN SI] · {{GC_PLATAFORMA}} |
| Ventana | [SI GC_MODALIDAD = Mixta] {{GC_UNIDAD_VENTANA_INICIO}} a {{GC_UNIDAD_VENTANA_FIN}} [FIN SI][SI GC_MODALIDAD = En línea asincrónica] {{GC_VENTANA_INICIO}} a {{GC_VENTANA_FIN}} [FIN SI] |
| Primer acceso | {{GC_PRIMER_ACCESO}} |
| Conclusión | {{GC_CONCLUSION_FECHA}} |
| Avance | {{GC_AVANCE_PCT}} % |
| Tiempo registrado en la plataforma | {{GC_TIEMPO_REGISTRADO}} |
| Reporte de la plataforma | {{GC_REPORTE_ARCHIVO}} |

Nota de uso: el reporte de la plataforma es la evidencia; el sistema lo importa o RH lo carga. El tiempo registrado es informativo: las horas del curso son las de la ficha (GC-1).

---

## GC-4. Lista de resultados

**LISTA DE RESULTADOS DEL CURSO «{{GC_NOMBRE}}»**

Grupo: {{GC_GRUPO}} · Periodo: {{DC3_FECHA_INICIO}} a {{DC3_FECHA_TERMINO}} · Duración: {{GC_HORAS}} horas
Agente capacitador: {{DC3_AGENTE_NOMBRE}} · Instructor o tutor: {{DC3_INSTRUCTOR}}

Evaluación aplicada: {{GC_EVAL_INSTRUMENTO}}. Criterio de aprobación: {{GC_CRITERIO}}.

| Núm. | Nombre | Puesto | Asistencia (%) | Calificación o resultado | Aprobó |
| --- | --- | --- | --- | --- | --- |
| {{N}} | {{TRAB_NOMBRE}} | {{PUESTO}} | {{GC_ASISTENCIA_PCT}} | {{GC_RESULTADO}} | {{DC3_APROBADA}} |

Hago constar que las personas relacionadas recibieron el curso indicado y fueron evaluadas conforme al criterio de aprobación señalado, con los resultados que aparecen en esta lista.

{{DC3_INSTRUCTOR}} [SI DC3_AGENTE_TIPO = Externo] por {{DC3_AGENTE_NOMBRE}} [FIN SI]

Firma: ____________ Fecha: {{GC_RESULTADOS_FECHA}}

[SI GC_LISTA_VERSION > 1]
Esta lista sustituye a la versión {{GC_LISTA_VERSION_ANTERIOR}} del {{GC_LISTA_FECHA_ANTERIOR}}. Motivo: {{GC_LISTA_MOTIVO}}.
[FIN SI]

Notas de uso: (1) Es la lista firmada que exige el contrato 0.2; sin ella el grupo o el corte no se cierra. En el curso mixto se genera una por grupo, con la asistencia de las sesiones y la conclusión de las unidades. (2) En el curso asincrónico se genera por corte, cada GC_CORTE_ASINC_DIAS días hábiles o al cerrarse la ventana, con las personas que concluyeron en el corte y las fechas de cada una. (3) Una corrección (por ejemplo, porque constancias anuló una DC-3 por aprobación errónea) crea una versión nueva con motivo; la anterior se conserva. (4) En el curso de capacitación inicial no se usa: el resultado está en el GC-5.

---

## GC-5. Expediente de la capacitación impartida

**EXPEDIENTE DE LA CAPACITACIÓN INICIAL IMPARTIDA**

{{PATRON_RAZON_SOCIAL}} (la «Empresa») · Folio: {{GC5_FOLIO}}

**1. Datos de la relación de trabajo**

| Dato | Valor |
| --- | --- |
| Persona Trabajadora | {{TRAB_NOMBRE}} |
| Puesto | {{PUESTO}} · {{AREA}} · {{CENTRO_NOMBRE}} |
| Fecha de ingreso | {{FECHA_INICIO}} |
| Fin del periodo de capacitación inicial | {{PERIODO_FIN}} |
| Programa entregado | {{PPC3_FOLIO}}, versión {{PPC3_VERSION}}, recibido el {{PPC3_FECHA_RECEPCION}} |
| Responsable de coordinar el programa | {{PPC3_RESPONSABLE_PUESTO}} |

**2. Capacitación impartida**

| Núm. | Tema | Fechas | Horas | Impartió | Modalidad | Asistencia o conclusión | Evidencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| {{PPC3_TEMA_NUM}} | {{PPC3_TEMA}} | {{GC5_TEMA_FECHAS}} | {{GC5_TEMA_HORAS}} | {{GC5_TEMA_IMPARTIO}} | {{GC5_TEMA_MODALIDAD}} | {{GC5_TEMA_ASISTENCIA}} | {{GC5_TEMA_EVIDENCIA}} |

Horas impartidas: {{GC5_HORAS_IMPARTIDAS}} de {{PPC3_HORAS_TOTAL}} programadas.

[SI GC5_REPROGRAMACIONES > 0]
Reprogramaciones: {{GC5_REPROGRAMACION_DETALLE}} (tema, fecha original, fecha nueva y motivo).
[FIN SI]

[SI GC5_FALTAS_INJUSTIFICADAS > 0]
Faltas injustificadas: {{GC5_FALTAS_DETALLE}}.
[FIN SI]

[SI PPC3_EVAL_INTERMEDIA = Sí]
**3. Evaluación de avance**

Aplicada el {{GC5_EVAL_INTERMEDIA_FECHA}} con {{PPC3_EVAL_INTERMEDIA_INSTRUMENTO}}. Resultado: {{GC5_EVAL_INTERMEDIA_RESULTADO}}. [SI GC5_EVAL_INTERMEDIA_RETRO con dato] Retroalimentación a la Persona Trabajadora: {{GC5_EVAL_INTERMEDIA_RETRO}}. [FIN SI]
[FIN SI]

**4. Evaluación final de competencia**

| Dato | Valor |
| --- | --- |
| Fecha | {{EVAL_FECHA}} |
| Instrumento | {{PPC3_EVAL_FINAL_INSTRUMENTO}} |
| Criterio | La Persona Trabajadora acredita competencia cuando {{PPC3_CRITERIO}} |
| Evaluó | {{GC5_EVALUADOR}} |
| Resultado | {{GC5_RESULTADO}} |
| Fundamento del resultado | {{EVAL_RESUMEN}} |

[SI GC5_RESULTADO = Acredita competencia]
La Persona Trabajadora acreditó competencia para la actividad del puesto. Se le expide la constancia de competencias o de habilidades laborales {{DC3_FOLIO}}.
[FIN SI]
[SI GC5_RESULTADO = No acredita competencia]
La Persona Trabajadora no acreditó competencia para la actividad del puesto conforme al criterio del programa que recibió al inicio de su relación de trabajo. No se expide constancia de competencias o de habilidades laborales.
[FIN SI]
[SI GC5_RESULTADO = Sin evaluación]
La evaluación final no se aplicó antes del {{PERIODO_FIN}}. Motivo: {{GC5_SIN_EVALUACION_MOTIVO}}.
[FIN SI]

**5. Enterado de la Persona Trabajadora**

La Persona Trabajadora conoció el resultado de la evaluación final el {{GC5_ENTERADO_FECHA}}.

Firma de la Persona Trabajadora: ____________

[SI GC5_ENTERADO_NEGATIVA = Sí]
La Persona Trabajadora se negó a firmar el enterado. Se le dio a conocer el resultado el {{GC5_ENTERADO_FECHA}} en presencia de {{GC5_TESTIGO_1}} y {{GC5_TESTIGO_2}}, que firman.
[FIN SI]

**6. Firmas**

{{PPC3_RESPONSABLE_PUESTO}}, responsable de coordinar el programa · {{GC5_FIRMA_RH}}, por la Empresa

Anexos: copia individual del programa con acuse; registros de asistencia o conclusión de cada tema; instrumento de la evaluación final aplicado; [SI GC5_RESULTADO = Acredita competencia] constancia {{DC3_FOLIO}} [FIN SI].

Notas de uso: (1) La sección 4 es el registro único de la evaluación final (0.8). (2) Con «Sin evaluación», el expediente se genera igual: acredita la capacitación impartida aunque falte la evaluación. (3) El resultado y su fundamento son datos personales; solo los ven RH, la jefatura inmediata, la persona y, en el F-2, la coordinación y la secretaría de la Comisión.

---

## GC-6. Evaluación de satisfacción (opcional)

**EVALUACIÓN DEL CURSO «{{GC_NOMBRE}}»**

Califique de 1 (muy en desacuerdo) a 4 (muy de acuerdo):

1. El curso cumplió el objetivo anunciado.
2. El contenido es útil para mi puesto.
3. El instructor o tutor dominó el tema y resolvió dudas.
4. El material, el lugar o la plataforma fueron adecuados.
5. La duración fue suficiente.

Comentarios: ____________

Nota de uso: anónima en los reportes; el sistema solo registra que la persona la contestó. Los resultados por curso y por agente están disponibles para RH y, en totales, para la Comisión (Base 3).

---

## GC-7. Historial de capacitación

**HISTORIAL DE CAPACITACIÓN DE LA PERSONA TRABAJADORA**

{{PATRON_RAZON_SOCIAL}} · Folio: {{GC7_FOLIO}} · Fecha de corte: {{GC7_FECHA_CORTE}}

| Dato | Valor |
| --- | --- |
| Persona Trabajadora | {{TRAB_NOMBRE}} |
| Puesto actual | {{PUESTO}} · {{CENTRO_NOMBRE}} |
| Fecha de ingreso | {{FECHA_INICIO}} |
| Periodo que comprende | {{GC7_PERIODO_INICIO}} a {{GC7_PERIODO_FIN}} |

**1. Capacitación recibida en la Empresa**

| Curso | Temas | Agente e instructor | Lugar o plataforma | Fechas | Horas | Resultado | Constancia | Vigente hasta |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| {{GC_NOMBRE}} | {{GC_TEMAS}} | {{DC3_AGENTE_NOMBRE}} · {{DC3_INSTRUCTOR}} | {{GC_SESION_LUGAR}} | {{DC3_FECHA_INICIO}} a {{DC3_FECHA_TERMINO}} | {{GC_HORAS}} | {{GC_HIST_RESULTADO}} | {{DC3_FOLIO}} | {{GC_VIGENTE_HASTA}} |

Total: {{GC7_CURSOS_N}} cursos y {{GC7_HORAS_TOTAL}} horas.

[SI GC7_ACREDITADAS_N > 0]
**2. Capacidad acreditada y certificaciones**

| Concepto | Curso o norma | Documento o examen | Fecha |
| --- | --- | --- | --- |
| {{GC7_ACREDITADA_TIPO}} | {{GC7_ACREDITADA_REFERENCIA}} | {{GC7_ACREDITADA_DOCUMENTO}} | {{GC7_ACREDITADA_FECHA}} |
[FIN SI]

[SI GC7_EXTERNAS_N > 0]
**3. Capacitación externa reconocida por la Empresa**

| Capacitación | Institución o agente | Fechas | Horas | Temas |
| --- | --- | --- | --- | --- |
| {{GC_EXT_NOMBRE}} | {{GC_EXT_INSTITUCION}} | {{GC_EXT_FECHAS}} | {{GC_EXT_HORAS}} | {{GC_TEMAS}} |
[FIN SI]

Este historial se genera con los registros de capacitación de la Empresa a la fecha de corte.

{{GC7_EMITE}}, por la Empresa

Notas de uso: (1) Solo lista capacitación concluida; no imprime calificaciones, solo el resultado (Aprobado · No aprobado · No concluido · Acreditó competencia · No acreditó competencia). (2) No lleva CURP. (3) Se genera a solicitud de la persona o de RH, se agrega al expediente de inspección por persona entrevistada si RH lo elige, y se ofrece a la persona al terminar la relación de trabajo.

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación u omisión | Qué activa |
| --- | --- | --- | --- | --- |
| GC_FOLIO, GC_VERSION, GC_FECHA_ALTA | Calculadas | DOC_FOLIO tipo GC1 · entero · fecha | — | GC-1 |
| GC_TIPO | Evento (curso) | Curso del plan · Capacitación inicial | Obligatorio | 0.3; GC-1; GC-4 o GC-5 |
| GC_NOMBRE | Evento (curso) | Texto | Sin los caracteres que rechaza el SIRCE; se copia a DC3_CURSO_NOMBRE | GC-1 a GC-7; contrato 0.2 |
| GC_ORIGEN, GC_JUSTIFICACION | Evento (curso) | DNC · NOM · Capacitación inicial · Propuesta · RH; texto | Obligatorios; se precargan de PPC_CURSO_ORIGEN y de las necesidades vinculadas | GC-1 |
| GC_OBJETIVO, GC_CONTENIDO | Evento (curso) | Texto | Obligatorios | GC-1 |
| GC_ESTADO, GC_BAJA_FECHA, GC_BAJA_MOTIVO | Evento (curso) | Activo · Baja; fecha; texto | Motivo obligatorio; un curso en baja no se programa | Catálogo; G9 |
| GC_TEMAS | Evento (curso o capacitación externa) | Lista de identificadores de temas del mapa del puesto (DNC) y de la matriz de Axia NOMs | Al menos uno; precarga de las necesidades vinculadas y de la matriz; no se edita: baja del curso con motivo (G9) | GC-1; GC-7; historial (0.10); regla 1 de la DNC |
| GC_HORAS | Evento (curso) | Entero | ≥ 1; en capacitación inicial, PPC3_HORAS_TOTAL redondeado al entero superior, con aviso; se copia a DC3_HORAS | GC-1; GC-4; GC-7; contrato 0.2 |
| GC_MODALIDAD | Evento (curso) | Presencial · En línea sincrónica · En línea asincrónica · Mixta | Se traduce a DC3_MODALIDAD (0.4) | Programación; GC-3 (variante); GC-4 por grupo o por corte; fechas de la DC-3; contrato 0.2 |
| GC_SESION_HORAS | Evento (sesión) | Decimal | Con las unidades, suma GC_HORAS | Asistencia; validación del grupo |
| GC_UNIDAD_NUM, GC_UNIDAD_NOMBRE, GC_UNIDAD_HORAS, GC_UNIDAD_VENTANA_INICIO, GC_UNIDAD_VENTANA_FIN | Evento (unidad asincrónica de un grupo mixto) | Entero · texto · decimal · fechas | Al menos una en la mixta, con al menos una sesión | GC-3 asincrónica por unidad; aprobación; incidencias |
| GC_VENTANA_INICIO, GC_VENTANA_FIN | Evento (grupo) | Fechas | Solo asincrónico; fin ≥ inicio | Aviso; GC-3 asincrónica |
| GC_EVAL_INSTRUMENTO, GC_CRITERIO | Evento (curso) | Texto | Obligatorios (validación 4 del PPC-1) | GC-1; GC-4 |
| GC_VIGENCIA_MESES | Evento (curso) | Entero o vacío | Precarga de la matriz de Axia NOMs | GC_VIGENTE_HASTA; DNC (regla 1) |
| GC_AGENTE_CLASE | Evento (agente) | Lista de GC-2 | — | GC-2; PPC-1, I.7 |
| GC_PADRON_FECHA, GC_PADRON_ESTATUS, GC_PADRON_EVIDENCIA | Evento (agente) | Fecha · Activo/Otro · archivo | Obligatorios para agente externo; «Activo» a la fecha de inicio para cerrar | GC-2; cierre |
| GC_INSTRUCTOR_NOMBRE, GC_INSTRUCTOR_REGISTRADO | Evento (agente) | Texto · Sí/No | Con agente externo, Sí para cerrar (art. 153-A, tercer párrafo) | GC-2; cierre |
| GC_AGENTE_CURSOS | Evento (agente) | Lista | Aviso si el curso no está registrado | GC-2 |
| GC_GRUPO, GC_SESION_NUM, GC_SESIONES_TOTAL, GC_SESION_FECHA, GC_SESION_HORARIO, GC_SESION_LUGAR | Evento (grupo y sesión) | Varios | — | GC-3; aviso; GC-7 |
| GC_ASISTENCIA | Evento (persona y sesión) | Asistió · Falta justificada · Falta injustificada · Retardo | Falta justificada con incidencia registrada en Axia RH, o justificada por RH o el instructor con motivo y evidencia antes del cierre | GC-3; GC-4; incidencia a Axia RH al cierre (G4) |
| GC_PLATAFORMA, GC_PRIMER_ACCESO, GC_CONCLUSION_FECHA, GC_AVANCE_PCT, GC_TIEMPO_REGISTRADO, GC_REPORTE_ARCHIVO | Evento (persona y unidad asincrónica) | Texto · fechas · porcentaje · duración · archivo | Conclusión dentro de la ventana; si no, incidencia a Axia RH (0.7) | GC-3 asincrónica; GC-4 por corte |
| GC_ASISTENCIA_PCT, GC_RESULTADO | Evento (persona) | Porcentaje · texto | — | GC-4 |
| GC_RESULTADOS_FECHA, GC_LISTA_VERSION, GC_LISTA_VERSION_ANTERIOR, GC_LISTA_FECHA_ANTERIOR, GC_LISTA_MOTIVO | Evento | Fecha · entero · texto | Motivo obligatorio en versión > 1 | GC-4 |
| GC5_FOLIO, GC5_TEMA_FECHAS, GC5_TEMA_HORAS, GC5_TEMA_IMPARTIO, GC5_TEMA_MODALIDAD, GC5_TEMA_ASISTENCIA, GC5_TEMA_EVIDENCIA, GC5_HORAS_IMPARTIDAS | Evento (persona) | Varios | — | GC-5, sección 2 |
| GC5_REPROGRAMACIONES, GC5_REPROGRAMACION_DETALLE, GC5_FALTAS_INJUSTIFICADAS, GC5_FALTAS_DETALLE | Calculadas | Entero · texto | — | GC-5, sección 2 |
| GC5_EVAL_INTERMEDIA_FECHA, GC5_EVAL_INTERMEDIA_RESULTADO, GC5_EVAL_INTERMEDIA_RETRO | Evento (persona) | Fecha · texto | Solo con PPC3_EVAL_INTERMEDIA = Sí | GC-5, sección 3 |
| GC5_RESULTADO | Evento (persona; registro único con Axia RH) | Acredita competencia · No acredita competencia · Sin evaluación | Sin evaluación solo después de PERIODO_FIN | GC-5, sección 4; DC3_APROBADA; F-2; CAPACITACION_EVIDENCIA; historial |
| EVAL_FECHA, EVAL_RESUMEN | Evento (Axia RH, módulo 4; registro único) | Fecha · texto | Se captura en una sola línea (0.8) | GC-5, sección 4 |
| GC5_EVALUADOR, GC5_SIN_EVALUACION_MOTIVO | Evento (persona) | Texto | Motivo obligatorio con Sin evaluación | GC-5, sección 4 |
| GC5_ENTERADO_FECHA, GC5_ENTERADO_NEGATIVA, GC5_TESTIGO_1, GC5_TESTIGO_2 | Evento (persona) | Fecha · Sí/No · texto | Testigos obligatorios con negativa | GC-5, sección 5 |
| GC5_FIRMA_RH | Evento | Usuario de RH | — | GC-5, sección 6 |
| GC_HIST_RESULTADO | Calculada (registro del historial) | Aprobado · No aprobado · No concluido · Acreditó competencia · No acreditó competencia | — | Historial; vista de la persona; GC-7 |
| GC_VIGENTE_HASTA, GC_VIGENCIA_ESTADO | Calculadas (registro del historial) | Fecha · Vigente · Por vencer · Vencida · Sin vencimiento | Término + GC_VIGENCIA_MESES | Regla 1 de la DNC; sección C del cuestionario; alertas; GC-7 |
| GC_EXT_NOMBRE, GC_EXT_INSTITUCION, GC_EXT_FECHAS, GC_EXT_HORAS, GC_EXT_ARCHIVO | Evento (persona; capacitación externa) | Texto · fechas · entero · archivo | Documento obligatorio | Historial; GC-7 |
| GC_EXT_RECONOCIDA, GC_EXT_RECONOCIMIENTO_FECHA, GC_EXT_RECONOCIMIENTO_MOTIVO | Evento (RH) | Sí/No · fecha · texto | Motivo obligatorio | Cuenta para la regla 1 de la DNC solo con Sí |
| GC7_FOLIO, GC7_FECHA_CORTE, GC7_PERIODO_INICIO, GC7_PERIODO_FIN, GC7_EMITE | Evento | DOC_FOLIO tipo GC7 · fechas · usuario de RH | Periodo por omisión: desde FECHA_INICIO | GC-7 |
| GC7_CURSOS_N, GC7_HORAS_TOTAL, GC7_ACREDITADAS_N, GC7_EXTERNAS_N | Calculadas | Enteros | — | GC-7 (totales y secciones condicionales) |
| GC7_ACREDITADA_TIPO, GC7_ACREDITADA_REFERENCIA, GC7_ACREDITADA_DOCUMENTO, GC7_ACREDITADA_FECHA | Calculadas (de constancias: CSI-3 y certificaciones) | Texto · fecha | — | GC-7, sección 2 |
| GC_CIERRE_PLAZO_DIAS | Configuración propia de Axia CYA | Entero (días hábiles) | 5; menor que el plazo de entrega de la DC-3 | Alerta de cierre (grupos y cortes) |
| GC_ASISTENCIA_MIN_PCT | Configuración propia de Axia CYA | Porcentaje | 80 (buena práctica, no requisito legal); 0 la desactiva | GC-1 (criterio); GC-4 |
| GC_SATISFACCION | Configuración propia de Axia CYA | Sí/No | No | GC-6 |
| GC_CORTE_ASINC_DIAS | Configuración propia de Axia CYA | Entero (días hábiles) | 10 | GC-4 en cursos asincrónicos |
| GC_VENCIMIENTO_ALERTA_DIAS | Configuración propia de Axia CYA | Entero (días naturales) | 30 | Propuesta de grupo por vencimiento; estado «Por vencer» |
