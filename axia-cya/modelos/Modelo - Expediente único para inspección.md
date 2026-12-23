# Modelo - Expediente único para inspección

> **Nota de Cerebro (21/12/2026).** Los rubros 2 y 3 (subcontratación y contrato de servicios especializados) son de **Axia REPSE**, no de Axia Compliance. Rige la Nota de Cerebro del 21/12/2026 de la especificación del expediente único.

Línea: Axia CYA (módulo 6, Expediente único para inspección). **Versión 1.0 del 06/12/2026. Cerrado: aprobado por el usuario el 06/12/2026.** Decisiones E1 a E13, reglas de calificación y propuestas 1 a 7 del «Corte - Expediente único para inspección» (octava versión, 06/12/2026).

Convenciones: variables en MAYÚSCULAS_CON_GUION_BAJO y, en el texto, {{VARIABLE}}. Texto condicional: [SI condición] … [FIN SI]. Las marcas nunca se imprimen. «la Empresa»; «la Persona Trabajadora» en los documentos individuales; «las personas trabajadoras» en los colectivos. Arial. Los documentos que recibe el cliente no llevan marca AXIA ni AEXIS. Prefijo propio: EXP_ (por verificar en el diccionario único antes del alta). Cuerpo del texto justificado; títulos, subtítulos, tablas y bloques de firma conservan su alineación.

Fuentes: «Referencia - Inspección en capacitación» (rubros 1 a 11 y método de la visita); especificaciones de la Comisión (§7; Notas de Cerebro 11 y 12), de la DNC (§11.3), de planes y programas (§10.6, §11.3; modelo, sección 0, autodiagnóstico del rubro 8), de constancias y SIRCE (§7) y de gestión de cursos (§7.4); LFT, art. 153-J (texto de la Cámara de Diputados, última reforma de la ley DOF 14-05-2026, aportado por el usuario; cotejado el 06/12/2026: el artículo no ha cambiado desde su reforma del DOF 30-11-2012); plazo de cinco días hábiles para observaciones y pruebas después de la visita (art. 68 LFPA y art. 35 RGITAS, según el acta), contado a partir del día hábil siguiente al día de la visita (precisión del usuario, 06/12/2026).

---

## 0. Notas para el sistema (no se imprimen)

### 0.1 Alcance

Este módulo no genera evidencia nueva de capacitación. Reúne, ordena e indexa los documentos que ya generan la Comisión, planes y programas, gestión de cursos y constancias y SIRCE, y los que entrega Axia RH para las cláusulas de capacitación. Además:

- califica el cumplimiento por rubro para uso interno (EXP-2);
- registra las visitas de inspección y lo que se exhibió en ellas (EXP-3);
- arma el expediente de cada persona entrevistada (EXP-4).

Los botones de expediente de cada módulo se conservan. El expediente único no los sustituye ni duplica sus documentos.

### 0.2 Documentos del modelo

| Núm. | Documento | Tipo | Se genera cuando |
| --- | --- | --- | --- |
| EXP-1 | Carátula e índice del expediente, con sus secciones | Exhibible. Variantes: completa y Comisión (0.3) | A solicitud de RH, en cualquier momento; durante una visita registrada |
| EXP-2 | Autodiagnóstico | **Interno.** Nunca forma parte del exhibible | A solicitud de RH o del equipo de acompañamiento; se recalcula al consultar |
| EXP-3 | Registro de la visita de inspección | Interno | Al registrar una visita |
| EXP-4 | Expediente de la persona entrevistada | Exhibible, individual | Por cada persona entrevistada que RH registra en la visita |

Folios: DOC_FOLIO de Axia Plataforma con el tipo EXP y los subtipos 1 a 4 (encargo).

### 0.3 Dos salidas y dos variantes (E1, E6)

- **Exhibible (EXP-1 y EXP-4).** Índice neutro: sección, documento, folio, fecha y página. **No lleva calificación, motivos, faltantes ni datos informativos.** Ningún texto del exhibible afirma ni niega cumplimiento.
- **Interno (EXP-2 y EXP-3).** Calificación «Cuenta · No cuenta · No aplica», motivo, faltante y datos informativos. Solo lo ven RH y el equipo de acompañamiento de Axia.
- **Variante completa de EXP-1:** la genera y la entrega RH.
- **Variante Comisión de EXP-1:** la consultan la coordinación y la secretaría vigentes durante una visita registrada (0.9). Sin CURP, sin imágenes de DC-3, sin GC-3 ni GC-4 con nombres, sin GC-5, F-2 ni GC-7 (columna «Versión Comisión» de 0.5).

### 0.4 Alcance de cada expediente (E4)

| Dato | Regla |
| --- | --- |
| EXP_CENTRO | Centro inspeccionado. Lo elige RH; en una visita registrada, el de la visita. El expediente incluye los documentos de toda la Empresa más los de las personas cuyo CT_DOMICILIO es ese centro |
| EXP_FECHA_CORTE | Fecha de la generación; no editable |
| EXP_PERIODO_INICIO | EXP_FECHA_CORTE menos 12 meses; RH puede ampliarlo, nunca reducirlo |
| Registros de ejecución | Cursos cerrados, F-1 y DC-3 con fecha dentro de EXP_PERIODO_INICIO a EXP_FECHA_CORTE |
| Documentos vigentes | DOC-2 (con sus F-4 posteriores), DC-1, programas vigentes que cubren el centro, DC-2 vigentes, PPC-3 vigentes de los puestos del centro, F-3 vigente: siempre, sin importar su fecha |
| Avisos del SIRCE | Periodos vencidos de los programas vigentes que cubren el centro y de los programas anteriores inmediatos |

### 0.5 Mapa de secciones y documentos (E7: cada documento una sola vez)

El exhibible sigue el orden en que el inspector revisa los rubros, pero con numeración propia. La numeración del acta solo se usa en el EXP-2.

| Sección del exhibible | Rubro del acta | Documentos, en este orden | Fuente | Versión Comisión |
| --- | --- | --- | --- | --- |
| 1. Capacitación y adiestramiento impartidos | 4 | Por cada curso cerrado del periodo, agrupados por curso: GC-1 (versión aplicada), GC-3 y GC-4 firmadas. Después, un GC-2 por agente capacitador, con la consulta al padrón más reciente anterior al último curso | Gestión de cursos | GC-1 y GC-2; sin GC-3 ni GC-4 |
| 2. Cláusulas de capacitación | 6 | Texto vigente de las cláusulas de capacitación del contrato individual (general y de capacitación inicial, si MOD_PRUEBA = Sí). [SI hay contrato colectivo] Cláusula de capacitación del contrato colectivo [FIN SI] | Axia RH (encargo) | Igual |
| 3. Comisión Mixta | 7 | DOC-1 con acuse (con sindicato); DOC-2 con Anexo A, Anexo B y Anexo Único; F-4 posteriores al DOC-2; DC-1; F-1 del periodo; F-5 más reciente | Comisión; constancias (DC-1) | Igual |
| 4. Planes y programas | 8 | Por cada programa vigente que cubre el centro (E10): PPC-1 con sus anexos y su constancia de difusión o de solicitud oportuna, si la tiene; PPC-4 aprobados; DC-2 vigente; calendario de avance a la fecha de corte. Después, los PPC-3 vigentes de los puestos del centro | Planes y programas | Igual |
| 5. Productividad | 9 | Remisiones, sin documentos propios (E2, E7): apartado de acciones de productividad de cada programa (sección 4), F-1 que trataron los numerales 4, 11, 12 y 13 de la Base 3 (sección 3) y F-5, apartado 7 (sección 3) | — | Igual |
| 6. Constancias | 10 | DC-3 entregadas o autentificadas con DC3_FECHA_TERMINO en el periodo, agrupadas por curso (imagen firmada); CSI-2 con la constancia del agente autentificada; CSI-3 del periodo con su documento o examen; certificaciones de competencia; F-3 vigente | Constancias y SIRCE | Relación por curso: folio, nombre, fecha de término y quién autentificó; sin CURP ni imágenes |
| 7. Aviso de la lista de constancias | 11 | Por cada periodo vencido: CSI-5 y acuse del SIRCE | Constancias y SIRCE | Igual |

**Fuera del exhibible por omisión; se generan a demanda, por documento o por persona:** GC-5, F-2, CSI-1, CSI-4, CSI-6, expediente de la DNC (E9), copias individuales del PPC-3 (salvo en el EXP-4), registro de objeciones de la Base 17, GC-6, archivo de carga del SIRCE. Cada documento generado a demanda durante una visita queda registrado en el EXP-3.

**Sección sin documentos:** no se imprime en el exhibible y no aparece en su índice. El EXP-2 la califica.

**Índice de la DC-3 (E11):** folio y fecha de término. No se imprime la fecha de entrega.

### 0.6 Reglas de calificación del EXP-2 (aprobadas por el usuario el 06/12/2026)

Se calculan a EXP_FECHA_CORTE para EXP_CENTRO. Si falta un dato para calcular un inciso, el inciso es «No cuenta» y el motivo nombra el dato faltante.

| Rubro | Cuenta | No cuenta | No aplica |
| --- | --- | --- | --- |
| 4 Capacitación | Un programa vigente cubre el centro; al menos un curso cerrado con GC-3 y GC-4 firmadas en el periodo; ningún curso programado vencido sin realizar | Falta cualquiera (lista de cursos vencidos) | — |
| 6 Cláusulas | El contrato modelo trae la cláusula general (y la de capacitación inicial si MOD_PRUEBA = Sí); toda persona activa del centro tiene su contrato firmado cargado; el contrato colectivo trae la cláusula de capacitación | Personas sin contrato firmado, o contrato colectivo sin la cláusula | Sin contrato colectivo: ese inciso |
| 7 a) Integración | DOC-2 y DC-1 firmados; Comisión Instalada o En renovación | CMPCA_OBLIGATORIA y Comisión no instalada, o falta el DC-1 | Comisión no obligatoria y no integrada |
| 7 b) c) e) Numerales 4, 11 y 12 | Al menos un F-1 del periodo trató el punto, aunque sea «Sin asuntos en el periodo» | Ningún F-1 lo trató | Sin Comisión |
| 7 d) Numeral 13 | Un F-1 trató el punto, u objeciones del registro de la Base 17 resueltas en plazo | Hay acuerdos de productividad y ningún F-1 trató el punto | CMPCA_MOD_PRODUCTIVIDAD = No y PPC_PROD_ACUERDOS = No en todos los programas vigentes |
| 8 a) Existencia | El centro está cubierto por al menos un programa vigente | Centro sin programa vigente | — |
| 8 b) Plazo | El primer programa del centro se aprobó dentro del plazo de la tabla normativa desde CENTRO_INICIO_OPERACIONES; sin huecos entre programas sucesivos | Fuera de plazo, con hueco o sin el dato | — |
| 8 c) Vigencia | Ningún programa vigente supera el tope de la tabla normativa | Algún programa lo supera | — |
| 8 d) Puestos y niveles (E9) | Todo puesto con personas activas en el centro, según el organigrama a la fecha de corte, está en al menos un programa vigente | Lista de puestos sin programa | — |
| 8 e) a j) | Reglas del autodiagnóstico del modelo de planes, por programa | Ídem | Ídem |
| 9 Productividad | **Sin calificación** (E2) | — | — |
| 10 a) DC-3 del último año | Toda persona del centro aprobada en un curso cerrado del periodo tiene su DC-3 entregada | Constancias sin entregar, aunque exista CSI-6 | Sin aprobados en el periodo |
| 10 b) c) Autentificación | Cada DC-3 tiene las firmas que corresponden a DC3_AUTENTIFICA según la plantilla a su fecha de término | Firmas que no corresponden | El inciso que no corresponde por plantilla en ninguna DC-3 del periodo |
| 10 d) Negativas | Todo CSI-3 del periodo tiene la segunda parte registrada | CSI-3 sin resolver | Sin negativas en el periodo |
| 11 Lista | Todo periodo vencido tiene CSI-5 con acuse | Algún periodo en estado Vencido | Ningún periodo vencido todavía |

Rubros 1 a 3 y 5: «Fuera de Axia CYA», con la línea que los cubre (E3): 1 Seguridad social (Axia RH); 2 y 3 Subcontratación y contrato de servicios especializados (Axia Compliance); 5 Tipo de contratación (Axia RH).

### 0.7 Datos informativos del EXP-2 (E1; nunca salen en el exhibible)

- Entregas tardías de DC-3 en el periodo (número y cursos).
- Sesiones ordinarias programadas contra celebradas, y F-5 vencido.
- Porcentaje de personas activas del centro sin ningún curso cerrado en el periodo, con su número exacto. Es lo que el inspector contrasta en las entrevistas.

### 0.8 Generación y formato (E5)

- **Salidas:** índice (carátula y EXP-1); un PDF por sección; opción «Todo en uno», con el índice al frente.
- **Paginación:** cada PDF numera sus páginas; el índice indica la página de cada documento dentro de su sección y, en «Todo en uno», la página global. Pie de página con EXP_FOLIO y número de página; sin marca AXIA ni AEXIS.
- **Documentos firmados:** se insertan tal como se cargaron (imagen o PDF firmado); no se regeneran.
- **Generación en segundos:** el sistema mantiene armado cada documento firmado; la generación solo filtra, ordena, concatena y numera. Las DC-3 se agrupan por curso.
- **Huella y registro de la emisión (E8):** cada expediente emitido se guarda con EXP_FOLIO, EXP_VARIANTE, EXP_CENTRO, EXP_FECHA_CORTE, usuario y EXP_HUELLA del archivo. Si un documento cambia después, el expediente emitido no cambia; se emite otro.

### 0.9 Visita de inspección (E8, E13; Nota de Cerebro 12 de la Comisión)

1. **Registro.** RH registra la visita en el EXP-3: fecha, autoridad, número de orden, materia, centro, y carga el archivo del acta (solo lo ve RH).
2. **Plazo para observaciones (E13).** Al registrar la visita, el sistema calcula EXP_OBSERVACIONES_FECHA_LIMITE: cinco días hábiles (tabla normativa con vigencia) contados a partir del día hábil siguiente a EXP_VISITA_FECHA, con los días inhábiles de la autoridad del trabajo. Si la diligencia dura más de un día, el plazo se sigue contando desde el día siguiente a la llegada de la inspección. Alertas a RH y al equipo de acompañamiento al registrar la visita, a la mitad del plazo y el día hábil anterior al vencimiento. Se cierra con la carga del escrito presentado y su acuse.
3. **Comisión.** Al registrarla, el sistema avisa a la coordinación y la secretaría vigentes y les da acceso de solo lectura a la variante Comisión del EXP-1 del centro, desde el registro hasta EXP_OBSERVACIONES_FECHA_LIMITE. En la siguiente sesión ordinaria, o en una extraordinaria si RH lo pide, precarga el punto «Visita de inspección del {{EXP_VISITA_FECHA}}».
4. **Personas entrevistadas.** RH las registra; el sistema genera el EXP-4 de cada una.
5. **Documentos exhibidos.** Todo EXP-1, EXP-4 o documento a demanda emitido mientras la visita está abierta queda ligado al EXP-3.

### 0.10 Varios programas por empresa (E10)

El expediente indexa todos los programas vigentes que cubren EXP_CENTRO, cada uno con sus documentos. Depende de que planes y programas admita varios programas vigentes por empresa (efecto pendiente en ese módulo; corte, sección 4, punto 5).

### 0.11 Accesos

| Documento | RH | Equipo de acompañamiento de Axia | Coordinación y secretaría | Demás integrantes, jefaturas, personas |
| --- | --- | --- | --- | --- |
| EXP-1 completa | Sí | Sí | No | No |
| EXP-1 Comisión | Sí | Sí | Solo durante una visita registrada (0.9) | No |
| EXP-2 | Sí | Sí | No | No |
| EXP-3 | Sí (archivo del acta solo RH) | Sí, sin el archivo del acta | No | No |
| EXP-4 | Sí | Sí | No | No (la persona consulta «Mi capacitación») |

### 0.12 Datos personales

Los expedientes reúnen datos personales que ya existen en los módulos; no crean datos nuevos. La variante Comisión y la exclusión por omisión de GC-5 y F-2 aplican el principio de minimización. La entrega a la autoridad del trabajo durante una inspección no requiere el consentimiento de las personas; queda en el EXP-3 qué se entregó y cuándo.

### 0.13 Conservación

Expedientes emitidos, EXP-2 calculados al emitir un expediente y EXP-3: sin borrado automático, conforme a la tabla transversal de conservación. Al cumplirse el plazo, «Conservación cumplida» y RH decide.

---

## EXP-1. Carátula e índice del expediente

**EXPEDIENTE DE CAPACITACIÓN Y ADIESTRAMIENTO**

[SI EXP_VARIANTE = Comisión]
Versión para la Comisión Mixta de Capacitación, Adiestramiento y Productividad. No incluye datos personales de las personas capacitadas.
[FIN SI]

| Dato | Valor |
| --- | --- |
| Empresa | {{PATRON_RAZON_SOCIAL}} · RFC {{PATRON_RFC}} |
| Centro de trabajo | {{CENTRO_NOMBRE}} · {{CENTRO_DOMICILIO}} |
| Registro patronal | {{CENTRO_REGISTRO_PATRONAL}} |
| Fecha de corte | {{EXP_FECHA_CORTE}} |
| Registros de ejecución del periodo | {{EXP_PERIODO_INICIO}} a {{EXP_FECHA_CORTE}} |
| Folio | {{EXP_FOLIO}} |

Relación de documentos que la Empresa pone a disposición de la autoridad del trabajo en materia de capacitación y adiestramiento, ordenados por materia.

[SI sección 1 con documentos]
**1. Capacitación y adiestramiento impartidos**

| Núm. | Documento | Folio | Fecha | Página |
| --- | --- | --- | --- | --- |
| {{N}} | {{EXP_DOC_NOMBRE}} | {{EXP_DOC_FOLIO}} | {{EXP_DOC_FECHA}} | {{EXP_DOC_PAGINA}} |
[FIN SI]

[SI sección 2 con documentos]
**2. Cláusulas de capacitación**

(misma tabla)
[FIN SI]

[SI sección 3 con documentos]
**3. Comisión Mixta de Capacitación, Adiestramiento y Productividad**

(misma tabla)
[FIN SI]

[SI sección 4 con documentos]
**4. Planes y programas de capacitación y adiestramiento**

[SI EXP_PROGRAMAS_N > 1] Por programa: {{PPC_FOLIO}}, {{PPC_PERIODO}}. [FIN SI]

(misma tabla)
[FIN SI]

[SI sección 4 con documentos]
**5. Productividad**

Los documentos de esta materia forman parte de las secciones anteriores:

| Documento | Sección | Página |
| --- | --- | --- |
| Acciones en materia de productividad del programa {{PPC_FOLIO}} | 4 | {{EXP_DOC_PAGINA}} |
| Actas de sesión de la Comisión que trataron asuntos de productividad: {{EXP_F1_PRODUCTIVIDAD_FOLIOS}} | 3 | {{EXP_DOC_PAGINA}} |
| Informe anual de la Comisión, apartado de productividad | 3 | {{EXP_DOC_PAGINA}} |
[FIN SI]

[SI sección 6 con documentos]
**6. Constancias de competencias o de habilidades laborales**

[SI EXP_VARIANTE = Completa]

| Curso | Folio de la constancia | Persona | Fecha de término | Página |
| --- | --- | --- | --- | --- |
| {{GC_NOMBRE}} | {{DC3_FOLIO}} | {{TRAB_NOMBRE}} | {{DC3_FECHA_TERMINO}} | {{EXP_DOC_PAGINA}} |

[FIN SI]
[SI EXP_VARIANTE = Comisión]

| Curso | Folio de la constancia | Persona | Fecha de término | Autentificó |
| --- | --- | --- | --- | --- |
| {{GC_NOMBRE}} | {{DC3_FOLIO}} | {{TRAB_NOMBRE}} | {{DC3_FECHA_TERMINO}} | {{DC3_AUTENTIFICA}} |

[FIN SI]

Otros documentos de la sección: (misma tabla de la sección 1).
[FIN SI]

[SI sección 7 con documentos]
**7. Aviso de la lista de constancias de competencias o de habilidades laborales**

| Periodo | Presentación | Folio del acuse | Página |
| --- | --- | --- | --- |
| {{SIRCE_PERIODO}} | {{SIRCE_FECHA_PRESENTACION}} | {{SIRCE_ACUSE_FOLIO}} | {{EXP_DOC_PAGINA}} |
[FIN SI]

Emitido el {{EXP_FECHA_CORTE}} por {{EXP_GENERA}}, por la Empresa.

Notas de uso: (1) La sección 5 se imprime si la sección 4 tiene documentos: las acciones de productividad son obligatorias en cada programa (validación 9 del modelo de planes). (2) El título de la sección 5 no llama «programa» a estos documentos: el programa para elevar la productividad está fuera de la línea (E2). (3) Cada sección se imprime en su propio PDF con este mismo encabezado de sección y su tabla.

---

## EXP-2. Autodiagnóstico

**AUTODIAGNÓSTICO DE CAPACITACIÓN Y ADIESTRAMIENTO — USO INTERNO DE RECURSOS HUMANOS**

{{PATRON_RAZON_SOCIAL}} · Centro: {{CENTRO_NOMBRE}} · Fecha de corte: {{EXP_FECHA_CORTE}} · Periodo: {{EXP_PERIODO_INICIO}} a {{EXP_FECHA_CORTE}}

Este documento no forma parte del expediente que se entrega a la autoridad.

**1. Resumen**

| Rubro | Cuenta | No cuenta | No aplica |
| --- | --- | --- | --- |
| {{EXP_RUBRO}} | {{EXP_INCISOS_CUENTA}} | {{EXP_INCISOS_NO_CUENTA}} | {{EXP_INCISOS_NO_APLICA}} |

**2. Detalle por rubro**

| Rubro | Inciso | Resultado | Motivo o faltante | Documento que lo acredita |
| --- | --- | --- | --- | --- |
| {{EXP_RUBRO}} | {{EXP_INCISO}} | {{EXP_RESULTADO}} | {{EXP_MOTIVO}} | {{EXP_DOC_FOLIO}} |

**Rubro 9. Programas para elevar la productividad.** Sin calificación. La Ley Federal del Trabajo (art. 153-J) prevé programas para elevar la productividad sin imponer a cada empresa la obligación de elaborar uno propio; pueden formularse respecto de varias empresas, por actividad o servicio, por una o varias ramas, por entidad federativa, por región o a nivel nacional. Axia CYA no los genera. Documentos relacionados que exhibe la Empresa: acciones de productividad de los programas de capacitación, actas de la Comisión sobre productividad e informe anual (sección 5 del expediente).

**Rubros 1, 2, 3 y 5.** Fuera de Axia CYA: {{EXP_RUBRO}} — {{EXP_LINEA_RESPONSABLE}}. La inspección de capacitación puede revisarlos en la misma visita.

**3. Datos informativos**

| Dato | Valor |
| --- | --- |
| Constancias entregadas fuera del plazo en el periodo | {{EXP_DC3_TARDIAS_N}} ({{EXP_DC3_TARDIAS_CURSOS}}) |
| Sesiones ordinarias programadas · celebradas | {{EXP_SESIONES_PROGRAMADAS}} · {{EXP_SESIONES_CELEBRADAS}} |
| Informe anual de la Comisión | [SI EXP_F5_VENCIDO = Sí] Vencido desde el {{EXP_F5_FECHA_LIMITE}} [FIN SI][SI EXP_F5_VENCIDO = No] Al corriente [FIN SI] |
| Personas activas del centro sin ningún curso en el periodo | {{EXP_SIN_CURSO_N}} de {{EXP_ACTIVAS_N}} ({{EXP_SIN_CURSO_PCT}} %) |

Generado el {{EXP_FECHA_CORTE}} por {{EXP_GENERA}}.

Notas de uso: (1) Se recalcula cada vez que se consulta; al emitir un EXP-1 se guarda una copia con la misma fecha de corte. (2) El número de personas sin curso es exacto; no lleva nombres en el impreso. En pantalla, RH puede ver la lista.

---

## EXP-3. Registro de la visita de inspección

**REGISTRO DE LA VISITA DE INSPECCIÓN — USO INTERNO**

| Dato | Valor |
| --- | --- |
| Fecha de la visita | {{EXP_VISITA_FECHA}} |
| Autoridad | {{EXP_VISITA_AUTORIDAD}} |
| Número de orden | {{EXP_VISITA_ORDEN}} |
| Materia | {{EXP_VISITA_MATERIA}} |
| Centro de trabajo | {{CENTRO_NOMBRE}} |
| Representantes de la Comisión que intervinieron | {{EXP_VISITA_REPRESENTANTES}} |
| Cierre del acta | {{EXP_VISITA_CIERRE_FECHA}} |
| Fecha límite para observaciones y pruebas | {{EXP_OBSERVACIONES_FECHA_LIMITE}} |

**Documentos exhibidos o entregados**

| Fecha y hora | Documento | Folio | Variante | Huella |
| --- | --- | --- | --- | --- |
| {{EXP_EMISION_FECHA}} | {{EXP_DOC_NOMBRE}} | {{EXP_FOLIO}} | {{EXP_VARIANTE}} | {{EXP_HUELLA}} |

**Personas entrevistadas**

| Nombre | Puesto | Expediente individual |
| --- | --- | --- |
| {{TRAB_NOMBRE}} | {{PUESTO}} | {{EXP_FOLIO}} |

**Requerimientos de la autoridad:** {{EXP_VISITA_REQUERIMIENTOS}}

[SI EXP_OBSERVACIONES_PRESENTADAS = Sí]
Escrito de observaciones y pruebas presentado el {{EXP_OBSERVACIONES_FECHA}}; acuse cargado.
[FIN SI]

Nota de uso: el archivo del acta y este registro solo los ven RH y, sin el archivo del acta, el equipo de acompañamiento. El cierre del acta es informativo: el plazo corre desde el día siguiente a la visita (0.9, punto 2).

---

## EXP-4. Expediente de la persona entrevistada

**EXPEDIENTE DE CAPACITACIÓN DE LA PERSONA TRABAJADORA**

{{PATRON_RAZON_SOCIAL}} · Folio: {{EXP_FOLIO}} · Fecha de corte: {{EXP_FECHA_CORTE}}

Persona Trabajadora: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Centro: {{CENTRO_NOMBRE}}

| Núm. | Documento | Folio | Fecha | Página |
| --- | --- | --- | --- | --- |
| 1 | Historial de capacitación (GC-7) | {{GC7_FOLIO}} | {{GC7_FECHA_CORTE}} | {{EXP_DOC_PAGINA}} |
| 2 | Constancias de competencias o de habilidades laborales | {{DC3_FOLIO}} | {{DC3_FECHA_TERMINO}} | {{EXP_DOC_PAGINA}} |
| 3 | Contrato individual de trabajo | {{EXP_CONTRATO_FOLIO}} | {{EXP_CONTRATO_FECHA}} | {{EXP_DOC_PAGINA}} |
| [SI PRUEBA_OPCION = Capacitación inicial y PERIODO_FIN ≥ EXP_FECHA_CORTE] 4 | Programa de capacitación inicial recibido, con acuse | {{PPC3_FOLIO}} | {{PPC3_FECHA_RECEPCION}} | {{EXP_DOC_PAGINA}} [FIN SI] |

Emitido el {{EXP_FECHA_CORTE}} por {{EXP_GENERA}}, por la Empresa.

Notas de uso: (1) Las DC-3 son todas las entregadas a la persona, no solo las del periodo. (2) El contrato lo entrega Axia RH (encargo); si no existe en el sistema, la fila no se imprime y el EXP-2 lo cuenta en el rubro 6. (3) No incluye el GC-5 ni el F-2; se generan a demanda.

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación u omisión | Qué activa |
| --- | --- | --- | --- | --- |
| EXP_FOLIO | Calculada | DOC_FOLIO tipo EXP, subtipos 1 a 4 | Único por empresa | EXP-1 a EXP-4; pie de página; EXP-3 |
| EXP_VARIANTE | Evento (emisión) | Completa · Comisión · Persona | Comisión solo para coordinación y secretaría durante una visita, o para RH | EXP-1; 0.3; 0.5 |
| EXP_CENTRO | Evento (emisión) | Centro del catálogo | Obligatorio; en una visita, el de la visita | Alcance (0.4); EXP-1; EXP-2 |
| EXP_FECHA_CORTE | Calculada | Fecha | Fecha de la generación; no editable | Todos |
| EXP_PERIODO_INICIO | Evento (emisión) | Fecha | Fecha de corte menos 12 meses; solo se amplía | 0.4; EXP-1; EXP-2 |
| EXP_GENERA | Calculada | Usuario | — | EXP-1; EXP-2; EXP-4 |
| EXP_HUELLA | Calculada | Huella del archivo emitido | — | Registro de la emisión; EXP-3 |
| EXP_DOC_NOMBRE, EXP_DOC_FOLIO, EXP_DOC_FECHA, EXP_DOC_PAGINA | Calculadas | Texto · folio · fecha · entero | Del documento de origen | Tablas del EXP-1 y del EXP-4 |
| EXP_PROGRAMAS_N | Calculada | Entero | Programas vigentes que cubren el centro | Sección 4 por programa (E10) |
| EXP_F1_PRODUCTIVIDAD_FOLIOS | Calculada | Lista de folios | F-1 del periodo con puntos de los numerales 4, 11, 12 o 13 (requiere el identificador del punto; corte, sección 4, punto 2) | Sección 5; EXP-2, rubro 7 |
| EXP_RUBRO, EXP_INCISO, EXP_RESULTADO, EXP_MOTIVO | Calculadas | Texto · Cuenta · No cuenta · No aplica · Sin calificación · Fuera de Axia CYA · texto | Reglas de 0.6 | EXP-2 |
| EXP_INCISOS_CUENTA, EXP_INCISOS_NO_CUENTA, EXP_INCISOS_NO_APLICA | Calculadas | Enteros | — | EXP-2, resumen |
| EXP_LINEA_RESPONSABLE | Tabla del sistema | Texto | Rubros 1, 2, 3 y 5 | EXP-2 |
| EXP_DC3_TARDIAS_N, EXP_DC3_TARDIAS_CURSOS, EXP_SESIONES_PROGRAMADAS, EXP_SESIONES_CELEBRADAS, EXP_F5_VENCIDO, EXP_F5_FECHA_LIMITE, EXP_SIN_CURSO_N, EXP_ACTIVAS_N, EXP_SIN_CURSO_PCT | Calculadas | Enteros · texto · Sí/No · fecha · porcentaje | Solo en el EXP-2 | EXP-2, datos informativos |
| EXP_VISITA_FECHA, EXP_VISITA_AUTORIDAD, EXP_VISITA_ORDEN, EXP_VISITA_MATERIA, EXP_VISITA_ACTA_ARCHIVO | Evento (visita) | Fecha · texto · texto · texto · archivo | Fecha y autoridad obligatorias; archivo solo visible para RH | EXP-3; plazo; aviso a la Comisión; punto del F-1 |
| EXP_VISITA_REPRESENTANTES | Evento (visita) | Integrantes vigentes de la Comisión | — | EXP-3 |
| EXP_VISITA_CIERRE_FECHA | Evento (visita) | Fecha | ≥ EXP_VISITA_FECHA; informativa | EXP-3 |
| EXP_OBSERVACIONES_FECHA_LIMITE | Calculada | Fecha | Cinco días hábiles de la autoridad contados desde el día hábil siguiente a EXP_VISITA_FECHA (tabla normativa) | Alertas; fin del acceso de la Comisión |
| EXP_OBSERVACIONES_PRESENTADAS, EXP_OBSERVACIONES_FECHA | Evento (visita) | Sí/No · fecha y acuse | Acuse obligatorio con Sí | EXP-3; cierre de la alerta |
| EXP_VISITA_REQUERIMIENTOS | Evento (visita) | Texto | — | EXP-3 |
| EXP_EMISION_FECHA | Calculada | Fecha y hora | — | EXP-3 |
| EXP_CONTRATO_FOLIO, EXP_CONTRATO_FECHA | Leídas de Axia RH | Folio · fecha | Nombre canónico por confirmar (encargo) | EXP-4 |
| Plazo para observaciones después de la visita; días inhábiles de la autoridad | Tabla normativa con vigencia | Días hábiles · lista de fechas | 5 | EXP_OBSERVACIONES_FECHA_LIMITE |
