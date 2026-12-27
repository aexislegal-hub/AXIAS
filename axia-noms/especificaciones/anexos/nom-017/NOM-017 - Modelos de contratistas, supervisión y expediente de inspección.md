# NOM-017 — Modelos de comunicación a contratistas (NOM017-CT), registro de supervisión (NOM017-SV) y expediente de inspección (EXP-017)

Conversación NOM-017 · 06/12/2026; actualizado el 18/12/2026 con la especificación v1.2 (catálogo único de proveedores de Axia REPSE; sin cápsula de repaso) el 21/12/2026 con la v1.3 (nombres canónicos del catálogo) y el mismo día con la v1.4 (aviso de privacidad para el personal de contratistas entre los documentos por omisión y cláusula COMP-CN); el texto impreso no cambia · Estado: **aprobación final del usuario el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas). Antes: **aprobado por el usuario el 06/12/2026 (provisional)**.

Base: NOM-017-STPS-2024, 5.8, 5.10, 9.3 (tabla de evaluación), 9.4 (Tabla 1) y 9.5 (cotejados literalmente el 04/12/2026); RFSST, arts. 7, fr. XX, y 51, fr. VIII y XI; LFT, arts. 47, fr. XII, y 489. Decisiones aplicadas:
- P8: expediente único de contratistas, compartido con N030-25.
- P10: la disciplina exige prueba previa.
- NOM017_FRECUENCIA_SUPERVISION = 7.
- Contratistas como externos sin usuario, con enlace de un solo uso (05/12/2026).
- DOC_MEMBRETE = Empresa.

---

## 1. Comunicación a contratistas (NOM017-CT): reglas

1. **A quién.**
   - **A todo contratista cuyo personal trabaje dentro del centro** (RFSST 7, fr. XX).
   - **Contratista de servicios u obras especializadas** (REPSE): la comunicación cumple además el 5.8 de la NOM.
   - **CT_TIPO** distingue los dos casos: con «Servicios u obras especializadas», la razón social y el folio REPSE (REPSE_PROVEEDOR_RAZON_SOCIAL y REPSE_PROVEEDOR_FOLIO) se leen del catálogo único de proveedores de Axia REPSE (D7 de Axia REPSE, 16/12/2026; nombres canónicos de F3, 20/12/2026) y se ofrece el enlace al autodiagnóstico REPSE, con la ruta de contratante preseleccionada. Si la Empresa no tiene Axia REPSE, se capturan en esa misma tabla, junto con REPSE_PROVEEDOR_RFC, sin verificación; al contratarla, no se recapturan. La verificación de fondo del registro y de las actividades es de Axia REPSE, no de esta NOM.
2. **Antes del inicio.** Se emite antes de la fecha de inicio de los trabajos. Si los trabajos empiezan sin acuse, el pendiente pasa a rojo y la supervisión del área lo marca.
3. **Qué comunica la Empresa (5.8):**
   - los riesgos de **las áreas** donde trabajará el personal del contratista, tomados del análisis firmado (apartado 4);
   - las medidas de seguridad del centro;
   - el equipo obligatorio en esas áreas;
   - la forma de usarlo, remitiendo a las fichas.
4. **Qué declara el contratista.** Los riesgos de **sus propios trabajos** y el equipo que dará a su personal, porque es el patrón de ese personal y la NOM-017 lo obliga respecto de él. La Empresa no los determina ni los certifica: los recibe y supervisa que se cumplan (5.10 b). Corrige el error de los formatos anteriores, que hacían «certificar» a la Empresa (depuración del 04/12/2026).
5. **Documentos que se entregan (criterio de aceptación del 5.8).** Reglamentos internos, procedimientos y manuales de seguridad del centro aplicables a los trabajos:
   - por omisión, el procedimiento de EPP y sus fichas, el RIT en lo relativo a seguridad si existe, y el plan de emergencias cuando exista el módulo NOM-002;
   - siempre, el aviso de privacidad para el personal de contratistas («NOM-017 - Aviso de privacidad de visitantes», 3 bis; v1.4);
   - la Empresa puede agregar otros.

   Se listan en el documento y se adjuntan en el enlace.
6. **Constancias del personal del contratista.** El contratista sube por el enlace la lista de personas que entrarán y sus constancias de capacitación en el uso del equipo. Se **registran**; la Empresa no las valida ni certifica. Desde la v1.5 puede actualizar la lista hasta CT_FIN en el mismo enlace, o mandarla para que la cargue quien contrata (especificación, 3.11).
7. **Autorizaciones especiales.** Solo donde otra NOM las exige para la actividad (por ejemplo, trabajos en altura o mantenimiento eléctrico). Se remiten a ese módulo cuando exista; aquí no se crean.
8. **Incumplimiento del contratista.**
   - La Empresa puede impedir el ingreso, o suspender los trabajos, de quien no porte el equipo obligatorio.
   - Conviene que conste en el contrato de servicios: es la cláusula COMP-CN de Axia Compliance (21/12/2026), que se ofrece al dar de alta al contratista, sin bloquear (especificación, 3.11). Sin ella, el tiempo detenido queda en discusión. Con Axia Compliance, cada vez que se impide el ingreso o se detiene un trabajo se registra ahí la medida (especificación v1.5, 3.12).
   - El documento la anuncia como regla del centro.
9. **Firma.**
   - Por la Empresa: quien contrata o RH, sin necesidad del representante. Es una comunicación formal interna, que es la evidencia que acepta la tabla.
   - Por el contratista: su representante, con acuse por enlace de un solo uso (externos sin usuario).
10. **Vigencia.** Una CT por contratista, centro y periodo de trabajos. Se emite de nuevo si cambian las áreas, los trabajos o el análisis, y en cada renovación del contrato.

## 2. Modelo NOM017-CT

**COMUNICACIÓN DE RIESGOS, MEDIDAS DE SEGURIDAD Y EQUIPO DE PROTECCIÓN PERSONAL A CONTRATISTA**

Empresa: {{PATRON_RAZON_SOCIAL}}
Centro de trabajo: {{CENTRO_NOMBRE}} · Domicilio: {{CENTRO_DOMICILIO}}
Contratista: [SI CT_TIPO = Servicios u obras especializadas]{{REPSE_PROVEEDOR_RAZON_SOCIAL}}[FIN SI][SI CT_TIPO = Otro contratista]{{CT_CONTRATISTA_RAZON_SOCIAL}}[FIN SI] [SI CT_TIPO = Servicios u obras especializadas]· Registro: {{REPSE_PROVEEDOR_FOLIO}}[FIN SI]
Trabajos: {{CT_TRABAJOS}}
Áreas donde se realizarán: {{CT_AREAS}}
Periodo: del {{CT_INICIO}} al {{CT_FIN}}
Folio: {{CT_FOLIO}} · Fecha: {{CT_FECHA}}

**1. Objeto.** La Empresa da a conocer a [SI CT_TIPO = Servicios u obras especializadas]{{REPSE_PROVEEDOR_RAZON_SOCIAL}}[FIN SI][SI CT_TIPO = Otro contratista]{{CT_CONTRATISTA_RAZON_SOCIAL}}[FIN SI] los riesgos de las áreas del centro de trabajo donde su personal realizará los trabajos, las medidas de seguridad del centro y el equipo de protección personal obligatorio en esas áreas, para que los atienda su personal, conforme a la Norma Oficial Mexicana NOM-017-STPS-2024 y al Reglamento Federal de Seguridad y Salud en el Trabajo.

**2. Riesgos de las áreas y equipo obligatorio.**

| Área | Riesgo presente | Equipo obligatorio para ingresar | Cómo se usa |
|---|---|---|---|
| {{AR_AREA}} | {{AR_RIESGO}} | {{AR_EPP_TIPO}} | {{CT_FICHA_REF}} |

[SI ninguna de las áreas tiene equipo obligatorio]En las áreas donde se realizarán los trabajos no se identificaron riesgos del lugar que exijan equipo de protección personal para ingresar.[FIN SI]

**3. Medidas de seguridad del centro.** El personal del contratista:
a) porta el equipo obligatorio de cada área durante toda su permanencia en ella, en buen estado y adecuado a su actividad;
b) respeta la señalización, las áreas restringidas y las indicaciones del personal de la Empresa;
c) conoce y sigue los documentos que se le entregan con esta comunicación;
d) informa de inmediato a la Empresa cualquier accidente, incidente o condición insegura;
[SI CT_MEDIDAS_ADICIONALES]e) {{CT_MEDIDAS_ADICIONALES}}.[FIN SI]

**4. Lo que corresponde al contratista.** Como patrón de su personal, el contratista identifica los riesgos de sus propios trabajos, y proporciona a su personal el equipo de protección personal que esos riesgos requieren, con su capacitación y sus registros. Para estos trabajos declara lo siguiente:

| Riesgo de sus trabajos | Equipo que proporciona a su personal |
|---|---|
| {{CT_RIESGO_CONTRATISTA}} | {{CT_EPP_CONTRATISTA}} |

**5. Supervisión.** La Empresa supervisará durante los trabajos que el personal del contratista porte el equipo de protección personal y que este se encuentre en condiciones de proteger. La Empresa podrá impedir el ingreso o suspender la actividad de quien no lo porte, hasta que se corrija.

**6. Documentos que se entregan.**

| Documento | Versión |
|---|---|
| {{CT_DOC_NOMBRE}} | {{CT_DOC_VERSION}} |

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

______________________________
{{CT_EMISOR_NOMBRE}}
Por {{PATRON_RAZON_SOCIAL}}

**Acuse del contratista.** Recibí esta comunicación y los documentos listados, y los daré a conocer a todo el personal que realizará los trabajos.

______________________________
{{CT_REPRESENTANTE_NOMBRE}}
Por [SI CT_TIPO = Servicios u obras especializadas]{{REPSE_PROVEEDOR_RAZON_SOCIAL}}[FIN SI][SI CT_TIPO = Otro contratista]{{CT_CONTRATISTA_RAZON_SOCIAL}}[FIN SI]
Fecha y hora del acuse: {{CT_ACUSE_FECHA}}

[SI CT_PERSONAL]
**Personal que realizará los trabajos (declarado por el contratista).**

| Nombre | Capacitación en el uso del equipo (constancia cargada) |
|---|---|
| {{CT_PERSONA_NOMBRE}} | {{CT_PERSONA_CONSTANCIA}} |
[FIN SI]

---

## 3. Registro de supervisión (NOM017-SV): reglas

1. **Qué acredita.**
   - El 5.10, que se comprueba en forma **física**: el inspector observa.
   - El **registro del uso** que pide el RFSST 51, fr. XI. Por eso deja de ser solo buena práctica (corte del 04/12/2026).
2. **Frecuencia:** al menos un registro por semana en cada área de uso obligatorio o con puestos expuestos (NOM017_FRECUENCIA_SUPERVISION). La frecuencia es interna; la NOM pide supervisar «durante la jornada».
3. **Quién:** la figura «Supervisor de EPP» del área. Los recorridos de la comisión no lo sustituyen.
4. **Captura en el teléfono, sin conexión:**
   - personas del turno, con su silueta esperada;
   - resultado por persona: Completo / Incompleto / Sin equipo / Equipo en mal estado;
   - personal de contratistas, por nombre o por cantidad;
   - fotografía opcional, sin rostros.
5. **Ante un incumplimiento (P10)**, el sistema revisa la entrega, la hoja de riesgos y la constancia vigentes:
   - **si están completas,** el registro lo anota como incumplimiento de la Persona Trabajadora y ofrece a RH abrir el procedimiento del RIT en Axia RH;
   - **si falta alguna,** lo anota como **causa de la Empresa** y crea el pendiente para resolverla; **no se ofrece la sanción**;
   - **equipo en mal estado:** abre la reposición inmediata (7.1 k).
6. **Advertencia fija** en la pantalla de incumplimiento, no en el documento: que la persona no use el equipo no libera a la Empresa de la responsabilidad por el riesgo de trabajo (LFT 489).
7. **Documento.** El registro semanal por área se genera como PDF de evidencia y lo firma el supervisor. No lo firman las personas observadas.

## 4. Modelo NOM017-SV

**REGISTRO DE SUPERVISIÓN DEL USO DEL EQUIPO DE PROTECCIÓN PERSONAL**

Empresa: {{PATRON_RAZON_SOCIAL}}
Centro de trabajo: {{CENTRO_NOMBRE}}
Área: {{SV_AREA}} · Turno: {{SV_TURNO}}
Fecha: {{SV_FECHA}} · Hora de inicio: {{SV_INICIO}} · Hora de término: {{SV_TERMINO}}
Folio: {{SV_FOLIO}}

**1. Personal de la Empresa.**

| Persona Trabajadora | Puesto | Equipo que debe usar | Resultado | Observación |
|---|---|---|---|---|
| {{TRAB_NOMBRE}} | {{PUESTO}} | {{AR_EPP_PERSONA}} | {{SV_RESULTADO}} | {{SV_OBSERVACION}} |

[SI SV_CONTRATISTAS]
**2. Personal de contratistas.**

| Contratista | Personas observadas | Equipo obligatorio del área | Resultado | Observación |
|---|---|---|---|---|
| [SI CT_TIPO = Servicios u obras especializadas]{{REPSE_PROVEEDOR_RAZON_SOCIAL}}[FIN SI][SI CT_TIPO = Otro contratista]{{CT_CONTRATISTA_RAZON_SOCIAL}}[FIN SI] | {{SV_CT_PERSONAS}} | {{AR_EPP_TIPO}} | {{SV_CT_RESULTADO}} | {{SV_CT_OBSERVACION}} |
[FIN SI]

[SI hay incumplimientos]
**3. Acciones.**

| Persona o contratista | Situación | Acción |
|---|---|---|
| {{SV_ACC_SUJETO}} | {{SV_RESULTADO}} | {{SV_ACC_TEXTO}} |
[FIN SI]

[SI sin incumplimientos]En la supervisión, todo el personal observado usaba el equipo obligatorio en condiciones de proteger.[FIN SI]

______________________________
{{SV_SUPERVISOR_NOMBRE}}
Supervisión del uso del equipo de protección personal

---

## 5. Expediente de inspección (EXP-017): reglas

1. **Qué es.** El expediente del centro en un solo PDF, en el orden de la tabla del 9.3. Se arma desde «Inspección hoy» con un clic y se descarga como un PDF con carátula e índice, o como «Descargar todos» (ZIP con un PDF por documento), según la regla común de la plataforma.
2. **No es un documento nuevo.** Reúne los documentos y registros vigentes. Solo la carátula y el índice se generan, y no se firman.
3. **Lista de faltantes.** Antes de descargar, la pantalla muestra lo que falta por numeral con su botón «Resolver». Si se descarga incompleto, el índice marca «Sin evidencia» en la fila: no se oculta.
4. **Revisión física.** Para lo que la autoridad comprueba en forma física (5.3, 5.5, 5.10 y 5.11), el expediente agrega una lista de verificación que el responsable recorre antes o durante la visita. No es evidencia en sí misma: prepara el recorrido.
5. **Entrevistas (9.4).** El sistema calcula la muestra de la Tabla 1 con el número de personas del centro. Las cifras viven en NOM017_MUESTREO_ENTREVISTAS, con vigencia. Sin cápsula de repaso (v1.2): las personas repasan sus fichas en «Mi equipo».
6. **Periodo.** Por omisión, la evidencia vigente y la del último año (conservación mínima del 9.5). Se puede ampliar.

## 6. Modelo EXP-017 — carátula e índice

**EXPEDIENTE DE EQUIPO DE PROTECCIÓN PERSONAL**
**NOM-017-STPS-2024**

Empresa: {{PATRON_RAZON_SOCIAL}}
Centro de trabajo: {{CENTRO_NOMBRE}} · Domicilio: {{CENTRO_DOMICILIO}}
Personas trabajadoras del centro: {{CENTRO_PLANTILLA_NUM}}
Generado el: {{EXP017_FECHA}} · Periodo: del {{EXP017_DESDE}} al {{EXP017_HASTA}}

| Numeral | Qué acredita | Documento o registro | Versión o fecha | Estado |
|---|---|---|---|---|
| 5.1 | Análisis de riesgos por puesto y área | Análisis de riesgos y determinación del EPP | {{EXP_AR}} | {{EXP_AR_ESTADO}} |
| 5.2 | Determinación del EPP y su uso | El mismo análisis | {{EXP_AR}} | {{EXP_AR_ESTADO}} |
| 5.3 | Selección del EPP | Selección del EPP, con recomendaciones | {{EXP_SE}} | {{EXP_SE_ESTADO}} |
| 5.4 | Certificación o información del fabricante | Certificados y fichas de los modelos | {{EXP_CERT}} | {{EXP_CERT_ESTADO}} |
| 5.5 | EPP para visitantes y emergencias | Existencias verificadas | {{EXP_EXIST}} | {{EXP_EXIST_ESTADO}} |
| 5.6 | Procedimiento de uso y fichas | Procedimiento, fichas y versiones en otras lenguas | {{EXP_PU}} | {{EXP_PU_ESTADO}} |
| 5.7 | Comunicación de riesgos | Hojas de riesgos con acuse ({{EXP_CR_N}} de {{EXP_EXPUESTOS_N}} personas) | {{EXP_CR}} | {{EXP_CR_ESTADO}} |
| 5.8 | Contratistas | Comunicaciones a contratistas con acuse | {{EXP_CT}} | {{EXP_CT_ESTADO}} |
| 5.9 | Capacitación y adiestramiento | Registro y constancias ({{EXP_CAP_N}} de {{EXP_EXPUESTOS_N}} personas) | {{EXP_CAP}} | {{EXP_CAP_ESTADO}} |
| 5.10 | Supervisión del uso | Registros de supervisión del periodo | {{EXP_SV}} | {{EXP_SV_ESTADO}} |
| 5.11 | Señalización de áreas de uso obligatorio | Fotografías por área | {{EXP_SEN}} | {{EXP_SEN_ESTADO}} |
| 5.12 | Registros del EPP | Registros de entrega, reposición y demás | {{EXP_RE}} | {{EXP_RE_ESTADO}} |
| 8 | Dictamen de unidad de inspección (opcional) | Dictamen | {{EXP_UI}} | {{EXP_UI_ESTADO}} |

[SI hay filas sin evidencia]Las filas marcadas «Sin evidencia» no tenían documento vigente a la fecha de generación.[FIN SI]

---

## 7. Notas de redacción

1. **Tercera persona** en CT y SV; primera persona solo en el acuse del contratista.
2. **Sin cifras.** Ni la frecuencia de supervisión ni la muestra de entrevistas en el texto. Los conteos del índice (personas con acuse o constancia) son datos, no reglas.
3. **El contratista no recibe datos personales** de las personas trabajadoras de la Empresa. La CT habla de áreas, no de personas.
4. **Estado en el índice (EXP_*_ESTADO):** el texto del semáforo único («Cumple», «Pendiente», «Vencida», «Sin evidencia», «No aplica»), sin colores en el PDF.
5. **«Supervisión del uso del equipo de protección personal»** describe la figura sin nombrar a AEXIS ni a Axia.

---

## 8. Escenarios

| Escenario | Resultado |
|---|---|
| Contratista REPSE de mantenimiento que entra a un área de uso obligatorio | CT con tipo «Servicios u obras especializadas», folio REPSE, riesgos del área, documentos y acuse antes del inicio; supervisión del contratista en la ronda |
| Proveedor que solo entrega mercancía en el andén | Es visitante, no contratista: equipo para visitantes (5.5 a), sin CT |
| Contratista que no acusa y empieza a trabajar | Pendiente en rojo; la ronda lo marca; la Empresa puede detener la actividad conforme al punto 5 de la CT y al contrato |
| Contratista sin constancias de su personal | Se registra «Sin constancia cargada»; no se certifica nada; aviso a quien contrató |
| Persona que no usa el equipo y tiene entrega, hoja y constancia vigentes | Incumplimiento de la persona; se ofrece a RH el procedimiento del RIT |
| Persona que no usa el equipo y no tiene su constancia | Causa de la Empresa; pendiente para capacitarla; no se ofrece la sanción; la persona sigue «No apta para tareas expuestas» |
| Semana sin ronda en un área | Pendiente en ámbar al supervisor; en el índice, la fila 5.10 muestra los registros que sí existen |
| Visita de inspección sin aviso | «Inspección hoy»: índice con estado por numeral, lista física y muestra de entrevistas |
| Centro sin contratistas | Fila 5.8 en «No aplica: este centro no recibe contratistas» |

---

## 9. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| CT_TIPO | Evento (NOM017_CT) | Servicios u obras especializadas / Otro contratista | 5.8 o RFSST 7 XX; qué variables identifican al contratista |
| REPSE_PROVEEDOR_RAZON_SOCIAL, REPSE_PROVEEDOR_FOLIO | Con «Servicios u obras especializadas»: lectura de REPSE_PROVEEDORES (Axia REPSE), o captura en esa tabla, con REPSE_PROVEEDOR_RFC, sin Axia REPSE | Texto; folio obligatorio. RFC con formato y único | Encabezado; enlace con el autodiagnóstico REPSE (ruta de contratante). REPSE_PROVEEDOR_ESTADO se muestra en pantalla y no se imprime |
| CT_CONTRATISTA_RAZON_SOCIAL | Evento; solo con «Otro contratista» | Texto obligatorio | Encabezado |
| CT_TRABAJOS, CT_AREAS, CT_INICIO, CT_FIN | Evento | Texto; áreas del centro; fechas; CT_INICIO ≥ fecha de emisión | Riesgos del apartado 2; pendiente de acuse antes del inicio |
| CT_FOLIO, CT_FECHA | Evento | Consecutivo por centro / fecha | Encabezado |
| CT_FICHA_REF | Derivada | FICHA_ID del modelo seleccionado para el área | Apartado 2 |
| CT_MEDIDAS_ADICIONALES | Evento | Texto opcional de la Empresa | Apartado 3 e) |
| CT_RIESGO_CONTRATISTA, CT_EPP_CONTRATISTA | Evento (capturado por el contratista en el enlace) | Texto; al menos una fila o la declaración «sin riesgos que requieran equipo» | Apartado 4 |
| CT_DOC_NOMBRE, CT_DOC_VERSION | Evento | Lista; por omisión PU con fichas, RIT de seguridad si existe, plan de emergencias si existe y aviso de privacidad para el personal de contratistas (siempre; v1.4) | Apartado 6; adjuntos del enlace |
| CT_EMISOR_NOMBRE | Evento | Quien contrata o RH | Firma de la Empresa |
| CT_REPRESENTANTE_NOMBRE, CT_ACUSE_FECHA | Evento | Nombre; fecha y hora del acuse por enlace | Acuse; N017-13 |
| CT_PERSONAL, CT_PERSONA_NOMBRE, CT_PERSONA_CONSTANCIA | Evento | Lista cargada por el contratista; archivo o «Sin constancia cargada» | Lista previa al inicio; supervisión |
| SV_FOLIO, SV_FECHA, SV_INICIO, SV_TERMINO, SV_AREA, SV_TURNO | Evento (NOM017_SV) | Consecutivo; fecha y horas; área; turno (JORNADA_ID) | N017-16 y 17 |
| SV_RESULTADO, SV_OBSERVACION | Evento (por persona) | Completo / Incompleto / Sin equipo / Equipo en mal estado; texto | P10; reposición |
| SV_CAUSA | Sistema (por incumplimiento) | Persona / Empresa, calculada con la entrega, la CR y la constancia vigentes | Ofrece o no el procedimiento del RIT |
| SV_CONTRATISTAS, SV_CT_PERSONAS, SV_CT_RESULTADO, SV_CT_OBSERVACION | Evento | Sí/No; número; resultado; texto | 5.10 b) |
| SV_ACC_SUJETO, SV_ACC_TEXTO | Evento | Persona o contratista; acción tomada | Apartado 3 |
| SV_SUPERVISOR_NOMBRE | Derivada | Figura «Supervisor de EPP» que registra | Firma |
| EXP017_FECHA, EXP017_DESDE, EXP017_HASTA | Evento (generación) | Fechas; por omisión, el último año | Carátula |
| EXP_* | Derivadas | Versión o fecha y estado de cada fila, del registro de cada documento | Índice |
| EXP_EXPUESTOS_N, EXP_CR_N, EXP_CAP_N | Derivadas | Conteos al generar | Índice |
| NOM017_MUESTREO_ENTREVISTAS | Tabla de plazos y cifras (plataforma, con vigencia) | Rangos de personas y número por entrevistar (Tabla 1 del 9.4) | Muestra de «Inspección hoy» |
| Reutilizadas | — | PATRON_RAZON_SOCIAL, CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_PLANTILLA_NUM, TRAB_NOMBRE, PUESTO, JORNADA_ID, AR_AREA, AR_RIESGO, AR_EPP_TIPO, AR_EPP_PERSONA, FICHA_ID, NOM017_CT_ENLACE, LUGAR_FIRMA, FECHA_FIRMA | — |

**Reglas:**
- DOC_MEMBRETE = Empresa en CT, SV y la carátula de EXP-017.
- Firma: NOM017-CT (emisor por la Empresa; acuse del contratista por enlace de un solo uso). NOM017-SV la firma el supervisor con FES institucional o con su FES de Persona Trabajadora, según sea; encargo a Axia Plataforma. EXP-017 no se firma.
- N030-25 (contratistas de la NOM-030) lee NOM017_CT y NOM017_SV del mismo contratista y centro: una sola evidencia (P8).
- Conservación: la de P11; los registros de supervisión, al menos un año (9.5).

**Encargos que salen de este documento:**
- **Axia REPSE:** catálogo único de proveedores para el contratista de servicios u obras especializadas (D7, 16/12/2026).
- **Axia Compliance:** cláusula en el contrato de servicios con contratistas que obligue a portar el equipo, a recibir la CT y a dar la lista de su personal, y que permita impedir el ingreso o suspender la actividad de quien no lo porte. **Atendido** el 21/12/2026: COMP-CN v1.0.
- **Axia Plataforma:** firma de NOM017-SV por el supervisor; descarga de EXP-017 como PDF único con índice o como ZIP («Descargar todos»).
