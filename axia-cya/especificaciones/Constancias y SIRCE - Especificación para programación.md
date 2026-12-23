# AXIA CYA — Constancias DC-3, DC-1 y aviso en el SIRCE — Especificación para programación

> **Nota de Cerebro (23/12/2026), texto justificado** (decisión del usuario). El cuerpo de los documentos impresos va justificado: §0.5 y caso 31. Solo aplica a los CSI; la DC-3 y el DC-1 conservan el formato oficial.

> **Nota de Cerebro (13/12/2026), corrida 5.** Rigen las respuestas N4.3 y N4.4 de `axia-cya/revision-corrida-5.md`.

> **Nota de Cerebro (09/12/2026), corrida 4.** Rigen las respuestas N4.3 y N4.4 de `axia-cya/revision-corrida-4.md`, que prevalecen sobre esta especificación donde difieran.

Versión 1.0 · 06/12/2026 · Fuente: «Modelo - Constancias y SIRCE» v1.0 (cerrado y aprobado por el usuario en revisión final el 06/12/2026; decisiones C1-A, C2 a C10 y R1 a R9) y su corte de la misma fecha. Si este documento y el modelo difieren en el texto que se imprime, manda el modelo; si difieren en una regla del sistema, manda esta especificación y la diferencia se reporta al Cerebro.

Marcas: ⚑ regla de sistema que esta especificación propone para completar el flujo y que no decidió el usuario; queda por confirmar en la revisión del Cerebro o del programador. «Ver §» remite a otra sección de este documento.

> **Nota de Cerebro (06/12/2026).** El Cerebro de Axia CYA la aplicó al integrar el corte de constancias y SIRCE del 06/12/2026. Donde esta nota y el texto difieran, manda la nota.
> 1. **§2.1 Persona que trabaja en la instalación de un cliente REPSE.** Desde el 01/12/2026 (diccionario v1.3), CLIENTE_INSTALACION_REG_PATRONAL se sustituyó por CLIENTE_INSTALACION_CENTRO, y CT_DOMICILIO (centro de adscripción) es obligatorio siempre, también con REPSE_LUGAR_TIPO = Cliente; el registro patronal sale de ese centro. Por eso el centro para el SIRCE es siempre CT_DOMICILIO: no hace falta leer REPSE_LUGAR_TIPO ni CLIENTE_INSTALACION_REG_PATRONAL. La decisión del usuario (reportar con el centro de la Empresa que tiene el registro patronal asignado a la instalación) queda cumplida con esa regla. El caso de prueba 26 se mantiene.
> 2. **§2.1 y §9, punto 2. PLANTILLA_NUM a una fecha.** El diccionario único ya define PLANTILLA_NUM como función por fecha de corte (personas con relación vigente a esa fecha, incluidas las suspendidas). R1 se aplica directamente con la fecha de término del curso. Se eliminan el encargo y el sustituto de §9, punto 2.
> 3. **§6.4 Correo de la Empresa para el DC-1.** Ya está pedido en el encargo a Axia RH de los datos del DC-2 (06/12/2026); el DC-1 usa el mismo dato.
> 4. **§6.5 Aviso de privacidad.** La mención de la remisión de la lista de constancias a la STPS se agregó al encargo existente a Axia RH sobre el aviso de privacidad para personas trabajadoras (ahí vive ese aviso), no a Axia Plataforma.
> 5. **§6.2 Base 15 de la comisión.** Aplicado en la especificación de la comisión (Nota de Cerebro 16): la Base 15 queda como está y su nota de sistema sobre la contradicción 6 queda sin efecto.
> 6. **Reglas ⚑.** Aprobadas por el usuario el 06/12/2026 las dos con efecto jurídico: §4.1, paso 2 (con más de 50 personas y sin Comisión, la constancia queda En autentificación y no se cambia a Empresa) y §4.2 (DC3_FECHA_ENTREGA = fecha de publicación). Las operativas, también aprobadas como están el 06/12/2026 (mapa de Axia CYA, sección 4, punto 19): las marcas ⚑ de este documento quedan como reglas.
> 7. **§6.2 F-5, apartado 4** (06/12/2026, integración de gestión de cursos). Gestión de cursos escribe CURSO_N, AGENTE_N, HORAS_N y APROBADAS_N; este módulo solo escribe ENTREGA_OPORTUNA_N (apartado 4) y los datos del apartado 5.
> 8. **Contrato de datos 0.2 con fechas por persona** (06/12/2026, integración de gestión de cursos). En los cursos asincrónicos y en la capacitación inicial, el evento «curso cerrado» trae DC3_FECHA_INICIO y DC3_FECHA_TERMINO por persona; cuando vienen por persona mandan sobre las del curso. Por persona se calculan DC3_FECHA_LIMITE_ENTREGA (§1.1), PLANTILLA_NUM para DC3_AUTENTIFICA (§4.1, paso 2) y el periodo del SIRCE al que pertenece la constancia (§4.7, paso 2). La DC-3 imprime el periodo de ejecución de la persona. En la capacitación inicial, el GC-5 firmado hace las veces de la lista de resultados firmada (gestión de cursos, §4.10, punto 5).
> 9. **Expediente único y encargos atendidos** (07/12/2026).
>    - **§7 Expediente del módulo (E7 y E11).** En el expediente único, el DC-1 va en la sección de la Comisión y el F-3 vigente en la de constancias, sin los archivos de imagen de firma; el índice de las DC-3 lleva folio y fecha de término, **sin fecha de entrega**. El botón del módulo aplica la misma regla: las DC-3 se listan sin fecha de entrega (la entrega tardía es dato informativo para RH, no se exhibe).
>    - **§4.7 Periodos del SIRCE con varios planes (E10).** Cada plan tiene sus periodos. Una constancia entra en el periodo del plan de su curso (gestión de cursos entrega el PPC_FOLIO de cada curso); la de capacitación inicial, en el del plan General, Centro o Área que comprende el centro y el área de la persona a DC3_FECHA_TERMINO; la de un curso fuera de todo plan, en el del plan General o Centro de ese centro ⚑. El expediente único lee, por constancia, el centro de la persona a DC3_FECHA_TERMINO, que se toma de PERSONA_CENTRO_HISTORIAL (diccionario v1.2).
>    - **§2.1 y §6.4 Axia RH** (encargos atendidos): PUESTO_OCUPACION_SIRCE y TRAB_ESCOLARIDAD_NIVEL, TRAB_ESCOLARIDAD_DOCUMENTO y TRAB_ESCOLARIDAD_INSTITUCION quedaron en el diccionario v1.11 con esos nombres; TRAB_ESCOLARIDAD pasa a derivada (nombre del nivel). El correo de la Empresa para el DC-1 es PATRON_CORREO (y PATRON_TELEFONO). **Aviso de privacidad:** el usuario decidió el 06/12/2026 no agregar la mención de la remisión a la STPS; el aviso conserva la comunicación de datos genérica (registro de Axia RH, 4.3 bis). Se retira de §6.5 y de la Nota de Cerebro, punto 4.
>    - **§0.9 Folios** (Axia Plataforma): formato `{TIPO}-{SUBTIPO}-{AAAA}-{NNNNN}`; tipos DC3, CSI (1 a 6) y DC1 registrados. Plazos de 20 y 60 días hábiles y umbral de 50 en CAPACITACION_PLAZOS; plantilla y catálogos del SIRCE en SIRCE_CATALOGOS (diccionario v1.11, sección 5).

---

## 0. Reglas generales

1. **Alcance.** Este módulo genera, controla y conserva: la DC-3 (constancia de competencias o de habilidades laborales), los documentos CSI-1 a CSI-6, el archivo de carga del SIRCE y el DC-1. No genera los documentos de la Comisión (F-1 a F-5), el plan y programas ni los cursos: solo lee sus datos y folios.
2. **Disponibilidad.** Solo para empresas que contratan Axia CYA y solo con gestión de cursos en operación (decisión del 06/12/2026: la línea sale completa y sin sustitutos). No hay captura manual de cursos en este módulo.
3. **Datos compartidos.** Las variables de empresa, organigrama y alta se leen de Axia RH con su nombre canónico (`base-comun/diccionario-variables.md`); no se capturan ni se editan aquí.
4. **Plantillas.** Variables `{{VARIABLE}}`; condiciones `[SI condición] … [FIN SI]`. Las marcas y los párrafos «Nota de uso» nunca se imprimen. Una condición falsa elimina su texto sin dejar líneas vacías dobles.
5. **Formatos oficiales.** La DC-3 y el DC-1 reproducen el diseño, los textos y el reverso de los formatos oficiales (Acuerdo STPS del 14/06/2013, arts. 8 y 24, y art. 27 reformado el 16/11/2017), en tamaño carta. Logotipos: solo el de la Empresa y, en la DC-3, el del agente capacitador (art. 25); nunca AXIA ni AEXIS. Los CSI van en Arial 12, carta, PDF con la impresión del navegador sin encabezado ni pie. En los CSI: cuerpo del texto justificado (párrafos, bases, numerales, incisos y listas); títulos y subtítulos conservan su alineación (decisión del usuario, 23/12/2026); también las tablas y los bloques de firma, por legibilidad (criterio del Cerebro). La DC-3 y el DC-1 no cambian.
6. **Firma.**
   - DC-3: firma autógrafa sobre el PDF impreso, o firmas en imagen digitalizada de la Comisión con F-3 vigente (§4.1, paso 4). No se usa la firma electrónica de la plataforma en la DC-3 (modelo, 0.3).
   - CSI-1: registro de lectura en el sistema; impreso, firma autógrafa de la persona.
   - CSI-3, CSI-4, CSI-6 y DC-1: firma autógrafa, o firma electrónica de la plataforma si la empresa la tiene configurada.
7. **Días hábiles.** Con el calendario global de días inhábiles (diccionario único, sección 5).
8. **Tablas con vigencia (Axia Plataforma).** Plazo de entrega de la constancia (20 días hábiles), plazo del aviso (60 días hábiles), umbral de autentificación (50 personas), plantilla de carga del SIRCE vigente y catálogos del SIRCE (entidades, municipios, ocupaciones, niveles de estudio, documentos probatorios, instituciones, áreas temáticas, modalidades, objetivos, tipos de agente, normas de competencia). Ninguna cifra ni catálogo se fija en el código.
9. **Folios.** DOC_FOLIO de Axia Plataforma con los tipos DC3, CSI (subtipos 1 a 6) y DC1.
10. **Bitácora.** Creación, generación de PDF, firma, carga de documento firmado, entrega, lectura, anulación, reexpedición, generación del archivo de carga y carga del acuse, con usuario, fecha y hora.
11. **Ninguna constancia sin aprobación.** El sistema no genera DC-3 para una persona sin DC3_APROBADA = Sí en un curso cerrado o sin examen de suficiencia aprobado.

---

## 1. Ciclo de la constancia

### 1.1 Disparador

Gestión de cursos publica el evento «curso cerrado» con el contrato de datos del modelo (0.2). Por cada persona con DC3_APROBADA = Sí:
- DC3_EXPIDE_AGENTE = No: se crea una constancia en estado **Por emitir**.
- DC3_EXPIDE_AGENTE = Sí: se crea un registro CSI-2 en estado **Esperando constancia del agente**.

Se calcula DC3_FECHA_LIMITE_ENTREGA = DC3_FECHA_TERMINO + plazo de entrega (tabla con vigencia, 20 días hábiles).

### 1.2 Estados

| Estado | Entra cuando | Sale cuando |
|---|---|---|
| Por emitir | Curso cerrado (§1.1) | Se genera el PDF |
| Esperando constancia del agente | Curso cerrado con DC3_EXPIDE_AGENTE = Sí | Se carga la constancia del agente (CSI-2) |
| En cotejo | Constancia del agente cargada | Cotejo Coincide, o diferencias justificadas por escrito (R4) |
| En firma del instructor | PDF generado | Se registra la firma del instructor o tutor |
| En autentificación | Firma del instructor registrada | Se registran las firmas de DC3_AUTENTIFICA (§4.1, paso 4) |
| Autentificada | Firmas completas y PDF firmado cargado como imagen | Se entrega (CSI-1) |
| Entregada | DC3_FECHA_ENTREGA registrada | Anulación (§4.4) |
| Anulada | Reexpedición o anulación con motivo | — (estado final; se conserva) |

Alertas de plazo en §5. Vencido DC3_FECHA_LIMITE_ENTREGA en En firma del instructor o En autentificación, se genera CSI-6 (§4.6); la constancia sigue su flujo y su entrega se marca como tardía.

---

## 2. Datos de entrada

### 2.1 Leídos de Axia RH

| Variable | Nivel | Uso |
|---|---|---|
| TRAB_NOMBRE (por campos), TRAB_CURP, TRAB_EMAIL | Alta | DC-3; archivo de carga (A a D); CSI-1 |
| PUESTO | Alta | DC-3 (dato no obligatorio); CSI-3 |
| PUESTO_OCUPACION_SIRCE | Organigrama (**nueva; encargo a Axia RH**) | DC-3 (descripción); archivo de carga (G) |
| TRAB_ESCOLARIDAD_NIVEL, TRAB_ESCOLARIDAD_DOCUMENTO, TRAB_ESCOLARIDAD_INSTITUCION | Alta, las captura la persona (**nuevas; encargo a Axia RH**) | Archivo de carga (H a J) |
| CT_DOMICILIO | Alta | Centro de la persona: SIRCE_CLAVE_ESTADO, SIRCE_CLAVE_MUNICIPIO y SIRCE_CLAVE_ESTABLECIMIENTO (E, F y U) |
| REPSE_LUGAR_TIPO, CLIENTE_INSTALACION_REG_PATRONAL | Alta y catálogo de clientes | Si la persona trabaja en la instalación de un cliente, su centro para el SIRCE es el centro de la Empresa cuyo CENTRO_REGISTRO_PATRONAL coincide con el asignado a esa instalación (aprobada por el usuario el 06/12/2026) |
| BAJA_FECHA | Evento de Axia RH | Entrega a persona dada de baja (CSI-1) |
| PATRON_RAZON_SOCIAL, PATRON_RFC, PATRON_TIPO_PERSONA, PATRON_CURP, PATRON_DOMICILIO, PATRON_ACTIVIDAD, REP_NOMBRE | Empresa | DC-3; DC-1; CSI |
| CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_REGISTRO_PATRONAL, CENTRO_MUNICIPIO_ESTADO | Catálogo de centros | DC-1; propuesta de claves del SIRCE por centro |
| PLANTILLA_NUM | Calculada | DC3_AUTENTIFICA (R1). ⚑ Requiere que Axia RH pueda calcularla **a una fecha dada** (la de término del curso), no solo al día de hoy |

### 2.2 Leídos de otros módulos de Axia CYA

| Dato | Módulo | Uso |
|---|---|---|
| Contrato de datos del curso cerrado (modelo, 0.2) | Gestión de cursos | §1.1 |
| Negativa de una persona a un curso del plan | Gestión de cursos | Abre CSI-3 (§4.5) |
| INICIO_PLAN, FIN_PLAN y estado del plan | Planes y programas | Periodos del SIRCE (§4.7) |
| Integración vigente, coordinación, secretaría, estado de la Comisión | Comisión | Firmantes de la DC-3; CSI-4 |
| CMPCA_FIRMA_DC3 y F-3 vigente | Comisión | Firma digitalizada (§4.1, paso 4) |
| FECHA_INSTALACION, renovaciones, CMPCA_CENTROS_ALCANCE, número de integrantes | Comisión | DC-1 (§4.9) |

### 2.3 Configuración propia de Axia CYA

| Variable | Nivel | Tipo | Por omisión | Validación | Activa |
|---|---|---|---|---|---|
| SIRCE_REVISION_DIAS | Empresa | Entero (días hábiles) | 15 | ≥ 1 | Entrega de CSI-4 (C7) |
| SIRCE_MODO_LISTA ⚑ | Empresa | Una lista · Una por centro | Una lista | — | §4.7; columna U |
| SIRCE_CENTRO_LISTA ⚑ | Empresa | Selección de un centro | El centro del domicilio fiscal | Obligatorio con Una lista | Centro que crea la lista en el SIRCE (columna U vacía para sus personas) |
| SIRCE_CLAVE_ESTABLECIMIENTO | Centro | Texto (clave que asigna el SIRCE) | — | Obligatoria para todo centro distinto de SIRCE_CENTRO_LISTA con personas reportadas | Columna U |
| SIRCE_CLAVE_ESTADO, SIRCE_CLAVE_MUNICIPIO | Centro | Claves de los catálogos del SIRCE | Propuestas por el sistema desde el domicilio del centro | Deben existir en el catálogo vigente; RH confirma una vez (R3, R9) | Columnas E y F |
| DC3_ALERTA_DIAS ⚑ | Empresa | Lista de enteros (días hábiles antes del vencimiento) | 10 y 5 | ≥ 1 | Alertas de entrega (§5) |

---

## 3. Entidades

| Entidad | Campos principales | Relación |
|---|---|---|
| Constancia (DC-3) | Folio, persona, curso cerrado, origen (Curso · Examen de suficiencia), estado, DC3_AUTENTIFICA, firmantes, tipo de firma, PDF firmado (imagen), DC3_FECHA_LIMITE_ENTREGA, DC3_MEDIO_ENTREGA, DC3_FECHA_ENTREGA, DC3_FECHA_LECTURA, entrega tardía (Sí/No), folio que reexpide o anula | N por curso; una vigente por persona y curso |
| Constancia del agente (CSI-2) | Archivo, cotejo, diferencias y justificación, firmas de autentificación | 0 o 1 por persona y curso |
| Manifestación 153-U (CSI-3) | Persona, curso, vía, documento o examen, resultado, fechas, folio de la DC-3 por examen | N por persona |
| Certificación de competencia | Persona, clave de la norma (catálogo del SIRCE), fecha de emisión, archivo | N por persona |
| Periodo del SIRCE | Inicio, fin, cierre del plan (Sí/No), fecha límite, estado (Abierto · En revisión · Listo · Presentado · Vencido), CSI-4, CSI-5, archivos de carga | N por plan |
| DC-1 | Folio, fecha de constitución, datos copiados a la fecha, PDF firmado | 1 por instalación o renovación |

---

## 4. Documentos y procesos

### 4.1 DC-3

1. **Generación.** Se llena el formato oficial con el mapeo del modelo (sección DC-3). La ocupación se imprime con la descripción de PUESTO_OCUPACION_SIRCE vigente a DC3_FECHA_TERMINO (R2). Si falta PUESTO_OCUPACION_SIRCE, la constancia no se genera y se alerta a RH: «Confirme la ocupación del puesto {{PUESTO}}» con enlace a la sugerencia (§6.4).
2. **DC3_AUTENTIFICA (C1-A, R1).** Comisión si PLANTILLA_NUM a DC3_FECHA_TERMINO > umbral (tabla con vigencia, 50); Empresa en otro caso, aunque exista Comisión. Si DC3_AUTENTIFICA = Comisión y la Comisión no está Instalada ni En renovación, la constancia queda En autentificación con alerta a RH: «La Empresa tiene más de 50 personas y no hay Comisión integrada para autentificar». ⚑ No se cambia a Empresa.
3. **Firma del instructor.** El instructor o tutor (DC3_INSTRUCTOR) firma de forma autógrafa el PDF impreso; RH carga el escaneo o marca la firma en el lote cuando el instructor firma todas las constancias del curso ⚑. En cursos a distancia basta el nombre del tutor en línea (art. 24, fr. IV, inciso c, num. 5): el sistema no exige firma de tutor si DC3_MODALIDAD = En línea ⚑.
4. **Autentificación.**
   - DC3_AUTENTIFICA = Empresa: firma REP_NOMBRE (si hay varios representantes, RH elige uno). La casilla del representante de las personas trabajadoras se deja vacía.
   - DC3_AUTENTIFICA = Comisión: DC3_FIRMANTE_EMPRESA y DC3_FIRMANTE_TRAB, propietarios vigentes a la fecha de firma (por omisión coordinación y secretaría; RH puede cambiar a otro propietario de la misma representación). Suplentes solo si están en funciones ⚑.
   - [SI CMPCA_FIRMA_DC3 = Digitalizada] y F-3 vigente de ambos firmantes: el sistema coloca las imágenes de firma solo si el curso pertenece al plan vigente (o a un PPC-3 vigente) y la persona está en la lista firmada; registra cada emisión en la bitácora del F-3. Si un firmante no tiene F-3 vigente, su firma es autógrafa. [FIN SI]
   - Firma autógrafa: se imprime el lote del curso, se firma y se carga el PDF escaneado por constancia (el sistema separa el PDF por persona si se carga un solo archivo con el orden del lote ⚑).
5. **Imagen de la constancia.** El PDF final firmado se guarda como imagen de la constancia entregada (art. 26, fr. III). Una constancia sin PDF firmado no pasa a Autentificada.

### 4.2 CSI-1 · Entrega

- **Por omisión (C3), DC3_MEDIO_ENTREGA = Sistema:** al pasar a Autentificada, el sistema publica el PDF en el expediente de la persona, le avisa en su usuario y por correo a TRAB_EMAIL, y registra DC3_FECHA_ENTREGA = fecha de publicación ⚑ y DC3_FECHA_LECTURA = primera apertura. El CSI-1 se genera solo y no se imprime salvo que se pida.
- **Impresa:** RH marca la entrega impresa, imprime el CSI-1 y carga el acuse firmado; DC3_FECHA_ENTREGA = fecha que consta en el acuse.
- **Persona dada de baja (DC3_ENTREGA_BAJA = Sí):** se envía al correo registrado y se imprime el párrafo de baja; la baja no impide emitir ni entregar.
- **Entrega tardía:** DC3_FECHA_ENTREGA > DC3_FECHA_LIMITE_ENTREGA marca la constancia como tardía; alimenta ENTREGA_OPORTUNA_N del F-5.
- Sin lectura a los 10 días hábiles de publicada, recordatorio a la persona y aviso a RH ⚑. La falta de lectura no cambia la fecha de entrega.

### 4.3 CSI-2 · Constancia del agente

- Carga del archivo (PDF) y captura de los datos de la constancia del agente.
- **Cotejo automático:** persona (CURP), nombre del curso, horas, fechas, nombre y RFC del agente contra el curso cerrado. Resultado DC3_COTEJO = Coincide o Diferencias (lista de campos).
- Con Diferencias: no pasa a En autentificación hasta que se cargue una constancia corregida o RH capture la justificación escrita (R4).
- Autentificación y entrega: iguales a §4.1, paso 4, y §4.2. Se autentifica sobre la constancia del agente (firmas de la Empresa o de la Comisión en el mismo documento o en hoja anexa que la identifica por folio ⚑).

### 4.4 Correcciones (C5)

- Una constancia en Autentificada o Entregada no se edita. «Reexpedir» crea una constancia nueva con folio nuevo y datos corregidos, que repite el flujo desde En firma del instructor; la anterior pasa a Anulada con motivo y folio que la sustituye.
- «Anular» sin reexpedir exige motivo (por ejemplo, persona marcada como aprobada por error); exige además que gestión de cursos corrija el resultado ⚑.
- Las anuladas no entran al archivo de carga ni a los totales; se conservan.
- Si la constancia anulada ya se reportó en un aviso presentado, el sistema avisa a RH que la corrección debe hacerse en el SIRCE ⚑.

### 4.5 CSI-3 · Negativa del art. 153-U

- **Disparador:** gestión de cursos registra que una persona convocada se niega a un curso del plan por considerar que tiene los conocimientos; o RH lo inicia desde la persona.
- **Primera parte:** captura de DC3_SUF_VIA (Documento · Examen), con Documento la carga de DC3_SUF_DOCUMENTO, con Examen la fecha y el agente; firma de la persona.
- **Segunda parte:** DC3_SUF_RESULTADO.
  - Acreditada por documento: CSI-3 firmado por REP_NOMBRE; la persona se marca como «capacidad acreditada» en ese curso del plan (cuenta como cubierta en el Anexo A del plan ⚑). No se genera DC-3. Si el documento es un certificado de competencia CONOCER, se registra también como certificación (§3).
  - Acreditada por examen: se genera una DC-3 de origen Examen de suficiencia, curso = el del plan, periodo de ejecución = fecha del examen (R5), con el flujo de §4.1; el CSI-3 imprime su folio.
  - No acreditada: el curso sigue programado para ella; sin consecuencias en este módulo.
- Plazo: no tiene plazo legal propio; si la segunda parte no se registra antes de la siguiente fecha programada del curso, alerta a RH ⚑.

### 4.6 CSI-6 · Solicitud oportuna de autentificación (C4)

- **Disparador:** DC3_FECHA_LIMITE_ENTREGA vence con la constancia En firma del instructor o En autentificación.
- El sistema precarga DC3_FECHA_ENVIO_FIRMA (fecha en que la constancia entró a la etapa pendiente), DC3_FIRMANTES_PENDIENTES y DC3_FIRMAS_FALTANTES; firman RH y la coordinación (o solo RH si DC3_AUTENTIFICA = Empresa ⚑).
- Un CSI-6 por curso, no por persona ⚑.
- No libera la entrega: la constancia sigue sin entregarse hasta completar las firmas.

### 4.7 Periodos del SIRCE, CSI-4 y archivo de carga

1. **Periodos.** Por cada plan (PPC): un periodo por cada 12 meses desde INICIO_PLAN y, si FIN_PLAN cae antes de cumplir un año, un periodo final con SIRCE_CIERRE_PLAN = Sí (art. 26, fr. I). SIRCE_FECHA_LIMITE = fin del periodo + 60 días hábiles (tabla con vigencia). Si el plan se modifica o termina antes (PPC-4), el sistema recalcula los periodos abiertos y avisa a RH ⚑.
2. **Universo.** Constancias en estado Entregada o Autentificada (no anuladas) con DC3_FECHA_TERMINO dentro del periodo ⚑, más las certificaciones de competencia registradas en el periodo.
3. **CSI-4 (C7).** Si hay Comisión Instalada o En renovación: SIRCE_REVISION_DIAS días hábiles antes de SIRCE_FECHA_LIMITE, el sistema genera el CSI-4, lo publica a la coordinación y la secretaría (registro de lectura) y propone en la siguiente sesión, o en una extraordinaria si no hay ordinaria antes de SIRCE_REVISION_LIMITE ⚑, el punto «Revisión de la relación de constancias del periodo». SIRCE_REVISION_LIMITE = SIRCE_FECHA_LIMITE − 5 días hábiles ⚑. Con F-1 ligado, se guarda SIRCE_REVISION_F1; sin sesión al límite, SIRCE_REVISION_SIN_SESION = Sí y se imprime el párrafo correspondiente. Nunca bloquea el aviso. Sin Comisión, no se genera CSI-4.
4. **Validación previa.** Antes de generar el archivo, el sistema revisa cada fila con las reglas de la tabla del modelo («Archivo de carga») y muestra la lista de errores por persona o curso:
   - Falta de escolaridad: recordatorio automático a la persona y aviso a RH (R9).
   - Falta de claves del centro (E, F, U): enlace a la configuración del centro.
   - Agente externo: RFC sin terminación y estatus «Activo» registrado en gestión de cursos.
   - Constancias del periodo que no están entregadas: aviso (se incluyen si están Autentificadas ⚑).
5. **Generación.** Archivo con la plantilla vigente del SIRCE (tabla con vigencia), sin cambiar hojas, columnas, formato ni macros; todas las celdas como texto alineado a la izquierda; fechas DD/MM/AAAA; columna K vacía; un máximo de 8,000 filas por archivo (si hay más, varios archivos numerados). Con SIRCE_MODO_LISTA = Una por centro, un archivo por centro con la columna U vacía. Hoja NORMAS con las certificaciones. Las filas con error no se incluyen.
6. **Estado del periodo.** Abierto → En revisión (CSI-4 entregado) → Listo (archivo generado sin errores) → Presentado (CSI-5 cargado). Vencido si llega SIRCE_FECHA_LIMITE sin CSI-5.
7. **El sistema no envía nada a la STPS** (C6). RH presenta el aviso en el SIRCE.

### 4.8 CSI-5 · Presentación del aviso

- Captura: SIRCE_LISTA_NOMBRE, SIRCE_FECHA_PRESENTACION, SIRCE_ACUSE_FOLIO y carga del acuse (SIRCE_ACUSE_ARCHIVO), obligatoria para pasar a Presentado. SIRCE_RESPONSABLE = usuario que lo registra.
- Si SIRCE_FECHA_PRESENTACION > SIRCE_FECHA_LIMITE, se marca como presentación extemporánea ⚑.
- Publica al F-5: FECHA_SIRCE, FOLIO_ACUSE_SIRCE, RESPONSABLE_SIRCE, SIRCE_PRESENTADO = Sí; sin acuse, SIRCE_PRESENTADO = No con FECHA_LIMITE_SIRCE.

### 4.9 DC-1 (C10)

- **Disparador:** carga del DOC-2 firmado (la especificación de la comisión ya genera el aviso «Elabore y firme el DC-1…», §4.2) y cada renovación registrada.
- Llenado: mapeo del modelo (sección DC-1). Registro patronal del centro principal en el anverso (R7: el centro de SIRCE_CENTRO_LISTA o, si no está configurado, el del domicilio fiscal ⚑); los demás centros de CMPCA_CENTROS_ALCANCE en el reverso. Número de trabajadores = PLANTILLA_NUM a FECHA_INSTALACION. Número total de integrantes = propietarios más suplentes (R8). Correo de la Empresa: nombre canónico por confirmar (encargo a Axia RH si no existe).
- Firma REP_NOMBRE; se carga firmado y se archiva en el expediente de la Comisión. No se presenta a la STPS (art. 8: se conserva y se exhibe si se requiere).

---

## 5. Calendario y alertas

| Alerta | Disparo | Destinatario | Se cierra con |
|---|---|---|---|
| Constancia por vencer | DC3_ALERTA_DIAS antes de DC3_FECHA_LIMITE_ENTREGA sin entregar | RH; con firmas de la Comisión pendientes, también los firmantes y la coordinación | Entrega |
| Constancia vencida | DC3_FECHA_LIMITE_ENTREGA sin entregar | RH, coordinación y equipo de acompañamiento de Axia ⚑ | Entrega (con CSI-6 si faltan firmas) |
| Ocupación del puesto sin confirmar | Constancia que no se puede generar por falta de PUESTO_OCUPACION_SIRCE | RH | Ocupación confirmada |
| Constancia del agente pendiente | 10 días hábiles ⚑ desde el cierre del curso sin CSI-2 cargado | RH | Carga |
| Comisión requerida sin integrar | §4.1, paso 2 | RH | Comisión instalada |
| CSI-4 por entregar | SIRCE_FECHA_LIMITE − SIRCE_REVISION_DIAS | RH, coordinación y secretaría | CSI-4 entregado |
| Aviso por vencer | 30, 15 y 5 días hábiles ⚑ antes de SIRCE_FECHA_LIMITE sin CSI-5 | RH | CSI-5 |
| Aviso vencido | SIRCE_FECHA_LIMITE sin CSI-5 | RH y equipo de acompañamiento ⚑ | CSI-5 |
| Escolaridad faltante | Validación previa (§4.7, paso 4) | La persona y RH | Dato capturado |
| DC-1 pendiente | 10 días hábiles ⚑ desde la carga del DOC-2 sin DC-1 firmado | RH | DC-1 cargado |

---

## 6. Interfaces

### 6.1 Con gestión de cursos
- Recibe: evento «curso cerrado» con el contrato de datos (modelo, 0.2); negativas del art. 153-U.
- Entrega: estado de cada constancia por persona y curso (para el historial de la persona, la vista que pide la inspección y la regla 1 de brechas de la DNC); marca de «capacidad acreditada» del CSI-3.
- Requisitos que gestión de cursos debe cumplir: nombre del curso sin los caracteres que rechaza el SIRCE; horas enteras; verificación del estatus «Activo» del agente externo en el padrón de la STPS a la fecha del curso; lista de resultados firmada por el instructor o agente.

### 6.2 Con la Comisión
- Lee: integración vigente, cargos, estado, CMPCA_FIRMA_DC3, F-3 vigente.
- Escribe: registros en la bitácora del F-3; propuesta del punto de orden del día del CSI-4; datos del F-5, apartados 4 (CURSO_N, AGENTE_N, HORAS_N, APROBADAS_N, ENTREGA_OPORTUNA_N) y 5 (FECHA_SIRCE, FOLIO_ACUSE_SIRCE, SIRCE_PRESENTADO, FECHA_LIMITE_SIRCE, RESPONSABLE_SIRCE).
- La Base 15 del modelo de la comisión queda como está (C1-A); su nota de sistema sobre la contradicción 6 se retira (corte, sección 8).

### 6.3 Con planes y programas
- Lee INICIO_PLAN, FIN_PLAN y las modificaciones (PPC-4) para los periodos del SIRCE; lee si un curso pertenece al plan vigente o a un PPC-3 vigente (condición de la firma digitalizada).

### 6.4 Con Axia RH (encargos acumulados; no se envían todavía)
- **PUESTO_OCUPACION_SIRCE** (organigrama): al crear o editar un puesto, el sistema propone las tres ocupaciones del catálogo del SIRCE más parecidas al nombre del puesto (coincidencia de palabras y similitud de texto, sin acentos) y RH elige con un clic; para los puestos existentes, una pantalla de confirmación en lote con la primera sugerencia preseleccionada. Se confirma una vez por puesto (R9). En la prueba con el catálogo aportado por el usuario, la primera sugerencia fue la ocupación correcta o una equivalente en los nueve nombres de puesto comunes que se probaron.
- **TRAB_ESCOLARIDAD_NIVEL, TRAB_ESCOLARIDAD_DOCUMENTO, TRAB_ESCOLARIDAD_INSTITUCION** (alta, las captura la persona en su expediente con los catálogos del SIRCE; con nivel «Ninguno», documento e institución vacíos).
- **PLANTILLA_NUM a una fecha dada** (§2.1).
- Correo de contacto de la Empresa para el DC-1, si no existe.

### 6.5 Con Axia Plataforma (encargos acumulados)
- Tipos de folio DC3, CSI y DC1.
- Tablas con vigencia: plazos de 20 y 60 días hábiles, umbral de 50 personas, plantilla de carga del SIRCE y sus catálogos (archivos de la sección «Manuales y Ayuda» del SIRCE).
- Aviso de privacidad del cliente: mención de la remisión de la lista de constancias a la STPS (la presenta el cliente; el sistema no envía datos).

---

## 7. Archivo, accesos y datos personales

- **Expediente de la persona:** sus DC-3 entregadas (imagen firmada), CSI-1, CSI-3 y certificaciones. La persona ve sus constancias y certificaciones.
- **Expediente del módulo:** DC-3 y CSI de todas las personas, periodos del SIRCE con CSI-4, archivos de carga, CSI-5 y acuses; DC-1 en el expediente de la Comisión.
- **Accesos:** RH, todo. Firmantes de la Comisión: las constancias que deben firmar o firmaron (con CURP). Coordinación y secretaría: CSI-4 y la lista por persona sin CURP (R6). Demás integrantes: CSI-4 en solo lectura ⚑. Jefatura: constancias de su equipo, sin CURP ⚑.
- **Conservación:** imagen de cada constancia entregada al menos por el último año (art. 26, fr. III) y conforme a CMPCA_ANIOS_CONSERVACION (Base 16); sin borrado automático; al cumplirse el plazo, «Conservación cumplida» y RH decide ⚑.
- **Expediente para inspección del módulo:** botón que arma en un PDF, en este orden: índice; constancias de los últimos 12 meses (imagen) con su fecha de entrega; CSI-3 del periodo; CSI-5 y acuses de los avisos presentados; F-3 vigente si hay firma digitalizada; DC-1. Alimenta los rubros 10 y 11 del expediente único de la línea.

---

## 8. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Curso cerrado con 10 personas, 8 aprobadas, agente interno | 8 constancias Por emitir; ninguna para las 2 no aprobadas; agente = PATRON_RAZON_SOCIAL |
| 2 | Empresa con 80 personas a la fecha de término | DC3_AUTENTIFICA = Comisión; firmas por omisión de coordinación y secretaría |
| 3 | Empresa con 30 personas y Comisión integrada por MOD_PRUEBA | DC3_AUTENTIFICA = Empresa; firma REP_NOMBRE; casilla de las personas trabajadoras vacía |
| 4 | La plantilla pasa de 48 a 55 después del término del curso | Se usa la plantilla a la fecha de término: Empresa |
| 5 | Empresa con 70 personas sin Comisión | Constancia En autentificación con alerta «no hay Comisión integrada»; no se cambia a Empresa |
| 6 | Puesto sin PUESTO_OCUPACION_SIRCE | No se genera la DC-3; alerta con sugerencias de ocupación |
| 7 | CMPCA_FIRMA_DC3 = Digitalizada, F-3 vigente, curso del plan | Imágenes de firma colocadas; registro en la bitácora del F-3 |
| 8 | Igual que 7, curso fuera del plan vigente | Sin imágenes; firma autógrafa |
| 9 | Firmante obrero sustituido por F-4 después del curso | Firma el propietario vigente a la fecha de firma |
| 10 | Entrega por el sistema | DC3_FECHA_ENTREGA = publicación; lectura registrada; CSI-1 generado |
| 11 | Persona dada de baja antes de la entrega | Envío al correo; párrafo de baja en CSI-1 |
| 12 | Día 20 hábil sin firma de la Comisión | CSI-6 generado; constancia no entregada; alerta de vencida |
| 13 | Constancia entregada con error en la CURP | Reexpedición con folio nuevo; la anterior Anulada; solo la nueva va al archivo |
| 14 | Agente externo entrega su constancia con horas distintas | DC3_COTEJO = Diferencias; no pasa a autentificación sin corrección o justificación |
| 15 | Persona se niega y presenta título que acredita su capacidad | CSI-3 Acreditada por documento; sin DC-3; curso cubierto |
| 16 | Persona se niega y aprueba el examen de suficiencia | DC-3 de origen Examen con fecha del examen; folio en CSI-3 |
| 17 | Persona se niega y no acredita | CSI-3 No acreditada; curso sigue programado |
| 18 | Plan de 24 meses | Dos periodos del SIRCE con su fecha límite |
| 19 | Plan de 12 meses que termina a los 9 meses por PPC-4 | Periodo final con SIRCE_CIERRE_PLAN = Sí |
| 20 | Con Comisión, 15 días hábiles antes del límite | CSI-4 entregado; punto propuesto en la sesión |
| 21 | Comisión no sesiona antes del límite de revisión | SIRCE_REVISION_SIN_SESION = Sí; el archivo se genera igual |
| 22 | Persona sin escolaridad capturada | Fila excluida; recordatorio a la persona; aviso a RH |
| 23 | Persona con nivel de estudios «Ninguno» | Columnas I y J vacías |
| 24 | 9,500 constancias en el periodo | Dos archivos de carga |
| 25 | Persona del centro que crea la lista y persona de otro centro | Columna U vacía y con la clave del otro centro |
| 26 | Persona que trabaja en la instalación de un cliente REPSE | Claves E, F y U del centro de la Empresa ligado al registro patronal asignado |
| 27 | Agente externo con RFC con terminación de registro | La columna R lleva el RFC sin la terminación |
| 28 | Carga del acuse | Periodo Presentado; F-5 apartado 5 con fecha y folio |
| 29 | Límite del aviso vencido sin acuse | Periodo Vencido; alerta a RH y acompañamiento |
| 30 | Carga del DOC-2 firmado | DC-1 precargado; centro principal al frente y demás al reverso; integrantes con suplentes |
| 31 | Cualquier documento generado | Sin marcas visibles, sin AXIA ni AEXIS; CSI con el cuerpo justificado; DC-3 y DC-1 con el diseño oficial |

---

## 9. Pendientes que afectan la programación

1. **Encargos acumulados** de §6.4 y §6.5 (se entregan con el resto de la línea).
2. **PLANTILLA_NUM a una fecha:** sin ella, R1 no se puede aplicar a cursos pasados; mientras tanto, usar la plantilla del día de cierre del curso ⚑.
3. **Plantilla y catálogos del SIRCE:** se cargan desde los archivos aportados por el usuario (06/12/2026) y se actualizan cuando el SIRCE publique otros. El catálogo de entidades aún dice «Distrito Federal» y el de municipios no incluye algunos de creación reciente: se usan tal como los publica el SIRCE.
4. **Reglas ⚑** de este documento: requieren confirmación del Cerebro o del programador. Ninguna cambia el texto que se imprime.

---

## 10. Impacto en el sistema

Variables nuevas que define esta especificación (las del modelo están en su apartado «Impacto en el sistema» y no se repiten):

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| DC3_ESTADO | Calculada | Estados de §1.2 | — | Flujo, alertas, archivo de carga |
| DC3_ORIGEN | Evento | Curso · Examen de suficiencia | — | DC-3 por examen (R5) |
| DC3_ENTREGA_TARDIA | Calculada | Sí/No | DC3_FECHA_ENTREGA > DC3_FECHA_LIMITE_ENTREGA | F-5 (ENTREGA_OPORTUNA_N) |
| DC3_REEXPIDE_FOLIO, DC3_ANULACION_MOTIVO | Evento | Folio · texto | Motivo obligatorio | §4.4 |
| DC3_ALERTA_DIAS ⚑ | Configuración propia de Axia CYA | Lista de enteros | 10 y 5 | §5 |
| SIRCE_MODO_LISTA ⚑, SIRCE_CENTRO_LISTA ⚑ | Configuración propia de Axia CYA | Una lista · Una por centro; centro | Una lista; centro del domicilio fiscal | §4.7; columna U; DC-1 |
| SIRCE_PERIODO_ESTADO | Calculada | Abierto · En revisión · Listo · Presentado · Vencido | — | Alertas; expediente |
| SIRCE_EXTEMPORANEO | Calculada | Sí/No | Presentación posterior al límite | CSI-5 |
| Certificación de competencia (CERT_NORMA, CERT_FECHA, CERT_ARCHIVO) ⚑ | Evento (Axia CYA) | Clave del catálogo de normas · fecha · archivo | Opcional | Hoja NORMAS; CSI-3 |
