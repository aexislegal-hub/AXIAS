# Base común de la familia Axia

Generado automáticamente a partir de `axia-rh/registro-de-decisiones.md` (versión del 5 de diciembre de 2026 (encargos de Axia Plataforma y de Axia NOMs: entrega de documentos por puesta a disposición, quién captura la configuración y el organigrama, variables de la plataforma; decisiones del usuario sobre la negativa a firmar y el sindicato por centro; corrida 3). Antes, 3 de diciembre de 2026 (disposiciones de bipedestación, DOF 03/12/2026: art. 54 y Anexo D del RIT, variables de puesto y de centro; ficha de cumplimiento en Axia NOMs; primera corrida de los módulos 6 a 11: menú, carga de CFDI, expediente completo y calendario, 4.15). Antes, 2 de diciembre de 2026 (proyecto Axia Plataforma: usuarios y perfiles, firma electrónica y reglas generales de pantallas y documentos salen de Axia RH). Antes, 1 de diciembre de 2026 (retroalimentación de la prueba del software: trabajadores REPSE con centro de adscripción y lugar de prestación, vista previa y «Descargar todos», módulo 5 sin «Origen»; kit de PTU rev. 97 y especificación v1.3; módulo 5 v1.3; AUTORIDAD_INSPECCION eliminada). Antes, 30 de noviembre de 2026 (encargos de Axia NOMs)). **No se edita a mano**: cualquier cambio se hace en el registro de Axia RH y Cerebro vuelve a generar este archivo.

Contiene la arquitectura del sistema (niveles de captura y atributos de puesto) y las convenciones de redacción que comparten todos los productos Axia. Un proyecto distinto de Axia RH que necesite una variable nueva de empresa, organigrama o alta la pide como encargo a Cerebro.

---

## 2. Arquitectura del sistema

Cada dato se captura una sola vez, en el nivel que le corresponde.

| Nivel | Quién lo captura | Qué contiene |
|---|---|---|
| 1. Configuración de la empresa | Consultoría y el Administrador de la Empresa; RH la consulta (05/12/2026, decisiones 22 y 45 de Axia Plataforma: desde la entrevista inicial o sus pantallas) | (31/10/2026) PERFIL_MODALIDAD (Perfil de puesto / Lista de actividades), como valor por omisión; (13/11/2026) se elige en el alta. Datos generales, representante, centros de trabajo con domicilio completo, folio, vigencia y actividades REPSE registradas (cada una con su número y descripción), forma de pago, día de pago semanal, dominio de correo institucional, prestaciones extralegales por puesto (PRESTACIONES_EXTRA), apoyo de gastos y medios de contacto de teletrabajo, sistema de registro de jornada y si usa geolocalización, apoyo para los gastos del domicilio en la modalidad híbrida (HIBRIDO_APOYO_MODO y HIBRIDO_APOYO_MONTO), días de aviso de cambios al perfil de puesto (PERFIL_AVISO_DIAS), correo para asuntos de datos personales (AVISO_CORREO_DATOS), catálogo de propiedad intelectual (PI_CATALOGO), pena del convenio de confidencialidad (CONV_PENA y sus datos), parámetros del RIT (tolerancias, permisos, plazos, conservación, reincidencia) y datos colectivos (sindicato, número de personas trabajadoras, turnos) |
| 2. Organigrama | Consultoría, el Administrador de la Empresa y RH, con versión y bitácora; un cambio en un atributo legal del puesto alerta a Consultoría (05/12/2026, decisiones 22 y 45 de Axia Plataforma) | (31/10/2026) ACTIVIDADES_PRINCIPALES (de 5 a 10; obligatoria con Lista de actividades). Puestos con sus atributos legales, condiciones de trabajo, perfil de puesto versionado y, por puesto, sistemas y plataformas (PUESTO_SISTEMAS), información confidencial a la que accede (PUESTO_INFO_CATEGORIAS) y propiedad intelectual a la que accede (PUESTO_PI) |
| 3. Alta de la persona trabajadora | RH del cliente | Datos personales, puesto, centro de trabajo, ámbito geográfico, fecha de inicio, modalidad de inicio, salario, días en casa, trabajador REPSE y lugar de trabajo REPSE (Empresa o Cliente), origen de la modalidad híbrida (HIBRIDO_ORIGEN), equipo (tabla EQUIPO_DESCRIPCION: descripción, marca y modelo, serie, estado), beneficiarios, descuento, firma |

Regla general: las condiciones de trabajo vienen preestablecidas por la empresa y el puesto. A RH no se le pregunta nada que pueda definirse en los niveles 1 o 2.

(26/10/2026) Los eventos (baja, permisos y licencias, contratos y vencimientos, PTU, vacaciones y aguinaldo) ya tienen su propia pantalla en el software, separada del alta. Con eso queda cubierta la necesidad del cuarto nivel: cada evento captura sus datos en su pantalla y toma los de los niveles 1 a 3.

(26/10/2026) El software ya tiene un catálogo de horarios o turnos. El Anexo B del RIT y la cláusula de jornada deben generarse desde ese catálogo, sin capturar el horario dos veces.

(26/10/2026, aprobada) **Cambios al catálogo con personas ya contratadas.** Cuando cambia el perfil de puesto, el sistema genera una alerta y una nueva versión para firma de quienes ya firmaron la anterior, con el aviso de PERFIL_AVISO_DIAS días de la cláusula 1.4. (26/10/2026, aprobada) La misma lógica se extiende a jornada, salario y prestaciones del puesto: el cambio aplica de inmediato a las altas nuevas y, para las personas ya contratadas, genera el comunicado o el convenio que corresponda según la matriz del módulo 5; nunca cambia en silencio sus condiciones.

(15/11/2026, módulo 5) **Versión de condiciones por persona.** El catálogo del organigrama se versiona (PUESTO_VERSION, PERFIL_VERSION, JORNADA_VERSION, PRESTACIONES_VERSION). Cada persona queda ligada a la versión que firmó o se le comunicó y a su salario. Un cambio del catálogo aplica de inmediato a las altas nuevas; las personas vigentes pasan a la versión nueva al firmar MOD-1 o al surtir efectos MOD-2; si no firman, conservan la versión anterior sin plazo. Todos los módulos leen la versión de la persona. Concreta la regla del 26/10 de que el catálogo nunca cambia en silencio las condiciones de quien ya está contratado.

(15/11/2026) Variables nuevas de empresa: ACTUALIZACION_ANUAL_MES (mes fijo de la actualización anual de datos, coincidente con la revisión de perfiles); afiliación a Fonacot (FONACOT_AFILIACION_ESTADO sin valor por omisión, FONACOT_NUM_CLIENTE, FONACOT_AFILIACION_FECHA, FONACOT_CONVENIO_ARCHIVO, FONACOT_CONVENIO_VERSION, FONACOT_RESPONSABLE, FONACOT_SOLICITUD_FECHA, FONACOT_NO_PROCEDENTE_MOTIVO, FONACOT_AFILIACION_ALERTA_DIAS 30, FONACOT_REINTENTO_MESES 12, FONACOT_AVISO_PERSONA Sí); pagos (PAGO_TOLERANCIA 1.00, PAGO_EVIDENCIA_DIAS 5, PAGO_ALERTAS_AGUINALDO 10 y 3 hábiles, PAGO_ALERTAS_PTU 15 y 5 hábiles, PAGO_CONSERVACION_ANIOS 5); vacaciones (VAC_ANIO_PROGRAMACION, VAC_PERIODOS_SOLICITUD, VAC_BLOQUEOS, VAC_CUPOS, VAC_NOTIFICACION_CANALES). Catálogo de centros: CENTRO_FONACOT (sin valor por omisión). Alta: FONACOT_CREDITO. TELE_AVISO_DIAS sigue siendo variable de empresa (la usan los módulos T y H del contrato y MOD-2; el RIT ya no la imprime). Tablas globales nuevas con la mecánica de aprobación de parámetros: FONACOT_PLAZOS, FONACOT_CALENDARIO y PAGO_CLAVES_SAT.

(15 y 17/11/2026, paquete de contratación) Empresa: CORREO_AUDITORIA (No por omisión) y CORREO_RETENCION_MESES (24 por omisión; obligatoria con CORREO_AUDITORIA = Sí). Catálogo de jornadas: DESCANSO_SEMANAL Fijo o Rotativo; con Rotativo, DIAS_TRABAJO_SEMANA (1 a 6, por omisión 6) y DESCANSO_AVISO (Ninguna · Semana · Mes), sin tabla de días; JORNADA_TIPO calculada con los horarios (nunca «Rotativa»); HORAS_SEMANA calculada. Alta: SALARIO_PERSONA con precarga del puesto, PERFIL_MODALIDAD y ACTIVIDADES_PRINCIPALES (precarga del puesto), valor de reposición en EQUIPO_DESCRIPCION, INFONAVIT_DESCUENTO_TIPO, INFONAVIT_DESCUENTO_VALOR y FONACOT_DESCUENTO_MONTO (opcionales), contacto de emergencia en tres campos y TELE_DOMICILIO_IGUAL. Eliminadas: PUEDE_SALIR, TELE_APTO, SALARIO, SALARIO_LETRA y CENTAVOS.

(21/11/2026, confirmado por el usuario desde el kit de PTU; ajustada por la decisión P2) Empresa: **AUTORIDAD_INSPECCION** (solo el nombre de la autoridad de inspección; sin valor por omisión). El ámbito federal o local sale únicamente de COMPETENCIA. La usan D-03 (art. 8 de los estatutos de la Comisión de PTU) e INC-1. Falta darla de alta en la pantalla de la empresa (mapa, hallazgo 11). (01/12/2026, decisiones del usuario en el kit de PTU y en Cerebro) **Eliminada.** D-03 del kit de PTU remite al «Inspector del Trabajo competente» e INC-1 a «la Inspección del Trabajo competente», con texto fijo, porque la autoridad varía por rama y por estado del centro; el campo sale de la pantalla de la empresa.

(21/11/2026) **Diccionario único de variables v1.0** («AXIARH - Diccionario único de variables»; en GitHub, `base-comun/diccionario-variables.md`): nombre canónico, nivel, tipo y validación de las variables de empresa (con sus catálogos), organigrama y alta, tablas globales y tabla de equivalencias entre módulos. Las especificaciones no se renombran: el motor de plantillas resuelve los alias al nombre canónico. (21/11/2026) **v1.1** con las decisiones P1 a P10 del usuario (párrafo siguiente).

(21/11/2026, decisiones del usuario P1 a P10 del diccionario único; aplicadas por Cerebro directamente en las especificaciones, sin encargos)
- **P1. Registro patronal por centro.** CENTRO_REGISTRO_PATRONAL es la fuente única. PATRON_REG_PATRONAL (carátula del contrato) pasa a derivada: el registro del centro de la persona (CT_DOMICILIO); con REPSE_LUGAR_TIPO = Cliente, el que la Empresa asigna a la instalación en el catálogo de clientes REPSE (CLIENTE_INSTALACION_REG_PATRONAL, nueva). (01/12/2026, decisión del usuario) Ajustada: con REPSE_LUGAR_TIPO = Cliente la persona conserva su centro de adscripción (CT_DOMICILIO) y el registro patronal sale de él; CLIENTE_INSTALACION_REG_PATRONAL se sustituye por CLIENTE_INSTALACION_CENTRO (ver 4.1, módulo R).
- **P2. Ámbito federal o local.** Solo en COMPETENCIA; AUTORIDAD_INSPECCION guarda solo el nombre de la autoridad. (01/12/2026) AUTORIDAD_INSPECCION eliminada (párrafo anterior).
- **P3. Zona de salario mínimo.** CENTRO_ZONA_SM (catálogo de centros) y CLIENTE_INSTALACION_ZONA_SM (instalaciones del cliente), General · Zona Libre de la Frontera Norte, obligatorias y sin valor por omisión. SALARIO_PERSONA se valida con la zona del lugar donde trabaja la persona.
- **P4.** El salario base del puesto se llama PUESTO_SALARIO_BASE (organigrama); precarga SALARIO_PERSONA.
- **P5. Propiedad intelectual.** La cláusula décima quinta del contrato se imprime con PI_ACTIVAR = Sí **y** PUESTO_PI con filas. Cerebro ajustó el marcador en el texto del contrato el 22/11/2026 («AEXIS - Paquete de contratación - VERSIÓN FINAL.txt», proyecto y GitHub).
- **P6. MOD_PRUEBA** es pregunta de la configuración de la empresa («¿La Empresa usa periodo de prueba o capacitación inicial?»), sin valor por omisión, con alerta si un alta elige PRUEBA_OPCION ≠ No aplica y la empresa dijo No; cambiarla con el RIT depositado activa la alerta de depósito.
- **P7. REPSE.** REPSE_EMPRESA es calculada (folio y vigencia); REPSE_APLICA («¿Es trabajador REPSE?») va en el alta y solo aparece con REPSE_EMPRESA = Sí.
- **P8.** PORTAL_DESCARGA se captura una vez en la empresa, prellenado con la intranet.
- **P9.** PERIODICIDAD es atributo del puesto (Semanal · Quincenal), con bloqueo de Quincenal si TRABAJO_MATERIAL = Sí; no es derivada.
- **P10.** TRAB_EDAD y TRAB_SEXO se toman de la CURP; editables solo si la CURP no permite derivarlas.
- Además, INC-1 (permisos) usa SALARIO_PERSONA en lugar de SALARIO_DIARIO.
- Dónde quedó aplicado: diccionario único v1.1; «Paquete de contratación — Variables y dependencias» (nota de Cerebro; copia en GitHub, `axia-rh/especificaciones/paquete-de-contratacion-variables.md`); notas de Cerebro en las especificaciones de firma electrónica v1.5 (PORTAL_DESCARGA en la empresa), kit de PTU v1.2, permisos y licencias v1.9 y RIT v1.7. Las conversaciones de esos documentos no deben revertirlos: al emitir su siguiente versión, los incorporan.

(21/11/2026, decisión del usuario) **Forma de coordinación.** Cuando una decisión tomada en Cerebro cambia otro documento, Cerebro aplica el cambio directamente en la especificación (proyecto y GitHub), con una nota de Cerebro, en lugar de generar un encargo. Solo se generan encargos cuando el cambio exige redactar texto nuevo del modelo maestro que Cerebro no tiene a la vista.

(17/11/2026, encargos de Axia NOMs) Atributo de puesto PUESTO_TIPO_NOM035 (Operativo / Supervisor / Profesional o técnico / Gerente) en el organigrama. Datos del nivel 3 capturados por la persona trabajadora y guardados en su expediente: TRAB_ESTADO_CIVIL, TRAB_ESCOLARIDAD y TRAB_EXPERIENCIA_LABORAL (precarga en la siguiente captura). El nombre del centro es CENTRO_NOMBRE, del catálogo único de centros (sustituye a CENTRO_TRABAJO_NOMBRE; CENTRO_TRABAJO y PERSONA_CENTRO se unifican en el diccionario).

(17/11/2026, encargo de Axia NOMs) **Configuración propia por línea.** Cada línea Axia puede tener una configuración propia, por empresa y por centro, ligada a la empresa y a los centros de Axia RH, para los datos que solo usa esa línea (en Axia NOMs: responsables, perfil de seguridad y salud del centro y parámetros de cada NOM). No duplica datos de Axia RH: lo que use otra línea o se capture en el organigrama o el alta se sigue pidiendo por encargo.

(30/11/2026, encargos de Axia NOMs) **Historial de centro y plantilla por centro.**
- PERSONA_CENTRO_HISTORIAL (calculada): por persona, cada alta, cambio de centro, reasignación REPSE, reasignación temporal y baja, con fecha de efectos, centro de adscripción y lugar de prestación (instalación del cliente REPSE, si aplica) de origen y de destino, tipo (Alta · Cambio · Reasignación temporal · Baja) y documento de origen (alta, MOD-1, MOD-2, MOD-4, MOD-5 o baja del módulo 4). La alimentan el alta, el módulo 5 (en la fecha en que el evento queda Vigente) y el módulo 4 (BAJA_FECHA). La leen todas las líneas; Axia NOMs, para recalcular sus tramos y avisar al responsable cuando un centro cambia de tramo.
- PLANTILLA_NUM (empresa) y CENTRO_PLANTILLA_NUM (nueva; por centro del catálogo y por instalación del cliente REPSE) se calculan del alta y no se capturan. Son funciones por fecha de corte: cuentan a las personas con relación de trabajo vigente a esa fecha (FECHA_INICIO igual o anterior y sin BAJA_FECHA anterior), incluidas las suspendidas, en su centro titular según PERSONA_CENTRO_HISTORIAL (la reasignación temporal no cambia el centro del conteo). Si una NOM exige otro criterio de conteo, Axia NOMs lo pide por encargo.

(30/11/2026, decisión del usuario; encargo de Axia NOMs, C8 de su mapa) **Empresas sin Axia RH y acceso por producto contratado.** (02/12/2026) El acceso por producto contratado lo decide desde esta fecha Axia Plataforma; la carga de datos sin Axia RH sigue aquí.
- Una empresa puede existir en la plataforma sin haber contratado Axia RH. Sus niveles de empresa, centros y personas pueden llenarse en parte con la carga de plantilla de Axia NOMs (nómina, cédula del SUA o formato propio), en las mismas tablas y con los nombres del diccionario único. Solo se llenan los campos que trae la carga o que exigen las NOMs contratadas; la obligatoriedad de los demás campos del diccionario aplica cuando se genera un documento de Axia RH.
- Cada pantalla, módulo y documento pertenece a una línea y solo se muestra si el cliente la contrató. Un cliente sin Axia RH no ve ni genera nada de Axia RH.
- Si después contrata Axia RH, sus datos se completan sin recaptura: el alta pide solo lo que falta.
- Variable nueva de empresa: CLIENTE_AVISO_PROPIO (Sí/No, sin valor por omisión): si el cliente tiene aviso de privacidad propio para personas trabajadoras. Por ahora la usa solo Axia NOMs; no cambia la generación del aviso de privacidad del paquete de contratación.

(26/10/2026) La comisión de seguridad e higiene y su alerta salen de Axia RH por ahora.

(05/12/2026, encargos de Axia Plataforma y de Axia NOMs; diccionario v1.7)
- Las variables de configuración de la plataforma (usuarios, líneas, contador, puesta a disposición de documentos, acceso pericial) las decide Axia Plataforma y están registradas en la sección 11 del diccionario. DATOS_SENSIBLES_ACCESO es la lista de **usuarios de la Empresa** autorizados; Administración AEXIS y Consultoría acceden por su perfil (sustituye «consultoría, solo si la Empresa la incluye» de 4.9 y 4.11).
- **El contador es un contacto externo sin usuario** (CONTADOR_NOMBRE, CONTADOR_CORREO): aprueba u observa por botones en el correo, y su aprobación vale para una versión del cálculo. Afecta CALCULO_VALIDADO (módulo 4), PTU_CALCULO_VALIDADO (PTU), AGUINALDO_VALIDADO (vacaciones y aguinaldo) y la bandeja de observadas del módulo 6, que hoy suponen un usuario del contador: se armonizan en la siguiente versión de cada especificación (encargo en el mapa).
- **Nadie tramita lo suyo:** ningún usuario de la Empresa genera su propia contratación ni modifica sus propias condiciones (USUARIO_CURP frente a TRAB_CURP, aunque el alta no exista). Notas de Cerebro en el paquete y en el módulo 5.
- (05/12/2026, decisión del usuario) **El sindicato por centro es solo de la NOM-019:** lo captura y lo nombra Axia NOMs en su módulo de NOM-019, con precarga del sindicato de la empresa; Axia RH no lo lee y sus documentos colectivos (RIT, CMR, PTU) siguen usando SINDICATO y SINDICATO_NOMBRE de la empresa. Diccionario v1.8, 2.1.
- (05/12/2026, encargo de Axia Plataforma) AEXIS_MEMBRETE, DOC_MEMBRETE y DOC_MEMBRETE_VERSION registradas en el diccionario (v1.8, sección 11); en Axia RH, DOC_MEMBRETE nunca es AEXIS (decisión del 26/10/2026); es Empresa solo con el nivel de servicio que incluye el logo del cliente, y en otro caso Ninguno.
- Nuevas de Axia NOMs: EMPRESA_MEMBRETE (en documentos de Axia RH solo con el nivel de servicio con logo, decisión 18); CENTRO_FECHA_INICIO_OPERACIONES y CENTRO_NUM_TURNOS; PERSONA_CLASIFICACION_HISTORIAL (cambio de base a confianza o al revés, con fecha); RT_RESULTADO al cerrar C2 (nota de Cerebro en permisos). TRAB_EMAIL es siempre obligatoria, JORNADA_ID sale del puesto y TRAB_TELEFONO es obligatorio para quien integre una comisión.

(26/10/2026, aprobada) **Catálogo de clientes REPSE** en la configuración de la empresa: razón social, RFC, domicilio de cada instalación, fecha y número del contrato de servicios y actividad REPSE que se presta. Se elimina el centro genérico «Instalaciones del beneficiario». Con REPSE = Sí y lugar Cliente, el centro de trabajo se elige de las instalaciones del catálogo, su domicilio se imprime en el contrato y se genera el oficio de asignación; cada reasignación es un nuevo oficio desde el módulo de modificaciones. El catálogo sirve también como expediente por cliente.

### Atributos de cada puesto (organigrama)

| Atributo | Valores | Efecto |
|---|---|---|
| Clasificación | Base / Confianza | Contrato, RIT y elegibilidad como representante obrero en las comisiones |
| Puesto de dirección o administración, o técnico o profesional especializado | Sí / No | 180 días de prueba o 6 meses de capacitación. Es independiente de la clasificación base/confianza |
| Trabajo material | Sí / No | Solo pago semanal |
| (26/10/2026, aprobada) Periodicidad de pago | Semanal / Quincenal | Se define en el perfil de puestos, no en el alta; en trabajo material solo semanal. El RIT lista las periodicidades que usa la empresa |
| (26/10/2026, aprobada; **modificada el 15/11/2026**) Salario | Salario base del puesto y, por persona, SALARIO_PERSONA (igual o mayor) | El puesto fija el salario base. Desde el 15/11/2026 (módulo 5, decisión del usuario) cada persona puede tener SALARIO_PERSONA, sin exigir motivo objetivo; solo se valida el salario mínimo de la zona. Una cifra menor que la vigente solo por convenio (MOD-1). Nómina, vacaciones, aguinaldo, PTU y finiquito leen el salario de la persona |
| Nivel de acceso a la información | General / Calificado | Calificado activa el convenio de confidencialidad |
| Jornada, horario, días laborables, descanso (fijo o rotativo) | — | Cláusula de jornada |
| Tiempo de comida | — | Cláusula de jornada. (17/11/2026, decisión del usuario) Ya no se pregunta si la persona puede salir del centro durante el descanso (PUEDE_SALIR eliminada) |
| ~~Teletrabajo permitido~~ | — | (13/11/2026) Eliminado con TELE_APTO: las casillas de días en casa se muestran en el alta |
| Propiedad intelectual | Sí / No | Cláusula de obras e invenciones |
| Prestaciones extralegales (PRESTACIONES_EXTRA) | Las configuradas | Cláusula de prestaciones superiores si no está vacía |
| Perfil de puesto | Clave, versión, fecha | Anexo del contrato; cada edición crea una versión nueva |
| (26/10/2026) Sistemas, plataformas y repositorios (PUESTO_SISTEMAS) | Tabla: sistema, tipo de acceso, información | Perfil (apartado 4), inventario de la carta responsiva y Anexo A del convenio |
| (26/10/2026) Información confidencial a la que accede (PUESTO_INFO_CATEGORIAS) | Texto | Perfil (apartado 4) y Anexo A del convenio |
| (26/10/2026) Propiedad intelectual a la que accede (PUESTO_PI) | Selección de PI_CATALOGO | Anexo A del convenio |
| (26/10/2026, propuesto por el RIT) Puesto crítico para la seguridad (PUESTOS_CRITICOS_SEGURIDAD) | Sí / No | Pruebas de alcohol y drogas y retiro de funciones (RIT, art. 60) |
| (26/10/2026, propuesto por el RIT) Área con riesgo para embarazo o lactancia | Sí / No | RIT, art. 65 |
| (26/10/2026, propuesto por el RIT) Área vedada a menores | Sí / No | RIT, art. 67 |
| (03/12/2026, aprobado por el usuario) Trabajo de pie (PUESTO_BIPEDESTACION) y asiento en el puesto (PUESTO_ASIENTO_EN_PUESTO) | No · Estática · Dinámica / Sí / No | Art. 54 y Anexo D del RIT; con asiento en el puesto no aplican los descansos periódicos |
| (02/11/2026) Excluido de PTU (PTU_EXCLUIDO) | Sí / No | Exclusión de directores, administradores y gerentes generales (art. 127, fr. I) en D-08 B; independiente del atributo de dirección del periodo de prueba |
| (12/11/2026) Jefatura inmediata (PERSONA_JEFATURA, ya usada en el RIT) | Puesto del organigrama | Primer paso de la cadena de autorización de permisos; sustituye a JEFE_INMEDIATO |
| (12/11/2026) Dirección del área (DIRECTOR_AREA, nueva) | Puesto del organigrama, opcional | Último paso de la cadena de autorización, si existe |

---

---

## 3. Convenciones de redacción

- Términos definidos: «la Empresa» (también para persona física con actividad empresarial; nunca «el patrón») y «la Persona Trabajadora».
- (26/10/2026) La normalización a «la Empresa» y «la Persona Trabajadora» ya se aplicó al contrato maestro y a la biblioteca de módulos. Quedan sin cambio las excepciones deliberadas: el bloque de firmas («LA PERSONA TRABAJADORA / LA EMPRESA»), la definición de la Empresa como quien «tiene el carácter de patrón», los términos que cita la ley, y «la empresa» en minúscula en las notas de diseño que se refieren al cliente del sistema. Falta normalizar el RIT, la comisión mixta de capacitación y el kit de PTU (ver el mapa).
- (26/10/2026, aprobada) Variables con nombre en MAYÚSCULAS_CON_GUION_BAJO y, dentro del texto, entre llaves dobles: {{REGISTRO_GEOLOC}}. Condiciones siempre [SI condición] … [FIN SI]; no se usan ⟦SI⟧, [[SI]] ni «Opcional —».
- (26/10/2026, aprobada) «la Empresa» en todos los documentos, salvo citas legales y denominaciones legales de las comisiones. En instrumentos colectivos se usa «las personas trabajadoras» en plural y minúscula; «la Persona Trabajadora» queda para los documentos individuales.
- Texto condicional: [SI condición] … [FIN SI]; las marcas nunca se imprimen.
- Modelos genéricos, sin referencias a giros. Los giros se tratarán como módulos (prioridad: REPSE, comisionistas y teletrabajo; después hotelería con propinas).
- El texto no fija cifras que cambian por reforma (jornada máxima); remite a la ley y el sistema valida.
- Lo operativo (reglas del registro de jornada, aclaraciones, tiempo extra) va en el RIT, no en el contrato.
- La versión en texto plano para programación se genera solo cuando el modelo maestro esté terminado.
- (13/11/2026, decisión del usuario) **Arial en todos los documentos de todos los módulos** (12 puntos en el cuerpo; títulos en negrita del mismo tamaño o uno mayor; papel carta). Única excepción: el ajuste del recibo de finiquito para que quepa en una hoja.
- (02/12/2026) La generación del PDF y las reglas de documentos de todo el sistema las decide desde esta fecha Axia Plataforma (`axia-plataforma/registro-de-decisiones.md`); las convenciones de redacción de esta sección siguen en Axia RH.
- (22/11/2026, decisión del usuario; sustituye la del 13/11/2026) **El PDF se genera con la impresión del navegador**, en todos los módulos, como lo decidió, programó y probó el programador. Lo que digan las especificaciones sobre generar el PDF en el servidor (RIT 0 «Impresión», permisos 0, módulo 5, vacaciones y aguinaldo, kit de PTU) queda sustituido por esta regla; el resultado debe seguir saliendo sin encabezado ni pie del navegador (fecha, título, URL o número de página).
- (23/12/2026, decisión del usuario; DR-1 de Axia Compliance) **Diagrama y documentos de referencia, en toda la familia.** Los documentos generales llevan al final una tabla de documentos de referencia; el diagrama, solo los que describen un procedimiento.
  - **Formato único:** `axia-compliance/modelos/Carátula de las políticas.md`, sección 4. Los dos anexos dicen que rige el texto; actualizar la lista no modifica el documento.
  - **No los llevan:** contratos y documentos individuales, formatos, actas (con sus estatutos o bases), constancias, avisos ni formatos oficiales.
  - **Cuándo:** en la siguiente versión de cada documento, con la revisión del usuario; no reabre lo ya aprobado.
  - Es buena práctica, no obligación legal. Ningún documento cita normas ISO mientras no se haya cotejado con ellas.
- (12/11/2026) Las cifras legales que cambian (UMA, tarifas del ISR, subsidio, salarios mínimos, cuotas del IMSS, exenciones, duraciones de permisos y vacaciones) viven en tablas globales con fecha de vigencia que administra AEXIS; se activan solo con aprobación humana y un monitor de fuentes oficiales alerta al administrador (módulo 4, 5.3). Ningún texto ni código las fija.

---
