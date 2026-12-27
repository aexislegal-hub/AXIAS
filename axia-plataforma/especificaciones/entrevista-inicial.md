# AXIA PLATAFORMA — Entrevista inicial del cliente — Especificación funcional para programación

Versión 1.6 · 27/12/2026 · Responsable: Cerebro de Axia Plataforma

Cambios de la v1.6 (27/12/2026, encargos PL-63 y PL-64 de Axia Compliance): las ocho preguntas de Axia Compliance (3.14).

Cambios de la v1.5 (22/12/2026, respuesta de Axia RH): efecto definitivo de los vencimientos (2.2); salario sindicalizado más alto y apertura de la sección de PTU (3.15); el candado de PTU ya no detiene la integración de la Comisión (4).

Cambios de la v1.4 (22/12/2026, encargo de Axia RH): administrador único o presidente del consejo junto con los datos del acta (3.12).

Cambios de la v1.3 (21/12/2026, corte «Entrevista inicial» del 06/12/2026, decisiones E1 a E14 aprobadas por el usuario; copia en `cortes/corte-entrevista-inicial.md`):
- lo que captura Consultoría lo confirma el cliente (1, regla 9; E1);
- botón «No estoy seguro» y sugerencias sin preseleccionar en las preguntas ★ (1, regla 10; E5);
- confirmación por sección con leyenda (1, regla 11; E6);
- cambios con un documento nuevo en validación (1, regla 8; E9);
- secciones diferidas (1, regla 12; E13);
- forma de validación, lista de revisión, vencimiento y revocación por tipo de documento (2.1 y 2.2; E2 a E4, E7, E8 y E10);
- «Configura tus puestos» (3.3; E14);
- ya no se pregunta quiénes son sindicalizados (3.6; E11) ni dos veces por el checador (3.7; E12);
- «Antes de calcular tu PTU» (3.15; E13);
- candado, pantallas e impacto en el sistema (4, 6 y 7).

Cambios de la v1.2 (21/12/2026, encargos de Axia REPSE y Axia RH): con Axia REPSE contratada se piden comprobante de domicilio por domicilio y tarjeta patronal por registro patronal (2), y los datos de la Empresa para el contrato de servicios (3.12).

Cambios de la v1.1 (06/12/2026): se aplica la revisión de Axia RH (`axia-rh/revision-entrevista-inicial.md`): 14 preguntas con redacción nueva (dos cambiaban el sentido del dato: revisión de correos y elección de la representación obrera), dos agregados al candado y PUESTO_DIRECCION_TECNICO con cuatro valores (decisión del usuario del 06/12/2026).
Fuentes: decisión 45 del corte de «Usuarios y perfiles» y sección 18 de su especificación (v1.2); encargo de Axia RH del 05/12/2026 (la entrevista la prepara Axia Plataforma, también para Axia RH); diccionario único v1.9 (nombres, niveles, validaciones y columna «La usan»); corrida 1 de Axia NOMs (sección 3.6, «Primeros pasos»).

**Estado.** Las preguntas marcadas ★ tienen efecto jurídico; Axia RH las revisó el 06/12/2026 y esta versión ya trae su redacción. Aprobaciones provisionales hasta la revisión final.

Este documento dice **qué** pregunta la entrevista, de qué documento sale cada dato y qué hace falta para generar cada documento de Axia RH. Las reglas de flujo, permisos y validación de documentos están en la especificación de usuarios, sección 18; aquí no se repiten.

---

## 1. Reglas de la entrevista

1. **Solo lo que el sistema no sabe.** Primero se cargan los documentos y la plantilla; lo que se extrae aparece precargado para confirmar. Se pregunta solo lo que falta.
2. **Solo lo de las líneas contratadas.** Cada pregunta y cada documento dicen qué línea los pide (columna «Para»). Si el cliente no tiene esa línea, no aparecen. Si contrata una línea después, la entrevista abre solo las secciones nuevas.
3. **Valores sugeridos en una sola pantalla.** Los datos que tienen un valor sugerido en el diccionario (por ejemplo, 10 minutos de tolerancia) no se preguntan uno por uno: se muestran juntos en «Usaremos estos valores; cámbialos si tu empresa hace otra cosa», por sección, y el cliente los confirma con un botón.
4. **Sin valor por omisión, se pregunta siempre.** Los datos que el diccionario marca «sin valor por omisión» nunca se llenan solos ni entran a la pantalla de valores sugeridos.
5. **Lenguaje común.** Las preguntas no muestran nombres de variables ni claves (reglas generales, 2.1). Cada pregunta con efecto jurídico tiene «¿Por qué te lo preguntamos?» con una línea de explicación.
6. **Guarda y se retoma.** Cada respuesta se guarda al contestarla. El avance se ve por sección (ENTREVISTA_AVANCE).
7. **Cada dato sabe de dónde viene** (DATO_ORIGEN): documento (con su estado), respuesta del cliente, valor sugerido confirmado o cálculo; quién lo confirmó y cuándo.
8. **Cambios posteriores.** Después de la entrevista, cada dato se cambia en su pantalla normal (configuración de la empresa, catálogos, organigrama, expediente). Si el dato venía de un documento validado, cambiarlo pide subir el documento nuevo, que vuelve a validación. Mientras se valida, los documentos se siguen generando con el último dato validado; el dato nuevo entra al validarse y cada documento generado guarda la versión de la configuración que usó. **Excepción:** si cambia el representante o se revoca su poder, se bloquea de inmediato todo documento que él firma o en el que comparece por la Empresa, hasta validar el poder nuevo, que entra con prioridad en la bandeja de Consultoría (E9).
9. **Lo que captura Consultoría lo confirma el cliente (E1).** Consultoría puede contestar secciones y subir documentos por el cliente, pero cada dato queda «Por confirmar» hasta que el Administrador de la Empresa lo confirma en «Revisa lo que capturó tu consultor». Un dato «Por confirmar» no cuenta para el candado (4).
10. **Preguntas ★ (E5).** Todas tienen el botón «No estoy seguro»: crea un pendiente para Consultoría y el dato queda sin confirmar. En los datos sin valor por omisión, la propuesta del sistema se muestra con su razón («Por tu actividad, te sugerimos…») y **sin preseleccionar**: el cliente elige.
11. **Confirmación por sección (E6).** Cada sección se cierra con la leyenda «Confirmo que esta información y los documentos que subí son correctos, completos y vigentes» y el botón «Confirmar». Sin ella, la sección no pasa a «Completa». Se guarda en ENTREVISTA_CONFIRMACION. Un cambio posterior a un dato de la sección se confirma con la misma leyenda.
12. **Secciones diferidas (E13).** Una sección que solo sirve a un módulo aparece como «Todavía no aplica» hasta que ese módulo la abre. Hoy solo existe «Antes de calcular tu PTU» (3.15). Sigue las mismas reglas de avance, confirmación y candado.

---

## 2. Documentos que pide la entrevista

Cada documento se sube completo (PDF o imagen). El sistema extrae lo que puede, el cliente lo confirma y se valida según su tipo (2.1). Estados (DOC_EMPRESA_ESTADO): Cargado · Validado · Observado · Vencido · Sustituido.

| Clave interna | Documento (nombre en pantalla) | Cuándo se pide | Qué datos respalda | Para |
|---|---|---|---|---|
| CSF | Constancia de situación fiscal de la Empresa (SAT), reciente | Siempre | PATRON_RAZON_SOCIAL, PATRON_RFC, PATRON_DOMICILIO (domicilio fiscal), PATRON_ACTIVIDAD (actividades económicas), PATRON_TIPO_PERSONA (por el RFC) | Todas |
| ACTA | Acta constitutiva | Persona moral | PATRON_RAZON_SOCIAL (confirma), PATRON_TIPO_PERSONA = Moral | Todas |
| CURP_PF | CURP de la persona física empleadora | Persona física | PATRON_CURP, PATRON_SEXO, PATRON_EDAD (calculada), PATRON_NACIONALIDAD | Axia RH |
| PODER | Poder del representante (escritura) | Persona moral, y persona física que actúa por representante | REP_NOMBRE, REP_CARACTER (cargo o carácter con que actúa) | Todas |
| EFIRMA_REP | Certificado de e.firma del representante (solo el archivo .cer, nunca la llave ni la contraseña) | Si el representante firma con e.firma | REP_EFIRMA_RFC, REP_EFIRMA_VIGENCIA | Firma |
| IMSS | Tarjeta de identificación patronal o constancia del registro patronal del IMSS, una por registro | Uno por cada registro patronal | CENTRO_REGISTRO_PATRONAL, CENTRO_DOMICILIO y CENTRO_ESTADO propuestos | Axia RH, Axia NOMs |
| REPSE | Aviso de registro en el REPSE (constancia de la STPS) | Si la Empresa presta servicios especializados | REPSE_FOLIO, REPSE_VIGENCIA, REPSE_ACTIVIDADES | Axia RH |
| CLIENTE_SE | Contrato de prestación de servicios especializados, uno por cliente | Si presta servicios especializados en instalaciones de clientes | CLIENTE_RAZON_SOCIAL, CLIENTE_RFC, SERVICIO_CONTRATO_FECHA, CLIENTE_ACTIVIDAD_REPSE, CLIENTE_INSTALACION_DOMICILIO | Axia RH |
| SINDICATO | Contrato colectivo de trabajo y la toma de nota de la directiva sindical | Si hay sindicato | SINDICATO_NOMBRE, SINDICATO_REPRESENTANTE | Axia RH, Axia NOMs |
| RIT_ANT | Reglamento interior anterior con su constancia de depósito | Si la Empresa tiene reglamento depositado | RIT_ANTERIOR = Sí, FECHA_DEPOSITO_RIT_ANTERIOR | RIT |
| FONACOT | Convenio o constancia de afiliación al Fonacot | Si está afiliada o en trámite | FONACOT_NUM_CLIENTE, FONACOT_AFILIACION_FECHA, FONACOT_CONVENIO_ARCHIVO | M8 |
| MEMBRETE | Hoja membretada de la Empresa | Opcional | EMPRESA_MEMBRETE | Según el nivel de servicio (reglas generales, 1.9) |
| PLANTILLA | Plantilla de personas: nómina, cédula del SUA o formato propio | Siempre | Sección 3.6 | Todas |
| DOMICILIO (21/12/2026) | Comprobante de domicilio, uno por cada domicilio de la Empresa | Con Axia REPSE contratada, si no existe ya | CENTRO_DOMICILIO (confirma) | Axia REPSE (anexo 1 del Protocolo de inspección) |
| CUENTA_COBRO (21/12/2026) | Carátula bancaria de la cuenta de cobro a clientes | Con Axia REPSE contratada; se puede dejar para después | PATRON_CUENTA_COBRO | Axia REPSE (contrato de servicios) |

**IMSS con Axia REPSE (21/12/2026):** la tarjeta patronal por cada registro patronal es obligatoria (anexo 2 del Protocolo de inspección).

### 2.1 Validación por tipo de documento (E2, E4, E7 y E10)

Consultoría marca cada punto de la lista para pasar el documento a «Validado»; queda guardado qué marcó, quién y cuándo (DOC_EMPRESA_REVISION). Un punto no cumplido lo lleva a «Observado», con comentario. Las listas las mantiene Administración AEXIS, con versión.

| Tipo | Forma de validación | Lista de revisión | Vigencia |
|---|---|---|---|
| CSF | Automática al cargar y después Consultoría | Al cargar: el RFC es igual al del alta del cliente; si no, se rechaza con «Esta constancia es de otro RFC» y no llega a Consultoría. Consultoría: QR verificado en el sitio del SAT; RFC y razón social coinciden con lo confirmado; antigüedad dentro del máximo | 3 meses desde su emisión (criterio comercial del usuario, no legal) |
| ACTA | Consultoría | La razón social coincide con la CSF | — |
| PODER | Consultoría | Otorgado ante notario; facultades suficientes para actos de administración en materia laboral; el apoderado coincide con REP_NOMBRE; no hay constancia de revocación | Hasta su revocación, que marca el Administrador |
| IMSS | Consultoría | Registro patronal a nombre de la Empresa; domicilio y estado del centro coinciden con lo propuesto | — |
| REPSE | Consultoría | Folio vigente en el padrón público de la STPS; las actividades coinciden con REPSE_ACTIVIDADES | REPSE_VIGENCIA |
| CLIENTE_SE, SINDICATO, RIT_ANT, FONACOT, CURP_PF, DOMICILIO, CUENTA_COBRO | Consultoría | Los datos extraídos coinciden con el documento; documento completo y legible | — |
| EFIRMA_REP | Automática | El sistema lee el RFC, la vigencia y el emisor (SAT) | REP_EFIRMA_VIGENCIA |
| PLANTILLA | Automática | Formato de CURP, RFC y NSS; duplicados; personas sin centro o sin puesto; confirmación del cliente (1, regla 11) | — |
| MEMBRETE | Sin validación | Solo el formato de la imagen; fuera del candado | — |

- **Nadie valida lo que subió.** Un documento que subió Consultoría lo valida otra persona de Consultoría o Administración AEXIS. Si la Empresa tiene un solo usuario de Consultoría, lo valida Administración AEXIS.
- **Plazo.** Consultoría tiene CONSULTORIA_VALIDACION_DIAS días hábiles (3; valor comercial) para validar u observar. Al vencer, el pendiente escala a Administración AEXIS y queda en la bitácora.
- **Alcance.** Es una revisión documental, no una garantía de veracidad (contrato de servicios AEXIS–cliente).
- **Extracción con un proveedor externo (E8).** Si la lectura de los documentos usa un servicio de terceros, ese proveedor trata los datos por cuenta de la Empresa y entra a la lista de proveedores del contrato de servicios.

### 2.2 Vencimiento, revocación y sustitución (E3)

1. Los tipos con vigencia guardan su fecha en DOC_EMPRESA_VIGENCIA. Antes del vencimiento sale un aviso a la bandeja del Administrador y de Consultoría.
2. Al llegar la fecha, o al marcar el Administrador un poder como revocado, el documento pasa a «Vencido».
3. Al validarse el documento nuevo, el anterior queda «Sustituido», con su historial.
4. **Qué se bloquea al vencer (definitivo; Axia RH, 22/12/2026).** Solo tres casos: poder revocado o cambio de representante (1, regla 8), certificado de e.firma vencido (los documentos que firma con ella) y registro REPSE según REPSE_ESTADO (contratos de personal REPSE, oficio y MOD-4). La CSF, el registro patronal (IMSS), el contrato con el cliente (CLIENTE_SE) y el convenio del Fonacot solo avisan; con Axia REPSE activa, el oficio y MOD-4 siguen REPSE_CONTRATO_ESTADO. Ningún vencimiento detiene por sí solo un pago, un finiquito o una baja.

**Lo que no se extrae:** el registro patronal nunca se toma de la constancia fiscal; el salario diario integrado del SUA nunca precarga el salario de la persona (SALARIO_PERSONA); la fecha de alta en el IMSS solo se propone como fecha de inicio y se confirma.

---

## 3. Secciones y preguntas

Columnas: **Pregunta** (texto en pantalla) · **Dato** (variable del diccionario) · **Origen**: Doc (se extrae de un documento de la sección 2), P (pregunta), S (valor sugerido en pantalla de confirmación), C (calculada, no se pregunta) · **Para** (qué línea o módulo la necesita) · ★ efecto jurídico, en revisión de Axia RH.

Orden de las secciones: 3.1 → 3.2 → 3.6 (plantilla, para tener los puestos) → 3.3 → 3.4 → las demás en cualquier orden.

### 3.1 Tu empresa

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| Sube tu constancia de situación fiscal y confirma los datos | PATRON_RAZON_SOCIAL, PATRON_RFC, PATRON_DOMICILIO, PATRON_ACTIVIDAD, PATRON_TIPO_PERSONA | Doc (CSF) | Todas |
| ¿Cómo te conocen tus clientes? (nombre comercial; opcional) | PATRON_NOMBRE_COMERCIAL | P | RIT |
| ★ Tu empresa, ¿es de competencia federal o local en materia de trabajo? Te la proponemos por tu actividad; confírmala | COMPETENCIA | P (propuesta por la actividad) | PAQ, PTU, PER |
| Sube el poder de tu representante y confirma su nombre y cargo. ¿Hay más de un representante? | REP_NOMBRE, REP_CARACTER | Doc (PODER) | Todas |
| ¿Tu representante firmará con su e.firma del SAT? Si sí, sube solo su certificado (.cer) | REP_EFIRMA_RFC, REP_EFIRMA_VIGENCIA | Doc (EFIRMA_REP) | Firma |
| Persona física: sube tu CURP y dinos tu nacionalidad y estado civil | PATRON_CURP, PATRON_SEXO, PATRON_EDAD, PATRON_NACIONALIDAD, PATRON_ESTADO_CIVIL | Doc (CURP_PF) y P | PAQ |
| ¿Quién es la persona responsable de Recursos Humanos? | RH_RESPONSABLE_NOMBRE | P | RIT |
| ¿Quieres que tus documentos lleven tu hoja membretada? (opcional) | EMPRESA_MEMBRETE | Doc (MEMBRETE) | Según nivel |

### 3.2 Centros de trabajo

Una ficha por centro. El sistema propone un centro por cada registro patronal cargado; el cliente agrega los demás (por ejemplo, dos sucursales con el mismo registro).

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| Sube la tarjeta de tu registro patronal del IMSS (una por registro) | CENTRO_REGISTRO_PATRONAL, CENTRO_DOMICILIO, CENTRO_ESTADO | Doc (IMSS) | Todas |
| ¿Cómo llamas a este centro? (por ejemplo, «Sucursal Centro») | CENTRO_NOMBRE | P | Todas |
| ★ ¿Este centro está en la Zona Libre de la Frontera Norte? Te lo proponemos por el municipio; confírmalo | CENTRO_ZONA_SM | P (propuesta por el municipio; sin valor por omisión) | PAQ, M4, M5 |
| Confirma la zona horaria del centro | CENTRO_ZONA_HORARIA | C (por el municipio), se confirma | M9, Firma |
| ¿Dónde publicas los avisos para tu personal en este centro? (por ejemplo, «tablero del comedor») | LUGARES_PUBLICACION | P | PTU, CMR, NOM |
| ¿Cuándo empezó a operar este centro? | CENTRO_FECHA_INICIO_OPERACIONES | P | NOM |
| ¿Las personas de este centro tienen créditos Fonacot? | CENTRO_FONACOT | P (sin valor por omisión) | M8 |
| Si en el centro hay puestos de pie sin asiento: ¿dónde descansan sentadas las personas? | CENTRO_DESCANSO_BIPEDESTACION, CENTRO_DESCANSO_UBICACION | P (solo si algún puesto del centro es de pie sin asiento; sin valor por omisión) | RIT, NOM |

### 3.3 «Configura tus puestos» (organigrama)

La entrevista pregunta «¿Quieres configurar tus puestos?» y lleva a la **pantalla de configuración de puestos**, la misma del organigrama que se usa después, con los puestos que propuso la plantilla (3.6). No es un cuestionario aparte (E14).

- Cada puesto se registra con todas sus condiciones, que son las de la tabla. Lo que es igual en varios puestos se captura una vez para todos los seleccionados.
- **Al contratar** basta asignar el puesto: el alta se precarga con sus condiciones. Lo que se puede ajustar por persona sigue las validaciones de Axia RH. Si el puesto no tiene actividades principales, las pide el alta.
- **«Después»:** la sección queda «Por contestar». Al generar un contrato, el candado lleva a configurar el puesto que falta.
- **Cambios posteriores a un puesto:** aplican a las contrataciones nuevas. Las condiciones de quien ya lo ocupa no cambian solas; se modifican con el módulo 5. Cada persona conserva la versión del puesto con la que se contrató (PUESTO_VERSION).

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| ¿En qué área está este puesto y a quién reporta? | AREA, PERSONA_JEFATURA, DIRECTOR_AREA | P | PER, VAC, M9, PAQ |
| ★ Las funciones de este puesto, ¿son de dirección, inspección, vigilancia o fiscalización de carácter general, o son trabajos personales de la persona titular de la Empresa dentro de ella? Si sí, describe esas funciones. ¿Por qué? Un puesto es de confianza por lo que hace, no por su nombre | CLASIFICACION, FUNCIONES_CONFIANZA | P | PAQ, RIT, PTU, CMR, Firma |
| ★ ¿Este puesto es de dirección, de gerencia o de administración general de la empresa? Si no: ¿requiere conocimientos profesionales especializados (por ejemplo, una carrera profesional) o es una labor técnica especializada? Opciones: No · Dirección o administración · Técnico especializado · Profesional especializado. ¿Por qué? De esto depende cuánto pueden durar el periodo de prueba y la capacitación inicial | PUESTO_DIRECCION_TECNICO | P; lo confirma Consultoría al validar | PAQ, M5, CYA |
| ★ ¿El trabajo es principalmente físico o manual? | TRABAJO_MATERIAL | P | PAQ |
| ¿Cada cuándo se paga este puesto: semanal o quincenal? (si el trabajo es físico, solo semanal) | PERIODICIDAD | P | PAQ, RIT, PER, M9 |
| ¿Cuál es el salario base del puesto? | PUESTO_SALARIO_BASE | P (precargado de la plantilla si viene) | PAQ, M5 |
| ¿Cómo se paga: salario fijo, base más comisión o solo comisión? | ESTRUCTURA_SALARIO | P | PAQ |
| ¿Tiene prestaciones superiores a las de la ley? Descríbelas (opcional) | PRESTACIONES_EXTRA | P | PAQ, M4, VAC |
| ★ Además de la información de su trabajo diario, ¿este puesto tiene acceso a información cuya filtración dañaría gravemente a la empresa: secretos industriales o fórmulas, información financiera o estratégica que no es pública, código fuente, o bases de datos completas de clientes o de personas? Si sí, ¿de qué tipo? ¿Por qué? Si la respuesta es sí, la persona firma además un convenio de confidencialidad | NIVEL_ACCESO_INFO, PUESTO_INFO_CATEGORIAS | P | PAQ, M4 |
| ¿Con qué horario trabaja? (elige del catálogo de horarios, 3.4) | JORNADA_ID | P | PAQ, RIT, M9 |
| ★ ¿El trabajo se hace de pie? Si sí: ¿la persona se mueve poco, en el mismo lugar, o se desplaza de forma amplia y continua? ¿Hay asiento en el puesto? | PUESTO_BIPEDESTACION, PUESTO_ASIENTO_EN_PUESTO | P (sin valor por omisión) | RIT, NOM, M9 |
| ¿Es un puesto peligroso para una mujer embarazada o en lactancia? ¿Está prohibido para menores de edad? ¿Una falla en él pone en riesgo a otras personas? | PUESTO_RIESGO_EMBARAZO_LACTANCIA, PUESTO_VEDADO_MENORES, PUESTO_CRITICO_SEGURIDAD | P | RIT, PER |
| ¿Qué tipo de puesto es: operativo, supervisión, profesional o técnico, o gerencia? | PUESTO_TIPO_NOM035 | P | NOM |
| ¿Cuáles son sus 5 a 10 actividades principales? (opcional ahora; se pide al contratar) | ACTIVIDADES_PRINCIPALES | P | PAQ |

### 3.4 Horarios

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| Registra cada horario que usas: nombre, centro, días que se trabaja, hora de entrada y salida, y tiempo de comida o descanso | Catálogo de jornadas: nombre y centro, DIAS_LABORADOS, HORARIO, DESCANSO_MINUTOS | P | PAQ, RIT, M9 |
| ¿El día de descanso es fijo o va rotando? Si es fijo, ¿qué días? Si rota, ¿cuántos días se trabaja a la semana y con cuánta anticipación avisas el descanso? | DESCANSO_SEMANAL, DESCANSO_DIAS, DIAS_TRABAJO_SEMANA, DESCANSO_AVISO, DIAS_ANTICIPACION | P | PAQ, RIT, M9 |
| — | JORNADA_TIPO, HORAS_SEMANA | C (con alerta si rebasa la jornada máxima vigente) | PAQ, RIT, M9 |

### 3.5 Pagos y prestaciones

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| ¿Qué día pagas a quien cobra semanal? ¿Qué días a quien cobra quincenal? | DIA_PAGO_SEMANAL, DIAS_PAGO_QUINCENAL | P (según las periodicidades de los puestos) | RIT, PAQ, PER |
| ¿Cómo programas las vacaciones: un calendario anual, periodos para pedirlas o a solicitud? | VAC_PROGRAMACION_MODO, MES_CALENDARIO_VACACIONES | P (sin valor por omisión) | RIT, VAC |
| Usaremos estos valores (cámbialos si tu empresa hace otra cosa): prima vacacional 25 %; aguinaldo de 15 días, pagado el 15 de diciembre; vacaciones solicitadas con 15 días de anticipación; los permisos de la tabla (matrimonio, fallecimiento, citas médicas, etc.); autorizan jefatura, RH y dirección, en 1 día | PRIMA_VACACIONAL_PCT, AGUINALDO_DIAS, AGUINALDO_FECHA_PAGO, DIAS_ANTICIPACION_VACACIONES, PERMISOS_EMPRESA, CADENA_AUTORIZACION, AUTORIZACION_PLAZO_DIAS | S | RIT, VAC, PER, M4, M6 |
| ¿Cuándo pagas la prima vacacional? | MOMENTO_PAGO_PRIMA | P | RIT, VAC |
| ★ ¿Usas periodo de prueba o capacitación inicial al contratar? ¿Por qué? Para terminar la relación al concluir esos periodos, la ley pide tomar en cuenta la opinión de la Comisión Mixta de Capacitación, Adiestramiento y Productividad | MOD_PRUEBA | P (sin valor por omisión) | RIT, PAQ, CYA |
| ★ ¿Alguien en tu empresa trabaja desde casa de forma regular, en días fijos o acordados (no solo de vez en cuando)? | DIAS_EN_CASA_EMPRESA | P (sin valor por omisión) | RIT |
| Si sí: ¿les das un apoyo para gastos (monto fijo o reembolso)? | HIBRIDO_APOYO_MODO, HIBRIDO_APOYO_MONTO | P | PAQ, M5, M9 |
| ¿En qué mes revisas cada año los datos de tu personal? | ACTUALIZACION_ANUAL_MES | P | M5 |

### 3.6 Plantilla

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| Sube tu plantilla: archivo de nómina, cédula del SUA o nuestro formato | TRAB_NOMBRE, TRAB_CURP, TRAB_RFC, TRAB_NSS, PUESTO, centro (por registro patronal o columna), SALARIO_PERSONA (solo de nómina o formato propio), FECHA_INICIO (propuesta), NUM_EMPLEADO, TRAB_EMAIL, TRAB_TELEFONO | Doc (PLANTILLA), mismo mecanismo que Axia NOMs | Todas |
| Revisa a las personas sin centro o sin puesto y asígnalos | CT_DOMICILIO, PUESTO | P | Todas |
| ★ ¿Hay personas contratadas por obra, por tiempo determinado o por temporada? Márcalas y escribe la causa de cada una. ¿Por qué? Sin una causa que lo justifique (por ejemplo, sustituir a alguien que está de licencia), la ley considera que la relación es por tiempo indeterminado | TIPO_RELACION, CAUSA_TEMPORALIDAD (y sus datos) | P (por persona, solo las excepciones) | PTU, M4, M5 |
| — | TRAB_EDAD, TRAB_SEXO | C (de la CURP) | PAQ, M9, VAC |

El resto del expediente de cada persona (domicilio, contacto de emergencia, beneficiarios, créditos, forma de pago) no se pide en la entrevista: se completa en el alta o, para el personal vigente, en la actualización anual o cuando un módulo lo necesite.

### 3.7 Registro de asistencia y firma electrónica

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| ★ ¿Con qué sistema registra tu personal su entrada y salida? ¿Cómo se llama? ¿Es app, reloj checador o página web? (se pregunta una vez; el módulo 9 lo precarga como nombre del dispositivo, y ahí se arma el mapeo de sus archivos) | SISTEMA_REGISTRO_NOMBRE, SISTEMA_REGISTRO_TIPO | P | PAQ |
| ★ ¿Ese sistema guarda la ubicación en el momento de registrar la entrada o la salida? | REGISTRO_GEOLOC | P | PAQ, M9 |
| ★ ¿Usa huella o rostro? Si sí, ¿qué otro medio tiene quien no quiera usarlos (PIN o tarjeta)? | REGISTRO_BIOMETRICO, SISTEMA_REGISTRO_ALTERNO | P | PAQ, M9 |
| ★ ¿Quieres que tu personal firme sus documentos de forma electrónica? ¿Por qué? Algunos documentos se firman siempre en papel, aunque elijas la firma electrónica (por ejemplo, el convenio y el recibo de finiquito, y las actas disciplinarias) | PLATAFORMA_FIRMA (y FIRMA_MODALIDAD por omisión del alta) | P | PAQ, Firma |
| Usaremos estos valores: código de firma por correo y celular; enlace de firma válido 5 días; sin constancia NOM-151 ni verificación con INE (servicios opcionales) | FES_CANAL_OTP, FIRMA_ENLACE_DIAS, NOM151_SERVICIO, IDV_SERVICIO | S | Firma |
| ¿Quién firmará por la Empresa los documentos de Recursos Humanos? (solo personas de confianza; se designan con un documento que firma tu representante) | FIRMANTES_EMPRESA | P (la designación se genera después) | Firma, PAQ, PER, M5, VAC, M8 |
| ¿Tu nómina se conecta con Axia o nos mandas un archivo? ¿Qué día empieza tu semana de nómina? ¿El checador registra la comida? | PRENOMINA_MODO, SEMANA_INICIO, CHECADOR_REGISTRA_COMIDA | P (sin valor por omisión) | M9 |

### 3.8 Comunicación y datos personales

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| ¿Tienes intranet o correo institucional para tu personal? ¿Cómo se llama? ¿Registra quién leyó cada aviso, con fecha y hora? | INTRANET_NOMBRE, INTRANET_ACUSE_MEDIO, CANAL_AVISO_AUSENCIA, MEDIO_ENTREGA_RECIBOS | P | PAQ |
| ¿A qué correo pueden escribir las personas sobre sus datos personales? | AVISO_CORREO_DATOS | P | PAQ |
| ¿Publicas vacantes en internet? ¿En qué página? | AVISO_URL | P | PAQ |
| ★ ¿Cuánto tiempo guardas los datos de quienes no contrataste? Y, si la persona lo acepta, ¿por cuánto tiempo los conservas en tu bolsa de trabajo para futuras vacantes? | CAND_PLAZO_CONSERVACION, CAND_PLAZO_BOLSA | P | PAQ |
| ★ ¿Tu servicio de correo institucional (por ejemplo, Google Workspace o Microsoft 365) tiene activado el registro de actividad de las cuentas: accesos, envíos, reenvíos y descargas? Si sí, ¿por cuántos meses se conservan esos registros? | CORREO_AUDITORIA, CORREO_RETENCION_MESES | P | PAQ |
| ¿Ya tienes tu propio aviso de privacidad para tu personal? | CLIENTE_AVISO_PROPIO | P (sin valor por omisión) | NOM |
| ¿Tienes un canal para denuncias? ¿Cuál? | CANAL_DENUNCIAS | P | RIT |

### 3.9 Sindicato y comisiones

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| ★ ¿Tu empresa tiene sindicato con contrato colectivo? Si sí, sube el contrato y la toma de nota | SINDICATO, SINDICATO_NOMBRE, SINDICATO_REPRESENTANTE | P y Doc (SINDICATO) | RIT, CMR, PTU, NOM |
| ★ Sin sindicato, las personas trabajadoras eligen a quienes las representan en las comisiones. ¿Cómo los eligen: por designación directa o por votación? | DESIGNACION_OBRERA | P | CMR, PTU, CYA |
| Usaremos estos valores: un representante por cada parte, con suplente; plazos de la comisión del reglamento (60 días para el reglamento, 10 para difundirlo, etc.) | NUM_REPRESENTANTES_POR_PARTE, REPRESENTANTES_SUPLENTES, plazos CMRIT | S | CMR, PTU, CYA |

### 3.10 Reglamento interior

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| ¿Ya tienes un reglamento depositado? Súbelo con su constancia | RIT_ANTERIOR, FECHA_DEPOSITO_RIT_ANTERIOR | Doc (RIT_ANT) | RIT |
| ★ ¿Tienes lactario o sala de lactancia? ¿Dónde está y con qué cuenta? | LACTARIO, UBICACION_LACTARIO, LACTARIO_EQUIPAMIENTO | P (sin valor por omisión) | RIT, PER |
| ¿Asignas vehículos de la empresa? | VEHICULOS_ASIGNADOS | P | RIT |
| ¿Cuál es tu regla para ajustar horarios? | REGLA_AJUSTE_JORNADA | P | RIT |
| Usaremos estos valores: 10 minutos de tolerancia; 4 retardos cuentan como falta; 15 días de aviso para cambiar un horario; 5 días para aclarar registros; 10 días para aclarar la nómina y 5 para responder; sin pago de días de espera; medidas disciplinarias conservadas 5 años, reincidencia y cancelación a 12 meses; los valores de higiene y seguridad del reglamento | TOLERANCIA_MIN, RETARDOS_FALTA_GRAVE, DIAS_AVISO_AJUSTE_HORARIO, DIAS_ACLARACION_REGISTRO, DIAS_ACLARACION_NOMINA, DIAS_RESPUESTA_NOMINA, PAGO_DIAS_ESPERA, ANIOS_CONSERVACION_DISCIPLINARIOS, MESES_REINCIDENCIA, MESES_CANCELACION_ANTECEDENTES, valores de RIT 8.2, DIAS_ACUSE_DENUNCIA, DIAS_EMISION_POLITICAS | S | RIT, M9 |

### 3.11 Créditos, terminación y contador

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| ¿Tu empresa está afiliada al Fonacot? Si sí, sube el convenio | FONACOT_AFILIACION_ESTADO y sus datos | P (sin valor por omisión) y Doc (FONACOT) | M8 |
| ¿Quién es tu contador y cuál es su correo? Le enviaremos un correo para confirmarlo | CONTADOR_NOMBRE, CONTADOR_CORREO | P | M4, PTU, VAC, M6 |
| Usaremos estos valores para bajas, pagos y Fonacot (avisos a 5 días, tolerancia de $1.00, conservación de comprobantes 5 años, alertas de pago de aguinaldo y PTU) | ALERTA_BAJA_INTERVALO, VENC_AVISO_DIAS, FONACOT_AVISO_DIAS, PAGO_TOLERANCIA, PAGO_EVIDENCIA_DIAS, PAGO_ALERTAS_*, PAGO_CONSERVACION_ANIOS | S | M4, M6, M8 |

### 3.12 REPSE (solo si la Empresa presta servicios especializados)

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| ★ ¿Tu empresa está registrada en el REPSE para prestar servicios u obras especializadas? Si sí, sube tu aviso de registro. ¿Por qué? Sin registro vigente no se pueden generar contratos de personal REPSE; si prestas esos servicios sin registro, consulta a AEXIS antes de continuar | REPSE_FOLIO, REPSE_VIGENCIA, REPSE_ACTIVIDADES | P y Doc (REPSE) | PAQ, RIT, M5 |
| ¿Tu personal trabaja en instalaciones de tus clientes? Sube el contrato de cada cliente y dinos en qué instalación y centro queda cada uno | Catálogo de clientes REPSE (sección 2.3 del diccionario) | Doc (CLIENTE_SE) y P | PAQ, M4, M5 |
| ★ ¿En qué zona de salario mínimo está cada instalación? | CLIENTE_INSTALACION_ZONA_SM | P (propuesta por el municipio; sin valor por omisión) | PAQ, M4, M5 |
| ¿Con cuántos días avisas a la persona de un cambio de instalación? | ASIGNACION_AVISO_DIAS | P | PAQ, M5 |
| Con Axia REPSE contratada (21/12/2026): objeto social de la Empresa, datos del acta constitutiva (con el nombre del administrador único o de quien preside el consejo, y el acta que lo nombró; 22/12/2026) y del poder de cada representante, y cuenta en la que cobras a tus clientes. Puedes dejarlos para después: solo se piden al generar el contrato de servicios o, el administrador, al preparar el informe del INFONAVIT; nunca para el alta de una persona | PATRON_OBJETO_SOCIAL, PATRON_ACTA_DATOS, REP_PODER_DATOS, PATRON_CUENTA_COBRO | Doc (ACTA, PODER, CUENTA_COBRO) y P | Axia REPSE |

### 3.13 Usuarios y datos sensibles

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| ¿Quién de Recursos Humanos puede ver datos sensibles (incapacidades, embarazo, expediente médico)? Al menos una persona | DATOS_SENSIBLES_ACCESO | P | PER, Firma, M8, NOM |
| Da de alta a tu equipo de Recursos Humanos (pantalla de usuarios) | Usuarios | — | Todas |

### 3.14 Otras líneas

- **Axia NOMs:** su sección es el cuestionario de aplicabilidad y los «Primeros pasos» de su tablero (corrida 1 de Axia NOMs, 3.6). Lo ya contestado aquí (centros, plantilla, puestos de pie, sindicato) llega precargado.
- **Axia Compliance** (27/12/2026; `axia-compliance/especificaciones/Catálogo de políticas por cliente.md`, 2.2). Ocho preguntas que deciden qué políticas le tocan a la Empresa. **Las que otra sección o línea ya contestó no se repiten:** se muestran contestadas, con «Cambiar», que lleva a la pantalla de origen.

  | Pregunta | Variable | ¿Ya la capturó otra sección o línea? |
  |---|---|---|
  | ¿Alguien trabaja días en casa? | DIAS_EN_CASA_EMPRESA | Sí (3.5) |
  | ¿Alguien está en teletrabajo? | TELETRABAJO_ACTIVO, por persona; NOM037_REQUIERE, por centro | Sí, del alta; se calcula |
  | ¿Asignas vehículos de la empresa? | VEHICULOS_ASIGNADOS | Sí (3.10) |
  | ¿Autorizas usar el vehículo propio para el trabajo? | COMPLIANCE_VH_PROPIO | No |
  | ¿Prestas servicios especializados? | REPSE_EMPRESA | Sí, de Axia RH |
  | ¿Tu personal viaja o le reembolsas gastos? | COMPLIANCE_VT_ACTIVA | No |
  | ¿Entran contratistas a tus centros? | CENTRO_RECIBE_CONTRATISTAS | Solo con Axia NOMs |
  | ¿Quieres una política de puertas abiertas? | COMPLIANCE_PA_ACTIVA | No; empieza en No |

  Al terminar se abre la pantalla del paquete (COMPLIANCE_PAQUETE): qué documentos le tocan, por qué, en qué etapa y su estado. El cuestionario del código de ética sigue en su propia pantalla.
- **Axia CYA:** agrega sus preguntas con esta misma forma.

### 3.15 «Antes de calcular tu PTU» (sección diferida, E13)

La abre el kit de PTU en el paso 4 del primer ejercicio con utilidad. No aparece en la entrevista inicial. En los ejercicios siguientes solo se repite la pregunta del salario sindicalizado.

| Pregunta | Dato | Origen | Para |
|---|---|---|---|
| ★ ¿Este puesto es el de director, administrador o gerente general de la empresa? ¿Por qué? Solo esos puestos no participan en el reparto de utilidades; los demás puestos de confianza sí participan, con un tope | PTU_EXCLUIDO | P | PTU |
| ¿Hay personas que trabajan en el hogar (trabajo doméstico)? | TRABAJO_HOGAR | P | PTU |
| Usaremos estos valores para calcular tu PTU | PTU_ISR_METODO, PTU_AVISO_RECORDATORIO_DIAS | S | PTU |
| Con SINDICATO = Sí: ¿Cuál fue el salario diario más alto entre tu personal sindicalizado en el ejercicio? (opción: «No hubo personas sindicalizadas»). Se pregunta cada año | SALARIO_SINDICALIZADO_MAX | P (por ejercicio) | PTU |

---

## 4. Candado por documento de Axia RH

Un documento de Axia RH no se genera hasta que los datos de su columna están confirmados y, si vienen de un documento, ese documento está Validado (especificación de usuarios, 18.7). Un dato «Por confirmar» o contestado «No estoy seguro» cuenta como faltante. Un documento «Vencido» bloquea solo en los casos de 2.2. Los datos con valor sugerido cuentan como confirmados cuando el cliente aceptó la pantalla de valores sugeridos. Los datos del alta de cada persona siguen las validaciones de cada módulo y no forman parte de este candado.

| Módulo | Datos de la entrevista que necesita | Documentos validados que necesita |
|---|---|---|
| Contratación (PAQ) | Empresa: tipo de persona, razón social, RFC, domicilio, actividad, competencia, representante y cargo (con persona física, sus datos). Centro de la persona: domicilio, registro patronal, zona de salario mínimo. Puesto: clasificación (y funciones de confianza), dirección o técnico, trabajo material, periodicidad, salario base, estructura del salario, nivel de acceso a la información, horario. Día de pago de su periodicidad. Sistema de registro (nombre, tipo, ubicación, biométrico y alterno). Correo de datos personales y plazos de candidatos. Con firma electrónica: plataforma de firma. Con intranet: su nombre y acuse, y si el correo registra la actividad (CORREO_AUDITORIA) y, con Sí, los meses de conservación. Con REPSE: folio, vigencia y actividades | CSF; PODER; IMSS del centro; REPSE si presta servicios especializados; CLIENTE_SE si la persona trabaja en un cliente |
| RIT | Empresa, centros (domicilio, estado, registro patronal), horarios, días de pago, sindicato, modo de vacaciones, lactario, periodo de prueba, días en casa, puestos (clasificación, de pie y asiento, riesgos), descanso de los puestos de pie, valores del reglamento | CSF; IMSS de cada centro; RIT_ANT si existe; SINDICATO si hay |
| Comisión Mixta del RIT (CMR) | Sindicato o forma de designación, número de representantes y suplentes, lugares de publicación | SINDICATO si hay |
| PTU | Tipo de persona, razón social, RFC, competencia, centros, sindicato (nombre y representante), forma de designación, plantilla con tipo de relación, contador confirmado. La sección «Antes de calcular tu PTU» (3.15) solo condiciona el cálculo y D-08 B; no detiene D-01 a D-07 ni D-13 | CSF; IMSS de cada centro; SINDICATO si hay |
| Terminación (M4) | Empresa, representante y cargo, centro de la persona, prima vacacional, aguinaldo, nivel de acceso a la información del puesto, contador confirmado | CSF; PODER |
| Modificación (M5) | Representante y cargo, mes de actualización anual, zona de salario mínimo del centro, salario base del puesto | PODER |
| Validación de pagos (M6) | Fecha de pago del aguinaldo, valores de pagos, contador confirmado | — |
| Fonacot (M8) | Afiliación al Fonacot (y sus datos), Fonacot por centro | FONACOT si está afiliada o en trámite |
| Análisis de jornada (M9) | Modo de prenómina, checador (su mapeo se arma en el módulo 9), inicio de semana, registro de comida, zona horaria del centro, horarios | — |
| Permisos y licencias (PER) | Competencia, lactario, cadena de autorización, catálogo de permisos, lista de datos sensibles | — |
| Vacaciones y aguinaldo (VAC) | Modo de programación (y mes), aguinaldo, cadena de autorización, contador confirmado | — |
| Firma electrónica | Plataforma de firma; firmantes de RH si algún documento lo pide; certificado del representante si firma con e.firma; zona horaria del centro | EFIRMA_REP si el representante firma con e.firma |

---

## 5. Preguntas con efecto jurídico (★)

Revisadas por Axia RH el 06/12/2026 (`axia-rh/revision-entrevista-inicial.md`); esta versión trae su redacción. Cualquier cambio futuro a una pregunta ★ se envía a Axia RH antes de aplicarlo.

---

## 6. Pantallas

- **Inicio:** barra de avance por sección, con el semáforo (reglas generales, 3): Por contestar (ámbar), En validación (azul), Completa (verde), No aplica y Todavía no aplica (gris). Botón «Continuar donde me quedé».
- **Documentos:** lista de documentos pedidos con su estado; cada uno se puede subir, ver y sustituir. Un documento Observado muestra el comentario de Consultoría y el botón «Sustituir».
- **Confirmación de datos extraídos:** cada dato con su valor, el documento de donde salió (con vista del documento) y «Correcto» o «Corregir». Lo corregido queda marcado para que Consultoría lo revise al validar el documento.
- **Valores sugeridos:** una tabla por sección con el valor y un botón «Cambiar»; abajo, «Confirmar estos valores».
- **Pendientes de Consultoría:** cada documento por validar en su bandeja, con fecha límite (usuarios, 17).
- **«Revisa lo que capturó tu consultor»:** lista de datos y documentos «Por confirmar», con «Confirmar» o «Corregir» en cada uno (E1).
- **Lista de revisión de Consultoría:** el documento a un lado y los puntos de su tipo al otro (2.1).
- **Poder del representante:** botón «Este poder fue revocado», solo para el Administrador, con confirmación y aviso de lo que se bloquea.
- **Cierre de sección:** leyenda y botón «Confirmar» (1, regla 11).
- **Al terminar:** resumen de lo que ya se puede generar por línea y lo que falta, con botón a cada pendiente.

---

## 7. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| ENTREVISTA_AVANCE | Sistema, por empresa y sección | Por contestar · En validación · Completa · No aplica · Todavía no aplica (secciones diferidas) | Se calcula con las respuestas, los estados de los documentos y ENTREVISTA_CONFIRMACION | Barra de avance, «Primeros pasos» de cada línea |
| DOC_EMPRESA_TIPO | Catálogo de la plataforma | Las claves de la sección 2, con su nombre en pantalla, cuándo se pide, qué variables respalda, forma de validación (Consultoría · Automática · Sin validación), lista de revisión y regla de vigencia o antigüedad máxima | Lo mantiene Administración AEXIS con versión | Lista de documentos de la entrevista y candado (4) |
| DATO_ORIGEN | Sistema, por variable de empresa, catálogo u organigrama | Documento (con su tipo y estado) · Respuesta · Valor sugerido confirmado · Calculada; quién lo capturó, quién confirmó y fecha; «Por confirmar» si lo capturó Consultoría | Solo el Administrador de la Empresa confirma lo que capturó Consultoría | Candado (4) y bitácora |
| DOC_EMPRESA_ESTADO | Sistema, por documento | Cargado · Validado · Observado · Vencido · Sustituido, con comentario, quién y fecha | Vencido por DOC_EMPRESA_VIGENCIA o por revocación marcada por el Administrador; Sustituido al validarse el nuevo | Candado y semáforo |
| DOC_EMPRESA_VIGENCIA (21/12/2026) | Sistema, por documento | Fecha | Solo en tipos con regla de vigencia o antigüedad máxima | Avisos previos y paso a Vencido (2.2) |
| DOC_EMPRESA_REVISION (21/12/2026) | Sistema, por documento | Puntos marcados, versión de la lista, quién y fecha | Todos cumplidos para «Validado»; uno no cumplido lleva a «Observado» | Prueba de diligencia de la validación (2.1) |
| CONSULTORIA_VALIDACION_DIAS (21/12/2026) | Configuración de la plataforma | Entero, días hábiles; 3 | > 0; valor comercial | Fecha límite del pendiente y escalamiento a Administración AEXIS |
| ENTREVISTA_CONFIRMACION (21/12/2026) | Sistema, por empresa y sección | Quién confirmó, fecha y hora, versión de la leyenda y resumen de respuestas | Obligatoria para «Completa» | ENTREVISTA_AVANCE; prueba de la confirmación del cliente |

Se registran en el diccionario único, sección 11 (v1.10; las del 21/12/2026, v1.30; SALARIO_SINDICALIZADO_MAX, v1.32, sección 6).

Cambian de momento, no de nombre, nivel ni validación: PTU_EXCLUIDO, TRABAJO_HOGAR, PTU_ISR_METODO y PTU_AVISO_RECORDATORIO_DIAS (3.15) y CHECADOR_MAPEO (módulo 9).

---

## 8. Pendientes

- Preguntas de Axia CYA. Las de Axia Compliance ya están (3.14, 27/12/2026).
- Formato propio de plantilla (columnas) común con Axia NOMs: lo fija el mecanismo de carga que ya existe en Axia NOMs.
