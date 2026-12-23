# Modelo - Constancias DC-3, DC-1 y aviso en el SIRCE

Línea: Axia CYA (módulo 2, Constancias y reporte). **Versión 1.0 del 06/12/2026. Cerrado: aprobado por el usuario en revisión final el 06/12/2026.** Decisiones C1-A y C2 a C10 y reglas R1 a R9 (R3 con cambio: entidad y municipio del centro de trabajo).

Convenciones: variables en MAYÚSCULAS_CON_GUION_BAJO y, en el texto, {{VARIABLE}}. Texto condicional: [SI condición] … [FIN SI]. Las marcas nunca se imprimen. «la Empresa»; «la Persona Trabajadora» en los documentos individuales; «las personas trabajadoras» en los colectivos. Arial. Los documentos que recibe el cliente no llevan marca AXIA ni AEXIS. Cuerpo del texto justificado; títulos, subtítulos, tablas y bloques de firma conservan su alineación. La DC-3 y el DC-1 conservan el formato oficial.

Fuentes cotejadas el 06/12/2026: Acuerdo STPS del 14/06/2013 (texto del DOF, arts. 7, 8, 24, 25, 26 y 27), su reforma del 16/11/2017 (solo cambió el art. 27 en cuanto a la forma de presentar los formatos), formato DC-1 oficial, formato DC-3 oficial, Guía Rápida del SIRCE y plantilla de carga masiva con sus catálogos (archivos aportados por el usuario), acuerdo de simplificación del 04/04/2025 y LFT, arts. 153-T, 153-U y 153-V.

---

## 0. Notas para el sistema (no se imprimen)

**Activación.** Este modelo opera solo con gestión de cursos (decisión del 06/12/2026: la línea sale completa y sin sustitutos). Un curso cerrado según el contrato de datos de la sección 0.2 dispara las DC-3.

### 0.1 Documentos del modelo

| Núm. | Documento | Tipo | Se genera cuando |
| --- | --- | --- | --- |
| DC-3 | Constancia de competencias o de habilidades laborales | Formato oficial (Acuerdo, art. 24, fr. IV, inciso a) | Persona aprobada en un curso cerrado, o en el examen de suficiencia |
| CSI-1 | Acuse de entrega de la constancia | Individual | Al entregar cada DC-3 |
| CSI-2 | Registro de constancia expedida por agente capacitador externo | Interno | Cuando el agente entrega su propia DC-3 |
| CSI-3 | Manifestación de la Persona Trabajadora y constancia de capacidad acreditada (art. 153-U LFT) | Individual | Cuando una persona se niega a un curso del plan por considerar que ya tiene los conocimientos |
| CSI-4 | Relación de constancias para revisión de la Comisión | Colectivo | Antes de presentar cada aviso en el SIRCE |
| CSI-5 | Constancia de presentación del aviso en el SIRCE | Interno | Al cargar el acuse |
| CSI-6 | Constancia de solicitud oportuna de autentificación | Interno | Cuando vence el plazo de entrega sin las firmas de autentificación (C4) |
| Archivo de carga | Plantilla de carga masiva del SIRCE (hojas CONSTANCIAS y NORMAS) | Archivo | Por cada aviso |
| DC-1 | Informe sobre la constitución de la Comisión | Formato oficial (Acuerdo, art. 8, fr. I) | Al registrar el acta de instalación y en cada renovación (C10) |

Folios: DOC_FOLIO de Axia Plataforma con los tipos DC3, CSI y DC1.

### 0.2 Contrato de datos del curso cerrado (lo entrega gestión de cursos)

| Dato | Variable | Regla |
| --- | --- | --- |
| Curso del plan o PPC-3 | DC3_CURSO_REF | Obligatorio; liga al plan vigente o al programa de capacitación inicial |
| Nombre del curso | DC3_CURSO_NOMBRE | Sin los caracteres que rechaza el SIRCE (°, !, ", /, #, $, %, &, paréntesis, =, ?, ¡, *, ¨, corchetes, <, >, comas, apóstrofos, guiones medios). Se valida en gestión de cursos al dar de alta el curso, para que el nombre sea el mismo en la DC-3 y en el aviso |
| Horas | DC3_HORAS | Entero (el SIRCE no acepta fracciones) |
| Inicio y término | DC3_FECHA_INICIO, DC3_FECHA_TERMINO | Término no posterior a la fecha de cierre |
| Área temática | DC3_AREA_TEMATICA | Clave del catálogo de áreas temáticas del SIRCE (tabla con vigencia) |
| Modalidad | DC3_MODALIDAD | Presencial · En línea · Mixta (catálogo del SIRCE) |
| Objetivo | DC3_OBJETIVO | Clave del catálogo de objetivos del SIRCE |
| Tipo de agente | DC3_AGENTE_TIPO | Interno · Externo · Otro (en línea sin agente registrado: Otro) |
| Agente | DC3_AGENTE_NOMBRE, DC3_AGENTE_RFC, DC3_AGENTE_REGISTRO | Externo: RFC hasta la homoclave (12 o 13 caracteres, sin la terminación del registro) y estatus «Activo» en el padrón de agentes de la STPS a la fecha del curso. Interno: DC3_AGENTE_NOMBRE = PATRON_RAZON_SOCIAL (Acuerdo, art. 24, fr. IV, inciso c, num. 4) |
| Instructor o tutor | DC3_INSTRUCTOR | Obligatorio; en cursos a distancia basta el nombre del tutor en línea |
| Resultado por persona | DC3_APROBADA (Sí/No) | Solo con lista de resultados firmada por el instructor o agente |
| Constancia del agente | DC3_EXPIDE_AGENTE (Sí/No) | Sí: se usa CSI-2 en lugar de generar la DC-3 |

### 0.3 Quién autentifica (DC3_AUTENTIFICA, calculada)

Valores: Comisión · Empresa. Se calcula a la fecha de término del curso (R1).
- **Regla aprobada (C1-A, 06/12/2026; sustituye a C1):** Comisión si PLANTILLA_NUM > 50; Empresa si PLANTILLA_NUM ≤ 50, aunque exista Comisión (art. 24, fr. II, del Acuerdo: con hasta 50 personas autentifica el patrón y «se omitirá» la firma del representante de las personas trabajadoras). La Base 15 del modelo de la comisión queda como está.

Con Comisión: firma una persona propietaria de cada representación vigente a la fecha de firma (por omisión, coordinación y secretaría). [SI CMPCA_FIRMA_DC3 = Digitalizada] Las firmas en imagen solo se aplican con F-3 vigente de ambos firmantes, a cursos del plan vigente y a personas de la lista firmada, y cada emisión se registra en la bitácora del F-3 (art. 24, fr. II, del Acuerdo). [FIN SI] La firma electrónica de la plataforma no se usa en la DC-3.

### 0.4 Reglas generales
- Logotipos: solo el de la Empresa y, en su caso, el del agente capacitador; nada que sugiera aval de la STPS (Acuerdo, art. 25).
- Copia de cada DC-3 entregada, como imagen del documento firmado, disponible al menos por el último año (Acuerdo, art. 26, fr. III) y conforme a la Base 16 de la comisión; sin borrado automático.
- Una DC-3 firmada no se edita: se reexpide con folio nuevo y se anula la anterior con motivo (C5). Las anuladas no van al SIRCE.
- Ninguna DC-3 para quien no aprobó.

### 0.5 Reglas aprobadas por el usuario el 06/12/2026

| # | Regla | Decisión |
| --- | --- | --- |
| R1 | Fecha para decidir quién autentifica | La plantilla (PLANTILLA_NUM) a la fecha de término del curso |
| R2 | Ocupación que imprime la DC-3 | La ocupación específica del catálogo del SIRCE ligada al puesto, no el área o subárea del reverso del formato |
| R3 | Entidad y municipio del archivo de carga | **Decisión del usuario:** los del centro de trabajo de la Empresa en que presta servicios la persona, no los de su domicilio |
| R4 | Constancia del agente que no coincide con el curso | No se autentifica hasta que el agente la corrija o RH justifique por escrito la diferencia |
| R5 | Constancia por examen de suficiencia | Curso = el del plan al que se negó la persona; periodo de ejecución = fecha del examen |
| R6 | Relación para la Comisión (CSI-4) | Totales por curso; la lista por persona se consulta en el sistema, sin CURP |
| R7 | Registro patronal del DC-1 | El del centro principal en el anverso; los demás centros en el reverso |
| R8 | Número total de integrantes del DC-1 | Propietarios y suplentes |
| R9 | Llenado automático de datos | Ocupación sugerida por el nombre del puesto y confirmada una sola vez por puesto; entidad y municipio confirmados una sola vez por centro; escolaridad capturada por la propia persona (sección 0.6) |

### 0.6 Datos que se llenan solos o una sola vez (R9)
- **Ocupación del puesto:** al crear o editar un puesto, el sistema compara su nombre con el catálogo de ocupaciones del SIRCE y propone las tres más parecidas; RH elige con un clic. Para los puestos que ya existen, una pantalla de confirmación en lote con la primera sugerencia preseleccionada. Se hace una vez por puesto, nunca por persona. Si el nombre del puesto no da ninguna coincidencia, RH busca en el catálogo.
- **Entidad y municipio (R3):** son los del centro de trabajo. En la configuración de Axia CYA, el sistema propone para cada centro la clave de entidad y de municipio del catálogo del SIRCE a partir del domicilio del centro en Axia RH, y RH la confirma una vez. Si el municipio del centro no está en el catálogo del SIRCE (municipios de creación reciente), RH elige el que el SIRCE tenga para esa zona y el sistema lo deja anotado.
- **Escolaridad:** la captura la propia persona en su expediente (nivel, documento e institución), igual que los datos que ya captura para Axia NOMs. Antes de generar el archivo de carga, el sistema avisa a RH de quién falta y le envía a esa persona un recordatorio.

---

## DC-3. Constancia de competencias o de habilidades laborales

Se usa el formato oficial DC-3 con su diseño y su reverso de catálogos. El sistema solo lo llena.

| Campo del formato | Valor |
| --- | --- |
| Nombre (apellido paterno, apellido materno y nombre o nombres) | {{TRAB_NOMBRE}} en ese orden |
| Clave Única de Registro de Población | {{TRAB_CURP}} |
| Ocupación específica (Catálogo Nacional de Ocupaciones) | Descripción de {{PUESTO_OCUPACION_SIRCE}} del puesto a la fecha de término (R2) |
| Puesto (dato no obligatorio) | {{PUESTO}} a la fecha de término |
| Nombre o razón social | {{PATRON_RAZON_SOCIAL}} |
| RFC con homoclave | {{PATRON_RFC}} |
| Nombre del curso | {{DC3_CURSO_NOMBRE}} |
| Duración en horas | {{DC3_HORAS}} |
| Periodo de ejecución | {{DC3_FECHA_INICIO}} a {{DC3_FECHA_TERMINO}} (año, mes y día) |
| Área temática del curso | {{DC3_AREA_TEMATICA}} (clave y denominación) |
| Nombre del agente capacitador o STPS | {{DC3_AGENTE_NOMBRE}} [SI DC3_AGENTE_TIPO = Externo] y {{DC3_AGENTE_REGISTRO}} [FIN SI] |
| Instructor o tutor | {{DC3_INSTRUCTOR}}, nombre y firma |
| Patrón o representante legal (nota 4/) | [SI DC3_AUTENTIFICA = Comisión] {{DC3_FIRMANTE_EMPRESA}}, representante de la Empresa ante la Comisión [FIN SI][SI DC3_AUTENTIFICA = Empresa] {{REP_NOMBRE}} [FIN SI] |
| Representante de las personas trabajadoras (nota 5/) | [SI DC3_AUTENTIFICA = Comisión] {{DC3_FIRMANTE_TRAB}} [FIN SI][SI DC3_AUTENTIFICA = Empresa] se deja vacía [FIN SI] |

Notas de uso: (1) Constancia por examen de suficiencia (art. 153-U LFT): mismos campos; el curso es el del plan al que se negó la persona y el periodo de ejecución es la fecha del examen (R5). (2) Si el agente expidió su propia DC-3 (DC3_EXPIDE_AGENTE = Sí), no se genera esta; se registra CSI-2.

---

## CSI-1. Acuse de entrega de la constancia

**ACUSE DE ENTREGA DE LA CONSTANCIA DE COMPETENCIAS O DE HABILIDADES LABORALES**

Folio de la constancia: {{DC3_FOLIO}}

{{TRAB_NOMBRE}} (la «Persona Trabajadora») recibe de {{PATRON_RAZON_SOCIAL}} (la «Empresa») la constancia de competencias o de habilidades laborales del curso «{{DC3_CURSO_NOMBRE}}», concluido el {{DC3_FECHA_TERMINO}}, con duración de {{DC3_HORAS}} horas.

[SI DC3_MEDIO_ENTREGA = Sistema] La constancia se puso a disposición de la Persona Trabajadora en el sistema el {{DC3_FECHA_ENTREGA}}, con aviso a su correo {{TRAB_EMAIL}}, y la consultó el {{DC3_FECHA_LECTURA}}. [FIN SI]
[SI DC3_MEDIO_ENTREGA = Impresa] La Persona Trabajadora recibe la constancia impresa el {{DC3_FECHA_ENTREGA}} y firma de recibido. [FIN SI]
[SI DC3_ENTREGA_BAJA = Sí] La relación de trabajo terminó el {{BAJA_FECHA}}; la constancia se envió al correo registrado el {{DC3_FECHA_ENTREGA}}. [FIN SI]

[SI DC3_MEDIO_ENTREGA = Impresa] Firma de recibido de la Persona Trabajadora: ____________ [FIN SI]

Nota de uso: la fecha que cuenta para el plazo de 20 días hábiles es DC3_FECHA_ENTREGA. El acuse en el sistema se genera solo, con la fecha y la lectura; no se imprime salvo que se pida.

---

## CSI-2. Registro de constancia expedida por agente capacitador externo

Registro interno (no se entrega a la Persona Trabajadora; se le entrega la constancia del agente).

| Dato | Valor |
| --- | --- |
| Persona | {{TRAB_NOMBRE}} · {{TRAB_CURP}} |
| Curso del plan | {{DC3_CURSO_REF}} · {{DC3_CURSO_NOMBRE}} |
| Agente y registro | {{DC3_AGENTE_NOMBRE}} · {{DC3_AGENTE_RFC}} · {{DC3_AGENTE_REGISTRO}} |
| Archivo de la constancia del agente | {{DC3_ARCHIVO_AGENTE}} |
| Cotejo | Persona, curso, horas, fechas y agente coinciden con el curso cerrado: {{DC3_COTEJO}} |
| Autentificación | Según DC3_AUTENTIFICA, con las mismas firmas de la DC-3 |

Nota de uso: si el cotejo no coincide, la constancia no se autentifica hasta que el agente la corrija o RH justifique la diferencia por escrito (R4).

---

## CSI-3. Manifestación y constancia de capacidad acreditada (art. 153-U LFT)

**PRIMERA PARTE. MANIFESTACIÓN DE LA PERSONA TRABAJADORA**

{{TRAB_NOMBRE}} (la «Persona Trabajadora»), que ocupa el puesto de {{PUESTO}} en {{PATRON_RAZON_SOCIAL}} (la «Empresa»), manifiesta que no desea recibir el curso «{{DC3_CURSO_NOMBRE}}», programado del {{DC3_FECHA_INICIO}} al {{DC3_FECHA_TERMINO}}, porque considera tener los conocimientos necesarios para el desempeño de su puesto y del inmediato superior.

Conforme al artículo 153-U de la Ley Federal del Trabajo, la Persona Trabajadora acreditará esa capacidad:
[SI DC3_SUF_VIA = Documento] con el documento siguiente, que entrega en este acto: {{DC3_SUF_DOCUMENTO}}. [FIN SI]
[SI DC3_SUF_VIA = Examen] presentando el examen de suficiencia ante {{DC3_AGENTE_NOMBRE}}, el {{DC3_SUF_FECHA_EXAMEN}}. [FIN SI]

Firma de la Persona Trabajadora: ____________ Fecha: {{DC3_SUF_FECHA_MANIFESTACION}}

**SEGUNDA PARTE. RESULTADO** (la firma la Empresa)

[SI DC3_SUF_RESULTADO = Acreditada] La Persona Trabajadora acreditó su capacidad [SI DC3_SUF_VIA = Documento] con el documento señalado, que la Empresa revisó el {{DC3_SUF_FECHA_RESULTADO}} [FIN SI][SI DC3_SUF_VIA = Examen] al aprobar el examen de suficiencia; se le expide la constancia {{DC3_FOLIO}} [FIN SI]. El curso se tiene por cubierto para ella en el plan vigente. [FIN SI]
[SI DC3_SUF_RESULTADO = No acreditada] La Persona Trabajadora no acreditó su capacidad; el curso sigue programado para ella en el plan vigente. [FIN SI]

{{REP_NOMBRE}}, por la Empresa.

Notas de uso: (1) Este documento no lleva consecuencias disciplinarias; si la persona no asiste a un curso después de no acreditar su capacidad, lo que proceda se rige por el Reglamento Interior de Trabajo y el módulo correspondiente de Axia RH. (2) Una certificación de un estándar de competencia (CONOCER) que acredite la capacidad se registra también como certificación de la persona y va en la hoja NORMAS del archivo de carga.

---

## CSI-4. Relación de constancias para revisión de la Comisión

**RELACIÓN DE CONSTANCIAS DE COMPETENCIAS O DE HABILIDADES LABORALES DEL PERIODO DEL {{SIRCE_PERIODO_INICIO}} AL {{SIRCE_PERIODO_FIN}}**

{{PATRON_RAZON_SOCIAL}} entrega a la Comisión Mixta de Capacitación, Adiestramiento y Productividad, el {{SIRCE_REVISION_FECHA_ENTREGA}}, la relación de las constancias expedidas en el periodo, para su revisión antes de presentar el aviso en el Sistema de Información de la Capacitación Empresarial (SIRCE) a más tardar el {{SIRCE_FECHA_LIMITE}} (Base 3, numeral 6).

| Curso | Agente | Horas | Término | Personas aprobadas | Constancias entregadas | Entregadas dentro del plazo |
| --- | --- | --- | --- | --- | --- | --- |
| {{DC3_CURSO_NOMBRE}} | {{DC3_AGENTE_NOMBRE}} | {{DC3_HORAS}} | {{DC3_FECHA_TERMINO}} | {{SIRCE_APROBADAS_N}} | {{SIRCE_ENTREGADAS_N}} | {{SIRCE_OPORTUNAS_N}} |

Total de constancias que se reportarán: {{SIRCE_TOTAL_CONSTANCIAS}}. [SI SIRCE_CERTIFICACIONES > 0] Certificaciones de competencia que se reportarán: {{SIRCE_CERTIFICACIONES}}. [FIN SI]

La Comisión puede hacer observaciones hasta el {{SIRCE_REVISION_LIMITE}}; constarán en el acta de la sesión (F-1). [SI SIRCE_REVISION_SIN_SESION = Sí] La Comisión no sesionó dentro del plazo. La Empresa presenta el aviso para cumplir su obligación; las observaciones posteriores se atenderán en la siguiente sesión. [FIN SI]

Recibe por la Comisión: {{INTEGRANTE_EMPRESA_CMPCA_1}} (coordinación) y {{INTEGRANTE_TRAB_CMPCA_1}} (secretaría), o registro de lectura en el sistema.

Nota de uso: la relación lleva nombres de cursos y totales; la lista por persona se consulta en el sistema, sin CURP (R6). Sin Comisión, no se genera.

---

## CSI-5. Constancia de presentación del aviso en el SIRCE

| Dato | Valor |
| --- | --- |
| Periodo del plan que se reporta | {{SIRCE_PERIODO_INICIO}} al {{SIRCE_PERIODO_FIN}} [SI SIRCE_CIERRE_PLAN = Sí] (cierre del plan antes de completar el año) [FIN SI] |
| Nombre de la lista en el SIRCE | {{SIRCE_LISTA_NOMBRE}} |
| Fecha límite | {{SIRCE_FECHA_LIMITE}} |
| Fecha de presentación | {{SIRCE_FECHA_PRESENTACION}} (en el F-5: FECHA_SIRCE) |
| Acuse | {{SIRCE_ACUSE_FOLIO}} (en el F-5: FOLIO_ACUSE_SIRCE), archivo {{SIRCE_ACUSE_ARCHIVO}} |
| Constancias reportadas | {{SIRCE_TOTAL_CONSTANCIAS}} |
| Archivos de carga | {{SIRCE_ARCHIVOS}} |
| Revisión de la Comisión | F-1 {{SIRCE_REVISION_F1}} o constancia de entrega oportuna |
| Responsable | {{SIRCE_RESPONSABLE}} (en el F-5: RESPONSABLE_SIRCE) |

Nota de uso: el sistema no presenta el aviso; RH lo presenta en el SIRCE y carga el acuse (C6).

---

## CSI-6. Constancia de solicitud oportuna de autentificación

{{PATRON_RAZON_SOCIAL}} (la «Empresa») hace constar que el {{DC3_FECHA_ENVIO_FIRMA}} envió a firma de autentificación las constancias del curso «{{DC3_CURSO_NOMBRE}}», concluido el {{DC3_FECHA_TERMINO}}, a {{DC3_FIRMANTES_PENDIENTES}}, y que al {{DC3_FECHA_LIMITE_ENTREGA}} faltaba la firma de {{DC3_FIRMAS_FALTANTES}}. Las constancias se entregarán en cuanto queden autentificadas.

Firman Recursos Humanos y la coordinación de la Comisión.

Nota de uso: la constancia no autoriza entregar la DC-3 sin autentificar (C4).

---

## Archivo de carga del SIRCE

El sistema genera el archivo con la plantilla vigente del SIRCE, sin alterar su formato (hojas, columnas, fuentes y macros), con todas las celdas en formato de texto alineado a la izquierda y un máximo de 8,000 registros por archivo; si hay más, genera varios.

**Hoja CONSTANCIAS** (una fila por DC-3 o CSI-2 no anulada del periodo; columna K vacía y atributos del curso llenos):

| Col. | Encabezado | Fuente | Validación previa |
| --- | --- | --- | --- |
| A | CURP | TRAB_CURP | 18 caracteres |
| B | NOMBRE | Nombre o nombres de TRAB_NOMBRE | Sin caracteres especiales |
| C | PRIMER APELLIDO | Apellido paterno | — |
| D | SEGUNDO APELLIDO | Apellido materno | Puede ir vacío |
| E | CLAVE ESTADO | SIRCE_CLAVE_ESTADO del centro de la persona (R3) | Obligatoria |
| F | CLAVE MUNICIPIO | SIRCE_CLAVE_MUNICIPIO del centro de la persona (R3) | Debe existir en el catálogo del SIRCE |
| G | CLAVE OCUPACION | PUESTO_OCUPACION_SIRCE | Obligatoria |
| H | CLAVE NIV ESTUDIOS | TRAB_ESCOLARIDAD_NIVEL | Obligatoria; dato que la persona proporciona (Acuerdo, art. 26, fr. I, inciso f) |
| I | CLAVE DOC PROBATORIO | TRAB_ESCOLARIDAD_DOCUMENTO | Vacía si H = 1 (Ninguno) |
| J | CLAVE INSTITUCION | TRAB_ESCOLARIDAD_INSTITUCION | Vacía si H = 1 |
| K | CLAVE CURSO | — | Siempre vacía |
| L | NOMBRE CURSO | DC3_CURSO_NOMBRE | Sin caracteres especiales |
| M | CLAVE AREA TEMATICA | DC3_AREA_TEMATICA | Del catálogo |
| N | DURACION | DC3_HORAS | Entero |
| O | FEC INICIO | DC3_FECHA_INICIO | DD/MM/AAAA, no futura |
| P | FEC TERMINO | DC3_FECHA_TERMINO | DD/MM/AAAA, no futura |
| Q | CLAVE TIP AGENTE | DC3_AGENTE_TIPO | 1 Interno · 2 Externo · 3 Otro |
| R | RFC AGENTE STPS | DC3_AGENTE_RFC | Solo con agente externo; 12 o 13 caracteres sin terminación |
| S | CLAVE MODALIDAD | DC3_MODALIDAD | Del catálogo |
| T | CLAVE CAPACITACION | DC3_OBJETIVO | Del catálogo de objetivos |
| U | CLAVE ESTABLECIMIENTO | SIRCE_CLAVE_ESTABLECIMIENTO del centro de la persona | Vacía si el centro es el que crea la lista |

**Hoja NORMAS** (opcional; Acuerdo, art. 26, fr. I, inciso e): CURP, CLAVE COMPETENCIA (catálogo de normas del SIRCE), FECHA EMISION CERTIFICADO, CLAVE ESTABLECIMIENTO, por cada certificación de competencia registrada de la persona.

Si una fila no pasa la validación, el sistema no la incluye y la lista para que RH la corrija antes de presentar el aviso.

---

## DC-1. Informe sobre la constitución de la Comisión

Se usa el formato oficial DC-1. El sistema lo llena con los datos del acta de integración e instalación y lo deja para firma y conservación (no se presenta a la STPS salvo que la requiera; Acuerdo, art. 8).

| Campo del formato | Valor |
| --- | --- |
| Denominación o razón social | {{PATRON_RAZON_SOCIAL}} |
| RFC con homoclave | {{PATRON_RFC}} |
| Registro patronal del IMSS | {{CENTRO_REGISTRO_PATRONAL}} del centro principal (R7) |
| CURP (persona física) | [SI PATRON_TIPO_PERSONA = Física] {{PATRON_CURP}} [FIN SI] |
| Calle, número, colonia, municipio, entidad, código postal | {{PATRON_DOMICILIO}} por campos |
| Teléfono y fax (no obligatorios) | Se dejan vacíos salvo que existan en la configuración |
| Correo electrónico | Correo de contacto de la Empresa (nombre canónico por confirmar en el diccionario; encargo a Axia RH si no existe) |
| Actividad o giro principal | {{PATRON_ACTIVIDAD}} |
| Número de trabajadores de la empresa | {{PLANTILLA_NUM}} a la fecha de constitución |
| Número de establecimientos en que rige | Número de centros del alcance de la Comisión |
| Número total de integrantes | Propietarios [SI REPRESENTANTES_SUPLENTES = Sí] y suplentes (R8) [FIN SI] |
| Fecha de constitución | {{FECHA_INSTALACION}} |
| Lugar y fecha de elaboración; firma | {{CENTRO_MUNICIPIO_ESTADO}}, fecha de elaboración; {{REP_NOMBRE}} |
| Reverso: establecimientos adicionales | Por centro del alcance: domicilio, RFC y {{CENTRO_REGISTRO_PATRONAL}} |

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación u omisión | Qué activa |
| --- | --- | --- | --- | --- |
| DC3_AUTENTIFICA | Calculada (Axia CYA) | Comisión · Empresa | Regla C1-A (0.3): PLANTILLA_NUM > 50 a la fecha de término del curso (R1) | Firmas de la DC-3 y CSI-2 |
| DC3_FIRMANTE_EMPRESA, DC3_FIRMANTE_TRAB | Evento (constancia) | Selección de INTEGRANTE_EMPRESA_CMPCA_n e INTEGRANTE_TRAB_CMPCA_n | Propietarios vigentes a la fecha de firma; por omisión coordinación y secretaría | DC-3 |
| DC3_CURSO_REF, DC3_CURSO_NOMBRE, DC3_HORAS, DC3_FECHA_INICIO, DC3_FECHA_TERMINO, DC3_AREA_TEMATICA, DC3_MODALIDAD, DC3_OBJETIVO, DC3_AGENTE_TIPO, DC3_AGENTE_NOMBRE, DC3_AGENTE_RFC, DC3_AGENTE_REGISTRO, DC3_INSTRUCTOR, DC3_APROBADA, DC3_EXPIDE_AGENTE | Evento (curso cerrado, de gestión de cursos) | Según 0.2 | Según 0.2 | DC-3, CSI-2, CSI-4, archivo de carga |
| DC3_FOLIO | Calculada | DOC_FOLIO tipo DC3 | Único | DC-3, CSI-1, CSI-3 |
| DC3_MEDIO_ENTREGA | Evento | Sistema · Impresa | Sistema | CSI-1 |
| DC3_FECHA_ENTREGA, DC3_FECHA_LECTURA, DC3_ENTREGA_BAJA | Evento | Fecha · fecha · Sí/No | Plazo: término + 20 días hábiles (tabla con vigencia) | CSI-1; F-5, apartado 4 (ENTREGA_OPORTUNA_N) |
| DC3_ARCHIVO_AGENTE, DC3_COTEJO | Evento | Archivo · Coincide/Diferencias | Solo con DC3_EXPIDE_AGENTE = Sí | CSI-2 |
| DC3_SUF_VIA, DC3_SUF_DOCUMENTO, DC3_SUF_FECHA_EXAMEN, DC3_SUF_FECHA_MANIFESTACION, DC3_SUF_RESULTADO, DC3_SUF_FECHA_RESULTADO | Evento | Documento · Examen; archivo; fechas; Acreditada · No acreditada | — | CSI-3 |
| DC3_FECHA_ENVIO_FIRMA, DC3_FIRMANTES_PENDIENTES, DC3_FIRMAS_FALTANTES, DC3_FECHA_LIMITE_ENTREGA | Evento | Fechas · personas | Se genera al vencer el plazo sin autentificar | CSI-6 |
| SIRCE_PERIODO_INICIO, SIRCE_PERIODO_FIN, SIRCE_CIERRE_PLAN | Calculada del plan (PPC) | Fechas · Sí/No | Un periodo por año del plan y otro al terminar el plan si no completó el año | CSI-4, CSI-5 |
| SIRCE_FECHA_LIMITE | Calculada | Fecha | Fin del periodo + 60 días hábiles (tabla con vigencia) | CSI-4, CSI-5; F-5 (FECHA_LIMITE_SIRCE) |
| SIRCE_REVISION_DIAS | Configuración propia de Axia CYA | Entero (días hábiles) | 15 | Fecha de entrega de CSI-4 |
| SIRCE_REVISION_FECHA_ENTREGA, SIRCE_REVISION_LIMITE, SIRCE_REVISION_SIN_SESION, SIRCE_REVISION_F1 | Evento | Fechas · Sí/No · folio | — | CSI-4, CSI-5 |
| SIRCE_APROBADAS_N, SIRCE_ENTREGADAS_N, SIRCE_OPORTUNAS_N, SIRCE_TOTAL_CONSTANCIAS, SIRCE_CERTIFICACIONES | Calculadas | Enteros | — | CSI-4, CSI-5 |
| SIRCE_LISTA_NOMBRE, SIRCE_FECHA_PRESENTACION, SIRCE_ACUSE_FOLIO, SIRCE_ACUSE_ARCHIVO, SIRCE_ARCHIVOS, SIRCE_RESPONSABLE | Evento | Texto · fecha · archivo · usuario | El acuse es obligatorio para cerrar el periodo | CSI-5; F-5 (FECHA_SIRCE, FOLIO_ACUSE_SIRCE, RESPONSABLE_SIRCE, SIRCE_PRESENTADO como alias) |
| SIRCE_CLAVE_ESTABLECIMIENTO | Configuración propia de Axia CYA, por centro | Texto (clave que asigna el SIRCE) | Vacía para el centro que crea la lista | Columna U |
| Catálogos del SIRCE (entidades, municipios, ocupaciones, niveles de estudio, documentos probatorios, instituciones, áreas temáticas, modalidades, objetivos, tipos de agente, normas de competencia) | Tablas de Axia Plataforma con vigencia | Clave · descripción | Se actualizan con los de la sección «Manuales y Ayuda» del SIRCE | Validaciones y archivo de carga |
| PUESTO_OCUPACION_SIRCE | Organigrama (Axia RH) | Clave del catálogo de ocupaciones del SIRCE | **Nueva; encargo a Axia RH.** Sugerida por el nombre del puesto; RH confirma una vez por puesto (R9) | DC-3, columna G |
| TRAB_ESCOLARIDAD_NIVEL, TRAB_ESCOLARIDAD_DOCUMENTO, TRAB_ESCOLARIDAD_INSTITUCION | Alta (Axia RH; las captura la persona) | Claves de los catálogos del SIRCE | **Nuevas; encargo a Axia RH.** TRAB_ESCOLARIDAD (texto) puede quedarse como descripción | Columnas H a J |
| SIRCE_CLAVE_ESTADO, SIRCE_CLAVE_MUNICIPIO | Configuración propia de Axia CYA, por centro | Claves de los catálogos del SIRCE | Propuestas a partir del domicilio del centro en Axia RH; RH confirma una vez (R3 y R9) | Columnas E y F |
| Certificaciones de competencia de la persona (estándar y fecha) | Evento (Axia CYA) | Clave del catálogo de normas · fecha | Opcional | Hoja NORMAS; CSI-3 |
