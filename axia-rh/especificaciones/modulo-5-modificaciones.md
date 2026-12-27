# AXIA RH — MÓDULO 5: MODIFICACIÓN DE CONDICIONES DE TRABAJO

Especificación para programación · Versión 1.9 · 27/12/2026 (incidente grave en los días en casa y tareas al terminarlos; sin cambio de textos; en la 1.8, del 23/12/2026, pregunta de consulta al cambiar la jornada de varias personas de un área; sin cambio de textos; en la 1.7, del 22/12/2026, el acuerdo de horario flexible pasa a COMP-TS; sin cambio de textos; sobre la 1.6 del 21/12/2026)
Fuente: modelo maestro del módulo 5 (Claude Doc, rev. 89, 19/12/2026: secciones 10 a 12), «Corte - Módulo 5» (19/12/2026, decisiones 30 a 34) y registro de decisiones 4.12 (19/12/2026); sobre la v1.3, cuya fuente fue: «AXIARH - Módulo 5 - Textos y reglas (borrador)», tercera versión, «Corte - Módulo 5» (01/12/2026), encargos del mapa del PMV del 18/11/2026, registro de decisiones del 01/12/2026 (decisiones P1 a P10 del diccionario único, impresión del navegador, encargos de Axia NOMs y retroalimentación de la primera corrida) y especificación v1.2 del 30/11/2026. El usuario dio por terminado el modelo maestro el 15/11/2026; sus aprobaciones siguen siendo provisionales hasta la revisión final.

**Aprobación final del usuario: 21/12/2026.** Comprende todo el documento, incluidas las notas y los cambios que dicen «aprobación provisional».

> **Nota de Cerebro (01/12/2026).** Hubo dos versiones 1.2: la de la conversación del módulo 5 en el proyecto (30/11/2026, revisión del registro) y la que Cerebro publicó en GitHub el 01/12/2026 sobre la 1.1, con la retroalimentación de la primera corrida (sin «Origen», trabajadores REPSE con centro de adscripción y lugar de prestación, vista previa y «Descargar todos»). Esta v1.3 une las dos y sustituye a ambas. Cerebro hizo además los ajustes que exige el modelo de centro de adscripción del 01/12/2026: `CLIENTE_INSTALACION_CENTRO` sustituye a `CLIENTE_INSTALACION_REG_PATRONAL`; el paso de la Empresa a un cliente se documenta solo con MOD-4, porque el centro de adscripción no cambia; el regreso de un cliente al domicilio de la Empresa usa una variante del apartado «Centro de trabajo» de MOD-2 (`MOD_CAMBIA_ADSCRIPCION`); y la alerta de registro patronal solo se dispara cuando cambia el centro de adscripción. El usuario los aprobó el 01/12/2026; deben pasar al maestro en su siguiente versión.


> **Nota de Cerebro (05/12/2026, encargo de Axia Plataforma, decisión 24).** Ningún usuario de la Empresa modifica sus propias condiciones: el sistema compara `USUARIO_CURP` del usuario con `TRAB_CURP` de la persona y bloquea la generación, la validación y la firma por la Empresa de MOD-1 a MOD-5 y ACT-1 sobre sí mismo; el trámite lo hace otro usuario con permiso o Consultoría.

> **Nota de Cerebro (05/12/2026, decisión del usuario; negativa a firmar y decisión 30 de Axia Plataforma).** Ningún documento se envía al correo personal de la Persona Trabajadora. Con negativa a firmar, los dos testigos firman como hasta ahora; el sistema pone el documento a disposición en su portal (`DOC_PUESTA_DISPOSICION`) y al correo personal solo se envía un aviso, sin el documento ni adjuntos («Tiene un documento nuevo en su portal»). Las variables de fecha de envío conservan su nombre y guardan la fecha y hora de la puesta a disposición. No aplica a los documentos de la baja (módulo 4), que conservan su forma de entrega. Cambios: sección 8 (alerta de negativa en MOD-2, MOD-4 y MOD-5) y sección 10 (negativa y evidencia). Los textos de MOD-2, MOD-4 y MOD-5 usan el bloque común de negativa de permisos, ya ajustado.

> **Nota de Cerebro (06/12/2026, encargo de Axia CYA, gestión de cursos).** Cuando queda Vigente un evento con cambio de puesto (incluidos el ascenso y su regreso), el módulo publica el evento con la persona, `MOD_FECHA_EFECTOS`, el puesto anterior y el nuevo, para que Axia CYA ajuste los cursos y el plan de la persona. Un evento rechazado, vencido o cancelado no se publica.

> **Nota de Cerebro (07/12/2026, encargo de Axia NOMs, NOM-017).** Los eventos que quedan Vigentes con cambio de puesto, de área o de lugar de prestación (renglón nuevo de `PERSONA_CENTRO_HISTORIAL`) se publican también a Axia NOMs. Con NOM-017 activa, un cambio de puesto agrega a `MOD_DOCUMENTOS_LISTA` la hoja de riesgos (NOM017-CR) y el registro de entrega (NOM017-RE) del puesto nuevo, en el mismo paquete de firma; sin análisis de riesgos firmado del puesto nuevo, el bloque dice «Todavía no aplica», abre el pendiente en Axia NOMs y no detiene el evento.

> **Nota de Cerebro (09/12/2026, encargos de Axia NOMs del 07 y 08/12/2026, NOM-037; aprobados por el usuario en Axia NOMs).** (1) **Cambio definitivo del lugar de teletrabajo:** se documenta con MOD-1, apartado nuevo «Lugar de teletrabajo», que nace del pendiente que abre Axia NOMs con un aviso AV-2 definitivo y el nuevo lugar validado: «A partir del {{MOD_FECHA_EFECTOS}}, el lugar de prestación de los servicios en los días de teletrabajo es {{TELE_DOMICILIO_NUEVO}}, validado conforme al Anexo T2. Las demás condiciones de la modalidad no cambian.» Al quedar vigente, actualiza `TELE_DOMICILIO`. Un cambio temporal no lleva MOD-1. (2) **Fechas de la modalidad:** el MOD-1 con módulo T captura `TELE_FECHA_INICIO` (precarga `MOD_FECHA_EFECTOS`); con Axia NOMs y NOM-037 activas no puede ser anterior a la fecha en que `NOM037_PUEDE_INICIAR` = Sí, sin bloquear la firma del convenio. El regreso a presencial (MOD-2 o MOD-1) y el regreso urgente de M-T.9 llenan `TELE_FECHA_REGRESO`. (3) **Teletrabajo de hecho:** el pendiente de Axia NOMs (`NOM037_TELETRABAJO_DE_HECHO`) ofrece a RH el MOD-1 con módulo T o el comunicado de regreso a los días pactados.

## Cambios de la versión 1.9 respecto de la 1.8 (27/12/2026)

Encargo RH-46 de Axia Compliance, aplicado sin consulta por instrucción del usuario; posterior a su aprobación final. Ningún documento cambia y no hay variables nuevas.

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 2; 3.1; 6; 15 | Incidente grave confirmado: la reducción o la terminación llega con causa «Operación», su soporte y `MOD_CAUSA_URGENTE` = Sí, sin recordatorio ni plazo de aviso. Casos 38 y 39 |
| 2 | 6 | Un recordatorio «Sin efecto» nunca sustenta la causa «Falta de condiciones» |
| 3 | 3.1 | El regreso temporal puede pedirse sin causa urgente |
| 4 | 9 | Al terminar los días en casa: se detiene el apoyo de gastos y se recoge el equipo entregado solo para ellos |

## Cambios de la versión 1.8 respecto de la 1.7 (23/12/2026)

Encargo RH-34 e de Axia Compliance, aplicado sin consulta por instrucción del usuario; posterior a su aprobación final. Ningún documento cambia.

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 3.1; 3.2; 9; 15 | Pregunta «¿Ya se consultó?» al cambiar la jornada de dos o más personas de un área en 30 días. Avisa, no bloquea. Casos 36 y 37 |

## Cambios de la versión 1.7 respecto de la 1.6 (22/12/2026)

Encargo RH-26 d de Axia Compliance, aplicado sin consulta por instrucción del usuario; posterior a su aprobación final. Ningún documento cambia.

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 2; 15 | El acuerdo temporal de horario flexible se firma en COMP-TS, parte C (antes COMP-HS, parte C). Los ya firmados valen hasta su fecha de término. El horario temporal por emergencia familiar sigue la misma regla: es acuerdo escrito y no cambia la versión de condiciones |
| 2 | 2 | COMP-HS queda solo para días en casa; la tarea de convenio (3.1) no cambia |

## Cambios de la versión 1.6 respecto de la 1.5 (21/12/2026)

Encargos de Axia Compliance del 16 y 17/12/2026 (trabajo híbrido y exámenes médicos: RH-16, RH-17 y complementos), aplicados sin consulta por instrucción del usuario; aprobación provisional. Si la 1.5 ya está cargada, aplicar solo esta tabla. Todo lo que lee `COMPLIANCE_HIB_*` opera solo con Axia Compliance activa.

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 11.2; 12.2 | MOD-2, «Días en casa»: causa del cambio (`MOD_DIAS_CASA_CAUSA`) y variante de regreso temporal (`MOD_DIAS_CASA_TEMPORAL`, `MOD_DIAS_CASA_FIN`). A petición de la persona no se imprime plazo de aviso ni motivo |
| 2 | 3.1; 6 | Con «Falta de condiciones», bloqueo sin recordatorio COMP-HR en estado Repetido del mismo tipo de condición y con el plazo de explicación vencido (V14 de Axia Compliance). Nunca se registra como sanción |
| 3 | 2; 3.1 | Un incidente grave suspende los días en casa desde Axia Compliance, sin MOD-2; el módulo 9 lo lee. Si la suspensión termina en revocación, sigue la causa «Falta de condiciones» |
| 4 | 3.1; 8 | Tarea de convenio que llega de una solicitud COMP-HS: precarga de datos, carta responsiva si hay equipo y caducidad a los 30 días naturales |
| 5 | 2; 5 | Acuerdo temporal de horario flexible (COMP-HS, parte C): vale como acuerdo escrito (RIT, art. 40) y no cambia la versión de condiciones. Horario permanente, semana comprimida o cambio de tipo de jornada: MOD-1. Terminar el horario flexible no lleva comunicado de este módulo |
| 6 | 9 | Evento de cambio de puesto también a Axia Compliance (examen específico, políticas y Comité); fecha de firma o de emisión de regreso a la solicitud |
| 7 | 15 | Casos 30 a 35 |

## Cambios de la versión 1.5 respecto de la 1.4 (21/12/2026)

Encargos de Axia REPSE del 16 al 21/12/2026, aplicados sin consulta por instrucción del usuario; aprobación provisional. Si la 1.4 ya está cargada, aplicar solo esta tabla. Las reglas completas del registro de asignaciones están en la biblioteca de módulos, módulo R (paquete de contratación, cambios 23 y 24).

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 11.3 | MOD-4 imprime la fila «Actividad especializada» (`CLIENTE_ACTIVIDAD_REPSE`) |
| 2 | 6 | MOD-4 se bloquea si la actividad no está en `REPSE_ACTIVIDADES` o si `REPSE_ESTADO` es Vencido o Cancelado; «Vencido con renovación en trámite» no bloquea. Con Axia REPSE activa, además según `REPSE_CONTRATO_ESTADO` |
| 3 | 3.1; 11.3 | Con Axia REPSE activa, RH elige el contrato del cliente y su actividad; fecha y número del contrato y fecha de la declaración salen de él |
| 4 | 5; 9 | MOD-4 y el regreso al domicilio de la Empresa actualizan `ASIGNACION_CONTRATOS` sin otra captura |
| 5 | 8 | La alerta de reasignar cubre vencimiento, terminación y suspensión del contrato |
| 6 | 12.1; 15 | Variables y casos 11 y 26 a 29 |

## Cambios de la versión 1.4 respecto de la 1.3 (19/12/2026)

Pendientes del módulo 5 cerrados por pedido del usuario: verificaciones legales y MOD-6. Si la 1.3 ya está cargada, aplicar solo esta tabla. Los textos de MOD-1 a MOD-5 y ACT-1 no cambian; se agrega el texto de MOD-6. Las notas de Cerebro del 05 al 09/12/2026 siguen vigentes.

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 8 | **Aviso de salario al IMSS** (arts. 15, fr. I, y 34 LSS, última reforma DOF 15-01-2026): salario fijo, cinco días hábiles siguientes a la fecha de efectos; parte variable, primeros cinco días hábiles del mes siguiente al bimestre. Alerta inmediata con el plazo vencido o por vencer si la fecha de efectos es anterior a la emisión |
| 2 | 5; 8 | **Sin consentimiento tácito:** seguir trabajando no equivale a firmar MOD-1. Alerta a RH «Cambio aplicado sin convenio firmado» cuando el módulo 9 registra a la persona en el horario o el centro de un MOD-1 en firma, rechazado o vencido |
| 3 | 8; 12.2 | `MOD_REDUCCION_ALERTA_FIN` = la fecha más lejana entre firma + 1 mes y firma + 30 días naturales (arts. 52 y 517, fr. II LFT) |
| 4 | 8 | **Sin ratificación de MOD-1** (19/12/2026, dato del usuario: el Centro de Conciliación no ratifica convenios que solo modifican condiciones). El convenio es válido sin ratificar; solo puede anularse lo que implique renuncia de derechos (art. 33, tercer párrafo). El sistema no ofrece ratificación ni crea variables para ella |
| 5 | 2; 3.6; 4.4; 6; 8; 9; 10; 11.6; 12.2 | **MOD-6, aviso de sustitución patronal:** evento de empresa, aviso individual y al sindicato, firma de los dos patrones, bloqueo sin transmisión de bienes, plazo de solidaridad por persona y alertas al contador |
| 6 | 13; 14 | Dependencias y pendientes al 19/12/2026 |
| 7 | 15 | Caso 3 con la nueva fecha de fin de la alerta; casos 21 a 25 |

## Cambios respecto de la versión 1.1 (segunda corrida, 01/12/2026)

La 1.1 se corrió en el software (primera corrida de los módulos 1 a 5). Aplicar solo esta tabla. Los textos cambian únicamente en MOD-1 (antecedente II y módulo de centro) y en MOD-2 (apartado «Centro de trabajo»).

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 0 | El PDF se genera con la impresión del navegador, como ya está programado (registro, sección 3, 22/11/2026). Solo cambia el texto de la especificación |
| 2 | 0; 3 (todas las pantallas) | Reglas de pantalla de todo el sistema (registro 5.0, 01/12/2026): vista previa de cada documento antes de generarlo; botón «Descargar todos» (ZIP con un PDF por documento); formato de moneda $1,000.00; ninguna pantalla pide un dato que el sistema ya tiene |
| 3 | 2; 3.1, paso 4; 11.1, antecedente II; 12.2; 12.3 | **Sin «Origen»** (decisión del usuario, 01/12/2026): se eliminan `MOD_ORIGEN`, `MOD_SOLICITUD_FECHA` y `MOD_MOTIVO`; el cambio simplemente se pacta y el antecedente II dice «Las partes acordaron los cambios que este convenio formaliza». Quedan dos variantes automáticas: lote del catálogo (`MOD_LOTE_CATALOGO`, calculada) y readaptación por riesgo de trabajo (`MOD_READAPTACION`, casilla que solo aparece con `INCAPACIDAD_PARCIAL` = Sí) |
| 4 | 2; 3.1; 11.1, módulo de centro; 11.2, «Centro de trabajo»; 12.2 | **Trabajadores REPSE con centro de adscripción y lugar de prestación** (decisión del usuario, 01/12/2026): `CT_DOMICILIO` es siempre el centro de adscripción. MOD-1 imprime el centro de adscripción y, con cliente, el lugar de prestación. El paso de la Empresa a un cliente se documenta solo con MOD-4; el regreso al domicilio de la Empresa, con MOD-2 (variante con `MOD_CAMBIA_ADSCRIPCION` = No). En MOD-4 el sistema propone como adscripción el `CLIENTE_INSTALACION_CENTRO` de la instalación |
| 5 | 3.3, 5, 9, 12.1, 15 | El módulo alimenta `PERSONA_CENTRO_HISTORIAL` cuando queda Vigente un cambio de centro, una reasignación REPSE o una reasignación temporal en otro centro, con centro de adscripción y lugar de prestación de origen y de destino (registro, sección 2, 30/11 y 01/12/2026) |
| 6 | 3.1, 12.2 | `REASIGNACION_CENTRO` (nueva, evento; confirmada por el usuario el 01/12/2026): centro del catálogo o instalación del cliente donde se cumple la reasignación temporal; precarga `REASIGNACION_LUGAR`. El texto de MOD-5 no cambia |
| 7 | 6 | Salario mínimo con la zona del lugar donde se trabaja: `CENTRO_ZONA_SM` o `CLIENTE_INSTALACION_ZONA_SM` (decisión P3), también en MOD-4; MOD-5 en otra zona de mínimo mayor, alerta a RH y nómina sin bloqueo (confirmado por el usuario el 01/12/2026) |
| 8 | 6 | MOD-4 solo para personas con `REPSE_APLICA` = Sí (decisión P7) |
| 9 | 7 | Situación protegida con embarazo informado (`EMBARAZO_INFORMADO_FECHA`, registro 4.8, 20/11/2026) |
| 10 | 8 | Alerta de registro patronal solo cuando cambia el centro de adscripción (`CENTRO_REGISTRO_PATRONAL`; decisión P1 ajustada el 01/12/2026); alerta de cambio de periodicidad de pago en un cambio de puesto (decisión P9) |
| 11 | 10, 11.4 | La causa y el soporte de MOD-5 por embarazo, lactancia o incapacidad, y el dictamen de la readaptación, solo los ven los usuarios de `DATOS_SENSIBLES_ACCESO` (registro 4.9, 21/11/2026) |
| 12 | 5, 12.2 | `SALARIO_PERSONA` se precarga con `PUESTO_SALARIO_BASE` (decisión P4) |
| 13 | 13 | Estado de dependencias y encargos al 01/12/2026 |
| 14 | 15 | Casos de prueba 15 a 20 |

## Cambios de la versión 1.1 respecto de la 1.0

| # | Sección | Cambio |
| --- | --- | --- |
| 1 | 11.4 (MOD-5), apartado 3 | Con causa «Falta de documentos», el texto dice que la reasignación no modifica el plazo legal para regularizar la situación, y su fecha de vencimiento (`SUSP_LIMITE`) |
| 2 | 11.4, notas; 9; 12.2 | MOD-5 por «Falta de documentos» aceptada devuelve al módulo de permisos `D4_REUBICACION` = Sí y, al concluir, `D4_REUBICACION_FIN`. Se quita «verificar con el módulo de permisos» |
| 3 | 0; 12.2 | Importes en letra con la fórmula de la carátula del contrato («… pesos NN/100 M.N.»): `SALARIO_PERSONA_LETRA` en MOD-1 y `SALARIO_NUEVO_LETRA` en MOD-2 usan la misma función |
| 4 | 11.1, cláusula de ascenso | Corrección de redacción: «regresará a su puesto de {{PUESTO_ANTERIOR}} al día siguiente de esa comunicación» |
| 5 | 13 | Estado de los encargos actualizado con el registro del 20/11/2026 (versionado, SALARIO_PERSONA, ACTUALIZACION_ANUAL_MES, TELE_AVISO_DIAS, cláusula 1.4, INCAPACIDAD_PARCIAL, firma electrónica v1.4) |
| 6 | 15 | Caso de prueba 14: reubicación en D4 |

**Alcance:** la pantalla de eventos «Modificar condiciones» y el proceso de cambios del catálogo. Determina el instrumento de cada cambio, genera los documentos, controla su firma y sus efectos, mantiene la versión de condiciones de cada persona y alerta a nómina, IMSS, consultoría y los demás módulos. No genera el aviso de sustitución patronal (MOD-6, prioridad C) ni la nueva versión del perfil de puesto (documento del kit; este módulo solo la dispara).

---

## 0. Convenciones

- Variables `{{MAYÚSCULAS_CON_GUION_BAJO}}`; condiciones `[SI condición] … [FIN SI]`; las marcas nunca se imprimen. Se permiten condiciones anidadas.
- Términos fijos de los textos: «la Empresa» y «la Persona Trabajadora».
- Niveles de captura: **E** configuración de la empresa · **O** organigrama o puesto (incluye el catálogo de jornadas) · **A** alta · **V** evento (pantalla «Modificar condiciones» o lote del catálogo) · **S** calculada por el sistema · **B** bitácora (no editable) · **X** solo consultoría.
- Fechas en formato largo; montos en MXN con dos decimales, capturados y mostrados como $1,000.00, y en letra cuando se imprimen en un convenio o comunicado.
- Importes en letra: misma fórmula que la carátula del contrato, «… pesos NN/100 M.N.» (por ejemplo, $500.00 se imprime «quinientos pesos 00/100 M.N.»). Una sola función para `SALARIO_PERSONA_LETRA`, `SALARIO_NUEVO_LETRA` y cualquier otro importe en letra del módulo.
- Arial en todos los documentos (12 en el cuerpo; títulos en negrita del mismo tamaño o uno mayor; papel carta). PDF generado con la impresión del navegador (registro, sección 3, 22/11/2026), sin encabezado ni pie del navegador (fecha, título, URL o número de página).
- Reglas de pantalla de todo el sistema (registro 5.0): campos faltantes resaltados y listados; tablas con «Guardar» y «Quitar» por renglón; la casilla «documento firmado» basta para avanzar y el archivo firmado es opcional (alerta sin bloqueo); un dato, una captura; sin candados por fecha (las validaciones solo impiden la versión definitiva); la opción se pregunta antes que sus campos y sin valor por omisión si la Ley no lo fija; concordancia de número. (01/12/2026) Vista previa de cada documento antes de generarlo, con marca de agua «BORRADOR» mientras falten datos o validaciones; botón «Descargar todos» (ZIP con un PDF por documento) en toda pantalla que lista varios documentos; ninguna pantalla pide un dato que el sistema ya tiene o puede calcular.
- Días hábiles: calendario de días inhábiles del módulo 4.
- Ningún texto fija cifras que cambian por reforma. La jornada se valida con la tabla de máximos y el salario con la tabla de salarios mínimos por zona (parámetros globales, módulo 4, 5.3).
- Cada documento guarda la versión del modelo con que se emitió.

---

## 1. Arquitectura

1. **Evento de modificación** (`MOD_FOLIO`): una persona, una fecha de efectos, uno o varios cambios (`MOD_CAMBIOS`). El sistema elige el instrumento con la matriz (sección 2) y genera un solo documento por instrumento.
2. **Lote de catálogo** (`CATALOGO_CAMBIO_ID`): un cambio de puesto, perfil, jornada, salario del puesto o prestaciones del puesto crea una versión nueva del elemento del catálogo y un evento de modificación por cada persona ligada a la versión anterior.
3. **Versión de condiciones por persona** (sección 5): puesto, perfil, jornada, prestaciones y salario de cada persona. Es la fuente de condiciones para todos los módulos.
4. **Campaña anual** (ACT-1): una por empresa y año, en `ACTUALIZACION_ANUAL_MES`.
5. **Documentos:** MOD-1 convenio modificatorio, MOD-2 comunicado, MOD-4 oficio de reasignación REPSE, MOD-5 constancia de reasignación temporal y ACT-1 registro de actualización anual (textos en la sección 11). Las claves MOD-3 y MOD-1R no existen.

---

## 2. Catálogo de cambios e instrumento

| Cambio | Instrumento | Regla |
| --- | --- | --- |
| Actualización del perfil o de las actividades principales sin cambiar la naturaleza del puesto | Nueva versión del perfil (kit), con `PERFIL_AVISO_DIAS` | Solo se firma ese documento. RH confirma en pantalla que no cambian clasificación, nivel de acceso, jornada, salario ni categoría; si marca que alguna cambia, el evento pasa a MOD-1 |
| Aumento de salario individual o del puesto, o mejora de prestaciones | MOD-2 | El salario individual es libre siempre que sea mayor que el vigente |
| Ajuste por nuevo salario mínimo | MOD-2 (lote) | Solo para quienes quedarían por debajo del mínimo de su zona o, con `PUESTO_OFICIO_CONASAMI`, del mínimo profesional de su oficio (07/12/2026) |
| Cambio de centro de adscripción dentro de `CT_AMBITO` | MOD-2 | Sin plazo de aviso |
| Cambio de centro de adscripción fuera de `CT_AMBITO` | MOD-1, módulo de centro | — |
| Reasignación REPSE entre clientes o instalaciones | MOD-4 | Con `ASIGNACION_AVISO_DIAS`; conserva el centro de adscripción salvo que RH lo cambie (3.1) |
| De domicilio de la Empresa a instalaciones de un cliente | MOD-4 | Conserva el centro de adscripción (01/12/2026); si RH también lo cambia, se agrega el cambio de centro (MOD-2 o MOD-1 según el ámbito) |
| De instalaciones de un cliente al domicilio de la Empresa | MOD-2, «Centro de trabajo» | Dentro del ámbito; concluye la asignación al cliente |
| Paso de presencial a híbrido | MOD-1, módulo H | — |
| Ajuste o revocación de días en casa del híbrido, sin rebasar el 40 % | MOD-2 | Con `TELE_AVISO_DIAS` y causa (`MOD_DIAS_CASA_CAUSA`); el regreso temporal a petición de la persona, sin plazo de aviso (1.6) |
| Suspensión inmediata de los días en casa por incidente grave (COMP-HJ 8.4) | Ninguno de este módulo | La registra Axia Compliance (`COMPLIANCE_HIB_SUSPENSION`); la versión de condiciones no cambia (1.6). (1.9) Si RH confirma el incidente y reduce o termina los días en casa, se emite MOD-2 (3.1) |
| Horario flexible temporal, o horario temporal por emergencia familiar (COMP-TS, parte C; antes COMP-HS, parte C) | Ninguno de este módulo | Acuerdo escrito temporal; no cambia la versión de condiciones (1.6 y 1.7) |
| Horario permanente distinto, semana comprimida o cambio de tipo de jornada | MOD-1, módulo de jornada | Aunque nazca de una solicitud COMP-TS o COMP-HS (1.6 y 1.7) |
| Días en casa que rebasan el 40 %, o paso de presencial a teletrabajo | MOD-1, módulo T | Voluntario y por escrito |
| Regreso de teletrabajo a presencial | MOD-2 (reversibilidad pactada) o MOD-1 (otro pacto) | Con `TELE_AVISO_DIAS` |
| Cambio de puesto, funciones de distinta naturaleza o categoría superior | MOD-1 | Sin periodo de prueba ni de capacitación inicial |
| Ascenso temporal o con periodo de adaptación | MOD-1, módulo de ascenso | Solo a categoría superior |
| Cambio de jornada: más duración, otro tipo, otros días o descanso, otro turno u otro horario | MOD-1 | — |
| Reducción de horas sin reducir el salario | MOD-2 | — |
| Reducción legal de la jornada (art. 8 del RIT) | MOD-2 (lote) | Generado por el RIT (su especificación, 2.6) |
| Reducción de salario, prestaciones, categoría o duración con salario proporcional | Solo MOD-1 | Nunca comunicado; sin firma no hay reducción; alerta interna de un mes (8) |
| Reasignación por embarazo, lactancia, falta de documentos (D4) o incapacidad temporal para el puesto | MOD-5 | No cambia la versión de condiciones |
| Readaptación por riesgo de trabajo | MOD-1 con `MOD_READAPTACION` = Sí | Situación protegida (7) |
| Lactancia y licencia sin goce | No son modificaciones | Módulo de permisos (LIC-1, LIC-3) |
| Actualización anual de datos y beneficiarios | ACT-1 | — |
| Sustitución patronal en la que la Empresa es el patrón sustituido o el sustituto | MOD-6 (11.6) | No es modificación: no cambia la versión de condiciones ni la antigüedad; evento de empresa (3.6) |

Si un evento combina cambios de MOD-1 y de MOD-2 con la misma fecha de efectos, se genera solo MOD-1 con todos.

---

## 3. Pantallas

### 3.1 RH — «Modificar condiciones» (evento individual)

1. **Persona.** Carga la ficha de condiciones vigentes (3.3) y las situaciones protegidas.
2. **Cambios** (`MOD_CAMBIOS`, selección múltiple): Puesto · Jornada · Salario · Prestaciones · Centro de trabajo · Asignación REPSE · Días en casa (híbrido) · Teletrabajo · Regreso a presencial · Reasignación temporal · Perfil de puesto.
3. **Datos de cada cambio.** Solo los campos del cambio elegido. Los valores nuevos se eligen del catálogo (puesto, jornada, centro, cliente) o se capturan (salario, días en casa). Junto a cada dato se muestra el valor vigente. En la asignación REPSE, al elegir la instalación el sistema propone como centro de adscripción su `CLIENTE_INSTALACION_CENTRO`; si RH lo acepta y es distinto del vigente, se agrega el cambio «Centro de trabajo». Con Axia REPSE activa, RH elige el contrato de servicios del cliente (`REPSE_CONTRATOS`) y una de sus actividades; con una sola, se toma sola. En la reasignación temporal, `REASIGNACION_CENTRO` se elige del catálogo de centros o de las instalaciones del cliente REPSE (por omisión, el centro titular) y precarga `REASIGNACION_LUGAR`, que RH completa con el área.
4. **Readaptación** (`MOD_READAPTACION`, casilla; solo aparece si la persona tiene `INCAPACIDAD_PARCIAL` = Sí). No se pregunta quién propuso el cambio: se pacta (01/12/2026). En lotes del catálogo el sistema usa el antecedente del lote.
5. **Fecha de efectos** (`MOD_FECHA_EFECTOS`).
6. **Resultado.** El sistema muestra el instrumento, las validaciones (6), las alertas (7 y 8) y los documentos que dispara el cambio (`MOD_DOCUMENTOS_LISTA`).
7. **Vista previa, generar y enviar.** Vista previa de cada documento; borrador con marca de agua mientras haya validaciones pendientes; versión definitiva y envío a firma o entrega. «Descargar todos» entrega el ZIP con los documentos del evento.
8. **Seguimiento.** Estado (4), firma, negativa, evidencia.

**Días en casa, causa del cambio (1.6).** Al reducir o dejar sin efecto los días en casa, RH elige `MOD_DIAS_CASA_CAUSA`: Operación (texto obligatorio), Falta de condiciones (solo con Axia Compliance activa) o Petición de la Persona Trabajadora. Con Axia Compliance activa, la tarea llega de `COMPLIANCE_HIB_TERMINACION` con la causa, su soporte y la fecha de efectos precargados. Un aumento de días dentro del 40 % no lleva causa. En el regreso urgente, RH ve solo «Petición de la Persona Trabajadora»; la opción que la persona eligió no pasa a este módulo. (1.9, RH-46 e) El regreso temporal puede pedirse también sin causa urgente; sigue sin plazo de aviso.

**Incidente grave confirmado (1.9; RH-46 d; COMP-HJ 8.4).** Cuando Axia Compliance confirma el incidente, la tarea de reducir o terminar los días en casa llega con `MOD_DIAS_CASA_CAUSA` = Operación, su soporte y `MOD_CAUSA_URGENTE` = Sí, con su texto. No pide COMP-HR ni plazo de aviso. Si el incidente no se confirma o vence el plazo para resolverlo, no hay tarea y los días en casa se reanudan.

**Tarea de convenio desde una solicitud (1.6).** Cuando una COMP-HS de días en casa queda autorizada, el sistema abre aquí la tarea: MOD-1 con módulo H si la persona no lo tiene, o MOD-2 si solo cambian los días. Precarga `TELE_DIAS`, `TELE_DOMICILIO` y `HIBRIDO_ORIGEN` = Solicitud de la Persona Trabajadora. Si hay equipo asignado, exige la carta responsiva con inventario. Al firmarse o emitirse, devuelve la fecha; sin firma a los 30 días naturales de la autorización, la tarea se cancela y la solicitud queda Caducada.

**Consulta antes de cambiar horarios (1.8; RH-34 e).** Solo con Axia Compliance activa y COMP-TF publicada. Al cambiar `JORNADA_ID` de dos o más personas de la misma área en 30 días naturales, contando los eventos generados aquí y los de un lote (3.2), el sistema pregunta a RH «¿Ya se consultó?», una vez por área: «Sí» (elige la consulta) · «Es urgente» · «Sigue las mismas reglas» · «Es por una reforma». El plazo se ajusta en la configuración de la plataforma. **Avisa, no bloquea.** La respuesta queda en la bitácora y pasa a Axia Compliance (`COMPLIANCE_TF_CONSULTA`). La opinión de una persona en esa consulta nunca vale como firma del convenio: el cambio de horario sigue necesitando MOD-1 (2). Un horario flexible o temporal (COMP-TS) no cuenta, porque no cambia `JORNADA_ID`.

### 3.2 RH — Lote del catálogo

- (1.8) Un lote que cambia la jornada de dos o más personas de un área muestra la pregunta de consulta de 3.1. En el lote de «Ajuste legal de jornada», la respuesta «Es por una reforma» viene propuesta.
- Se abre al guardar un cambio en el organigrama o en el catálogo de jornadas que afecte a personas vigentes. Mensaje: «Este cambio aplica de inmediato a las altas nuevas. Para las N personas que ocupan el puesto o el turno se generará el documento que corresponde. Sus condiciones no cambian hasta que lo firmen o surta efectos».
- Pide `MOD_FECHA_EFECTOS` y genera un evento por persona.
- Tablero: generados, enviados, firmados, negativas, pendientes y «Condiciones anteriores vigentes», con filtros, exportación y «Descargar todos».

### 3.3 Ficha de condiciones vigentes

Por persona: puesto y versión de perfil, jornada, salario, prestaciones, centro de adscripción y ámbito, lugar de prestación (con cliente REPSE), modalidad (presencial, híbrido, teletrabajo), asignación REPSE, reasignación temporal vigente, el historial de centros (`PERSONA_CENTRO_HISTORIAL`) y el historial cronológico de contrato, convenios, comunicados y oficios.

### 3.4 Portal de la Persona Trabajadora

Documentos para firmar o de recibido; la ficha de sus condiciones vigentes; ACT-1 durante la campaña. La alerta interna de reducción (8) nunca se muestra.

### 3.5 RH — Campaña de actualización anual

Se abre el día 1 de `ACTUALIZACION_ANUAL_MES`. Muestra por persona: pendiente, confirmado sin cambios, confirmado con cambios, sin respuesta. Valida cada ACT-1 y dispara la designación de beneficiarios o el cambio de correo o teléfono cuando corresponde.

### 3.6 Consultoría — Sustitución patronal (MOD-6)

Evento de empresa en la configuración, que solo abren Consultoría o el Administrador de la Empresa (RH no lo ve). Captura `SUST_ROL`, `SUST_FECHA`, `SUST_ALCANCE` y, con Establecimiento, `SUST_CENTROS`; los datos del otro patrón; `SUST_BIENES_CONFIRMACION` y `SUST_BIENES_SOPORTE`. Al guardar, genera el lote de MOD-6 (11.6) y, con `SINDICATO` = Sí, el aviso al sindicato. Tablero del lote: generados, entregados (acuse o negativa), pendientes, y por persona `SUST_AVISO_FECHA` y `SUST_SOLIDARIA_FIN`.

---

## 4. Estados

### 4.1 Evento de modificación (`MOD_ESTADO`)

| Estado | Significa | Pasa a |
| --- | --- | --- |
| Borrador | Capturado; editable | Listo · Cancelado |
| Listo | Validado; documento definitivo generado | En firma (MOD-1) · Entregado (MOD-2, MOD-4, MOD-5) |
| En firma | MOD-1 enviado a la Persona Trabajadora y al representante | Firmado · Rechazado · Vencido |
| Firmado | MOD-1 firmado por ambas partes | Vigente (en la fecha de efectos) |
| Entregado | Comunicado, oficio o constancia entregado, firmado de recibido o con negativa documentada | Vigente (en la fecha de efectos) |
| Vigente | Surtió efectos: la persona pasa a la versión nueva (5) | Concluido (ascenso temporal, ascenso no confirmado o reasignación temporal terminada) |
| Rechazado / Vencido | MOD-1 no firmado | Fin; la persona conserva sus condiciones; nuevo evento si se insiste |
| Cancelado | Cancelado antes de la firma o de la entrega | Fin |
| Concluido | Regreso al puesto anterior o fin de la reasignación | Fin |

La firma electrónica sigue los estados de su especificación (sección 4); este estado los resume.

### 4.2 Ascenso (`ASCENSO_ESTADO`)

En curso → Firme (evaluación satisfactoria o vencimiento sin resultado) · Regreso (resultado no satisfactorio comunicado por escrito a más tardar el último día) · Concluido (temporal al llegar `ASCENSO_FECHA_FIN`) · Definitivo (temporal que continúa por instrucción de la Empresa sin nuevo convenio).

### 4.3 ACT-1 (`ACT_ESTADO`)

Pendiente → Confirmado sin cambios · Confirmado con cambios (con sus documentos derivados) · Sin respuesta (a los 45 días) → Validado por RH.

### 4.4 MOD-6 (`SUST_AVISO_ESTADO`, por persona)

Generado → Entregado (acuse o negativa ante testigos; fija `SUST_AVISO_FECHA`) · Pendiente de entrega (persona suspendida, incapacitada o con licencia: puesto a disposición en el portal; RH lo entrega al regreso) → Sin aviso (alerta a Consultoría si no se entrega dentro de los 10 días hábiles siguientes a `SUST_FECHA`).

---

## 5. Versión de condiciones por persona

- El catálogo de puestos, perfiles, jornadas y prestaciones es versionado. Cada persona guarda `PUESTO_VERSION`, `PERFIL_VERSION`, `JORNADA_VERSION`, `PRESTACIONES_VERSION` y su salario `SALARIO_PERSONA` (por omisión, `PUESTO_SALARIO_BASE`).
- La persona pasa a la versión nueva solo cuando el evento queda Vigente: MOD-1 firmado, o MOD-2 entregado, en la fecha de efectos.
- Sin firma de MOD-1, conserva la versión anterior sin plazo y aparece en el tablero como «Condiciones anteriores vigentes».
- Nómina, vacaciones y aguinaldo, PTU, finiquito, el RIT (Anexo B, solo como resumen de turnos), el módulo 9 y los documentos posteriores leen la versión de cada persona, nunca la del catálogo.
- Ascenso: durante el periodo, la persona tiene la versión del puesto nuevo y conserva como «puesto titular» la anterior; al regresar, recupera la versión vigente del puesto titular a esa fecha.
- MOD-5 no cambia la versión: registra una reasignación temporal con su propio horario para el módulo 9.
- **Sin consentimiento tácito (19/12/2026):** el sistema nunca tiene por aceptada una modificación que requiere convenio porque la persona la ejerza de hecho, siga trabajando o no la objete; solo MOD-1 firmado cambia la versión. Los criterios judiciales tratan la modificación unilateral como causa de rescisión sin responsabilidad para la persona (jurisprudencia reg. 195236).
- MOD-6 no cambia la versión ni `FECHA_INICIO`.

**Historial de centros (`PERSONA_CENTRO_HISTORIAL`).** Cada renglón guarda fecha de efectos, centro de adscripción y lugar de prestación de origen y de destino, tipo y documento. El alta crea el primero y la baja del módulo 4 el último. Este módulo agrega un renglón en la fecha en que el evento queda Vigente; nunca por un evento en borrador, rechazado, vencido o cancelado.

| Evento Vigente | Tipo | Fecha | Qué cambia | Documento |
| --- | --- | --- | --- | --- |
| MOD-1 con módulo de centro | Cambio | `MOD_FECHA_EFECTOS` | Centro de adscripción y, en su caso, lugar de prestación | MOD-1 |
| MOD-2 «Centro de trabajo» (incluye el regreso de un cliente al domicilio de la Empresa) | Cambio | `MOD_FECHA_EFECTOS` | Centro de adscripción, lugar de prestación o ambos | MOD-2 |
| MOD-4, solo o con MOD-2 | Cambio | `ASIGNACION_INICIO` | Lugar de prestación (instalación del cliente) y, si RH lo cambió, centro de adscripción | MOD-4 (un solo renglón) |
| MOD-5 con `REASIGNACION_CENTRO` distinto del centro titular | Reasignación temporal | `REASIGNACION_INICIO` | Lugar de prestación: centro titular → `REASIGNACION_CENTRO` | MOD-5 |
| Conclusión de ese MOD-5 | Reasignación temporal | Día siguiente al fin de la reasignación | Lugar de prestación: `REASIGNACION_CENTRO` → centro titular | MOD-5 |

**Registro de asignaciones (`ASIGNACION_CONTRATOS`, 21/12/2026).** Con MOD-4 Vigente, el sistema cierra el renglón anterior el día previo a `ASIGNACION_INICIO` y abre el nuevo con contrato, actividad, lugar y folio del oficio. Con el regreso al domicilio de la Empresa (MOD-2), lo cierra el día previo a `MOD_FECHA_EFECTOS` y ofrece registrar sin oficio los contratos que la persona seguirá atendiendo. MOD-5 no lo cambia. RH no captura nada dos veces.

La reasignación temporal no cambia el centro titular ni el centro del conteo de plantilla (`CENTRO_PLANTILLA_NUM`). El RIT cuenta por centro de adscripción; Axia NOMs, por lugar de prestación (registro, sección 2). El ascenso, el cambio de jornada y los demás cambios no generan renglón.

---

## 6. Validaciones

| Validación | Efecto |
| --- | --- |
| Salario resultante menor que el mínimo de la zona del lugar donde se trabaja (`CENTRO_ZONA_SM`; con instalación del cliente, `CLIENTE_INSTALACION_ZONA_SM`), también al cambiar de centro y en MOD-4 | Bloqueo |
| (07/12/2026) Salario resultante menor que el mínimo profesional del oficio del puesto (`PUESTO_OFICIO_CONASAMI`) en la zona del lugar donde se trabaja | Bloqueo, igual que el mínimo general |
| MOD-5 con `REASIGNACION_CENTRO` en una zona cuyo mínimo es mayor que `SALARIO_PERSONA` | Alerta a RH y nómina: pagar al menos el mínimo de esa zona mientras dure la reasignación; la versión de condiciones no cambia |
| Jornada resultante mayor que el máximo legal vigente en la fecha de efectos | Bloqueo |
| Jornada continua sin el descanso mínimo; más de seis días de trabajo sin descanso | Bloqueo |
| Reducción de salario, prestaciones, categoría o duración con salario proporcional por MOD-2 | Bloqueo: solo MOD-1 |
| Fecha de efectos de una reducción anterior a la fecha de firma | Bloqueo |
| Aumento con fecha de efectos anterior a la emisión | Permitido; alerta a nómina para pagar la diferencia |
| Periodo de prueba o de capacitación inicial en un cambio de puesto | No existe la opción |
| Módulo de ascenso sin cambio a categoría superior | No se ofrece |
| `ASCENSO_ADAPTACION_DIAS` vacío, menor que 1 o mayor que 90 (180 si el puesto nuevo tiene `PUESTO_DIRECCION_TECNICO` distinto de No; 06/12/2026) | Bloqueo |
| Días en casa: 1 a 40 % solo con módulo H; más de 40 % solo con módulo T | Bloqueo; el sistema propone el instrumento |
| `HIBRIDO_ORIGEN` = Decisión de la Empresa con `HIBRIDO_APOYO_MODO` = Sin apoyo | Bloqueo |
| MOD-2 de días en casa sin módulo H vigente; MOD-2 de reversibilidad sin módulo T vigente | Bloqueo |
| (1.6) MOD-2 que reduce o deja sin efecto los días en casa sin `MOD_DIAS_CASA_CAUSA` | Bloqueo |
| (1.6) `MOD_DIAS_CASA_CAUSA` = Falta de condiciones sin un COMP-HR con `COMPLIANCE_HIB_RECORDATORIO_ESTADO` = Repetido, del mismo tipo de condición y con el plazo de explicación vencido | Bloqueo: «Primero registre el recordatorio y espere la explicación de la persona. Si vuelve a ocurrir, podrá emitir el comunicado.» (1.9) Un COMP-HR «Sin efecto», porque RH aceptó la explicación, nunca cumple esta condición |
| (1.6) Fecha de efectos anterior a emisión + `TELE_AVISO_DIAS` con causa Operación o Falta de condiciones, sin `MOD_CAUSA_URGENTE` = Sí | Bloqueo |
| Centro de adscripción fuera de `CT_AMBITO` por MOD-2 | Bloqueo: MOD-1 con módulo de centro |
| REPSE: `REPSE_ESTADO` = Vencido o Cancelado; o cliente sin contrato vigente en el catálogo o sin confirmación del objeto social con soporte (con Axia REPSE activa, estas dos las sustituye el estado del contrato) | Bloqueo |
| REPSE: `CLIENTE_ACTIVIDAD_REPSE` no está en `REPSE_ACTIVIDADES` | Bloqueo: «La actividad de este contrato no está en tu registro REPSE» |
| REPSE, con Axia REPSE activa: `REPSE_CONTRATO_ESTADO` distinto de Vigente, Firmado, por iniciar, o Con faltante de contenido mínimo; o actividad suspendida del contrato | Bloqueo. Con «Firmado, por iniciar», `ASIGNACION_INICIO` no puede ser anterior al inicio del contrato. Con «Con faltante de contenido mínimo», se genera con alerta roja |
| REPSE: `REPSE_ESTADO` = Vencido con renovación en trámite | Sin bloqueo; alerta «Renovación presentada el {{REPSE_RENOVACION_FECHA}}, folio {{REPSE_RENOVACION_FOLIO}}» |
| MOD-4 o paso a instalaciones de un cliente para una persona con `REPSE_APLICA` = No | Bloqueo |
| Centro de adscripción vacío en cualquier evento | Bloqueo: `CT_DOMICILIO` es obligatorio siempre, también con cliente REPSE |
| `MOD_CAMBIO_RESIDENCIA` = Sí sin `MOD_APOYO_TRASLADO` | Bloqueo |
| MOD-5 por falta de documentos sin D4 registrado | Bloqueo |
| Fecha de efectos futura | Permitida |
| Evento de sustitución patronal sin `SUST_BIENES_CONFIRMACION` = Sí o sin `SUST_BIENES_SOPORTE` | Bloqueo: sin transmisión de bienes la sustitución no surte efectos (art. 41 LFT) |
| Evento de sustitución patronal abierto por un usuario que no es Consultoría ni Administrador de la Empresa | No se ofrece |

---

## 7. Situaciones protegidas

Alerta crítica con doble confirmación y registro de usuario, fecha y hora (`MOD_CONFIRMACION_PROTEGIDA`), sin bloqueo, cuando el cambio afecta a una persona:

- con embarazo informado (`EMBARAZO_INFORMADO_FECHA`, expediente) o con C3, y dentro del año siguiente al parto (fin de C3), si el cambio la saca de su puesto o reduce sus condiciones;
- con incapacidad en curso (C1, C2, C3) o en lactancia (B1);
- con incapacidad parcial por riesgo de trabajo (`INCAPACIDAD_PARCIAL` = Sí), salvo la readaptación que no reduce el salario;
- representante obrero en una comisión mixta que pasa a un puesto de confianza (alerta adicional para sustituirla conforme a las reglas de la comisión);
- firmante designado de RH que deja un puesto de confianza (la designación se revoca sola, especificación de firma electrónica 5.6).

Texto: «Esta persona está en una situación que la ley protege. El cambio puede impugnarse. Confirme que lo revisó con consultoría.» El dato nunca se imprime.

---

## 8. Plazos y alertas

Destinatarios: **P** Persona Trabajadora · **RH** · **C** consultoría · **Ct** contador · **N** nómina.

| Evento | Momento | Destinatarios | Acción |
| --- | --- | --- | --- |
| MOD-1 sin firma | Recordatorios y vencimiento de la especificación de firma | P, RH | El cambio no surte efectos |
| MOD-1 con reducción, al generar | Inmediata | C | Informativa |
| MOD-1 con reducción, firmado | Desde la firma hasta `MOD_REDUCCION_ALERTA_FIN` (la fecha más lejana entre firma + 1 mes y firma + 30 días naturales) | RH, C | Alerta interna en el expediente: «Reducción firmada el {{MOD_FIRMA_FECHA}}: durante un mes la persona puede separarse con causa. Atienda cualquier reclamo con consultoría.» Aviso 7 días antes del fin; cierre automático. Nunca visible para P |
| MOD-2, MOD-4, MOD-5 con negativa | Al registrarla | RH | Dos testigos; puesta a disposición en el portal y aviso al correo personal, sin el documento; no impide el efecto |
| MOD-4 | `ASIGNACION_AVISO_DIAS` antes de `ASIGNACION_INICIO` | RH | Alerta si se emite con menos anticipación sin `ASIGNACION_URGENTE` |
| Perfil nuevo | `PERFIL_AVISO_DIAS` naturales antes de su aplicación | RH | Alerta si se emite con menos anticipación |
| Ascenso temporal | 15 días naturales antes de `ASCENSO_FECHA_FIN` y el día | RH | Confirmar regreso o nuevo convenio |
| Ascenso con adaptación | A la mitad del periodo y 7 días antes del fin | RH, jefatura | Registrar `ASCENSO_RESULTADO`; sin resultado al vencer, Firme en automático |
| Cambio de salario vigente | Fecha de efectos; inmediata si es anterior a la emisión | N, Ct | Aviso de modificación del salario base de cotización ante el IMSS: salario fijo, dentro de los cinco días hábiles siguientes a la fecha de efectos; parte variable, en los primeros cinco días hábiles del mes siguiente al bimestre (arts. 15, fr. I, y 34 LSS). La alerta muestra la fecha límite |
| MOD-1 en firma, rechazado o vencido con la persona registrada por el módulo 9 en el horario o el centro del convenio | Al detectarlo | RH | «El cambio se está aplicando sin convenio firmado. Seguir trabajando no equivale a aceptarlo; regularícelo o regrese a la persona a sus condiciones.» |
| Sustitución patronal guardada | Inmediata | Ct, C | Aviso por escrito de la sustitución al IMSS (la responsabilidad solidaria ante el Instituto corre seis meses desde ese aviso, art. 290 LSS); movimientos afiliatorios con el registro patronal del sustituto; Infonavit; Fonacot (módulos 6 y 8); impuesto estatal; PTU del ejercicio (kit de PTU); REPSE si el sustituto presta servicios especializados |
| MOD-6 sin entregar | 10 días hábiles después de `SUST_FECHA` | C | «Sin aviso de sustitución: para esta persona no corre el plazo de seis meses. Obtenga constancia por la vía paraprocesal ante el Tribunal.» El alta ante el IMSS no prueba el aviso |
| Fin de la solidaridad | 15 días naturales antes de `SUST_SOLIDARIA_FIN` | C | Informativa, por persona |
| Cambio del centro de adscripción con otro `CENTRO_REGISTRO_PATRONAL` (también cuando se cambia en MOD-4) | Fecha de efectos | N, Ct | Baja y alta ante el IMSS con el registro patronal del nuevo centro de adscripción. Un cambio solo del lugar de prestación no la dispara (P1, ajustada el 01/12/2026) |
| Cambio de centro de adscripción a otro estado | Fecha de efectos | Ct | Impuesto estatal sobre nómina |
| Cambio de puesto | Al generar | RH | Documentos del puesto nuevo (`MOD_DOCUMENTOS_LISTA`) |
| Cambio de puesto con otra `PERIODICIDAD` | Fecha de efectos | N, RH | Cambio de periodicidad de pago desde la fecha de efectos |
| Vencimiento, terminación o suspensión del contrato con un cliente REPSE | Al registrarse en el catálogo o, con Axia REPSE activa, al cambiar `REPSE_CONTRATO_ESTADO` | RH, C | Reasignar a las personas asignadas; nunca baja |
| Nuevo salario mínimo aprobado | Al aprobarse en la tabla global | RH, N | Lote de MOD-2 con efectos al inicio de vigencia |
| Campaña ACT-1 | Día 1 de `ACTUALIZACION_ANUAL_MES`; días 15 y 30; día 45 | P; RH el día 45 | Recordatorios; «Sin respuesta» |
| (1.6) Tarea de convenio de una COMP-HS sin firma | 7 días naturales antes de los 30 días de la autorización, y al vencer | RH, P | Firmar el convenio; al vencer, la tarea se cancela y la solicitud caduca |
| Reasignación temporal | 7 días antes de `REASIGNACION_FIN` y al cesar la causa | RH | Confirmar regreso por escrito |

---

## 9. Efectos en otros módulos

| Módulo | Qué recibe de este módulo |
| --- | --- |
| Nómina | `SALARIO_PERSONA` vigente por fecha; diferencias de aumentos retroactivos; prestaciones de la versión de la persona; fin del apoyo de gastos de días en casa. (1.9, RH-46 f) El apoyo del módulo H se detiene en la fecha de efectos de la terminación, también si llega por incidente grave |
| Paquete de contratación | La carátula de documentos posteriores imprime `SALARIO_PERSONA`; nuevos perfiles, convenio de confidencialidad, carta responsiva, asignación de correo y acta de devolución que dispara un cambio de puesto o de modalidad; (21/12/2026) al terminar los días en casa, el acta propone los bienes marcados «Para uso en casa» del inventario (paquete, cambio 32). (1.9, RH-46 f) RH recibe la tarea de recoger solo ese equipo; el que la persona usa también en el centro de trabajo no se devuelve |
| RIT | Lote de «Ajuste legal de jornada» (MOD-2); el Anexo B resume turnos del catálogo; las personas con condiciones anteriores no cambian por depositar uno nuevo; el conteo por centro usa el centro de adscripción |
| Módulo 4 | Salario, puesto y jornada de la versión de la persona en `BAJA_FECHA`; en ascenso temporal, el salario del puesto ocupado |
| Vacaciones y aguinaldo | `SALARIO_PERSONA` vigente al iniciar cada bloque y a `AGUINALDO_FECHA_PAGO` |
| PTU | Salario devengado por persona según sus versiones del ejercicio |
| Permisos | `D4_REUBICACION` y `D4_REUBICACION_FIN` (MOD-5 por falta de documentos); de permisos recibe `INCAPACIDAD_PARCIAL` (al cerrar C2), `SUSP_DOCUMENTO`, `SUSP_LIMITE` y la alerta de regreso tras el parto |
| Módulo 9 | Jornada esperada por la versión de la persona y por la reasignación temporal; (1.4) el módulo 9 avisa a este módulo cuando registra a una persona en el horario o el centro de un MOD-1 no firmado (8) |
| Axia Plataforma | (1.4) Paso de las personas y su expediente a la empresa sustituta, o su recepción cuando la Empresa es la sustituta, conservando `FECHA_INICIO`, la versión de condiciones y el historial (encargo del 19/12/2026, 13) |
| Firma electrónica | Firmantes y estados (10) |
| Axia Compliance | (1.6) Eventos Vigentes con cambio de puesto, con el puesto anterior y el nuevo y `MOD_FECHA_EFECTOS` (examen específico, atributos del puesto, integrantes del Comité); fecha de firma del convenio o de emisión del comunicado de cada COMP-HS o terminación. Un evento rechazado, vencido o cancelado no se publica. (1.8) Respuesta a la pregunta de consulta (3.1) |
| Axia REPSE | `ASIGNACION_CONTRATOS` (5): persona, contrato, actividad, lugar, inicio, fin y folio del oficio |
| Todas las líneas Axia (Axia NOMs, entre otras) | `PERSONA_CENTRO_HISTORIAL` (5): renglones de cambio de centro, reasignación REPSE y reasignación temporal, con fecha, centro de adscripción y lugar de prestación de origen y de destino, tipo y documento |

---

## 10. Firma y evidencia

| Documento | Persona Trabajadora | Empresa | Momento (`FIRMA_EMPRESA_DOC`) |
| --- | --- | --- | --- |
| MOD-1 | Firma según `FIRMA_MODALIDAD` | Representante (`REP_NOMBRE`), siempre e.firma si es electrónica | Posterior, «Representante» (decidido) |
| MOD-2 | Firma de recibido según `FIRMA_MODALIDAD` | RH designado | Posterior, «RH designado» |
| MOD-4 | Firma de recibido | RH designado | Posterior, «RH designado» |
| MOD-5 | Firma de recibido | RH designado | Posterior, «RH designado» (agregar a la tabla de firma) |
| ACT-1 | Confirma en la Plataforma | RH valida | Registro digital, sin firma |
| MOD-6 | Firma de recibido según `FIRMA_MODALIDAD` (el sindicato, por su representante) | Representantes de los dos patrones: `REP_NOMBRE` y `SUST_OTRO_REP_NOMBRE` | Posterior, «Representante»; el otro patrón firma como firmante externo (especificación de firma electrónica, sección 11) |

- Sin firmante de RH vigente, firma el representante, con alerta (especificación de firma electrónica, sección 11).
- Datos sensibles: en MOD-5 por embarazo, lactancia o incapacidad temporal, la causa, `REASIGNACION_SOPORTE` y la constancia firmada, y en la readaptación el dictamen de `INCAPACIDAD_PARCIAL`, solo los ven los usuarios de `DATOS_SENSIBLES_ACCESO`; la jefatura y los reportes generales ven «Reasignación temporal», fechas, funciones, lugar y horario. Cada consulta queda en la bitácora.
- Negativa en MOD-2, MOD-4, MOD-5 y MOD-6: bloque común de negativa con dos testigos; el documento se pone a disposición en el portal y al correo personal solo se envía un aviso, sin el documento ni adjuntos. En MOD-1 no hay negativa con testigos: sin firma no hay cambio.
- Bloque de firma según `FIRMA_MODALIDAD`: con Autógrafa, línea «Firma: ____»; con Electrónica, sellos `FIRMA_SELLO_TRAB` y `FIRMA_SELLO_EMPRESA` y la cláusula `CLAUSULA_FIRMA_ELECTRONICA`.
- Bitácora, hoja de evidencias, hash y puesta a disposición en el portal conforme a la especificación de firma electrónica y a la de usuarios y perfiles (sin copia al correo). Paquete probatorio por persona: contrato, convenios, comunicados, oficios y constancias en orden cronológico, con la ficha de condiciones vigentes a cada fecha.

---

## 11. Textos de los documentos

Textos revisados por el usuario el 15/11/2026. Se programan tal como están. Los bloques comunes (encabezado, datos de la persona, cierre y firma, negativa) son los de la especificación de permisos, 17.1, con folio `MOD_FOLIO`. Las «Notas para programación» no se imprimen. En MOD-1, las cláusulas condicionales y las que siguen se numeran en orden con ordinales («QUINTA», «SEXTA»…), sin huecos.

### 11.1 MOD-1. Convenio modificatorio de las condiciones de trabajo

**CONVENIO MODIFICATORIO DE LAS CONDICIONES DE TRABAJO** · Folio {{MOD_FOLIO}}

Que celebran, por una parte, {{PATRON_RAZON_SOCIAL}}, representada por {{REP_NOMBRE}}, en su carácter de {{REP_CARACTER}} («la Empresa»), y, por la otra, {{TRAB_NOMBRE}}, por su propio derecho («la Persona Trabajadora»), al tenor de los antecedentes y cláusulas siguientes.

**ANTECEDENTES**

I. Las partes celebraron un contrato individual de trabajo {{TIPO_RELACION_TEXTO}} el {{CONTRATO_FECHA}}. La relación inició el {{FECHA_INICIO}}.[SI MOD_CONVENIOS_PREVIOS no vacía] El contrato fue modificado por los convenios de fechas {{MOD_CONVENIOS_PREVIOS}}.[FIN SI]

II. [SI MOD_LOTE_CATALOGO = No Y MOD_READAPTACION ≠ Sí] Las partes acordaron los cambios que este convenio formaliza.[FIN SI][SI MOD_LOTE_CATALOGO = Sí] La Empresa actualizó las condiciones del puesto de {{PUESTO_ANTERIOR}} con efectos para las personas que ingresen a partir del {{CATALOGO_CAMBIO_FECHA}}. Conforme al contrato, ese cambio no modifica por sí solo las condiciones pactadas con la Persona Trabajadora, por lo que las partes acuerdan adoptarlas mediante este convenio.[FIN SI][SI MOD_READAPTACION = Sí] Con motivo del riesgo de trabajo que sufrió la Persona Trabajadora, la institución de seguridad social determinó el {{INCAPACIDAD_PARCIAL_FECHA}} que no puede desempeñar su puesto, pero sí otro, por lo que la Empresa le proporciona el que se describe en este convenio.[FIN SI]

III. La Persona Trabajadora declara que la Empresa le explicó los cambios, que leyó este convenio y sus anexos, que tuvo la oportunidad de consultarlo con la persona que eligió y que lo firma libremente.

**CLÁUSULAS**

**PRIMERA. Objeto y efectos.** Las partes modifican las condiciones de trabajo de la Persona Trabajadora en los términos de este convenio, con efectos a partir del {{MOD_FECHA_EFECTOS}}. Las condiciones que este convenio no modifica continúan en los términos del contrato y de los convenios anteriores. Este convenio no interrumpe la relación de trabajo ni la antigüedad, que se cuenta desde el {{FECHA_INICIO}}.

**SEGUNDA. Puesto y funciones.**

[SI MOD_CAMBIA_PUESTO = Sí] A partir de la fecha de efectos, la Persona Trabajadora ocupará el puesto de {{PUESTO_NUEVO}}, en el área de {{AREA_NUEVA}}, en lugar del puesto de {{PUESTO_ANTERIOR}}. El puesto se clasifica como {{CLASIFICACION_NUEVA}} en atención a la naturaleza de sus funciones. [SI PERFIL_MODALIDAD = Perfil de puesto] Sus funciones son las descritas en el perfil de puesto {{PERFIL_CLAVE}}, versión {{PERFIL_VERSION}}, que se agrega como Anexo 1 de este convenio y sustituye al perfil anexo al contrato.[FIN SI][SI PERFIL_MODALIDAD = Lista de actividades] Sus actividades principales son: {{ACTIVIDADES_PRINCIPALES}}.[FIN SI] Las labores conexas o complementarias de este puesto forman parte de sus actividades en los términos del contrato. El cambio de puesto no está sujeto a periodo de prueba ni de capacitación inicial.[SI ASCENSO_TIPO no vacía] El cambio se pacta en los términos de la cláusula de ascenso de este convenio.[FIN SI] [FIN SI]

[SI MOD_CAMBIA_PUESTO = No] La Persona Trabajadora continúa en el puesto de {{PUESTO}}, en el área de {{AREA}}, con las funciones pactadas.[FIN SI]

**TERCERA. Jornada.**

[SI MOD_CAMBIA_JORNADA = Sí] A partir de la fecha de efectos, la jornada de la Persona Trabajadora será la siguiente, en lugar de la pactada:

| Concepto | Anterior | Nueva |
| --- | --- | --- |
| Tipo de jornada | {{JORNADA_TIPO_ANTERIOR}} | {{JORNADA_TIPO}} |
| Días laborados | {{DIAS_LABORADOS_ANTERIOR}} | {{DIAS_LABORADOS}} |
| Horario | {{HORARIO_ANTERIOR}} | {{HORARIO}} |
| Duración semanal | {{HORAS_SEMANA_ANTERIOR}} horas | {{HORAS_SEMANA}} horas |
| Descanso semanal | {{DESCANSO_ANTERIOR}} | {{DESCANSO_SEMANAL_TEXTO}} |
| Descanso dentro de la jornada | {{DESCANSO_MINUTOS_ANTERIOR}} minutos | {{DESCANSO_MINUTOS}} minutos |

La duración semanal no excederá el máximo legal vigente, y las reglas de jornada, descansos y registro de asistencia del contrato y del reglamento interior de trabajo se aplican a la nueva jornada.[FIN SI]

[SI MOD_CAMBIA_JORNADA = No] La jornada de la Persona Trabajadora continúa en los términos pactados: {{JORNADA_RESUMEN}}.[FIN SI]

**CUARTA. Salario y prestaciones.** A partir de la fecha de efectos, el salario diario de la Persona Trabajadora es de ${{SALARIO_PERSONA}} ({{SALARIO_PERSONA_LETRA}})[SI PRESTACIONES_EXTRA no vacía] y sus prestaciones superiores a la ley son: {{PRESTACIONES_EXTRA}}[FIN SI].

[SI MOD_MODULO_ASCENSO = Sí]

**[ORDINAL]. Ascenso.**

[SI ASCENSO_TIPO = Temporal] La Persona Trabajadora ocupará el puesto de {{PUESTO_NUEVO}} de forma temporal, del {{MOD_FECHA_EFECTOS}} al {{ASCENSO_FECHA_FIN}}, por la causa siguiente: {{ASCENSO_CAUSA}}. Durante ese tiempo conserva la titularidad de su puesto de {{PUESTO_ANTERIOR}} y percibe el salario y las prestaciones del puesto que ocupa temporalmente. Si la causa termina antes, la Empresa se lo comunicará por escrito y la ocupación temporal concluirá en la fecha que señale. Al concluir, la Persona Trabajadora regresará a su puesto de {{PUESTO_ANTERIOR}}, con el salario, la jornada y las prestaciones vigentes para ese puesto en esa fecha. Como así se pacta desde ahora, el regreso no constituye una reducción de salario ni de condiciones. Si al llegar la fecha de fin la Persona Trabajadora continúa en el puesto por instrucción de la Empresa sin un nuevo convenio, el cambio se tendrá por definitivo.[FIN SI]

[SI ASCENSO_TIPO = Con periodo de adaptación] La Persona Trabajadora ocupará el puesto de {{PUESTO_NUEVO}} sujeta a un periodo de adaptación de {{ASCENSO_ADAPTACION_DIAS}} días naturales contados desde la fecha de efectos, durante el cual la Empresa le impartirá la capacitación siguiente: {{ASCENSO_CAPACITACION}}, y evaluará su desempeño en el puesto nuevo conforme a [SI PERFIL_MODALIDAD = Perfil de puesto]los indicadores del perfil de puesto (Anexo 1)[FIN SI][SI PERFIL_MODALIDAD = Lista de actividades]los criterios que le comunica por escrito con este convenio[FIN SI]. Durante el periodo, la Persona Trabajadora conserva la titularidad de su puesto de {{PUESTO_ANTERIOR}} y percibe el salario y las prestaciones del puesto nuevo. Si la evaluación es satisfactoria, o si el periodo concluye sin que la Empresa le comunique por escrito un resultado no satisfactorio, el cambio queda firme. Si la evaluación no es satisfactoria, la Empresa se lo comunicará por escrito, con el resultado, a más tardar el último día del periodo, y la Persona Trabajadora regresará a su puesto de {{PUESTO_ANTERIOR}} al día siguiente de esa comunicación, con el salario, la jornada y las prestaciones vigentes para ese puesto, lo que no constituye reducción de salario ni de condiciones porque así se pacta desde ahora. Este periodo no es un periodo de prueba ni de capacitación inicial: su resultado no afecta la relación de trabajo, que continúa en todo caso.[FIN SI]

[FIN SI]

[SI MOD_MODULO_CENTRO = Sí]

**[ORDINAL]. Centro de trabajo y ámbito geográfico.** A partir de la fecha de efectos, el centro de trabajo de la Persona Trabajadora es el ubicado en {{CT_DOMICILIO}}[SI REPSE_LUGAR_TIPO = Cliente], y presta sus servicios en las instalaciones del cliente {{CLIENTE_RAZON_SOCIAL}} ubicadas en {{CLIENTE_INSTALACION_DOMICILIO}}, conforme al oficio de asignación que se le entrega con este convenio[FIN SI], y su ámbito geográfico comprende {{CT_AMBITO}}, en lugar de {{CT_ANTERIOR}} y {{CT_AMBITO_ANTERIOR}}.[SI MOD_CAMBIO_RESIDENCIA = Sí] El cambio implica el cambio de residencia de la Persona Trabajadora, por lo que la Empresa le otorgará el apoyo siguiente: {{MOD_APOYO_TRASLADO}}.[FIN SI]

[FIN SI]

[SI MOD_MODULO_H = Sí]

**[ORDINAL]. Trabajo híbrido.** Las partes incorporan a la relación de trabajo la modalidad híbrida en los términos siguientes: [el sistema inserta, sin cambios de redacción, las cláusulas M-H.1 a M-H.8 de la biblioteca de módulos, con la numeración de este convenio]. A partir de la fecha de efectos se aplican también los apartados del contrato sobre los días en casa (horario, canales de comunicación y desconexión).

[FIN SI]

[SI MOD_MODULO_T = Sí]

**[ORDINAL]. Teletrabajo.** [SI TELE_ORIGEN = Cambio desde presencial]La Persona Trabajadora solicitó o aceptó por escrito el {{TELE_SOLICITUD_FECHA}} el cambio a la modalidad de teletrabajo.[FIN SI] Las partes pactan la modalidad de teletrabajo en los términos siguientes: [el sistema inserta, sin cambios de redacción, las cláusulas M-T.1 a M-T.11 de la biblioteca, conforme a su apartado 4.6]. Se agregan los Anexos T1, T2 y T3, que se firman con este convenio. [SI HIBRIDO_ACTIVO_ANTERIOR = Sí] Esta modalidad sustituye a la modalidad híbrida pactada anteriormente.[FIN SI]

[FIN SI]

[SI MOD_REGRESO_PRESENCIAL = Sí]

**[ORDINAL]. Regreso a la modalidad presencial.** A partir de la fecha de efectos, la Persona Trabajadora presta sus servicios de forma presencial en el centro de trabajo de la carátula[SI MOD_MODULO_CENTRO = Sí] o en el que señala este convenio[FIN SI], y queda sin efectos la modalidad {{MODALIDAD_ANTERIOR}}. El regreso no disminuye su salario ni sus demás condiciones de trabajo. La Persona Trabajadora devolverá el equipo que se le haya entregado solo para los días en casa, conforme al acta de devolución, y la Empresa dejará de cubrir el apoyo de gastos del domicilio desde esa fecha.

[FIN SI]

**[ORDINAL]. Documentos que se actualizan.** Con este convenio se entregan a la Persona Trabajadora los documentos siguientes, que forman parte de él: {{MOD_DOCUMENTOS_LISTA}}.

**[ORDINAL]. Seguridad social.** La Empresa presentará ante el Instituto Mexicano del Seguro Social y demás instituciones los avisos que deriven de este convenio, en los plazos legales.

**[ORDINAL]. Sin renuncia de derechos.** Este convenio no implica renuncia de los derechos de ninguna de las partes. Si alguna estipulación se considerara contraria a la ley, solo esa estipulación carecerá de efectos y las demás conservarán su validez.

**[ORDINAL]. Ejemplares.** La Persona Trabajadora recibe en este acto un ejemplar firmado de este convenio y de sus anexos.

Cierre y firma: bloque común. LA PERSONA TRABAJADORA · LA EMPRESA ({{REP_NOMBRE}}, {{REP_CARACTER}}).

**Notas para programación**
- Las cláusulas segunda a cuarta se imprimen siempre. La segunda y la tercera tienen variante «cambia» o «continúa». La cuarta solo enuncia el salario y las prestaciones vigentes desde la fecha de efectos, sin comparar con los anteriores ; el salario anterior queda en la ficha de condiciones y en la bitácora. Las demás cláusulas son condicionales y el sistema las numera en orden (ordinales), sin huecos.
- La validación del salario mínimo de la zona sigue en el sistema (6); el texto ya no la repite.
- `MOD_CAMBIA_*` se derivan de `MOD_CAMBIOS`. Las variables «_ANTERIOR» se toman de la versión vigente de la persona; las nuevas, de la versión nueva del catálogo o del evento.
- `MOD_DOCUMENTOS_LISTA` se arma con lo que el cambio dispara (8): perfil (Anexo 1), Anexos T1 a T3, carta responsiva, convenio de confidencialidad, oficio de asignación.
- Con `MOD_REDUCCION` = Sí: alerta a consultoría al generar y alerta interna de un mes desde la firma (8); `MOD_REDUCCION_ALERTA_FIN` = fecha de firma + 1 mes (mismo día del mes siguiente; si no existe, el último día del mes). Nada de esto se imprime ni se muestra a la Persona Trabajadora. Una reducción nunca se documenta por comunicado.
- La cláusula de ascenso solo se ofrece con cambio de puesto a categoría superior.
- No se envía a firma sin cálculo de salario mínimo y jornada máxima (6).

### 11.2 MOD-2. Comunicado de modificación de condiciones de trabajo

**COMUNICADO DE MODIFICACIÓN DE CONDICIONES DE TRABAJO** · Folio {{MOD_FOLIO}}

Bloque de datos de la persona.

La Empresa le comunica lo siguiente, con efectos a partir del {{MOD_FECHA_EFECTOS}}:

[SI MOD_TIPO contiene Aumento de salario] **Salario.** Su salario diario aumenta de ${{SALARIO_ANTERIOR}} a ${{SALARIO_NUEVO}} ({{SALARIO_NUEVO_LETRA}}).[SI MOD_FECHA_EFECTOS anterior a FECHA_FIRMA] La diferencia correspondiente al periodo transcurrido desde la fecha de efectos se le pagará en la nómina siguiente.[FIN SI] [FIN SI]

[SI MOD_TIPO contiene Salario mínimo] **Salario.** Por la entrada en vigor del nuevo salario mínimo, su salario diario se ajusta de ${{SALARIO_ANTERIOR}} a ${{SALARIO_NUEVO}} ({{SALARIO_NUEVO_LETRA}}). [FIN SI]

[SI MOD_TIPO contiene Mejora de prestaciones] **Prestaciones.** A sus prestaciones se agrega o mejora lo siguiente: {{PRESTACIONES_MEJORA}}. Se otorgan en los términos de {{PRESTACIONES_POLITICA}}. [FIN SI]

[SI MOD_TIPO contiene Centro de trabajo] **Centro de trabajo.** [SI MOD_CAMBIA_ADSCRIPCION = Sí]Su centro de trabajo será el ubicado en {{CT_DOMICILIO}}, en lugar de {{CT_ANTERIOR}}, dentro del ámbito geográfico pactado en su contrato.[FIN SI][SI MOD_CAMBIA_ADSCRIPCION = No]Prestará sus servicios en su centro de trabajo, ubicado en {{CT_DOMICILIO}}.[FIN SI] El cambio no modifica su puesto, jornada, salario ni prestaciones.[SI REPSE_LUGAR_TIPO_ANTERIOR = Cliente] A partir de esa fecha concluye su asignación a las instalaciones de {{CLIENTE_ANTERIOR}}.[FIN SI] [FIN SI]

[SI MOD_TIPO contiene Días en casa] **Días en casa.** [SI MOD_DIAS_CASA_TEMPORAL = Sí]De forma temporal, [SI MOD_DIAS_CASA_FIN tiene valor]hasta el {{MOD_DIAS_CASA_FIN}}[FIN SI][SI MOD_DIAS_CASA_FIN sin valor]hasta que avise en el portal que reanuda sus días en casa[FIN SI], presta sus servicios de forma presencial en su centro de trabajo. La modalidad híbrida pactada se conserva.[FIN SI][SI MOD_DIAS_CASA_TEMPORAL = No][SI HIBRIDO_REVOCACION = No]Sus días en casa serán {{TELE_DIAS}}, en lugar de {{TELE_DIAS_ANTERIOR}}, equivalentes a {{PORC_TIEMPO_DOMICILIO}}% del tiempo de su jornada.[FIN SI][SI HIBRIDO_REVOCACION = Sí]Queda sin efectos la modalidad híbrida y, a partir de esa fecha, presta sus servicios de forma presencial en su centro de trabajo.[FIN SI][FIN SI][SI MOD_DIAS_CASA_CAUSA = Operación] La causa es la siguiente: {{MOD_DIAS_CASA_CAUSA_TEXTO}}.[FIN SI][SI MOD_DIAS_CASA_CAUSA = Falta de condiciones] La causa es que se repitió el incumplimiento de una de las condiciones de la modalidad que se le recordó con el folio {{MOD_DIAS_CASA_RECORDATORIO}}. Esta decisión no es una medida disciplinaria.[FIN SI][SI MOD_DIAS_CASA_CAUSA = Petición de la Persona Trabajadora] El cambio atiende su petición.[FIN SI][SI MOD_DIAS_CASA_CAUSA ≠ Petición de la Persona Trabajadora] El aviso se da con {{TELE_AVISO_DIAS}} días de anticipación conforme a la cláusula de ajuste de la modalidad híbrida de su contrato[SI MOD_CAUSA_URGENTE = Sí], salvo por la causa urgente siguiente: {{MOD_CAUSA_URGENTE_TEXTO}}[FIN SI].[FIN SI] El cambio no disminuye su salario ni sus demás condiciones de trabajo. [FIN SI]

[SI MOD_TIPO contiene Reversibilidad] **Regreso a la modalidad presencial.** Conforme a la cláusula de reversibilidad de la modalidad de teletrabajo de su contrato, [SI REVERSIBILIDAD_ORIGEN = Empresa]la Empresa le comunica su decisión de que regrese[FIN SI][SI REVERSIBILIDAD_ORIGEN = Persona Trabajadora]la Empresa atiende su solicitud del {{REVERSIBILIDAD_SOLICITUD_FECHA}} de regresar[FIN SI] a la modalidad presencial en el centro de trabajo ubicado en {{CT_DOMICILIO}}, con {{TELE_AVISO_DIAS}} días de anticipación. El regreso no disminuye su salario ni sus demás condiciones de trabajo. El equipo entregado solo para el teletrabajo se devuelve conforme al acta de devolución, y el apoyo de gastos concluye en esa fecha. [FIN SI]

[SI MOD_TIPO contiene Reducción de horas] **Jornada.** Su jornada se reduce de {{HORAS_SEMANA_ANTERIOR}} a {{HORAS_SEMANA}} horas semanales, con el horario {{HORARIO}}, sin disminución de su salario ni de sus prestaciones. [FIN SI]

[SI MOD_TIPO contiene Ajuste legal de jornada] **Jornada.** Por la reducción de la jornada máxima que establece la ley, su horario se ajusta a {{HORARIO}}, con una duración semanal de {{HORAS_SEMANA}} horas, sin disminución de su salario ni de sus prestaciones, conforme al reglamento interior de trabajo. [FIN SI]

Las condiciones de trabajo que este comunicado no menciona continúan en los términos de su contrato.

Cierre y firma: bloque común; la Persona Trabajadora firma de recibido. Por la Empresa, RH designado. Bloque de negativa a firmar.

**Notas para programación**
- `MOD_TIPO` es selección múltiple; un comunicado puede llevar varios apartados con la misma fecha de efectos.
- Los apartados solo admiten cambios que no reducen condiciones (6). El de días en casa solo con módulo H vigente y sin rebasar el 40 %; el de reversibilidad solo con módulo T vigente.
- (1.6) «Días en casa»: `MOD_DIAS_CASA_CAUSA` no aplica a un aumento de días; en ese caso no se imprime causa. Con `MOD_DIAS_CASA_TEMPORAL` = Sí la versión de condiciones no cambia; el módulo 9 lee las fechas. El regreso definitivo por petición urgente se documenta con MOD-1.
- «Ajuste legal de jornada» lo genera el lote del RIT (2.6 de su especificación); es el «comunicado de horarios ajustados».
- «Centro de trabajo»: `MOD_CAMBIA_ADSCRIPCION` = Sí si cambia el centro de adscripción; con No (regreso de las instalaciones de un cliente a su centro de adscripción), imprime la variante «Prestará sus servicios en su centro de trabajo» (Nota de Cerebro, 01/12/2026).
- La negativa a firmar de recibido no impide los efectos.

### 11.3 MOD-4. Oficio de reasignación (REPSE)

**OFICIO DE ASIGNACIÓN** · Folio {{MOD_FOLIO}}

Bloque de datos de la persona.

Conforme a la cláusula de asignación de su contrato, la Empresa le comunica su asignación siguiente:

| Concepto | Dato |
| --- | --- |
| Cliente (razón social y RFC) | {{CLIENTE_RAZON_SOCIAL}} / {{CLIENTE_RFC}} |
| Contrato de servicios (fecha y número) | {{SERVICIO_CONTRATO_FECHA}} |
| Actividad especializada | {{CLIENTE_ACTIVIDAD_REPSE}} |
| Lugar de prestación | {{CLIENTE_INSTALACION_DOMICILIO}} |
| Fecha de inicio de la asignación | {{ASIGNACION_INICIO}} |
| Asignación que sustituye | [SI CLIENTE_ANTERIOR no vacía]{{CLIENTE_ANTERIOR}}, {{CLIENTE_INSTALACION_ANTERIOR}}[FIN SI][SI CLIENTE_ANTERIOR vacía]Domicilio de la Empresa[FIN SI] |

1. **Condiciones.** La asignación corresponde a su puesto, se encuentra dentro del ámbito geográfico de su contrato y no modifica su jornada, salario ni prestaciones.
2. **Dirección del trabajo.** Las instrucciones sobre sus funciones, horario y disciplina las da únicamente la Empresa, por conducto de las personas que ella designe. Si recibe instrucciones directas del cliente, infórmelas de inmediato a la Empresa.
3. **Lineamientos del cliente.** [SI CLIENTE_LINEAMIENTOS_ENTREGA no vacía]Con este oficio se le entregan las políticas de servicio al cliente de la Empresa y los lineamientos del cliente, que debe observar.[FIN SI] Cumplirá además las reglas de acceso y seguridad de las instalaciones del cliente.
4. **Aviso.** Esta asignación se le comunica con {{ASIGNACION_AVISO_DIAS}} días de anticipación[SI ASIGNACION_URGENTE = Sí], salvo por la causa urgente siguiente: {{ASIGNACION_URGENTE_TEXTO}}[FIN SI].

Declaración de la Empresa: el servicio no forma parte del objeto social ni de la actividad económica preponderante del cliente, conforme a la declaración de este de fecha {{CLIENTE_DECLARACION_FECHA}}.

Cierre y firma: bloque común; la Persona Trabajadora firma de recibido. Por la Empresa, RH designado. Bloque de negativa a firmar.

**Notas para programación**
- Toma el formato del oficio inicial (biblioteca 2.3) y agrega la asignación que sustituye, las condiciones y el aviso.
- Con cambio fuera del ámbito, el sistema no genera el oficio solo: genera MOD-1 con módulo de centro y el oficio como anexo.
- Validaciones de la biblioteca 2.4 (estado del registro, actividad registrada, contrato, confirmación de objeto social con soporte, alerta de puesto que replica uno del cliente).
- Con Axia REPSE activa, `SERVICIO_CONTRATO_FECHA` y `CLIENTE_DECLARACION_FECHA` salen del contrato elegido y la confirmación del objeto social no se pide de nuevo.

### 11.4 MOD-5. Constancia de reasignación temporal

**CONSTANCIA DE REASIGNACIÓN TEMPORAL** · Folio {{MOD_FOLIO}}

Bloque de datos de la persona.

1. **Causa.** [SI REASIGNACION_CAUSA = Embarazo]La Persona Trabajadora informó su embarazo y su puesto se encuentra en un área en que se presentan condiciones de riesgo para ese estado, conforme al reglamento interior de trabajo.[FIN SI][SI REASIGNACION_CAUSA = Lactancia]La Persona Trabajadora se encuentra en periodo de lactancia y su puesto se encuentra en un área en que se presentan condiciones de riesgo para ese estado, conforme al reglamento interior de trabajo.[FIN SI][SI REASIGNACION_CAUSA = Falta de documentos]La Persona Trabajadora no cuenta con {{SUSP_DOCUMENTO}}, que su puesto exige, y la Empresa le ofrece desempeñar temporalmente otras funciones que no lo requieren, mientras lo regulariza.[FIN SI][SI REASIGNACION_CAUSA = Incapacidad temporal para el puesto]Conforme a {{REASIGNACION_SOPORTE}}, la Persona Trabajadora no puede desempeñar temporalmente las funciones de su puesto, pero sí otras.[FIN SI]

2. **Funciones temporales.** Del {{REASIGNACION_INICIO}} [SI REASIGNACION_FIN no vacía]al {{REASIGNACION_FIN}}[FIN SI][SI REASIGNACION_FIN vacía]hasta que cese la causa[FIN SI], la Persona Trabajadora desempeñará las funciones siguientes: {{REASIGNACION_FUNCIONES}}, en {{REASIGNACION_LUGAR}}, con el horario {{REASIGNACION_HORARIO}}.

3. **Condiciones.** La reasignación no disminuye su salario ni sus prestaciones, no modifica su puesto ni su antigüedad y no es una medida disciplinaria. [SI REASIGNACION_CAUSA = Falta de documentos]Mientras desempeñe estas funciones no se suspende la relación de trabajo. La reasignación no modifica el plazo que la ley señala para regularizar su situación, que vence el {{SUSP_LIMITE}}.[FIN SI]

4. **Regreso.** Al concluir la causa, la Persona Trabajadora regresa a su puesto y funciones, lo que la Empresa le confirmará por escrito.

5. **Confidencialidad.** [SI REASIGNACION_CAUSA ≠ Falta de documentos]La causa de la reasignación es información confidencial y solo la conocen Recursos Humanos y quien deba conocerla para organizar el trabajo.[FIN SI]

Cierre y firma: bloque común; la Persona Trabajadora firma de recibido. Por la Empresa, RH designado. Bloque de negativa a firmar.

**Notas para programación**
- No cambia la versión de condiciones de la persona (5); nómina sigue igual.
- Embarazo y lactancia: se genera desde el aviso del art. 65 del RIT o desde B1; alerta a RH y al análisis de jornada si el horario cambia (sin horas extra ni trabajo nocturno, conforme al capítulo X del RIT).
- Falta de documentos: solo con D4 registrado y antes de generar SUS-2. Al quedar Vigente, el módulo 5 envía al módulo de permisos `D4_REUBICACION` = Sí; al concluir la reasignación (regularización, fin capturado o cancelación), envía `D4_REUBICACION_FIN`. Mientras dure, el módulo de permisos no genera SUS-2, el evento queda «Con reubicación», los días se pagan y cuentan como trabajados, y el plazo de dos meses sigue corriendo desde `SUSP_CONOCIMIENTO_FECHA` (registro 4.9). Si la reubicación termina sin regularizar, el módulo de permisos genera SUS-2 desde esa fecha.
- La causa nunca se describe con diagnósticos. Acceso a la causa y al soporte: sección 10, «Datos sensibles».
- `REASIGNACION_CENTRO` distinto del centro titular agrega renglones a `PERSONA_CENTRO_HISTORIAL` al quedar Vigente y al concluir (5).

### 11.5 ACT-1. Registro de actualización anual de datos y beneficiarios

Se abre una vez al año, en `ACTUALIZACION_ANUAL_MES`, para todas las personas activas, y al reincorporarse de una suspensión si la confirmación tiene más de 12 meses (SUS-3). No se firma: la persona confirma en la Plataforma y RH valida.

La Persona Trabajadora hace constar, en la fecha de este registro, lo siguiente:

- **Datos de contacto.** Confirma o actualiza su domicilio, teléfono, correo electrónico personal, estado civil y contacto para emergencias: {{ACT_DATOS_RESUMEN}}.[SI ACT_CAMBIO_CORREO_TELEFONO = Sí] El cambio de correo electrónico o de teléfono surte efectos cuando Recursos Humanos verifica su identidad y la Persona Trabajadora lo confirma con un código de verificación.[FIN SI]
- **Beneficiarios.** [SI ACT_BENEFICIARIOS = Sin cambios]Confirma su designación de beneficiarios de fecha {{BENEF_DESIGNACION_FECHA}}.[FIN SI][SI ACT_BENEFICIARIOS = Con cambios]Actualiza su designación de beneficiarios, que firma en este acto en el formato de designación.[FIN SI]
- **Cuenta de pago.** [SI ACT_CAMBIO_CUENTA = Sí]Solicita el cambio de la cuenta para el pago de su salario, que surtirá efectos cuando lo confirme por escrito conforme a su contrato.[FIN SI][SI ACT_CAMBIO_CUENTA = No]Confirma la cuenta registrada para el pago de su salario.[FIN SI]
- **Declaración.** Declara que los datos registrados son correctos y que comunicará cualquier cambio dentro del plazo de su contrato.

[SI SALIDA = Constancia] Confirmado por la Persona Trabajadora en la Plataforma el {{CONFIRMACION_FECHAHORA}} y validado por {{FIRMA_EMPRESA_NOMBRE}}. [FIN SI]
[SI SALIDA = Respaldo] Formato de respaldo. Recursos Humanos lo captura en la Plataforma el mismo día y conserva el original. [FIN SI]

**Notas para programación**
- Al validar, el sistema actualiza `BENEF_CONFIRMACION_FECHA` (la usan el pago a beneficiarios del módulo 4 y SUS-3).
- Cambio de correo o teléfono: flujo 5.7 de la especificación de firma electrónica. Cambio de beneficiarios: genera la designación del kit para firma.
- Recordatorios a la persona a los 15 y 30 días de abierta la campaña; sin respuesta a los 45, alerta a RH.
- Coincide con la revisión anual de perfiles (registro 4.3 bis): en el mismo mes se abre la alerta de revisión de perfiles para RH.
- No incluye datos de salud ni escolaridad.

### 11.6 MOD-6. Aviso de sustitución patronal

**AVISO DE SUSTITUCIÓN PATRONAL** · Folio {{MOD_FOLIO}}

Bloque de datos de la persona.

1. **Sustitución.** A partir del {{SUST_FECHA}}, {{SUST_SUSTITUTO_RAZON_SOCIAL}} sustituye a {{SUST_SUSTITUIDO_RAZON_SOCIAL}} como patrón en la relación de trabajo de la Persona Trabajadora, con motivo de la transmisión de [SI SUST_ALCANCE = Empresa]la empresa[FIN SI][SI SUST_ALCANCE = Establecimiento]el establecimiento ubicado en {{CT_DOMICILIO}}[FIN SI] y de los bienes destinados a su operación.
2. **Continuidad.** La sustitución no termina ni interrumpe la relación de trabajo, y la Persona Trabajadora no firma un contrato nuevo. Conserva su puesto, su salario, su jornada, sus prestaciones, su centro de trabajo y las demás condiciones pactadas en su contrato y en sus convenios, así como su antigüedad, que se cuenta desde el {{FECHA_INICIO}}.
3. **Pagos y seguridad social.** A partir de esa fecha, {{SUST_SUSTITUTO_RAZON_SOCIAL}} (RFC {{SUST_SUSTITUTO_RFC}}) le paga el salario y las prestaciones, emite sus recibos de nómina y la registra ante el Instituto Mexicano del Seguro Social con el registro patronal {{SUST_SUSTITUTO_REG_PATRONAL}}. Las vacaciones, la prima vacacional, el aguinaldo y las demás prestaciones que dependen de la antigüedad se calculan con toda la antigüedad reconocida.
4. **Responsabilidad de los patrones.** {{SUST_SUSTITUIDO_RAZON_SOCIAL}} responde solidariamente con {{SUST_SUSTITUTO_RAZON_SOCIAL}} de las obligaciones derivadas de la relación de trabajo y de la ley nacidas antes del {{SUST_FECHA}}, durante seis meses contados desde la fecha en que se le da este aviso. Concluido ese plazo, solo responde {{SUST_SUSTITUTO_RAZON_SOCIAL}}.
5. **Datos personales.** Su expediente y sus datos personales pasan a {{SUST_SUSTITUTO_RAZON_SOCIAL}} solo para continuar la relación de trabajo. Con este aviso recibe el aviso de privacidad de {{SUST_SUSTITUTO_RAZON_SOCIAL}}.
6. **Recibo.** La firma de la Persona Trabajadora solo acredita que recibió este aviso en la fecha indicada.

Cierre y firma: bloque común; la Persona Trabajadora firma de recibido. Firman por los dos patrones sus representantes: por la Empresa, {{REP_NOMBRE}}, {{REP_CARACTER}}; por el otro patrón, {{SUST_OTRO_REP_NOMBRE}}, {{SUST_OTRO_REP_CARACTER}}. Bloque de negativa a firmar.

[SI SINDICATO = Sí] **Aviso al sindicato.** Variante dirigida a {{SINDICATO_NOMBRE}}, por conducto de {{SINDICATO_REPRESENTANTE}}, con los apartados 1, 2 y 4 redactados para «las personas trabajadoras de la lista anexa» y la mención de que la sustitución no afecta el contrato colectivo de trabajo. Anexo: lista de personas con nombre, puesto y fecha de ingreso. Firma de recibido del representante sindical. [FIN SI]

**Notas para programación**
- Lo genera el evento de empresa (3.6): un MOD-6 por cada persona activa del alcance, incluidas las suspendidas, incapacitadas o con licencia (4.4). Con `SINDICATO` = Sí, además el aviso al sindicato.
- `SUST_SUSTITUIDO_*` y `SUST_SUSTITUTO_*` se derivan de `SUST_ROL`: los datos de la Empresa salen de su configuración (`PATRON_RAZON_SOCIAL`, `PATRON_RFC`, registro patronal del centro de adscripción) y los del otro patrón, del evento.
- `SUST_AVISO_FECHA`: fecha del acuse o de la negativa ante testigos; con sindicato, la primera entre esa y el acuse sindical. `SUST_SOLIDARIA_FIN` = `SUST_AVISO_FECHA` + 6 meses (mismo día; si no existe, el último del mes). Se muestran en el expediente.
- No genera MOD-1 ni MOD-2. Si el sustituto cambiará alguna condición, se hace después, con el instrumento de la matriz.
- Con la sustitución se revisan, en sus módulos: carátula del contrato en el expediente (patrón y registro patronal), depósito del RIT, firmantes designados, integración de las comisiones mixtas y avisos de privacidad.

---

## 12. Diccionario de variables

### 12.1 Reutilizadas

- Del contrato y el kit: `PATRON_RAZON_SOCIAL`, `REP_NOMBRE`, `REP_CARACTER`, `TRAB_NOMBRE`, `TRAB_CURP`, `TRAB_EMAIL`, `TIPO_RELACION_TEXTO`, `FECHA_INICIO`, `CONTRATO_FECHA` (derivada), `PUESTO`, `AREA`, `CLASIFICACION`, `PUESTO_DIRECCION_TECNICO`, `PERFIL_MODALIDAD`, `PERFIL_CLAVE`, `PERFIL_VERSION`, `ACTIVIDADES_PRINCIPALES`, `PERFIL_AVISO_DIAS`, `PRESTACIONES_EXTRA`, `JORNADA_TIPO`, `DIAS_LABORADOS`, `HORARIO`, `HORAS_SEMANA`, `DESCANSO_SEMANAL`, `DESCANSO_MINUTOS`, `JORNADA_RESUMEN`, `PERIODICIDAD`, `CT_DOMICILIO` (centro de adscripción, obligatorio siempre), `CT_AMBITO`, `NIVEL_ACCESO_INFO`, `FIRMA_MODALIDAD`, `TIPO_FIRMA`, `CLAUSULA_FIRMA_ELECTRONICA`, `FIRMA_SELLO_TRAB`, `FIRMA_SELLO_EMPRESA`, `LUGAR_FIRMA`, `FECHA_FIRMA`, `BENEF_DESIGNACION_FECHA`, `BENEF_CONFIRMACION_FECHA`.
- De la biblioteca: `TELE_DIAS`, `PORC_TIEMPO_DOMICILIO`, `TELE_AVISO_DIAS`, `TELE_ORIGEN`, `TELE_SOLICITUD_FECHA`, `HIBRIDO_ORIGEN`, `HIBRIDO_APOYO_MODO`, `HIBRIDO_APOYO_MONTO`, `REPSE_LUGAR_TIPO`, `ASIGNACION_AVISO_DIAS`, `ASIGNACION_INICIO`, `CLIENTE_RAZON_SOCIAL`, `CLIENTE_RFC`, `CLIENTE_INSTALACION_DOMICILIO`, `SERVICIO_CONTRATO_FECHA`, `CLIENTE_ACTIVIDAD_REPSE`, `CLIENTE_DECLARACION_FECHA`, `CLIENTE_LINEAMIENTOS_ENTREGA`, `ASIGNACION_CONTRATOS` (con `ASIGNACION_ACTIVIDAD` y `ASIGNACION_FIN`; este módulo la alimenta); de Axia REPSE, solo si está activa: `REPSE_ESTADO` (sin ella la calcula el sistema), `REPSE_RENOVACION_FECHA`, `REPSE_RENOVACION_FOLIO`, `REPSE_CONTRATOS`, `REPSE_CONTRATO_ESTADO` y `REPSE_CONTRATO_ACTIVIDADES`; cláusulas M-H.1 a M-H.8 y M-T.1 a M-T.11 y Anexos T1 a T3.
- De firma electrónica: `FIRMANTES_EMPRESA`, `FIRMA_EMPRESA_NOMBRE`, `FIRMA_EMPRESA_CARGO`, `FIRMA_EMPRESA_DOC`.
- De permisos: bloques comunes, `SALIDA`, `CONSTANCIA_FECHA`, `CONFIRMACION_FECHAHORA`, `NEGATIVA_FIRMA`, `TESTIGO_1_NOMBRE`, `TESTIGO_2_NOMBRE`, `FECHA_ENVIO`, `SUSP_DOCUMENTO`, `SUSP_CONOCIMIENTO_FECHA`, `SUSP_LIMITE`.
- Del diccionario único y del registro: `PUESTO_SALARIO_BASE`, `CENTRO_ZONA_SM`, `CLIENTE_INSTALACION_ZONA_SM`, `CENTRO_REGISTRO_PATRONAL`, `CLIENTE_INSTALACION_CENTRO` (sustituye a `CLIENTE_INSTALACION_REG_PATRONAL`, 01/12/2026), `REPSE_APLICA`, `EMBARAZO_INFORMADO_FECHA`, `DATOS_SENSIBLES_ACCESO`, `PERSONA_CENTRO_HISTORIAL` (este módulo la alimenta) y `CENTRO_PLANTILLA_NUM` (no la modifica).
- Globales: tablas de salarios mínimos por zona y de jornada máxima por año; calendario de días inhábiles.

### 12.2 Variables del módulo

| Variable | Nivel | Tipo | Validación u omisión | Activa |
| --- | --- | --- | --- | --- |
| SALARIO_PERSONA / SALARIO_PERSONA_LETRA | A, V / S | Moneda / texto | Por omisión `PUESTO_SALARIO_BASE`; ≥ mínimo de la zona del lugar donde se trabaja (6); menor que el vigente solo por MOD-1. Letra: «… pesos NN/100 M.N.» (0) | MOD-1 cláusula cuarta; nómina y demás módulos |
| PUESTO_VERSION, PERFIL_VERSION, JORNADA_VERSION, PRESTACIONES_VERSION | O (catálogo versionado) / S (persona) | Identificador | Cambian solo con un evento Vigente | Todos los módulos (5) |
| ACTUALIZACION_ANUAL_MES | E | Mes | Obligatoria | Campaña ACT-1; alerta de revisión de perfiles |
| INCAPACIDAD_PARCIAL / INCAPACIDAD_PARCIAL_FECHA | V (al cerrar C2, módulo de permisos) | Sí/No / fecha | Fecha obligatoria con Sí | Situación protegida; casilla de readaptación; antecedente de readaptación |
| CATALOGO_CAMBIO_ID / CATALOGO_CAMBIO_FECHA | S | Identificador / fecha | Uno por cambio del catálogo | Lote; antecedente II de MOD-1 |
| MOD_FOLIO | S | Texto | Único por empresa | Todos los documentos |
| MOD_ESTADO | S | Sección 4.1 | — | Flujo |
| MOD_CAMBIOS | V | Selección múltiple (3.1) | Al menos uno | Instrumento y derivadas |
| MOD_CAMBIA_PUESTO, MOD_CAMBIA_JORNADA, MOD_CAMBIA_SALARIO, MOD_CAMBIA_PRESTACIONES | S | Sí/No | De MOD_CAMBIOS | MOD-1 cláusulas segunda y tercera; alertas |
| MOD_CAMBIA_ADSCRIPCION (nueva, 01/12/2026) | S | Sí/No | Sí si el `CT_DOMICILIO` nuevo es distinto de `CT_ANTERIOR` | MOD-2 «Centro de trabajo» (variante); alerta de registro patronal (8) |
| MOD_REDUCCION / MOD_REDUCCION_CONCEPTOS | S | Sí/No / texto | Sí si algún valor nuevo es menor que el vigente | Instrumento MOD-1; alertas internas; no se imprime |
| MOD_REDUCCION_ALERTA_FIN | S | Fecha | Firma de MOD-1 + 1 mes (mismo día del mes siguiente; si no existe, el último día del mes) | Alerta interna (8) |
| MOD_FIRMA_FECHA | B | Fecha | De la bitácora de firma | Alerta interna |
| MOD_READAPTACION (01/12/2026) | V | Casilla Sí/No | Solo aparece con `INCAPACIDAD_PARCIAL` = Sí | MOD-1 antecedente II; situación protegida |
| MOD_LOTE_CATALOGO (01/12/2026) | S | Sí/No | Sí cuando MOD-1 sale de un lote del catálogo | MOD-1 antecedente II |
| MOD_FECHA_EFECTOS | V | Fecha | Reglas de 6 | Todos |
| MOD_CONVENIOS_PREVIOS | S | Lista de fechas | Del expediente | MOD-1 antecedente I |
| PUESTO_NUEVO, AREA_NUEVA, CLASIFICACION_NUEVA / PUESTO_ANTERIOR | V (del catálogo) / S | Texto | Del organigrama | MOD-1 cláusulas segunda y de ascenso |
| JORNADA_TIPO_ANTERIOR, DIAS_LABORADOS_ANTERIOR, HORARIO_ANTERIOR, HORAS_SEMANA_ANTERIOR, DESCANSO_ANTERIOR, DESCANSO_MINUTOS_ANTERIOR / DESCANSO_SEMANAL_TEXTO | S | Texto | De la versión vigente y de la nueva | MOD-1 cláusula tercera |
| SALARIO_ANTERIOR / SALARIO_NUEVO / SALARIO_NUEVO_LETRA | S / V / S | Moneda / texto | Letra con la misma función que SALARIO_PERSONA_LETRA (0) | MOD-2; ficha y bitácora (no se imprimen en MOD-1) |
| MOD_MODULO_ASCENSO / ASCENSO_TIPO | S / V | Sí/No / Temporal · Con periodo de adaptación | Solo con cambio a categoría superior | Cláusula de ascenso |
| ASCENSO_FECHA_FIN / ASCENSO_CAUSA | V | Fecha / texto | Obligatorios con Temporal; fin > efectos | Cláusula de ascenso; alertas |
| ASCENSO_ADAPTACION_DIAS / ASCENSO_CAPACITACION | V | Entero / texto | 1 a 90; hasta 180 con PUESTO_DIRECCION_TECNICO distinto de No en el puesto nuevo (06/12/2026); capacitación obligatoria | Cláusula de ascenso; alertas |
| ASCENSO_RESULTADO / ASCENSO_RESULTADO_FECHA / ASCENSO_ESTADO | V / V / S | Satisfactorio · No satisfactorio / fecha / 4.2 | No satisfactorio: comunicado escrito a más tardar el último día | Regreso o firmeza |
| MOD_MODULO_CENTRO, CT_ANTERIOR, CT_AMBITO_ANTERIOR | S | Sí/No / texto | Sí si el centro de adscripción nuevo está fuera de CT_AMBITO | Cláusula de centro |
| MOD_CAMBIO_RESIDENCIA / MOD_APOYO_TRASLADO | V | Sí/No / texto | Apoyo obligatorio con Sí | Cláusula de centro |
| MOD_MODULO_H, MOD_MODULO_T, MOD_REGRESO_PRESENCIAL, MODALIDAD_ANTERIOR, HIBRIDO_ACTIVO_ANTERIOR | S | Sí/No / texto | De los días en casa capturados y la modalidad vigente | Cláusulas de modalidad |
| MOD_DOCUMENTOS_LISTA | S | Lista | Documentos que dispara el cambio (8) | MOD-1 cláusula de documentos |
| MOD_TIPO | V | Aumento de salario · Salario mínimo · Mejora de prestaciones · Centro de trabajo · Días en casa · Reversibilidad · Reducción de horas · Ajuste legal de jornada | Selección múltiple; solo cambios que no reducen | MOD-2 |
| PRESTACIONES_MEJORA / PRESTACIONES_POLITICA | V | Texto | Obligatorios con Mejora de prestaciones | MOD-2 |
| TELE_DIAS_ANTERIOR / HIBRIDO_REVOCACION | S / V | Texto / Sí/No | — | MOD-2 |
| MOD_DIAS_CASA_CAUSA (1.6) | V | Operación · Falta de condiciones · Petición de la Persona Trabajadora | Obligatoria al reducir o dejar sin efecto; precarga de `COMPLIANCE_HIB_TERMINACION`; «Falta de condiciones» solo con Axia Compliance activa | MOD-2, días en casa |
| MOD_DIAS_CASA_CAUSA_TEXTO (1.6) | V | Texto | Obligatorio con Operación | MOD-2, días en casa |
| MOD_DIAS_CASA_RECORDATORIO (1.6) | S | Folio | El COMP-HR repetido que habilita la causa | MOD-2, días en casa |
| MOD_DIAS_CASA_TEMPORAL / MOD_DIAS_CASA_FIN (1.6) | V | Sí/No / fecha | No por omisión; Sí solo con Petición de la Persona Trabajadora; la fecha puede quedar vacía | MOD-2, días en casa; módulo 9 |
| MOD_CAUSA_URGENTE / MOD_CAUSA_URGENTE_TEXTO | V | Sí/No / texto | Texto obligatorio con Sí | MOD-2 |
| REVERSIBILIDAD_ORIGEN / REVERSIBILIDAD_SOLICITUD_FECHA | V | Empresa · Persona Trabajadora / fecha | Fecha obligatoria con Persona Trabajadora | MOD-2 |
| REPSE_LUGAR_TIPO_ANTERIOR, CLIENTE_ANTERIOR, CLIENTE_INSTALACION_ANTERIOR | S | Texto | De la asignación vigente | MOD-2, MOD-4 |
| ASIGNACION_URGENTE / ASIGNACION_URGENTE_TEXTO | V | Sí/No / texto | Texto obligatorio con Sí | MOD-4 |
| REASIGNACION_CAUSA | V | Embarazo · Lactancia · Falta de documentos · Incapacidad temporal para el puesto | Sin valor por omisión | MOD-5 |
| REASIGNACION_INICIO / REASIGNACION_FIN | V | Fecha | Fin opcional («hasta que cese la causa») | MOD-5; alertas |
| REASIGNACION_CENTRO | V | Centro del catálogo o instalación del cliente REPSE | Obligatoria; por omisión el centro titular; zona del salario mínimo (6) | Precarga REASIGNACION_LUGAR; PERSONA_CENTRO_HISTORIAL (5); no se imprime |
| REASIGNACION_FUNCIONES / REASIGNACION_LUGAR / REASIGNACION_HORARIO | V | Texto | Obligatorios; REASIGNACION_LUGAR precargado con REASIGNACION_CENTRO y completado con el área; horario validado contra el capítulo X del RIT en embarazo y lactancia | MOD-5; módulo 9 |
| REASIGNACION_SOPORTE | V | Texto + archivo | Obligatorio con Incapacidad temporal; sin diagnóstico | MOD-5 |
| D4_REUBICACION / D4_REUBICACION_FIN | S (las entrega este módulo al de permisos) | Sí/No / fecha | Sí al quedar Vigente un MOD-5 con causa «Falta de documentos»; fin = fecha en que concluye la reasignación | Evento D4 «Con reubicación»; SUS-2 desde el fin si no se regularizó |
| MOD_CONFIRMACION_PROTEGIDA | V | Usuario, fecha y hora | Obligatoria con situación protegida | No se imprime |
| ACT_ESTADO | S | 4.3 | — | Campaña |
| ACT_DATOS_RESUMEN | S | Texto | Datos confirmados o actualizados | ACT-1 |
| ACT_BENEFICIARIOS | V (Plataforma) | Sin cambios · Con cambios | — | ACT-1; designación del kit |
| ACT_CAMBIO_CORREO_TELEFONO / ACT_CAMBIO_CUENTA | S | Sí/No | — | ACT-1; flujo de verificación |
| SUST_ROL / SUST_FECHA / SUST_ALCANCE / SUST_CENTROS (1.4) | E (evento de empresa) | Sustituida · Sustituta / fecha / Empresa · Establecimiento / centros del catálogo | Obligatorias; `SUST_CENTROS` con Establecimiento | MOD-6, apartado 1; alcance del lote |
| SUST_OTRO_RAZON_SOCIAL, SUST_OTRO_RFC, SUST_OTRO_REG_PATRONAL, SUST_OTRO_REP_NOMBRE, SUST_OTRO_REP_CARACTER (1.4) | E (evento de empresa) | Texto | Obligatorias; RFC de 12 o 13 caracteres | MOD-6 y firma |
| SUST_SUSTITUIDO_RAZON_SOCIAL, SUST_SUSTITUTO_RAZON_SOCIAL, SUST_SUSTITUTO_RFC, SUST_SUSTITUTO_REG_PATRONAL (1.4) | S | Texto | Derivadas de `SUST_ROL` | MOD-6 |
| SUST_BIENES_CONFIRMACION / SUST_BIENES_SOPORTE (1.4) | E (evento de empresa) | Sí/No / archivo | Sí y soporte obligatorios; sin ellos, bloqueo (6) | No se imprimen |
| SUST_AVISO_ESTADO, SUST_AVISO_FECHA, SUST_SOLIDARIA_FIN (1.4) | S (por persona) | 4.4 / fecha / fecha | 11.6, notas | Expediente; alertas (8) |

### 12.3 Eliminadas (no programar)

`MOD3_DESCRIPCION`, `MOD_INCONFORMIDAD_LIMITE`, `MOD_INCONFORMIDAD_FECHA`, `MOD_INCONFORMIDAD_TEXTO`, `MOD_INCONFORMIDAD_DECISION`, `MOD_INCONFORMIDAD_RESPUESTA`, `MOD_REDUCCION_CONTRAPRESTACION` y los documentos MOD-3 y MOD-1R. No existe el botón «Manifestar inconformidad». Desde el 01/12/2026: `MOD_ORIGEN`, `MOD_SOLICITUD_FECHA` y `MOD_MOTIVO`; y, en este módulo, `CLIENTE_INSTALACION_REG_PATRONAL` (sustituida por `CLIENTE_INSTALACION_CENTRO`).

---

## 13. Dependencias y encargos

Estado al 01/12/2026, según el registro de decisiones y el mapa del PMV; filas (1.4) al 19/12/2026.

| Pieza | Qué necesita este módulo | Estado |
| --- | --- | --- |
| Organigrama y catálogo de jornadas | Versionado por elemento y liga de cada persona a su versión | Registrado (registro, sección 2, 15/11/2026) |
| Alta | `SALARIO_PERSONA` con precarga de `PUESTO_SALARIO_BASE`; `REPSE_APLICA`; `CT_DOMICILIO` obligatorio siempre (centro de adscripción); `EMBARAZO_INFORMADO_FECHA` en el expediente | Registrado (sección 2, decisiones P4 y P7, 21/11/2026; centro de adscripción, 01/12/2026; 4.8, 20/11/2026) |
| Catálogos de centros y de clientes REPSE | `CENTRO_ZONA_SM`, `CLIENTE_INSTALACION_ZONA_SM`, `CENTRO_REGISTRO_PATRONAL`, `CLIENTE_INSTALACION_CENTRO` | Registrado (decisiones P1 y P3, 21/11/2026; `CLIENTE_INSTALACION_CENTRO`, 01/12/2026) |
| Historial de centros | `PERSONA_CENTRO_HISTORIAL`, que alimentan el alta, este módulo y el módulo 4 | Registrado (sección 2, 30/11 y 01/12/2026); aplicado en esta versión |
| Datos sensibles | `DATOS_SENSIBLES_ACCESO`, lista única de la plataforma | Registrado (4.9, 21/11/2026); aplicado en esta versión |
| Configuración de la empresa | `ACTUALIZACION_ANUAL_MES`; `TELE_AVISO_DIAS` como variable de empresa | Registrado (sección 2, 15/11/2026) |
| Contrato | Cláusula 1.4: el cierre ya no dice «ningún cambio disminuirá el salario»; carátula con centro de trabajo y lugar de prestación (01/12/2026) | Resuelto (registro 4.1) |
| Biblioteca | M-H.1 a M-H.8, M-T.1 a M-T.11, Anexos T1 a T3 y oficio 2.3, sin cambios | Vigente |
| Permisos | `INCAPACIDAD_PARCIAL` al cerrar C2; D4 con reubicación (`D4_REUBICACION`, `D4_REUBICACION_FIN`) | Resuelto (especificación de permisos v1.7 a v1.9) |
| RIT | El lote de 2.6 genera MOD-2 «Ajuste legal de jornada»; cuenta por centro de adscripción | Resuelto (especificación del RIT v1.5; vigente v1.8) |
| Firma electrónica | MOD-5 «RH designado» y ACT-1 sin firma en la tabla de la sección 11; sello visible | Resuelto (especificación de firma electrónica v1.4; vigente v1.5) |
| Nómina, módulo 4, vacaciones y aguinaldo, PTU, módulo 9 | Leer la versión y el salario de cada persona y las constancias MOD-5 vigentes | Resuelto: módulo 4 v1.5, vacaciones v1.2, kit de PTU v1.0 y módulo 9 v1.0 (3.1) |
| Módulo 4 | Cerrar `PERSONA_CENTRO_HISTORIAL` con `BAJA_FECHA` | A cargo del módulo 4 (registro, sección 2) |
| (1.4) Axia Plataforma, diccionario | Registrar `SUST_*` (las `MOD_RATIFICACION*` se retiraron el 19/12/2026) | Encargo del 19/12/2026 (`axia-rh/encargos-para-axia-plataforma.md`); pendiente |
| (1.4) Axia Plataforma, empresas | Paso de las personas y su expediente a la empresa sustituta, o su recepción, conservando `FECHA_INICIO`, versión e historial | Encargo del 19/12/2026, prioridad C; pendiente. Mientras tanto MOD-6 se genera y el traslado se hace a mano |
| (1.4) Módulo 9 | Avisar cuando registra a una persona en el horario o el centro de un MOD-1 no firmado | Pendiente de su especificación |
| (1.4) RIT, kit de PTU, paquete de contratación | Depósito del RIT a nombre del sustituto, PTU del ejercicio de la sustitución y carátula del contrato | Pendientes en sus documentos; no bloquean MOD-6 |

---

## 14. Pendientes que no bloquean la programación

- (19/12/2026) Las verificaciones legales y MOD-6 quedaron resueltos en esta versión (maestro, secciones 10 y 11).
- (19/12/2026) Ratificación de convenios modificatorios: cerrado. El Centro de Conciliación no los ratifica (dato del usuario); MOD-1 vale sin ratificar.
- MOD-6: verificar en la ley de protección de datos personales vigente si la entrega del expediente al sustituto requiere consentimiento o basta su aviso de privacidad.

Si cambian, afectan textos o alertas, no la estructura.

---

## 15. Casos de prueba

| Caso | Datos | Resultado esperado |
| --- | --- | --- |
| 1. Aumento individual | Salario vigente $500.00; nuevo $600.00; efectos el 1 del mes en curso, emitido el día 10 | MOD-2 «Aumento de salario» con párrafo de diferencia; `SALARIO_PERSONA` = $600.00 desde el día 1; alerta a nómina y contador |
| 2. Reducción por comunicado | Salario $600.00 → $550.00 por MOD-2 | Bloqueo: «La reducción solo se documenta con convenio» |
| 3. Reducción por convenio | MOD-1 firmado el 31/01/2027 con salario menor | Vigente; alerta interna hasta el 2/03/2027 (firma + 30 días, posterior a firma + 1 mes = 28/02/2027); aviso a RH el 23/02/2027; nada visible para la persona |
| 4. Convenio no firmado | Lote de cambio de horario de 9:00–18:00 a 10:00–19:00 para 20 personas; 18 firman | 18 pasan a la versión nueva; 2 quedan en «Condiciones anteriores vigentes» y nómina y el módulo 9 siguen leyendo el horario anterior |
| 5. Ascenso con adaptación | Puesto nuevo con PUESTO_DIRECCION_TECNICO = No; 120 días | Bloqueo (máximo 90) |
| 6. Ascenso no satisfactorio | 60 días; resultado no satisfactorio comunicado el día 55 | Regreso al puesto titular el día 56, con el salario vigente de ese puesto; estado Concluido |
| 7. Ascenso sin resultado | 60 días; sin `ASCENSO_RESULTADO` al vencer | Firme en automático |
| 8. Días en casa | 5 días laborados; híbrido de 2 a 3 días en casa | 60 % > 40 %: MOD-2 bloqueado; el sistema propone MOD-1 con módulo T |
| 9. Centro en otra zona | Salario $400.00; nuevo centro en la Zona Libre de la Frontera Norte (mínimo 2026: $440.87) | Bloqueo por salario mínimo |
| 10. Situación protegida | Cambio de puesto a una persona a 8 meses del parto | Alerta crítica, doble confirmación y registro; sin bloqueo |
| 11. REPSE vencido | Reasignación con `REPSE_ESTADO` = Vencido | Bloqueo de MOD-4 |
| 12. Perfil que cambia la naturaleza | RH marca que cambia la clasificación | El evento pasa de nueva versión del perfil a MOD-1 |
| 13. ACT-1 sin respuesta | Campaña abierta el 1/03; sin respuesta | Recordatorios el 16/03 y el 31/03; «Sin respuesta» y alerta a RH el 15/04 |
| 14. Reubicación en D4 | D4 registrado con `SUSP_CONOCIMIENTO_FECHA` 2/03/2027 (`SUSP_LIMITE` 2/05/2027); MOD-5 aceptado el 5/03; la persona regulariza el 20/04 | MOD-5 imprime el vencimiento del 2 de mayo de 2027; `D4_REUBICACION` = Sí el 5/03 y `D4_REUBICACION_FIN` = 20/04; sin SUS-2; días pagados y computables |
| 15. Historial de centros | MOD-2 de cambio de centro con efectos 1/02/2027; después MOD-5 por lactancia en otro centro del 1/03 al 31/03/2027; un MOD-1 de centro rechazado | Tres renglones en `PERSONA_CENTRO_HISTORIAL`: Cambio (1/02, MOD-2), Reasignación temporal (1/03, MOD-5) y su regreso (1/04, MOD-5); ninguno por el MOD-1 rechazado; el centro del conteo de plantilla en marzo es el titular |
| 16. Reasignación REPSE en otra zona | Salario $420.00; MOD-4 a una instalación del cliente con `CLIENTE_INSTALACION_ZONA_SM` = Zona Libre de la Frontera Norte | Bloqueo por salario mínimo de la zona de la instalación |
| 17. MOD-1 sin origen | Cambio de puesto pactado; persona sin incapacidad parcial | No se pregunta el origen ni aparece la casilla de readaptación; el antecedente II dice «Las partes acordaron los cambios que este convenio formaliza» |
| 18. MOD-1 de centro con cliente REPSE | Cambio de centro de adscripción fuera del ámbito de una persona con `REPSE_LUGAR_TIPO` = Cliente | El convenio imprime el centro de adscripción y el lugar de prestación en las instalaciones del cliente; renglón en el historial; alerta de registro patronal si el centro nuevo tiene otro `CENTRO_REGISTRO_PATRONAL` |
| 19. De la Empresa a un cliente | Persona en el domicilio de la Empresa pasa a una instalación del cliente; RH conserva el centro de adscripción | Solo MOD-4 (sin MOD-2); renglón en el historial con el mismo centro de adscripción y nuevo lugar de prestación; sin alerta de registro patronal |
| 20. Del cliente al domicilio de la Empresa | Persona asignada a un cliente regresa a su centro de adscripción | MOD-2 con `MOD_CAMBIA_ADSCRIPCION` = No: «Prestará sus servicios en su centro de trabajo, ubicado en …» y concluye la asignación al cliente |
| 21. Aviso al IMSS retroactivo | Aumento de salario fijo con efectos 1/03/2027, emitido el 15/03/2027 | Alerta inmediata a nómina y contador con fecha límite 8/03/2027, marcada «vencida» |
| 22. Cambio aplicado sin convenio | MOD-1 de horario 7:00–15:00 vencido sin firma; el módulo 9 registra a la persona entrando a las 7:00 | Alerta a RH «Cambio aplicado sin convenio firmado»; la versión de la persona no cambia |
| 23. Sin ratificación | MOD-1 con reducción firmado | El evento no ofrece ratificación ni pide expediente; queda Vigente con la firma |
| 24. Sustitución sin bienes | Consultoría guarda una sustitución sin `SUST_BIENES_SOPORTE` | Bloqueo; no se genera el lote |
| 25. Sustitución con sindicato | `SUST_ROL` = Sustituida, alcance Empresa, 30 personas (una con incapacidad), `SINDICATO` = Sí; acuse sindical el 5/04/2027, 29 acuses individuales el 6/04 | 30 MOD-6 y un aviso al sindicato; `SUST_AVISO_FECHA` = 5/04/2027 y `SUST_SOLIDARIA_FIN` = 5/10/2027 para todas; la persona incapacitada queda «Pendiente de entrega»; alertas al contador; ninguna versión de condiciones cambia |
| 26. Renovación en trámite | `REPSE_ESTADO` = Vencido con renovación en trámite; reasignación a un contrato Vigente | MOD-4 se genera, con la alerta «Renovación presentada el …» |
| 27. Actividad no registrada | La actividad del contrato se dio de baja del registro | Bloqueo de MOD-4 con el mensaje de actividad |
| 28. Contrato por iniciar | Contrato «Firmado, por iniciar», inicio 1/03/2027; `ASIGNACION_INICIO` = 25/02/2027 | Bloqueo; con 1/03/2027 se genera |
| 29. Asignación sin doble captura | MOD-4 del cliente A al B con inicio 1/04/2027 | El renglón de A se cierra el 31/03/2027 y el de B se abre el 1/04/2027 con el folio de MOD-4; RH no captura nada más |
| 30. Falta de condiciones sin recordatorio | Tarea de terminación con COMP-HR en plazo de explicación | Bloqueo de MOD-2; con COMP-HR Repetido y plazo vencido, se genera con el folio y `TELE_AVISO_DIAS` días |
| 31. Causa de operación | Reduce de 2 a 1 día en casa; causa «Presencia requerida por reorganización del área» | MOD-2 imprime la causa y el plazo de aviso |
| 32. Regreso urgente temporal | Petición del lunes con efectos el martes, sin fecha de fin | MOD-2 temporal: sin plazo de aviso ni motivo; la versión de condiciones no cambia; RH no ve la opción elegida en este módulo |
| 33. Convenio sin firma | COMP-HS autorizada el 1/03/2027; sin firma al 31/03/2027 | Tarea cancelada; solicitud Caducada; sin registro nuevo en las condiciones |
| 34. Horario flexible | COMP-TS parte C autorizada por tres meses | Sin MOD-1 ni MOD-2; la versión no cambia; el módulo 9 lee el horario |
| 35. Suspensión por incidente grave | Suspensión el 10/03/2027, reanudada el 17/03/2027 | Sin MOD-2; los días pactados de ese lapso se esperan presenciales en el módulo 9 |
| 36. Consulta previa | MOD-1 de horario para una persona del área el 1/03/2027 y para otra el 20/03/2027; COMP-TF publicada | La primera no genera pregunta; con la segunda, «¿Ya se consultó?». Los dos convenios se generan con cualquier respuesta |
| 37. Reforma de la jornada | Lote de «Ajuste legal de jornada» para 12 personas | Pregunta por área con «Es por una reforma» propuesta; el lote no se detiene |
| 38. Incidente grave confirmado (1.9) | Suspensión el 10/03/2027; el 17/03/2027 RH resuelve que trabajar en casa no es seguro y termina la modalidad | MOD-2 con causa «Operación» y causa urgente, sin COMP-HR ni plazo de aviso; se detiene el apoyo de gastos y se recoge el equipo de casa |
| 39. Recordatorio sin efecto (1.9) | COMP-HR «Sin efecto» y una nueva falla de la misma condición | Bloqueo de MOD-2 con causa «Falta de condiciones»: hace falta otro recordatorio |
