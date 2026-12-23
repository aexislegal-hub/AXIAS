# AXIA CYA — Expediente único para inspección — Especificación para programación

> **Nota de Cerebro (23/12/2026), texto justificado** (decisión del usuario). El cuerpo de los documentos impresos va justificado: §0.6 y caso 29. Los documentos insertados no se modifican.

> **Nota de Cerebro (21/12/2026), rubros de subcontratación (encargo de Axia REPSE del 19/12/2026, contradicción C3).** Donde dice Axia Compliance para los rubros 2 («Subcontratación») y 3 («Contrato de servicios especializados»), léase **Axia REPSE**. La D4 de Axia Compliance mandó el expediente de subcontratación a esa línea, y la decisión 41 de Axia Plataforma lo confirma.
> 1. **EXP_LINEA_RESPONSABLE (§6.1):** 2 Subcontratación · Axia REPSE; 3 Contrato de servicios especializados · Axia REPSE. Los rubros 1 y 5 no cambian.
> 2. **Con Axia REPSE contratada (LINEA_ESTADO):** el autodiagnóstico (EXP-2) calcula los rubros 2 y 3 con REPSE_PREPARACION, en lugar de «Fuera de Axia CYA». Rubro 2: indicadores 10, 15, 16 y 17. Rubro 3: indicadores 4 y 14. Resultado: «Cuenta» si todos cuentan; «No cuenta» si alguno no cuenta o queda en «Manifestación», con el motivo y el enlace que da Axia REPSE. Un indicador que Axia REPSE marca «Fuera de Axia REPSE» se muestra igual, con su línea. REPSE_PREPARACION solo llega al autodiagnóstico, nunca al exhibible (regla de separación de ambas líneas).
> 3. **Exhibible:** en la sección de esos rubros, RH puede insertar la emisión vigente de la variante 3 del expediente de Axia REPSE («inspección en un lugar», F6-1) del centro inspeccionado, o pedir que se genere en ese momento. Entra con su folio y su huella, tal como la emitió Axia REPSE. Si no la inserta, la sección no aparece.
> 4. **Sin Axia REPSE:** «Fuera de Axia CYA · Axia REPSE».
> 5. La referencia «Inspección en capacitación - lo que revisa la STPS» se corrigió en la misma fecha (rubros 1 a 3). El indicador 11 del tablero de Axia REPSE (capacitación acorde a la actividad) puede usar GC_REPSE_ACTIVIDADES (`axia-cya/especificaciones/Capacitaciones que piden otras líneas - Axia CYA.md`, 3.1).

> **Nota de Cerebro (19/12/2026), trato con autoridades.** Rige la sección 3.2 de `axia-cya/especificaciones/Capacitaciones que piden otras líneas - Axia CYA.md` (propuesta por aprobar, mapa, punto 29). Con Axia Compliance activa, cada visita del EXP-3 se liga a COMPLIANCE_TA_REGISTRO y precarga sus datos (COMP-AN 7.3). Axia CYA no muestra ni lee la casilla «Me pidieron un pago o un favor». Si la visita ya existe en Axia Compliance, el EXP-3 ofrece ligarla.

> **Nota de Cerebro (13/12/2026), corrida 5.** Rigen las respuestas A4.22 de `axia-cya/revision-corrida-5.md`.

> **Nota de Cerebro (09/12/2026), corrida 4.** Rigen las respuestas A4.22 de `axia-cya/revision-corrida-4.md`, que prevalecen sobre esta especificación donde difieran.

Versión 1.0 · 06/12/2026 · Fuente: «Modelo - Expediente único para inspección» v1.0 (cerrado y aprobado por el usuario el 06/12/2026) y «Corte - Expediente único para inspección» (novena versión), de la misma fecha. **Reglas operativas aprobadas por el usuario el 06/12/2026; sin pendientes propios.** Si este documento y el modelo difieren en el texto que se imprime, manda el modelo; si difieren en una regla del sistema, manda esta especificación y la diferencia se reporta al Cerebro.

«Modelo, 0.n» remite a las notas para el sistema del modelo. «Ver §» remite a otra sección de este documento.

> **Nota de Cerebro (07/12/2026).** El Cerebro de Axia CYA la aplicó al integrar el corte del expediente único (novena versión). Donde esta nota y el texto difieran, manda la nota.
> 1. **§2.1 CT_DOMICILIO con historial por fecha.** Ya existe en el diccionario único: PERSONA_CENTRO_HISTORIAL (v1.2; fecha de efectos, centro de adscripción y lugar de prestación). §4.2 lo lee; no hace falta encargo.
> 2. **§2.1 CENTRO_INICIO_OPERACIONES.** El nombre canónico es CENTRO_FECHA_INICIO_OPERACIONES (diccionario v1.11, sección 7); CENTRO_INICIO_OPERACIONES queda como alias.
> 3. **§14, punto 1 (E10).** Aplicado por planes y programas en su modelo v3.3 y especificación v1.3 (varios planes por empresa, con PPC_ALCANCE), pendientes de aprobación del usuario (mapa, punto 23).
> 4. **§14, punto 2.** Aplicado por la Comisión en su especificación v1.1 (§4.3: identificador de origen y resultado de cada punto precargado del F-1).
> 5. **§14, punto 3.** Planes y programas expone PPC_I12_PAGINA y el marcador «I.12 Productividad» (especificación v1.3, §5.5 y §10.6).
> 6. **§5.6 y §5.3 (E7, E11).** Aplicados en la especificación de constancias (Nota de Cerebro 9) y en la de la Comisión v1.1 (§7). El GC-5 sale del expediente del módulo de gestión de cursos (su Nota de Cerebro 11) y el expediente de la DNC queda fuera del exhibible (Nota de Cerebro 8 de la DNC).
> 7. **§14, puntos 4 a 6. Encargos:** escritos en `axia-cya/encargos-para-axia-rh.md` y `encargos-para-axia-plataforma.md` (07/12/2026), como mensaje adicional a Lenin y Giorgio.
> 8. **Encargos atendidos** (07/12/2026, revisión del Cerebro).
>    - **EXP_FOLIO → DOC_FOLIO.** EXP_FOLIO ya es del RIT de Axia RH (folio del expediente disciplinario). En esta especificación y en el modelo, el folio de cada emisión es **DOC_FOLIO tipo EXP** (subtipos 1 a 4); donde dice EXP_FOLIO, léase DOC_FOLIO. El prefijo EXP_ es compartido; las demás variables EXP_ quedan (diccionario v1.12).
>    - **§2.1 Contrato individual** (Axia RH, paquete, cambio 17): se leen CONTRATO_FIRMADO (Sí/No), CONTRATO_FECHA y el DOC_FOLIO del contrato vigente, en lugar de EXP_CONTRATO_FOLIO y EXP_CONTRATO_FECHA; el PDF firmado con su hoja de evidencias, en solo lectura y con registro en la bitácora. CL_CAPACITACION identifica la cláusula de capacitación; por persona se lee el texto de CL_CAPACITACION y de CL_PRUEBA_CAP tal como se imprimió en su contrato, con la versión del modelo, y el texto vigente del modelo para la hoja de §5.2.
>    - **§5.2 Cláusula del contrato colectivo.** No está en Axia RH: el contrato colectivo se carga en la entrevista inicial de Axia Plataforma (documento SINDICATO). Regla ⚑: con contrato colectivo cargado, RH captura una vez en la configuración del expediente EXP_CCT_CLAUSULA_CAPACITACION (texto de la cláusula de capacitación o «El contrato colectivo no regula la capacitación») y EXP_CCT_IDENTIFICACION (número o apartado de la cláusula y fecha del contrato); la hoja de §5.2 los imprime. Sin captura, el inciso del CCT del rubro 6 sale «No cuenta — Falta el dato: cláusula de capacitación del contrato colectivo».

---

## 0. Reglas generales

1. **Alcance.** Este módulo no genera evidencia de capacitación. Lee los documentos que ya existen en la Comisión, planes y programas, gestión de cursos, constancias y SIRCE y Axia RH; los ordena por sección; calcula el autodiagnóstico; registra las visitas de inspección y lo que se exhibió. Genera cuatro documentos: EXP-1 (carátula e índice, con las secciones), EXP-2 (autodiagnóstico), EXP-3 (registro de la visita) y EXP-4 (expediente de la persona entrevistada).
2. **Disponibilidad.** Solo para empresas que contratan Axia CYA. Los botones «Expediente para inspección» de cada módulo se conservan.
3. **Nada se regenera.** Los documentos firmados se insertan tal como se cargaron (PDF o imagen firmada). Este módulo solo genera sus propios documentos (EXP-1 a EXP-4), la hoja de cláusulas (§5.2) y el calendario de avance que ya genera planes y programas.
4. **Separación de salidas (E1).** Ninguna variable de calificación, motivo, faltante ni dato informativo (§6) puede llegar a una plantilla del EXP-1 o del EXP-4. La separación se implementa en el código (las plantillas exhibibles no tienen acceso a esas variables), no solo en la plantilla.
5. **Plantillas.** Variables `{{VARIABLE}}`; condiciones `[SI condición] … [FIN SI]`. Las marcas y las «Notas de uso» nunca se imprimen. Una condición falsa elimina su texto sin dejar líneas vacías dobles.
6. **Formato.** Arial 12; carta, vertical; PDF con la impresión del navegador sin encabezado ni pie del navegador. Cuerpo del texto justificado (párrafos, bases, numerales, incisos y listas); títulos y subtítulos conservan su alineación (decisión del usuario, 23/12/2026); también las tablas y los bloques de firma, por legibilidad (criterio del Cerebro). Pie propio: EXP_FOLIO y «Página n de m». Sin marca AXIA ni AEXIS. Los documentos insertados conservan su orientación.
7. **Días hábiles.** Los plazos internos se calculan con el calendario global de días inhábiles (diccionario único, sección 5). **El plazo para observaciones ante la autoridad** (§8.3) se calcula con los días inhábiles de la autoridad del trabajo (tabla normativa con vigencia). Si el calendario global no distingue los días inhábiles de la autoridad de los de la Empresa, se pide a Axia Plataforma (encargo).
8. **Folios.** DOC_FOLIO de Axia Plataforma con el tipo EXP y los subtipos 1 a 4. Una emisión (§7) tiene un solo EXP_FOLIO, aunque produzca varios archivos.
9. **Bitácora.** Cálculo del autodiagnóstico, emisión de expedientes (con variante, centro, fecha de corte, archivos y huellas), generación de documentos a demanda, registro y cambios de la visita, accesos de la coordinación y la secretaría, con usuario, fecha y hora.

---

## 1. Estados

### 1.1 Emisión de un expediente

| Estado | Entra cuando | Sale cuando |
| --- | --- | --- |
| En generación | El usuario pulsa «Generar expediente» | Se terminan los archivos |
| Emitido | Archivos generados, huellas calculadas, registro guardado | — (estado final; no se edita) |
| Fallido | Error al leer un documento o al generar un archivo | El usuario reintenta (nueva emisión) |

Una emisión fallida no tiene folio. Si un documento de origen no se puede leer, la emisión no se completa y se informa qué documento falló.

### 1.2 Visita de inspección

| Estado | Entra cuando | Sale cuando |
| --- | --- | --- |
| En plazo de observaciones | RH registra la visita (§8.1); el plazo se calcula en ese momento (§8.3) | Se registra el escrito con acuse, o vence EXP_OBSERVACIONES_FECHA_LIMITE |
| Observaciones presentadas | EXP_OBSERVACIONES_PRESENTADAS = Sí con acuse | — |
| Plazo vencido | Vence el plazo sin escrito registrado | RH registra el escrito (queda como presentado fuera de plazo) |

Puede haber varias visitas abiertas a la vez (centros distintos). «Abierta» = En plazo de observaciones.

---

## 2. Datos de entrada

### 2.1 Axia RH

| Dato | Nivel | Uso |
| --- | --- | --- |
| PATRON_RAZON_SOCIAL, PATRON_RFC | Empresa | Carátula |
| CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_REGISTRO_PATRONAL | Catálogo de centros | Carátula; EXP_CENTRO |
| CENTRO_INICIO_OPERACIONES | Catálogo de centros | Rubro 8 b) (encargo existente) |
| MOD_PRUEBA, SINDICATO | Empresa | Sección 2; rubro 6 |
| TRAB_NOMBRE, PUESTO, CT_DOMICILIO (con historial por fecha), relación vigente, FECHA_INICIO, PRUEBA_OPCION, PERIODO_FIN | Alta | Alcance por centro; EXP-4; rubros 4, 6, 8 d) y 10 |
| Puestos con personas activas por centro a una fecha | Organigrama y alta | Rubro 8 d) (E9) |
| PLANTILLA_NUM a una fecha | Calculada | Rubro 10 b) c) |
| Texto vigente de la cláusula general de capacitación y de la cláusula de capacitación inicial del contrato individual; cláusula de capacitación del contrato colectivo | Contrato y CCT | Sección 2; rubro 6 (**encargo**) |
| Estado por persona: contrato individual firmado y cargado (Sí/No), con folio y fecha | Alta | Rubro 6; EXP-4 (**encargo**; EXP_CONTRATO_FOLIO y EXP_CONTRATO_FECHA hasta que exista el nombre canónico) |
| PDF del contrato individual firmado de una persona | Alta | EXP-4 (**encargo**) |

### 2.2 Módulos de Axia CYA

| Módulo | Lo que expone (consulta por empresa, centro y fecha) | Uso |
| --- | --- | --- |
| Comisión | Estado; CMPCA_OBLIGATORIA a la fecha de corte; DOC-1 y acuse, DOC-2 vigente con anexos, F-4, F-1, F-5, F-3 (folio, fecha, PDF firmado); por cada F-1, los puntos del orden del día con el identificador del numeral de la Base 3 (4, 11, 12, 13) y su resultado (**requisito nuevo**, corte, sección 4, punto 2); sesiones ordinarias programadas en el periodo; fecha límite del F-5; registro de objeciones (Base 17); CMPCA_MOD_PRODUCTIVIDAD; CMPCA_FIRMA_DC3; CMPCA_DIAS_RESOLUCION | Sección 3; rubro 7; datos informativos |
| Constancias y SIRCE | DC-1 (folio, fecha, PDF); por constancia: folio, persona, curso, origen, estado, DC3_FECHA_TERMINO, centro de la persona a esa fecha, DC3_AUTENTIFICA, firmas registradas, entrega tardía, imagen firmada; CSI-2 con constancia del agente y autentificación; CSI-3 con resultado y documento o examen; certificaciones; periodos del SIRCE (programa, inicio, fin, SIRCE_FECHA_LIMITE, SIRCE_PERIODO_ESTADO) con CSI-5 y acuses; CSI-1, CSI-4 y CSI-6 a demanda | Secciones 3, 6 y 7; rubros 7 a), 10 y 11; datos informativos |
| Planes y programas | Programas vigentes que cubren un centro (E10), con PPC-1 firmado y anexos, página o marcador del apartado I.12, PPC-4 aprobados, DC-2 vigente, PPC_AUTODIAGNOSTICO por programa, PPC_PROD_ACUERDOS, fechas y estado; calendario de avance a una fecha; PPC-3 vigentes por puesto y copias individuales con acuse; cursos de cada programa con fecha programada y estado P/R por puesto | Secciones 4 y 5; rubros 4 y 8; EXP-4 |
| Gestión de cursos | Grupos y cortes cerrados (curso, versión, término, personas con su centro, GC-3 y GC-4 firmadas); GC-1 por versión; GC-2 con consultas al padrón; GC-5 a demanda; generación del GC-7 de una persona a una fecha; historial por persona | Secciones 1 y 6; rubro 4; EXP-4; datos informativos |

### 2.3 Axia Plataforma

DOC_FOLIO; notificaciones; función «Integrante de comisión mixta»; tabla normativa con vigencia (plazo para observaciones: 5 días hábiles; días inhábiles de la autoridad; tope de vigencia y plazo del primer programa, ya pedidos por planes); almacenamiento de archivos con huella.

### 2.4 Configuración

Este módulo no tiene configuración propia por empresa. El periodo de 12 meses es fijo; el usuario solo puede ampliarlo en cada emisión (§4.1).

---

## 3. Entidades

| Entidad | Campos principales | Relación |
| --- | --- | --- |
| Emisión | EXP_FOLIO; subtipo (1 o 4); EXP_VARIANTE (Completa · Comisión · Persona); EXP_CENTRO; EXP_FECHA_CORTE; EXP_PERIODO_INICIO; EXP_FORMATO; archivos (nombre, EXP_HUELLA, páginas); documentos incluidos (folio de origen, sección, orden, página); usuario; visita (si la hay); persona (EXP-4); estado | N por empresa |
| Autodiagnóstico calculado | Centro; fecha de corte; periodo; resultados por rubro e inciso (resultado, motivo, faltantes, documento); datos informativos; emisión a la que se ligó | Se recalcula al consultar; se guarda una copia por emisión de EXP-1 |
| Visita | Fecha, autoridad, número de orden, materia, centro, archivo del acta, representantes de la Comisión, requerimientos, cierre del acta (informativo), fecha límite, escrito y acuse, estado | N por empresa |
| Persona entrevistada | Visita; persona del alta (o nombre libre si no está en el sistema); EXP-4 emitido | N por visita |
| Documento a demanda | Tipo; persona o documento de origen; usuario; fecha; huella; visita (si la hay) | N |

---

## 4. Alcance de una emisión (E4)

### 4.1 Parámetros

| Variable | Regla |
| --- | --- |
| EXP_CENTRO | Obligatorio. En una visita, el de la visita (no editable) |
| EXP_FECHA_CORTE | Fecha de la generación (fecha del sistema); no editable |
| EXP_PERIODO_INICIO | EXP_FECHA_CORTE menos 12 meses, más un día. El usuario puede poner una fecha anterior; nunca posterior |
| EXP_VARIANTE | Completa (RH, acompañamiento); Comisión (RH, acompañamiento; coordinación y secretaría con acceso de visita, §8.2); Persona (EXP-4) |

### 4.2 Persona del centro

Una persona pertenece a EXP_CENTRO **para un registro** si su CT_DOMICILIO a la fecha del registro (término del curso, fecha de la manifestación del CSI-3) es EXP_CENTRO. Para los datos a la fecha de corte (rubros 6 y 8 d, datos informativos), cuenta su CT_DOMICILIO a la fecha de corte.

---

## 5. Selección de documentos por sección

Orden general dentro de cada sección: el que indica cada apartado; a igual criterio, por folio. **Una sección sin documentos no se genera ni aparece en el índice** (modelo, 0.5).

### 5.1 Sección 1. Capacitación y adiestramiento impartidos (rubro 4)

1. **Grupos y cortes:** estado Cerrado, fecha de término (o de corte en el asincrónico) dentro del periodo, con al menos una persona del centro (§4.2). Se excluyen los cursos de capacitación inicial (su evidencia es el GC-5, a demanda).
2. **Por curso**, ordenados por la fecha de término del primer grupo incluido: GC-1 en la versión aplicada a los grupos incluidos (si hay varias versiones, cada una antes de sus grupos); después, por grupo o corte, GC-3 (todas las sesiones, en orden) y GC-4 firmada (todas sus versiones, la vigente primero).
3. **Agentes:** al final de la sección, un GC-2 por agente distinto de los cursos incluidos, con la consulta al padrón más reciente anterior al inicio del último grupo incluido de ese agente. El agente interno también se incluye.
4. Los GC-3 y GC-4 se insertan completos, aunque incluyan personas de otros centros (son documentos firmados).
5. **Variante Comisión:** solo GC-1 y GC-2.

### 5.2 Sección 2. Cláusulas de capacitación (rubro 6)

Hoja generada por este módulo, titulada «Cláusulas de capacitación», con el texto vigente que entrega Axia RH: cláusula general del contrato individual; [SI MOD_PRUEBA = Sí] cláusula de capacitación inicial [FIN SI]; [SI hay contrato colectivo cargado] cláusula de capacitación del contrato colectivo, con su identificación [FIN SI]. Si Axia RH no entrega el texto, la sección no se genera. Igual en la variante Comisión.

### 5.3 Sección 3. Comisión Mixta (rubro 7)

Solo si la Comisión tiene DOC-2 firmado (cualquier estado). En este orden:

1. [SI SINDICATO = Sí] DOC-1 de la integración vigente, con acuse. [FIN SI]
2. DOC-2 de la integración vigente (la última instalación o renovación), con Anexo A, Anexo B y Anexo Único.
3. F-4 con fecha posterior a ese DOC-2, por fecha.
4. DC-1 de esa integración.
5. F-1 con FECHA_SESION dentro del periodo, por NUM_SESION.
6. F-5 más reciente firmado.

No se incluyen F-2 (nunca), F-3 (va en la sección 6) ni el registro de objeciones (a demanda). Si la Comisión está Disuelta, se incluyen el DOC-2 de la última integración y los F-1 del periodo. Igual en la variante Comisión.

### 5.4 Sección 4. Planes y programas (rubro 8)

1. **Programas:** estado Vigente, con EXP_CENTRO entre sus centros (E10), por fecha de inicio.
2. **Por programa:** PPC-1 firmado con sus anexos y, si los tiene, la constancia de difusión o de solicitud oportuna; PPC-4 aprobados, por número; DC-2 vigente del programa; calendario de avance a EXP_FECHA_CORTE (lo genera planes y programas en el momento).
3. **Al final:** PPC-3 vigentes de los puestos con personas activas en el centro a la fecha de corte, por puesto.
4. No se incluyen las copias individuales del PPC-3 (a demanda; van en el EXP-4).
5. Igual en la variante Comisión.

### 5.5 Sección 5. Productividad (rubro 9)

Sin documentos propios: tabla de remisiones (modelo, EXP-1). Se genera solo si la sección 4 tiene documentos. Filas:

- una por programa de la sección 4: «Acciones en materia de productividad del programa {{PPC_FOLIO}}», con la página del apartado I.12 dentro del PPC-1 (si planes y programas no expone la página o el marcador, la página de inicio del PPC-1);
- una fila con EXP_F1_PRODUCTIVIDAD_FOLIOS: F-1 de la sección 3 con al menos un punto de los numerales 4, 11, 12 o 13;
- una fila con el F-5 de la sección 3, si existe.

Título «Productividad»; no usa la palabra «programa» para estos documentos.

### 5.6 Sección 6. Constancias (rubro 10)

1. **DC-3:** estado Entregada o Autentificada (no Anulada), con DC3_FECHA_TERMINO dentro del periodo y persona del centro a esa fecha. Agrupadas por curso (por fecha de término del grupo) y, dentro de cada curso, por nombre. Incluye las de origen Examen de suficiencia y las de capacitación inicial. Índice: curso, folio, persona y fecha de término; **sin fecha de entrega** (E11).
2. **CSI-2:** constancias de agentes externos con su autentificación, con el mismo criterio, dentro de su curso.
3. **CSI-3:** con fecha de manifestación dentro del periodo y persona del centro, con su documento o el resultado del examen.
4. **Certificaciones de competencia** de personas del centro registradas en el periodo.
5. **F-3 vigente**, si CMPCA_FIRMA_DC3 = Digitalizada. Se inserta el acuerdo firmado **sin** los archivos de imagen de firma.
6. **Variante Comisión:** no se insertan imágenes. Tabla por curso con folio, nombre, fecha de término y DC3_AUTENTIFICA; sin CURP. El CSI-3 y las certificaciones solo como renglones de la tabla (persona, curso o norma, fecha, resultado).

### 5.7 Sección 7. Aviso de la lista de constancias (rubro 11)

Periodos del SIRCE con SIRCE_FECHA_LIMITE ≤ EXP_FECHA_CORTE, de los programas de la sección 4 y de los programas anteriores inmediatos que cubrían el centro, en estado Presentado: CSI-5 y acuse de cada lista presentada del periodo, por periodo. Los periodos Vencidos no se imprimen (solo cuentan en el EXP-2). Igual en la variante Comisión.

### 5.8 Documentos a demanda

Desde la ficha de la persona, del documento o de la visita, RH genera: GC-5, F-2, CSI-1, CSI-4, CSI-6, expediente de la DNC, copia individual del PPC-3, registro de objeciones de la Base 17, GC-6 (totales), archivo de carga del SIRCE. Cada uno queda en la bitácora; si hay una visita abierta del mismo centro, el sistema pregunta si se entregó a la autoridad y, con Sí, lo agrega al EXP-3 con su huella.

---

## 6. Autodiagnóstico (EXP-2)

### 6.1 Cálculo

Se calcula para EXP_CENTRO a la fecha de corte, con el periodo de §4.1. Si un dato necesario no existe o no se puede leer, el inciso es «No cuenta» y el motivo es «Falta el dato: {nombre}». Cada inciso guarda: resultado, motivo (texto), faltantes (lista) y documento que lo acredita (folio).

| Rubro e inciso | Cuenta | No cuenta (motivo) | No aplica |
| --- | --- | --- | --- |
| 4 | (i) Al menos un programa Vigente cubre el centro; (ii) al menos un grupo o corte Cerrado de §5.1, punto 1; (iii) ningún curso de un programa vigente del centro con fecha programada + GC_CIERRE_PLAZO_DIAS días hábiles < fecha de corte y sin «R» en algún puesto del centro | El que falle; con (iii), lista de cursos vencidos | — |
| 6 | Texto de la cláusula general entregado por Axia RH; [SI MOD_PRUEBA = Sí] texto de la cláusula de capacitación inicial [FIN SI]; toda persona activa del centro con contrato firmado = Sí; [SI hay CCT] cláusula de capacitación del CCT entregada [FIN SI] | El que falle; lista de personas sin contrato firmado | Inciso del CCT si no hay contrato colectivo |
| 7 a) | DOC-2 firmado; Comisión Instalada o En renovación; DC-1 firmado de la integración vigente | CMPCA_OBLIGATORIA = Verdadero y Comisión no Instalada ni En renovación; o falta el DC-1 | CMPCA_OBLIGATORIA = Falso y sin DOC-2 |
| 7 b) (numeral 4), c) (numeral 11), e) (numeral 12) | Al menos un F-1 del periodo con el punto del numeral y resultado registrado (acuerdo, sin acuerdo o «sin asuntos en el periodo») | Ningún F-1 del periodo con el punto | Sin DOC-2 |
| 7 d) (numeral 13) | Al menos un F-1 del periodo con el punto, o todas las objeciones del registro del periodo resueltas dentro de CMPCA_DIAS_RESOLUCION | Algún programa vigente con PPC_PROD_ACUERDOS = Sí o CMPCA_MOD_PRODUCTIVIDAD = Sí, y ni F-1 ni objeciones resueltas | CMPCA_MOD_PRODUCTIVIDAD = No y PPC_PROD_ACUERDOS = No en todos los programas vigentes del centro |
| 8 a) | Al menos un programa Vigente con el centro | Centro sin programa vigente | — |
| 8 b) | Primer programa del centro aprobado ≤ CENTRO_INICIO_OPERACIONES + plazo de la tabla normativa; sin días entre el fin de un programa del centro y el inicio del siguiente | Fuera de plazo; hueco (con fechas); o falta CENTRO_INICIO_OPERACIONES | — |
| 8 c) | Vigencia de cada programa vigente del centro ≤ tope de la tabla normativa | Lista de programas que la superan | — |
| 8 d) | Todo puesto con personas activas en el centro a la fecha de corte está en el Anexo A o en un PPC-4 aprobado de algún programa vigente del centro | Lista de puestos sin programa | — |
| 8 e) a j) | PPC_AUTODIAGNOSTICO de cada programa vigente del centro. Agregación: «No cuenta» si algún programa da «No cuenta»; «Cuenta» si ninguno da «No cuenta» y al menos uno da «Cuenta»; «No aplica» si todos dan «No aplica» | Motivo del programa, con su folio | Ídem |
| 9 | «Sin calificación», con la nota fija del modelo | — | — |
| 10 a) | Toda persona del centro con DC3_APROBADA = Sí en un grupo, corte o GC-5 cerrado con término en el periodo tiene una DC-3 (o CSI-2) en estado Entregada | Lista de cursos y número de personas sin constancia entregada, aunque haya CSI-6 | Ninguna persona del centro aprobada en el periodo |
| 10 b) Comisión | Toda DC-3 del periodo con DC3_AUTENTIFICA = Comisión tiene registradas las firmas de un propietario de cada representación | Folios con firmas faltantes o de personas que no eran integrantes vigentes | Ninguna DC-3 del periodo con DC3_AUTENTIFICA = Comisión |
| 10 c) Empresa | Toda DC-3 del periodo con DC3_AUTENTIFICA = Empresa tiene la firma de REP_NOMBRE | Folios sin la firma | Ninguna DC-3 del periodo con DC3_AUTENTIFICA = Empresa |
| 10 d) | Todo CSI-3 del periodo de personas del centro tiene DC3_SUF_RESULTADO | Lista de CSI-3 sin resolver | Sin CSI-3 en el periodo |
| 11 | Todo periodo de §5.7 está Presentado | Periodos Vencidos (con fecha límite) | Ningún periodo con SIRCE_FECHA_LIMITE ≤ fecha de corte |

Rubros 1, 2, 3 y 5: resultado «Fuera de Axia CYA» y EXP_LINEA_RESPONSABLE de la tabla fija: 1 Seguridad social · Axia RH; 2 Subcontratación · Axia Compliance; 3 Contrato de servicios especializados · Axia Compliance; 5 Tipo de contratación · Axia RH.

### 6.2 Datos informativos (nunca en el exhibible)

| Variable | Cálculo |
| --- | --- |
| EXP_DC3_TARDIAS_N, EXP_DC3_TARDIAS_CURSOS | DC-3 del periodo, de personas del centro, con DC3_ENTREGA_TARDIA = Sí; cursos con al menos una |
| EXP_SESIONES_PROGRAMADAS, EXP_SESIONES_CELEBRADAS | Sesiones ordinarias del calendario de la Comisión con fecha en el periodo; F-1 ordinarios del periodo |
| EXP_F5_VENCIDO, EXP_F5_FECHA_LIMITE | Aniversario de FECHA_INSTALACION vencido sin F-5 firmado |
| EXP_ACTIVAS_N, EXP_SIN_CURSO_N, EXP_SIN_CURSO_PCT | Personas activas del centro a la fecha de corte; de ellas, las que no tienen ningún registro del historial con término en el periodo (cualquier resultado); porcentaje con un decimal |

En pantalla, RH puede abrir la lista de personas sin curso; el impreso solo lleva el número.

### 6.3 Pantalla

Tablero con un renglón por rubro (semáforo por resultado: Cuenta, No cuenta, No aplica; gris para «Sin calificación» y «Fuera de Axia CYA»), detalle por inciso con enlace al documento o al faltante en su módulo, y los datos informativos. Botones: «Imprimir autodiagnóstico» (EXP-2) y «Generar expediente».

---

## 7. Emisión y generación (E5, E8)

1. **Botón «Generar expediente».** Pide EXP_CENTRO (salvo en visita), EXP_VARIANTE y EXP_FORMATO: Índice · Por sección · Todo en uno.
2. **Pasos:** (a) calcular la lista de documentos (§5) y el autodiagnóstico (§6); (b) obtener el número de páginas de cada documento; (c) generar el EXP-1 con las páginas; (d) generar los archivos; (e) calcular EXP_HUELLA (SHA-256) de cada archivo; (f) guardar la emisión y la copia del autodiagnóstico; (g) si hay una visita abierta del centro, ligar la emisión al EXP-3.
3. **Archivos:** con «Por sección», un archivo de índice y un archivo por sección con documentos, con nombres `{EXP_FOLIO} - 0 Indice.pdf`, `{EXP_FOLIO} - 1 Capacitacion.pdf`… (sin acentos ni caracteres especiales); en «Todo en uno», un archivo. Paginación por archivo; en «Todo en uno», el índice indica además la página global.
4. **Velocidad.** Índice y autodiagnóstico en menos de 5 segundos; cada sección se entrega en cuanto termina, con barra de avance; «Todo en uno» al final. El sistema guarda el número de páginas de cada documento firmado al cargarlo, para no contarlas en la emisión.
5. **Inmutabilidad.** Una emisión no se modifica. Si cambia un documento de origen, se emite otra.
6. **Variante Comisión durante una visita:** la genera el sistema al registrar la visita y cada vez que la coordinación o la secretaría la abren; cada apertura se registra en la bitácora y no crea emisión nueva si no cambió ningún documento.

---

## 8. Visita de inspección (E8, E13; Nota de Cerebro 12 de la Comisión)

### 8.1 Registro

Pantalla «Registrar visita de inspección» (RH): EXP_VISITA_FECHA (obligatoria, ≤ hoy), EXP_VISITA_AUTORIDAD (obligatoria), EXP_VISITA_ORDEN, EXP_VISITA_MATERIA (lista: Capacitación y adiestramiento · Condiciones generales de trabajo · Seguridad y salud · Otra), centro (obligatorio), EXP_VISITA_ACTA_ARCHIVO (se puede cargar después), EXP_VISITA_CIERRE_FECHA (opcional, informativa). Botón «Generar expediente de la visita», que abre §7 con el centro fijo.

### 8.2 Acceso de la Comisión

Al registrar la visita: aviso en el usuario y por correo a la coordinación y la secretaría vigentes; acceso de solo lectura a la variante Comisión del centro desde el registro hasta EXP_OBSERVACIONES_FECHA_LIMITE. Punto propuesto en la Comisión: «Visita de inspección del {{EXP_VISITA_FECHA}}» en la siguiente sesión ordinaria, o extraordinaria si RH lo pide.

### 8.3 Plazo para observaciones (E13)

- Se calcula al registrar la visita: EXP_OBSERVACIONES_FECHA_LIMITE = quinto día hábil contado a partir del día hábil siguiente a EXP_VISITA_FECHA, con los días inhábiles de la autoridad (tabla normativa; plazo de 5 días hábiles con vigencia). El cierre del acta no cambia el cálculo; si la diligencia dura varios días, el plazo sigue contando desde el día siguiente a la llegada.
- Si RH corrige EXP_VISITA_FECHA, el plazo se recalcula y queda en la bitácora.
- Alertas a RH y al equipo de acompañamiento: al registrar la visita, a la mitad del plazo y el día hábil anterior al vencimiento.
- Se cierra con EXP_OBSERVACIONES_PRESENTADAS = Sí, EXP_OBSERVACIONES_FECHA y carga del acuse (obligatoria).

### 8.4 Personas entrevistadas y requerimientos

RH agrega personas del alta (búsqueda por nombre) o, si no están en el sistema, captura el nombre libre (sin EXP-4). Por cada persona del alta, el sistema emite el EXP-4 (§9) y lo liga a la visita. EXP_VISITA_REQUERIMIENTOS: texto libre; EXP_VISITA_REPRESENTANTES: selección de integrantes vigentes.

---

## 9. EXP-4 · Expediente de la persona entrevistada

1. **GC-7** generado por gestión de cursos a EXP_FECHA_CORTE, periodo desde FECHA_INICIO.
2. **Todas las DC-3** de la persona en estado Entregada o Autentificada y los CSI-2 con su constancia (no solo las del periodo), por fecha de término.
3. **Contrato individual** firmado (Axia RH). Si no existe, la fila no se imprime.
4. [SI PRUEBA_OPCION = Capacitación inicial y PERIODO_FIN ≥ EXP_FECHA_CORTE] Copia individual del PPC-3 con acuse. [FIN SI]
5. No incluye GC-5 ni F-2.

Se puede emitir fuera de una visita (ficha de la persona, RH).

---

## 10. Alertas

| Alerta | Disparo | Destinatarios | Se cierra con |
| --- | --- | --- | --- |
| Visita registrada | Registro de la visita | Coordinación y secretaría vigentes | — (aviso) |
| Plazo para observaciones | Registro de la visita; mitad del plazo; día hábil anterior al vencimiento | RH y equipo de acompañamiento | Escrito con acuse |
| Plazo vencido | EXP_OBSERVACIONES_FECHA_LIMITE sin escrito | RH y equipo de acompañamiento | Escrito con acuse |

El autodiagnóstico no genera alertas propias: los faltantes ya tienen alertas en sus módulos.

---

## 11. Accesos

| Función | EXP-1 completa | EXP-1 Comisión | EXP-2 | EXP-3 | EXP-4 | Documentos a demanda |
| --- | --- | --- | --- | --- | --- | --- |
| RH | Sí | Sí | Sí | Sí, con el archivo del acta | Sí | Sí |
| Equipo de acompañamiento de Axia | Sí | Sí | Sí | Sí, sin el archivo del acta | Sí | Sí |
| Coordinación y secretaría vigentes | No | Solo durante una visita (§8.2) | No | No | No | No |
| Demás integrantes, jefaturas y personas | No | No | No | No | No | No |

---

## 12. Conservación

Emisiones (archivos y registro), copias del autodiagnóstico y visitas: sin borrado automático, conforme a la tabla transversal de conservación; al cumplirse el plazo, «Conservación cumplida» y RH decide. El archivo del acta se conserva con la visita.

---

## 13. Casos de prueba

| # | Caso | Resultado esperado |
| --- | --- | --- |
| 1 | Emisión completa, centro con todo al día | Siete secciones; índice sin calificaciones; EXP-2 con todo «Cuenta» salvo 9 (sin calificación) y los «No aplica» que correspondan |
| 2 | Revisión de las plantillas del EXP-1 y del EXP-4 | No tienen acceso a EXP_RESULTADO, EXP_MOTIVO ni a los datos informativos |
| 3 | Centro sin cursos cerrados en el periodo | La sección 1 no se genera ni aparece en el índice; rubro 4 «No cuenta» |
| 4 | Grupo con personas de dos centros | Se incluye en ambos centros; GC-3 y GC-4 completos |
| 5 | Persona cambió de centro después del curso | Su DC-3 aparece en el centro donde estaba a la fecha de término |
| 6 | Variante Comisión | Sin GC-3, GC-4, imágenes de DC-3, CURP, GC-5, F-2 ni GC-7; tabla de constancias con autentificación |
| 7 | DC-1 | Aparece solo en la sección 3 |
| 8 | Índice de la sección 6 | Folio y fecha de término; sin fecha de entrega |
| 9 | Dos programas vigentes que cubren el centro (E10) | Sección 4 con ambos; 8 d) evalúa la unión de sus puestos |
| 10 | Puesto creado después de aprobar el programa, con una persona activa | 8 d) «No cuenta» con el puesto |
| 11 | Falta CENTRO_INICIO_OPERACIONES | 8 b) «No cuenta — Falta el dato: inicio de operaciones del centro» |
| 12 | Hueco de 10 días entre programas sucesivos | 8 b) «No cuenta» con las fechas |
| 13 | F-1 trimestrales con el punto del numeral 4 marcado «Sin asuntos en el periodo» | 7 b) «Cuenta» |
| 14 | Sin Comisión, CMPCA_OBLIGATORIA = Falso | 7 a) a e) «No aplica»; sección 3 no se genera |
| 15 | 70 personas sin Comisión | 7 a) «No cuenta»; constancias detenidas en autentificación → 10 a) «No cuenta» |
| 16 | 30 personas con Comisión por MOD_PRUEBA | 10 b) «No aplica»; 10 c) evaluado |
| 17 | DC-3 con CSI-6 sin firmas completas | 10 a) «No cuenta»; el CSI-6 no aparece en el exhibible |
| 18 | Primer año del programa, sin periodo vencido del SIRCE | 11 «No aplica»; sección 7 no se genera |
| 19 | Periodo vencido sin CSI-5 | 11 «No cuenta»; el periodo no aparece en la sección 7 |
| 20 | Rubro 9 | «Sin calificación» con la nota; sección 5 con remisiones y sin la palabra «programa» en el título |
| 21 | Registro de una visita | Aviso a coordinación y secretaría; acceso a la variante Comisión; punto propuesto en la Comisión; plazo calculado y primera alerta |
| 22 | Visita el viernes 4, con lunes 7 hábil para la autoridad | El plazo cuenta del lunes 7 al viernes 11; fecha límite: viernes 11 (salvo días inhábiles de la autoridad) |
| 23 | Visita de dos días | El plazo cuenta desde el día siguiente al primer día; la fecha de cierre del acta no lo cambia |
| 24 | RH genera un GC-5 a demanda durante la visita y responde que sí se entregó | Queda en el EXP-3 con su huella |
| 25 | Persona entrevistada que no está en el sistema | Se registra el nombre; sin EXP-4 |
| 26 | Emisión «Por sección» | Un archivo por sección con documentos, índice aparte, huella por archivo, un solo folio |
| 27 | Se reexpide una DC-3 después de una emisión | La emisión anterior no cambia; la siguiente trae la nueva |
| 28 | Jefatura o persona trabajadora | Sin acceso a ningún documento de este módulo |
| 29 | Cualquier impreso | Arial; cuerpo justificado en los documentos propios; sin marcas; sin AXIA ni AEXIS; pie con folio y página |
| 30 | Curso con fecha programada ayer, sin cerrar | No cuenta como vencido mientras no pase el plazo de cierre |
| 31 | La coordinación abre la variante Comisión dos veces sin cambios en los documentos | Dos registros en la bitácora; una sola emisión |

---

## 14. Dependencias de otros módulos y líneas

1. **Varios programas por empresa (E10):** depende de que planes y programas lo admita (corte, sección 4, punto 5). Mientras tanto, la consulta «programas vigentes que cubren un centro» devuelve el plan único.
2. **Identificador del numeral en los puntos del F-1:** requisito nuevo para la Comisión (corte, sección 4, punto 2). Sin él, los incisos 7 b) a e) no se pueden calcular.
3. **Página del apartado I.12** dentro del PPC-1 (§5.5): planes y programas debe exponerla.
4. **Días inhábiles de la autoridad** en la tabla normativa (§0, punto 7).
5. **Encargos a Axia RH:** cláusulas, estado del contrato firmado por persona, PDF del contrato y CT_DOMICILIO con historial por fecha (§2.1).
6. **Encargos a Axia Plataforma:** DOC_FOLIO tipo EXP; plazo de 5 días hábiles y días inhábiles de la autoridad; función «Integrante de comisión mixta» con la variante Comisión durante una visita; alta del prefijo EXP_.

---

## 15. Impacto en el sistema

Variables nuevas de esta especificación (las del modelo están en su «Impacto en el sistema» y no se repiten):

| Variable | Nivel | Tipo | Validación | Qué activa |
| --- | --- | --- | --- | --- |
| EXP_EMISION_ESTADO | Calculada (emisión) | En generación · Emitido · Fallido | §1.1 | Flujo; bitácora |
| EXP_FORMATO | Evento (emisión) | Índice · Por sección · Todo en uno | Obligatorio | Archivos (§7) |
| EXP_VISITA_ESTADO | Calculada (visita) | En plazo de observaciones · Observaciones presentadas · Plazo vencido | §1.2 | Accesos; alertas |
| EXP_ENTREVISTADO_LIBRE | Evento (visita) | Texto | Solo si la persona no está en el alta | EXP-3 |
| EXP_DOC_DEMANDA_TIPO | Evento | Lista de §5.8 | — | Bitácora; EXP-3 |
| EXP_LIGADO_VISITA | Evento (documento a demanda) | Sí/No | Pregunta si hay visita abierta del centro | EXP-3 |
