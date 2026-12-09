# Axia NOMs — Interfaz con Axia CYA (capacitación)

**v1.4** · 09/12/2026 (v1.4: revisión de la corrida 4, A3.6 y A3.7: valor de las dimensiones y alcance de CAP-035-01 por áreas; v1.3: filas CAP-037-01 y CAP-037-02, D28 en CAP-035-01 y resultados de la NOM-035 con las reglas de su especificación v1.2, 10.2; v1.2: texto del aviso de la DNC, aprobado por el usuario el 07/12/2026; v1.1: DNC hecha por otro medio y accidentes pedidos a Axia RH) · Cerebro de Axia NOMs · Provisional hasta la revisión final de la línea.

Atiende los encargos de Axia CYA del 06/12/2026 (`axia-cya/encargos-para-axia-noms.md`): aviso y evidencia de la DNC de la NOM-035, datos para la DNC, matriz de capacitación con periodicidad, ingreso, norma o estándar e identificador estable.

Rige sobre las especificaciones de cada NOM en lo que toca a esta interfaz. Cada NOM conserva su fila de la matriz de obligaciones y su evidencia.

---

## 1. Matriz de capacitación de las NOM (MATRIZ_CAPACITACION_NOM)

Catálogo de plataforma con versión y vigencia, que administra AEXIS. Tiene una fila por cada capacitación que exige una NOM o el RFSST en las especificaciones aprobadas de Axia NOMs. Las buenas prácticas van marcadas como tales y nunca como obligación.

### 1.1 Campos

| Campo | Tipo | Regla |
|---|---|---|
| CAP_ID | Texto, formato `CAP-<NOM>-<nn>` | **Identificador estable.** No cambia entre versiones del catálogo ni se reutiliza. Si la capacitación cambia de fondo (otro tema u otros destinatarios), se crea un CAP_ID nuevo y el anterior pasa a «No vigente», con CAP_SUSTITUIDA_POR. Los cambios de redacción, periodicidad o evidencia conservan el CAP_ID y suben CAP_VERSION |
| CAP_SUBCLAVE | Texto, opcional | Subdivisión de la misma obligación; por ejemplo, el tipo de equipo de TIPOS_EPP o la acción del catálogo de la NOM-035. **La llave del historial en Axia CYA es CAP_ID + CAP_SUBCLAVE** |
| CAP_VERSION, CAP_VIGENCIA_DESDE, CAP_VIGENCIA_HASTA | Versión y fechas | Vigencia de la fila |
| CAP_SUSTITUIDA_POR | CAP_ID | Solo en filas «No vigente» |
| CAP_NOM, CAP_NUMERAL | Clave y numeral | Solo numerales de la especificación aprobada de cada NOM |
| CAP_FILA_ID | FILA_ID de MATRIZ_OBLIGACIONES | Fila cuya evidencia aporta la constancia |
| CAP_TEMA | Texto | Nombre del tema |
| CAP_TIPO | Obligación (NOM) / Obligación (RFSST) / Buena práctica | — |
| CAP_DESTINATARIOS | Regla calculada | Quién debe recibirla (personas expuestas, figura, integrantes); la calcula Axia NOMs por centro |
| CAP_NIVEL | Puesto / Figura / Centro | Cómo se asigna |
| CAP_AL_INGRESO | Sí / No | Sí si debe darse antes de iniciar actividades o al asumir la figura. Axia CYA la usa como tema obligatorio de la capacitación inicial |
| CAP_PERIODICIDAD | Clave de la tabla de plazos de Axia NOMs | Sin cifra en este catálogo: la cifra y su unidad de cómputo viven en la tabla de plazos con vigencia (C16). Vacío = sin periodicidad |
| CAP_POR_EVENTO | Lista | Eventos que obligan a repetirla antes del vencimiento |
| CAP_MODALIDAD | Teórica / Práctica / Teórica y práctica | — |
| CAP_ESTANDAR | Texto, opcional | Norma o estándar de competencia aplicable. **Solo se carga si AEXIS lo verificó en la fuente oficial**; vacío significa «no identificado», no «no existe» |
| CAP_EVIDENCIA | Texto | Evidencia que acepta la fila de la matriz de obligaciones |

### 1.2 Carga inicial (06/12/2026)

| CAP_ID | NOM y numeral | Tema | Subclave | Destinatarios | Al ingreso | Periodicidad | Por evento | Modalidad | Evidencia | Fila |
|---|---|---|---|---|---|---|---|---|---|---|
| CAP-017-01 | NOM-017, 5.9 | Uso, revisión, reposición, limpieza, limitaciones, mantenimiento, resguardo y disposición final del EPP | Tipo de equipo (TIPOS_EPP) | Personas expuestas, según AR_EPP_PERSONA (puesto y áreas de uso obligatorio) | Sí (5.9 b: antes de iniciar actividades) | PERIODICIDAD_NOM017_REFUERZO_CAP | Cambio de modelo de equipo o de las condiciones que afectan su uso (5.9 c) | Teórica y práctica (5.9 a) | Registro y constancia de habilidades laborales (DC-3) | N017-14, N017-15 |
| CAP-019-01 | NOM-019 (especificación v1.1, sección 11) | Inducción de integrantes de la comisión de seguridad e higiene | — | Alta en CSH_INTEGRANTES | Sí (al ser designado) | — | Alta de integrante | Según el curso de Axia CYA | Constancia de Axia CYA (DC-3 opcional) | N019-18 |
| CAP-019-02 | NOM-019, 5.13 | Capacitación anual de integrantes de la comisión | — | Integrantes vigentes de CSH_INTEGRANTES | No | PERIODICIDAD_CSH_CAPACITACION | — | Según el curso de Axia CYA. Los temas 10.2 e) y f) los imparte AEXIS con contenido de las NOMs del centro | Constancias de Axia CYA (DC-3 opcional) | N019-17 |
| CAP-030-01 | NOM-030, 4.7 | Funciones del responsable de los servicios preventivos | — | Responsable interno, suplente y enlace (RESPONSABLES_NOMS) | Sí (al ser designado) | — (la especificación no fija periodicidad) | Nueva designación | Según el curso de Axia CYA | Constancia | N030-16 |
| CAP-035-01 | NOM-035, capítulo 8 | Acciones de capacitación y sensibilización del programa de intervención | Acción del catálogo de la NOM-035 (M05, D06, D10, D16, D26, D27 y D28) | Áreas del alcance del programa adoptado (NOM035_PROGRAMA_ALCANCE: todo el centro o lista de áreas; personas a la fecha de la asignación) | No | — (las fija el programa) | Programa adoptado o actualizado | Según la acción | Evidencias del programa | N035-04 |
| CAP-037-01 | NOM-037, 5.9 y 8.1 a), b) | Seguridad y salud en el lugar de teletrabajo y política de teletrabajo | — | Personas con TELETRABAJO_ACTIVO = Sí del centro | Sí (antes de iniciar la modalidad) | PERIODICIDAD_NOM037_CAPACITACION | Nueva versión de la política | Teórica (remota, presencial o mixta, dentro de la jornada) | Constancia de Axia CYA ligada a la versión de la política | N037-11 |
| CAP-037-02 | NOM-037, 5.9 y 8.1 c); LFT 330-E, fr. VIII | Manejo de las tecnologías de la información y comunicación para el teletrabajo | — | Personas con TELETRABAJO_ACTIVO = Sí del centro | Sí (al iniciar la modalidad) | — | Cambio de los sistemas o herramientas de trabajo | Teórica y práctica | Constancia de Axia CYA | N037-11 |

**Por agregar cuando se diseñen sus módulos** (cada conversación entrega sus filas con su especificación):
- **NOM-002:** capacitación de brigadas y del personal.
- Las demás NOMs del catálogo, según el orden de trabajo.

### 1.3 Lo que se expone a Axia CYA

- El catálogo vigente completo, con sus versiones.
- **MATRIZ_CAPACITACION_PUESTO** (derivada): por centro y puesto, las filas CAP_ID + CAP_SUBCLAVE que le corresponden y el número de personas, **sin nombres**. Para las capacitaciones por figura (CAP-019, CAP-030), por centro, con el número de personas de la figura.
- La asignación individual la sigue haciendo Axia NOMs por los encargos ya vigentes (por ejemplo, la designación en la NOM-030 o el alta en la comisión). La DNC solo recibe datos sin nombres.

---

## 2. Datos para la DNC (sin nombres)

| Dato que pide Axia CYA | Qué entrega Axia NOMs | Nivel | Reglas |
|---|---|---|---|
| (1) Matriz de capacitación por puesto o por centro | Sección 1 | Puesto y centro | Teletrabajo cuando exista la NOM-037 |
| (2) Incidentes y accidentes por área, puesto y tipo | **El registro de accidentes de trabajo no es de Axia NOMs: es INC-1, de Axia RH.** Por decisión del usuario (06/12/2026), Axia NOMs se lo encarga a Axia RH (`encargos-para-axia-rh.md`, 06/12/2026): que exponga a Axia CYA los conteos, sin nombres. Axia NOMs entrega lo que sí registra, por periodo: investigaciones de la comisión por tipo (CSH_INVESTIGACION: accidente, enfermedad, incidente); eventos de riesgo grave de la NOM-030; usos incorrectos del EPP en la ronda (NOM017_SV), separados por SV_CAUSA; reportes de equipo que ya no protege (NOM017_REPORTE) | Área, puesto y tipo | Solo conteos. Sin nombres ni datos de salud |
| (3) Resultados de la NOM-035 por área relacionados con capacitación | NOM035_RESULTADOS_DNC (especificación de la NOM-035 v1.2, 10.2): por área, porcentaje en nivel medio o más de cada **dominio** con CAP_RELACIONADA = Sí; las **dimensiones** con CAP_RELACIONADA = Sí van solo con el total del centro, porque no se segmentan por grupo, y su valor es NOM035_DIMENSIONES_PCT (puntos obtenidos entre puntos posibles, en porcentaje): las dimensiones no tienen nivel ni puntos de corte. Carga inicial confirmada por AEXIS el 08/12/2026 | Área (dominios); centro (dimensiones) | **Se aplican las protecciones de grupo de la NOM-035** (especificación, 5.7): solo áreas con al menos NOM035_GRUPO_MIN respuestas y regla contra la resta. Sale solo de la versión para la Empresa y de una evaluación vigente. Nunca respuestas, fichas, Guía I ni grupos bajo el mínimo (C24). Centros sin evaluación: «sin dato» |

Axia CYA consulta estos datos en solo lectura al abrir cada DNC, con fecha de corte.

---

## 3. Evidencia de la DNC en Axia NOMs (NOM-035, 8.2 i)

**Qué entrega Axia CYA:**
- DNC_FECHA_CIERRE de la última DNC aprobada;
- la constancia de la consulta: totales y fechas, sin contenido.

**Dónde lo muestra Axia NOMs:**
- **Fila N035-16** («Detección de necesidades de capacitación al menos cada dos años»):
  - «Cumple» con DNC_FECHA_CIERRE dentro del tope de la tabla normativa (24 meses, por mes calendario, C16), o con una DNC hecha por otro medio y cargada en Axia NOMs (abajo);
  - «Vencida» al pasar el tope;
  - «Pendiente» sin DNC.

  La evidencia de la fila es la fecha de cierre más la constancia, con enlace a la DNC-1 en Axia CYA para quien tenga acceso.
- **EXP-035:** nuevo punto después del 6 (programa): «Constancia de la detección de necesidades de capacitación: fecha de cierre y constancia de la consulta (totales y fechas)». Sin respuestas ni resultados individuales.
- **Conservación:** al menos un año (NOM-035, 10.4), en la tabla transversal de conservación.

**DNC hecha por otro medio (decisión del usuario, 06/12/2026):**
- Cualquier cliente, tenga o no Axia CYA, puede cargar en la fila N035-16 una DNC hecha por otro medio (NOM035_DNC_EXTERNA): documento, fecha de cierre, quien la carga y fecha de carga.
- La carga se registra, no se valida: el sistema no revisa su contenido, igual que con las constancias de contratistas.
- Con la fecha de cierre dentro del tope, la fila pasa a «Cumple». Si hay DNC de Axia CYA y externa, cuenta la de cierre más reciente.
- En EXP-035 el punto nuevo lleva la DNC que da «Cumple» a la fila.

**Aviso al cliente con Axia NOMs sin Axia CYA:**
- Se muestra en la tarjeta y en la ruta de la NOM-035 y junto a la fila N035-16, con acuse de lectura registrado (persona, fecha y hora). El acuse no cambia el estado de la fila.
- Junto al aviso, el botón «Ya la hice por otro medio: cargarla».
- **Texto del aviso** (aprobado por el usuario el 07/12/2026; encargo de Axia CYA): «La NOM-035-STPS-2018 (numeral 8.2, inciso i) pide detectar las necesidades de capacitación al menos cada dos años y dar a las personas trabajadoras la oportunidad de señalar las suyas. Puede hacerla con Axia CYA o por otro medio; si ya la hizo, cárguela aquí.»
- **Redacción:** la del punto siguiente.

---

## 4. Cambios que esto pide en otros documentos

- **Especificación de la NOM-035 (v1.2, encargo del mapa):**
  - aviso con acuse para el cliente sin Axia CYA, con el texto de la sección 3;
  - evidencia de N035-16 con DNC_FECHA_CIERRE y la constancia, o con NOM035_DNC_EXTERNA;
  - nuevo punto de EXP-035;
  - campo CAP_RELACIONADA en el catálogo de ítems y cortes, y entrega de los datos de la sección 2 (3).
- **Todas las conversaciones de NOM:** entregar con su especificación sus filas de MATRIZ_CAPACITACION_NOM (sección 1.1).
- **Axia Plataforma:** catálogo MATRIZ_CAPACITACION_NOM con versión y vigencia, y la vista MATRIZ_CAPACITACION_PUESTO.

---

## 5. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| MATRIZ_CAPACITACION_NOM | Plataforma (AEXIS) | Catálogo con los campos de 1.1; CAP_ID único, estable y no reutilizable | Historial y vencimientos en Axia CYA; DNC |
| MATRIZ_CAPACITACION_PUESTO | Derivada (centro y puesto) | CAP_ID + CAP_SUBCLAVE y número de personas, sin nombres | DNC (análisis organizacional y mapa del puesto) |
| CAP_RELACIONADA | Catálogo de ítems y cortes de la NOM-035 | Sí / No por dimensión o dominio | Dato (3) de la sección 2 |
| DNC_FECHA_CIERRE, constancia de consulta | Recibidas de Axia CYA (centro) | Fecha; totales y fechas | Fila N035-16; EXP-035 |
| NOM035_DNC_EXTERNA | Evento (centro) | Documento; fecha de cierre (obligatoria, no futura); quien carga; fecha de carga. Se registra, no se valida | Fila N035-16; EXP-035 |
| NOM035_AVISO_DNC_ACUSE | Evento (persona usuaria y centro) | Persona, fecha y hora | Constancia de que el cliente sin Axia CYA conoce la obligación |

---

> **Nota de Cerebro (06/12/2026; cerrada el 07/12/2026 con el texto aprobado por el usuario, sección 3).** Quedaba abierta la redacción del aviso para el cliente sin Axia CYA. El encargo pide decir que la DNC «se realiza con Axia CYA». Junto a «es obligatorio», eso puede leerse como que la ley obliga a usar Axia CYA. Se lleva al Cerebro de Axia CYA por conducto del usuario; no se resuelve aquí. El otro punto (acreditar una DNC hecha por otro medio) lo resolvió el usuario el 06/12/2026: sí se puede cargar (sección 3).
